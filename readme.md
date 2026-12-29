# Portofolio Pribadi — nafcorp

- Nama  : Nafis Raditya Putra Riandi
- NIM   : 263040002
- Kelas : TIF A
- Live  : https://nnafraa.github.io/itw2026_project1_263040002/

## Deskripsi
Website portofolio statis pribadi (single page) yang menampilkan profil singkat, bidang keahlian di jaringan komputer dan pengembangan web, daftar sertifikasi, tiga karya pilihan, serta formulir kontak. Dibangun menggunakan HTML5 semantik dan CSS3 murni tanpa JavaScript maupun framework CSS.

## Desain
- Palet warna : Monokrom (`#fafafa` latar terang, `#ffffff` permukaan kartu, `#09090b` teks utama & section kontak). Dipilih untuk menjaga keterbacaan teks, kontras yang tinggi, dan kesan bersih sesuai fokus teknis jaringan serta sistem.
- Font        : Plus Jakarta Sans untuk teks isi agar mudah dibaca di layar kecil hingga desktop, Playfair Display (italic) sebagai aksen tipografi judul, dan JetBrains Mono untuk penomoran serta label teknis.

## Kredit aset
- Foto profil dan dokumentasi proyek (`profile.jpg`, `unpascend.png`, `ayampetelur.png`, `vlann.jpeg`, `dashcend.png`, `dalamkandang.png`, `vlan2.png`) merupakan dokumentasi pribadi.
- Font diambil dari Google Fonts (https://fonts.google.com).

## AI Log
| Tanggal | Tool | Untuk apa | Yang saya ambil |
|------------|--------|--------------------------------------------------|--------------------------------------------------------|
| 2026-12-12 | Gemini | Adaptasi struktur portofolio PHP ke HTML statis | Penjelasan pemisahan tag semantik `header`, `main`, `section`, dan `footer` tanpa `include` PHP |
| 2026-12-14 | Gemini | Merapikan copywriting profil & deskripsi project | Ide kalimat pembuka di hero dan bio bagian Tentang Saya, saya sesuaikan lagi |
| 2026-12-16 | Gemini | Mengatur foto profil & grid responsif di mobile | Snippet `object-fit: cover` agar foto tidak gepeng dan perbaikan media query 768px |
| 2026-12-18 | Gemini | Membuat menu hamburger & detail project tanpa JS | Penjelasan cara kerja checkbox `:checked` dengan transisi `max-height` dan `:target` untuk modal |
| 2026-12-20 | Gemini | Menerapkan dark mode & reduced motion dengan CSS | Struktur `@media (prefers-color-scheme: dark)` memakai variabel `:root` |
| 2026-12-22 | Gemini | Review akhir kebersihan kode & kesesuaian tugas | Saran menyatukan file CSS ke `css/style.css`, hapus `style` inline, dan tambah `autocomplete` pada form |
| 2026-12-29 | Claude | Penjelasan kode dan tambah link | Snippet tag <a> dan CSS margin |

## Bonus yang diklaim
- Dark mode: `css/style.css`, baris 46–73 (`@media (prefers-color-scheme: dark)` dengan CSS Variables)
- Komponen CSS-only: `css/style.css`, baris 344–384 (filter kategori project dengan radio button) dan baris 669–749 (modal detail proyek dengan `:target`)
- Reduced motion: `css/style.css`, baris 776–792 (`@media (prefers-reduced-motion: reduce)`)