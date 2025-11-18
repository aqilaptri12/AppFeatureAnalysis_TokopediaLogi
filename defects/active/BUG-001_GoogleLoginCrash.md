# 🐞 BUG REPORT: Crash Saat Login Menggunakan Google

| ID Bug | Tanggal | Pelapor | Severity | Status |
| :--- | :--- | :--- | :--- | :--- |
| **BUG-001** | 18 Nov 2025 | Aqila Putri | **Critical** | **OPEN** |

## 1. Deskripsi Singkat
Aplikasi Tokopedia mengalami *Force Close* (keluar sendiri) ketika pengguna mencoba login menggunakan opsi "Masuk dengan Google".

## 2. Environment (Lingkungan Tes)
* **Device:** Samsung Galaxy A54
* **OS:** Android 13
* **App Version:** v3.240 (Beta)
* **Koneksi:** WiFi Indihome

## 3. Langkah Reproduksi (Steps to Reproduce)
1.  Buka aplikasi Tokopedia.
2.  Masuk ke halaman Login/Masuk.
3.  Klik tombol **"Masuk dengan Google"**.
4.  Akan muncul *pop-up* pilihan akun Google.
5.  Pilih salah satu akun (contoh: `aqila.test@gmail.com`).
6.  Tunggu proses *loading* sekitar 2 detik.

## 4. Hasil Aktual (Actual Result)
Aplikasi tiba-tiba tertutup (*crash*) dan pengguna kembali ke *Home Screen* HP. Tidak ada pesan error yang muncul.

## 5. Hasil yang Diharapkan (Expected Result)
Seharusnya pengguna berhasil login dan diarahkan ke *Homepage* Tokopedia.

## 6. Lampiran (Evidence)
*(Disini ceritanya Neng melampirkan screenshot, tapi kita tulis placeholder saja)*
> *[Screenshot_Crash_Log.png]*

---
**Analisis Tambahan:**
Kemungkinan ada masalah pada *token verification* antara aplikasi dan Google API. Mohon dicek oleh tim Developer Backend.