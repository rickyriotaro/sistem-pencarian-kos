# Kos Finder - Sistem Pencarian & Penyedia Kos

Sistem web pencarian kos yang dibangun dengan Laravel untuk memudahkan pencarian dan pengelolaan kos dengan 3 role pengguna: Admin, Pemilik Kos, dan Penyewa.

## 🚀 Fitur Utama

### Untuk Semua Pengguna (Guest)
- **Browse Kos**: Melihat daftar kos yang tersedia tanpa perlu login.
- **Pencarian & Filter**: Mencari kos berdasarkan nama, lokasi, dan range harga.
- **Detail Kos**: Melihat informasi lengkap kos termasuk fasilitas dan deskripsi.
- **Featured Kos**: Menampilkan kos-kos unggulan di halaman utama.

### Untuk Admin
- **Dashboard Admin**: Overview sistem dengan statistik lengkap.
- **Verifikasi Kos**: Menyetujui atau menolak kos yang disubmit pemilik.
- **Laporan Verifikasi**: Export laporan verifikasi kos ke PDF dan Excel.
- **Manajemen User**: Mengelola data pengguna (pemilik dan penyewa).
- **Monitoring Sistem**: Memantau aktivitas dan transaksi di sistem.

### Untuk Pemilik Kos
- **Dashboard Pemilik**: Statistik kos dan transaksi.
- **Kelola Kos**: Menambah, mengedit, dan menghapus kos milik sendiri.
- **Upload Foto**: Mengunggah foto kos untuk menarik penyewa.
- **Monitoring Kontak**: Melihat daftar penyewa yang menghubungi.
- **Laporan Pesan**: Export riwayat pesan/kontak ke PDF dan Excel.

### Untuk Penyewa
- **Dashboard Penyewa**: Statistik kontak dan kos favorit.
- **Pencarian Advanced**: Filter pencarian dengan berbagai kriteria.
- **Kontak Pemilik**: Menghubungi pemilik kos langsung dengan pesan.
- **Riwayat Transaksi**: Melihat status transaksi dan pembayaran.
- **Manajemen Pesan**: Berkirim pesan dengan pemilik kos.

## 🛠️ Teknologi yang Digunakan

- **Backend**: Laravel 10.x (PHP ^8.1)
- **Database**: SQLite / MySQL
- **Frontend**: Bootstrap 5.3 + Custom CSS
- **Authentication**: Laravel Breeze (Custom)
- **Libraries Tambahan**:
  - `barryvdh/laravel-dompdf`: Untuk export laporan ke PDF.
  - `maatwebsite/excel`: Untuk export laporan ke Excel.
  - `guzzlehttp/guzzle`: HTTP Client.

## 📋 Persyaratan Sistem

- PHP >= 8.1
- Composer
- Database Driver (SQLite / MySQL)

## 🔧 Instalasi

1. **Clone Repository**
   ```bash
   git clone <repository-url> kos-finder
   cd kos-finder
   ```

2. **Install Dependencies**
   ```bash
   composer install
   npm install && npm run build
   ```

3. **Setup Environment**
   - Copy file `.env.example` ke `.env`:
     ```bash
     cp .env.example .env
     ```
   - Generate app key:
     ```bash
     php artisan key:generate
     ```

4. **Setup Database**
   - Buat file database SQLite (jika menggunakan SQLite):
     ```bash
     touch database/database.sqlite
     ```
   - Jalankan migrasi dan seeder:
     ```bash
     php artisan migrate --seed
     ```

5. **Setup Storage**
   ```bash
   php artisan storage:link
   ```

6. **Jalankan Server**
   ```bash
   php artisan serve
   ```

## 👥 Akun Default (Seeder)

- **Admin**: `admin@kosfinder.com` / `admin123`
- **Pemilik**: `budi@example.com` / `password123`
- **Penyewa**: `andi@example.com` / `password123`

## 📄 License

Project ini dilisensikan di bawah [MIT license](https://opensource.org/licenses/MIT).
