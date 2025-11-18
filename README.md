# Project Awal QA: Membongkar Fitur Login Tokopedia!

Hai! Nama saya **Aqila Putri**, dan saya sedang dalam perjalanan untuk menjadi QA Manual Tester & Technical Writer.

Saya percaya bahwa menemukan *bug* itu asyik! Ini adalah studi kasus pertama saya untuk melatih *mindset* QA: **menganalisis fitur Login di Aplikasi Tokopedia.**

---

## Kenapa Fitur Login?

Login adalah gerbang utama. Kalau pintunya error, pengguna nggak akan bisa masuk. Saya menganalisis ini untuk memastikan alur masuk pengguna itu mulus, aman, dan nggak bikin stres.

### **Fitur yang Saya Uji:**
- Login dengan Email/No. HP
- Login dengan Akun Google
- Lupa Password
- Registrasi Akun Baru

---

## TEST CASE yang Saya Susun

Di bawah ini adalah beberapa skenario pengujian yang saya susun. Tujuannya bukan cuma ngecek kalau fiturnya *berfungsi* (fungsionalitas), tapi juga ngecek kalau fiturnya *nggak rusak* (negatif test) saat di-klik aneh-aneh.

### **A. UJI COBA LOGIN DASAR**

| ID Test | Skenario Pengujian | Hasil yang Saya Harapkan | Status Simulasi |
| :--- | :--- | :--- | :--- |
| **TC-001** | Login sukses (Email & Password Benar) | Pengguna langsung masuk ke Halaman Utama. | ✔️ Passed |
| **TC-002** | **Negatif Test:** Password Salah | Muncul *error message* yang jelas: "Email atau Password Salah." | ✔️ Passed |
| **TC-003** | **Negatif Test:** Email Belum Terdaftar | Muncul pesan: "Akun belum ditemukan. Silakan Daftar." | ✔️ Passed |
| **TC-004** | **Input Validasi:** Input email dengan format yang SALAH (misal: tanpa @ atau .com). | Tombol 'Lanjut' tetap non-aktif/berwarna abu-abu sampai formatnya benar. | ✔️ Passed |

### **B. UJI COBA LOGIN VIA GOOGLE (Pihak Ketiga)**

| ID Test | Skenario Pengujian | Hasil yang Saya Harapkan | Status Simulasi |
| :--- | :--- | :--- | :--- |
| **TC-005** | Login sukses menggunakan Akun Google (sudah *login* di HP). | Muncul *pop-up* persetujuan sebentar, lalu pengguna langsung masuk. | ✔️ Passed |
| **TC-006** | **Negatif Test:** Membatalkan *pop-up* otentikasi Google. | Aplikasi kembali ke halaman Login awal, tidak terjadi *crash*. | ✔️ Passed |

### **C. UJI COBA LUPA PASSWORD**

| ID Test | Skenario Pengujian | Hasil yang Saya Harapkan | Status Simulasi |
| :--- | :--- | :--- | :--- |
| **TC-007** | Mengirim permintaan Lupa Password untuk email yang **terdaftar**. | Muncul notifikasi sukses dan email tautan *reset* masuk ke kotak masuk pengguna. | ✔️ Passed |
| **TC-008** | Mengubah password dan berhasil login dengan password baru. | Password lama *sudah tidak bisa* digunakan lagi. | ✔️ Passed |

---

## TEMUAN & SARAN (Sebagai Calon QA)

Setelah menganalisis alurnya, ini beberapa *feedback* yang bisa saya berikan. Ini bukan *bug* besar, tapi lebih ke saran agar aplikasi lebih "bersahabat":

### **1. Saran *Usability* (Kemudahan Pengguna)**

* **SARAN:** Ditambahkan tombol **"Show Password"** (ikon mata) di kolom *input* password.
* **Kenapa:** Karena pengguna sering salah ketik (*typo*) password. Tombol ini membantu mengurangi frustrasi dan kesalahan saat *login*.

### **2. Saran Keamanan Dasar**

* **SARAN:** Perlu dicek apakah sistem sudah membatasi jumlah percobaan *login* yang gagal dalam waktu cepat (misalnya, maksimal 5 kali coba dalam 5 menit).
* **Kenapa:** Ini penting untuk mencegah *hacker* mencoba-coba password (*Brute Force Attack*).

### **3. Saran Penulisan (*Technical Writing* Aspect)**

* **SARAN:** Pastikan semua *error message* (misalnya: "Kata sandi salah") ditulis dengan bahasa yang sama di semua *platform* (Web dan Aplikasi).

---

## Tahap Selanjutnya

Proyek ini membuat saya sadar betapa detailnya pekerjaan QA. Saya akan lanjut membuat *test case* untuk fitur-fitur lain dan memulai belajar Bahasa Mandarin secara intensif (HSK 1) agar bisa berkarir di perusahaan teknologi Tiongkok!

Terima kasih sudah mampir! Silakan cek *repo* saya yang lain untuk *user manual* dan contoh terjemahan Mandarin saya.

---
