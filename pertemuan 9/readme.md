# Dashboard Akademik â€” Institut Nusa Cendekia (Pertemuan 9)

Dashboard responsif untuk memantau capaian mahasiswa pada institusi pendidikan fiktif **Institut Nusa Cendekia**. Halaman dibangun menggunakan **Bootstrap 5.3.3** melalui CDN dan penyesuaian visual di `style.css`, berisi empat kartu statistik, tabel sepuluh data mahasiswa, badge status akademik, serta dua modal interaktif.

## Menjalankan

Buka `index.html` di browser dengan koneksi internet agar Bootstrap 5.3.3 CSS dan JavaScript bundle dari jsDelivr CDN dapat dimuat. `style.css` dipanggil setelah CSS Bootstrap untuk menyesuaikan tampilan dashboard.

## Fitur sesuai tugas

- Grid kartu statistik responsif (`row g-3` dengan `col-12 col-md-6 col-lg-3`): 1 kolom di HP, 2 kolom di tablet, dan 4 kolom di laptop.
- Empat indikator utama: Total mahasiswa, Mahasiswa aktif, Rata-rata IPK, dan Perlu bimbingan.
- Tabel sepuluh mahasiswa fiktif di dalam wrapper `.table-responsive` menggunakan `table`, `table-striped`, `table-hover`, dan `align-middle`.
- Badge status akademik (`Aktif`, `Bimbingan`, `Cuti`) dan tombol **Detail** yang membuka modal `#studentModal` berisi NIM, program studi, IPK, SKS, dan status dari baris terpilih.
- Tombol **Panduan status** yang membuka modal `#guideModal` sebagai keterangan arti setiap badge status.
- Utility classes Bootstrap seperti `bg-primary`, `text-white`, `text-white-50`, `py-4`, `mb-4`, `shadow-sm`, `d-flex`, `gap-3`, `text-uppercase`, dan `fw-semibold`.

## Tampilan responsif dan pemeriksaan

Dashboard diperiksa pada HP 390px, tablet 820px, dan laptop 1365px di browser Chrome. Kartu statistik berubah dari 1 menjadi 2 lalu 4 kolom sesuai breakpoint Bootstrap (`col-12`, `col-md-6`, `col-lg-3`). Tabel tetap berada di dalam area scroll horizontal `.table-responsive` tanpa menyebabkan halaman melebar.

### Bukti tampilan

**Laptop (1365px)**

![Tampilan laptop Dashboard Akademik](images/screenshot-laptop.png)

| Tablet (820px) | HP (390px) |
| --- | --- |
| ![Tampilan tablet Dashboard Akademik](images/screenshot-tablet.png) | ![Tampilan HP Dashboard Akademik](images/screenshot-hp.png) |

## Perubahan, masalah, dan solusi

- **Perubahan:** membangun dashboard akademik baru dengan Bootstrap 5 berisi empat indikator, tabel sepuluh mahasiswa fiktif, serta modal profil dan panduan status.
- **Masalah:** tabel dengan delapan kolom tidak nyaman dibaca pada layar ponsel dan berisiko mendorong lebar halaman.
- **Solusi:** membungkus tabel dengan `.table-responsive` dan menjaga lebar minimum kolom agar isi tetap terbaca melalui geser horizontal.
- **Masalah:** kartu statistik yang ditata empat kolom akan terlalu sempit pada layar kecil.
- **Solusi:** menggunakan kombinasi breakpoint Bootstrap `col-12 col-md-6 col-lg-3` sehingga jumlah kolom menyesuaikan ukuran layar secara bertahap.
