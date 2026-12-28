# ROADMAP — 100 Days Challenge: Rust (Advanced)

Roadmap lengkap 100 topik. Series disusun dalam blok tema yang saling membangun: internals async → macro deklaratif dan prosedural → unsafe, FFI, dan tata letak memori → type system lanjutan → konkurensi lock-free → no_std, embedded, dan WebAssembly → rekayasa performa dan stabilitas API → capstone interpreter dan storage engine. Setiap topik menghasilkan: notebook tereksekusi (`source/`), modul PDF komprehensif (`modul/`), dan aset Medium post (`medium-post-asset/`).

Status: ✅ selesai · 🔧 dikerjakan · ⬜ terjadwal

Folder seri: `Rust - Advanced Level/`. Setiap topik dirilis ke repo produksi sebagai folder `NNN - Judul Topik/` berisi `source/` dan `modul/`.

## Blok A — Internals Async: Future, Pin, dan Executor (001-014)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 001 | Future Trait dari Dalam: Poll, Context, dan Kontrak Poll | kontrak Ready dan Pending, poll setelah Ready, fuse, kapan tidak boleh bangun lagi | ⬜ |
| 002 | Waker, RawWaker, dan RawWakerVTable | fungsi clone, wake, wake_by_ref, dan drop, membangun Waker manual | ⬜ |
| 003 | Menulis Waker Manual: dari RawWaker ke Trait Wake | vtable, ArcWake, thread parker, waker untuk thread OS | ⬜ |
| 004 | Pin: Mengapa Future Perlu Alamat Tetap | Unpin dan tidak Unpin, Pin Box, pin projection secara konsep | ⬜ |
| 005 | Struct Self-Referential dan Pin Projection | pointer ke field sendiri, PhantomPinned, pin projection manual | ⬜ |
| 006 | Membangun block_on: Waker Berbasis Parker dan Condvar | thread park dan unpark, block_on, future siap pada poll pertama | ⬜ |
| 007 | Executor Single-Thread: Antrean Tugas dan Park Unpark | antrean task, loop poll, refcount task, spawn dan join | ⬜ |
| 008 | Sleep Tanpa Runtime: Delay Future dengan Timer Thread | deadline Instant, thread timer, antrean timer sederhana | ⬜ |
| 009 | Menulis join dan select: Menggabungkan Future Secara Manual | join dan select, branching pada Poll, fairness, pembatalan | ⬜ |
| 010 | Cancellation dan Drop: Future yang Dibatalkan dengan Aman | drop di tengah await, cleanup, cancellation safety, guard | ⬜ |
| 011 | Tokio dari Dalam: Scheduler, Budget, dan Cooperative Scheduling | work stealing, budget operasi, yield_now, io driver secara konsep | ⬜ |
| 012 | Stream dan Sink dari Dalam: Backpressure dan Poll Next | impl Stream, poll_next, mulai dan flush pada Sink, buffer | ⬜ |
| 013 | Async Trait: impl Future di Trait, Bound Send, dan Pin | async fn di trait, return position impl trait, bound Send, kompatibilitas dyn | ⬜ |
| 014 | Mini Proyek: Executor Multi-Thread Ringkas dengan Antrean Timer | work stealing sederhana, timer, tugas blocking, uji deterministik | ⬜ |

## Blok B — Macro Deklaratif dan Prosedural (015-026)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 015 | macro_rules: Fragment Specifiers, Repetition, dan Pola Macro | fragment expr, tt, dan ident, repetition, separator, pencocokan pola | ⬜ |
| 016 | Macro Deklaratif Lanjutan: Rekursi, Hygiene, dan Aturan Internal | incremental tt muncher, hygiene, path crate, trailing comma | ⬜ |
| 017 | Dari macro_rules ke Proc Macro: Kapan Beralih | batasan deklaratif, biaya kompilasi, struktur crate proc-macro | ⬜ |
| 018 | Derive Macro Pertama: DeriveInput dan quote | DeriveInput, Data dan Fields, quote, menghasilkan blok impl | ⬜ |
| 019 | Span dan Pesan Error pada Proc Macro | Error dari syn, span, compile_error, laporan error yang berguna | ⬜ |
| 020 | Derive Builder: Setter Otomatis dan Validasi | builder otomatis, field Option, tipe setter, validasi di finish | ⬜ |
| 021 | Attribute Macro: Menulis Ulang Item | parse argumen atribut, item fungsi, wrapper logging, pengawetan tanda tangan | ⬜ |
| 022 | Function-like Macro: Membangun Kode dari Sintaks Rust | keyword kustom, parse input, membangun TokenStream | ⬜ |
| 023 | Proc Macro untuk Error Enum: thiserror Mini | derive Error, Display per variant, source otomatis | ⬜ |
| 024 | Menguji Proc Macro: trybuild dan Pencocokan Pesan Kompilasi | uji UI, normalisasi stderr, ekspansi yang diuji | ⬜ |
| 025 | Ergonomi Macro Lintas Crate: Hygiene dan Path Absolut | path crate, penamaan bebas konflik, dokumentasi makro | ⬜ |
| 026 | Mini Proyek: Derive Kustom untuk Registrasi Field Otomatis | daftar nama field, validasi panjang, doctest | ⬜ |

## Blok C — Unsafe, FFI, dan Tata Letak Memori (027-042)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 027 | Unsafe Rust: Lima Kekuatan dan Kontrak Keamanan | deref raw pointer, static mutable, unsafe fn, tanggung jawab pemanggil | ⬜ |
| 028 | Raw Pointer: Pointer Konstan dan Mutable serta Aturan Aliasing | NonNull, null, as_ref dan as_mut, pointer ke field | ⬜ |
| 029 | Aliasing dan Model Memori: Stacked Borrows secara Intuitif | aturan aliasing, undefined behavior, referensi mutable tunggal, Miri secara konsep | ⬜ |
| 030 | UnsafeCell: Fondasi Interior Mutability | UnsafeCell, get, invarian borrow, Cell dan RefCell di atasnya | ⬜ |
| 031 | Menulis Cell dan RefCell dari Nol | flag borrow, Cell untuk tipe Copy, RefCell dengan counter, uji keamanan | ⬜ |
| 032 | Vec dari Nol: RawVec dan Invarian Panjang versus Kapasitas | NonNull dengan kapasitas, pointer, len, set_len, realokasi dan drop | ⬜ |
| 033 | Rc dan Arc Sederhana dari Nol | NonNull, refcount strong dan weak, Deref, Drop, impl Send dan Sync yang aman | ⬜ |
| 034 | Jebakan Unsafe: Double Free, Panic di Drop, dan Leak | drop ganda, panic dalam drop, kebocoran memori, ManuallyDrop, forget | ⬜ |
| 035 | FFI Dasar: extern C, repr C, dan Memanggil Fungsi libc | deklarasi extern, repr C, CString, penanganan kode kembalian | ⬜ |
| 036 | FFI Lanjutan: String, Slice, dan Kepemilikan Lintas Batas | pointer string dan panjangnya, slice, callback extern C, kesepakatan kepemilikan | ⬜ |
| 037 | Binding untuk Header C: Konsep bindgen dan Validasi Layout | menghasilkan binding, memeriksa size_of, uji kompatibilitas struct | ⬜ |
| 038 | repr Rust versus repr C: Tata Letak dan Padding | urutan field, padding, ukuran struct, repr packed dan risikonya | ⬜ |
| 039 | Alignment dan Cache Line: size_of, align_of, dan False Sharing | align_of, padding manual, cache line 64 byte, benchmark dengan std time | ⬜ |
| 040 | Niche dan Optimasi Layout: Option, Box, NonZero, dan Enum | niche optimization, ukuran Option, discriminant, ukuran enum | ⬜ |
| 041 | MaybeUninit, transmute, dan Memori yang Belum Terinisialisasi | memori uninit, assume_init, transmute dan batas amannya | ⬜ |
| 042 | Mini Proyek: Array Stack Berbasis MaybeUninit | stack berkapasitas tetap tanpa inisialisasi, set_len, uji invarian | ⬜ |

## Blok D — Type System Lanjutan (043-056)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 043 | GATs: Generic Associated Types dan Pola Lending Iterator | associated type dengan lifetime, lending iterator, pinjaman antar iterasi | ⬜ |
| 044 | Const Generics: Array, Matrix Kecil, dan Batasan Const | array berpanjang konstan, operasi per elemen, where clause, impl per ukuran | ⬜ |
| 045 | Const fn dan Kalkulasi Waktu Kompilasi | const fn, evaluasi const, associated const, pemeriksaan saat kompilasi | ⬜ |
| 046 | Trait Upcasting: dari dyn Sub ke dyn Super | upcasting coercion, desain hirarki trait, dampak pada plugin | ⬜ |
| 047 | Auto Trait Mendalam: Send, Sync, dan Negative Impl | auto trait, impl tidak Send dan tidak Sync, PhantomData, dampak ke API | ⬜ |
| 048 | Impl Send dan Sync yang Unsafe: Kapan Boleh dan Cara Membuktikannya | invarian thread safety, dokumentasi keamanan, Safety comment | ⬜ |
| 049 | PhantomData: Penanda Tipe, Varians, dan Drop Check | PhantomData, fungsi penanda, variance, drop check | ⬜ |
| 050 | Varians: Covariant, Contravariant, dan Invariant | subtyping lifetime, varians struct, mengapa Cell invariant | ⬜ |
| 051 | Higher-Ranked Trait Bounds: for dan Pola Callback | HRTB, closure untuk semua lifetime, error umum pada callback | ⬜ |
| 052 | Pemrograman Level Tipe: Bilangan dan Bool di Level Tipe | bilangan Peano di level tipe, trait penjumlahan, konversi ke nilai, batas keterbacaan | ⬜ |
| 053 | Specialization yang Belum Stabil dan Pola Alternatifnya | alasan belum stabil, dispatch saat ini, workaround dengan trait terpisah | ⬜ |
| 054 | Sealed Trait, non_exhaustive, dan Ekstensibilitas Terkendali | sealed pattern, non_exhaustive enum dan struct, pertumbuhan API tanpa breaking | ⬜ |
| 055 | Orphan Rule, Blanket Impl, dan Desain Koherensi | orphan rule, blanket impl, workaround newtype, impl pada tipe asing | ⬜ |
| 056 | Mini Proyek: Lending Iterator untuk Membaca Blok Tanpa Alokasi | GAT, pinjaman buffer, iterator yang meminjam, uji dengan data sintetis | ⬜ |

## Blok E — Konkurensi Lock-Free dan Atomics (057-070)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 057 | Model Memori: Happens-Before dan Relasi Antar Operasi Atomik | model memori, happens-before, data race dan undefined behavior | ⬜ |
| 058 | Ordering Atomik: Relaxed, Acquire, Release, dan SeqCst | acquire dan release, pola publish, kapan SeqCst diperlukan | ⬜ |
| 059 | Compare-Exchange dan Spinlock Sederhana | compare_exchange weak dan strong, spin dengan backoff, kapan spin merugikan | ⬜ |
| 060 | Lock-Free Stack: Treiber Stack dari Nol | head atomik, push dan pop, ABA secara praktis, uji dengan banyak thread | ⬜ |
| 061 | ABA Problem dan Solusinya: Tagged Pointer dan Slot Reuse | ABA, tag versi, pointer dengan bit penanda, reproduksi dan perbaikan | ⬜ |
| 062 | Reclamation Aman: Hazard Pointer dan Epoch secara Konsep | use-after-free pada lock-free, hazard pointer, epoch, pinned | ⬜ |
| 063 | Mutex dari Atomics: Spin Lalu Park | futex secara konsep, thread park, antrean waiter, fairness | ⬜ |
| 064 | Channel SPSC Lock-Free: Ring Buffer Tanpa Alokasi per Item | head dan tail atomik, kapasitas pangkat dua, uji throughput dengan std time | ⬜ |
| 065 | Dari SPSC ke MPMC: Antrean Segment dan Lock Minimal | bounded MPMC, sequence per slot, kapan lock lebih baik | ⬜ |
| 066 | False Sharing: Mengukur dan Menghilangkan dengan Padding | benchmark counter dengan padding, cache line, align 64, hasil yang dapat direproduksi | ⬜ |
| 067 | Backpressure dan Bounded Queue dalam Pipeline Real-Time | bounded channel, kebijakan drop, latency vs throughput, pengukuran | ⬜ |
| 068 | Parker Sederhana: thread park, unpark, dan Wakeup yang Benar | spurious wakeup, flag state atomik, park dengan timeout, waker untuk executor | ⬜ |
| 069 | Sharded Map: Partisi Lock dan Perbandingan dengan Mutex Global | hashing ke shard, RwLock per shard, benchmark baca dan tulis | ⬜ |
| 070 | Mini Proyek: Work-Stealing Deque Ringkas | deque dengan owner dan stealer, perbandingan throughput, uji stress | ⬜ |

## Blok F — no_std, Embedded, dan WebAssembly (071-082)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 071 | no_std: core, alloc, dan Apa yang Hilang | atribut no_std, core vs alloc, pengganti fitur std, binary pertama | ⬜ |
| 072 | Panic Handler, Allocator, dan no_std yang Bisa Dijalankan | panic handler, alloc error handler, lapisan hal minimal untuk target host | ⬜ |
| 073 | Global Allocator Kustom: Pool Allocator untuk no_std | GlobalAlloc, blok ukuran tetap, alignment, uji dengan allocator yang menghitung | ⬜ |
| 074 | Embedded Dasar: Register, Volatile, dan Memory-Mapped IO Simulasi | pointer ke register, read_volatile dan write_volatile, struct peripheral | ⬜ |
| 075 | Interrupt dan Konkurensi di Embedded: Critical Section dan Atomic | interrupt, critical section, state machine, kapan Mutex tidak tersedia | ⬜ |
| 076 | WebAssembly: Model Eksekusi, Linear Memory, dan Fungsi Ekspor | stack machine, modul dan instance, linear memory, ekspor dan impor | ⬜ |
| 077 | Modul Wasm dari Teks: Crate wat dan wasmprinter | merakit modul dari teks, membaca struktur, validasi, tanpa target wasm | ⬜ |
| 078 | Menjalankan Wasm dengan Interpreter Ringan | wasmi, instance, memori, memanggil fungsi ekspor, membaca hasil | ⬜ |
| 079 | WASI: Standar, File System, dan Batas Sandbox | WASI preview, capability, file descriptor, model keamanan | ⬜ |
| 080 | Target wasm32-unknown-unknown: Toolchain dan Batasan | target triple, extern C, glue JavaScript secara konsep, batasan thread | ⬜ |
| 081 | no_std dan alloc di Wasm: Struktur Data di Linear Memory | alloc di wasm, tanpa std, layout memori, batasan ukuran | ⬜ |
| 082 | Mini Proyek: Modul Wasm Penghitung Statistik yang Dijalankan dengan wasmi | modul teks wasm, impor, memori linear, integrasi host | ⬜ |

## Blok G — Rekayasa Performa dan Stabilitas API (083-092)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 083 | Disiplin Benchmark: Pemanasan, Black Box, dan Statistik yang Jujur | std time, median dan persentil, outlier, black box manual | ⬜ |
| 084 | Melacak Alokasi: Global Allocator yang Menghitung | GlobalAlloc, counter alokasi dan byte, menemukan alokasi tersembunyi | ⬜ |
| 085 | Perilaku Cache: Akses Sequential versus Acak dan Prefetch | cache miss, locality, benchmark traversal, struktur yang ramah cache | ⬜ |
| 086 | Branch Prediction dan Layout Data: AoS versus SoA | prediksi cabang, AoS dan SoA, input terurut, benchmark | ⬜ |
| 087 | Monomorphisasi dan Ukuran Biner: Generics versus dyn Trait | waktu kompilasi, ukuran binary, inline vs dyn, trade-off | ⬜ |
| 088 | Membaca Assembly: inline, target-feature, dan Inspeksi Keluaran | emit asm dari compiler, membaca hot loop, vectorization secara konsep | ⬜ |
| 089 | Error Handling di Pustaka: Sumber, Downcast, dan Stabilitas | trait Error lanjutan, downcast, type erasure, kebijakan non_exhaustive | ⬜ |
| 090 | Stabilitas API dan Semver: Minor, Patch, dan Aturan Cargo | breaking change tersembunyi, trait publik, pemeriksaan semver secara konsep | ⬜ |
| 091 | Evolusi API: Deprecation, Migrasi, dan Catatan Rilis | atribut deprecated, path lama, panduan migrasi, kebijakan deprecation | ⬜ |
| 092 | Praktik Rilis Pustaka: Rustdoc, Contoh yang Dites, dan CI | doctest, contoh terdokumentasi, feature matrix, uji MSRV | ⬜ |

## Blok H — Capstone: Interpreter dan Storage Engine (093-100)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 093 | Capstone Interpreter I: Lexer dan Parser untuk Bahasa Kecil | token, AST, recursive descent, error dengan posisi | ⬜ |
| 094 | Capstone Interpreter II: Tree-Walking Evaluator dan Environment | evaluator, scope, fungsi dan closure, error runtime | ⬜ |
| 095 | Capstone Interpreter III: Bytecode dan Stack VM | compiler ke bytecode, stack machine, loop dispatch, perbandingan kecepatan | ⬜ |
| 096 | Capstone Interpreter IV: Arena untuk Nilai tanpa Rc dan RefCell | arena nilai, indeks sebagai referensi, uji dengan program contoh | ⬜ |
| 097 | Capstone Storage I: Halaman, File, dan Layout Slot | page 4 KiB, header, slot, baca dan tulis dengan std fs | ⬜ |
| 098 | Capstone Storage II: Hash Index dan Iterator di Atas Halaman | hash table di halaman, overflow, iterator halaman, uji dengan data sintetis | ⬜ |
| 099 | Capstone Storage III: Write-Ahead Log dan Crash Recovery | wal append, replay idempotent, checksum, simulasi crash dengan seed | ⬜ |
| 100 | Grand Capstone Advanced: Bahasa Query Kecil di Atas Storage Engine | parser, planner sederhana, eksekusi di atas halaman, benchmark dan dokumentasi | ⬜ |
