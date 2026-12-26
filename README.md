# Perpustakaan Mini C++

Program aplikasi perpustakaan berbasis terminal yang dibuat menggunakan C++. Program mendukung pengelolaan data buku, status peminjaman, pencarian, penghapusan/pemulihan buku, serta penyimpanan data ke file teks.

## Fitur

- Menampilkan daftar buku aktif
- Menambah dan mengedit data buku
- Menghapus dan memulihkan data buku
- Mengatur buku boleh atau tidak boleh dipinjam
- Mencari buku berdasarkan judul
- Menampilkan, menambah, dan mengembalikan data pinjaman
- Menyimpan data buku dan pinjaman ke file teks

## Persyaratan

- Compiler C++ dengan dukungan C++11 atau lebih baru
- Contoh compiler yang didukung: G++ (Linux/macOS) atau MinGW (Windows)

## Cara Menjalankan

### Linux/macOS

```bash
g++ -std=c++11 -Wall -Wextra -pedantic perpustakaan_mini.cpp -o perpustakaan_mini
./perpustakaan_mini
```

### Windows dengan MinGW

```powershell
g++ -std=c++11 -Wall -Wextra -pedantic perpustakaan_mini.cpp -o perpustakaan_mini.exe
.\perpustakaan_mini.exe
```

Jalankan program dari direktori proyek agar file penyimpanan dapat dibuat dan dibaca dengan benar.

## Menu Program

| Pilihan | Fungsi |
|---|---|
| 1 | Tampilkan daftar buku |
| 2 | Tambahkan buku |
| 3 | Edit data buku |
| 4 | Hapus buku |
| 5 | Tampilkan buku yang dihapus |
| 6 | Atur buku tidak boleh dipinjam |
| 7 | Atur buku boleh dipinjam |
| 8 | Pulihkan buku yang dihapus |
| 9 | Cari buku berdasarkan nama |
| 10 | Tampilkan data pinjaman |
| 11 | Pinjam buku |
| 12 | Kembalikan buku |
| 13 | Simpan data buku |
| 14 | Simpan data pinjaman |
| 15 | Keluar dan simpan data |

## Penyimpanan Data

Program secara otomatis memuat dan menyimpan data melalui dua file teks:

- `data_buku.txt`: menyimpan data buku
- `data_pinjaman.txt`: menyimpan data pinjaman

Kedua file tersebut dibuat/diubah pada direktori tempat program dijalankan. Jika file belum tersedia, program akan menampilkan pesan bahwa file belum dapat dibuka.

### Format `data_buku.txt`

Data dipisahkan menggunakan karakter `|`:

```text
id|judul|pengarang|penerbit|tahun_terbit|genre|stok|boleh_dipinjam|dihapus
```

Nilai `boleh_dipinjam` dan `dihapus` menggunakan `1` untuk aktif/benar dan `0` untuk tidak aktif/salah.

### Format `data_pinjaman.txt`

```text
id_pinjaman|id_buku|nama_peminjam|tanggal_pinjam|tanggal_kembali
```

Format tanggal yang digunakan adalah `DD/MM/YYYY`.

> File `*.txt` telah dimasukkan ke `.gitignore`, sehingga data lokal tidak ikut tersimpan ke repository Git.

## Struktur Utama

- `perpustakaan_mini.cpp` - kode utama aplikasi
- `data_buku.txt` - penyimpanan data buku
- `data_pinjaman.txt` - penyimpanan data pinjaman

## Contoh Alur Penggunaan

1. Jalankan program.
2. Pilih menu **2** untuk menambah buku.
3. Masukkan informasi buku yang diminta.
4. Pilih menu **11** untuk meminjam buku.
5. Masukkan ID buku dan nama peminjam.
6. Pilih menu **12** untuk mengembalikan buku.
7. Pilih menu **15** untuk keluar; data akan tersimpan secara otomatis.

## Batasan Program

- Data buku dan data pinjaman dibatasi masing-masing maksimal 100 record.
- Penyimpanan dilakukan dalam bentuk file teks, bukan database.
- Tidak ada autentikasi atau pembagian peran pengguna.
