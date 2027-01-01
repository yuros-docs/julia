---
date: 2026-12-24T09:00:00+07:00
title: "Julia Manual Documentation"
group: "Julia"
sorts: 17
terms: "programming"
owner: "Labib Agus Priambodo"
description: "Guide to writing and accessing Julia's built-in docstrings using Markdown and the @doc macro."
---


## General
Julia menyediakan sistem dokumentasi bawaan yang memungkinkan pengembang paket maupun pengguna untuk mendokumentasikan fungsi, makro, tipe, dan objek lain secara langsung di dalam kode. Dokumentasi ditulis sebagai *docstring*, yaitu string yang diletakkan tepat sebelum objek yang didokumentasikan tanpa baris kosong atau komentar pemisah. Isi *docstring* ditafsirkan sebagai Markdown sehingga mendukung blok kode, daftar, dan persamaan matematika.

Dokumentasi dapat diakses melalui REPL atau IJulia dengan mengetik `?` diikuti nama objek (misalnya `?cos`, `?@time`, `?r""`). Mode bantuan standar (`?foo`) menampilkan bagian utama, sedangkan `??foo` menampilkan dokumentasi lengkap termasuk `# Extended help`. Lingkungan pengembangan modern juga menyediakan akses langsung:
- **VS Code**: menampilkan dokumentasi saat *hover* nama fungsi serta panel pencarian di *sidebar*.
- **Pluto**: menyediakan panel "Live Docs" di kanan bawah.
- **Juno**: menampilkan dokumentasi objek di bawah kursor dengan `Ctrl-J, Ctrl-D`.

Penulisan dokumentasi mengikuti konvensi berikut agar konsisten dan mudah dipindai:
- Tampilkan **signature fungsi** di bagian atas dengan indentasi empat spasi.
- Tulis ringkasan satu kalimat dalam bentuk **imperatif** dan akhiri dengan titik.
- Hindari pengulangan informasi yang sudah jelas dari *signature*.
- Cantumkan daftar argumen (`# Arguments`) hanya jika diperlukan.
- Tautkan fungsi terkait pada bagian `See also`.
- Sertakan contoh kode yang dapat diuji (`# Examples` dengan `jldoctest`).
- Pisahkan detail pengembang pada `# Implementation`.
- Jaga panjang baris maksimal 92 karakter dan letakkan `"""` pembuka/penutup pada baris tersendiri.

## Attribute
Sistem dokumentasi Julia memiliki beberapa atribut, fungsi, makro, dan konvensi internal berikut:

- **`@doc`**: Makro inti untuk mengaitkan *docstring* dengan objek target. Jika dipanggil dengan satu argumen dan diikuti ekspresi pada baris baru, parser otomatis menjadikan ekspresi tersebut argumen kedua.
- **`META`**: Kamus per-modul tempat metadata dokumentasi disimpan oleh `@doc`.
- **`Docs.hasdoc(module, name)::Bool`**: Mengembalikan `true` jika suatu nama memiliki *docstring* di modul tersebut.
- **`Docs.undocumented_names(module; all)`**: Mengembalikan daftar nama yang belum memiliki dokumentasi di dalam modul.
- **`Docs.getdoc`**: Fungsi yang dapat diperluas (*overload*) untuk tipe kustom guna menghasilkan dokumentasi dinamis berdasarkan nilai *field* pada sebuah *instance*.
- **`catdoc`**: Fungsi yang menggabungkan metadata dokumentasi dari beberapa *method* pada fungsi generik.
- **`@__doc__`**: Makro penanda untuk subekspresi yang harus didokumentasikan ketika sebuah makro menghasilkan blok berisi beberapa subekspresi.
- **`raw"..."`**: Makro string yang dipakai bersama `@doc` untuk menghindari pemrosesan interpolasi `$` dan *escape sequence* `\`.
- **`# Arguments`**, **`# Examples`**, **`# Implementation`**, **`# Extended help`**, **`See also`**: Header Markdown terstruktur yang direkomendasikan di dalam *docstring*.

## Example

### code snipet 1

````julia
"""
    hitung_luas_lingkaran(r::Real) -> Float64

Hitung luas lingkaran dengan jari-jari `r`.

# Arguments
- `r::Real`: jari-jari lingkaran, harus bernilai positif.

# Examples
```jldoctest
julia> hitung_luas_lingkaran(7)
153.93804002589985
```
"""
function hitung_luas_lingkaran(r::Real)::Float64
    return π * r^2
end
````

Output (di REPL):

```text
julia> ?hitung_luas_lingkaran
  hitung_luas_lingkaran(r::Real) -> Float64

  Hitung luas lingkaran dengan jari-jari r.

  Arguments
  – r::Real: jari-jari lingkaran, harus bernilai positif.

  Examples
  ≡≡≡≡≡≡≡≡

  julia> hitung_luas_lingkaran(7)
  153.93804002589985
```

### code snipet 2

```julia
"""
    Buku

Tipe yang merepresentasikan sebuah buku.

# Fields
- `judul::String`: judul buku.
- `penulis::String`: nama penulis buku.
- `tahun::Int`: tahun terbit buku.
"""
struct Buku
    "Judul buku"
    judul::String
    "Nama penulis"
    penulis::String
    "Tahun terbit"
    tahun::Int

    @doc "Konstruktor untuk membuat objek Buku baru."
    function Buku(judul::String, penulis::String, tahun::Int)
        return new(judul, penulis, tahun)
    end
end
```

Output (di REPL):

```text
julia> ?Buku
  Buku

  Tipe yang merepresentasikan sebuah buku.

  Fields
  – judul::String: judul buku.
  – penulis::String: nama penulis buku.
  – tahun::Int: tahun terbit buku.
```

### code snipet 3

```julia
struct Suhu
    nilai::Float64
    satuan::String
end

Docs.getdoc(s::Suhu) = "Suhu sebesar $(s.nilai) derajat $(s.satuan)."

suhu_ruang = Suhu(25.0, "Celsius")
suhu_oven = Suhu(180.0, "Celsius")

println("?suhu_ruang -> ", Docs.getdoc(suhu_ruang))
println("?suhu_oven  -> ", Docs.getdoc(suhu_oven))
```

Output:

```text
?suhu_ruang -> Suhu sebesar 25.0 derajat Celsius.
?suhu_oven  -> Suhu sebesar 180.0 derajat Celsius.
```

### code snipet 4

```julia
"""
    gabung(x, y)

Gabungkan dua nilai `x` dan `y`.
"""
function gabung(x, y)
    return string(x, y)
end

"""
    gabung(x::AbstractString, y::AbstractString)

Gabungkan dua string dengan menyisipkan spasi di antaranya.
"""
function gabung(x::AbstractString, y::AbstractString)
    return x * " " * y
end

println("Dokumentasi gabung:")
println(@doc gabung)
```

Output:

```text
Dokumentasi gabung:
  gabung(x, y)

  Gabungkan dua nilai x dan y.

  gabung(x::AbstractString, y::AbstractString)

  Gabungkan dua string dengan menyisipkan spasi di antaranya.
```

### code snipet 5

```julia
"""
    @ulang(n, expr)

Evaluasi ekspresi `expr` sebanyak `n` kali.
"""
macro ulang(n, expr)
    quote
        for _ in 1:$(esc(n))
            $(esc(expr))
        end
    end
end

"""
    ContohModul

Modul contoh yang berisi fungsi `sapa`.
"""
module ContohModul
export sapa

"""
    sapa(nama::String)

Kembalikan string sapaan untuk `nama`.
"""
sapa(nama::String) = "Halo, $nama!"
end

println("Dokumentasi @ulang: ", @doc @ulang)
println("Dokumentasi ContohModul: ", @doc ContohModul)
```

Output:

```text
Dokumentasi @ulang: 
  @ulang(n, expr)

  Evaluasi ekspresi expr sebanyak n kali.
Dokumentasi ContohModul: 
  ContohModul

  Modul contoh yang berisi fungsi sapa.
```

## Security and Privacy
- **Evaluasi *Docstring* Modul**: *Docstring* yang diletakkan di dalam modul dievaluasi di dalam *scope* modul tersebut sehingga dapat mengakses simbol internal maupun konstanta. Pastikan tidak mengekspos data sensitif atau kredensial melalui interpolasi `$` di dalam *docstring* modul.
- ***Doctest* dan Eksekusi Kode**: *Doctest* dijalankan oleh `Documenter.jl` saat proses *build*. Hindari menjalankan operasi berisiko (seperti penghapusan berkas, permintaan jaringan, atau penulisan database) di dalam blok `jldoctest`.
- **Reproduksibilitas dan Kebocoran Informasi**: Fungsi RNG seperti `rand` dapat menghasilkan output berbeda antar sesi, dan perbedaan *word size* / arsitektur sistem operasi (32-bit/64-bit, yang memengaruhi `Int32`/`Int64`) atau pemisah *path* (`/` atau `\`) dapat memengaruhi hasil *doctest*. Untuk menutupi *stacktrace* yang memuat referensi baris internal saat terjadi *exception*, gunakan penanda `[...]`.
- **Pemisahan Detail Implementasi**: Informasi internal pengembang sebaiknya diletakkan pada bagian `# Implementation` atau `# Extended help` agar tidak langsung tampil pada mode bantuan dasar (`?foo`).

## Technical Summary
- **Mekanisme Parser `@doc`**: Parser memperlakukan `@doc` secara khusus; jika terdapat satu argumen dan satu baris baru diikuti ekspresi lain, ekspresi tersebut dijadikan argumen kedua. Hal ini memungkinkan `raw"""..."""` digunakan sebagai *docstring*.
- **Penyimpanan Metadata**: `@doc` menyimpan pasangan kunci-nilai dalam kamus per-modul `META` (menggunakan `Binding` untuk menyimpan referensi `Symbol` tanpa menyimpan nilainya secara langsung).
- **Penggabungan Dokumentasi**: Saat mengambil dokumentasi fungsi generik, metadata tiap *method* digabungkan menggunakan `catdoc`.
- **Blok Non-Toplevel**: Dokumentasi pada `begin`, `if`, `for`, `let`, dan konstruktor dalam harus ditambahkan melalui `@doc`. Dokumentasi tetap tersimpan meskipun variabel keluar dari *scope* blok.
- **Makro Penghasil Kode**: Hanya makro yang menghasilkan satu ekspresi yang otomatis mendukung *docstring*. Makro yang mengembalikan blok multi-ekspresi harus menandai subekspresi target dengan `@__doc__`.
- **Alias `const`**: Jangan mendokumentasikan alias `const` (misalnya `const alias = f`); dokumentasikan definisi aslinya agar pencarian `?` mengembalikan *docstring* yang tepat.
- **Format Markdown**: Didukung oleh pustaka standar `Markdown`. Identifier kode memakai *backtick* tunggal, persamaan LaTeX memakai *backtick* ganda dengan karakter Unicode.
- **Dokumentasi Dinamis**: `Docs.getdoc(instance)` memungkinkan pengembalian teks dokumentasi yang bergantung pada nilai *field* *instance*.

## Specifications
- **Bahasa dan Ekosistem**: Julia (The Julia Language).
- **Pustaka Standar Terkait**:
  - `Markdown`: Menyediakan dukungan sintaks Markdown untuk *docstring*.
  - `REPL`: Wajib dimuat pada Julia 1.11+ untuk mengambil dokumentasi melalui makro `@doc`.
  - `Random`: Direkomendasikan membuat objek RNG ber-*seed* eksplisit jika ingin menampilkan contoh acak dalam *doctest*.
- **Alat Pengujian Dokumentasi**: `Documenter.jl` untuk menjalankan `jldoctest` (perintah `make -C doc doctest=true`).
- **Batasan Gaya Penulisan**:
  - Indentasi *signature* fungsi: 4 spasi.
  - Panjang baris maksimal: 92 karakter.
  - Simbol pembatas `"""` harus berdiri sendiri di baris terpisah.
- **Versi Kompatibilitas**: Julia 1.11+ (perubahan persyaratan pemuatan `REPL` *stdlib* untuk `@doc`).

## Compatibility

| Lingkungan / Teknologi | Cara Akses / Dukungan Dokumentasi | Catatan Kompatibilitas |
|---|---|---|
| REPL / Terminal | `?nama` dan `??nama` | Bawaan Julia; `??` menampilkan `# Extended help`. |
| IJulia (Jupyter) | `?nama` di sel *notebook* | Mendukung mode bantuan standar. |
| VS Code (Julia Extension) | *Hover* nama fungsi & panel *sidebar* | Pencarian dokumentasi interaktif. |
| Pluto.jl | Panel "Live Docs" (kanan bawah) | Reaktif terhadap sel *notebook*. |
| Juno / Atom | `Ctrl-J, Ctrl-D` | Menampilkan dokumentasi objek di bawah kursor. |
| Documenter.jl | Blok ```` ```jldoctest ```` dan *build doc* | Menjalankan pengujian *doctest* otomatis. |
| Markdown Stdlib | Sintaks Markdown di *docstring* | Format bawaan; dapat diganti makro string lain via `@doc`. |
| *Word size* / Arsitektur OS (32-bit vs 64-bit, Windows vs Unix) | Memengaruhi output `Int32`/`Int64` dan *path* `/` vs `\` | Dapat memengaruhi reproduksibilitas *doctest*. |
| `baremodule` | Tidak otomatis mengimpor `@doc` | Harus `import Base: @doc` secara manual jika tidak mendokumentasikan di atas modul. |

## Reference

- JuliaLang. (n.d.). *Documentation*. The Julia Language GitHub Repository. https://github.com/JuliaLang/julia/blob/master/doc/src/manual/documentation.md
