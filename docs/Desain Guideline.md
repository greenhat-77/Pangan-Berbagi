# DESIGN GUIDELINE PANGANBERBAGI

## 1. Desain Overview

* **Nama Website:** PanganBerbagi
* **Konsep Website:** Platform digital yang berfungsi sebagai penghubung antara penyedia makanan surplus (toko, restoran, katering, UMKM) dengan masyarakat umum serta kelompok penerima bantuan sosial melalui sistem penyaluran pangan yang berkelanjutan. Website ini dikembangkan sebagai bentuk dukungan terhadap *Sustainable Development Goals* (SDGs), khususnya **SDG 2 (*Zero Hunger*)** dalam meningkatkan akses dan ketahanan pangan, serta **SDG 12 (*Responsible Consumption and Production*)** melalui pemanfaatan makanan berlebih yang masih layak konsumsi untuk mengurangi limbah pangan.
* **Tujuan Desain:** Merancang website yang informatif, terstruktur, dan mudah diakses sehingga pengguna dapat mencari, mendistribusikan, serta memanfaatkan makanan surplus yang masih aman dan layak untuk dikonsumsi.
* **Target Pengguna:**
  * **Mitra Donatur / Vendor Makanan:** Pihak penyedia makanan surplus (restoran, kafe, toko roti, katering, atau pelaku usaha pangan) yang ingin menyalurkan stok berlebih.
  * **Penerima Manfaat Sosial:** Panti, dapur umum, atau kelompok masyarakat penerima bantuan makanan melalui jalur donasi gratis terverifikasi.
  * **Konsumen Umum:** Masyarakat umum yang dapat memperoleh makanan surplus layak konsumsi dengan harga hemat (diskon 50–70%).
  * **Relawan *Rescue* (*Rescue Heroes*):** Pihak yang membantu proses penjemputan dan pengantaran makanan surplus ke titik penerima.
  * **Administrator:** Pengelola sistem yang bertanggung jawab atas verifikasi, pengawasan, serta operasional platform.

### Arah Desain
Arah desain **PanganBerbagi** berfokus pada tampilan antarmuka yang bersih, segar, ramah pengguna, dan mudah dipahami oleh berbagai kalangan—mulai dari mitra donatur, penerima manfaat, konsumen umum, hingga relawan. Pendekatan visualnya memadukan nuansa hijau yang menenangkan dengan latar terang yang nyaman dibaca serta penekanan warna hijau gelap (*dark surface*) pada bagian aksi dan *footer*, sehingga alur berbagi pangan terasa cepat, jelas, dan meyakinkan.

* **Gaya Visual:** Bergaya modern, bersih, dan hangat dengan perpaduan nuansa hijau segar, latar terang yang nyaman dibaca, serta permukaan gelap (*dark section*) untuk penekanan visual pada area penyaluran, pendaftaran relawan, dan *footer*.
* **Suasana / *Mood*:** Segar, peduli, terpercaya, dan penuh harapan—selaras dengan misi mengurangi limbah pangan dan membantu sesama.
* **Struktur Halaman:** Tata letak modular bertingkat yang teratur, mencakup *Hero section* dan ringkasan statistik, edukasi urgensi pangan, katalog makanan surplus, peta titik pangan dan pos komunitas, alur cara kerja, formulir penyaluran, modul relawan, hingga resep *zero-waste*.
* **Hierarki:** Menggunakan kontras ukuran dan ketebalan huruf yang tegas pada judul, kartu informasi terpisah, serta lencana (*pill*/*badge*) singkat agar pengguna langsung menangkap inti informasi.
* **UX (*Pengalaman Pengguna*):** Alur navigasi yang jelas dan langsung ke tujuan (*smooth scroll*), dilengkapi filter pencarian dan tahapan *checklist* keamanan pangan yang mudah diikuti tanpa membingungkan pengguna.
* **Responsivitas:** Dirancang menggunakan sistem *grid* responsif agar tetap rapi dan proporsional di berbagai ukuran layar, mulai dari perangkat *mobile* hingga *desktop*.

---

## 2. Design Foundation

### 2.1 Template Color Palette
Palet warna **PanganBerbagi** disusun dalam gradasi nuansa hijau dan tosca dari terang ke gelap—dimulai dari `#F1FDF7` dan `#D1FAE5` untuk permukaan terang yang sejuk, berlanjut ke `#10B482`, `#0E9A87`, dan `#0F766E` sebagai identitas utama, lalu diperkaya oleh `#16A34A`, `#12873D`, `#10B981`, dan `#0D9467` pada tombol, aksi interaktif, serta elemen *newsletter* dan *hover*, hingga ditutup dengan warna hijau tua pekat `#0B3D2E` dan `#0B443C` untuk area gelap dan *footer* agar kontras visual terjaga sekaligus nyaman dibaca.

* **Light Surface (`#F1FDF7` / `--pb-soft` `#F1F8F3`):** Warna terang lembut untuk permukaan latar penunjang (*section* edukasi, peta, *pill* wilayah, *chip* peran, dan kotak tips).
* **Soft Tint (`#D1FAE5` / `#D9F2E0`):** Warna sorotan lembut, gradien halus pada *Hero*, serta lencana/label status ringan.
* **Brand Accent (`#10B482`, `#0E9A87`, `#0F766E`):** Gradasi hijau-toska pada identitas desain untuk memperkaya tampilan visual dan penekanan komponen.
* **Primary Brand (`#16A34A` / `--pb`):** Warna hijau utama pada variabel CSS untuk tombol aksi utama (`.btn-pb`), teks sorotan (`.text-pb`), angka statistik, dan ikon aktif.
* **Primary Hover (`#12873D`):** Warna interaksi saat kursor diarahkan (*hover*) pada tombol utama `.btn-pb:hover`.
* **Action Highlight & Hover (`#10B981` & `#0D9467`):** Warna bingkai dan tombol pada formulir *newsletter* di *footer* (`.footer-news`) beserta efek *hover* tautannya.
* **Dark Surface (`#0B3D2E` / `--pb-dark` & `#0B443C`):** Warna hijau tua pekat pada `.bg-dark-pb` (bagian penyaluran mitra dan formulir relawan) serta titik awal gradasi gelap pada `.footer` (bersama `#0E3C3C`, `#10313A`, dan `#0F2230`).
* **Accent & Neutral Base:** `#EA580C` untuk label diskon (`.badge-pb.d`), `text-bg-danger` untuk label mitos, serta `#FFFFFF`, `#0F1F17` (`--ink`), `#3B4B42`, dan `#66786D` untuk latar kartu dan keterbacaan teks.

### 2.2 Typography
Seluruh tampilan pada website **PanganBerbagi** menggunakan jenis huruf **Plus Jakarta Sans** (dimuat dengan bobot `400`, `500`, `600`, `700`, dan `800`) agar konsisten di seluruh bagian halaman sekaligus nyaman dibaca di berbagai ukuran layar.

* **Heading 1 (Hero Title):** Menggunakan font **Plus Jakarta Sans**, ketebalan **ExtraBold (800)** (`fw-extrabold` dengan `letter-spacing: -.02em`), ukuran `display-4` (sekitar `46.46 px`), dipakai untuk judul utama pada *Hero* guna menyampaikan inti pesan website.
* **Heading 2 (Section Title):** Menggunakan font **Plus Jakarta Sans**, ketebalan **Bold (700)**, ukuran `28–32 px`, dipakai untuk judul di setiap bagian utama halaman seperti pilihan makanan tersedia, peta pangan, atau salurkan surplus.
* **Heading 3 (Card & Sub-title):** Menggunakan font **Plus Jakarta Sans**, ketebalan **SemiBold (600) – Bold (700)**, ukuran `18–20 px` (`h5`–`h6`), dipakai untuk judul pada kartu makanan, langkah cara kerja, pos pangan komunitas, dan subbagian konten.
* **Body Text:** Menggunakan font **Plus Jakarta Sans**, ketebalan **Regular (400)**, ukuran `14–16 px`, dipakai untuk paragraf pengantar, deskripsi makanan, penjelasan alur, dan isi jawaban *accordion*.
* **Button, Label & Navigation:** Menggunakan font **Plus Jakarta Sans**, ketebalan **Medium (500) – Bold (700)**, ukuran `14 px` (`small` / `.85rem`), dipakai pada teks tombol aksi (`.btn-pb`), tautan menu navigasi (`.nav-link`), label formulir (`fw-semibold small`), dan *dropdown* filter.
* **Caption, Eyebrow & Badge:** Menggunakan font **Plus Jakarta Sans**, ketebalan **Medium (500) – Bold (700)**, ukuran `12–13.6 px` (`.72rem–.85rem`), dipakai untuk label *eyebrow* bagian atas judul, lencana *pill*, batas waktu (*timer*), serta keterangan pendukung pada kartu.

### 2.3 Iconography
Sistem ikon pada **PanganBerbagi** menggunakan **Bootstrap Icons** (`bi-*`) dengan perpaduan gaya *fill* dan *outline* yang konsisten serta aset vektor `asset/Logo.svg` untuk identitas merek.

* **Brand & Navigasi:** Menggunakan logo `asset/Logo.svg` pada *header* (`.brand-logo-header` tinggi `40px`) dan *footer* (`.brand-logo-footer` tinggi `52px`), ikon menu *mobile* (`bi-list`), serta ikon media sosial (`bi-instagram`, `bi-youtube`, `bi-tiktok`).
* **Statistik & Metrik:** Menggunakan ikon *outline* (`bi-box-seam`, `bi-people`, `bi-cloud-haze2`, `bi-shop`) untuk mendampingi angka capaian di *Hero*.
* **Aksi & Status:** Menggunakan ikon *fill* dan *outline* seperti penanda wilayah (`bi-geo-alt-fill`), tombol video (`bi-play-circle` / `bi-play-fill`), *checklist* BPOM (`bi-patch-check-fill`), perlindungan higienitas (`bi-shield-check`), serta tombol lokasi (`bi-crosshair`).
* **Langkah & Fitur:** Menggunakan ikon bernomor (`bi-1-circle-fill` s.d. `bi-3-circle-fill`) pada bagian *Cara kerja* serta ikon kalkulator (`bi-calculator`) pada modul edukasi.

### 2.4 Spacing & Grid System
Tata letak **PanganBerbagi** dibangun menggunakan **12-Column Grid System** dari Bootstrap serta aturan jarak bertingkat agar konten rapi, lega, dan responsif.

* **Jarak Mikro (`g-2`, `gap-2`, `.3rem–.5rem`):** Digunakan untuk jarak antar kontrol filter katalog (*input* pencarian dan *dropdown* skema, kategori, wilayah), jarak antar tombol aksi, dan elemen di dalam form *newsletter*.
* **Jarak Komponen (`g-3`, `g-4`, `1rem–1.6rem`):** Digunakan untuk jarak antar kartu statistik (`.stat`), kartu fakta (`.fact`), misi relawan, kartu resep, kolom isian formulir, dan grid *footer*.
* **Jarak Antar Seksi (`.section-pb`, `g-5`, `130px 0 70px`):** Pemisah vertikal antar bagian halaman (*Hero*, *Video/Urgensi*, *Katalog*, *Peta*, *Cara Kerja*, *Salurkan*, *Relawan*, *Edukasi*, *Footer*), pemisah bagian `.border-section`, serta `scroll-padding-top: 80px` untuk navigasi *navbar* tetap.
* **Grid 12 Kolom & Perataan:** Menggunakan pembagian kolom responsif (`col-6`, `col-md-3`, `col-md-4`, `col-md-6`, `col-lg-2` s.d. `col-lg-8`). Mayoritas bagian menggunakan rata kiri (*left-aligned*) agar mudah dipindai, sedangkan judul bagian *Cara kerja* menggunakan rata tengah (*center-aligned*).

### 2.5 Radius & Shadow
Sudut membulat (*border-radius*) dan bayangan halus (*shadow*) diterapkan untuk membedakan tingkatan lapisan antarmuka secara modern dan ramah.

* **Radius Kapsul (`999px`):** Digunakan pada tombol utama dan sekunder (`.btn-pb`, `.btn-outline-pb`), lencana *pill* wilayah, *badge* skema (`.badge-pb`), *timer*, serta indikator peran (`.role-chip`).
* **Radius Menengah (`10px–16px`):** Menggunakan `10px` pada tombol *newsletter* *footer*, `12px` pada kotak tips edukasi (`.tips`), `14px` pada bidang *input* (`.pb-input`), pilihan skema (`.scheme`), kotak *checklist* (`.check-box`), form *newsletter* (`.footer-news`), dan *accordion*, serta `16px` pada kartu fakta (`.fact`), kartu pos pangan (`.pos`), dan gambar resep (`.recipe-img`).
* **Radius Besar (`18px–24px`):** Menggunakan `20px` (`var(--r)`) sebagai radius utama pada kartu statistik (`.stat`), kartu makanan (`.food`), kartu langkah (`.step`), kartu form (`.card-pb`), kartu misi (`.mission`), kartu resep (`.recipe`), bingkai video (`.video-box`), dan peta (`#map`); `18px` pada tiket QR (`.ticket`); serta `24px` pada dialog *modal* (`.pb-modal`).
* **Bayangan (*Shadow*) & Elevasi:** Memakai bayangan halus bernuansa hijau pada `.stat` (`0 8px 24px rgba(22,163,74,.08)`), efek *hover* terangkat (`translateY(-4px)`) dengan bayangan `0 14px 30px rgba(22,163,74,.14)` pada kartu makanan dan resep, cincin fokus hijau pada *input*, serta bayangan yang lebih tegas pada peta (`0 10px 30px rgba(0,0,0,.1)`) dan bingkai video (`0 20px 40px rgba(0,0,0,.12)`).

---

## 3. Panduan Antarmuka (*User Interface*)

### 3.1 Component Library
Pustaka komponen **PanganBerbagi** mendefinisikan elemen antarmuka yang digunakan secara konsisten di seluruh bagian halaman:

* **Tombol & Kontrol Pilihan:**
  * *Primary Button (`.btn-pb`):* Tombol kapsul hijau untuk aksi utama (*Salurkan Makanan*, *Cari Makanan Surplus*, *Publish Donasi Makanan*, *Daftar Relawan*, *Hitung*).
  * *Outline Button (`.btn-outline-pb`):* Tombol garis tepi untuk aksi sekunder (*Tonton Kenapa*, *Lokasi saya*).
  * *Radio Scheme Card (`.scheme`):* Pilihan skema penyaluran (*100% Gratis* untuk panti/dapur umum atau *Diskon 50–70%* untuk warga umum).
* **Kartu Informasi & Konten:**
  * *Kartu Statistik (`.stat`) & Kartu Fakta (`.fact`):* Menampilkan ikon/angka capaian dampak penyelamatan pangan serta data kerugian/sampah makanan nasional.
  * *Kartu Makanan (`.food`):* Menampilkan gambar/visual makanan, *badge* skema (`.g` gratis / `.d` diskon), *timer* batas waktu, nama makanan, informasi mitra/lokasi, harga coret (`.old`), dan tombol klaim/reservasi.
  * *Kartu Langkah (`.step`), Misi Relawan (`.mission`), Pos Pangan (`.pos`), & Resep (`.recipe`):* Kartu seragam beradius `16px–20px` untuk alur cara kerja, tugas pengantaran relawan, titik pos komunitas, dan resep olahan sisa dapur.
* **Formulir, Filter, Modal & Notifikasi:**
  * *Bilah Filter Katalog:* Input pencarian kata kunci (`#q`) dan tiga filter seleksi (`#fType` skema, `#fCat` kategori, `#fArea` wilayah Jabodetabek).
  * *Formulir Penyaluran (`#postForm`) & Relawan (`#volForm`):* Dilengkapi input teks/angka, pilihan kategori/wilayah/transportasi, kolom harga dinamis saat skema diskon dipilih (`#priceBox` & `#priceBox2`), *checklist* keamanan pangan standar BPOM (`.check-box`), unggah foto (`#postImg`, PNG/JPG maks 5MB), serta form berlangganan email di *footer* (`#footerNews`).
  * *Kalkulator & Accordion Edukasi:* Kalkulator konversi kilogram pangan (`#kg` & `#calc`) dan daftar lipat mitos vs fakta (`#mitos`) lengkap dengan kotak saran praktis (`.tips`).
  * *Modal Tiket QR (`#claimModal` & `.ticket`) & Toast (`#toast`):* Jendela pop-up (`modal-dialog-scrollable`) untuk verifikasi/klaim beserta tiket QR pengambilan, serta notifikasi singkat di pojok kanan bawah.

### 3.2 Website Structure & Page Design
Struktur halaman **PanganBerbagi** disusun secara berurutan dari atas ke bawah dengan navigasi tautan bagian (*anchor navigation*) dan *smooth scroll*:

1. **Header & Navigasi (`.pb-nav`):** Bilah navigasi tetap di bagian atas (`fixed-top`) dengan efek *backdrop-blur*, menampilkan logo `asset/Logo.svg` di kiri, tautan navigasi (*Makanan*, *Peta*, *Cara Kerja*, *Relawan*, *Edukasi*) di tengah, dan tombol utama *"Salurkan Makanan"* di kanan.
2. **Hero Section (`#beranda.hero`):** Menampilkan lencana wilayah *"Melayani Jabodetabek"*, judul utama *"Selamatkan makanan, bantu sesama."*, deskripsi singkat platform, tombol *"Cari Makanan Surplus"* dan *"Tonton Kenapa"*, serta 4 kartu metrik dampak di sisi kanan (kg pangan diselamatkan, porsi terdistribusi, ton emisi $\text{CO}_2$ dicegah, dan mitra resto/toko).
3. **Seksi Urgensi & Video Edukasi (`#video`):** Memadukan pemutar video 16:9 (`#videoBox`) di sisi kiri dengan penjelasan urgensi SDG 2 & SDG 12 serta 4 kartu fakta data Bappenas dan KLHK (SIPSN) di sisi kanan.
4. **Katalog Pangan Hibrida (`#makanan`):** Menampilkan indikator status verifikasi pengguna (`#roleChip`), kolom pencarian (`#q`) dan filter (skema, kategori, wilayah), serta *grid* kartu makanan surplus *real-time* (`#grid`).
5. **Peta Pangan & Pos Pangan Komunitas (`#peta`):** Menampilkan peta interaktif (`#map`) untuk titik makanan surplus (pin hijau) dan *Pos Pangan* (pin oranye), berdampingan dengan daftar *Pos Pangan Komunitas* (`#posList`) dan tombol *"Lokasi saya"* (`#locate`).
6. **Alur Cara Kerja (`#cara`):** Menjelaskan 3 tahapan utama penggunaan platform: (1) *Mitra posting surplus*, (2) *Verifikasi & reservasi* (klaim panti, reservasi diskon warga, serta tiket QR), dan (3) *Jemput atau diantar* oleh relawan *Rescue*.
7. **Modul Salurkan Makanan (`#salurkan`):** Seksi berlatar gelap (`--pb-dark`) yang memadukan ajakan dan catatan higienitas mitra di sisi kiri dengan formulir posting makanan surplus (`#postForm`)—mencakup nama donatur, nama makanan, kategori, wilayah, porsi, batas *expiry*, skema gratis/diskon, *checklist* BPOM, dan unggah foto—di sisi kanan.
8. **Modul Relawan (`#relawan`):** Menampilkan daftar misi penjemputan/pengantaran pangan (`#missions`) di sisi kiri dan formulir pendaftaran relawan *Rescue Heroes* (`#volForm`) berisi nama lengkap (`#vName`), moda transportasi (`#vMode`), serta nomor WhatsApp aktif (`#vWa`) di sisi kanan.
9. **Modul Edukasi (`#edukasi`):** Menyajikan kartu resep pengolahan sisa bahan dapur (`#recipes`), kalkulator dampak penyelamatan makanan (`#kg` ke porsi dan emisi $\text{CO}_2$), serta *accordion* edukasi mitos dan fakta seputar kedaluwarsa dan sisa makanan (`#mitos`).
10. **Footer (`.footer`):** Bagian penutup bergradasi gelap dengan tata letak 3 kolom (`.footer-grid`) yang memuat logo `asset/Logo.svg`, deskripsi misi *Zero Hunger*, dan form *newsletter* (`#footerNews`) di kiri; tautan *Navigasi Utama* di tengah; serta *Kontak Resmi* (email, WhatsApp, media sosial Instagram, YouTube, TikTok) di kanan, ditutup keterangan hak cipta proyek (`.footer-copy`).
