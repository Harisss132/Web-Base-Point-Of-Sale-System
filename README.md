# POS System — Requirements v0.1.0

**Dokumen:** Actors & Access Control  
**Versi:** 0.1.0  
**Status:** Finalized  
**Business Model:** Single Store  
**Application Type:** Web-based Point of Sale System

---

## 1. Project Overview

POS System merupakan aplikasi Point of Sale berbasis web yang digunakan untuk membantu operasional toko, mulai dari pengelolaan produk, transaksi penjualan, pembayaran, pengelolaan stok, hingga laporan penjualan.

Pada versi pertama, aplikasi difokuskan untuk satu bisnis dengan satu toko. Sistem dirancang agar dapat dikembangkan secara bertahap pada versi berikutnya.

### 1.1 Technology Stack

| Component       | Technology           |
| --------------- | -------------------- |
| Backend         | Laravel 13           |
| Language        | PHP 8.5              |
| Database        | PostgreSQL           |
| Frontend        | Blade + Tailwind CSS |
| Build Tool      | Vite                 |
| Testing         | Pest                 |
| Payment Gateway | Midtrans             |
| Version Control | Git                  |

## 2. Actors

Sistem memiliki dua role internal dan satu external actor.

### 2.1 Admin

Admin merupakan pemilik atau pengelola toko yang memiliki akses penuh terhadap sistem.

Responsibilities:

- Mengelola akun pengguna.
- Mengelola kategori produk.
- Mengelola produk.
- Mengelola stok.
- Melihat seluruh transaksi.
- Membatalkan transaksi.
- Memberikan diskon.
- Melihat laporan penjualan.
- Mengelola pengaturan toko.

### 2.2 Cashier

Cashier merupakan pegawai yang bertanggung jawab melayani pelanggan dan melakukan transaksi penjualan.

Responsibilities:

- Melihat daftar produk.
- Membuat transaksi.
- Melakukan checkout.
- Menerima pembayaran tunai.
- Memproses pembayaran QRIS.
- Mencetak struk.
- Melihat riwayat transaksi miliknya.
- Membatalkan transaksi dengan alasan yang wajib dicantumkan.

### 2.3 Customer

Customer merupakan pelanggan yang melakukan pembelian.

Customer tidak diwajibkan memiliki akun dalam sistem.

Responsibilities:

- Membeli produk atau jasa.
- Melakukan pembayaran.
- Menerima struk transaksi.

## 3. Access Control

### 3.1 Permission Matrix

| Module              | Admin            | Cashier          |
| ------------------- | ---------------- | ---------------- |
| Dashboard           | Full access      | Limited access   |
| User Management     | CRUD             | No access        |
| Category Management | CRUD             | Read             |
| Product Management  | CRUD             | Read             |
| Stock Management    | Full access      | No access        |
| Create Transaction  | Yes              | Yes              |
| View Transactions   | All transactions | Own transactions |
| Cancel Transaction  | Yes              | Yes, with reason |
| Apply Discount      | Yes              | No               |
| Print Receipt       | Yes              | Yes              |
| Sales Reports       | Full access      | No access        |
| Store Settings      | Full access      | No access        |

Keterangan:

- CRUD: Create, Read, Update, Delete.
- Limited access: hanya menampilkan informasi yang relevan dengan aktivitas Cashier.
- Own transactions: transaksi yang dibuat oleh Cashier tersebut.

### 3.2 Authorization Rules

1. Setiap pengguna harus melakukan authentication sebelum mengakses halaman internal.
2. Setiap pengguna memiliki satu role pada versi pertama.
3. Hak akses harus divalidasi di backend.
4. Menyembunyikan menu atau tombol pada frontend tidak dianggap sebagai mekanisme authorization yang cukup.
5. Pengguna yang dinonaktifkan tidak dapat melakukan login.
6. Cashier tidak dapat mengakses data transaksi milik Cashier lain.
7. Hanya Admin yang dapat memberikan diskon.

## 4. Business Rules

### 4.1 User Management

- Hanya Admin yang dapat membuat akun Cashier.
- Admin dapat mengubah informasi akun Cashier.
- Admin dapat mengaktifkan atau menonaktifkan akun.
- Setiap akun memiliki email unik.
- Password harus disimpan dalam bentuk hash.
- Akun yang memiliki riwayat transaksi tidak boleh dihapus secara permanen melalui operasi biasa.

### 4.2 Product Management

Sistem mendukung dua jenis produk:

**Physical Product**

- Memiliki stok.
- Stok berkurang setelah pembayaran berhasil.
- Tidak dapat dijual apabila stok tidak mencukupi.

**Service Product**

- Tidak memiliki stok.
- Tidak memerlukan proses pengurangan stok.

Setiap produk memiliki:

- Nama produk.
- SKU.
- Kategori.
- Tipe produk.
- Harga jual.
- Status aktif atau nonaktif.

Produk yang sudah digunakan dalam transaksi tidak boleh dihapus permanen melalui operasi biasa.

### 4.3 Transaction Management

- Admin dan Cashier dapat membuat transaksi.
- Setiap transaksi memiliki nomor transaksi unik.
- Transaksi dapat berisi beberapa item.
- Harga produk disimpan sebagai snapshot ketika transaksi dibuat.
- Diskon hanya dapat diberikan oleh Admin.
- Transaksi yang sudah dibayar tidak dapat diedit secara langsung.
- Setiap pembatalan wajib menyimpan alasan dan identitas pengguna yang melakukan pembatalan.

### 4.4 Payment Management

Metode pembayaran yang direncanakan:

1. Cash.
2. QRIS melalui payment gateway Midtrans.

Status pembayaran:

| Status   | Description                  |
| -------- | ---------------------------- |
| Pending  | Menunggu pembayaran          |
| Paid     | Pembayaran berhasil          |
| Failed   | Pembayaran gagal             |
| Expired  | Batas waktu pembayaran habis |
| Refunded | Dana berhasil dikembalikan   |

Pembayaran QRIS harus diverifikasi melalui notifikasi server dari payment gateway.

Sistem tidak boleh menganggap pembayaran berhasil hanya berdasarkan informasi dari frontend atau bukti screenshot pelanggan.

### 4.5 Stock Management

- Pengurangan stok dilakukan setelah pembayaran berhasil.
- Produk jasa tidak memengaruhi stok.
- Perubahan stok harus tercatat dalam riwayat pergerakan stok.
- Setiap pergerakan stok harus memiliki alasan atau sumber perubahan.
- Pembatalan transaksi yang sudah mengurangi stok harus memiliki mekanisme pengembalian stok.

### 4.6 Transaction Cancellation

Admin dan Cashier dapat membatalkan transaksi.

Ketentuan:

- Alasan pembatalan wajib diisi.
- Sistem mencatat pengguna yang membatalkan transaksi.
- Sistem mencatat waktu pembatalan.
- Transaksi yang belum dibayar dapat dibatalkan tanpa proses refund.
- Transaksi yang sudah dibayar harus melalui proses refund atau pengembalian dana yang sesuai dengan metode pembayarannya.
- Stok dikembalikan setelah pembatalan transaksi yang telah dibayar dan proses pengembalian dana atau void telah dikonfirmasi sesuai aturan pembayaran.

Pembatalan transaksi dan refund merupakan dua proses yang berbeda. Keduanya harus memiliki pencatatan masing-masing.

## 5. Initial Scope — v0.1.0

Versi ini berfokus pada fondasi aplikasi, bukan seluruh fitur POS.

### Included

- Inisialisasi project Laravel 13.
- Konfigurasi PostgreSQL.
- Database connection.
- Authentication.
- Role Admin dan Cashier.
- Authorization.
- User management dasar.
- Struktur database awal.
- Dashboard berdasarkan role.

### Excluded

- Product management.
- Inventory management.
- POS checkout.
- Payment processing.
- Midtrans integration.
- Receipt generation.
- Sales reporting.

Fitur yang belum termasuk akan dikembangkan pada versi berikutnya.

## 6. Acceptance Criteria

Versi 0.1.0 dianggap selesai apabila:

- Admin dapat login dan logout.
- Admin dapat membuat akun Cashier.
- Admin dapat mengubah dan menonaktifkan akun Cashier.
- Cashier dapat login dan logout.
- Cashier tidak dapat mengakses halaman khusus Admin.
- Pengguna yang dinonaktifkan tidak dapat login.
- Sistem dapat membedakan hak akses berdasarkan role.
- Authorization berjalan di backend.
- Database PostgreSQL terhubung dengan baik.
- Automated tests untuk authentication dan authorization berhasil dijalankan.

## 7. Future Development

Rencana pengembangan setelah v0.1.0:

| Version | Scope                         |
| ------- | ----------------------------- |
| v0.2.0  | Product & Category Management |
| v0.3.0  | POS & Transaction             |
| v0.4.0  | Receipt & Inventory           |
| v0.5.0  | QRIS Payment Integration      |
| v0.6.0  | Reporting                     |
| v1.0.0  | First Stable Release          |

## 8. Change Management

Setiap perubahan requirement harus:

- Dicatat dalam CHANGELOG.md.
- Memiliki alasan perubahan.
- Mempertimbangkan dampak terhadap fitur yang sudah tersedia.
- Diuji sebelum masuk ke release berikutnya.

---

**End of Requirements — v0.1.0**
