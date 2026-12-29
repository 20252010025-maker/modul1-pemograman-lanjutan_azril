# Modul 1: Dasar-dasar Fungsi Python

Repository ini berisi kumpulan contoh program Python untuk mempelajari fungsi. Materi ini cocok untuk pemula yang baru mengenal cara membuat dan menggunakan fungsi, variabel, parameter, serta nilai kembalian.

## Materi yang Dipelajari

- Membuat dan memanggil fungsi
- Menampilkan hasil dengan parameter
- Menggunakan parameter keyword
- Menggunakan `*args` untuk menerima jumlah argumen yang fleksibel
- Menerima input dari pengguna
- Menggunakan `return` untuk mengembalikan nilai
- Perbedaan variabel global dan variabel lokal
- Membandingkan cara berulang tanpa fungsi dan dengan fungsi

## Daftar Contoh

| Nama file | Penjelasan |
| --- | --- |
| `FungsiPython.py` | Contoh fungsi paling sederhana untuk mencetak teks |
| `Fuungsi_SalamPagi.py` | Fungsi yang menerima satu nama sebagai parameter |
| `NotFungsi.py` | Contoh pencetakan berulang tanpa menggunakan fungsi |
| `Fungsi_2Parameter.py` | Fungsi dengan dua parameter untuk menghitung luas persegi panjang |
| `FungsiReturn.py` | Mengembalikan luas persegi panjang dengan `return` |
| `Fungsi_Keyword.py` | Pemanggilan fungsi menggunakan nama parameter atau keyword |
| `Fungsi_ArgFleksibel.py` | Penjumlahan dengan `*args` dan jumlah data yang fleksibel |
| `FungsiInput_ArgFleksibel.py` | Memasukkan beberapa bilangan dipisahkan spasi |
| `FungsiInput2_ArgFleksibel.py` | Memasukkan bilangan satu per satu sesuai jumlah yang ditentukan |
| `FungsiVar_GlobalLocal.py` | Perbedaan dan aturan variabel global serta variabel lokal |
| `FungsiVar_GlobalLocal2.py` | Contoh variabel lokal yang tidak dapat diakses dari luar fungsi |

## Persyaratan

- Python 3
- Terminal atau Command Prompt
- Teks editor, misalnya Visual Studio Code

Tidak ada library atau package tambahan yang perlu diinstal untuk menjalankan contoh pada folder ini.

## Cara Menjalankan

1. Pastikan Python sudah terpasang.

   Cek versi Python melalui terminal atau Command Prompt:

   ```bash
   python --version
   ```

2. Buka terminal pada folder `Modul1_Azril`.

   ```bash
   cd "Modul1_Azril"
   ```

3. Jalankan salah satu file contoh.

   ```bash
   python FungsiPython.py
   ```

   Contoh lain:

   ```bash
   python FungsiReturn.py
   python FungsiInput_ArgFleksibel.py
   python FungsiVar_GlobalLocal.py
   ```

Pada Windows, perintah Python dapat juga ditulis sebagai `py` jika `python` belum dikenali:

```bash
py FungsiPython.py
```

## Contoh Singkat

### Membuat dan Memanggil Fungsi

```python
def cetak_teks():
    print("Selamat Belajar Python")

cetak_teks()
```

Fungsi dimulai dengan kata kunci `def`, diikuti nama fungsi, tanda kurung `()`, dan titik dua `:`. Isi fungsi harus ditulis menjorok ke dalam. Fungsi baru dijalankan saat dipanggil.

### Parameter dan Nilai Kembalian

```python
def hitung_luas(panjang, lebar):
    return panjang * lebar

luas = hitung_luas(10, 8)
print(luas)
```

- `panjang` dan `lebar` adalah parameter.
- `10` dan `8` adalah argumen yang dikirim saat fungsi dipanggil.
- `return` mengembalikan hasil agar dapat disimpan dalam variabel atau digunakan lagi.

### Argumen Fleksibel dengan `*args`

```python
def jumlahkan(*args):
    total = 0
    for angka in args:
        total += angka
    return total

print(jumlahkan(1, 2, 3))
```

`*args` memungkinkan fungsi menerima banyak argumen tanpa menentukan jumlahnya sejak awal.

## Variabel Global dan Lokal

- Variabel global dibuat di luar fungsi dan dapat digunakan oleh bagian program lain.
- Variabel lokal dibuat di dalam fungsi dan hanya dapat digunakan di dalam fungsi tersebut.
- Jika variabel lokal dan global memiliki nama yang sama, variabel lokal akan digunakan di dalam fungsi.

## Struktur Folder

```text
Modul1_Azril/
|-- README.md
|-- FungsiPython.py
|-- Fuungsi_SalamPagi.py
|-- NotFungsi.py
|-- Fungsi_2Parameter.py
|-- FungsiReturn.py
|-- Fungsi_Keyword.py
|-- Fungsi_ArgFleksibel.py
|-- FungsiInput_ArgFleksibel.py
|-- FungsiInput2_ArgFleksibel.py
|-- FungsiVar_GlobalLocal.py
|-- FungsiVar_GlobalLocal2.py
```

## Rekomendasi Belajar

1. Jalankan `FungsiPython.py` terlebih dahulu.
2. Bandingkan `NotFungsi.py` dengan `Fuungsi_SalamPagi.py`.
3. Pelajari perbedaan `Fungsi_2Parameter.py` dan `FungsiReturn.py`.
4. Coba jalankan contoh input dan ubah nilainya.
5. Tambahkan fungsi baru sesuai pengetahuan yang telah dipelajari.

## Lisensi

Silakan gunakan repository ini untuk pembelajaran. Jika akan digunakan kembali secara luas, sebaiknya diskusikan lisensi yang sesuai dengan dosen atau pemilik project.
