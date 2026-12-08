# Bab 04 — Implementasi CRUD Siswa (`/api/siswa`)

[← Bab sebelumnya](03-helper-json-response-dan-cors.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya →](05-crud-guru.md)

Bab ini mengimplementasikan seluruh operasi Create, Read, Update, dan Delete untuk tabel `siswa` sesuai [[Kontrak REST API - Web-CRUD#4.2 Siswa (`/api/siswa`)]].

---

## 4.1 Kontrak Endpoint Siswa

| Method | Path | Sukses | Error Umum |
|---|---|---|---|
| `GET` | `/api/siswa` | `200 OK` (array `[]` bila kosong) | `500` |
| `GET` | `/api/siswa/{nis}` | `200 OK` | `400` (`nis` bukan angka), `404` |
| `POST` | `/api/siswa` | `201 Created` | `400` (validasi), `409` (`nis` duplikat) |
| `PUT` | `/api/siswa/{nis}` | `200 OK` | `400`, `404`, `409` (`nis` baru duplikat) |
| `DELETE` | `/api/siswa/{nis}` | `200 OK` (`"data": null`) | `400`, `404` |

---

## 4.2 Tiga Jebakan Umum Pemula di Go + SQL (PostgreSQL)

Sebelum menulis kode, perhatikan tiga hal yang sering menjadi bug:

1. **Slice `nil` di JSON**:
   `var list []Siswa` menghasilkan `"data": null` saat di-encode ke JSON. Selalu inisialisasi dengan `list := make([]Siswa, 0)` agar menjadi `"data": []`.
2. **Validasi keberadaan data sebelum `UPDATE`**:
   Memeriksa keberadaan record sebelum menjalankan `UPDATE` memastikan kasus data tidak ada (`404 Not Found`) terpisah bersih dari `UPDATE` dengan isi yang sama.
3. **Duplikat Primary Key `nis`**:
   Jika `nis` sudah ada, PostgreSQL mengembalikan error SQLSTATE `"23505"` (`unique_violation`). Tangkap dengan `isPGError(err, pgErrUniqueViolation)` dan balas `409 Conflict`.

---

## 4.3 Implementasi Lengkap (`siswa.go`)

```go
// sekolah-api/siswa.go
package main

import (
	"database/sql"
	"errors"
	"net/http"
	"strconv"
)

func parseNISParam(r *http.Request) (int, bool) {
	nis, err := strconv.Atoi(r.PathValue("nis"))
	if err != nil || nis <= 0 {
		return 0, false
	}
	return nis, true
}

func (app *application) listSiswa(w http.ResponseWriter, r *http.Request) {
	rows, err := app.db.QueryContext(r.Context(),
		`SELECT nis, nama, tempat_lahir, tanggal_lahir, alamat
		   FROM siswa
		  ORDER BY nis ASC`,
	)
	if err != nil {
		app.logger.Error("query list siswa gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal mengambil daftar siswa")
		return
	}
	defer rows.Close()

	// WAJIB make agar JSON selalu [] saat kosong, bukan null.
	items := make([]Siswa, 0)
	for rows.Next() {
		var s Siswa
		if err := rows.Scan(&s.NIS, &s.Nama, &s.TempatLahir, &s.TanggalLahir, &s.Alamat); err != nil {
			app.logger.Error("scan siswa gagal", "error", err)
			writeError(w, http.StatusInternalServerError, "Gagal membaca data siswa")
			return
		}
		items = append(items, s)
	}
	if err := rows.Err(); err != nil {
		app.logger.Error("iterasi siswa gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memproses daftar siswa")
		return
	}

	writeSuccess(w, http.StatusOK, "Daftar siswa berhasil diambil", items)
}

func (app *application) getSiswa(w http.ResponseWriter, r *http.Request) {
	nis, ok := parseNISParam(r)
	if !ok {
		writeError(w, http.StatusBadRequest, "Parameter NIS harus berupa angka positif")
		return
	}

	var s Siswa
	err := app.db.QueryRowContext(r.Context(),
		`SELECT nis, nama, tempat_lahir, tanggal_lahir, alamat
		   FROM siswa
		  WHERE nis = $1`,
		nis,
	).Scan(&s.NIS, &s.Nama, &s.TempatLahir, &s.TanggalLahir, &s.Alamat)
	if errors.Is(err, sql.ErrNoRows) {
		writeError(w, http.StatusNotFound, "Data siswa tidak ditemukan")
		return
	}
	if err != nil {
		app.logger.Error("query get siswa gagal", "nis", nis, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal mengambil detail siswa")
		return
	}

	writeSuccess(w, http.StatusOK, "Detail siswa berhasil diambil", s)
}

func (app *application) createSiswa(w http.ResponseWriter, r *http.Request) {
	var in Siswa
	if err := decodeJSON(w, r, &in); err != nil {
		writeError(w, http.StatusBadRequest, err.Error())
		return
	}

	if errs := sanitizeSiswa(&in); len(errs) > 0 {
		writeValidationError(w, errs)
		return
	}

	_, err := app.db.ExecContext(r.Context(),
		`INSERT INTO siswa (nis, nama, tempat_lahir, tanggal_lahir, alamat)
		 VALUES ($1, $2, $3, $4, $5)`,
		in.NIS, in.Nama, in.TempatLahir, in.TanggalLahir, in.Alamat,
	)
	if err != nil {
		if isPGError(err, pgErrUniqueViolation) {
			writeError(w, http.StatusConflict, "NIS sudah terdaftar")
			return
		}
		app.logger.Error("insert siswa gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal menambahkan data siswa")
		return
	}

	writeSuccess(w, http.StatusCreated, "Data siswa berhasil ditambahkan", in)
}

func (app *application) updateSiswa(w http.ResponseWriter, r *http.Request) {
	oldNIS, ok := parseNISParam(r)
	if !ok {
		writeError(w, http.StatusBadRequest, "Parameter NIS harus berupa angka positif")
		return
	}

	var in Siswa
	if err := decodeJSON(w, r, &in); err != nil {
		writeError(w, http.StatusBadRequest, err.Error())
		return
	}

	if errs := sanitizeSiswa(&in); len(errs) > 0 {
		writeValidationError(w, errs)
		return
	}

	var exists int
	err := app.db.QueryRowContext(r.Context(),
		`SELECT 1 FROM siswa WHERE nis = $1`, oldNIS,
	).Scan(&exists)
	if errors.Is(err, sql.ErrNoRows) {
		writeError(w, http.StatusNotFound, "Data siswa tidak ditemukan")
		return
	}
	if err != nil {
		app.logger.Error("cek siswa gagal", "nis", oldNIS, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memeriksa data siswa")
		return
	}

	_, err = app.db.ExecContext(r.Context(),
		`UPDATE siswa
		    SET nis = $1, nama = $2, tempat_lahir = $3, tanggal_lahir = $4, alamat = $5
		  WHERE nis = $6`,
		in.NIS, in.Nama, in.TempatLahir, in.TanggalLahir, in.Alamat, oldNIS,
	)
	if err != nil {
		if isPGError(err, pgErrUniqueViolation) {
			writeError(w, http.StatusConflict, "NIS baru sudah digunakan siswa lain")
			return
		}
		app.logger.Error("update siswa gagal", "nis", oldNIS, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memperbarui data siswa")
		return
	}

	writeSuccess(w, http.StatusOK, "Data siswa berhasil diperbarui", in)
}

func (app *application) deleteSiswa(w http.ResponseWriter, r *http.Request) {
	nis, ok := parseNISParam(r)
	if !ok {
		writeError(w, http.StatusBadRequest, "Parameter NIS harus berupa angka positif")
		return
	}

	res, err := app.db.ExecContext(r.Context(), `DELETE FROM siswa WHERE nis = $1`, nis)
	if err != nil {
		app.logger.Error("delete siswa gagal", "nis", nis, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal menghapus data siswa")
		return
	}

	affected, err := res.RowsAffected()
	if err != nil {
		app.logger.Error("cek rows affected delete siswa gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memverifikasi penghapusan siswa")
		return
	}
	if affected == 0 {
		writeError(w, http.StatusNotFound, "Data siswa tidak ditemukan")
		return
	}

	writeSuccess(w, http.StatusOK, "Data siswa berhasil dihapus", nil)
}
```

---

## 4.4 Alur Eksekusi Handler

Perhatikan pola konsisten pada setiap handler di atas:
1. Parse & validasi parameter path (`parseNISParam`).
2. Decode & validasi payload JSON (`decodeJSON` → `sanitizeSiswa`).
3. Jalankan SQL dengan `r.Context()` agar query otomatis dibatalkan jika klien memutus koneksi.
4. Petakan error spesifik (`sql.ErrNoRows` → `404`, `"23505"` → `409`), barulah fallback ke `500` tanpa membocorkan detail SQL ke klien.

---

[← Bab sebelumnya](03-helper-json-response-dan-cors.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya: CRUD Guru →](05-crud-guru.md)
