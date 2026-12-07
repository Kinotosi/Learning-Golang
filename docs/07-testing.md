# Bab 07 — Testing

[← Bab sebelumnya](06-boundary-data-dan-persistensi.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya →](08-menjaga-boundary.md)

Boundary modul yang baik membuat testing lebih mudah: setiap modul bisa diuji sendiri, dan
ketergantungan antar modul bisa diganti dengan mock. Bab ini membahas strateginya.

## 7.1 Piramida test

```text
        ┌───────────────┐
        │   Contract    │  sedikit, mahal, antar modul
        ├───────────────┤
        │  Integration  │  sedang, butuh DB
        ├───────────────┤
        │     Unit      │  banyak, cepat, murni
        └───────────────┘
```

- **Unit test**: menguji logika satu modul tanpa DB/HTTP. Cepat dan paling banyak.
- **Integration test**: menguji repository terhadap PostgreSQL nyata.
- **Contract test**: memastikan kontrak antar modul tetap dipenuhi.

## 7.2 Unit test service dengan mock interface

Karena interface didefinisikan di konsumen, mock mudah dibuat manual.

```go
// example/internal/order/service_test.go
package order

import (
    "context"
    "errors"
    "testing"
)

type fakeRepo struct {
    saved *Order
    err   error
}

func (f *fakeRepo) Save(_ context.Context, o *Order) error {
    f.saved = o
    return f.err
}
func (f *fakeRepo) FindByID(context.Context, string) (*Order, error) { return nil, ErrNotFound }
func (f *fakeRepo) ListByUser(context.Context, string) ([]Order, error) { return nil, nil }

type fakeUserReader struct {
    exists bool
    err    error
}

func (f fakeUserReader) UserExists(context.Context, string) (bool, error) {
    return f.exists, f.err
}

func TestService_Create_UserNotFound(t *testing.T) {
    svc := NewService(&fakeRepo{}, fakeUserReader{exists: false})

    _, err := svc.Create(context.Background(), "u-1", 100)
    if !errors.Is(err, ErrUserNotFound) {
        t.Fatalf("mau ErrUserNotFound, dapat %v", err)
    }
}

func TestService_Create_Success(t *testing.T) {
    repo := &fakeRepo{}
    svc := NewService(repo, fakeUserReader{exists: true})

    o, err := svc.Create(context.Background(), "u-1", 100)
    if err != nil {
        t.Fatalf("tak mau error, dapat %v", err)
    }
    if repo.saved == nil || repo.saved.Amount != 100 {
        t.Fatalf("order tidak tersimpan dengan benar")
    }
    _ = o
}
```

Poin penting: test `order` **tidak mengimpor** package `user`. Ia memakai `fakeUserReader`
miliknya sendiri. Ini bukti boundary bekerja.

## 7.3 Test handler HTTP

Gunakan `httptest` dari standard library.

```go
// example/internal/order/handler_test.go
package order

import (
    "context"
    "net/http"
    "net/http/httptest"
    "strings"
    "testing"
)

func TestHandler_Create(t *testing.T) {
    svc := NewService(&fakeRepo{}, fakeUserReader{exists: true})
    h := NewHandler(svc)

    body := `{"user_id":"u-1","amount":100}`
    req := httptest.NewRequest(http.MethodPost, "/orders", strings.NewReader(body))
    rec := httptest.NewRecorder()

    h.Create(rec, req)

    if rec.Code != http.StatusCreated {
        t.Fatalf("mau 201, dapat %d (%s)", rec.Code, rec.Body.String())
    }
}
```

## 7.4 Integration test repository

Repository perlu diuji terhadap PostgreSQL nyata karena berisi SQL. Jalankan dengan build
tag agar tidak ikut test biasa.

```go
// example/internal/order/postgres_integration_test.go
//go:build integration

package order

import (
    "context"
    "database/sql"
    "os"
    "testing"
    "time"
)

func TestPostgresRepository_SaveAndFind(t *testing.T) {
    dsn := os.Getenv("TEST_DATABASE_URL")
    if dsn == "" {
        t.Skip("TEST_DATABASE_URL tidak diset")
    }
    db, err := sql.Open("pgx", dsn)
    if err != nil {
        t.Fatal(err)
    }
    defer db.Close()

    repo := NewPostgresRepository(db)
    o := &Order{
        ID:        "o-test-1",
        UserID:    "u-test-1",
        Amount:    100,
        Status:    "created",
        CreatedAt: time.Now(),
    }
    if err := repo.Save(context.Background(), o); err != nil {
        t.Fatalf("save: %v", err)
    }
    got, err := repo.FindByID(context.Background(), o.ID)
    if err != nil {
        t.Fatalf("find: %v", err)
    }
    if got.Amount != 100 {
        t.Fatalf("amount tak cocok")
    }
}
```

Menjalankan:

```bash
TEST_DATABASE_URL="postgres://app:app@localhost:5432/app?sslmode=disable" \
  go test -tags=integration ./...
```

## 7.5 Contract test antar modul

Contract test memverifikasi bahwa implementasi penyedia benar-benar memenuhi kontrak yang
diharapkan konsumen. Karena interface implicit, mudah terjadi "hampir cocok" tapi tidak.

```go
// example/internal/order/contract_test.go
package order_test

import (
    "context"
    "testing"

    "example/internal/order"
    "example/internal/user"
)

// Memastikan *user.Service memenuhi order.UserReader.
func TestUserService_ImplementsOrderUserReader(t *testing.T) {
    var _ order.UserReader = (*user.Service)(nil)
}
```

Baris `var _ order.UserReader = (*user.Service)(nil)` adalah pemeriksaan compile-time:
jika signature tidak cocok, build gagal. Ini pola yang sangat berguna di Go.

> Catatan: file ini berada di package `order_test` dan mengimpor `user`, sehingga ia boleh
> menjadi tempat "menjembatani" kedua modul — biasanya diletakkan di test, bukan produksi.

## 7.6 Test double: kapan apa

| Jenis | Kapan dipakai |
|---|---|
| Fake (implementasi sederhana) | Default untuk unit test service |
| Stub (balasan tetap) | Saat butuh nilai spesifik |
| Mock (verifikasi pemanggilan) | Saat urutan/interaksi penting |
| Spy (merekam pemanggilan) | Saat ingin memeriksa apa yang dipanggil |

Di Go, "fake" manual sudah cukup untuk sebagian besar kasus; tidak wajib pakai library.

## 7.7 Menjalankan test

```bash
# unit test saja (cepat)
go test ./...

# dengan race detector
go test -race ./...

# integration
go test -tags=integration ./...

# coverage
go test -coverprofile=cover.out ./...
go tool cover -html=cover.out
```

## 7.8 Rangkuman

- Boundary bagus → test per modul tanpa menyeret modul lain.
- Unit test pakai fake interface; repository diuji lewat integration test.
- Contract test (`var _ Interface = (*Impl)(nil)`) menjaga kesepakatan antar modul.
- Integration test dipisah dengan build tag.

---

[← Bab sebelumnya](06-boundary-data-dan-persistensi.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya: Menjaga Boundary →](08-menjaga-boundary.md)
