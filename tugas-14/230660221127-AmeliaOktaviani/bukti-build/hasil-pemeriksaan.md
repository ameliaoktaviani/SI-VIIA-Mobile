# Hasil Pemeriksaan Tugas 14

**Project:** Aplikasi Penjualan Warung  
**Tanggal pemeriksaan:** 26 Desember 2026
**Flutter:** 3.47.5  
**Dart:** 3.13.4

## 1. Hasil Pemeriksaan Kode

| Pemeriksaan | Hasil |
|---|---|
| `flutter pub get` | Berhasil — dependensi tersedia |
| `flutter analyze` | Berhasil — No issues found! |
| `flutter test` | Berhasil — 9 tests passed |
| `flutter run -d chrome` | Berhasil — aplikasi berjalan di Chrome |

## 2. Pemeriksaan Dashboard dan Fitur

Dashboard telah diperbarui dengan tiga kartu ringkasan stok:

| Komponen | Hasil Data Awal |
|---|---:|
| Total Barang | 4 |
| Stok Menipis | 1 |
| Stok Habis | 1 |

Fitur aplikasi yang tersedia:
- Menampilkan daftar barang.
- Menambahkan barang.
- Mengedit data barang.
- Menghapus barang dengan konfirmasi.
- Memilih dan menghapus foto produk.
- Memvalidasi input nama, kategori, harga, dan stok.
- Menampilkan status stok Tersedia, Stok Menipis, dan Habis.

## 3. Pemeriksaan Android

| Pemeriksaan | Status |
|---|---|
| Build APK release pada laptop pengembang | Belum dilakukan karena belum tersedia Android SDK |
| Pengujian menggunakan perangkat/laptop Android lain | Berhasil |
| Pengujian skenario fitur Android | 8 skenario telah dikonfirmasi berhasil |

Bukti pengujian Android disimpan pada folder `bukti-build` Tugas 14.

## 4. Kendala

Laptop pengembang belum memiliki Android SDK. Keterbatasan ruang penyimpanan juga menghambat pemasangan Android Studio.

## 5. Kesimpulan

Berdasarkan pemeriksaan terbaru, aplikasi berhasil melewati `flutter analyze` tanpa temuan, seluruh 9 pengujian otomatis berhasil, dan aplikasi dapat dijalankan melalui Chrome. Dashboard juga telah dilengkapi kartu ringkasan Total Barang, Stok Menipis, dan Stok Habis. Pengujian Android telah dilakukan menggunakan perangkat/laptop lain, sedangkan build APK release pada laptop pengembang belum dilakukan.