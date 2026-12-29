---
date: 2026-12-24T09:00:00+07:00
title: "Julia Base Filesystem"
group: "Julia"
sorts: 11
terms: "programing"
owner: Sarah Nabila Ramadhanti
description: "Documentation for Julia Base Filesystem covering path manipulation, directory traversal, file I/O, permissions, links, temporary files, and metadata inspection."
---

## General
Modul `Base.Filesystem` pada Julia menyediakan fungsi dan metode standar untuk berinteraksi dengan sistem berkas, mencakup manipulasi *path*, navigasi direktori, baca/tulis berkas, pengelolaan *link* dan izin akses, berkas sementara, serta pemeriksaan metadata (Julia v1.13.5)[cite: 63].

## Attribute
Berikut adalah fungsi, metode, tipe, dan argumen utama yang terdokumentasi pada halaman Julia Base Filesystem:
* **Navigasi & Direktori**: `pwd()`, `cd()`, `readdir(dir; join, sort)`, `walkdir(dir; topdown, follow_symlinks, onerror)`, `mkdir(path; mode)`, `mkpath(path; mode)`, `homedir()`, `tempdir()`
* **Operasi Berkas & Link**: `read()`, `write()`, `cp(src, dst; force, follow_symlinks)`, `mv(src, dst; force)`, `rename(oldpath, newpath)`, `rm(path; force, recursive)`, `touch()`, `hardlink()`, `symlink(target, link; dir_target)`, `readlink()`, `download()`
* **Manipulasi Path**: `joinpath()`, `abspath()`, `normpath()`, `realpath()`, `relpath()`, `expanduser()`, `contractuser()`, `dirname()`, `basename()`, `splitext()`, `splitpath()`, `splitdir()`, `splitdrive()`, `samefile()`
* **Metadata, Tipe & Izin**: `stat()`, `lstat()`, `diskstat()`, `ctime()`, `mtime()`, `filemode()`, `filesize()`, `chmod(path, mode; recursive)`, `chown(path, owner, group)`, `uperm()`, `gperm()`, `operm()`, `isdir()`, `isfile()`, `ispath()`, `isdirpath()`, `isabspath()`, `Base.Libc.RawFD`
* **Berkas Sementara**: `tempname(parent, cleanup, suffix)`, `mktemp(parent, cleanup)`[cite: 63]

## Example
Berikut adalah 5 contoh kode yang diambil dari dokumentasi Julia Base Filesystem:

### code snipet 1
Memecah *path* berkas menjadi komponen-komponennya menggunakan `splitpath()` serta menggabungkan dan menormalkan *path* menggunakan `joinpath()` dan `normpath()`[cite: 63].

splitpath("/home/myuser/example.jl")
joinpath("/home/myuser", "example.jl")
normpath("/home/myuser/../example.jl")

### code snipet 2
Memeriksa direktori kerja aktif, berpindah direktori, dan membaca isi direktori dengan `pwd()`, `cd()`, serta `readdir()`[cite: 63].

pwd()
cd("/home/JuliaUser/Projects/julia")
readdir("base", join=true)

### code snipet 3
Membuat struktur direktori, menelusuri pohon direktori dengan `walkdir()`, dan menghapusnya secara rekursif dengan `rm()`[cite: 63].

mkpath("my/test/dir")
for (path, dirs, files) in walkdir(".")
  println("Directories in $path")
end
rm("my", recursive=true)

### code snipet 4
Memindahkan berkas, menangani konflik tujuan dengan `force=true`, serta memperbarui *timestamp* menggunakan `mv()` dan `touch()`[cite: 63].

write("hello.txt", "world")
mv("hello.txt", "goodbye.txt")
mv("hello.txt", "goodbye.txt", force=true)
touch("my_little_file")

### code snipet 5
Memeriksa jenis entitas sistem berkas (`isdir()`, `isfile()`) serta mengecek izin pemilik dengan bitmask pada `uperm()`[cite: 63].

isdir(homedir())
isfile("test_file.txt")
has_read_permission(path) = uperm(path) & 0b00000100 != 0

## Security and Privacy
Fungsi seperti `tempname()` dapat menimbulkan celah keamanan *race condition* bila proses lain membuat berkas dengan nama yang sama sebelum dibuka, sehingga disarankan menggunakan `mktemp()` atau membuka berkas dengan flag eksklusif seperti `JL_O_EXCL`[cite: 63]. Operasi destruktif seperti `rm(..., recursive=true)`, `cp(..., force=true)`, dan `mv(..., force=true)` dapat menghapus data atau direktori secara permanen, sementara `symlink()`, `chmod()`, dan `chown()` bergantung pada dukungan ACL/izin sistem operasi serta kebijakan keamanan host[cite: 63].

## Technical Summary
Banyak fungsi *path* pada `Base.Filesystem` beroperasi secara komputasi (misalnya `relpath()` dan `normpath()`), sedangkan fungsi inspeksi dan mutasi berinteraksi langsung dengan *syscall* OS serta mengembalikan tipe seperti `Vector{String}`, `Bool`, `Float64` (timestamp Unix), atau struktur `stat`[cite: 63]. Perilaku *symlink*, *junction point*, *drive letter*, dan *case-insensitivity* memiliki perbedaan khusus pada Windows dibandingkan sistem Unix[cite: 63].

## Spesifications
* **Bahasa & Modul**: Julia (`Base.Filesystem`, dokumentasi v1.13.5)
* **Catatan Versi Penting**: `splitpath` (Julia 1.1+), `mktemp` `cleanup` (Julia 1.3+), `readdir` `join`/`sort` & `tempname` `parent`/`cleanup` (Julia 1.4+), `symlink` `dir_target` & ACL Windows (Julia 1.6+), `hardlink` & `diskstat` (Julia 1.8+), `walkdir` default `pwd()` & `tempname` `suffix` & `rename` publik (Julia 1.12+)
* **Catatan Depresiasi**: `Base.download` telah *deprecated* sejak Julia 1.6 (gunakan `Downloads.download`)[cite: 63]

## Compability
Berikut adalah kompatibilitas fungsi `Base.Filesystem` dengan lingkungan dan teknologi terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Unix / Linux / macOS Filesystem | Kompatibel | Mendukung penuh *symlink*, `expanduser()`, `contractuser()`, dan `chmod()`/`chown()` |
| Windows Filesystem | Kompatibel Bersyarat | Memiliki aturan khusus untuk *drive letter*, *junction points*, ACL, dan pembatasan OS lama (misalnya *soft symlink* pada Windows XP) |
| Julia Runtime (v1.13.5) | Kompatibel | Mendukung seluruh API yang terdokumentasi beserta opsi kata kunci terbaru |
| `Base.download` Legacy Call | Deprecated | Disarankan beralih ke `Downloads.download` sejak Julia 1.6[cite: 63] |

## Reference
- Julia Documentation. (n.d.). Filesystem. The Julia Language. https://docs.julialang.org/en/v1/base/file/
- Julia Documentation. (n.d.). I/O and network. The Julia Language. https://docs.julialang.org/en/v1/base/io-network/
  
