# Bab 04 — Komunikasi Antar Modul

[← Bab sebelumnya](03-struktur-project.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya →](05-fitur-go-yang-dipakai.md)

Modul yang terisolasi tetap perlu bekerja sama. Bab ini membahas pola komunikasi yang menjaga
boundary tetap utuh.

## 4.1 Prinsip: komunikasi lewat kontrak, bukan internal

Aturan emas:

> Modul A tidak boleh mengimpor `internal` modul B. Modul A hanya boleh bergantung pada
> **kontrak** (interface) yang dibutuhkannya.

Ada tiga pola utama:

1. **Sinkron via interface** — paling umum, sederhana.
2. **Asinkron via event (in-process)** — untuk mengurangi coupling.
3. **Shared kernel** — untuk hal yang benar-benar umum.

## 4.2 Pola 1: Sinkron via interface (paling umum)

Konsumen mendefinisikan interface kecil sesuai kebutuhannya, lalu penyedia kebetulan memenuhinya.

```go
// example/internal/order/service.go
package order

import "context"

// Kontrak milik konsumen (order). Hanya berisi yang benar-benar dibutuhkan.
type UserReader interface {
    UserExists(ctx context.Context, userID string) (bool, error)
}

type Service struct {
    repo  Repository
    users UserReader
}

func NewService(repo Repository, users UserReader) *Service {
    return &Service{repo: repo, users: users}
}

func (s *Service) Create(ctx context.Context, userID string, amount int64) (*Order, error) {
    ok, err := s.users.UserExists(ctx, userID)
    if err != nil {
        return nil, err
    }
    if !ok {
        return nil, ErrUserNotFound
    }
    // ... buat order
    return nil, nil
}
```

Modul `user` menyediakan method yang cocok:

```go
// example/internal/user/service.go
package user

import "context"

type Service struct {
    repo Repository
}

func NewService(repo Repository) *Service { return &Service{repo: repo} }

// Method ini membuat *user.Service memenuhi order.UserReader secara implisit.
func (s *Service) UserExists(ctx context.Context, userID string) (bool, error) {
    _, err := s.repo.FindByID(ctx, userID)
    if errors.Is(err, ErrNotFound) {
        return false, nil
    }
    if err != nil {
        return false, err
    }
    return true, nil
}
```

Yang perlu diperhatikan:

- Interface `UserReader` didefinisikan di `order`, bukan di `user`.
- `order` **tidak mengimpor** package `user` sama sekali.
- Wiring (menyuntikkan `*user.Service` ke `order.NewService`) dilakukan di `cmd/api/main.go`.

### Kenapa interface didefinisikan di konsumen?

- Interface menjadi **sekecil mungkin** (hanya yang dipakai), sesuai Interface Segregation.
- Mudah di-mock saat test `order` tanpa menyeret implementasi `user`.
- Menghindari package "kontrak bersama" yang harus diubah setiap kali salah satu modul berubah.

## 4.3 Pola 2: Asinkron via event (in-process)

Ketika modul tidak butuh jawaban langsung, gunakan event. Modul pemancar tidak tahu siapa
konsumennya — ini menurunkan coupling.

```go
// example/internal/shared/eventbus/eventbus.go
package eventbus

import (
    "context"
    "sync"
)

type Event struct {
    Name    string
    Payload any
}

type Handler func(ctx context.Context, e Event) error

type Bus struct {
    mu       sync.RWMutex
    handlers map[string][]Handler
}

func New() *Bus {
    return &Bus{handlers: make(map[string][]Handler)}
}

func (b *Bus) Subscribe(name string, h Handler) {
    b.mu.Lock()
    defer b.mu.Unlock()
    b.handlers[name] = append(b.handlers[name], h)
}

func (b *Bus) Publish(ctx context.Context, e Event) error {
    b.mu.RLock()
    handlers := b.handlers[e.Name]
    b.mu.RUnlock()
    for _, h := range handlers {
        if err := h(ctx, e); err != nil {
            return err
        }
    }
    return nil
}
```

Pemakaian: modul `order` memancarkan event setelah order dibuat.

```go
// example/internal/order/service.go (potongan)
const EventOrderCreated = "order.created"

func (s *Service) Create(ctx context.Context, userID string, amount int64) (*Order, error) {
    // ... simpan order ...
    _ = s.bus.Publish(ctx, eventbus.Event{
        Name:    EventOrderCreated,
        Payload: map[string]any{"order_id": "o-1", "amount": amount},
    })
    return nil, nil
}
```

Modul lain (mis. `notification`) berlangganan tanpa `order` perlu tahu:

```go
bus.Subscribe(order.EventOrderCreated, func(ctx context.Context, e eventbus.Event) error {
    // kirim email, dsb.
    return nil
})
```

Kelebihan:

- Penambah konsumen baru tidak mengubah modul pemancar.
- Arah ketergantungan satu arah (menuju event bus).

Kekurangan / hal yang harus diwaspadai:

- **Eventual consistency**: efek samping terjadi "belakangan", tidak dalam transaksi yang sama.
- Sulit dilacak (alur tersembunyi). Catat event dengan baik.
- Jika handler gagal, butuh strategi retry/outbox (di luar cakupan dasar ini).

> Untuk pemula, mulai dari **pola 1 (interface sinkron)**. Pakai event hanya saat coupling
> sinkron benar-benar mengganggu.

## 4.4 Pola 3: Shared kernel

Untuk hal yang benar-benar umum dan tidak mengandung aturan bisnis, boleh ada package bersama
di `internal/shared/`. Contoh: tipe error aplikasi.

```go
// example/internal/shared/apperror/error.go
package apperror

import "net/http"

type AppError struct {
    Code    string
    Message string
    Status  int
}

func (e *AppError) Error() string { return e.Message }

func NotFound(msg string) *AppError {
    return &AppError{Code: "not_found", Message: msg, Status: http.StatusNotFound}
}

func Conflict(msg string) *AppError {
    return &AppError{Code: "conflict", Message: msg, Status: http.StatusConflict}
}
```

Aturan shared kernel:

- **Tanpa** pengetahuan domain (jangan ada `User`, `Order` di sini).
- **Tidak** mengimpor modul domain.
- Hanya tipe/utilitas stabil yang dipakai banyak modul.

## 4.5 Membandingkan ketiga pola

| Pola | Arah | Kapan dipakai | Risiko |
|---|---|---|---|
| Interface sinkron | Konsumen → penyedia | Butuh jawaban langsung | Coupling jika interface besar |
| Event in-process | Pemancar → bus | Efek samping, banyak konsumen | Eventual consistency, alur tersembunyi |
| Shared kernel | Semua → shared | Utilitas generik | Jadi god package jika tak dikendalikan |

## 4.6 Anti-pattern komunikasi

| Anti-pattern | Masalah |
|---|---|
| `order` mengimpor `user/postgres.go` | Bergantung pada detail implementasi |
| Interface didefinisikan di penyedia | Konsumen terpaksa ikut berubah |
| Satu interface raksasa `UserService` dengan 20 method | Sulit di-mock, coupling lebar |
| Event dipakai untuk hal yang butuh jawaban langsung | Konsistensi jadi rumit tanpa alasan |
| `shared/` mengimpor domain | Melingkar & melanggar arah |

## 4.7 Rangkuman

- Komunikasi selalu lewat kontrak; konsumen yang mendefinisikan interface.
- Interface sinkron adalah default; event untuk efek samping; shared kernel untuk hal generik.
- Wiring nyata hanya di `cmd/`.
- Jaga interface tetap kecil.

---

[← Bab sebelumnya](03-struktur-project.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya: Fitur Go yang Dipakai →](05-fitur-go-yang-dipakai.md)
