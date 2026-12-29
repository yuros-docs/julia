---
date: 2026-12-28T09:00:00+07:00
title: "Array Satu dan Banyak Dimensi di Julia"
group: "julia array"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan array di Julia beserta contohnya."
---

## General

Julia punya dukungan array yang kuat. Array tidak diperlakukan secara khusus, karena sebagian besar pustakanya juga ditulis dengan Julia. Kita bahkan bisa membuat tipe array sendiri dari `AbstractArray`.

Array adalah kumpulan data yang disusun dalam bentuk kisi dengan satu dimensi atau lebih. Array tanpa dimensi juga bisa dibuat. Isinya boleh tipe apa saja (`Any`), tapi untuk perhitungan lebih baik memakai tipe yang jelas seperti `Int32` atau `Float64`.

Kode Julia tidak harus ditulis dengan gaya vektor supaya cepat. Perulangan biasa pun tetap efisien.

Saat array dikirim ke fungsi, isinya tidak disalin, jadi fungsi bisa mengubah array aslinya. Biasanya fungsi yang mengubah argumen diberi tanda `!`, misalnya `sort!`. Sementara `sort` menghasilkan salinan baru.

### Membuat Array

Ukuran array bisa ditulis sebagai beberapa angka atau satu tuple. Jika tipe tidak disebutkan, fungsi seperti `zeros` dan `ones` memakai `Float64`.

| Fungsi | Hasil |
| --- | --- |
| `Array{T}(undef, dims...)` | array yang belum diisi |
| `zeros`, `ones` | berisi 0 atau 1 |
| `trues`, `falses` | berisi true atau false |
| `reshape` | data sama, bentuk berbeda |
| `copy`, `deepcopy` | salinan biasa atau salinan sampai ke isi terdalam |
| `similar` | array kosong yang mirip array lain |
| `reinterpret` | data biner sama, dibaca sebagai tipe lain |
| `rand`, `randn` | angka acak seragam atau distribusi normal |
| `Matrix{T}(I, m, n)` | matriks identitas, perlu `using LinearAlgebra` |
| `range` | deret angka dengan jarak sama |
| `fill`, `fill!` | diisi dengan nilai tertentu |

### Array Literal

Array bisa dibuat langsung dengan kurung siku, misalnya `[a, b, c]`. Tipe elemennya ditentukan otomatis. Kalau tipenya berbeda tapi bisa disamakan, Julia akan mengubahnya. Kalau tidak bisa, hasilnya `Vector{Any}`. Tipe juga bisa ditentukan sendiri dengan `T[a, b, c]`.

### Penggabungan (Concatenation)

- `;` atau baris baru menggabungkan secara vertikal (ke bawah).
- Spasi, tab, atau `;;` menggabungkan secara horizontal (ke samping).
- `;;;` menggabungkan di dimensi ketiga, dan seterusnya sesuai jumlah titik koma.
- Spasi lebih didahulukan daripada titik koma. Titik koma yang lebih sedikit juga didahulukan.
- Spasi dan `;;` tidak boleh dicampur, kecuali `;;` dipakai untuk menyambung baris.

Fungsi yang setara adalah `vcat` (vertikal), `hcat` (horizontal), `hvcat` (keduanya), `hvncat` (banyak dimensi), dan `cat` (dimensi pilihan).

### Comprehension dan Generator

Comprehension adalah cara singkat membuat array dari perulangan, bentuknya `[ekspresi for x in data]`. Kita bisa memakai lebih dari satu `for` dan menyaring data dengan `if`.

Kalau kurung sikunya tidak dipakai, hasilnya disebut generator. Nilainya dibuat saat dibutuhkan, jadi tidak perlu menyimpan array dulu.

### Indexing

Elemen diambil dengan `A[i1, i2, ...]`. Kata `end` berarti indeks terakhir. Tanda `:` berarti semua elemen di dimensi itu.

Indeks bisa berupa:

- Angka biasa, untuk satu elemen.
- Range atau array angka, untuk beberapa elemen.
- `CartesianIndex`, yaitu gabungan beberapa indeks dalam satu objek (tidak bisa dipakai bersama `end`).
- Array boolean (logical indexing), yang mengambil elemen pada posisi bernilai `true`.

Jika semua indeks berupa angka, hasilnya satu elemen. Jika ada yang berupa array, hasilnya array, dan bentuknya mengikuti bentuk indeks tersebut.

### Mengubah Isi Array

Isi array diubah dengan `A[i1, i2, ...] = X`. Kalau yang diubah banyak posisi, ukuran `X` harus sesuai. Untuk mengisi banyak posisi dengan satu nilai, pakai `.=`.

### Cartesian dan Linear Indexing

Cartesian indexing memakai satu indeks untuk tiap dimensi, misalnya baris dan kolom. Linear indexing hanya memakai satu angka, dihitung menurun per kolom.

`CartesianIndices` mengubah indeks linear ke cartesian, dan `LinearIndices` melakukan sebaliknya. Indeks di ujung boleh dihilangkan jika ukuran dimensinya 1. Indeks tambahan juga boleh ditulis asal nilainya 1.

### Iterasi

Gunakan `for a in A` kalau hanya perlu nilainya, dan `for i in eachindex(A)` kalau perlu indeksnya. `eachindex` lebih disarankan daripada `1:length(A)`.

Untuk tipe array buatan sendiri yang cepat diakses secara linear, atur `Base.IndexStyle` menjadi `IndexLinear()`.

### Operasi dan Broadcasting

Array mendukung operator seperti `+`, `-`, `*`, `/`, `\`, `^`, serta pembandingan `==`, `!=`, `≈`, dan `≉`.

Tanda titik membuat operasi berlaku ke setiap elemen, misalnya `.+`, `.*`, `.==`, atau `sin.(x)`. Ini disebut broadcasting. Ukuran dimensi yang hanya 1 akan diperluas otomatis tanpa memboroskan memori. Beberapa operasi bertitik juga digabung menjadi satu perulangan.

Bedakan `max.(a, b)` yang membandingkan per elemen dengan `maximum(a)` yang mencari nilai terbesar.

Kalau ingin satu array dianggap sebagai satu nilai saat broadcasting, bungkus dalam tuple.

### Implementasi

`AbstractArray{T,N}` adalah tipe dasar array, dengan `T` sebagai tipe elemen dan `N` jumlah dimensi. Tipe buatan sendiri umumnya perlu menyediakan `size` dan `getindex`, ditambah `setindex!` kalau bisa diubah, serta sebaiknya `similar`.

- `DenseArray`: elemennya tersimpan berurutan per kolom. `Array`, `Vector`, dan `Matrix` termasuk di sini.
- `SubArray`: dibuat dengan `view` atau `@views`, memakai memori array asli tanpa menyalin.
- `BitArray`: array boolean hemat memori, satu bit per nilai.
- Strided array: elemennya punya jarak tetap di memori, sehingga bisa dipakai pustaka seperti BLAS dan LAPACK. Jarak ini dilihat dengan `stride` dan nilainya bisa negatif.

## Attribute

| Fungsi | Kegunaan |
| --- | --- |
| `eltype(A)` | tipe elemen |
| `length(A)` | jumlah elemen |
| `ndims(A)` | jumlah dimensi |
| `size(A)`, `size(A,n)` | ukuran semua dimensi atau dimensi ke-n |
| `axes(A)`, `axes(A,n)` | indeks yang berlaku |
| `eachindex(A)` | menelusuri setiap posisi |
| `stride(A,k)`, `strides(A)` | jarak antarelemen di memori |

## Example

###  code 1

Nilai Ulangan

```julia
nilai = [80, 75, 90, 85]

println("Jumlah data: ", length(nilai))
println("Rata-rata: ", sum(nilai) / length(nilai))
println("Tertinggi: ", maximum(nilai))
```

Output:

```
Jumlah data: 4
Rata-rata: 82.5
Tertinggi: 90
```

###  code 2

Daftar Buah

```julia
buah = ["apel", "mangga", "jeruk"]
println(buah[1])
println(buah[end])

buah[2] = "pisang"
println(buah)
```

Output:

```
apel
jeruk
["apel", "pisang", "jeruk"]
```

###  code 3

Stok Barang

```julia
# baris = toko, kolom = jenis barang
stok = [10 5 8; 7 12 4]

println(size(stok))
println(stok[2, 2])
println("Total toko 1: ", sum(stok[1, :]))
```

Output:

```
(2, 3)
12
Total toko 1: 23
```

###  code  4

Potongan Harga

```julia
harga = [5000, 12000, 8000]
harga_baru = harga .- 1000

println(harga_baru)
println("Total bayar: ", sum(harga_baru))
```

Output:

```
[4000, 11000, 7000]
Total bayar: 22000
```

###  code  5

Kuadrat dan Bilangan Genap

```julia
kuadrat = [i^2 for i in 1:5]
genap = [i for i in 1:10 if i % 2 == 0]

println(kuadrat)
println(genap)
```

Output:

```
[1, 4, 9, 16, 25]
[2, 4, 6, 8, 10]
```

## Security and Privacy

- Indeks di luar batas menghasilkan `BoundsError`, jadi cek ukuran data dari pengguna.
- Ingat bahwa fungsi bisa mengubah array asli.

## Technical Summary

Array Julia disimpan per kolom (column-major).

## Spesifications

Array diatur lewat tipe `AbstractArray` dan `Array` di Julia Base.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Windows, Linux, macOS | Julia tersedia |
| BLAS dan LAPACK | bisa dipakai untuk strided array |
| REPL dan file `.jl` | bisa menjalankan contoh |

## Reference

- The Julia Project. (n.d.). Single- and multi-dimensional arrays. Julia documentation. https://docs.julialang.org/en/v1/manual/arrays/
