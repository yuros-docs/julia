---
date: 2026-12-28T12:00:00+07:00
title: "Julia Base Constants"
group: "Julia"
sorts: 10
terms: "programing"
owner: "Davina Shafa Malika"
description: "Built-in constants in Julia Base for program and system information"
---

## General

Halaman **Constants** pada dokumentasi Julia berisi konstanta bawaan yang menyimpan nilai khusus serta informasi tentang program dan sistem.

### Nilai Khusus
- `nothing`: satu-satunya nilai bertipe `Nothing`, menandakan tidak ada nilai. Bisa diperiksa dengan `isnothing()`.
- `C_NULL`: pointer null untuk pemanggilan kode C.

### Informasi Program dan Julia
- `PROGRAM_FILE`: nama skrip yang dijalankan.
- `ARGS`: argumen dari command line, berupa array teks.
- `VERSION`: versi Julia yang dipakai.
- `DEPOT_PATH`: lokasi penyimpanan package dan data Julia.
- `LOAD_PATH`: lingkungan yang dicari saat `using` atau `import`.

### Informasi Sistem
- `Sys.BINDIR`: folder tempat program `julia` berada.
- `Sys.CPU_THREADS`: jumlah inti CPU logis. `Sys.EFFECTIVE_CPU_THREADS` memperhitungkan batasan yang berlaku pada proses.
- `Sys.WORD_SIZE`: ukuran word mesin dalam bit.
- `Sys.KERNEL`, `Sys.ARCH`, `Sys.MACHINE`: jenis kernel, arsitektur, dan identitas build.

Halaman tersebut juga merujuk ke `stdin`, `stdout`, `stderr`, `ENV`, dan `ENDIAN_BOM`.

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Constants |
| Bahasa | Julia |
| Tingkat | Menengah |
| Prasyarat | Dasar variabel dan tipe data Julia |
| Jalur materi | JULIA BASE → 10. Constants |

## Example

###  code snipet 1: Memeriksa nothing
```julia
hasil = findfirst(==(5), [1, 2, 3])
println(isnothing(hasil))   # true
```

###  code snipet 2: Memeriksa Versi
```julia
if VERSION >= v"1.6"
    println("Versi didukung")
else
    println("Perbarui Julia")
end
```

###  code snipet 3: Membaca Argumen
```julia
# jalankan: julia sapa.jl Rina
nama = isempty(ARGS) ? "Tamu" : ARGS[1]
println("Halo, $nama")
```

###  code snipet 4: Informasi Komputer
```julia
println("Thread CPU: ", Sys.CPU_THREADS)
println("Word size: ", Sys.WORD_SIZE, " bit")
```

###  code snipet 5: Sistem dan Nama Skrip
```julia
println("Kernel: ", Sys.KERNEL)
println("Arsitektur: ", Sys.ARCH)
println("Skrip: ", PROGRAM_FILE)
```

## Security and Privacy

- Informasi seperti `DEPOT_PATH` atau `ENV` bisa memuat nama pengguna atau data rahasia, jadi jangan dibagikan sembarangan lewat log.
- Periksa isi `ARGS` sebelum dipakai karena berasal dari pengguna.

## Technical Summary

- Nilai konstanta sistem berbeda-beda tergantung komputer dan versi Julia.

## Spesifications

- Bahasa: Julia
- Modul: `Core` dan `Base`

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Windows, Linux, macOS | Ya | Nilai `Sys` menyesuaikan sistem |
| REPL | Ya | Nilai `nothing` tidak ditampilkan |
| Kode C | Ya | Menggunakan `C_NULL` |

## Reference

- The Julia Project. (n.d.). *Constants*. The Julia language. Retrieved December 28, 2026, from https://docs.julialang.org/en/v1/base/constants/
