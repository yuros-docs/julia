---
date: 2026-12-29T09:00:00+07:00
title: "Julia Language (Base Numbers)"
group: "Julia"
sorts: 4
terms: "programming"
owner: Insan Muliananda Hafiizh
description: "Dokumentasi mengenai tipe numerik standar, nilai boolean, dan fungsi pemformatan angka di Julia Base, disertai lima contoh tambahan."
---

# Julia Numbers

## General
Halaman **Base Numbers** pada dokumentasi Julia membahas hierarki tipe numerik standar di bawah `Number` (baik tipe abstrak maupun tipe konkret seperti integer, floating-point, boolean, rasional, irasional, dan bilangan kompleks), serta fungsi format data angka seperti `digits`, `digits!`, `bitstring`, dan `parse`.

## Attribute
| Tipe / Fungsi | Pengertian |
|---|---|
| `Number` | Supertype abstrak induk untuk semua tipe numerik di Julia |
| `Real` | Subtipe abstrak `Number` untuk bilangan riil |
| `AbstractFloat` | Subtipe abstrak `Real` untuk bilangan floating-point (`Float16`, `Float32`, `Float64`, `BigFloat`) |
| `Integer` | Subtipe abstrak `Real` untuk bilangan bulat (`Bool`, `Signed`, `Unsigned`) |
| `Int` / `UInt` | Tipe integer bertanda/tidak bertanda sesuai ukuran kata sistem (`Sys.WORD_SIZE`, 32-bit atau 64-bit) |
| `BigInt` / `BigFloat` | Tipe integer dan floating-point dengan presisi arbitrer |
| `Bool` | Tipe boolean (`true` dan `false`) yang merupakan subtipe `Integer` (`1` dan `0`) |
| `Rational` / `Irrational` / `Complex` | Tipe bilangan rasional (`Rational{T}`), irasional eksak (`Irrational{sym}`), dan kompleks (`Complex{T}`) |
| `digits()` / `digits!()` | Mengembalikan atau mengisi array berisi digit angka dalam basis tertentu |
| `bitstring()` | Mengembalikan representasi bit literal dari tipe primitif dalam urutan big-endian |
| `parse()` | Mengurai string menjadi tipe data angka tertentu |

## Example

### 1. Tipe `Integer` dan `isinteger()`
Pemeriksaan tipe `Integer` dan fungsi `isinteger()` pada nilai integer maupun float.

#### Contoh asli
```julia
42 isa Integer
1.0 isa Integer
isinteger(1.0)
```
**Output:**
```text
true
false
true
```

#### 5 contoh tambahan
**1.**
```julia
100 isa Integer
```
**Output:**
```text
true
```

**2.**
```julia
2.5 isa Integer
```
**Output:**
```text
false
```

**3.**
```julia
isinteger(5.0)
```
**Output:**
```text
true
```

**4.**
```julia
isinteger(3.14)
```
**Output:**
```text
false
```

**5.**
```julia
-7 isa Integer
```
**Output:**
```text
true
```

### 2. Tipe `Unsigned` (`UInt8`, `Int`, `unsigned()`)
Bilangan bulat tak bertanda dicetak dan diinput dalam format heksadesimal dengan awalan `0x`.

#### Contoh asli
```julia
typemax(UInt8)
Int(0x00d)
unsigned(true)
```
**Output:**
```text
0xff
13
0x0000000000000001
```

#### 5 contoh tambahan
**1.**
```julia
typemax(UInt16)
```
**Output:**
```text
0xffff
```

**2.**
```julia
Int(0x10)
```
**Output:**
```text
16
```

**3.**
```julia
unsigned(false)
```
**Output:**
```text
0x0000000000000000
```

**4.**
```julia
0x07 == 7
```
**Output:**
```text
true
```

**5.**
```julia
UInt(15) === 0x000000000000000f
```
**Output:**
```text
true
```

### 3. Notasi Ilmiah & Array Bertipe (`Float32` & `Float64`)
Penulisan eksponen notasi ilmiah menggunakan `f` untuk `Float32` serta `e` atau `E` untuk `Float64`, dan spesifikasi tipe elemen pada literal/comprehension array.

#### Contoh asli
```julia
2f3 === 2.0f0 * 10^3 === Float32(2_000)
Float32[1,4,9] == Float32[i^2 for i in 1:3]
1.0 isa Float64
2e3 === 2.0E3 === 2.0 * 10^3
2.0 * 10^19 < 0
2e19 > 0
```
**Output:**
```text
true
true
true
true
true
true
```

#### 5 contoh tambahan
**1.**
```julia
5f2 === 5.0f0 * 10^2
```
**Output:**
```text
true
```

**2.**
```julia
Float32[1, 2, 3] == Float32[i for i in 1:3]
```
**Output:**
```text
true
```

**3.**
```julia
3.5 isa Float64
```
**Output:**
```text
true
```

**4.**
```julia
1e4 === 1.0E4
```
**Output:**
```text
true
```

**5.**
```julia
1e19 > 0
```
**Output:**
```text
true
```

### 4. Tipe `Bool` sebagai Subtipe `Integer` dan Operasi Perbandingan
Nilai `false` sama dengan `0` dan `true` sama dengan `1`, sedangkan `false` berlaku sebagai nol perkalian kuat terhadap `NaN` dan `Inf`.

#### Contoh asli

```julia
[true, false] == [1, 0]
42.0 + true
0 .* (NaN, Inf, -Inf)
false .* (NaN, Inf, -Inf)
[1 2 3 4 5] .< pi
map(>(pi), [1 2 3 4 5])
```
**Output:**
```text
true
43.0
(NaN, NaN, NaN)
(0.0, 0.0, -0.0)
1×5 BitMatrix:
 1  1  1  0  0
1×5 Matrix{Bool}:
 0  0  0  1  1
```

#### 5 contoh tambahan

**1.**
```julia
[true, true] == [1, 1]
```
**Output:**
```text
true
```

**2.**
```julia
10.0 + false
```
**Output:**
```text
10.0
```

**3.**
```julia
false * NaN
```
**Output:**
```text
0.0
```

**4.**
```julia
[10, 20, 30] .> 15
```
**Output:**
```text
3-element BitVector:
 0
 1
 1
```

**5.**
```julia
map(<(3), [1, 2, 3, 4])
```
**Output:**
```text
4-element Vector{Bool}:
 1
 1
 0
 0
```

### 5. `digits()`
Mengembalikan array berisi digit dari bilangan bulat `n` pada basis (`base`) dan panjang padding (`pad`) tertentu.

#### Contoh asli
```julia
digits(10)
digits(10, base = 2)
digits(-256, base = 10, pad = 5)
n = rand(-999:999)
n == evalpoly(13, digits(n, base = 13))
```
**Output:**
```text
[0, 1]
[0, 1, 0, 1]
[-6, -5, -2, 0, 0]
-412
true
```
*(Catatan: nilai `n` pada `rand(-999:999)` bersifat acak tiap kali dijalankan, sedangkan hasil `n == evalpoly(13, digits(n, base = 13))` selalu `true`.)*

#### 5 contoh tambahan

**1.**
```julia
digits(25)
```
**Output:**
```text
[5, 2]
```

**2.**
```julia
digits(8, base = 2)
```
**Output:**
```text
[0, 0, 0, 1]
```

**3.**
```julia
digits(7, base = 10, pad = 4)
```
**Output:**
```text
[7, 0, 0, 0]
```

**4.**
```julia
digits(15, base = 16)
```
**Output:**
```text
[15]
```

**5.**
```julia
digits(0)
```
**Output:**
```text
[0]
```

### 6. `digits!()`
Mengisi array yang sudah ada dengan digit bilangan bulat `n` dalam basis tertentu.

#### Contoh asli
```julia
digits!([2, 2, 2, 2], 10, base = 2)
digits!([2, 2, 2, 2, 2, 2], 10, base = 2)
```
**Output:**
```text
[0, 1, 0, 1]
[0, 1, 0, 1, 0, 0]
```

#### 5 contoh tambahan
**1.**
```julia
digits!([0, 0, 0, 0], 5, base = 2)
```
**Output:**
```text
[1, 0, 1, 0]
```

**2.**
```julia
digits!([9, 9, 9], 123, base = 10)
```
**Output:**
```text
[3, 2, 1]
```

**3.**
```julia
digits!([1, 1], 6, base = 2)
```
**Output:**
```text
[0, 1]
```

**4.**
```julia
digits!([0, 0, 0, 0, 0], 12, base = 10)
```
**Output:**
```text
[2, 1, 0, 0, 0]
```

**5.**
```julia
digits!([7, 7, 7, 7], 9, base = 2)
```
**Output:**
```text
[1, 0, 0, 1]
```

### 7. `bitstring()`
Menghasilkan string representasi bit literal dari nilai primitif dalam urutan big-endian.

#### Contoh asli
```julia
bitstring(Int32(4))
bitstring(2.2)
```
**Output:**
```text
"00000000000000000000000000000100"
"0100000000000001100110011001100110011001100110011001100110011010"
```

#### 5 contoh tambahan
**1.**
```julia
bitstring(Int32(1))
```
**Output:**
```text
"00000000000000000000000000000001"
```

**2.**
```julia
bitstring(Int32(0))
```
**Output:**
```text
"00000000000000000000000000000000"
```

**3.**
```julia
bitstring(UInt8(7))
```
**Output:**
```text
"00000111"
```

**4.**
```julia
bitstring(1.0)
```
**Output:**
```text
"0011111111110000000000000000000000000000000000000000000000000000"
```

**5.**
```julia
bitstring(true)
```
**Output:**
```text
"00000001"
```

## Security and Privacy
Fungsi numerik dan utilitas format angka di `Base` berjalan secara lokal di proses Julia dan tidak mengirimkan data ke jaringan. Untuk kebutuhan acak yang aman secara kriptografis, gunakan pustaka kriptografi/acak yang sesuai alih-alih fungsi acak umum.

## Technical Summary
Integer ukuran tetap (`Int8`-`Int128`, `UInt8`-`UInt128`) dapat mengalami *overflow* tanpa peringatan, sehingga notasi ilmiah seperti `2e19` lebih disarankan daripada `2.0 * 10^19` untuk menghindari *overflow* integer, atau gunakan `BigInt` dan `BigFloat` untuk presisi arbitrer.

## Specifications
Mengacu pada dokumentasi standar bahasa Julia (`Base` dan `Core` numeric types, IEEE 754 untuk tipe floating-point biner `Float16`/`Float32`/`Float64`).

## Compability
| Lingkungan / Platform | Status Kompatibilitas |
|---|---|
| Julia v1.x (termasuk v1.13) | Didukung; detail ukuran default `Int` dan `UInt` mengikuti `Sys.WORD_SIZE` (32-bit atau 64-bit) |

## Reference
Julia Documentation - Base Numbers: [https://docs.julialang.org/en/v1/base/numbers/](https://docs.julialang.org/en/v1/base/numbers/)
