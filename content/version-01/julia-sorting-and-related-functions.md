---
date: 2026-12-28T20:14:00+07:00
title: "Pengurutan dan Fungsi Terkait di Julia (Sorting and Related Functions)"
group: "Julia"
sorts: 14
terms: "Julia, sorting, sort, sort!, sortperm, sortslices, issorted, searchsorted, partialsort, algoritma pengurutan"
owner: "Maulana Malik Ibrahim"
description: "Documentation on sorting functions, binary search, index permutations, and partial sorting in the Julia programming language."
---

# Pengurutan dan Fungsi Terkait di Julia (*Sorting and Related Functions*)

Julia menyediakan berbagai fungsi untuk mengurutkan data, memeriksa keterurutan, mencari elemen, dan mengambil sebagian hasil pengurutan. Fungsi-fungsi ini dapat digunakan pada vektor, matriks, dan beberapa jenis koleksi lainnya.

## General

### 1. Fungsi Pengurutan Utama

Julia menyediakan dua fungsi utama untuk mengurutkan data, yaitu `sort()` dan `sort!()`.

- `sort()` menghasilkan salinan data yang sudah terurut tanpa mengubah koleksi aslinya.
- `sort!()` mengurutkan data secara langsung (*in-place*), sehingga koleksi aslinya berubah.

Secara default, pengurutan dilakukan secara menaik. Untuk mengurutkan secara menurun, gunakan argumen `rev=true`.

Contoh:

```julia
data = [5, 2, 4, 1, 3]

hasil = sort(data)
hasil_turun = sort(data, rev=true)

println(hasil)
println(hasil_turun)
println(data)
```

Output:

```text
[1, 2, 3, 4, 5]
[5, 4, 3, 2, 1]
[5, 2, 4, 1, 3]
```

Pada contoh tersebut, `sort()` tidak mengubah `data`. Jika menggunakan `sort!(data)`, isi variabel `data` akan berubah menjadi urutan yang sudah terurut.

Beberapa argumen yang dapat digunakan dalam fungsi pengurutan:

| Argumen | Fungsi |
|---|---|
| `rev` | Membalik arah pengurutan. |
| `by` | Menentukan nilai yang digunakan sebagai dasar pengurutan. |
| `lt` | Menentukan fungsi pembanding khusus. |
| `alg` | Memilih algoritma pengurutan. |
| `order` | Menentukan aturan pengurutan. |
| `dims` | Menentukan dimensi yang akan diurutkan pada array multidimensi. |

### 2. Pengurutan Berdasarkan Indeks

`sortperm()` menghasilkan urutan indeks yang menunjukkan posisi elemen setelah data diurutkan. Fungsi ini tidak langsung mengubah data asli.

Sementara itu, `sortperm!()` menempatkan hasil permutasi ke dalam array indeks yang disediakan.

Contoh:

```julia
data = [30, 10, 20]

indeks = sortperm(data)

println(indeks)
println(data[indeks])
```

Output:

```text
[2, 3, 1]
[10, 20, 30]
```

Indeks `[2, 3, 1]` berarti elemen pada posisi kedua, ketiga, kemudian pertama menjadi urutan hasil pengurutan.

Fungsi ini berguna ketika ingin mengetahui urutan data tanpa memindahkan elemen aslinya.

### 3. Mengurutkan Irisan Array dengan `sortslices()`

`sortslices()` digunakan untuk mengurutkan irisan (*slices*) dari sebuah array multidimensi.

Argumen `dims` menentukan dimensi yang menjadi dasar pengurutan:

- `dims=1`: mengurutkan irisan berupa baris.
- `dims=2`: mengurutkan irisan berupa kolom.

Contoh:

```julia
A = [7 3 5; -1 6 4; 9 -2 8]

hasil = sortslices(A, dims=1)

println(hasil)
```

Output:

```text
[-1 6 4; 7 3 5; 9 -2 8]
```

Pada contoh tersebut, baris matriks diurutkan berdasarkan urutan leksikografis, yaitu membandingkan elemen dari kiri ke kanan.

### 4. Aturan Perbandingan (*Strict Weak Order*)

Secara default, Julia menggunakan `isless()` sebagai dasar perbandingan dalam pengurutan.

Jika menggunakan fungsi pembanding khusus melalui argumen `lt`, fungsi tersebut harus memenuhi aturan *strict weak order* agar proses pengurutan menghasilkan urutan yang konsisten.

Sifat-sifat utamanya meliputi:

1. **Irreflexive:** suatu elemen tidak boleh dianggap lebih kecil daripada dirinya sendiri.
2. **Asymmetric:** jika `a` lebih kecil daripada `b`, maka `b` tidak boleh lebih kecil daripada `a`.
3. **Transitive:** jika `a` lebih kecil daripada `b`, dan `b` lebih kecil daripada `c`, maka `a` harus lebih kecil daripada `c`.
4. **Transitive in equivalence:** hubungan kesetaraan berdasarkan pembanding harus bersifat transitif.

Contoh penggunaan `isless()`:

```julia
println(isless(2, 5))
println(isless(5, 2))
println(isless(NaN, 10.0))
```

Output:

```text
true
false
false
```

Penggunaan `isless()` penting ketika data mengandung nilai khusus seperti `NaN`. Pada pengurutan angka floating-point, Julia menempatkan `NaN` setelah angka biasa berdasarkan aturan pengurutan default.

### 5. Memeriksa Keterurutan dengan `issorted()`

`issorted()` digunakan untuk memeriksa apakah elemen dalam suatu koleksi sudah tersusun sesuai aturan pengurutan.

Fungsi ini menghasilkan nilai Boolean:

- `true`: data sudah terurut.
- `false`: data belum terurut.

Contoh:

```julia
a = [1, 2, 3, 4]
b = [1, 3, 2, 4]

println(issorted(a))
println(issorted(b))
```

Output:

```text
true
false
```

### 6. Pencarian Biner (*Binary Search*)

Julia menyediakan beberapa fungsi untuk mencari nilai dalam koleksi yang sudah terurut.

| Fungsi | Kegunaan |
|---|---|
| `searchsorted()` | Menghasilkan rentang indeks tempat nilai yang dicari berada. |
| `searchsortedfirst()` | Menghasilkan indeks pertama tempat nilai dapat ditemukan atau disisipkan. |
| `searchsortedlast()` | Menghasilkan indeks terakhir tempat nilai dapat ditemukan atau disisipkan. |
| `insorted()` | Memeriksa apakah nilai terdapat dalam koleksi terurut. |

Contoh:

```julia
data = [1, 2, 4, 5, 5, 7]

println(searchsorted(data, 5))
println(searchsortedfirst(data, 3))
println(searchsortedlast(data, 3))
println(insorted(4, data))
```

Output:

```text
4:5
3
2
true
```

Pencarian biner bekerja dengan membagi ruang pencarian menjadi beberapa bagian. Karena itu, fungsi-fungsi tersebut dirancang untuk digunakan pada data yang sudah terurut sesuai aturan pembanding yang digunakan.

Jika nilai tidak ditemukan, `searchsortedfirst()` dan `searchsortedlast()` memberikan posisi penyisipan yang sesuai. Nilai yang tidak ditemukan tidak selalu menghasilkan indeks elemen yang benar-benar ada.

### 7. Pengurutan Parsial (*Partial Sorting*)

Pengurutan parsial digunakan ketika hanya membutuhkan sebagian posisi dari hasil pengurutan, bukan seluruh data.

Julia menyediakan fungsi berikut:

| Fungsi | Kegunaan |
|---|---|
| `partialsort()` | Mengambil elemen pada posisi tertentu setelah pengurutan secara parsial tanpa mengubah data asli. |
| `partialsort!()` | Mengurutkan sebagian data secara langsung pada koleksi asli. |
| `partialsortperm()` | Menghasilkan indeks permutasi untuk posisi tertentu tanpa mengubah data asli. |
| `partialsortperm!()` | Menghasilkan permutasi secara langsung pada array indeks yang disediakan. |

Contoh:

```julia
data = [8, 3, 6, 1, 9, 2]

hasil = partialsort(data, 3)

println(hasil)
println(data)
```

Output:

```text
3
[8, 3, 6, 1, 9, 2]
```

Pada contoh tersebut, `partialsort()` mengambil elemen yang berada pada posisi ketiga jika data diurutkan secara menaik. Seluruh elemen tidak harus disusun menjadi urutan lengkap.

Argumen posisi juga dapat berupa rentang indeks, misalnya `2:4`, untuk mendapatkan beberapa posisi hasil pengurutan.

### 8. Algoritma Pengurutan

Julia menyediakan beberapa algoritma pengurutan melalui modul `Base.Sort`.

| Algoritma | Penjelasan |
|---|---|
| `InsertionSort` | Memasukkan elemen satu per satu ke posisi yang sesuai. Cocok untuk koleksi kecil atau data yang hampir terurut. |
| `MergeSort` | Membagi data menjadi bagian yang lebih kecil, kemudian menggabungkan kembali bagian tersebut dalam keadaan terurut. |
| `QuickSort` | Menggunakan elemen pembagi (*pivot*) untuk memisahkan data menjadi beberapa bagian. |
| `PartialQuickSort(k)` | Menggunakan pendekatan QuickSort untuk memenuhi kebutuhan pengurutan pada posisi tertentu atau rentang posisi. |

Contoh penggunaan algoritma:

```julia
data = [5, 2, 4, 1, 3]

hasil = sort(data, alg=MergeSort)

println(hasil)
```

Output:

```text
[1, 2, 3, 4, 5]
```

Sejak Julia 1.9, algoritma pengurutan default menjamin kestabilan pengurutan. Pengurutan stabil mempertahankan urutan relatif elemen yang dianggap sama berdasarkan aturan pembanding.

### 9. Aturan Pengurutan dengan `Base.Order`

Julia menyediakan modul `Base.Order` untuk menentukan aturan pengurutan alternatif.

Beberapa jenis aturan yang tersedia meliputi:

| Aturan | Kegunaan |
|---|---|
| `Forward` | Pengurutan normal atau menaik. |
| `Reverse` | Membalik urutan pengurutan. |
| `ReverseOrdering` | Representasi aturan pengurutan terbalik. |
| `By` | Mengurutkan berdasarkan hasil suatu fungsi. |
| `Lt` | Menggunakan fungsi pembanding khusus. |
| `Perm` | Menggunakan permutasi sebagai dasar pengurutan. |
| `ord()` | Membuat aturan pengurutan dengan menggabungkan beberapa pilihan. |

Contoh penggunaan aturan pengurutan terbalik:

```julia
data = [4, 1, 3, 2]

hasil = sort(data, order=Base.Order.Reverse)

println(hasil)
```

Output:

```text
[4, 3, 2, 1]
```

Aturan pengurutan ini memberikan fleksibilitas ketika pengurutan standar tidak sesuai dengan kebutuhan program.

## Attributes

Bagian ini merangkum fungsi dan argumen penting yang berkaitan dengan pengurutan di Julia.

### 1. Fungsi Utama

| Fungsi | Keterangan |
|---|---|
| `sort(A)` | Menghasilkan salinan koleksi yang sudah terurut. |
| `sort!(A)` | Mengurutkan koleksi secara langsung. |
| `sortperm(A)` | Menghasilkan indeks permutasi pengurutan. |
| `sortperm!(ix, A)` | Menyimpan indeks permutasi ke array indeks yang disediakan. |
| `sortslices(A; dims)` | Mengurutkan irisan array berdasarkan dimensi tertentu. |
| `issorted(A)` | Memeriksa apakah koleksi sudah terurut. |

### 2. Fungsi Pencarian

| Fungsi | Keterangan |
|---|---|
| `searchsorted(A, x)` | Menghasilkan rentang indeks untuk nilai `x`. |
| `searchsortedfirst(A, x)` | Menghasilkan posisi pertama nilai ditemukan atau dapat disisipkan. |
| `searchsortedlast(A, x)` | Menghasilkan posisi terakhir nilai ditemukan atau dapat disisipkan. |
| `insorted(x, A)` | Memeriksa keberadaan nilai dalam koleksi terurut. |

### 3. Fungsi Pengurutan Parsial

| Fungsi | Keterangan |
|---|---|
| `partialsort(A, k)` | Mengambil elemen pada posisi `k` setelah pengurutan parsial. |
| `partialsort!(A, k)` | Melakukan pengurutan parsial pada koleksi asli. |
| `partialsortperm(A, k)` | Menghasilkan indeks permutasi untuk posisi tertentu. |
| `partialsortperm!(ix, A, k)` | Menyimpan hasil permutasi parsial ke array indeks. |

### 4. Argumen Pengurutan

| Argumen | Keterangan |
|---|---|
| `rev=true` | Mengurutkan secara terbalik. |
| `by=f` | Menggunakan fungsi `f` sebagai dasar pengurutan. |
| `lt=f` | Menggunakan fungsi pembanding khusus. |
| `alg=...` | Menentukan algoritma pengurutan. |
| `order=...` | Menentukan aturan pengurutan. |
| `dims=n` | Menentukan dimensi pengurutan pada array multidimensi. |

## Example

### 1. Pengurutan Naik, Turun, dan *In-Place* (`sort` vs `sort!`)

Contoh ini memperlihatkan perbedaan antara `sort()` dan `sort!()`. Fungsi `sort()` menghasilkan koleksi baru, sedangkan `sort!()` mengubah koleksi asli.

```julia
a = [2, 3, 1]

salinan_turun = sort(a, rev=true)

sort!(a)

println("a=", a, " turun=", salinan_turun)
```

Output:

```text
a=[1, 2, 3] turun=[3, 2, 1]
```

**Penjelasan:**
- `sort(a, rev=true)` menghasilkan salinan yang diurutkan secara menurun.
- `sort!(a)` mengubah isi variabel `a` secara langsung.
- `salinan_turun` tetap menyimpan hasil pengurutan sebelumnya.

### 2. Permutasi Indeks dan Transformasi `by` (`sortperm` dan `sort`)

Contoh ini menggunakan `sortperm()` untuk memperoleh indeks pengurutan dan argumen `by` untuk mengurutkan berdasarkan nilai absolut.

```julia
v = [0.297288, 0.382396, -0.597634, -0.0104452, -0.839027]

p = sortperm(v)

println(v[p])
println(sort(v, by=abs, rev=true))
```

Output:

```text
[-0.839027, -0.597634, -0.0104452, 0.297288, 0.382396]
[-0.839027, -0.597634, 0.382396, 0.297288, -0.0104452]
```

**Penjelasan:**
- `sortperm(v)` menghasilkan indeks yang menunjukkan urutan elemen jika diurutkan.
- `v[p]` menampilkan elemen berdasarkan indeks tersebut.
- `by=abs` menjadikan nilai absolut sebagai dasar pengurutan.
- `rev=true` mengurutkan nilai absolut dari terbesar ke terkecil.

### 3. Mengurutkan Baris Matriks dan Menangani `NaN` (`sortslices` dan `isless`)

Contoh ini memperlihatkan pengurutan baris matriks dan perilaku pengurutan ketika terdapat nilai `NaN`.

```julia
A = [7 3 5; -1 6 4; 9 -2 8]

println(sortslices(A, dims=1))
println(sort([2, NaN, 1, NaN, 3]))
```

Output:

```text
[-1 6 4; 7 3 5; 9 -2 8]
[1.0, 2.0, 3.0, NaN, NaN]
```

**Penjelasan:**
- `sortslices(A, dims=1)` mengurutkan baris matriks.
- `dims=1` menunjukkan bahwa pengurutan dilakukan terhadap irisan baris.
- `sort()` menggunakan aturan perbandingan default Julia.
- Dalam pengurutan angka floating-point, `NaN` ditempatkan setelah angka biasa.

### 4. Pencarian Biner dan Pemeriksaan Keterurutan (`issorted`, `searchsorted`, dan `insorted`)

Contoh ini menggunakan beberapa fungsi untuk memeriksa keterurutan dan mencari nilai dalam koleksi.

```julia
v = [1, 2, 4, 5, 5, 7]

println("terurut=", issorted(v), " rentang5=", searchsorted(v, 5), " ada3=", insorted(3, v))

println("first3=", searchsortedfirst(v, 3), " last3=", searchsortedlast(v, 3))
```

Output:

```text
terurut=true rentang5=4:5 ada3=false
first3=3 last3=2
```

**Penjelasan:**
- `issorted(v)` memeriksa apakah data sudah terurut.
- `searchsorted(v, 5)` menghasilkan rentang indeks tempat nilai `5` ditemukan.
- `insorted(3, v)` menghasilkan `false` karena nilai `3` tidak terdapat dalam koleksi.
- `searchsortedfirst(v, 3)` menghasilkan posisi penyisipan pertama, yaitu indeks `3`.
- `searchsortedlast(v, 3)` menghasilkan posisi terakhir sebelum nilai tersebut dapat disisipkan, yaitu indeks `2`.

### 5. Pengurutan Parsial dan Algoritma Khusus (`partialsort` dan `PartialQuickSort`)

Contoh ini memperlihatkan pengambilan elemen pada posisi tertentu dan penggunaan algoritma `PartialQuickSort`.

```julia
a = [1, 2, 4, 3, 4]

println("ke-4=", partialsort(a, 4), " a_tetap=", a)

x = [9, 3, 7, 1, 8, 2]

s = sort(x; alg=PartialQuickSort(4:6))

println("irisan_terurut=", issorted(s[4:6]), " nilai_4_6=", s[4:6])
```

Output:

```text
ke-4=4 a_tetap=[1, 2, 4, 3, 4]
irisan_terurut=true nilai_4_6=[7, 8, 9]
```

**Penjelasan:**
- `partialsort(a, 4)` mengambil elemen pada posisi keempat setelah pengurutan parsial.
- `a` tidak berubah karena fungsi yang digunakan adalah `partialsort()`, bukan `partialsort!()`.
- `PartialQuickSort(4:6)` digunakan untuk memenuhi kebutuhan pengurutan pada rentang posisi keempat sampai keenam.
- `issorted(s[4:6])` memeriksa apakah bagian tersebut sudah terurut.

## Security and Privacy

Fungsi pengurutan Julia pada dasarnya digunakan untuk mengelola data dan tidak menjalankan operasi berbahaya dengan sendirinya. Namun, ada beberapa hal yang perlu diperhatikan:

1. **Validasi data:** Pastikan data yang akan diurutkan memiliki tipe dan format yang sesuai dengan kebutuhan program.
2. **Fungsi pembanding:** Fungsi `lt` khusus harus memenuhi aturan perbandingan yang konsisten agar hasil pengurutan dapat diandalkan.
3. **Penanganan `NaN`:** Perhatikan nilai `NaN` pada data numerik karena perbandingan menggunakan operator `<` dapat menghasilkan perilaku yang tidak sesuai dengan aturan pengurutan.
4. **Perubahan data asli:** Fungsi dengan tanda seru (`!`), seperti `sort!()`, mengubah koleksi secara langsung. Gunakan salinan jika data asli perlu dipertahankan.
5. **Data pengguna:** Jika data berasal dari pengguna atau sumber eksternal, lakukan validasi sebelum mengolahnya lebih lanjut.

## Technical Summary

Pengurutan dan fungsi terkait di Julia menyediakan berbagai cara untuk mengelola koleksi data secara efisien.

| Konsep | Fungsi atau Fitur | Kegunaan |
|---|---|---|
| Pengurutan biasa | `sort()` | Menghasilkan salinan data terurut. |
| Pengurutan langsung | `sort!()` | Mengubah data asli. |
| Permutasi indeks | `sortperm()` | Menghasilkan indeks berdasarkan urutan pengurutan. |
| Pengurutan irisan | `sortslices()` | Mengurutkan baris atau kolom array. |
| Pemeriksaan urutan | `issorted()` | Memeriksa keterurutan data. |
| Pencarian biner | `searchsorted()` | Menemukan rentang indeks suatu nilai. |
| Pencarian posisi | `searchsortedfirst()` dan `searchsortedlast()` | Menentukan posisi pencarian atau penyisipan. |
| Pemeriksaan keberadaan | `insorted()` | Memeriksa apakah nilai terdapat dalam koleksi terurut. |
| Pengurutan parsial | `partialsort()` | Mengambil posisi tertentu tanpa mengurutkan seluruh data. |
| Algoritma khusus | `InsertionSort`, `MergeSort`, `QuickSort` | Memilih metode pengurutan. |
| Aturan pengurutan | `Base.Order` | Mengatur cara elemen dibandingkan dan diurutkan. |

Hal penting yang perlu diingat:
- Gunakan `sort()` jika data asli harus tetap dipertahankan.
- Gunakan `sort!()` jika perubahan langsung pada data asli memang diinginkan.
- Gunakan `sortperm()` jika membutuhkan urutan indeks.
- Gunakan `sortslices()` untuk mengurutkan irisan array multidimensi.
- Gunakan fungsi pencarian biner pada koleksi yang sudah terurut.
- Gunakan pengurutan parsial jika hanya membutuhkan beberapa posisi hasil pengurutan.

## Specifications

- **Bahasa pemrograman:** Julia.
- **Dokumentasi acuan:** Julia v1 Documentation.
- **Modul utama:** `Base.Sort` dan `Base.Order`.
- **Jenis data:** Koleksi seperti vektor, array multidimensi, dan jenis koleksi lain yang didukung fungsi terkait.
- **Arah pengurutan default:** Menaik berdasarkan aturan `isless`.
- **Pengurutan terbalik:** Menggunakan `rev=true` atau aturan pengurutan terbalik.
- **Pengurutan langsung:** Menggunakan fungsi yang diakhiri tanda seru (`!`).
- **Pengurutan stabil:** Algoritma default menjamin kestabilan sejak Julia 1.9.
- **Fitur tambahan:** Dukungan terhadap `NTuple` dan beberapa iterator tertentu berkembang pada versi Julia yang lebih baru, termasuk Julia 1.12 dan 1.13.

## Compatibility

| Fitur | Keterangan |
|---|---|
| `sort()` | Tersedia pada Julia. |
| `sort!()` | Tersedia pada Julia. |
| `sortperm()` | Tersedia pada Julia. |
| `sortslices()` | Tersedia pada Julia. |
| `issorted()` | Tersedia pada Julia. |
| `searchsorted()` | Tersedia pada Julia. |
| `partialsort()` | Tersedia pada Julia. |
| `InsertionSort` | Tersedia melalui `Base.Sort`. |
| `MergeSort` | Tersedia melalui `Base.Sort`. |
| `QuickSort` | Tersedia melalui `Base.Sort`. |
| `PartialQuickSort` | Tersedia melalui `Base.Sort`. |
| `Base.Order` | Menyediakan aturan pengurutan alternatif. |

Catatan: Dukungan terhadap tipe koleksi dan iterator tertentu dapat berbeda antarversi Julia. Periksa dokumentasi versi yang digunakan untuk memastikan ketersediaan fitur.

## Reference

JuliaLang. (n.d.). Getting started. Julia documentation. [https://docs.julialang.org/en/v1/manual/getting-started/
