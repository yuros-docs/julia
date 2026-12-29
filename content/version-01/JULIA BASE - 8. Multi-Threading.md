---
date: 2026-12-28T14:20:00+07:00
title: "Julia Multi-Threading"
group: "Julia"
sorts: 1
terms: "programming"
owner: "Firsya Faridah" 
description: "An overview of multi-threading tools in Julia, including tasks, atomics, and locks."
---

## General

Multi-threading membuat beberapa pekerjaan berjalan bersamaan pada lebih dari satu thread. Julia dijalankan dengan banyak thread lewat opsi `--threads`, misalnya `julia --threads 4`.

Alat utamanya:

- **Menjalankan paralel:** `Threads.@threads` membagi iterasi loop dan menunggu semuanya selesai. `Threads.@spawn` membuat task yang dijalankan pada thread yang tersedia. `Threads.foreach` memproses isi `Channel`.
- **Informasi thread:** `Threads.threadid()`, `Threads.nthreads()`, dan `Threads.threadpool()`. Pool yang umum adalah `:default` dan `:interactive`.
- **Operasi atomik:** `@atomic`, `@atomicswap`, `@atomicreplace`, dan `@atomiconce` mengubah data bersama dengan aman. `Threads.Atomic` sudah ditandai usang (*deprecated*).
- **Sinkronisasi tingkat rendah:** `SpinLock` dan `PaddedSpinLock`. Untuk kebutuhan umum, `ReentrantLock` lebih disarankan.
- **Fitur eksperimental:** `@threadcall` untuk fungsi C yang memblokir, serta pengukuran waktu task.

Hal yang perlu diperhatikan: jangan mengandalkan `threadid()` sebagai indeks data, karena sebuah task bisa berpindah thread.

## Attribute

- Modul: `Base.Threads`
- Penjadwal `@threads`: `:dynamic` (bawaan), `:greedy`, `:static`
- Tingkat materi: lanjutan

## Example

### Code snippet 1: Loop paralel

```julia
hasil = zeros(Int, 5)
Threads.@threads for i in 1:5
    hasil[i] = i^2
end
println(hasil)
```

Hasil: `[1, 4, 9, 16, 25]`.

### Code snippet 2: Membuat task

```julia
t = Threads.@spawn sum(1:100)
println(fetch(t))
```

Hasil: `5050`.

### Code snippet 3: Mengecek jumlah thread

```julia
println(Threads.nthreads())
```

Hasil: jumlah thread di pool `:default`.

### Code snippet 4: Penghitung atomik

```julia
mutable struct Penghitung
    @atomic nilai::Int
end

p = Penghitung(0)
Threads.@threads for i in 1:1000
    @atomic p.nilai += 1
end
println(@atomic p.nilai)
```

Hasil: `1000`.

### Code snippet 5: Memakai lock

```julia
kunci = ReentrantLock()
daftar = Int[]
Threads.@threads for i in 1:10
    lock(kunci) do
        push!(daftar, i)
    end
end
println(sort(daftar))
```

Hasil: angka 1 sampai 10 secara berurutan.

## Security and Privacy

Akses bersama tanpa pengaman menimbulkan *data race*, sehingga hasil bisa salah. Lindungi data bersama dengan lock atau operasi atomik.

## Technical Summary

- Urutan iterasi pada thread tidak dijamin.
- Lock harus dilepas pada iterasi yang sama.
- `@spawn` mengembalikan task, hasilnya diambil dengan `fetch()`.

## Spesifications

- `@spawn` tersedia sejak Julia 1.3.
- `@atomic` sejak Julia 1.7.
- `:greedy` sejak Julia 1.11.
- `SpinLock` dalam daftar ini ditandai sejak Julia 1.13.

## Compability

| Fitur | Versi Julia minimum | Dipakai di contoh |
|---|---|---|
| `Threads.@spawn` | 1.3 | Code snippet 2 |
| `@atomic` | 1.7 | Code snippet 4 |
| Penjadwal `:greedy` | 1.11 | Tidak dipakai |
| `SpinLock` dan `PaddedSpinLock` | 1.13 | Tidak dipakai |


## Reference

- The Julia Language. (n.d.). *Multi-threading*. https://docs.julialang.org/en/v1/base/multi-threading/
