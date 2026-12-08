# Bab 07 — Testing, Verifikasi Kontrak, & Koneksi ke Frontend Vue

[← Bab sebelumnya](06-crud-mapel-dan-dashboard.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya →](07a-panduan-unit-test.md)

Bab ini membahas cara menguji validasi dan handler menggunakan `net/http/httptest`, memverifikasi seluruh skenario [[Kontrak REST API - Web-CRUD]] dengan `curl`, serta menyambungkannya ke frontend Vue 3.

---

## 7.1 Unit Test Validasi & Handler dengan `httptest` (`siswa_test.go`)

Tanpa database sekalipun, kita bisa langsung menguji fungsi validasi (`sanitizeSiswa`, `sanitizeMapel`) dan respons `400 Bad Request` pada handler memakai `httptest.NewRequest` dan `httptest.NewRecorder`:

```go
// sekolah-api/siswa_test.go
package main

import (
	"encoding/json"
	"io"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

func TestSanitizeSiswa(t *testing.T) {
	cases := []struct {
		name      string
		input     Siswa
		wantValid bool
	}{
		{
			name: "valid",
			input: Siswa{
				NIS:          104,
				Nama:         "Budi Santoso",
				TempatLahir:  "Surabaya",
				TanggalLahir: "2002-05-10",
				Alamat:       "Jl. Merdeka No. 10",
			},
			wantValid: true,
		},
		{
			name: "nis nol dan tanggal salah",
			input: Siswa{
				NIS:          0,
				Nama:         "Budi",
				TempatLahir:  "Surabaya",
				TanggalLahir: "10-05-2002",
				Alamat:       "Jl. Merdeka",
			},
			wantValid: false,
		},
	}

	for _, tc := range cases {
		t.Run(tc.name, func(t *testing.T) {
			in := tc.input
			errs := sanitizeSiswa(&in)
			gotValid := len(errs) == 0
			if gotValid != tc.wantValid {
				t.Fatalf("gotValid=%v, want=%v, errs=%v", gotValid, tc.wantValid, errs)
			}
		})
	}
}

func TestCreateSiswa_ValidationError(t *testing.T) {
	app := &application{
		logger: slog.New(slog.NewTextHandler(io.Discard, nil)),
	}

	body := `{"nis":0,"nama":"","tempat_lahir":"Ngawi","tanggal_lahir":"invalid","alamat":""}`
	req := httptest.NewRequest(http.MethodPost, "/api/siswa", strings.NewReader(body))
	req.Header.Set("Content-Type", "application/json")
	rec := httptest.NewRecorder()

	app.routes().ServeHTTP(rec, req)

	if rec.Code != http.StatusBadRequest {
		t.Fatalf("mau status 400, dapat %d (%s)", rec.Code, rec.Body.String())
	}

	var resp APIResponse
	if err := json.Unmarshal(rec.Body.Bytes(), &resp); err != nil {
		t.Fatalf("gagal decode response: %v", err)
	}
	if resp.Success {
		t.Fatalf("mau success=false")
	}
	if resp.Errors["nis"] == "" || resp.Errors["tanggal_lahir"] == "" {
		t.Fatalf("field errors tidak lengkap: %+v", resp.Errors)
	}
}
```

Jalankan test:

```bash
go test -v ./...
```

> Untuk materi unit test yang lebih lengkap—mencakup validasi `Guru` & `Mapel`, helper JSON, middleware CORS, handler HTTP, mocking `*sql.DB` dengan `go-sqlmock`, coverage, serta integration test opsional—lanjut ke [Bab 07a — Panduan Lengkap Unit Test](07a-panduan-unit-test.md).

---

## 7.2 Verifikasi Kontrak dengan `curl`

Setelah server berjalan di `http://localhost:5000`, uji seluruh poin dari **Checklist Verifikasi Backend** di [[Kontrak REST API - Web-CRUD#6. Checklist Verifikasi Backend (Test Skenario)]]:

### 1. Dashboard (`200 OK`)

```bash
curl -s http://localhost:5000/api/dashboard
```

### 2. List Siswa, Guru, Mapel (`200 OK`)

```bash
curl -s http://localhost:5000/api/siswa
curl -s http://localhost:5000/api/guru
curl -s http://localhost:5000/api/mapel
```

Pastikan `GET /api/mapel` menampilkan `guru_nama` dan `total_menit` (`jumlah_jam * 45`).

### 3. Validasi Gagal (`400 Bad Request`)

```bash
curl -i -s -X POST http://localhost:5000/api/siswa \
  -H 'Content-Type: application/json' \
  -d '{"nis":0,"nama":"","tempat_lahir":"","tanggal_lahir":"2002-99-99","alamat":""}'

curl -i -s -X POST http://localhost:5000/api/mapel \
  -H 'Content-Type: application/json' \
  -d '{"nama_pel":"Kimia","jumlah_jam":0,"guru_nip":"n201","ruangan":"Lab"}'
```

### 4. Create Siswa & Uji Duplikat PK (`201 Created` lalu `409 Conflict`)

```bash
# Pertama: 201 Created
curl -i -s -X POST http://localhost:5000/api/siswa \
  -H 'Content-Type: application/json' \
  -d '{"nis":104,"nama":"Budi Santoso","tempat_lahir":"Surabaya","tanggal_lahir":"2002-05-10","alamat":"Jl. Merdeka No. 10"}'

# Kedua dengan NIS sama: 409 Conflict
curl -i -s -X POST http://localhost:5000/api/siswa \
  -H 'Content-Type: application/json' \
  -d '{"nis":104,"nama":"Budi Duplikat","tempat_lahir":"Surabaya","tanggal_lahir":"2002-05-10","alamat":"Surabaya"}'
```

### 5. Detail, Update, & Delete Siswa + Uji `404 Not Found`

```bash
# Detail: 200 OK
curl -s http://localhost:5000/api/siswa/104

# Update: 200 OK
curl -i -s -X PUT http://localhost:5000/api/siswa/104 \
  -H 'Content-Type: application/json' \
  -d '{"nis":104,"nama":"Budi Updated","tempat_lahir":"Surabaya","tanggal_lahir":"2002-05-10","alamat":"Jl. Merdeka No. 20"}'

# Delete: 200 OK (data: null)
curl -i -s -X DELETE http://localhost:5000/api/siswa/104

# Akses ulang setelah dihapus: 404 Not Found
curl -i -s http://localhost:5000/api/siswa/104
```

### 6. Uji Foreign Key Mapel (`409 Conflict`)

```bash
curl -i -s -X POST http://localhost:5000/api/mapel \
  -H 'Content-Type: application/json' \
  -d '{"nama_pel":"Fisika Dasar","jumlah_jam":3,"guru_nip":"tidak_ada","ruangan":"Lab Fisika"}'
```

### 7. Uji Cascade Update & Cascade Delete Guru → Mapel

```bash
# Buat guru uji + mapel uji
curl -s -X POST http://localhost:5000/api/guru \
  -H 'Content-Type: application/json' \
  -d '{"nip":"n901","nama":"Guru Uji","tanggal_lahir":"1980-01-01","alamat":"Solo"}'

curl -s -X POST http://localhost:5000/api/mapel \
  -H 'Content-Type: application/json' \
  -d '{"nama_pel":"Ekonomi","jumlah_jam":2,"guru_nip":"n901","ruangan":"R.101"}'

# Ubah NIP n901 -> n902 (mapel.guru_nip ikut menjadi n902)
curl -s -X PUT http://localhost:5000/api/guru/n901 \
  -H 'Content-Type: application/json' \
  -d '{"nip":"n902","nama":"Guru Uji","tanggal_lahir":"1980-01-01","alamat":"Solo"}'
curl -s http://localhost:5000/api/mapel

# Hapus guru n902 (mapel Ekonomi ikut terhapus otomatis)
curl -s -X DELETE http://localhost:5000/api/guru/n902
curl -s http://localhost:5000/api/mapel
```

---

## 7.3 Menyambungkan ke Frontend Vue 3 (Vite Proxy)

Karena server Go berjalan default di port `:5000` (sama seperti Flask), frontend Vue di `frontend/vite.config.js` cukup mengarahkan proxy `/api` ke `http://127.0.0.1:5000`:

```js
// frontend/vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  server: {
    proxy: {
      '/api': {
        target: 'http://127.0.0.1:5000',
        changeOrigin: true,
      },
    },
  },
})
```

Jika Anda menjalankan backend Go di port lain (misal `HTTP_ADDR=:8080`), ubah `target` pada proxy Vite menjadi `http://127.0.0.1:8080` atau arahkan `baseURL` Axios ke `http://localhost:8080/api` (middleware `withCORS` di Bab 03 sudah mengizinkannya).

---

[← Bab sebelumnya](06-crud-mapel-dan-dashboard.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya: Panduan Lengkap Unit Test →](07a-panduan-unit-test.md)
