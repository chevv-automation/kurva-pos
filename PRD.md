 PRODUCT REQUIREMENTS DOCUMENT (PRD)
 Simple Point of Sale (POS)

Version: 1.0  
Status: Draft  
Product Type: Web Application  
Scope: Minimum Viable Product (MVP)



 1. Product Overview

Sistem Point of Sale (POS) berbasis web untuk membantu operasional penjualan, pengelolaan produk, pengelolaan stok, dan pencatatan transaksi. Kebutuhan utama yang ingin ditangani adalah pengelolaan produk dan pencatatan transaksi penjualan. 

Tujuan Produk:
- Mempermudah proses transaksi penjualan.
- Mempermudah pengelolaan produk dan kategori.
- Mengelola stok secara otomatis berdasarkan transaksi.
- Menyimpan riwayat transaksi.
- Menyediakan ringkasan aktivitas penjualan.



 2. Users & Roles

Sistem memiliki dua jenis pengguna:

 2.1 Admin
Admin bertanggung jawab mengelola sistem.

Izin:
- Login.
- Melihat dashboard.
- CRUD akun kasir.
- CRUD produk.
- CRUD kategori produk.
- Melakukan penyesuaian stok.
- Melihat riwayat transaksi.
- Membatalkan transaksi.

 2.2 Cashier
Kasir bertanggung jawab melakukan transaksi penjualan.

Permissions:
- Login.
- Melihat daftar produk.
- Mencari produk berdasarkan nama atau SKU.
- Mengelola keranjang belanja.
- Melakukan checkout.
- Memilih metode pembayaran.
- Mengunduh struk PDF.
- Melihat riwayat transaksi.
- Membatalkan transaksi dengan approval admin.


 3. Scope & Features

 3.1 In Scope

Fitur yang termasuk dalam MVP:

A. Authentication
- Login pengguna.
- Pembatasan akses berdasarkan role (RBAC).

B. Cashier Management
- Create cashier.
- Read cashier.
- Update cashier.
- Delete cashier.

C. Product Management
- Create product.
- Read product.
- Update product.
- Delete product.
- Menyimpan nama, SKU, kategori, harga, dan stok.

D. Category Management
- Create category.
- Read category.
- Update category.
- Delete category.

E. Sales Transaction
- Menampilkan daftar produk.
- Pencarian produk berdasarkan nama atau SKU.
- Menambahkan beberapa produk ke keranjang.
- Mengatur kuantitas produk.
- Menghitung subtotal dan total transaksi.
- Checkout.

F. Payment
- Pembayaran tunai.
- Pembayaran transfer.
- Pembayaran QRIS.
- Menghitung kembalian untuk pembayaran tunai.

G. Inventory Management
- Pengurangan stok otomatis setelah transaksi berhasil.
- Penyesuaian stok manual oleh admin.
- Pengembalian stok ketika transaksi dibatalkan.

H. Transaction Management
- Menyimpan transaksi.
- Melihat riwayat transaksi.
- Membatalkan transaksi oleh admin atau kasir.
- Mengunduh struk transaksi dalam format PDF.

I. Dashboard
- Ringkasan penjualan.
- Jumlah produk.
- Ringkasan transaksi.

 3.2 Out of Scope

Belum ditentukan secara final. Fitur tambahan tidak akan dimasukkan ke MVP sebelum kebutuhan dasarnya jelas.



 4. Functional Requirements


- Pengguna dapat login 
- Sistem membatasi akses berdasarkan role 
- Sistem menghitung subtotal dan total transaksi 
- Sistem menghitung kembalian pembayaran tunai 
- Sistem memperbarui stok setelah transaksi berhasil 
- Sistem mengembalikan stok ketika transaksi dibatalkan 
- Sistem menyimpan transaksi dan detail produk yang dibeli 
- Admin dan kasir dapat membatalkan transaksi

- Admin dapat mengelola akun kasir 
- Admin dapat mengelola produk 
- Admin dapat mengelola kategori 
- Admin dapat melakukan penyesuaian stok 
- Admin dapat melihat dashboard

- Kasir dapat melihat daftar produk 
- Kasir dapat mencari produk berdasarkan nama atau SKU 
- Kasir dapat menambahkan beberapa produk ke keranjang 
- Kasir dapat menyelesaikan checkout 
- Kasir dapat memilih metode pembayaran 

- Pengguna dapat melihat riwayat transaksi 
- Pengguna dapat mengunduh struk PDF Admin, Cashier
Keterangan: Pengguna adalah admin dan kasir.


 5. Business Rules


- Setiap transaksi harus memiliki minimal satu produk. 
- Setiap produk memiliki SKU, nama, kategori, harga, dan stok. 
- Kuantitas produk dalam transaksi harus lebih dari nol. 
- Total transaksi merupakan penjumlahan subtotal seluruh item. 
- Subtotal item dihitung berdasarkan harga produk dan kuantitas. 
- Stok otomatis berkurang setelah transaksi berhasil. 
- Stok nol tidak dapat ditransaksikan.
- Stok dikembalikan ketika transaksi dibatalkan. 
- Penyesuaian stok manual hanya dapat dilakukan admin. 
- Pembayaran tunai harus mendukung perhitungan kembalian. 
- Transaksi harus menyimpan informasi produk dan harga pada saat transaksi dilakukan. 

End of Document