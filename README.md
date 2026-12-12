# Aplikasi Analisis PAS & PTS (PWA)

Aplikasi web progresif (PWA) untuk input analisis jawaban siswa (PAS/ASAS & PTS/ASTS), dapat diinstal di **HP (Android/iPhone)** maupun **Laptop (Windows/Mac)** dan tetap berjalan offline setelah dibuka pertama kali.

## Cara Menyimpan ke GitHub & Mengaktifkan Link Instalasi (Gratis)

1. Ekstrak seluruh isi file ZIP ini ke dalam satu folder (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`).
2. Buka [github.com](https://github.com) lalu login ke akun GitHub Anda.
3. Klik tombol **+** di pojok kanan atas &rarr; **New repository**, beri nama misalnya `analisis-pas-pts`, pilih **Public**, lalu klik **Create repository**.
4. Klik tautan **uploading an existing file**, seret semua file hasil ekstrak tadi ke halaman tersebut, lalu klik **Commit changes**.
5. Buka tab **Settings** &rarr; menu **Pages** (di sebelah kiri).
6. Pada bagian **Branch**, pilih `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu sekitar 1 menit, lalu buka link yang muncul (format: `https://username-anda.github.io/analisis-pas-pts/`).
8. Buka link tersebut di **Chrome HP** atau **Chrome/Edge Laptop**, lalu klik tombol **Instal App** di pojok kanan atas!

## Pembaruan Tampilan & Perbaikan (v2)

- Topbar satu baris; bar asesmen (PH/PTS/PAS + Input, Analisis Soal, Remedial, Rekap) hanya muncul di menu penilaian.
- Navigasi bawah di HP (Beranda, Penilaian, Scan, Raport, Menu); chip mapel bisa digeser.
- Dasbor baru: panduan 3 langkah (saat siswa kosong), "Perlu Perhatian", pengingat cadangan & meter penyimpanan.
- Perbaikan: manifest & service worker kini benar-benar terpasang (bisa diinstal/offline), peringatan saat penyimpanan penuh,
  pemulihan JSON kini meminta konfirmasi & menormalkan data, "Isi Contoh Nilai" meminta konfirmasi,
  sinkron kini ikut menggabungkan Nilai Jadi PH serta data remedial per siswa, tampilan tidak lagi membuat data kosong saat dibaca.

## Pembaruan v3
- Dasbor: kartu per asesmen (PH 1–5, PTS, PAS), masing-masing memuat semua mapel (terisi, rata-rata, ketuntasan).
- Sub-menu, bar mapel, dan pengaturan kini berupa kartu terpisah; jarak antarbagian diperlonggar.
- Judul/tombol ganda dihapus (cadangan JSON cukup di Dasbor dan Pengaturan).
- Scan LJK V3: kotak jawaban A–D dikenali otomatis dari foto (tahan miring/rotasi), tanda silang/hitam dibaca di dalam kotak, jawaban ragu/ganda/kosong ditandai. Mode manual (geser 4 sudut) tetap tersedia sebagai cadangan.

## Pembaruan v4
- Dasbor lebih ringkas: strip ringkasan, kartu asesmen berwarna (PH biru, PTS hijau-tosca, PAS ungu) dengan daftar mapel yang dilipat.
- Ekspor Excel Nilai Rapor memakai rumus: NR (bobot di sel kuning), JML, RATA, RANK, Predikat, Ketuntasan. Mode "dongkrak" tetap berupa nilai.
