# sitrepGO! · Build APK Android Otomatis via GitHub Actions

Proyek ini sudah siap dikompilasi menjadi file **`.apk`** langsung di server GitHub tanpa perlu menginstall Android Studio di laptop/PC.

## Isi Proyek
- `www/` — Aplikasi web `sitrepGO!` (versi `2026.12.23.23`)
- `resources/icon.png` — Ikon aplikasi `sitrepGO!` (1024×1024)
- `resources/splash.png` — Layar pembuka (splash screen) warna navy
- `capacitor.config.json` & `package.json` — Konfigurasi Android Capacitor
- `.github/workflows/build-apk.yml` — Workflow otomatis GitHub Actions

## Langkah Membuat APK di GitHub (Gratis)
1. Login ke [GitHub](https://github.com) lalu buat repository baru (mis. `sitrepgo-app`, boleh **Private** atau **Public**).
2. Upload **semua isi** folder hasil ekstrak ZIP ini ke repository tersebut (pastikan folder `.github/workflows/build-apk.yml` ikut ter-upload).
   - *Tips:* Jika upload lewat browser GitHub, file/folder yang diawali titik (`.github`) kadang tersembunyi. Paling aman gunakan **GitHub Desktop**, `git push`, atau buat file baru lewat tombol **Add file → Create new file** dan ketik path `.github/workflows/build-apk.yml`.
3. Buka tab **Actions** di repository GitHub kamu.
4. Klik workflow **Build Android APK (sitrepGO!)** → klik **Run workflow** (atau otomatis berjalan setiap ada `push` ke branch `main`).
5. Tunggu sekitar 3–5 menit sampai muncul tanda centang hijau ✅.
6. Klik hasil run tersebut → gulir ke bagian **Artifacts** → unduh **`sitrepGO-android-apk`** (berisi `app-debug.apk`).
7. Ekstrak ZIP artifact dan install **`app-debug.apk`** di HP Android kamu.

## Izin yang Sudah Disiapkan Otomatis
- **Internet** (koneksi ke Google Apps Script, cuaca, berita, peta)
- **GPS / Lokasi** (Laporan Kejadian & Kirim Lokasi di Chat Relawan)
- **Kamera & Galeri** (Foto Laporan & Chat Relawan)
- **Mikrofon** (Voice Note Chat Relawan)
