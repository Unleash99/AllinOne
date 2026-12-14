# Riwayat perubahan

## v0.12.0 — 2026-12-15
- **PDF ke PowerPoint kini bisa diedit.** Mode baru "Bisa diedit" (bawaan): setiap baris teks menjadi kotak teks PowerPoint asli di posisi yang sama, dengan ukuran huruf, tebal/miring, jenis huruf, dan warna mengikuti PDF. Gambar, garis, dan warna latar menjadi satu gambar di belakang teks.
- Mode lama tetap ada sebagai "Tampilan persis" (setiap halaman jadi gambar).
- Halaman tanpa teks (hasil scan) otomatis dijadikan gambar.

## v0.11.1 — 2026-12-15
- Perbaikan: PDF ke PowerPoint gagal dengan pesan "Gagal memuat komponen PDF" karena alamat library PowerPoint di cdnjs tidak ada. Library kini dimuat dari jsDelivr.
- Setiap library punya CDN cadangan: kalau cdnjs gagal atau diblokir, aplikasi otomatis mencoba jsDelivr (atau unpkg).
- Pesan galat kini menyebut komponen mana yang gagal dimuat.

## v0.11.0 — 2026-12-15
- Alat baru: **PDF ke PowerPoint**. Setiap halaman PDF menjadi satu slide PPTX dengan ukuran halaman yang sama; teks halaman bisa ikut masuk ke catatan pembicara. Pilihan kualitas gambar dan rentang halaman.

## v0.10.0 — 2026-12-10
- Nama aplikasi diganti dari **Kotak Alat** menjadi **Ringkes**.
- Logo baru "Laci" (lemari kecil dengan dua laci) di sidebar, plus favicon.
- Favorit dan riwayat yang tersimpan di browser tetap terbawa.

## v0.9.0 — 2026-12-10
- Kategori baru **Design** (17 alat): Color Picker (HEX, RGB, HSL, HSV, OKLCH, CMYK), Palette Generator, Gradient Generator, Shadow Generator, Border Radius, Contrast Checker (WCAG 2), Type Scale, Font Pairing, Text Shadow, Glassmorphism, CSS Blob, CSS clamp(), px ⇄ rem, Placeholder Image (PNG/JPG/WEBP), Aspect Ratio, Lorem Ipsum, SVG ke PNG.
- Opsi slider dan pemilih warna untuk alat teks; tombol "Buat ulang" hanya di alat yang acak.
- Kotak "jatuhkan file" di beranda mengenali file SVG.
- Teks beranda menyebut kategori Gambar dan Design.

## v0.8.0 — 2026-12-10
- Alat baru: **Kompres PDF** dengan tiga tingkat — Sedang dan Kuat (gambar di dalam PDF dikompres ulang, teks tetap bisa dipilih) serta Maksimal (halaman diubah jadi gambar, untuk hasil scan). Bisa beberapa file sekaligus.
- Perbaikan: error di halaman Tanda Tangan PDF setelah pindah ke halaman lain.

## v0.7.0 — 2026-12-10
- Kategori baru **Gambar** (13 alat): Kompres, Konversi (PNG/JPG/WEBP), Ubah Ukuran, Potong (kotak seret + rasio), Putar & Balik, Filter & Penyesuaian, Watermark, Info & EXIF (termasuk peringatan lokasi GPS), Hapus Metadata (JPEG tanpa kompresi ulang), Hapus Latar Polos, Ambil Palet Warna, Foto Profil, Ubah Banyak Gambar (ZIP).
- Pratinjau asli dan hasil berdampingan, dengan ukuran file dan persentase perubahan.
- Kotak "jatuhkan file" di beranda kini menyarankan alat gambar.

## v0.6.1 — 2026-12-10
- Tombol unduh tetap berfungsi saat situs dijalankan di luar Claude (mis. GitHub Pages).

## v0.6.0 — 2026-12-10
- Tampilan baru: sidebar kategori, bilah atas dengan pencarian Ctrl K, dan penanda "Lokal".
- Beranda: hero dengan kotak "jatuhkan file" yang menyarankan alat yang cocok; Aksi cepat; Terakhir dibuka; Favorit; bagian per kategori dengan kartu unggulan.
- Tombol "Jadikan favorit" di setiap halaman alat.
- Warna per kategori, latar krem hangat, font Inter Tight dan Inter.

## v0.5.0 — 2026-12-10
- Tanda Tangan PDF: titik di pojok untuk mengubah ukuran tanda tangan langsung di halaman.

## v0.4.0 — 2026-12-10
- Alat baru: Tanda Tangan PDF (gambar, ketik, atau unggah; seret ke posisi; satu halaman atau semua halaman; keterangan dan tanggal opsional).

## v0.3.0 — 2026-12-10
- Kategori PDF ditambahkan (12 alat): gabung, pisah, ambil, hapus, putar, atur urutan, gambar ke PDF, nomor halaman, watermark, PDF ke gambar, PDF ke teks, info & metadata.
- Kategori Developer dihapus.
- Tombol Unduh di alat teks dan data.

## v0.1.0 — 2026-12-10
- Versi pertama: kategori Data, Teks, Developer, dan Utilitas.
