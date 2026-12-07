# Bab 00 — Cheatsheet Go: Dasar yang Sering Dipakai

[Kembali ke daftar isi](../README.md) · [Bab berikutnya →](01-konsep-dasar.md)

Bab ini adalah rangkuman cepat dasar-dasar Go untuk Anda yang jarang memakainya. Isinya
konsep umum, tetapi contohnya memakai domain project contoh (`user`, `order`) agar nyambung
dengan [Bab 11](11-project-contoh-lengkap.md). Di akhir ada tabel pemetaan konsep ke file
project.

> Cara pakai: jangan dihafal. Jadikan referensi saat membaca bab-bab berikutnya.

## 00.1 Struktur program & `go.mod`

```go
package main // program yang bisa dijalankan memakai package main

import "fmt"

func main() {
	fmt.Println("hello")
}
```

```bash
go mod init example   # buat module (go.mod)
go run ./cmd/api      # jalankan
go build ./...        # kompilasi
go test ./...         # jalankan test
go mod tidy           # rapikan dependensi
go vet ./...          # cek kesalahan umum
gofmt -w .            # format kode
```

`go.mod` mendefinisikan nama module dan versi Go:

```go
module example

go 1.22
```

## 00.2 Variabel & konstanta

```go
var name string = "Budi" // deklarasi lengkap
var amount int64         // zero value: 0
age := 20                // short declaration, tipe disimpulkan
const MaxItems = 100     // konstanta

var a, b = 1, "dua"      // multiple assignment
a, b = 2, "tiga"         // tukar/ubah nilai
```

Zero value (nilai default saat tidak diisi):

| Tipe | Zero value |
|---|---|
| `string` | `""` |
| `int`, `int64` | `0` |
| `bool` | `false` |
| `float64` | `0` |
| pointer, slice, map, interface | `nil` |

`iota` untuk konstanta berurutan:

```go
type Status int

const (
	StatusCreated Status = iota // 0
	StatusPaid                  // 1
	StatusShipped               // 2
)
```

## 00.3 Tipe data & konversi

```go
var (
	s   string  = "teks"
	n   int     = 42
	f   float64 = 3.14
	ok  bool    = true
	b   byte    = 'A' // alias uint8
	r   rune    = '好' // alias int32, satu karakter Unicode
)

// konversi harus eksplisit
i := int64(n)
fl := float64(n)
str := strconv.Itoa(n) // int -> string
```

## 00.4 String

```go
import (
	"fmt"
	"strconv"
	"strings"
)

fmt.Sprintf("user %s punya %d order", "Budi", 3)
strings.ToLower("BUDI")          // "budi"
strings.TrimSpace("  x  ")       // "x"
strings.Contains("hello", "ell") // true
strconv.Itoa(123)                // "123"
strconv.Atoi("123")              // 123, err
```

## 00.5 Kontrol alur

```go
// if dengan init statement
if u, err := svc.Get(ctx, id); err != nil {
	return err
} else {
	fmt.Println(u.Name)
}

// for adalah satu-satunya loop di Go
for i := 0; i < 3; i++ { }      // mirip C
for i < 10 { i++ }              // mirip while
for { break }                   // loop tak terbatas

for i, v := range items { }     // index + value
for _, v := range items { }     // abaikan index

switch status {
case "created":
	fmt.Println("baru")
case "paid", "shipped":
	fmt.Println("jalan")
default:
	fmt.Println("lain")
}

// type switch
switch v := x.(type) {
case string:
	fmt.Println(v)
case int:
	fmt.Println(v)
}
```

## 00.6 Fungsi

```go
func Add(a, b int) int { return a + b }

// multiple return (idiomatik untuk value + error)
func Find(ctx context.Context, id string) (*User, error) {
	return nil, nil
}

// named return
func split(sum int) (x, y int) {
	x = sum / 2
	y = sum - x
	return // otomatis mengembalikan x, y
}

// variadic
func Sum(nums ...int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

// closure
add := func(a, b int) int { return a + b }
```

## 00.7 Error handling

Error adalah nilai biasa, bukan exception.

```go
import "errors"

var ErrNotFound = errors.New("user not found") // sentinel error

func (r *repo) Find(id string) (*User, error) {
	if id == "" {
		return nil, ErrNotFound
	}
	return &User{ID: id}, nil
}

// membungkus error dengan konteks, %w menjaga rantai error
return nil, fmt.Errorf("find user %s: %w", id, err)

// memeriksa error
if errors.Is(err, ErrNotFound) {
	// tangani
}

var appErr *apperror.AppError
if errors.As(err, &appErr) {
	// ambil appErr.Status
}
```

Aturan praktis: selalu periksa `if err != nil` tepat setelah pemanggilan.

## 00.8 Struct, method, pointer

```go
type User struct {
	ID    string
	Name  string
	Email string
}

// literal
u := User{ID: "u-1", Name: "Budi"}
p := &User{ID: "u-2"} // pointer

// method value receiver (tidak mengubah struct)
func (u User) Display() string { return u.Name }

// method pointer receiver (bisa mengubah struct)
func (u *User) Rename(n string) { u.Name = n }

u.Rename("Budi Baru") // Go otomatis mengambil alamat
```

| Receiver | Kapan dipakai |
|---|---|
| `(u User)` | Tidak mengubah data, struct kecil |
| `(u *User)` | Mengubah data / struct besar / konsisten |

## 00.9 Interface

Interface di Go **implicit**: sebuah tipe memenuhinya cukup dengan memiliki method yang cocok.

```go
// didefinisikan konsumen
type UserReader interface {
	UserExists(ctx context.Context, userID string) (bool, error)
}

// user.Service otomatis memenuhi UserReader tanpa kata kunci apa pun
var _ UserReader = (*user.Service)(nil) // cek compile-time

// type assertion
r, ok := x.(UserReader)

// any = interface{} (tipe apa saja)
func log(v any) { fmt.Println(v) }
```

## 00.10 Slice & map

```go
// slice
s := []int{1, 2, 3}
s = append(s, 4)
n := len(s)
c := cap(s)
sub := s[1:3] // {2,3}

s2 := make([]string, 0, 10) // len 0, cap 10

// map
m := map[string]int{"a": 1}
m["b"] = 2
v, ok := m["a"] // comma-ok
delete(m, "a")

m2 := make(map[string]int) // WAJIB make sebelum menulis
```

> Jebakan: menulis ke map `nil` akan panic. Selalu `make` dulu.

## 00.11 Package & export

- Nama diawali **huruf kapital** = diekspor (publik). Huruf kecil = privat.
- `internal/` tidak bisa diimpor dari luar subtree-nya.

```go
// internal/user/service.go
package user

type Service struct{}        // publik
type repository interface{}  // privat (tidak diekspor)
```

```go
import "example/internal/user" // impor package lain
```

## 00.12 Concurrency dasar

```go
// goroutine
go doSomething()

// channel
ch := make(chan int)       // unbuffered
ch := make(chan int, 10)   // buffered
ch <- 1                    // kirim
v := <-ch                  // terima
close(ch)

// select (pilih channel yang siap)
select {
case v := <-ch:
	fmt.Println(v)
case <-time.After(time.Second):
	fmt.Println("timeout")
}

// WaitGroup menunggu sekumpulan goroutine
var wg sync.WaitGroup
wg.Add(1)
go func() {
	defer wg.Done()
	// kerja
}()
wg.Wait()

// Mutex melindungi data bersama
var mu sync.Mutex
mu.Lock()
counter++
mu.Unlock()
```

## 00.13 `defer`, `panic`, `recover`

```go
// defer dijalankan saat fungsi selesai (LIFO)
f, err := os.Open("file.txt")
if err != nil {
	return err
}
defer f.Close()

// panic untuk kondisi fatal, recover untuk menangkap (hati-hati)
defer func() {
	if r := recover(); r != nil {
		log.Printf("panic: %v", r)
	}
}()
```

## 00.14 `context`

```go
import "context"

ctx := context.Background()

// timeout
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()

// diteruskan sebagai parameter pertama
func (s *Service) Get(ctx context.Context, id string) (*User, error)
```

## 00.15 Standard library yang sering dipakai

| Package | Kegunaan |
|---|---|
| `fmt` | format & cetak |
| `strings` | manipulasi string |
| `strconv` | konversi string ↔ angka |
| `time` | waktu & durasi |
| `encoding/json` | marshal/unmarshal JSON |
| `net/http` | server & klien HTTP |
| `database/sql` | akses database |
| `log/slog` | logging terstruktur |
| `errors` | membuat/memeriksa error |
| `context` | pembatalan & timeout |
| `testing` | unit test |

Contoh JSON:

```go
type userResponse struct {
	ID   string `json:"id"`
	Name string `json:"name"`
}

b, _ := json.Marshal(userResponse{ID: "u-1", Name: "Budi"})
var out userResponse
_ = json.Unmarshal(b, &out)
```

Contoh HTTP handler (Go 1.22+, method + path pattern):

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /users/{id}", func(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")
	_ = id
})
```

## 00.16 Pola umum

```go
// constructor NewX
func NewService(repo Repository, users UserReader) *Service {
	return &Service{repo: repo, users: users}
}

// dependency injection manual: rakit di cmd/
userSvc := user.NewService(userRepo)
orderSvc := order.NewService(orderRepo, userSvc)
```

## 00.17 Testing cepat

```go
func TestAdd(t *testing.T) {
	got := Add(1, 2)
	if got != 3 {
		t.Fatalf("mau 3, dapat %d", got)
	}
}

// table-driven
func TestAddTable(t *testing.T) {
	cases := []struct{ a, b, want int }{
		{1, 2, 3},
		{0, 0, 0},
	}
	for _, c := range cases {
		if got := Add(c.a, c.b); got != c.want {
			t.Errorf("Add(%d,%d)=%d, mau %d", c.a, c.b, got, c.want)
		}
	}
}
```

Menjalankan:

```bash
go test ./...
go test -race ./...
go test -run TestAdd ./...
```

## 00.18 Jebakan umum pemula

| Jebakan | Penjelasan |
|---|---|
| Unused variable/import | **Error kompilasi**, bukan peringatan |
| Menulis ke map `nil` | Panic; selalu `make` |
| Slice aliasing | `append`/slicing bisa berbagi backing array |
| Capture variabel loop (Go < 1.22) | Semua closure melihat nilai terakhir; salin ke variabel lokal |
| `defer` argumen dievaluasi saat defer | Bukan saat fungsi selesai |
| Mengabaikan `error` | Bikin bug tersembunyi |
| Goroutine tanpa sinkronisasi | Program bisa selesai sebelum goroutine jalan |

## 00.19 Peta konsep Go → project contoh (Bab 11)

| Konsep | Dipakai di project contoh |
|---|---|
| `package main` + `func main` | `cmd/api/main.go` |
| Struct + method | `user.User`, `order.Order` |
| Pointer receiver | `*user.Service`, `*order.PostgresRepository` |
| Interface implicit | `order.UserReader` dipenuhi `user.Service` |
| Constructor `NewX` + DI | `user.NewService`, `order.NewService`, wiring di `main.go` |
| Error sentinel + wrapping | `user.ErrNotFound`, `order.ErrUserNotFound` |
| `errors.Is` | `mapUserError`, `mapOrderError` di handler |
| `context.Context` | semua method service & repository |
| `database/sql` | `user/postgres.go`, `order/postgres.go` |
| `net/http` + `PathValue` | `handler.go` tiap modul |
| `encoding/json` | decode request & encode response di handler |
| `log/slog` | `internal/shared/logger/logger.go` |
| `testing` + fake interface | `order/service_test.go` |
| `internal/` | seluruh `internal/user`, `internal/order` |
| `defer` | `defer db.Close()`, `defer rows.Close()` |
| `time` | `time.Now().UTC()`, `ReadHeaderTimeout` |

---

[Kembali ke daftar isi](../README.md) · [Bab berikutnya: Konsep Dasar →](01-konsep-dasar.md)
