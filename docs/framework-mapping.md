# Pemetaan Fitur Proyek ke Konsep Framework

| Fitur proyek | Konsep framework | Manfaat | Trade-off |
|---|---|---|---|
| `api/alats.php` (percabangan GET/POST/PUT/DELETE) | Route + Controller (Laravel `apiResource`, `AlatController`) | Struktur seragam, satu method per aksi | Perlu paham konvensi routing; abstraksi menyembunyikan alur HTTP |
| Tabel `alat` + query PDO | Model/ORM (Eloquent `Alat`) | Query ringkas, relasi ke `peminjaman` mudah | Tetap harus paham SQL dan risiko N+1 |
| `requireRole()` + `requireCsrf()` | Middleware | Aturan akses terpusat, CSRF bawaan | Salah konfigurasi tetap berisiko |
| `crud.js` (render tabel + form) | Komponen (React/Vue) | Dapat dipakai ulang, state terkelola | Butuh build tooling dan kurva belajar |

**Keputusan:** tidak bermigrasi. Outcome RPS terpenuhi dengan HTML/CSS/JS/PHP/PDO, dan migrasi mendekati PAS menambah risiko tanpa waktu uji.
