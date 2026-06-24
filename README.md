# ePub Library UIN

Aplikasi perpustakaan digital berbasis web untuk membaca dan mengelola buku dalam format ePub. Aplikasi ini memiliki fitur login, manajemen upload buku, membaca buku dengan fitur penerjemah teks (translate), stabilo (highlight), dan penanda halaman (bookmark).

## 🚀 Alur Kerja Aplikasi (Flow)

Aplikasi ini memiliki 3 halaman utama yang saling terhubung:

### 1. Halaman Login & Registrasi (`index.html`)
- **Registrasi**: Pengguna baru dapat mendaftarkan akun. Data username dan password akan disimpan ke dalam database simulasi (file `users.json`) melalui endpoint `/api/register`.
- **Login**: Pengguna memasukkan username dan password. Sistem memverifikasinya melalui endpoint `/api/login`. Jika berhasil, username akan disimpan sementara di `localStorage` browser dan pengguna diarahkan ke **Dashboard**.
- **Fitur Tambahan**: Halaman ini mendukung mode gelap (Dark Mode) dan pilihan multibahasa (Indonesia / Inggris).

### 2. Halaman Dashboard (`dashboard.html`)
Ini adalah halaman utama setelah pengguna berhasil login.
- **Daftar Koleksi Buku**: Menampilkan daftar semua buku ePub yang tersedia. Data diambil dari server (`books.json`) melalui endpoint `/api/books`.
- **Upload Buku**: Pengguna dapat mengunggah buku ePub baru beserta judul dan kategorinya. File ePub akan disimpan di folder `uploads/` dan datanya di `books.json` melalui `/api/upload`.
- **Pencarian & Filter**: Pengguna dapat mencari buku berdasarkan judul atau memfilter buku berdasarkan program studi (kategori).
- **Terakhir Dibaca (Bookmark)**: Menampilkan riwayat bacaan terakhir pengguna yang datanya diambil secara lokal dari `localStorage`.
- **Mulai Membaca**: Ketika tombol **BACA** ditekan, informasi jalur file buku akan disimpan di `localStorage` dan pengguna diarahkan ke halaman **Reader**.

### 3. Halaman Pembaca (Reader) (`reader.html`)
Halaman ini menggunakan library `epub.js` untuk merender isi file ePub agar nyaman dibaca.
- **Navigasi & Daftar Isi (TOC)**: Pengguna dapat berpindah halaman menggunakan tombol panah, keyboard (Arrow Keys), atau melompat ke bab tertentu melalui menu Daftar Isi di sidebar.
- **Pencarian Kata**: Pengguna dapat mencari kata atau kalimat tertentu di seluruh isi buku.
- **Penerjemah Teks (Translate)**: Pengguna dapat memblok teks dalam buku lalu menekan tombol "Translate" untuk menerjemahkan teks tersebut ke bahasa Indonesia, Inggris, Jawa, atau Sunda (menggunakan MyMemory API).
- **Stabilo (Highlight)**: Pengguna dapat mewarnai teks penting. Data stabilo (beserta posisinya/CFI) dikirim dan disimpan ke server (`highlight.json`) melalui `/api/highlights`, sehingga tidak akan hilang saat buku dibuka kembali.
- **Simpan Bookmark**: Pengguna dapat menyimpan posisi halaman terakhir yang dibaca ke dalam `localStorage`. Bookmark ini akan muncul di sidebar Dashboard.
- **Progres & Waktu**: Terdapat *progress bar* di bagian atas, penunjuk halaman, serta pelacak waktu (stopwatch) yang menghitung durasi membaca.
- **Tema (Dark/Light)**: Pembaca dapat mengganti warna latar belakang halaman agar tidak menyilaukan mata.

## 🛠️ Arsitektur Backend (Node.js/Express)

Backend menggunakan Node.js dengan framework Express.
- `server.js`: Menjalankan server lokal, melayani file statis, dan menyediakan API REST.
- `Database`: Menggunakan file JSON lokal untuk simulasi database:
  - `users.json`: Menyimpan data akun pengguna.
  - `books.json`: Menyimpan metadata buku (judul, kategori, uploader, file path).
  - `highlight.json`: Menyimpan data sorotan teks (highlight) setiap pengguna untuk setiap buku.
- `multer`: Middleware untuk menangani upload file ePub ke folder `uploads/`.

## 📦 Cara Menjalankan Project

1. Buka terminal dan arahkan ke direktori project.
2. Jalankan perintah `npm install` untuk mengunduh semua dependensi (`express`, `multer`, `cors`, `body-parser`).
3. Jalankan server dengan perintah `node server.js`.
4. Buka browser dan akses alamat `http://localhost:3000`.
