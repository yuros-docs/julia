---
date: 2026-12-27T09:00:00+07:00
title: "Julia Control Flow"
group: "Julia"
sorts: 23
terms: "programing"
owner: Ghina Tsawab
description: "A guide to control flow in Julia, covering compound expressions, conditionals, short-circuit evaluation, loops, error handling, and tasks."
---

## General

Julia menyediakan beberapa cara untuk mengatur urutan jalannya program, yaitu ekspresi majemuk, kondisi, evaluasi singkat, perulangan, penanganan error, dan *task* ([The Julia Language, n.d.-a](https://docs.julialang.org/en/v1/manual/control-flow/)).

## Attribute

Sumber tabel: [Control Flow, dokumentasi resmi Julia](https://docs.julialang.org/en/v1/manual/control-flow/).

| Konsep | Penjelasan |
|---|---|
| **Ekspresi majemuk** | `begin ... end` atau rangkaian dengan `;` menjalankan beberapa ekspresi berurutan. Hasilnya adalah nilai ekspresi terakhir. |
| **Kondisi** | `if`, `elseif`, `else` menjalankan cabang pertama yang syaratnya benar. Syarat harus bertipe `Bool`, jadi angka `1` akan menimbulkan error. Ada juga operator ternary `a ? b : c`. Blok `if` tidak membuat lingkup (*scope*) lokal baru. |
| **Evaluasi singkat** | Pada `&&` dan `\|\|`, sisi kanan hanya diperiksa jika memang diperlukan. |
| **Perulangan** | `while` mengulang selama syarat benar. `for` menelusuri rentang, array, dan kumpulan data lain. `break` menghentikan perulangan, `continue` lompat ke putaran berikutnya. |
| **Penanganan error** | `throw` atau `error` memunculkan error, `try/catch` menanganinya, dan `finally` selalu dijalankan. |
| **Task (coroutine)** | Memungkinkan suatu proses dijeda lalu dilanjutkan lagi. |

## Example

Contoh disusun berdasarkan konsep pada [dokumentasi Control Flow](https://docs.julialang.org/en/v1/manual/control-flow/).

### code snipet 1: Ekspresi majemuk
```julia
total = begin
    apel = 3
    jeruk = 4
    apel + jeruk
end
println(total)
```

Output: `7`

### code snipet 2: Kondisi `if`
```julia
nilai = 80
if nilai >= 85
    println("A")
elseif nilai >= 70
    println("B")
else
    println("C")
end
```

Output: `B`

### code snipet 3: Evaluasi singkat
```julia
stok = 5
stok > 0 && println("Buah tersedia")
stok > 0 || println("Buah habis")
```

Output: `Buah tersedia`

### code snipet 4: Perulangan `for`
```julia
for buah in ["Apel", "Kiwi", "Melon"]
    println(buah)
end
```

Output:

```
Apel
Kiwi
Melon
```

### code snipet 5: Menangani error
```julia
try
    error("Buah busuk")
catch e
    println("Terjadi error: ", e.msg)
finally
    println("Selesai")
end
```

Output:

```
Terjadi error: Buah busuk
Selesai
```

## Security and Privacy

Referensi yang dipakai tidak membahas keamanan dan privasi untuk alur kontrol.

## Technical Summary

- Hasil ekspresi majemuk adalah nilai ekspresi terakhir.
- Syarat pada `if` harus bertipe `Bool`, dan blok `if` tidak membuat lingkup lokal baru.
- Pada `&&` dan `||`, sisi kanan hanya diperiksa jika memang diperlukan.
- `break` menghentikan perulangan, dan `continue` lompat ke putaran berikutnya.
- `finally` selalu dijalankan.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | Julia |
| Topik | Alur kontrol (*control flow*) |
| Versi stabil terbaru | 1.13.6, tertanggal 28 Desember 2026 ([The Julia Language, n.d.-b](https://julialang.org/downloads/)) |
| Versi LTS | 1.10.14 ([The Julia Language, n.d.-b](https://julialang.org/downloads/)) |

## Compability

| Fitur | Keterangan |
|---|---|
| Konsep pada dokumen ini | Dibahas di manual Julia versi stabil (`v1`) |
| Klausa `else` pada `try` | Memerlukan Julia 1.8 atau lebih baru ([The Julia Language, n.d.-a](https://docs.julialang.org/en/v1/manual/control-flow/)) |

## Reference

- The Julia Language. (n.d.-a). *Control flow*. Julia Documentation. https://docs.julialang.org/en/v1/manual/control-flow/
- The Julia Language. (n.d.-b). *Installing Julia*. https://julialang.org/downloads/

