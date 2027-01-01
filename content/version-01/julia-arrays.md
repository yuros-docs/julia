---
date: 2026-12-29T10:30:00+07:00
title: "Julia Arrays"
group: "Julia"
sorts: 6
terms: "Programing"
owner: Nayla Izzati
description: "Covers array types, basic functions, array operations, indexing, concatenation, and array manipulation in the Julia programming language"
---

## General
Arrays adalah struktur data dalam bahasa pemograman Julia yang digunakan untuk menyimpan dan mengelola kumpulan elemen dalam satu atau beberapa dimensi.
Julia menyediakan berbagai jenis array, seperti array satu dimensi, dua dimensi, dan multidimensi. Array juga dilengkapi dengan berbagai fungsi untuk membuat, mengakses, mengubah, serta mengolah elemen di dalamnya.

## Attribute
| Atribut | Keterangan |
|---|---|
| `AbstractArray{T,N}` | Tipe dasar untuk array dengan N dimensi dan elemen bertipe T |
| `AbstractVector{T}` | Tipe dasar untuk array satu dimensi |
| `AbstractMatrix{T}` | Tipe dasar untuk array dua dimensi |
| `Array{T,N}` | Array dengan N dimensi dan elemen bertipe T |
| `Vector{T}` | Array satu dimensi |
| `Matrix{T}` | Array dua dimensi |
| `DenseArray{T,N}` | Array dengan N dimensi yang menyimpan elemen secara berurutan di memori |
| `DenseVector{T}` | Array satu dimensi |
| `DenseMatrix{T}` | Array dua dimensi |
| `StridedArray{T,N}` | Array dengan N dimensi yang menggunakan pengaturan jarak antar elemen di memori |
| `StridedVector{T}` | Array satu dimensi dengan pengaturan jarak antar elemen di memori |
| `StridedMatrix{T}` | Array dua dimensi dengan pengaturan jarak antar elemen di memori |
| `zeros()` | Membuat array yang semua elemennya bernilai nol |
| `ones()` | Membuat array yang semua elemennya bernilai satu |
| `getindex()` | Mengambil elemen array berdasarkan indeks |
| `setindex!()` | Mengubah nilai elemen array berdasarkan indeks |
| `ndims()` | Menghitung jumlah dimensi array |
| `size()` | Mengetahui ukuran array pada setiap dimensi |
| `length()` | Menghitung jumlah seluruh elemen dalam array |

## Example
###  code snipet 1  
```julia
    A = fill(1, (10, 20, 30, 40, 50, 60, 70, 80, 90, 100))
    ndims(A)
```
output: 
```julia
    10
```

###  code snipet 2
```julia
    a = [1 2 3]
    b = [4 5 6]

    cat(a, b; dims=1)
output:
```julia
    2×3 Matrix{Int64}:
        1  2  3
        4  5  6
```

###  code snipet 3
```julia
  A = zeros(1)
```

output:
```julia
    1-element Vector{Float64}:
    0.0
```

###  code snipet 4
```julia
   length([10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130, 140, 150, 160, 170, 180, 190, 200])
```

output:
```julia
    20
```

###  code snipet 5
```julia
   ones(3, 3)
```

output: 
```julia
    3×3 Matrix{Float64}:
        1.0  1.0  1.0
        1.0  1.0  1.0
        1.0  1.0  1.0
```

## Security and Privacy
Arrays tidak berkaitan dengan pengelolaan keamanan dan privasi

## Technical Summary
Arrays dalam Julia memiliki berbagai fungsi yang memudahkan pengolahan data, seperti mengatur ukuran, mengakses elemen, menggabungkan beberapa array, dan melakukan operasi pada banyak elemen sekaligus. Selain itu, Julia menyediakan berbagai jenis array yang dapat digunakan sesuai dengan kebutuhan pengolahan data.

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang dibahas secara terpisah dalam halaman dokumentasi ini.

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference
Julia. (n.d.). Arrays. Retrieved 29 December 2026, from https://docs.julialang.org/en/v1/base/arrays/
