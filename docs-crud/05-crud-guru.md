# Bab 05 — Implementasi CRUD Guru (`/api/guru`) & Efek Cascade

[← Bab sebelumnya](04-crud-siswa.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya →](06-crud-mapel-dan-dashboard.md)

Bab ini mengimplementasikan endpoint CRUD untuk tabel `guru` sesuai [[Kontrak REST API - Web-CRUD#4.3 Guru (`/api/guru`)]]. Perbedaan utama dari `siswa` adalah primary key `nip` bertipe string (`VARCHAR(10)`) dan adanya relasi cascade ke tabel `mapel`.

---

## 5.1 Kontrak & Perilaku Cascade di Database

Di `schema.sql` (adaptasi PostgreSQL dari `sekolah.sql`), tabel `mapel` memiliki foreign key:

```sql
CONSTRAINT fk_mapel_guru
    FOREIGN KEY (guru_nip)
    REFERENCES guru (nip)
    ON DELETE CASCADE
    ON UPDATE CASCADE
```

Artinya:
- **`PUT /api/guru/{nip}`**: bila `nip` diubah (misal `"n201"` → `"n299"`), PostgreSQL otomatis memperbarui kolom `mapel.guru_nip` yang merujuknya (`ON UPDATE CASCADE`).
- **`DELETE /api/guru/{nip}`**: menghapus guru otomatis ikut menghapus semua baris `mapel` yang diampu oleh guru tersebut (`ON DELETE CASCADE`). Backend Go cukup menjalankan `DELETE FROM guru WHERE nip = $1` dan tidak perlu memblokir operasi tersebut.

---

## 5.2 Implementasi Lengkap (`guru.go`)

```go
// sekolah-api/guru.go
package main

import (
	"database/sql"
	"errors"
	"net/http"
	"strings"
)

func parseNIPParam(r *http.Request) (string, bool) {
	nip := strings.TrimSpace(r.PathValue("nip"))
	if nip == "" || len(nip) > 10 {
		return "", false
	}
	return nip, true
}

func (app *application) listGuru(w http.ResponseWriter, r *http.Request) {
	rows, err := app.db.QueryContext(r.Context(),
		`SELECT nip, nama, tanggal_lahir, alamat
		   FROM guru
		  ORDER BY nip ASC`,
	)
	if err != nil {
		app.logger.Error("query list guru gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal mengambil daftar guru")
		return
	}
	defer rows.Close()

	items := make([]Guru, 0)
	for rows.Next() {
		var g Guru
		if err := rows.Scan(&g.NIP, &g.Nama, &g.TanggalLahir, &g.Alamat); err != nil {
			app.logger.Error("scan guru gagal", "error", err)
			writeError(w, http.StatusInternalServerError, "Gagal membaca data guru")
			return
		}
		items = append(items, g)
	}
	if err := rows.Err(); err != nil {
		app.logger.Error("iterasi guru gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memproses daftar guru")
		return
	}

	writeSuccess(w, http.StatusOK, "Daftar guru berhasil diambil", items)
}

func (app *application) getGuru(w http.ResponseWriter, r *http.Request) {
	nip, ok := parseNIPParam(r)
	if !ok {
		writeError(w, http.StatusBadRequest, "Parameter NIP tidak valid (maksimal 10 karakter)")
		return
	}

	var g Guru
	err := app.db.QueryRowContext(r.Context(),
		`SELECT nip, nama, tanggal_lahir, alamat
		   FROM guru
		  WHERE nip = $1`,
		nip,
	).Scan(&g.NIP, &g.Nama, &g.TanggalLahir, &g.Alamat)
	if errors.Is(err, sql.ErrNoRows) {
		writeError(w, http.StatusNotFound, "Data guru tidak ditemukan")
		return
	}
	if err != nil {
		app.logger.Error("query get guru gagal", "nip", nip, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal mengambil detail guru")
		return
	}

	writeSuccess(w, http.StatusOK, "Detail guru berhasil diambil", g)
}

func (app *application) createGuru(w http.ResponseWriter, r *http.Request) {
	var in Guru
	if err := decodeJSON(w, r, &in); err != nil {
		writeError(w, http.StatusBadRequest, err.Error())
		return
	}

	if errs := sanitizeGuru(&in); len(errs) > 0 {
		writeValidationError(w, errs)
		return
	}

	_, err := app.db.ExecContext(r.Context(),
		`INSERT INTO guru (nip, nama, tanggal_lahir, alamat)
		 VALUES ($1, $2, $3, $4)`,
		in.NIP, in.Nama, in.TanggalLahir, in.Alamat,
	)
	if err != nil {
		if isPGError(err, pgErrUniqueViolation) {
			writeError(w, http.StatusConflict, "NIP guru sudah terdaftar")
			return
		}
		app.logger.Error("insert guru gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal menambahkan data guru")
		return
	}

	writeSuccess(w, http.StatusCreated, "Data guru berhasil ditambahkan", in)
}

func (app *application) updateGuru(w http.ResponseWriter, r *http.Request) {
	oldNIP, ok := parseNIPParam(r)
	if !ok {
		writeError(w, http.StatusBadRequest, "Parameter NIP tidak valid (maksimal 10 karakter)")
		return
	}

	var in Guru
	if err := decodeJSON(w, r, &in); err != nil {
		writeError(w, http.StatusBadRequest, err.Error())
		return
	}

	if errs := sanitizeGuru(&in); len(errs) > 0 {
		writeValidationError(w, errs)
		return
	}

	var exists int
	err := app.db.QueryRowContext(r.Context(),
		`SELECT 1 FROM guru WHERE nip = $1`, oldNIP,
	).Scan(&exists)
	if errors.Is(err, sql.ErrNoRows) {
		writeError(w, http.StatusNotFound, "Data guru tidak ditemukan")
		return
	}
	if err != nil {
		app.logger.Error("cek guru gagal", "nip", oldNIP, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memeriksa data guru")
		return
	}

	_, err = app.db.ExecContext(r.Context(),
		`UPDATE guru
		    SET nip = $1, nama = $2, tanggal_lahir = $3, alamat = $4
		  WHERE nip = $5`,
		in.NIP, in.Nama, in.TanggalLahir, in.Alamat, oldNIP,
	)
	if err != nil {
		if isPGError(err, pgErrUniqueViolation) {
			writeError(w, http.StatusConflict, "NIP baru sudah digunakan guru lain")
			return
		}
		app.logger.Error("update guru gagal", "nip", oldNIP, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memperbarui data guru")
		return
	}

	writeSuccess(w, http.StatusOK, "Data guru berhasil diperbarui", in)
}

func (app *application) deleteGuru(w http.ResponseWriter, r *http.Request) {
	nip, ok := parseNIPParam(r)
	if !ok {
		writeError(w, http.StatusBadRequest, "Parameter NIP tidak valid (maksimal 10 karakter)")
		return
	}

	res, err := app.db.ExecContext(r.Context(), `DELETE FROM guru WHERE nip = $1`, nip)
	if err != nil {
		app.logger.Error("delete guru gagal", "nip", nip, "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal menghapus data guru")
		return
	}

	affected, err := res.RowsAffected()
	if err != nil {
		app.logger.Error("cek rows affected delete guru gagal", "error", err)
		writeError(w, http.StatusInternalServerError, "Gagal memverifikasi penghapusan guru")
		return
	}
	if affected == 0 {
		writeError(w, http.StatusNotFound, "Data guru tidak ditemukan")
		return
	}

	writeSuccess(w, http.StatusOK, "Data guru berhasil dihapus", nil)
}
```

---

## 5.3 Rangkuman

- Handler `guru.go` mengikuti pola yang sama dengan `siswa.go`, dengan parameter path string `nip` (`<= 10` karakter).
- `ON UPDATE CASCADE` dan `ON DELETE CASCADE` bekerja otomatis di level PostgreSQL saat `nip` diubah atau baris `guru` dihapus.

---

[← Bab sebelumnya](04-crud-siswa.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya: CRUD Mapel & Dashboard →](06-crud-mapel-dan-dashboard.md)
