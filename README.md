# Sniper-app — Pendamping Open Bidding

Website pendamping untuk membantu peserta menyiapkan penawaran menjelang penutupan lelang. Aplikasi bukan layanan resmi KPKNL atau lelang.go.id.

## Fitur
- Catat objek lelang, URL resmi, KPKNL, nilai limit, bid tertinggi, kelipatan, anggaran maksimum, dan waktu penutupan.
- Hitung mundur dan pengingat browser pada 30, 10, dan 3 detik sebelum penutupan (selama halaman aktif dan browser mengizinkan).
- Kalkulator BID cepat: hitung bid tertinggi + kelipatan, validasi batas maksimum, salin nominal, dan buka halaman lelang resmi.
- Data daftar pantauan tersimpan lokal di browser/perangkat.
- Tampilan responsif untuk ponsel dan desktop.

## Penggunaan
1. Tambahkan objek lelang dan masukkan URL halaman lot resmi.
2. Catat bid tertinggi yang terlihat pada portal serta kelipatan sesuai ketentuan lot.
3. Masukkan batas maksimum anggaran.
4. Saat akan menawar, perbarui nilai tertinggi secara manual pada kalkulator BID cepat.
5. Tekan **Hitung & siapkan BID**, salin nominal, lalu buka portal resmi.
6. Periksa kembali angka dan ketentuan, tempel nominal pada form portal, dan konfirmasi penawaran sendiri.

## GitHub Pages
Pilih Settings → Pages → Deploy from a branch → branch `main` → folder `/(root)` → Save.

## Batasan dan kepatuhan
- Aplikasi tidak melakukan scraping, login otomatis, otomasi klik, atau pengiriman penawaran.
- Tidak ada jaminan data bid real-time. Angka tertinggi harus diperbarui sendiri dari portal resmi.
- Kalkulasi hanya benar jika kelipatan bid yang dimasukkan sesuai ketentuan lot. Verifikasi sebelum mengajukan penawaran.
- Browser/perangkat dapat menunda timer dan notifikasi saat tab tidur atau layar terkunci. Jangan mengandalkan notifikasi sebagai satu-satunya pengingat.
- Penawaran hanya dianggap diajukan setelah Anda menyelesaikan proses konfirmasi di portal resmi.
- Data lokal tidak otomatis tersinkron antarperangkat.
