# Kopi Sela â€” Landing Page Kedai Kopi (Pertemuan 5)

Landing page responsif untuk kedai kopi fiktif **Kopi Sela** dengan fokus pada kopi lokal, suasana kedai, menu, dan cerita di balik sajian. Identitas visual memakai palet hangat espresso, krem, dan karamel dengan tipografi editorial Playfair Display serta DM Sans. File tugas berada di folder `pertemuan 5`.

## Menjalankan

Buka `index.html` di browser dengan koneksi internet agar font Playfair Display dan DM Sans dari Google Fonts dapat dimuat (font sistem digunakan sebagai fallback). CSS disimpan terpisah di `style.css` dan dimuat melalui `<link>`. Tidak diperlukan instalasi atau build tool.

## Fitur sesuai tugas

- External CSS di `style.css` tanpa inline style di dalam HTML.
- Box model global dengan `box-sizing: border-box`, serta padding, border, dan margin untuk mengatur ritme ruang tiap bagian.
- Class reusable (`.container`, `.card`, `.button`, `.eyebrow`) dan ID navigasi (`#beranda`, `#layanan`, `#tentang`, `#kontak`).
- Header semantik dengan Flexbox dan `position: sticky` agar navigasi tetap terlihat saat halaman digulir.
- Bagian hero dengan ilustrasi abstrak berbasis CSS, tombol lihat menu, dan tautan ke cerita kedai.
- Bagian menu dengan tiga kartu kelompok sajian: espresso bar, seduh manual, serta roti dan kudapan.
- Bagian tentang dan kontak dengan tautan `mailto:halo@kopisela.id`, serta footer dengan warna senada.
- Interaksi hover pada kartu dan tombol dengan dukungan `prefers-reduced-motion`.

## Tampilan responsif dan pemeriksaan

Layout memakai Flexbox dan CSS Grid dengan breakpoint `@media (max-width: 767px)` untuk menumpuk bagian hero dan mengubah tiga kartu menu menjadi satu kolom, serta `@media (max-width: 420px)` untuk menyesuaikan layar yang lebih sempit. Diperiksa pada laptop 1365px dan HP 390px di browser Chrome.

### Bukti tampilan

**Desktop (1365px)**

![Tampilan desktop Kopi Sela](images/screenshot-desktop.png)

**Mobile (390px)**

![Tampilan mobile Kopi Sela](images/screenshot-mobile.png)

## Perubahan, masalah, dan solusi

- **Perubahan:** membuat landing page kedai kopi Kopi Sela dengan tema warna hangat, tipografi Playfair Display + DM Sans, bagian menu tiga kartu, cerita kedai, dan kontak.
- **Masalah:** tiga kartu menu yang disusun berdampingan di desktop berisiko terlalu padat pada layar ponsel.
- **Solusi:** mengatur `.service-grid` dengan CSS Grid tiga kolom di layar lebar dan mengubahnya menjadi satu kolom di bawah 768px, disertai penyesuaian ukuran teks dan jarak pada breakpoint 767px dan 420px.
- **Masalah:** identitas kedai perlu terasa berbeda dari proyek studio sebelumnya tanpa mengulang gaya generik.
- **Solusi:** menyimpan palet espresso, krem, dan karamel sebagai token warna di `:root` serta memadukannya dengan font serif editorial untuk judul.
