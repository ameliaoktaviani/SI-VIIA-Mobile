# Catatan Rilis — Candidate Release

## 1. Informasi Versi

- Nama aplikasi: Penjualan Warung
- Versi: 1.0.0-rc.1
- Tanggal dokumentasi: 26 Desember 2026
- Pengembang: Amelia Oktaviani
- NIM: 230660221127
- Kelas: SI-VIIA
- Framework: Flutter 3.47.5
- Bahasa: Dart 3.13.4
- Target project: Web dan Android

## 2. Fitur Utama

1. Menampilkan dashboard dan daftar barang.
2. Menampilkan ringkasan Total Barang, Stok Menipis, dan Stok Habis.
3. Memperbarui angka ringkasan dashboard berdasarkan perubahan data barang.
4. Menambahkan barang.
5. Mengubah data barang.
6. Menghapus barang dengan konfirmasi.
7. Memvalidasi input formulir.
8. Memilih dan menghapus foto produk.
9. Menampilkan status stok barang.

## 3. Perbaikan dan Penyempurnaan

- Menggunakan tema Material 3 dengan warna utama teal.
- Menyusun hierarki informasi pada daftar barang.
- Menambahkan tiga kartu ringkasan pada dashboard.
- Memastikan jumlah barang dan kondisi stok pada kartu ringkasan mengikuti perubahan data.
- Menambahkan validasi formulir.
- Menambahkan konfirmasi sebelum penghapusan barang.
- Menyediakan fitur pemilihan dan penghapusan foto produk.
- Menambahkan dan menjalankan pengujian widget aplikasi.

## 4. Hasil Pemeriksaan

| Pemeriksaan | Hasil |
|---|---|
| `flutter pub get` | Berhasil |
| `flutter analyze` | No issues found |
| `flutter test` | 9 tes berhasil |
| `flutter run -d chrome` | Berhasil dijalankan |
| Tampilan kartu ringkasan dashboard | Berhasil ditampilkan |
| Build APK Android pada laptop pengembang | Belum dilakukan karena Android SDK belum tersedia |
| Pengujian Android pada perangkat/laptop lain | 8 skenario berhasil diuji |

## 5. Batasan yang Diketahui

- Build APK Android belum dapat dilakukan pada laptop pengembang karena Android SDK belum tersedia.
- Data barang masih disimpan sementara di memori aplikasi dan akan kembali ke data awal ketika aplikasi dimulai ulang.
- Pengujian responsivitas pada lebar 400 piksel dan 900 piksel belum didokumentasikan.
- Pemeriksaan aksesibilitas secara menyeluruh masih diperlukan.
- Pengujian penerima aplikasi belum selesai.

## 6. Cara Menjalankan Project

Pastikan Flutter sudah terpasang, kemudian jalankan:

```powershell
flutter pub get
flutter run -d chrome
```

## 7. Perintah Pengujian dan Build

```powershell
flutter analyze
flutter test
flutter build apk --release
```

Jika build Android berhasil, file APK akan tersedia pada:

```text
build/app/outputs/flutter-apk/app-release.apk
```

## 8. Keterangan Candidate Release

Versi `1.0.0-rc.1` merupakan kandidat rilis yang disiapkan untuk pemeriksaan sebelum dinyatakan sebagai versi final.

Pengujian pada perangkat Android lain telah dilakukan sebanyak delapan skenario dan seluruhnya berhasil. Namun, build APK pada laptop pengembang, pengujian responsivitas, pemeriksaan aksesibilitas, dan pengujian penerima masih memerlukan tindak lanjut.

Aplikasi belum dinyatakan sebagai rilis final karena masih terdapat beberapa pemeriksaan yang perlu diselesaikan.