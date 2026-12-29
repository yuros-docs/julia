---
date: 2026-12-29 14:18:00 +0700
title: Julia Collections and Data Structures
group: Julia Base
sorts: 2
terms: programing
owner: Salma Talitha Hidayat
description: Iteration, iterator traits, and range types in Julia Base
---

## General

### Iterasi

Iterasi sekuensial di Julia dijalankan melalui fungsi `iterate`. Perulangan `for` diterjemahkan menjadi pemanggilan `iterate` berulang kali sampai hasilnya `nothing`.

Jika masih ada elemen, `iterate` mengembalikan *tuple* berisi elemen berikutnya dan *state* yang baru. *State* dapat berupa apa saja, sesuai jenis objek yang diiterasi.

### Diimplementasikan Sepenuhnya oleh

`AbstractRange`, `UnitRange`, `Tuple`, `Number`, `AbstractArray`, `BitSet`, `IdDict`, `Dict`, `WeakKeyDict`, `EachLine`, `AbstractString`, `Set`, `Pair`, `NamedTuple`

### Konstruktor dan Tipe

| Tipe | Keterangan |
|---|---|
| `AbstractRange{T}` | Tipe super rentang linear. Subtipenya wajib mendefinisikan `step` |
| `OrdinalRange{T,S}` | Rentang ordinal dengan langkah kelipatan eksak `oneunit` |
| `AbstractUnitRange{T}` | Rentang dengan langkah sebesar `oneunit(T)` |
| `StepRange{T,S}` | Rentang dengan langkah konstan, bukan *floating-point* |
| `UnitRange{T}` | Rentang dengan jarak 1 |
| `AbstractOneTo` | Rentang yang dimulai dari 1 dengan langkah 1 (Julia 1.13) |

## Attribute

| Atribut | Nilai | Arti |
|---|---|---|
| `IteratorSize` | `SizeUnknown()` | Panjang tidak diketahui sebelumnya |
| `IteratorSize` | `HasLength()` | Panjang tetap dan terbatas (default) |
| `IteratorSize` | `HasShape{N}()` | Panjang diketahui, berdimensi `N` |
| `IteratorSize` | `IsInfinite()` | Menghasilkan nilai tanpa henti |
| `IteratorEltype` | `EltypeUnknown()` | Tipe elemen tidak diketahui |
| `IteratorEltype` | `HasEltype()` | Tipe elemen diketahui (default) |

## Example

### code snipet 1

Perulangan `for` dan bentuk terjemahannya.

```julia
iter = 1:3

for i in iter
    println(i)
end

# diterjemahkan menjadi
next = iterate(iter)
while next !== nothing
    (i, state) = next
    println(i)
    global next = iterate(iter, state)
end
```

### code snipet 2

Memeriksa `IteratorSize`.

```julia
julia> Base.IteratorSize(1:5)
Base.HasShape{1}()

julia> Base.IteratorSize((2,3))
Base.HasLength()
```

### code snipet 3

Memeriksa `IteratorEltype`.

```julia
julia> Base.IteratorEltype(1:5)
Base.HasEltype()
```

### code snipet 4

Membuat `StepRange`.

```julia
julia> collect(StepRange(1, Int8(2), 10))
5-element Vector{Int64}:
 1
 3
 5
 7
 9
```

### code snipet 5

Membuat `UnitRange`.

```julia
julia> collect(UnitRange(2.3, 5.2))
3-element Vector{Float64}:
 2.3
 3.3
 4.3
```

## Security and Privacy

Materi ini tidak berdampak langsung pada privasi. Hati-hati dengan iterator tak terbatas, karena perulangan tanpa kondisi berhenti dapat membuat program terus berjalan.

## Technical Summary

Julia memakai `iterate` sebagai dasar perulangan. `IteratorSize` dan `IteratorEltype` membantu memilih algoritma, dan tipe *range* menyimpan deretan nilai secara ringkas.

## Spesifications

- Fungsi iterasi: `iterate(iter [, state])`
- `AbstractOneTo` memerlukan Julia 1.13 atau lebih baru

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Julia 1.x | Fungsi iterasi didukung |
| Julia 1.13 ke atas | `AbstractOneTo` tersedia |

## Reference

- The Julia Language. (n.d.). *Collections and data structures*. https://docs.julialang.org/en/v1/base/collections
