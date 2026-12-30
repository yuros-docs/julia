---
date: 2026-12-29T10:45:00+07:00
title: "Julia Reflection and Introspection"
group: "julia"
sorts: 16
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Penjelasan tentang reflection dan introspection di Julia untuk memeriksa informasi modul, tipe data, field, subtype, metode fungsi, serta representasi kode saat program berjalan."
---

## General

**Reflection and introspection** merupakan kemampuan Julia untuk memeriksa informasi mengenai program ketika program sedang berjalan (*runtime*). Melalui fitur ini, programmer dapat mengetahui struktur modul, nama field pada suatu tipe data, hubungan antar-subtipe, metode yang dimiliki fungsi, serta bentuk internal dari ekspresi atau kode.

Kemampuan ini berguna untuk memahami cara kerja program, membuat alat bantu pengembangan, melakukan debugging, dan mempelajari bagaimana Julia memproses kode. Julia menyediakan sejumlah fungsi untuk melakukan pemeriksaan tersebut, misalnya `names()`, `fieldnames()`, `subtypes()`, dan `methods()`.

Introspection berfokus pada pengamatan informasi yang tersedia saat runtime. Reflection memiliki cakupan lebih luas, termasuk kemampuan menggunakan informasi program tersebut dalam operasi yang dilakukan oleh program. Pada materi Julia ini, keduanya dibahas melalui fasilitas pemeriksaan runtime dan representasi kode.

## Attribute

| Fitur/Fungsi | Kegunaan |
|---|---|
| `names(module)` | Menampilkan nama-nama publik yang tersedia pada sebuah modul. |
| `names(module, all=true)` | Menampilkan seluruh binding dalam modul, termasuk yang tidak berstatus publik. |
| `fieldnames(Type)` | Mengambil nama field yang dimiliki suatu tipe data. |
| `Type.types` | Melihat informasi tipe dari field pada sebuah tipe data. |
| `typeof(value)` | Mengetahui tipe dari suatu nilai atau objek. |
| `subtypes(Type)` | Menampilkan subtipe langsung dari suatu tipe abstrak atau tipe data. Fungsi ini tersedia melalui `InteractiveUtils`. |
| `isbitstype(Type)` | Memeriksa apakah nilai dari tipe tersebut disimpan dalam bentuk bit yang sesuai dengan ketentuan penyimpanan tertentu. |
| `fieldoffset(Type, index)` | Mengetahui posisi offset suatu field dalam representasi data. |
| `methods(function)` | Menampilkan metode-metode yang dimiliki fungsi generik. |
| `methodswith(Type)` | Mencari metode yang menerima tipe tertentu. |
| `macroexpand(module, expression)` | Memperlihatkan hasil ekspansi sebuah macro. |
| `dump(value)` | Menampilkan struktur objek secara lebih rinci dan bertingkat. |
| `Meta.lower(module, expression)` | Menampilkan bentuk kode setelah tahap lowering, yaitu bentuk yang lebih mendasar sebelum diproses lebih lanjut. |
| `code_lowered()` dan `code_typed()` | Memeriksa bentuk kode hasil lowering dan bentuk kode yang telah dianalisis tipe-nya. |
| `code_llvm()` dan `code_native()` | Memeriksa representasi kode pada tingkat LLVM atau instruksi mesin. |

## Example

Contoh berikut menggunakan kasus sederhana yang berbeda-beda untuk memperlihatkan cara memanfaatkan fitur introspection Julia.

### code snipet 1

**Melihat nama field pada data produk**

```julia
struct Produk
    nama::String
    harga::Int
    stok::Int
end

println(fieldnames(Produk))
```

Contoh ini menampilkan nama seluruh field yang didefinisikan pada tipe `Produk`, yaitu `nama`, `harga`, dan `stok`.

### code snipet 2

**Memeriksa tipe sebuah nilai**

```julia
judul = "Belajar Julia"
jumlah_halaman = 120

println(typeof(judul))
println(typeof(jumlah_halaman))
```

Fungsi `typeof()` digunakan untuk mengetahui tipe data dari nilai yang disimpan dalam variabel. Hasilnya menunjukkan bahwa `judul` bertipe teks, sedangkan `jumlah_halaman` bertipe bilangan bulat.

### code snipet 3

**Menampilkan metode yang tersedia untuk fungsi**

```julia
function sapa(nama::String)
    return "Halo, " * nama
end

println(methods(sapa))
```

Fungsi `methods()` menampilkan metode yang terdaftar untuk fungsi `sapa`. Pemeriksaan ini membantu melihat bentuk pemanggilan fungsi yang tersedia.

### code snipet 4

**Melihat subtipe dari tipe abstrak**

```julia
using InteractiveUtils

println(subtypes(Integer))
```

Kode ini menampilkan subtipe langsung dari `Integer` yang tersedia pada lingkungan Julia. `subtypes()` berasal dari modul `InteractiveUtils`.

### code snipet 5

**Memeriksa struktur sebuah objek**

```julia
struct Buku
    judul::String
    tahun::Int
end

buku = Buku("Pemrograman Dasar", 2025)
dump(buku)
```

Fungsi `dump()` menampilkan isi dan struktur objek `buku` secara lebih terperinci, termasuk tipe serta nilai field yang dimilikinya.

## Security and Privacy

Fitur introspection dapat menampilkan informasi internal program, seperti nama variabel atau field, struktur objek, metode, dan detail implementasi. Informasi tersebut bermanfaat untuk debugging, tetapi perlu diperhatikan ketika program menangani data sensitif.

- Hindari menampilkan objek yang berisi kata sandi, token, kunci API, atau informasi pribadi ke log maupun keluaran debugging.
- Batasi penggunaan fungsi pemeriksaan internal pada lingkungan pengembangan jika hasilnya tidak diperlukan oleh pengguna aplikasi.
- Jangan menganggap nama field atau struktur internal sebagai mekanisme perlindungan data. Gunakan validasi, kontrol akses, dan pengelolaan rahasia yang sesuai.
- Berhati-hatilah saat memeriksa atau mengevaluasi ekspresi yang berasal dari sumber tidak tepercaya. Jangan menjalankan kode yang tidak dikenal hanya untuk melakukan inspeksi.
- Informasi representasi internal dapat berubah antarversi Julia; hindari menjadikannya sebagai dasar keamanan aplikasi.

## Technical Summary

Reflection and introspection di Julia menyediakan sarana untuk memeriksa komponen program ketika runtime berlangsung. Informasi yang dapat diperiksa meliputi:

1. **Modul dan binding:** `names()` digunakan untuk melihat nama yang tersedia di dalam modul.
2. **Tipe dan field:** `typeof()`, `fieldnames()`, dan properti tipe membantu mengidentifikasi struktur data.
3. **Hubungan tipe:** `subtypes()` digunakan untuk melihat subtipe langsung.
4. **Metode fungsi:** `methods()` dan `methodswith()` membantu memeriksa sistem multiple dispatch Julia.
5. **Struktur kode:** `macroexpand()`, `dump()`, dan `Meta.lower()` membantu memahami ekspansi macro serta perubahan kode ke bentuk yang lebih mendasar.
6. **Representasi hasil kompilasi:** `code_lowered()`, `code_typed()`, `code_llvm()`, dan `code_native()` dapat digunakan untuk memeriksa tahapan representasi kode.

Sebagian fasilitas, seperti `subtypes()` dan makro pemeriksaan kode, tersedia melalui `InteractiveUtils`. Untuk menggunakannya, modul tersebut perlu dimuat dengan `using InteractiveUtils`.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa pemrograman | Julia |
| Area fitur | Reflection and introspection |
| Waktu penggunaan | Saat program berjalan (*runtime*) dan saat memeriksa representasi kode |
| Tujuan | Memeriksa modul, tipe, field, subtype, metode, serta bentuk kode |
| Fungsi utama | `names()`, `fieldnames()`, `typeof()`, `subtypes()`, `methods()`, `dump()`, `Meta.lower()` |
| Modul tambahan | `InteractiveUtils` untuk sejumlah fasilitas inspeksi |
| Kebutuhan instalasi | Fitur dasar tersedia pada ekosistem Julia; beberapa fungsi memerlukan pemanggilan modul terkait |

## Compability

| Teknologi/Komponen | Kompatibilitas dan hubungan |
|---|---|
| Julia REPL | Dapat digunakan langsung untuk menjalankan perintah introspection dan melihat hasilnya secara interaktif. |
| Berkas Julia (`.jl`) | Perintah introspection dapat ditulis di dalam skrip dan dijalankan menggunakan Julia. |
| Modul `Base` | Menyediakan banyak fungsi pemeriksaan, seperti `names()`, `fieldnames()`, `typeof()`, dan `methods()`. |
| Modul `InteractiveUtils` | Menyediakan alat tambahan seperti `subtypes()` dan makro untuk memeriksa kode. |
| Sistem multiple dispatch | `methods()` dan `methodswith()` membantu memeriksa metode yang digunakan berdasarkan tipe argumen. |
| LLVM dan kode native | `code_llvm()` dan `code_native()` dapat memperlihatkan representasi kode pada tingkat yang lebih rendah. |

## Reference

- https://docs.julialang.org/en/v1/base/reflection/
