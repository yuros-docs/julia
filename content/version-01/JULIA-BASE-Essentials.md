---
date: 2026-12-28T09:00:00+07:00
title: "Julia Base Essentials"
group: "Julia"
sorts: 1
terms: "programing"
owner: Nur Adelia Sispa
description: "A basic explanation of Julia Base Essentials along with its characteristics, code examples, and basic functions."
---

## General

Julia Base merupakan kumpulan fungsi dan makro bawaan dalam bahasa pemrograman Julia yang digunakan untuk mendukung berbagai kebutuhan komputasi ilmiah dan numerik. Selain itu, Julia Base juga menyediakan kemampuan pemrograman umum seperti bahasa pemrograman lainnya. Julia menyediakan berbagai fungsi yang dikelompokkan berdasarkan topik tertentu. Pengguna juga dapat menambahkan kemampuan program melalui package yang tersedia.

Dalam penggunaannya, terdapat beberapa ketentuan dasar, yaitu:
1. Untuk menggunakan fungsi dari suatu modul, pengguna dapat memakai perintah `import Module`, kemudian memanggil fungsi dengan format `Module.fn(x)`.
2. Perintah `using Module` dapat digunakan untuk memuat modul sekaligus menggunakan seluruh fungsi yang telah diekspor ke dalam ruang lingkup saat ini.
3. Nama fungsi yang diakhiri tanda seru (`!`) umumnya menunjukkan bahwa fungsi tersebut mengubah argumen yang diberikan.
4. Beberapa fungsi memiliki versi yang mengubah data dan tidak mengubah data, seperti `sort!()` dan `sort()`.
5. Perilaku Base dan standard library dinyatakan stabil apabila telah didokumentasikan secara resmi dan tidak ditandai sebagai fitur yang belum stabil.

## Attribute

| Istilah | Penjelasan |
|---|---|
| `Base` | Modul utama yang menyediakan fungsi dasar dalam Julia. |
| `import` | Memuat modul agar fungsi di dalamnya dapat dipanggil menggunakan nama modul. |
| `using` | Memuat modul dan menyediakan fungsi yang telah diekspor agar dapat digunakan secara langsung. |
| `!` | Tanda pada nama fungsi yang umumnya menunjukkan perubahan terhadap argumen. |
| `sort()` | Mengurutkan data tanpa mengubah koleksi aslinya. |
| `sort!()` | Mengurutkan data dengan mengubah koleksi aslinya. |
| `@show` | Makro untuk menampilkan ekspresi beserta hasilnya. |
| `include()` | Memuat dan menjalankan kode dari file sumber Julia. |
| `Module` | Ruang lingkup terpisah untuk mengelompokkan fungsi, variabel, dan definisi lainnya. |
| `summarysize()` | Menghitung perkiraan ukuran memori objek beserta objek lain yang dapat dijangkaunya. |

## Example

Bentuk umum:

```julia
# Menggunakan import
import Module
Module.fn(x)

# Menggunakan using
using Module
fn(x)

# Menggunakan fungsi yang mengubah data
sort!(data)

# Menggunakan fungsi tanpa mengubah data asli
sort(data)

# Menampilkan hasil ekspresi
@show expression
```

### code snipet 1

Menghitung rata-rata nilai menggunakan modul Statistics.

```julia
import Statistics

nilai = [75, 80, 90, 85, 95]

hasil = Statistics.mean(nilai)

println(hasil)
```

Output:

```text
85.0
```

### code snipet 2

Mengurutkan daftar angka tanpa mengubah data awal.

```julia
angka = [8, 3, 6, 1, 5]

hasil = sort(angka)

println("Data awal: ", angka)
println("Data urut: ", hasil)
```

Output:

```text
Data awal: [8, 3, 6, 1, 5]
Data urut: [1, 3, 5, 6, 8]
```

### code snipet 3

Mengubah urutan data secara langsung menggunakan `sort!()`.

```julia
angka = [9, 4, 7, 2, 6]

sort!(angka)

println(angka)
```

Output:

```text
[2, 4, 6, 7, 9]
```

### code snipet 4

Menampilkan variabel dan hasil perhitungan menggunakan makro `@show`.

```julia
harga = 15000
jumlah = 4

total = harga * jumlah

@show harga
@show jumlah
@show total
```

Output:

```text
harga = 15000
jumlah = 4
total = 60000
```

### code snipet 5

Menghitung ukuran memori suatu objek menggunakan fungsi `sizeof()`.

```julia
data = Int32(100)

ukuran = sizeof(data)

println("Ukuran objek: ", ukuran, " byte")
```

Output:

```text
Ukuran objek: 4 byte
```

## Security and Privacy

- Gunakan modul dan ruang lingkup yang sesuai untuk menghindari konflik nama dalam program.
- Periksa kode dari file lain sebelum menjalankannya menggunakan fungsi `include()`.
- Perhatikan sumber package yang digunakan untuk menghindari penggunaan kode yang tidak tepercaya.
- Kelola penggunaan memori agar program dapat berjalan dengan baik.
- Dokumentasi Julia Base Essentials tidak secara khusus menyediakan fitur enkripsi atau perlindungan privasi data.

## Technical Summary

- `Base` merupakan modul utama yang menyediakan fungsi dan makro bawaan Julia.
- `import` dan `using` digunakan untuk memuat serta mengakses modul.
- Fungsi dengan tanda seru (`!`) umumnya digunakan untuk mengubah argumen secara langsung.
- `sort()` dan `sort!()` memiliki perbedaan dalam cara mengelola data.
- `@show` digunakan untuk menampilkan ekspresi beserta hasilnya.
- `include()` digunakan untuk memuat kode dari file lain.
- Julia memiliki sistem modul untuk mengatur ruang lingkup dan pengelompokan kode.
- Dokumentasi Base mengelompokkan fungsi berdasarkan topik agar mudah dipelajari.

## Spesifications

| Item | Keterangan |
|---|---|
| Nama teknologi | Julia |
| Bagian dokumentasi | Base |
| Materi | Essentials |
| Jenis | Bahasa pemrograman |
| Kegunaan | Komputasi ilmiah, numerik, dan pemrograman umum |
| Modul utama | Base |
| Pemanggilan modul | `import` dan `using` |
| Fungsi | Built-in Functions |
| Makro | `@show` |
| Pengelolaan kode | `include()` |
| Pengurutan data | `sort()` dan `sort!()` |
| Dokumentasi | Julia Documentation |
| Versi dokumentasi | v1.13.5 |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Julia Base | Ya | Bagian utama dari bahasa pemrograman Julia. |
| Standard Library | Ya | Menyediakan modul tambahan untuk berbagai kebutuhan. |
| Packages | Ya | Dapat digunakan untuk memperluas kemampuan Julia. |
| REPL | Ya | Mendukung eksekusi kode secara interaktif. |
| Project.toml | Ya | Digunakan untuk mengatur informasi dan dependensi proyek. |
| Manifest.toml | Ya | Menyimpan informasi versi dependensi proyek. |
| Statistics | Ya | Menyediakan fungsi statistik seperti `mean()`. |

## Reference

- The Julia Project. (n.d.). *Base: Essentials*. Julia Documentation. https://docs.julialang.org/en/v1/base/base/#Essentials
- The Julia Project. (n.d.). *Julia documentation*. https://docs.julialang.org/en/v1/
