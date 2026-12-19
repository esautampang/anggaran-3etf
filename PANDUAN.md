# Panduan Pasang Anggaran & 3-ETF (Gratis)

Isi paket ini:
- `index.html` — Aplikasi utama Zero-Based Budgeting, Dana Darurat, & 3-ETF
- `manifest.json` — Identitas aplikasi PWA (nama, warna tema, ikon)
- `sw.js` — Service Worker untuk caching aplikasi
- `icon-192.png` & `icon-512.png` — Ikon layar utama Android

## Cara 1: Upload ke Netlify Drop (Paling Cepat)
1. Ekstrak file ZIP ini sehingga menjadi satu folder berisi semua file di atas.
2. Buka https://app.netlify.com/drop di browser (buat akun gratis jika diminta agar tautan permanen).
3. Seret & lepas (**drag & drop**) seluruh folder hasil ekstrak ke kotak upload Netlify Drop.
4. Setelah selesai, kamu akan mendapatkan tautan HTTPS pribadi (contoh: `https://nama-acak.netlify.app`).
5. Buka tautan tersebut di **Chrome Android**, ketuk menu titik tiga (⋮), lalu pilih **Instal aplikasi / Tambahkan ke layar utama**.

## Cara 2: Bungkus Jadi File `.apk` via PWABuilder
1. Salin tautan HTTPS dari Netlify Drop tadi.
2. Buka https://www.pwabuilder.com/.
3. Tempel tautan HTTPS kamu di kolom URL, lalu klik **Start**.
4. Setelah skor PWA selesai diperiksa, klik **Package for stores** → pilih **Android** → pilih opsi download **APK / test package** (atau sesuai panduan yang muncul di layar).
5. Unduh dan pasang APK di HP Android kamu (izinkan *Install unknown apps* jika diminta).

## Catatan Data
- Semua data keuangan tersimpan secara lokal di perangkat (`localStorage`), tanpa server & tanpa biaya langganan.
- Selalu gunakan tombol **Backup** di pojok kanan atas aplikasi untuk menyimpan file JSON cadangan secara berkala (terutama sebelum menghapus cache browser atau ganti HP).
- Pertama kali dibuka, aplikasi membutuhkan koneksi internet untuk memuat Tailwind, Chart.js, dan ikon Lucide.
