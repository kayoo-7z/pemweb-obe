# Catatan Deployment - WebLab (Modul 14)

## Informasi
- **URL staging/production:** https://weblab-zaskia.infinityfree.io
- **Platform:** InfinityFree (Shared Hosting, PHP 8.x, MySQL / MariaDB)
- **Tanggal deploy:** 30 November 2026
- **Commit yang dideploy:** `db3642e` (branch `main`)
- **Akun demo (khusus penilaian, password demo bukan password asli):**
  - Admin: `admin@ubt.ac.id` / `password`
  - Petugas: `petugas@ubt.ac.id` / `password`
  - Viewer: `viewer@ubt.ac.id` / `password` (atau `viewer2@ubt.ac.id` / `password`)

## Langkah deployment (ringkas)
1. Melakukan backup database lokal menggunakan `mysqldump` dan memastikan seluruh perubahan kode sudah di-commit pada versi stabil.
2. Membuat akun hosting dan database MySQL (`if0_43565190_weblab`) di panel InfinityFree serta mencatat kredensial host, nama DB, dan user DB (tidak disimpan di repositori Git).
3. Mengimpor skema database tanpa perintah `CREATE DATABASE` / `USE` melalui phpMyAdmin, lalu memasukkan data contoh alat serta akun demo menggunakan hash password bcrypt yang valid.
4. Mengunggah file proyek ke direktori `htdocs` menggunakan FTP/File Manager tanpa menyertakan `.env`, `.git`, `docs/`, dan file pengujian. Folder `vendor/` ikut diunggah karena server shared hosting tidak menyediakan akses SSH/Composer.
5. Membuat file `.env` langsung di server dengan konfigurasi `APP_ENV=production` dan `APP_DEBUG=false`, memasang aturan proteksi `.htaccess`, serta mengaktifkan HTTPS/SSL.
6. Menjalankan pengecekan cepat dan *regression check* online melalui antarmuka web dan Chrome DevTools Console (hasil lengkap tercatat di `TEST_PLAN.md`).

## Perbedaan lokal vs online dan kendala
| Hal | Lokal (Laragon) | Online (InfinityFree) | Penanganan |
|---|---|---|---|
| Host DB | `127.0.0.1` | `sql211.infinityfree.com` | Disesuaikan pada file `.env` di server |
| Akses API via Postman | Bisa langsung | Diblokir proteksi anti-bot JavaScript (`aes.js` / cookie `__test`) | Pengujian API online dilakukan melalui Chrome DevTools Console |
| Pemeriksaan sesi awal / fetch pertama | Langsung mengembalikan JSON | Permintaan pertama ke `/api/` sempat mengembalikan halaman JS `aes.js` (status 200) sebelum cookie `__test` terbentuk | Membuka endpoint API di tab browser terlebih dahulu agar cookie verifikasi tersimpan, lalu menjalankan ulang `fetch` |
| Composer | Tersedia di terminal | Tidak tersedia di shared hosting | Folder `vendor/` diunggah manual ke `htdocs` |
| User DB | User aplikasi dengan hak terbatas | Satu user database bawaan dari panel hosting | Dicatat sebagai risiko residual pada dokumentasi keamanan |

## Deployment checklist
- [x] 12+ skenario uji dijalankan (`TEST_PLAN.md`)
- [x] Fitur utama dan peran pengguna lolos (Admin, Petugas, Viewer)
- [x] Audit aksesibilitas/kinerja dicatat, minimal 3 isu diperbaiki dan diaudit ulang
- [x] Detail error produksi dimatikan (`display_errors` Off, `APP_ENV=production`)
- [x] Secret tidak ada di repo (`.env` di-ignore, `git ls-files .env` kosong)
- [x] `.env`, `config/`, `vendor/` tidak bisa diakses dari web (`403 Forbidden`)
- [x] HTTPS aktif (`https://weblab-zaskia.infinityfree.io`)
- [x] Database production terpisah dari lokal, tanpa data sensitif
- [x] Backup database tersedia (lokal + hasil export phpMyAdmin hosting)
- [x] Izin akses: akun DB dan file sesuai kebutuhan (dengan catatan keterbatasan shared hosting)
- [x] `README.md` berisi URL, akun demo, dan cara menjalankan
- [x] Regression test setelah deployment dijalankan

## Catatan perbaikan (changelog)
| Perbaikan | Commit | Dampak |
|---|---|---|
| Label input pencarian & kontras tombol WA | `c866400` | Input pencarian terbaca screen reader (Accessibility 100) dan tombol WA mudah terbaca |
| Dimensi eksplisit dan lazy-load gambar | `c866400` | Tata letak stabil tanpa CLS dan hemat bandwidth (Performance 99) |
| Konfigurasi produksi aman, `.htaccess`, & CI PHP lint | `9bad235` | Detail error produksi disembunyikan dan folder/file sensitif diblokir (`403`) |
| Negative test (TC-13, TC-14) & verifikasi `display_errors` | `db3642e` | Perlindungan CSRF dan validasi payload JSON rusak terverifikasi |