# Bizecore Lite - Gambaran Proyek

## 1. Apa itu Proyek ini?

Bizecore Lite adalah sebuah aplikasi web manajemen enterprise berbasis Laravel dan React. Tujuannya adalah menyediakan dashboard internal dan landing page publik untuk: manajemen karyawan, divisi, proyek, tugas, serta laporan bug.

Aplikasi ini dibuat dengan struktur modern yang memisahkan:
- frontend React/Inertia
- backend Laravel
- API authentication via Sanctum
- tampilan publik dan area admin


## 2. Teknologi Utama

Backend:
- PHP 8.2
- Laravel 12
- Inertia.js
- Laravel Sanctum
- Laravel Jetstream
- Ziggy (route helper JS)

Frontend:
- React 19
- @inertiajs/react
- Tailwind CSS
- Vite
- Framer Motion
- Headless UI
- Recharts
- @hello-pangea/dnd

Database / Tooling:
- SQLite / MySQL (bisa gunakan SQLite untuk pengembangan lokal)
- Composer
- NPM / Vite
- Laravel Pint / PHPUnit untuk testing


## 3. Struktur Direktori Penting

- `app/` — logika aplikasi backend
  - `Http/Controllers/` — semua controller route handler
  - `Models/` — model Eloquent dan relasi data
- `config/` — konfigurasi Laravel, termasuk `config/bizecore.php`
- `database/migrations/` — struktur tabel database
- `database/seeders/` — data awal untuk environment dev
- `resources/js/` — entry frontend dan komponen React/Inertia
- `routes/` — definisi route web dan API
- `public/` — hasil build dan entry public


## 4. Bagaimana Aplikasinya Bekerja

### 4.1. Backend

Aplikasi menggunakan Laravel sebagai server utama. Semua route web dikelola di `routes/web.php`, sedangkan API endpoint dikelola di `routes/api.php`.

Route web mencakup:
- halaman publik seperti landing page, karyawan, proyek, dokumentasi, support, privacy, terms
- login/logout
- dashboard internal di bawah middleware `auth:sanctum` + Jetstream session
- operasi CRUD untuk karyawan, divisi, proyek, tugas, user, dan laporan bug

API route mencakup:
- login/logout API
- CRUD protected untuk employees, departments, projects

### 4.2. Frontend

Frontend menggunakan Inertia.js sehingga halaman Laravel dirender menggunakan React.

Entry points:
- `resources/js/landing.jsx` — untuk landing page publik
- `resources/js/dashboard.jsx` — untuk area dashboard admin
- `resources/js/app.jsx` — bootstrap Inertia React

Halaman React ditempatkan di `resources/js/Pages/`.

### 4.3. Konfigurasi Khusus

`config/bizecore.php` menyimpan metadata perusahaan dan daftar peran role-based:
- `admin` sebagai Owner
- `manager` sebagai Project Manager
- `worker` sebagai Field Worker
- `superadmin` sebagai System Architect

Ini membantu menjaga agar logika peran dan branding tetap terpusat.


## 5. Model dan Relasi Data

### `User`
- `name`, `email`, `password`, `role`, `division_id`, `onboarding_progress`
- relasi:
  - `division()` — user milik divisi
  - `tasks()` — user punya tugas
  - `isManager()` — helper untuk role manajerial

### `Employee`
- `name`, `email`, `job_title`, `division_id`, `status`
- relasi:
  - `division()` — pegawai milik divisi
  - `projects()` — pegawai sebagai PIC

### `Division`
- `name`, `description`, `onboarding_steps`
- `onboarding_steps` disimpan sebagai array
- relasi:
  - `members()` — user di dalam divisi
  - `managers()` — user dengan role manager

### `Project`
- `name`, `client`, `status`, `start_date`, `end_date`, `pic_id`, `description`
- relasi:
  - `pic()` — user penanggung jawab proyek

### `Task`
- `title`, `description`, `status`, `user_id`, `assigned_by`, `due_date`, `priority`
- relasi:
  - `user()` — user yang ditugaskan
  - `assignedBy()` — user yang menugaskan

### `BugReport`
- `user_id`, `title`, `description`, `priority`, `status`
- relasi:
  - `user()` — pelapor bug


## 6. Seed Data Utama

Seed data disiapkan oleh `database/seeders/RoleTaskSeeder.php`.

Di dalamnya, terdapat contoh data:
- beberapa divisi inti: Technology & Cloud, People Operations, Growth & Marketing, Finance & Legal
- pengguna awal seperti `Lathif`, `Rasya`, `Izha`, dan akun admin/superadmin tambahan
- tugas awal dengan status `in_progress`, `revision`, `upcoming`, `not_started`, `completed`
- default password untuk semua seed user adalah: `password`

Ini membuat environment dev siap untuk demo dan testing.


## 7. Alur Route Utama

### Route Web

- `/` → landing page
- `/employees` → list karyawan publik
- `/projects` → list proyek publik
- `/login` → halaman login
- `/logout` → logout
- `/dashboard` → dashboard admin
- `/dashboard/employees` → CRUD karyawan
- `/dashboard/divisions` → CRUD divisi
- `/dashboard/projects` → CRUD proyek
- `/dashboard/tasks` → CRUD tugas
- `/dashboard/users` → manajemen user
- `/dashboard/profile` → edit profil
- `/dashboard/bug-reports` → manajemen laporan bug (superadmin)

### Route API

- `/api/auth/login`
- `/api/auth/logout`
- `/api/user`
- `/api/employees`
- `/api/departments`
- `/api/projects`

Semua route API protected oleh middleware `auth:sanctum`.


## 8. Cara Menjalankan Proyek

### Persyaratan
- PHP >= 8.2
- Composer
- Node.js (NPM)
- Database (SQLite untuk lokal cukup)

### Langkah dasar

1. `composer install`
2. `npm install`
3. Salin file environment:
   - `copy .env.example .env`
4. Generate app key:
   - `php artisan key:generate`
5. Jalankan migrasi dan seeder:
   - `php artisan migrate --seed`

### Menjalankan server

- Backend: `php artisan serve`
- Frontend / Vite: `npm run dev`

Jika ingin menggunakan script siap pakai:
- `composer run setup` — setup awal + migrate + build
- `composer run dev` — jalankan laravel server + queue + vite secara bersamaan (jika environment mendukung)


## 9. Catatan Penting untuk Menjelaskan ke Orang Lain

- Proyek ini bukan aplikasi CMS biasa. Ini adalah sistem internal untuk memonitor organisasi, proyek, dan tugas secara terpusat.
- Backend Laravel bertanggung jawab pada otentikasi, data model, dan rendering halaman Inertia.
- Frontend React dirender sebagai Single Page Application dengan Inertia, jadi UX terasa modern tanpa menulis API penuh untuk halaman internal.
- Konsep role-based digunakan untuk membedakan akses superadmin, admin, manager, dan worker.
- `config/bizecore.php` menyimpan identitas perusahaan agar branding dan role bisa dikelola tanpa ubah kode frontend.
- Seed data sudah memberikan contoh pengguna, divisi, dan tugas sehingga demo bisa langsung terlihat.


## 10. Ringkasan Singkat

Bizecore Lite adalah aplikasi manajemen organisasi dengan:
- public landing page
- dashboard admin
- manajemen karyawan, divisi, proyek, tugas, user
- laporan bug
- single app architecture dengan Laravel + React/Inertia
- seed data demo yang lengkap

Jika kamu menjelaskan ke orang lain, katakan bahwa proyek ini menunjukkan cara membangun aplikasi web modern yang menggabungkan backend PHP tradisional dengan frontend React tanpa memisahkan full-stack menjadi dua aplikasi terpisah.
