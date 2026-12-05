# Dokumentasi REST API — WebLab (`pemweb-obe`)

- **Base URL lokal:** `http://localhost/pemweb-obe`
- **Base URL online:** `https://weblab-zaskia.infinityfree.io`

---

## Daftar Endpoint

| Method | Endpoint | Tujuan | Auth / Role | Request | Response | Status |
|---|---|---|---|---|---|---|
| `GET` | `/api/alats.php` | Daftar alat | `viewer`, `petugas`, `admin` | Query: `q`, `kategori`, `page`, `limit` (`1`–`100`, default `10`) | `{success, count, total, page, total_page, data[]}` | `200`, `401`, `500` |
| `GET` | `/api/alats.php?id={id}` | Detail alat | `viewer`, `petugas`, `admin` | Query: `id` | `{success, data}` | `200`, `400`, `401`, `404` |
| `POST` | `/api/alats.php` | Tambah alat | `petugas`, `admin` + CSRF | JSON `{nama, kategori, jumlah, kondisi}` | `{success, message, data}` | `201`, `401`, `403`, `422` |
| `PUT` / `PATCH` | `/api/alats.php?id={id}` | Ubah alat (parsial didukung) | `petugas`, `admin` + CSRF | Query `id` + JSON `{nama?, kategori?, jumlah?, kondisi?}` | `{success, message, data}` | `200`, `400`, `401`, `403`, `404`, `422` |
| `DELETE` | `/api/alats.php?id={id}` | Hapus alat | `admin` + CSRF | Query: `id` | Tanpa body | `204`, `400`, `401`, `403`, `404` |
| `POST` | `/api/register.php` | Daftar akun baru (role otomatis `viewer`) | Publik | JSON `{nama, email, password}` | `{success, message, data{id, nama, email, role}}` | `201`, `405`, `409`, `422` |
| `POST` | `/api/login.php` | Login & terbitkan sesi | Publik | JSON `{email, password}` | `{success, message, data{id, nama, email, role, csrf_token}}` | `200`, `400`, `401`, `405` |
| `POST` | `/api/logout.php` | Logout & hapus sesi | Login + CSRF | — | `{success, message}` | `200`, `403`, `405` |
| `GET` | `/api/me.php` | Profil pengguna aktif | Login (opsional `?optional=1`\*) | — | `{success, data{id, nama, email, role, csrf_token}}` | `200`, `401`, `405` |
| `GET` | `/api/health.php` | Cek status layanan | Publik | — | `{status, message}` | `200` |

> \* **Catatan `?optional=1` pada `/api/me.php`:** mengembalikan HTTP `200` dengan `{"success": true, "data": null}` bila belum login, agar halaman publik tidak memunculkan error `401` di Console.

---

## Proteksi CSRF (`X-CSRF-Token`)

Seluruh metode modifikasi data dan pengakhiran sesi (`POST /api/alats.php`, `PUT/PATCH /api/alats.php`, `DELETE /api/alats.php`, dan `POST /api/logout.php`) wajib menyertakan:

1. Cookie sesi (`PHPSESSID`) hasil login.
2. Header HTTP:

   ```http
   X-CSRF-Token: <nilai csrf_token dari /api/login.php atau /api/me.php>
   ```

Jika token kosong atau tidak cocok, server mengembalikan status `403 Forbidden` dengan kode `CSRF_INVALID`.

---

## Format Respons Galat (Error)

Semua endpoint mengembalikan struktur JSON galat yang konsisten:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Input tidak valid",
    "fields": {
      "jumlah": "Jumlah harus berupa angka bulat minimal 0"
    }
  }
}
```

> Properti `fields` hanya muncul pada galat validasi `422`.

---

## Contoh Request & Response Nyata (Verifikasi Postman)

### 1. Login Admin (`POST /api/login.php`)

**Request:**

```http
POST http://localhost/pemweb-obe/api/login.php
Content-Type: application/json

{
  "email": "admin@ubt.ac.id",
  "password": "<password-admin>"
}
```

**Response (`200 OK`):**

```json
{
  "success": true,
  "message": "Login berhasil",
  "data": {
    "id": 1,
    "nama": "Admin Lab",
    "email": "admin@ubt.ac.id",
    "role": "admin",
    "csrf_token": "<token-64-karakter-hex>"
  }
}
```

### 2. Tambah Alat dengan CSRF (`POST /api/alats.php`)

**Request:**

```http
POST http://localhost/pemweb-obe/api/alats.php
Content-Type: application/json
X-CSRF-Token: <token-dari-login>

{
  "nama": "Oscilloscope Digital Rigol",
  "kategori": "Elektronika",
  "jumlah": 4,
  "kondisi": "Baik"
}
```

**Response (`201 Created`):**

```json
{
  "success": true,
  "message": "Data alat berhasil ditambahkan",
  "data": {
    "id": 12,
    "nama": "Oscilloscope Digital Rigol",
    "kategori": "Elektronika",
    "jumlah": 4,
    "kondisi": "Baik",
    "created_at": "2026-12-05 23:05:10",
    "updated_at": "2026-12-05 23:05:10"
  }
}
```