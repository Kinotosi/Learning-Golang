# Bab 00 — Cheatsheet Go: Dasar yang Sering Dipakai di CRUD API

[Kembali ke daftar isi](README.md) · [Bab berikutnya →](01-setup-dan-struktur-project.md)

Bab ini adalah rangkuman cepat sintaks dan standard library Go yang langsung dipakai saat membangun REST API CRUD **`sekolah-api`** (`Siswa`, `Guru`, `Mapel`, `Dashboard`) dengan PostgreSQL (`pgx`) dan opsional MongoDB.

> Cara pakai: jangan dihafal. Jadikan referensi cepat saat membaca atau mengetik kode dari Bab 01–08.

---

## 00.1 Struktur Program, `package main` Multi-File, & Perintah `go`

Di project `sekolah-api`, seluruh file `.go` berada dalam satu folder dan memakai `package main` yang sama, sehingga struct dan fungsi dapat langsung dipakai lintas file tanpa `import` antar folder.

```go
// sekolah-api/main.go
package main

import "fmt"

func main() {
	fmt.Println("sekolah-api siap")
}
```

Perintah yang paling sering dipakai:

```bash
go mod init sekolah-api               # buat go.mod
go get github.com/jackc/pgx/v5        # pasang driver PostgreSQL
go run .                              # jalankan semua file di package main
go build ./...                        # kompilasi
go test -v ./...                      # jalankan unit test
go mod tidy                           # rapikan go.mod & go.sum
go vet ./...                          # cek kesalahan umum statis
gofmt -w .                            # rapikan format kode
```

> Untuk project multi-file di folder saat ini, gunakan `go run .` (bukan `go run main.go`, karena `go run main.go` hanya mengompilasi satu file tersebut).

---

## 00.2 Variabel, Konstanta, & Zero Value

```go
var nama string = "Arga Dwi Ardinata" // deklarasi eksplisit
var nis int                           // zero value: 0
nip := "n201"                         // short declaration, tipe disimpulkan (string)

const (
	pgErrUniqueViolation     = "23505"
	pgErrForeignKeyViolation = "23503"
)
```

Zero value (nilai awal otomatis bila field struct atau variabel tidak diisi):

| Tipe | Zero value | Contoh dampak di CRUD |
|---|---|---|
| `string` | `""` | Field JSON yang tidak dikirim klien bernilai `""` |
| `int` | `0` | `nis` atau `jumlah_jam` yang tidak dikirim bernilai `0` |
| `bool` | `false` | `Success` default `false` |
| slice, map, pointer (`*sql.DB`) | `nil` | Slice `nil` di-encode JSON menjadi `null` (bukan `[]`) |

---

## 00.3 Tipe Data, Konversi, & String

Go tidak melakukan konversi tipe otomatis. Saat mengambil parameter URL (`/api/siswa/{nis}`) yang berupa `string`, ubah ke `int` dengan `strconv.Atoi`:

```go
import (
	"strconv"
	"strings"
)

nis, err := strconv.Atoi("101")       // 101, nil
nama := strings.TrimSpace("  Budi  ") // "Budi"
panjang := len("n201")                // 4 (cek len(nip) > 10 untuk VARCHAR(10))
totalMenit := jumlahJam * 45          // 3 * 45 = 135
```

---

## 00.4 Kontrol Alur

```go
// if dengan init statement (sangat sering dipakai untuk cek error langsung)
if err := decodeJSON(w, r, &in); err != nil {
	writeError(w, http.StatusBadRequest, err.Error())
	return
}

// for untuk membaca hasil query SQL baris per baris
for rows.Next() {
	var s Siswa
	if err := rows.Scan(&s.NIS, &s.Nama, &s.TempatLahir, &s.TanggalLahir, &s.Alamat); err != nil {
		return
	}
	items = append(items, s)
}

// for range untuk menjalankan table-driven test
for _, tc := range cases {
	t.Run(tc.name, func(t *testing.T) { /* ... */ })
}

// switch untuk bercabang
switch r.Method {
case http.MethodGet, http.MethodPost:
	// proses
default:
	// lainnya
}
```

---

## 00.5 Fungsi & Multiple Return

Fungsi di Go lazim mengembalikan dua nilai: hasil + indikator sukses (`bool`) atau `error`.

```go
// Mengembalikan (nilai, ok) saat parsing parameter path URL
func parseNISParam(r *http.Request) (int, bool) {
	nis, err := strconv.Atoi(r.PathValue("nis"))
	if err != nil || nis <= 0 {
		return 0, false
	}
	return nis, true
}

// Mengembalikan (*Mapel, error) saat query ke database
func (app *application) findMapelByID(ctx context.Context, id int) (*Mapel, error) {
	// ...
	return &m, nil
}
```

---

## 00.6 Error Handling (`errors.Is` & `errors.As`)

Error di Go adalah nilai biasa, bukan exception. Selalu periksa `if err != nil` segera setelah memanggil fungsi:

```go
import (
	"database/sql"
	"errors"

	"github.com/jackc/pgx/v5/pgconn"
)

// 1. errors.Is: cocokkan dengan sentinel error (nilai error tetap)
if errors.Is(err, sql.ErrNoRows) {
	writeError(w, http.StatusNotFound, "Data siswa tidak ditemukan")
	return
}

// 2. errors.As: ekstrak tipe struct error spesifik (misal error PostgreSQL)
func isPGError(err error, code string) bool {
	var pgErr *pgconn.PgError
	if errors.As(err, &pgErr) {
		return pgErr.Code == code // "23505" (unique) atau "23503" (foreign key)
	}
	return false
}
```

---

## 00.7 Struct, Method, Pointer Receiver, & Struct Tag

Struct dipakai sebagai model data, penampung dependensi (`application`), dan skema JSON/BSON:

```go
type Siswa struct {
	NIS          int    `json:"nis" bson:"nis"`
	Nama         string `json:"nama" bson:"nama"`
	TempatLahir  string `json:"tempat_lahir" bson:"tempat_lahir"`
	TanggalLahir string `json:"tanggal_lahir" bson:"tanggal_lahir"`
	Alamat       string `json:"alamat" bson:"alamat"`
}

type APIResponse struct {
	Success bool              `json:"success"`
	Message string            `json:"message"`
	Data    any               `json:"data,omitempty"`
	Errors  map[string]string `json:"errors,omitempty"` // tidak muncul di JSON jika kosong
}

// Pointer receiver (*application) agar handler menjadi method milik app
func (app *application) listSiswa(w http.ResponseWriter, r *http.Request) {
	// akses app.db dan app.logger
}

// Oper pointer (&in) agar fungsi sanitasi bisa mengubah field struct langsung
errs := sanitizeSiswa(&in)
```

---

## 00.8 Slice & Map

```go
// WAJIB inisialisasi slice kosong dengan make agar JSON menjadi [] bukan null
items := make([]Siswa, 0)
items = append(items, s)

// Map untuk menampung pesan error validasi per field
errs := make(map[string]string)
if in.NIS <= 0 {
	errs["nis"] = "NIS wajib diisi dan berupa angka positif (> 0)"
}
if len(errs) > 0 {
	writeValidationError(w, errs)
}
```

---

## 00.9 `defer` untuk Menutup Resource

`defer` memastikan pemanggilan pembersihan tetap dijalankan saat fungsi selesai (termasuk jika terjadi `return` lebih awal karena error):

```go
defer db.Close()     // di main.go setelah connectDB berhasil
defer cancel()       // di main.go untuk membebaskan context.WithTimeout
defer rows.Close()   // di listSiswa/listGuru/listMapel tepat setelah QueryContext berhasil
```

---

## 00.10 `context` & `time`

1. **`context.Context`**: diteruskan ke `QueryContext`, `QueryRowContext`, dan `ExecContext` memakai `r.Context()` agar query DB otomatis dibatalkan jika request HTTP terputus. Untuk startup koneksi DB, gunakan batas waktu dengan `context.WithTimeout`:
   ```go
   ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
   defer cancel()
   ```
2. **`time.Parse`**: di Go, layout format tanggal selalu memakai tanggal referensi **`2006-01-02`** (bukan `YYYY-MM-DD`):
   ```go
   _, err := time.Parse("2006-01-02", value) // validasi format YYYY-MM-DD
   ```

---

## 00.11 `net/http` (Go 1.22+) & Middleware

```go
// Routing method + path parameter bawaan Go 1.22+
mux := http.NewServeMux()
mux.HandleFunc("GET /api/siswa/{nis}", app.getSiswa)

// Di dalam handler:
nis := r.PathValue("nis")

// Batasi ukuran JSON body maksimal 1 MB:
r.Body = http.MaxBytesReader(w, r.Body, 1<<20)

// Pola middleware standar: func(http.Handler) http.Handler
func withCORS(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Access-Control-Allow-Origin", "*")
		if r.Method == http.MethodOptions {
			w.WriteHeader(http.StatusNoContent)
			return
		}
		next.ServeHTTP(w, r)
	})
}
```

---

## 00.12 `encoding/json`

```go
// Decode JSON dari request body ke struct
var in Siswa
if err := json.NewDecoder(r.Body).Decode(&in); err != nil {
	writeError(w, http.StatusBadRequest, "format JSON tidak valid")
	return
}

// Encode struct ke response HTTP (Header wajib di-set SEBELUM WriteHeader)
w.Header().Set("Content-Type", "application/json; charset=utf-8")
w.WriteHeader(http.StatusOK)
_ = json.NewEncoder(w).Encode(payload)
```

---

## 00.13 `database/sql` + PostgreSQL (`pgx`) & Catatan MongoDB

Empat operasi utama `database/sql` dengan driver `pgx` (placeholder `$1, $2, ...`):

| Operasi | Method | Keterangan |
|---|---|---|
| Ambil banyak baris | `db.QueryContext(ctx, sql, args...)` | Wajib `defer rows.Close()` dan cek `rows.Err()` |
| Ambil 1 baris / `COUNT(*)` / `RETURNING id` | `db.QueryRowContext(ctx, sql, args...).Scan(...)` | Error `sql.ErrNoRows` jika kosong → `404` |
| `INSERT` tanpa returning / `UPDATE` / `DELETE` | `db.ExecContext(ctx, sql, args...)` | Bisa cek `res.RowsAffected()` untuk `DELETE` |
| Cek koneksi saat startup | `db.PingContext(ctx)` | Pastikan DB aktif sebelum server mulai listen |

Contoh singkat `INSERT ... RETURNING id` (PostgreSQL tidak memakai `LastInsertId()`):

```go
var newID int
err := app.db.QueryRowContext(r.Context(),
	`INSERT INTO mapel (nama_pel, jumlah_jam, guru_nip, ruangan)
	 VALUES ($1, $2, $3, $4)
	 RETURNING id`,
	in.NamaPel, in.JumlahJam, in.GuruNIP, in.Ruangan,
).Scan(&newID)
```

> **Catatan Opsional MongoDB**: bila memilih NoSQL di Bab 02, padanan `sql.ErrNoRows` adalah `mongo.ErrNoDocuments`, sedangkan duplikat unique index (`nis`/`nip`) dideteksi lewat `mongo.IsDuplicateKeyError(err)`.

---

## 00.14 Testing Cepat (`testing` & `httptest`)

```go
func TestCreateSiswa_ValidationError(t *testing.T) {
	app := &application{logger: slog.New(slog.NewTextHandler(io.Discard, nil))}

	req := httptest.NewRequest(http.MethodPost, "/api/siswa", strings.NewReader(`{"nis":0}`))
	req.Header.Set("Content-Type", "application/json")
	rec := httptest.NewRecorder()

	app.routes().ServeHTTP(rec, req)

	if rec.Code != http.StatusBadRequest {
		t.Fatalf("mau 400, dapat %d", rec.Code)
	}
}
```

---

## 00.15 Jebakan Umum Pemula di CRUD API Go

| Jebakan | Penyebab / Solusi |
|---|---|
| `"data": null` saat tabel kosong | Pakai `make([]Siswa, 0)` daripada `var items []Siswa` |
| `DELETE` tidak memunculkan `"data": null` | Jangan pakai `omitempty` pada struct response yang perlu mengirim `null` |
| Header `Content-Type` tidak terbaca klien | `w.Header().Set(...)` harus dipanggil **sebelum** `w.WriteHeader(status)` |
| Salah layout tanggal di `time.Parse` | Di Go wajib `"2006-01-02"`, bukan `"YYYY-MM-DD"` |
| Lupa `defer rows.Close()` | Bisa menghabiskan connection pool saat trafik meningkat |
| Menulis ke map `nil` | Selalu buat map dengan `make(map[string]string)` sebelum mengisi key |
| Memakai `?` atau `LastInsertId()` di PostgreSQL | PostgreSQL memakai `$1, $2, ...` dan `RETURNING id` |
| Memakai `go run main.go` pada project multi-file | Gunakan `go run .` agar semua file `package main` ikut dikompilasi |

---

## 00.16 Peta Konsep Go → File Project `sekolah-api`

| Konsep | Dipakai di file |
|---|---|
| `package main`, `os.Getenv`, `http.ServeMux` Go 1.22+ | `main.go` (Bab 01) |
| `database/sql`, pool, `pgconn.PgError`, opsional `mongo` | `db.go` / `mongo.go` (Bab 02) |
| `encoding/json`, `http.MaxBytesReader`, `omitempty` | `response.go` (Bab 03) |
| Middleware `http.Handler`, `log/slog`, `time.Since` | `middleware.go` (Bab 03) |
| Struct tag `json`, `strings.TrimSpace`, `time.Parse("2006-01-02", ...)` | `models.go` (Bab 03) |
| `QueryContext`, `QueryRowContext`, `ExecContext`, `sql.ErrNoRows`, `make([]T, 0)` | `siswa.go`, `guru.go` (Bab 04–05) |
| `JOIN`, `RETURNING id`, `SELECT COUNT(*)` | `mapel.go`, `dashboard.go` (Bab 06) |
| `testing`, table-driven test, `httptest.NewRequest` / `NewRecorder` | `siswa_test.go` (Bab 07) |

---

[Kembali ke daftar isi](README.md) · [Bab berikutnya: Setup & Struktur Project →](01-setup-dan-struktur-project.md)
