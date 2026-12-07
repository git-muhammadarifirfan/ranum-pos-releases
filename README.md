<div align="center">

<img src="assets/icon.png" width="112" alt="RANUM POS" />

# RANUM POS Kasir

Aplikasi kasir untuk tablet Android: penjualan, shift, kas, dan stok toko dalam satu aplikasi.

[![Versi terbaru](https://img.shields.io/github/v/release/git-muhammadarifirfan/ranum-pos-releases?label=versi%20terbaru&color=2e7d32)](https://github.com/git-muhammadarifirfan/ranum-pos-releases/releases/latest)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-3ddc84?logo=android&logoColor=white)](#kebutuhan-perangkat)

### [⬇ Unduh versi terbaru](https://github.com/git-muhammadarifirfan/ranum-pos-releases/releases/latest)

Unduhan alternatif: [tokorapi.com/unduh/kasir](https://tokorapi.com/unduh/kasir)

</div>

---

## Cara pasang

1. Buka halaman **[Unduh versi terbaru](https://github.com/git-muhammadarifirfan/ranum-pos-releases/releases/latest)** dari tablet.
2. Di bagian **Assets**, ketuk file **`RANUM-POS-x.y.z.apk`**.
3. Buka file yang sudah terunduh, lalu ketuk **Pasang**.
   Jika tablet meminta izin *Pasang aplikasi tidak dikenal*, izinkan untuk browser yang dipakai.
4. Buka **RANUM POS**, aktifkan tablet dengan kode dari RANUM Console, lalu masuk dengan akun kasir.

## Cara update

- Pasang versi baru langsung di atas versi lama. Tidak perlu menghapus aplikasi.
- Sebelum update, tutup shift dan pastikan tidak ada transaksi yang masih menunggu terkirim.
- Setelah update, buka aplikasi dan masuk seperti biasa.

## Kebutuhan perangkat

| | |
|---|---|
| Sistem | Android 7.0 atau lebih baru |
| Layar | Tablet 8 inci atau lebih disarankan |
| Internet | Diperlukan untuk aktivasi dan sinkron. Penjualan tetap berjalan saat sinyal putus, lalu terkirim otomatis saat online kembali |
| Printer struk | Printer thermal Bluetooth 58 mm atau 80 mm |

## Riwayat versi

File yang bisa diunduh ada di halaman **[Releases](https://github.com/git-muhammadarifirfan/ranum-pos-releases/releases)**. Setiap rilis mencantumkan kode SHA-256 untuk memastikan file yang diunduh asli dan utuh.

### 1.2.7 — 7 Desember 2026
- Koneksi lebih stabil: gangguan sesaat tidak lagi membuat tablet langsung offline
- Saat offline, tablet mencoba tersambung lagi setiap 5 detik
- Begitu tersambung, transaksi offline langsung terkirim dan pengaturan, harga, serta stok langsung diperbarui
- Transaksi yang sebelumnya gagal tersimpan otomatis dikirim ulang setelah update
- Tombol Kirim ulang untuk transaksi yang sebelumnya gagal tersimpan
- Cetak ulang struk dari Riwayat tetap bisa saat tablet offline

### 1.2.6 — 6 Desember 2026
- Terhubung ke server utama yang baru
- Tidak ada perubahan fitur; pasang langsung di atas versi lama

### 1.2.5 — 4 Desember 2026
- Pemberitahuan stok menipis di layar kasir
- Struk tercetak persis seperti pratinjau
- Tutup shift langsung dari bagian atas layar
- Pengingat menghitung modal awal saat membuka shift
- Kasir menandai apakah modal awal sudah ikut dihitung
- Shift wajib ditutup sebelum keluar atau berganti kasir
- Jumlah kas disembunyikan sampai penghitungan selesai
- Ikon dan logo RANUM baru

### 1.2.4 — 3 Desember 2026
- Koneksi ke server lebih andal sejak aplikasi pertama kali dibuka

### 1.2.3 — 3 Desember 2026
- Pemberitahuan yang jelas jika cabang belum memiliki laci kas

### 1.2.2 — 2 Desember 2026
- Ukuran teks dan tata letak tetap rapi di tablet berlayar lebih kecil

### 1.2.1 — 1 Desember 2026
- Modal awal shift terisi otomatis dari saldo laci kas

### 1.2.0 — 1 Desember 2026
- Pilih laci kas saat membuka shift
- Lanjutkan shift yang sama dari tablet lain
- Logo toko tercetak di struk, dengan tata letak struk yang lebih ringkas
- Tetap masuk hingga 7 jam walaupun aplikasi ditutup
- Saring produk berdasarkan grade di layar kasir
- Satu layar masuk; tablet terdaftar otomatis

### 1.1.0 — 24 November 2026
- Masuk dengan akun kasir dan aktivasi tablet dari RANUM Console
- Cetak struk ke printer thermal lewat Bluetooth atau USB
- Tampilan baru: menu samping yang bisa diciutkan, foto produk, navigasi sekali ketuk
- Layar riwayat transaksi, kas, sinkron, dan tutup shift ditata ulang
- Dialog pembayaran lebih rapi dan mudah dibaca

### 1.0.0 — 24 November 2026
- Versi pertama: penjualan dan pembayaran di layar kasir
- Buka dan tutup shift
- Data penjualan terkirim otomatis ke RANUM Console

Versi lama hanya dicatat di sini. Untuk memasang, selalu gunakan versi terbaru.

## Bantuan

Jika aplikasi tidak bisa dipasang atau ada kendala saat dipakai, hubungi tim yang memberikan akses RANUM POS kepada toko Anda.

---

<div align="center"><sub>© RANUM POS. Repositori ini hanya berisi file aplikasi siap pasang.</sub></div>
