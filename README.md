# WebLab - Sistem Inventaris Laboratorium Teknik Komputer

> Proyek individu Pemrograman Web (26TJ453127), Prodi Teknik Komputer, Universitas Borneo Tarakan.
> **Versi:** v1.0.0-rc1 | **URL online:** <https://...> | **Repo:** https://github.com/kayoo-7z/pemweb-obe

## 1. Tujuan aplikasi
WebLab mencatat dan memantau inventaris alat laboratorium (jumlah, kategori, kondisi) secara terstruktur.

## 2. Masalah dan pengguna sasaran
Pencatatan alat lab secara manual sulit dipantau dan rawan salah. Pengguna: **mahasiswa** (viewer, melihat ketersediaan), **asisten lab** (petugas, menambah/mengubah data), **laboran/dosen** (admin, termasuk menghapus data).

## 3. Fitur utama
- CRUD data alat dari UI ke API ke database (validasi server, respons konsisten)
- Pencarian, filter kategori, dan pagination
- Register, login, logout (session), role admin/petugas/viewer, proteksi CSRF
- Dashboard data dari REST API publik (latihan Modul 7), mode gelap, UI responsif dan aksesibel

## 4. Arsitektur dan stack
HTML5, CSS3, JavaScript (ES Modules) | PHP 8.4 (PDO) | MySQL/MariaDB | Apache (Laragon 5) | Composer (vlucas/phpdotenv)
```mermaid
flowchart LR
  B[Browser: HTML/CSS/JS] -- fetch JSON --> A[PHP REST API]
  A -- PDO prepared statement --> D[(MySQL)]
  A -- session cookie --> B
```
**Catatan:** bagian "Daftar Inventaris" (Modul 5), "Form Data Alat" (Modul 6), dan "Dashboard Peminjam" (Modul 7) adalah latihan front-end. Aplikasi utama adalah "Kelola Data Alat" (Modul 11+).

## 5. Instalasi (Laragon 5 + PHP 8.4)
1. Install Laragon 5, atur PHP 8.4, **Start All**.
2. `git clone https://github.com/kayoo-7z/pemweb-obe.git C:\laragon\www\pemweb-obe`
3. `cd C:\laragon\www\pemweb-obe` lalu `composer install`
4. Salin `.env.example` menjadi `.env` dan isi (lihat bagian 6).
5. Buat database dan impor data demo: `docs/db/pemweb_obe_demo.sql`.
6. Buka `http://localhost/pemweb-obe/`.

## 6. Konfigurasi environment (`.env`, tidak di-commit)
| Variabel | Contoh | Keterangan |
|---|---|---|
| APP_ENV | local / production | production mematikan `display_errors` |
| DB_HOST | 127.0.0.1 | |
| DB_NAME | pemweb_obe | |
| DB_USER / DB_PASS | (isi sendiri) | Gunakan user dengan hak SELECT/INSERT/UPDATE/DELETE saja |

## 7. Skema database dan ERD
```mermaid
erDiagram
    USERS ||--o{ PEMINJAMAN : mengajukan
    ALAT ||--o{ PEMINJAMAN : dipinjam
    USERS { bigint id PK
            varchar nama
            varchar email UK
            varchar password_hash
            enum role "admin, petugas, viewer" }
    ALAT { bigint id PK
           varchar nama
           varchar kategori
           int jumlah
           enum kondisi "Baik, Perlu Cek, Rusak" }
    PEMINJAMAN { bigint id PK
                 bigint user_id FK
                 bigint alat_id FK
                 int jumlah
                 date tanggal_pinjam
                 date tanggal_kembali
                 enum status "Diajukan, Dipinjam, Selesai, Ditolak" }
```
Skema: `schema.sql`. Tabel `peminjaman` sudah dirancang (relasi `ON DELETE CASCADE` ke users dan `RESTRICT` ke alat) tetapi **belum ada endpoint/UI-nya**; itu rencana pengembangan.

## 8. Dokumentasi API
Lengkap di [`docs/api.md`](docs/api.md).

## 9. Akun demo
| Role | Email | Password | Hak |
|---|---|---|---|
| admin | admin@ubt.ac.id | (isi) | Semua aksi |
| petugas | petugas@ubt.ac.id | (isi) | Lihat, tambah, ubah |
| viewer | viewer@ubt.ac.id | (isi) | Lihat saja |
Akun khusus demo (bukan data asli). Password staging/online berbeda dari lokal.

## 10. Pengujian, keamanan, publikasi
[TEST_PLAN.md](TEST_PLAN.md) | [Security review](docs/security-review.md) | [Evidence before-after](docs/evidence-summary.md) | [Deployment](docs/deployment.md) | [User guide](docs/user-guide.md) | [Code review](docs/code-review.md) | [Release notes](CHANGELOG.md)

## 11. Kontributor
<Nama> (<NIM>) - proyek individu. Peer reviewer: <nama teman> (lihat docs/code-review.md).

## 12. Penggunaan AI
Dicatat di [AI_USAGE_LOG.md](AI_USAGE_LOG.md): alat, tujuan, hasil, dan cara verifikasi.

## 13. Lisensi dan sumber aset
Kode: karya individu untuk keperluan perkuliahan. Gambar `asset/*.jpg`: <isi sumber/hak guna>.

## Screenshot
![Beranda](docs/evidence/m15/beranda.png)
![Kelola data (admin)](docs/evidence/m15/crud-admin.png)
![Tampilan mobile 320px](docs/evidence/m15/mobile.png)

## Riwayat praktikum sebelumnya
[docs/riwayat-praktikum.md](docs/riwayat-praktikum.md)