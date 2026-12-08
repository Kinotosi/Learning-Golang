# Bab 08 — Project Lengkap & Langkah Lanjut ke Modular Monolith

[← Bab sebelumnya](07a-panduan-unit-test.md) · [Kembali ke daftar isi](README.md)

Bab ini merangkum seluruh file project `sekolah-api` secara utuh agar mudah disalin, dijalankan, dan dijadikan pembanding saat Anda melangkah ke arsitektur **Modular Monolith**.

---

## 8.1 Struktur Lengkap

```text
sekolah-api/
├── go.mod
├── docker-compose.yml
├── schema.sql           # skema PostgreSQL adaptasi dari sekolah.sql
├── main.go
├── db.go
├── models.go
├── response.go
├── middleware.go
├── dashboard.go
├── siswa.go
├── guru.go
├── mapel.go
└── siswa_test.go
```

---

## 8.2 Ringkasan Semua File

- **`go.mod`**: `module sekolah-api`, `go 1.22`, dependensi `github.com/jackc/pgx/v5`.
- **`docker-compose.yml` & `schema.sql`**: container `postgres:16-alpine` dengan database `sekolah` dan mount `./schema.sql` (Bab 02; tersedia juga opsi MongoDB di Bab 02 bagian 2.5).
- **`main.go`**: membaca `DB_DSN` & `HTTP_ADDR`, koneksi DB, mendaftarkan 16 route `/api/*` di `http.ServeMux`, membungkus `withLogging` + `withCORS` (Bab 01).
- **`db.go`**: `connectDB` + pool + `isPGError` untuk SQLSTATE `"23505"` & `"23503"` (Bab 02).
- **`response.go`**: `APIResponse`, `apiResponseNullData`, `writeSuccess`, `writeError`, `writeValidationError`, `decodeJSON` (Bab 03).
- **`middleware.go`**: `withCORS` dan `withLogging` (Bab 03).
- **`models.go`**: struct `DashboardData`, `Siswa`, `Guru`, `Mapel`, `mapelInput`, serta fungsi `sanitizeSiswa`, `sanitizeGuru`, `sanitizeMapel` (Bab 03).
- **`siswa.go`**: `listSiswa`, `getSiswa`, `createSiswa`, `updateSiswa`, `deleteSiswa` (Bab 04).
- **`guru.go`**: `listGuru`, `getGuru`, `createGuru`, `updateGuru`, `deleteGuru` (Bab 05).
- **`mapel.go`**: `findMapelByID`, `listMapel`, `getMapel`, `createMapel`, `updateMapel`, `deleteMapel` (Bab 06).
- **`dashboard.go`**: `getDashboard` (Bab 06).
- **`siswa_test.go`**: unit test `TestSanitizeSiswa` dan `TestCreateSiswa_ValidationError` (Bab 07; lihat juga panduan unit test lengkap untuk seluruh resource, middleware, dan `go-sqlmock` di [Bab 07a](07a-panduan-unit-test.md)).

---

## 8.3 Langkah Menjalankan dari Nol

```bash
# 1. Buat folder & masuk ke dalamnya
mkdir sekolah-api && cd sekolah-api

# 2. Inisialisasi module dan pasang driver PostgreSQL
go mod init sekolah-api
go get github.com/jackc/pgx/v5

# 3. Buat docker-compose.yml dan schema.sql (Bab 02), lalu nyalakan PostgreSQL
docker compose up -d

# 4. Pastikan semua file .go (Bab 01 - Bab 07) sudah dibuat, lalu rapikan dependensi
go mod tidy

# 5. Jalankan unit test dan vet
go vet ./...
go test -v ./...

# 6. Jalankan server API (default di :5000)
go run .
```

Jika database PostgreSQL Anda memakai user, password, atau host berbeda, jalankan dengan environment variable `DB_DSN`:

```bash
DB_DSN="postgres://user:secret@127.0.0.1:5432/sekolah?sslmode=disable" go run .
```

---

## 8.4 Kapan Struktur Ini Mulai Terasa Sempit?

Pendekatan `package main` multi-file sangat bagus untuk belajar dan API kecil (3–5 tabel). Namun, saat aplikasi berkembang, Anda akan mulai merasakan keterbatasannya:

1. **Semua file berbagi satu namespace**: fungsi dari `siswa.go` bisa langsung memanggil query atau helper milik `guru.go` tanpa batas yang jelas.
2. **Handler tercampur dengan SQL**: logika validasi, aturan bisnis, dan query PostgreSQL berada di satu fungsi yang sama (`createMapel`, `updateSiswa`), sehingga sulit menulis unit test tanpa database nyata.
3. **Sulit dipecah atau dikerjakan tim**: banyak developer menyentuh folder & simbol yang sama.

---

## 8.5 Langkah Lanjut ke Modular Monolith (`../docs/`)

Setelah Anda nyaman membuat REST API CRUD di atas, langkah alaminya adalah membandingkannya dengan arsitektur **Modular Monolith** di folder [docs/](../docs/01-konsep-dasar.md):

1. **Pahami konsep & batas modul**: baca [Bab 01 — Konsep Dasar](../docs/01-konsep-dasar.md) dan [Bab 02 — Prinsip Desain](../docs/02-prinsip-desain.md).
2. **Terapkan struktur per-domain**: pecah `sekolah-api` menjadi `cmd/api/main.go`, `internal/siswa/`, `internal/guru/`, `internal/mapel/`, dan `internal/shared/` seperti pada [Bab 03 — Struktur Project](../docs/03-struktur-project.md).
3. **Ganti `JOIN guru` di modul `mapel` dengan interface konsumen**: misalnya `mapel` mendefinisikan interface `GuruReader` sendiri untuk memvalidasi `guru_nip` dan mengambil `guru_nama` tanpa mengimpor internal modul `guru` (lihat [Bab 04](../docs/04-komunikasi-antar-modul.md) dan [Bab 06](../docs/06-boundary-data-dan-persistensi.md)).
4. **Tambahkan unit test berbasis fake interface**: seperti di [Bab 07 — Testing](../docs/07-testing.md), sehingga logika bisnis bisa dites penuh tanpa koneksi PostgreSQL.

---

[← Bab sebelumnya](07a-panduan-unit-test.md) · [Kembali ke daftar isi](README.md)
