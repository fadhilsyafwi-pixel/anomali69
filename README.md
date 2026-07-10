# SPECS EVOSHOE — Akar Lokal, Langkah Global

## Deskripsi Proyek
**SPECS EVOSHOE** merupakan sebuah website *landing page* interaktif yang dirancang khusus untuk mengangkat inovasi teknologi, rekayasa biomekanika, dan evolusi manufaktur produk alas kaki olahraga asli Indonesia menuju panggung internasional. Website ini dikembangkan sebagai karya orisinal untuk berpartisipasi dalam **SDG Creative Web Competition — BYTESFEST 2026** yang diselenggarakan oleh Mikroptik Universitas Sebelas Maret.

Situs ini secara penuh mengambil **Sub-Tema 2: "Global Roots: Empowering Local Brands"** dengan menyelaraskan strategi digitalisasi industri manufaktur lokal berorientasi ekspor yang ramah lingkungan guna mendukung pemenuhan pilar **SDG 9 (Industri, Inovasi, dan Infrastruktur)**.

---

## Tujuan Website
* **Digital Branding:** Membangun citra visual produk lokal yang profesional, modern, dan siap menarik perhatian pasar internasional tanpa kehilangan karakter nusantara.
* **Storytelling Inovasi:** Menyajikan perjalanan sejarah konstruksi cetakan sol sepatu SPECS dari tahun 1980 hingga era digital secara runtut dan transparan.
* **Edukasi Teknologi:** Memperkenalkan rekayasa material premium performa tinggi pada 3 kategori sepatu fokus utama: Sepak Bola, Lari, dan Futsal.

---

## Fitur Utama & Aspek Fungsional
Website ini dibangun sepenuhnya sebagai **Web Statis (Front-End Only)** tanpa database, tanpa `LocalStorage`, dan tanpa `SessionStorage` guna menjamin kecepatan pemuatan dan kepatuhan penuh terhadap ketentuan teknis kompetisi:

* **Responsive Design:** Tata letak fleksibel menggunakan CSS Grid & Flexbox yang optimal pada resolusi desktop, tablet portrait/landscape, hingga layar *mobile phone* terkecil.
* **Custom Loader Screen:** Layar sambutan animasi progress bar interaktif saat website pertama kali dimuat di browser.
* **Intersection Scroll Reveal:** Efek transisi kemunculan elemen visual secara berkala (*fade-up*, *fade-left*, *fade-right*) memanfaatkan *Intersection Observer API* bawaan browser.
* **Dynamic Counter Statistics:** Animasi perhitungan angka otomatis dari angka nol hingga angka target pada blok pencapaian manufaktur saat area tersebut tergulung oleh pengguna.
* **Interactive Modal Popups:** Sistem jendela detail spesifikasi konstruksi material dan harga produk sepatu yang responsif terhadap interaksi klik luar area maupun tombol pintasan keyboard `ESC`.

---

## Teknologi yang Digunakan
Proyek ini dibangun menggunakan pendekatan kode murni (*Vanilla/Pure Code*) untuk memastikan kebersihan arsitektur berkas:
* **HTML5** – Struktur semantik halaman, penataan metadata SEO, dan integrasi aksesibilitas ARIA.
* **CSS3** – Sistem variabel kustom properti warna, tipografi Google Fonts (*Plus Jakarta Sans* & *Inter*), efek *glassmorphic*, dan arsitektur *media queries*.
* **JavaScript (Vanilla JS)** – Kontrol logika animasi mandiri tanpa adanya *library* luar atau framework (Bebas dari dependensi jQuery).

---

## Struktur Folder Proyek
```text
specs-evoshoe/
│
├── index.html            # Berkas utama landing page website
├── README.md             # Panduan dokumentasi teknis proyek
│
├── css/
│   ├── style.css         # Desain layout, tipografi, dan variabel tema utama
│   └── responsive.css    # Penataan breakpoint responsive media query
│
├── js/
│   └── script.js         # Logika interaksi Vanilla JavaScript (Loader, Scroll, Modal, Counter)
│
└── assets/               # Folder penyimpanan aset visual pendukung web
    └── image/            # Berkas gambar produk, logo, dan ikon latar belakang (.png, .jpg)