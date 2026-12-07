# Bab 01 — Konsep Dasar: Monolith, Modular Monolith, Microservice

[← Cheatsheet Go](00-cheatsheet-golang.md) · [Kembali ke daftar isi](../README.md) · [Bab berikutnya →](02-prinsip-desain.md)

## 1.1 Masalah yang ingin dipecahkan

Setiap aplikasi tumbuh. Yang awalnya satu file kecil berubah menjadi puluhan ribu baris kode,
saling memanggil tanpa aturan, dan sulit diubah tanpa merusak bagian lain. Pertanyaan besarnya:

> Bagaimana menata kode agar tetap mudah dipahami, diuji, dan dikembangkan seiring pertumbuhan tim?

Arsitektur adalah jawabannya. Ada tiga gaya yang paling sering dibandingkan.

## 1.2 Monolith

**Monolith** adalah aplikasi yang di-deploy sebagai satu unit tunggal. Semua fitur ada dalam satu
proses dan satu basis kode.

Ciri-ciri:

- Satu repository, satu binary, satu proses deploy.
- Semua kode bisa saling memanggil secara bebas (biasanya tanpa batas yang jelas).
- Satu database, semua tabel bisa di-`JOIN` satu sama lain.

Kelebihan:

- Sederhana di awal: satu perintah build, satu perintah deploy.
- Tidak ada latensi jaringan antar fitur.
- Transaksi database mudah karena semuanya satu database.

Kekurangan:

- **Big ball of mud**: lama-lama batas antar fitur hilang, semua bergantung ke semua.
- Perubahan kecil berisiko besar karena efek samping tersebar.
- Sulit diskalakan per fitur; harus menskalakan seluruh aplikasi.
- Onboarding anggota tim baru lambat karena tidak jelas "di mana apa".

## 1.3 Microservice

**Microservice** memecah aplikasi menjadi banyak service kecil, masing-masing berdiri sendiri,
punya database sendiri, dan berkomunikasi lewat jaringan (HTTP/gRPC/message broker).

Kelebihan:

- Independen: tiap service bisa di-deploy, diskalakan, dan dipilih teknologinya sendiri.
- Batas modul sangat tegas karena memang proses terpisah.

Kekurangan:

- **Kompleksitas operasional tinggi**: service discovery, tracing, retry, idempotensi,
  konsistensi data antar service, orkestrasi deploy.
- Tidak ada transaksi database lintas service; harus pakai saga/eventual consistency.
- Latensi jaringan dan titik kegagalan bertambah.
- Overkill untuk tim kecil atau domain yang belum stabil.

## 1.4 Modular Monolith (titik tengah)

**Modular Monolith** adalah aplikasi yang tetap di-deploy sebagai satu unit, tetapi **di dalamnya
dibagi menjadi modul-modul dengan batas yang tegas**. Komunikasi antar modul dilakukan lewat
antarmuka (interface) yang terkontrol, bukan panggilan bebas.

Intinya:

> Satu proses deploy seperti monolith, tetapi disiplin batas seperti microservice.

Ciri-ciri:

- Satu binary, satu proses, satu database server.
- Kode dipecah per domain (`user`, `order`, `payment`, ...).
- Setiap modul menyembunyikan detail internalnya dan hanya mengekspos kontrak.
- Setiap modul memiliki datanya sendiri (schema/tabel miliknya).
- Antar modul berkomunikasi via interface atau event, bukan import ke internal modul lain.

Kelebihan:

- Kesederhanaan deployment monolith tetap terjaga.
- Batas modul sudah siap; jika suatu saat perlu dipecah ke microservice, jalannya lebih mulus.
- Refactoring lebih aman karena dampak perubahan terkurung di dalam modul.
- Tim bisa bekerja paralel dengan konflik lebih sedikit.

Kekurangan:

- Butuh **disiplin**: tanpa aturan dan penegakan (linter), batas akan bocor.
- Skala vertikal masih terbatas pada satu proses.
- Perlu usaha awal untuk merancang batas modul yang benar.

## 1.5 Perbandingan

| Aspek | Monolith | Modular Monolith | Microservice |
|---|---|---|---|
| Unit deploy | Satu | Satu | Banyak |
| Batas modul | Tidak jelas | Tegas (in-process) | Tegas (network) |
| Database | Satu, bebas JOIN | Satu server, schema per modul | Satu DB per service |
| Komunikasi | Panggilan bebas | Interface/event | HTTP/gRPC/broker |
| Kompleksitas awal | Rendah | Sedang | Tinggi |
| Kompleksitas operasional | Rendah | Rendah | Tinggi |
| Konsistensi data | Mudah (transaksi) | Mudah (transaksi) | Sulit (eventual) |
| Skalabilitas per fitur | Sulit | Terbatas | Baik |
| Cocok untuk | Prototipe, tim kecil | Sebagian besar aplikasi bisnis | Domain besar, tim banyak |

## 1.6 Kapan memilih yang mana?

Pilih **monolith** bila:

- Anda membangun prototipe atau MVP yang belum jelas arah domainnya.
- Tim sangat kecil (1–3 orang) dan kecepatan lebih penting daripada struktur.

Pilih **modular monolith** bila:

- Aplikasi bisnis dengan domain yang mulai jelas (mis. e-commerce, SaaS).
- Tim sedang tumbuh dan butuh batas agar tidak saling menginjak.
- Anda ingin opsi memecah ke microservice nanti tanpa membayar kompleksitasnya sekarang.
- **Ini pilihan default yang aman untuk mayoritas aplikasi.**

Pilih **microservice** bila:

- Organisasi besar dengan banyak tim yang butuh independensi deploy.
- Ada kebutuhan skala yang sangat berbeda antar fitur (satu fitur sangat panas, lainnya santai).
- Domain sudah matang dan batas modul sudah terbukti stabil.

## 1.7 "Monolith dulu, microservice kemudian"

Pola yang banyak dianjurkan:

1. Mulai dari **modular monolith** dengan batas yang bersih.
2. Amati modul mana yang benar-benar perlu diskalakan/di-deploy terpisah.
3. Ekstrak hanya modul tersebut menjadi service, satu per satu.

Dengan cara ini, migrasi ke microservice menjadi **evolusi**, bukan penulisan ulang total.
Bab [09](09-jalan-ke-microservice.md) membahas langkah ekstraksinya.

## 1.8 Rangkuman

- Monolith mudah tapi cenderung jadi kacau seiring waktu.
- Microservice tegas tapi mahal secara operasional.
- Modular Monolith mengambil yang terbaik: deployment sederhana, batas tegas.
- Kuncinya bukan pada bahasa atau framework, melainkan **disiplin batas modul**.

---

[← Kembali ke daftar isi](../README.md) · [Bab berikutnya: Prinsip Desain →](02-prinsip-desain.md)
