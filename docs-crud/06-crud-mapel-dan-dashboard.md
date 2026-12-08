# Bab 06 — Implementasi CRUD Mapel & Dashboard

[← Bab sebelumnya](05-crud-guru.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya →](07-testing-dan-verifikasi-kontrak.md)

Bab ini menutup implementasi seluruh endpoint pada [[Kontrak REST API - Web-CRUD]] yaitu **Mata Pelajaran (`/api/mapel`)** dan **Dashboard (`/api/dashboard`)**.

---

## 6.1 Hal Khusus pada `Mapel`

Dibanding `siswa` dan `guru`, resource `mapel` memiliki tiga hal tambahan:

1. **Primary key `SERIAL` (`AUTO_INCREMENT` di `sekolah.sql`)**: saat `POST /api/mapel`, klien tidak mengirim `id`; di PostgreSQL kita ambil ID baru dengan klausa `RETURNING id`.
2. **`JOIN guru` & `total_menit`**: kontrak mewajibkan `GET /api/mapel`, `GET /api/mapel/{id}`, `POST /api/mapel`, dan `PUT /api/mapel/{id}` selalu mengembalikan `guru_nama` dan `total_menit = jumlah_jam * 45`. Cara terbersih adalah menulis satu helper `findMapelByID(ctx, id)` yang menjalankan `JOIN` dan dipakai ulang setelah `INSERT` maupun `UPDATE`.
3. **Foreign Key `guru_nip` (`23503`)**: bila `guru_nip` tidak ada di tabel `guru`, PostgreSQL mengembalikan SQLSTATE `"23503"` (`foreign_key_violation`). Tangkap dengan `isPGError(err, pgErrForeignKeyViolation)` dan balas **`409 Conflict`**.

---

## 6.2 Implementasi Mapel (`mapel.go`)

```go
// sekolah-api/mapel.go
package main

import (
	"context"
	"database/sql"
	"errors"
	"net/http"
	"strconv"
)

func parseMapelIDParam(r *http.Request) (int, bool) {
	id, err := strconv.Atoi(r.PathValue("id"))
	if err != nil || id <= 0 {
		return 0, false
	}
	return id, true
}

func (app *application) findMapelByID(ctx context.Context, id int) (*Mapel, error) {
	var m Mapel
	err := app.db.QueryRowContext(ctx,
		`SELECT m.id, m.nama_pel, m.jumlah_jam, m.guru_nip, g.nama, m.ruangan
		   FROM mapel m
		   JOIN guru g ON g.nip = m.guru_nip
		  WHERE m.id = $1`,
		id,
	).Scan(&m.ID, &m.NamaPel, &m.JumlahJam, &m.GuruNIP, &m.GuruNama, &m.Ruangan)
	if err != nil {
		return nil, err
	}
	m.TotalMenit = m.JumlahJam * 45
	return &m, nil
}

func (app *application) listMapel(w http.ResponseWriter, r *http.Request) {
	rows, err := app.db.QueryContext(r.Context(),
		`SELECT m.id, m.nama_pel, m.jumlah_jam, m.guru_nip, g.nama, m.ruangan
		   FROM mapel m
		   JOIN guru g ON g.nip = m.guru_nip
		  ORDER BY m.id ASC`,
	)
	if err != nil {
		app.logger.Error("query list mapel gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal mengambil daftar mata pelajaran")
		return
	}
	defer rows.Close()

	items := make([]Mapel, 0)
	for rows.Next() {
		var m Mapel
		if err := rows.Scan(&m.ID, &m.NamaPel, &m.JumlahJam, &m.GuruNIP, &m.GuruNama, &m.Ruangan); err != nil {
			app.logger.Error("scan mapel gagal", "error", err)
			writeError(w, http.StatusInternalServerError, "Gagal membaca data mata pelajaran")
			return
		}
		m.TotalMenit = m.JumlahJam * 45
		items = append(items, m)
	}
	if err := rows.Err(); err != nil {
		app.logger.Error("iterasi mapel gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memproses daftar mata pelajaran")
		return
	}

	writeSuccess(w, http.StatusOK, "Daftar mata pelajaran berhasil diambil", items)
}

func (app *application) getMapel(w http.ResponseWriter, r *http.Request) {
	id, ok := parseMapelIDParam(r)
	if !ok {
		writeError(w, http.StatusBadRequest, "Parameter ID harus berupa angka positif")
		return
	}

	m, err := app.findMapelByID(r.Context(), id)
	if errors.Is(err, sql.ErrNoRows) {
		writeError(w, http.StatusNotFound, "Data mata pelajaran tidak ditemukan")
		return
	}
	if err != nil {
		app.logger.Error("query get mapel gagal", "id", id, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal mengambil detail mata pelajaran")
		return
	}

	writeSuccess(w, http.StatusOK, "Detail mata pelajaran berhasil diambil", m)
}

func (app *application) createMapel(w http.ResponseWriter, r *http.Request) {
	var in mapelInput
	if err := decodeJSON(w, r, &in); err != nil {
		writeError(w, http.StatusBadRequest, err.Error())
		return
	}

	if errs := sanitizeMapel(&in); len(errs) > 0 {
		writeValidationError(w, errs)
		return
	}

	var newID int
	err := app.db.QueryRowContext(r.Context(),
		`INSERT INTO mapel (nama_pel, jumlah_jam, guru_nip, ruangan)
		 VALUES ($1, $2, $3, $4)
		 RETURNING id`,
		in.NamaPel, in.JumlahJam, in.GuruNIP, in.Ruangan,
	).Scan(&newID)
	if err != nil {
		if isPGError(err, pgErrForeignKeyViolation) {
			writeError(w, http.StatusConflict, "NIP guru pengampu tidak ditemukan")
			return
		}
		app.logger.Error("insert mapel gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal menambahkan mata pelajaran")
		return
	}

	created, err := app.findMapelByID(r.Context(), newID)
	if err != nil {
		app.logger.Error("ambil mapel baru gagal", "id", newID, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal membaca mata pelajaran baru")
		return
	}

	writeSuccess(w, http.StatusCreated, "Data mata pelajaran berhasil ditambahkan", created)
}

func (app *application) updateMapel(w http.ResponseWriter, r *http.Request) {
	id, ok := parseMapelIDParam(r)
	if !ok {
		writeError(w, http.StatusBadRequest, "Parameter ID harus berupa angka positif")
		return
	}

	var in mapelInput
	if err := decodeJSON(w, r, &in); err != nil {
		writeError(w, http.StatusBadRequest, err.Error())
		return
	}

	if errs := sanitizeMapel(&in); len(errs) > 0 {
		writeValidationError(w, errs)
		return
	}

	var exists int
	err := app.db.QueryRowContext(r.Context(),
		`SELECT 1 FROM mapel WHERE id = $1`, id,
	).Scan(&exists)
	if errors.Is(err, sql.ErrNoRows) {
		writeError(w, http.StatusNotFound, "Data mata pelajaran tidak ditemukan")
		return
	}
	if err != nil {
		app.logger.Error("cek mapel gagal", "id", id, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memeriksa data mata pelajaran")
		return
	}

	_, err = app.db.ExecContext(r.Context(),
		`UPDATE mapel
		    SET nama_pel = $1, jumlah_jam = $2, guru_nip = $3, ruangan = $4
		  WHERE id = $5`,
		in.NamaPel, in.JumlahJam, in.GuruNIP, in.Ruangan, id,
	)
	if err != nil {
		if isPGError(err, pgErrForeignKeyViolation) {
			writeError(w, http.StatusConflict, "NIP guru pengampu tidak ditemukan")
			return
		}
		app.logger.Error("update mapel gagal", "id", id, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memperbarui mata pelajaran")
		return
	}

	updated, err := app.findMapelByID(r.Context(), id)
	if err != nil {
		app.logger.Error("ambil mapel setelah update gagal", "id", id, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal membaca data mata pelajaran terbaru")
		return
	}

	writeSuccess(w, http.StatusOK, "Data mata pelajaran berhasil diperbarui", updated)
}

func (app *application) deleteMapel(w http.ResponseWriter, r *http.Request) {
	id, ok := parseMapelIDParam(r)
	if !ok {
		writeError(w, http.StatusBadRequest, "Parameter ID harus berupa angka positif")
		return
	}

	res, err := app.db.ExecContext(r.Context(), `DELETE FROM mapel WHERE id = $1`, id)
	if err != nil {
		app.logger.Error("delete mapel gagal", "id", id, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal menghapus mata pelajaran")
		return
	}

	affected, err := res.RowsAffected()
	if err != nil {
		app.logger.Error("cek rows affected delete mapel gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memverifikasi penghapusan mata pelajaran")
		return
	}
	if affected == 0 {
		writeError(w, http.StatusNotFound, "Data mata pelajaran tidak ditemukan")
		return
	}

	writeSuccess(w, http.StatusOK, "Data mata pelajaran berhasil dihapus", nil)
}
```

---

## 6.3 Implementasi Dashboard (`dashboard.go`)

Sesuai kontrak `GET /api/dashboard`, kita mengembalikan nama kelas (`"XI IPA B"`), wali kelas (`"Pak Rahmat"`), dan jumlah total siswa, guru, serta mapel memakai `SELECT COUNT(*)`:

```go
// sekolah-api/dashboard.go
package main

import "net/http"

func (app *application) getDashboard(w http.ResponseWriter, r *http.Request) {
	data := DashboardData{
		NamaKelas: "XI IPA B",
		WaliKelas: "Pak Rahmat",
	}

	ctx := r.Context()

	if err := app.db.QueryRowContext(ctx, `SELECT COUNT(*) FROM siswa`).Scan(&data.JumSiswa); err != nil {
		app.logger.Error("hitung siswa gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal mengambil ringkasan dashboard")
		return
	}
	if err := app.db.QueryRowContext(ctx, `SELECT COUNT(*) FROM guru`).Scan(&data.JumGuru); err != nil {
		app.logger.Error("hitung guru gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal mengambil ringkasan dashboard")
		return
	}
	if err := app.db.QueryRowContext(ctx, `SELECT COUNT(*) FROM mapel`).Scan(&data.JumMapel); err != nil {
		app.logger.Error("hitung mapel gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal mengambil ringkasan dashboard")
		return
	}

	writeSuccess(w, http.StatusOK, "Data dashboard berhasil diambil", data)
}
```

> Menggunakan `SELECT COUNT(*)` di SQL jauh lebih efisien dibanding mengambil seluruh baris lalu `len(...)` seperti di versi Flask lama.

---

## 6.4 Rangkuman

- Gunakan `JOIN guru` + `TotalMenit = JumlahJam * 45` di satu helper `findMapelByID` agar output `GET`, `POST`, dan `PUT` mapel seragam.
- Gunakan `INSERT ... RETURNING id` dan tangkap SQLSTATE `"23503"` untuk `guru_nip` tidak valid (`409 Conflict`).
- Gunakan `SELECT COUNT(*)` pada `GET /api/dashboard` untuk menghitung jumlah data.

---

[← Bab sebelumnya](05-crud-guru.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya: Testing & Verifikasi Kontrak →](07-testing-dan-verifikasi-kontrak.md)
