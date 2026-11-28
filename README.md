# oNotes by MASIKI

Aplikasi pencatatan order jamaah dan keuangan travel. Dibuat dengan HTML, CSS, JavaScript vanilla; offline-first dan tanpa backend.

## Fitur
- Dashboard omzet, modal, pengeluaran, dan estimasi laba bersih.
- Order per jamaah, batch/rombongan, item jamak, status pembayaran.
- Katalog item dapat diatur: nama, kategori, satuan, modal, harga jual.
- Pengeluaran operasional dengan kategori dan batch.
- Pencarian, filter, detail order, ubah status, hapus transaksi.
- Backup/restore JSON.
- PWA dengan service worker untuk penggunaan offline setelah kunjungan pertama.
- Struktur siap dibungkus Capacitor untuk Android dan iOS.

## Jalankan lokal
Buka `index.html` untuk uji antarmuka dasar. Untuk PWA/service worker, jalankan melalui server lokal (misalnya `npx serve .`) atau deploy ke GitHub Pages/hosting HTTPS.

## Deploy ke GitHub Pages
1. Buat repository baru.
2. Upload seluruh isi folder ini ke root repository.
3. Aktifkan **Settings → Pages → Deploy from a branch → main / root**.
4. Buka URL HTTPS yang diberikan GitHub Pages.

## Build native dengan Capacitor
Prasyarat: Node.js LTS, Android Studio untuk Android; macOS + Xcode untuk iOS.

```bash
npm install
npx cap add android
# Untuk iOS, jalankan pada macOS:
npx cap add ios
npx cap sync
npx cap open android
# atau
npx cap open ios
```

Setelah mengubah HTML/CSS/JS, jalankan `npx cap sync` lalu build kembali dari IDE native.

## Data dan privasi
Semua transaksi disimpan pada `localStorage` di browser/WebView perangkat. Tidak ada akun, server, analytics, atau sinkronisasi cloud. Data browser dan data aplikasi native berada di sandbox masing-masing dan tidak otomatis tersinkron. Gunakan **Pengaturan → Ekspor backup** secara rutin dan simpan file backup di lokasi aman.

## Catatan rilis
- Pastikan ikon final PNG 192×192 dan 512×512 disiapkan untuk store listing/PWA lintas platform (ikon SVG bawaan untuk prototipe).
- Uji pada ukuran layar iPhone dan Android, termasuk safe-area, tombol Back, ekspor/impor, serta pemulihan backup.
- Untuk produksi, pertimbangkan enkripsi backup dan penyimpanan lokal terenkripsi bila perangkat berisi data jamaah yang sensitif.
- Tombol Back browser/Android ditangani melalui history state; perilaku tombol perangkat tetap perlu diuji pada build Capacitor aktual.
- Harga dan laba merupakan kalkulasi berdasarkan nilai yang dicatat; verifikasi kembali sebelum pembukuan resmi.
