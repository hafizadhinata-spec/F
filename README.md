# Chess Assistant Android (starter project)

Target awal: OPPO CPH1819 / Android 8.1 (API 27). Project ini adalah kerangka Android Studio untuk latihan offline dan analisis setelah pertandingan.

## Yang sudah ada
- Activity sederhana untuk memasukkan FEN.
- UCI adapter yang menjalankan executable Stockfish lokal.
- AccessibilityService yang mengumpulkan teks/content-description yang memang diekspos aplikasi melalui accessibility tree. Ini bukan pembaca papan visual universal.
- Floating panel Android untuk status Training/Review.

## Batasan penting
- Accessibility tidak otomatis dapat membaca gambar papan catur. Banyak papan Chess.com digambar sebagai canvas/WebGL dan tidak mengekspos setiap bidak sebagai node accessibility.
- Untuk pengenalan papan dari piksel diperlukan izin MediaProjection (dialog persetujuan Android), computer vision, kalibrasi koordinat papan, dan validasi posisi/FEN. Modul tersebut belum diimplementasikan dalam starter ini.
- Tidak ada auto-click, auto-move, atau petunjuk tersembunyi selama pertandingan kompetitif. Overlay ditujukan untuk latihan offline dan review setelah permainan.
- Stockfish executable tidak disertakan. Binary harus dibangun dari source Stockfish 19 untuk ABI perangkat (umumnya armeabi-v7a pada perangkat Android 8.1 lama, tetapi verifikasi dengan `adb shell getprop ro.product.cpu.abi`). Jangan memakai binary acak.

## Memasang Stockfish 19
1. Ambil source resmi Stockfish versi 19 dari repositori resmi Stockfish.
2. Build untuk Android NDK dan ABI perangkat. Gunakan target/opsi Android yang sesuai dengan source versi tersebut.
3. Pastikan binary dapat dieksekusi dan mendukung protokol UCI.
4. Salin binary ke direktori internal aplikasi dengan nama `stockfish` (filesDir). Untuk pengujian developer, gunakan Android Studio Device Explorer atau tambahkan mekanisme import file yang aman.
5. Jalankan aplikasi, masukkan FEN, lalu tekan Analisis.

## Build APK
1. Buka folder ini melalui Android Studio.
2. Gunakan JDK 17 dan Android Gradle Plugin 8.2.2.
3. Sync Gradle.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug biasanya dibuat di `app/build/outputs/apk/debug/app-debug.apk`.

## Status
Ini source starter yang dapat dibuka di Android Studio, bukan APK terkompilasi. Belum dilakukan build/test pada OPPO CPH1819. Analisis FEN melalui engine berfungsi setelah executable Stockfish 19 yang cocok dipasang.
