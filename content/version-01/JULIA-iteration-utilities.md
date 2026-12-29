---
date: 2026-12-27 18:33:00 +0700
title: Julia Iteration Utilities
group: Julia Base
sorts: 15
terms: Programming, julia, iterators, iteration, collections
owner: Shofi Naqiyya Zahida
description: Getting to know the function of iterators in Julia to process and access elements from a data set.
---
## General
Iteration Utilities merupakan kumpulan fungsi Julia untuk mengolah data secara berulang. Fungsi ini membantu menggabungkan, mengambil, menyaring, dan mengatur elemen dalam iterator.
## Attributes
### 1. Stateful
```
julia
Iterators.Stateful(itr)
```
Membungkus iterator agar proses iterasi dapat dilanjutkan dari posisi terakhir.
### 2. zip
```
julia
zip(iters...)
```
Menggabungkan beberapa iterator menjadi pasangan nilai berbentuk tuple. Proses berhenti ketika salah satu iterator habis.
### 3. enumerate
```
julia
enumerate(iter)
```
Menghasilkan nomor urut dan nilai dari setiap elemen iterator.
### 4. rest
```
julia
Iterators.rest(iter, state)
```
Menghasilkan elemen iterator mulai dari posisi state tertentu.
### 5. countfrom
```
julia
Iterators.countfrom(start=1, step=1)
```
Membuat iterator angka yang terus bertambah mulai dari nilai awal dan langkah tertentu.
### 6. take
```
julia
Iterators.take(iter, n)
```
Mengambil maksimal sejumlah n elemen pertama dari iterator.
### 7. takewhile
```
julia
Iterators.takewhile(pred, iter)
```
Mengambil elemen selama memenuhi kondisi yang ditentukan.
### 8. drop
```
julia
Iterators.drop(iter, n)
```
Melewati sejumlah n elemen pertama dan mengambil sisanya.
### 9. dropwhile
```
julia
Iterators.dropwhile(pred, iter)
```
Melewati elemen selama memenuhi kondisi tertentu, kemudian mengambil elemen berikutnya.
### 10. findeach
```
julia
Iterators.findeach(f, it)
Iterators.findeach(it)
```
Menghasilkan indeks elemen yang memenuhi kondisi tertentu.
### 11. nth
```
julia
Iterators.nth(n)
Iterators.nth(itr, n)
```
Mengambil elemen pada urutan ke-n dari iterator.
### 12. cycle
```
julia
Iterators.cycle(iter[, n::Int])
```
Mengulang elemen iterator terus-menerus atau sebanyak jumlah yang ditentukan.
### 13. repeated
```
julia
Iterators.repeated(x[, n::Int])
```
Menghasilkan nilai yang sama secara berulang.
### 14. product
```
julia
Iterators.product(iters...)
```
Menghasilkan kombinasi elemen dari beberapa iterator dalam bentuk tuple.
### 15. flatten
```
julia
Iterators.flatten(iter)
```
Menggabungkan beberapa iterator menjadi satu urutan elemen.
### 16. flatmap
```
julia
Iterators.flatmap(f, iterators...)
```
Menerapkan fungsi pada elemen iterator, kemudian menggabungkan hasilnya.
### 17. partition
```
julia
Iterators.partition(collection, n)
```
Membagi kumpulan data menjadi beberapa kelompok berdasarkan jumlah elemen.
### 18. map
```
julia
Iterators.map(f, iterators...)
```
Menerapkan fungsi pada setiap elemen iterator secara bertahap.
### 19. filter
```
julia
Iterators.filter(flt, itr)
```
Mengambil elemen yang memenuhi kondisi tertentu tanpa mengubah urutan aslinya.
### 20. accumulate
```
julia
Iterators.accumulate(f, itr; [init])
```
Menghasilkan nilai akumulasi dengan menerapkan fungsi pada setiap elemen secara berurutan.
### 21. reverse
```
julia
Iterators.reverse(itr)
```
Menghasilkan iterator dengan urutan elemen terbalik tanpa membuat salinan kumpulan data.
### 22. only
```
julia
only(x)
```
Mengambil satu-satunya elemen dari kumpulan data. Akan menghasilkan error jika jumlah elemennya bukan satu.
### 23. peel
```
julia
Iterators.peel(iter)
```
Mengambil elemen pertama dan menghasilkan iterator berisi elemen sisanya.
## Example
### Code snippet 1 - Stateful
Contoh berikut membuat iterator yang dapat melanjutkan proses dari posisi terakhir.
```
julia
a = Iterators.Stateful("abcdef")

popfirst!(a)
collect(Iterators.take(a, 3))
```
Output:
```
'a'
['b', 'c', 'd']
```
### Code snippet 2 - zip
Contoh berikut menggabungkan dua iterator menjadi pasangan nilai.
```
julia
a = 1:5
b = ["e", "d", "b", "c", "a"]

c = zip(a, b)
first(c)
```
Output:
```
(1, "e")
```
### Code snippet 3 - enumerate
Contoh berikut menampilkan nomor urut dan nilai setiap elemen.
```
julia
a = ["a", "b", "c"]

for (index, value) in enumerate(a)
    println("$index $value")
end
```
Output:
```
1 a
2 b
3 c
```
### Code snippet 4 - take
Contoh berikut mengambil tiga elemen pertama dari iterator.
```
julia
a = 1:2:11

collect(Iterators.take(a, 3))
```
Output:
```
[1, 3, 5]
```
### Code snippet 5 - filter
Contoh berikut mengambil angka ganjil dari kumpulan data.
```
julia
f = Iterators.filter(isodd, [1, 2, 3, 4, 5])

foreach(println, f)
```
Output:
```
1
3
5
```
## Security and Privacy
Iteration Utilities tidak secara khusus membahas fitur keamanan dan privasi. Fungsi-fungsi di dalamnya digunakan untuk memproses dan mengakses elemen data. Oleh karena itu, keamanan data tetap bergantung pada sumber data dan cara program mengelolanya.
## Technical Summary
Julia menyediakan berbagai fungsi iterator untuk mengolah kumpulan data. Setiap fungsi memiliki kegunaan berbeda, seperti menggabungkan, mengambil, menyaring, membagi, dan membalik urutan elemen.
## Spesifications
Spesifikasi teknologi yang digunakan meliputi:

- Programming Language: Julia.
- Module: Base.Iterators.
- Data Processing: Mengolah elemen melalui proses iterasi.
- Iteration Operations: Menggabungkan, mengambil, menyaring, membagi, dan mengurutkan elemen.
- Function Support: Mendukung penggunaan fungsi seperti `map`, `filter`, `take`, dan `accumulate`.
## Compability
| Component | Compatibility |
|---|---|
| Julia Base | Iteration Utilities merupakan bagian dari pustaka standar Julia. |
| Iterators | Dapat digunakan untuk mengolah berbagai objek yang mendukung protokol iterasi Julia. |
| Collections | Mendukung penggunaan koleksi data seperti array, tuple, dan range. |
| Functions | Mendukung penggunaan fungsi pemrosesan seperti `map` dan `filter`. |
| Julia REPL | Dapat dijalankan melalui Julia REPL. |
| Julia Scripts | Dapat digunakan dalam file program berekstensi `.jl`. |
## Reference
Julia. (n.d.). _Iteration utilities_. [Julia Documentation.](https://docs.julialang.org/en/v1/base/iterators/
)
