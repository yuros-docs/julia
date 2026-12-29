---
date: 2026-12-29T19:53:00+07:00
title: "Julia Scope of Variables"
group: "Julia"
sorts: 24
terms: "programing"
owner: "Annisa Salsabila"
description: "Global and local scopes (hard scope and soft scope), let blocks, loops, constants, and typed globals"
---

## General

Scope sebuah variabel adalah wilayah di dalam kode tempat variabel tersebut dapat diakses. Pengaturan *scope* berfungsi untuk menghindari konflik penamaan variabel, misalnya dua fungsi berbeda dapat sama-sama memiliki parameter bernama `x` tanpa merujuk pada nilai yang sama.

Di dalam Julia, beberapa konstruksi bahasa membentuk blok *scope*. *Scope* variabel selalu mengikuti blok-blok tersebut, bukan baris kode yang dipilih secara acak. Ada dua jenis utama scope di Julia, yaitu global scope dan local scope . Selain itu, Julia membedakan blok lokal menjadi hard scope dan soft scope yang menentukan apakah sebuah variabel lokal boleh menimpa variabel global dengan nama yang sama.

### Ringkasan Singkat

* Variabel yang didefinisikan di *global scope* bisa dianggap tidak terdefinisi di dalam *local scope* tertentu, tergantung konteks eksekusinya (interaktif atau non-interaktif). Hal ini dirancang untuk menyeimbangkan keamanan kode dan kenyamanan penggunaan.
* Variabel yang hanya didefinisikan di local scope selalu berperilaku konsisten di semua konteks: jika sudah ada maka akan dipakai ulang, dan jika belum ada maka dibuat untuk scope tersebut beserta scope di dalamnya.

### Kebingungan Umum (*A Common Confusion*)

Ketika menulis skrip prosedural di luar fungsi, perulangan seperti `while` dapat memunculkan galat `UndefVarError` karena variabel global yang diubah di dalam perulangan (soft scope) dianggap ambigu di file skrip. Solusi sederhananya adalah membungkus kode tersebut ke dalam blok `let` atau sebuah `function` agar semua variabel menjadi lokal, atau menggunakan kata kunci `global` / `local` secara eksplisit.

### Lexical Scoping

Julia menerapkan lexical scoping, artinya scope suatu fungsi tidak diwarisi dari tempat fungsi tersebut dipanggil, melainkan dari scope tempat fungsi tersebut didefinisikan. Scope yang berada di dalam dapat melihat variabel dari scope luar yang membungkusnya, tetapi scope luar tidak dapat melihat variabel di dalam scope dalam.

## Attribute

Berikut adalah daftar konstruksi blok *scope* beserta kata kunci dan perilaku utama terkait *scope* di Julia:

### Konstruksi Scope (*Scope Constructs*)

| Konstruksi  | Tipe Scope yang Dibentuk | Dapat Berada di Dalam Scope |
| --- | --- | --- |
| `module`, `baremodule` | `global` | `global` |
| `struct` | `local` (hard) | `global` |
| `macro` | `local` (hard) | `global` |
| `for`, `while`, `try` | `local` (soft) | `global`, `local` |
| `function`, `do`, `let`, comprehensions, generators | `local` (hard) | `global`, `local` |

> **Catatan: Blok `begin` dan `if` **tidak** membuat scope baru.

### Kata Kunci Utama

| Kata Kunci | Fungsi / Perilaku |
| --- | --- |
| `local` | Mendeklarasikan variabel lokal baru secara eksplisit di dalam blok *scope* saat ini, meskipun sudah ada variabel dengan nama sama di *scope* luar. |
| `global` | Merujuk atau menetapkan nilai ke variabel yang berada di *global scope* dari dalam *local scope*. |
| `outer` | Digunakan pada perulangan `for` (misalnya `for outer i = 1:3`) untuk memakai ulang variabel lokal yang sudah ada sebagai variabel iterasi. |
| `const` | Menandai variabel global agar pengikatannya (*binding*) tetap/konstan sehingga membantu optimasi kompilator. |
| `global x::T` / `x::T = val` | Mendeklarasikan **Typed Globals** (mulai Julia 1.8), yaitu variabel global yang tipenya selalu tetap `T`. |

## Example

Berikut adalah beberapa contoh kode Julia sederhana yang berbeda dari dokumentasi asli, tetapi memuat konsep utama pada materi ini.

### Code Snippet 1

```julia
let hitung = 0
    while hitung < 3
        hitung += 1
        println("Hitungan: ", hitung)
    end
end
```

### Code Snippet 2
```julia
pesan = "Halo Global"

function sapa()
    pesan = "Halo Lokal"
    println(pesan)
end

sapa()         # Output: Halo Lokal
println(pesan) # Output: Halo Global
```

### Code Snippet 3
```julia
function hitung_akhir()
    idx = 0
    for outer idx = 1:4
        # proses kosong
    end
    return idx
end

println(hitung_akhir()) # Output: 4
```

### Code Snippet 4
```julia
aksi = Vector{Any}(undef, 2)
n = 1
while n <= 2
    let n = n
        aksi[n] = () -> n * 10
    end
    global n += 1
end

println(aksi[1]()) # Output: 10
println(aksi[2]()) # Output: 20
```

### Code Snippet 5
```julia
const VERSI = "1.0"
global skor::Int = 10
skor = 25.0 # dikonversi otomatis menjadi Int64 (25)
println("Versi: ", VERSI, ", Skor: ", skor)
```

## Security and Privacy
Pengaturan scope variabel membantu mengurangi konflik penamaan dan membatasi akses variabel berdasarkan ruang lingkupnya. Penggunaan local scope juga membantu menjaga agar variabel dalam suatu fungsi tidak secara langsung memengaruhi variabel global dengan nama yang sama.

Materi ini tidak membahas secara khusus mengenai risiko keamanan dan perlindungan privasi dalam penggunaan scope variabel Julia.

## Technical Summary

1. Global Scope: Setiap `module` membentuk *global scope* tersendiri yang terpisah dari modul lain. REPL (prompt interaktif) berjalan di dalam global scope milik modul `Main`.
2. Aturan Penetapan di Local Scope (`x = <value>`):
   * Existing local: Jika `x` sudah menjadi variabel lokal di *scope* saat ini atau scope luarnya, maka variabel lokal tersebut yang diperbarui.
   * Hard scope: Jika `x` belum menjadi lokal dan berada di dalam konstruksi hard scope (`let`, `function`, `struct`, `macro`, comprehension, generator), maka variabel lokal baru `x` dibuat.
   * Soft scope: Jika `x` belum menjadi lokal dan seluruh blok pembungkusnya adalah soft scope (`for`, `while`, `try`):
     * Bila global `x` belum ada: dibuat variabel lokal baru `x`.
     * Bila global `x` sudah ada (ambigu): pada konteks non-interaktif (file/`eval`) akan memunculkan peringatan ambiguitas dan membuat variabel lokal baru; pada konteks interaktif (REPL/notebook) akan memperbarui variabel global `x`.
3. Perkembangan Aturan Soft Scope: Pada Julia $\le 0.6$, semua konteks mengikuti perilaku REPL saat ini sehingga berisiko memunculkan efek tak terduga pada kode berskala besar. Pada Julia `1.0`, *soft scope* dihapus dan mewajibkan anotasi `global`. Mulai Julia `1.5`, kode interaktif di REPL kembali bekerja tanpa anotasi `global`, sedangkan kode di file menampilkan peringatan ambiguitas yang jelas.
4. Loops, Comprehensions, dan `let`: Blok `let` selalu membuat lokasi binding baru setiap dijalankan (termasuk `let` tanpa argumen untuk membuat scope baru karena `begin` tidak membuatnya). Pada `for` dan comprehension, variabel baru di badan perulangan dialokasikan segar pada setiap iterasi.
5. Constants dan Typed Globals:
   * `const` hanya digunakan di *global scope* dan memengaruhi binding variabel (objek mutable seperti array tetap dapat diubah isinya). Sejak **Julia 1.12**, redefinisi konstanta dengan kata kunci `const` diperbolehkan (meski dapat memicu kompilasi ulang); sebelum Julia 1.12 hal ini sangat tidak disarankan.
   * Typed globals (ditambahkan di **Julia 1.8**) memungkinkan tipe variabel global dikunci selamanya menggunakan `global x::T` atau `x::T = nilai`. Setelah ditetapkan atau diberi nilai, tipe binding tersebut tidak dapat diubah lagi.

## Specifications

| Komponen | Keterangan |
|---|---|
| Bahasa Pemrograman | Julia |
| Konsep Utama | Variable Scope |
| Jenis Scope | Global Scope dan Local Scope |
| Jenis Local Scope | Hard Scope dan Soft Scope |
| Konstruksi Scope | `module`, `struct`, `macro`, `for`, `while`, `try`, `function`, `do`, `let`, comprehensions, generators |
| Kata Kunci | `local`, `global`, `outer`, `const` |
| Typed Globals | `global x::T` |
| Fitur Typed Globals | Diperkenalkan pada Julia 1.8 |
| Perubahan Constants | Julia 1.12 |

## Compability
| Versi Julia | Kompatibilitas / Perubahan |
|---|---|
| Julia ≤ 0.6 | Semua konteks mengikuti perilaku REPL dalam penerapan soft scope. |
| Julia 1.0 | Aturan soft scope berubah dan membutuhkan anotasi `global` dalam situasi yang ambigu. |
| Julia 1.5 | Kode interaktif di REPL dapat memperbarui variabel global tanpa anotasi `global`, sedangkan kode dalam file memberikan peringatan ambiguitas. |
| Julia 1.8 | Mendukung fitur Typed Globals menggunakan `global x::T` atau `x::T = nilai`. |
| Julia 1.12 | Mengizinkan redefinisi konstanta menggunakan kata kunci `const`, meskipun dapat menyebabkan kompilasi ulang. |

## Reference

The Julia Project. (n.d.). *Scope of Variables*. Julia Documentation (v1). dari https://docs.julialang.org/en/v1/manual/variables-and-scoping/
