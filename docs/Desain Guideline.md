# Desain Guideline PanganBerbagi

## 1. Desain Overview

| Aspek | Keterangan |
|---|---|
| Nama Website | PanganBerbagi |
| Konsep Website | Platform digital yang menghubungkan penyedia makanan surplus dengan masyarakat umum dan penerima bantuan sosial. Mendukung SDG 2 (*Zero Hunger*) melalui akses pangan, serta SDG 12 (*Responsible Consumption and Production*) melalui pemanfaatan makanan berlebih yang masih layak konsumsi. |
| Tujuan Desain | Merancang website yang informatif dan mudah diakses agar pengguna dapat mencari, menyalurkan, dan memanfaatkan makanan surplus yang aman dan layak dikonsumsi. |
| Target Pengguna | Mitra donatur/vendor makanan; penerima manfaat sosial (panti, dapur umum, lembaga sosial); konsumen umum; relawan Rescue Heroes; administrator sistem. |

### Arah Desain

Antarmuka bersih, ramah pengguna, dan mudah dipahami oleh donatur, penerima, maupun relawan. Nuansa hijau dipadukan dengan tata letak modular per bagian dan informasi yang ringkas agar alur berbagi makanan terasa cepat dan meyakinkan.

| Aspek | Keterangan |
|---|---|
| Gaya Visual | Modern, bersih, dan hangat. Hijau sebagai warna utama, bagian gelap (*dark section*) untuk penekanan, latar terang agar nyaman dibaca, aksen oranye untuk diskon. |
| Suasana | Segar, peduli, tepercaya, dan penuh harapan. |
| Struktur Halaman | *Single page* (satu halaman landing) dengan navigasi anchor: Hero, Video Edukasi, Katalog, Peta Pangan, Cara Kerja, Salurkan Makanan, Relawan, Edukasi, Footer. |
| Hierarki | Judul tebal berukuran besar, label kecil (*eyebrow*) di atas judul, dan kartu informasi terpisah. |
| UX | Navigasi langsung ke tujuan; pencarian dan filter katalog; tiket QR; umpan balik melalui modal dan toast. |
| Responsivitas | Memakai grid Bootstrap agar rapi dari ponsel sampai desktop. Desain Figma dibuat pada lebar 1440 px. |

## 2. Desain Foundation

Nilai pada dokumen ini mengikuti website yang sudah dibangun (index.html dan style.css). Palet warna utama dan sebagian besar radius sama dengan Figma.

### 2.1 Color Palette

| Hex | Fungsi |
|---|---|
| #16A34A | Primary (--pb): tombol, tautan aktif, ikon, eyebrow |
| #0B3D2E | Dark (--pb-dark): bagian Salurkan, form relawan |
| #0F1F17 | Ink (--ink): teks utama |
| #F1F8F3 | Soft (--pb-soft): latar bagian, chip, tips |
| #D9F2E0 | Gradasi radial Hero (Figma memakai #DBF0E0 untuk placeholder peta) |
| #E3EEE7 | Border kartu |
| #66786D | Teks sekunder pada kartu statistik, fakta, dan resep |
| #F97316 | Pin Pos Pangan di peta |
| #EA580C | Teks lencana diskon |
| #12873D | Hover tombol utama |

Footer memakai gradasi #0B443C, #0E3C3C, #10313A, #0F2230 dengan aksen #10B981. Teks .text-muted, lencana "Terbuka", lencana "Mitos", dan pesan error memakai warna bawaan Bootstrap.

### 2.2 Typography

Font website: **Plus Jakarta Sans** (Google Fonts; bobot 400, 500, 700, 800). Ukuran di bawah berlaku pada layar desktop (1 rem = 16 px).

| Elemen | Ukuran | Bobot | Penggunaan |
|---|---|---|---|
| Display / H1 | 56 px, line-height 1.2 | 800 | Judul Hero |
| H2 | 32 px, line-height 1.2 | 700 | Judul setiap bagian |
| Angka statistik | 32 px | 800 | Kartu dampak di Hero |
| Lead | 20 px | 300\* | Paragraf Hero |
| H5 | 20 px | 700 / 500 | Judul form relawan dan Pos Pangan (700); judul langkah Cara Kerja (500) |
| H6 | 16 px | 700 / 500 | Judul kartu makanan dan misi (700); judul resep (500) |
| Body | 16 px, line-height 1.5 | 400 | Paragraf, label form, input |
| Navigasi | 16 px | 500 | Menu navbar |
| Tombol | 14 / 16 / 20 px | 700 | btn-sm / btn / btn-lg |
| Small | 14 px | 400 | Keterangan kartu |
| Eyebrow | 12,48 px, huruf kapital, spasi 0,08 em | 700 | Label di atas judul |
| Lencana / timer | 12 / 11,52 px | 700 / 400 | Skema harga dan sisa waktu |

\* Bobot 300 tidak dimuat dari Google Fonts, sehingga browser menampilkannya dengan bobot terdekat (400).

### 2.3 Iconography

Website memakai **Bootstrap Icons 1.11.3** (outline dan fill) serta emoji sebagai ilustrasi cadangan makanan dan resep.

| Kategori | Contoh | Penggunaan |
|---|---|---|
| Navigasi | list, person | Menu mobile, status pengguna |
| Aksi | play-circle, play-fill, crosshair, lock, arrow-right | Video, lokasi saya, klaim terkunci, tautan resep |
| Informasi | geo-alt-fill, clock, shop, people, box-seam, cloud-haze2 | Lokasi, waktu, mitra, statistik |
| Status/keamanan | shield-check, patch-check-fill, 1/2/3-circle-fill | Keamanan pangan, langkah cara kerja |
| Media sosial | instagram, youtube, tiktok | Footer |

### 2.4 Spacing & Grid System

| Aspek | Penerapan |
|---|---|
| Container | Bootstrap .container: maks. 1320 px pada layar 1400 px ke atas (area isi 1296 px), 1140 px pada 1200-1399 px; padding samping 12 px. |
| Breakpoint | sm 576, md 768, lg 992, xl 1200, xxl 1400 px |
| Padding section | 48 px atas-bawah (py-5). Hero: 130 px atas, 70 px bawah (termasuk ruang navbar fixed). |
| Gutter kolom | 8 px (g-2), 16 px (g-3), 24 px (g-4), 48 px (g-5) |
| Judul ke konten | 24 px (mb-4) |
| Offset anchor | scroll-padding-top 80 px |

| Bagian | Susunan kolom desktop |
|---|---|
| Hero, Video | 6 : 6, gutter 48 px |
| Katalog | 3 kartu per baris (col-lg-4), 2 pada md |
| Peta | 8 : 4, gutter 24 px |
| Cara Kerja, Resep | 3 kolom (col-md-4), gutter 24 px |
| Salurkan Makanan | 5 : 7, gutter 48 px |
| Relawan | 7 : 5, gutter 24 px; kartu misi 2 per baris, gutter 16 px |
| Kalkulator, Mitos | 4 : 8 |

Perataan: konten rata kiri, kecuali judul Cara Kerja yang rata tengah.

### 2.5 Radius & Shadow

| Radius | Penggunaan |
|---|---|
| 999 px | Tombol, pill, lencana, chip pengguna |
| 24 px | Modal |
| 20 px (--r) | Kartu, form, peta, video |
| 18 px | Tiket QR |
| 16 px | Kartu fakta, Pos Pangan, foto resep |
| 14 px | Input, pilihan skema, checklist, accordion |
| 12 px | Kotak tips |
| 10 px | Input dan tombol newsletter |

| Shadow | Penggunaan |
|---|---|
| 0 8px 24px rgba(22,163,74,.08) | Kartu statistik |
| 0 14px 30px rgba(22,163,74,.14) | Hover kartu makanan dan resep (naik 4 px) |
| 0 20px 40px rgba(0,0,0,.12) | Video |
| 0 10px 30px rgba(0,0,0,.10) | Peta |

## 3. Komponen

| Komponen | Spesifikasi |
|---|---|
| Navbar | Fixed, putih 90% dengan blur 10 px, garis bawah #E6EFE9, logo tinggi 40 px |
| Tombol utama | Latar #16A34A, teks putih 700, padding 8,8 x 22,4 px, tanpa border |
| Tombol outline | Border 2 px #16A34A, teks hijau, radius 999 px |
| Input | Border 1 px #DBE7DF, padding 11,2 x 16 px; fokus: border hijau dan ring 3,2 px |
| Kartu statistik | Padding 20,8 px, border #E3EEE7, ikon 24 px |
| Kartu makanan | Foto tinggi 140 px, isi 16 x 17,6 px, lencana dan timer di atas foto |
| Kartu langkah | Padding 25,6 px, ikon angka 32 px |
| Form | Padding 25,6 px |
| Kartu misi | Padding 19,2 px, lencana status, jarak, rute, tombol selebar kartu |
| Kartu resep | Padding 19,2 px, foto tinggi 170 px |
| Peta | Leaflet + OpenStreetMap, tinggi 480 px; pin hijau (surplus), oranye (Pos Pangan) |
| Footer | Padding 64 px atas, 24 px bawah; logo tinggi 52 px; teks 13,6 px |
