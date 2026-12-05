# Changelog

Seluruh perubahan penting pada proyek **WebLab (`pemweb-obe`)** dicatat di berkas ini.

## [v1.0.0-rc1] - 2026-12-05
### Added
- Dokumentasi profesional: `README.md` (13 bagian + ERD), `docs/api.md`, `docs/user-guide.md`, `docs/DEFINITION_OF_DONE.md`, `docs/code-review.md`, `docs/demo-script.md`, dan `docs/framework-mapping.md`.
- Arsip riwayat praktikum Modul 1-7 di `docs/riwayat-praktikum.md`.
- Export database demo aman (`docs/db/pemweb_obe_demo.sql`) untuk cadangan demo lokal.

### Changed
- Refactor penanganan galat 500 pada seluruh endpoint autentikasi (`api/login.php`, `api/register.php`, `api/me.php`, `api/logout.php`) ke fungsi terpusat `authServerError()` di `config/auth.php` (`#3`).
- Pembaruan `AI_USAGE_LOG.md` hingga tahap finalisasi Modul 15.

### Fixed
- Penambahan catatan sumber data statis pada bagian Daftar Inventaris (`index.html` dan `css/style.css`) agar tidak membingungkan dengan data CRUD MySQL (`#2`).
- Pemutakhiran dokumentasi proyek yang sebelumnya usang (`#1`).

## [v1.0-staging] - 2026-11-30
### Added
- Deployment staging/production ke InfinityFree (`https://weblab-zaskia.infinityfree.io`), konfigurasi produksi aman (`.htaccess`, `display_errors=0`), CI PHP lint, serta bukti pengujian `TEST_PLAN.md` (14 test case) dan `docs/security-review.md`.
