---
date: 2026-12-29T09:00:00+07:00
title: "Julia Types"
group: "julia"
sorts: 25
terms: "programing"
owner:
  - "Andini Aida Ramadhani"
description: "A comprehensive summary of the Julia dynamic type system, covering type annotations, abstract, primitive, composite, union, parametric, and tuple types."
---

## General

Sistem tipe data pada bahasa pemrograman **Julia** bersifat **dinamis**, artinya pengembang tidak wajib mendeklarasikan tipe variabel sebelum digunakan, namun dapat menambahkan anotasi tipe kapan saja untuk memanfaatkan *multiple dispatch*, memperjelas kode, dan membantu kompilator menghasilkan kode mesin berkecepatan tinggi. Di dalam Julia, hanya **nilai** (*values*) yang memiliki tipe, bukan variabelnya.

Berikut adalah contoh kode asli dari dokumentasi resmi Julia untuk menegaskan tipe nilai dengan operator `::` dan mendeklarasikan tipe komposit `struct`:

```julia
(1+2)::Int64

struct Foo
    bar
    baz::Int
    qux::Float64
end
```

## Attribute

Konsep dan konstruksi utama pada bab **Types** dalam dokumentasi resmi Julia meliputi:

1. **Type Declarations (`::`):** Operator titik dua ganda (*is an instance of*) untuk menegaskan tipe nilai pada ekspresi atau mengonversi nilai variabel lokal.
2. **Abstract Types & Hierarki Tipe:** Seluruh tipe berada di bawah puncak **`Any`** dan di atas dasar **`Union{}`**. Tipe abstrak (`abstract type Name <: Supertype end`) berfungsi sebagai simpul pengelompokan tanpa objek konkret.
3. **Primitive Types:** Tipe konkret yang datanya tersusun dari bit standar (`primitive type Name <: Supertype bits end`), seperti `Int64`, `Float64`, dan `Bool`.
4. **Composite Types (`struct` & `mutable struct`):** Kumpulan bidang (*fields*) bernama; bersifat *immutable* secara default kecuali dideklarasikan dengan `mutable struct`.
5. **Type Unions (`Union{T1, T2}`):** Tipe abstrak yang mewakili gabungan beberapa tipe berbeda dalam satu variabel atau parameter.
6. **Parametric Types:** Tipe generik dengan parameter dalam kurung kurawal (contoh: `struct Point{T} x::T; y::T end`) dengan sifat *invariance*.
7. **Tuple Types, Singleton Types, & Type Aliases:** `Tuple` untuk urutan nilai *immutable*, `NamedTuple` untuk tuple bernama, tipe singleton tanpa bidang (seperti `Nothing`), serta alias tipe menggunakan `const`.

## Example

Berikut adalah lima contoh penerapan berbagai konstruksi sistem tipe data dalam bahasa pemrograman Julia beserta hasil keluarannya:

### code snipet 1

```julia
nilai = (1 + 2)::Int64
println("Nilai: ", nilai)
println("Tipe data: ", typeof(nilai))
println("Apakah subtipe Number? ", Int64 <: Number)
```

**Output:**
```text
Nilai: 3
Tipe data: Int64
Apakah subtipe Number? true
```

### code snipet 2

```julia
struct Mahasiswa
    nama::String
    semester::Int
end

mhs = Mahasiswa("Andini", 3)
println("Nama: ", mhs.nama, ", Semester: ", mhs.semester)
println("Daftar field: ", fieldnames(Mahasiswa))
```

**Output:**
```text
Nama: Andini, Semester: 3
Daftar field: (:nama, :semester)
```

### code snipet 3

```julia
mutable struct Akun
    saldo::Int
end

dompet = Akun(50000)
dompet.saldo += 25000
println("Saldo terbaru: Rp", dompet.saldo)
```

**Output:**
```text
Saldo terbaru: Rp75000
```

### code snipet 4

```julia
IntAtauTeks = Union{Int64, String}

function cetakData(x::IntAtauTeks)
    println("Data diterima (", typeof(x), "): ", x)
end

cetakData(100)
cetakData("Julia")
```

**Output:**
```text
Data diterima (Int64): 100
Data diterima (String): Julia
```

### code snipet 5

```julia
struct Point{T<:Real}
    x::T
    y::T
end

p1 = Point(2, 4)
p2 = Point(1.5, 3.5)
println("Tipe p1: ", typeof(p1))
println("Tipe p2: ", typeof(p2))
println("Apakah Point{Float64} <: Point{Real}? ", Point{Float64} <: Point{Real})
```

**Output:**
```text
Tipe p1: Point{Int64}
Tipe p2: Point{Float64}
Apakah Point{Float64} <: Point{Real}? false
```

## Security and Privacy

Anotasi tipe `::` mencegah kesalahan pencampuran tipe (*type confusion*), sifat *immutable* bawaan pada `struct` dan `Tuple` melindungi data bersama dari modifikasi tidak sah maupun *race condition* pada pemrosesan paralel, dan pemeriksaan batas indeks otomatis (*bounds checking*) mencegah kerentanan *buffer overflow*.

## Technical Summary

Sistem tipe Julia dirancang untuk bekerja bersama **kompilasi JIT berbasis LLVM** dan **Multiple Dispatch**. Kompilator melakukan inferensi tipe (*type inference*) untuk mengompilasi versi kode mesin terspesialisasi untuk setiap kombinasi tipe argumen, sementara aturan bahwa tipe konkret tidak dapat menjadi subtipe tipe konkret lain memungkinkan tata letak memori yang rapat (*unboxed*).

## Spesifications

* **Bahasa Pemrograman:** Julia (v1.0 hingga v1.13+)
* **Paradigma Sistem Tipe:** Dinamis, Nominatif, Parametrik, dengan *Multiple Dispatch*
* **Operator Relasi Tipe:** `::` (asersi/anotasi instans), `<:` (subtipe), dan `isa` (pemeriksaan tipe runtime)

## Compability

| Platform / Lingkungan | Dukungan Sistem Tipe Julia | Keterangan |
| :--- | :--- | :--- |
| **Linux (x86_64, ARM64)** | Didukung Penuh | Lingkungan utama pengembangan dan komputasi performa tinggi Julia. |
| **Windows (64-bit / x86_64)** | Didukung Penuh | Didukung penuh melalui paket installer resmi maupun Windows Terminal. |
| **macOS (Intel & Apple Silicon)** | Didukung Penuh | Kompilasi native LLVM untuk arsitektur x86_64 dan ARM64 (Apple M-series). |
| **FreeBSD (x86_64)** | Didukung Penuh | Tersedia rilis biner resmi dari JuliaLang. |

## Reference

- Bezanson, J., Edelman, A., Karpinski, S., & Shah, V. B. (2017). Julia: A fresh approach to numerical computing. *SIAM Review*, 59(1), 65–98. https://doi.org
- The Julia Language. (2024). *Types — The Julia Language Manual*. Julia Official Documentation. https://julialang.org
