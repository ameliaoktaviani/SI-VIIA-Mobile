# Refleksi Tugas 14

Pada Tugas 14, saya melanjutkan pengembangan aplikasi Penjualan Warung menggunakan Flutter dengan fokus pada integrasi fitur, penyempurnaan UI/UX, dan persiapan candidate release.

Fitur yang dikembangkan meliputi daftar barang, tambah, edit, hapus barang dengan konfirmasi, validasi input, pemilihan foto produk, status stok, serta tiga kartu ringkasan dashboard yang menampilkan Total Barang, Stok Menipis, dan Stok Habis.

Dari pengerjaan ini, saya memahami pentingnya menggunakan model data yang konsisten agar setiap fitur dapat bekerja dengan data yang sama. Saya juga memahami bahwa tampilan aplikasi perlu memperhatikan responsivitas, aksesibilitas, dan keadaan antarmuka seperti loading, kosong, dan gagal.

Pemeriksaan project telah dilakukan menggunakan `flutter analyze` dengan hasil tidak ditemukan masalah dan `flutter test` dengan sembilan pengujian berhasil. Aplikasi juga berhasil dijalankan melalui Chrome dan tampilan kartu ringkasan dashboard telah diperiksa.

Pengujian pada perangkat Android dilakukan dengan bantuan teman penguji. Delapan skenario pengujian berhasil berdasarkan konfirmasi penguji. Namun, build APK pada laptop pengembang belum dapat dilakukan karena Android SDK belum tersedia.

Kendala yang masih perlu ditangani adalah penyimpanan data yang belum permanen, pengujian responsivitas pada berbagai ukuran layar, serta pemeriksaan aksesibilitas secara menyeluruh.

Melalui tugas ini, saya memperoleh pemahaman bahwa aplikasi tidak hanya perlu memiliki fitur yang berfungsi, tetapi juga harus terintegrasi, mudah digunakan, dan diuji sebelum dinyatakan siap dirilis.