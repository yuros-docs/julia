---
date: 2026-12-28T09:00:00+07:00
title: "Julia Mathematical Operations and Elementary Functions"
group: "Julia Manual"
sorts: 19
terms: "programing"
owner: Leon Razan Armani
description: "Comprehensive guide to Julia mathematical operations and elementary functions covering arithmetic, Boolean, bitwise, vectorized dot operators, comparisons, precedence, conversions, and 5 code examples."
---

## General

Julia menyediakan kumpulan lengkap operator aritmetika dasar dan *bitwise* untuk seluruh tipe numerik primitifnya, beserta implementasi efisien dan portabel untuk berbagai fungsi matematika standar.

### Operator Aritmetika, Koefisien Literal, dan Operasi dengan `Bool`

Operator aritmetika (`+`, `-`, `*`, `/`, `÷` lewat `\div<tab>`, `\`, `^`, `%`) mendukung sistem promosi tipe otomatis saat mencampur tipe angka. Angka literal tepat di depan variabel atau tanda kurung (`2x` atau `2(x + y)`) diperlakukan sebagai perkalian dengan prioritas lebih tinggi daripada operator biner lainnya—kecuali terhadap `^`, di mana `2x^2` berarti `2(x^2)` sedangkan `2^2x` berarti `2^(2x)`.

Tipe `Bool` merupakan tipe integer dengan `false == 0` dan `true == 1`. Bila **semua** argumen operasi aritmetika bertipe `Bool`, hasilnya dipromosikan ke `Int` (misalnya `true - true` menghasilkan `0`, berbeda dari `0x01 - 0x01` yang menghasilkan `0x00`). Dalam perkalian, `false` bertindak sebagai **nol kuat (*strong zero*)** sehingga `NaN * false == 0.0` dan `false * Inf == 0.0` guna mencegah penyebaran `NaN` (Knuth, 1992).

### Operator *Bitwise*, *Updating Operators*, dan *Vectorized "Dot" Operators*

- **Operator *bitwise*** (`~`, `&`, `|`, `⊻` / `xor`, `⊼` / `nand`, `⊽` / `nor`, `>>>`, `>>`, `<<`) berlaku pada semua tipe integer primitif.
- ***Updating operators*** (`+=`, `-=`, `*=`, `/=`, `\=`, `÷=`, `%=`, `^=`, `&=`, `|=`, `⊻=`, `>>>=`, `>>=`, `<<=`) mengikat ulang variabel di sisi kiri sehingga tipenya dapat berubah (misalnya `x = 0x01; x *= 2` mengubah tipe `x` dari `UInt8` menjadi `Int64`).
- ***Vectorized "dot" operators*** menambahkan titik sebelum operator (`.^`, `.+`, `.*`, `.√`) untuk melakukan *broadcast* elemen-demi-elemen pada *array* secara terfusi (*fusing*) dalam satu perulangan tanpa *array* perantara—dapat pula ditulis ringkas dengan makro `@.` (misalnya `@. 2A^2 + sin(A)`). Operator pembaruan bertitik (`a .+= b`) diurai menjadi `a .= a .+ b` (*in-place*), dan sintaks titik berlaku juga untuk operator buatan pengguna (seperti `⊗`). Hindari penulisan ambigu seperti `1.+x`; wajib beri spasi (`1 .+ x`).

### Perbandingan Numerik & Perbandingan Berantai (*Chaining Comparisons*)

Bilangan *floating-point* dibandingkan mengikuti **standar IEEE 754**: `+0.0 == -0.0`, `Inf` lebih besar dari semua kecuali `NaN`, dan `NaN` tidak sama/kurang/lebih dari apa pun termasuk dirinya sendiri (`NaN == NaN` bernilai `false`, `[1 NaN] == [1 NaN]` bernilai `false`). Untuk pemeriksaan khusus (seperti *hash key*), gunakan `isequal(x, y)` (menganggap `isequal(NaN, NaN) == true` dan membedakan `isequal(-0.0, 0.0) == false`), `isfinite`, `isinf`, dan `isnan`.

Perbandingan di Julia dapat dirangkai bebas (misalnya `1 < 2 <= 2 < 3 == 3 > 2 >= 1 == 1 < 3 != 5`, atau `0 .< A .< 1` pada *array*). Ekspresi tengah hanya dievaluasi sekali, namun urutan evaluasinya tidak dijamin sehingga hindari ekspresi berefek samping di dalam perbandingan berantai.

### Prioritas Operator, Konversi Numerik, dan Fungsi Elementer

Urutan prioritas dan asosiatifitas dapat diperiksa lewat `Base.operator_precedence` dan `Base.operator_associativity` (simbol bukan operator seperti `:sin` mengembalikan `0` dan `:none`). Untuk konversi numerik, Julia menyediakan tiga bentuk:
1. `T(x)` / `convert(T, x)`: melempar `InexactError` jika konversi ke integer tidak tepat (mis. `Int8(128)` atau `Int8(3.14)`).
2. `x % T`: konversi integer modulo `2^n` (pemotongan bit biner, mis. `128 % Int8 == -128`).
3. Fungsi pembulatan bertipe seperti `round(Int8, 127.4)` (melempar `InexactError` bila hasil pembulatan melampaui rentang `T`).

Seluruh fungsi elementer (pembulatan, pembagian, tanda/mutlak, akar/pangkat/logaritma, dan trigonometri/hiperbolik dalam radian maupun derajat berakhiran `d`) dapat divektorisasi ke *array* melalui `f.(A)`. Fungsi khusus tambahan tersedia melalui paket **`SpecialFunctions.jl`**.

## Attribute

### Operator Aritmetika, Boolean, Bitwise, dan Perbandingan

| Kelompok | Operator / Fungsi Utama |
| :--- | :--- |
| **Aritmetika** | `+x`, `-x`, `x + y`, `x - y`, `x * y`, `x / y`, `x ÷ y`, `x \ y` (`y/x`), `x ^ y`, `x % y` (`rem`) |
| **Boolean** | `!x` (negasi), `x && y` (*short-circuit and*), `x \|\| y` (*short-circuit or*) |
| **Bitwise** | `~x`, `&`, `\|`, `⊻` (`xor`), `⊼` (`nand`), `⊽` (`nor`), `>>>`, `>>`, `<<` |
| **Perbandingan & Uji Nilai Khusus** | `==`, `!=`/`≠`, `<`, `<=`/`≤`, `>`, `>=`/`≥`, `isequal(x, y)`, `isfinite(x)`, `isinf(x)`, `isnan(x)` |

### Prioritas dan Asosiatifitas Operator (Tertinggi ke Terendah)

| Kategori | Operator | Asosiatifitas |
| :--- | :--- | :--- |
| Syntax | `.` diikuti `::` | Left |
| Exponentiation | `^` | Right |
| Unary | `+ - ! ~ ¬ √ ∛ ∜ ⋆ ± ∓ <: >:` | Right`[1]` |
| Bitshifts | `<< >> >>>` | Left |
| Fractions | `//` | Left |
| Multiplication | `* / % & \ ÷` | Left`[2]` |
| Addition | `+ - \| ⊻` | Left`[2]` |
| Syntax | `: ..` / `\|>` / `<\|` | Left / Left / Right |
| Comparisons | `> < >= <= == === != !== <:` | Non-associative |
| Control flow | `&&` diikuti `\|\|` diikuti `?` | Right |
| Pair | `=>` | Right |
| Assignments | `= += -= *= /= //= \= ^= ÷= %= \|= &= ⊻= <<= >>= >>>=` | Right |

*(Catatan: `[1]` Unari `+` dan `-` butuh tanda kurung untuk disambiguasi dari `++`; komposisi unari lain asosiatif kanan seperti `√√-a` → `√(√(-a))`. `[2]` `+`, `++`, dan `*` sejatinya non-asosiatif — `a + b + c` diurai sebagai `+(a, b, c)` — namun fallback-nya dievaluasi dari kiri ke kanan.)*

### Fungsi Pembulatan, Pembagian, Tanda, Pangkat/Log, dan Trigonometri

| Kelompok | Fungsi & Deskripsi Singkat |
| :--- | :--- |
| **Pembulatan** | `round([T,] x)` (terdekat), `floor([T,] x)` (menuju `-Inf`), `ceil([T,] x)` (menuju `+Inf`), `trunc([T,] x)` (menuju nol) |
| **Pembagian** | `div`/`÷` (menuju 0), `fld` (menuju `-Inf`), `cld` (menuju `+Inf`), `rem`/`%` (tanda ikut `x`), `mod` (tanda ikut `y`), `mod1`, `mod2pi`, `divrem`, `fldmod`, `gcd`, `lcm` |
| **Tanda & Mutlak** | `abs(x)`, `abs2(x)`, `sign(x)`, `signbit(x)`, `copysign(x, y)`, `flipsign(x, y)` |
| **Pangkat, Akar & Log** | `sqrt`/`√`, `cbrt`/`∛`, `fourthroot`/`∜`, `hypot(x, y)`, `exp`, `expm1`, `ldexp`, `log`, `log(b, x)`, `log2`, `log10`, `log1p`, `exponent`, `significand` |
| **Trigonometri & Hiperbolik** | Radian: `sin`, `cos`, `tan`, `cot`, `sec`, `csc`, `sinh`–`csch`, `asin`–`acsc` (`atan` mendukung 2 argumen), `asinh`–`acsch`, `sinc`, `cosc`, `sinpi`, `cospi`. Derajat: `sind`, `cosd`, `tand`, `cotd`, `secd`, `cscd`, `asind`, `acosd`, `atand`, `acotd`, `asecd`, `acscd` |

## Example

### code snipet 1

**Operator Aritmetika, Koefisien Literal Numerik, dan Operasi Aritmetika `Bool`**

```julia
x = 4
println("17 ÷ 5 (integer divide) : ", 17 ÷ 5)
println("17 % 5 (remainder)      : ", 17 % 5)
println("2 \\ 10 (inverse divide) : ", 2 \ 10)
println("2x^2 (x=4)              : ", 2x^2)
println("2^2x (x=4)              : ", 2^2x)
println("true + true + false     : ", true + true + false)
println("false * Inf             : ", false * Inf)
```

Output:
```text
17 ÷ 5 (integer divide) : 3
17 % 5 (remainder)      : 2
2 \ 10 (inverse divide) : 5.0
2x^2 (x=4)              : 32
2^2x (x=4)              : 256
true + true + false     : 2
false * Inf             : 0.0
```

### code snipet 2

**Operator Bitwise dan *Updating Operators* (Beserta Perubahan Tipe)**

```julia
println("12 & 10  (AND)  : ", 12 & 10)
println("12 | 10  (OR)   : ", 12 | 10)
println("12 ⊻ 10  (XOR)  : ", 12 ⊻ 10)
println("5 << 2   (SHL)  : ", 5 << 2)
println("20 >> 2  (SHR)  : ", 20 >> 2)

a = 0x05
println("Tipe awal a     : ", typeof(a))
a *= 3
println("Nilai & tipe a  : ", a, " (", typeof(a), ")")
```

Output:
```text
12 & 10  (AND)  : 8
12 | 10  (OR)   : 14
12 ⊻ 10  (XOR)  : 6
5 << 2   (SHL)  : 20
20 >> 2  (SHR)  : 5
Tipe awal a     : UInt8
Nilai & tipe a  : 15 (Int64)
```

### code snipet 3

**Operator Vektorisasi Titik (`.`), Makro `@.`, Perbandingan Berantai, dan `isequal`**

```julia
v = [1, 2, 3, 4]
kuadrat = v .^ 2
hasil = @. 2v^2 + 1

println("v .^ 2            : ", kuadrat)
println("@. 2v^2 + 1       : ", hasil)
println("1 < 5 <= 5 < 10   : ", 1 < 5 <= 5 < 10)

data = [-2, 3, 7, 12]
println("0 .< data .< 10   : ", 0 .< data .< 10)
println("NaN == NaN        : ", NaN == NaN)
println("isequal(NaN, NaN) : ", isequal(NaN, NaN))
println("isequal(-0.0, 0.0): ", isequal(-0.0, 0.0))
```

Output:
```text
v .^ 2            : [1, 4, 9, 16]
@. 2v^2 + 1       : [3, 9, 19, 33]
1 < 5 <= 5 < 10   : true
0 .< data .< 10   : Bool[0, 1, 1, 0]
NaN == NaN        : false
isequal(NaN, NaN) : true
isequal(-0.0, 0.0): false
```

### code snipet 4

**Konversi Numerik, Fungsi Pembulatan, dan Fungsi Pembagian (`divrem`, `fldmod`, `gcd`, `lcm`)**

```julia
println("Int8(120)          : ", Int8(120))
println("130 % Int8         : ", 130 % Int8)
println("round(Int, 3.7)    : ", round(Int, 3.7))
println("floor(Int, -2.3)   : ", floor(Int, -2.3))
println("ceil(Int, 2.1)     : ", ceil(Int, 2.1))
println("trunc(Int, -2.9)   : ", trunc(Int, -2.9))
println("divrem(-10, 3)     : ", divrem(-10, 3))
println("fldmod(-10, 3)     : ", fldmod(-10, 3))
println("gcd(24, 36)        : ", gcd(24, 36))
println("lcm(12, 18)        : ", lcm(12, 18))
```

Output:
```text
Int8(120)          : 120
130 % Int8         : -126
round(Int, 3.7)    : 4
floor(Int, -2.3)   : -3
ceil(Int, 2.1)     : 3
trunc(Int, -2.9)   : -2
divrem(-10, 3)     : (-3, -1)
fldmod(-10, 3)     : (-4, 2)
gcd(24, 36)        : 12
lcm(12, 18)        : 36
```

### code snipet 5

**Fungsi Tanda, Akar, Logaritma, dan Trigonometri Derajat & `sinpi`/`cospi`**

```julia
println("abs(-7) & abs2(-7) : ", abs(-7), " & ", abs2(-7))
println("sign(-7)           : ", sign(-7))
println("copysign(5, -2)    : ", copysign(5, -2))
println("hypot(3, 4)        : ", hypot(3, 4))
println("sqrt(144)          : ", sqrt(144))
println("cbrt(27)           : ", cbrt(27))
println("log10(1000)        : ", log10(1000))
println("log2(32)           : ", log2(32))
println("sind(30) & cosd(60): ", sind(30), " & ", cosd(60))
println("sinpi(0.5)         : ", sinpi(0.5))
println("cospi(1)           : ", cospi(1))
```

Output:
```text
abs(-7) & abs2(-7) : 7 & 49
sign(-7)           : -1
copysign(5, -2)    : -5
hypot(3, 4)        : 5.0
sqrt(144)          : 12.0
cbrt(27)           : 3.0
log10(1000)        : 3.0
log2(32)           : 5.0
sind(30) & cosd(60): 0.5 & 0.5
sinpi(0.5)         : 1.0
cospi(1)           : -1.0
```

## Security and Privacy

- **Keamanan numerik & *overflow* integer:** Berbeda dengan Python, integer ukuran tetap di Julia (`Int64`, `Int8`) melakukan *wraparound* saat *overflow* aritmetika (sedangkan konversi `T(x)` melempar `InexactError`). Untuk perhitungan finansial, kriptografi, atau batas alokasi memori dari input eksternal, gunakan pengecekan batas, `checked_*`, atau `BigInt`.
- **Validasi `NaN` dan `Inf`:** Karena `NaN < batas` selalu bernilai `false`, validasi rentang angka dari input pengguna harus mengecek `isfinite(x)` terlebih dahulu agar nilai `NaN` tidak melewati gerbang logika validasi.

## Technical Summary

Operasi matematika Julia menggabungkan *multiple dispatch*, sistem promosi tipe otomatis, kompilasi JIT berbasis LLVM, dan *broadcast fusion* (`.`) sehingga ekspresi matematis tingkat tinggi (`@. 2A^2 + sin(A)`) dieksekusi dengan performa setara kode C tanpa alokasi memori sementara. Fungsi numerik kritis seperti `expm1`, `log1p`, `hypot`, `sinpi`, dan `cospi` menjaga akurasi stabilitas numerik IEEE 754.

## Spesifications

- **Dokumentasi Resmi:** The Julia Programming Language Manual v1.13 — *Mathematical Operations and Elementary Functions* (`Base` module & `src/julia-parser.scm`).
- **Standar Aritmetika:** IEEE 754-2008 / IEEE 754-2019 untuk operasi dan perbandingan *floating-point*.

## Compability

| Versi Julia / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| Julia 1.0 – 1.13+ | Penuh | Seluruh operator inti, *dot fusion*, `sinpi`/`cospi`, dan fungsi pembulatan/pembagian tersedia di `Base` |
| Linux, macOS, Windows (x86_64 & ARM64) | Penuh | Dikompilasi native melalui LLVM |
| Julia dengan paket `SpecialFunctions.jl` | Opsional | Menyediakan fungsi matematika khusus lanjutan (Gamma, Bessel, erf, dll.) |

## Reference

- The Julia Programming Language. (2026). *Mathematical operations and elementary functions*. Julia Documentation (v1.13). https://docs.julialang.org/en/v1/manual/mathematical-operations/
