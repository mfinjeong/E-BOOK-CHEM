# E-Book Koloid — 3D Flipbook Reader

Aplikasi web pembaca buku digital (*e-book*) 3D interaktif untuk modul **Kimia Fisika: Sistem Dispersi dan Kinetika Koloid**. Dibangun sebagai aplikasi *client-side* mandiri tanpa *bundler* atau *backend*, sehingga dapat langsung dibuka melalui peramban.

## Fitur Utama

- **Simulasi Pembalikan Halaman 3D:** Menggunakan `StPageFlip` dengan tampilan bentang dua halaman (*two-page spread*), efek bayangan lipatan tengah (*spine shadow*), serta sampul depan dan belakang keras (*hard cover*).
- **Tema Visual FMIPA & Alam:** Palet warna hijau hutan dan *teal* (`#0f1a14`, `#0d9488`), latar pola jaringan molekul SVG, serta tata letak penuh (`100vh`) bebas distraksi.
- **Auto-Pagination Dinamis:** Memecah konten Markdown ke halaman berukuran rasio A4 (`1 : 1.414`) berdasarkan pengukuran tinggi elemen DOM secara langsung, termasuk pemecahan tabel per baris agar konten tidak terpotong di batas bawah halaman.
- **Notasi Ilmiah & Kimia:** Mendukung rendering rumus matematika dan kimia inline (`$...$`) maupun display (`$$...$$`) menggunakan KaTeX.
- **Kontrol Pembaca:** Pengaturan ukuran huruf (`13px` – `18px`) dengan kalkulasi ulang paginasi otomatis, navigasi halaman sebelumnya/selanjutnya, serta mode layar penuh (*fullscreen*).

## Struktur Berkas

- `index.html` — Berkas utama aplikasi (HTML, CSS, skrip logika, serta konten materi modul yang tertanam langsung).
- `cover-web.jpg` — Gambar sampul depan modul berukuran teroptimasi untuk web.
- `cover.png` — Gambar sampul depan resolusi tinggi hasil konversi dari PDF.

## Tumpukan Teknologi (CDN)

Seluruh pustaka dimuat langsung melalui CDN tanpa proses kompilasi:

- **Alpine.js** (`v3.14.8`) — Manajemen *state* reaktif UI dan kontrol pembaca.
- **Marked.js** (`v12.0.2`) — Parser Markdown (termasuk tabel GFM) menjadi HTML.
- **KaTeX** (`v0.16.11`) + *auto-render* — Rendering notasi ilmiah dan persamaan kimia.
- **StPageFlip / page-flip** (`v2.0.7`) — Mesin fisika pembalikan halaman 3D.
- **Google Fonts** — *Inter*, *Source Sans 3*, dan *Merriweather*.

## Cara Menjalankan

1. Pastikan perangkat terhubung ke internet (untuk memuat aset pustaka CDN dan font).
2. Buka berkas `index.html` langsung di peramban modern (Chrome, Firefox, Edge, atau Safari).
3. Gunakan klik/seret pada sudut halaman atau tombol navigasi di bagian bawah untuk membalik halaman.
# E-BOOK-CHEM
