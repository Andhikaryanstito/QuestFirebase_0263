# QuestFirebase_0263

Aplikasi Android Jetpack Compose **Data Firebase** yang terhubung dengan **Firebase Cloud Firestore** untuk mengelola data siswa (**CRUD: Create, Read, Update, Delete**).

## Fitur yang Diimplementasikan
- **Read (`HalamanHome`)**: Menampilkan daftar data siswa dari Cloud Firestore (`collection: "siswa"`), state Loading dan Error (`Retry`), tombol tambah (`+`), serta navigasi ke halaman detail saat item diklik.
- **Create (`HalamanEntry`)**: Form tambah siswa (*Nama*, *Alamat*, *Telpon*) dengan validasi input yang otomatis mengaktifkan tombol **Submit** saat semua kolom terisi.
- **Detail (`HalamanDetail`)**: Menampilkan detail data siswa berdasarkan `id`, tombol edit (FAB), dan tombol hapus dengan dialog konfirmasi.
- **Update (`HalamanEdit`)**: Mengubah data siswa yang sudah ada dan menyimpannya kembali ke Cloud Firestore.
- **Delete (`HalamanDetail`)**: Menghapus dokumen siswa dari Cloud Firestore setelah konfirmasi pengguna.

---

## Screenshot Hasil Running — Activity 11 (Firebase 1: Create & Read)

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

---

## Screenshot Hasil Running — Activity 12 (Firebase 2: CRUD Lengkap)

### 1. Halaman Home Awal
![Halaman Home Awal](screenshots/activity12/01_home_awal.jpg)

### 2. Tambah Siswa (Create)
![Tambah Siswa](screenshots/activity12/02_tambah_siswa.jpg)

### 3. Halaman Home Setelah Tambah Data
![Halaman Home Setelah Tambah](screenshots/activity12/03_home_setelah_tambah.jpg)

### 4. Firestore Console Setelah Tambah Data
![Firestore Setelah Tambah](screenshots/activity12/04_firestore_setelah_tambah.jpg)

### 5. Halaman Detail Siswa (Read Detail)
![Halaman Detail Siswa](screenshots/activity12/05_detail_siswa.jpg)

### 6. Halaman Edit Siswa (Update)
![Halaman Edit Siswa](screenshots/activity12/06_edit_siswa.jpg)

### 7. Halaman Home Setelah Edit Data
![Halaman Home Setelah Edit](screenshots/activity12/07_home_setelah_edit.jpg)

### 8. Firestore Console Setelah Edit Data
![Firestore Setelah Edit](screenshots/activity12/08_firestore_setelah_edit.jpg)

### 9. Dialog Konfirmasi Hapus Siswa (Delete)
![Dialog Konfirmasi Hapus](screenshots/activity12/09_dialog_konfirmasi_hapus.jpg)

### 10. Halaman Home Setelah Hapus Data
![Halaman Home Setelah Hapus](screenshots/activity12/10_home_setelah_hapus.jpg)

### 11. Firestore Console Setelah Hapus Data
![Firestore Setelah Hapus](screenshots/activity12/11_firestore_setelah_hapus.jpg)