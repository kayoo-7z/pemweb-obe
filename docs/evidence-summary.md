@'
# Evidence Keamanan dan Pengujian (Before-After)

| ID | Temuan | Sebelum | Perbaikan (commit) | Uji ulang | Hasil |
|---|---|---|---|---|---|
| F01 | `.env` / `vendor` ter-track di Git | `.env` / `vendor` berpotensi ikut terlacak Git | Aturan `.gitignore` & pembersihan tracking Git (Modul 13) | Verifikasi status Git & `.gitignore` | LULUS |
| F02 | Proteksi CSRF operasi tulis/keluar | Request mutasi tanpa token CSRF berisiko lolos | `requireCsrf()` + header `X-CSRF-Token` (Modul 13) | Tanpa/salah token ditolak `403`; token valid berhasil | LULUS |
| F03 | Hak akses basis data | Akses DB memakai akun hak luas | Akun DB khusus dengan hak minimum (Modul 13) | Verifikasi hak akses & operasi DB | LULUS |
| Q1 | Kontras tombol WhatsApp | Kontras warna tombol kurang optimal pada audit | Penyesuaian warna tombol di CSS (Modul 14) | Audit ulang Lighthouse / aksesibilitas | LULUS |
| Q2 | Label input pencarian | Elemen pencarian belum memiliki label aksesibel | Penambahan atribut label/aksesibilitas (Modul 14) | Audit ulang aksesibilitas | LULUS |
| Q3 | Dimensi & pemuatan gambar | Gambar belum mencantumkan dimensi/strategi muat | Penambahan atribut dimensi gambar (Modul 14) | Audit ulang performa / layout shift | LULUS |
| P1 | Detail error di mode produksi | Galat berpotensi menampilkan detail teknis | Penonaktifan `display_errors` di produksi & `authServerError()` (`2232f5a`) | Respons error generik `500` tanpa detail teknis | LULUS |

Bukti pendukung: `docs/evidence/m13/`, `docs/evidence/m14/`, `docs/evidence/m15/`, `TEST_PLAN.md`, dan `docs/security-review.md`.

## Risiko yang tersisa
- Histori Git masa lalu mungkin masih menyimpan jejak konfigurasi lama sehingga kredensial/rahasia tidak boleh diletakkan di file yang terlacak.
- Belum ada pembatasan laju percobaan *login* (*rate limiting* / *brute-force protection*).
- Pengaturan atribut `Secure` pada cookie sesi bergantung pada koneksi HTTPS.
- Belum tersedia pencatatan log audit aktivitas pengguna secara khusus.

## Pemetaan Modul ke Riwayat Perubahan
| Tahap / Modul | Fokus Utama | Commit / Tag Rujukan |
|---|---|---|
| Modul 9-10 | Skema DB (`users`, `alat`, `peminjaman`), PDO, `.env`, API awal | Riwayat Git awal |
| Modul 11-12 | CRUD `api/alats.php` & UI, autentikasi sesi & peran (`admin`, `petugas`, `viewer`) | Riwayat Git modul CRUD & auth |
| Modul 13 | CSRF (`X-CSRF-Token`), validasi `422`, otorisasi `403`, `.gitignore`, security review | Riwayat Git modul keamanan |
| Modul 14 | `TEST_PLAN.md`, audit kualitas, CI lint, deploy staging/produksi | Tag `v1.0-staging` |
| Modul 15 | Peer code review, refactor `authServerError()`, dokumentasi lengkap, DB demo, tag RC | `9287129`, `2232f5a`, `99d07f2`, `60cc9a1`, `56a7491`, `0798b68`, `b95e0f6` (`v1.0.0-rc1`) |
'@ | Set-Content -Path "docs/evidence-summary.md" -Encoding UTF8

git add docs/evidence-summary.md
git commit -m "docs: ringkasan evidence before-after dan pemetaan modul"
git push origin main# Evidence Keamanan dan Pengujian (Before-After)

| ID | Temuan | Sebelum | Perbaikan (commit) | Uji ulang | Hasil |
|---|---|---|---|---|---|
| F01 | `.env` / `vendor` ter-track di Git | `.env` / `vendor` berpotensi ikut terlacak Git | Aturan `.gitignore` & pembersihan tracking Git (`c319d6b`) | Verifikasi status Git & `.gitignore` | LULUS |
| F02 | Proteksi CSRF operasi tulis/keluar | Request mutasi tanpa token CSRF berisiko lolos | `requireCsrf()` + header `X-CSRF-Token` (`38860ec`) | Tanpa/salah token ditolak `403`; token valid berhasil | LULUS |
| F03 | Hak akses basis data | Akses DB memakai akun hak luas | Akun DB khusus dengan hak minimum (`4a7ca9f`) | Verifikasi hak akses & operasi DB | LULUS |
| Q1 | Kontras tombol WhatsApp | Kontras warna tombol kurang optimal pada audit | Penyesuaian warna tombol di CSS (`c866400`) | Audit ulang Lighthouse / aksesibilitas | LULUS |
| Q2 | Label input pencarian | Elemen pencarian belum memiliki label aksesibel | Penambahan atribut label/aksesibilitas (`c866400`) | Audit ulang aksesibilitas | LULUS |
| Q3 | Dimensi & pemuatan gambar | Gambar belum mencantumkan dimensi/strategi muat | Penambahan atribut dimensi & lazy load (`c866400`) | Audit ulang performa / layout shift | LULUS |
| P1 | Detail error di mode produksi | Galat berpotensi menampilkan detail teknis | Penonaktifan `display_errors` (`9bad235`) & `authServerError()` (`2232f5a`) | Respons error generik `500` tanpa detail teknis | LULUS |

Bukti pendukung: `docs/evidence/m13/`, `docs/evidence/m14/`, `docs/evidence/m15/`, `TEST_PLAN.md`, dan `docs/security-review.md`.

## Risiko yang tersisa
- Histori Git masa lalu mungkin masih menyimpan jejak konfigurasi lama sehingga kredensial/rahasia tidak boleh diletakkan di file yang terlacak.
- Belum ada pembatasan laju percobaan *login* (*rate limiting* / *brute-force protection*).
- Pengaturan atribut `Secure` pada cookie sesi bergantung pada koneksi HTTPS.
- Belum tersedia pencatatan log audit aktivitas pengguna secara khusus.

## Pemetaan Modul ke Riwayat Perubahan
| Tahap / Modul | Fokus Utama | Commit / Tag Rujukan |
|---|---|---|
| Modul 9-10 | Skema DB (`users`, `alat`, `peminjaman`), PDO, `.env`, API awal | Riwayat Git awal |
| Modul 11-12 | CRUD `api/alats.php` & UI, autentikasi sesi & peran (`admin`, `petugas`, `viewer`) | Riwayat Git modul CRUD & auth |
| Modul 13 | CSRF (`X-CSRF-Token`), `.gitignore`, `security-review.md` | `38860ec`, `c319d6b`, `94951c2`, `4a7ca9f` |
| Modul 14 | Audit kualitas, konfigurasi produksi, `TEST_PLAN.md`, deploy | `c866400`, `9bad235`, `db3642a`, `cd35706` (`v1.0-staging`) |
| Modul 15 | Peer code review, refactor `authServerError()`, dokumentasi lengkap, DB demo, tag RC | `9287129`, `2232f5a`, `99d07f2`, `60cc9a1`, `56a7491`, `0798b68`, `b95e0f6` (`v1.0.0-rc1`) |
git log --oneline --graph --decorate -15
git tag -n