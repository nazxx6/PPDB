# PPDB Online

Sistem Penerimaan Peserta Didik Baru berbasis web, dibangun dengan Laravel 13.

## Fitur

- Pendaftaran online oleh calon siswa
- Pengisian data diri dan data orang tua/wali
- Upload dokumen persyaratan (ijazah, KK, foto, dll)
- Status penerimaan yang bersifat privat per akun
- Pembayaran konfirmasi via virtual akun (lunas / cicilan)
- Panel admin untuk verifikasi dokumen, seleksi, dan konfirmasi pembayaran
- Manajemen kuota penerimaan

## Akun Default

| Role  | Email             | Password |
|-------|-------------------|----------|
| Admin | admin@ppdb.sch.id | admin123 |

---

## Cara Menjalankan

### Opsi 1 — Docker (Direkomendasikan)

Paling simpel, tidak perlu install PHP, Apache, atau MariaDB secara manual.

**Prasyarat:** [Docker](https://docs.docker.com/get-docker/) dan [Docker Compose](https://docs.docker.com/compose/install/)

```bash
# Ekstrak project lalu masuk ke foldernya
cd PPDB

# Jalankan semua container
docker compose up --build
```

Tunggu hingga proses build selesai, lalu akses:

| Layanan    | URL                   |
|------------|-----------------------|
| Aplikasi   | http://localhost:8000 |
| phpMyAdmin | http://localhost:8080 |

Untuk menghentikan:
```bash
docker compose down
```

Untuk menghentikan dan menghapus semua data (database, storage):
```bash
docker compose down -v
```

---

### Opsi 2 — Manual (Tanpa Docker)

**Prasyarat:**
- PHP >= 8.3
- Composer
- Web server (Apache / Nginx) atau cukup `php artisan serve`
- MariaDB / MySQL **atau** SQLite

#### Setup dengan MariaDB/MySQL

**1. Install dependencies**
```bash
composer install
```

**2. Buat file environment**
```bash
cp .env.example .env
```

**3. Edit `.env` sesuai konfigurasi database**
```env
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ppdb
DB_USERNAME=root
DB_PASSWORD=password_anda
```

**4. Buat database**
```sql
CREATE DATABASE ppdb;
```

**5. Jalankan setup**
```bash
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
```

**6. Jalankan server**
```bash
php artisan serve
```

Akses di `http://localhost:8000`

---

#### Setup dengan SQLite (Paling Simpel)

Tidak perlu install database apapun.

Edit `.env`:
```env
DB_CONNECTION=sqlite
```

Lalu:
```bash
composer install
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

---

#### Setup dengan Apache Virtual Host

**1. Taruh project di document root**

- Arch Linux: `/srv/http/PPDB`
- XAMPP Windows: `C:\xampp\htdocs\PPDB`
- XAMPP Linux: `/opt/lampp/htdocs/PPDB`

**2. Tambahkan Virtual Host**
```apache
<VirtualHost *:80>
    ServerName ppdb.test
    DocumentRoot "/path/to/PPDB/public"
    <Directory "/path/to/PPDB/public">
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

**3. Tambahkan ke `/etc/hosts`**
```
127.0.0.1   ppdb.test
```

**4. Restart Apache dan akses `http://ppdb.test`**

---

## Ekstensi PHP yang Dibutuhkan

```
pdo_mysql / pdo_sqlite
mbstring
xml
zip
fileinfo
bcmath
curl
openssl
tokenizer
ctype
```

Di Arch Linux, aktifkan ekstensi via `/etc/php/php.ini` dengan menghapus `;` di depan nama ekstensi yang dibutuhkan.

---

## Struktur Database

| Tabel      | Keterangan                              |
|------------|-----------------------------------------|
| users      | Akun login siswa dan admin              |
| pendaftar  | Data diri calon siswa                   |
| orang_tua  | Data orang tua/wali                     |
| dokumen    | File dokumen yang diunggah              |
| pembayaran | Data virtual akun dan status pembayaran |
| kuota      | Kuota penerimaan per tahun ajaran       |

---

## Teknologi

- **Backend:** Laravel 13 (PHP 8.3)
- **Frontend:** Blade + Tailwind CSS (CDN) + Font Awesome (CDN)
- **Database:** MariaDB / MySQL / SQLite
- **Web Server:** Apache / PHP built-in server
