# Product Requirement Analysis (Analisis Kebutuhan)

**Fitur:** Login & Registrasi Tokopedia
**Analisis Oleh:** Aqila Putri
**Tanggal:** 18 November 2025

## 1. Tujuan Bisnis (Business Goal)
Fitur Login adalah gerbang utama. Tujuannya adalah memastikan pengguna (Buyer/Seller) bisa masuk ke akun mereka dengan **cepat**, **aman**, dan **tanpa hambatan**, sehingga transaksi jual-beli bisa terjadi.

## 2. User Persona (Siapa yang pakai?)
* **Ibu Rumah Tangga:** Gaptek, butuh login yang simpel (misal: pakai nomor HP/OTP).
* **Anak Muda:** Ingin cepat, biasanya pakai Google Login (Social Login).
* **Seller:** Butuh keamanan tinggi (password + PIN).

## 3. Acceptance Criteria (Kriteria Penerimaan)
Fitur dianggap "Lulus" jika:
1.  User bisa login menggunakan **Email & Password** yang terdaftar.
2.  User bisa login menggunakan **Nomor HP** (OTP).
3.  User bisa login menggunakan **Google Account** (Third Party).
4.  Sistem menolak login jika format email salah (Validasi Input).
5.  Sistem memberikan pesan error yang jelas jika password salah.
6.  Proses login tidak memakan waktu lebih dari 5 detik (Performance).

---
*Dokumen ini menjadi acuan saya dalam membuat Test Case.*