# Al-Qur'an Digital — Android WebView

Proyek Android sederhana yang membungkus https://alquran.vaozee.workers.dev/ menjadi aplikasi Android.

## Fitur
- Branding aplikasi Al-Qur'an Digital dengan ikon launcher hijau-emas
- Splash screen sederhana dengan identitas visual Islami
- Membuka website dalam aplikasi (WebView)
- JavaScript dan penyimpanan browser aktif
- Audio/media playback
- Izin lokasi Android untuk fitur lokasi website
- Unduhan melalui Download Manager
- Tombol kembali Android mengikuti navigasi web

## Membuat APK gratis melalui GitHub Actions
1. Buat akun GitHub jika belum punya.
2. Buat repository baru, misalnya `alquran-android`.
3. Unggah seluruh isi folder proyek ini ke repository (bukan folder ZIP-nya).
4. Buka tab **Actions** dan jalankan workflow **Build APK**.
5. Setelah selesai, buka hasil run workflow dan unduh artifact `alquran-digital-debug-apk`.
6. Ekstrak ZIP artifact. File APK ada di dalamnya. Instal di Android (mungkin perlu mengizinkan instalasi dari sumber tersebut).

## Build lokal
Buka proyek ini dengan Android Studio terbaru, tunggu Gradle Sync, lalu pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Catatan penting
- Proyek ini adalah pembungkus WebView; konten dan layanan utama tetap dimuat dari internet.
- Website perlu koneksi internet. Fitur offline hanya tersedia sejauh website menyediakan penyimpanan/offline sendiri.
- APK debug cocok untuk uji coba pribadi. Untuk distribusi publik/Play Store, buat signing release dan tinjau kebijakan Google Play.
- Nama paket: `dev.vaozee.alquran`.
