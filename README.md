# 🚀 Portofolio QA Manual: Analisis Login Tokopedia

**Oleh: Aqila Putri**
*Aspiring QA Engineer & Technical Writer*

---

## 📖 Tentang Proyek Ini
Repository ini adalah dokumentasi simulasi pengujian kualitas (*Quality Assurance*) pada fitur **Login & Registrasi** aplikasi E-Commerce (Studi kasus: Tokopedia). 

Saya melakukan analisis kebutuhan, merancang skenario tes, melakukan eksekusi (simulasi), dan melaporkan *bug* yang ditemukan.

## 📂 Dokumen Utama

| Dokumen | Deskripsi |
| :--- | :--- |
| **[1. Analisis Kebutuhan](docs/01_PRD_Analysis.md)** | Memahami tujuan bisnis dan kriteria penerimaan fitur sebelum testing. |
| **[2. Test Cases (CSV)](test-suite/02_Test_Cases/TC_Login_Scenario.csv)** | **(Inti Project)** 7 Skenario pengujian lengkap (Positif & Negatif). |
| **[3. Laporan Bug](defects/active/BUG-001_GoogleLoginCrash.md)** | Contoh pelaporan *Critical Bug* yang saya temukan saat testing. |
| **[4. Test Strategy](docs/02_Test_Strategy.md)** | Strategi dan *scope* pengujian yang saya gunakan. |

---

## 🗺️ Alur Logika Pengujian (Flowchart)

Berikut adalah logika berpikir saya dalam menyusun *Test Case*, dipetakan menggunakan diagram alur:

*(Pastikan file gambar flowchart sudah ada di folder assets/diagrams, atau biarkan kosong dulu)*
![Login Flowchart](assets/diagrams/login_flow.png)

## 💡 Hasil Temuan (Summary)

Dari 7 skenario yang dijalankan:
* ✅ **6 Pass** (Fitur dasar berjalan lancar)
* ❌ **1 Fail** (Ditemukan Bug Kritis pada Google Login)

Saya merekomendasikan perbaikan segera pada fitur Google Login (BUG-001) sebelum rilis ke produksi, karena ini menghambat pengguna baru untuk masuk.

---
*Repository ini dibuat untuk tujuan pembelajaran dan portofolio.*