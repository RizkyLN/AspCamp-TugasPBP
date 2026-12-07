# AspCamp — Sistem Aspirasi & Suara

Aplikasi web berbasis Laravel untuk mengumpulkan aspirasi, keluhan, dan pengalaman dari anggota komunitas, lengkap dengan pelaporan anonim dan tindak lanjut oleh pengelola.

## Fitur Utama

- Kirim aspirasi dengan kategori, lampiran (maks. 3 file), dan nomor pelacakan
- Mode anonim dengan kode kelola 8 karakter — suara bisa dicek, diubah, dibatalkan, atau diajukan hapus tanpa perlu login
- Pengguna bisa memperbaiki suara yang ditolak, otomatis diajukan ulang
- Dashboard pengelola: filter berdasarkan status, jenis, dan kategori, putuskan suara, tanggapi permintaan hapus, dan lihat riwayat tindak lanjut
- Autentikasi dan hak akses berbasis peran (pengguna & pengelola)

## Teknologi

Laravel, Blade, MySQL

## Cara Menjalankan di Lokal

```bash
git clone https://github.com/RizkyLN/AspCamp-TugasPBP.git
cd AspCamp-TugasPBP
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```
