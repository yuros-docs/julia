---
date: 2026-12-29T09:22:00+07:00
title: "Julia Constructors"
group: "julia"
sorts: 13
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for Julia Constructors covering composite types, outer and inner constructor methods, new(), parametric constructors, and default initialization."
---

## General
Konstruktor di Julia adalah fungsi yang membuat instans baru dari *composite types* (`struct`), dan objek tipe itu sendiri berfungsi sebagai fungsi konstruktor. Selain konstruktor bawaan, Julia mendukung **outer constructor methods** (didefinisikan di luar blok `struct` dan memanggil konstruktor lain), **inner constructor methods** (didefinisikan di dalam blok `struct` dengan akses ke fungsi lokal `new()`), serta konstruktor berparameter.

## Attribute

| Konstruksi / Anggota | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `struct Foo ... end` | Composite type | Mendefinisikan tipe komposit dengan *field* (misalnya `bar`, `baz`) dan konstruktor bawaan. |
| `Foo(x) = Foo(x, x)` | Outer constructor | Metode konstruktor tambahan di luar blok `struct` yang mendelegasikan ke konstruktor lain. |
| `new(...)` / `new{T,S}(...)` | Inner constructor helper | Fungsi lokal khusus di dalam *inner constructor* untuk mengalokasikan objek tipe terkait. |
| `Point{T<:Real}` | Parametric constructor | Konstruktor dengan parameter tipe untuk validasi atau promosi tipe argumen. |
| `methods(T)` | Reflection function | Menampilkan daftar metode konstruktor yang terdaftar untuk tipe `T`. |

## Example

### 1. Tipe Komposit dan Konstruktor Bawaan
Mendefinisikan `struct Foo` lalu membuat instans dan mengakses *field*-nya.

```julia
struct Foo
    bar
    baz
end

foo = Foo(1, 2)
println(foo.bar) # 1
println(foo.baz) # 2
```

### 2. Outer Constructor Methods
Menambahkan metode konstruktor satu argumen dan nol argumen di luar definisi `struct`.

```julia
Foo(x) = Foo(x, x)
Foo() = Foo(0)

println(Foo(1)) # Foo(1, 1)
println(Foo())  # Foo(0, 0)
```

### 3. Inner Constructor Method dengan `new()`
Menulis konstruktor di dalam blok `struct` untuk memvalidasi invarian atau mengontrol inisialisasi.

```julia
struct T2
    x::Int64
    T2(x) = new(x)
end

println(T2(1))   # T2(1)
println(T2(1.0)) # T2(1)
```

### 4. Konstruktor Berparameter dan Promosi Tipe
Menggabungkan parameter tipe dengan logika konstruksi agar argumen campuran dipromosikan secara konsisten.

```julia
struct Point{T<:Real}
    x::T
    y::T
end

Point(x::Real, y::Real) = Point(promote(x, y)...)

println(Point(1.5, 2))    # Point{Float64}(1.5, 2.0)
println(Point(1, 1//2))   # Point{Rational{Int64}}(1//1, 1//2)
```

### 5. Memeriksa Metode Konstruktor Aktif
Menginspeksi metode yang tersedia pada sebuah tipe menggunakan `methods()`.

```julia
methods(Bool)
```

## Security and Privacy
Validasi argumen pada *inner constructor* (terutama batas rentang, ukuran alokasi, atau tipe input eksternal) untuk mencegah objek berada dalam keadaan tidak valid, serta hindari mengeksekusi kode dinamis yang tidak tepercaya saat membangun struktur data.

## Technical Summary
Konstruktor di Julia berpartisipasi dalam *multiple dispatch*; *outer constructor* hanya dapat membuat instans melalui pemanggilan konstruktor lain, sedangkan *inner constructor* memiliki akses ke `new()` dan menggantikan konstruktor *inner* bawaan yang setara.

## Spesifications
Julia Manual v1.13 — Constructors (`Outer Constructor Methods`, `Inner Constructor Methods`, `Incomplete Initialization`, `Parametric Constructors`, `new`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Julia 1.13.x (CLI / REPL) | Didukung penuh | Sesuai dokumentasi manual v1.13. |
| Julia 1.10.x LTS | Didukung penuh | Sintaks `struct`, *outer/inner constructor*, dan `new()` stabil. |
| Runtime Non-Julia | Tidak tersedia | Memerlukan *compiler* dan sistem tipe Julia. |

## Reference
- The Julia Language. (2026). *Constructors — Julia Documentation (v1.13)*. Retrieved December 29, 2026, from https://docs.julialang.org/en/v1/manual/constructors/
- The Julia Language. (2026). *Julia Documentation*. Retrieved December 29, 2026, from https://docs.julialang.org/en/v1/
