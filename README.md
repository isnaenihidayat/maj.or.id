
# MAJ - Sistem Manajemen Masjid Terpadu

[![Framework](https://img.shields.io/badge/Framework-Laravel_11-red.svg)](https://laravel.com)
[![Frontend](https://img.shields.io/badge/Frontend-Vue.js_3-green.svg)](https://vuejs.org)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**MAJ** (maj.or.id) adalah solusi platform *open-source* yang dirancang untuk mendigitalisasi dan mempermudah pengelolaan administrasi masjid secara transparan, akuntabel, dan modern.

---

## 🚀 Fitur Utama

Aplikasi ini mencakup berbagai modul esensial untuk kebutuhan operasional DKM (Dewan Kemakmuran Masjid):

### 1. Manajemen Keuangan (Akuntansi Masjid)
* **Pencatatan Kas:** Input pemasukan (Infaq, Zakat, Wakaf) dan pengeluaran secara real-time.
* **Laporan Otomatis:** Generasi laporan bulanan dan tahunan yang siap cetak atau tampilkan.
* **Donasi Digital:** Integrasi informasi rekening atau QRIS untuk memudahkan jamaah.

### 2. Digital Signage (Display TV)
* **Jadwal Shalat:** Sinkronisasi waktu shalat berdasarkan API otoritas setempat.
* **Running Text:** Informasi pengumuman, hadits harian, atau agenda mendesak.
* **Slide Interaktif:** Menampilkan laporan keuangan singkat, dokumentasi kegiatan, dan daftar khatib Jumat.

### 3. Manajemen Kegiatan & Inventaris
* **Agenda Masjid:** Penjadwalan kajian, pengajian rutin, dan hari besar Islam.
* **Inventaris Aset:** Pendataan barang milik masjid (sound system, karpet, alat elektronik) beserta status kondisinya.
* **Database Jamaah:** Pengelolaan data jamaah di sekitar lingkungan masjid untuk distribusi bantuan yang lebih tepat sasaran.

---

## 🛠 Tech Stack

* **Backend:** PHP 8.x, Laravel 11
* **Frontend:** Vue.js 3 (Composition API), Tailwind CSS
* **Database:** MySQL / PostgreSQL
* **Real-time:** Pusher / Laravel Reverb (untuk update Display TV tanpa refresh)

---

## 💻 Instalasi

Ikuti langkah-langkah di bawah ini untuk menjalankan proyek di lingkungan lokal:

1. **Clone Repositori**
   ```bash
   git clone https://github.com/isnaenihidayat/maj.or.id.git
   cd maj.or.id
   ```

2. **Instal Dependensi**
   ```bash
   composer install
   npm install
   ```

3. **Konfigurasi Environment**
   Salin file `.env.example` menjadi `.env` dan sesuaikan pengaturan database Anda.
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Migrasi Database**
   ```bash
   php artisan migrate --seed
   ```

5. **Jalankan Aplikasi**
   ```bash
   php artisan serve
   # Di terminal terpisah
   npm run dev
   ```

---

## 📸 Tampilan (Screenshots)

| Dashboard Admin | Display TV Mode |
|---|---|
| ![Admin](https://via.placeholder.com/400x250?text=Dashboard+Admin) | ![Display](https://via.placeholder.com/400x250?text=Display+TV+Mode) |

---

## 🤝 Kontribusi

Kontribusi sangat terbuka bagi siapa saja yang ingin memajukan tata kelola masjid di Indonesia. 
1. Fork repositori ini.
2. Buat branch fitur baru (`git checkout -b fitur-baru`).
3. Commit perubahan Anda (`git commit -m 'Menambah fitur X'`).
4. Push ke branch tersebut (`git push origin fitur-baru`).
5. Buat Pull Request.

## 📄 Lisensi

Proyek ini dilisensikan di bawah **MIT License** - lihat file [LICENSE](LICENSE) untuk detailnya.

---

**Dibuat dengan ❤️ untuk Umat oleh [Isnaeni Hidayat](https://github.com/isnaenihidayat)**

---

### Tips Tambahan:
* Pastikan Anda menambahkan file `LICENSE` (biasanya MIT) di root folder.
* Ganti *placeholder* gambar di bagian screenshots dengan tangkapan layar asli aplikasi Anda untuk meningkatkan kepercayaan calon pengguna/kontributor.

Apakah ada modul spesifik lain yang ingin Anda tambahkan ke dalam daftar fitur di atas?
