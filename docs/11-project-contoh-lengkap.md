# Bab 11 — Project Contoh Lengkap (Go + PostgreSQL)

[← Bab sebelumnya](10-latihan.md) · [Kembali ke daftar isi](../README.md)

Bab ini berisi **project contoh lengkap** dalam bentuk code block. Semua file ditampilkan
lengkap dengan header path. Salin setiap blok ke file sesuai path-nya, lalu jalankan.

Project: dua modul domain (`user`, `order`) dengan PostgreSQL. Modul `order` mengakses `user`
**hanya lewat interface** yang didefinisikan di `order` sendiri — tidak ada import silang.

## 11.1 Struktur akhir project

```text
example/
├── go.mod
├── Makefile
├── docker-compose.yml
├── migrations/
│   ├── 0001_user.up.sql
│   ├── 0001_user.down.sql
│   ├── 0002_order.up.sql
│   └── 0002_order.down.sql
├── cmd/
│   └── api/
│       └── main.go
└── internal/
    ├── shared/
    │   ├── apperror/error.go
    │   ├── database/postgres.go
    │   ├── httpx/respond.go
    │   ├── httpx/middleware.go
    │   ├── id/id.go
    │   └── logger/logger.go
    ├── user/
    │   ├── user.go
    │   ├── repository.go
    │   ├── postgres.go
    │   ├── service.go
    │   └── handler.go
    └── order/
        ├── order.go
        ├── repository.go
        ├── postgres.go
        ├── service.go
        └── handler.go
```

Arah ketergantungan:

```text
cmd/api  ──▶ user, order, shared
order    ──▶ shared        (dan order.UserReader, kontrak miliknya sendiri)
user     ──▶ shared
shared   ──▶ (tidak mengimpor domain)
```

## 11.2 Prasyarat

- Go 1.22+ (fitur `net/http` method pattern & `PathValue`)
- Docker + Docker Compose
- `psql` (untuk migrasi) — opsional, bisa pakai tool migrasi lain

## 11.3 `go.mod`

```go
// example/go.mod
module example

go 1.22

require github.com/jackc/pgx/v5 v5.5.5
```

> Setelah semua file dibuat, jalankan `go mod tidy` untuk melengkapi `go.sum` dan dependensi
> transitif pgx.

## 11.4 `docker-compose.yml`

```yaml
# example/docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
```

## 11.5 Migrasi

Schema dipisah per modul. Perhatikan `"order"` dikutip karena `order` adalah reserved word SQL.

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
    user_id    UUID        NOT NULL,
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

> `user_id` **tidak** diberi foreign key ke `"user".users` — ini disengaja agar boundary
> data tetap terjaga (lihat [Bab 06](06-boundary-data-dan-persistensi.md)).

## 11.6 Shared kernel

### `internal/shared/apperror/error.go`

```go
// example/internal/shared/apperror/error.go
package apperror

import (
	"errors"
	"net/http"
)

type AppError struct {
	Code    string
	Message string
	Status  int
}

func (e *AppError) Error() string { return e.Message }

func New(code, message string, status int) *AppError {
	return &AppError{Code: code, Message: message, Status: status}
}

func NotFound(msg string) *AppError   { return New("not_found", msg, http.StatusNotFound) }
func Conflict(msg string) *AppError   { return New("conflict", msg, http.StatusConflict) }
func BadRequest(msg string) *AppError { return New("bad_request", msg, http.StatusBadRequest) }

func Status(err error) int {
	var appErr *AppError
	if errors.As(err, &appErr) {
		return appErr.Status
	}
	return http.StatusInternalServerError
}

func Code(err error) string {
	var appErr *AppError
	if errors.As(err, &appErr) {
		return appErr.Code
	}
	return "internal_error"
}
```

### `internal/shared/database/postgres.go`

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

### `internal/shared/httpx/respond.go`

```go
// example/internal/shared/httpx/respond.go
package httpx

import (
	"encoding/json"
	"net/http"

	"example/internal/shared/apperror"
)

type errorBody struct {
	Code    string `json:"code"`
	Message string `json:"message"`
}

func JSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	if v != nil {
		_ = json.NewEncoder(w).Encode(v)
	}
}

func Error(w http.ResponseWriter, err error) {
	status := apperror.Status(err)
	code := apperror.Code(err)

	message := "internal server error"
	if status != http.StatusInternalServerError {
		message = err.Error()
	}

	JSON(w, status, errorBody{Code: code, Message: message})
}
```

### `internal/shared/httpx/middleware.go`

```go
// example/internal/shared/httpx/middleware.go
package httpx

import (
	"log/slog"
	"net/http"
	"time"
)

func Logging(logger *slog.Logger, next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		next.ServeHTTP(w, r)
		logger.Info("request",
			"method", r.Method,
			"path", r.URL.Path,
			"duration_ms", time.Since(start).Milliseconds(),
		)
	})
}
```

### `internal/shared/id/id.go`

```go
// example/internal/shared/id/id.go
package id

import (
	"crypto/rand"
	"fmt"
)

// New menghasilkan ID acak berformat UUID v4-like tanpa dependensi eksternal.
func New() string {
	b := make([]byte, 16)
	if _, err := rand.Read(b); err != nil {
		panic(err)
	}
	b[6] = (b[6] & 0x0f) | 0x40
	b[8] = (b[8] & 0x3f) | 0x80
	return fmt.Sprintf("%x-%x-%x-%x-%x", b[0:4], b[4:6], b[6:8], b[8:10], b[10:16])
}
```

### `internal/shared/logger/logger.go`

```go
// example/internal/shared/logger/logger.go
package logger

import (
	"log/slog"
	"os"
)

func New() *slog.Logger {
	return slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelInfo,
	}))
}
```

## 11.7 Modul `user`

### `internal/user/user.go`

```go
// example/internal/user/user.go
package user

import (
	"errors"
	"time"
)

var (
	ErrNotFound     = errors.New("user not found")
	ErrEmailTaken   = errors.New("email already taken")
	ErrInvalidInput = errors.New("invalid input")
)

type User struct {
	ID        string
	Name      string
	Email     string
	CreatedAt time.Time
}
```

### `internal/user/repository.go`

```go
// example/internal/user/repository.go
package user

import "context"

type Repository interface {
	Save(ctx context.Context, u *User) error
	FindByID(ctx context.Context, id string) (*User, error)
	FindByEmail(ctx context.Context, email string) (*User, error)
}
```

### `internal/user/postgres.go`

```go
// example/internal/user/postgres.go
package user

import (
	"context"
	"database/sql"
	"errors"
)

type PostgresRepository struct {
	db *sql.DB
}

func NewPostgresRepository(db *sql.DB) *PostgresRepository {
	return &PostgresRepository{db: db}
}

func (r *PostgresRepository) Save(ctx context.Context, u *User) error {
	_, err := r.db.ExecContext(ctx,
		`INSERT INTO "user".users (id, name, email, created_at)
		 VALUES ($1, $2, $3, $4)`,
		u.ID, u.Name, u.Email, u.CreatedAt,
	)
	return err
}

func (r *PostgresRepository) FindByID(ctx context.Context, id string) (*User, error) {
	return r.findOne(ctx,
		`SELECT id, name, email, created_at FROM "user".users WHERE id = $1`, id)
}

func (r *PostgresRepository) FindByEmail(ctx context.Context, email string) (*User, error) {
	return r.findOne(ctx,
		`SELECT id, name, email, created_at FROM "user".users WHERE email = $1`, email)
}

func (r *PostgresRepository) findOne(ctx context.Context, query string, arg any) (*User, error) {
	var u User
	err := r.db.QueryRowContext(ctx, query, arg).Scan(&u.ID, &u.Name, &u.Email, &u.CreatedAt)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, ErrNotFound
	}
	if err != nil {
		return nil, err
	}
	return &u, nil
}
```

### `internal/user/service.go`

```go
// example/internal/user/service.go
package user

import (
	"context"
	"errors"
	"strings"
	"time"

	"example/internal/shared/id"
)

type Service struct {
	repo Repository
}

func NewService(repo Repository) *Service {
	return &Service{repo: repo}
}

type CreateInput struct {
	Name  string
	Email string
}

func (s *Service) Create(ctx context.Context, in CreateInput) (*User, error) {
	name := strings.TrimSpace(in.Name)
	email := strings.ToLower(strings.TrimSpace(in.Email))
	if name == "" || email == "" {
		return nil, ErrInvalidInput
	}

	_, err := s.repo.FindByEmail(ctx, email)
	if err == nil {
		return nil, ErrEmailTaken
	}
	if !errors.Is(err, ErrNotFound) {
		return nil, err
	}

	u := &User{
		ID:        id.New(),
		Name:      name,
		Email:     email,
		CreatedAt: time.Now().UTC(),
	}
	if err := s.repo.Save(ctx, u); err != nil {
		return nil, err
	}
	return u, nil
}

func (s *Service) Get(ctx context.Context, userID string) (*User, error) {
	return s.repo.FindByID(ctx, userID)
}

// UserExists memenuhi kontrak order.UserReader (interface implicit).
// Modul user TIDAK mengimpor package order; kecocokan terjadi otomatis.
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

### `internal/user/handler.go`

```go
// example/internal/user/handler.go
package user

import (
	"encoding/json"
	"errors"
	"net/http"

	"example/internal/shared/apperror"
	"example/internal/shared/httpx"
)

type Handler struct {
	svc *Service
}

func NewHandler(svc *Service) *Handler {
	return &Handler{svc: svc}
}

func (h *Handler) Register(mux *http.ServeMux) {
	mux.HandleFunc("POST /users", h.Create)
	mux.HandleFunc("GET /users/{id}", h.Get)
}

type createUserRequest struct {
	Name  string `json:"name"`
	Email string `json:"email"`
}

type userResponse struct {
	ID    string `json:"id"`
	Name  string `json:"name"`
	Email string `json:"email"`
}

func (h *Handler) Create(w http.ResponseWriter, r *http.Request) {
	var req createUserRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		httpx.Error(w, apperror.BadRequest("invalid json body"))
		return
	}

	u, err := h.svc.Create(r.Context(), CreateInput{Name: req.Name, Email: req.Email})
	if err != nil {
		httpx.Error(w, mapUserError(err))
		return
	}
	httpx.JSON(w, http.StatusCreated, toUserResponse(u))
}

func (h *Handler) Get(w http.ResponseWriter, r *http.Request) {
	u, err := h.svc.Get(r.Context(), r.PathValue("id"))
	if err != nil {
		httpx.Error(w, mapUserError(err))
		return
	}
	httpx.JSON(w, http.StatusOK, toUserResponse(u))
}

func toUserResponse(u *User) userResponse {
	return userResponse{ID: u.ID, Name: u.Name, Email: u.Email}
}

func mapUserError(err error) error {
	switch {
	case errors.Is(err, ErrNotFound):
		return apperror.NotFound(err.Error())
	case errors.Is(err, ErrEmailTaken):
		return apperror.Conflict(err.Error())
	case errors.Is(err, ErrInvalidInput):
		return apperror.BadRequest(err.Error())
	default:
		return err
	}
}
```

## 11.8 Modul `order`

Perhatikan `UserReader` didefinisikan **di modul order**, dan modul ini tidak mengimpor `user`.

### `internal/order/order.go`

```go
// example/internal/order/order.go
package order

import (
	"errors"
	"time"
)

var (
	ErrNotFound     = errors.New("order not found")
	ErrUserNotFound = errors.New("user not found")
	ErrInvalidInput = errors.New("invalid input")
)

const (
	StatusCreated   = "created"
	StatusCancelled = "cancelled"
)

type Order struct {
	ID        string
	UserID    string
	Amount    int64
	Status    string
	CreatedAt time.Time
}
```

### `internal/order/repository.go`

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

### `internal/order/postgres.go`

```go
// example/internal/order/postgres.go
package order

import (
	"context"
	"database/sql"
	"errors"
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
	return scanOrder(row)
}

func (r *PostgresRepository) ListByUser(ctx context.Context, userID string) ([]Order, error) {
	rows, err := r.db.QueryContext(ctx,
		`SELECT id, user_id, amount, status, created_at
		   FROM "order".orders WHERE user_id = $1 ORDER BY created_at DESC`, userID)
	if err != nil {
		return nil, err
	}
	defer rows.Close()

	var orders []Order
	for rows.Next() {
		var o Order
		if err := rows.Scan(&o.ID, &o.UserID, &o.Amount, &o.Status, &o.CreatedAt); err != nil {
			return nil, err
		}
		orders = append(orders, o)
	}
	return orders, rows.Err()
}

type rowScanner interface {
	Scan(dest ...any) error
}

func scanOrder(row rowScanner) (*Order, error) {
	var o Order
	err := row.Scan(&o.ID, &o.UserID, &o.Amount, &o.Status, &o.CreatedAt)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, ErrNotFound
	}
	if err != nil {
		return nil, err
	}
	return &o, nil
}
```

### `internal/order/service.go`

```go
// example/internal/order/service.go
package order

import (
	"context"
	"time"

	"example/internal/shared/id"
)

// UserReader adalah kontrak milik KONSUMEN (order).
// Modul user yang mengimplementasikannya, bukan sebaliknya.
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

type CreateInput struct {
	UserID string
	Amount int64
}

func (s *Service) Create(ctx context.Context, in CreateInput) (*Order, error) {
	if in.UserID == "" || in.Amount <= 0 {
		return nil, ErrInvalidInput
	}

	exists, err := s.users.UserExists(ctx, in.UserID)
	if err != nil {
		return nil, err
	}
	if !exists {
		return nil, ErrUserNotFound
	}

	o := &Order{
		ID:        id.New(),
		UserID:    in.UserID,
		Amount:    in.Amount,
		Status:    StatusCreated,
		CreatedAt: time.Now().UTC(),
	}
	if err := s.repo.Save(ctx, o); err != nil {
		return nil, err
	}
	return o, nil
}

func (s *Service) Get(ctx context.Context, orderID string) (*Order, error) {
	return s.repo.FindByID(ctx, orderID)
}

func (s *Service) ListByUser(ctx context.Context, userID string) ([]Order, error) {
	return s.repo.ListByUser(ctx, userID)
}
```

### `internal/order/handler.go`

```go
// example/internal/order/handler.go
package order

import (
	"encoding/json"
	"errors"
	"net/http"
	"time"

	"example/internal/shared/apperror"
	"example/internal/shared/httpx"
)

type Handler struct {
	svc *Service
}

func NewHandler(svc *Service) *Handler {
	return &Handler{svc: svc}
}

func (h *Handler) Register(mux *http.ServeMux) {
	mux.HandleFunc("POST /orders", h.Create)
	mux.HandleFunc("GET /orders/{id}", h.Get)
	mux.HandleFunc("GET /users/{id}/orders", h.ListByUser)
}

type createOrderRequest struct {
	UserID string `json:"user_id"`
	Amount int64  `json:"amount"`
}

type orderResponse struct {
	ID        string `json:"id"`
	UserID    string `json:"user_id"`
	Amount    int64  `json:"amount"`
	Status    string `json:"status"`
	CreatedAt string `json:"created_at"`
}

func (h *Handler) Create(w http.ResponseWriter, r *http.Request) {
	var req createOrderRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		httpx.Error(w, apperror.BadRequest("invalid json body"))
		return
	}

	o, err := h.svc.Create(r.Context(), CreateInput{UserID: req.UserID, Amount: req.Amount})
	if err != nil {
		httpx.Error(w, mapOrderError(err))
		return
	}
	httpx.JSON(w, http.StatusCreated, toOrderResponse(o))
}

func (h *Handler) Get(w http.ResponseWriter, r *http.Request) {
	o, err := h.svc.Get(r.Context(), r.PathValue("id"))
	if err != nil {
		httpx.Error(w, mapOrderError(err))
		return
	}
	httpx.JSON(w, http.StatusOK, toOrderResponse(o))
}

func (h *Handler) ListByUser(w http.ResponseWriter, r *http.Request) {
	orders, err := h.svc.ListByUser(r.Context(), r.PathValue("id"))
	if err != nil {
		httpx.Error(w, mapOrderError(err))
		return
	}

	resp := make([]orderResponse, 0, len(orders))
	for i := range orders {
		resp = append(resp, toOrderResponse(&orders[i]))
	}
	httpx.JSON(w, http.StatusOK, resp)
}

func toOrderResponse(o *Order) orderResponse {
	return orderResponse{
		ID:        o.ID,
		UserID:    o.UserID,
		Amount:    o.Amount,
		Status:    o.Status,
		CreatedAt: o.CreatedAt.Format(time.RFC3339),
	}
}

func mapOrderError(err error) error {
	switch {
	case errors.Is(err, ErrNotFound):
		return apperror.NotFound(err.Error())
	case errors.Is(err, ErrUserNotFound):
		return apperror.BadRequest(err.Error())
	case errors.Is(err, ErrInvalidInput):
		return apperror.BadRequest(err.Error())
	default:
		return err
	}
}
```

## 11.9 Composition root: `cmd/api/main.go`

```go
// example/cmd/api/main.go
package main

import (
	"context"
	"log"
	"net/http"
	"os"
	"time"

	"example/internal/order"
	"example/internal/shared/database"
	"example/internal/shared/httpx"
	"example/internal/shared/logger"
	"example/internal/user"
)

func main() {
	dsn := env("DATABASE_URL", "postgres://app:app@localhost:5432/app?sslmode=disable")
	addr := env("HTTP_ADDR", ":8080")

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	db, err := database.Connect(ctx, dsn)
	if err != nil {
		log.Fatalf("connect db: %v", err)
	}
	defer db.Close()

	logg := logger.New()

	// --- rakit modul user ---
	userRepo := user.NewPostgresRepository(db)
	userSvc := user.NewService(userRepo)
	userHandler := user.NewHandler(userSvc)

	// --- rakit modul order ---
	// userSvc disuntikkan sebagai order.UserReader (interface implicit).
	orderRepo := order.NewPostgresRepository(db)
	orderSvc := order.NewService(orderRepo, userSvc)
	orderHandler := order.NewHandler(orderSvc)

	mux := http.NewServeMux()
	userHandler.Register(mux)
	orderHandler.Register(mux)

	srv := &http.Server{
		Addr:              addr,
		Handler:           httpx.Logging(logg, mux),
		ReadHeaderTimeout: 5 * time.Second,
	}

	logg.Info("server start", "addr", addr)
	if err := srv.ListenAndServe(); err != nil {
		log.Fatalf("server: %v", err)
	}
}

func env(key, fallback string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return fallback
}
```

## 11.10 `Makefile`

> Penting: baris perintah Makefile harus diawali **TAB**, bukan spasi.

```makefile
# example/Makefile
DB_URL ?= postgres://app:app@localhost:5432/app?sslmode=disable

.PHONY: up down tidy run test migrate-up migrate-down

up:
	docker compose up -d

down:
	docker compose down -v

tidy:
	go mod tidy

run:
	DATABASE_URL="$(DB_URL)" go run ./cmd/api

test:
	go test ./...

migrate-up:
	psql "$(DB_URL)" -f migrations/0001_user.up.sql
	psql "$(DB_URL)" -f migrations/0002_order.up.sql

migrate-down:
	psql "$(DB_URL)" -f migrations/0002_order.down.sql
	psql "$(DB_URL)" -f migrations/0001_user.down.sql
```

## 11.11 Langkah menjalankan

```bash
# 1. masuk ke folder project (yang berisi go.mod)
cd example

# 2. unduh dependensi
go mod tidy

# 3. nyalakan PostgreSQL
docker compose up -d

# 4. tunggu postgres siap, lalu jalankan migrasi
make migrate-up

# 5. jalankan aplikasi
make run
```

Server berjalan di `http://localhost:8080`.

## 11.12 Uji coba dengan curl

Buat user:

```bash
curl -s -X POST http://localhost:8080/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"Budi","email":"budi@example.com"}'
```

Contoh respons:

```json
{"id":"8f3c1b2a-...-9d","name":"Budi","email":"budi@example.com"}
```

Simpan `id` user, lalu buat order (ganti `<USER_ID>`):

```bash
curl -s -X POST http://localhost:8080/orders \
  -H 'Content-Type: application/json' \
  -d '{"user_id":"<USER_ID>","amount":150000}'
```

Ambil order:

```bash
curl -s http://localhost:8080/orders/<ORDER_ID>
```

Daftar order milik user:

```bash
curl -s http://localhost:8080/users/<USER_ID>/orders
```

Uji validasi boundary: order dengan user yang tidak ada akan ditolak modul `order` setelah
memverifikasi lewat kontrak `UserReader`:

```bash
curl -s -X POST http://localhost:8080/orders \
  -H 'Content-Type: application/json' \
  -d '{"user_id":"00000000-0000-0000-0000-000000000000","amount":1000}'
# {"code":"bad_request","message":"user not found"}
```

## 11.13 Menjalankan test

Tambahkan test unit sederhana untuk membuktikan `order` tidak bergantung pada `user`:

```go
// example/internal/order/service_test.go
package order

import (
	"context"
	"errors"
	"testing"
)

type fakeRepo struct {
	saved *Order
}

func (f *fakeRepo) Save(_ context.Context, o *Order) error { f.saved = o; return nil }
func (f *fakeRepo) FindByID(context.Context, string) (*Order, error) { return nil, ErrNotFound }
func (f *fakeRepo) ListByUser(context.Context, string) ([]Order, error) { return nil, nil }

type fakeUserReader struct {
	exists bool
	err    error
}

func (f fakeUserReader) UserExists(context.Context, string) (bool, error) {
	return f.exists, f.err
}

func TestService_Create_UserNotFound(t *testing.T) {
	svc := NewService(&fakeRepo{}, fakeUserReader{exists: false})

	_, err := svc.Create(context.Background(), CreateInput{UserID: "u-1", Amount: 100})
	if !errors.Is(err, ErrUserNotFound) {
		t.Fatalf("mau ErrUserNotFound, dapat %v", err)
	}
}

func TestService_Create_Success(t *testing.T) {
	repo := &fakeRepo{}
	svc := NewService(repo, fakeUserReader{exists: true})

	o, err := svc.Create(context.Background(), CreateInput{UserID: "u-1", Amount: 100})
	if err != nil {
		t.Fatalf("tak mau error, dapat %v", err)
	}
	if repo.saved == nil || repo.saved.Amount != 100 {
		t.Fatalf("order tidak tersimpan dengan benar")
	}
	if o.Status != StatusCreated {
		t.Fatalf("status salah: %s", o.Status)
	}
}
```

Jalankan:

```bash
make test
```

## 11.14 Bukti boundary terjaga

Cek bahwa modul `order` tidak mengimpor `user`:

```bash
go list -deps ./internal/order | grep "example/internal/user" && echo "BOCOR!" || echo "OK, boundary aman"
```

Cek `shared` tidak mengimpor domain:

```bash
go list -deps ./internal/shared/... | grep "example/internal/\(user\|order\)" && echo "BOCOR!" || echo "OK"
```

Untuk penegakan otomatis, tambahkan `scripts/check-imports.sh` seperti pada
[Bab 08](08-menjaga-boundary.md).

## 11.15 Yang bisa dikembangkan

- Ganti in-memory test dengan integration test (build tag `integration`).
- Tambah modul `payment` yang berlangganan event `order.created`.
- Tambah event bus in-process (`internal/shared/eventbus`).
- Tambah `context` timeout per request dan graceful shutdown.
- Tambah OpenTelemetry untuk tracing.

## 11.16 Ringkasan

- Dua modul domain dengan schema terpisah; tanpa FK/JOIN lintas modul.
- `order` bergantung pada interface `UserReader` miliknya sendiri; `user` memenuhinya secara implicit.
- Wiring hanya di `cmd/api/main.go`.
- `shared/` tetap generik dan tidak tahu domain.
- Boundary dapat diverifikasi dengan `go list`.

---

[← Bab sebelumnya](10-latihan.md) · [Kembali ke daftar isi](../README.md)
