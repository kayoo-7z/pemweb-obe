# TEST PLAN - WebLab (Modul 14)

Lingkungan baseline: Laragon 5, PHP 8.4, `http://localhost/pemweb-obe/`
Akun uji: `admin@ubt.ac.id`, `petugas@ubt.ac.id`, `mahasiswa@test.com` (password dari seed lokal)
Alat: Postman (API), Chrome DevTools (UI, responsif, Lighthouse)
Tanggal uji: 29 November 2026 | Penguji: Zaskia Anugrah H (2440304009)

| ID | Area | Skenario | Langkah | Expected | Actual (lokal) | Status | Bukti |
|---|---|---|---|---|---|---|---|
| TC-01 | Autentikasi | Login valid (admin) | POST `/api/login.php` email+password admin | 200; `data.role=admin`; ada `csrf_token`; cookie PHPSESSID HttpOnly | 200 OK; `data.role=admin`; `csrf_token` & cookie `PHPSESSID` ada | LULUS | `docs/evidence/m14/TC-01-login-valid.png` |
| TC-02 | Autentikasi | Password salah | POST `/api/login.php` password salah | 401; pesan generik "Email atau password salah" | 401 Unauthorized; `INVALID_CREDENTIALS`; "Email atau password salah" | LULUS | `docs/evidence/m14/TC-02-password-salah.png` |
| TC-03 | Otorisasi | Anonymous akses data | Hapus cookie, GET `/api/alats.php` | 401 UNAUTHENTICATED | 401 Unauthorized; `UNAUTHENTICATED`; "Silakan login terlebih dahulu" | LULUS | `docs/evidence/m14/TC-03-anonymous.png` |
| TC-04 | Otorisasi | Viewer melakukan DELETE | Login viewer (`mahasiswa@test.com`), DELETE `/api/alats.php?id=14` + token | 403 FORBIDDEN; data tetap ada | 403 Forbidden; `FORBIDDEN`; "Akses ditolak: peran Anda tidak memiliki izin untuk aksi ini" | LULUS | `docs/evidence/m14/TC-04-viewer-delete.png` |
| TC-05 | CRUD Create | Tambah alat valid | Login petugas, POST body valid + token | 201; `data.id` terisi | 201 Created; `data.id=14` ("Alat Uji M14") berhasil ditambahkan | LULUS | `docs/evidence/m14/TC-05-create.png` |
| TC-06 | CRUD Read | Daftar dan detail | GET `?page=1&limit=14`, lalu GET `?id=14` | 200; ada `count,total,data`; detail sesuai | 200 OK; `count=13`, `total=13`, data memuat `id=14` sesuai | LULUS | `docs/evidence/m14/TC-06-read.png` |
| TC-07 | CRUD Update | Ubah alat | Login petugas, PUT `?id=14` + token | 200; nilai berubah | 200 OK; data `id=14` diperbarui ("Alat Uji M14 Updated", `jumlah=5`) | LULUS | `docs/evidence/m14/TC-07-update.png` |
| TC-08 | CRUD Delete | Hapus alat | Login admin, DELETE `?id=14` + token, lalu GET `?id=14` | 204, lalu 404 | 204 No Content (data `id=14` terhapus) | LULUS | `docs/evidence/m14/TC-08-delete.png` |
| TC-09 | Validasi | Nama kosong dan jumlah negatif | POST `{"nama":"","kategori":"Hardware","jumlah":-3,"kondisi":"Baik"}` + token. UI: kirim form kosong | 422 + `fields.nama` dan `fields.jumlah`. UI: pesan error dekat kolom, fokus ke kolom error pertama | 422 Unprocessable Entity; `VALIDATION_ERROR` (`fields.nama` & `fields.jumlah`) | LULUS | `docs/evidence/m14/TC-09-validasi.png` |
| TC-10 | Data kosong | Pencarian tanpa hasil | GET `?q=zzzz`. UI: ketik `zzzz` | 200, `data:[]`, `total:0`. UI: "Tidak ada data yang cocok." | 200 OK; `data:[]`, `total:0` | LULUS | `docs/evidence/m14/TC-10-data-kosong.png` |
| TC-11 | Layanan gagal | Database mati | Login dulu, lalu Laragon Stop MySQL, GET `/api/alats.php` | 500 INTERNAL_SERVER_ERROR generik; tanpa password/host/stack trace. UI: "Data belum dapat dimuat" | 500 Internal Server Error; `INTERNAL_SERVER_ERROR`; "Terjadi kesalahan pada server" (tanpa stack trace/kredensial) | LULUS | `docs/evidence/m14/TC-11-db-mati.png` |
| TC-12 | Responsif | Layout 320 px | DevTools device toolbar lebar 320; Console: `document.documentElement.scrollWidth > document.documentElement.clientWidth` | `false`; tidak ada horizontal scroll; tombol terjangkau | `false`; tidak ada horizontal scroll pada lebar 320 px; tombol terjangkau | LULUS | `docs/evidence/m14/TC-12-responsif-320.png` |
| TC-13 | Keamanan (CSRF) | Ubah data tanpa token CSRF | Login petugas, POST `/api/alats.php` body valid, tanpa header `X-CSRF-Token` | 403 `CSRF_INVALID` | 403 Forbidden; `CSRF_INVALID`; "Permintaan tidak valid (token CSRF salah atau tidak ada)" | LULUS | `docs/evidence/m14/tc13-no-csrf.png` |
| TC-14 | Validasi (JSON) | Body JSON rusak | Login petugas, POST `/api/alats.php` + header `X-CSRF-Token`, body mentah `{"nama": "x"` (sengaja tidak ditutup) | 422 (atau 4xx lain dengan pesan jelas), bukan 500 | 422 Unprocessable Entity; `VALIDATION_ERROR`; "Data yang dikirim tidak valid" (`fields.nama`, `fields.kategori`, `fields.jumlah`), bukan 500 | LULUS | `docs/evidence/m14/tc14-invalid-json.png` |

## Risiko jika Negative Test Tidak Ditangani
* **TC-13 (Tanpa token CSRF):** Halaman jahat dapat memicu aksi tambah, ubah, atau hapus data inventaris secara diam-diam dengan memanfaatkan sesi login korban yang masih aktif.
* **TC-14 (Body JSON rusak):** Parser JSON dapat memunculkan pesan error internal (*stack trace*) ke klien, atau menyebabkan data masuk ke database secara tidak lengkap/korup.