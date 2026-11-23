# Praktikum 6 – REST API Destinasi Wisata Sulawesi Tengah

Project ini merupakan REST API berbasis Node.js untuk data destinasi wisata dan wilayah di Sulawesi Tengah. Server menyediakan API versi v1 dan v2, autentikasi API Key, login JWT dengan role pengguna, serta endpoint GraphQL.

## Persyaratan

- Node.js
- npm
- Git
- Postman (opsional, untuk pengujian API)

## Cara Menjalankan Project dari Repository Baru

### 1. Clone Repository

Salin repository ke komputer menggunakan perintah:

```bash
git clone URL_REPOSITORY
```

Masuk ke folder project:

```bash
cd Praktikum-6
```

### 2. Install Dependency

Jalankan perintah berikut untuk menginstal semua dependency:

```bash
npm install
```

### 3. Membuat File `.env`

Buat file `.env` pada folder utama project, kemudian isi:

```env
TOKEN_SECRET=ganti_dengan_secret_yang_aman
```

File ini digunakan untuk menyimpan secret yang diperlukan dalam proses autentikasi JWT.

### 4. Membuat File `data/api-keys.json`

Buat file `api-keys.json` di dalam folder `data`, kemudian isi dengan format berikut:

```json
[
  {
    "client": "Aplikasi Pengguna",
    "key": "ganti_dengan_api_key_anda"
  }
]
```

API Key digunakan untuk mengakses endpoint API dan dikirim melalui header:

```http
x-api-key: ganti_dengan_api_key_anda
```

### 5. Membuat File `data/users.json`

Buat file `users.json` di dalam folder `data` dengan isi awal:

```json
[]
```

Untuk menambahkan pengguna, gunakan script `buat-user.js` dengan format:

```bash
node buat-user.js <username> <password> <admin|editor|viewer>
```

Contoh:

```bash
node buat-user.js admin password_yang_aman admin
```

Role pengguna yang tersedia:

- admin
- editor
- viewer

### 6. Menjalankan Server

Setelah semua file yang dibutuhkan tersedia, jalankan server menggunakan perintah:

```bash
node --env-file=.env server.js
```

Server berjalan pada alamat:

```text
http://localhost:3000
```

## Versi API yang Tersedia

Project menyediakan dua versi API, yaitu:

### API v1

API v1 menggunakan awalan endpoint `/v1`.

Contoh:

```http
GET http://localhost:3000/v1/destinations
```

Pada API v1, data destinasi menggunakan nama region.

### API v2

API v2 menggunakan awalan endpoint `/v2`.

Contoh:

```http
GET http://localhost:3000/v2/destinations
```

Pada API v2, data destinasi menggunakan `regionId` dan menyediakan endpoint untuk mengakses data region.

### Header Versioning

Versi API juga dapat ditentukan menggunakan header `x-api-version`.

API v1:

```http
x-api-version: 1
```

API v2:

```http
x-api-version: 2
```

Jika versi API tidak ditentukan atau versi yang diminta tidak tersedia, server akan memberikan respons error.

## Daftar Endpoint API

### Destinasi Wisata

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/v1/destinations` | Menampilkan daftar destinasi v1 |
| GET | `/v2/destinations` | Menampilkan daftar destinasi v2 |
| GET | `/v1/destinations/:id` | Melihat detail destinasi v1 |
| GET | `/v2/destinations/:id` | Melihat detail destinasi v2 |
| POST | `/v1/destinations` | Menambahkan destinasi v1 |
| POST | `/v2/destinations` | Menambahkan destinasi v2 |
| PUT | `/v1/destinations/:id` | Mengubah destinasi v1 |
| PUT | `/v2/destinations/:id` | Mengubah destinasi v2 |
| DELETE | `/v1/destinations/:id` | Menghapus destinasi v1 |
| DELETE | `/v2/destinations/:id` | Menghapus destinasi v2 |

### Region (API v2)

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/v2/regions` | Menampilkan daftar region |
| GET | `/v2/regions/:id` | Menampilkan detail region |

### Autentikasi dan GraphQL

| Method | Endpoint | Keterangan |
|---|---|---|
| POST | `/login` | Login pengguna dan mendapatkan JWT |
| POST | `/graphql` | Mengakses API melalui GraphQL |

## Autentikasi

Semua endpoint API memerlukan API Key yang dikirim melalui header:

```http
x-api-key: API_KEY_ANDA
```

Endpoint yang membutuhkan login menggunakan JWT melalui header:

```http
Authorization: Bearer TOKEN_JWT
```

Untuk mendapatkan token, lakukan login melalui endpoint `/login`.

Contoh body login:

```json
{
  "username": "admin",
  "password": "password_yang_anda_set"
}
```

## Tanggal Berakhir API v1

API v1 akan berakhir pada:

**30 Juni 2027 pukul 00:00 UTC**

Tanggal sunset API v1:

```text
2027-06-30T00:00:00Z
```

Respons dari API v1 menyertakan header `Sunset` sebagai informasi tanggal berakhirnya versi API tersebut. Pengguna disarankan untuk berpindah ke API v2 sebelum tanggal berakhirnya v1.

## Catatan

- File `.env`, `data/api-keys.json`, dan `data/users.json` harus dibuat sendiri jika belum tersedia.
- File `data/destinations.json` dan `data/regions.json` sudah tersedia sebagai data awal.
- Dependency project dipasang menggunakan `npm install`.
- Jangan membagikan API Key, password, atau TOKEN_SECRET yang asli.
- API v2 disarankan untuk penggunaan dan pengembangan selanjutnya.
