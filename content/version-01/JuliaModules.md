---
date: 2026-12-28T09:00:00+07:00
title: "Modules"
group: "Julia"
sorts: 16
terms: "programing"
owner: "Divania-Choirunnisa"
description: "a brief overview of modules in Julia, including their structure, namespace management, code organization, and module initialization."
---

## General

### Modules (Modul)

Modul dalam Julia digunakan untuk mengatur kode menjadi bagian-bagian yang lebih terstruktur. Modul ditulis menggunakan sintaks `module NamaModul ... end` dan memiliki beberapa fungsi:

1. Modul merupakan namespace terpisah yang memiliki ruang lingkup global sendiri. Dengan begitu, nama fungsi atau variabel yang sama dapat digunakan di modul berbeda tanpa menimbulkan konflik.
2. Modul menyediakan pengelolaan namespace melalui `export`, `public`, `using`, dan `import`.
3. Modul dapat melalui proses prekompilasi agar lebih cepat dimuat serta dapat menjalankan kode inisialisasi saat program berjalan.

Dalam paket Julia yang lebih besar, kode modul biasanya dibagi ke beberapa file. Contohnya:

```
module SomeModule

# Pernyataan export, public, using, dan import biasanya ditulis di sini.

include("file1.jl")
include("file2.jl")

end
```

File dan nama file sebenarnya tidak berkaitan langsung dengan modul. Modul dibentuk melalui ekspresi modul. Satu modul dapat terdiri dari beberapa file, sedangkan satu file juga dapat berisi beberapa modul. Fungsi `include` menjalankan isi file sumber seolah-olah ditulis langsung dalam ruang lingkup global modul yang memanggilnya.

Penulisan isi modul umumnya tidak perlu menggunakan indentasi agar seluruh isi file tidak ikut menjorok. Nama modul biasanya menggunakan format `UpperCamelCase`, seperti nama tipe. Jika sesuai, nama modul juga disarankan menggunakan bentuk jamak untuk menghindari benturan nama dengan identitas lain.

Contoh:

```
module FastThings

struct FastThing
    ...
end

end
```

### Namespace Management (Pengelolaan Namespace)

Pengelolaan namespace merupakan fasilitas dalam bahasa Julia untuk membuat nama-nama yang terdapat dalam suatu modul dapat digunakan oleh modul lain.

#### Qualified Names (Nama Berkualifikasi)

Nama fungsi, variabel, dan tipe dalam ruang lingkup global, seperti `sin`, `ARGS`, dan `UnitRange`, selalu menjadi bagian dari suatu modul. Modul tempat nama tersebut berasal disebut *parent module*. Untuk mengetahuinya, dapat digunakan fungsi `parentmodule`.

Contoh:

```
julia> parentmodule(UnitRange)
Base
```

Nama dari suatu modul juga dapat dipanggil dari luar modul dengan menambahkan nama modul di depannya, misalnya `Base.UnitRange`. Bentuk ini disebut *qualified name*. Jika modul berada di dalam modul lain, jalur menuju modul tersebut disebut *module path*, contohnya `Base.Math.sin`.

Untuk operator yang hanya terdiri dari simbol, perlu ditambahkan tanda titik dua agar tidak menimbulkan kesalahan sintaks. Contohnya `Base.:+`. Beberapa operator juga membutuhkan tanda kurung, seperti `Base.:(==)`.

Nama yang ditulis menggunakan *qualified name* selalu dapat diakses. Jika nama tersebut merupakan fungsi, metode baru juga dapat ditambahkan dengan menggunakan nama berkualifikasi tersebut.

Di dalam modul, nama variabel dapat dideklarasikan menggunakan `global x` tanpa harus langsung memberikan nilai. Hal ini membantu mencegah konflik nama untuk variabel global yang baru diinisialisasi setelah modul dimuat.

Variabel dari modul lain juga dapat diberi nilai melalui nama berkualifikasi, misalnya `M.x = y`. Namun, variabel `x` harus sudah dideklarasikan atau diberi nilai di dalam modul `M`. Cara ini tidak dapat digunakan untuk membuat variabel global baru.

### Export Lists (Daftar Ekspor)

Nama fungsi, tipe, variabel global, dan konstanta dapat dimasukkan ke dalam daftar ekspor menggunakan `export`. Nama-nama tersebut nantinya dapat diakses ketika modul dipanggil menggunakan `using`.

Contoh:

```
julia> module NiceStuff
       export nice, DOG
       struct Dog end
       const DOG = Dog()
       nice(x) = "nice $x"
       end;
```

Pada contoh tersebut, `nice` dan `DOG` dimasukkan ke daftar ekspor, sedangkan `Dog` tidak. Penulisan `export` biasanya diletakkan di bagian awal modul agar mudah ditemukan, tetapi sebenarnya dapat ditulis di beberapa bagian modul.

Nama yang diekspor umumnya merupakan bagian dari API (*Application Programming Interface*), yaitu nama yang memang disediakan untuk digunakan oleh pengguna modul. Walaupun demikian, Julia tidak benar-benar menyembunyikan bagian internal modul karena nama yang tidak diekspor tetap dapat diakses melalui *qualified name*.

Beberapa modul bahkan tidak mengekspor nama sama sekali. Hal ini biasanya dilakukan untuk menghindari konflik dengan nama umum yang mungkin juga digunakan oleh modul lain.

Selain `export`, Julia menyediakan kata kunci `public`. Kata kunci ini menandai nama sebagai bagian dari API publik, tetapi tidak otomatis memasukkannya ke namespace pengguna yang memanggil `using`. Fitur `public` tersedia mulai Julia 1.11.

Untuk menjaga kompatibilitas dengan Julia 1.10 dan versi sebelumnya, dapat digunakan makro `@compat` dari paket Compat atau pemeriksaan versi berikut:

```
VERSION >= v"1.11.0-DEV.469" && eval(Meta.parse("public a, b, c"))
```

Perbedaan lainnya, `export` dapat digunakan di berbagai posisi dalam kode, sedangkan `public` saat ini hanya dapat ditulis pada tingkat sintaks teratas dalam file atau modul. Batasan tersebut berkaitan dengan kompatibilitas karena `public` baru diperkenalkan pada Julia 1.11.

Deklarasi `public` dan `export` juga membantu perangkat pengembangan membedakan API publik dengan bagian internal modul. Contohnya, fitur *tab completion* pada REPL akan menampilkan nama-nama publik lebih dahulu.

### Standalone `using` dan `import`

Cara umum untuk memuat modul dalam penggunaan interaktif adalah dengan perintah `using ModuleName`. Perintah ini akan memuat kode modul dan membuat dua hal tersedia dalam namespace global:

1. Nama modul itu sendiri.
2. Nama-nama yang terdapat dalam daftar ekspor modul.

Secara teknis, `using ModuleName` membuat Julia mencari nama yang dibutuhkan dari variabel-variabel yang diekspor oleh modul tersebut apabila nama itu belum didefinisikan dalam modul saat ini.

Untuk memuat modul dari sebuah paket, dapat digunakan `using ModuleName`. Namun, jika modul berasal dari modul lokal yang sudah didefinisikan, nama modul perlu diawali tanda titik, seperti `using .ModuleName`.

Contohnya:

```
julia> using .NiceStuff
```

Perintah tersebut membuat nama `NiceStuff`, `DOG`, dan `nice` tersedia. Sementara itu, `Dog` tidak ikut tersedia secara langsung karena tidak dimasukkan ke daftar ekspor. Nama tersebut tetap dapat diakses melalui `NiceStuff.Dog`.

Hal penting yang perlu diperhatikan adalah daftar ekspor hanya berpengaruh pada penggunaan `using ModuleName`.

Berbeda dengan `using`, perintah berikut:

```
julia> import .NiceStuff
```

hanya memasukkan nama modul `NiceStuff` ke dalam namespace. Untuk mengakses isinya, pengguna harus menuliskan nama modul terlebih dahulu, seperti `NiceStuff.DOG`, `NiceStuff.Dog`, dan `NiceStuff.nice`.

Dengan demikian, `import .NiceStuff` setara dengan `using .NiceStuff: NiceStuff`. Bentuk ini biasanya digunakan ketika pengguna ingin menjaga namespace tetap rapi.

Beberapa perintah `using` atau `import` dengan jenis yang sama dapat digabungkan menggunakan koma.

Contoh:

`julia> using LinearAlgebra, Random`


Perintah tersebut saat ini setara dengan:

`julia> using LinearAlgebra; using Random`

Namun, perilaku ini dapat berubah pada versi Julia mendatang agar pemuatan paket dapat dilakukan secara bersamaan. Jika urutan penulisan modul menyebabkan program rusak, hal tersebut dapat menunjukkan adanya kesalahan pada bagian kode.

### `using` dan `import` dengan Identitas Tertentu serta Penambahan Metode

Perintah `using ModuleName:` atau `import ModuleName:` dapat diikuti daftar nama tertentu yang dipisahkan dengan koma. Modul tetap dimuat, tetapi hanya nama yang disebutkan yang dimasukkan ke namespace.

Contoh:


`julia> using .NiceStuff: nice, DOG`


Perintah tersebut hanya memasukkan nama `nice` dan `DOG`. Nama modul `NiceStuff` tidak otomatis tersedia. Jika nama modul juga ingin digunakan, nama tersebut harus ditambahkan secara eksplisit:

`julia> using .NiceStuff: nice, DOG, NiceStuff`

Jika dua atau lebih modul mengekspor nama yang sama tetapi merujuk pada objek berbeda, Julia dapat menghasilkan kesalahan ketika nama tersebut dipanggil tanpa penjelasan modul asalnya.

Karena itu, kode yang ingin tetap kompatibel dengan perubahan versi Julia maupun paket sebaiknya menyebutkan nama yang digunakan secara spesifik. Contohnya, `using Foo: Foo, f` lebih jelas dibandingkan hanya `using Foo`.

Perbedaan penting antara `using` dan `import` terlihat ketika pengguna ingin menambahkan metode pada fungsi dari modul lain. Penambahan metode tanpa menuliskan jalur modul hanya diizinkan jika fungsi tersebut diimpor secara eksplisit menggunakan `import ModuleName: f`.

Contoh berikut akan menghasilkan kesalahan:

```
julia> using .NiceStuff: nice

julia> struct Cat end

julia> nice(::Cat) = "nice 😸"
ERROR: invalid method definition in Main: function NiceStuff.nice must be explicitly imported to be extended
```

Kesalahan tersebut mencegah pengguna menambahkan metode secara tidak sengaja pada fungsi milik modul lain.

Ada dua cara untuk mengatasinya. Pertama, menggunakan nama berkualifikasi:

```
julia> using .NiceStuff

julia> struct Cat end

julia> NiceStuff.nice(::Cat) = "nice 😸"
```

Kedua, mengimpor fungsi secara langsung:

```
julia> import .NiceStuff: nice

julia> struct Mouse end

julia> nice(::Mouse) = "nice 🐭"
```

Kedua cara tersebut dapat dipilih sesuai kebutuhan. Cara pertama memperjelas bahwa metode baru ditambahkan pada fungsi milik modul lain. Sementara itu, cara kedua lebih singkat, terutama jika pengguna ingin membuat beberapa metode sekaligus.

Setelah suatu variabel dibuat tersedia melalui `using` atau `import`, modul tidak dapat membuat variabel sendiri dengan nama yang sama. Variabel hasil impor juga bersifat hanya-baca (*read-only*). Penugasan terhadap variabel global hanya dapat memengaruhi variabel milik modul saat ini atau menghasilkan kesalahan.

### Renaming with `as` (Mengganti Nama dengan `as`)

Nama yang dimasukkan ke dalam namespace melalui `using` atau `import` dapat diganti menggunakan kata kunci `as`. Fitur ini berguna untuk mengatasi konflik nama atau mempersingkat penulisan.

Contohnya, `Base` mengekspor fungsi `read`, sedangkan paket CSV.jl juga memiliki fungsi `CSV.read`. Jika keduanya digunakan, nama `read` dapat menimbulkan konflik karena Julia tidak mengetahui fungsi mana yang dimaksud.

Contoh:

```
julia> read;

julia> import CSV: read
WARNING: ignoring conflicting import of CSV.read into Main
```

Untuk mengatasinya, fungsi dapat diberi nama lain:

`julia> import CSV: read as rd`

Nama paket yang diimpor juga dapat diganti.

`import BenchmarkTools as BT`


Kata kunci `as` dapat digunakan bersama `using` jika hanya ada satu nama yang dimasukkan ke namespace. Contohnya, `using CSV: read as rd` dapat digunakan. Namun, `using CSV as C` tidak dapat dilakukan karena perintah tersebut berlaku untuk seluruh nama yang diekspor oleh CSV.

### Mixing Multiple `using` and `import` Statements (Menggabungkan Beberapa Pernyataan `using` dan `import`)

Jika beberapa perintah `using` dan `import` digunakan secara bersamaan, pengaruhnya akan digabungkan sesuai urutan penulisannya.

Contoh:

```
julia> using .NiceStuff         # Nama modul dan nama-nama yang diekspor

julia> import .NiceStuff: nice  # Memungkinkan penambahan metode pada nice
```

Kedua perintah tersebut membuat seluruh nama yang diekspor oleh `NiceStuff` beserta nama modulnya tersedia. Selain itu, pengguna juga dapat menambahkan metode pada fungsi `nice` tanpa harus menuliskan nama modul di depannya.

### Handling Name Conflicts (Menangani Konflik Nama)

Konflik nama dapat terjadi ketika dua atau lebih paket mengekspor nama yang sama.

Contoh:

```
julia> module A
       export f
       f() = 1
       end
A

julia> module B
       export f
       f() = 2
       end
B
```

Jika kedua modul dimuat menggunakan `using .A, .B`, proses pemuatan tetap berhasil. Namun, ketika nama `f` dipanggil tanpa menyebutkan modul asalnya, Julia akan menghasilkan kesalahan karena tidak dapat menentukan fungsi yang dimaksud.

Contoh:

```
julia> using .A, .B

julia> f
ERROR: UndefVarError: `f` not defined in `Main`
Hint: It looks like two or more modules export different bindings with this name, resulting in ambiguity.
```

Ada beberapa cara untuk mengatasi konflik tersebut:

1. **Menggunakan qualified name.** Nama fungsi ditulis bersama modul asalnya, seperti `A.f` dan `B.f`. Cara ini memperjelas fungsi yang sedang digunakan, terutama jika nama yang sama memiliki arti berbeda pada setiap modul.

2. **Menggunakan kata kunci `as`.** Salah satu atau kedua nama dapat diganti agar tidak saling bertabrakan.

   ```
   julia> using .A: f as f

   julia> using .B: f as g
   ```

   Dengan cara tersebut, fungsi `B.f` dapat diakses menggunakan nama `g`. Contoh ini mengasumsikan bahwa sebelumnya belum ada perintah `using A` yang memasukkan `f` ke namespace.

3. **Menggunakan modul dasar atau antarmuka bersama.** Jika nama dari beberapa modul sebenarnya memiliki makna yang sama, salah satu modul dapat mengimpor nama tersebut dari modul lain. Cara lainnya adalah membuat paket dasar yang berisi definisi antarmuka untuk digunakan bersama oleh beberapa paket. Nama paket seperti ini biasanya diakhiri dengan `Base`, tetapi tidak berkaitan langsung dengan modul `Base` milik Julia.

### Precedence Order of Definitions (Urutan Prioritas Definisi)

Secara umum, terdapat empat jenis definisi *binding* atau pengaitan nama:

1. Nama yang diperoleh melalui impor implisit menggunakan `using M`.
2. Nama yang diperoleh melalui impor eksplisit, seperti `using M: x` atau `import M: x`.
3. Nama yang dideklarasikan secara implisit sebagai variabel global menggunakan `global x` tanpa menentukan tipe.
4. Nama yang dideklarasikan secara eksplisit melalui sintaks definisi, seperti `const`, `global x::T`, dan `struct`.

Keempat jenis tersebut dikelompokkan ke dalam tiga tingkat prioritas, dari yang paling rendah hingga paling tinggi:

1. Impor implisit.
2. Deklarasi implisit.
3. Deklarasi dan impor eksplisit.

Secara umum, definisi dengan prioritas lebih tinggi dapat menggantikan definisi dengan prioritas lebih rendah.

Contoh:

```
julia> module M1; const x = 1; export x; end
Main.M1

julia> using .M1

julia> x # Impor implisit dari M1
1

julia> begin; f() = (global x; x = 1) end

julia> x # Deklarasi implisit
ERROR: UndefVarError: `x` not defined in `Main`

julia> const x = 2 # Deklarasi eksplisit
2
```

Namun, dalam tingkat prioritas eksplisit, suatu definisi tidak dapat begitu saja digantikan oleh definisi eksplisit lainnya. Misalnya, ketika sebuah nama sudah diimpor secara eksplisit, nama tersebut tidak dapat langsung dideklarasikan kembali sebagai konstanta.

```
julia> module M1; const x = 1; export x; end
Main.M1

julia> import .M1: x

julia> const x = 2
ERROR: cannot declare Main.x constant; it was already declared as an import
```

Dalam kondisi lain, impor yang memiliki konflik dengan identitas yang sudah ada dapat diabaikan.

```j
julia> const y = 2
2

julia> import .M1: x as y
WARNING: import of M1.x into Main conflicts with an existing identifier; ignored.
```

Penentuan binding implisit bergantung pada kumpulan modul yang dimuat menggunakan `using` dan terlihat dalam *world age* saat ini.

### Default Top-Level Definitions and Bare Modules (Definisi Bawaan Tingkat Teratas dan Bare Module)

Secara otomatis, modul Julia memiliki `using Core`, `using Base`, serta definisi fungsi `eval` dan `include`. Fungsi-fungsi tersebut digunakan untuk mengevaluasi ekspresi atau file dalam ruang lingkup global modul.

Jika definisi bawaan tersebut tidak diperlukan, modul dapat dibuat menggunakan kata kunci `baremodule`. Meskipun demikian, `Core` tetap diimpor secara otomatis.

Bentuk modul biasa jika ditulis menggunakan `baremodule` adalah sebagai berikut:

```
baremodule Mod

using Base

eval(x) = Core.eval(Mod, x)
include(p) = Base.include(Mod, p)

...

end
```

Jika pengguna tidak ingin mengimpor `Core` sekalipun, modul kosong dapat dibuat menggunakan `Module(:YourNameHere, false, false)`. Kode kemudian dapat dimasukkan ke dalam modul tersebut menggunakan `@eval` atau `Core.eval`.

Contoh:

```
julia> arithmetic = Module(:arithmetic, false, false)
Main.arithmetic

julia> @eval arithmetic add(x, y) = $(+)(x, y)
add (generic function with 1 method)

julia> arithmetic.add(12, 13)
25
```

### Standard Modules (Modul Standar)

Julia memiliki tiga modul standar yang penting:

- `Core` berisi fungsi-fungsi dasar yang sudah menjadi bagian dari bahasa Julia.
- `Base` berisi fungsi-fungsi umum yang berguna dalam sebagian besar penggunaan Julia.
- `Main` merupakan modul tingkat teratas dan menjadi modul aktif ketika Julia dijalankan.

Selain itu, Julia juga menyediakan modul pustaka standar (*standard library modules*). Modul-modul ini berperilaku seperti paket Julia biasa, tetapi tidak perlu dipasang secara terpisah.

Contohnya, untuk melakukan pengujian program, pengguna dapat memuat pustaka standar `Test` dengan perintah:

```
using Test
```

## Submodules and Relative Paths (Submodul dan Jalur Relatif)

Modul dapat memiliki submodul dengan menggunakan sintaks `module ... end` di dalam modul lainnya. Submodul berguna untuk membentuk namespace terpisah sehingga kode yang kompleks dapat diatur dengan lebih terstruktur.

Setiap `module` memiliki ruang lingkupnya sendiri. Oleh karena itu, submodul tidak otomatis mewarisi nama-nama yang tersedia dalam modul induknya.

Untuk mengakses modul lain yang berada dalam satu modul induk, disarankan menggunakan *relative module qualifiers* pada perintah `using` dan `import`.

Jalur relatif dimulai dengan tanda titik (`.`), yang menunjukkan modul saat ini. Setiap tambahan tanda titik menunjukkan satu tingkat modul induk. Setelah itu, nama modul dan identitas yang ingin diakses ditulis dengan pemisah titik.

Contohnya, submodul `SubA` memiliki sebuah fungsi yang kemudian ditambahkan metode baru melalui submodul lain, yaitu `SubB`.

```
julia> module ParentModule
       module SubA
       export add_D
       const D = 3
       add_D(x) = x + D
       end
       using .SubA
       export add_D
       module SubB
       import ..SubA: add_D
       struct Infinity end
       add_D(x::Infinity) = x
       end
       end;
```

Pada contoh tersebut, `SubA` dan `SubB` merupakan submodul yang berada di dalam `ParentModule`. Perintah `import ..SubA: add_D` digunakan oleh `SubB` untuk mengakses fungsi `add_D` dari submodul saudaranya, yaitu `SubA`.

Dalam paket, terkadang ditemukan perintah `import ParentModule.SubA: add_D` tanpa tanda titik di awal. Namun, cara tersebut hanya dapat digunakan jika `ParentModule` merupakan paket yang dimuat melalui mekanisme pemuatan kode.

Jika `ParentModule` dibuat langsung melalui REPL, jalur relatif harus digunakan:

```
julia> import .ParentModule.SubA: add_D
```

Urutan pendefinisian modul juga perlu diperhatikan, terutama ketika nilai suatu variabel digunakan. Contohnya:

```
module TestPackage

export x, y

x = 0

module Sub
using ..TestPackage
z = y # ERROR: UndefVarError: `y` not defined in `Main`
end

y = 1

end
```

Pada contoh tersebut, `Sub` mencoba menggunakan `TestPackage.y` sebelum variabel `y` didefinisikan. Akibatnya, variabel tersebut belum memiliki nilai ketika dipanggil.

Urutan yang saling bergantung secara melingkar juga tidak dapat digunakan. Contohnya:

```
module A

module B
using ..C # ERROR: UndefVarError: `C` not defined in `Main.A`
end

module C
using ..B
end

end
```

Pada kode tersebut, `B` membutuhkan `C`, sedangkan `C` juga bergantung pada `B`. Ketergantungan seperti ini menimbulkan masalah karena salah satu modul belum didefinisikan ketika modul lainnya mencoba mengaksesnya.

## Module Initialization and Precompilation (Inisialisasi Modul dan Prekompilasi)

Modul berukuran besar dapat membutuhkan waktu beberapa detik untuk dimuat karena pernyataan di dalamnya perlu dijalankan dan mungkin melibatkan proses kompilasi kode dalam jumlah besar.

Untuk mengurangi waktu pemuatan, Julia membuat cache hasil prekompilasi modul. File cache tersebut dibuat dan digunakan secara otomatis ketika modul dimuat menggunakan `import` atau `using`. Jika cache belum tersedia, Julia akan mengompilasi modul dan menyimpannya agar dapat digunakan kembali.

Cache juga dapat dibuat secara manual menggunakan:

```
Base.compilecache(Base.identify_package("modulename"))
```

File hasil prekompilasi disimpan dalam folder `compiled` di dalam `DEPOT_PATH[1]`. Selama tidak ada perubahan pada sistem yang memengaruhi cache, file tersebut dapat digunakan kembali ketika modul dimuat.

Cache prekompilasi menyimpan definisi modul, tipe, metode, dan konstanta. Cache juga dapat menyimpan spesialisasi metode serta kode yang dihasilkan selama kompilasi. Namun, hal ini biasanya membutuhkan perintah `precompile` secara eksplisit atau proses yang memicu kompilasi ketika paket dibuat.

Jika dependensi atau kode sumber modul berubah, Julia akan melakukan kompilasi ulang ketika modul dipanggil menggunakan `using` atau `import`.

Dependensi yang diperiksa meliputi:

- Modul lain yang diimpor.
- Versi atau hasil pembangunan Julia.
- File yang dimasukkan menggunakan `include`.
- Dependensi tambahan yang dinyatakan melalui `include_dependency(path)`.

Untuk file yang dimuat menggunakan `include`, perubahan diperiksa berdasarkan ukuran file (`fsize`) atau isi file yang diringkas dalam bentuk *hash*. Sementara itu, file yang dimuat menggunakan `include_dependency` diperiksa berdasarkan waktu perubahan terakhir (`mtime`), termasuk waktu yang dibulatkan ke detik terdekat.

Julia juga mempertimbangkan lokasi file yang digunakan ketika cache dibuat, dependensi yang sudah dimuat dalam proses saat ini, serta perubahan pada *compile-time preferences*. Modul yang sudah dimuat dalam proses berjalan tidak akan dikompilasi ulang meskipun file sumbernya berubah atau hilang. Hal ini dilakukan untuk mencegah ketidaksesuaian antara sistem yang sedang berjalan dengan cache prekompilasi.

Jika sebuah modul diketahui tidak aman untuk melalui proses prekompilasi, misalnya karena alasan tertentu yang dijelaskan dalam dokumentasi, tambahkan `__precompile__(false)` pada bagian awal file modul.

Perintah tersebut membuat `Base.compilecache` menghasilkan kesalahan dan menyebabkan `using` atau `import` memuat modul secara langsung ke dalam proses saat ini tanpa menggunakan cache prekompilasi. Modul tersebut juga tidak dapat diimpor oleh modul lain yang sudah melalui proses prekompilasi.

### Inisialisasi Saat Program Berjalan

Dalam pembuatan pustaka bersama secara bertahap (*incremental shared libraries*), terdapat beberapa kondisi yang perlu diperhatikan. Salah satunya adalah keadaan eksternal yang tidak selalu tersimpan setelah proses kompilasi.

Karena itu, langkah inisialisasi yang harus dilakukan ketika program berjalan perlu dipisahkan dari langkah yang dapat dilakukan saat kompilasi.

Julia menyediakan fungsi `__init__()` untuk menjalankan langkah inisialisasi ketika modul sudah dimuat ke dalam proses. Fungsi ini tidak dijalankan selama proses kompilasi dengan opsi `--output-*`.

Jika sebuah modul memiliki fungsi `__init__()`, Julia akan menjalankannya setelah seluruh pernyataan dalam modul selesai dieksekusi dan modul dimuat melalui `import`, `using`, atau `require`.

Fungsi `__init__()` hanya dijalankan satu kali secara otomatis dalam proses tersebut. Modul atau submodul yang menjadi dependensi akan menjalankan fungsi inisialisasinya terlebih dahulu sebelum fungsi `__init__()` milik modul induk dijalankan.

Urutan ini juga disinkronkan antar-*thread*. Namun, fungsi inisialisasi dari modul yang tidak memiliki hubungan dependensi dapat berjalan secara bersamaan. Oleh karena itu, penggunaan keadaan bersama dari luar modul perlu memperhatikan penguncian (*locks*).

Dua penggunaan umum `__init__()` adalah:

1. Memanggil fungsi inisialisasi saat program berjalan dari pustaka eksternal berbasis C.
2. Menginisialisasi konstanta global yang nilainya bergantung pada pointer dari pustaka eksternal.

Misalnya, sebuah pustaka C bernama `libfoo` membutuhkan pemanggilan fungsi `foo_init()` ketika program berjalan. Selain itu, program membutuhkan konstanta global `foo_data_ptr` yang berisi nilai pointer dari fungsi `foo_data()`.

Nilai pointer tersebut harus diperoleh ketika program berjalan karena alamatnya dapat berubah setiap kali program dijalankan.

Contoh:

```
const foo_data_ptr = Ref{Ptr{Cvoid}}(0)
function __init__()
    ccall((:foo_init, :libfoo), Cvoid, ())
    foo_data_ptr[] = ccall((:foo_data, :libfoo), Ptr{Cvoid}, ())
    nothing
end
```

Pada contoh tersebut, variabel global dapat diisi dari dalam fungsi `__init__()`. Dengan menjadikannya konstanta pada ruang lingkup global, tipe variabel dapat diketahui oleh kompiler sehingga kode dapat dioptimalkan dengan lebih baik.

Variabel global lain yang bergantung pada `foo_data_ptr` juga perlu diinisialisasi melalui `__init__()`.

Sebagian besar konstanta yang menggunakan objek Julia tidak perlu diinisialisasi melalui `__init__()`, karena definisinya dapat disimpan dalam cache modul. Hal ini termasuk objek yang dialokasikan di *heap*, seperti array.

Namun, fungsi yang menghasilkan nilai pointer mentah harus dipanggil ketika program berjalan agar proses prekompilasi dapat berjalan dengan benar. Jika tidak, objek `Ptr` dapat berubah menjadi pointer kosong (*null pointer*), kecuali jika berada di dalam objek `isbits`.

Contohnya termasuk fungsi `@cfunction` dan `pointer`.

### Hal yang Perlu Diperhatikan dalam Prekompilasi

Ketika menggunakan prekompilasi, penting untuk membedakan proses kompilasi dengan proses eksekusi. Dalam kondisi ini, Julia tidak hanya berperan sebagai penerjemah program, tetapi juga sebagai kompiler yang dapat menjalankan kode Julia selama proses kompilasi.

Beberapa kondisi yang dapat menyebabkan masalah antara lain:

1. **Penggunaan penghitung global.** Contohnya, penghitung yang digunakan untuk memberikan identitas unik pada objek. Jika penghitung tersebut digunakan selama kompilasi, nilai terakhirnya akan tersimpan dalam hasil kompilasi. Akibatnya, setiap penggunaan modul yang telah dikompilasi akan memulai penghitung dari nilai yang sama.

   Contoh:

   ```
   mutable struct UniquedById
       myid::Int
       let counter = 0
           UniquedById() = new(counter += 1)
       end
   end
   ```

   Salah satu alternatifnya adalah menggunakan makro untuk menyimpan `@__MODULE__` bersama nilai penghitung saat ini. Namun, merancang ulang kode agar tidak bergantung pada keadaan global dapat menjadi pilihan yang lebih baik.

2. **Penggunaan koleksi asosiatif.** Struktur data seperti `Dict` dan `Set` perlu melalui proses *rehash* di dalam `__init__()`.

3. **Ketergantungan pada efek samping saat kompilasi.** Contohnya, mengubah array atau variabel pada modul Julia lain, mempertahankan akses ke file atau perangkat yang masih terbuka, serta menyimpan pointer ke sumber daya sistem seperti memori.

4. **Penyalinan keadaan global dari modul lain.** Hal ini dapat terjadi ketika variabel global dari modul lain dirujuk secara langsung, bukan melalui jalur aksesnya.

   Contoh:

   ```
   #mystdout = Base.stdout # Tidak bekerja dengan benar karena menyalin Base.stdout.
   # Gunakan fungsi akses:
   getstdout() = Base.stdout
   # Atau lakukan penugasan saat program berjalan:
   __init__() = global mystdout = Base.stdout
   ```

### Pembatasan Operasi Saat Prekompilasi

Julia menerapkan beberapa pembatasan untuk menghindari kesalahan perilaku ketika kode melalui proses prekompilasi.

Pembatasan tersebut meliputi:

1. Memanggil `eval` untuk menimbulkan efek samping pada modul lain. Jika menggunakan opsi prekompilasi inkremental, tindakan ini juga akan menghasilkan peringatan.
2. Menggunakan pernyataan `global const` dari ruang lingkup lokal setelah `__init__()` mulai dijalankan.
3. Mendefinisikan ulang konstanta, modul, atau tipe dengan nilai berbeda, misalnya karena file dimuat dua kali menggunakan `include`. Penimpaan metode juga termasuk tindakan yang dilarang selama prekompilasi inkremental.

Jika kondisi tersebut terjadi, paket akan dimuat tanpa melalui proses prekompilasi, seperti ketika menggunakan `__precompile__(false)`.

### Hal Tambahan yang Perlu Diperhatikan

Ada beberapa hal lain yang perlu diperhatikan ketika menggunakan prekompilasi:

1. Julia tidak melakukan pemuatan ulang kode atau pembaruan cache setelah file sumber berubah, termasuk setelah menjalankan `Pkg.update`. Pembersihan cache juga tidak dilakukan setelah `Pkg.rm`.

2. Perilaku berbagi memori pada array yang diubah bentuknya (*reshaped array*) tidak dipertahankan oleh prekompilasi. Setiap tampilan (*view*) akan mendapatkan salinannya sendiri.

3. Jangan selalu menganggap sistem file akan tetap sama antara waktu kompilasi dan waktu program berjalan. Contohnya, penggunaan `@__FILE__` atau `source_path()` untuk mencari sumber daya saat program berjalan dapat menimbulkan masalah. Jika memungkinkan, sumber daya dapat disalin ke dalam modul saat kompilasi agar tidak perlu dicari kembali ketika program berjalan.

4. Objek `WeakRef` dan *finalizer* belum ditangani dengan sempurna oleh *serializer*.

5. Sebaiknya hindari menyimpan referensi ke objek metadata internal, seperti `Method`, `MethodInstance`, `MethodTable`, `TypeMapLevel`, dan `TypeMapEntry`, termasuk bagian-bagian dari objek tersebut. Hal ini dapat membingungkan proses *serializer* dan menghasilkan perilaku yang tidak diharapkan. Tindakan tersebut tidak selalu menghasilkan kesalahan, tetapi pengguna perlu memahami bahwa beberapa objek mungkin akan disalin, sedangkan objek lainnya akan dibuat sebagai satu instans unik.

### Menonaktifkan Prekompilasi Inkremental

Dalam pengembangan modul, terkadang prekompilasi inkremental perlu dinonaktifkan untuk membantu proses pemeriksaan dan pengembangan.

Julia menyediakan opsi baris perintah `--compiled-modules={yes|no|existing}` untuk mengatur penggunaan prekompilasi modul.

Jika Julia dijalankan menggunakan `--compiled-modules=no`, modul yang tersimpan dalam cache kompilasi tidak akan digunakan ketika modul atau dependensinya dimuat.

Jika pengguna ingin tetap memuat modul yang sudah memiliki hasil prekompilasi, tetapi tidak ingin membuat cache baru, dapat digunakan:

```
--compiled-modules=existing
```

Pengaturan yang lebih terperinci tersedia melalui `--pkgimages={yes|no|existing}`. Opsi ini hanya memengaruhi penyimpanan kode asli (*native code*) selama proses prekompilasi.

Fungsi `Base.compilecache` tetap dapat dipanggil secara manual. Pengaturan opsi baris perintah tersebut juga diteruskan ke `Pkg.build` untuk menonaktifkan pemicu prekompilasi otomatis ketika memasang, memperbarui, atau membangun paket secara langsung.

Selain itu, beberapa masalah prekompilasi dapat diperiksa menggunakan variabel lingkungan. Misalnya, pengaturan:

```
JULIA_VERBOSE_LINKING=true
```

dapat membantu mengatasi masalah saat menghubungkan pustaka bersama dari kode asli yang telah dikompilasi.

## Attribute
Modules dalam Julia digunakan untuk mengelompokkan kode ke dalam ruang lingkup tersendiri. Modul membantu mengatur nama fungsi dan variabel, mengelola akses nama, serta mendukung precompilation.
## Example

###  code snipet 1 - Membuat Modul
```
module LngshotSongs

# export, public, using, import statements are usually here; we discuss these below

include("ohyul.jl")
include("members.jl")

end
```

###  code snipet 2 - Daftar Ekspor
```
julia> module OhyulProfile
export ohyul, BIAS
struct Member end      # singleton type, not exported
const BIAS = Member()   # named instance, exported
ohyul(x) = "Ohyul is $x" # function, exported
end;
```

###  code snipet 3 - Penggunaan `using` dan `import` secara Mandiri

`julia> using .OhyulProfile`

###  code snipet 4 – Submodul dan Jalur Relatif

```
julia> module Lngshot
module Members
export favorite  # exported interface

const D = 3
favorite(x) = x + D
end
using .Members  # brings favorite into the namespace
export favorite # export it from Lngshot too

module Songs
import ..Members: favorite # relative path for a “sibling” module
# import Lngshot.Members: favorite # when in a package, such as when this is loaded by using or import, this would be equivalent to the previous import, but not at the REPL
struct Album end
favorite(x::Album) = x
end
end;
```

###  code snipet 5 - – Inisialisasi Modul dan Pra-kompilasi

```
const ohyul_data_ptr = Ref}(0)
function init()
ccall((:lngshot_init, :liblngshot), Cvoid, ())
ohyul_data_ptr[] = ccall((:ohyul_data, :liblngshot), Ptr, ())
nothing
end
```

## Security and Privacy

Tidak dibahas secara khusus dalam halaman ini.

## Technical Summary

Tidak dibahas secara khusus dalam halaman ini.


## Spesifications

Tidak dibahas secara khusus dalam halaman ini.

## Compability

**Fitur** | **Kompatibilitas**
----------|-------------------
`export` | kompatibel sejak Julia 1.0
`public` | Kompatibel mulai julia 1.11
`@compat` | Digunakan melalui paket Compat.jl untuk menjaga kompatibilitas dengan Julia 1.10 ke bawah

## Reference
-JuliaLang. (n.d.). *Modules*. Julia Documentation. https://docs.julialang.org/en/v1/manual/modules/# 


