# 🚀 Bizecore - Ekosistem Intelijen Enterprise

![Laravel](https://img.shields.io/badge/Laravel-12.0-FF2D20?style=for-the-badge&logo=laravel)
![React](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react)
![TailwindCSS](https://img.shields.io/badge/Tailwind-4.0-38B2AC?style=for-the-badge&logo=tailwind-css)
![Inertia.js](https://img.shields.io/badge/Inertia.js-v2.0-9553E9?style=for-the-badge&logo=inertia)

**Bizecore** adalah platform manajemen enterprise premium yang dirancang untuk tim berkinerja tinggi. Dibangun dengan arsitektur terpisah modern, ia menyediakan landing page yang menakjubkan dan dashboard intelijen tinggi untuk transparansi organisasi dan manajemen misi strategis.

---

## ✨ Fitur Intelijen Utama

| Fitur | Deskripsi |
| :--- | :--- |
| **Arsitektur Terpisah** | Sistem dual-bundle dengan titik masuk khusus untuk Landing (`landing.jsx`) dan Dashboard (`dashboard.jsx`). |
| **Dashboard Intelijen** | Visualisasi real-time KPI perusahaan, kesehatan divisi, dan metrik proyek. |
| **Mission Hub (Kanban)** | Alokasi misi strategis dengan antarmuka premium. |
| **Konfigurasi Dinamis** | Manajemen identitas terpusat melalui `config/bizecore.php` untuk nol-hardcoding. |
| **Validasi Kuat** | Penanganan form tingkat profesional dengan komponen khusus (`FormField`, `LoadingOverlay`) dan pemetaan error real-time. |
| **UI Glassmorphism** | Antarmuka mutakhir dengan animasi Framer Motion dan estetika premium yang elegan. |

---

## 🛠️ Stack Teknologi

- **Arsitektur Backend**: Laravel 12 (Ekosistem PHP 8.2 Modern)
- **Core Frontend**: React 19 & Inertia.js (Arsitektur SPA Multi-Entry)
- **Styling & Motion**: Tailwind CSS 4 + Framer Motion
- **Tooling**: Vite dengan bundle build terpisah untuk pengiriman yang dioptimalkan.
- **Keamanan**: Laravel Sanctum, Custom SecurityHeaders, dan Sistem RBAC.

---

## 🚀 Deployment & Instalasi

### 1. Persyaratan
- PHP >= 8.2
- Composer
- Node.js (v20+) & NPM
- MySQL 8.0+

### 2. Setup Cepat
```bash
# Clone repository
git clone https://github.com/growjoy/bizecore.git
cd Bizecore

# Inisialisasi dependensi PHP
composer install

# Inisialisasi environment JavaScript
npm install

# Konfigurasi Environment
cp .env.example .env
php artisan key:generate
```

### 3. Aktivasi Database
Update `.env` dengan kredensial database Anda, lalu jalankan:
```bash
php artisan migrate --seed
```

### 4. Menjalankan Ekosistem
Untuk memulai environment pengembangan, Anda perlu menjalankan server backend dan frontend di dua jendela terminal terpisah:

**Terminal 1 (Server Backend):**
```bash
php artisan serve
```

**Terminal 2 (Server Vite Frontend):**
```bash
npm run dev
```

---

## 🏗️ Detail Arsitektur Teknis

### Multiple Entry Points
Bizecore menggunakan konfigurasi Vite khusus untuk memisahkan aset publik dan privat:
- **Landing Page**: Dilayani melalui `resources/js/landing.jsx` dan `landing.blade.php`.
- **Admin Dashboard**: Dilayani melalui `resources/js/dashboard.jsx` dan `dashboard.blade.php`.
- **Root View Switching**: Dikelola secara dinamis di `HandleInertiaRequests.php` berdasarkan path permintaan.

### Sistem Komponen
- `FormField`: Penanganan input terpadu dengan tampilan error validasi built-in.
- `LoadingOverlay`: Status pemrosesan global untuk aksi berisiko tinggi.
- `MainLayout` & `DashboardLayout`: Wrapper spesifik konteks untuk area aplikasi berbeda.

---

## 🔐 Kredensial Akses Digital

| Tingkat Otoritas | Email | Kunci Awal |
| :--- | :--- | :--- |
| **Superadmin (Lathif)** | `lathif@bizecore.com` | `password` |
| **Admin (Rasya)** | `rasya@bizecore.com` | `password` |
| **Worker (Izha)** | `izha@bizecore.com` | `password` |

---

*Dikembangkan untuk Tim Berkinerja Tinggi & Pertumbuhan Strategis.*
*© 2024 Bizecore - Intelijen dalam Aksi.*
# bizecore-lite
