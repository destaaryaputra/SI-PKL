# SI-PKL

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Laravel_Sanctum-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Sanctum">
  <img src="https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white" alt="OpenStreetMap">
  <br>
  <img src="https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" alt="Status">
</p>

**Sistem Informasi Pencari Lokasi Praktik Kerja Lapangan** berbasis mobile yang membantu siswa menemukan lokasi PKL, mengelola pengajuan, dan memudahkan sekolah dalam verifikasi serta manajemen data mitra industri.

---

## ✨ Fitur Utama

### 👨‍🎓 **Siswa**
| Fitur | Deskripsi |
|-------|-----------|
| 🔐 **Autentikasi** | Login menggunakan NIS & password, token Sanctum, session persist |
| 🗺️ **Peta Interaktif** | flutter_map + OpenStreetMap, 13+ marker industri, popup detail, current location |
| 🔍 **Pencarian & Filter** | Search nama industri real-time, filter jurusan multi-select (bottom sheet) |
| 📍 **Detail Industri** | Logo, alamat, kuota dinamis (Maks/Terpakai/Sisa), jurusan, riwayat penempatan |
| 📝 **Pengajuan PKL** | Dialog konfirmasi, validasi kuota & jurusan & pengajuan aktif, DB transaction + lockForUpdate |
| 📋 **Status & Riwayat** | Tab filter: Semua/Menunggu/Disetujui/Ditolak, pull-to-refresh, group per tahun |
| 👤 **Profil** | Info pengguna, logout |

### 👨‍💼 **Admin**
| Fitur | Deskripsi |
|-------|-----------|
| 📊 **Dashboard Statistik** | 4 kartu statistik + 5 grafik (donat, batang, top 5, sebaran jurusan, meter kuota) |
| ✅ **Kelola Pengajuan** | Daftar + badge status, detail lengkap, approve/reject dengan catatan wajib, update kuota otomatis |
| 👥 **CRUD Data** | Data Siswa, Jurusan, Industri (multi-select jurusan, koordinat, upload logo) |

---

## 🏗️ Arsitektur Sistem

```mermaid
graph LR
    A[Flutter Mobile/Web] -->|REST API + Sanctum Token| B[Laravel Backend]
    B --> C[(SQLite/MySQL)]
    B --> D[OpenStreetMap/Overpass API]
```

**Teknologi:**
- **Frontend:** Flutter 3.24+, Dart 3.5+, flutter_map, latlong2, CustomPaint Charts, shared_preferences, url_launcher
- **Backend:** Laravel 12, PHP 8.2, Sanctum, Eloquent ORM
- **Database:** SQLite (dev) / MySQL (production)
- **Peta:** OpenStreetMap (gratis, no API key) + Overpass API (tempat sekitar)

---

## 📦 Struktur Repository

```
SI-PKL/
├── .github/workflows/     # CI/CD Pipeline (GitHub Actions)
├── backend/               # Laravel REST API
├── mobile/                # Flutter Android/Web
├── laporan/               # Laporan progress mingguan (1-10) + generator
├── README.md
└── LICENSE
```

---

## 🚀 Quick Start

### Prasyarat
- PHP 8.2+, Composer
- Flutter SDK 3.13+, Dart 3.5+
- Android SDK / Chrome
- SQLite (dev) atau MySQL (production)

### Backend (Laravel)
```powershell
cd backend
Copy-Item .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve --host=127.0.0.1 --port=8000
```
> Akses: `http://127.0.0.1:8000`

### Frontend (Flutter)
```powershell
cd mobile
flutter pub get
flutter analyze
flutter test
flutter run -d chrome        # Web
flutter run                  # Android Emulator
```

**Konfigurasi API** di `mobile/lib/config/api_config.dart`:
| Platform | Base URL |
|----------|----------|
| Chrome | `http://127.0.0.1:8000/api` |
| Android Emulator | `http://10.0.2.2:8000/api` |
| Perangkat Fisik | IP LAN komputer (--dart-define=API_IP=...) |

---

## 🔐 Akun Demo

| Role | NIS | Password |
|------|-----|----------|
| Siswa | `2413025058` | `password` |
| Admin | `ADMIN001` | `password` |

> ⚠️ **Ganti password sebelum deployment ke server publik!**

---

## 📱 Download APK

[![Download APK](https://img.shields.io/badge/Download-APK-blue?style=for-the-badge&logo=android)](https://github.com/destaaryaputra/SI-PKL/releases/latest/download/SI-PKL-v1.0.0.apk)

**Release**: [GitHub Releases](https://github.com/destaaryaputra/SI-PKL/releases/latest) — `SI-PKL-v1.0.0.apk` (~56 MB)

Atau build sendiri:
```powershell
cd mobile
flutter build apk --release
# Output: mobile/build/app/outputs/flutter-apk/app-release.apk
```

## 🌐 Landing Page

The public project introduction page is maintained in [`landing/`](landing/). The
`Deploy landing page` GitHub Actions workflow publishes this static directory to
GitHub Pages when changes reach `main`. Set the repository's Pages build source
to **GitHub Actions** in **Settings → Pages**; the published URL appears in the
successful workflow run.

---

## 🗃️ Database Schema

| Tabel | Deskripsi |
|-------|-----------|
| `pengguna` | User (siswa & admin), login via NIS, role |
| `jurusan` | Jurusan sekolah (TKJ, RPL, dll) |
| `industri` | Mitra PKL — nama, alamat, lat/long, logo, kuota |
| `industri_jurusan` | Pivot many-to-many industri ↔ jurusan |
| `pengajuan_pkl` | Pengajuan siswa — status: `menunggu` / `disetujui` / `ditolak` |

**Logika Kuota:** `kuota_maksimal - (pengajuan_menunggu + pengajuan_disetujui)` — dihitung realtime, transaksi dengan `lockForUpdate()` mencegah race condition.

---

## 🔌 API Endpoints (Ringkas)

| Method | Endpoint | Auth | Deskripsi |
|--------|----------|------|-----------|
| `POST` | `/api/login` | ❌ | Login siswa/admin |
| `POST` | `/api/logout` | ✅ | Logout |
| `GET` | `/api/profil` | ✅ | Profil user aktif |
| `GET` | `/api/industri` | ✅ | Daftar & pencarian mitra + filter jurusan |
| `GET` | `/api/industri/{id}` | ✅ | Detail mitra + sisa kuota + jurusan |
| `GET` | `/api/tempat-sekitar` | ✅ | Pencarian OSM/Overpass (shop/office/craft) |
| `GET` | `/api/pengajuan` | ✅ (Siswa) | Riwayat pengajuan siswa login |
| `POST` | `/api/pengajuan` | ✅ (Siswa) | Ajukan PKL (validasi kuota + jurusan + lock) |
| `GET` | `/api/admin/pengajuan` | ✅ (Admin) | Semua pengajuan + filter status |
| `PATCH` | `/api/admin/pengajuan/{id}/setujui` | ✅ (Admin) | Setujui + catatan wajib + update kuota |
| `PATCH` | `/api/admin/pengajuan/{id}/tolak` | ✅ (Admin) | Tolak + catatan wajib |

> Semua endpoint kecuali `/login` membutuhkan **Bearer Token** Sanctum.

---

## 🧪 Testing

```powershell
# Backend
cd backend
php artisan test          # 31 tests, 98 assertions

# Frontend
cd mobile
flutter analyze           # 0 issues
flutter test
flutter build web
```

---

## 🔄 CI/CD Pipeline

Project menggunakan **GitHub Actions** (`.github/workflows/ci-cd.yml`):

| Job | Trigger | Aksi |
|-----|---------|------|
| `backend-tests` | Push/PR ke `main` | PHPUnit, PHPStan, Laravel Pint |
| `flutter-tests` | Push/PR ke `main` | Analyze, Test, Build Web & APK |
| `deploy` | Push ke `main` (success) | SSH → HelioHost, migrate, cache |
| `release` | Tag `v*` | Auto-create Release + upload APK |

**Setup Secrets** di GitHub → Settings → Secrets → Actions:
| Secret | Deskripsi |
|--------|-----------|
| `HELIOHOST_SSH_HOST` | IP/domain HelioHost |
| `HELIOHOST_SSH_USER` | Username SSH |
| `HELIOHOST_SSH_KEY` | Private key (tanpa passphrase) |
| `HELIOHOST_SSH_PORT` | Port SSH (default 22) |

---

## 🔒 Keamanan

- ✅ Jangan commit `.env`
- ✅ Token/password production **jangan** di repo
- ✅ Password unik untuk deployment
- ✅ Batasi akses DB production
- ✅ HTTPS wajib di production
- ✅ Rate limiting login (5x/menit per NIS+IP)
- ✅ CORS dikonfigurasi via middleware
- ✅ Path traversal protection untuk logo

---

## 📊 Status Project

| Modul | Status |
|-------|--------|
| Autentikasi & Role | ✅ Done |
| Peta & Marker Industri | ✅ Done |
| Pengajuan PKL + Validasi Kuota | ✅ Done |
| Status & Riwayat | ✅ Done |
| Dashboard Admin + Grafik | ✅ Done |
| CRUD Admin (Siswa/Jurusan/Industri) | ✅ Done |
| Deployment Production (HelioHost) | ✅ Done |
| UAT (5 User, 13 Skenario) | ✅ Done |
| User Guide & Deployment Checklist | ✅ Done |
| Laporan Mingguan (1-10) | ✅ Done |

**Versi Saat Ini:** `v1.0.0` — MVP Aktif, siap production.

---

## 📄 Laporan Project

Laporan progress mingguan tersedia di folder [`laporan/OUTPUT/`](laporan/OUTPUT/):
- Minggu 1-4: Fondasi, Backend, Mobile, Core Features
- Minggu 5-6: Deployment, UAT, Dokumentasi
- Minggu 7-8: Testing, Hardening, Optimization
- Minggu 9-10: UAT Final, Final Docs, Handover

Format: **Times New Roman 12pt, Spacing 1.5**, cover UNILA, struktur BAB I-VI.

---

## 👨‍💻 Author

**Desta Arya Putra** (2413025058)  
Pendidikan Teknologi Informasi — Universitas Lampung  
Dosen: Ghea Chandra Surawan, M.Pd.

---

## 📜 License

MIT License — bebas digunakan, dimodifikasi, dan didistribusikan.

---

<p align="center">
  Dibangun dengan ❤️ untuk memudahkan siswa & sekolah dalam manajemen PKL
</p>
