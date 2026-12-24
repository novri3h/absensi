# Absensi
<img width="683" height="382" alt="Screenshot 2026-12-24 193920" src="https://github.com/user-attachments/assets/30e99f6b-993e-496b-b868-9bfb410969e6" />

# E-Absensi – Digital Attendance

**E-Absensi (Digital Attendance)** merupakan aplikasi absensi digital berbasis web yang dirancang untuk mempermudah proses pencatatan kehadiran pegawai secara online. Aplikasi ini dilengkapi dengan fitur pengambilan foto melalui kamera perangkat dan deteksi lokasi GPS secara real-time sebagai informasi pendukung validasi kehadiran.

Sistem ini menyediakan beberapa menu utama, yaitu Absensi, Riwayat, dan Ganti Password, dengan antarmuka yang sederhana, modern, dan mudah digunakan.

## 1. Dashboard Absensi

Dashboard merupakan halaman utama aplikasi yang digunakan pegawai untuk melakukan proses absensi.

Pada bagian header terdapat informasi:
- Nama halaman: Absensi.
- Deskripsi: Lakukan absensi dengan foto & GPS.
- Informasi tanggal dan waktu saat ini.
- Ikon kalender sebagai elemen informasi tanggal.

Dashboard memiliki dua panel utama, yaitu Foto Absensi dan Lokasi GPS.

## 2. Fitur Foto Absensi

Panel Foto Absensi digunakan untuk mengambil dokumentasi foto pegawai ketika melakukan absensi.

Fitur yang tersedia:

### A. Preview Kamera
Menampilkan area pratinjau kamera perangkat yang digunakan untuk pengambilan foto.

Informasi yang ditampilkan:
- Ikon kamera.
- Status kamera, misalnya Kamera tidak aktif.
- Tombol Aktifkan Kamera.

### B. Aktifkan Kamera
Tombol untuk mengaktifkan kamera perangkat sehingga aplikasi dapat menampilkan gambar secara langsung.

### C. Ambil Foto
Tombol untuk mengambil foto pegawai sebagai dokumentasi absensi.

Foto menjadi bagian dari data pendukung pencatatan kehadiran.

## 3. Fitur Lokasi GPS

Panel Lokasi GPS digunakan untuk mendeteksi dan menampilkan posisi geografis pegawai ketika melakukan absensi.

Fitur ini memberikan informasi lokasi secara real-time.

### A. Status Lokasi
Menampilkan status keberhasilan pendeteksian lokasi GPS.

Contoh status:
- Lokasi Didapat.

Status ini menunjukkan bahwa aplikasi berhasil memperoleh informasi lokasi perangkat.

### B. Peta Lokasi Absensi
Menampilkan posisi pengguna pada peta digital.

Fitur peta dilengkapi dengan:
- Marker lokasi absensi.
- Informasi titik koordinat.
- Lingkaran radius akurasi lokasi.
- Tombol Zoom In (+).
- Tombol Zoom Out (-).
- Popup informasi lokasi absensi.

Peta menggunakan Leaflet dengan sumber peta OpenStreetMap.

### C. Informasi Koordinat GPS
Di bawah peta terdapat panel informasi yang menampilkan:

- Latitude: Garis lintang lokasi pengguna.
- Longitude: Garis bujur lokasi pengguna.
- Akurasi: Tingkat ketelitian hasil pendeteksian GPS dalam satuan meter.

Informasi ini digunakan sebagai data pendukung untuk mengetahui lokasi pegawai ketika melakukan absensi.

### D. Kirim Absensi
Tombol Kirim Absensi digunakan untuk mengirimkan data kehadiran setelah proses pengambilan foto dan pendeteksian lokasi dilakukan.

Data pendukung absensi yang ditampilkan pada halaman meliputi:
- Dokumentasi foto pegawai.
- Koordinat latitude.
- Koordinat longitude.
- Tingkat akurasi GPS.
- Informasi tanggal dan waktu absensi.

## 4. Menu Navigasi

Pada bagian sidebar sebelah kiri terdapat beberapa menu utama.

### A. Absensi
Menu utama untuk melakukan pencatatan kehadiran pegawai menggunakan foto dan lokasi GPS.

### B. Riwayat
Menu untuk melihat catatan atau histori absensi yang telah dilakukan sebelumnya.

Menu ini berfungsi membantu pegawai memantau aktivitas kehadiran.

### C. Ganti Password
Menu untuk mengubah kata sandi akun pengguna.

Fitur ini membantu menjaga keamanan akses akun pegawai.

### D. Profil Pengguna
Menampilkan informasi akun yang sedang digunakan.

Informasi yang terlihat:
- Foto atau inisial profil.
- Nama pegawai.
- Jabatan atau jenis pengguna.

Contoh pada tampilan: Siti Aminah – Pegawai.

### E. Keluar (Logout)
Menu untuk mengakhiri sesi penggunaan aplikasi dan keluar dari akun yang sedang aktif.

## 5. Desain Antarmuka (User Interface)

Aplikasi menggunakan desain antarmuka modern dengan karakteristik sebagai berikut:

- Sidebar navigasi di sebelah kiri.
- Header halaman pada bagian atas.
- Layout utama menggunakan dua kolom.
- Panel foto absensi dengan kombinasi warna biru dan cyan.
- Panel lokasi GPS dengan kombinasi warna hijau.
- Kartu informasi dengan sudut membulat.
- Ikon visual untuk mempermudah identifikasi fitur.
- Tampilan peta digital yang terintegrasi.
- Desain minimalis dan responsif secara visual.

## 6. Alur Penggunaan Aplikasi

Berikut gambaran alur penggunaan fitur absensi:

1. Pegawai membuka aplikasi E-Absensi.
2. Pegawai masuk menggunakan akun yang telah tersedia.
3. Pegawai membuka menu Absensi.
4. Pegawai mengaktifkan kamera perangkat.
5. Pegawai mengambil foto melalui tombol Ambil Foto.
6. Aplikasi mendeteksi lokasi GPS perangkat.
7. Sistem menampilkan latitude, longitude, dan akurasi lokasi.
8. Pegawai menekan tombol Kirim Absensi.
9. Data absensi dikirim untuk dicatat oleh sistem.

## 7. Ringkasan Modul Aplikasi

| No. | Modul | Fungsi |
|---|---|---|
| 1 | Absensi | Melakukan pencatatan kehadiran |
| 2 | Foto Absensi | Mengambil foto melalui kamera |
| 3 | Lokasi GPS | Mendeteksi posisi geografis pegawai |
| 4 | Peta Digital | Menampilkan lokasi pada peta |
| 5 | Koordinat GPS | Menampilkan latitude dan longitude |
| 6 | Akurasi GPS | Menampilkan ketelitian lokasi |
| 7 | Kirim Absensi | Mengirim data kehadiran |
| 8 | Riwayat | Melihat histori absensi |
| 9 | Ganti Password | Mengubah kata sandi akun |
| 10 | Profil Pengguna | Menampilkan informasi pengguna |
| 11 | Logout | Keluar dari aplikasi |

## 8. Tujuan Pengembangan

Aplikasi E-Absensi dikembangkan dengan tujuan:

- Mempermudah proses pencatatan kehadiran pegawai.
- Mengurangi ketergantungan pada pencatatan absensi manual.
- Mendukung dokumentasi kehadiran menggunakan foto.
- Menyediakan informasi lokasi pegawai saat melakukan absensi.
- Membantu meningkatkan transparansi dan pengawasan kehadiran.
- Mempermudah pegawai dalam melihat riwayat absensi.
- Mendukung digitalisasi administrasi kepegawaian.

## 9. Akses Aplikasi

**Demo Aplikasi:**

https://novri3h.github.io/absensi/

---
   [![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/) [![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)

## Credit
> 𝕋𝕣𝕚 𝕙𝕒𝕣𝕥𝕠𝕟𝕠


[![My Blogs](https://img.shields.io/badge/Blogger-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://bit.ly/M-UMKM) [![Tik Tok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@_.n.a.d_) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/semut.nunggings/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/nadhif.studio/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://www.twitter.com/@ThE_dUduLs/)


**Catatan:** Dokumentasi ini dibuat berdasarkan tampilan antarmuka aplikasi E-Absensi yang tersedia. Detail implementasi teknis seperti bahasa pemrograman, database, sistem autentikasi, validasi radius lokasi, dan mekanisme penyimpanan foto perlu disesuaikan dengan kode sumber aplikasi.
