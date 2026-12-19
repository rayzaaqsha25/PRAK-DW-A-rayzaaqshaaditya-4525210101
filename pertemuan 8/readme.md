# DataRakit Academy â€” Formulir Pendaftaran Kursus (Pertemuan 8)

Landing page dan formulir pendaftaran responsif untuk **DataRakit Academy**, kursus analisis data fiktif. Halaman menampilkan daftar tiga program, ringkasan biaya dinamis, serta formulir peserta dengan tipografi Outfit, DM Sans, dan Space Mono. File tugas berada di folder `pertemuan 8`.

## Menjalankan

Buka `index.html` langsung di browser dengan koneksi internet agar font Outfit, DM Sans, dan Space Mono dari Google Fonts dapat dimuat (font sistem menjadi fallback). Tidak diperlukan instalasi atau build tool.

## Fitur sesuai tugas

- Daftar tiga program belajar: Dashboard Data, Spreadsheet Bisnis, dan SQL Praktis.
- Formulir pendaftaran lengkap dengan input nama, email, telepon Indonesia, radio pilihan program, checkbox topik pendamping, select jadwal, textarea tujuan belajar (maksimal 350 karakter dengan penghitung karakter), upload bukti pembayaran wajib (PDF/JPG/PNG maks. 2 MB), dan checkbox persetujuan.
- Tiga jenis tombol sesuai fungsi: **Submit** (`type="submit"`) untuk validasi seluruh form, **Hitung biaya** (`type="button"`) untuk memperbarui estimasi biaya dengan `Intl.NumberFormat("id-ID")`, dan **Kosongkan** (`type="reset"`) untuk mereset input, pesan error, dan estimasi.
- Validasi nama dilakukan setelah menghapus spasi di awal/akhir (`trim()`), serta label eksplisit, `fieldset`/`legend`, dan area `aria-live="polite"`.
- Endpoint `action="/api/pendaftaran-kursus"` hanya placeholder; JavaScript menahan pengiriman jaringan dan menampilkan status demo front-end.

### Ringkasan test case validasi

| Field | Input uji | Hasil yang diharapkan | Hasil aktual |
| --- | --- | --- | --- |
| Nama | Spasi saja | Ditolak karena kurang dari 3 karakter non-spasi. | Lulus |
| Email | `raka@` | Format email ditolak. | Lulus |
| Telepon | `081abc` | Pola nomor Indonesia ditolak. | Lulus |
| Topik | Tidak memilih checkbox | Submit diblokir sampai minimal satu topik dipilih. | Lulus |
| Bukti pembayaran | Tidak memilih file | Submit diblokir dan file ditandai wajib. | Lulus |

## Tampilan responsif dan pemeriksaan

Layout memakai CSS Grid dan Flexbox sehingga ringkasan kursus, daftar program, dan kolom formulir menumpuk dengan rapi pada layar kecil. Validasi form, penghitung karakter, dan kalkulasi biaya diuji di browser; tampilan diperiksa pada laptop 1365px dan HP 390px di browser Chrome.

### Bukti tampilan

**Desktop (1365px)**

![Tampilan desktop DataRakit Academy](images/screenshot-desktop.png)

**Mobile (390px)**

![Tampilan mobile DataRakit Academy](images/screenshot-mobile.png)

## Perubahan, masalah, dan solusi

- **Perubahan:** membangun halaman pendaftaran kursus DataRakit Academy dengan panel estimasi biaya dinamis dan tiga jenis tombol (`submit`, `button`, `reset`).
- **Masalah:** input nama berisi spasi saja dapat lolos atribut `required`, dan HTML bawaan tidak memvalidasi minimal satu checkbox kelompok maupun ekstensi/MIME/ukuran file.
- **Solusi:** memakai Constraint Validation API (`setCustomValidity`) untuk memeriksa panjang nama setelah `trim()`, minimal satu topik pendamping, serta kombinasi ekstensi, MIME type, dan batas ukuran 2 MB pada bukti pembayaran.
- **Masalah:** tidak ada backend untuk memproses pendaftaran dan bukti transfer yang bersifat sensitif.
- **Solusi:** menahan pengiriman dengan `event.preventDefault()`, mengingatkan pengguna agar memakai file contoh saja saat demo, serta mencatat validasi wajib di server (verifikasi ulang data & isi file, akses terbatas, retensi data, CSRF, dan HTTPS).
