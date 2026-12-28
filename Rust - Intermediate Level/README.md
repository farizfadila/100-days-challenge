# ROADMAP — 100 Days Challenge: Rust (Intermediate)

Roadmap lengkap 100 topik. Series disusun dalam blok tema yang saling membangun: traits, generics, dan lifetimes → smart pointer dan interior mutability → error handling, modul, dan desain API → konkurensi dengan thread → serialisasi, CLI, dan pengukuran performa → pengantar async → proyek tengah. Setiap topik menghasilkan: notebook tereksekusi (`source/`), modul PDF komprehensif (`modul/`), dan aset Medium post (`medium-post-asset/`).

Status: ✅ selesai · 🔧 dikerjakan · ⬜ terjadwal

Folder seri: `Rust - Intermediate Level/`. Setiap topik dirilis ke repo produksi sebagai folder `NNN - Judul Topik/` berisi `source/` dan `modul/`.

## Blok A — Traits, Generics, dan Lifetimes (001-014)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 001 | Trait Deep Dive: Associated Types, Default Methods, dan Supertrait | associated type vs parameter generik, default method, supertrait, pola desain trait | ⬜ |
| 002 | dyn Trait vs Generics: Object Safety dan Biaya Dynamic Dispatch | object safety, vtable, fat pointer, memilih static atau dynamic dispatch | ⬜ |
| 003 | Generics Lanjutan: Where Clause, impl Trait, dan Turbofish | where clause, impl Trait di argumen dan return, turbofish, monomorphisasi | ⬜ |
| 004 | Lifetimes dalam Praktik: Elision Rules dan Anotasi Eksplisit | tiga aturan elision, anotasi fungsi, struct yang meminjam, umur data | ⬜ |
| 005 | Lifetimes untuk API: 'static, Subtyping, dan Trait Object | 'static sebagai bound, lifetime pada dyn Trait, API yang tidak membocorkan pinjaman | ⬜ |
| 006 | Extension Trait dan Newtype: Menambah Perilaku ke Tipe Asing | orphan rule, extension trait, newtype, Deref | ⬜ |
| 007 | Builder Pattern dan Typestate: API yang Salah Pakai Tidak Bisa Dibangun | builder, typestate, PhantomData, validasi di finish | ⬜ |
| 008 | Operator Overloading: std ops, Index, dan Konsistensi Eq serta Hash | impl Add dan Index, PartialEq dan Hash yang konsisten, kapan tidak perlu overload | ⬜ |
| 009 | Konversi Tipe: From, Into, TryFrom, dan AsRef | From dan Into, TryFrom untuk konversi yang gagal, AsRef dan Borrow | ⬜ |
| 010 | Iterator dari Nol: Implementasi Iterator dan IntoIterator | trait Iterator, IntoIterator, lazy evaluation, size_hint | ⬜ |
| 011 | Combinator Iterator Kustom: Menulis Adapter Sendiri | struktur adaptor, delegasi next, fused iterator, size_hint | ⬜ |
| 012 | Closures: Fn, FnMut, FnOnce, dan Mode Capture | tiga trait closure, move, capture oleh referensi dan nilai, closure sebagai struct | ⬜ |
| 013 | Pipeline Iterator: Lazy Evaluation, Chaining, dan Kapan Kembali ke Loop | chaining, fused iterator, biaya alokasi, keterbacaan | ⬜ |
| 014 | Mini Proyek: Query Builder Kecil dengan Trait, Typestate, dan Lifetimes | trait composition, builder typestate, Display untuk output | ⬜ |

## Blok B — Smart Pointer dan Interior Mutability (015-026)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 015 | Box: Data di Heap, Tipe Rekursif, dan Trait Object | alokasi heap, enum rekursif, dyn Trait, Box sebagai dyn Error | ⬜ |
| 016 | Rc: Shared Ownership untuk Data yang Dimiliki Banyak Pihak | strong count, Clone tanpa menyalin data, Rc vs Clone, kapan Rc bermasalah | ⬜ |
| 017 | RefCell: Borrow Check yang Berpindah ke Runtime | borrow dan borrow_mut, aturan satu mutable, try_borrow, jebakan runtime | ⬜ |
| 018 | Rc dan RefCell: Graf dengan Banyak Pemilik dan Mutasi Terkontrol | node graph, traversal, pola borrow saat iterasi, risiko panic | ⬜ |
| 019 | Weak: Memutus Siklus Rc pada Tree dan Graf | weak count, upgrade, pointer parent, deteksi kebocoran memori | ⬜ |
| 020 | Cell: Interior Mutability untuk Tipe Copy | get, set, take, replace, Cell untuk counter dan flag | ⬜ |
| 021 | Cow: API yang Menerima Pinjaman atau Milik | clone on write, konversi ke Cow, iterator yang meminjam atau memiliki | ⬜ |
| 022 | Deref, DerefMut, dan Deref Coercion | impl Deref untuk smart pointer, coercion, anti-pattern simulasi inheritance | ⬜ |
| 023 | Drop, RAII, dan Urutan Pembebasan Resource | trait Drop, urutan drop field, Option take di dalam drop, drop saat panic | ⬜ |
| 024 | Panduan Memilih Smart Pointer: Box, Rc, RefCell, Cell, dan Cow | tabel keputusan, biaya alokasi dan refcount, kapan beralih ke Arc | ⬜ |
| 025 | Tree Dua Arah: Anak, Parent, dan Iterator dengan Rc serta Weak | node parent dan child, upgrade, iterator yang meminjam RefCell | ⬜ |
| 026 | Mini Proyek: Event Bus Kecil dengan Rc, RefCell, dan Weak | daftar subscriber, Weak untuk listener, pengiriman event tanpa siklus | ⬜ |

## Blok C — Error Handling, Modul, dan Desain API (027-040)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 027 | Merancang Error Type: Enum Error Manual Ala thiserror | error enum per crate, Display dan Error manual, variant dan payload | ⬜ |
| 028 | Rantai Penyebab: source, Error Chaining, dan Laporan Akar Masalah | impl source, error chaining, melintasi rantai, konteks tambahan | ⬜ |
| 029 | Helper Ala anyhow: Konteks dan Konversi Error di Aplikasi | wrapper error, trait Context buatan sendiri, error library vs application | ⬜ |
| 030 | panic vs Result: Kebijakan Kegagalan di Pustaka dan Aplikasi | kapan panic wajar, invariant, return vs panic, dokumentasi kontrak | ⬜ |
| 031 | Panic Hook dan catch_unwind: Mengelola Kegagalan Tak Terduga | set_hook, resume_unwind, catch_unwind, UnwindSafe | ⬜ |
| 032 | Modul, Path, dan Visibilitas: Menata Pustaka Rust | mod, use path, pub crate, re-export, struktur folder | ⬜ |
| 033 | Cargo Workspace: Beberapa Crate dalam Satu Repo | workspace Cargo.toml, crate library dan binary, dependensi antar crate | ⬜ |
| 034 | Rustdoc dan Doctest: Dokumentasi yang Ikut Dites | doc comment, contoh berjalan, test doc, link antar halaman dokumentasi | ⬜ |
| 035 | Desain API Pustaka: Tipe Publik, Sealing, dan Kompatibilitas | sealed trait, non_exhaustive, newtype publik, menyembunyikan detail | ⬜ |
| 036 | Testing Lanjutan: Unit, Integration, dan Doc Test | modul tests, folder tests, fixture, pengujian jalur error | ⬜ |
| 037 | Pengujian dengan Generator Acak Berseed Tetap Tanpa Crate | LCG sederhana, input acak deterministik, invariant dan oracle sederhana | ⬜ |
| 038 | Mengukur Performa: Instant, Release Profile, dan Disiplin Benchmark | Instant, build release, pemanasan, median dan outlier | ⬜ |
| 039 | Cargo Features: Kompilasi Bersyarat dan Dependensi Opsional | tabel features, cfg dengan feature, default vs optional, dependensi minimal | ⬜ |
| 040 | Mini Proyek: Pustaka Validasi Kecil dengan Error Type Kaya | error enum dengan source, builder, API publik terseal, doctest | ⬜ |

## Blok D — Konkurensi dengan Thread (041-055)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 041 | Thread Dasar: spawn, join, dan Move Closure | thread spawn, JoinHandle, move closure, nilai kembalian thread | ⬜ |
| 042 | Send dan Sync Dasar: Apa yang Boleh Diantar ke Thread | marker trait, bound Send, Rc vs Arc, mengapa RefCell tidak Sync | ⬜ |
| 043 | Channel mpsc: Mengalirkan Data antar Thread | mpsc channel, Sender dan Receiver, iterasi receiver, backpressure dengan SyncSender | ⬜ |
| 044 | Mutex dan RwLock: Shared State Lintas Thread | lock dan read, poisoning, granularitas lock, kapan RwLock membantu | ⬜ |
| 045 | Arc: Shared Ownership Lintas Thread | Arc clone, Arc dengan Mutex di dalamnya, Weak, kapan Arc tidak perlu | ⬜ |
| 046 | Atomics Dasar: Counter dan Flag dengan Ordering Praktis | AtomicBool dan AtomicUsize, fetch_add, Relaxed dan SeqCst, kapan tetap pakai Mutex | ⬜ |
| 047 | Scoped Threads: Meminjam Lintas Thread tanpa Arc | thread scope, borrow data lokal, join hasil, batas umur scope | ⬜ |
| 048 | Pola Worker Pool: Distribusi Tugas dengan Channel | worker tetap, channel pekerjaan, hasil per tugas, shutdown | ⬜ |
| 049 | Pola Actor: Mutasi Tunggal di Balik Channel | kepemilikan state di satu thread, pesan request dan response, mailbox | ⬜ |
| 050 | Shutdown Bersih: Drop, Join, dan Poisoned Lock | sinyal berhenti, join semua thread, memulihkan lock dari PoisonError | ⬜ |
| 051 | Race Condition yang Bisa Direproduksi: Lost Update dan Heisenbug | lost update tanpa lock, reproduksi dengan seed tetap, perbaikan dengan atomics dan Mutex | ⬜ |
| 052 | Rayon: par_iter untuk Data Parallelism | into_par_iter, map dan reduce, benchmark sequential vs paralel dengan std time | ⬜ |
| 053 | Rayon Lanjutan: join, scope, dan ThreadPool Kustom | rayon join, rayon scope, ThreadPoolBuilder, work stealing secara konsep | ⬜ |
| 054 | Membandingkan Model Paralel: Thread Manual vs Rayon | pembagian chunk manual, overhead spawn, speedup dan efisiensi, hukum Amdahl | ⬜ |
| 055 | Mini Proyek: Pipeline Log Sintetis dengan Channel dan Rayon | tahap producer dan consumer, tahap paralel, backpressure, pengukuran throughput | ⬜ |

## Blok E — Serialisasi, CLI, dan Pengukuran Performa (056-070)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 056 | Serde Dasar: Derive Serialize dan Deserialize untuk Struct dan Enum | derive, JSON ke struct dan sebaliknya, error deserialize, data sintetis | ⬜ |
| 057 | Atribut Serde: rename, default, tag, dan Bentuk JSON Enum | rename_all, default, representasi enum, internally dan adjacently tagged | ⬜ |
| 058 | Serialize dan Deserialize Manual untuk Tipe Kustom | impl Serialize, impl Deserialize, visitor, validasi saat parsing | ⬜ |
| 059 | Evolusi Skema dengan Serde: Field Opsional, alias, dan Kompatibilitas | field Option, alias, untagged, kebijakan kompatibilitas data lama | ⬜ |
| 060 | Format Konfigurasi dan Tabel: TOML dan CSV dengan Crate Ringan | toml untuk config, csv untuk data tabel, error per baris | ⬜ |
| 061 | Parsing Manual: Tokenizer dan Parser Ekspresi Kecil | lexer, parser recursive descent, precedence, pesan error dengan posisi | ⬜ |
| 062 | clap Derive: CLI dari Struct | derive Parser, argumen dan opsi, help otomatis, nilai default | ⬜ |
| 063 | clap Lanjutan: Subcommand, Validasi Argumen, dan Exit Code | subcommand, value_parser, validasi silang, exit code yang tepat | ⬜ |
| 064 | Konfigurasi Berlapis: Default, File, Env, dan Flag | prioritas sumber, merge config, tipe konfigurasi, pesan error yang jelas | ⬜ |
| 065 | File IO dengan std: BufReader, BufWriter, dan Penanganan Error | read_to_string, buffer, jenis io Error, Path dan PathBuf | ⬜ |
| 066 | Koleksi std Lanjutan: BTreeMap, VecDeque, BinaryHeap, dan Kapan Memakainya | kompleksitas operasi, urutan terjaga, heap sebagai priority queue, benchmark kecil | ⬜ |
| 067 | Biaya Alokasi: with_capacity, Reuse Buffer, dan Clone yang Tidak Perlu | realokasi Vec, amortisasi, memindahkan vs mengkloning, mengukur dengan std time | ⬜ |
| 068 | String, str, OsString, dan PathBuf: Teks dan Path yang Aman | UTF-8, ownership string, konversi, path lintas platform | ⬜ |
| 069 | Profiling Ringan: Menemukan Hot Path tanpa Alat Berat | std time, instrumentasi manual, tabel waktu per tahap, sebelum dan sesudah optimasi | ⬜ |
| 070 | Mini Proyek: CLI Laporan Statistik dari Log Sintetis | clap, serde, dan rayon, output JSON dan tabel, test integration | ⬜ |

## Blok F — Pengantar Async (071-087)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 071 | Mengapa Async: IO-Bound vs CPU-Bound dan Model Poll | biaya thread, blocking vs non-blocking, poll, kapan async tidak membantu | ⬜ |
| 072 | Future Trait: Poll, Context, dan Waker | Poll Ready dan Pending, waker, future yang di-poll ulang, contoh future sederhana | ⬜ |
| 073 | async fn sebagai State Machine: Apa yang Dihasilkan Compiler | desugaring async dan await, status Pin, ukuran future, bound Send | ⬜ |
| 074 | Tokio Dasar: Runtime, spawn, JoinHandle, dan Scheduler | atribut tokio main, multi-thread runtime, spawn dan join, timer | ⬜ |
| 075 | Menulis Future Manual: YieldNow dan Delay Sederhana | impl Future, wake_by_ref, future tanpa runtime, poll pertama dan Pending | ⬜ |
| 076 | Menggabungkan Future: join, try_join, dan select | join dan join_all, try_join pada Result, select, cabang else | ⬜ |
| 077 | Timeout, Abort, dan Cancellation Safety | timeout dari tokio, AbortHandle, operasi yang aman dibatalkan, drop future | ⬜ |
| 078 | JoinSet, AbortHandle, dan Cooperative Scheduling | JoinSet, AbortHandle, yield_now, budget dan starvation | ⬜ |
| 079 | Async Channel di Tokio: mpsc, oneshot, dan broadcast | tokio mpsc, oneshot, broadcast, backpressure pada bounded channel | ⬜ |
| 080 | Stream dan Sink: Async Iterator dan Backpressure | trait Stream, StreamExt, next dan buffer_unordered, Sink | ⬜ |
| 081 | Async Mutex vs std Mutex: Memilih yang Tepat | tokio Mutex, hold lintas await, std Mutex untuk data singkat, RwLock async | ⬜ |
| 082 | Future Send vs tidak Send: MutexGuard Lintas await | kenapa future kehilangan Send, guard di dalam await, restrukturisasi, bound saat spawn | ⬜ |
| 083 | Blocking dalam Async: spawn_blocking dan Thread OS | blocking di atas runtime, spawn_blocking, thread untuk pekerjaan CPU-bound | ⬜ |
| 084 | Logging Ringan pada Aplikasi Async: Facade log dan Field Terstruktur | crate log, level, target, field terstruktur, tanpa framework berat | ⬜ |
| 085 | block_on Sederhana: Menjalankan Future di Main tanpa Runtime | waker berbasis thread parker, Condvar, block_on manual, kapan cukup | ⬜ |
| 086 | Memilih Model Konkurensi: Thread OS, Rayon, atau Async | tabel keputusan, latency dan throughput, IO vs CPU, overhead | ⬜ |
| 087 | Mini Proyek: Worker Asinkron untuk Antrean Tugas IO Lokal | bounded channel, worker task, timeout per tugas, hasil agregat | ⬜ |

## Blok G — Proyek Tengah: Alat Analisis Log (088-100)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 088 | Proyek Tengah: Perencanaan Arsitektur dan Struktur Workspace | pemisahan crate, kontrak modul, sketsa API, rencana pengujian | ⬜ |
| 089 | Proyek Tengah: Kontrak Data dengan Serde dan Error Type | skema record, error enum, kompatibilitas, doctest kontrak | ⬜ |
| 090 | Proyek Tengah: Mesin Inti Sequential | pipeline per tahap, iterator, unit test dengan data sintetis berseed tetap | ⬜ |
| 091 | Proyek Tengah: Paralelisasi dengan Rayon | par_iter pada tahap berat, ukuran chunk, speedup dan efisiensi | ⬜ |
| 092 | Proyek Tengah: Antrean Tugas Asinkron untuk IO Lokal | tokio task, bounded channel, timeout, backpressure | ⬜ |
| 093 | Proyek Tengah: CLI dengan clap, Subcommand, dan Progress Sederhana | subcommand, output ke stderr, indikator progress, exit code | ⬜ |
| 094 | Proyek Tengah: Konfigurasi Berlapis serta Output JSON dan Tabel | default, file, env, format output, pengujian integration | ⬜ |
| 095 | Proyek Tengah: Testing Lintas Crate dan Fixture | integration test, fixture sintetis, doctest, util test di crate terpisah | ⬜ |
| 096 | Proyek Tengah: Benchmark dan Optimasi Hot Path | std time, profil per tahap, alokasi, sebelum dan sesudah | ⬜ |
| 097 | Proyek Tengah: Rustdoc, README Teknis, dan Contoh Penggunaan | doc comment, contoh berjalan, catatan desain, changelog | ⬜ |
| 098 | Proyek Tengah: Refactor dengan Clippy dan Pola Idiomatik | lints, clippy pedantic, penyederhanaan API, benchmark ulang | ⬜ |
| 099 | Proyek Tengah: Review Mandiri dan Pengujian dengan Input Acak | checklist review, input acak berseed tetap, perbaikan terakhir | ⬜ |
| 100 | Grand Capstone Intermediate: Alat Analisis Log Sintetis End-to-End | CLI, konfigurasi, pipeline paralel dan async, output, dokumentasi | ⬜ |
