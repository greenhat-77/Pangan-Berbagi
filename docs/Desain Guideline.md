# DESAIN GUIDELINE PANGAN BERBAGI

## 1. Desain Overview

* **Nama Website:** PanganBerbagi
* **Konsep Website:** Platform digital yang berfungsi sebagai penghubung antara penyedia makanan surplus dengan masyarakat umum serta kelompok penerima bantuan sosial melalui sistem penyaluran pangan yang berkelanjutan. Website ini dikembangkan sebagai bentuk dukungan terhadap *Sustainable Development Goals* (SDGs), khususnya **SDG 2 (Zero Hunger)** dalam meningkatkan akses dan ketahanan pangan, serta **SDG 12 (Responsible Consumption and Production)** melalui pemanfaatan makanan berlebih yang masih layak konsumsi untuk mengurangi limbah pangan.
* **Tujuan Desain:** Merancang website yang informatif dan mudah diakses, sehingga pengguna dapat mencari, mendistribusikan, serta memanfaatkan makanan surplus yang masih aman dan layak untuk dikonsumsi.

### Target Pengguna
* **Mitra Donatur atau Vendor Makanan:** Pihak yang menyediakan dan menyalurkan makanan surplus.
* **Penerima Manfaat Sosial:** Individu atau kelompok yang menerima bantuan makanan melalui jalur donasi.
* **Konsumen Umum:** Masyarakat (diutamakan golongan kurang mampu) yang dapat memperoleh makanan surplus melalui jalur pembelian dengan harga yang lebih murah.
* **Relawan Rescue:** Pihak yang membantu proses pengambilan dan pendistribusian makanan surplus.
* **Administrator:** Pengelola sistem yang bertanggung jawab atas operasional, pengawasan, dan pengelolaan platform.

### Arah Desain
Arah desain PanganBerbagi berfokus pada tampilan antarmuka yang bersih, ramah pengguna, dan mudah dipahami oleh berbagai kalangan, baik dari mitra donatur yang menyalurkan makanan, penerima manfaat dan konsumen umum, maupun relawan yang bekerja sama. Pendekatan visualnya menggabungkan nuansa hijau yang menenangkan sesuai tema, struktur tata letak bertingkat yang teratur, serta penyajian informasi yang jelas agar alur berbagi makanan terasa cepat dan meyakinkan.

| Aspek Arah Desain | Keterangan |
| :--- | :--- |
| **Gaya Visual** | Bergaya modern, bersih, serta hangat dengan perpaduan warna hijau dan tosca. Permukaan memakai warna gelap (*dark section*) untuk penekanan gaya visual pada area penyaluran, pendaftaran relawan, dan footer, serta latar terang yang nyaman untuk dibaca. |
| **Suasana / Mood** | Membuat tema segar dengan suasana kepedulian, keterpercayaan, dan penuh harapan yang selaras dengan misi mengurangi limbah pangan dan kepedulian membantu sesama. |
| **Struktur Halaman** | Menggunakan tata letak modular yang disusun secara bertahap dan terstruktur, mulai dari Hero Section dan ringkasan statistik, edukasi mengenai urgensi pangan, katalog makanan surplus, peta lokasi pangan dan pos komunitas, panduan cara kerja, formulir penyaluran, modul relawan, hingga informasi resep berbasis konsep *Zero Waste*. |
| **Hierarki** | Menggunakan kontras ukuran dan ketebalan huruf yang tegas pada judul, kartu informasi terpisah, serta *pill* / *badge* singkat yang bertujuan agar pengguna langsung menangkap inti informasi yang disampaikan. |
| **UX (Pengalaman Pengguna)** | Alur navigasi yang jelas dan langsung ke tujuan, dilengkapi dengan filter pencarian dan tahapan *checklist* keamanan pangan yang mudah diikuti tanpa membingungkan pengguna. |
| **Responsivitas** | Dirancang menggunakan sistem grid responsif agar tetap rapi dan proporsional di berbagai ukuran layar, mulai dari tampilan perangkat seluler hingga desktop. |

---

## 2. Desain Foundation

### 2.1 Template Color Palette

Palet warna PanganBerbagi menggunakan perpaduan warna hijau dan tosca dengan tingkatan dari warna terang hingga gelap:
* **Warna Dasar Terang:** `#F1FDF7` dan `#D1FAE5` digunakan sebagai dasar tampilan yang memberikan kesan segar dan sejuk.
* **Warna Identitas Utama:** `#10B482`, `#0E9A87`, dan `#0F766E` menjadi warna identitas utama website.
* **Warna Pendukung:** `#16A34A`, `#12873D`, `#10B981`, dan `#0D9467` diterapkan pada tombol, elemen interaktif, bagian *newsletter*, serta efek *hover*.
* **Warna Gelap:** `#0B3D2E` dan `#0B443C` digunakan pada area gelap (*dark section*) dan footer untuk menciptakan kontras visual yang seimbang serta menjaga kenyamanan pengguna saat membaca.

| Kategori Warna | Nama / Variabel | Kode HEX | Penggunaan Pada Desain |
| :--- | :--- | :--- | :--- |
| **Primary Brand** | Emerald Green | `#16A34A` / `#10B482` | Digunakan untuk warna identitas utama merek, tombol aksi utama (*primary CTA*), angka sorotan, dan ikon aktif. |
| **Primary Hover** | Forest Green | `#12873D` / `#0E9A87` | Digunakan untuk warna interaksi saat kursor diarahkan (*hover*) pada tombol utama dan elemen interaktif. |
| **Dark Surface** | Deep Forest | `#0B3D2E` / `#0F766E` | Digunakan untuk latar belakang bagian formulir penyaluran mitra, relawan, serta gradasi gelap pada footer. |
| **Soft Tint** | Pale Mint | `#F1F8F3` / `#F1FDF7` | Digunakan untuk latar belakang *section* sekunder (edukasi, peta), *pill* wilayah, *chip* peran, dan kotak tips. |
| **Accent Tint** | Mint Cream | `#D1FAE5` / `#D9F2E0` | Digunakan untuk sorotan latar lembut, lencana status, dan gradien halus pada Hero. |
| **Accent Badge** | Warm Orange / Amber | `#EA580C` / `#F59E0B` | Penanda label diskon pada kartu makanan serta pin Pos Pangan di peta. |
| **Neutral Base** | Base White & Dark Ink | `#FFFFFF` / `#0F1F17` | `#FFFFFF` untuk latar halaman dan kartu; `#0F1F17` (serta `#3B4B42` / `#66786D`) untuk keterbacaan teks utama dan sekunder. |

### 2.2 Typography

Seluruh tampilan pada website PanganBerbagi menggunakan jenis huruf **Inter** agar konsisten di tiap halaman yang menggunakan struktur *Multi-Page* sekaligus nyaman dibaca di berbagai ukuran layar.

| Elemen | Font Family | Font Weight | Ukuran | Penggunaan |
| :--- | :--- | :--- | :--- | :--- |
| **Heading 1** | Inter | Bold (700) | `46.46 px` | Digunakan untuk judul utama pada Hero untuk menyampaikan inti pesan website. |
| **Heading 2** | Inter | Bold (700) | `28–32 px` | Digunakan untuk judul di setiap bagian utama halaman, seperti pilihan makanan tersedia atau salurkan pangan. |
| **Heading 3** | Inter | SemiBold (600) | `18–20 px` | Digunakan untuk judul pada kartu makanan, pos pangan komunitas, dan sub-bagian konten. |
| **Body Text** | Inter | Regular (400) | `14–16 px` | Digunakan untuk paragraf deskripsi, penjelasan alur, dan informasi pendukung. |
| **Button & Navigation** | Inter | Medium (500) | `14 px` | Digunakan pada teks di bagian tombol, menu navigasi, dan tab filter. |
| **Caption, Eyebrow & Badge** | Inter | Medium (500) | `12 px` | Digunakan untuk label *eyebrow* bagian atas judul, lencana *pill*, batas waktu (*timer*), serta keterangan pendukung pada kartu. |

### 2.3 Iconography

Ikon pada PanganBerbagi dirancang dengan tampilan garis (*outline*) dan/atau isian (*fill*) yang sederhana serta seragam, sehingga mudah dikenali dan dipahami oleh pengguna di setiap halaman website.

| Kategori Ikon | Gaya | Penggunaan |
| :--- | :--- | :--- |
| **Navigasi & Header** | Outline / Fill konsisten | Ikon logo, menu, profil, dan akses cepat pada bilah navigasi. |
| **Aksi & Tombol (CTA)** | Outline / Fill tegas | Penanda tombol aksi utama, tambah posting, atau verifikasi/klaim. |
| **Informasi & Metrik** | Outline tipis | Penanda lokasi, jumlah porsi, berat, batas waktu, atau statistik dampak. |
| **Kategori & Status** | Outline / Glyph sederhana | Penanda kategori pangan, lencana status, dan kelengkapan keamanan pangan. |

### 2.4 Spacing & Grid System

| Aspek Spacing & Grid | Penerapan |
| :--- | :--- |
| **Jarak Elemen & Komponen** | Jarak rapat (`4–8 px`) untuk elemen berdekatan/label dan jarak sedang (`16–24 px`) antar kartu atau kolom isian. |
| **Jarak Antar Section** | Jarak vertikal yang cukup (`40–64 px` atau lebih) agar tiap bagian halaman terpisah jelas dan tidak padat. |
| **Struktur Grid (12 kolom)** | Menggunakan pembagian kolom seperti `col-6`, `col-md-4`, `col-md-6`, `col-lg-3`, `col-lg-4`, `col-lg-5`, `col-lg-6`, `col-lg-7`, dan `col-lg-8` agar susunan kartu dan formulir beradaptasi dari layar kecil ke layar lebar. |
| **Perataan (Alignment)** | Konten pada bagian Hero, katalog, peta, formulir penyaluran, modul relawan, dan edukasi disusun dengan perataan kiri (*left-aligned*) agar lebih mudah dibaca dan dipahami. Sementara itu, judul pada bagian *Cara Kerja* menggunakan perataan tengah (*center-aligned*) untuk memberikan tampilan yang lebih terstruktur. |

### 2.5 Radius & Shadow

Penggunaan sudut membulat (*border-radius*) dan efek bayangan lembut (*shadow*) bertujuan untuk memperjelas perbedaan lapisan antarmuka sekaligus menciptakan tampilan yang lebih modern, nyaman, dan ramah bagi pengguna.

* **Radius Kapsul (`999px`):** Diterapkan pada tombol utama dan sekunder (`.btn-pb`, `.btn-outline-pb`), lencana wilayah (*pill*), lencana skema (`.badge-pb`), penghitung waktu (*timer*), serta indikator peran pengguna (`.role-chip`).
* **Radius Menengah (`10px–16px`):** 
  * `10px` pada tombol buletin footer.
  * `12px` pada kotak tips edukasi (`.tips`).
  * `14px` pada bidang input (`.pb-input`), pilihan skema (`.scheme`), kotak checklist (`.check-box`), dan accordion.
  * `16px` pada kartu fakta (`.fact`), kartu pos pangan (`.pos`), dan gambar resep (`.recipe-img`).
* **Radius Besar (`18px–24px`):** 
  * `20px` (`var(--r)`) ditetapkan sebagai standar utama pada kartu statistik (`.stat`), kartu makanan (`.food`), kartu langkah (`.step`), kartu formulir (`.card-pb`), kartu misi (`.mission`), kartu resep (`.recipe`), bingkai video (`.video-box`), dan peta (`#map`).
  * `18px` pada tiket QR (`.ticket`).
  * `24px` pada jendela dialog modal (`.pb-modal`).
* **Bayangan (Shadow) dan Elevasi:** 
  * Bayangan halus bernuansa hijau pada stat (`0 8px 24px rgba(22, 163, 74, .08)`).
  * Efek melayang saat kursor diarahkan (`translateY(-4px)`) dengan bayangan `0 14px 30px rgba(22, 163, 74, .14)` pada kartu makanan dan resep.
  * Cincin fokus hijau pada kolom input.
  * Bayangan lebih tegas pada peta (`0 10px 30px rgba(0, 0, 0, .1)`) dan bingkai video (`0 20px 40px rgba(0, 0, 0, .12)`).

---

## 3. Panduan Antarmuka (User Interface)

### 3.1 Pustaka Komponen (Component Library)

Pustaka komponen PanganBerbagi menyatukan elemen visual dan fungsional agar tampilan antarmuka tetap konsisten di seluruh halaman:

* **Tombol dan Kontrol Pilihan:** 
  * Tombol utama berbentuk kapsul hijau (`.btn-pb`) untuk aksi inti seperti *Salurkan Makanan*, *Cari Makanan Surplus*, *Publish Donasi Makanan*, *Daftar Relawan*, dan *Hitung*.
  * Tombol garis tepi (`.btn-outline-pb`) untuk aksi pendukung seperti *Tonton Kenapa* dan *Lokasi saya*.
  * Kartu pilihan skema (`.scheme`) untuk memilih penyaluran 100% gratis bagi panti atau dapur umum maupun diskon 50–70% bagi masyarakat umum.
* **Kartu Informasi dan Konten:** 
  * Kartu statistik (`.stat`) dan kartu fakta (`.fact`) untuk menyajikan capaian penyelamatan pangan serta data timbulan sampah makanan nasional.
  * Kartu makanan (`.food`) yang memuat visual pangan, lencana skema (`.g` untuk gratis dan `.d` untuk diskon), penghitung waktu kedaluwarsa, nama produk, informasi mitra atau lokasi, harga coret (`.old`), serta tombol klaim atau reservasi.
  * Kartu seragam beradius `16–20px` untuk alur langkah (`.step`), tugas relawan (`.mission`), titik pos komunitas (`.pos`), dan resep olahan sisa bahan dapur (`.recipe`).
* **Formulir, Filter, Modal, dan Notifikasi:** 
  * Bilah filter katalog dengan input kata kunci (`#q`) serta filter skema (`#fType`), kategori (`#fCat`), dan wilayah Jabodetabek (`#fArea`).
  * Formulir penyaluran (`#postForm`) dan pendaftaran relawan (`#volForm`) yang menyediakan isian teks atau angka, pilihan kategori atau moda transportasi, kolom harga dinamis saat skema diskon aktif, *checklist* standar keamanan pangan BPOM (`.check-box`), fitur unggah foto (PNG/JPG maksimal 5 MB), serta kolom langganan buletin di footer (`.footer-news`).
  * Kalkulator konversi berat pangan (`#kg`), accordion mitos versus fakta (`#mitos`), dan kotak saran praktis (`.tips`).
  * Modal tiket QR (`#claimModal` dan `.ticket`) untuk proses klaim maupun notifikasi singkat di sudut kanan bawah (`#toast`).

### 3.2 Struktur Situs dan Desain Halaman

Tata letak halaman PanganBerbagi disusun secara berurutan dari atas ke bawah dengan navigasi tautan bagian (*anchor navigation*) dan guliran halus (*smooth scroll*):

1. **Header dan Navigasi (`.pb-nav`):**
   Bilah navigasi tetap di bagian atas (*fixed-top*) dengan efek *backdrop-blur*, menampilkan logo `images/Logo.svg` di sisi kiri, tautan navigasi (*Makanan*, *Peta*, *Cara Kerja*, *Relawan*, *Edukasi*) di bagian tengah, serta tombol utama *Salurkan Makanan* di sisi kanan.
2. **Hero Section (`#beranda.hero`):**
   Menampilkan lencana cakupan wilayah *Melayani Jabodetabek*, judul utama *"Selamatkan makanan, bantu sesama."*, ringkasan platform, tombol *Cari Makanan Surplus* dan *Tonton Kenapa*, serta empat kartu metrik dampak di sisi kanan (kilogram pangan diselamatkan, porsi terdistribusi, ton emisi $CO_2$ terhindarkan, dan jumlah mitra restoran atau toko).
3. **Urgensi dan Video Edukasi (`#video`):**
   Menggabungkan pemutar video berasio 16:9 di sisi kiri dengan uraian urgensi SDG 2 dan SDG 12 serta empat kartu data Bappenas dan KLHK (SIPSN) di sisi kanan.
4. **Katalog Pangan Hibrida (`#makanan`):**
   Menampilkan indikator status verifikasi pengguna (`#roleChip`), kolom pencarian dan filter (skema, kategori, wilayah), serta kisi kartu makanan surplus secara *real-time*.
5. **Peta Pangan dan Pos Pangan Komunitas (`#peta`):**
   Menyajikan peta interaktif (`#map`) yang menandai titik makanan surplus (pin hijau) dan Pos Pangan (pin oranye), berdampingan dengan daftar Pos Pangan Komunitas dan tombol *Lokasi saya*.
6. **Alur Cara Kerja (`#cara`):**
   Merangkum tiga tahap utama penggunaan sistem, yaitu: (1) mitra mengunggah pangan surplus, (2) verifikasi serta reservasi melalui klaim panti, reservasi diskon warga, dan penerbitan tiket QR, serta (3) penjemputan atau pengantaran oleh relawan Rescue.
7. **Modul Salurkan Makanan (`#salurkan`):**
   Bagian berlatar gelap (`--pb-dark`) yang memadukan ajakan serta panduan higienitas mitra di sisi kiri dengan formulir unggah pangan surplus (`#postForm`) di sisi kanan mencakup identitas donatur atau makanan, jumlah porsi, batas kedaluwarsa, pilihan skema gratis atau diskon, *checklist* BPOM, dan unggah foto.
8. **Modul Relawan (`#relawan`):**
   Menampilkan daftar misi penjemputan atau pengantaran pangan (`#missions`) di sisi kiri dan formulir pendaftaran relawan *Rescue Heroes* (`#volForm`) berisi nama, moda transportasi, serta nomor WhatsApp di sisi kanan.
9. **Modul Edukasi (`#edukasi`):**
   Menyediakan kartu resep olahan sisa bahan dapur (*zero-waste*), kalkulator konversi dampak penyelamatan pangan (kilogram ke porsi dan emisi $CO_2$), serta accordion mitos dan fakta seputar kedaluwarsa maupun sisa makanan.
10. **Footer (`.footer`):**
    Bagian penutup bergradasi gelap yang memuat logo `images/Logo.svg`, deskripsi misi *Zero Hunger*, formulir buletin (*Tetap Terhubung dengan Aksi Pangan*), tautan navigasi utama, kontak resmi (email, WhatsApp, media sosial), serta informasi hak cipta proyek.
