# Profil Mahasiswa â€” Navigasi, Gambar & External CSS (Pertemuan 2)

Halaman web profil mahasiswa yang mengembangkan halaman sebelumnya dengan menambahkan elemen semantik (`<header>`, `<nav>`, `<section>`), foto profil, daftar keahlian, tautan internal/eksternal, serta aturan tampilan dasar di file CSS terpisah. File tugas berada di folder `PERTEMUAN 2`.

## Menjalankan

Buka `index.html` langsung di browser. CSS disimpan di `css/style.css` dan gambar profil berada di `image/pa.jpg`, sehingga struktur folder harus tetap utuh agar gaya dan gambar termuat dengan benar. Tidak diperlukan instalasi atau build tool.

## Fitur sesuai tugas

- Struktur halaman memakai elemen semantik `<header>`, `<nav>`, dan `<section>` dengan ID `#beranda`, `#profil`, `#keahlian`, dan `#kontak`.
- Navigasi anchor internal untuk berpindah antarbagian dan tautan **Kembali ke atas** menuju `#beranda`.
- Foto profil dimuat dari `image/pa.jpg` dengan atribut `src`, `alt`, `width`, dan `title`, serta sudut membulat `border-radius: 10px`.
- Daftar keahlian menggunakan `<ul>` dengan class `.daftar-keahlian` dan jarak baris `line-height: 1.8`.
- Tautan kontak dan tautan eksternal ke W3C (`target="_blank"` dengan atribut `title`).
- External CSS di `css/style.css` yang mengatur font, margin, warna `h1` (`darkblue`) dan `h2` (`darkgreen`), serta efek hover underline pada tautan.

## Tampilan responsif dan pemeriksaan

Halaman diperiksa di browser Chrome pada ukuran desktop untuk memastikan file `css/style.css` dan `image/pa.jpg` termuat, warna heading tampil sesuai aturan, dan navigasi anchor terhubung ke tiap bagian. Konten teks dan daftar mengalir mengikuti lebar viewport.

### Bukti tampilan

![Tampilan halaman Pertemuan 2](images/screenshot-desktop.png)

## Perubahan, masalah, dan solusi

- **Perubahan:** menambahkan navigasi internal, gambar lokal, daftar keahlian, tautan eksternal W3C, dan memisahkan styling ke `css/style.css`.
- **Masalah:** gambar tidak tampil apabila path file relatif tidak sesuai dengan struktur folder.
- **Solusi:** menempatkan gambar di folder `image/pa.jpg` dan memanggilnya dengan path relatif yang sesuai, serta menyertakan atribut `alt` sebagai teks alternatif.
- **Masalah:** pada markup saat ini terdapat tag penutup `</body></html>` yang muncul lebih awal setelah bagian `#profil`, serta tautan email belum memakai awalan `mailto:` dan alamat pada atribut `href` berbeda dengan teks yang ditampilkan.
- **Solusi:** browser modern tetap merender bagian berikutnya sebagai fallback, tetapi untuk perbaikan selanjutnya penutup `</body></html>` perlu disisakan di akhir dokumen saja dan atribut `href` email sebaiknya disesuaikan menggunakan format `mailto:`.
