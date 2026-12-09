# Catatan Optimasi & Kualitas Kode

Dokumen ini merangkum optimasi yang sudah diterapkan pada codebase **PadelHub** serta rekomendasi lanjutan bila aplikasi berkembang ke trafik skala produksi.

## 1. Optimasi yang Sudah Diterapkan

### A. Pengelompokan Relasi Nota dengan `Map` ($O(N)$)
- **File**: [bookingHelpers.js](backend/utils/bookingHelpers.js), [bookingController.js](backend/controllers/bookingController.js)
- Sebelumnya, `getNotaList` mencocokkan `nota_detail` dan `payment` ke setiap `nota` menggunakan `.filter()` di dalam `.map()`, yang berisiko lambat ($O(N \times M)$) ketika data bertambah banyak.
- Sekarang pengelompokan dilakukan lewat `groupNotaRelations` menggunakan `Map` (`groupByNotaId`) sehingga kompleksitasnya menjadi linear $O(N + D + P)$.

### B. Validasi Jam Mulai yang Sudah Terlewat pada Hari Ini
- **File**: [bookingHelpers.js](backend/utils/bookingHelpers.js)
- `parseItem` kini mengecek `nowMinutes()` apabila `tanggal_pakai === today()`, sehingga pemesanan lapangan pada jam yang sudah lewat di hari berjalan ditolak dengan status `400`.

### C. Sinkronisasi Akun & Role Real-Time di Middleware Auth
- **File**: [auth.js](backend/middleware/auth.js)
- `verifyToken` kini memverifikasi keberadaan akun dan membaca `role` serta `cabang_id` terbaru dari tabel `pelanggan` atau `petugas`.
- Dampaknya: jika Admin menghapus akun petugas, mengganti role, atau memindahkan cabang tugasnya, perubahan langsung berlaku pada request berikutnya tanpa menunggu token JWT kedaluwarsa.

### D. Loading State & Kejelasan Status Lapangan di Frontend
- **File**: [Shared.jsx](frontend/src/components/Shared.jsx), [DashboardAdmin.jsx](frontend/src/pages/DashboardAdmin.jsx), [DashboardPetugas.jsx](frontend/src/pages/DashboardPetugas.jsx), [DashboardPelanggan.jsx](frontend/src/pages/DashboardPelanggan.jsx)
- Menambahkan komponen `LoadingState` pada ketiga dashboard agar tidak menampilkan state kosong sesaat sebelum data API selesai dimuat.
- Pada `CourtCard` pelanggan, lapangan berstatus `terpakai` menampilkan catatan bahwa lapangan sedang digunakan saat ini namun tetap dapat dibooking untuk jam lain atau tanggal lain.

---

## 2. Rekomendasi Optimasi Lanjutan (Opsional)

1. **Pagination & Filter Tanggal pada `GET /api/nota` dan Laporan**
   - Saat jumlah transaksi mencapai ribuan, tambahkan parameter query seperti `limit`, `offset`/`page`, atau rentang tanggal agar payload API dan rendering tabel tetap ringan.
2. **Constraint `UNIQUE` untuk `cabang.lokasi` di Level Database**
   - Saat ini keunikan `cabang.lokasi` dijaga oleh validasi aplikasi di [adminController.js](backend/controllers/adminController.js). Jika dibutuhkan di level skema MySQL, dapat ditambahkan index unik pada kolom `lokasi`.
3. **Pencatatan Kondisi Perlengkapan Rusak Berat**
   - Pada `checkOut` di [bookingController.js](backend/controllers/bookingController.js), stok dikembalikan untuk semua kondisi kecuali `hilang`. Jika perlengkapan `rusak_berat` tidak boleh langsung disewakan lagi sebelum diperbaiki, logika penambahan stok dapat disesuaikan agar tidak menambah stok aktif.
