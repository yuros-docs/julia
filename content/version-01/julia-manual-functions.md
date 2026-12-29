---
date: 2026-12-27T09:00:00+07:00
title: "Julia Functions"
group: "Julia"
sorts: 22
terms: "programming"
owner: "Pasha Haikal Rabbaani"
description: "Explanation of functions in Julia: definition, arguments, return values, anonymous functions, destructuring, varargs, composition, and dot syntax."
---

## General

Dalam bahasa pemrograman Julia, fungsi merupakan sebuah objek yang memetakan *tuple* dari nilai argumen ke sebuah nilai kembali (*return value*). Fungsi pada Julia bukanlah fungsi matematika murni, karena dapat mengubah dan dipengaruhi oleh kondisi global program. Sintaks dasar untuk mendefinisikan fungsi di Julia adalah:

```julia
julia> function f(x, y)
           x + y
       end
f (generic function with 1 method)
```

Fungsi ini menerima dua argumen `x` dan `y` dan mengembalikan nilai dari ekspresi terakhir yang dievaluasi, yaitu `x + y`.

Terdapat sintaks kedua yang lebih ringkas untuk mendefinisikan fungsi di Julia. Deklarasi fungsi tradisional di atas setara dengan bentuk penugasan (*"assignment form"*) yang ringkas seperti:

```julia
julia> f(x, y) = x + y
f (generic function with 1 method)
```

Dalam bentuk penugasan, isi (*body*) fungsi harus berupa satu ekspresi tunggal, meskipun ekspresi tersebut dapat berupa ekspresi gabungan (*compound expression*). Definisi fungsi yang pendek dan sederhana sangat umum di Julia. Oleh karena itu, sintaks fungsi pendek sangat idiomatis dan dengan signifikan mengurangi pengetikan maupun gangguan visual.

Sebuah fungsi dipanggil menggunakan sintaks tanda kurung tradisional:

```julia
julia> f(2, 3)
5
```

Tanpa tanda kurung, ekspresi `f` merujuk pada objek fungsi itu sendiri, dan dapat diteruskan atau disimpan ke variabel lain seperti nilai lainnya:

```julia
julia> g = f;

julia> g(2, 3)
5
```

Sama seperti variabel, karakter Unicode juga dapat digunakan sebagai nama fungsi:

```julia
julia> ∑(x, y) = x + y
∑ (generic function with 1 method)

julia> ∑(2, 3)
5
```

### Perilaku Argument Passing
Argumen fungsi di Julia mengikuti konvensi yang sering disebut *pass-by-sharing*, yang berarti nilai tidak disalin saat diteruskan ke fungsi. Argumen fungsi bertindak sebagai pengikatan variabel baru ("nama" baru yang dapat merujuk pada nilai), mirip seperti dengan penugasan `argument_name = argument_value`, sehingga objek yang dirujuk identik dengan nilai yang diteruskan. Modifikasi pada nilai yang bersifat *mutable* (seperti `Array`) yang dilakukan di dalam fungsi akan terlihat oleh pemanggilnya. (Perilaku ini sama seperti yang ditemukan di Scheme, sebagian besar Lisp, Python, Ruby, dan Perl, serta bahasa dinamis lainnya.)

Sebagai contoh, pada fungsi

```julia
function f(x, y)
    x[1] = 42    # memodifikasi x
    y = 7 + y    # pengikatan baru untuk y, tidak ada mutasi
    return y
end
```

Pernyataan `x[1] = 42` memodifikasi objek `x`, sehingga perubahan ini akan terlihat pada *array* yang diteruskan oleh pemanggil untuk argumen tersebut. Di lain sisi, penugasan `y = 7 + y` mengubah pengikatan ("nama") `y` agar merujuk pada nilai baru `7 + y`, alih-alih memodifikasi objek asli yang dirujuk oleh `y`, sehingga tidak mengubah argumen terkait yang diteruskan oleh pemanggil. Hal ini terlihat saat kita memanggil `f(x, y)`:

```julia
julia> a = [4, 5, 6]
3-element Vector{Int64}:
 4
 5
 6

julia> b = 3
3

julia> f(a, b) # mengembalikan 7 + b == 10
10

julia> a  # a[1] diubah menjadi 42 oleh f
3-element Vector{Int64}:
 42
  5
  6

julia> b  # tidak berubah
3
```

Sebagai konvensi umum di Julia (bukan syarat sintaks), fungsi seperti ini biasanya diberi nama `f!(x, y)` alih-alih `f(x, y)`, sebagai pengingat visual di tempat pemanggilan bahwa setidaknya salah satu argumen (sering kali yang pertama) sedang dimodifikasi.

>**Shared memory between arguments** Perilaku fungsi yang memodifikasi bisa menjadi tidak terduga ketika argumen yang dimodifikasi berbagi memori dengan argumen lain, situasi yang dikenal sebagai *aliasing* (misalnya ketika salah satunya adalah *view* dari yang lain). Kecuali fungsi *docstring* secara eksplisit menyatakan bahwa *aliasing* menghasilkan hasil yang diharapkan, merupakan tanggung jawab pemanggil untuk memastikan perilaku yang benar pada input tersebut.

### Deklarasi Argument-type
Kamu dapat mendeklarasikan tipe argumen fungsi dengan menambahkan `::TypeName` di belakang nama argumen, seperti biasa pada deklarasi tipe di Julia. Sebagai contoh, fungsi berikut menghitung bilangan Fibonacci secara rekursif:

```julia
fib(n::Integer) = n ≤ 2 ? one(n) : fib(n-1) + fib(n-2)
```

dan spesifikasi `::Integer` berarti fungsi tersebut hanya dapat dipanggil ketika `n` merupakan subtipe dari tipe abstrak `Integer`.

Deklarasi tipe argumen biasanya tidak memengaruhi performa: terlepas dari tipe argumen apa yang dideklarasikan (atau tidak sama sekali), Julia akan mengompilasi versi khusus fungsi untuk tipe argumen aktual yang diteruskan oleh pemanggil. Misalnya, memanggil `fib(1)` akan memicu kompilasi versi khusus `fib` yang dioptimalkan untuk argumen `Int`, yang kemudian digunakan ulang jika `fib(7)` atau `fib(15)` dipanggil. Alasan paling umum untuk mendeklarasikan tipe argumen di Julia adalah:

* **Dispatch:** Kamu dapat memiliki beberapa versi (*"methods"*) dari sebuah fungsi untuk tipe argumen yang berbeda, di mana tipe argumen digunakan untuk menentukan implementasi mana yang dipanggil. Misalnya, mengimplementasikan `fib(x::Number) = ...` yang bekerja untuk tipe `Number` apa pun menggunakan rumus Binet.
* **Correctness:** Deklarasi tipe berguna jika fungsimu hanya mengembalikan hasil yang benar untuk tipe argumen tertentu. Misalnya, jika kita menghilangkan tipe argumen dan menulis `fib(n) = n ≤ 2 ? one(n) : fib(n-1) + fib(n-2)`, maka `fib(1.5)` akan diam-diam memberikan jawaban yang tidak masuk akal yaitu `1.0`.
* **Clarity:** Deklarasi tipe berfungsi sebagai bentuk dokumentasi mengenai argumen yang diharapkan.

Namun, kesalahan umum yang sering terjadi adalah terlalu membatasi tipe argumen, yang dapat membatasi penerapan fungsi secara tidak perlu dan mencegahnya digunakan kembali dalam situasi yang tidak terduga. Contohnya, fungsi `fib(n::Integer)` di atas bekerja sama baiknya untuk argumen `Int` maupun `BigInt` (*arbitrary-precision integers*), yang sangat berguna karena bilangan Fibonacci tumbuh sangat cepat dan akan segera mengalami *overflow* pada tipe presisi tetap seperti `Int`. Jika kita mendeklarasikannya sebagai `fib(n::Int)`, penggunaan untuk `BigInt` akan tercegah tanpa alasan. Secara umum, gunakan tipe abstrak paling umum yang berlaku untuk argumen, dan jika ragu, hilangkan saja deklarasi tipe argumen. Kamu selalu dapat menambahkannya nanti jika diperlukan tanpa mengorbankan performa atau fungsionalitas.

### Kata Kunci `return`
Nilai yang dikembalikan oleh sebuah fungsi adalah nilai dari ekspresi terakhir yang dievaluasi—secara default merupakan ekspresi terakhir di dalam blok definisi fungsi. Pada contoh fungsi `f` sebelumnya, nilai tersebut adalah hasil dari `x + y`. Sebagai alternatif, seperti di banyak bahasa pemrograman lain, kata kunci `return` membuat fungsi langsung berhenti dan mengembalikan nilai dari ekspresi yang diberikan:

```julia
function g(x, y)
    return x * y
    x + y
end
```

Karena definisi fungsi dapat dimasukkan ke dalam sesi interaktif (REPL), kita mudah membandingkan keduanya:

```julia
julia> f(x, y) = x + y
f (generic function with 1 method)

julia> function g(x, y)
           return x * y
           x + y
       end
g (generic function with 1 method)

julia> f(2, 3)
5

julia> g(2, 3)
6
```

Pada isi fungsi yang murni linear seperti `g`, penggunaan `return` tersebut tidak berguna karena `x + y` tidak akan pernah dievaluasi; kita cukup menjadikan `x * y` sebagai ekspresi terakhir dan menghilangkan `return`. Tapi, jika dikombinasikan dengan alur kontrol (*control flow*), `return` menjadi berguna. Contoh fungsi untuk menghitung panjang sisi miring (*hipotenusa*) segitiga siku-siku dengan sisi `x` dan `y` sembari menghindari *overflow*:

```julia
julia> function hypot(x, y)
           x = abs(x)
           y = abs(y)
           if x > y
               r = y/x
               return x*sqrt(1 + r*r)
           end
           if y == 0
               return float(x)
           end
           r = x/y
           return y*sqrt(1 + r*r)
       end
hypot (generic function with 1 method)

julia> hypot(3, 4)
5.0
```

Terdapat tiga titik pengembalian yang mungkin dari fungsi ini, yang mengembalikan nilai berbeda tergantung pada nilai `x` dan `y`. Kata kunci `return` pada baris terakhir sebenarnya bisa dihilangkan karena sudah menjadi ekspresi terakhir.

### Tipe Kembalian

Tipe kembalian dapat ditentukan pada deklarasi fungsi menggunakan operator `::`. Ini akan mengonversi nilai kembalian ke tipe yang ditentukan:

```julia
julia> function g(x, y)::Int8
           return x * y
       end;

julia> typeof(g(1, 2))
Int8
```

Fungsi ini akan selalu mengembalikan `Int8` terlepas dari tipe data `x` dan `y`. 

Deklarasi tipe kembalian jarang digunakan di Julia: Secara umum, sebaiknya tulis fungsi yang *type-stable* sehingga kompilator Julia dapat menyimpulkan tipe kembalian secara otomatis.

### Mengembalikan `nothing`
Untuk fungsi yang tidak perlu mengembalikan nilai (fungsi yang hanya digunakan untuk efek samping), konvensi di Julia adalah mengembalikan nilai `nothing`:

```julia
function printx(x)
    println("x = $x")
    return nothing
end
```

`nothing` bukanlah kata kunci di Julia, melainkan sebuah objek *singleton* bertipe `Nothing`. Pada contoh di atas, baris `return nothing` sebenarnya berlebihan karena `println` sendiri sudah mengembalikan `nothing`.

Terdapat dua bentuk singkat untuk `return nothing`: kata kunci `return` saja secara implisit mengembalikan `nothing`, atau kamu bisa menulis `nothing` saja di baris terakhir. Pemilihan di antara ketiganya sepenuhnya masalah gaya penulisan kode.

### Operators Adalah Functions
Di Julia, sebagian besar operator sebenarnya hanyalah fungsi biasa yang mendukung sintaks khusus. (Pengecualiannya adalah operator dengan semantik evaluasi khusus seperti `&&` dan `||`, karena evaluasi *short-circuit* mengharuskan operannya tidak dievaluasi sebelum operator dijalankan.) Oleh karena itu, kamu bisa memanggilnya dengan daftar argumen di dalam tanda kurung seperti fungsi lainnya:

```julia
julia> 1 + 2 + 3
6

julia> +(1, 2, 3)
6
```

Bentuk infiks (`1 + 2 + 3`) sepenuhnya setara dengan bentuk pemanggilan fungsi—secara internal, bentuk infiks diparsing menjadi pemanggilan fungsi tersebut. Ini juga berarti kamu dapat menugaskan dan meneruskan operator seperti `+` dan `*` layaknya nilai fungsi lainnya:

```julia
julia> f = +;

julia> f(1, 2, 3)
6
```

Namun, di bawah nama alias `f`, fungsi tersebut tidak mendukung notasi infiks.

### Operators dengan Nama Spesial
Beberapa ekspresi khusus di Julia berkorespondensi dengan pemanggilan fungsi yang memiliki nama tidak intuitif:

| Ekspresi | Pemanggilan Fungsi |
| :--- | :--- |
| `[A B C ...]` | `hcat` |
| `[A; B; C; ...]` | `vcat` |
| `[A B; C D; ...]` | `hvcat` |
| `[A; B;; C; D;; ...]` | `hvncat` |
| `A'` | `adjoint` |
| `A[i]` | `getindex` |
| `A[i] = x` | `setindex!` |
| `A.n` | `getproperty` |
| `A.n = x` | `setproperty!` |

> **Catatan:** Ekspresi yang mirip dengan `[A; B;; C; D;; ...]` namun memiliki lebih dari dua tanda `;` berurutan juga berkorespondensi dengan pemanggilan `hvncat`.

### Fungsi Anonim
Fungsi di Julia adalah *first-class objects*: dapat ditugaskan ke variabel, dipanggil dengan sintaks pemanggilan fungsi standar dari variabel tersebut, digunakan sebagai argumen, dan dikembalikan sebagai nilai. Fungsi juga dapat dibuat secara anonim (tanpa nama) menggunakan salah satu dari dua sintaks berikut:

```julia
julia> x -> x^2 + 2x - 1
#2 (generic function with 1 method)

julia> function (x)
           x^2 + 2x - 1
       end
#5 (generic function with 1 method)
```

Masing-masing pernyataan membuat fungsi yang menerima satu argumen `x` dan mengembalikan nilai polinomial `x^2 + 2x - 1`. Hasilnya adalah *generic function* dengan nama buatan kompilator berdasarkan penomoran berurutan.

Penggunaan utama fungsi anonim adalah meneruskannya sebagai argumen ke fungsi lain, seperti `map`:

```julia
julia> map(round, [1.2, 3.5, 1.7])
3-element Vector{Float64}:
 1.0
 4.0
 2.0

julia> map(x -> x^2 + 2x - 1, [1, 3, -1])
3-element Vector{Int64}:
  2
 14
 -2
```

Fungsi anonim yang menerima beberapa argumen sekaligus dapat ditulis dengan sintaks `(x,y,z)->2x+y-z`.

Deklarasi tipe argumen pada fungsi anonim bekerja sama seperti pada fungsi bernama, misalnya `x::Integer->2x`. Namun, tipe kembalian (*return type*) dari fungsi anonim tidak dapat ditentukan.

Fungsi anonim tanpa argumen (*zero-argument*) dapat ditulis sebagai `()->2+2`. Gagasan tentang fungsi tanpa argumen mungkin terasa aneh, tetapi sangat berguna pada situasi di mana sebuah hasil tidak dapat (atau tidak seharusnya) dihitung sebelumnya. Sebagai contoh, Julia memiliki fungsi tanpa argumen `time` yang mengembalikan waktu saat ini dalam satuan detik; dengan demikian, `seconds = ()->round(Int, time())` adalah fungsi anonim yang mengembalikan waktu tersebut yang dibulatkan ke bilangan bulat terdekat dan ditugaskan ke variabel `seconds`. Setiap kali fungsi anonim ini dipanggil sebagai `seconds()`, waktu saat ini akan dihitung ulang dan dikembalikan.

### Tuples
Julia memiliki struktur data bawaan bernama *tuple* yang erat kaitannya dengan argumen dan nilai kembalian fungsi. *Tuple* adalah wadah berukuran tetap yang dapat menyimpan nilai apa saja, namun tidak dapat diubah (*immutable*). *Tuple* dibuat dengan koma dan tanda kurung, serta diakses melalui pengindeksan:

```julia
julia> (1, 1+1)
(1, 2)

julia> (1,)
(1,)

julia> x = (0.0, "hello", 6*7)
(0.0, "hello", 42)

julia> x[2]
"hello"
```

*Tuple* dengan panjang 1 wajib ditulis dengan koma `(1,)`, karena `(1)` hanya dianggap sebagai nilai dalam tanda kurung biasa. `()` merepresentasikan *tuple* kosong (panjang 0).

### Named Tuples
Komponen di dalam *tuple* dapat diberi nama secara opsional untuk membentuk *named tuple*:

```julia
julia> x = (a=2, b=1+2)
(a = 2, b = 3)

julia> x[1]
2

julia> x.a
2
```

*Field* pada *named tuple* dapat diakses menggunakan nama melalui sintaks titik (`x.a`), selain sintaks pengindeksan biasa (`x[1]` atau `x[:a]`).

### Destructuring Assignment dan Multiple Return Values
Daftar variabel yang dipisahkan koma (opsional dibungkus tanda kurung) dapat diletakkan di sisi kiri penugasan (*assignment*): nilai di sisi kanan akan dibongkar (*destructured*) dengan mengiterasi dan menugaskannya ke setiap variabel secara berurutan:

```julia
julia> (a, b, c) = 1:3
1:3

julia> b
2
```

Nilai di sisi kanan harus berupa iterator yang panjangnya minimal sama dengan jumlah variabel di sisi kiri (elemen berlebih akan diabaikan).

Hal ini sering digunakan untuk mengembalikan beberapa nilai dari fungsi menggunakan *tuple*:

```julia
julia> function foo(a, b)
           a+b, a*b
       end
foo (generic function with 1 method)
```

Jika kamu memanggil pada *interactive session* tanpa menugaskan nilai kembalian ke variabel mana pun, kamu akan menemukan *tuple* dikembalikan:

```julia
julia> foo(2, 3)
(5, 6)
```
*Destructuring assignment* mengambil masing-masing nilai ke dalam sebuah variabel:

```julia
julia> x, y = foo(2, 3)
(5, 6)

julia> x
5

julia> y
6
```

Penggunaan umum lainnya adalah menukar nilai variabel:

```julia
julia> y, x = x, y
(5, 6)

julia> x
6

julia> y
5
```

Jika hanya sebagian elemen yang dibutuhkan, konvensinya adalah menugaskan elemen yang diabaikan ke garis bawah `_`:

```julia
julia> _, _, _, d = 1:10
1:10

julia> d
4
```

Ekspresi sisi kiri yang valid lainnya juga dapat digunakan (memanggil `setindex!` atau `setproperty!`, atau melakukan *destructuring* rekursif):

```julia
julia> X = zeros(3);

julia> X[1], (a, b) = (1, (2, 3))
(1, (2, 3))

julia> X
3-element Vector{Float64}:
 1.0
 0.0
 0.0

julia> a
2

julia> b
3
```

### Slurping

Memerlukan Julia 1.6. Jika simbol terakhir di sisi kiri diberi akhiran `...` (*slurping*), simbol tersebut akan menerima koleksi atau *lazy iterator* dari sisa elemen di sisi kanan:

```julia
julia> a, b... = "hello"
"hello"

julia> a
'h': ASCII/Unicode U+0068 (category Ll: Letter, lowercase)

julia> b
"ello"

julia> a, b... = Iterators.map(abs2, 1:4)
Base.Generator{UnitRange{Int64}, typeof(abs2)}(abs2, 1:4)

julia> a
1

julia> b
Base.Iterators.Rest{Base.Generator{UnitRange{Int64}, typeof(abs2)}, Int64}(Base.Generator{UnitRange{Int64}, typeof(abs2)}(abs2, 1:4), 1)
```

Mulai Julia 1.9, *slurping* dalam penugasan dapat diletakkan di posisi mana pun dan selalu bersifat *eager* (diimplementasikan melalui `Base.split_rest`):

```julia
julia> a, b..., c = 1:5
1:5

julia> a
1

julia> b
3-element Vector{Int64}:
 2
 3
 4

julia> c
5

julia> front..., tail = "Hi!"
"Hi!"

julia> front
"Hi"

julia> tail
'!': ASCII/Unicode U+0021 (category Po: Punctuation, other)
```

Untuk definisi fungsi variadik, *slurping* tetap hanya diizinkan di posisi terakhir. Namun, aturan ini tidak berlaku untuk *destructuring* argumen tunggal:

```julia
julia> f(x..., y) = x
ERROR: syntax: invalid "..." on non-final argument
Stacktrace:
[...]

julia> f((x..., y)) = x
f (generic function with 1 method)

julia> f((1, 2, 3))
(1, 2)
```

### Property Destructuring
Alih-alih melakukan *destructuring* berdasarkan iterasi, sisi kanan dari penugasan (*assignment*) juga dapat dibongkar menggunakan nama properti. Sintaks ini mengikuti pola `NamedTuple`, dan bekerja dengan menugaskan setiap variabel di sisi kiri dengan properti dari sisi kanan yang memiliki nama sama menggunakan `getproperty`:

```julia
julia> (; b, a) = (a=1, b=2, c=3)
(a = 1, b = 2, c = 3)

julia> a
1

julia> b
2
```

### Argument Destructuring
Fitur *destructuring* juga dapat digunakan langsung di dalam argumen fungsi. Jika nama argumen fungsi ditulis sebagai *tuple* (misalnya `(x, y)`) alih-alih satu simbol saja, maka penugasan `(x, y) = argument` akan disisipkan secara otomatis:

```julia
julia> minmax(x, y) = (y < x) ? (y, x) : (x, y)
minmax (generic function with 1 method)

julia> gap((min, max)) = max - min
gap (generic function with 1 method)

julia> gap(minmax(10, 2))
8
```

Perhatikan tanda kurung tambahan pada definisi `gap`. Tanpa tanda kurung tersebut, `gap` akan dianggap sebagai fungsi dua argumen dan contoh di atas tidak akan berjalan.

Demikian pula, *property destructuring* juga dapat digunakan pada argumen fungsi:

```julia
julia> foo((; x, y)) = x + y
foo (generic function with 1 method)

julia> foo((x=1, y=2))
3

julia> struct A
           x
           y
       end

julia> foo(A(3, 4))
7
```

Untuk fungsi anonim, melakukan *destructuring* pada satu argumen memerlukan tambahan tanda koma:

```julia
julia> map(((x, y),) -> x + y, [(1, 2), (3, 4)])
2-element Vector{Int64}:
 3
 7
```

### Fungsi Varargs

Seringannya terasa lebih nyaman untuk dapat menulis fungsi yang menerima jumlah argumen yang bebas (*arbitrary*). Fungsi seperti ini secara tradisional dikenal sebagai fungsi "varargs", yang merupakan singkatan dari *"variable number of arguments"* (jumlah argumen variabel). Anda dapat mendefinisikan fungsi varargs dengan mengikuti argumen posisional terakhir dengan sebuah elipsis (`...`):

```julia
julia> bar(a, b, x...) = (a, b, x)
bar (generic function with 1 method)
```

Variabel `a` dan `b` terikat pada dua nilai argumen pertama seperti biasa, dan variabel `x` terikat pada koleksi yang dapat diiterasi (*iterable collection*) yang berisi nol atau lebih nilai yang diteruskan ke `bar` setelah dua argumen pertamanya:

```julia
julia> bar(1, 2)
(1, 2, ())

julia> bar(1, 2, 3)
(1, 2, (3,))

julia> bar(1, 2, 3, 4)
(1, 2, (3, 4))

julia> bar(1, 2, 3, 4, 5, 6)
(1, 2, (3, 4, 5, 6))
```

Dalam semua kasus ini, `x` terikat pada sebuah *tuple* dari nilai-nilai sisa yang diteruskan ke `bar`.

Dimungkinkan untuk membatasi jumlah nilai yang diteruskan sebagai argumen variabel; hal ini akan dibahas nanti di bagian *Parametrically-constrained Varargs methods*.

Di sisi lain, sering kali berguna untuk melakukan "splat" (menguraikan) nilai-nilai yang terdapat di dalam koleksi *iterable* ke dalam sebuah pemanggilan fungsi sebagai argumen-argumen individual. Untuk melakukannya, kita juga menggunakan `...` tetapi di dalam pemanggilan fungsinya:

```julia
julia> x = (3, 4)
(3, 4)

julia> bar(1, 2, x...)
(1, 2, (3, 4))
```

Dalam kasus ini, sebuah *tuple* nilai disisipkan ke dalam pemanggilan varargs tepat di tempat argumen variabel berada. Namun, hal ini tidak selalu harus demikian:

```julia
julia> x = (2, 3, 4)
(2, 3, 4)

julia> bar(1, x...)
(1, 2, (3, 4))

julia> x = (1, 2, 3, 4)
(1, 2, 3, 4)

julia> bar(x...)
(1, 2, (3, 4))
```

Objek *iterable* yang di-*splat* ke dalam pemanggilan fungsi tidak harus berupa *tuple*:

```julia
julia> x = [3, 4]
2-element Vector{Int64}:
 3
 4

julia> bar(1, 2, x...)
(1, 2, (3, 4))

julia> x = [1, 2, 3, 4]
4-element Vector{Int64}:
 1
 2
 3
 4

julia> bar(x...)
(1, 2, (3, 4))
```

Selain itu, fungsi yang menerima argumen yang di-*splat* tidak harus berupa fungsi varargs (meskipun sering kali memang demikian):

```julia
julia> baz(a, b) = a + b;

julia> args = [1, 2]
2-element Vector{Int64}:
 1
 2

julia> baz(args...)
3

julia> args = [1, 2, 3]
3-element Vector{Int64}:
 1
 2
 3

julia> baz(args...)
ERROR: MethodError: no method matching baz(::Int64, ::Int64, ::Int64)
The function `baz` exists, but no method is defined for this combination of argument types.

Closest candidates are:
  baz(::Any, ::Any)
   @ Main none:1

Stacktrace:
[...]
```

Seperti yang dapat dilihat, jika jumlah elemen yang ada di dalam wadah yang di-*splat* salah, maka pemanggilan fungsi akan gagal, sama seperti jika terlalu banyak argumen yang diberikan secara eksplisit.


### Arguments Opsional

Sering kali memungkinkan untuk menyediakan nilai bawaan (*default*) yang masuk akal untuk argumen fungsi. Hal ini dapat menghemat waktu pengguna agar tidak harus meneruskan setiap argumen pada setiap pemanggilan. Sebagai contoh, fungsi `Date(y, [m, d])` dari modul `Dates` membentuk sebuah tipe `Date` untuk tahun `y`, bulan `m`, dan hari `d` yang diberikan. Namun, argumen `m` dan `d` bersifat opsional dan nilai bawaannya adalah `1`. Perilaku ini dapat dinyatakan secara ringkas sebagai berikut:

```julia
julia> using Dates

julia> function date(y::Int64, m::Int64=1, d::Int64=1)
           err = Dates.validargs(Date, y, m, d)
           err === nothing || throw(err)
           return Date(Dates.UTD(Dates.totaldays(y, m, d)))
       end
date (generic function with 3 methods)
```

Perhatikan bahwa definisi ini memanggil *method* lain dari fungsi `Date` yang menerima satu argumen bertipe `UTInstant{Day}`.

Dengan definisi ini, fungsi dapat dipanggil dengan satu, dua, atau tiga argumen, dan nilai `1` secara otomatis diteruskan ketika hanya satu atau dua argumen yang ditentukan:

```julia
julia> date(2000, 12, 12)
2000-12-12

julia> date(2000, 12)
2000-12-01

julia> date(2000)
2000-01-01
```

Argumen opsional sebenarnya hanyalah sintaks yang praktis untuk menulis beberapa definisi *method* dengan jumlah argumen yang berbeda (lihat *Note on Optional and keyword Arguments*). Hal ini dapat diperiksa pada contoh fungsi `date` kita dengan memanggil fungsi `methods`:

```julia
julia> methods(date)
# 3 methods for generic function "date" from Main:
 [1] date(y::Int64, m::Int64, d::Int64)
     @ REPL[2]:1
 [2] date(y::Int64, m::Int64)
     @ REPL[2]:1
 [3] date(y::Int64)
     @ REPL[2]:1
```

### Keyword Arguments

Beberapa fungsi membutuhkan banyak argumen, atau memiliki banyak perilaku. Mengingat cara memanggil fungsi seperti itu bisa menjadi sulit. *Keyword arguments* dapat membuat antarmuka yang kompleks ini lebih mudah digunakan dan diperluas dengan memungkinkan argumen diidentifikasi berdasarkan nama, alih-alih hanya berdasarkan posisi.

Sebagai contoh, pertimbangkan sebuah fungsi `plot` yang menggambar garis. Fungsi ini mungkin memiliki banyak opsi, untuk mengontrol gaya garis, lebar, warna, dan sebagainya. Jika fungsi tersebut menerima *keyword arguments*, contoh pemanggilannya mungkin terlihat seperti `plot(x, y, width=2)`, di mana kita memilih untuk hanya menentukan lebar garis. Perhatikan bahwa hal ini memiliki dua tujuan. Pemanggilan tersebut lebih mudah dibaca, karena kita dapat memberi label pada argumen dengan maknanya. Hal ini juga memungkinkan untuk meneruskan subset mana pun dari sejumlah besar argumen, dalam urutan apa pun.

Fungsi dengan *keyword arguments* didefinisikan menggunakan tanda titik koma (`;`) pada *signature*-nya:

```julia
function plot(x, y; style="solid", width=1, color="black")
    ###
end
```

Saat fungsi dipanggil, tanda titik koma bersifat opsional: kita dapat memanggil `plot(x, y, width=2)` atau `plot(x, y; width=2)`, tetapi gaya yang pertama lebih umum. Tanda titik koma eksplisit hanya diperlukan untuk meneruskan *varargs* atau *computed keywords* seperti yang dijelaskan di bawah ini.

Nilai bawaan (*default*) dari *keyword argument* hanya dievaluasi saat diperlukan (ketika *keyword argument* terkait tidak diteruskan), dan dalam urutan kiri ke kanan. Oleh karena itu, ekspresi nilai bawaan dapat merujuk pada *keyword argument* sebelumnya.

Tipe dari *keyword arguments* dapat dibuat eksplisit sebagai berikut:

```julia
function f(; x::Int=1)
    ###
end
```

*Keyword arguments* juga dapat digunakan dalam fungsi *varargs*:

```julia
function plot(x...; style="solid")
    ###
end
```

*Keyword arguments* tambahan dapat dikumpulkan menggunakan `...`, seperti pada fungsi *varargs*:

```julia
function f(x; y=0, kwargs...)
    ###
end
```

Di dalam `f`, `kwargs` akan menjadi iterator *key-value* yang bersifat *immutable* di atas sebuah *named tuple*. *Named tuples* (serta kamus/*dictionaries* dengan *key* bertipe `Symbol`, dan iterator lain yang menghasilkan koleksi dua nilai dengan *symbol* sebagai nilai pertama) dapat diteruskan sebagai *keyword arguments* menggunakan tanda titik koma dalam sebuah pemanggilan, misalnya `f(x, z=1; kwargs...)`.

Jika sebuah *keyword argument* tidak diberi nilai bawaan dalam definisi *method*, maka argumen tersebut bersifat wajib: pengecualian `UndefKeywordError` akan dilempar jika pemanggil tidak memberinya nilai:

```julia
function f(x; y)
    ###
end
f(3, y=5) # ok, y is assigned
f(3)      # throws UndefKeywordError(:y)
```

Kita juga dapat meneruskan ekspresi `key => value` setelah tanda titik koma. Misalnya, `plot(x, y; :width => 2)` setara dengan `plot(x, y, width=2)`. Ini berguna dalam situasi di mana nama *keyword* dihitung pada saat *runtime*.

Ketika sebuah pengenal polos (*bare identifier*) atau ekspresi titik muncul setelah tanda titik koma, nama *keyword argument* tersirat dari pengenal atau nama *field* tersebut. Misalnya `plot(x, y; width)` setara dengan `plot(x, y; width=width)` dan `plot(x, y; options.width)` setara dengan `plot(x, y; width=options.width)`.

Sifat dari *keyword arguments* memungkinkan untuk menentukan argumen yang sama lebih dari sekali. Misalnya, dalam pemanggilan `plot(x, y; options..., width=2)`, mungkin saja struktur `options` juga berisi nilai untuk `width`. Dalam kasus seperti itu, kemunculan paling kanan yang diutamakan; dalam contoh ini, `width` dipastikan memiliki nilai `2`. Namun, menentukan *keyword argument* yang sama secara eksplisit beberapa kali, misalnya `plot(x, y, width=2, width=3)`, tidak diizinkan dan menghasilkan *syntax error*.

### Evaluation Scope dari Nilai Default

Ketika ekspresi nilai bawaan argumen opsional dan *keyword argument* dievaluasi, hanya argumen sebelumnya yang berada dalam cakupan (*scope*). Misalnya, diberikan definisi ini:

```julia
function f(x, a=b, b=1)
    ###
end
```

`b` pada `a=b` merujuk pada `b` di cakupan (*scope*) luar, bukan argumen `b` setelahnya.

### Do-Block Syntax untuk Function Arguments

Meneruskan fungsi sebagai argumen ke fungsi lain adalah teknik yang kuat, tetapi sintaksnya tidak selalu nyaman. Pemanggilan seperti itu sangat canggung untuk ditulis ketika argumen fungsi memerlukan banyak baris. Sebagai contoh, pertimbangkan pemanggilan `map` pada fungsi dengan beberapa kasus:

```julia
map(x->begin
           if x < 0 && iseven(x)
               return 0
           elseif x == 0
               return 1
           else
               return x
           end
       end,
    [A, B, C])
```

Julia menyediakan kata cadangan `do` untuk menulis ulang kode ini dengan lebih jelas:

```julia
map([A, B, C]) do x
    if x < 0 && iseven(x)
        return 0
    elseif x == 0
        return 1
    else
        return x
    end
end
```

Sintaks `do x` membuat fungsi anonim dengan argumen `x` dan meneruskan fungsi anonim tersebut sebagai argumen pertama ke fungsi "luar" - `map` dalam contoh ini. Demikian pula, `do a,b` akan membuat fungsi anonim dua argumen. Perhatikan bahwa `do (a,b)` akan membuat fungsi anonim satu argumen, yang argumennya berupa *tuple* untuk di-*destructure*. `do` polos akan mendeklarasikan bahwa apa yang mengikutinya adalah fungsi anonim dalam bentuk `() -> ...`.

Bagaimana argumen ini diinisialisasi bergantung pada fungsi "luar"; di sini, `map` akan secara berurutan mengatur `x` ke `A`, `B`, `C`, memanggil fungsi anonim pada masing-masingnya, sama seperti yang akan terjadi pada sintaks `map(func, [A, B, C])`.

Sintaks ini memudahkan penggunaan fungsi untuk memperluas bahasa secara efektif, karena pemanggilan terlihat seperti blok kode normal. Ada banyak kemungkinan penggunaan yang sangat berbeda dari `map`, seperti mengelola *state* sistem. Misalnya, ada versi `open` yang menjalankan kode yang memastikan file yang dibuka akhirnya ditutup:

```julia
open("outfile", "w") do io
    write(io, data)
end
```

Hal ini dicapai melalui definisi berikut:

```julia
function open(f::Function, args...)
    io = open(args...)
    try
        f(io)
    finally
        close(io)
    end
end
```

Di sini, `open` pertama-tama membuka file untuk ditulis dan kemudian meneruskan aliran keluaran (*output stream*) yang dihasilkan ke fungsi anonim yang Anda definisikan dalam blok `do ... end`. Setelah fungsi Anda keluar, `open` akan memastikan bahwa *stream* ditutup dengan benar, terlepas dari apakah fungsi Anda keluar secara normal atau melempar *exception*. (Konstruksi `try/finally` akan dijelaskan dalam *Control Flow*.)

Dengan sintaks blok `do`, ada baiknya memeriksa dokumentasi atau implementasi untuk mengetahui bagaimana argumen dari fungsi pengguna diinisialisasi.

Sebuah blok `do`, seperti fungsi dalam lainnya, dapat "menangkap" (*capture*) variabel dari cakupan (*scope*) yang melingkupinya. Misalnya, variabel `data` pada contoh `open...do` di atas ditangkap dari cakupan luar. Variabel yang ditangkap dapat menimbulkan tantangan performa seperti yang dibahas dalam *performance tips*.

### Function composition dan piping

Fungsi di Julia dapat digabungkan dengan cara mengomposisikan (*composing*) atau menyalurkan (*piping/chaining*) bersama-sama.

Komposisi fungsi adalah saat Anda menggabungkan fungsi bersama-sama dan menerapkan komposisi yang dihasilkan ke argumen. Anda menggunakan operator komposisi fungsi (`∘`) untuk mengomposisikan fungsi, sehingga `(f ∘ g)(args...; kw...)` sama dengan `f(g(args...; kw...))`.

Anda dapat mengetik operator komposisi di REPL dan editor yang dikonfigurasi dengan sesuai menggunakan `\circ<tab>`.

Sebagai contoh, fungsi `sqrt` dan `+` dapat dikomposisikan seperti ini:

```julia
julia> (sqrt ∘ +)(3, 6)
3.0
```

Ini menjumlahkan angka terlebih dahulu, lalu mencari akar kuadrat dari hasilnya.

Contoh berikutnya mengomposisikan tiga fungsi dan memetakan hasilnya ke sebuah *array* string:

```julia
julia> map(first ∘ reverse ∘ uppercase, split("you can compose functions like this"))
6-element Vector{Char}:
 'U': ASCII/Unicode U+0055 (category Lu: Letter, uppercase)
 'N': ASCII/Unicode U+004E (category Lu: Letter, uppercase)
 'E': ASCII/Unicode U+0045 (category Lu: Letter, uppercase)
 'S': ASCII/Unicode U+0053 (category Lu: Letter, uppercase)
 'E': ASCII/Unicode U+0045 (category Lu: Letter, uppercase)
 'S': ASCII/Unicode U+0053 (category Lu: Letter, uppercase)
```

*Function chaining* (terkadang disebut *"piping"* atau *"using a pipe"* untuk mengirim data ke fungsi berikutnya) adalah saat Anda menerapkan sebuah fungsi ke keluaran fungsi sebelumnya:

```julia
julia> 1:10 |> sum |> sqrt
7.416198487095663
```

Di sini, total yang dihasilkan oleh `sum` diteruskan ke fungsi `sqrt`. Komposisi yang setara adalah:

```julia
julia> (sqrt ∘ sum)(1:10)
7.416198487095663
```

Operator *pipe* juga dapat digunakan dengan *broadcasting*, sebagai `.|>`, untuk memberikan kombinasi yang berguna antara sintaks *chaining/piping* dan vektorisasi titik (dijelaskan di bawah).

```julia
julia> ["a", "list", "of", "strings"] .|> [uppercase, reverse, titlecase, length]
4-element Vector{Any}:
  "A"
  "tsil"
  "Of"
 7
```

Saat menggabungkan *pipe* dengan fungsi anonim, tanda kurung harus digunakan jika *pipe* berikutnya tidak ingin diparsing sebagai bagian dari tubuh fungsi anonim. Bandingkan:

```julia
julia> 1:3 .|> (x -> x^2) |> sum |> sqrt
3.7416573867739413

julia> 1:3 .|> x -> x^2 |> sum |> sqrt
3-element Vector{Float64}:
 1.0
 2.0
 3.0
```

### Dot Syntax untuk Vectorizing Functions

Dalam bahasa komputasi teknis, sudah umum untuk memiliki versi fungsi yang "tervektorisasi", yang hanya menerapkan fungsi `f(x)` yang diberikan ke setiap elemen *array* `A` untuk menghasilkan *array* baru melalui `f(A)`. Sintaks semacam ini nyaman untuk pemrosesan data, tetapi di bahasa lain vektorisasi juga sering diperlukan untuk performa: jika *loop* lambat, versi "tervektorisasi" dari suatu fungsi dapat memanggil kode pustaka cepat yang ditulis dalam bahasa tingkat rendah. Di Julia, fungsi tervektorisasi tidak diperlukan untuk performa, dan memang sering kali bermanfaat untuk menulis *loop* Anda sendiri (lihat *Performance Tips*), tetapi tetap nyaman digunakan. Oleh karena itu, fungsi Julia apa pun `f` dapat diterapkan elemen demi elemen ke *array* (atau koleksi lain) apa pun dengan sintaks `f.(A)`. Misalnya, `sin` dapat diterapkan ke semua elemen di dalam vektor `A` seperti ini:

```julia
julia> A = [1.0, 2.0, 3.0]
3-element Vector{Float64}:
 1.0
 2.0
 3.0

julia> sin.(A)
3-element Vector{Float64}:
 0.8414709848078965
 0.9092974268256817
 0.1411200080598672
```

Tentu saja, Anda dapat menghilangkan titik jika Anda menulis *method* "vektor" khusus dari `f`, misalnya melalui `f(A::AbstractArray) = map(f, A)`, dan ini sama efisiennya dengan `f.(A)`. Keuntungan dari sintaks `f.(A)` adalah fungsi mana yang dapat divektorisasi tidak perlu diputuskan sebelumnya oleh penulis pustaka.

Secara lebih umum, `f.(args...)` sebenarnya setara dengan `broadcast(f, args...)`, yang memungkinkan Anda beroperasi pada banyak *array* (bahkan dengan bentuk berbeda), atau campuran *array* dan skalar (lihat *Broadcasting*). Misalnya, jika Anda memiliki `f(x, y) = 3x + 4y`, maka `f.(pi, A)` akan mengembalikan *array* baru yang terdiri dari `f(pi, a)` untuk setiap `a` di `A`, dan `f.(vector1, vector2)` akan mengembalikan vektor baru yang terdiri dari `f(vector1[i], vector2[i])` untuk setiap indeks `i` (melempar *exception* jika vektor memiliki panjang berbeda).

```julia
julia> f(x, y) = 3x + 4y;

julia> A = [1.0, 2.0, 3.0];

julia> B = [4.0, 5.0, 6.0];

julia> f.(pi, A)
3-element Vector{Float64}:
 13.42477796076938
 17.42477796076938
 21.42477796076938

julia> f.(A, B)
3-element Vector{Float64}:
 19.0
 26.0
 33.0
```

*Keyword arguments* tidak di-*broadcast*, melainkan hanya diteruskan ke setiap pemanggilan fungsi. Misalnya, `round.(x, digits=3)` setara dengan `broadcast(x -> round(x, digits=3), x)`.

Selain itu, pemanggilan `f.(args...)` bersarang digabungkan (*fused*) menjadi satu *loop broadcast*. Misalnya, `sin.(cos.(X))` setara dengan `broadcast(x -> sin(cos(x)), X)`, mirip dengan `[sin(cos(x)) for x in X]`: hanya ada satu *loop* di atas `X`, dan satu *array* yang dialokasikan untuk hasilnya. [Sebaliknya, `sin(cos(X))` dalam bahasa "tervektorisasi" tipikal pertama-tama akan mengalokasikan satu *array* sementara untuk `tmp=cos(X)`, dan kemudian menghitung `sin(tmp)` dalam *loop* terpisah, mengalokasikan *array* kedua.] Fusi *loop* ini bukanlah optimasi kompilator yang mungkin terjadi atau mungkin tidak, melainkan jaminan sintaktis setiap kali pemanggilan `f.(args...)` bersarang ditemui. Secara teknis, fusi berhenti segera setelah pemanggilan fungsi "non-titik" ditemui; misalnya, dalam `sin.(sort(cos.(X)))`, *loop* `sin` dan `cos` tidak dapat digabungkan karena fungsi `sort` di antaranya.

Terakhir, efisiensi maksimum biasanya dicapai ketika *array* keluaran dari operasi tervektorisasi sudah dipra-alokasikan (*pre-allocated*), sehingga pemanggilan berulang tidak mengalokasikan *array* baru terus-menerus untuk hasilnya (lihat *Pre-allocate outputs*). Sintaks yang nyaman untuk ini adalah `X .= ...`, yang setara dengan `broadcast!(identity, X, ...)` kecuali bahwa, seperti di atas, *loop* `broadcast!` digabungkan dengan pemanggilan "titik" bersarang apa pun. Misalnya, `X .= sin.(Y)` setara dengan `broadcast!(sin, X, Y)`, menimpa `X` dengan `sin.(Y)` secara *in-place*. Jika sisi kiri adalah ekspresi pengindeksan *array*, misalnya `X[begin+1:end] .= sin.(Y)`, maka itu diterjemahkan menjadi `broadcast!` pada sebuah *view*, misalnya `broadcast!(sin, view(X, firstindex(X)+1:lastindex(X)), Y)`, sehingga sisi kiri diperbarui secara *in-place*.

Karena menambahkan titik ke banyak operasi dan pemanggilan fungsi dalam sebuah ekspresi bisa membosankan dan menghasilkan kode yang sulit dibaca, makro `@.` disediakan untuk mengubah setiap pemanggilan fungsi, operasi, dan penugasan dalam sebuah ekspresi menjadi versi "bertitik".

```julia
julia> Y = [1.0, 2.0, 3.0, 4.0];

julia> X = similar(Y); # pra-alokasi array keluaran

julia> @. X = sin(cos(Y)) # setara dengan X .= sin.(cos.(Y))
4-element Vector{Float64}:
  0.5143952585235492
 -0.4042391538522658
 -0.8360218615377305
 -0.6080830096407656
```

Operator biner (atau uner) seperti `.+` ditangani dengan mekanisme yang sama: operator tersebut setara dengan pemanggilan *broadcast* dan digabungkan dengan pemanggilan "titik" bersarang lainnya. `X .+= Y` dan seterusnya setara dengan `X .= X .+ Y` dan menghasilkan penugasan *in-place* yang digabungkan (*fused*); lihat juga *dot operators*.

Anda juga dapat menggabungkan operasi titik dengan *function chaining* menggunakan `|>`, seperti dalam contoh ini:

```julia
julia> 1:5 .|> [x->x^2, inv, x->2*x, -, isodd]
5-element Vector{Real}:
    1
    0.5
    6
   -4
 true
```

Semua fungsi dalam *fused broadcast* selalu dipanggil untuk setiap elemen dari hasil. Dengan demikian, `X .+ σ .* randn.()` akan menambahkan *mask* nilai acak yang diambil sampelnya secara independen dan identik ke setiap elemen *array* `X`, tetapi `X .+ σ .* randn()` akan menambahkan sampel acak yang sama ke setiap elemen. Dalam kasus di mana komputasi gabungan bersifat konstan di sepanjang satu atau lebih sumbu iterasi *broadcast*, dimungkinkan untuk memanfaatkan *space-time tradeoff* dan mengalokasikan nilai antara untuk mengurangi jumlah komputasi.

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | Julia |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | Strings |
| Materi lanjutan | Control Flow, Types, dan Methods |
| Tags | -- |

## Example

### Code Snippet 1: Fungsi Anonim & `map`
```julia
angka = [1, 2, 3, 4]
kuadrat = map(x -> x^2, angka)

println(kuadrat)
```
**Output:**
```text
[1, 4, 9, 16]
```

### Code Snippet 2: Destructuring Tuple dan Named Tuple
```julia
buku = (judul="Klasifikasi DDC", tahun=2026)
(; judul, tahun) = buku

println("$judul ($tahun)")
```
**Output:**
```text
Klasifikasi DDC (2026)
```

### Code Snippet 3: Fungsi Varargs (`...`) & Splatting
```julia
function jumlahkan(awal, sisa...)
    return awal + sum(sisa; init=0)
end

data = [10, 20, 30]
println(jumlahkan(5, data...))
```
**Output:**
```text
65
```

### Code Snippet 4: Blok `do` untuk Membuka & Menutup File Otomatis
```julia
open("catatan.txt", "w") do io
    write(io, "Kuliah di Ciputat")
end

println(read("catatan.txt", String))
```
**Output:**
```text
Kuliah di Ciputat
```

### Code Snippet 5: Komposisi Fungsi (`∘`) dan Makro Dot (`@.`)
```julia
A = [1.0, 2.0, 3.0]
B = similar(A)
@. B = 2 * A + 1

println("Hasil @.: ", B)
println("Komposisi (sqrt ∘ +)(9, 16): ", (sqrt ∘ +)(9, 16))
```
**Output:**
```text
Hasil @.: [3.0, 5.0, 7.0]
Komposisi (sqrt ∘ +)(9, 16): 5.0
```
## Security and Privacy

Tidak ditemukan pada page Julia Manual Functions

## Technical Summary

- Argumen diteruskan dengan cara *pass-by-sharing*, sehingga perubahan pada objek *mutable* terlihat oleh pemanggil.
- Nilai kembalian adalah ekspresi terakhir yang dievaluasi, atau nilai yang diberikan pada `return`.
- Deklarasi tipe argumen biasanya tidak memengaruhi performa. Kegunaan utamanya untuk *dispatch*, kebenaran hasil, dan kejelasan.
- Pemanggilan bertitik yang bersarang, seperti `sin.(cos.(X))`, digabungkan menjadi satu *loop broadcast*.

## Spesifications

Tidak ditemukan pada page Julia Manual Functions

## Compability

| Fitur | Versi Julia minimum |
| :--- | :--- |
| *Slurping* (`...`) pada penugasan | 1.6 |
| *Slurping* di posisi bukan terakhir | 1.9 |

## Reference

- The Julia Language. (n.d.). *Functions*. Julia Documentation. Retrieved December 27, 2026, from https://docs.julialang.org/en/v1/manual/functions/
