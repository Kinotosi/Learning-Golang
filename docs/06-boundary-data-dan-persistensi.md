# Bab 06 — Boundary Data & Persistensi

[← Bab sebelumnya](05-fitur-go-yang-dipakai.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya →](07-testing.md)

Boundary modul tidak cukup di level kode. Ia harus sampai ke **data**. Bab ini membahas
bagaimana mengelola database dalam modular monolith.

## 6.1 Prinsip: setiap modul memiliki datanya

Aturan inti:

> Hanya modul pemilik yang boleh membaca dan menulis tabelnya. Modul lain mengakses data
> melalui kontrak (interface), bukan query langsung.

Di level database, ini diwujudkan dengan **schema terpisah per modul** dalam satu server
PostgreSQL. Ini sering disebut **schema-per-module** (varian dari database-per-service).

```text
PostgreSQL (satu server, satu database "app")
├── schema user
│   └── table users
└── schema "order"
    └── table orders
```

Manfaat:

- Batas terlihat jelas bahkan di database.
- Siap dipecah: jika modul jadi service sendiri, schema-nya tinggal dipindah ke server lain.
- Mencegah `JOIN` lintas modul secara tidak sengaja (perlu kualifikasi schema).

## 6.2 Kenapa bukan satu schema dengan tabel campur?

Alternatif "satu schema, semua tabel campur" memang lebih mudah di awal, tetapi:

- Tidak ada penghalang teknis untuk `JOIN` lintas domain.
- Kepemilikan data kabur: siapa yang boleh mengubah tabel `users`?
- Saat memisah ke microservice, Anda harus memilah tabel dan memutus foreign key.

Untuk belajar boundary, schema terpisah memaksa Anda berpikir benar sejak awal.

## 6.3 Foreign key antar modul: hindari

Foreign key dari `order.orders.user_id` ke `user.users.id` **terlihat aman**, tetapi:

- Membuat skema `order` bergantung pada skema `user`.
- Menghalangi pemisahan modul (FK tidak bisa lintas server).
- Membuat modul `order` tidak bisa hidup tanpa skema `user`.

Pendekatan modular monolith:

- Simpan `user_id` sebagai nilai biasa (tanpa FK lintas modul).
- Validasi keberadaan user lewat **kontrak** `UserReader` saat membuat order.
- Konsekuensinya: integritas dijaga di level aplikasi, bukan database.

> Trade-off: Anda kehilangan jaminan FK, tetapi mendapatkan kebebasan modul. Untuk modular
> monolith yang ingin siap dipecah, ini pertukaran yang umum dan disengaja.

## 6.4 Migrasi per modul

Pisahkan file migrasi per modul dan beri prefix nomor agar urutannya jelas:

```sql
-- example/migrations/0001_user.up.sql
CREATE SCHEMA IF NOT EXISTS "user";

CREATE TABLE "user".users (
    id         UUID PRIMARY KEY,
    name       TEXT        NOT NULL,
    email      TEXT        NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```sql
-- example/migrations/0001_user.down.sql
DROP SCHEMA IF EXISTS "user" CASCADE;
```

```sql
-- example/migrations/0002_order.up.sql
CREATE SCHEMA IF NOT EXISTS "order";

CREATE TABLE "order".orders (
    id         UUID PRIMARY KEY,
    user_id    UUID        NOT NULL,   -- tanpa FK ke "user".users
    amount     BIGINT      NOT NULL,
    status     TEXT        NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_orders_user_id ON "order".orders (user_id);
```

```sql
-- example/migrations/0002_order.down.sql
DROP SCHEMA IF EXISTS "order" CASCADE;
```

Catatan:

- `order` adalah reserved word di SQL, jadi nama schema/tabel `order` dikutip dengan `"order"`.
- Setiap up punya down pasangannya agar migrasi bisa dibalik.

## 6.5 Koneksi database

Satu pool koneksi dibagikan ke semua modul melalui `shared/database`. Modul hanya menerima
`*sql.DB` (atau pool), bukan membuat koneksi sendiri.

```go
// example/internal/shared/database/postgres.go
package database

import (
    "context"
    "database/sql"
    "time"

    _ "github.com/jackc/pgx/v5/stdlib"
)

func Connect(ctx context.Context, dsn string) (*sql.DB, error) {
    db, err := sql.Open("pgx", dsn)
    if err != nil {
        return nil, err
    }
    db.SetMaxOpenConns(10)
    db.SetMaxIdleConns(5)
    db.SetConnMaxLifetime(time.Hour)

    if err := db.PingContext(ctx); err != nil {
        _ = db.Close()
        return nil, err
    }
    return db, nil
}
```

Karena satu database server, kita masih bisa memakai **satu transaksi** yang menyentuh
beberapa schema bila benar-benar perlu. Namun untuk menjaga boundary, biasakan setiap modul
mengelola transaksinya sendiri, dan koordinasi lintas modul dilakukan lewat service/event.

## 6.6 Repository: kontrak vs implementasi

Interface repository didefinisikan di modul, implementasi Postgres terpisah.

```go
// example/internal/order/repository.go
package order

import "context"

type Repository interface {
    Save(ctx context.Context, o *Order) error
    FindByID(ctx context.Context, id string) (*Order, error)
    ListByUser(ctx context.Context, userID string) ([]Order, error)
}
```

```go
// example/internal/order/postgres.go
package order

import (
    "context"
    "database/sql"
)

type PostgresRepository struct {
    db *sql.DB
}

func NewPostgresRepository(db *sql.DB) *PostgresRepository {
    return &PostgresRepository{db: db}
}

func (r *PostgresRepository) Save(ctx context.Context, o *Order) error {
    _, err := r.db.ExecContext(ctx,
        `INSERT INTO "order".orders (id, user_id, amount, status, created_at)
         VALUES ($1, $2, $3, $4, $5)`,
        o.ID, o.UserID, o.Amount, o.Status, o.CreatedAt,
    )
    return err
}

func (r *PostgresRepository) FindByID(ctx context.Context, id string) (*Order, error) {
    row := r.db.QueryRowContext(ctx,
        `SELECT id, user_id, amount, status, created_at
           FROM "order".orders WHERE id = $1`, id)
    var o Order
    if err := row.Scan(&o.ID, &o.UserID, &o.Amount, &o.Status, &o.CreatedAt); err != nil {
        if err == sql.ErrNoRows {
            return nil, ErrNotFound
        }
        return nil, err
    }
    return &o, nil
}
```

Perhatikan: query hanya menyentuh `"order".orders`. Tidak ada `JOIN` ke `"user".users`.

## 6.7 Query lintas modul yang "tergoda"

Sering muncul kebutuhan: "tampilkan order beserta nama user". Solusi yang salah adalah `JOIN`.
Solusi yang benar:

**Opsi A — komposisi di service (untuk data kecil):**

```go
// example/internal/order/service.go (potongan)
type UserReader interface {
    UserExists(ctx context.Context, userID string) (bool, error)
    GetUserName(ctx context.Context, userID string) (string, error)
}

type OrderView struct {
    Order    Order
    UserName string
}

func (s *Service) ListByUserWithName(ctx context.Context, userID string) ([]OrderView, error) {
    orders, err := s.repo.ListByUser(ctx, userID)
    if err != nil {
        return nil, err
    }
    name, err := s.users.GetUserName(ctx, userID)
    if err != nil {
        return nil, err
    }
    views := make([]OrderView, 0, len(orders))
    for _, o := range orders {
        views = append(views, OrderView{Order: o, UserName: name})
    }
    return views, nil
}
```

> **Catatan penting:** jaga agar kontrak hanya mengembalikan tipe primitif (mis. `string`)
> atau tipe yang didefinisikan di modul konsumen. Jika kontrak mengembalikan struct milik
> modul penyedia, konsumen jadi ikut mengimpor penyedia dan boundary bocor. Bila butuh struct
> kaya, buat **adapter** di `cmd/` yang memetakan tipe penyedia ke tipe milik konsumen.

**Opsi B — event & replikasi data (untuk skala besar):** modul `order` menyimpan salinan
`user_name` yang diperbarui lewat event `user.updated`. Lebih cepat dibaca, tetapi
menambah kompleksitas sinkronisasi.

Untuk belajar, **Opsi A** cukup dan paling jelas menunjukkan boundary.

## 6.8 Transaksi & konsistensi

- **Dalam satu modul**: gunakan transaksi database biasa (`db.BeginTx`).
- **Lintas modul**: hindari satu transaksi besar yang menulis banyak schema. Lebih baik
  koordinasi lewat service atau event, dan terima **eventual consistency**.
- Bila benar-benar butuh atomik lintas modul dalam satu proses, itu tanda boundary perlu
  ditinjau ulang.

## 6.9 Anti-pattern data

| Anti-pattern | Masalah |
|---|---|
| `JOIN` ke tabel modul lain | Coupling skema, sulit dipecah |
| FK lintas modul | Modul tidak bisa berdiri sendiri |
| Dua modul menulis tabel yang sama | Kepemilikan kabur, race |
| Repository generik untuk semua modul | Kehilangan makna domain |
| Query SQL tersebar di handler | Aturan bisnis bocor ke lapisan HTTP |

## 6.10 Rangkuman

- Setiap modul memiliki schema/tabel sendiri.
- Tidak ada FK atau `JOIN` lintas modul; validasi lewat kontrak.
- Migrasi dipisah dan diberi prefix per modul.
- Satu pool koneksi dibagi lewat `shared/database`.
- Komposisi data lintas modul dilakukan di service, bukan di SQL.

---

[← Bab sebelumnya](05-fitur-go-yang-dipakai.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya: Testing →](07-testing.md)
