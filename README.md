# QuestFirebase_0263

Aplikasi Android Jetpack Compose **Data Firebase** yang terhubung dengan **Firebase Cloud Firestore** untuk menampilkan dan menambahkan data siswa.

## Fitur yang Diimplementasikan
- **Read (`HalamanHome`)**: Menampilkan daftar data siswa dari Cloud Firestore (`collection: "siswa"`), lengkap dengan state Loading dan Error (Retry) serta tombol tambah (`+`).
- **Create (`HalamanEntry`)**: Form tambah siswa (*Nama*, *Alamat*, *Telpon*) dengan validasi input yang otomatis mengaktifkan tombol **Submit** saat semua kolom terisi.

## Screenshot Hasil Running & Operasi

### 1. Tampilan Awal Halaman Home
![Tampilan Awal Halaman Home](screenshots/01_home_awal.jpg)

### 2. Halaman Tambah Siswa (Form Kosong)
![Halaman Tambah Siswa Kosong](screenshots/02_tambah_siswa_kosong.jpg)

### 3. Halaman Tambah Siswa (Form Terisi & Valid)
![Halaman Tambah Siswa Terisi](screenshots/03_tambah_siswa_terisi.jpg)

### 4. Halaman Home Setelah Data Berhasil Ditambahkan
![Halaman Home Setelah Data Masuk](screenshots/04_home_setelah_tambah.jpg)

### 5. Data Tersimpan di Firebase Cloud Firestore
![Cloud Firestore Console](screenshots/05_firestore_console.jpg)