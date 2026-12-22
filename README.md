# Modul 6 - Pemrograman Python Lanjutan

Repository ini berisi contoh program Python untuk mempelajari beberapa cara membuat program:

- Pemrograman prosedural
- Pemrograman fungsional
- Pemrograman berorientasi objek (OOP)
- Pengelolaan data sederhana untuk karyawan

Materi ini dibuat agar mudah dipahami oleh pemula.

## Isi Project

| File | Penjelasan |
| --- | --- |
| `Prosedural.py` | Menghitung luas segitiga dengan fungsi dan input dari pengguna. |
| `Fungsional.py` | Menghitung luas segitiga menggunakan fungsi yang menerima dan mengembalikan nilai. |
| `OOP.py` | Membuat objek segitiga menggunakan class dan method. |
| `ProgramManajemenKaryawan.py` | Contoh class `Karyawan`, atribut kelas, atribut objek, dan perhitungan gaji. |

## Yang Dibutuhkan

- Python 3
- Terminal atau Command Prompt
- Editor teks, seperti Visual Studio Code

### Mengecek Python

Jalankan perintah berikut di terminal:

```bash
python --version
```

Jika Python belum terpasang, unduh dan pasang Python 3 dari situs resmi Python.

## Cara Menjalankan

1. Download atau clone repository ini.
2. Buka terminal atau Command Prompt.
3. Masuk ke folder project.
4. Jalankan salah satu file berikut.

### Contoh Prosedural

```bash
python Prosedural.py
```

Program meminta dua nilai, yaitu panjang alas dan tinggi segitiga.

### Contoh Fungsional

```bash
python Fungsional.py
```

Program akan menghitung luas segitiga dengan dan tanpa input pengguna.

### Contoh OOP

```bash
python OOP.py
```

Program membuat dua objek segitiga dan menampilkan luas masing-masing.

### Contoh Manajemen Karyawan

```bash
python ProgramManajemenKaryawan.py
```

Program meminta data untuk dua karyawan:

- Nama
- Jabatan
- Gaji
- Status performa (`yes` atau `no`)

Jawaban untuk performa hanya bisa menggunakan `yes` untuk mendapatkan bonus tahunan.

## Konsep yang Dipelajari

### 1. Fungsi

Fungsi digunakan untuk mengelompokkan perintah agar lebih mudah dipakai kembali.

### 2. Parameter dan Nilai Kembalian

Pada contoh fungsional, nilai `alas` dan `tinggi` dikirim ke fungsi, lalu fungsi mengembalikan hasil luas.

### 3. Class dan Object

Class adalah cetakan atau blueprint. Object adalah hasil dari class tersebut.

Contohnya:

```python
segitiga1 = Segitiga(5, 10)
```

Di sini `segitiga1` adalah object yang dibuat dari class `Segitiga`.

### 4. Atribut

Data yang disimpan dalam object disebut atribut. Contohnya `nama`, `jabatan`, dan `gaji`.

### 5. Method

Method adalah fungsi yang berada di dalam class. Contohnya `get_luas()` dan `total_gaji()`.

## Rumus Luas Segitiga

```text
Luas = 1/2 x alas x tinggi
```

Contoh:

- Alas = 5
- Tinggi = 10
- Luas = `1/2 x 5 x 10 = 25`

## Catatan

- Masukkan angka menggunakan titik sebagai desimal, contoh `4.5`.
- Ikuti instruksi input yang ditampilkan oleh terminal.
- Untuk menghentikan program, tutup terminal atau tekan `Ctrl + C`.

## Lisensi

Project ini dibuat untuk tujuan pembelajaran.
