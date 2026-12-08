# Bab 01 — Setup & Struktur Project

[← Cheatsheet Go](00-cheatsheet-golang.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya →](02-koneksi-database-postgresql.md)

Bab ini menyiapkan fondasi project `sekolah-api` dengan pendekatan **paling sederhana di Go**: satu `package main` yang dipecah ke beberapa file berdasarkan tanggung jawabnya, memakai router bawaan **Go 1.22+**.

---

## 1.1 Inisialisasi Go Module

Buat folder project baru lalu jalankan `go mod init`:

```bash
mkdir sekolah-api
cd sekolah-api
go mod init sekolah-api
```

Perintah tersebut menghasilkan file `go.mod`:

```go
// sekolah-api/go.mod
module sekolah-api

go 1.22
```

> Bila Anda belum terbiasa dengan perintah dasar `go run`, `go build`, atau `go vet`, lihat [Bab 00 — Cheatsheet Go CRUD](00-cheatsheet-golang.md).

---

## 1.2 Kenapa `package main` Multi-File?

Untuk belajar CRUD dasar, membagi kode ke banyak folder (`handlers/`, `services/`, `repositories/`) sering justru membingungkan di awal. Di Go, semua file `.go` dalam satu folder dengan deklarasi `package main` di baris teratas otomatis tergabung menjadi satu package:

- Tidak perlu bolak-balik mengurus `import` antar package internal.
- Struct, helper, dan method bisa langsung dipanggil antar file di folder yang sama.
- Tetap rapi karena dipisahkan per file sesuai fungsinya.

Struktur akhir project `sekolah-api`:

```text
sekolah-api/
├── go.mod
├── go.sum
├── docker-compose.yml   # PostgreSQL untuk development lokal
├── schema.sql           # skema tabel sekolah untuk PostgreSQL
├── main.go              # entry point, env config, wiring route & server
├── db.go                # koneksi PostgreSQL & helper deteksi error SQLSTATE
├── models.go            # struct model, payload request, & fungsi validasi
├── response.go          # helper JSON envelope & decode request body
├── middleware.go        # middleware CORS & logging HTTP
├── dashboard.go         # handler GET /api/dashboard
├── siswa.go             # handler CRUD /api/siswa
├── guru.go              # handler CRUD /api/guru
├── mapel.go             # handler CRUD /api/mapel
└── siswa_test.go        # contoh unit test handler dengan httptest
```

---

## 1.3 Routing Go 1.22+ (`net/http`)

Sejak **Go 1.22**, `http.ServeMux` bawaan sudah mendukung **HTTP method** dan **path parameter** langsung di pola route tanpa router pihak ketiga:

```go
mux.HandleFunc("GET /api/siswa", app.listSiswa)
mux.HandleFunc("GET /api/siswa/{nis}", app.getSiswa)
mux.HandleFunc("POST /api/siswa", app.createSiswa)
mux.HandleFunc("PUT /api/siswa/{nis}", app.updateSiswa)
mux.HandleFunc("DELETE /api/siswa/{nis}", app.deleteSiswa)
```

Di dalam handler, nilai `{nis}` diambil langsung dengan:

```go
nisStr := r.PathValue("nis")
```

Perhatikan aturan dari [[Kontrak REST API - Web-CRUD]]: semua route didefinisikan **tanpa trailing slash** (`/api/siswa`, bukan `/api/siswa/`).

---

## 1.4 Struct `application` sebagai Penampung Dependensi

Agar handler tidak bergantung pada variabel global `db`, kita bungkus `*sql.DB` dan `*slog.Logger` ke dalam satu struct `application` lalu jadikan handler sebagai method-nya:

```go
type application struct {
	db     *sql.DB
	logger *slog.Logger
}
```

Keuntungannya:
1. Handler mudah diuji (test bisa membuat `application` sendiri).
2. Alur dependensi jelas saat dilihat di `main.go`.

---

## 1.5 Entry Point Awal (`main.go`)

Berikut kerangka `main.go` yang membaca konfigurasi dari environment variable (`DB_DSN` dan `HTTP_ADDR`), membuka koneksi database, mendaftarkan seluruh route kontrak API, dan menjalankan HTTP server dengan timeout aman:

```go
// sekolah-api/main.go
package main

import (
	"context"
	"database/sql"
	"log/slog"
	"net/http"
	"os"
	"time"
)

type application struct {
	db     *sql.DB
	logger *slog.Logger
}

func main() {
	dsn := getEnv("DB_DSN", "postgres://app:app@127.0.0.1:5432/sekolah?sslmode=disable")
	addr := getEnv("HTTP_ADDR", ":5000")

	logger := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelInfo,
	}))

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	db, err := connectDB(ctx, dsn)
	if err != nil {
		logger.Error("gagal terhubung ke PostgreSQL", "error", err)
		os.Exit(1)
	}
	defer db.Close()

	app := &application{
		db:     db,
		logger: logger,
	}

	mux := app.routes()

	srv := &http.Server{
		Addr:              addr,
		Handler:           withLogging(logger, withCORS(mux)),
		ReadHeaderTimeout: 5 * time.Second,
	}

	logger.Info("server berjalan", "addr", addr)
	if err := srv.ListenAndServe(); err != nil {
		logger.Error("server berhenti", "error", err)
		os.Exit(1)
	}
}

func (app *application) routes() *http.ServeMux {
	mux := http.NewServeMux()

	// Dashboard
	mux.HandleFunc("GET /api/dashboard", app.getDashboard)

	// Siswa
	mux.HandleFunc("GET /api/siswa", app.listSiswa)
	mux.HandleFunc("GET /api/siswa/{nis}", app.getSiswa)
	mux.HandleFunc("POST /api/siswa", app.createSiswa)
	mux.HandleFunc("PUT /api/siswa/{nis}", app.updateSiswa)
	mux.HandleFunc("DELETE /api/siswa/{nis}", app.deleteSiswa)

	// Guru
	mux.HandleFunc("GET /api/guru", app.listGuru)
	mux.HandleFunc("GET /api/guru/{nip}", app.getGuru)
	mux.HandleFunc("POST /api/guru", app.createGuru)
	mux.HandleFunc("PUT /api/guru/{nip}", app.updateGuru)
	mux.HandleFunc("DELETE /api/guru/{nip}", app.deleteGuru)

	// Mata Pelajaran
	mux.HandleFunc("GET /api/mapel", app.listMapel)
	mux.HandleFunc("GET /api/mapel/{id}", app.getMapel)
	mux.HandleFunc("POST /api/mapel", app.createMapel)
	mux.HandleFunc("PUT /api/mapel/{id}", app.updateMapel)
	mux.HandleFunc("DELETE /api/mapel/{id}", app.deleteMapel)

	return mux
}

func getEnv(key, fallback string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return fallback
}
```

> Port default diset ke `:5000` agar selaras dengan contoh base path di [[Kontrak REST API - Web-CRUD]]. Anda bisa mengubahnya lewat environment variable `HTTP_ADDR=:8080`.

---

## 1.6 Rangkuman

- Gunakan `package main` multi-file agar fokus belajar ada pada alur HTTP, validasi, dan SQL.
- Manfaatkan `http.ServeMux` Go 1.22+ untuk routing method + path parameter tanpa framework tambahan.
- Bungkus dependensi ke struct `application` agar handler tetap rapi dan mudah dites.

---

[← Kembali ke daftar isi](README.md) · [Bab berikutnya: Koneksi Database PostgreSQL →](02-koneksi-database-postgresql.md)
