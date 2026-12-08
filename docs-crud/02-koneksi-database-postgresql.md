# Bab 02 — Koneksi Database PostgreSQL (+ Opsional MongoDB)

[← Bab sebelumnya](01-setup-dan-struktur-project.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya →](03-helper-json-response-dan-cors.md)

Bab ini membahas cara menyiapkan database `sekolah` di **PostgreSQL**, memasang driver `pgx`, mengatur connection pool, dan memetakan error constraint PostgreSQL ke HTTP `409 Conflict`. Di bagian akhir disertakan juga **panduan opsional koneksi NoSQL menggunakan MongoDB**.

---

## 2.1 Menyiapkan Database `sekolah` (PostgreSQL)

Karena skema awal dari project Flask (`sekolah.sql`) memakai sintaks MySQL, kita siapkan versi PostgreSQL (`schema.sql`) dengan struktur kolom, tipe data, constraint `ON DELETE CASCADE ON UPDATE CASCADE`, dan seed data yang sama.

### `docker-compose.yml`

```yaml
# sekolah-api/docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: sekolah
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./schema.sql:/docker-entrypoint-initdb.d/schema.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d sekolah"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
```

### `schema.sql`

```sql
-- sekolah-api/schema.sql
CREATE TABLE IF NOT EXISTS guru (
    nip           VARCHAR(10)  PRIMARY KEY,
    nama          VARCHAR(100) NOT NULL,
    tanggal_lahir VARCHAR(30)  NOT NULL,
    alamat        VARCHAR(255) NOT NULL
);

CREATE TABLE IF NOT EXISTS mapel (
    id         SERIAL       PRIMARY KEY,
    nama_pel   VARCHAR(255) NOT NULL,
    jumlah_jam INT          NOT NULL,
    guru_nip   VARCHAR(10)  NOT NULL,
    ruangan    VARCHAR(50)  NOT NULL,
    CONSTRAINT fk_mapel_guru
        FOREIGN KEY (guru_nip)
        REFERENCES guru (nip)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

CREATE TABLE IF NOT EXISTS siswa (
    nis           INT          PRIMARY KEY,
    nama          VARCHAR(100) NOT NULL,
    tempat_lahir  VARCHAR(100) NOT NULL,
    tanggal_lahir VARCHAR(20)  NOT NULL,
    alamat        VARCHAR(255) NOT NULL
);

INSERT INTO guru (nip, nama, tanggal_lahir, alamat) VALUES
    ('n201', 'Rahmat Hermansyah', '1960-03-22', 'Bogor'),
    ('n202', 'Herman Prasetyo', '1960-01-10', 'Klaten'),
    ('n203', 'Agus Setyawan', '1960-03-25', 'Madiun')
ON CONFLICT (nip) DO NOTHING;

INSERT INTO mapel (nama_pel, jumlah_jam, guru_nip, ruangan) VALUES
    ('Biology Praktikum', 1, 'n201', 'Lap Biology'),
    ('Matematika', 4, 'n202', 'Kelas XI B'),
    ('Matematika Peminatan', 5, 'n203', 'Kelas XI IPA B');

INSERT INTO siswa (nis, nama, tempat_lahir, tanggal_lahir, alamat) VALUES
    (101, 'Arga Dwi Ardinata', 'Ngawi', '2002-01-17', 'Ngawi'),
    (102, 'Agus Qodirkun', 'Klaten', '2001-03-22', 'Ngawi'),
    (103, 'Naufal Rahmat', 'Bogor', '2002-12-18', 'Bogor')
ON CONFLICT (nis) DO NOTHING;
```

Ringkasan skema yang digunakan:

| Tabel | Primary Key | Catatan Constraint |
|---|---|---|
| `siswa` | `nis` (`INT`) | Diisi manual dari input (bukan auto-increment) |
| `guru` | `nip` (`VARCHAR(10)`) | Maksimal 10 karakter |
| `mapel` | `id` (`SERIAL`) | `guru_nip` FK → `guru(nip)` `ON DELETE CASCADE ON UPDATE CASCADE` |

---

## 2.2 Instalasi Driver PostgreSQL

Standard library `database/sql` membutuhkan driver PostgreSQL. Pasang `github.com/jackc/pgx/v5` (yang juga dipakai di materi Modular Monolith `docs/`):

```bash
go get github.com/jackc/pgx/v5
```

Format DSN (Data Source Name) PostgreSQL:

```text
postgres://app:app@127.0.0.1:5432/sekolah?sslmode=disable
```

---

## 2.3 Membuka Koneksi, Pool, & Helper Error PostgreSQL (`db.go`)

`sql.Open("pgx", dsn)` hanya menyiapkan konfigurasi; panggil `db.PingContext(ctx)` saat startup untuk memastikan PostgreSQL benar-benar bisa diakses.

Sesuai [[Kontrak REST API - Web-CRUD]], pelanggaran constraint di database harus mengembalikan **`409 Conflict`**, bukan `500`:
- **Kode SQLSTATE `"23505"` (`unique_violation`)**: duplikasi primary key (`nis` atau `nip` sudah terdaftar).
- **Kode SQLSTATE `"23503"` (`foreign_key_violation`)**: foreign key tidak ditemukan (`guru_nip` di `mapel` belum ada di tabel `guru`).

Kita buat helper `isPGError(err, code)` memakai `errors.As` terhadap `*pgconn.PgError`:

```go
// sekolah-api/db.go
package main

import (
	"context"
	"database/sql"
	"errors"
	"time"

	"github.com/jackc/pgx/v5/pgconn"
	_ "github.com/jackc/pgx/v5/stdlib"
)

const (
	pgErrUniqueViolation     = "23505"
	pgErrForeignKeyViolation = "23503"
)

func connectDB(ctx context.Context, dsn string) (*sql.DB, error) {
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		return nil, err
	}

	// Pengaturan connection pool dasar
	db.SetMaxOpenConns(10)
	db.SetMaxIdleConns(5)
	db.SetConnMaxLifetime(time.Hour)

	if err := db.PingContext(ctx); err != nil {
		_ = db.Close()
		return nil, err
	}

	return db, nil
}

// isPGError memeriksa apakah error berasal dari kode SQLSTATE PostgreSQL tertentu.
func isPGError(err error, code string) bool {
	var pgErr *pgconn.PgError
	if errors.As(err, &pgErr) {
		return pgErr.Code == code
	}
	return false
}
```

---

## 2.4 Placeholder `$1, $2` & `RETURNING id`

Dua hal penting yang membedakan query PostgreSQL dari MySQL:

1. **Placeholder parameter**: PostgreSQL memakai penomoran **`$1, $2, $3`** secara eksplisit, bukan `?`:
   ```go
   row := app.db.QueryRowContext(ctx,
       `SELECT nis, nama, tempat_lahir, tanggal_lahir, alamat FROM siswa WHERE nis = $1`,
       nis,
   )
   ```
2. **Mengambil ID hasil `INSERT`**: driver `pgx` melalui `database/sql` tidak memakai `res.LastInsertId()`. Sebagai gantinya, gunakan klausa **`RETURNING id`** bersama `QueryRowContext(...).Scan(&newID)`:
   ```go
   var newID int
   err := app.db.QueryRowContext(ctx,
       `INSERT INTO mapel (nama_pel, jumlah_jam, guru_nip, ruangan)
        VALUES ($1, $2, $3, $4)
        RETURNING id`,
       in.NamaPel, in.JumlahJam, in.GuruNIP, in.Ruangan,
   ).Scan(&newID)
   ```

---

## 2.5 Opsional: Koneksi Database NoSQL dengan MongoDB

Selain SQL relasional (PostgreSQL), kadang Anda ingin bereksperimen dengan database **NoSQL (Document Store)** seperti **MongoDB** tanpa mengubah kontrak JSON yang diterima frontend Vue.

### Perbandingan Singkat PostgreSQL vs MongoDB

| Aspek | PostgreSQL (SQL) | MongoDB (NoSQL) |
|---|---|---|
| **Model data** | Tabel & baris dengan skema tetap | Collection & dokumen BSON/JSON fleksibel |
| **Relasi & FK** | Didukung penuh (`FOREIGN KEY`, `ON DELETE CASCADE`, `JOIN`) | Tidak ada FK/cascade otomatis; dijaga di kode aplikasi (atau `$lookup`) |
| **Uniqueness** | `PRIMARY KEY` / `UNIQUE` constraint (error `23505`) | Unique Index (deteksi via `mongo.IsDuplicateKeyError`) |
| **Driver Go** | `database/sql` + `github.com/jackc/pgx/v5/stdlib` | `go.mongodb.org/mongo-driver/v2/mongo` |

### Menjalankan MongoDB & Memasang Driver

Contoh `docker-compose.yml` untuk MongoDB:

```yaml
# docker-compose.mongo.yml (opsional)
services:
  mongodb:
    image: mongo:7
    ports:
      - "27017:27017"
    volumes:
      - mongodata:/data/db

volumes:
  mongodata:
```

Pasang driver resmi MongoDB Go v2:

```bash
go get go.mongodb.org/mongo-driver/v2/mongo
```

### Contoh Koneksi, Index Unik, & Struct BSON (`mongo.go`)

```go
// sekolah-api/mongo.go (referensi opsional jika memakai MongoDB)
package main

import (
	"context"
	"time"

	"go.mongodb.org/mongo-driver/v2/bson"
	"go.mongodb.org/mongo-driver/v2/mongo"
	"go.mongodb.org/mongo-driver/v2/mongo/options"
)

// Contoh struct yang langsung mendukung tag JSON (HTTP) dan BSON (MongoDB).
type SiswaDoc struct {
	NIS          int    `json:"nis" bson:"nis"`
	Nama         string `json:"nama" bson:"nama"`
	TempatLahir  string `json:"tempat_lahir" bson:"tempat_lahir"`
	TanggalLahir string `json:"tanggal_lahir" bson:"tanggal_lahir"`
	Alamat       string `json:"alamat" bson:"alamat"`
}

func connectMongo(ctx context.Context, uri, dbName string) (*mongo.Client, *mongo.Database, error) {
	client, err := mongo.Connect(options.Client().ApplyURI(uri))
	if err != nil {
		return nil, nil, err
	}

	pingCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()
	if err := client.Ping(pingCtx, nil); err != nil {
		_ = client.Disconnect(context.Background())
		return nil, nil, err
	}

	db := client.Database(dbName)

	// Buat unique index agar nis & nip tidak bisa duplikat (setara PRIMARY KEY).
	_, err = db.Collection("siswa").Indexes().CreateOne(ctx, mongo.IndexModel{
		Keys:    bson.D{{Key: "nis", Value: 1}},
		Options: options.Index().SetUnique(true),
	})
	if err != nil {
		return nil, nil, err
	}

	_, err = db.Collection("guru").Indexes().CreateOne(ctx, mongo.IndexModel{
		Keys:    bson.D{{Key: "nip", Value: 1}},
		Options: options.Index().SetUnique(true),
	})
	if err != nil {
		return nil, nil, err
	}

	return client, db, nil
}
```

### Hal yang Harus Ditangani di Aplikasi jika Memakai MongoDB

1. **Deteksi Duplikat (`409 Conflict`)**: gunakan `mongo.IsDuplicateKeyError(err)` saat `InsertOne` atau `UpdateOne` pada field `nis` / `nip`.
2. **Data Tidak Ditemukan (`404 Not Found`)**: `FindOne(...).Decode(...)` mengembalikan `mongo.ErrNoDocuments` (padanan `sql.ErrNoRows`).
3. **Relasi `guru` ↔ `mapel` harus dijaga manual di Go**:
   - Saat `POST /api/mapel` atau `PUT /api/mapel/{id}`, cek dulu ke collection `guru` apakah `guru_nip` ada; bila tidak ada, balas `409 Conflict`.
   - Saat `PUT /api/guru/{nip}` mengubah `nip`, jalankan `UpdateMany` ke collection `mapel` untuk menyamakan `guru_nip` baru (menggantikan `ON UPDATE CASCADE`).
   - Saat `DELETE /api/guru/{nip}`, jalankan `DeleteMany` ke collection `mapel` dengan filter `guru_nip` (menggantikan `ON DELETE CASCADE`).
   - Untuk `id` auto-increment pada `mapel` (sesuai kontrak integer `1, 2, ...`), siapkan collection `counters` dengan `FindOneAndUpdate` `$inc` agar menghasilkan `id` integer berurutan.

---

## 2.6 Rangkuman

- Gunakan `database/sql` dengan driver `github.com/jackc/pgx/v5/stdlib` dan selalu panggil `db.PingContext`.
- Tangkap `*pgconn.PgError` via `errors.As` untuk kode `"23505"` (unique violation) dan `"23503"` (foreign key violation) agar bisa membalas HTTP `409 Conflict`.
- Query PostgreSQL memakai placeholder `$1, $2, ...` dan `INSERT ... RETURNING id`.
- Bila memilih **MongoDB (opsional)**, kontrak JSON frontend tetap sama, namun unique index, validasi `guru_nip`, dan cascade update/delete `mapel` harus ditangani di kode Go.

---

[← Bab sebelumnya](01-setup-dan-struktur-project.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya: Helper JSON Response & CORS →](03-helper-json-response-dan-cors.md)
