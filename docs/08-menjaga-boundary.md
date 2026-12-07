# Bab 08 — Menjaga Boundary

[← Bab sebelumnya](07-testing.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya →](09-jalan-ke-microservice.md)

Boundary yang hanya "disepakati" cepat atau lambat akan bocor. Bab ini membahas cara
menegakkannya secara otomatis.

## 8.1 Kenapa perlu ditegakkan?

Tanpa penegakan:

- Seseorang buru-buru mengimpor `internal/user/postgres.go` dari `order` → coupling bocor.
- `shared/` pelan-pelan berisi domain karena "biar praktis".
- Aturan arah ketergantungan dilupakan.

Kode review bisa menangkap sebagian, tetapi otomasi lebih konsisten. Kabar baiknya, ada
beberapa tool ringan untuk ini.

## 8.2 Aturan yang ingin ditegakkan

Contoh aturan (sesuaikan dengan kebutuhan):

1. Modul domain **tidak boleh** saling mengimpor.
2. `shared/` **tidak boleh** mengimpor modul domain.
3. Hanya `cmd/` yang boleh mengimpor semua modul.
4. Modul tidak boleh mengimpor package `net/http` di lapisan domain/service (opsional).

## 8.3 Opsi 1: `go-arch-lint`

`go-arch-lint` mendefinisikan arsitektur lewat file YAML dan memeriksa kepatuhannya.

Instalasi:

```bash
go install github.com/fe3dback/go-arch-lint@latest
```

Konfigurasi `.go-arch-lint.yml`:

```yaml
version: 3
workdir: internal

allow:
  depOnAnyVendor: false

components:
  user:
    in: user/**
  order:
    in: order/**
  shared:
    in: shared/**

commonComponents:
  - shared

vendors:
  pgx:
    in: github.com/jackc/pgx/**

deps:
  user:
    mayDependOn:
      - shared
    canUse:
      - pgx
  order:
    mayDependOn:
      - shared
    canUse:
      - pgx
  shared:
    mayDependOn: []
```

Menjalankan:

```bash
go-arch-lint check
```

Tool ini akan melaporkan pelanggaran seperti `order` mengimpor `user`.

## 8.4 Opsi 2: `depguard` (via golangci-lint)

`depguard` mencegah import tertentu pada path tertentu. Konfigurasi dalam `.golangci.yml`:

```yaml
linters:
  enable:
    - depguard

linters-settings:
  depguard:
    rules:
      order-no-user-internal:
        files:
          - "**/internal/order/**"
        deny:
          - pkg: "example/internal/user"
            desc: "order tidak boleh mengimpor user secara langsung; gunakan interface"
      shared-clean:
        files:
          - "**/internal/shared/**"
        deny:
          - pkg: "example/internal/user"
          - pkg: "example/internal/order"
            desc: "shared tidak boleh tahu domain"
```

Menjalankan:

```bash
golangci-lint run
```

## 8.5 Opsi 3: aturan import sederhana dengan script

Jika enggan menambah dependensi, tulis pemeriksa kecil sendiri dengan `go list`:

```bash
# cek apakah ada modul domain yang saling mengimpor
go list -deps ./internal/order | grep "example/internal/user" && echo "PELANGGARAN!" || echo "OK"
```

Versi lebih lengkap (contoh skrip `scripts/check-imports.sh`):

```bash
#!/usr/bin/env bash
set -euo pipefail

fail=0

check() {
  local from="$1" forbidden="$2"
  if go list -deps "./$from" | grep -q "$forbidden"; then
    echo "PELANGGARAN: $from mengimpor $forbidden"
    fail=1
  fi
}

check internal/order example/internal/user
check internal/shared example/internal/user
check internal/shared example/internal/order

if [ "$fail" -ne 0 ]; then
  echo "Boundary dilanggar."
  exit 1
fi

echo "Semua boundary OK."
```

Jalankan di CI agar tidak ada kode yang lolos.

## 8.6 Memasukkan ke CI

Contoh GitHub Actions:

```yaml
name: ci
on: [push, pull_request]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: "1.22"
      - name: Test
        run: go test ./...
      - name: Boundary check
        run: bash scripts/check-imports.sh
```

Dengan begitu, pelanggaran boundary membuat CI merah dan tidak bisa di-merge.

## 8.7 Konvensi review yang membantu

Selain tool, biasakan:

- Setiap PR yang menambah import lintas modul harus dijelaskan alasannya.
- Interface baru ditinjau: apakah benar milik konsumen?
- `shared/` dijaga tetap kecil; tanyakan "apakah ini benar-benar generik?".
- Dokumentasikan diagram arah ketergantungan di README.

## 8.8 Tanda boundary mulai bocor

- Banyak `JOIN` lintas schema muncul.
- Muncul package "kontrak bersama" yang berubah terus.
- `shared/` berisi tipe `User`, `Order`.
- Perubahan satu fitur menyentuh banyak modul.
- Muncul import silang yang "terpaksa" karena deadline.

Saat tanda ini muncul, luangkan waktu untuk menata ulang sebelum utang teknis menumpuk.

## 8.9 Rangkuman

- Boundary harus ditegakkan otomatis, bukan hanya disepakati.
- Pilih `go-arch-lint`, `depguard`, atau skrip `go list` sederhana.
- Masukkan pemeriksaan boundary ke CI.
- Jaga `shared/` tetap generik dan kecil.

---

[← Bab sebelumnya](07-testing.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya: Jalan ke Microservice →](09-jalan-ke-microservice.md)
