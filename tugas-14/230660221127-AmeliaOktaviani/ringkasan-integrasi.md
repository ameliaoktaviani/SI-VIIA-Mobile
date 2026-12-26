# Ringkasan Integrasi Project

**Nama:** Amelia Oktaviani  
**NIM:** 230660221127  
**Kelas:** SI-VIIA  
**Project:** Aplikasi Penjualan Warung

## 1. Deskripsi Project

Aplikasi Penjualan Warung merupakan aplikasi berbasis Flutter yang dikembangkan secara bertahap dari Tugas 1 sampai Tugas 14. Pada tahap ini, fitur pengelolaan barang diintegrasikan dalam satu alur penggunaan yang saling terhubung.

Penyempurnaan Tugas 14 juga mencakup penambahan kartu ringkasan dashboard untuk membantu pengguna memantau jumlah barang dan kondisi persediaan.

## 2. Fitur yang Terintegrasi

1. Menampilkan dashboard dan daftar barang.
2. Menampilkan kartu ringkasan Total Barang, Stok Menipis, dan Stok Habis.
3. Memperbarui angka ringkasan ketika data barang berubah.
4. Menambahkan barang melalui formulir.
5. Mengubah data barang yang sudah tersimpan dalam daftar.
6. Menghapus barang dengan konfirmasi.
7. Memvalidasi nama, kategori, harga, dan stok.
8. Memilih dan menghapus foto produk.
9. Menampilkan status stok berdasarkan jumlah persediaan.

## 3. Model Data

Aplikasi menggunakan model `Barang` sebagai model data bersama. Model ini memuat:

- ID barang.
- Nama barang.
- Kategori.
- Harga.
- Jumlah stok.
- Batas stok minimum.
- Foto produk dalam bentuk `Uint8List`.

ID barang digunakan sebagai identitas untuk mengenali data ketika proses pengubahan dan penghapusan dilakukan. Penggunaan model yang sama membantu menjaga konsistensi data pada fitur-fitur aplikasi.

## 4. Alur Integrasi

```text
Dashboard
    |
    +----> Kartu Ringkasan Stok
    |          |
    |          +----> Total Barang
    |          |
    |          +----> Stok Menipis
    |          |
    |          +----> Stok Habis
    |
    v
Daftar Barang
    |
    +----> Tambah Barang
    |          |
    |          v
    |      Formulir Barang
    |          |
    |          v
    |       Validasi
    |          |
    |          v
    |        Simpan
    |
    +----> Ubah Barang
    |          |
    |          v
    |      Formulir Barang
    |          |
    |          v
    |       Perbarui Data
    |
    +----> Hapus Barang
    |          |
    |          v
    |       Konfirmasi
    |          |
    |          v
    |       Hapus Data
    |
    v
Daftar Barang Diperbarui
    |
    v
Ringkasan Dashboard Diperbarui
```

## 5. Status Barang

Status barang ditentukan berdasarkan jumlah stok dan batas stok minimum sebesar 3.

- **Habis:** stok sama dengan 0.
- **Stok Menipis:** stok lebih dari 0 dan kurang dari atau sama dengan 3.
- **Tersedia:** stok lebih dari 3.

Kartu ringkasan dashboard menghitung jumlah barang berdasarkan kategori stok tersebut.

Data awal dashboard menampilkan:
- Total Barang: 4.
- Stok Menipis: 1.
- Stok Habis: 1.

Angka tersebut berubah mengikuti penambahan, pengubahan, dan penghapusan barang.

## 6. Data yang Berpindah Antarfitur

Data barang yang dipilih dari daftar digunakan untuk membuka formulir pengubahan. Identitas berupa ID digunakan untuk memastikan barang yang diperbarui atau dihapus merupakan barang yang benar.

Setelah proses tambah, ubah, atau hapus selesai, daftar barang diperbarui menggunakan `setState()`. Perubahan tersebut juga membuat angka pada kartu ringkasan dashboard dihitung kembali.

Foto produk dipilih melalui `FotoProdukService` dan ditampilkan menggunakan data gambar pada model `Barang`.

## 7. Pengujian Integrasi

Pengujian dilakukan melalui pemeriksaan kode, pengujian otomatis, dan menjalankan aplikasi.

| Pengujian | Hasil |
|---|---|
| `flutter analyze` | No issues found! |
| `flutter test` | 9 tes berhasil |
| Menjalankan aplikasi di Chrome | Berhasil |
| Tampilan kartu ringkasan dashboard | Berhasil ditampilkan |

Pengujian Android juga telah dilakukan menggunakan perangkat/laptop lain dengan 8 skenario yang dikonfirmasi berhasil.

## 8. Batasan Integrasi

- Data barang masih disimpan sementara dalam list aplikasi dan belum menggunakan database permanen.
- Data dapat kembali ke kondisi awal ketika aplikasi dimulai ulang.
- Build APK release belum dilakukan pada laptop pengembang karena Android SDK belum tersedia.
- Pengujian responsivitas dan aksesibilitas masih memerlukan pemeriksaan lanjutan.
- Pengujian penerima belum seluruhnya dilaksanakan.