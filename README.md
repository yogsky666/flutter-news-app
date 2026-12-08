# Aplikasi Berita (Flutter)

Aplikasi pembaca daftar berita ringan yang dibangun menggunakan framework Flutter. Proyek ini berfokus pada pengambilan data dari REST API dan menampilkannya dalam tata letak kartu (card) yang ringkas.

## Gambaran Antarmuka

![Tampilan Aplikasi Berita](assets/screenshot.png)

*(Catatan: Ganti jalur gambar di atas dengan lokasi tangkapan layar pada repositori Anda).*

Aplikasi ini menampilkan judul utama pada AppBar ("Aplikasi Berita") yang diikuti oleh daftar artikel dalam bentuk kartu vertikal yang dapat digulir (*scrollable*). Setiap kartu memuat judul artikel dengan cetak tebal dan ringkasan isi di bawahnya.

## Fitur Utama

- Mengambil data artikel secara asinkron dari REST API publik (menggunakan struktur data judul dan isi artikel).
- Menampilkan daftar berita dalam tata letak kartu tunggal yang responsif untuk layar ponsel maupun peramban web.
- Struktur kode yang ringan tanpa ketergantungan pada pustaka manajemen state yang kompleks.

## Catatan Desain dan Aksesibilitas

Dalam merancang antarmuka aplikasi ini, beberapa aspek keterbacaan diperhatikan sesuai standar aksesibilitas antarmuka:

- **Kontras Teks dan Latar Belakang:** Teks judul dan isi artikel menggunakan warna gelap di atas latar belakang kartu abu-abu terang (`#F2F2F7` / permukaan Material) untuk menjaga rasio kontras tetap terbaca dengan jelas.
- **Kontras AppBar:** Pada tangkapan layar versi pengembangan saat ini, teks judul "Aplikasi Berita" menggunakan warna gelap di atas latar belakang AppBar abu-abu tua. Pada pembaruan berikutnya, warna teks AppBar perlu disesuaikan menjadi putih atau terang agar memenuhi rasio kontras minimal 4.5:1 (WCAG AA).
- **Penanganan Status Data:** Aplikasi dirancang untuk menangani kondisi saat data sedang dimuat (*loading*), berhasil ditampilkan, maupun gagal dimuat dari API.

## Teknologi yang Digunakan

- **Framework:** Flutter (Dart)
- **Target Platform:** Web, Android, iOS
- **Sumber Data:** REST API (JSONPlaceholder / Endpoint Berita)

## Cara Menjalankan Proyek

Pastikan Flutter SDK sudah terpasang di perangkat Anda.

1. Kloning repositori ini ke komputer lokal:
   ```bash
   git clone https://github.com/username-anda/nama-repositori.git
   ```

2. Masuk ke direktori proyek:
   ```bash
   cd nama-repositori
   ```

3. Unduh semua paket dependensi yang dibutuhkan:
   ```bash
   flutter pub get
   ```

4. Jalankan aplikasi (misalnya pada peramban Chrome atau emulator):
   ```bash
   flutter run -d chrome
   ```

## Rencana Pengembangan Selanjutnya

- Meningkatkan rasio kontras pada judul AppBar agar lebih mudah dibaca.
- Menambahkan halaman detail artikel saat kartu berita diketuk.
- Menambahkan fitur tarik untuk menyegarkan daftar berita (*pull-to-refresh*).