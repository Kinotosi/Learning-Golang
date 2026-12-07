# Belajar Arsitektur Modular Monolith dengan Go

Dokumentasi belajar arsitektur **Modular Monolith** menggunakan bahasa **Go** dan database **PostgreSQL**.
Materi disusun dari konsep dasar sampai implementasi, dan seluruh kode contoh ditulis langsung
di dalam dokumen sebagai code block (tidak ada file source terpisah).

## Untuk siapa dokumentasi ini?

- Developer Go yang ingin menata aplikasi agar rapi dan mudah dipecah di masa depan.
- Backend engineer yang sudah kenal REST/DB tapi belum menerapkan batas modul yang tegas.
- Siapa pun yang penasaran beda monolith, modular monolith, dan microservice.

## Prasyarat

| Kebutuhan | Keterangan |
|---|---|
| Go | versi 1.22 atau lebih baru |
| PostgreSQL | versi 15+ (disarankan lewat Docker) |
| Docker + Docker Compose | opsional, untuk menjalankan database |
| Pengetahuan dasar Go | package, interface, `net/http`, SQL — lihat [Bab 00](docs/00-cheatsheet-golang.md) bila perlu menyegarkan |

> Catatan: dokumentasi ini hanya berisi file markdown. Kode di dalamnya dirancang agar bisa
> di-copy-paste sendiri menjadi project yang berjalan.

## Cara memakai dokumentasi

1. Bila perlu menyegarkan dasar Go, mulai dari `00-cheatsheet-golang.md`.
2. Baca berurutan dari `01` sampai `09` untuk memahami konsep.
3. Kerjakan `10-latihan.md` untuk menguji pemahaman.
4. Ikuti `11-project-contoh-lengkap.md` untuk membangun project nyata langkah demi langkah.

## Daftar Isi

| Bab | Topik |
|---|---|
| [00](docs/00-cheatsheet-golang.md) | Cheatsheet Go: dasar yang sering dipakai |
| [01](docs/01-konsep-dasar.md) | Konsep dasar: monolith, modular monolith, microservice |
| [02](docs/02-prinsip-desain.md) | Prinsip desain: boundary, cohesion, coupling, DIP |
| [03](docs/03-struktur-project.md) | Struktur project: `cmd/`, `internal/`, `shared/` |
| [04](docs/04-komunikasi-antar-modul.md) | Komunikasi antar modul: interface, event bus, shared kernel |
| [05](docs/05-fitur-go-yang-dipakai.md) | Fitur Go yang dipakai untuk menegakkan modul |
| [06](docs/06-boundary-data-dan-persistensi.md) | Boundary data & persistensi: schema per modul |
| [07](docs/07-testing.md) | Testing: unit, integration, contract |
| [08](docs/08-menjaga-boundary.md) | Menjaga boundary: linter arsitektur & CI |
| [09](docs/09-jalan-ke-microservice.md) | Jalan ke microservice: kapan & bagaimana memecah |
| [10](docs/10-latihan.md) | Latihan bertahap + jawaban |
| [11](docs/11-project-contoh-lengkap.md) | Project contoh lengkap (Go + PostgreSQL) |

## Konvensi penulisan kode

- Setiap code block diberi header path, misalnya `example/cmd/api/main.go`, agar jelas
  file mana yang dimaksud saat Anda menyalinnya.
- Contoh memakai standard library sebanyak mungkin. Dependensi eksternal dibatasi pada
  driver PostgreSQL (`pgx`) agar mudah dipahami.
- Nama modul contoh: `user` dan `order`.

## Lisensi

Materi ini bebas dipakai untuk belajar pribadi.
