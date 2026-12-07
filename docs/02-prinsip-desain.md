# Bab 02 — Prinsip Desain Modular Monolith

[← Bab sebelumnya](01-konsep-dasar.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya →](03-struktur-project.md)

Bab ini membahas prinsip yang membuat modular monolith benar-benar "modular", bukan sekadar
monolith yang folder-nya banyak.

## 2.1 Boundary (batas modul)

**Boundary** adalah garis pemisah antara satu modul dengan modul lain. Boundary yang baik berarti:

- Semua yang berkaitan erat dengan satu domain berada dalam satu modul.
- Detail implementasi modul tidak terlihat dari luar.
- Interaksi antar modul hanya melalui kontrak yang disepakati.

Boundary ditentukan berdasarkan **domain bisnis**, bukan berdasarkan lapisan teknis.
Contoh domain: `user`, `order`, `payment`, `inventory`.

Yang **bukan** boundary yang baik: folder `controllers/`, `services/`, `models/` yang berisi
kode dari semua domain. Itu pemisahan berdasarkan *lapisan teknis*, sehingga perubahan pada satu
domain tetap tersebar ke banyak folder.

## 2.2 High cohesion, low coupling

Dua prinsip klasik yang jadi dasar boundary:

- **High cohesion**: hal-hal yang berkaitan erat sebaiknya berada bersama dalam satu modul.
  Semua logika tentang `order` (validasi, aturan harga, status) tinggal di modul `order`.
- **Low coupling**: ketergantungan antar modul dibuat seminimal dan selemah mungkin.
  Modul `order` tidak perlu tahu *bagaimana* `user` menyimpan datanya.

Cara mengukur kasar: jika mengubah satu fitur memaksa Anda mengedit banyak modul sekaligus,
kemungkinan cohesion rendah atau coupling terlalu kuat.

## 2.3 Enkapsulasi

Setiap modul harus bisa menyembunyikan isi perutnya. Di Go, enkapsulasi dilakukan dengan:

- **Huruf besar/kecil** penamaan: `User` diekspor, `userRepository` tidak.
- **Package `internal/`**: mencegah package di luar batas tertentu mengimpor kode ini.

Tujuannya: bagian luar hanya bisa menyentuh **permukaan publik** modul, sehingga refactoring
internal tidak merusak modul lain.

## 2.4 Dependency Inversion Principle (DIP)

Modul tingkat tinggi (kebijakan bisnis) tidak boleh bergantung pada modul tingkat rendah
(detail teknis). Keduanya harus bergantung pada abstraksi.

Di Go, abstraksi itu berupa **interface**. Yang penting: **interface didefinisikan oleh
konsumen (pemakai), bukan oleh penyedia.**

Contoh: modul `order` membutuhkan data user. Alih-alih mengimpor repository user, `order`
mendefinisikan interface-nya sendiri:

```go
// example/internal/order/service.go
package order

import "context"

// UserReader didefinisikan DI SINI, di modul order (konsumen),
// bukan di modul user (penyedia).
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
```

Keuntungan:

- `order` tidak bergantung pada implementasi `user`; cukup pada kontrak kecil miliknya sendiri.
- Saat testing, `UserReader` mudah di-mock.
- `user` bebas mengubah cara implementasinya tanpa menyentuh `order`.

> Catatan: di Go, interface bersifat *implicit* — sebuah tipe dianggap memenuhi interface
> selama memiliki method yang cocok, tanpa perlu menulis `implements`. Karena itu interface
> kecil milik konsumen adalah pendekatan yang sangat idiomatis.

## 2.5 Domain ownership

Setiap data dan aturan bisnis punya **satu pemilik**. Prinsip ini penting:

- Hanya modul `user` yang boleh mengubah data user.
- Modul lain yang butuh data user harus bertanya lewat kontrak `user`, tidak membaca tabelnya langsung.
- Tidak ada dua modul yang menulis ke tabel yang sama.

Domain ownership adalah dasar dari bab [06 tentang boundary data](06-boundary-data-dan-persistensi.md).

## 2.6 Arah ketergantungan

Tetapkan aturan arah. Contoh yang umum:

```
        ┌──────────────┐
        │   cmd/api    │  (composition root / wiring)
        └──────┬───────┘
               │ mengimpor semua modul
      ┌────────┴────────┐
      ▼                 ▼
┌───────────┐     ┌───────────┐
│   user    │◀────│   order   │  (order bergantung pada KONTRAK user)
└───────────┘     └───────────┘
      ▲                 ▲
      └──────┬──────────┘
             │
      ┌──────┴──────┐
      │   shared    │  (dipakai semua, tanpa tahu domain)
      └─────────────┘
```

Aturan penting:

- `shared` tidak boleh mengimpor modul domain mana pun.
- Modul domain tidak boleh saling mengimpor internal secara langsung.
- Hanya `cmd/` (composition root) yang boleh "mengenal semua" untuk merakit aplikasi.

## 2.7 Anti-pattern yang harus dihindari

| Anti-pattern | Kenapa buruk |
|---|---|
| Import silang internal antar modul | Coupling kuat, refactoring jadi mimpi buruk |
| `JOIN` ke tabel modul lain | Melanggar domain ownership, skema jadi saling terikat |
| Shared "god package" (`utils`, `common`) | Jadi tempat sampah, semua bergantung padanya |
| Modul mengakses DB modul lain langsung | Batas data bocor, sulit dipisah nanti |
| Interface raksasa dengan puluhan method | Sulit di-mock, melanggar interface segregation |

## 2.8 Aturan praktis

Saat merancang, tanyakan:

1. **Siapa pemilik data ini?** → taruh di modul itu.
2. **Apakah modul lain benar-benar butuh detailnya?** → kalau tidak, sembunyikan.
3. **Bisakah saya mendefinisikan interface kecil di sisi konsumen?** → lakukan itu.
4. **Kalau modul ini saya hapus, apa yang rusak?** → kalau banyak, coupling terlalu kuat.

## 2.9 Rangkuman

- Boundary ditentukan oleh domain bisnis, bukan lapisan teknis.
- High cohesion + low coupling + enkapsulasi = modul yang sehat.
- Interface kecil milik konsumen (DIP) adalah alat utama di Go.
- Setiap data punya satu pemilik.
- Aturan arah ketergantungan harus tegas dan ditegakkan (lihat [Bab 08](08-menjaga-boundary.md)).

---

[← Bab sebelumnya](01-konsep-dasar.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya: Struktur Project →](03-struktur-project.md)
