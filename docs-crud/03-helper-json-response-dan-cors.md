# Bab 03 — Helper JSON Response, Validasi, & Middleware CORS

[← Bab sebelumnya](02-koneksi-database-postgresql.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya →](04-crud-siswa.md)

Agar setiap endpoint konsisten dengan [[Kontrak REST API - Web-CRUD]] dan dapat langsung dipanggil oleh frontend Vue, kita siapkan helper untuk menulis envelope JSON, membaca JSON body, serta middleware CORS dan logging.

---

## 3.1 Standar Envelope Response

Sesuai kontrak API, seluruh endpoint harus mengembalikan format JSON yang seragam:

- **Sukses**:
  ```json
  {
    "success": true,
    "message": "Daftar siswa berhasil diambil",
    "data": []
  }
  ```
- **Error** (`errors` opsional, dipakai pada validasi `400`):
  ```json
  {
    "success": false,
    "message": "Validasi gagal",
    "errors": {
      "nis": "NIS wajib berupa angka positif (> 0)"
    }
  }
  ```

---

## 3.2 Implementasi Helper JSON (`response.go`)

Hal penting di Go saat melakukan `json.NewEncoder(w).Encode(...)`:
1. Set header `Content-Type: application/json; charset=utf-8` **sebelum** memanggil `w.WriteHeader(status)`.
2. Gunakan tag `omitempty` pada field `Errors` agar tidak muncul di response sukses.
3. Pada `decodeJSON`, gunakan `r.Body = http.MaxBytesReader(...)` secukupnya dan tangkap error parsing JSON agar klien mendapat `400 Bad Request` yang jelas, bukan `500`.

```go
// sekolah-api/response.go
package main

import (
	"encoding/json"
	"errors"
	"io"
	"net/http"
)

type APIResponse struct {
	Success bool              `json:"success"`
	Message string            `json:"message"`
	Data    any               `json:"data,omitempty"`
	Errors  map[string]string `json:"errors,omitempty"`
}

// apiResponseWithNullData dipakai saat field "data": null perlu selalu tampil (mis. DELETE).
type apiResponseNullData struct {
	Success bool   `json:"success"`
	Message string `json:"message"`
	Data    any    `json:"data"`
}

func writeJSON(w http.ResponseWriter, status int, payload any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	_ = json.NewEncoder(w).Encode(payload)
}

func writeSuccess(w http.ResponseWriter, status int, message string, data any) {
	writeJSON(w, status, apiResponseNullData{
		Success: true,
		Message: message,
		Data:    data,
	})
}

func writeError(w http.ResponseWriter, status int, message string) {
	writeJSON(w, status, APIResponse{
		Success: false,
		Message: message,
	})
}

func writeValidationError(w http.ResponseWriter, fieldErrors map[string]string) {
	writeJSON(w, http.StatusBadRequest, APIResponse{
		Success: false,
		Message: "Validasi gagal",
		Errors:  fieldErrors,
	})
}

func decodeJSON(w http.ResponseWriter, r *http.Request, dst any) error {
	// Batasi ukuran body maksimal 1 MB agar server aman dari payload raksasa.
	r.Body = http.MaxBytesReader(w, r.Body, 1<<20)

	dec := json.NewDecoder(r.Body)
	err := dec.Decode(dst)
	if err != nil {
		if errors.Is(err, io.EOF) {
			return errors.New("request body tidak boleh kosong")
		}
		return errors.New("format JSON tidak valid")
	}
	return nil
}
```

> Perhatikan penggunaan `apiResponseNullData` di `writeSuccess`: kontrak mensyaratkan `"data": []` untuk list kosong dan `"data": null` untuk `DELETE`. Tanpa memisahkan struct itu, tag `omitempty` akan menghilangkan field `"data"` jika nilainya `nil`!

---

## 3.3 Middleware CORS & Logging (`middleware.go`)

Saat frontend Vue berjalan di port berbeda (misal `http://localhost:5173`) dan memanggil API Go secara langsung tanpa proxy, browser mengirim preflight request `OPTIONS` dan memeriksa header `Access-Control-Allow-*`.

Kita bungkus `mux` dengan dua middleware standar `func(http.Handler) http.Handler`:

```go
// sekolah-api/middleware.go
package main

import (
	"log/slog"
	"net/http"
	"time"
)

func withCORS(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Access-Control-Allow-Origin", "*")
		w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
		w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")

		// Tangani preflight request dari browser langsung di sini.
		if r.Method == http.MethodOptions {
			w.WriteHeader(http.StatusNoContent)
			return
		}

		next.ServeHTTP(w, r)
	})
}

// statusRecorder menyimpan status code agar bisa dicatat oleh middleware logging.
type statusRecorder struct {
	http.ResponseWriter
	status int
}

func (sr *statusRecorder) WriteHeader(code int) {
	sr.status = code
	sr.ResponseWriter.WriteHeader(code)
}

func withLogging(logger *slog.Logger, next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		rec := &statusRecorder{ResponseWriter: w, status: http.StatusOK}

		next.ServeHTTP(rec, r)

		logger.Info("http_request",
			"method", r.Method,
			"path", r.URL.Path,
			"status", rec.status,
			"duration_ms", time.Since(start).Milliseconds(),
		)
	})
}
```

---

## 3.4 Struct Model & Validasi Dasar (`models.go`)

Sesuai [[Kontrak REST API - Web-CRUD]], kita pisahkan model output JSON dengan struct payload input agar tipe field tetap ketat dan validasi berjalan rapi:

- `tanggal_lahir` harus valid dalam format `YYYY-MM-DD` (di Go layout-nya selalu `"2006-01-02"`).
- Semua field string di-`strings.TrimSpace` sebelum dicek kosong atau disimpan.

```go
// sekolah-api/models.go
package main

import (
	"strings"
	"time"
)

type DashboardData struct {
	NamaKelas string `json:"nama_kelas"`
	WaliKelas string `json:"wali_kelas"`
	JumSiswa  int    `json:"jum_siswa"`
	JumGuru   int    `json:"jum_guru"`
	JumMapel  int    `json:"jum_mapel"`
}

type Siswa struct {
	NIS          int    `json:"nis"`
	Nama         string `json:"nama"`
	TempatLahir  string `json:"tempat_lahir"`
	TanggalLahir string `json:"tanggal_lahir"`
	Alamat       string `json:"alamat"`
}

type Guru struct {
	NIP          string `json:"nip"`
	Nama         string `json:"nama"`
	TanggalLahir string `json:"tanggal_lahir"`
	Alamat       string `json:"alamat"`
}

type Mapel struct {
	ID         int    `json:"id"`
	NamaPel    string `json:"nama_pel"`
	JumlahJam  int    `json:"jumlah_jam"`
	TotalMenit int    `json:"total_menit"`
	GuruNIP    string `json:"guru_nip"`
	GuruNama   string `json:"guru_nama"`
	Ruangan    string `json:"ruangan"`
}

func isValidDate(value string) bool {
	if len(value) != len("2006-01-02") {
		return false
	}
	_, err := time.Parse("2006-01-02", value)
	return err == nil
}

func sanitizeSiswa(in *Siswa) map[string]string {
	errs := make(map[string]string)

	in.Nama = strings.TrimSpace(in.Nama)
	in.TempatLahir = strings.TrimSpace(in.TempatLahir)
	in.TanggalLahir = strings.TrimSpace(in.TanggalLahir)
	in.Alamat = strings.TrimSpace(in.Alamat)

	if in.NIS <= 0 {
		errs["nis"] = "NIS wajib diisi dan berupa angka positif (> 0)"
	}
	if in.Nama == "" {
		errs["nama"] = "Nama siswa wajib diisi"
	}
	if in.TempatLahir == "" {
		errs["tempat_lahir"] = "Tempat lahir wajib diisi"
	}
	if !isValidDate(in.TanggalLahir) {
		errs["tanggal_lahir"] = "Tanggal lahir wajib format YYYY-MM-DD"
	}
	if in.Alamat == "" {
		errs["alamat"] = "Alamat wajib diisi"
	}

	return errs
}

func sanitizeGuru(in *Guru) map[string]string {
	errs := make(map[string]string)

	in.NIP = strings.TrimSpace(in.NIP)
	in.Nama = strings.TrimSpace(in.Nama)
	in.TanggalLahir = strings.TrimSpace(in.TanggalLahir)
	in.Alamat = strings.TrimSpace(in.Alamat)

	if in.NIP == "" {
		errs["nip"] = "NIP guru wajib diisi"
	} else if len(in.NIP) > 10 {
		errs["nip"] = "NIP guru maksimal 10 karakter"
	}
	if in.Nama == "" {
		errs["nama"] = "Nama guru wajib diisi"
	}
	if !isValidDate(in.TanggalLahir) {
		errs["tanggal_lahir"] = "Tanggal lahir wajib format YYYY-MM-DD"
	}
	if in.Alamat == "" {
		errs["alamat"] = "Alamat wajib diisi"
	}

	return errs
}

type mapelInput struct {
	NamaPel   string `json:"nama_pel"`
	JumlahJam int    `json:"jumlah_jam"`
	GuruNIP   string `json:"guru_nip"`
	Ruangan   string `json:"ruangan"`
}

func sanitizeMapel(in *mapelInput) map[string]string {
	errs := make(map[string]string)

	in.NamaPel = strings.TrimSpace(in.NamaPel)
	in.GuruNIP = strings.TrimSpace(in.GuruNIP)
	in.Ruangan = strings.TrimSpace(in.Ruangan)

	if in.NamaPel == "" {
		errs["nama_pel"] = "Nama mata pelajaran wajib diisi"
	}
	if in.JumlahJam < 1 {
		errs["jumlah_jam"] = "Jumlah jam wajib berupa angka >= 1"
	}
	if in.GuruNIP == "" {
		errs["guru_nip"] = "NIP guru pengampu wajib diisi"
	} else if len(in.GuruNIP) > 10 {
		errs["guru_nip"] = "NIP guru maksimal 10 karakter"
	}
	if in.Ruangan == "" {
		errs["ruangan"] = "Ruangan wajib diisi"
	}

	return errs
}
```

---

## 3.5 Rangkuman

- Helper `writeSuccess`, `writeError`, dan `writeValidationError` menjaga format JSON seluruh endpoint tetap konsisten.
- `apiResponseNullData` memastikan field `"data"` tetap hadir baik saat bernilai `[]` maupun `null`.
- Middleware `withCORS` dan `withLogging` mempermudah integrasi dengan frontend Vue dan observasi request.
- Validasi dan sanitasi input disatukan di `models.go` memakai `strings.TrimSpace` dan `time.Parse("2006-01-02", ...)`.

---

[← Bab sebelumnya](02-koneksi-database-postgresql.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya: CRUD Siswa →](04-crud-siswa.md)
