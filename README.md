# Ringkes

*Sebelumnya bernama Kotak Alat.*

Kumpulan alat kecil untuk kerja harian yang berjalan sepenuhnya di browser. File tidak pernah diunggah ke server.

## Isi

| Kategori | Alat |
|---|---|
| **Gambar** (13) | Kompres, Konversi, Ubah Ukuran, Potong, Putar & Balik, Filter & Penyesuaian, Watermark, Info & EXIF, Hapus Metadata, Hapus Latar Polos, Ambil Palet Warna, Foto Profil, Ubah Banyak Gambar |
| **Data** (16) | CSV Viewer, CSV Analyzer, CSV Hapus Duplikat, CSV ke JSON, JSON ke CSV, Ganti Pemisah CSV, CSV ke SQL, JSON Formatter, JSON Validator, JSON Minifier, JSON Urutkan Key, JSON Flatten, JSON Unflatten, JSON ke TypeScript, Kalkulator Statistik, Generator Data Dummy |
| **PDF** (15) | Kompres PDF, PDF ke PowerPoint, Gabung, Pisah, Ambil Halaman, Hapus Halaman, Putar, Atur Urutan, Gambar ke PDF, Nomor Halaman, Watermark, Tanda Tangan PDF, PDF ke Gambar, PDF ke Teks, Info & Metadata |
| **Teks** (6) | Hitung Kata, Ubah Huruf, Hapus Baris Duplikat, Urutkan Baris, Cari & Ganti, Slug URL |
| **Design** (17) | Color Picker, Palette Generator, Gradient Generator, Shadow Generator, Border Radius, Contrast Checker, Type Scale, Font Pairing, Text Shadow, Glassmorphism, CSS Blob, CSS clamp(), px ⇄ rem, Placeholder Image, Aspect Ratio, Lorem Ipsum, SVG ke PNG |
| **Utilitas** (3) | Generator Password, Kalkulator Persen, Selisih Tanggal |

Fitur lain: kotak "jatuhkan file" di beranda yang menyarankan alat yang cocok, pencarian (Ctrl K), Favorit dan Terakhir dibuka (disimpan di browser), serta tema terang dan gelap.

## Menjalankan

Semuanya ada di satu file, `index.html`. Tidak ada proses build.

- **Lokal:** buka `index.html` di browser.
- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root.

Library dimuat saat alat yang membutuhkannya pertama kali dibuka, dari cdnjs atau jsDelivr; kalau satu CDN gagal atau diblokir, aplikasi otomatis mencoba CDN cadangan (jsDelivr atau unpkg):

- [pdf-lib](https://pdf-lib.js.org/) 1.17.1 — mengolah PDF (gabung, pisah, tanda tangan, dll.)
- [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 — pratinjau halaman, PDF ke gambar, PDF ke teks
- [JSZip](https://stuk.github.io/jszip/) 3.10.1 — unduh banyak file sekaligus
- [PptxGenJS](https://gitbrent.github.io/PptxGenJS/) 3.12.0 — membuat file PowerPoint (PDF ke PowerPoint)

## Struktur kode

Di dalam `index.html`:

- `T` — daftar alat teks/data. Tiap alat punya `id`, kategori `c`, nama `n`, deskripsi `d`, opsi `o`, contoh input `s`, dan fungsi `r(input, opsi)`.
- `IMGT` — daftar alat gambar, dengan `r(gambar, opsi)` yang mengembalikan `{canvas, type, q}`, `{blob}`, atau `{html, text}`.
- `DT` — daftar alat desain; memakai mesin alat teks (`tool()`), bisa mengembalikan `{html, text, file}`.
- `P` — daftar alat PDF, dengan `r(files, opsi, progress)` yang mengembalikan `{files}` atau `{text}`.
- `tool()`, `imgTool()`, `pdfTool()`, `signTool()` — tampilan halaman alat.
- `home()`, `cat()`, `saved()`, `search()` — tampilan beranda, kategori, favorit/terakhir, dan pencarian.

Untuk menambah alat teks atau data, tambahkan satu objek ke `T` (dan ikon di `TI`).

## Catatan

Tanda Tangan PDF menempelkan tanda tangan **visual** (gambar), bukan tanda tangan elektronik tersertifikasi.

Riwayat perubahan ada di [CHANGELOG.md](CHANGELOG.md).
