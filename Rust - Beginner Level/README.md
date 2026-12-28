# ROADMAP — 100 Days Challenge: Rust (Beginner)

Roadmap lengkap 100 topik untuk pembaca yang baru pertama kali menyentuh Rust. Series disusun dalam blok tema yang saling membangun: setup, variabel, dan tipe → operator, control flow, dan fungsi → ownership, borrowing, dan slice → struct, enum, dan pattern matching → collections, error handling, dan iterator → generics, trait, dan crates → testing, dokumentasi, dan CLI → proyek akhir. Setiap topik menghasilkan: notebook tereksekusi (`source/`), modul PDF komprehensif (`modul/`), dan aset Medium post (`medium-post-asset/`). Kode Rust ditulis di sel `%%bash` sebagai heredoc ke file `.rs`, lalu dikompilasi dan dijalankan dengan `rustc` atau `cargo run`; crate yang dipakai hanya yang ringan (clap, serde, rand, anyhow) supaya kompilasi selesai di bawah 2 menit.

Status: ✅ selesai · 🔧 dikerjakan · ⬜ terjadwal

Folder seri: `Rust - Beginner Level/`. Setiap topik dirilis ke repo produksi sebagai folder `NNN - Judul Topik/` berisi `source/` dan `modul/`.

## Blok A — Setup, Variabel, dan Tipe (001-012)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 001 | Instalasi Rust dan Cargo: Hello World Pertama dengan rustup | rustup, toolchain, hello world | ⬜ |
| 002 | Anatomi Proyek Cargo: Cargo.toml, src, dan Folder target | manifest, dependency section, target directory | ⬜ |
| 003 | Alur Kerja Cargo: check, build, run, fmt, dan clippy | incremental build, cargo check, rustfmt, linter | ⬜ |
| 004 | Variabel dan Mutabilitas: let, mut, dan Shadowing | binding immutabel, shadowing, scope | ⬜ |
| 005 | Tipe Data Primitif: Integer, Float, Bool, dan Char | integer overflow, presisi float, char unicode | ⬜ |
| 006 | Tipe Compound: Tuple dan Array | destructuring, indexing, iterasi array | ⬜ |
| 007 | Konversi Tipe: as, From, dan Into | cast, lossy conversion, konversi aman | ⬜ |
| 008 | Type Inference dan Anotasi Tipe: Kapan Rust Perlu Diberi Tahu | inference, annotation, default numeric type | ⬜ |
| 009 | Konstanta dan Static: const, static, dan Selisihnya dengan let | const, static, compile-time value | ⬜ |
| 010 | Ekspresi vs Statement: Blok yang Mengembalikan Nilai | expression, statement, block value | ⬜ |
| 011 | Format Output: println!, placeholder, dan Formatting Angka | format macro, precision, padding | ⬜ |
| 012 | Membaca Pesan Error Kompiler: Kode E dan Cara Mengartikannya | error code, diagnostic, rustc --explain | ⬜ |

## Blok B — Operator, Control Flow, dan Fungsi (013-024)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 013 | Operator dan Ekspresi: Aritmetika, Perbandingan, dan Logika | arithmetic, comparison, short-circuit | ⬜ |
| 014 | if, else if, dan else sebagai Ekspresi | conditional, branching, nilai balik | ⬜ |
| 015 | match: Pattern Matching Dasar | arm, exhaustiveness, wildcard | ⬜ |
| 016 | loop, while, dan for: Tiga Cara Mengulang | iteration, break dengan nilai, loop label | ⬜ |
| 017 | Range dan Iterasi dengan for | inclusive range, step_by, rev | ⬜ |
| 018 | Fungsi: Parameter, Return Value, dan Tail Expression | signature, implicit return, early return | ⬜ |
| 019 | Mengembalikan Banyak Nilai: Tuple dan Destructuring | return tuple, destructuring assignment | ⬜ |
| 020 | Closure Dasar: Fungsi Tanpa Nama | closure syntax, environment capture, Fn trait | ⬜ |
| 021 | Fungsi Tingkat Tinggi: Closure dan fn sebagai Argumen | fn pointer, closure param, callback | ⬜ |
| 022 | Rekursi dan Batas Stack: Faktorial dan Fibonacci | base case, stack overflow, iterative alternative | ⬜ |
| 023 | Option: Nilai yang Mungkin Tidak Ada | Some, None, match, unwrap vs expect | ⬜ |
| 024 | Pola Umum dengan Option: unwrap_or, map, dan and_then | combinator, chaining, default value | ⬜ |

## Blok C — Ownership, Borrowing, dan Slice (025-036)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 025 | Ownership: Setiap Nilai Punya Satu Pemilik | move semantics, owner, drop | ⬜ |
| 026 | Move vs Clone: Kapan Data Berpindah, Kapan Disalin | move, clone, Copy type | ⬜ |
| 027 | Borrowing Imutabel: Banyak Pembaca untuk Satu Nilai | shared reference, aliasing, non-null pointer | ⬜ |
| 028 | Borrowing Mutable: Satu Penulis Eksklusif | mutable reference, aliasing rule, non-lexical lifetime | ⬜ |
| 029 | Aturan Borrowing: Mengapa Borrow Checker Menolak Pola Ini | borrow checker, aliasing xor mutability, lifetime intro | ⬜ |
| 030 | Slice: Membaca Bagian Vec dan String Tanpa Menyalin | slice type, range index, fat pointer | ⬜ |
| 031 | String vs &str: Kepemilikan Teks di Rust | owned string, string slice, UTF-8 boundary | ⬜ |
| 032 | Lifetime Elision: Kapan Anotasi Diperlukan | elision rule, lifetime annotation, struct field | ⬜ |
| 033 | Lifetime pada Fungsi yang Mengembalikan Referensi | returned reference, longest fn, input lifetime | ⬜ |
| 034 | Struct dengan Referensi vs Struct yang Memiliki Data | struct field lifetime, owned vs borrowed, kapan memilih | ⬜ |
| 035 | Method: impl, self, dan Pilihan Receiver | impl block, &self, &mut self, self | ⬜ |
| 036 | Drop dan RAII: Pembebasan Sumber Daya yang Deterministik | Drop trait, RAII, cleanup | ⬜ |

## Blok D — Struct, Enum, dan Pattern Matching (037-046)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 037 | Struct: Mendefinisikan Tipe Data Sendiri | named field, tuple struct, unit struct | ⬜ |
| 038 | Associated Function dan Constructor: impl Tanpa self | associated function, new, Default trait | ⬜ |
| 039 | Enum: Tipe dengan Varian Terbatas | variant, Option, discriminant | ⬜ |
| 040 | Enum dengan Data: Varian yang Membawa Nilai | data-carrying variant, Option, Result intro | ⬜ |
| 041 | Pattern Matching Lanjutan: Guard, Binding, dan Or-pattern | if guard, @ binding, or-pattern | ⬜ |
| 042 | Destructuring Struct dan Enum dalam Match | destructuring, nested pattern, wildcard | ⬜ |
| 043 | if let dan let else: Match Ringkas untuk Satu Kasus | if let, let else, early exit | ⬜ |
| 044 | while let: Perulangan dengan Pattern | while let, pop loop, pattern in loop | ⬜ |
| 045 | Box: Menyimpan Data di Heap | Box, heap allocation, recursive type | ⬜ |
| 046 | Rangkaian Method: Builder Pattern Sederhana | method chain, builder, consuming self | ⬜ |

## Blok E — Collections, Error Handling, dan Iterator (047-062)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 047 | Vec: Array Dinamis yang Serbaguna | push, pop, capacity vs len | ⬜ |
| 048 | Kapasitas Vec: Realokasi dan Biaya Push | capacity growth, reallocation, with_capacity | ⬜ |
| 049 | String: UTF-8, push_str, dan Operasi Dasar | push_str, concat, panjang byte vs char | ⬜ |
| 050 | chars, bytes, dan Unicode: Menelusuri Isi String | chars, bytes, grapheme cluster | ⬜ |
| 051 | HashMap: Key-Value dengan Hashing | entry API, insert vs get, nilai default | ⬜ |
| 052 | HashSet dan BTreeMap: Memilih Struktur Data yang Tepat | set membership, ordered map, kompleksitas | ⬜ |
| 053 | Tiga Bentuk Iterasi Collection: iter, iter_mut, dan into_iter | iter vs into_iter, ownership saat loop, referensi | ⬜ |
| 054 | Pengurutan dan Pencarian: sort, sort_by_key, dan binary_search | sort, comparator, binary search | ⬜ |
| 055 | panic! vs Result: Kapan Gagal Total, Kapan Pulih | panic, recoverable error, unwind | ⬜ |
| 056 | Result: Menangani Error yang Bisa Dipulihkan | Ok, Err, match pada result | ⬜ |
| 057 | Operator ? untuk Propagasi Error | question mark, early return, konversi From | ⬜ |
| 058 | Menulis Tipe Error Sendiri: Enum, Display, dan From | custom error enum, Display impl, From impl | ⬜ |
| 059 | anyhow untuk Error Aplikasi: Context dan main yang Mengembalikan Result | anyhow, context, main Result | ⬜ |
| 060 | Iterator Dasar: map, filter, dan collect | adaptor, lazy evaluation, collect ke Vec | ⬜ |
| 061 | Iterator Kombinasi: zip, enumerate, fold, dan chain | zip, enumerate, fold, chain | ⬜ |
| 062 | Iterator vs for Loop: Kapan Memakai Mana | readability, performance, zero-cost abstraction | ⬜ |

## Blok F — Generics, Trait, dan Crates (063-074)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 063 | Generic Function: Satu Fungsi untuk Banyak Tipe | type parameter, monomorphization, inference | ⬜ |
| 064 | Generic Struct dan Enum: Memegang Tipe Apa Pun | generic struct, generic enum, Option dan Result sebagai contoh | ⬜ |
| 065 | Trait: Mendefinisikan Perilaku Bersama | trait definition, impl Trait for Type, default method | ⬜ |
| 066 | Trait Bound: Membatasi Generic pada Tipe yang Cocok | trait bound, where clause, impl Trait | ⬜ |
| 067 | Trait Standar: Display, Debug, dan Clone | manual impl Display, derive, debug formatting | ⬜ |
| 068 | derive: Meminta Kompiler Menulis Impl | derive macro, Default, PartialEq | ⬜ |
| 069 | Module dan Path: Memecah Program ke Beberapa File | mod, use, pub, path resolution | ⬜ |
| 070 | Visibilitas: pub, pub(crate), dan Re-export | visibility, re-export, mod tree | ⬜ |
| 071 | Menambahkan Crate dari crates.io: rand | dependency, semver, Cargo.lock, thread_rng | ⬜ |
| 072 | serde dan serde_json: Serialize dan Deserialize | derive Serialize, parse JSON, write JSON | ⬜ |
| 073 | clap: Argument Parsing untuk CLI | clap derive, flag, positional, subcommand | ⬜ |
| 074 | Struktur Proyek Library dan Binary: lib.rs dan main.rs | lib vs bin, pub API, integration test path | ⬜ |

## Blok G — Testing, Dokumentasi, dan CLI (075-086)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 075 | Unit Test dengan #[test]: assert!, assert_eq!, dan should_panic | unit test, assertion, panic test | ⬜ |
| 076 | Organisasi Test: mod tests dan Folder tests | test module, integration test, testable design | ⬜ |
| 077 | Dokumentasi: Doc Comment, Doctest, dan cargo doc | doc comment, doctest, cargo doc | ⬜ |
| 078 | Red-Green Loop: Menulis Test Sebelum Kode | test first, edge case, refactor | ⬜ |
| 079 | Argument Parsing Manual: std::env::args | args, match, exit code | ⬜ |
| 080 | Membaca File: fs::read_to_string dan BufReader | read_to_string, BufReader, baris per baris | ⬜ |
| 081 | Menulis File: fs::write, OpenOptions, dan BufWriter | fs::write, append mode, BufWriter | ⬜ |
| 082 | Membaca Stdin dan Menulis ke Stderr: io::stdin dan eprintln! | read_line, lines, pipe, stderr | ⬜ |
| 083 | Bekerja dengan Path dan Direktori: Path, PathBuf, dan metadata | Path, PathBuf, create_dir_all, walk dir | ⬜ |
| 084 | Menangani Waktu dan Durasi: Instant dan SystemTime | Instant, elapsed, formatting waktu | ⬜ |
| 085 | Exit Code dan Pesan Error CLI yang Ramah | exit code, stderr, user message | ⬜ |
| 086 | Integrasi clap: Subcommand, Default, dan Validasi | subcommand, default_value, validation | ⬜ |

## Blok H — Proyek Akhir: CLI Pencatat Pengeluaran (087-100)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 087 | Perencanaan Proyek: Spesifikasi Fitur dan Struktur Modul | spesifikasi fitur, struktur modul, data model | ⬜ |
| 088 | Proyek: Struktur Cargo, Modul, dan Tipe Data Model | cargo new, mod, struct, enum | ⬜ |
| 089 | Proyek: Penyimpanan JSON dengan serde_json | serde_json, fs, load dan save | ⬜ |
| 090 | Proyek: Command tambah dengan clap | clap derive, validasi input, pesan error | ⬜ |
| 091 | Proyek: Command daftar dengan Filter dan Format Tabel | filter iterator, format tabel, alignment | ⬜ |
| 092 | Proyek: Command ringkasan per Kategori dan Bulan | HashMap, groupby, sorting | ⬜ |
| 093 | Proyek: Penanganan Error dengan anyhow dan Exit Code | anyhow context, exit code, pesan ramah | ⬜ |
| 094 | Proyek: Impor CSV Manual Tanpa Crate Tambahan | split, parse, baris rusak | ⬜ |
| 095 | Proyek: Unit Test dan Integration Test untuk CLI | unit test, integration test, fixture | ⬜ |
| 096 | Proyek: Dokumentasi, README, dan Contoh Pemakaian | doc comment, readme, usage example | ⬜ |
| 097 | Proyek: Build Release dan Pengukuran Waktu Eksekusi | release build, Instant, ukuran binari | ⬜ |
| 098 | Proyek: Refactor Menjadi Trait dan Module yang Bersih | refactor, trait, separation of concern | ⬜ |
| 099 | Proyek: Anggaran Bulanan dan Peringatan Batas | budget struct, threshold, warning output | ⬜ |
| 100 | Penutup: Rilis Binari, Ringkasan 100 Hari, dan Langkah ke Level Intermediate | release build, recap, next step | ⬜ |
