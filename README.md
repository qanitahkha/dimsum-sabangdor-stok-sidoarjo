# Sabangdor Stok: Sistem Pencatatan & Pemantauan Stok UMKM

Aplikasi web *mobile-first* untuk **Dimsum Mentai Sabangdor** (Sidoarjo), dibuat sebagai Capstone Project **Asah 2026 led by Dicoding, supported by GoTo** (Tim A26-CS282).

**Live demo:** https://sabangdor-stok.onrender.com
*(Dilindungi PIN karena dipakai untuk data stok. Server gratis, jadi pembukaan pertama bisa lambat.)*

## Video

| Presentasi Proyek | Panduan Penggunaan |
| :---: | :---: |
| [![Video presentasi](https://img.youtube.com/vi/WhPiG4VqI5Y/hqdefault.jpg)](https://youtu.be/WhPiG4VqI5Y) | [![Video panduan](https://img.youtube.com/vi/TPZ9dyxmx0o/hqdefault.jpg)](https://youtu.be/TPZ9dyxmx0o) |

## Masalah
Stok dilaporkan manual lewat grup WhatsApp, sehingga owner harus memantau chat atau mengecek langsung ke outlet, dan stok habis bisa terlambat diketahui.

## Fitur
- Akses dengan satu PIN bersama, tanpa akun per karyawan
- 17 item awal dalam 3 kategori: bahan baku, packaging, operasional
- Pencatatan stok masuk dan sisa malam, stok keluar dihitung otomatis (`Awal + Masuk − Sisa`)
- Validasi input dan konfirmasi jika angka janggal
- Penanda **Perlu Belanja** berdasarkan batas minimum
- Riwayat transaksi
- Rekomendasi restok berbasis AI, dengan saran cadangan jika layanan AI tidak tersedia

## Peran Saya: AI Full-Stack Developer
- Merumuskan hasil wawancara UMKM menjadi alur aplikasi dan struktur proyek
- Membangun gerbang PIN (hashing dan token sesi di server) serta fitur kelola item
- Membuat prototipe awal *end-to-end*: pencatatan, ringkasan, dan riwayat
- Menyiapkan endpoint rekomendasi (Gemini API), kontrak API, dan rancangan awal Supabase
- Menyusun skrip pembuka presentasi dan konsep layout video

Prototipe awal dikembangkan dengan bantuan Google AI Studio. Integrasi database final, penyesuaian fitur AI, dan deployment diselesaikan bersama rekan tim.

## Teknologi
React, TypeScript, Tailwind CSS, Vite, Express, Supabase (PostgreSQL), Gemini API, Render.
Data Science: Python, scikit-learn.

## Data Science
Folder [`data-science/`](data-science/) berisi notebook, dataset, dan model Random Forest untuk klasifikasi risiko stok, dikerjakan oleh anggota Data Science.
**Dataset bersifat sintetis**, sehingga akurasi 91,67% belum mencerminkan performa pada data asli UMKM.

## Menjalankan di Lokal
```bash
npm install
cp .env.example .env
npm run dev
```
Buka http://localhost:3000. Detailnya ada di [Panduan Teknis](docs/PANDUAN_TEKNIS.md) dan [Kontrak API](docs/API_CONTRACT.md).

## Tim A26-CS282
| Nama | Peran |
| :--- | :--- |
| Qanitah Khaula Artyana | AI Full-Stack Developer |
| Aurellia Inez Naidabilah | AI Full-Stack Developer |
| Cantika Vioren Mahendra | AI Full-Stack Developer |
| Naufal Fadhilah | Data Science |
| Nabilla Rana Dafiah Fatin | Data Science |
| Teuku Zulfahri | AI Engineer |

## Status
Capstone selesai dan sudah dipresentasikan. Demonstrasi ke pihak UMKM masih menunggu.
