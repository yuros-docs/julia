---
date: 2026-12-27T01:54:00+07:00
title: "Julia Scoped Values"
group: "julia"
sorts: 9
terms: "programming"
owner: "Aylaffaiqa"
description: "translation of the Julia Scoped Values ​​documentation, including code implementation examples and their outputs"
---

## General

**Julia Scoped Values** membahas implementasi *dynamic scoping* di Julia melalui `ScopedValue`, `with`, dan makro `@with` (`Base.ScopedValues`). Berbeda dari *lexical scoping*, nilai *scoped value* mengikuti ikatan aktif pada jalur eksekusi *runtime*, mendukung *nested scope*, serta diwarisi saat `Task` dibuat tanpa membocorkan perubahan ke *task* induk.

## Attribute

- **Judul Halaman:** Julia Scoped Values
- **Bahasa Pemrograman:** Julia
- **Topik Utama:** `Base.ScopedValues`, `ScopedValue`, `with`, `@with`, *dynamic scoping*, pewarisan *task*
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Dasar penggunaan `ScopedValue` dan `with` untuk mengubah nilai pada jalur eksekusi tertentu:

```julia
using Base.ScopedValues

const x = ScopedValue(1)
f() = println("x[] = ", x[])

f()
with(x => 5) do
    f()
end
f()
```

**Output**

```text
x[] = 1
x[] = 5
x[] = 1
```

### code snipet 2

Menetapkan beberapa `ScopedValue` dan *nested scope* dengan pemulihan otomatis:

```julia
using Base.ScopedValues

const a = ScopedValue(1)
const b = ScopedValue(2)

with(a => 3) do
    println("luar: a=", a[], ", b=", b[])
    with(a => 4, b => 5) do
        println("dalam: a=", a[], ", b=", b[])
    end
    println("kembali: a=", a[], ", b=", b[])
end
```

**Output**

```text
luar: a=3, b=2
dalam: a=4, b=5
kembali: a=3, b=2
```

### code snipet 3

Menggunakan makro `@with` tanpa *closure* tambahan:

```julia
using Base.ScopedValues

const rate = ScopedValue(10)
compute(x) = rate[] * x

println(@with rate => 25 compute(4))
println(compute(4))
```

**Output**

```text
100
40
```

### code snipet 4

Isolasi nilai *scoped value* pada *concurrent task* menggunakan `@spawn`:

```julia
using Base.ScopedValues
import Base.Threads: @spawn

const role = ScopedValue(:guest)

@sync begin
    t1 = @spawn with(role => :admin) do
        role[]
    end
    t2 = @spawn with(role => :editor) do
        role[]
    end
    println("t1=", fetch(t1), ", t2=", fetch(t2), ", utama=", role[])
end
```

**Output**

```text
t1=admin, t2=editor, utama=guest
```

### code snipet 5

Memisahkan *mutable state* antar-*task* menggunakan `merge` agar *scope* induk tetap aman:

```julia
using Base.ScopedValues
import Base.Threads: @spawn

const ctx = ScopedValue(Dict(:env => "prod"))

@sync begin
    child = @spawn with(ctx => merge(ctx[], Dict(:env => "staging"))) do
        ctx[][:env]
    end
    println("anak=", fetch(child), ", induk=", ctx[][:env])
end
```

**Output**

```text
anak=staging, induk=prod
```

## Security and Privacy

Menyimpan konteks sensitif (seperti kredensial, token sesi, atau *user ID*) di dalam `ScopedValue` tetap harus diperlakukan hati-hati karena ikatan *dynamic scope* diwarisi oleh *child task* yang dibuat di dalam konteks tersebut. Hindari mewariskan rahasia ke *task* yang tidak tepercaya dan bersihkan data sensitif sebelum pencatatan log.

## Technical Summary

`Base.ScopedValues` menyediakan mekanisme *dynamic binding* berbasis *task-local state* yang dipulihkan saat keluar dari blok `with` atau `@with`. Akses nilai dilakukan melalui `x[]`, sementara mutasi langsung pada objek *mutable* di dalam `ScopedValue` tetap berbagi referensi jika tidak disalin atau digabung dengan struktur baru.

## Spesifications

* **Modul Standar:** `Base.ScopedValues` (Julia 1.11+) / paket `ScopedValues.jl` (Julia 1.8+)
* **Konstruktor:** `ScopedValue(default)`
* **Pengikatan Scope:** `with(pairs...) do ... end`, makro `@with`
* **Pembacaan Nilai:** `x[]`

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Julia 1.11+ (`Base.ScopedValues`) | Penuh | Tersedia langsung di *standard library* |
| Julia 1.8–1.10 (`ScopedValues.jl`) | Tinggi | Memerlukan instalasi paket eksternal |
| `Distributed.jl` (Multi-proses) | Terbatas | Pewarisan *scoped value* ditujukan untuk *task* lokal, bukan pengiriman lintas proses terdistribusi |

## Reference

* JuliaLang. (2025). *Scoped Values*. The Julia Manual. https://docs.julialang.org/en/v1/base/scopedvalues/
* JuliaLang. (2025). *Tasks*. The Julia Manual. https://docs.julialang.org/en/v1/manual/asynchronous-programming/
