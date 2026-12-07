# Bab 09 — Jalan ke Microservice

[← Bab sebelumnya](08-menjaga-boundary.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya →](10-latihan.md)

Modular monolith yang dirancang baik membuat migrasi ke microservice menjadi evolusi, bukan
penulisan ulang. Bab ini membahas kapan dan bagaimana memecah modul.

## 9.1 Kapan modul siap dipisah?

Tanda sebuah modul layak menjadi service sendiri:

- **Skala berbeda**: modul ini jauh lebih sibuk dan perlu diskalakan terpisah.
- **Siklus rilis berbeda**: tim ingin deploy modul ini tanpa menunggu modul lain.
- **Tim berbeda & otonom**: kepemilikan modul jelas pada satu tim.
- **Kebutuhan teknologi berbeda**: butuh bahasa/DB/runtime berbeda.
- **Boundary sudah stabil**: tidak ada lagi perubahan kontrak setiap minggu.

Sebaliknya, **jangan** memecah jika:

- Boundary masih sering berubah.
- Tidak ada masalah skala atau organisasi yang nyata.
- Tim masih kecil.

> Microservice menyelesaikan masalah organisasi, bukan masalah kode. Jika masalahnya kode,
> perbaiki kode.

## 9.2 Prasyarat sebelum memecah

Pastikan pada modular monolith Anda:

1. Modul sudah tidak mengimpor internal modul lain (hanya kontrak).
2. Tidak ada `JOIN`/FK lintas modul.
3. Komunikasi jelas: interface sinkron atau event.
4. Ada contract test yang menjaga kesepakatan.
5. Wiring terpusat di `cmd/`, sehingga mudah dilihat ketergantungannya.

Jika semua terpenuhi, langkah pemecahan menjadi relatif mekanis.

## 9.3 Langkah ekstraksi (contoh: memecah modul `user`)

**Langkah 1 — Jadikan modul sebagai package mandiri.**

Sudah selesai jika Anda mengikuti struktur bab sebelumnya.

**Langkah 2 — Ganti panggilan in-process dengan klien jaringan.**

Sebelum:

```go
// order memakai interface, di-wire ke *user.Service
orderSvc := order.NewService(orderRepo, userSvc)
```

Sesudah (modul `user` menjadi service terpisah):

```go
// example/cmd/api/main.go (setelah ekstraksi)
userClient := userclient.New("http://user-service:8080")
orderSvc := order.NewService(orderRepo, userClient)
```

Karena `order` hanya bergantung pada `UserReader`, **tidak ada perubahan di `order`** —
cukup sediakan implementasi baru `userclient` yang memenuhi interface yang sama:

```go
// example/internal/order/userclient/client.go
package userclient

import (
    "context"
    "encoding/json"
    "fmt"
    "net/http"
)

type Client struct {
    baseURL string
    http    *http.Client
}

func New(baseURL string) *Client {
    return &Client{baseURL: baseURL, http: http.DefaultClient}
}

func (c *Client) UserExists(ctx context.Context, userID string) (bool, error) {
    req, _ := http.NewRequestWithContext(ctx, http.MethodGet,
        fmt.Sprintf("%s/users/%s", c.baseURL, userID), nil)
    resp, err := c.http.Do(req)
    if err != nil {
        return false, err
    }
    defer resp.Body.Close()

    if resp.StatusCode == http.StatusNotFound {
        return false, nil
    }
    if resp.StatusCode != http.StatusOK {
        return false, fmt.Errorf("user-service: status %d", resp.StatusCode)
    }
    var body struct{ ID string `json:"id"` }
    if err := json.NewDecoder(resp.Body).Decode(&body); err != nil {
        return false, err
    }
    return body.ID != "", nil
}
```

Inilah keuntungan utama interface milik konsumen: pemisahan service tidak mengubah logika
konsumen, hanya implementasi kontraknya.

**Langkah 3 — Pisahkan database.**

Pindahkan schema `user` ke server/instance tersendiri. Karena tidak ada FK lintas modul,
pemindahan tidak merusak integritas referensial.

**Langkah 4 — Tangani konsistensi lintas service.**

Ini bagian tersulit. Operasi yang sebelumnya satu transaksi kini tersebar. Pilihan:

- **Saga / orchestration**: rangkaian langkah dengan kompensasi bila gagal.
- **Event + outbox pattern**: publikasikan event secara andal, konsumen bereaksi.
- **Idempotency key**: agar retry tidak menggandakan efek.

**Langkah 5 — Tambahkan infrastruktur operasional.**

- Service discovery (atau DNS/Kubernetes Service).
- Timeout, retry, circuit breaker pada klien.
- Distributed tracing (OpenTelemetry) dan log terpusat.
- Health check & metrics per service.

## 9.4 Perubahan komunikasi: tabel ringkas

| Aspek | Modular Monolith | Microservice |
|---|---|---|
| Pemanggilan | Method call | HTTP/gRPC |
| Kegagalan | Panic/error biasa | Timeout, network error |
| Transaksi | Satu DB, atomik | Saga/eventual consistency |
| Latency | Nanodetik | Milidetik |
| Debug | Satu proses | Tracing terdistribusi |
| Deploy | Satu binary | Banyak service |

## 9.5 Strategi bertahap (strangler)

Jangan pecah semuanya sekaligus. Pola **strangler**:

1. Pilih satu modul dengan manfaat terbesar.
2. Ekstrak menjadi service di belakang API gateway.
3. Routing sebagian trafik ke service baru.
4. Pantau; jika stabil, lanjut ke modul berikutnya.

Dengan cara ini risiko terkendali dan Anda belajar dari setiap langkah.

## 9.6 Yang biasanya dilupakan

- **Observability**: tanpa tracing/log terpusat, debugging lintas service sangat sulit.
- **Kontrak versi**: API harus punya versi agar perubahan tidak memutus konsumen.
- **Data ownership**: setelah dipisah, tidak boleh ada yang menembus DB service lain.
- **Biaya operasional**: setiap service menambah beban (deploy, monitoring, on-call).
- **Konsistensi**: edukasi tim soal eventual consistency.

## 9.7 Kapan tetap di modular monolith?

Tidak apa-apa selamanya di modular monolith bila:

- Skala masih ditangani satu proses (dengan horizontal scaling di belakang load balancer).
- Tim kecil sampai sedang.
- Belum ada kebutuhan independensi deploy yang nyata.

Banyak aplikasi sukses berjalan sebagai modular monolith bertahun-tahun. Yang penting adalah
**opsinya tetap terbuka** berkat boundary yang bersih.

## 9.8 Rangkuman

- Pecah hanya bila ada alasan nyata (skala, tim, siklus rilis).
- Boundary bersih membuat ekstraksi nyaris tanpa mengubah konsumen.
- Interface milik konsumen adalah kunci migrasi mulus.
- Gunakan strategi bertahap (strangler), bukan big bang.
- Siapkan observability dan strategi konsistensi sebelum memecah.

---

[← Bab sebelumnya](08-menjaga-boundary.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya: Latihan →](10-latihan.md)
