# Rona Fest â€” Registrasi Festival Musik & Seni (Pertemuan 7)

Landing page dan formulir registrasi responsif untuk **Rona Fest**, festival musik dan seni fiktif di Yogyakarta. Identitas visual memakai magenta `#b83e68`, latar `#fcf7fa`, dan aksen kuning `#eeb84e` dengan tipografi Space Grotesk dan DM Sans. File tugas berada di folder `pertemuan 7`.

## Menjalankan

Buka `index.html` langsung di browser dengan koneksi internet agar font Space Grotesk dan DM Sans dari Google Fonts dapat dimuat (font sistem menjadi fallback). Tidak diperlukan instalasi atau build tool.

## Fitur sesuai tugas

- Form registrasi lengkap dengan input teks, email, nomor telepon, radio kehadiran, select paket peserta, kelompok checkbox sesi acara, textarea catatan, unggah file portofolio, dan checkbox persetujuan.
- Validasi browser menggunakan atribut HTML (`required`, `type`, `pattern`, `minlength`, `maxlength`, `accept`) dan Constraint Validation API (`setCustomValidity`) melalui JavaScript.
- Label terhubung ke kontrol lewat pasangan `for`/`id`, `fieldset`/`legend` mengelompokkan radio dan checkbox, serta area status `aria-live="polite"` untuk pesan validasi.
- Tombol **Kirim pendaftaran** memeriksa validitas seluruh field dan memfokuskan field tidak valid pertama; tombol **Kosongkan form** bertipe `reset`.
- Endpoint `action="/api/pendaftaran-event"` (`method="post"`) hanya placeholder backend sehingga pengiriman jaringan dicegah dan ditandai sebagai demo front-end.

### Ringkasan test case validasi

| Field | Input uji | Hasil yang diharapkan | Hasil aktual |
| --- | --- | --- | --- |
| Nama lengkap | Dikosongkan | Submit diblokir; pesan nama wajib muncul. | Lulus |
| Email | `aulia@` | Submit diblokir; format email ditolak. | Lulus |
| Nomor telepon | `12345abc` | Submit diblokir; pola nomor Indonesia ditolak. | Lulus |
| Cara mengikuti | Tidak memilih radio | Submit diblokir; diminta memilih kehadiran. | Lulus |
| Sesi acara | Tidak memilih checkbox | Submit diblokir; minimal satu sesi wajib dipilih. | Lulus |

## Tampilan responsif dan pemeriksaan

Layout memakai Flexbox dan CSS Grid dengan breakpoint `@media (max-width: 850px)`, `@media (max-width: 680px)`, dan `@media (max-width: 390px)` sehingga kolom form dan kartu pilihan menumpuk rapi di layar kecil. Indikator fokus dan pesan error inline memudahkan navigasi keyboard maupun teknologi bantu. Diperiksa pada laptop 1365px dan HP 390px di browser Chrome.

### Bukti tampilan

**Desktop (1365px)**

![Tampilan desktop Rona Fest](images/screenshot-desktop.png)

**Mobile (390px)**

![Tampilan mobile Rona Fest](images/screenshot-mobile.png)

## Perubahan, masalah, dan solusi

- **Perubahan:** membangun landing page festival dan formulir tiket dengan beragam jenis kontrol input serta validasi sisi browser.
- **Masalah:** validasi bawaan HTML tidak dapat memvalidasi aturan â€œminimal satu checkbox dalam kelompokâ€ maupun membatasi jenis dan ukuran file lampiran.
- **Solusi:** menambahkan JavaScript dengan `setCustomValidity` untuk memeriksa minimal satu sesi yang dicentang serta tipe (PDF/JPG/PNG) dan ukuran maksimum file 2 MB.
- **Masalah:** validasi di browser saja dapat dilewati dan belum ada backend untuk menyimpan data atau file unggahan.
- **Solusi:** menahan pengiriman dengan `event.preventDefault()`, menampilkan pemberitahuan bahwa ini demo front-end, dan mendokumentasikan validasi wajib di server (pemeriksaan ulang field, isi file sebenarnya, nama file aman, area penyimpanan non-eksekusi, perlindungan CSRF, dan HTTPS).
