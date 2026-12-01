# LiteraHub - Sistem Manajemen Perpustakaan Digital

Aplikasi web manajemen perpustakaan digital berbasis Laravel, dikerjakan oleh **Tim A, kelas 49-10** untuk mata kuliah Pengembangan Aplikasi Web (PAW) Ganjil 2026/2027.

Aplikasi ini punya antarmuka web dan REST API berformat JSON. Pengguna bisa melihat katalog buku dan daftar penerbit, sedangkan admin bisa menambah, mengubah, dan menghapus datanya.

## Fitur

**Katalog & Buku (Modul A)**
- Data buku: judul, ISBN, penulis, penerbit, tahun terbit, kategori, stok, jumlah halaman, deskripsi, dan cover.
- Pencarian berdasarkan judul atau penulis, daftar dibagi per 10 data.
- Kategori disimpan di tabel sendiri (`kategoris`) dan dihubungkan lewat `kategori_id`.
- Admin bisa tambah, ubah, dan hapus buku. Pengguna biasa hanya bisa melihat daftar dan detail.

**Penerbit & Supplier (Modul C)**
- Data penerbit: nama, kontak sales, alamat, dan wilayah asal.
- Semua pengguna yang login bisa melihat daftar penerbit. Admin bisa tambah, ubah, dan hapus.
- Endpoint API penerbit bersifat publik dan hanya-baca (GET), bisa difilter per wilayah.

**Autentikasi & peran**
- Login dan register lewat web, serta login berbasis token (Laravel Sanctum) untuk API.
- Dua peran: `admin` dan `pengguna`. Orang yang mendaftar lewat halaman register otomatis menjadi pengguna biasa.

## Tim

| Nama | Modul |
|------|-------|
| Nabil Athalla (102022300363) | Modul A: Katalog & Buku, autentikasi |
| Fajar (102022300194) | Modul C: Penerbit & Supplier |
| Luthfi (102022300028) | Modul B: Anggota & Kartu |

## Teknologi

- PHP 8.3 atau lebih baru (Laravel 13; untuk hosting disarankan PHP 8.4)
- Laravel 13 dan Laravel Sanctum
- SQLite (bawaan, tanpa setting tambahan), MySQL opsional
- Blade dan Bootstrap 5
- Composer

## Cara menjalankan

```bash
git clone https://github.com/PAW-Ganjil-2627-SI/49-10_Tim_A_LiteraHub.git
cd 49-10_Tim_A_LiteraHub

composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

Lalu buka http://127.0.0.1:8000.

Kalau memakai SQLite dan muncul error file database tidak ditemukan, buat dulu file kosongnya:

```bash
touch database/database.sqlite
```

Untuk memakai MySQL, buat databasenya lebih dulu, ubah bagian `DB_` di file `.env`, lalu jalankan `php artisan migrate --seed`.

## Akun untuk mencoba

Akun ini dibuat oleh seeder.

| Peran    | Email                | Password |
|----------|----------------------|----------|
| Admin    | admin@literahub.test | admin123 |
| Pengguna | user@literahub.test  | user123  |

Saat login, pilih peran di dropdown "Login sebagai". Peran yang dipilih harus sama dengan peran akunnya, kalau tidak login ditolak. Akun admin hanya bisa dibuat lewat seeder atau langsung di database.

Seeder juga mengisi 5 kategori, 4 buku contoh, dan 2 penerbit contoh.

## Halaman web

| URL | Keterangan | Akses |
|-----|------------|-------|
| `/login`, `/register` | Masuk dan daftar | Tamu |
| `/buku` | Daftar buku (`?q=kata` untuk mencari) | Login |
| `/buku/{id}` | Detail buku | Login |
| `/buku/create`, `/buku/{id}/edit` | Tambah dan ubah buku | Admin |
| `/publishers` | Daftar penerbit | Login |
| `/publishers/create`, `/publishers/{id}/edit` | Tambah dan ubah penerbit | Admin |

## REST API

Base URL: `http://127.0.0.1:8000/api`

### Buku

| Method | Endpoint     | Keterangan                   | Akses  |
|--------|--------------|------------------------------|--------|
| POST   | /login       | Login, mengembalikan token   | Publik |
| GET    | /buku        | Daftar buku (bisa `?q=kata`) | Publik |
| GET    | /buku/{id}   | Detail satu buku             | Publik |
| POST   | /buku        | Tambah buku                  | Admin  |
| PUT    | /buku/{id}   | Ubah buku                    | Admin  |
| DELETE | /buku/{id}   | Hapus buku                   | Admin  |
| POST   | /logout      | Hapus token                  | Admin  |

### Penerbit

| Method | Endpoint          | Keterangan                                      | Akses  |
|--------|-------------------|-------------------------------------------------|--------|
| GET    | /publishers       | Semua penerbit (bisa `?wilayah=Jawa Barat`)     | Publik |
| GET    | /publishers/{id}  | Detail satu penerbit, 404 kalau tidak ditemukan | Publik |

### Contoh pemakaian

Ambil token admin:

```bash
curl -X POST http://127.0.0.1:8000/api/login \
  -H "Accept: application/json" \
  -d "email=admin@literahub.test" \
  -d "password=admin123"
```

Kirim token itu di header setiap request ke endpoint admin:

```
Authorization: Bearer <token>
Accept: application/json
```

Contoh body untuk `POST /buku`:

```json
{
  "judul": "Belajar Laravel",
  "isbn": "9786020000099",
  "penulis": "Budi Santoso",
  "penerbit": "Informatika",
  "tahun": 2023,
  "kategori_id": 1,
  "stok": 5
}
```

Kode balasan: `422` kalau validasi gagal (disertai pesan kesalahan), `403` kalau yang mengakses endpoint admin bukan admin, `404` kalau data tidak ditemukan.

## Struktur database

| Tabel | Isi |
|-------|-----|
| `users` | Akun, dengan kolom `role` (`admin` atau `pengguna`) |
| `kategoris` | Kategori buku |
| `bukus` | Data buku, `kategori_id` menunjuk ke `kategoris` |
| `publishers` | Data penerbit (nama, kontak sales, alamat, wilayah asal) |
| `personal_access_tokens` | Token Sanctum untuk API |

Kolom `penerbit` di tabel `bukus` sengaja berupa teks biasa, bukan relasi ke `publishers`, supaya Modul A tidak bergantung pada modul lain.

## Struktur penting

```
app/Http/Controllers/BukuController.php              controller web buku
app/Http/Controllers/PublisherController.php         controller web penerbit
app/Http/Controllers/AuthController.php              login, register, logout
app/Http/Controllers/Api/                            controller API (buku, penerbit, auth)
app/Http/Middleware/AdminMiddleware.php              pembatas akses admin
app/Models/                                          Buku, Kategori, Publisher, User
database/migrations/                                 struktur tabel
database/seeders/DatabaseSeeder.php                  akun dan data contoh
resources/views/                                     tampilan (auth, buku, publishers, layouts)
routes/web.php, routes/api.php                       definisi rute
```

## Catatan

- Cover buku disimpan di `storage/app/public/covers`, jadi `php artisan storage:link` perlu dijalankan sekali.
- File `.env` tidak ikut di repo. Salin dari `.env.example` lalu isi `APP_KEY` dengan `php artisan key:generate`.
- Untuk deployment, pakai `APP_ENV=production` dan `APP_DEBUG=false`, serta ganti password admin bawaan seeder sebelum aplikasi dibuka ke publik.
