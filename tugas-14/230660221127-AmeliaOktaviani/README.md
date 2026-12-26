# Tugas 14 — Integrasi Project dan Penyempurnaan UI/UX

**Mata Kuliah:** Pemrograman Aplikasi Bergerak  
**Nama:** Amelia Oktaviani  
**NIM:** 230660221127  
**Kelas:** SI-VIIA  
**Project:** Aplikasi Penjualan Warung

## 1. Deskripsi Project

Aplikasi Penjualan Warung merupakan aplikasi berbasis Flutter untuk membantu pengelolaan data barang. Project ini merupakan pengembangan lanjutan dari tugas-tugas sebelumnya.

Pada Tugas 14, pengembangan difokuskan pada integrasi fitur, penyempurnaan UI/UX, pengujian, dokumentasi, dan persiapan candidate release.

## 2. Fitur Aplikasi

- Menampilkan dashboard dan daftar barang.
- Menampilkan ringkasan Total Barang, Stok Menipis, dan Stok Habis.
- Memperbarui jumlah ringkasan secara otomatis ketika data barang berubah.
- Menambahkan barang.
- Mengubah data barang.
- Menghapus barang dengan konfirmasi.
- Memvalidasi nama, kategori, harga, dan stok.
- Memilih dan menghapus foto produk.
- Menampilkan status stok: Habis, Stok Menipis, dan Tersedia.

## 3. Model Data dan Integrasi

Aplikasi menggunakan model `Barang` sebagai model data bersama. Model tersebut memiliki ID, nama, kategori, harga, stok, batas stok minimum, dan foto produk.

ID digunakan untuk mengenali barang ketika proses pengubahan dan penghapusan dilakukan.

Alur utama aplikasi menghubungkan dashboard, kartu ringkasan, daftar barang, formulir tambah dan ubah, validasi, serta proses penghapusan.

Kartu ringkasan dashboard menghitung jumlah barang berdasarkan data yang tersedia pada daftar barang.

Penjelasan lebih lengkap tersedia pada `ringkasan-integrasi.md`.

## 4. Struktur Project

```text
230660221127-AmeliaOktaviani/
├── lib/
│   ├── main.dart
│   └── services/
│       └── foto_produk_service.dart
├── test/
│   └── widget_test.dart
├── bukti-build/
├── ringkasan-integrasi.md
├── checklist-uiux.md
├── catatan-rilis.md
├── skenario-uji-penerima.md
├── quiz-pertemuan-14.md
├── bug-report.md
├── test-case.md
├── security-checklist.md
├── validasi-input.md
├── README.md
└── refleksi.md
```

## 5. Persiapan dan Menjalankan Project

Pastikan Flutter dan dependensi project sudah tersedia.

Jalankan perintah berikut:

```powershell
flutter pub get
flutter run -d chrome
```

Aplikasi telah berhasil dijalankan melalui Google Chrome.

## 6. Pengujian

Perintah pemeriksaan:

```powershell
flutter analyze
flutter test
```

Hasil pemeriksaan terakhir:

| Pemeriksaan | Hasil |
|---|---|
| `flutter pub get` | Berhasil |
| `flutter analyze` | No issues found! |
| `flutter test` | 9 tes berhasil |
| `flutter run -d chrome` | Berhasil dijalankan |

Dashboard menampilkan data awal:
- Total Barang: 4.
- Stok Menipis: 1.
- Stok Habis: 1.

## 7. Build dan Pengujian Android

Perintah untuk menghasilkan APK release:

```powershell
flutter build apk --release
```

Jika berhasil, file APK tersedia di:

`build/app/outputs/flutter-apk/app-release.apk`

Build APK release belum dilakukan pada laptop pengembang karena Android SDK belum tersedia dan keterbatasan ruang penyimpanan.

Pengujian Android telah dilakukan menggunakan perangkat/laptop lain yang mendukung Android. Sebanyak 8 skenario pengujian fitur telah dikonfirmasi berhasil.

Bukti pengujian Android disimpan pada folder `bukti-build`.

## 8. Dokumen Pendukung

| Dokumen | Keterangan |
|---|---|
| `ringkasan-integrasi.md` | Penjelasan integrasi fitur dan model data |
| `checklist-uiux.md` | Pemeriksaan dan penyempurnaan UI/UX |
| `catatan-rilis.md` | Informasi candidate release |
| `skenario-uji-penerima.md` | Langkah pengujian oleh penerima |
| `quiz-pertemuan-14.md` | Jawaban quiz pertemuan 14 |
| `bug-report.md` | Dokumentasi laporan bug |
| `test-case.md` | Skenario pengujian |
| `security-checklist.md` | Pemeriksaan keamanan |
| `validasi-input.md` | Dokumentasi validasi input |
| `refleksi.md` | Refleksi pengerjaan tugas |
| `bukti-build/` | Bukti pemeriksaan dan pengujian aplikasi |

## 9. Batasan Project

- Build APK release belum dilakukan pada laptop pengembang karena belum tersedia Android SDK.
- Pengujian Android telah dilakukan menggunakan perangkat/laptop lain.
- Pengujian responsivitas dan aksesibilitas masih memerlukan pemeriksaan lanjutan.
- Pengujian penerima belum seluruhnya dilaksanakan.
- Data barang masih disimpan sementara di dalam list aplikasi dan belum menggunakan database permanen. Data dapat kembali ke kondisi awal ketika aplikasi dimulai ulang.

## 10. Deklarasi Penggunaan AI

Dalam pengerjaan tugas ini, ChatGPT digunakan sebagai alat bantu untuk memahami materi, menyusun dokumentasi, dan membantu mengidentifikasi bagian yang perlu diperbaiki.

Implementasi, pemeriksaan, dan pengujian project dilakukan oleh mahasiswa. Hasil dokumentasi disesuaikan dengan kondisi project yang benar-benar dikerjakan.