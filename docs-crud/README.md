# Belajar Membuat REST API CRUD Sederhana dengan Go

Dokumentasi belajar membangun backend **REST API CRUD dasar** menggunakan **Go (1.22+)** dan database **PostgreSQL** (dengan opsi NoSQL **MongoDB** di Bab 02) tanpa framework eksternal. Seluruh implementasi mengikuti spesifikasi pada [[Kontrak REST API - Web-CRUD]] sehingga siap dipakai langsung sebagai backend untuk frontend **Vue 3 SPA** (dan bisa dibandingkan dengan backend Flask, Django, atau Rust).

## Posisi materi ini dibanding `docs/` (Modular Monolith)

| Aspek | `docs-crud/` (Materi ini) | `docs/` (Modular Monolith) |
|---|---|---|
| **Fokus belajar** | Dasar REST API CRUD, `net/http`, `database/sql`, JSON | Batas modul tegas, DIP, interface konsumen, guardrails |
| **Struktur kode** | `package main` multi-file (datar & langsung) | `cmd/` + `internal/<modul>` + `internal/shared/` |
| **Database** | PostgreSQL (`schema.sql` adaptasi `sekolah.sql`), `JOIN` & FK (opsional MongoDB) | PostgreSQL, schema terpisah per modul |
| **Cocok untuk** | Mulai belajar Go backend & memahami alur HTTP ↔ SQL | Menata aplikasi menengah–besar agar siap berkembang |

> Alur belajar yang disarankan: kuasai CRUD dasar di `docs-crud/` ini terlebih dahulu, lalu lanjutkan ke [materi Modular Monolith](../docs/01-konsep-dasar.md) saat ingin menata arsitektur aplikasi yang lebih besar.

## Prasyarat

| Kebutuhan | Keterangan |
|---|---|
| Go | Versi **1.22** atau lebih baru (memakai routing method + path pattern & `r.PathValue`) |
| PostgreSQL | Lokal atau via Docker Compose (atau MongoDB sebagai opsi NoSQL) |
| Skema Database | `schema.sql` adaptasi dari `sekolah.sql` (`siswa`, `guru`, `mapel`) |
| Dasar Go | Lihat [Bab 00 Cheatsheet Go CRUD](00-cheatsheet-golang.md) bila perlu menyegarkan sintaks |

## Cara memakai dokumentasi

1. Jadikan [Bab 00](00-cheatsheet-golang.md) sebagai referensi cepat sintaks Go yang dipakai di proyek CRUD ini.
2. Baca berurutan dari **Bab 01** sampai **Bab 07** sambil mencoba menulis kode tiap bagian.
3. Gunakan **Bab 07** untuk menguji setiap endpoint dengan unit test (`httptest`) dan `curl` terhadap seluruh skenario di [[Kontrak REST API - Web-CRUD]].
4. Jika ingin langsung menyalin project utuh yang siap dijalankan, lihat **Bab 08**.

## Daftar Isi

| Bab | Topik |
|---|---|
| [00](00-cheatsheet-golang.md) | Cheatsheet Go: dasar yang sering dipakai di CRUD API |
| [01](01-setup-dan-struktur-project.md) | Setup & Struktur Project (`go.mod`, `package main` multi-file, `net/http` 1.22+) |
| [02](02-koneksi-database-postgresql.md) | Koneksi Database PostgreSQL (`schema.sql`, `pgx`, error `23505` & `23503`) + Opsional MongoDB |
| [03](03-helper-json-response-dan-cors.md) | Helper JSON Response (`envelope`), Validasi & Middleware CORS/Logging |
| [04](04-crud-siswa.md) | Implementasi CRUD `Siswa` (`/api/siswa`) |
| [05](05-crud-guru.md) | Implementasi CRUD `Guru` (`/api/guru`) & Efek Cascade |
| [06](06-crud-mapel-dan-dashboard.md) | Implementasi CRUD `Mapel` (`JOIN` + `RETURNING id`) & `Dashboard` |
| [07](07-testing-dan-verifikasi-kontrak.md) | Testing (`httptest`), Verifikasi Kontrak dengan `curl` & Koneksi ke Vue |
| [07a](07a-panduan-unit-test.md) | Panduan Lengkap Unit Test (Validasi, Middleware, `httptest`, `go-sqlmock`, & Coverage) |
| [08](08-project-lengkap-dan-langkah-lanjut.md) | Project Lengkap Siap Jalan & Langkah Lanjut ke Modular Monolith |

## Konvensi Penulisan

- Setiap code block diawali komentar path file, misalnya `// sekolah-api/siswa.go`.
- Hanya memakai standard library Go ditambah satu driver eksternal (`github.com/jackc/pgx/v5`) agar alur HTTP, JSON, dan SQL terlihat jelas tanpa "magic" framework.
- Semua endpoint memakai prefix `/api` tanpa trailing slash dan mengembalikan format JSON seragam `{ "success", "message", "data" }` sesuai [[Kontrak REST API - Web-CRUD]].
