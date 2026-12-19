# Arunika Studio â€” Landing Page Studio Kreatif (Pertemuan 4)

Landing page sederhana untuk studi kasus **Arunika Studio**, studio kreatif fiktif yang membantu bisnis membangun brand dan pengalaman digital. Halaman terdiri dari header dan navigasi sticky, hero dengan ilustrasi CSS, tiga kartu layanan, serta footer. Seluruh styling ditulis terpisah di `style.css`.

## Menjalankan

Buka `index.html` di browser. Tidak diperlukan instalasi atau build tool.

## Fitur sesuai tugas

- External CSS: `index.html` memuat `style.css` melalui elemen `<link>`.
- Box model global dengan `box-sizing: border-box`, serta pengaturan padding, border, dan margin pada setiap komponen.
- Class reusable (`.container`, `.button`, `.card`, `.eyebrow`) dan ID (`#beranda`, `#layanan`) untuk target navigasi.
- Elemen semantik (`header`, `nav`, `main`, `section`, `article`, `footer`) dengan Flexbox untuk header/footer dan CSS Grid untuk hero serta kartu layanan.
- Header sticky (`position: sticky`, `top: 0`, `z-index: 1000`) dengan latar semi-transparan dan efek blur.
- Kartu layanan putih dengan bayangan `0 4px 8px rgba(0, 0, 0, 0.1)` dan efek hover mengangkat kartu.
- Tombol berbentuk kapsul (`border-radius: 25px`) dengan perubahan warna hijau `#2e7d32` saat hover.
- Footer dengan latar `#366da3`, teks 14px, garis atas `2px solid #ffffff33`, dan padding 20px.
- Aturan `prefers-reduced-motion` untuk mengurangi animasi bagi pengguna yang membutuhkannya.

## Tampilan responsif dan pemeriksaan

Layout menerapkan media query `@media (max-width: 767px)` yang menumpuk bagian hero dan mengubah tiga kartu layanan menjadi satu kolom agar nyaman dibaca pada layar ponsel. Diperiksa pada laptop 1365px dan HP 390px di browser Chrome.

### Bukti tampilan

**Desktop (1365px)**

![Tampilan desktop Arunika Studio](images/screenshot-desktop.png)

**Mobile (390px)**

![Tampilan mobile Arunika Studio](images/screenshot-mobile.png)

## Perubahan, masalah, dan solusi

- **Perubahan:** membangun landing page Arunika Studio dari awal dengan header sticky, ilustrasi hero berbasis CSS, tiga kartu layanan, dan footer.
- **Masalah:** tiga kartu layanan yang berjajar horizontal terasa sempit dan sulit dibaca pada layar ponsel.
- **Solusi:** menggunakan CSS Grid tiga kolom pada layar lebar dan beralih menjadi satu kolom pada breakpoint di bawah 768px (`@media (max-width: 767px)`).
- **Masalah:** aturan tampilan yang bercampur di HTML akan sulit dipelihara saat halaman berkembang.
- **Solusi:** memisahkan seluruh aturan styling ke satu file `style.css` eksternal dan memakai class reusable serta variabel warna di `:root`.
