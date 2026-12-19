# Kertas & Karya â€” Landing Page & Design System (Pertemuan 6)

Mockup landing page responsif untuk toko alat tulis kreatif fiktif **Kertas & Karya**. Tugas ini menerapkan hierarki visual, simple design system (palet warna, tipografi, skala spacing), komponen konsisten, dan formulir konsultasi sederhana. File tugas berada di folder `pertemuan 6`.

## Menjalankan

Buka `index.html` di browser dengan koneksi internet agar font Sora dan DM Sans dari Google Fonts dapat dimuat (font sistem menjadi fallback). CSS berada di `style.css`; tidak diperlukan instalasi atau build tool.

## Fitur sesuai tugas

- Navigasi sticky dan hero yang menonjolkan nama toko, pesan utama, serta ajakan menjelajahi koleksi.
- Tiga kartu koleksi: jurnal harian, peralatan sketsa, dan lokakarya kreatif.
- Bagian tentang yang memperkenalkan kurasi produk dari ilustrator lokal.
- Form konsultasi dengan input nama, email, dan pesan proyek lengkap dengan label eksplisit (`for`/`id`) serta validasi bawaan HTML (`required`, `type="email"`).
- Token warna dan spacing didefinisikan di `:root` pada `style.css` agar konsisten dan mudah digunakan ulang.
- Indikator fokus `:focus-visible` pada semua tautan dan kontrol form, serta dukungan `prefers-reduced-motion`.
- Footer sederhana dengan identitas warna utama.

### Ringkasan Design System

| Elemen | Aturan |
| --- | --- |
| Warna utama | Ungu `#7156a5` untuk aksi dan penekanan; ungu gelap `#563d86` saat hover. |
| Warna pendukung | Emas `#e2a35a` sebagai aksen; latar `#fbf9fd`; teks utama `#2d2839`; teks sekunder `#716a83`. |
| Tipografi | Sora untuk heading dan identitas; DM Sans untuk teks isi. |
| Spacing | Token `--space-1` sampai `--space-6` dengan kelipatan 8px (8, 16, 24, 32, 48, 64px). |
| Button | Tombol kapsul (`border-radius: 25px`) dengan latar ungu dan efek angkat saat hover. |
| Card | Kartu putih dengan border halus, bayangan `0 4px 8px rgba(0, 0, 0, 0.1)`, dan elevasi saat hover. |

## Tampilan responsif dan pemeriksaan

Ukuran heading besar, kontras warna, ruang kosong, dan posisi tombol utama mengarahkan alur baca dari hero ke koleksi, tentang, lalu konsultasi. Pada lebar di bawah 768px (`@media (max-width: 767px)`), hero dan area kontak ditumpuk serta kartu koleksi menjadi satu kolom. Breakpoint tambahan `@media (max-width: 420px)` menjaga navigasi dan footer tetap muat di layar sempit. Diperiksa pada laptop 1365px dan HP 390px di browser Chrome.

### Bukti tampilan

**Desktop (1365px)**

![Tampilan desktop Kertas dan Karya](images/screenshot-desktop.png)

**Mobile (390px)**

![Tampilan mobile Kertas dan Karya](images/screenshot-mobile.png)

## Perubahan, masalah, dan solusi

- **Perubahan:** membangun identitas baru toko alat tulis kreatif Kertas & Karya dengan design tokens warna/spacing dan menambahkan form konsultasi proyek.
- **Masalah:** menjaga konsistensi warna, jarak, dan ukuran antarbagian ketika menambahkan komponen form baru.
- **Solusi:** memusatkan warna dan skala jarak kelipatan 8px di `:root` serta menerapkan Grid dan Flexbox yang konsisten pada kartu dan formulir.
- **Masalah:** halaman statis belum memiliki backend untuk memproses pesan form.
- **Solusi:** mengarahkan form ke `mailto:halo@kertasdankarya.id` dan menyertakan catatan bahwa pengiriman akan membuka aplikasi email di perangkat pengguna.
