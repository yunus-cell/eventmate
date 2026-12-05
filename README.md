# EventMate

Aplikasi Android (Kotlin + XML) untuk mengelola acara kampus dengan tiga peran: **Peserta**, **Panitia**, dan **Admin**.

- Versi: 2.0 (versionCode 2) | Package: `com.eventmate.app` | Android 10 (API 29) ke atas
- Unduh APK: lihat halaman **Releases**
- Kebijakan privasi: https://yunus-cell.github.io/eventmate/

## Fitur
- **Peserta:** lihat acara dan cuaca, daftar dan bayar (simulasi), tiket QR (simpan ke galeri atau kirim ke email), isi evaluasi
- **Panitia:** pindai tiket dengan kamera atau kode manual, kerjakan tugas divisi
- **Admin:** buat dan publikasikan acara, bagi tugas, catat anggaran, laporan dan ekspor PDF

## Keamanan
Data tersimpan di perangkat. Kata sandi disimpan sebagai hash PBKDF2-HMAC-SHA256 dengan salt. Izin: Kamera (opsional) dan Internet (cuaca Open-Meteo).

Dikembangkan oleh Yunus Nabil Fahrezi (TI-5B, UIN Walisongo Semarang) untuk Tugas 6 Pengembangan Aplikasi Perangkat Bergerak.
