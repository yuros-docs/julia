---
date: 2026-12-29T01:32:00+07:00
title: "Julia Manual: Conversion and Promotion"
group: "Julia"
sorts: 28
terms: "programing"
owner: Aisha Kamila
description: "Complete documentation on type conversion and type promotion in the Julia programming language, version 1.13.5."
---

## General
Bahasa pemrograman **Julia** memiliki sistem untuk mempromosikan argumen dari operator matematika ke sebuah tipe data yang sama (*common type*). Secara tradisional, bahasa pemrograman terbagi menjadi dua kubu: bahasa dengan promosi otomatis bawaan (seperti C, Java, Perl, dan Python) serta bahasa tanpa promosi otomatis (seperti Ada dan ML). Dalam satu sisi, Julia termasuk kategori *no automatic promotion* karena operator matematika hanyalah fungsi biasa dan argumen fungsi tidak pernah dikonversi secara otomatis. Namun, berkat fitur **polymorphic multiple dispatch** di Julia, aturan promosi *catch-all* pada operator matematika memungkinkan operan bertipe campuran dipromosikan ke tipe yang sama secara mulus dan bahkan dapat diperluas untuk tipe buatan pengguna[cite: 26].

## Attribute
Berikut adalah konsep, fungsi, dan mekanisme utama pada *Conversion* dan *Promotion* di Julia:
- **`convert(T, x)`**: Fungsi untuk mengonversi nilai `x` ke tipe `T` secara aman dan umumnya *lossless* (tanpa kehilangan informasi). Jika konversi tidak memungkinkan (misalnya `String` ke `AbstractFloat`), Julia akan melempar `MethodError`.
- **`parse`**: Fungsi khusus yang wajib digunakan di Julia untuk mengurai *string* menjadi angka (bukan menggunakan `convert`).
- **Kapan `convert` Dipanggil Secara Implisit**:
  - Mengisi elemen ke dalam *array* (dikonversi ke tipe elemen *array*).
  - Mengisi *field* pada sebuah objek (dikonversi ke tipe *field* yang dideklarasikan).
  - Membangun objek dengan `new`.
  - Menetapkan nilai ke variabel dengan deklarasi tipe (misalnya `local x::T`).
  - Nilai kembalian fungsi dengan deklarasi tipe *return*.
  - Mengirim nilai ke pemanggilan `ccall`.
- **Conversion vs. Construction**: `convert(T, x)` hanya untuk konversi aman antar representasi yang sejenis dan mengembalikan `x` asli jika sudah bertipe `T`. Sebaliknya, konstruktor `T(x)` dapat membuat koleksi *mutable* baru, membungkus ulang tipe *wrapper* (seperti `Some(Some(y))`), atau menerima argumen yang tidak berkaitan secara langsung (seperti `Timer(2)`).
- **`promote(x, y, ...)`**: Mengonversi nilai-nilai bertipe campuran menjadi satu tuple berisi nilai dengan tipe yang sama (*greater common type*).
- **`promote_rule(Type{A}, Type{B})`**: Fungsi bantu yang di-*overload* untuk menentukan aturan promosi dua tipe. Bersifat simetris secara otomatis.
- **`promote_type(T, S)`**: Fungsi untuk menanyakan tipe hasil promosi bersama tanpa memerlukan nilai aktual. Tidak boleh di-*overload* secara langsung[cite: 26].

## Example

### code snipet 1
**Konversi Tipe Dasar Menggunakan `convert()`**
```julia
x = 12
typeof(x)                    # Int64

xu = convert(UInt8, x)       # 0x0c
typeof(xu)                   # UInt8

xf = convert(AbstractFloat, x) # 12.0
typeof(xf)                   # Float64
```

### code snipet 2
**Konversi Matriks `Any` ke `Array{Float64}`**
```julia
a = Any[1 2 3; 4 5 6]
# 2×3 Matrix{Any}

b = convert(Array{Float64}, a)
# 2×3 Matrix{Float64}:
#  1.0  2.0  3.0
#  4.0  5.0  6.0
```

### code snipet 3
**Menangani `MethodError` dan Menggunakan `parse()` untuk String**
```julia
# Ini akan menghasilkan MethodError di Julia:
# convert(AbstractFloat, "foo")

# Cara yang benar untuk mengubah string angka ke tipe numerik:
num_int = parse(Int64, "123")
num_flt = parse(Float64, "45.67")
```

### code snipet 4
**Mendefinisikan Metode `convert` Baru untuk Tipe Kustom**
```julia
import Base: convert

struct MyType
  value::Int
end

convert(::Type{MyType}, x) = MyType(x)

# Identitas konversi jika sudah bertipe sama:
convert(::Type{T}, x::T) where {T<:Number} = x
```

### code snipet 5
**Promosi Tipe Campuran dengan Fungsi `promote()`**
```julia
promote(1, 2.5)            # (1.0, 2.5)
promote(1, 2.5, 3)         # (1.0, 2.5, 3.0)
promote(2, 3//4)           # (2//1, 3//4)
promote(1, 2.5, 3, 3//4)   # (1.0, 2.5, 3.0, 0.75)
promote(1.5, im)           # (1.5 + 0.0im, 0.0 + 1.0im)
promote(1 + 2im, 3//4)     # (1//1 + 2//1*im, 3//4 + 0//1*im)
```

### code snipet 6
**Mendefinisikan Aturan Promosi dengan `promote_rule` dan Mengecek dengan `promote_type`**
```julia
import Base: promote_rule

promote_rule(::Type{Float64}, ::Type{Float32}) = Float64
promote_rule(::Type{BigInt}, ::Type{Float64}) = BigFloat
promote_rule(::Type{BigInt}, ::Type{Int8}) = BigInt

promote_type(Int8, Int64)  # Int64
```

### code snipet 7
**Studi Kasus: Promosi pada Tipe `Rational`**
```julia
import Base: promote_rule

promote_rule(::Type{Rational{T}}, ::Type{S}) where {T<:Integer, S<:Integer} =
  Rational{promote_type(T, S)}

promote_rule(::Type{Rational{T}}, ::Type{Rational{S}}) where {T<:Integer, S<:Integer} =
  Rational{promote_type(T, S)}

promote_rule(::Type{Rational{T}}, ::Type{S}) where {T<:Integer, S<:AbstractFloat} =
  promote_type(T, S)

x = Rational(Int8(15), Int32(-5)) # -3//1
typeof(x)                          # Rational{Int32}
```

## Security and Privacy
- **Pencegahan Konversi Tidak Aman**: Karena `convert` dapat dipanggil secara implisit oleh bahasa, metode `convert` dibatasi hanya untuk operasi yang aman, tidak mengejutkan (*unsurprising*), dan sebisa mungkin *lossless*[cite: 26].
- **Penolakan Otomatis String ke Angka**: Julia secara tegas menolak konversi implisit dari `String` ke angka guna mencegah *bug* tersembunyi atau kesalahan interpretasi data input[cite: 26].
- **Privasi Data**: Seluruh mekanisme konversi dan promosi tipe dijalankan sepenuhnya di dalam *runtime* lokal Julia dan tidak mengirimkan data ke luar sistem.

## Technical Summary
Di dalam `promotion.jl` (sekitar 35 baris kode di Julia Base), operator aritmatika dasar seperti `+`, `-`, `*`, dan `/` mendefinisikan metode *catch-all* seperti `+(x::Number, y::Number) = +(promote(x,y)...)`[cite: 26]. Ketika dua argumen bertipe berbeda diberikan dan tidak ada metode khusus untuk kombinasi tersebut, Julia memanggil `promote`, yang secara internal menggunakan `promote_type` berdasarkan definisi `promote_rule` untuk menentukan tipe bersama (*common type*). Aturan umumnya meliputi: *floating-point* dipromosikan ke ukuran terbesar, *integer* dipromosikan ke ukuran terbesar (jika ukuran sama tetapi berbeda tanda, dipilih *unsigned*), campuran *integer* dan *float* menjadi *float*, campuran *integer* dan *rational* menjadi *rational*, campuran *rational* dan *float* menjadi *float*, serta campuran *complex* dan *real* menjadi *complex*[cite: 26].

## Spesifications
- **Bahasa Pemrograman**: Julia
- **Versi Dokumentasi**: v1.13.5
- **Fungsi Utama**: `convert()`, `parse()`, `promote()`, `promote_rule()`, `promote_type()`
- **Mekanisme Inti**: *Polymorphic Multiple Dispatch* & *Catch-all Promotion Rules* (`promotion.jl`)
- **Exception Umum**: `MethodError` (jika konversi tipe tidak didukung)[cite: 26]

## Compability

| Bahasa / Fitur | Mekanisme Promosi | Keterangan |
| :--- | :--- | :--- |
| **Julia (v1.13.5)** | Berbasis *Multiple Dispatch* (`promote_rule`) | Tidak ada promosi otomatis di level fungsi, tetapi operator aritmatika memiliki aturan *catch-all* otomatis. |
| **C, Java, Perl, Python** | Promosi Otomatis Bawaan | Operan numerik campuran (misal `1 + 1.5`) otomatis dipromosikan di level bahasa/kompiler. |
| **Ada, ML** | Tanpa Promosi Otomatis (*Strict*) | Setiap konversi harus ditulis secara eksplisit oleh pemrogram (misal `real(1) + 1.5`). |
| **C Interoperability (`ccall`)** | Penuh (Otomatis via `convert`) | Nilai yang dikirim ke `ccall` otomatis dikonversi ke tipe argumen yang sesuai.[cite: 26] |

## Reference
- JuliaLang. (n.d.). *Conversion and Promotion · The Julia Language (v1.13.5)*. Julia Documentation. https://docs.julialang.org/en/v1/manual/conversion-and-promotion/
- Bezanson, J., Edelman, A., Karpinski, S., & Shah, V. B. (2017). Julia: A fresh approach to numerical computing. *SIAM Review*, 59(1), 65–98. https://doi.org/10.1137/141000671
