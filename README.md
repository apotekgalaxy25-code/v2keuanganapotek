# Keuangan Apotek Harian (Android)

Cara membuat APK lewat GitHub:
1. Buat repository baru di github.com (boleh private).
2. Unggah semua isi folder ini (termasuk folder `.github`, `www`, `icons`) ke repository, cabang `main`.
3. Buka tab **Actions**. Build berjalan otomatis (sekitar 5 menit). Bisa juga dijalankan manual lewat **Build APK > Run workflow**.
4. Setelah hijau, buka run tersebut, bagian **Artifacts**, unduh **Keuangan-Apotek-APK**. Ekstrak zip, pasang `app-debug.apk` di HP (izinkan "Instal dari sumber tidak dikenal").

Mengganti ikon: ganti file di `icons/mipmap-*` atau buat ulang dari `resources/icon-source.png`.
Mengubah aplikasi: edit `www/index.html`, commit, APK baru dibuat otomatis.
