# Checklist UI/UX

**Nama:** Amelia Oktaviani  
**NIM:** 230660221127  
**Kelas:** SI-VIIA  
**Project:** Aplikasi Penjualan Warung

## 1. Hasil Pemeriksaan UI/UX

| No. | Pemeriksaan | Sebelum | Sesudah | Bukti/Keterangan |
|---|---|---|---|---|
| 1 | Warna dan tipografi | Tampilan menggunakan tema dasar aplikasi | Menggunakan tema Material 3 dengan warna utama teal | Implementasi pada `main.dart` |
| 2 | Hierarki informasi | Informasi barang belum dirangkum secara menyeluruh | Nama, kategori, harga, stok, dan status ditampilkan pada daftar barang | Tampilan daftar barang |
| 3 | Kartu ringkasan dashboard | Belum tersedia ringkasan jumlah barang dan kondisi stok | Tersedia tiga kartu: Total Barang, Stok Menipis, dan Stok Habis | Tampilan dashboard |
| 4 | Pembaruan ringkasan stok | Ringkasan stok belum tersedia | Angka ringkasan diperbarui mengikuti perubahan data barang | Perhitungan melalui data daftar barang |
| 5 | Lebar layar 400 piksel | Belum didokumentasikan | Belum diuji secara khusus | Pengujian lanjutan diperlukan |
| 6 | Lebar layar 900 piksel | Belum didokumentasikan | Belum diuji secara khusus | Pengujian lanjutan diperlukan |
| 7 | Loading, empty, dan error | Belum seluruhnya didokumentasikan | Perlu pemeriksaan dan penyempurnaan | Catatan pengujian |
| 8 | Target sentuh minimal 48 piksel | Belum diukur secara khusus | Perlu pemeriksaan ukuran tombol dan ikon | Pemeriksaan aksesibilitas |
| 9 | Label ikon dan kontras | Belum diperiksa secara menyeluruh | Perlu pemeriksaan label ikon dan keterbacaan teks | Pemeriksaan aksesibilitas |
| 10 | Validasi formulir | Validasi input belum dirangkum dalam checklist ini | Nama, kategori, harga, dan stok memiliki validasi | Formulir barang |
| 11 | Foto produk | Fitur pemilihan foto tersedia | Pengguna dapat memilih dan menghapus foto produk | Formulir barang |

## 2. Catatan Penyempurnaan

Penyempurnaan yang telah diterapkan pada project meliputi:

1. Penggunaan tema Material 3 dengan warna utama teal.
2. Penyajian informasi nama, kategori, harga, stok, dan status barang.
3. Penambahan tiga kartu ringkasan dashboard, yaitu Total Barang, Stok Menipis, dan Stok Habis.
4. Pembaruan jumlah pada kartu ringkasan secara otomatis ketika data barang berubah.
5. Validasi data pada formulir barang.
6. Konfirmasi sebelum menghapus barang.
7. Fitur pemilihan dan penghapusan foto produk.
8. Pembatasan lebar dashboard agar tampilan lebih teratur.

## 3. Pemeriksaan Lanjutan

Beberapa pemeriksaan belum dilakukan secara khusus, yaitu:

- Menguji tampilan pada lebar 400 piksel dan 900 piksel.
- Memastikan target sentuh tombol minimal 48 × 48 logical pixels.
- Memeriksa label aksesibilitas pada ikon.
- Memastikan kontras teks dan warna cukup jelas.
- Memastikan keadaan loading, empty, dan error memiliki tampilan yang sesuai.

## 4. Kesimpulan

Penyempurnaan dasar UI/UX telah dilakukan pada aplikasi Penjualan Warung, termasuk penambahan tiga kartu ringkasan dashboard yang menampilkan kondisi data barang. Namun, beberapa aspek responsivitas dan aksesibilitas masih memerlukan pengujian langsung. Hasil pemeriksaan dicatat sesuai kondisi sebenarnya dan tidak menyatakan pengujian yang belum dilakukan sebagai berhasil.