# Selaras Coffee â€” Website UMKM (Pertemuan 10)

Website satu halaman untuk UMKM **Selaras Coffee**, kedai dan roastery biji kopi Nusantara. Identitasnya memakai hijau hutan, krem hangat, dan aksen tembaga keemasan. Ilustrasi kemasan dan cangkir dibuat dengan SVG di dalam HTML sehingga tidak memerlukan file gambar tambahan.

## Menjalankan

Buka `index.html` di browser dengan koneksi internet agar Bootstrap 5.3.3 CSS dan JavaScript bundle dari jsDelivr dapat dimuat. `style.css` dipanggil setelah CSS Bootstrap agar aturan brand dapat meng-override komponen Bootstrap.

## Fitur sesuai tugas

- Navbar Bootstrap yang collapse menjadi tombol hamburger pada layar kecil.
- Hero dengan pengenalan kedai, jam buka, tombol menuju menu, dan tombol pemesanan.
- Alert promo yang dapat ditutup.
- Tiga kartu menu dalam grid: satu kolom di HP, dua di tablet, dan tiga di laptop.
- Tombol menu membuka modal rincian pemesanan; nama produk mengikuti kartu yang dipilih.
- Form kontak dengan `form-control`, label, dan validasi bawaan browser.
- Footer dengan hak cipta dan tautan akun media sosial.
- Design tokens warna berada di `:root`; class custom seperti `.custom-navbar` dan `.btn-brand` mengatur branding tanpa `!important`.

## Tampilan responsif dan pemeriksaan

Layout menerapkan mobile-first CSS dan breakpoint Bootstrap (`sm`, `md`, `lg`). Diperiksa pada HP 390px, tablet 820px, dan laptop 1365px di browser Chrome: navbar collapse aktif di HP; kartu tampil 1, 2, lalu 3 kolom; lebar dokumen tidak melampaui area tampilan. Alert dapat ditutup dan modal menampilkan nama menu yang dipilih. Form menerima input validasi browser dan menyatakan dengan jelas bahwa demo tidak mengirim data ke server.

### Bukti tampilan

**Laptop (1365px)**

![Tampilan laptop Selaras Coffee](images/screenshot-laptop.png)

| Tablet (820px) | HP (390px) |
| --- | --- |
| ![Tampilan tablet Selaras Coffee](images/screenshot-tablet.png) | ![Tampilan HP Selaras Coffee](images/screenshot-hp.png) |

## Perubahan, masalah, dan solusi

- **Perubahan:** dibangun landing page roastery dengan tiga racikan khas, narasi kemitraan biji lokal, promo, dan formulir pertanyaan.
- **Masalah:** elemen Bootstrap bawaan saja belum mencerminkan identitas kedai dan berisiko terlihat seperti template umum.
- **Solusi:** warna disimpan sebagai design tokens dan komponen diberi class custom; ilustrasi SVG dan aksen editorial dibuat khusus untuk Selaras Coffee.
- **Masalah:** navigasi dan menu dapat menjadi padat di HP.
- **Solusi:** menggunakan navbar collapse Bootstrap dan menumpuk hero, kartu, serta form pada breakpoint kecil.
- **Masalah:** formulir statis tidak memiliki layanan backend untuk menerima pesan.
- **Solusi:** validasi input di browser, tampilkan pemberitahuan yang menjelaskan bahwa data belum dikirim, dan jangan menyatakan pesan terkirim.
