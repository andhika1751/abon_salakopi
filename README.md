# Salakopi – Pencatatan Abon

Aplikasi web satu halaman untuk mencatat produksi dan penjualan Abon Salakopi: produk, transaksi, bahan baku, rekomendasi restock, dan laporan penjualan.

## Cara menjalankan
Buka `index.html` di browser (file `style.css` dan `app.js` harus satu folder dengan `index.html`). Di VS Code, bisa pakai ekstensi Live Server. Tidak perlu instalasi, server, atau database. Data tersimpan di memori dan kembali ke data contoh saat halaman dimuat ulang.

## Login
- Username dan kata sandi bebas diisi (data contoh sudah terisi).
- Pilih peran di bagian **Masuk sebagai**: **Owner** atau **Kasir**.
- Untuk keluar, klik kartu pengguna di kiri bawah sidebar.

## Halaman per peran
| Peran | Halaman | Keterangan |
|---|---|---|
| Owner | Monitoring Data | Ringkasan penjualan hari ini, grafik 7 hari, produk yang perlu perhatian, penjualan terbaru |
| Owner | Laporan Penjualan | Pendapatan bulanan, produk paling laris, penjualan per varian, ringkasan produk |
| Kasir | Transaksi & Nota | Halaman pertama saat kasir masuk. Cari produk, atur jumlah, hitung kembalian, proses transaksi, cetak nota |
| Kasir | Data Produk | Cari, filter kategori, tambah, ubah, hapus produk, dengan pagination |
| Kasir | Pengadaan Bahan Baku | Persediaan bahan, riwayat pengadaan, catat pengadaan |
| Kasir | Rekomendasi Restock | Daftar SPK restock dengan filter, buat rencana, tandai sudah diproses |

## Catatan
- Tombol bantuan "?" di kanan bawah **tidak ada** di versi ini.
- Status stok dihitung otomatis: **Habis** (0), **Menipis** (di bawah atau sama dengan stok minimum), **Tersedia**.
- Memproses transaksi mengurangi stok produk dan menambah daftar penjualan terbaru.
- Tanggal di header, nomor transaksi, nota, dan rentang laporan mengikuti tanggal komputer (real time).
