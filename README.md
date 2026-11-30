# Website Desa Jragung

Website informasi pati jagung dan wisata edukasi, menggunakan React 19 dan Vite 6.

Production: https://desa-jragung.vercel.app/

## Menjalankan lokal

```powershell
npm.cmd install
npm.cmd run dev -- --port 5173
```

Buka http://127.0.0.1:5173/ atau klik dua kali `Jalankan Website.cmd`.

## Build

```powershell
npm.cmd run build
npm.cmd run preview
```

Hasil siap hosting ada di `dist/`. Folder ini dihasilkan ulang saat build.

## Struktur proyek

- `src/main.jsx`: konten, katalog, destinasi, peta, formulir rencana kunjungan, dan interaksi.
- `src/style.css`: fondasi layout dan animasi.
- `src/refinements.css`: tampilan akhir, palet, keterbacaan, dan penyesuaian ponsel.
- `public/images/`: foto, logo, poster video, dan gambar berbagi yang dipakai website.
- `public/videos/jragung-bendungan-v2.mp4`: video aktif, sekitar 9 detik, 720p/30fps.
- `public/fonts/`: font lokal.
- `public/robots.txt` dan `public/sitemap.xml`: konfigurasi penelusuran.
- `.vercel/project.json`: hubungan project Vercel lokal; tidak masuk Git.

`node_modules/` berisi dependensi untuk menjalankan proyek. `node_modules/` dan `dist/` tidak masuk Git.

## Konten dan pemesanan

Harga tidak ditampilkan. Pemesanan dan rencana kunjungan diarahkan ke WhatsApp PIC (Bagus), +62 815-4846-2747. Formulir hanya menyusun pesan di browser; data tidak disimpan oleh website dan pesan dikirim sendiri oleh pengguna di WhatsApp.

Peta destinasi memakai Google Maps berdasarkan nama kawasan. Titik kumpul, durasi, jumlah peserta, fasilitas, kegiatan produksi, dan akses wisata dikonfirmasi kepada PIC. Video latar dapat dijeda dan mengikuti preferensi pengurangan gerakan perangkat.

Copyright: © 2026 Desa Jragung. All rights reserved.
Creator: Aisyah Apriliani

## Deploy ke Vercel

Setelah login Vercel CLI, gunakan project yang tersimpan:

```powershell
npm.cmd run build
New-Item -ItemType Directory -Force dist\.vercel | Out-Null
Copy-Item -LiteralPath .vercel\project.json -Destination dist\.vercel\project.json
vercel.cmd deploy dist --prod --yes
```

Project: `desa-jragung`. File sumber lampiran asli di Downloads tidak diubah.
