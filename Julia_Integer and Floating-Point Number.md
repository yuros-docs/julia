---
date: 2026-12-27T18:40:00+07:00
title: "Julia: Integers and Floating-Point Numbers"
group: "Julia"
sorts: 19
terms: "programing"
owner: Rio Surya Saputra
description: "Bilangan bulat dan pecahan di Julia"
---

## General
Bilangan bulat (*integer*) dan bilangan pecahan (*floating-point*) adalah dasar perhitungan di Julia. Angka yang ditulis langsung di kode, seperti `1` atau `1.0`, disebut *literal numerik*.

**Bilangan bulat**

- Tipe bertanda: `Int8`, `Int16`, `Int32`, `Int64`, `Int128`. Tipe tanpa tanda: `UInt8` sampai `UInt128`. `Bool` juga termasuk tipe bilangan bulat (`false` = 0, `true` = 1).
- `Int` dan `UInt` mengikuti arsitektur komputer (32 atau 64 bit). `Sys.WORD_SIZE` menunjukkan arsitekturnya.
- Literal biner (`0b`), oktal (`0o`), dan heksadesimal (`0x`) menghasilkan tipe tanpa tanda. Ukurannya ditentukan oleh banyaknya digit, termasuk nol di depan.
- `typemin()` dan `typemax()` memberi nilai terkecil dan terbesar suatu tipe.
- Jika melewati batas, nilai berputar ke ujung lainnya (*overflow*). Gunakan `BigInt` atau modul `Base.Checked` bila hal ini tidak boleh terjadi.
- `div`, `rem`, dan `mod` dengan pembagi nol memunculkan `DivideError`. Hal yang sama terjadi pada `div` nilai `typemin` dengan -1.

**Bilangan pecahan**

- Tipenya `Float16`, `Float32`, dan `Float64` (bawaan). Literal `Float32` ditulis dengan `f`, misalnya `0.5f0`.
- Tanda `_` boleh dipakai sebagai pemisah digit: `10_000`.
- Ada dua nol, `0.0` dan `-0.0`. Keduanya dianggap sama, tetapi representasi bitnya berbeda.
- Nilai khusus: `Inf`, `-Inf`, dan `NaN`. `NaN` tidak sama dengan nilai apa pun, termasuk dirinya sendiri.
- `eps()` memberi jarak antara suatu bilangan dan bilangan berikutnya yang dapat direpresentasikan. Jarak ini makin besar saat angkanya makin besar. `nextfloat()` dan `prevfloat()` mengambil bilangan tetangganya.
- Pembulatan bawaan adalah `RoundNearest`, yaitu ke nilai terdekat; jika tepat di tengah, dipilih yang bit terakhirnya genap.

**Presisi bebas, koefisien, serta nol dan satu**

- `BigInt` dan `BigFloat` menangani angka yang sangat besar atau sangat teliti, tetapi lebih lambat. Presisi `BigFloat` dapat diatur dengan `setprecision()` dan arah pembulatannya dengan `setrounding()`.
- Angka yang ditempel di depan variabel atau kurung berarti perkalian: `2x` sama dengan `2 * x`. Sebaliknya, `x(x+1)` dianggap pemanggilan fungsi.
- Penulisan seperti `0xff`, `1e10`, dan `1.5f2` selalu dibaca sebagai literal angka, bukan perkalian.
- `zero(x)` dan `one(x)` menghasilkan 0 dan 1 sesuai tipe `x`.

## Attribute
- `Int8`-`Int128`, `UInt8`-`UInt128`
- `Float16`, `Float32`, `Float64`
- `BigInt`, `BigFloat`
- `typemin()`, `typemax()`, `eps()`

## Example
### code snipet 1: Tipe data dan batas nilai

```julia
println(typeof(3000000000))
println(typeof(0x123))
println(typemin(Int8), " sampai ", typemax(Int8))
```

**Output:**

```text
Int64
UInt16
-128 sampai 127
```

### code snipet 2: Overflow dan BigInt

```julia
x = typemax(Int64)
println(x + 1)
println(big(x) + 1)
```

**Output:**

```text
-9223372036854775808
9223372036854775808
```

### code snipet 3: Nilai khusus floating-point

```julia
println(1 / 0)
println(0 / 0)
println(NaN == NaN)
println(0.0 == -0.0)
```

**Output:**

```text
Inf
NaN
false
true
```

### code snipet 4: Machine epsilon dan nilai tetangga

```julia
println(eps(Float64))
println(nextfloat(1.25f0))
println(prevfloat(1.25f0))
```

**Output:**

```text
2.220446049250313e-16
1.2500001
1.2499999
```

### code snipet 5: Koefisien angka, zero, dan one

```julia
x = 3
println(2x^2 - 3x + 1)
println(2(x - 1))
println(zero(1.0), " ", one(Int32))
```

**Output:**

```text
10
4
0.0 1
```

## Security and Privacy
Waspadai overflow dan galat pembulatan pada perhitungan penting seperti keuangan.

## Technical Summary
Pecahan mengikuti standar IEEE 754.

## Spesifications
Contoh dijalankan dengan Julia 1.13.4.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| C | tipe numerik setara |
| Python | int berpresisi bebas |
| Java | ukuran tipe tetap |
| GMP dan MPFR | dasar BigInt dan BigFloat |

## Reference
- The Julia Project. (2026). *Julia: Integers and Floating-Point Numbers*. https://docs.julialang.org/en/v1/manual/integers-and-floating-point-numbers/
