Pemrograman Web - OBE

Proyek awal untuk persiapan praktikum Pemrograman Web berbasis Outcome-Based Education (OBE).

Teknologi yang Digunakan
- PHP 8.4
- Web Server: Apache (Laragon 5)
- HTML5

Cara Menjalankan Proyek via Laragon 5
1. Jalankan Laragon (`Start All`).
2. Pastikan versi PHP diatur ke `8.4`.
3. Simpan proyek di `D:\laragon\www\pemweb-obe`.
4. Akses melalui URL `http://localhost/pemweb-obe/`.

URL Lokal
- `http://localhost/pemweb-obe/`

#ini perubahan yang saya lakuin untuk praktikum


| No | Nama Asset / URL | Method | Status | Content-Type | Size | Fungsi Request |
| :---: | :--- | :---: | :---: | :--- | :---: | :--- |
| 1 | `reset.css?ver=3.4.9` | GET | 200 | text/css | 5,496 B | Menetralkan styling bawaan browser agar tampilan elemen web konsisten. |
| 2 | `theme.css?ver=3.4.9` | GET | 200 | text/css | 5,097 B | Memuat aturan tema dasar, warna, dan font bawaan situs. |
| 3 | `header-footer.css?ver=3.4.9` | GET | 200 | text/css | 7,182 B | Memuat tata letak dan gaya khusus untuk area header dan footer. |
| 4 | `elementor-icons.min.css?ver=5.29.0` | GET | 200 | text/css | 19,778 B | Menyediakan pustaka ikon visual untuk komponen UI Elementor. |
| 5 | `custom-frontend.min.css?ver=1769322192` | GET | 200 | text/css | 173,853 B | Memuat gaya kustom utama untuk keseluruhan tampilan frontend web. |



# Proyek PemWeb - WebLab (Inventaris Laboratorium)

Deskripsi singkat: Portal inventaris laboratorium Teknik Komputer untuk mencatat data alat dan status kondisi laboratorium.

## Cara Menjalankan
1. Jalankan Laragon 5 atau gunakan ekstensi Live Server di VS Code.
2. Buka file `index.html` pada browser.

## Catatan Fitur Selesai
-  Struktur HTML5 semantik (`header`, `nav`, `main`, 3 `section`, `article`, `form`, `footer`)
-  Hirarki heading terstruktur (`h1`, `h2`, `h3`)
-  Penggunaan `alt` text pada gambar (informatif, dekoratif, dan link)
-  Form kontak sederhana dengan `label` terikat `input`
-  Aksesibilitas navigasi keyboard (Tab navigation)

## AI Usage Log
- AI Tool: Gemini
- Penggunaan: Membantu penyusunan struktur HTML5 semantik, penataan alt text gambar, pembuatan form terikat label, serta panduan alur Git workflow.

### Alur login berbasis Session (yang dipakai)
```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server PHP
    participant D as Database
    B->>S: POST /api/login.php (email, password)
    S->>D: SELECT user WHERE email
    D-->>S: user + password_hash
    S->>S: password_verify() + session_regenerate_id(true)
    S-->>B: 200 + Set-Cookie PHPSESSID (HttpOnly, SameSite=Lax)
    B->>S: GET /api/alats.php (Cookie PHPSESSID)
    S->>S: baca $_SESSION (user_id, role) lalu requireRole()
    S-->>B: 200 / 401 / 403
    B->>S: POST /api/logout.php
    S->>S: session_destroy()
    S-->>B: 200 (cookie dihapus)
```

### Alur hipotetis berbasis JWT
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: POST /login (email, password)
    S->>S: verifikasi password, buat JWT (claims sub, role, exp) lalu tandatangani
    S-->>C: 200 + token
    C->>C: simpan token
    C->>S: GET /api/alat (Authorization Bearer token)
    S->>S: verifikasi tanda tangan dan exp (tanpa lookup session)
    S-->>C: 200 / 401 / 403
    Note over C,S: Logout = client membuang token
```

| Aspek | Session | JWT |
|---|---|---|
| State | Disimpan di **server** (`$_SESSION`) | Dibawa **di dalam token** (stateless) |
| Penyimpanan di client | Cookie `PHPSESSID` (HttpOnly, tidak terbaca JS) | Memory/storage; perlu dirancang aman |
| Logout | Mudah: `session_destroy()`, sesi langsung mati | Token tetap valid sampai `exp` kecuali ada denylist/revocation |
| Cocok untuk | Web tradisional same-origin (proyek ini) | API stateless, mobile, multi-client |

## Endpoint Autentikasi & Sesi (Modul 12)

| Method | Path | Tujuan | Body | Sukses | Gagal |
|---|---|---|---|---|---|
| POST | /api/register.php | Daftar akun (role viewer) | nama, email, password | 201 | 405, 409, 422, 500 |
| POST | /api/login.php | Login, buat session | email, password | 200 | 400, 401, 405, 500 |
| POST | /api/logout.php | Akhiri session | – | 200 | 405, 500 |
| GET | /api/me.php | Profil user login | – | 200 | 401, 500 |

## Role / Authorization Matrix

| Endpoint | Anonymous | Viewer | Petugas | Admin |
|---|:-:|:-:|:-:|:-:|
| POST /api/register.php | ✓ | ✓ | ✓ | ✓ |
| POST /api/login.php | ✓ | ✓ | ✓ | ✓ |
| POST /api/logout.php | ✓ | ✓ | ✓ | ✓ |
| GET /api/me.php | 401 | ✓ | ✓ | ✓ |
| GET /api/alats.php | 401 | ✓ | ✓ | ✓ |
| POST /api/alats.php | 401 | 403 | ✓ | ✓ |
| PUT/PATCH /api/alats.php?id= | 401 | 403 | ✓ | ✓ |
| DELETE /api/alats.php?id= | 401 | 403 | 403 | ✓ |

**Justifikasi:** aplikasi inventaris lab punya tiga peran dengan tanggung jawab berbeda. Viewer (mahasiswa) hanya melihat ketersediaan alat. Petugas (asisten lab) mencatat dan memperbarui data alat. Admin (dosen/laboran) memegang hak tertinggi termasuk menghapus data, karena penghapusan tidak dapat dibatalkan. Registrasi publik selalu menghasilkan role `viewer`; role petugas/admin hanya diberikan lewat seed/database. Semua pengecekan dilakukan di server (`requireLogin()` dan `requireRole()`), UI hanya menyembunyikan tombol untuk kenyamanan.

## Bukti Skenario Akses (Modul 12)

| # | Skenario | Role | Request | Harapan | Hasil aktual | Screenshot |
|---|---|---|---|---|---|---|
| 1 | Anonymous baca data | – | GET alats.php | 401 | 401 Unauthorized (`UNAUTHENTICATED`: Silakan login terlebih dahulu) | `ss-01-anon-baca.png` |
| 2 | Login salah | – | POST login.php | 401 | 401 Unauthorized (`INVALID_CREDENTIALS`: Email atau password salah) | `ss-02-login-salah.png` |
| 3 | Viewer baca | viewer | GET alats.php | 200 | 200 OK (Data daftar alat tampil beserta total halaman) | `ss-03-viewer-baca.png` |
| 4 | Viewer tambah | viewer | POST alats.php | 403 | 403 Forbidden (`FORBIDDEN`: Akses ditolak, peran tidak memiliki izin) | `ss-04-viewer-tambah.png` |
| 5 | Petugas tambah | petugas | POST alats.php | 201 | 201 Created (Data alat baru berhasil ditambahkan) | `ss-05-petugas-tambah.png` |
| 6 | Petugas hapus | petugas | DELETE alats.php | 403 | 403 Forbidden (`FORBIDDEN`: Akses ditolak, peran tidak memiliki izin) | `ss-06-petugas-hapus.png` |
| 7 | Admin hapus | admin | DELETE alats.php | 204 | 204 No Content (Data alat berhasil dihapus oleh admin) | `ss-07-admin-hapus.png` |
| 8 | Akses setelah logout | – | GET alats.php | 401 | 401 Unauthorized (`UNAUTHENTICATED`: Sesi berakhir setelah logout) | `ss-08-akses-setelah-logout.png` |
| 9 | Register valid | – | POST register.php | 201 | 201 Created (Akun dibuat dengan `role: viewer`, tanpa `password_hash`) | `ss-09-register-valid.png` |
| 10 | Register email ganda | – | POST register.php | 409 | 409 Conflict (`CONFLICT`: Email sudah terdaftar) | `ss-10-register-duplikat.png` |

### Cara Menjalankan Proyek:
1. Clone repository ini ke komputer lokalmu.
2. Salin file `.env.example` dan ubah namanya menjadi `.env`, lalu sesuaikan konfigurasi database (`DB_USER` dan `DB_PASS`) sesuai akun lokalmu.
3. Jalankan perintah `composer install` di terminal untuk mengunduh pustaka *vendor*.
4. Jalankan server lokal (Laragon) dan akses proyek melalui browser atau Postman.

## Latihan Modul 13 (Security Review & Remediation)

### Latihan 1: Tiga Titik Input dan Tiga Titik Output

#### **Tabel Titik Input**
| Titik Input | Lokasi | Kontrol Keamanan |
| :--- | :--- | :--- |
| Form tambah/ubah alat (nama, kategori, jumlah, kondisi) | `crud.js` $\rightarrow$ `alats.php` (POST/PUT) | Validasi server (422), *prepared statement* |
| Query string (`q`, `kategori`, `page`, `limit`, `id`) | `GET alats.php` | Validasi integer, *placeholder*, pembatasan *limit* |
| Form login/register (email, password, nama) | `auth.js` $\rightarrow$ `login.php` / `register.php` | Validasi input, *prepared statement*, `password_hash` |

#### **Tabel Titik Output**
| Titik Output | Lokasi | Kontrol Keamanan |
| :--- | :--- | :--- |
| Tabel data alat | `crud.js` (renderTable) | Render aman menggunakan `textContent` |
| Pesan status/error dan nama user | `crud.js`, `auth.js` | Render aman menggunakan `textContent` |
| Kartu data API publik | `app.js` (renderUsers) | Render aman menggunakan `textContent` (data eksternal tidak tepercaya) |

---

### Latihan 2: Pengujian Peran Viewer & Request Manual (DELETE)
- Verifikasi pembatasan hak akses di mana user dengan peran *viewer* dilarang melakukan modifikasi data.
- Percobaan *request* manual `DELETE` (baik melalui Postman maupun *Console* browser dengan atau tanpa token) akan ditolak oleh server dengan status **`403 Forbidden`**.

---

### Latihan 3: Secret Management & Strategi Keamanan
- Kredensial sensitif seperti `DB_USER` dan `DB_PASS` pada file `.env` disembunyikan menggunakan `.gitignore`.
- Repositori publik hanya mengunggah file templat `.env.example`.
- Aplikasi menggunakan akun basis data khusus berhak akses minimum (`weblab_app`) bukan `root`, serta mengganti kredensial lama yang sempat terekspos.


Analisis Temuan Lighthouse & Dampak bagi Pengguna
Pada audit awal, rasio kontras warna tombol WhatsApp (teks putih di atas latar hijau terang) berada di angka 1,98:1, jauh di bawah ambang batas aksesibilitas WCAG minimal 4,5:1. Kondisi ini berdampak langsung ketika mahasiswa atau asisten lab mengakses WebLab lewat ponsel di ruangan yang terang atau di luar ruangan—tulisan tombol menjadi buram dan sulit terbaca, terlebih bagi pengguna dengan gangguan penglihatan ringan (low vision). Setelah warna latar digelapkan menjadi #0a5c33, rasio kontras meningkat menjadi 8,1:1 sehingga tombol kontak bantuan kini terlihat jelas di berbagai kondisi pencahayaan tanpa mengubah tata letak maupun fungsi utamanya.

---

## Deployment & Pengujian Akhir (Modul 14)

### URL Staging / Production
- **Aplikasi Online:** https://weblab-zaskia.infinityfree.io

### Akun Demo (Khusus Penilaian)
| Peran | Email | Password | Hak Akses |
|---|---|---|---|
| Admin | `admin@ubt.ac.id` | `password` | Lihat, Tambah, Edit, dan Hapus data alat |
| Petugas | `petugas@ubt.ac.id` | `password` | Lihat, Tambah, dan Edit data alat |
| Viewer | `viewer@ubt.ac.id` | `password` | Hanya melihat daftar inventaris alat |

### Cara Menjalankan Aplikasi
1. **Lingkungan Lokal (Laragon / XAMPP):**
   - Clone repositori ini ke direktori web server (misalnya `C:\laragon\www\pemweb-obe`).
   - Jalankan `composer install` untuk memasang dependensi PHP.
   - Salin `.env.example` menjadi `.env`, lalu sesuaikan konfigurasi database lokal (`DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`).
   - Impor skema dan data awal SQL ke MySQL lokal, lalu akses melalui `http://localhost/pemweb-obe/`.
2. **Lingkungan Online (Production/Staging):**
   - Panduan lengkap langkah deployment, konfigurasi produksi, dan penanganan kendala hosting tersedia pada dokumen [`docs/deployment.md`](docs/deployment.md).

### Dokumentasi Pengujian & Continuous Integration
- **Rencana & Hasil Uji (TC-01 s.d. TC-14 + Regression Online):** Lihat [`TEST_PLAN.md`](TEST_PLAN.md).
- **Catatan Deployment & Checklist:** Lihat [`docs/deployment.md`](docs/deployment.md).
- **Continuous Integration (CI):** Repositori ini dilengkapi workflow GitHub Actions (`.github/workflows/php-lint.yml`) yang otomatis menjalankan pemeriksaan sintaks (`php -l`) pada seluruh berkas PHP setiap kali terjadi *push* atau *pull request* ke branch `main`.