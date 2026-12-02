# Website Desa Jragung

Website informasi desa dan wisata edukasi pati jagung Desa Jragung, Kabupaten Semarang/Demak. Dibangun dengan React 19 dan Vite 6.

Production: https://desa-jragung.vercel.app/

## Fitur utama

- **Beranda & profil desa**: video latar bendungan Jragung (dapat dijeda, mengikuti preferensi pengurangan gerakan perangkat/`prefers-reduced-motion`).
- **Katalog hasil olahan**: menampilkan produk petani — Pati Jagung (Maizena) kemasan 500 g, Paket Agroeduwisata, dan Ampas Jagung Basah (pakan ternak) sebagai hasil samping produksi.
- **Destinasi wisata**: Bendungan Jragung (Kedung Glatik, Pringapus), Jati Park (Karangawen, Demak), dan Sendang Wuluh — masing-masing dengan peta Google Maps berbasis nama kawasan, area, dan catatan akses.
- **Formulir rencana kunjungan**: menyusun pesan WhatsApp di browser untuk PIC (Bagus, +62 815-4846-2747). Data tidak disimpan di server; pesan dikirim sendiri oleh pengguna.
- **Harga tidak ditampilkan**: pemesanan dan konfirmasi harga diarahkan langsung ke PIC via WhatsApp.
- **SEO dasar**: `public/robots.txt` dan `public/sitemap.xml` untuk konfigurasi penelusuran, plus gambar share (`jragung-social.jpg`).

## Teknologi

| Bagian | Pilihan |
|---|---|
| Framework UI | React 19 |
| Build tool | Vite 6 |
| Ikon | lucide-react |
| Hosting | Vercel |
| Font | Alex Brush, DM Sans, Lora Italic, Manrope (self-hosted `.woff2`) |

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

Hasil siap hosting ada di `dist/`. Folder ini dihasilkan ulang saat build dan tidak masuk Git.

## Struktur proyek

```
.
├── index.html                  Entry HTML, meta tag, dan mount point React
├── package.json                Dependensi dan skrip (dev/build/preview)
├── src/
│   ├── main.jsx                Konten, katalog produk, destinasi, peta, formulir, interaksi
│   ├── style.css                Fondasi layout dan animasi
│   └── refinements.css          Tampilan akhir: palet, keterbacaan, penyesuaian ponsel
├── public/
│   ├── images/                  Foto produk/destinasi, logo, poster video, gambar share
│   ├── videos/jragung-bendungan-v2.mp4   Video latar aktif (~9 detik, 720p/30fps)
│   ├── fonts/                    Font lokal (.woff2)
│   ├── robots.txt, sitemap.xml   Konfigurasi penelusuran
│   └── .vercel/project.json      Hubungan project Vercel lokal (tidak masuk Git)
└── Jalankan Website.cmd         Shortcut jalankan dev server di Windows
```

`node_modules/` dan `dist/` tidak masuk Git — lihat `.gitignore`.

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
