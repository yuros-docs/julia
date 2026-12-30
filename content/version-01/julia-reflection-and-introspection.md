---
date: 2026-12-30T20:42:00+07:00
title: "reflection and introspection"
group: "julia"
sorts: 233
terms: "programing"
owner: muhammad hafidz rahman hakim 
description: "penjelasan mengenai reflection dan introspection dalam bahasa pemrograman julia, termasuk pemeriksaan modul, tipe data, field, metode fungsi, serta representasi kode."
---

## general

**reflection and introspection** merupakan kemampuan sebuah program untuk memeriksa informasi mengenai dirinya sendiri ketika program sedang berjalan (*runtime*). Dalam bahasa pemrograman julia, kemampuan ini dapat digunakan untuk mengetahui nama yang tersedia di dalam modul, memeriksa struktur tipe data, melihat hubungan antar tipe, menemukan metode suatu fungsi, serta memahami bagaimana kode diterjemahkan dan dijalankan.

**introspection** berfokus pada proses memperoleh informasi tentang elemen program, misalnya tipe data, properti, field, dan metode yang tersedia. Sementara itu, **reflection** merupakan konsep yang lebih luas, yaitu kemampuan program untuk memeriksa dan dalam konteks tertentu berinteraksi dengan struktur atau representasi dirinya sendiri.

Fitur ini bermanfaat ketika melakukan proses debugging, membangun alat bantu pengembangan, mempelajari perilaku program, serta memahami cara kerja internal kode. Julia menyediakan beberapa fungsi untuk melakukan pemeriksaan tersebut melalui modul `Base` dan `InteractiveUtils`.

## attribute

bagian ini menjelaskan fungsi dan fasilitas penting yang digunakan untuk melakukan reflection dan introspection di julia.

### 1. pemeriksaan nama modul dengan `names()`

fungsi `names()` digunakan untuk memperoleh daftar nama yang tersedia di dalam suatu modul. Hasilnya berupa kumpulan simbol (`Symbol`) yang mewakili nama-nama tersebut.

- `names(modul)` menampilkan nama publik yang tersedia pada modul.
- `names(modul, all=true)` menampilkan seluruh binding yang ada, termasuk nama yang bukan publik.

Fitur ini berguna untuk mengetahui fungsi, tipe, dan objek apa saja yang disediakan oleh suatu modul.

### 2. pemeriksaan field dengan `fieldnames()`

fungsi `fieldnames()` digunakan untuk mengetahui nama-nama field yang dimiliki suatu tipe data. Hasilnya berupa tuple berisi simbol nama field.

Fungsi ini membantu pengembang memahami susunan sebuah struktur tanpa harus memeriksa setiap bagian definisinya secara manual.

### 3. pemeriksaan tipe dengan `typeof()`

fungsi `typeof()` digunakan untuk mengetahui tipe dari suatu nilai atau objek. Informasi ini dapat membantu memastikan jenis data yang sedang diproses oleh program.

contohnya, nilai `25` memiliki tipe `Int64` pada sistem yang menggunakan tipe integer tersebut.

### 4. pemeriksaan hubungan tipe dengan `subtypes()`

fungsi `subtypes()` digunakan untuk menampilkan subtipe langsung dari suatu tipe abstrak atau tipe data tertentu. Fungsi ini tersedia melalui modul `InteractiveUtils`.

hasilnya dapat membantu memahami hubungan pewarisan tipe dalam struktur tipe julia. Untuk melihat tingkatan subtipe yang lebih dalam, pemeriksaan dapat dilakukan secara berulang.

### 5. pemeriksaan metode fungsi dengan `methods()`

fungsi `methods()` digunakan untuk menampilkan metode-metode yang dimiliki oleh suatu fungsi generik. Dalam julia, satu fungsi dapat memiliki beberapa metode yang menerima tipe argumen berbeda.

selain itu, `methodswith()` dapat digunakan untuk mencari metode yang menerima tipe tertentu sebagai argumen.

### 6. pemeriksaan representasi kode

julia menyediakan sejumlah fasilitas untuk melihat bagaimana kode diproses oleh sistem.

- `macroexpand()` memperlihatkan hasil pengembangan atau perluasan sebuah macro.
- `dump()` menampilkan informasi struktur objek secara lebih terperinci.
- `Meta.lower()` memperlihatkan bentuk kode setelah proses lowering.
- `code_lowered()` menampilkan representasi kode yang telah diturunkan untuk metode tertentu.
- `code_typed()` menampilkan representasi kode beserta informasi tipe hasil inferensi.
- `code_warntype()` membantu mengidentifikasi bagian kode yang memiliki informasi tipe kurang pasti.
- `code_llvm()` menampilkan representasi perantara dalam bentuk LLVM.
- `code_native()` menampilkan instruksi kode mesin yang dihasilkan.

fasilitas tersebut sangat berguna untuk memahami proses kerja internal julia dan membantu analisis performa program.

## example

contoh berikut menggunakan skenario sederhana yang berbeda dari contoh pada dokumentasi. setiap potongan kode dapat dijalankan secara terpisah di julia.

### code snipet 1 — melihat tipe suatu nilai

```julia
nama = "Nadia"
umur = 20
aktif = true

println(typeof(nama))
println(typeof(umur))
println(typeof(aktif))
```

**penjelasan:** program menggunakan `typeof()` untuk mengetahui tipe dari tiga variabel. hasilnya menunjukkan tipe data string, integer, dan boolean sesuai nilai yang diberikan.

### code snipet 2 — melihat field dalam struktur

```julia
struct Buku
    judul::String
    halaman::Int
    tersedia::Bool
end

println(fieldnames(Buku))
```

**penjelasan:** struktur `Buku` memiliki tiga field, yaitu `judul`, `halaman`, dan `tersedia`. fungsi `fieldnames()` menampilkan seluruh nama field tersebut.

### code snipet 3 — memeriksa nama dalam modul

```julia
using Statistics

daftar_nama = names(Statistics)

println(daftar_nama)
```

**penjelasan:** program memuat modul `Statistics`, kemudian menggunakan `names()` untuk mendapatkan daftar nama publik yang tersedia di dalam modul tersebut.

### code snipet 4 — melihat metode suatu fungsi

```julia
function sapa(nama::String)
    return "halo, " * nama
end

function sapa(jumlah::Int)
    return "jumlah pengguna: " * string(jumlah)
end

println(methods(sapa))
```

**penjelasan:** fungsi `sapa()` memiliki dua metode dengan tipe argumen berbeda. `methods()` digunakan untuk melihat daftar metode yang terdaftar pada fungsi tersebut. julia memilih metode berdasarkan tipe argumen yang diberikan.

### code snipet 5 — memeriksa subtipe

```julia
using InteractiveUtils

abstract type Kendaraan end

struct Mobil <: Kendaraan end
struct Motor <: Kendaraan end

println(subtypes(Kendaraan))
```

**penjelasan:** `Kendaraan` merupakan tipe abstrak yang memiliki dua subtipe langsung, yaitu `Mobil` dan `Motor`. fungsi `subtypes()` digunakan untuk melihat daftar subtipe tersebut.

## security and privacy

reflection dan introspection merupakan fasilitas untuk memeriksa informasi program. Keduanya bukan mekanisme keamanan yang secara otomatis melindungi aplikasi atau data.

beberapa hal yang perlu diperhatikan:

- hindari menampilkan informasi internal yang sensitif ke log atau keluaran yang dapat diakses pengguna.
- jangan mengekspos struktur internal aplikasi, konfigurasi rahasia, atau informasi kredensial melalui fasilitas debugging.
- batasi penggunaan evaluasi kode dinamis, seperti `eval()`, terhadap masukan yang tidak tepercaya.
- gunakan fasilitas pemeriksaan kode sesuai kebutuhan karena informasi representasi internal dapat berubah mengikuti versi julia.
- ketika membuat alat debugging atau introspection, pastikan hasil pemeriksaan tidak membocorkan data pribadi maupun informasi sistem.

## technical summary

| aspek | keterangan |
|---|---|
| bahasa pemrograman | julia |
| konsep utama | reflection dan introspection |
| waktu pemeriksaan | runtime dan analisis representasi kode |
| informasi modul | nama dan binding dalam modul |
| informasi tipe | nama tipe, field, dan hubungan subtipe |
| informasi fungsi | daftar metode dan metode berdasarkan tipe |
| pemeriksaan kode | macro expansion, lowering, typed code, llvm, dan native code |
| modul terkait | `Base` dan `InteractiveUtils` |
| kegunaan | debugging, analisis kode, pengembangan alat bantu, dan pemahaman struktur program |

## specifications

- `names()` digunakan untuk mendapatkan nama binding dalam sebuah modul.
- `fieldnames()` menghasilkan tuple yang berisi nama field dari suatu tipe data.
- `typeof()` mengembalikan tipe dari nilai atau objek.
- `subtypes()` menampilkan subtipe langsung dari suatu tipe dan tersedia melalui `InteractiveUtils`.
- `methods()` menampilkan metode yang terdaftar pada fungsi generik.
- `methodswith()` mencari metode yang menerima tipe tertentu.
- `macroexpand()` memperlihatkan hasil perluasan macro.
- `dump()` menampilkan struktur objek secara mendalam.
- `Meta.lower()` menghasilkan bentuk kode setelah proses lowering.
- `code_lowered()`, `code_typed()`, `code_warntype()`, `code_llvm()`, dan `code_native()` menyediakan tingkatan representasi kode yang berbeda untuk pemeriksaan lebih lanjut.

## compability

fasilitas reflection dan introspection merupakan bagian dari ekosistem julia. beberapa fungsi tersedia langsung melalui `Base`, sedangkan fasilitas analisis yang lebih khusus perlu diakses melalui `InteractiveUtils`.

| fungsi atau fasilitas | modul | kegunaan |
|---|---|---|
| `names()` | `Base` | melihat nama binding dalam modul |
| `fieldnames()` | `Base` | melihat nama field suatu tipe |
| `typeof()` | `Base` | mengetahui tipe suatu nilai |
| `subtypes()` | `InteractiveUtils` | melihat subtipe langsung |
| `methods()` | `Base` | melihat metode suatu fungsi |
| `methodswith()` | `InteractiveUtils` | mencari metode berdasarkan tipe argumen |
| `macroexpand()` | `Base` | memeriksa hasil perluasan macro |
| `dump()` | `Base` | melihat detail struktur objek |
| `Meta.lower()` | `Base.Meta` | melihat bentuk kode setelah lowering |
| `code_lowered()` | `InteractiveUtils` | memeriksa representasi kode hasil lowering |
| `code_typed()` | `InteractiveUtils` | melihat kode beserta informasi tipe |
| `code_warntype()` | `InteractiveUtils` | membantu menganalisis ketidakpastian tipe |
| `code_llvm()` | `InteractiveUtils` | melihat representasi perantara LLVM |
| `code_native()` | `InteractiveUtils` | melihat instruksi kode mesin |

fasilitas pada tabel dapat digunakan melalui lingkungan julia yang sesuai. untuk fungsi dalam `InteractiveUtils`, gunakan perintah `using InteractiveUtils` sebelum memanggilnya. ketersediaan detail keluaran dapat bergantung pada versi julia dan lingkungan eksekusi.

## reference

Julia Contributors. (n.d.). *Reflection and introspection*. The Julia Language Documentation. https://docs.julialang.org/en/v1/base/reflection/
