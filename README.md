# 🍏 SiNutri
**Solusi Cerdas Pemantauan dan Analisis Gizi Anak Terpadu**

![Versi](https://img.shields.io/badge/version-1.0.0-blue.svg) ![Flutter](https://img.shields.io/badge/Flutter-%5E3.6.0-02569B?logo=flutter) ![Laravel](https://img.shields.io/badge/Laravel-Backend-FF2D20?logo=laravel)

**Disusun oleh:** Tim Gemastik SiNutri 2026

---

## 📑 Daftar Isi
1. [Pengenalan Aplikasi](#-pengenalan-aplikasi)
2. [Arsitektur Aplikasi](#-arsitektur-aplikasi)
3. [Teknologi & Framework](#-teknologi--framework)
4. [Alur Algoritma (Flow)](#-alur-algoritma-flow)
5. [Struktur Repositori](#-struktur-repositori)
6. [Panduan Penggunaan Lengkap](#-panduan-penggunaan-lengkap)

---

## 🚀 Pengenalan Aplikasi
**SiNutri** adalah aplikasi cerdas yang dirancang untuk membantu para orang tua memantau dan menganalisis asupan gizi anak secara akurat dan mudah. Dilengkapi dengan teknologi Artificial Intelligence (AI) untuk pemindaian nutrisi dan chatbot pintar (konsultasi gizi), SiNutri hadir untuk mencegah stunting dan menjaga tumbuh kembang anak agar tetap optimal.

---

## 🏗️ Arsitektur Aplikasi

Sistem aplikasi SiNutri dibagi menjadi dua bagian utama (Frontend dan Backend) yang saling berkomunikasi melalui antarmuka REST API.

### 1. Frontend Architecture (Mobile App)
Frontend dibangun menggunakan **Flutter** dengan pendekatan arsitektur berbasis fitur (*Feature-First Architecture*). Pola ini memungkinkan pengelolaan *state* dan *view* yang lebih modular, efisien, dan mudah dirawat.
*   **Presentational Layer (Views):** Berisi *User Interface* (UI) yang dibangun menggunakan *widgets* Flutter. Layer ini reaktif terhadap perubahan *state*.
*   **State Management Layer (Providers):** Menggunakan **Riverpod** sebagai pusat manajemen *state*, di mana logika aplikasi dan integrasi API diproses agar UI tetap sinkron.
*   **Routing:** Menggunakan **GoRouter** untuk navigasi antar halaman (*screen*) dengan manajemen *stack* yang aman.

### 2. Backend Architecture (API Service)
Backend dibangun menggunakan framework **Laravel (PHP)** dengan pola arsitektur MVC (Model-View-Controller) yang dioptimalkan untuk menyediakan RESTful API:
*   **Controllers:** Menangani alur *request/response* dari Frontend.
*   **Models & ORM (Eloquent):** Merepresentasikan struktur database relasional (MySQL) seperti Data Pengguna, Profil Ibu, Riwayat Nutrisi, dan Hasil Pindai.
*   **Authentication:** Mengamankan *endpoint* API menggunakan Token Bearer (Sanctum/JWT) untuk memastikan kerahasiaan data pengguna.

---

## 🛠️ Teknologi & Framework

Aplikasi SiNutri dibangun di atas teknologi terkini untuk menjamin performa, keamanan, dan skalabilitas:

| Bagian | Teknologi / Library | Fungsi Utama |
| :--- | :--- | :--- |
| **Frontend Mobile** | **Flutter SDK (Dart)** | Kerangka utama pembuatan aplikasi lintas platform. |
| | **Riverpod** | Manajemen status aplikasi yang aman dan efisien. |
| | **GoRouter** | Sistem *routing* dan navigasi aplikasi. |
| | **Google Generative AI** | Mesin pintar di balik fitur **Chatbot Konsultasi** SiNutri. |
| | **FL Chart** | Library visualisasi untuk merender grafik gizi interaktif. |
| | **Shared Preferences** | Penyimpanan cache lokal untuk sesi dan pengaturan. |
| **Backend API** | **Laravel (PHP)** | Framework Backend yang tangguh & aman. |
| | **MySQL** | Sistem Manajemen Basis Data Relasional (RDBMS). |

---

## 🔄 Alur Algoritma (Flow)

Alur logika dari fitur-fitur utama SiNutri adalah sebagai berikut:

1.  **Autentikasi & Personalisasi:**
    *   Pengguna (Ibu/Orang Tua) melakukan registrasi atau login. Sistem akan memverifikasi (OTP/Email) dan mengeluarkan token sesi dari Backend.
    *   Pengguna melengkapi profil anak (berat badan, tinggi badan, usia) sebagai *baseline* (patokan) perhitungan nutrisi harian.
2.  **Pemindaian Nutrisi (AI Scan):**
    *   Pengguna memfoto makanan melalui aplikasi.
    *   Gambar dikompresi di FE dan dikirimkan ke BE / Layanan AI.
    *   Algoritma mengidentifikasi jenis makanan dan mengestimasi nilai kalori, protein, lemak, dan vitamin.
    *   Hasil disimpan secara lokal dan dikirim ke database untuk direkam dalam "Riwayat Harian".
3.  **Visualisasi Data (Grafik Pertumbuhan):**
    *   Frontend meminta akumulasi data gizi (harian/mingguan) ke Backend.
    *   Algoritma BE melakukan kalkulasi komparatif antara asupan nutrisi riil vs *AKG (Angka Kecukupan Gizi)* ideal berdasarkan usia anak.
    *   Frontend memvisualisasikan hasilnya dengan **FL Chart**.
4.  **Chatbot Asisten Pintar:**
    *   Pengguna memasukkan keluhan/pertanyaan.
    *   Input pengguna diproses menggunakan model **Google Generative AI** beserta konteks profil kesehatan anak.
    *   Model memberikan saran medis awal, tips menu masakan, atau rekomendasi tindakan.

---

## 📁 Struktur Repositori

```text
📦 12. Gemastik 2026
 ┣ 📂 sinutri (Frontend - Mobile App)
 ┃ ┣ 📂 lib
 ┃ ┃ ┣ 📂 core          # Konstanta, konfigurasi, tema, dan utilities
 ┃ ┃ ┣ 📂 features      # Fitur aplikasi (Auth, Dashboard, Scan, Chatbot, Profile, dll.)
 ┃ ┃ ┣ 📂 routes        # Konfigurasi navigasi (app_routes.dart)
 ┃ ┃ ┗ 📜 main.dart     # Entry point aplikasi Flutter
 ┃ ┗ 📜 pubspec.yaml    # Dependensi Frontend
 ┃
 ┗ 📂 sinutri-backend (Backend - API Service)
   ┣ 📂 app
   ┃ ┗ 📂 Http/Controllers/API # Logika REST API
   ┣ 📂 database        # Skema dan migrasi database
   ┣ 📂 routes          # Endpoint (api.php)
```

---

## 📱 Panduan Penggunaan Lengkap

Berikut adalah langkah-langkah detail cara menggunakan aplikasi SiNutri, dari instalasi hingga pemanfaatan fitur utama:

### A. Persiapan dan Instalasi
1.  **Unduh Aplikasi:** Instal file APK **SiNutri.apk** pada perangkat Android Anda (Minimal versi Android 5.0 / API 21).
2.  **Buka Aplikasi:** Anda akan disambut oleh halaman *Onboarding* dan *Splash Screen*.

### B. Registrasi & Autentikasi
1.  Klik tombol **Daftar/Register**.
2.  Masukkan data yang diperlukan (Email, Kata Sandi, dan Nama Lengkap).
3.  Setelah berhasil, lakukan proses **Login** menggunakan akun yang baru saja dibuat.

### C. Melengkapi Profil
1.  Setelah login pertama kali, masuk ke menu **Profil**.
2.  Pilih **Edit Profil Ibu** untuk mengatur data ibu.
3.  Masukkan informasi pertumbuhan Anak di halaman khusus pertumbuhan. Data ini penting agar AI dapat memberikan rekomendasi yang akurat.

### D. Menggunakan Fitur Utama
*   📊 **Dashboard (Beranda):**
    Halaman ini merupakan ringkasan utama harian. Anda dapat melihat apakah asupan kalori hari ini sudah terpenuhi (divisualisasikan dengan persentase dan bar grafik).
*   📷 **Pemindai Makanan (Scan Result):**
    Klik ikon kamera/scan di tengah layar. Arahkan kamera ke makanan anak Anda, dan AI akan otomatis menghitung perkiraan kandungan gizi (Protein, Lemak, Karbohidrat). Simpan hasil scan untuk dicatat pada riwayat hari ini.
*   📈 **Rekap Mingguan & Grafik (Nutrition Graph & Weekly Recap):**
    Buka tab Grafik untuk melihat riwayat asupan gizi anak dari hari ke hari dalam format kurva visual yang mudah dipahami.
*   🤖 **Tanya Ahli (Chatbot Gizi):**
    Pilih menu Chatbot. Ketikkan keluhan atau minta rekomendasi. Contoh: *"Anak saya berumur 3 tahun sedang susah makan sayur, adakah alternatif resep sehat?"* AI akan menjawab secara personal berdasarkan ilmu gizi terapan.
*   ⏳ **Riwayat Detail (History Detail):**
    Digunakan untuk melihat seluruh makanan apa saja yang telah dikonsumsi dan dicatat pada hari-hari sebelumnya.

---
*© 2026 Tim Gemastik SiNutri. All rights reserved.*
