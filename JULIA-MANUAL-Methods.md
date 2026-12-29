| **date**       | 2026-12-29 10:07:00 +0700                                                    |
|----------------|------------------------------------------------------------------------------|
| **title**      | Julia Methods                                                                |
| **group**      | Julia Manual                                                                 |
| **sorts**	 | 26                                                                           |
| **terms**	 | programming                                                                  | 
| **owner**	 | Kayla Muthmainnah                                                            |
| **description**| A Complete Translation and Documentation on the Julia Progamming Languange   |

## General
Di Julia, fungsi (function) adalah objek yang memetakan tuple argumen ke nilai kembalian (return value), atau melempar exception jika tidak bisa mengembalikan nilai yang sesuai. Metode (method) adalah satu definisi perilaku fungsi untuk kombinasi jumlah dan tipe argumen tertentu.
- Dispatch: Proses Julia memilih metode saat Anda memanggil sebuah fungsi.
- Multiple Dispatch: Julia memilih metode berdasarkan jumlah argumen dan tipe semua argumen, bukan argumen pertama saja.
- Prioritas Metode: Julia menjalankan metode cocok yang paling spesifik. Jika tidak ada metode yang cocok, atau tidak ada satu yang paling spesifik (ambigu), Julia melempar MethodError.

## Atribute

| Atribut / Istilah   |	Tipe / Kategori	| Deskripsi                                                                       |
|---------------------|-----------------|---------------------------------------------------------------------------------|
| ::	              | Operator	| Operator penegas tipe (type-assertion) untuk membatasi tipe argumen pada metode |
| methods(f)	      | Fungsi Bawaan	| Menampilkan daftar seluruh metode dan lokasi definisi fungsi f                  |
| MethodError	      | Tipe Error	| Error yang muncul ketika tidak ada metode yang cocok dengan argumen             |
| Float64	      | Tipe Konkret	| Tipe angka desimal 64-bit; tidak dapat memiliki subtipe                         |
| Number	      | Tipe Abstrak	| Tipe induk untuk seluruh nilai numerik                                          |
| Any	              | Tipe Abstrak	| Tipe default parameter apabila :: tidak dituliskan (catch-all)                  |

## Example

### code snipet 1

Mendefinisikan metode khusus untuk Float64:

julia> f(x::Float64, y::Float64) = 2x + y
f (generic function with 1 method)

julia> f(2.0, 3.0)
7.0

###  code snipet 2

Memanggil dengan tipe berbeda akan memunculkan MethodError:

julia> f(2.0, 3)
ERROR: MethodError: no method matching f(::Float64, ::Int64)

### code snipet 3

Menambahkan metode yang lebih umum untuk tipe abstrak Number:

julia> f(x::Number, y::Number) = 2x - y
f (generic function with 2 methods)

julia> f(2.0, 3)
1.0

### code snipet 4

Melihat daftar metode dengan methods():

julia> methods(f)
# 2 methods for generic function "f" from Main:
[1] f(x::Float64, y::Float64) @ none:1
[2] f(x::Number, y::Number) @ none:1

### code snipet 5

Membuat metode catch-all tanpa deklarasi tipe (setara f(x::Any, y::Any)):

julia> f(x, y) = println("Whoa there, Nelly.")
f (generic function with 3 methods)

julia> f("foo", 1)
Whoa there, Nelly.

## Security and Privacy
Runtime Julia menjalankan method dispatch di mesin tempat program berjalan. Anotasi tipe :: pada argumen membatasi nilai yang diterima sebuah metode. Julia tidak mengonversi argumen agar cocok dengan anotasi itu.

## Technical Summary
- Konversi: Saat melakukan dispatch, Julia tidak mengonversi argumen. Jika Anda memerlukan tipe lain, konversikan sendiri, misalnya dengan Float64(x).
- Spesifisitas: Untuk argumen Float64, Julia mendahulukan metode ::Float64 daripada ::Number, dan ::Number daripada ::Any.

## Spesification
- Bahasa Pemrograman: Julia
- Fitur Utama: Multiple Dispatch, Type-Assertion (::), Generic Functions

## Compability

| Teknologi / Sistem Operasi | Status Kompatibilitas | Keterangan                               |
|----------------------------|-----------------------|------------------------------------------|
| Julia REPL (Interaktif)    | Kompatibel penuh	     | Mendukung inspeksi metode via methods()  |
| Windows / macOS / Linux    | Kompatibel penuh      | Fitur inti bahasa Julia v1.x             |

## Reference
The Julia Language. (2026). Methods · The Julia Language. Julia Documentation. https://docs.julialang.org/en/v1/manual/methods/