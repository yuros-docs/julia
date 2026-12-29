---
date: 2026-12-29T09:00:00+07:00
title: "Julia Mathematics"
group: "Julia"
sorts: 1
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi operator dan fungsi matematika dasar pada Julia"
---

## General

Julia menyediakan operator dan fungsi matematika langsung di modul `Base`, sehingga bisa dipakai tanpa memasang paket tambahan. Cakupannya meliputi operasi hitung, pembagian bulat, pembulatan, trigonometri, dan logaritma.

## Attribute

| Atribut | Penjelasan |
|---|---|
| `+ - * / ^` | Operator tambah, kurang, kali, bagi, dan pangkat |
| `//` | Membuat bilangan rasional (pecahan) |
| `div`, `rem`, `mod` | Hasil bagi bulat, sisa bagi, dan modulo |
| `round`, `floor`, `ceil`, `trunc` | Fungsi pembulatan |
| `sind`, `cospi`, `rad2deg` | Fungsi trigonometri dan konversi sudut |
| `log10`, `log2`, `exp` | Logaritma dan eksponensial |
| `clamp` | Membatasi nilai dalam rentang tertentu |
| `isapprox` | Membandingkan nilai yang hampir sama |

## Example

### code snipet 1

Operasi hitung dasar.

```julia
println(7 + 2 * 3)
println(7 / 2)
println(2^5)
println(3 // 6)
```

Output:

```text
13
3.5
32
1//2
```

### code snipet 2

Pembagian bulat pada bilangan negatif.

```julia
println(div(-7, 3))
println(rem(-7, 3))
println(mod(-7, 3))
println(divrem(17, 5))
```

Output:

```text
-2
-1
2
(3, 2)
```

### code snipet 3

Pembulatan angka.

```julia
println(round(2.5))
println(round(3.5))
println(floor(-2.3))
println(ceil(-2.3))
println(trunc(-2.7))
println(round(pi; digits=2))
```

Output:

```text
2.0
4.0
-3.0
-2.0
-2.0
3.14
```

### code snipet 4

Trigonometri dan sisi miring segitiga.

```julia
println(sind(30))
println(cospi(1))
println(rad2deg(pi / 2))
println(hypot(3, 4))
```

Output:

```text
0.5
-1.0
90.0
5.0
```

### code snipet 5

Logaritma, pembatasan nilai, dan perbandingan desimal.

```julia
println(log10(1000))
println(log2(8))
println(exp(0))
println(clamp.([-5, 50, 150], 0, 100))
println(isapprox(0.1 + 0.2, 0.3))
println(0.1 + 0.2 == 0.3)
```

Output:

```text
3.0
3.0
1.0
[0, 50, 100]
true
false
```

## Security and Privacy

- Bilangan bulat bisa mengalami *overflow* tanpa pesan error, jadi gunakan `big()` untuk angka yang sangat besar.
- Validasi masukan sebelum dihitung, karena `log` dan `sqrt` memunculkan `DomainError` untuk bilangan real negatif.
- Jangan menjalankan teks dari pengguna dengan `eval` untuk membuat fitur kalkulator.

## Technical Summary

- `rem` mengikuti tanda angka yang dibagi, sedangkan `mod` mengikuti tanda pembagi.
- `round` secara bawaan membulatkan nilai tengah ke bilangan genap terdekat.
- Gunakan `isapprox` atau `≈` untuk membandingkan bilangan desimal.
- Tanda titik, seperti `clamp.()`, menerapkan fungsi ke setiap elemen.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | Julia |
| Lingkungan uji | Julia 1.13.4 |
| Modul | `Base` |
| Ekstensi file | `.jl` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Julia 1.10 ke atas | Diperlukan untuk `tanpi` |
| Julia 1.11 ke atas | Diperlukan untuk `logrange` |
| Jupyter | Julia dapat dijalankan melalui paket IJulia |
| Python dan C | Julia dapat memanggil keduanya, Python melalui paket tambahan |

## Reference

- The Julia Language. (n.d.). *Mathematics*. Retrieved December 29, 2026, from https://docs.julialang.org/en/v1/base/math/
