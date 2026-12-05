# Rancangan Demo (8-12 menit)

Skenario data realistis: asisten lab mencatat alat baru, laboran menghapus alat rusak, mahasiswa melihat ketersediaan. Siapkan minimal 8 data alat agar pagination terlihat.

| Waktu | Bagian | Yang ditampilkan |
|---|---|---|
| 0:00-1:00 | Pembukaan | Wajah, nama (Zaskia Anugrah H.), NIM (2440304009), kelas, nama aplikasi (WebLab), masalah dan pengguna |
| 1:00-5:00 | Demo aplikasi | Login (3 role), CRUD, validasi (input salah), cari/filter/pagination, logout |
| 5:00-6:00 | Basis data | Tabel (`users`, `alat`, `peminjaman`), primary key, foreign key, ERD |
| 6:00-8:00 | Kode penting (min. 2) | (1) Alur login -> session -> `requireRole`/`requireCsrf`: input -> proses -> output. (2) `alats.php` GET dengan prepared statement + pagination ATAU `crud.js` `renderTable` dengan `textContent` |
| 8:00-10:00 | Keamanan dan uji | 2 hal keamanan (viewer DELETE = 403, tanpa CSRF = 403) + tampilan mobile 320 px |
| 10:00-12:00 | Git dan penutup | Riwayat commit, tag `v1.0.0-rc1`, README, URL online, kekurangan, rencana pengembangan |

Demo cadangan lokal: Laragon 5 aktif, DB demo (`docs/db/pemweb_obe_demo.sql`) terimpor, tab browser sudah siap login.
