# AegisMap — Peta Tanggap Darurat

Aplikasi web peta tanggap darurat untuk wilayah Malang, Jawa Timur. Menampilkan laporan bahaya
(kebakaran, banjir, tanah longsor, angin kencang), panduan siaga untuk tiap bencana, serta lokasi
rumah sakit, pemadam kebakaran, dan posko terdekat lengkap dengan alamat dan nomor telepon.

**Demo online:** https://gracetinagiriawardana-oss.github.io/Project-AeGISMap/

## Identitas proyek

| | |
|---|---|
| Nama | Gracetina Giriawardana |
| NIM | 255150707111044 |
| Mata kuliah | Pemrograman Aplikasi berbasis Website |
| Dosen pengampu | Rizal Setya Perdana, S.Kom., M.Kom., Ph.D. |
| Tahun | 2026 |

## Fitur

- Peta interaktif dengan marker bahaya dan lingkaran area terdampak
- Filter jenis bahaya dan fasilitas (rumah sakit, pemadam, posko)
- Panduan siaga per bencana: tentang, sebelum, saat terjadi, dan sesudah
- Fasilitas terdekat berdasarkan lokasi GPS, lengkap dengan tombol telepon dan rute
- Pencarian alamat dan lokasi
- Form laporan warga dengan validasi dan pembatasan frekuensi
- Mode terang dan gelap, tampilan responsif (komputer dan ponsel)

## Teknologi

| Komponen | Keterangan |
|---|---|
| HTML, CSS, JavaScript | Tanpa framework |
| [Leaflet](https://leafletjs.com) 1.9.4 | Library peta (BSD-2-Clause) |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | Data peta (ODbL) |
| [Nominatim](https://nominatim.org) | Pencarian alamat |
| [Lucide](https://lucide.dev) | Ikon SVG (ISC) |
| [Poppins](https://fonts.google.com/specimen/Poppins) | Font (SIL OFL) |
| GitHub Pages | Hosting |

## Struktur folder

```
Project-AeGIS-Map/
├── index.html            kerangka halaman dan sprite ikon
├── css/style.css         tampilan (kaca + 3D, mode gelap, responsif)
├── js/data.js            data bencana, panduan, dan fasilitas
├── js/app.js             logika peta, filter, laporan
├── docs/
│   └── PENJELASAN-KODE.md   penjelasan alur dan fungsi tiap kode
├── README.md
└── .gitignore
```

## Sumber data

- Kontak dan alamat rumah sakit: situs resmi dan direktori publik.
- Nomor darurat nasional: 112 (terpadu), 113 (pemadam kebakaran), 115 (Basarnas).
- Isi panduan bencana: ringkasan prosedur umum kesiapsiagaan.
- Koordinat marker fasilitas bersifat perkiraan dan perlu diverifikasi sebelum dipakai publik.

## Batasan

- Laporan warga disimpan di `localStorage` browser, sehingga belum dibagikan antar pengguna.
- Belum ada login dan verifikasi laporan oleh admin.
- Cakupan data fasilitas masih terbatas pada sebagian wilayah Kota Malang.

## Rencana pengembangan

- Menyambungkan Firebase Firestore agar laporan real-time antar pengguna
- Integrasi data resmi BMKG dan BNPB
- Login pengguna dan halaman admin untuk verifikasi laporan
- Notifikasi push

