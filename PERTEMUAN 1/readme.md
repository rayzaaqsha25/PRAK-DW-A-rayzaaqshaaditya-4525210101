# Profil Mahasiswa â€” HTML Dasar (Pertemuan 1)

Halaman web statis sederhana untuk menampilkan profil mahasiswa menggunakan **HTML dasar** tanpa CSS maupun JavaScript. Berisi informasi singkat mahasiswa, target belajar, contoh penggunaan karakter khusus HTML, dan keterangan hak cipta. File tugas berada di folder `PERTEMUAN 1`.

## Menjalankan

Buka `p1.html` langsung di browser. Tidak diperlukan instalasi, build tool, maupun koneksi internet.

## Fitur sesuai tugas

- Struktur dasar dokumen HTML (`<!DOCTYPE html>`, `<html lang="id">`, `<head>`, `<meta>`, `<title>`, dan `<body>`).
- Hierarki heading menggunakan `<h1>`, `<h2>`, dan `<h3>`.
- Paragraf dan penekanan teks menggunakan `<p>`, `<strong>`, `<em>`, dan `<b>`.
- Pemisahan baris dalam blok informasi singkat menggunakan `<br>`.
- Penggunaan karakter khusus (HTML entities) seperti `&lt;p&gt;`, `&lt;h1&gt;`, dan `&copy;`.
- Seluruh konten menggunakan elemen HTML murni tanpa styling CSS tambahan.

## Tampilan responsif dan pemeriksaan

Halaman menampilkan teks secara mengalir mengikuti lebar jendela browser sehingga tetap terbaca pada layar desktop maupun layar yang lebih kecil. Diperiksa di browser Chrome untuk memastikan seluruh heading, paragraf, pemisahan baris, dan simbol karakter khusus (`<p>`, `<h1>`, `Â©`) tampil dengan benar tanpa kesalahan markup.

### Bukti tampilan

![Tampilan halaman Pertemuan 1](images/screenshot-desktop.png)

## Perubahan, masalah, dan solusi

- **Perubahan:** membuat halaman `p1.html` berisi profil mahasiswa Teknik Informatika beserta contoh elemen teks dan karakter khusus HTML.
- **Masalah:** penulisan tag HTML seperti `<p>` dan `<h1>` secara langsung di dalam paragraf akan dibaca browser sebagai elemen HTML, bukan teks biasa.
- **Solusi:** mengganti tanda `<` dan `>` dengan HTML entities `&lt;` dan `&gt;`, serta menggunakan `&copy;` untuk menampilkan simbol hak cipta.
- **Masalah:** baris Program Studi, Semester, dan Kota tampil menyatu dalam satu baris jika hanya dipisahkan Enter di editor kode.
- **Solusi:** menambahkan tag `<br>` di akhir tiap baris agar informasi singkat tersusun rapi ke bawah.
