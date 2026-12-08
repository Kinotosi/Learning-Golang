# Bab 07a — Panduan Lengkap Unit Test di Go CRUD API

[← Bab sebelumnya](07-testing-dan-verifikasi-kontrak.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya →](08-project-lengkap-dan-langkah-lanjut.md)

Di [Bab 07](07-testing-dan-verifikasi-kontrak.md) kita sudah melihat contoh singkat `siswa_test.go`. Bab ini membahas pembuatan **unit test secara lengkap** untuk seluruh lapisan project `sekolah-api`: validasi model, helper JSON, middleware CORS, deteksi error PostgreSQL, handler HTTP tanpa database, hingga pengujian query CRUD & dashboard menggunakan **mock database (`go-sqlmock`)** dan **integration test** opsional.

> Seluruh unit test di bawah dirancang agar tetap konsisten dengan [[Kontrak REST API - Web-CRUD]] dan dapat dijalankan tanpa mengubah struktur `package main` multi-file yang sudah dibangun di Bab 01–06.

---

## 7a.1 Dasar & Konvensi Unit Test di Go

Go sudah menyertakan framework pengujian bawaan melalui package `testing`—tidak perlu menginstal test runner tambahan.

### Aturan Penamaan & Struktur
1. **Nama file harus berakhiran `_test.go`** (misalnya `models_test.go`, `helpers_test.go`). File ini otomatis diabaikan saat `go build` atau `go run .`, dan hanya ikut dikompilasi saat `go test`.
2. **Package yang sama (`package main`)**: karena file test berada di `package main` yang sama, test bisa langsung memanggil fungsi non-ekspor (huruf kecil) seperti `sanitizeSiswa`, `isPGError`, `decodeJSON`, atau `app.routes()`.
3. **Nama fungsi test wajib diawali `Test`**, berhuruf kapital setelahnya, dan menerima tepat satu parameter `(t *testing.T)`:
   ```go
   func TestSanitizeGuru(t *testing.T) { ... }
   ```
4. **Helper `t.Helper()`**: tandai fungsi pembantu di dalam file test dengan `t.Helper()`. Jika terjadi gagal, Go akan melaporkan baris pemanggilnya, bukan baris di dalam helper.
5. **`t.Errorf` vs `t.Fatalf`**:
   - `t.Errorf(...)`: mencatat kegagalan tetapi test tetap berlanjut (cocok untuk memeriksa beberapa field sekaligus).
   - `t.Fatalf(...)`: langsung menghentikan test saat itu juga (wajib dipakai jika langkah berikutnya tidak aman bila langkah ini gagal, misalnya saat HTTP status bukan `200` atau `json.Unmarshal` gagal).
6. **Table-driven test (`t.Run`)**: pola standar Go untuk menguji banyak skenario (valid, batas nilai, kosong, format salah) dalam satu fungsi test yang rapi.

### Perintah CLI `go test` yang Sering Dipakai

```bash
go test ./...                                  # jalankan semua test di module
go test -v ./...                               # tampilkan log tiap subtest (t.Run)
go test -v -run TestSanitize ./...             # jalankan test yang namanya cocok regex
go test -race ./...                            # deteksi race condition (sangat disarankan)
go test -cover ./...                           # tampilkan persentase code coverage
go test -coverprofile=coverage.out ./...       # simpan laporan coverage ke file
go tool cover -html=coverage.out               # buka visualisasi baris ter-cover di browser
```

---

## 7a.2 Unit Test Validasi & Sanitasi Model (`models_test.go`)

Fungsi di `models.go` (`isValidDate`, `sanitizeSiswa`, `sanitizeGuru`, `sanitizeMapel`) adalah **pure function** tanpa ketergantungan HTTP maupun database. Ini target unit test paling mudah, cepat, dan wajib diuji tuntas—termasuk proses `strings.TrimSpace` dan batas panjang `VARCHAR(10)` pada `nip`.

```go
// sekolah-api/models_test.go
package main

import "testing"

func TestIsValidDate(t *testing.T) {
	cases := []struct {
		name  string
		input string
		want  bool
	}{
		{name: "valid normal", input: "2002-05-10", want: true},
		{name: "valid tahun kabisat", input: "2000-02-29", want: true},
		{name: "format DD-MM-YYYY salah", input: "10-05-2002", want: false},
		{name: "bulan tidak valid", input: "2002-13-01", want: false},
		{name: "tanggal tidak valid", input: "2002-02-30", want: false},
		{name: "kosong", input: "", want: false},
		{name: "ada tambahan jam", input: "2002-05-10T00:00:00Z", want: false},
	}

	for _, tc := range cases {
		t.Run(tc.name, func(t *testing.T) {
			if got := isValidDate(tc.input); got != tc.want {
				t.Fatalf("isValidDate(%q) = %v, want %v", tc.input, got, tc.want)
			}
		})
	}
}

func TestSanitizeSiswa(t *testing.T) {
	cases := []struct {
		name     string
		input    Siswa
		wantErrs []string
	}{
		{
			name: "valid dan trim spasi",
			input: Siswa{
				NIS:          104,
				Nama:         "  Budi Santoso  ",
				TempatLahir:  " Surabaya ",
				TanggalLahir: " 2002-05-10 ",
				Alamat:       " Jl. Merdeka No. 10 ",
			},
			wantErrs: nil,
		},
		{
			name: "nis negatif",
			input: Siswa{
				NIS:          -5,
				Nama:         "Budi",
				TempatLahir:  "Surabaya",
				TanggalLahir: "2002-05-10",
				Alamat:       "Surabaya",
			},
			wantErrs: []string{"nis"},
		},
		{
			name:     "semua field kosong atau salah",
			input:    Siswa{NIS: 0, Nama: "   ", TanggalLahir: "2002-99-99"},
			wantErrs: []string{"nis", "nama", "tempat_lahir", "tanggal_lahir", "alamat"},
		},
	}

	for _, tc := range cases {
		t.Run(tc.name, func(t *testing.T) {
			in := tc.input
			errs := sanitizeSiswa(&in)

			if len(errs) != len(tc.wantErrs) {
				t.Fatalf("jumlah error = %d (%v), want %d (%v)", len(errs), errs, len(tc.wantErrs), tc.wantErrs)
			}
			for _, field := range tc.wantErrs {
				if errs[field] == "" {
					t.Errorf("field error %q seharusnya terisi", field)
				}
			}
			if len(tc.wantErrs) == 0 && in.Nama != "Budi Santoso" {
				t.Errorf("Nama belum di-trim: %q", in.Nama)
			}
		})
	}
}

func TestSanitizeGuru(t *testing.T) {
	cases := []struct {
		name     string
		input    Guru
		wantErrs []string
	}{
		{
			name: "valid batas 10 karakter",
			input: Guru{
				NIP:          " 1234567890 ",
				Nama:         " Pak Rahmat ",
				TanggalLahir: "1975-03-22",
				Alamat:       " Bogor ",
			},
			wantErrs: nil,
		},
		{
			name: "nip melebihi 10 karakter",
			input: Guru{
				NIP:          "12345678901",
				Nama:         "Pak Rahmat",
				TanggalLahir: "1975-03-22",
				Alamat:       "Bogor",
			},
			wantErrs: []string{"nip"},
		},
		{
			name:     "semua field kosong",
			input:    Guru{},
			wantErrs: []string{"nip", "nama", "tanggal_lahir", "alamat"},
		},
	}

	for _, tc := range cases {
		t.Run(tc.name, func(t *testing.T) {
			in := tc.input
			errs := sanitizeGuru(&in)

			if len(errs) != len(tc.wantErrs) {
				t.Fatalf("jumlah error = %d (%v), want %d (%v)", len(errs), errs, len(tc.wantErrs), tc.wantErrs)
			}
			for _, field := range tc.wantErrs {
				if errs[field] == "" {
					t.Errorf("field error %q seharusnya terisi", field)
				}
			}
			if len(tc.wantErrs) == 0 && in.NIP != "1234567890" {
				t.Errorf("NIP belum di-trim: %q", in.NIP)
			}
		})
	}
}

func TestSanitizeMapel(t *testing.T) {
	cases := []struct {
		name     string
		input    mapelInput
		wantErrs []string
	}{
		{
			name: "valid",
			input: mapelInput{
				NamaPel:   " Matematika ",
				JumlahJam: 4,
				GuruNIP:   " n201 ",
				Ruangan:   " Kelas XI B ",
			},
			wantErrs: nil,
		},
		{
			name: "jumlah_jam nol dan guru_nip > 10 karakter",
			input: mapelInput{
				NamaPel:   "Kimia",
				JumlahJam: 0,
				GuruNIP:   "nip_terlalu_panjang",
				Ruangan:   "Lab",
			},
			wantErrs: []string{"jumlah_jam", "guru_nip"},
		},
		{
			name:     "semua field kosong",
			input:    mapelInput{},
			wantErrs: []string{"nama_pel", "jumlah_jam", "guru_nip", "ruangan"},
		},
	}

	for _, tc := range cases {
		t.Run(tc.name, func(t *testing.T) {
			in := tc.input
			errs := sanitizeMapel(&in)

			if len(errs) != len(tc.wantErrs) {
				t.Fatalf("jumlah error = %d (%v), want %d (%v)", len(errs), errs, len(tc.wantErrs), tc.wantErrs)
			}
			for _, field := range tc.wantErrs {
				if errs[field] == "" {
					t.Errorf("field error %q seharusnya terisi", field)
				}
			}
		})
	}
}
```

---

## 7a.3 Unit Test Helper JSON, Middleware CORS, & Deteksi Error PostgreSQL (`helpers_test.go`)

Selain validasi input, kita perlu memastikan perilaku penting yang disyaratkan [[Kontrak REST API - Web-CRUD]]:
1. `writeSuccess` **selalu** menyertakan key `"data": null` untuk `DELETE` dan `"data": []` untuk list kosong.
2. `decodeJSON` menolak body kosong atau JSON rusak dengan pesan error yang jelas.
3. `withCORS` menjawab `OPTIONS` dengan `204 No Content` serta menyetel header `Access-Control-Allow-*`.
4. `isPGError` mengenali SQLSTATE `"23505"` dan `"23503"` meski error dibungkus dengan `fmt.Errorf("...: %w", err)`.

```go
// sekolah-api/helpers_test.go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"

	"github.com/jackc/pgx/v5/pgconn"
)

func TestDecodeJSON(t *testing.T) {
	t.Run("valid JSON", func(t *testing.T) {
		req := httptest.NewRequest(http.MethodPost, "/api/siswa", strings.NewReader(`{"nis":101,"nama":"Arga"}`))
		rec := httptest.NewRecorder()

		var got Siswa
		if err := decodeJSON(rec, req, &got); err != nil {
			t.Fatalf("tidak mengharapkan error, dapat: %v", err)
		}
		if got.NIS != 101 || got.Nama != "Arga" {
			t.Fatalf("hasil decode tidak sesuai: %+v", got)
		}
	})

	t.Run("body kosong", func(t *testing.T) {
		req := httptest.NewRequest(http.MethodPost, "/api/siswa", strings.NewReader(""))
		rec := httptest.NewRecorder()

		var got Siswa
		err := decodeJSON(rec, req, &got)
		if err == nil || !strings.Contains(err.Error(), "kosong") {
			t.Fatalf("mau error body kosong, dapat: %v", err)
		}
	})

	t.Run("format JSON rusak", func(t *testing.T) {
		req := httptest.NewRequest(http.MethodPost, "/api/siswa", strings.NewReader(`{"nis":`))
		rec := httptest.NewRecorder()

		var got Siswa
		err := decodeJSON(rec, req, &got)
		if err == nil || !strings.Contains(err.Error(), "tidak valid") {
			t.Fatalf("mau error format JSON tidak valid, dapat: %v", err)
		}
	})
}

func TestWriteSuccess_EnvelopeContract(t *testing.T) {
	t.Run("data nil harus menghasilkan key data null", func(t *testing.T) {
		rec := httptest.NewRecorder()
		writeSuccess(rec, http.StatusOK, "Data berhasil dihapus", nil)

		if rec.Code != http.StatusOK {
			t.Fatalf("status = %d, want 200", rec.Code)
		}
		if ct := rec.Header().Get("Content-Type"); !strings.Contains(ct, "application/json") {
			t.Fatalf("Content-Type = %q, harus application/json", ct)
		}

		var raw map[string]any
		if err := json.Unmarshal(rec.Body.Bytes(), &raw); err != nil {
			t.Fatalf("gagal decode JSON: %v", err)
		}
		val, exists := raw["data"]
		if !exists {
			t.Fatalf("key 'data' hilang dari JSON: %s", rec.Body.String())
		}
		if val != nil {
			t.Fatalf("key 'data' = %v, want nil", val)
		}
	})

	t.Run("slice kosong hasil make harus menghasilkan array []", func(t *testing.T) {
		rec := httptest.NewRecorder()
		writeSuccess(rec, http.StatusOK, "Daftar kosong", make([]Siswa, 0))

		var raw map[string]any
		if err := json.Unmarshal(rec.Body.Bytes(), &raw); err != nil {
			t.Fatalf("gagal decode JSON: %v", err)
		}
		arr, ok := raw["data"].([]any)
		if !ok || len(arr) != 0 {
			t.Fatalf("key 'data' = %#v, want empty array []", raw["data"])
		}
	})
}

func TestWithCORS(t *testing.T) {
	nextCalled := false
	handler := withCORS(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		nextCalled = true
		w.WriteHeader(http.StatusOK)
	}))

	t.Run("preflight OPTIONS langsung balas 204", func(t *testing.T) {
		nextCalled = false
		req := httptest.NewRequest(http.MethodOptions, "/api/siswa", nil)
		rec := httptest.NewRecorder()

		handler.ServeHTTP(rec, req)

		if rec.Code != http.StatusNoContent {
			t.Fatalf("status = %d, want 204", rec.Code)
		}
		if nextCalled {
			t.Fatal("next handler tidak boleh dipanggil pada OPTIONS")
		}
		if rec.Header().Get("Access-Control-Allow-Origin") != "*" {
			t.Fatalf("header CORS Allow-Origin tidak terset")
		}
	})

	t.Run("request GET diteruskan ke next handler", func(t *testing.T) {
		nextCalled = false
		req := httptest.NewRequest(http.MethodGet, "/api/siswa", nil)
		rec := httptest.NewRecorder()

		handler.ServeHTTP(rec, req)

		if rec.Code != http.StatusOK || !nextCalled {
			t.Fatalf("GET harus diteruskan ke next handler (status=%d, called=%v)", rec.Code, nextCalled)
		}
	})
}

func TestIsPGError(t *testing.T) {
	dupErr := &pgconn.PgError{Code: pgErrUniqueViolation}
	wrappedFK := fmt.Errorf("insert mapel: %w", &pgconn.PgError{Code: pgErrForeignKeyViolation})

	if !isPGError(dupErr, pgErrUniqueViolation) {
		t.Error("seharusnya mengenali SQLSTATE 23505")
	}
	if !isPGError(wrappedFK, pgErrForeignKeyViolation) {
		t.Error("seharusnya mengenali SQLSTATE 23503 meski ter-wrap")
	}
	if isPGError(dupErr, pgErrForeignKeyViolation) {
		t.Error("kode berbeda tidak boleh cocok")
	}
	if isPGError(errors.New("error biasa"), pgErrUniqueViolation) {
		t.Error("error non-PgError tidak boleh cocok")
	}
}
```

---

## 7a.4 Unit Test Handler HTTP Tanpa Database (`handlers_validation_test.go`)

Semua skenario yang gagal **sebelum menyentuh database**—seperti parameter URL salah (`nis` bukan angka, `nip` > 10 karakter, `id` <= 0), JSON body rusak, atau payload gagal validasi—bisa dites langsung memakai `httptest` dengan `db: nil`.

Di sini kita buat helper bersama `newTestApp` dan `decodeAPIResponse` agar tidak mengulang boilerplate di setiap file test.

```go
// sekolah-api/handlers_validation_test.go
package main

import (
	"database/sql"
	"encoding/json"
	"io"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

func newTestApp(t *testing.T, db *sql.DB) *application {
	t.Helper()
	return &application{
		db:     db,
		logger: slog.New(slog.NewTextHandler(io.Discard, nil)),
	}
}

func decodeAPIResponse(t *testing.T, rec *httptest.ResponseRecorder) APIResponse {
	t.Helper()
	var resp APIResponse
	if err := json.Unmarshal(rec.Body.Bytes(), &resp); err != nil {
		t.Fatalf("gagal decode response JSON (%s): %v", rec.Body.String(), err)
	}
	return resp
}

func TestHandlers_InvalidPathParams(t *testing.T) {
	app := newTestApp(t, nil)
	router := app.routes()

	cases := []struct {
		name   string
		method string
		target string
	}{
		{name: "get siswa bukan angka", method: http.MethodGet, target: "/api/siswa/abc"},
		{name: "get siswa nol", method: http.MethodGet, target: "/api/siswa/0"},
		{name: "delete siswa negatif", method: http.MethodDelete, target: "/api/siswa/-1"},
		{name: "get guru nip > 10 char", method: http.MethodGet, target: "/api/guru/12345678901"},
		{name: "put guru nip > 10 char", method: http.MethodPut, target: "/api/guru/12345678901"},
		{name: "get mapel bukan angka", method: http.MethodGet, target: "/api/mapel/xyz"},
		{name: "delete mapel nol", method: http.MethodDelete, target: "/api/mapel/0"},
	}

	for _, tc := range cases {
		t.Run(tc.name, func(t *testing.T) {
			req := httptest.NewRequest(tc.method, tc.target, nil)
			rec := httptest.NewRecorder()

			router.ServeHTTP(rec, req)

			if rec.Code != http.StatusBadRequest {
				t.Fatalf("status = %d, want 400 (%s)", rec.Code, rec.Body.String())
			}
			resp := decodeAPIResponse(t, rec)
			if resp.Success {
				t.Fatal("want success=false")
			}
		})
	}
}

func TestHandlers_ValidationAndBadJSON(t *testing.T) {
	app := newTestApp(t, nil)
	router := app.routes()

	t.Run("create siswa json tidak valid", func(t *testing.T) {
		req := httptest.NewRequest(http.MethodPost, "/api/siswa", strings.NewReader(`{bad-json`))
		req.Header.Set("Content-Type", "application/json")
		rec := httptest.NewRecorder()

		router.ServeHTTP(rec, req)

		if rec.Code != http.StatusBadRequest {
			t.Fatalf("status = %d, want 400", rec.Code)
		}
		resp := decodeAPIResponse(t, rec)
		if resp.Success || resp.Message == "" {
			t.Fatalf("response error tidak sesuai: %+v", resp)
		}
	})

	t.Run("create guru gagal validasi", func(t *testing.T) {
		body := `{"nip":"","nama":"","tanggal_lahir":"01-01-1980","alamat":""}`
		req := httptest.NewRequest(http.MethodPost, "/api/guru", strings.NewReader(body))
		req.Header.Set("Content-Type", "application/json")
		rec := httptest.NewRecorder()

		router.ServeHTTP(rec, req)

		if rec.Code != http.StatusBadRequest {
			t.Fatalf("status = %d, want 400 (%s)", rec.Code, rec.Body.String())
		}
		resp := decodeAPIResponse(t, rec)
		if resp.Success {
			t.Fatal("want success=false")
		}
		for _, field := range []string{"nip", "nama", "tanggal_lahir", "alamat"} {
			if resp.Errors[field] == "" {
				t.Errorf("field error %q tidak ada pada response", field)
			}
		}
	})

	t.Run("create mapel gagal validasi", func(t *testing.T) {
		body := `{"nama_pel":"Kimia","jumlah_jam":0,"guru_nip":"n201","ruangan":""}`
		req := httptest.NewRequest(http.MethodPost, "/api/mapel", strings.NewReader(body))
		req.Header.Set("Content-Type", "application/json")
		rec := httptest.NewRecorder()

		router.ServeHTTP(rec, req)

		if rec.Code != http.StatusBadRequest {
			t.Fatalf("status = %d, want 400 (%s)", rec.Code, rec.Body.String())
		}
		resp := decodeAPIResponse(t, rec)
		if resp.Errors["jumlah_jam"] == "" || resp.Errors["ruangan"] == "" {
			t.Fatalf("errors mapel tidak lengkap: %+v", resp.Errors)
		}
	})
}
```

> Catatan: jika Anda sudah menulis `siswa_test.go` dari Bab 07, Anda bisa tetap menyimpannya atau menggabungkannya ke struktur file test per domain/lapisan di atas. Pastikan tidak ada nama fungsi `Test...` yang ganda di dalam satu package!

---

## 7a.5 Unit Test Handler CRUD & Dashboard dengan Mock DB (`go-sqlmock`)

Di proyek `sekolah-api`, struct `application` memakai `*sql.DB` secara langsung (bukan interface repository). Agar alur SQL + HTTP status (`200`, `201`, `404`, `409`, `500`) dan perhitungan `total_menit` tetap bisa diuji **tanpa menyalakan PostgreSQL**, kita dapat memakai library **`github.com/DATA-DOG/go-sqlmock`**.

`go-sqlmock` menyediakan implementasi driver `database/sql/driver` palsu yang menghasilkan `*sql.DB` standar, sehingga langsung cocok masuk ke `application{db: db}` tanpa mengubah satu baris pun kode produksi.

### Instalasi

```bash
go get github.com/DATA-DOG/go-sqlmock
```

### Contoh Lengkap (`handlers_sqlmock_test.go`)

```go
// sekolah-api/handlers_sqlmock_test.go
package main

import (
	"database/sql"
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"

	"github.com/DATA-DOG/go-sqlmock"
	"github.com/jackc/pgx/v5/pgconn"
)

func newMockApp(t *testing.T) (*application, sqlmock.Sqlmock) {
	t.Helper()
	db, mock, err := sqlmock.New()
	if err != nil {
		t.Fatalf("gagal membuat sqlmock: %v", err)
	}
	t.Cleanup(func() {
		_ = db.Close()
	})
	return newTestApp(t, db), mock
}

func TestListSiswa_EmptyAndFilled(t *testing.T) {
	t.Run("tabel kosong tetap kembalikan array []", func(t *testing.T) {
		app, mock := newMockApp(t)

		rows := sqlmock.NewRows([]string{"nis", "nama", "tempat_lahir", "tanggal_lahir", "alamat"})
		mock.ExpectQuery(`SELECT nis, nama, tempat_lahir, tanggal_lahir, alamat FROM siswa`).
			WillReturnRows(rows)

		req := httptest.NewRequest(http.MethodGet, "/api/siswa", nil)
		rec := httptest.NewRecorder()
		app.routes().ServeHTTP(rec, req)

		if rec.Code != http.StatusOK {
			t.Fatalf("status = %d, want 200", rec.Code)
		}

		var raw map[string]any
		if err := json.Unmarshal(rec.Body.Bytes(), &raw); err != nil {
			t.Fatalf("gagal decode: %v", err)
		}
		arr, ok := raw["data"].([]any)
		if !ok || len(arr) != 0 {
			t.Fatalf("want data=[], dapat %#v", raw["data"])
		}
		if err := mock.ExpectationsWereMet(); err != nil {
			t.Fatalf("ekspektasi sqlmock belum terpenuhi: %v", err)
		}
	})

	t.Run("tabel berisi data", func(t *testing.T) {
		app, mock := newMockApp(t)

		rows := sqlmock.NewRows([]string{"nis", "nama", "tempat_lahir", "tanggal_lahir", "alamat"}).
			AddRow(101, "Arga Dwi Ardinata", "Ngawi", "2002-01-17", "Ngawi")
		mock.ExpectQuery(`SELECT nis, nama, tempat_lahir, tanggal_lahir, alamat FROM siswa`).
			WillReturnRows(rows)

		req := httptest.NewRequest(http.MethodGet, "/api/siswa", nil)
		rec := httptest.NewRecorder()
		app.routes().ServeHTTP(rec, req)

		if rec.Code != http.StatusOK {
			t.Fatalf("status = %d, want 200", rec.Code)
		}
		if !strings.Contains(rec.Body.String(), "Arga Dwi Ardinata") {
			t.Fatalf("body tidak memuat data siswa: %s", rec.Body.String())
		}
		if err := mock.ExpectationsWereMet(); err != nil {
			t.Fatalf("ekspektasi sqlmock belum terpenuhi: %v", err)
		}
	})
}

func TestCreateSiswa_SuccessAndConflict(t *testing.T) {
	payload := `{"nis":104,"nama":"Budi Santoso","tempat_lahir":"Surabaya","tanggal_lahir":"2002-05-10","alamat":"Jl. Merdeka"}`

	t.Run("sukses 201 Created", func(t *testing.T) {
		app, mock := newMockApp(t)

		mock.ExpectExec(`INSERT INTO siswa`).
			WithArgs(104, "Budi Santoso", "Surabaya", "2002-05-10", "Jl. Merdeka").
			WillReturnResult(sqlmock.NewResult(0, 1))

		req := httptest.NewRequest(http.MethodPost, "/api/siswa", strings.NewReader(payload))
		req.Header.Set("Content-Type", "application/json")
		rec := httptest.NewRecorder()
		app.routes().ServeHTTP(rec, req)

		if rec.Code != http.StatusCreated {
			t.Fatalf("status = %d, want 201 (%s)", rec.Code, rec.Body.String())
		}
		if err := mock.ExpectationsWereMet(); err != nil {
			t.Fatalf("ekspektasi sqlmock belum terpenuhi: %v", err)
		}
	})

	t.Run("duplikat NIS 409 Conflict", func(t *testing.T) {
		app, mock := newMockApp(t)

		mock.ExpectExec(`INSERT INTO siswa`).
			WithArgs(104, "Budi Santoso", "Surabaya", "2002-05-10", "Jl. Merdeka").
			WillReturnError(&pgconn.PgError{Code: pgErrUniqueViolation})

		req := httptest.NewRequest(http.MethodPost, "/api/siswa", strings.NewReader(payload))
		req.Header.Set("Content-Type", "application/json")
		rec := httptest.NewRecorder()
		app.routes().ServeHTTP(rec, req)

		if rec.Code != http.StatusConflict {
			t.Fatalf("status = %d, want 409 (%s)", rec.Code, rec.Body.String())
		}
		resp := decodeAPIResponse(t, rec)
		if resp.Success {
			t.Fatal("want success=false")
		}
		if err := mock.ExpectationsWereMet(); err != nil {
			t.Fatalf("ekspektasi sqlmock belum terpenuhi: %v", err)
		}
	})
}

func TestGetMapel_SuccessAndNotFound(t *testing.T) {
	t.Run("ditemukan 200 dengan hitung total_menit", func(t *testing.T) {
		app, mock := newMockApp(t)

		rows := sqlmock.NewRows([]string{"id", "nama_pel", "jumlah_jam", "guru_nip", "nama", "ruangan"}).
			AddRow(1, "Matematika", 4, "n202", "Herman Prasetyo", "Kelas XI B")
		mock.ExpectQuery(`SELECT m\.id, m\.nama_pel, m\.jumlah_jam, m\.guru_nip, g\.nama, m\.ruangan FROM mapel m JOIN guru g`).
			WithArgs(1).
			WillReturnRows(rows)

		req := httptest.NewRequest(http.MethodGet, "/api/mapel/1", nil)
		rec := httptest.NewRecorder()
		app.routes().ServeHTTP(rec, req)

		if rec.Code != http.StatusOK {
			t.Fatalf("status = %d, want 200 (%s)", rec.Code, rec.Body.String())
		}

		var resp struct {
			Success bool  `json:"success"`
			Data    Mapel `json:"data"`
		}
		if err := json.Unmarshal(rec.Body.Bytes(), &resp); err != nil {
			t.Fatalf("gagal decode: %v", err)
		}
		if resp.Data.GuruNama != "Herman Prasetyo" || resp.Data.TotalMenit != 180 {
			t.Fatalf("data mapel tidak sesuai: %+v", resp.Data)
		}
		if err := mock.ExpectationsWereMet(); err != nil {
			t.Fatalf("ekspektasi sqlmock belum terpenuhi: %v", err)
		}
	})

	t.Run("tidak ditemukan 404", func(t *testing.T) {
		app, mock := newMockApp(t)

		mock.ExpectQuery(`SELECT m\.id, m\.nama_pel, m\.jumlah_jam, m\.guru_nip, g\.nama, m\.ruangan FROM mapel m JOIN guru g`).
			WithArgs(999).
			WillReturnError(sql.ErrNoRows)

		req := httptest.NewRequest(http.MethodGet, "/api/mapel/999", nil)
		rec := httptest.NewRecorder()
		app.routes().ServeHTTP(rec, req)

		if rec.Code != http.StatusNotFound {
			t.Fatalf("status = %d, want 404 (%s)", rec.Code, rec.Body.String())
		}
		if err := mock.ExpectationsWereMet(); err != nil {
			t.Fatalf("ekspektasi sqlmock belum terpenuhi: %v", err)
		}
	})
}

func TestGetDashboard_Success(t *testing.T) {
	app, mock := newMockApp(t)

	mock.ExpectQuery(`SELECT COUNT\(\*\) FROM siswa`).
		WillReturnRows(sqlmock.NewRows([]string{"count"}).AddRow(3))
	mock.ExpectQuery(`SELECT COUNT\(\*\) FROM guru`).
		WillReturnRows(sqlmock.NewRows([]string{"count"}).AddRow(3))
	mock.ExpectQuery(`SELECT COUNT\(\*\) FROM mapel`).
		WillReturnRows(sqlmock.NewRows([]string{"count"}).AddRow(3))

	req := httptest.NewRequest(http.MethodGet, "/api/dashboard", nil)
	rec := httptest.NewRecorder()
	app.routes().ServeHTTP(rec, req)

	if rec.Code != http.StatusOK {
		t.Fatalf("status = %d, want 200 (%s)", rec.Code, rec.Body.String())
	}

	var resp struct {
		Success bool          `json:"success"`
		Data    DashboardData `json:"data"`
	}
	if err := json.Unmarshal(rec.Body.Bytes(), &resp); err != nil {
		t.Fatalf("gagal decode: %v", err)
	}
	if resp.Data.NamaKelas != "XI IPA B" || resp.Data.JumSiswa != 3 || resp.Data.JumGuru != 3 || resp.Data.JumMapel != 3 {
		t.Fatalf("dashboard tidak sesuai: %+v", resp.Data)
	}
	if err := mock.ExpectationsWereMet(); err != nil {
		t.Fatalf("ekspektasi sqlmock belum terpenuhi: %v", err)
	}
}
```

> Tips `sqlmock`: query pada `ExpectQuery(...)` dicocokkan menggunakan **regular expression**. Karena itu karakter khusus regex seperti `.` pada `m.id` dan `(*)` pada `COUNT(*)` harus di-escape menjadi `m\.id` dan `COUNT\(\*\)`.

---

## 7a.6 Integration Test ke PostgreSQL Nyata (Opsional)

Mock DB menguji logika Go, **tetapi tidak menguji perilaku asli database**, seperti:
- Validasi sintaks SQL & kecocokan tipe kolom di `schema.sql`.
- Efek `ON UPDATE CASCADE` dan `ON DELETE CASCADE` antara `guru` dan `mapel`.
- Trigger error asli SQLSTATE `"23505"` dan `"23503"` dari PostgreSQL.

Untuk memisahkannya dari unit test harian yang cepat, gunakan **build tag** `//go:build integration` dan environment variable `TEST_DB_DSN`:

```go
// sekolah-api/integration_test.go
//go:build integration

package main

import (
	"context"
	"net/http"
	"net/http/httptest"
	"os"
	"strings"
	"testing"
	"time"
)

func TestIntegration_CascadeGuruMapel(t *testing.T) {
	dsn := os.Getenv("TEST_DB_DSN")
	if dsn == "" {
		t.Skip("lewati integration test karena TEST_DB_DSN belum diset")
	}

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	db, err := connectDB(ctx, dsn)
	if err != nil {
		t.Fatalf("gagal konek ke DB test: %v", err)
	}
	t.Cleanup(func() {
		_, _ = db.Exec(`DELETE FROM guru WHERE nip IN ('t901', 't902')`)
		_ = db.Close()
	})

	app := newTestApp(t, db)
	router := app.routes()

	// 1. Buat guru uji
	reqGuru := httptest.NewRequest(http.MethodPost, "/api/guru",
		strings.NewReader(`{"nip":"t901","nama":"Guru Test","tanggal_lahir":"1980-01-01","alamat":"Solo"}`))
	reqGuru.Header.Set("Content-Type", "application/json")
	recGuru := httptest.NewRecorder()
	router.ServeHTTP(recGuru, reqGuru)
	if recGuru.Code != http.StatusCreated {
		t.Fatalf("create guru = %d (%s)", recGuru.Code, recGuru.Body.String())
	}

	// 2. Buat mapel dengan guru t901
	reqMapel := httptest.NewRequest(http.MethodPost, "/api/mapel",
		strings.NewReader(`{"nama_pel":"Mapel Test","jumlah_jam":2,"guru_nip":"t901","ruangan":"R1"}`))
	reqMapel.Header.Set("Content-Type", "application/json")
	recMapel := httptest.NewRecorder()
	router.ServeHTTP(recMapel, reqMapel)
	if recMapel.Code != http.StatusCreated {
		t.Fatalf("create mapel = %d (%s)", recMapel.Code, recMapel.Body.String())
	}

	// 3. Hapus guru t901 -> mapel ikut terhapus karena ON DELETE CASCADE
	reqDel := httptest.NewRequest(http.MethodDelete, "/api/guru/t901", nil)
	recDel := httptest.NewRecorder()
	router.ServeHTTP(recDel, reqDel)
	if recDel.Code != http.StatusOK {
		t.Fatalf("delete guru = %d (%s)", recDel.Code, recDel.Body.String())
	}
}
```

Jalankan unit test biasa vs integration test:

```bash
# Unit test saja (cepat, tanpa database)
go test -v ./...

# Ikut sertakan integration test terhadap PostgreSQL test/Docker lokal
TEST_DB_DSN="postgres://app:app@127.0.0.1:5432/sekolah?sslmode=disable" \
  go test -tags=integration -v ./...
```

---

## 7a.7 Ringkasan & Best Practice

- **Pisahkan cakupan test secara bertahap**:
  1. Pure logic (`models_test.go`) → tercepat, uji semua edge case validasi.
  2. Helper & middleware (`helpers_test.go`) → jamin kontrak JSON (`"data": null`, `[]`) & header CORS.
  3. Handler tanpa DB (`handlers_validation_test.go`) → uji parameter URL & `400 Bad Request`.
  4. Handler + DB mock (`handlers_sqlmock_test.go`) → uji `200`/`201`/`404`/`409` tanpa DB nyata.
  5. Integration test (`integration_test.go`) → verifikasi SQL & constraint PostgreSQL asli.
- **Selalu bersihkan resource** dengan `t.Cleanup(...)` atau `defer` dan panggil `mock.ExpectationsWereMet()` saat memakai `sqlmock`.
- **Jangan lupa batas arsitektur**: pada struktur `package main` ini kita butuh `go-sqlmock` karena handler langsung memanggil `*sql.DB`. Saat proyek membesar ke arsitektur **Modular Monolith**, Anda bisa memisahkan interface repository/port sehingga unit test cukup memakai *fake struct* Go murni tanpa library mock SQL—lihat [Bab 07 — Testing (Modular Monolith)](../docs/07-testing.md).

---

[← Bab sebelumnya](07-testing-dan-verifikasi-kontrak.md) · [Kembali ke daftar isi](README.md) · [Bab berikutnya: Project Lengkap & Langkah Lanjut →](08-project-lengkap-dan-langkah-lanjut.md)
