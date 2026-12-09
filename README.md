# PadelHub — Sistem Manajemen & Booking Lapangan Padel

Aplikasi web *full-stack* untuk pemesanan lapangan padel, penyewaan perlengkapan, operasional check-in/check-out cabang, serta manajemen multi-cabang dan laporan keuangan.

## Fitur Utama

### Pelanggan
- Registrasi dan login akun pelanggan.
- Memilih cabang tujuan dan melihat katalog lapangan serta perlengkapan lengkap dengan foto, harga, status, dan stok.
- Keranjang booking multi-item (lapangan per tanggal/jam/durasi + perlengkapan) dengan pilihan metode pembayaran (`transfer`, `qris`, `tunai`) dan catatan.
- Anti bentrok jadwal otomatis (transaksi database dengan *row locking*) serta riwayat nota & status pembayaran.

### Petugas Cabang
- Dashboard antrean aktif khusus cabang tempat petugas ditugaskan.
- Verifikasi pembayaran & check-in pelanggan.
- Proses check-out beserta pemeriksaan jumlah/kondisi pengembalian perlengkapan (`baik`, `rusak_ringan`, `rusak_berat`, `hilang`) dan pencatatan denda.
- Pembatalan nota `pending` (otomatis mengembalikan stok perlengkapan).

### Admin
- Ringkasan KPI: pendapatan lunas, total booking, total cabang, total petugas & admin, dan booking selesai.
- **CRUD Lapangan** (cabang, nomor, jenis, harga per jam, status, upload foto maks. 2MB).
- **CRUD Perlengkapan** (cabang, jenis, stok, harga sewa, upload foto maks. 2MB).
- **CRUD Cabang** (tambah, ubah, hapus cabang beserta ringkasan jumlah resource per cabang).
- **CRUD Petugas & Admin** (penugasan cabang, role `petugas`/`admin`, kontak, email unik lintas tabel, ubah password opsional, proteksi akun sendiri).
- Ringkasan seluruh transaksi lintas cabang & **Export Laporan Excel (`.xlsx`)**.

---

## Teknologi

- **Frontend**: React 18, Vite, React Router 6, Tailwind CSS 3
- **Backend**: Node.js (>= 18.11), Express 4, JWT (`jsonwebtoken`), `bcryptjs`, `multer`, `xlsx`, `mysql2`
- **Database**: MySQL 8.0.16+ (untuk dukungan `CHECK` constraint)

---

## Struktur Direktori

```text
padel/
├── backend/
│   ├── config/db.js
│   ├── controllers/
│   │   ├── adminController.js      # CRUD cabang & petugas
│   │   ├── authController.js       # Register & login
│   │   ├── bookingController.js    # Booking, nota, check-in/out, batal
│   │   ├── reportController.js     # Export laporan .xlsx
│   │   └── resourceController.js   # Katalog & CRUD lapangan/perlengkapan
│   ├── middleware/
│   │   ├── auth.js                 # Verifikasi JWT + cek status akun DB
│   │   └── upload.js               # Upload gambar (JPG/PNG/WEBP, maks 2MB)
│   ├── routes/api.js
│   ├── utils/bookingHelpers.js     # Validasi jadwal & pengelompokan relasi nota
│   ├── .env.example
│   └── server.js
├── database/
│   └── padel_full.sql              # Skema tabel & data awal (seed)
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Icons.jsx
│   │   │   └── Shared.jsx
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── DashboardAdmin.jsx
│   │   │   ├── DashboardPetugas.jsx
│   │   │   └── DashboardPelanggan.jsx
│   │   ├── utils/api.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   └── vite.config.js
├── OPTIMASI.md
└── README.md
```

---

## Panduan Instalasi & Menjalankan

### 1. Siapkan Database MySQL
Import file [database/padel_full.sql](database/padel_full.sql) ke MySQL (disarankan MySQL 8.0.16+):

```sql
SOURCE database/padel_full.sql;
```

### 2. Jalankan Backend
Salin `.env.example` menjadi `.env` di folder `backend/`, lalu sesuaikan konfigurasi database dan `JWT_SECRET`:

```bash
cd backend
cp .env.example .env
npm install
npm run dev
```

Variabel lingkungan di `backend/.env`:
- `PORT=5000`
- `DB_HOST=127.0.0.1`
- `DB_PORT=3306`
- `DB_USER=root`
- `DB_PASSWORD=`
- `DB_NAME=padel_db`
- `JWT_SECRET=isi_dengan_string_acak_panjang`
- `JWT_EXPIRES_IN=8h`
- `CORS_ORIGIN=http://localhost:5173`

### 3. Jalankan Frontend
```bash
cd frontend
npm install
npm run dev
```

Aplikasi frontend berjalan di `http://localhost:5173` dengan proxy `/api` dan `/uploads` mengarah ke `http://localhost:5000`.

---

## Akun Bawaan (Seed)

Seluruh akun bawaan dari [database/padel_full.sql](database/padel_full.sql) menggunakan password **`123456`**:

| Role | Email | Cabang |
| :--- | :--- | :--- |
| Admin | `admin@padel.test` | Jakarta Selatan - Kemang |
| Petugas | `rina@padel.test` | Jakarta Selatan - Kemang |
| Petugas | `dedi@padel.test` | Bandung - Dago |
| Pelanggan | `budi@mail.test` | - |
| Pelanggan | `sari@mail.test` | - |

---

## Ringkasan Endpoint API (`/api`)

| Method | Endpoint | Akses | Keterangan |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Publik | Registrasi pelanggan baru |
| `POST` | `/auth/login` | Publik | Login pelanggan, petugas, atau admin |
| `GET` | `/katalog` | Publik | Daftar cabang, lapangan, dan perlengkapan |
| `GET/POST/PUT/DELETE` | `/lapangan` & `/lapangan/:id` | Publik (`GET`), Admin (`POST/PUT/DELETE`) | Manajemen lapangan & foto |
| `GET/POST/PUT/DELETE` | `/perlengkapan` & `/perlengkapan/:id` | Publik (`GET`), Admin (`POST/PUT/DELETE`) | Manajemen perlengkapan & foto |
| `GET/POST/PUT/DELETE` | `/cabang` & `/cabang/:id` | Admin | Manajemen cabang |
| `GET/POST/PUT/DELETE` | `/petugas` & `/petugas/:id` | Admin | Manajemen akun petugas & admin |
| `POST` | `/booking` | Pelanggan | Buat booking baru |
| `GET` | `/nota` | Pelanggan, Petugas, Admin | Daftar nota sesuai hak akses |
| `PATCH` | `/nota/:id/status` | Petugas, Admin | Verifikasi bayar, check-in, check-out, batal |
| `GET` | `/report/excel` | Admin | Unduh laporan transaksi `.xlsx` |
