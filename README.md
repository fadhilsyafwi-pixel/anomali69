# SPECS EVOSHOE — From Local, to Global

## Deskripsi Proyek
SPECS EVOSHOE adalah website landing page interaktif produk sepatu olahraga asli Indonesia. 
---

## Fitur Utama & Aspek Fungsional
* Responsive Design: Tata letak fleksibel menggunakan CSS Grid & Flexbox yang optimal pada resolusi desktop, tablet portrait/landscape, hingga layar mobile phone terkecil.
* Custom Loader Screen: Layar sambutan animasi progress bar interaktif saat website pertama kali dimuat di browser.
* Intersection Scroll Reveal: Efek transisi kemunculan elemen visual secara berkala (fade-up, fade-left, fade-right) memanfaatkan Intersection Observer API bawaan browser.
* Dynamic Counter Statistics: Animasi perhitungan angka otomatis dari angka nol hingga angka target pada blok pencapaian manufaktur saat area tersebut tergulung oleh pengguna.
* Interactive Modal Popups: Sistem jendela detail spesifikasi konstruksi material dan harga produk sepatu yang responsif terhadap interaksi klik luar area maupun tombol pintasan keyboard ESC.
* Smooth Navigation Highlight: Efek penyorotan menu navigasi (navbar) secara otomatis berdasarkan posisi seksi halaman aktif yang sedang dibaca pengunjung (scroll spy logic).

---

## Teknologi yang Digunakan
* HTML5 – Struktur semantik halaman, penataan metadata SEO, dan integrasi aksesibilitas ARIA.
* CSS3 – Sistem variabel kustom properti warna, tipografi Google Fonts (Plus Jakarta Sans & Inter), efek glassmorphic, dan arsitektur media queries.
* JavaScript (Vanilla JS) – Kontrol logika animasi mandiri tanpa adanya library luar atau framework (Bebas dari dependensi jQuery).

---
## Cara Menjalankan 
1. Clone repository:
   git clone https://github.com/fadhilsyafwi-pixel/specs-evoshoe.git
   
3. Jalankan secara lokal :
   Buka langsung: Klik dua kali file index.html untuk membuka langsung di browser.
   Live Server (VS Code): Klik kanan pada index.html lalu pilih Open with Live Server.
   
## Struktur Folder Proyek
```text
specs-evoshoe/
│
├── index.html           
├── README.md             
│
├── css/
│   ├── style.css         
│   └── responsive.css  
│
├── js/
│   └── script.js        
│
└── assets/               
    └── image/           
