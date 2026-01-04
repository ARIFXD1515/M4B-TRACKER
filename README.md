M4B TRACKER - PWA INVENTORY MANAGEMENT

DESKRIPSI

Aplikasi Progressive Web App (PWA) untuk melacak posisi barang/inventory dengan antarmuka visual berbasis grid. Aplikasi ini mendukung pencarian real-time, tema gelap/terang, penyimpanan data lokal, dan dapat diinstall di berbagai perangkat.

FITUR UTAMA

· 📱 PWA Support - Dapat diinstall di mobile & desktop
· 🌓 Dark/Light Mode - Toggle tema otomatis
· 🔍 Pencarian Real-time - Cari artikel berdasarkan kode
· 📦 Grid Visual - Tampilan inventory dalam grid responsif
· ✏️ Edit Section - Ubah label dan data section
· 💾 Backup & Restore - Ekspor/impor data JSON
· 📱 Responsif - Optimal untuk semua device

TEKNOLOGI

· HTML5, CSS3, JavaScript (ES6+)
· React (via CDN)
· Tailwind CSS
· Lucide Icons
· LocalStorage
· Service Worker

STRUKTUR FILE

· index.html          # File utama aplikasi
· manifest.json       # Konfigurasi PWA
· sw.js              # Service Worker
· favicon.svg/ico    # Ikon aplikasi
· apple-touch-icon.png # Ikon iOS

DATA & VALIDASI

· Data awal: INITIAL_SANDAL_DATA
· Format valid: [ARTICLE] [NOMOR] (contoh: TG 53, 54)
· Validasi input real-time dengan regex
· Backup/restore dengan validasi JSON

GRID LAYOUT

· Total 35 section (1-34 + section khusus)
· Kategori: DATA, EMPTY, X, M
· Setiap section dapat custom label

CARA JALANKAN

Buka index.html di browser modern. Aplikasi berjalan di localhost tanpa server.

---

DEVELOPED BY ARIIV
AI ASSISTED BY:DeepSeek, Google Studio