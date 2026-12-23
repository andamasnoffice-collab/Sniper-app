# Lelang Sniper Monitor

Website pemantauan lelang Open Bidding. Dibuat sebagai alat bantu pribadi untuk mencatat objek lelang, menghitung estimasi kenaikan bid, memantau waktu penutupan, dan memberikan pengingat browser.

## Fitur awal
- Tambah, ubah, dan hapus objek lelang.
- Catat URL portal resmi, KPKNL/lokasi, jenis objek, nilai limit, bid tertinggi, kelipatan bid, anggaran maksimum, dan waktu penutupan.
- Filter berdasarkan nama/lokasi, jenis objek, dan status.
- Hitung mundur penutupan.
- Notifikasi browser pada 30, 10, dan 3 detik sebelum penutupan (selama halaman terbuka dan browser mengizinkan notifikasi).
- Layout responsif untuk ponsel dan desktop.
- Data disimpan di localStorage browser pada perangkat yang digunakan.

## Menjalankan
Buka `index.html` melalui GitHub Pages atau server statis. Tidak membutuhkan backend untuk versi awal.

### Aktifkan GitHub Pages
1. Buka **Settings → Pages** di repository.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch **main** dan folder **/(root)**, lalu Save.
4. Tunggu proses publikasi. URL situs akan tampil di bagian Pages.

## Batasan dan penggunaan
- Aplikasi ini hanya alat pemantauan dan pengingat; bukan situs atau layanan resmi KPKNL.
- Tidak melakukan scraping, login otomatis, klik tombol BID, atau pengiriman penawaran otomatis.
- Nilai bid tertinggi dan data objek harus diperbarui sendiri berdasarkan informasi yang boleh diakses pada portal resmi.
- Perkiraan bid berikut = bid tertinggi yang dicatat + kelipatan bid yang dimasukkan. Verifikasi ketentuan kenaikan penawaran pada setiap lelang.
- Pengingat hanya berjalan saat halaman terbuka. Browser dapat membatasi timer/notifikasi jika tab tidur atau perangkat terkunci.
- Data lokal tidak otomatis tersinkron antarperangkat. Hindari memasukkan informasi sensitif.
