# BIBZX AUTO TASK — MVP Android

Versi awal ini adalah kerangka aplikasi Android untuk membuka PR.Social di dalam WebView.

## Yang sudah ada
- Membuka `https://pr.social/tasks`
- Tombol Kembali untuk navigasi halaman
- Tombol STOP untuk menghentikan pemuatan halaman
- Tidak meminta aksesibilitas, root, administrator perangkat, SMS, kontak, atau lokasi
- Tidak melakukan follow, like, komentar, atau verifikasi secara otomatis

## Cara build
1. Ekstrak ZIP.
2. Buka folder `BIBZX_AUTO_TASK` menggunakan Android Studio.
3. Pastikan Android SDK Platform 35 dan JDK 17 tersedia.
4. Tunggu Gradle Sync.
5. Pilih Build > Build APK(s).
6. APK debug biasanya berada di `app/build/outputs/apk/debug/app-debug.apk`.

## Catatan
- Ini adalah source project, bukan APK siap pasang.
- Situs dapat membatasi login atau penggunaan melalui WebView. Jika demikian, gunakan browser resmi melalui tautan eksternal; jangan memasukkan kredensial ke aplikasi yang tidak dipercaya.
- Tugas follow/like/comment tetap harus dilakukan secara manual dan sesuai aturan platform.
