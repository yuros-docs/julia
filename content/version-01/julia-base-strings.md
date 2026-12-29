---
date: 2026-12-28T09:00:00+07:00
title: "Juli Base Strings"
group: "Julia"
sorts: 5
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "Documentation regarding string data types, characters, and text-processing functions in the Julia programming language."
---
## General
Strings merupakan bagian dari Julia yang digunakan untuk menyimpan dan mengolah teks. Dokumentasi Base Strings menjelaskan berbagai tipe dan fungsi yang berkaitan dengan string, seperti pembuatan string, penggabungan teks, penghitungan panjang, pencarian, penggantian, pemisahan, serta pengolahan karakter.

Julia mendukung teks Unicode sehingga string tidak hanya dapat berisi huruf dan angka biasa, tetapi juga karakter dari berbagai bahasa dan simbol. Dalam dokumentasinya, string dan karakter memiliki tipe serta cara pengindeksan yang berbeda.
## Attribute
Beberapa tipe dan fungsi yang dibahas dalam dokumentasi Base Strings antara lain:

- **AbstractString**: Tipe abstrak yang menjadi dasar untuk berbagai jenis string di Julia.
- **String**: Tipe string yang digunakan untuk menyimpan kumpulan karakter.
- **AbstractChar**: Tipe abstrak untuk merepresentasikan karakter.
- **Char**: Tipe karakter yang digunakan untuk menyimpan satu karakter Unicode.
- **SubString**: Tipe yang merepresentasikan bagian dari suatu string.
- **length()**: Menghitung jumlah karakter dalam string.
- **sizeof()**: Menghitung ukuran string dalam satuan byte.
- **ncodeunits()**: Menghitung jumlah code unit dalam string.
- **string()**: Menggabungkan beberapa nilai menjadi satu string.
- **repeat()**: Mengulang string atau karakter.
- **replace()**: Mengganti bagian tertentu dalam string.
- **split()**: Memisahkan string berdasarkan pembatas tertentu.
- **uppercase() dan lowercase()**: Mengubah huruf menjadi huruf kapital atau huruf kecil.
- **strip()**: Menghapus karakter tertentu pada bagian awal dan akhir string.
- **Regex**: Tipe untuk merepresentasikan pola pencarian dalam teks.
## Example
### code snipet 1
**Kasus: Menghitung jumlah karakter dan ukuran byte**

```julia
teks = "Buku μ"

println(length(teks))
println(sizeof(teks))
println(ncodeunits(teks))
```

**Output:**
```text
6
7
7
```
### code snipet 2
**Kasus: Menggabungkan dan mengulang teks**

```julia
judul = "Ilmu Perpustakaan"
hasil = judul * " UIN Jakarta"

println(hasil)
println(repeat("Buku ", 3))
```

**Output:**
```text
Ilmu Perpustakaan UIN Jakarta
Buku Buku Buku 
```

### code snipet 3
**Kasus: Mengganti dan memisahkan teks**

```julia
judul = "Buku Lama"
judul_baru = replace(judul, "Lama" => "Baru")

kategori = split("Katalog,Arsip,Referensi", ",")

println(judul_baru)
println(kategori)
```

**Output:**
```text
Buku Baru
SubString{String}["Katalog", "Arsip", "Referensi"]
```
### code snipet 4
**Kasus: Mencari pola angka dalam teks**

```julia
informasi = "Buku diterbitkan tahun 2024"
pola = r"\d{4}"

hasil = match(pola, informasi)

println(hasil.match)
```
**Output:**
```text
2024
```
### code snipet 5
**Kasus: Mengubah huruf dan menghapus spasi**

```julia
judul = "  ilmu perpustakaan  "
println(uppercase(strip(judul)))
println(lowercase("JULIA"))
```
**Output:**
```text
ILMU PERPUSTAKAAN
julia
```
## Security and Privacy
Dokumentasi Base Strings tidak menyediakan pembahasan khusus mengenai keamanan dan privasi data. Namun, terdapat beberapa catatan yang berkaitan dengan keamanan penggunaan fungsi string.

Salah satunya adalah fungsi `unsafe_string()` yang digunakan untuk mengubah pointer menjadi string. Penggunaan fungsi ini perlu diperhatikan karena pointer atau panjang data yang tidak valid dapat menyebabkan program mengalami kesalahan hingga crash.

Dokumentasi juga menjelaskan penggunaan interpolasi pada pola regular expression. Untuk menghindari variabel yang disisipkan dianggap sebagai bagian dari pola, Julia menyediakan cara escaping menggunakan `\Q` dan `\E`.
## Technical Summary
Pengolahan string pada Julia menggunakan berbagai tipe dan fungsi yang tersedia dalam Base Strings. String disimpan menggunakan code unit, sedangkan karakter di dalamnya dapat menggunakan Unicode.

Pengindeksan string dilakukan berdasarkan indeks code unit yang valid. Karena satu karakter Unicode dapat menggunakan lebih dari satu byte, jumlah karakter dan jumlah byte dalam string tidak selalu sama.

Julia juga menyediakan fungsi untuk menggabungkan, mengulang, mencari, mengganti, memisahkan, dan mengubah teks. Selain itu, terdapat dukungan regular expression untuk melakukan pencarian berdasarkan pola tertentu.
## Spesifications
Beberapa spesifikasi teknis yang dijelaskan dalam dokumentasi Base Strings:

- String Julia mendukung karakter Unicode.
- Tipe `Char` menggunakan representasi 32-bit.
- String menggunakan indeks yang dimulai dari 1 untuk code unit pertama.
- `length()` digunakan untuk menghitung jumlah karakter.
- `sizeof()` digunakan untuk mengetahui ukuran string dalam byte.
- `ncodeunits()` digunakan untuk menghitung jumlah code unit.
- `transcode()` menyediakan konversi encoding ke dan dari UTF-8.
- Regular expression direpresentasikan menggunakan tipe `Regex`.
- `LazyString` tersedia mulai Julia 1.8.
## Compability
| Teknologi atau tipe | Keterangan |
|---|---|
| Unicode | String Julia mendukung karakter Unicode. |
| UTF-8 | Digunakan dalam representasi string dan menjadi dasar konversi encoding melalui `transcode()`. |
| UTF-16 | Dapat dikonversi ke atau dari UTF-8 menggunakan `transcode()`. |
| UTF-32 | Dapat dikonversi ke atau dari UTF-8 menggunakan `transcode()`. |
| C-style strings | Dapat diolah menggunakan fungsi `unsafe_string()` dengan pointer yang sesuai. |
| Regular expression | Dapat digunakan bersama string untuk pencarian pola menggunakan `Regex` dan `match()`. |
## Reference
- Julia Documentation. (n.d.). *Strings*. The Julia Language. https://docs.julialang.org/en/v1/base/strings/
