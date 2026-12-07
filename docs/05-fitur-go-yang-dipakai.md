# Bab 05 — Fitur Go yang Dipakai untuk Menegakkan Modul

[← Bab sebelumnya](04-komunikasi-antar-modul.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya →](06-boundary-data-dan-persistensi.md)

Go tidak memiliki kata kunci khusus untuk "modul", tetapi beberapa fitur bahasanya justru
sangat pas untuk membangun batas modul. Bab ini merangkumnya.

## 5.1 Package sebagai unit modul

Di Go, unit kompilasi dan enkapsulasi terkecil adalah **package**. Semua file `.go` dalam satu
folder dengan `package` yang sama adalah satu package.

Konsekuensi untuk arsitektur:

- Satu modul domain = satu package (atau satu subtree package).
- Nama package menjadi bagian dari identitas modul.
- Yang diekspor (huruf kapital) adalah permukaan publik modul.

## 5.2 Enkapsulasi lewat huruf kapital

```go
package user

type User struct {          // diekspor: bisa dipakai modul lain
    ID   string
    Name string
}

type repository interface { // TIDAK diekspor: detail internal
    FindByID(ctx context.Context, id string) (*User, error)
}
```

Aturan sederhana: **ekspor sesedikit mungkin**. Setiap simbol yang diekspor adalah janji
kompatibilitas yang harus dijaga.

## 5.3 `internal/` — enkapsulasi tingkat package

Ini fitur paling penting untuk modular monolith. Package di bawah `internal/` hanya bisa
diimpor dari dalam subtree induknya.

```text
example/
├── cmd/api/main.go          # boleh impor example/internal/...
└── internal/
    ├── user/
    └── order/
```

```go
// boleh, karena masih di dalam module yang sama dan subtree internal
import "example/internal/user"
```

Dari module lain:

```go
// GAGAL: use of internal package example/internal/user not allowed
import "example/internal/user"
```

Manfaat: kode aplikasi tidak bisa "dikonsumsi" sembarangan oleh pihak luar, sehingga Anda
bebas merefaktor internal tanpa takut merusak konsumen eksternal.

## 5.4 Interface implicit

Go tidak punya kata kunci `implements`. Sebuah tipe memenuhi interface **secara otomatis**
bila memiliki method dengan signature yang cocok.

```go
type UserReader interface {
    UserExists(ctx context.Context, userID string) (bool, error)
}

// *user.Service otomatis memenuhi UserReader tanpa deklarasi apa pun.
```

Implikasi arsitektur:

- Konsumen bisa mendefinisikan interface kecil sesuai kebutuhannya.
- Tidak ada ketergantungan compile-time antara konsumen dan penyedia selain kesepakatan method.
- Memudahkan penggantian implementasi (mock, in-memory, Postgres).

## 5.5 Go Modules (`go.mod`)

`go.mod` mendefinisikan **module** (kumpulan package). Ini menentukan root import path.

```go
// example/go.mod
module example

go 1.22

require github.com/jackc/pgx/v5 v5.5.5
```

Satu module = satu batas `internal/` dan satu root import. Anda juga bisa memakai
**multi-module** (beberapa `go.mod`) untuk memisahkan modul secara fisik, tetapi untuk
modular monolith biasanya satu module sudah cukup dan lebih sederhana.

## 5.6 Dependency Injection manual

Go menganut "clear is better than clever". Dependency injection cukup dilakukan dengan
mengoper objek ke constructor.

```go
type Service struct {
    repo  Repository
    users UserReader
}

func NewService(repo Repository, users UserReader) *Service {
    return &Service{repo: repo, users: users}
}
```

Tidak perlu framework DI. Keuntungannya: ketergantungan terlihat eksplisit, mudah dibaca,
dan tidak ada "magic".

## 5.7 Context untuk pembatalan & timeout

`context.Context` dibawa melewati batas modul sebagai parameter pertama. Ini penting agar
operasi lintas modul bisa dibatalkan dan dibatasi waktunya.

```go
func (s *Service) Create(ctx context.Context, userID string, amount int64) (*Order, error) {
    ok, err := s.users.UserExists(ctx, userID)
    // ...
}
```

## 5.8 Error wrapping

Gunakan `errors.Is` / `errors.As` agar modul bisa memeriksa error tanpa bergantung pada
implementasi spesifik.

```go
var ErrNotFound = errors.New("not found")

// di repository
return nil, fmt.Errorf("user %s: %w", id, ErrNotFound)

// di konsumen
if errors.Is(err, user.ErrNotFound) { /* ... */ }
```

> Catatan: error yang diekspor (`ErrNotFound`) menjadi bagian dari kontrak publik modul.
> Jaga jumlahnya tetap kecil dan stabil.

## 5.9 Testing bawaan

Go punya `testing` di standard library. Karena interface implicit, mock bisa ditulis manual
tanpa library tambahan.

```go
type fakeUserReader struct{ exists bool }

func (f fakeUserReader) UserExists(context.Context, string) (bool, error) {
    return f.exists, nil
}
```

Detail ada di [Bab 07](07-testing.md).

## 5.10 Ringkasan fitur → manfaat arsitektur

| Fitur Go | Manfaat untuk modular monolith |
|---|---|
| Package | Unit modul & enkapsulasi |
| Huruf kapital | Permukaan publik terkontrol |
| `internal/` | Batas yang dipaksa compiler |
| Interface implicit | Kontrak milik konsumen, mudah di-mock |
| `go.mod` | Root import & batas module |
| DI manual | Ketergantungan eksplisit |
| `context` | Pembatalan/timeout lintas modul |
| `errors.Is/As` | Error lintas modul tanpa coupling |
| `testing` | Test tanpa framework |

---

[← Bab sebelumnya](04-komunikasi-antar-modul.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya: Boundary Data & Persistensi →](06-boundary-data-dan-persistensi.md)
