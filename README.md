# NEURO MAGIC — Hand Tracking Arena

Game 3D browser yang menggunakan webcam laptop untuk mendeteksi gestur tangan secara real-time.

## Gestur
- Telapak terbuka: menembakkan Arcane Blast (ada jeda tembak dan konsumsi energi).
- Tangan mengepal: memulihkan energi.
- Telunjuk saja: mode membidik dengan mengarahkan tangan.

## Menjalankan
Game ini adalah situs statis. Tidak membutuhkan backend atau database.
Jalankan di browser modern melalui HTTPS atau localhost dan izinkan akses kamera.

## Publikasi GitHub Pages
1. Buka Settings → Pages.
2. Pada Build and deployment, pilih Deploy from a branch.
3. Pilih branch `main` dan folder `/(root)`, lalu Save.
4. Tunggu deployment selesai; alamat umumnya `https://zidan121.github.io/neuro-magic/`.

## Dependensi eksternal
Three.js dan MediaPipe Tasks Vision dimuat dari jsDelivr CDN; model hand landmark dimuat dari Google Storage. Koneksi internet diperlukan saat game memuat.
Video webcam diproses di browser dan tidak diunggah ke server game.

## Catatan
Ini adalah prototype awal. Akurasi gestur dan performa perlu diuji pada webcam/perangkat nyata.
