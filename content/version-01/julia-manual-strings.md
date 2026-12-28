---
date: 2026-12-29T03:15:00+07:00
title: "Julia Strings"
group: "Julia"
sorts: 21
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Overview of strings in Julia covering Char, string indexing, SubString views, immutability, Unicode and UTF-8 encoding, and code-unit indexing rules."
---

## General
Di Julia, *string* adalah urutan karakter yang sifatnya *immutable* (tidak bisa diubah isinya setelah dibuat). Kalau ingin membuat versi yang berbeda, kita membuat string baru dari potongan string yang sudah ada.

Beberapa hal penting tentang string di Julia:
- **Tipe data `String` & `AbstractString`:** tipe konkret bawaan untuk string adalah `String`, yang mendukung penuh karakter Unicode dengan pengodean UTF-8. Semua tipe string merupakan turunan dari tipe abstrak `AbstractString`—sebaiknya gunakan `AbstractString` saat menulis parameter fungsi agar bisa menerima berbagai tipe string.
- **Karakter tunggal (`Char`):** Julia punya tipe tersendiri untuk satu karakter, yaitu `Char` (32-bit, turunan dari `AbstractChar`). Penulisannya memakai **tanda kutip tunggal** (`'x'`), bukan kutip ganda. Karakter juga bisa dikonversi ke nilai integer (*code point* Unicode) atau sebaliknya, serta mendukung perbandingan dan aritmatika sederhana.
- **String dasar:** ditulis memakai **tanda kutip ganda** (`"..."`) atau **tiga kutip ganda** (`"""..."""`) jika di dalamnya memuat tanda kutip. Baris panjang bisa disambung menggunakan `\` di akhir baris.
- **Indeks berbasis 1:** indeks karakter pertama di Julia selalu `1` (`begin`), dan indeks terakhir diakses dengan `end` (atau `lastindex(str)`). Akses di luar rentang akan memicu `BoundsError`. Perlu diingat, `str[k]` menghasilkan satu `Char`, sedangkan `str[k:k]` menghasilkan `String` berisi satu karakter.
- **Salinan vs. tampilan (*view*):** *range indexing* (`str[4:9]`) menyalin potongan string menjadi string baru. Untuk hemat memori tanpa menyalin, gunakan `SubString` atau makro `@views`.
- **Unicode dan UTF-8:** UTF-8 adalah pengodean dengan lebar byte bervariasi (karakter ASCII memakai 1 byte, karakter non-ASCII bisa sampai 4 byte). Karena indeks di Julia merujuk pada **unit kode (byte)** bukan jumlah karakter, tidak semua indeks valid untuk karakter Unicode. Mengakses tengah-tengah karakter multibyte akan memicu `StringIndexError`, sehingga `lastindex(str)` tidak selalu sama dengan `length(str)`.

## Attributes
| Konsep / Fungsi | Penjelasan |
|---|---|
| `String` | Tipe string bawaan berformat UTF-8 |
| `AbstractString` | Tipe abstrak induk untuk semua tipe string |
| `Char` | Tipe 32-bit untuk satu karakter (pakai kutip tunggal `'a'`) |
| `isvalid(Char, val)` | Mengecek apakah nilai integer merupakan *code point* Unicode yang valid |
| `firstindex` / `lastindex` | Mengambil indeks pertama (`1`) dan indeks byte terakhir dari string |
| `SubString` / `@views` | Membuat tampilan (*view*) potongan string tanpa menyalin data |
| `transcode` | Mengonversi string ke/dari pengodean Unicode lain |

## Example
**1. Karakter (`Char`) dan konversi ke *code point***
```julia
c = 'x'
typeof(c)      # Char
Int('x')       # 120
Char(120)      # 'x'
isvalid(Char, 0x110000) # false
```
**2. Menulis string dan tanda kutip ganda**
```julia
str = "Hello, world.\n"
kutip = """Contains "quote" characters"""
panjang = "This is a long \
line"
```
**3. Indexing dasar (`begin`, `end`, dan rentang)**
```julia
str = "Hello, world.\n"
str[begin]   # 'H' (Char)
str[6]       # ',' (Char)
str[6:6]     # "," (String)
str[4:9]     # "lo, wo"
str[end-1]   # '.'
```
**4. Menggunakan `SubString` dan `@views`**
```julia
str = "long string"
substr = SubString(str, 1, 4) # "long"
typeof(substr)                # SubString{String}
@views typeof(str[1:4])       # SubString{String}
```
**5. Unicode dan kesalahan indeks byte UTF-8**
```julia
s = "\u2200 x \u2203 y" # "∀ x ∃ y"
s[1] # '∀'
# s[2] -> ERROR: StringIndexError: invalid index [2]
s[4] # ' '
```

## Security dan Privacy
Karena Julia memisahkan pengodean byte UTF-8 dan gagal secara eksplisit (`StringIndexError`) saat menemui indeks yang tidak valid, hal ini membantu mencegah hasil teks rusak (*silent corruption*) saat memproses input Unicode. Untuk validasi *code point* dari input angka eksternal, gunakan `isvalid()`.

## Technical Summary
String di Julia bersifat *immutable*, berbasis UTF-8, memiliki tipe `Char` terpisah, menggunakan indeks berbasis 1 pada level byte (*code unit*), dan mendukung *view* efisien melalui `SubString`.

## Specification
Mengikuti standar Unicode (rentang *code point* valid saat ini: `U+0000`–`U+D7FF` dan `U+E000`–`U+10FFFF`) dengan pengodean UTF-8.

## Compatibility
Dokumentasi resmi Julia v1.x (tersedia di berbagai platform seperti Linux, macOS, Windows, dan FreeBSD). Mendukung escape sequence gaya C (`\n`, `\t`, `\0`) serta escape Unicode (`\u`, `\U`).

## Referensi
Julia Documentation, *Strings*: https://docs.julialang.org/en/v1/manual/strings/