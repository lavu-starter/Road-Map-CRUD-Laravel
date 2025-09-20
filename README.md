# 🛒 E-Commerce CRUD Laravel – SMK Project

## 📌 Deskripsi

Project ini adalah aplikasi **E-Commerce sederhana berbasis Laravel** yang dikembangkan oleh siswa kelas XI SMK sebagai bagian dari pembelajaran *CRUD Framework Laravel* dan dipersiapkan untuk ajang pameran sekolah.
Aplikasi ini mendukung fitur dasar e-commerce seperti manajemen produk, keranjang belanja, transaksi, hingga simulasi pembayaran.

## 🎯 Tujuan

* Melatih siswa dalam membangun aplikasi berbasis framework Laravel.
* Menerapkan konsep CRUD (Create, Read, Update, Delete) pada studi kasus nyata.
* Membiasakan siswa dengan alur kerja pengembangan software berbasis tim.
* Menunjukkan hasil karya siswa pada ajang pameran sekolah.

## 🚀 Fitur Utama

* **Autentikasi User** (Login, Register, Role Admin & User)
* **Manajemen Produk** (CRUD Produk dengan gambar)
* **Keranjang Belanja** (Add to Cart, Update, Delete)
* **Checkout & Transaksi**
* **Simulasi Payment Gateway**
* **Dashboard Admin** (Kelola produk, pesanan, dan laporan)

## 🛠️ Teknologi yang Digunakan

* **Laravel 10**
* **PHP 8.x**
* **MySQL / MariaDB**
* **Bootstrap / Tailwind CSS**
* **Git & GitHub** (untuk version control)

## 📂 Struktur Project

```
ecommerce-laravel/
│── app/
│── database/
│── public/
│── resources/
│── routes/
│── .env.example
│── composer.json
```

## ⚙️ Cara Instalasi

1. Clone repository:

   ```bash
   git clone https://github.com/username/ecommerce-laravel.git
   cd ecommerce-laravel
   ```
2. Install dependencies:

   ```bash
   composer install
   npm install && npm run dev
   ```
3. Copy file `.env` dan atur database:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. Migrasi database:

   ```bash
   php artisan migrate --seed
   ```
5. Jalankan server:

   ```bash
   php artisan serve
   ```

## 👥 Tim Pengembang

Proyek ini dikembangkan oleh siswa kelas XI SMK Muhammadiyah 1 Kota Mojokerto sebagai bagian dari pembelajaran produktif.

## 📸 Demo & Dokumentasi

* Demo: \[Link Hosting/Localhost/QR Code]
* Dokumentasi lengkap tersedia di folder `/docs`

## 📜 Lisensi

Proyek ini dibuat untuk keperluan pendidikan dan pameran. Tidak untuk tujuan komersial.
