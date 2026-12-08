# Selera Jajan

Prototype UI/UX interaktif untuk website penjualan jajanan pasar **Selera Jajan** (Instagram: [@_selerajajan](https://instagram.com/_selerajajan)). Prototype ini dibuat dari diagram struktur navigasi pada tugas mata kuliah Interaksi Manusia dan Komputer (IMK) dengan tema **Simplicity & Familiarity**.

**Demo:** https://ameliariski0013-15am.github.io/selerajajan/

## Fitur

### Alur awal
| Kode | Layar |
|---|---|
| - | Splash Screen |
| A-01 | Profil dan Informasi Toko |
| A-02 | Login |
| A-03 | Registrasi Akun |
| A-04 | Lupa Kata Sandi |

### Role Pelanggan
| Modul | Layar |
|---|---|
| Beranda | P-01 Beranda Pelanggan |
| 1. Katalog | P-02 Daftar Jajanan per Kategori, P-03 Pencarian Jajanan, P-04 Detail Jajanan |
| 2. Pemesanan | P-05 Keranjang, P-06 Alamat Pengiriman, P-07 Metode Pengambilan, P-08 Checkout, P-09 Pilih Metode Pembayaran, P-10 Instruksi Pembayaran, P-11 Unggah Bukti Pembayaran, P-12 Konfirmasi Pesanan |
| 3. Riwayat & Status | P-13 Daftar Pesanan, P-14 Detail & Status Pesanan, P-15 Ulasan & Rating |
| 4. Akun | P-16 Profil Saya, P-17 Ubah Profil & Alamat, P-18 Bantuan / Hubungi Penjual |
| 5. Keluar | Dialog "Akhiri sesi?" |

### Role Admin / Penjual
| Modul | Layar |
|---|---|
| 1. Dashboard | D-01 Dashboard / Ringkasan Pesanan & Penjualan |
| 2. Kelola Produk | D-02 Daftar Produk, D-03 Tambah Produk, D-04 Ubah Produk, D-05 Atur Stok & Ketersediaan |
| 3. Kelola Transaksi | D-06 Daftar Pesanan Masuk, D-07 Detail Pesanan, D-08 Verifikasi Pembayaran, D-09 Ubah Status Pesanan |
| 4. Laporan | D-10 Laporan Penjualan, D-11 Produk Terlaris |
| 5. Keluar | Dialog "Akhiri sesi?" |

## Keterhubungan antar role

Data pada prototype saling terhubung selama halaman terbuka:

- Pesanan pelanggan langsung muncul di daftar pesanan admin, lengkap dengan bukti pembayaran.
- Status yang diubah admin terlihat di riwayat pelanggan.
- Produk baru, perubahan harga, stok, dan ketersediaan dari admin langsung tampil di katalog pelanggan.
- Stok berkurang otomatis saat pesanan dikonfirmasi.

## Cara menjalankan

Tidak perlu instalasi. Buka tautan demo di atas, atau unduh `index.html` lalu buka di browser.

## Teknologi

HTML, CSS, dan JavaScript (tanpa framework). Font: Fraunces dan DM Sans dari Google Fonts. Seluruh aplikasi, termasuk logo, berada dalam satu berkas `index.html`.

## Catatan

- Ini **prototype untuk keperluan tugas**. Tidak ada server maupun basis data, sehingga pesanan, stok, dan akun hilang saat halaman dimuat ulang.
- Nama jajanan, harga, nomor rekening, kode QR, dan pesanan contoh hanyalah **data contoh**.
- Login pelanggan menerima email dan kata sandi apa saja. Login admin memakai akun demo khusus yang tidak dicantumkan di sini.
- Ini bukan sistem pembayaran sungguhan.

## Pembuat

Amelia (Meliyol), Sistem Informasi, Universitas Stikubank (UNISBANK) Semarang.
