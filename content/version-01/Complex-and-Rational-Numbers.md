---
date: 2026-12-28T22:00:16+07:00
title: "Complex and Rational Numbers"
group: "Julia Dasar"
sorts: 20
terms: "programing"
owner: hasan sabiq
description: "Regarding the representation, arithmetic operations, and functions of complex and rational numbers in the Julia programming language."
---

## General

Dalam bahasa pemrograman Julia, **bilangan kompleks** (*complex numbers*) dan **bilangan rasional** (*rational numbers*) merupakan tipe numerik bawaan yang memungkinkan perhitungan matematika lebih presisi dibandingkan sekadar bilangan bulat atau desimal biasa.

Bilangan kompleks dinyatakan dalam bentuk $z = a + bi$, dengan konstanta global `im` yang mwrepresentasikan akar kuadrat dari $-1$. Julia mendukung operasi aritmatika standar (penjumlahan, pengurangan, perkalian, pembagian), konjugat, bagian real dan imajiner, serta fungsi-fungsi seperti `abs`, `angle`, dan `cis`.

Sementara itu, bilangan rasional dinyatakan menggunakan operator `//` (misalnya `3//4`), yangsecara otomatis menyederhanakan pecahan ke bentuk paling sederhana menggunakan pembagi persekutuan terbesar (*greatest common divisor*). Tipe ini berguna ketika kita ingin menghindari kesalahan pembulatandesimal pada pecahan eksak.

## Attribute

Berikut adalah konstanta, operator, dan fungsi utama yang berkaitan dengan bilangan kompleks dan rasional di Julia:

* `im`: Konstanta satuan imajiner untuk membentuk bilangan kompleks (contoh: `2 + 3im`).

* `real(z)` / `imag(z)`: Mengambil bagian real dan bagian imajiner dari bilangan kompleks $z$.

* `conj(z)`: Menghasilkan konjugat kompleks dari $z$ (yaitu $a - bi$).

* `abs(z)` / `abs2(z)`: Menghitung modulus ($|z|$) dan kuadrat modulus ($|z|^2$).

* `angle(z)`: Menghitung sudut fase (argumen) bilangan kompleks dalam radian.

* `cis(θ)`: Menghasilkan bilangan kompleks $\cos(\theta) + i\sin(\theta)$.

* `//`: Operator pembentuk bilangan rasional (contoh: `2//6` disederhanakan menjadi `1//3`).

* `numerator(r)` / `denominator(r)`: Mengambil pembilang dan penyebut dari bilangan rasional `r`.

## Example

Berikut adalah 5 cntoh kode Julia sederhana yang berbeda untuk mengilustrasikan penggunaan bilangan kompleks dan rasional:

### code snipet 1

Membuat bilangan kompleks dan membaca bagian real, imajiner, sertakonjugatnya:

```julia
z = 3 + 4im
println("Real: ", real(z))
println("Imajiner: ", imag(z))
println("Konjugat: ", conj(z))
```

### code snipet 2

Menghitung modulus, kuadrat modulus, dan sudut fase bilangan kompleks:

```julia
z = 1 + 1im
println("Modulus: ", abs(z))
println("Kuadrat modulus: ", abs2(z))
println("Sudut (rad): ", angle(z))
```

### code snipet 3

Operasi aritmatika dasar pada bilangan kompleks:

```julia
z1 = 2 + 5im
z2 = 1 - 2im

println("Jumlah: ", z1 + z2)
println("Selisih: ", z1 - z2)
println("Produk: ", z1 * z2)
println("Hasil bagi: ", z1 / z2)
```

### code snipet 4

Membentuk dan menyederhanakan bilangan rasional dengan operator `//`:

```julia
r1 = 6 // 8
r2 = 1 // 4

println("Rasio sederhana: ", r1)
println("Pembilang: ", numerator(r1), ", Penyebut: ", denominator(r1))
println("Penjumlahan: ", r1 + r2)
```

### code snipet 5

Menggabungkan biilangan rasional dengan bilangan kompleks (`Complex{Rational{Int}}`):

```julia
z_rasional = (1 // 2) + (3 // 4) * im
println("Kompleks rasional: ", z_rasional)
println("Dikali 2: ", 2 * z_rasional)
```

## Security and Privacy

Dalam penggunaan tipe numerik kompleks dan rasional di Julia, perhatikan aspek keamanan dan keandalan berikut:

* **Overflow pada Bilangan Rasional:** Pembilang dan pewnyebut pada `Rational{Int}` memiliki batas ukuran tipe integer; operasi berulang pada pecahan besar dapat memicu luapan (*overflow*) jika tidak memakai `BigInt`.

* **Pembagian dengan Nol:** Operasi `1 // 0` atau pembagian kompleks dengan `0 + 0im` menghasilkan nilai tak terhingga/NaN atau *error* sesuai tipe, sehingga input dari pengguna perlu divalidasi sebelum dihitung.

* **Validasi Ekspresi Masukan:** Hindari mengevaluasi string rumus matematika dari sumber eksternal secara langsung menggunakan `Meta.parse` atau `eval` untuk mencegah eksekusi kode berbahaya.

## Technical Summary

Secara teknis, `Complex{T}` di Julia merupakan *immutable struct* parametrik dengan duabidang bertipe `T` (`re` dan `im`), sedangkan `Rational{T}` menyimpan `num` dan `den` yang dinormalisasi saat konstruksi. Pada operasi pembagian kompleks, Julia menerapkan algoritma penskalaan agar lebih tahan terhadap *overflow* dan *underflow* numerik dibandingkan rumus naif.

## Spesifications

* **Bahasa:** Julia (v1.x)

* **Tipe Parametrik:** `Complex{T}`, `Rational{T}`

* **Konstanta Satuan Imajiner:** `im`

* **Operator Rasional:** `//`

* **Sifat Objek:** *Immutable*

## Compability

Berikut adalah tabel kompatibilitas tipe bilangan kompleks daan rasional Julia terhadap berbagai ekosistem dan teknologi:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Julia Base / Stdlib** | Kompatibel Penuh | Didukung secara native pada aljabar linear, FFT, dan fungsi matematika standar. |
| **Python / NumPy** | Interoperabel via Paket | Dapat dipertukarkan dengan tipe `complex` dan `fractions.Fraction` melalui *bridge* paket. |
| **C / Fortran (FFI)** | Kompatibel Bersyarat | `Complex{Float64}` selaras dengan tata letak memori kompleks standar; `Rational` butuh konversi. |
| **GPU / Akselerator** | Kompatibel Bersyarat | `Complex` didukung luas pada kernel numerik; `Rational` lebih jarang dipakai di GPU. |

## Reference

- JuliaLang. (n.d.). *Complex and rational numbers · The Julia language*. https://docs.julialang.org/en/v1/manual/complex-and-rational-numbers/#Complex-and-Rational-Numbers
