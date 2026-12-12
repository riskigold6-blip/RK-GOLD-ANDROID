RK GOLD ANDROID - PROTOTIPE 0.1.0

PENTING:
Ini adalah prototipe tampilan awal yang dapat dibangun menjadi APK melalui GitHub Actions.
Belum ada koneksi harga XAUUSD langsung, mesin deteksi Supply & Demand, sinyal BUY/SELL,
perhitungan Entry/SL/TP, notifikasi harga, login IB, atau rekam hasil trading.
Jangan gunakan sebagai alat keputusan trading atau tawarkan ke klien sebelum fitur-fitur
tersebut dibuat dan diuji.

CARA BUILD ONLINE (setelah folder proyek diunggah ke repository GitHub):
1. Buka repository GitHub.
2. Pilih tab Actions.
3. Pilih workflow "Build RK GOLD APK".
4. Tekan Run workflow, lalu Run workflow lagi.
5. Tunggu sampai proses selesai dengan tanda centang hijau.
6. Buka hasil run dan unduh artifact bernama RK-GOLD-APK.
7. Ekstrak ZIP artifact; file APK di dalamnya bernama app-debug.apk.

Aplikasi menggunakan Android Gradle Plugin 8.7.3, Gradle 8.9, Java 17, compile SDK 35.
