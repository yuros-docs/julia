---
date: 2026-12-28T00:28:00+07:00
title: Tanda Baca dan Simbol Sintaks pada Julia (Julia Base Punctuation)
group: Julia
sorts: 13
terms: programming, julia, punctuation, symbols, operators, syntax, macros, broadcasting
owner: Muhammad Syafiq Misy'al
description: A comprehensive reference guide to the meanings of punctuation marks, syntax symbols, and built-in operators in the Julia Base programming language.
---

## General

Dalam bahasa pemrograman **Julia**, tanda baca (*punctuation*) dan simbol karakter memiliki peran sintaksis yang sangat kaya, ringkas, dan ekspresif. Berbeda dari banyak bahasa pemrograman umum yang membatasi simbol hanya untuk aritmetika atau pengelompokan dasar, Julia memanfaatkan karakter ASCII maupun Unicode untuk merepresentasikan pemanggilan makro (`@`), mutasi variabel secara konvensi (`!`), interpolasi ekspresi (`$`), komposisi fungsi (`∘`), hingga operasi per elemen matriks (*broadcasting* dengan titik `.`).

Memahami makna setiap simbol tanda baca ini merupakan kunci utama untuk membaca dan menulis kode Julia yang idiomatik, performa tinggi, serta mudah dipahami dalam komputasi ilmiah maupun pemrograman umum.

## Attribute

Berikut adalah pengelompokan makna simbol tanda baca utama dalam **Julia Base Punctuation**:

* **Komentar & Makro**:
  * `@`: Menandai pemanggilan makro (*macro invocation*), misalnya `@time`, `@show`.
  * `#`: Memulai komentar satu baris (*single-line comment*).
  * `#= ... =#`: Membuka dan menutup komentar multi-baris (*multi-line comment*) yang dapat bersarang (*nestable*).
* **Konvensi Mutasi, Negasi & Bitwise**:
  * `!`: Operator awalan untuk negasi logika (*logical NOT*).
  * `a!`: Akhiran tanda seru pada nama fungsi menandakan konvensi bahwa fungsi tersebut memodifikasi argumennya secara langsung (*in-place mutation*), seperti `push!`.
  * `&`, `|`, `⊻`, `~`: Operator *bitwise* AND, OR, XOR (Unicode `\xor`), dan NOT.
  * `&&`, `||`: Operator logika boolean *short-circuiting* AND dan OR.
* **Aritmetika, Matriks & String**:
  * `%`, `^`: Operator sisa bagi (*remainder*) dan perpangkatan (*exponentiation*).
  * `*`: Perkalian numerik, perkalian matriks, sekaligus penggabungan (*concatenation*) string.
  * `/`, `//`, `\`: Pembagian reguler (`/`), pembagian rasional eksak (`//`), serta pembagian kiri (`\`) yang sering dipakai untuk menyelesaikan persamaan matriks $Ax = b$ (`A \ b`).
  * `'`: Tanda petik tunggal di belakang variabel (`A'`) menghitung *adjoint* (transpos konjugat kompleks $A^H$).
  * `$`: Melakukan interpolasi variabel atau ekspresi di dalam string maupun kutipan ekspresi (*metaprogramming*).
* **Pengelompokan, Tuple, Array & Tipe Data**:
  * `()`, `(a, ...)`, `(a=1, ...)`: Membangun `Tuple` kosong, `Tuple` berisi elemen, dan `NamedTuple`.
  * `a[]`, `[,]`, `[;]`, `[ ]`: Pengindeksan array (`getindex`/`setindex!`), konstruktor vektor, penggabungan vertikal (`vcat`), dan penggabungan horizontal (`hcat`).
  * `T{ }`, `{}`: Parameter tipe generik dan pengelompokan klausa `where`.
  * `:`, `::`, `<:`, `>:`: Operator rentang (`a:b` dan `a:s:b`), anotasi tipe (`::`), simbol (`:a`), serta hubungan subtipe (`<:`) dan supertipe (`>:`).
* **Fungsi, Perbandingan & Alur Data**:
  * `=`, `==`, `===`: Penugasan (*assignment*), kesamaan nilai (*value equality*), dan identitas objek identik secara programatik (*egal*).
  * `=>`, `->`, `|>`, `∘`: Pembentuk pasangan kunci-nilai `Pair` (`=>`), fungsi anonim (`->`), operator *pipe* (`|>`), dan komposisi fungsi (`∘` via `\circ`).
  * `f.()`, `.+`: Penambahan titik sebelum tanda kurung atau operator untuk menjalankan operasi secara per elemen (*broadcasting*).
  * `_`: Variabel *placeholder* yang nilainya tidak disimpan (mengabaikan nilai kembalian).

## Example

Berikut adalah 5 contoh kode Julia yang mempraktikkan berbagai simbol tanda baca tersebut lengkap dengan output eksekusinya.

### Code Snippet 1: Komentar Multi-Baris (`#= =#`), Makro (`@show`), dan Interpolasi String (`$`)

Mendemonstrasikan komentar bersarang, pemanggilan makro `@show`, penggabungan string dengan `*`, serta interpolasi ekspresi menggunakan `$`.

```julia
#= 
   Ini adalah komentar multi-baris.
   #= Komentar ini juga mendukung nested comment! =#
=#
nama = "Julia"
versi = 1
salam = "Halo, " * nama * " v$(versi + 0.11)!"
@show salam
```

**Output (REPL Julia):**
```text
salam = "Halo, Julia v1.11!"
"Halo, Julia v1.11!"
```

### Code Snippet 2: Mutasi Fungsi (`!`), Tuple `(a, ...)`, NamedTuple `(a=1, ...)`, dan Pembagian Rasional (`//`)

Menunjukkan perbedaan mutasi array dengan `push!`, pembuatan *Tuple* serta *NamedTuple*, dan operasi pecahan rasional eksak `//`.

```julia
angka = [10, 20]
push!(angka, 30) # Tanda '!' menandakan array 'angka' diubah langsung

tup = (1, 2, 3)
named_tup = (bahasa="Julia", cepat=true)
pecahan = 1//3 + 1//6

println("Array setelah push!: ", angka)
println("NamedTuple bahasa: ", named_tup.bahasa)
println("Hasil rasional eksak: ", pecahan)
```

**Output (REPL Julia):**
```text
Array setelah push!: [10, 20, 30]
NamedTuple bahasa: Julia
Hasil rasional eksak: 1//2
```

### Code Snippet 3: Penggabungan Matriks (`[ ]`, `[;]`), Adjoint (`'`), dan Pembagian Kiri (`\`)

Membuat matriks menggunakan tanda baca spasi dan titik koma, melakukan transpos, serta menyelesaikan sistem persamaan linear $Ax = b$ dengan operator `\`.

```julia
baris = [1 2 3]          # Horizontal concatenation (1x3)
kolom = [1; 2; 3]        # Vertical concatenation (3x1)
A = [2.0 1.0; 1.0 3.0]   # Matriks 2x2
b = [5.0, 10.0]

x = A \ b                # Menyelesaikan A * x = b
println("Transpos baris: ", baris')
println("Solusi persamaan x: ", x)
```

**Output (REPL Julia):**
```text
Transpos baris: [1; 2; 3]
Solusi persamaan x: [1.0, 3.0]
```

### Code Snippet 4: Broadcasting (`.+`, `f.()`), Rentang (`a:s:b`), dan Splatting (`...`)

Menerapkan fungsi dan operator ke setiap elemen vektor menggunakan titik `.`, membuat deret langkah dengan `:`, serta membongkar argumen dengan `...`.

```julia
deret = 1:2:7                       # Rentang 1 sampai 7 dengan langkah 2 -> [1, 3, 5, 7]
hasil_tambah = deret .+ 10          # Penjumlahan per elemen (broadcasting)
akar = sqrt.([4, 9, 16])            # Pemanggilan fungsi sqrt per elemen

jumlahkan(a, b, c) = a + b + c
argumen = (5, 10, 15)
println("Deret + 10: ", collect(hasil_tambah))
println("Akar kuadrat: ", akar)
println("Hasil splatting: ", jumlahkan(argumen...))
```

**Output (REPL Julia):**
```text
Deret + 10: [11, 13, 15, 17]
Akar kuadrat: [2.0, 3.0, 4.0]
Hasil splatting: 30
```

### Code Snippet 5: Fungsi Anonim (`->`), Pipe (`|>`), Komposisi (`∘`), Pair (`=>`), dan Underscore (`_`)

Menggabungkan paradigma pemrograman fungsional di Julia menggunakan panah `->`, operator aliran `|>`, pasangan `Pair` untuk `Dict`, dan `_` untuk mengabaikan nilai balik.

```julia
kamus = Dict("ID" => 101, "Role" => "Admin")

# Komposisi fungsi: menggandakan nilai lalu menambah 1
proses = (x -> x + 1) ∘ (x -> x * 2)

# Mengalirkan data dengan pipe operator |>
hasil_pipe = 5 |> proses

# Mengabaikan elemen pertama dengan underscore _
_, peran = ("Budi", kamus["Role"])

println("Hasil pipe & komposisi: ", hasil_pipe)
println("Peran pengguna: ", peran)
```

**Output (REPL Julia):**
```text
Hasil pipe & komposisi: 11
Peran pengguna: Admin
```

## Security and Privacy

* **Waspada Command Literals (Backticks `` ` ` ``)**: Di Julia, tanda *backtick* (`` `ls -la` ``) membuat objek perintah eksternal (`Cmd`) untuk berinteraksi dengan sistem operasi. Meskipun Julia secara otomatis melakukan *escaping* argumen sehingga jauh lebih aman daripada `system()` di bahasa lain, hindari menyisipkan input pengguna yang tidak tervalidasi ke dalam ekspresi `Cmd` atau `eval()` untuk mencegah eksekusi perintah yang tidak sah (*Command Injection*).
* **Metaprogramming & Interpolasi Ekspresi (`:` dan `$`)**: Simbol `:( ... )` membangun objek AST (*Abstract Syntax Tree*) yang dapat dievaluasi saat *runtime*. Jangan pernah mengevaluasi ekspresi yang dibangun dari input mentah pengguna menggunakan `eval()`, karena dapat memberikan akses penuh terhadap lingkungan eksekusi aplikasi.

## Technical Summary

* **Desain Berbasis Generic Functions**: Sebagian besar tanda baca di Julia sebenarnya merupakan *syntactic sugar* yang memanggil fungsi standar di modul `Base`. Misalnya, `a[i]` memanggil `getindex(a, i)`, `a[i] = v` memanggil `setindex!(a, v, i)`, `a.b` memanggil `getproperty(a, :b)`, dan `f.(x)` memanggil `broadcast(f, x)`.
* **Perbedaan `==` vs `===`**: Operator `==` menguji kesetaraan nilai secara matematis/logis (misalnya `1 == 1.0` bernilai `true`), sedangkan `===` (*egal*) menguji apakah dua nilai tidak dapat dibedakan sama sekali baik nilai maupun tipenya di memori (`1 === 1.0` bernilai `false`).
* **Dot Fusion (Fusi Perulangan Otomatis)**: Ketika beberapa operator bertitik digabungkan dalam satu baris (misalnya `sin.(x) .+ cos.(x)`), kompiler Julia menggabungkannya menjadi satu *loop* tunggal tanpa mengalokasikan array sementara di memori.

## Specifications

| Kategori Tanda Baca | Simbol Utama | Fungsi / Metode Dasar Terkait |
| :--- | :--- | :--- |
| **Makro & Metaprogramming** | `@`, `$`, `:( )`, `:a` | `Expr`, `Symbol`, *Macro expansion* |
| **Aritmetika & Aljabar Linear** | `+`, `-`, `*`, `/`, `//`, `\`, `^`, `%`, `'` | `div`, `rem`, `Rational`, `adjoint` |
| **Pengindeksan & Koleksi** | `[]`, `[,]`, `[;]`, `[ ]`, `()`, `(a=1,)` | `getindex`, `setindex!`, `vect`, `vcat`, `hcat`, `Tuple`, `NamedTuple` |
| **Tipe & Anotasi** | `::`, `<:`, `>:`, `T{ }`, `where` | `typeassert`, *Multiple dispatch type signatures* |
| **Fungsional & Aliran** | `->`, `=>`, `|>`, `∘`, `...`, `.` | `Pair`, `broadcast`, `∘` (`\circ`) |

## Compatibility

Tabel berikut merangkum kompatibilitas seluruh tanda baca sintaksis dalam **Julia Base** di berbagai versi Julia:

| Versi Julia | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Julia 1.6 - 1.11+ (LTS & Stabil)** | Kompatibel Penuh | Mendukung seluruh simbol ASCII dan Unicode (`∘`, `⊻`), fusi *broadcasting*, dan sintaks `NamedTuple` serta klausa `where`. |
| **Julia 1.0 - 1.5** | Kompatibel Penuh | Standarisasi seluruh tanda baca inti bahasa Julia v1.x (seperti `getproperty` untuk `a.b` dan `NamedTuple`). |
| **Julia 0.6 ke bawah (Pra-1.0)** | Sebagian Berubah | Beberapa perilaku seperti aturan *broadcasting* dan transpos vektor (`'`) mengalami penyempurnaan besar saat rilis Julia 1.0. |

## Reference

* The Julia Project. (2026). *Punctuation · The Julia Language*. Julia Documentation. https://docs.julialang.org/en/v1/base/punctuation/
