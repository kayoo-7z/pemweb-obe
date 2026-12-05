# Definition of Done - WebLab v1.0.0-rc1

| Dimensi | Kriteria selesai | Status | Bukti |
|---|---|---|---|
| Fungsi | CRUD alat UI→API→DB; register/login/logout; role admin/petugas/viewer; pencarian, filter, pagination | PERLU DIPERBAIKI | `TEST_PLAN.md` (TC-01..TC-08); fitur inti lulus, menunggu perbaikan I2 (`#inventaris-section` statis) |
| Keamanan | Prepared statement; output `textContent`; role dicek di server; CSRF token; secret tidak di repo; error 500 generik | LULUS | `docs/security-review.md`, `docs/evidence/m15/pra-regresi-lokal.png` |
| Pengujian | 14 test case + uji ulang pasca perbaikan | LULUS | `TEST_PLAN.md`, `docs/evidence/m14/` |
| Dokumentasi | README, API docs, ERD, user guide | PERLU DIPERBAIKI | `README.md`, `docs/` (menunggu pembaruan I1 & kelengkapan Langkah 4) |
| Publikasi | URL online aktif; fallback Laragon 5 + PHP 8.4 berjalan | PERLU DIPERBAIKI | `docs/deployment.md` (online & lokal aktif, menunggu export SQL fallback) |
| Bukti proses | Commit history wajar, code review, issue, tag, AI Usage Log | PERLU DIPERBAIKI | Menunggu `docs/code-review.md`, `CHANGELOG.md`, `AI_USAGE_LOG.md`, tag `v1.0.0-rc1` |

## Masalah prioritas (maksimal 3)

| ID | Masalah | Lokasi | Prioritas | Rencana Perbaikan | Commit |
|---|---|---|---|---|---|
| I1 | Dokumentasi usang (`README.md` masih `D:\laragon` & buka `index.html`; `test_m11.http` tanpa auth; `AI_USAGE_LOG.md` baru 3 baris) | `README.md`, `test_m11.http`, `AI_USAGE_LOG.md` | Sedang | Perbarui di Langkah 4 | (akan diisi) |
| I2 | Dua daftar alat berbeda sumber data (Daftar Inventaris statis vs Kelola Data Alat dari database) | `index.html` (`#inventaris-section`), `app.js` | Tinggi | Beri penegasan/catatan sumber data + perbarui `README.md` di Langkah 3 | (akan diisi) |
| I3 | Duplikasi blok `catch (Throwable)` respons error 500 di beberapa endpoint auth | `api/login.php`, `api/register.php`, `api/me.php`, `api/logout.php` | Rendah | Refactor fungsi bersama di Latihan 2 | (akan diisi) |