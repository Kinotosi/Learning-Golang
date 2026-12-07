# Bab 10 — Latihan Bertahap

[← Bab sebelumnya](09-jalan-ke-microservice.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya →](11-project-contoh-lengkap.md)

Kerjakan latihan berikut secara berurutan. Setiap latihan punya tingkat kesulitan dan
jawaban/arahan. Usahakan mencoba sendiri sebelum membaca jawaban.

## Latihan 1 (Dasar) — Identifikasi masalah struktur

Diberikan struktur berikut:

```text
internal/
├── handler/
│   ├── user_handler.go
│   └── order_handler.go
├── service/
│   ├── user_service.go
│   └── order_service.go
├── repository/
│   ├── user_repo.go
│   └── order_repo.go
└── model/
    ├── user.go
    └── order.go
```

**Pertanyaan:** Apa kelemahan struktur ini ditinjau dari prinsip modular monolith? Bagaimana
Anda menatanya ulang?

<details>
<summary>Jawaban</summary>

Kelemahan:

- Dipisah berdasarkan **lapisan teknis**, bukan domain. Perubahan satu fitur menyentuh banyak folder.
- Tidak ada batas domain; `order_service.go` bisa langsung memakai `user_repo.go`, menciptakan coupling.
- Sulit melihat "modul" mana yang memiliki data/fitur tertentu.

Penataan ulang:

```text
internal/
├── user/
│   ├── user.go
│   ├── repository.go
│   ├── postgres.go
│   ├── service.go
│   └── handler.go
├── order/
│   ├── order.go
│   ├── repository.go
│   ├── postgres.go
│   ├── service.go
│   └── handler.go
└── shared/
    └── ...
```

Setiap modul memiliki semua lapisannya, dan komunikasi antar modul lewat interface.

</details>

## Latihan 2 (Dasar) — Tentukan boundary

Anda membangun aplikasi toko online dengan fitur: katalog produk, keranjang, checkout,
pembayaran, pengiriman, dan notifikasi email.

**Pertanyaan:** Modul apa saja yang Anda bentuk, dan data apa yang dimiliki masing-masing?

<details>
<summary>Jawaban</summary>

Contoh pembagian modul:

| Modul | Data yang dimiliki |
|---|---|
| `catalog` | produk, kategori |
| `cart` | item keranjang (mengacu `product_id`, `user_id`) |
| `order` | order, order_item |
| `payment` | transaksi pembayaran, status |
| `shipping` | pengiriman, resi |
| `notification` | log notifikasi (tidak memiliki domain bisnis inti) |

Catatan:

- `checkout` bisa jadi bagian dari `order` (use case), bukan modul data sendiri.
- `notification` idealnya reaktif (berlangganan event `order.created`, `payment.succeeded`).
- Tidak ada modul yang memiliki data milik modul lain; referensi antar modul hanya berupa ID.

</details>

## Latihan 3 (Menengah) — Definisikan interface di konsumen

Modul `payment` perlu memeriksa status order sebelum memproses pembayaran.

**Tugas:** Tulis interface yang dibutuhkan `payment`, definisikan di modul `payment`, dan
jelaskan mengapa bukan di `order`.

<details>
<summary>Jawaban</summary>

```go
// internal/payment/service.go
package payment

import "context"

type OrderStatus string

type OrderReader interface {
    GetOrderStatus(ctx context.Context, orderID string) (OrderStatus, error)
}

type Service struct {
    repo    Repository
    orders  OrderReader
}
```

Alasan didefinisikan di `payment`:

- `payment` hanya butuh **satu** method (`GetOrderStatus`), bukan seluruh API `order`.
- Interface kecil → mudah di-mock saat test.
- `order` tidak perlu tahu siapa yang mengonsumsinya.
- Menghindari package kontrak bersama yang menjadi titik perubahan.

</details>

## Latihan 4 (Menengah) — Hindari JOIN lintas modul

Anda perlu menampilkan daftar order beserta nama produk. Order menyimpan `product_id`.
Produk dimiliki modul `catalog`.

**Tugas:** Rancang solusinya tanpa `JOIN` lintas schema. Tuliskan bentuk struct view dan
alur pengambilan datanya.

<details>
<summary>Jawaban</summary>

Solusi komposisi di service:

```go
// internal/order/service.go
type ProductInfo struct {
    ID   string
    Name string
}

type ProductReader interface {
    GetProducts(ctx context.Context, ids []string) (map[string]ProductInfo, error)
}

type OrderItemView struct {
    ProductID   string
    ProductName string
    Quantity    int
}

func (s *Service) GetOrderItemsView(ctx context.Context, orderID string) ([]OrderItemView, error) {
    items, err := s.repo.ListItems(ctx, orderID)
    if err != nil {
        return nil, err
    }
    ids := make([]string, 0, len(items))
    for _, it := range items {
        ids = append(ids, it.ProductID)
    }
    products, err := s.products.GetProducts(ctx, ids)
    if err != nil {
        return nil, err
    }
    views := make([]OrderItemView, 0, len(items))
    for _, it := range items {
        views = append(views, OrderItemView{
            ProductID:   it.ProductID,
            ProductName: products[it.ProductID].Name,
            Quantity:    it.Quantity,
        })
    }
    return views, nil
}
```

Catatan: `GetProducts` menerima daftar ID sekaligus untuk menghindari N+1 query.

</details>

## Latihan 5 (Menengah) — Kontrak event

Setelah pembayaran berhasil, modul `shipping` harus mulai memproses pengiriman, dan modul
`notification` mengirim email.

**Tugas:** Rancang event yang dipancarkan `payment` dan langganan di modul lain. Jelaskan
trade-off-nya dibanding pemanggilan sinkron.

<details>
<summary>Jawaban</summary>

```go
const EventPaymentSucceeded = "payment.succeeded"

type PaymentSucceededPayload struct {
    OrderID string
    Amount  int64
}

// di payment.Service
_ = s.bus.Publish(ctx, eventbus.Event{
    Name:    EventPaymentSucceeded,
    Payload: PaymentSucceededPayload{OrderID: orderID, Amount: amount},
})

// di shipping
bus.Subscribe(payment.EventPaymentSucceeded, func(ctx context.Context, e eventbus.Event) error {
    p := e.Payload.(payment.PaymentSucceededPayload)
    return shippingSvc.StartShipment(ctx, p.OrderID)
})

// di notification
bus.Subscribe(payment.EventPaymentSucceeded, func(ctx context.Context, e eventbus.Event) error {
    // kirim email
    return nil
})
```

Trade-off:

- **Kelebihan**: `payment` tidak tahu `shipping`/`notification`; menambah konsumen baru tidak mengubah `payment`.
- **Kekurangan**: efek terjadi belakangan (eventual consistency); handler gagal tidak otomatis rollback; alur lebih sulit dilacak. Perlu logging dan strategi retry.

</details>

## Latihan 6 (Lanjutan) — Uji kebocoran boundary

Diberikan import berikut pada `internal/order/service.go`:

```go
import (
    "example/internal/user"
    "example/internal/user/postgres"
)
```

**Tugas:** Jelaskan pelanggarannya dan perbaiki.

<details>
<summary>Jawaban</summary>

Pelanggaran:

- `order` mengimpor `user` (domain ke domain) → coupling langsung.
- `order` mengimpor `user/postgres` → bergantung pada detail implementasi penyimpanan.

Perbaikan:

1. Definisikan interface kecil (`UserReader`) di `order`.
2. Hapus kedua import tersebut.
3. Suntikkan implementasi (mis. `*user.Service`) dari `cmd/api/main.go`.
4. Tambahkan aturan boundary di linter/CI agar tidak terulang.

</details>

## Latihan 7 (Lanjutan) — Ekstraksi ke service

Ambil modul `notification` dari project contoh dan rencanakan ekstraksinya menjadi service
terpisah.

**Tugas:** Tuliskan langkah-langkah dan perubahan yang diperlukan.

<details>
<summary>Jawaban</summary>

Langkah:

1. Pastikan modul hanya berkomunikasi lewat event/kontrak (tidak ada import internal modul lain).
2. Buat package klien baru (mis. `notificationclient`) yang memenuhi kontrak yang sama.
3. Ubah wiring di `cmd/` untuk memakai klien jaringan alih-alih implementasi in-process.
4. Pindahkan schema `notification` ke database/service terpisah.
5. Ganti event bus in-process dengan message broker (mis. RabbitMQ/Kafka) bila perlu lintas proses.
6. Tambahkan timeout, retry, dan idempotency pada konsumsi event.
7. Tambahkan tracing/metrics dan health check untuk service baru.
8. Deploy bertahap (strangler): arahkan sebagian trafik, pantau, lalu penuh.

Perubahan pada modul lain: **minimal**, karena mereka hanya bergantung pada kontrak.

</details>

## Latihan 8 (Tantangan) — Refactor project nyata

Ambil salah satu project Go Anda (atau buat kecil-kecilan: `product`, `inventory`, `order`).

**Tugas:**

1. Identifikasi modul dan datanya.
2. Terapkan struktur `cmd/` + `internal/<modul>` + `shared/`.
3. Ganti semua import silang dengan interface milik konsumen.
4. Pisahkan migrasi per modul; hapus FK/JOIN lintas modul.
5. Tambahkan script `check-imports.sh` dan jalankan di CI.
6. Tulis unit test service dengan fake.

<details>
<summary>Kriteria selesai</summary>

- `go list -deps` tiap modul tidak menemukan import ke modul domain lain.
- Tidak ada `JOIN` ke schema modul lain.
- `go test ./...` hijau.
- CI menolak PR yang melanggar boundary.
- Anda bisa menjelaskan siapa pemilik setiap tabel.

</details>

## Ringkasan

| Latihan | Fokus |
|---|---|
| 1 | Struktur per-domain vs per-layer |
| 2 | Menentukan boundary & kepemilikan data |
| 3 | Interface milik konsumen |
| 4 | Komposisi data tanpa JOIN |
| 5 | Event & trade-off |
| 6 | Mendeteksi kebocoran boundary |
| 7 | Ekstraksi ke microservice |
| 8 | Refactor menyeluruh |

---

[← Bab sebelumnya](09-jalan-ke-microservice.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya: Project Contoh Lengkap →](11-project-contoh-lengkap.md)
