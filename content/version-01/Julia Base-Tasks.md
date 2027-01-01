---
date: 2026-12-24T23:35:00+07:00
title: "Tasks"
group: "Julia Base"
sorts: 7
terms: "programing"
owner: Azmia El Fakhira Averus
description: "Summary of Julia Base Tasks covering coroutine creation, scheduling, synchronization, concurrent mapping, and task state inspection based on the Julia v1 documentation."
---

## General
Pada dokumentasi **Julia Base** (`Base/Parallel`), **Tasks** merepresentasikan *coroutine* atau unit komputasi konkuren yang dapat dijadwalkan, dijeda, dan dipantau statusnya. Konstruksi utamanya mencakup pembuatan task (`Task`, `@task`, `@async`), pemetaan konkuren (`asyncmap`, `asyncmap!`), inspeksi status (`current_task`, `istaskdone`, `istaskstarted`, `istaskfailed`, `task_local_storage`), penjadwalan (`yield`, `yieldto`, `sleep`, `schedule`), serta sinkronisasi (`errormonitor`, `@sync`, `wait`).

## Attribute
| Atribut / API | Kategori | Deskripsi |
| :--- | :--- | :--- |
| **`Task(func[, reserved_stack])`** | Konstruktor | Membuat task/coroutine tanpa argumen dengan ukuran *stack* opsional |
| **`@task` / `@async`** | Makro | Membungkus ekspresi menjadi `Task` (atau menjadwalkannya ke antrean lokal; `@async` mendukung interpolasi `$` sejak Julia 1.4) |
| **`asyncmap` / `asyncmap!`** | Fungsi | Memetakan fungsi secara konkuren atas koleksi dengan opsi `ntasks` dan `batch_size` |
| **`current_task` / `istask*`** | Inspeksi | Mengambil task aktif dan mengecek status selesai, mulai, atau gagal (`istaskfailed` sejak Julia 1.3) |
| **`task_local_storage`** | Penyimpanan | Membaca, menulis, atau mengganti nilai lokal sementara pada task aktif |
| **`yield` / `yieldto` / `sleep` / `schedule`** | Penjadwalan | Mengatur perpindahan konteks, jeda minimum 1 ms, dan antrean eksekusi task |
| **`errormonitor` / `@sync` / `wait`** | Sinkronisasi | Mencatat error task, menunggu operasi asinkron selesai (`CompositeException`), atau memblokir hingga event terjadi |

## Example

### code snipet 1
```julia
pekerjaan = @task begin
  total = 0
  for k in 1:500
    total += k * 2
  end
  total
end
istaskstarted(pekerjaan)
```

### code snipet 2
```julia
harga_dasar = [15000, 22000, 30000, 18000]
harga_ppn = asyncmap(p -> round(Int, p * 1.11), harga_dasar; ntasks=2)
println(harga_ppn)
```

### code snipet 3
```julia
hasil_buffer = Vector{Int}(undef, 4)
asyncmap!(x -> x^3, hasil_buffer, 1:4)
println(hasil_buffer)
```

### code snipet 4
```julia
task_local_storage(:cabang, "Tangerang") do
  println("Aktif di: ", task_local_storage(:cabang))
end
```

### code snipet 5
```julia
@sync begin
  @async begin
    sleep(0.01)
    println("Tugas A selesai")
  end
  @async println("Tugas B jalan")
end
```

## Security and Privacy
- Mutasi argumen yang berbagi memori di `asyncmap!` dapat memicu perilaku tak terduga saat dijalankan konkuren.
- Pelanggaran semantik konkuren (seperti *deadlock* atau modifikasi struktur non-*thread-safe* lintas task) memunculkan `ConcurrencyViolationError`, dan kegagalan task perlu dipantau lewat `errormonitor` atau `@sync` agar tidak terlewat.

## Technical Summary
- Secara bawaan, `Task` dan `@task` memiliki `sticky = true` (mengikat eksekusi ke *worker thread* awal), sementara `@async` menonaktifkan migrasi task induk lintas *worker thread* sehingga `Threads.@spawn` lebih dianjurkan untuk pustaka terdistribusi.
- `yieldto` merupakan panggilan tingkat rendah tanpa pengecekan status/penjadwalan dan tidak disarankan untuk pemakaian umum.

## Spesifications
- Modul/Namespace: `Core.Task`, `Core.ConcurrencyViolationError`, dan `Base` (`@task`, `@async`, `asyncmap`, `asyncmap!`, `current_task`, `istaskdone`, `istaskstarted`, `istaskfailed`, `task_local_storage`, `yield`, `yieldto`, `sleep`, `schedule`, `errormonitor`, `@sync`, `wait`).
- Catatan versi: interpolasi `$` pada `@async` tersedia sejak Julia 1.4; `istaskfailed` sejak Julia 1.3.

## Compability
- Mengacu pada dokumentasi resmi Julia v1 (`docs.julialang.org/en/v1/base/parallel/`).
- Perilaku penjadwalan *sticky* dan *thread migration* bergantung pada implementasi *scheduler* versi Julia yang digunakan.

## Reference
- The Julia Language. (n.d.). *Tasks*. Julia Documentation (v1). [https://docs.julialang.org/en/v1/base/parallel/]
