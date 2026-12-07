# Bab 03 — Struktur Project

[← Bab sebelumnya](02-prinsip-desain.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya →](04-komunikasi-antar-modul.md)

Bab ini menjelaskan layout folder yang umum dipakai untuk modular monolith di Go dan alasan
di balik setiap pilihan.

## 3.1 Gambaran struktur

```text
example/
├── go.mod
├── go.sum
├── Makefile
├── docker-compose.yml
├── migrations/                 # migrasi SQL, dipisah per modul
│   ├── 0001_user.up.sql
│   ├── 0001_user.down.sql
│   ├── 0002_order.up.sql
│   └── 0002_order.down.sql
├── cmd/
│   └── api/
│       └── main.go             # composition root
└── internal/
    ├── user/                   # modul domain: user
    │   ├── user.go             # domain model + error domain
    │   ├── repository.go       # interface repository
    │   ├── postgres.go         # implementasi Postgres
    │   ├── service.go          # aturan bisnis
    │   └── handler.go          # HTTP handler
    ├── order/                  # modul domain: order
    │   ├── order.go
    │   ├── repository.go
    │   ├── postgres.go
    │   ├── service.go
    │   └── handler.go
    └── shared/                 # kernel bersama, tanpa tahu domain
        ├── database/
        │   └── postgres.go
        ├── apperror/
        │   └── error.go
        ├── logger/
        │   └── logger.go
        └── httpx/
            └── respond.go
```

## 3.2 `cmd/` — composition root

Folder `cmd/` berisi entry point aplikasi. Di sinilah **satu-satunya tempat** yang boleh
mengimpor semua modul sekaligus untuk merakit dependency.

```go
// example/cmd/api/main.go
package main

func main() {
    db := database.MustConnect(cfg.DatabaseURL)

    // rakit modul user
    userRepo := user.NewPostgresRepository(db)
    userSvc := user.NewService(userRepo)
    userHandler := user.NewHandler(userSvc)

    // rakit modul order, menyuntikkan userSvc sebagai UserReader
    orderRepo := order.NewPostgresRepository(db)
    orderSvc := order.NewService(orderRepo, userSvc)
    orderHandler := order.NewHandler(orderSvc)

    // daftarkan route, jalankan server...
}
```

Kenapa terpisah dari modul? Agar modul tidak perlu tahu modul lain. `order` cukup menerima
sebuah `UserReader`; `main.go` yang memutuskan objek nyatanya. Pola ini disebut
**dependency injection manual** dan sangat idiomatis di Go.

Manfaat `cmd/`:

- Mudah menambah binary lain (mis. `cmd/worker`, `cmd/migrate`) tanpa mengubah modul.
- Wiring terpusat sehingga mudah dilihat alur ketergantungannya.

## 3.3 `internal/` — enkapsulasi yang dipaksa compiler

Go punya aturan istimewa: package yang berada di bawah direktori bernama `internal/`
**hanya boleh diimpor oleh package yang berada dalam subtree induk `internal/` tersebut**.

Contoh:

```text
module github.com/kamu/app

app/internal/user/...        # hanya bisa diimpor oleh package di dalam app/...
app/internal/order/...
```

Konsekuensi:

- Kode di `internal/` tidak bisa diimpor dari module lain (di luar `app`).
- Ini mencegah orang luar "mencuri" internal modul Anda.
- Bersifat **dipaksa oleh compiler**, bukan sekadar konvensi.

Karena itu, taruh semua kode aplikasi di `internal/`. Folder di luar `internal/` hanya untuk
hal yang memang ingin dibagikan ke module lain (jarang dibutuhkan).

## 3.4 `internal/<modul>/` — isi satu modul

Setiap modul biasanya berisi file berikut:

| File | Tanggung jawab |
|---|---|
| `user.go` / `order.go` | Model domain (struct entitas), error domain, validasi dasar |
| `repository.go` | Interface repository (kontrak penyimpanan) |
| `postgres.go` | Implementasi interface repository dengan PostgreSQL |
| `service.go` | Aturan bisnis (use case), orkestrasi repository |
| `handler.go` | Adaptor HTTP: decode request, panggil service, encode response |

Pemisahan ini membuat:

- Domain & aturan bisnis tidak tergantung pada HTTP atau SQL.
- Implementasi penyimpanan bisa diganti (Postgres → in-memory untuk test).

> Catatan: untuk modul kecil, memisahkan file tidak wajib. Yang wajib adalah **batas modulnya**.
> Pemisahan file di atas adalah default yang wajar, bukan aturan mati.

## 3.5 `internal/shared/` — kernel bersama

`shared/` berisi utilitas yang dipakai banyak modul, tetapi **tidak tahu domain apa pun**:

- `database/`: koneksi & pool PostgreSQL.
- `apperror/`: tipe error aplikasi + mapping ke HTTP status.
- `logger/`: pembungkus logging.
- `httpx/`: helper menulis respons JSON.

Aturan penting untuk `shared/`:

- **Tidak boleh mengimpor** modul domain (`user`, `order`).
- Hanya berisi hal generik, bukan aturan bisnis.
- Jangan biarkan `shared/` menjadi "god package" berisi segalanya.

## 3.6 `migrations/` — milik data

Migrasi SQL disimpan terpisah dan diberi prefix nomor + nama modul agar terlihat jelas
modul mana yang memiliki skema tersebut:

```text
0001_user.up.sql     # tabel users milik modul user
0002_order.up.sql    # tabel orders milik modul order
```

Detail pola migrasi dibahas di [Bab 06](06-boundary-data-dan-persistensi.md).

## 3.7 Kenapa bukan struktur per-layer?

Struktur alternatif yang sering muncul:

```text
internal/
├── handler/     # semua handler dari semua domain
├── service/     # semua service dari semua domain
├── repository/  # semua repository dari semua domain
└── model/       # semua model
```

Masalahnya: untuk mengubah satu fitur, Anda menyentuh 4 folder berbeda. Batas domain tidak
terlihat, dan tidak ada yang mencegah `handler/order.go` memanggil `repository/user.go`
secara langsung. Struktur per-domain (seperti di 3.1) membuat dampak perubahan terkurung.

## 3.8 Rangkuman

- `cmd/` = composition root, satu-satunya tempat wiring.
- `internal/` = kode aplikasi yang dipaksa tidak bisa diimpor dari luar.
- `internal/<modul>/` = satu domain lengkap dengan semua lapisannya.
- `internal/shared/` = kernel generik tanpa domain.
- `migrations/` = skema per modul.

---

[← Bab sebelumnya](02-prinsip-desain.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya: Komunikasi Antar Modul →](04-komunikasi-antar-modul.md)
