# FlipPlay

**FlipPlay** adalah aplikasi web katalog dan manajemen koleksi media hiburan yang dikembangkan selama praktikum Pemrograman Web (Modul 1–6). Proyek ini terdiri dari backend REST API berbasis **Laravel** (`FliRest/`) dengan autentikasi JWT serta frontend berbasis **HTML, Tailwind CSS, dan JavaScript** (`Demo/`).

> Disusun oleh: **Daffa Farrell Nur Habibi** (`202410370110475`)

---

## Deskripsi Singkat Proyek

FlipPlay memungkinkan pengguna menjelajahi katalog hiburan lintas kategori (**Anime**, **Manga**, **Drama**, dan **Novel**). Aplikasi membagi hak akses ke dalam dua peran:

- **Member (`user`)**: Melihat katalog publik, mencari judul, melihat detail media, dan mengelola koleksi pribadi.
- **Creator (`creator`)**: Mengelola seluruh data katalog (Create, Read, Update, Delete) beserta unggahan thumbnail melalui Creator Studio Dashboard.

Seluruh komunikasi antara frontend dan backend menggunakan REST API JSON dengan autentikasi Bearer Token (JWT).

---

## Struktur Direktori

```text
FlipPlay/
├── Demo/                                  # Frontend (HTML, Tailwind CSS, Vanilla JS)
│   ├── assets/                            # Aset gambar & ikon statis
│   ├── src/
│   │   ├── index.html                     # Halaman beranda
│   │   ├── login.html & register.html     # Halaman autentikasi
│   │   ├── anime.html, manga.html,
│   │   │   drama.html, novel.html         # Halaman katalog publik
│   │   ├── dashboard.html                 # Dashboard Member & Creator Studio
│   │   ├── app.js, auth.js, catalog.js,
│   │   │   dashboard.js, home.js          # Logika frontend & integrasi API
│   │   ├── drama.js, novel.js             # Integrasi API eksternal (TMDB / Big Book API)
│   │   ├── config.example.js              # Contoh konfigurasi frontend (tanpa API key)
│   │   ├── main.css & output.css          # Stylesheet (Tailwind CSS)
│   ├── .env.example                       # Contoh variabel environment frontend
│   └── .gitignore
├── FliRest/                               # Backend REST API (Laravel)
│   ├── app/                               # Controller, Model, Request, Resource, Middleware
│   ├── config/                            # Konfigurasi Laravel & JWT
│   ├── database/                          # Migrations, Factories, dan Seeders
│   ├── routes/api.php                     # Definisi endpoint REST API
│   ├── FliRest_API.postman_collection.json# Koleksi Postman untuk pengujian API
│   ├── .env.example                       # Contoh konfigurasi environment backend
│   ├── .gitignore
│   └── README.md                          # Dokumentasi detail seluruh endpoint API
└── README.md
```

---

## Teknologi yang Digunakan

- **Backend**: PHP `^8.3`, Laravel `^13.17`, `php-open-source-saver/jwt-auth` (JWT Bearer Token)
- **Database**: SQLite atau MySQL (dikonfigurasi melalui `.env`)
- **Frontend**: HTML5, Tailwind CSS, Vanilla JavaScript (Fetch API)
- **Pengujian API**: Postman (`FliRest/FliRest_API.postman_collection.json`)

---

## Instalasi, Konfigurasi, dan Cara Menjalankan

> **Keamanan Konfigurasi:** Seluruh konfigurasi sensitif (kredensial database, `APP_KEY`, `JWT_SECRET`, dan API key) **tidak** disimpan di source code atau di-push ke repository. Gunakan file `.env` (backend) dan `Demo/src/config.js` (frontend) yang sudah masuk ke `.gitignore`.

### 1. Prasyarat

- PHP `>= 8.3` dan Composer
- Node.js & npm (opsional, untuk build aset Vite Laravel)
- SQLite atau MySQL
- Postman (untuk pengujian endpoint API)

### 2. Menjalankan Backend (`FliRest/`)

```bash
cd FliRest

# 1. Install dependensi PHP
composer install

# 2. Salin file environment
cp .env.example .env
# (Pada Windows PowerShell: Copy-Item .env.example .env)

# 3. Generate application key dan JWT secret
php artisan key:generate
php artisan jwt:secret
```

Sesuaikan konfigurasi database di `FliRest/.env`.

**Opsi A — SQLite:**
```env
DB_CONNECTION=sqlite
```
Pastikan file database tersedia:
```bash
# Linux/macOS:
touch database/database.sqlite
# Windows PowerShell:
New-Item -ItemType File -Path database/database.sqlite -Force
```

**Opsi B — MySQL:**
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database
DB_USERNAME=root
DB_PASSWORD=
```

> Catatan: Pada `FliRest/.env.example` terdapat contoh `DB_CONNECTION=sqlite` dan `DB_CONNECTION=mysql` di bagian bawah. Pastikan hanya satu blok `DB_CONNECTION` yang aktif di `.env` Anda.

Lanjutkan migrasi, seeding, symlink storage, dan jalankan server:

```bash
# 4. Jalankan migrasi dan seeder
php artisan migrate --seed

# 5. Buat symbolic link storage agar thumbnail dapat diakses publik
php artisan storage:link

# 6. Jalankan server lokal
php artisan serve
```

Backend berjalan di `http://127.0.0.1:8000` dengan base URL API:
`http://127.0.0.1:8000/api`

Akun seeder lokal didefinisikan pada:
- `FliRest/database/seeders/CreatorSeeder.php` (role `creator`)
- `FliRest/database/seeders/UserSeeder.php` (role `user`)

### 3. Menjalankan Frontend (`Demo/`)

```bash
cd Demo/src

# Salin file konfigurasi contoh menjadi config.js (diabaikan oleh git)
cp config.example.js config.js
# (Pada Windows PowerShell: Copy-Item config.example.js config.js)
```

Sesuaikan nilai di `Demo/src/config.js` (referensi juga tersedia di `Demo/.env.example`):

```js
window.FLIPLAY_CONFIG = {
  "API_BASE_URL": "http://127.0.0.1:8000/api",
  "TMDB_BASE_URL": "https://api.themoviedb.org/3",
  "TMDB_IMAGE_BASE_URL": "https://image.tmdb.org/t/p/w500",
  "TMDB_API_KEY": "ISI_API_KEY_TMDB_JIKA_DIPERLUKAN",
  "BIGBOOK_BASE_URL": "https://api.bigbookapi.com/search-books",
  "BIGBOOK_API_KEY": "ISI_API_KEY_BIGBOOK_JIKA_DIPERLUKAN"
};
```

Jalankan folder `Demo/src` menggunakan HTTP server lokal (misalnya ekstensi **Live Server** di VS Code, atau `php -S 127.0.0.1:5500 -t Demo/src`), lalu buka `index.html` di browser. Pastikan backend `FliRest` sedang berjalan.

---

## Daftar Fitur dan Cara Penggunaan

### 1. Autentikasi (JWT)
- **Register (`register.html` / `POST /api/auth/register`)**: Buka halaman **Daftar**, isi nama, email unik, password (minimal 8 karakter), serta konfirmasi password. Akun baru otomatis memperoleh role `user`.
- **Login (`login.html` / `POST /api/auth/login`)**: Masuk menggunakan email dan password. Token JWT disimpan di `localStorage` browser dan dikirim pada header `Authorization: Bearer <token>`.
- **Profil Aktif (`GET /api/auth/me`)** & **Logout (`POST /api/auth/logout`)**: Klik tombol **Keluar** di navbar atau dashboard untuk mengakhiri sesi dan menghapus token.

### 2. Katalog Publik & Pencarian
Tersedia halaman katalog publik untuk empat jenis media:
- **Anime** (`anime.html` → `GET /api/animes`, `GET /api/animes/{id}`)
- **Manga** (`manga.html` → `GET /api/mangas`, `GET /api/mangas/{id}`)
- **Drama** (`drama.html` → `GET /api/dramas`, `GET /api/dramas/{id}`)
- **Novel** (`novel.html` → `GET /api/novels`, `GET /api/novels/{id}`)

**Cara penggunaan:**
1. Pilih kategori dari menu navigasi (**Anime**, **Manga**, **Drama**, **Novel**).
2. Gunakan kolom pencarian untuk memfilter judul (`?search=...`).
3. Klik kartu media untuk membuka modal detail (genre, jumlah episode/chapter, tahun rilis, dan sinopsis).

### 3. Dashboard Member (`role: user`)
Akses `dashboard.html` setelah login sebagai member:
- **Ringkasan**: Statistik koleksi pribadi yang dimiliki.
- **Koleksi Saya**: Daftar Anime & Manga (dan dukungan endpoint backend untuk Drama & Novel) yang telah disimpan.
- **Jelajahi**: Telusuri katalog dan tekan **Tambah ke koleksi** / **Hapus** langsung dari katalog maupun dashboard.

Endpoint koleksi:
- `GET /api/members/{user}/collections`
- `POST` / `DELETE` `/api/members/{user}/animes/{anime}`
- `POST` / `DELETE` `/api/members/{user}/mangas/{manga}`
- `POST` / `DELETE` `/api/members/{user}/dramas/{drama}`
- `POST` / `DELETE` `/api/members/{user}/novels/{novel}`

### 4. Creator Studio Dashboard (`role: creator`)
Akses `dashboard.html` setelah login sebagai creator:
- Kelola CRUD penuh untuk **Anime**, **Manga**, **Drama**, dan **Novel**.
- Mendukung unggah gambar thumbnail (`multipart/form-data`). Untuk pembaruan data dengan file pada Laravel, frontend mengirim `POST` dengan field `_method=PUT`.
- Gunakan tombol **Tambah**, **Edit**, dan **Hapus** pada tab kategori yang diinginkan, lengkap dengan validasi dan dialog konfirmasi.

---

## Dokumentasi API & Pengujian Postman

- Dokumentasi lengkap setiap endpoint, header, request body, validasi, dan contoh response tersedia di [`FliRest/README.md`](./FliRest/README.md).
- Untuk pengujian API menggunakan Postman, impor file:
  `FliRest/FliRest_API.postman_collection.json`
  Lalu jalankan request sesuai urutan (`Login` untuk mendapatkan Bearer Token, dilanjutkan pengujian endpoint katalog, CRUD creator, dan koleksi member).
