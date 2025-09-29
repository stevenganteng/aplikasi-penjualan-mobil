# Aplikasi Penjualan Mobil

Aplikasi web untuk mengelola penjualan mobil dengan fitur CRUD lengkap, dashboard yang modern, dan sistem autentikasi.

## Fitur

- 🔐 **Sistem Login** - Halaman login yang menarik dengan validasi
- 📊 **Dashboard Modern** - Statistik lengkap dengan UI yang responsif
- 🚗 **CRUD Mobil** - Create, Read, Update, Delete data mobil
- 📸 **Upload Gambar** - Upload dan preview gambar mobil
- 🎨 **UI Modern** - Desain yang menarik dengan Bootstrap 5 dan Font Awesome
- 📱 **Responsive** - Tampilan yang optimal di semua perangkat

## Teknologi

- **Backend**: Laravel 11
- **Database**: MySQL
- **Frontend**: Bootstrap 5, Font Awesome
- **Styling**: Custom CSS dengan gradient dan animasi

## Instalasi

### 1. Clone Repository
```bash
git clone <repository-url>
cd aplikasi_penjualan_mobil
```

### 2. Install Dependencies
```bash
composer install
```

### 3. Setup Environment
Buat file `.env` dan konfigurasi database MySQL:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=aplikasi_penjualan_mobil
DB_USERNAME=root
DB_PASSWORD=your_password
```

### 4. Generate Application Key
```bash
php artisan key:generate
```

### 5. Jalankan Migration
```bash
php artisan migrate
```

### 6. Seed Database (User Admin)
```bash
php artisan db:seed --class=AdminUserSeeder
```

### 7. Jalankan Server
```bash
php artisan serve
```

## Login Default

- **Email**: admin@admin.com
- **Password**: password

## Struktur Database

### Tabel `cars`
- `id` - Primary key
- `brand` - Merek mobil
- `model` - Model mobil
- `year` - Tahun produksi
- `color` - Warna mobil
- `price` - Harga mobil
- `fuel_type` - Jenis bahan bakar
- `mileage` - Kilometer
- `description` - Deskripsi mobil
- `image` - Path gambar mobil
- `is_sold` - Status penjualan
- `created_at` - Tanggal dibuat
- `updated_at` - Tanggal diupdate

## Fitur Aplikasi

### Dashboard
- Statistik total mobil
- Mobil tersedia vs terjual
- Total nilai inventori
- Daftar mobil terbaru

### Manajemen Mobil
- **Tambah Mobil**: Form lengkap dengan validasi
- **Lihat Semua**: Tabel dengan fitur pencarian
- **Edit Mobil**: Update data dengan preview gambar
- **Hapus Mobil**: Konfirmasi sebelum menghapus
- **Detail Mobil**: Tampilan detail lengkap

### Upload Gambar
- Support format: JPG, PNG, GIF
- Maksimal ukuran: 2MB
- Preview gambar saat upload
- Auto-resize dan optimasi

## Screenshots

### Halaman Login
- Desain modern dengan gradient background
- Animasi floating cars
- Validasi form yang user-friendly

### Dashboard
- Cards statistik dengan gradient
- Quick actions untuk navigasi cepat
- Daftar mobil terbaru dengan preview

### CRUD Mobil
- Form yang intuitif dengan validasi
- Tabel responsif dengan fitur pencarian
- Modal konfirmasi untuk aksi berbahaya

## Customization

### Mengubah Warna Tema
Edit file `resources/views/layouts/app.blade.php` pada bagian CSS:
```css
body {
    background: linear-gradient(135deg, #your-color-1 0%, #your-color-2 100%);
}
```

### Menambah Field Baru
1. Buat migration baru
2. Update model `Car.php`
3. Update form di views
4. Update controller validation

## Troubleshooting

### Error Database Connection
- Pastikan MySQL server berjalan
- Cek konfigurasi di `.env`
- Pastikan database sudah dibuat

### Error Upload Gambar
- Pastikan folder `public/images/cars` ada
- Cek permission folder
- Pastikan ukuran file < 2MB

### Error 500
- Cek log di `storage/logs/laravel.log`
- Pastikan APP_KEY sudah di-generate
- Cek permission folder storage

## Contributing

1. Fork repository
2. Buat feature branch
3. Commit perubahan
4. Push ke branch
5. Buat Pull Request

## License

MIT License - bebas digunakan untuk keperluan komersial maupun non-komersial.

## Support

Jika ada pertanyaan atau masalah, silakan buat issue di repository ini.