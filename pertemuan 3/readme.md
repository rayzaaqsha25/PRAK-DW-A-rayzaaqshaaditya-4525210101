# Profil Mahasiswa â€” CSS Inline & Format Warna (Pertemuan 3)

Modifikasi halaman profil mahasiswa menggunakan **CSS Inline** langsung pada atribut `style` di dalam HTML tanpa file CSS terpisah. Folder `pertemuan 3` menyimpan versi sebelum perubahan (`index.html`), versi sesudah perubahan (`index2.html`), gambar profil (`foto.jpg`), serta screenshot kode (`index.jpg` dan `index2.jpg`).

## Menjalankan

Buka `index.html` (sebelum) dan `index2.html` (sesudah) langsung di browser. Pastikan `foto.jpg` tetap berada satu folder dengan kedua file HTML agar gambar profil dapat tampil. Tidak diperlukan instalasi atau build tool.

## Fitur sesuai tugas

- Seluruh styling ditulis menggunakan atribut `style` langsung pada elemen HTML tanpa file CSS eksternal.
- Properti CSS inline pada `index2.html` (`font-family`, `background-color`, `margin`, `line-height`, `color`, `font-size`, `text-align`, `border`, `padding`), serta properti tambahan pada `index.html` (`font-weight` dan `border-radius`).
- Penerapan 5 format warna berbeda pada `index2.html`: Name, HEX, RGB, RGBA, dan HSL.
- Perbaikan ejaan (`Progam Studi` â†’ `Program Studi`, `Publick Speaking` â†’ `Public Speaking`), penghapusan tanda kutip nyasar setelah `</h1>`, serta perubahan `lang="en"` menjadi `lang="id"`.

### Format warna yang digunakan (`index2.html`)

| Format | Contoh | Digunakan pada |
| --- | --- | --- |
| Name | `blue`, `white` | Garis `<hr>`, judul "Tentang Saya", paragraf terakhir |
| HEX | `#0000ff`, `#f0f6ff`, `#444` | Judul, background halaman, teks |
| RGB | `rgb(68, 68, 68)` | Teks Program Studi |
| RGBA | `rgba(0, 0, 255, 0.1)` | Background foto dan bagian "Tentang Saya" |
| HSL | `hsl(240, 100%, 50%)` | Judul "Data Pribadi" |

## Tampilan responsif dan pemeriksaan

Perbandingan hasil render `index.html` (sebelum) dan `index2.html` (sesudah) diperiksa di browser Chrome untuk memastikan seluruh format warna terbaca valid, kontras judul dan isi lebih nyaman dibaca, serta `foto.jpg` tampil dengan bingkai dan padding sesuai aturan inline CSS.

### Bukti tampilan

| Sebelum (`index.html`) | Sesudah (`index2.html`) |
| --- | --- |
| ![Hasil sebelum perubahan](images/screenshot-sebelum.png) | ![Hasil sesudah perubahan](images/screenshot-sesudah.png) |

| Kode sebelum (`index.jpg`) | Kode sesudah (`index2.jpg`) |
| --- | --- |
| ![Screenshot kode sebelum](images/index.jpg) | ![Screenshot kode sesudah](images/index2.jpg) |

## Perubahan, masalah, dan solusi

- **Perubahan:** mengganti latar halaman dari `#f8f8ff` ke `#f0f6ff`, memberi gaya `<hr>` menjadi `2px solid blue`, menambah padding dan latar transparan pada foto serta bagian "Tentang Saya", mengubah warna teks isi ke abu-abu gelap (`#444` dan `rgb(68, 68, 68)`), memakai HSL pada judul "Data Pribadi", dan mengganti latar paragraf terakhir menjadi putih.
- **Masalah:** seluruh teks pada `index.html` berwarna biru `#0000ff` sehingga kurang nyaman dibaca dan tidak ada pembeda jelas antara judul dan isi, serta terdapat tanda kutip `"` yang tampil setelah `</h1>` dan beberapa salah ketik.
- **Solusi:** membedakan warna judul (biru) dengan warna isi (abu-abu gelap), menghapus tanda kutip yang salah ketik, dan memperbaiki ejaan teks.
- **Masalah:** penulisan nilai warna ganda atau kekurangan titik koma pada atribut `style` membuat properti CSS setelahnya gagal dibaca browser, dan `foto.jpg` tidak tampil bila beda folder.
- **Solusi:** memastikan setiap deklarasi memakai satu nilai valid yang diakhiri titik koma serta menempatkan `foto.jpg` satu folder dengan `index.html` dan `index2.html`.
