---
date: 2026-12-28T00:58:00+07:00
title: "Julia Missing Values"
group: "Julia"
sorts: 34
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide on handling missing values in the Julia programming language, covering propagation, comparison operators, three-valued logic, arrays, and skipmissing."
---

## General

Julia menyediakan dukungan bawaan untuk merepresentasikan nilai hilang (*missing values*) dalam konteks statistik—yaitu situasi ketika tidak ada nilai yang tersedia untuk suatu variabel pada sebuah observasi, meskipun secara teori nilai yang valid sebenarnya ada. Nilai hilang diwakili oleh objek `missing`, yang merupakan *singleton instance* dari tipe `Missing`. Konsep `missing` di Julia setara dengan `NULL` di SQL dan `NA` di R, serta berperilaku serupa dalam sebagian besar situasi.

## Attribute

Berikut adalah konsep dan aturan utama penanganan `missing` di Julia:

1. **Propagation of Missing Values (Propagasi Nilai Hilang)**
   Nilai `missing` menyebar (*propagate*) secara otomatis saat diteruskan ke operator dan fungsi matematika standar. Ketidakpastian pada salah satu operan akan menghasilkan ketidakpastian pada hasilnya (mengembalikan `missing`). Aturan propagasi ini hanya berlaku bagi fungsi yang menerima tipe `Missing` atau meneruskannya ke fungsi yang mempropagasikannya; jika tidak, `MethodError` akan dilempar. Fungsi yang belum mempropagasikan `missing` dapat dibungkus dengan `passmissing(f)(x)` dari paket `Missings.jl`.

2. **Equality and Comparison Operators (Operator Persamaan dan Perbandingan)**
   Operator standar seperti `==` dan `<` mengikuti aturan propagasi: jika salah satu operan adalah `missing`, hasilnya adalah `missing`. Oleh karena itu, `missing == missing` mengembalikan `missing` dan tidak bisa dipakai untuk menguji apakah suatu nilai hilang—gunakan `ismissing(x)` untuk pengujian tersebut.
   Pengecualian berlaku untuk operator khusus:
   - `isequal` dan `===`: selalu mengembalikan nilai `Bool` (`true`/`false`), dengan menganggap `missing` sama dengan `missing` dan berbeda dari nilai lainnya.
   - `isless`: menganggap `missing` lebih besar dari nilai lainnya (termasuk `Inf`). Operator ini digunakan oleh `sort`, sehingga nilai `missing` selalu ditempatkan di urutan paling belakang.

3. **Logical Operators (Logika Tiga Nilai)**
   Operator logika `|`, `&`, dan `xor` mengikuti aturan *three-valued logic* (seperti `NULL` di SQL dan `NA` di R):
   - Pada operator OR (`|`): `true | missing` dan `missing | true` menghasilkan `true` karena nilai operan lainnya tidak memengaruhi hasil. Sebaliknya, `false | missing` menghasilkan `missing`.
   - Pada operator AND (`&`): `false & missing` menghasilkan `false`, sedangkan `true & missing` menghasilkan `missing`.
   - Pada operator `xor`: selalu mempropagasikan `missing`. Operator negasi `!missing` juga mengembalikan `missing`.

4. **Control Flow and Short-Circuiting Operators**
   Struktur kontrol alur seperti `if`, `while`, dan operator ternary `x ? y : z` tidak mengizinkan `missing` dan akan melempar `TypeError: non-boolean (Missing) used in boolean context`. Begitu juga dengan operator *short-circuiting* `&&` dan `||` ketika nilai `missing` berada pada posisi yang menentukan apakah operan berikutnya dievaluasi. Namun, tidak ada error jika hasilnya sudah bisa ditentukan sebelumnya (misalnya `false && missing` menghasilkan `false`) atau `missing` berada di operan terakhir (`true && missing` menghasilkan `missing`).

5. **Arrays With Missing Values**
   Array yang berisi `missing` memiliki tipe elemen `Union{Missing, T}` (dengan `T` adalah tipe elemen non-missing). Array ini dapat dibuat menggunakan konstruktor standar `Array{Union{Missing, T}}(missing, dims)`. Array bertipe `Union{Missing, T}` yang kebetulan tidak memuat elemen `missing` dapat dikonversi ke `Array{T}` menggunakan `convert`; jika masih terdapat `missing`, `MethodError` akan dilempar.

6. **Logical Operations on Arrays**
   Pengujian kesamaan array dengan `==` mengembalikan `missing` apabila seluruh nilai non-missing sama tetapi salah satu atau kedua array memuat `missing`. Gunakan `isequal` untuk memperlakukan `missing` setara dengan `missing`. Fungsi `any` dan `all` juga mengikuti logika tiga nilai.

7. **Skipping Missing Values (`skipmissing`)**
   Karena `missing` menyebar pada operasi matematika standar, fungsi reduksi seperti `sum([1, missing])` mengembalikan `missing`. Gunakan fungsi `skipmissing()` untuk membuat iterator yang menyaring nilai `missing` secara efisien agar dapat dipakai pada `sum`, `maximum`, `mapreduce`, `findall`, `findfirst`, `argmax`, dan lainnya. Objek dari `skipmissing` tetap menggunakan indeks dari array induknya (mengakses indeks yang berisi `missing` akan melempar `MissingException`). Gunakan `collect()` untuk mengekstrak seluruh nilai non-missing ke dalam array baru.

## Example

Berikut adalah 5 contoh kode Julia yang mendemonstrasikan penggunaan `missing` beserta output-nya:

### code snipet 1

Propagasi nilai `missing` pada operasi matematika dan fungsi standar:

```julia
println(missing + 1)
println("a" * missing)
println(abs(missing))
```

**Output:**
```text
missing
missing
missing
```

### code snipet 2

Perbandingan nilai `missing` dengan `==`, `isequal`, `===`, `isless`, dan `ismissing`:

```julia
println(missing == missing)
println(ismissing(missing))
println(isequal(missing, 1))
println(missing === missing)
println(isless(1, missing))
```

**Output:**
```text
missing
true
false
true
true
```

### code snipet 3

Operator logika tiga nilai (`|`, `&`) dan *short-circuiting* (`&&`):

```julia
println(true | missing)
println(false | missing)
println(false & missing)
println(true & missing)
println(false && missing)
```

**Output:**
```text
true
missing
false
missing
false
```

### code snipet 4

Operasi logika pada array (`==`, `isequal`, `all`, `any`):

```julia
println([1, missing] == [2, missing])
println([1, missing] == [1, missing])
println(isequal([1, missing], [1, missing]))
println(all([false, missing]))
println(any([true, missing]))
```

**Output:**
```text
false
missing
true
false
true
```

### code snipet 5

Melewati nilai `missing` saat melakukan agregasi dan ekstraksi dengan `skipmissing` dan `collect`:

```julia
arr = [3, missing, 7, 1]
s = skipmissing(arr)

println(sum(arr))
println(sum(s))
println(maximum(s))
println(collect(s))
```

**Output:**
```text
missing
11
7
[3, 7, 1]
```

## Security and Privacy

Pada pengolahan data statistik dan aplikasi berbasis keputusan, memperlakukan `missing` secara tidak tepat (seperti memaksanya masuk ke kontrol alur `if` atau mengonversi array yang masih mengandung `missing`) dapat memicu *runtime exception* (`TypeError`, `MethodError`, atau `MissingException`). Penanganan eksplisit menggunakan `ismissing()`, `isequal()`, dan `skipmissing()` memastikan logika program tetap aman dan bebas dari asumsi nilai yang keliru.

## Technical Summary

Nilai `missing` adalah *singleton instance* dari tipe `Missing` yang mempropagasikan ketidakpastian pada operator aritmatika dan perbandingan standar. Array yang mendukung nilai hilang direpresentasikan dengan tipe elemen `Union{Missing, T}` menggunakan penyimpanan memori efisien yang setara dengan `Array{T}` yang dipadukan dengan `Array{UInt8}` sebagai penanda tipe elemen.

## Spesifications

| Operasi / Fungsi | Perilaku terhadap `missing` |
| :--- | :--- |
| `missing + 1` | Mempropagasi dan mengembalikan `missing` |
| `missing == missing` | Mengembalikan `missing` |
| `ismissing(x)` | Menguji apakah `x` bernilai `missing` (`Bool`) |
| `isequal(x, y)` / `===` | Mengembalikan `Bool`; `missing` dianggap sama dengan `missing` |
| `isless(x, y)` | Menganggap `missing` lebih besar dari semua nilai (termasuk `Inf`) |
| `skipmissing(arr)` | Menghasilkan iterator yang mengabaikan elemen `missing` |
| `collect(skipmissing(arr))` | Mengekstrak nilai non-`missing` ke dalam array baru |

## Compability

| Konsep | Julia | SQL | R |
| :--- | :--- | :--- | :--- |
| Representasi Nilai Hilang | `missing` | `NULL` | `NA` |
| Logika Boolean | *Three-valued logic* | *Three-valued logic* | *Three-valued logic* |
| Tipe Array Campuran | `Union{Missing, T}` | Kolom *nullable* | Vektor dengan `NA` |

## Reference

- The Julia Language. (n.d.). *Missing Values*. Retrieved December 28, 2026, from https://docs.julialang.org/en/v1/manual/missing/
