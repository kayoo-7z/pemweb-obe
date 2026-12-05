# Code Review & Quality Audit — WebLab (`pemweb-obe`)

- **Jenis Review:** Self-Review / Quality Audit (menjelang Release Candidate `v1.0.0-rc1`)
- **Repositori:** `https://github.com/kayoo-7z/pemweb-obe`
- **Ruang Lingkup:** Kode baseline `main` (tag `v1.0-staging`, Modul 11–14) menuju branch `feature/finalisasi-rc`
- **Reviewer:** Zaskia Anugrah H. (NPM 2440304009)
- **Tanggal:** 5 Desember 2026

## Ringkasan Checklist Review

| Aspek | Hasil Pemeriksaan | Status |
|---|---|---|
| Fungsi & Alur Data | CRUD alat (API → MySQL), login/logout, dan pembatasan peran berjalan normal; ditemukan perbedaan sumber data pada section statis (`#inventaris-section`) | Perlu Tindak Lanjut (#2) |
| Keamanan | Prepared statements PDO, CSRF token (`X-CSRF-Token`), proteksi role server-side (`401`/`403`), dan `display_errors=0` sudah aktif | Lulus |
| Maintainability | Ditemukan duplikasi blok `catch (Throwable)` untuk respons HTTP 500 di beberapa endpoint autentikasi | Perlu Tindak Lanjut (#3) |
| Dokumentasi | `README.md`, `test_m11.http`, dan `AI_USAGE_LOG.md` masih memuat informasi lama dan belum lengkap | Perlu Tindak Lanjut (#1) |

## Daftar Komentar yang Dapat Ditindaklanjuti (Actionable Comments)

### 1. Penegasan Sumber Data Statis vs Database (Prioritas: Tinggi)
- **Lokasi:** `index.html` (`#inventaris-section`), `js/app.js`, dan `css/style.css`
- **Masalah:** Halaman publik masih menampilkan bagian *Daftar Inventaris Alat* bersumber dari array statis (latihan Modul 5), sehingga isinya berbeda dengan tabel *Kelola Data Alat (CRUD)* yang mengambil data langsung dari database MySQL.
- **Dampak:** Pengguna atau penguji berisiko mengira operasi CRUD tidak memperbarui daftar inventaris utama di bagian atas halaman.
- **Saran Perbaikan:** Tambahkan teks keterangan eksplisit di bawah judul *Daftar Inventaris Alat* dengan kontras warna yang tetap memenuhi standar WCAG AA pada mode terang maupun gelap (`#cbd5e1`), serta jelaskan pemisahan arsitektur Modul 5–7 dan Modul 11+ di `README.md` tanpa merombak arsitektur utama menjelang PAS.
- **Tindak Lanjut:** Ditautkan ke **Issue `#2`** — **Selesai** pada commit `9287129`.

### 2. Duplikasi Penanganan Error 500 pada Endpoint Auth (Prioritas: Rendah)
- **Lokasi:** `api/login.php`, `api/register.php`, `api/me.php`, dan `api/logout.php`
- **Masalah:** Blok `catch (Throwable)` yang mengatur status HTTP `500`, header JSON, dan pesan galat generik ditulis berulang di masing-masing berkas endpoint autentikasi.
- **Dampak:** Menyulitkan pemeliharaan (*maintainability*) apabila format respons galat server perlu diubah di kemudian hari, serta berisiko menimbulkan ketidakkonsistenan struktur payload JSON antar-endpoint.
- **Saran Perbaikan:** Ekstrak pola respons galat/JSON tersebut ke dalam satu fungsi *helper* terpusat di berkas konfigurasi bersama (misalnya `config/auth.php` atau `config/helpers.php`) dan panggil ulang di keempat endpoint tanpa mengubah status HTTP maupun format respons (*behavior* tetap identik).
- **Tindak Lanjut:** Ditautkan ke **Issue `#3`** — dijadwalkan pada tahap Refactor (Latihan 2).

### 3. Dokumentasi dan Berkas Uji REST Client Masih Usang (Prioritas: Sedang)
- **Lokasi:** `README.md` (baris 13 & 38), `test_m11.http`, dan `AI_USAGE_LOG.md`
- **Masalah:** `README.md` masih mencantumkan path lama (`D:\laragon`) dan instruksi membuka `index.html` langsung tanpa server lokal; `test_m11.http` belum mencakup alur autentikasi/CSRF; serta `AI_USAGE_LOG.md` baru berisi 3 baris catatan awal.
- **Dampak:** Penguji atau pengguna baru yang menjalankan mode *fallback* lokal di Laragon 5 dapat mengalami kegagalan instalasi maupun pengujian API karena panduan tidak lagi sesuai dengan kondisi aplikasi terkini.
- **Saran Perbaikan:** Perbarui `README.md` agar memuat seluruh 13 komponen wajib (termasuk instalasi Laragon 5 + PHP 8.4, API docs terbaru, akun demo, panduan pengguna, dan pemetaan konsep framework), lengkapi skenario auth di `test_m11.http`, dan mutakhirkan `AI_USAGE_LOG.md`.
- **Tindak Lanjut:** Ditautkan ke **Issue `#1`** — dijadwalkan pada tahap Dokumentasi Final (Poin 4).