# ROADMAP — 100 Days Challenge: Data Engineer (Advanced)

Roadmap lengkap 100 topik. Series ini menuntaskan cara bernalar tentang sistem data yang tersebar, berjalan terus-menerus, dan diandalkan banyak tim. Blok disusun berurutan: distributed processing dan internal engine → semantik stream processing → CDC dan pipeline incremental → table format lakehouse → data mesh, contract, governance, dan lineage → performance tuning dan perencanaan biaya → keandalan pipeline → feature pipeline dan capstone. Setiap topik menghasilkan: notebook tereksekusi (`source/`), modul PDF komprehensif (`modul/`), dan aset Medium post (`medium-post-asset/`). Sistem berat seperti Spark, Flink, Kafka, dan warehouse awan tidak dipasang; setiap konsep dibangun lewat simulasi ringan atau dijalankan dengan DuckDB dan Polars sebagai mesin pengganti.

Status: ✅ selesai · 🔧 dikerjakan · ⬜ terjadwal

Folder seri: `Data Engineer - Advanced Level/`. Setiap topik dirilis ke repo produksi sebagai folder `NNN - Judul Topik/` berisi `source/` dan `modul/`.

## Blok A — Distributed Processing dan Internal Engine via Simulasi (001-013)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 001 | Paralelisme Lokal: Thread, Partisi, dan Cara Polars Membagi Kerja | model thread, pemekahan partisi, latency vs throughput | ⬜ |
| 002 | Mengapa Shuffle Mahal: Simulasi Mini Shuffle di Atas DuckDB | stage boundary, biaya network, spill ke disk | ⬜ |
| 003 | Strategi Partitioning: Hash, Range, Round-robin, dan Kapan Memakainya | hash bucket, range boundary, data locality | ⬜ |
| 004 | Data Skew: Mendeteksi dan Menyembuhkan Partisi Panas | distribusi key, salting, two-phase aggregation | ⬜ |
| 005 | Broadcast Join vs Shuffle Join: Kapan Tabel Kecil Menang | build side, size threshold, cost model sederhana | ⬜ |
| 006 | Membaca Query Plan: Logical Plan, Physical Plan, dan Cost Estimasi | aturan optimasi, physical operator, estimasi kardinalitas | ⬜ |
| 007 | Adaptive Query Execution: Simulasi AQE dari Statistik Runtime | partition coalescing, join strategy switch, skew split | ⬜ |
| 008 | Memory Management Executor: Execution Memory vs Storage Memory | unified memory, spill policy, cache eviction | ⬜ |
| 009 | Whole-Stage Codegen dan Vektorisasi: Loop Fusion dan Cache Locality | interpreted vs compiled, loop fusion, benchmark lokal | ⬜ |
| 010 | Graceful Degradation: Spill, Memory Limit, dan Query yang Tidak Jatuh | memory budget, out-of-core join, batas memori DuckDB | ⬜ |
| 011 | Cost Model Join Distributed: Shuffle Hash, Sort-Merge, dan Grace Hash | build vs probe, spill join, ukuran build side | ⬜ |
| 012 | Optimasi Baca Parquet: Row Group, Page, dan Statistik Min-Maks | predicate pushdown, page index, parallel scan | ⬜ |
| 013 | Simulator Mini Query Engine: Executor Agregasi Paralel dari Nol | hash aggregate, partial vs final, merge phase | ⬜ |

## Blok B — Semantik Stream Processing (014-026)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 014 | Model Waktu dalam Stream: Event Time vs Processing Time | watermark clock, lateness, skew antar-partisi | ⬜ |
| 015 | Watermark Engine: Membangun Generator Watermark dari Event Stream | periodic watermark, idleness, punctuated watermark | ⬜ |
| 016 | Windowing: Tumbling, Sliding, Session, dan Global | window bounds, allowed lateness, window merging | ⬜ |
| 017 | Late Data: Side Output, Allowed Lateness, dan Pembaruan Hasil | late record routing, retraction, window re-fire | ⬜ |
| 018 | State dalam Stream Processing: Value, List, Map, dan Aggregating State | keyed state, state TTL, cleanup timer | ⬜ |
| 019 | Checkpointing dan Recovery: Replay yang Konsisten dari Source Log | barrier alignment, savepoint, restore simulasi | ⬜ |
| 020 | Exactly-Once vs At-Least-Once: Mock Sink yang Menghitung Duplikat | idempotent sink, two-phase commit, dedup state | ⬜ |
| 021 | Deduplikasi Event: Bloom Filter dan State Store dengan TTL | membership probabilistik, false positive rate, pembersihan state | ⬜ |
| 022 | Emit Policy: Trigger, Micro-batch vs Continuous, dan Trade-off Latensi | emit on trigger, micro-batch, latency vs completeness | ⬜ |
| 023 | Stream Join: Window Join, Interval Join, dan Stream-Table Join | temporal constraint, state retention, outer join semantics | ⬜ |
| 024 | Sessionization Real-time: Session Window Tanpa Framework | gap threshold, state per key, timeout trigger | ⬜ |
| 025 | Log Compaction dan Retention: Topik yang Menyimpan Nilai Terakhir per Key | key-based compaction, retention policy, replay semantics | ⬜ |
| 026 | Backpressure dan Rate Limiting: Simulasi Producer-Consumer dengan Buffer | bounded buffer, credit-based flow, load shedding | ⬜ |

## Blok C — CDC dan Pipeline Incremental (027-037)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 027 | Change Data Capture: Log-based vs Query-based CDC | WAL mining, snapshot lalu tail, beban ke sumber | ⬜ |
| 028 | Envelope Perubahan: Operation, Commit Position, dan Urutan Per Key | insert-update-delete, commit position, out-of-order event | ⬜ |
| 029 | Replay Log CDC dengan DuckDB: dari Envelope ke Tabel State | upsert loop, tombstone delete, checkpoint offset | ⬜ |
| 030 | SCD Type 2 dari Aliran CDC: Menutup dan Membuka Versi Baris | effective_from, effective_to, penanganan delete | ⬜ |
| 031 | Menerapkan CDC ke File Parquet: Merge, Upsert, dan Konsekuensi Ukuran File | merge into, upsert file, small file problem | ⬜ |
| 032 | Incremental Load dengan Watermark Kolom: Delta Load Tanpa CDC | watermark column, overlap window, dedup versi terbaru | ⬜ |
| 033 | Idempotent Write: Menulis Ulang Partition Tanpa Duplikat | deterministic path, partition overwrite, load manifest | ⬜ |
| 034 | Late-Arriving Data di Batch: Window Overlap dan Restatement | late-arriving dimension, restatement window, downstream replay | ⬜ |
| 035 | Incremental Join: Memperbarui Hasil Join Tanpa Recompute Penuh | affected partition, delta probe, incremental view maintenance | ⬜ |
| 036 | Materialized View Incremental: Delta Propagation dan Pemeliharaan Index | delta propagation, differential dataflow, index maintenance | ⬜ |
| 037 | Kerangka Incremental Reusable: Checkpoint, Manifest, dan Unit of Work | checkpoint table, run manifest, retry yang aman diulang | ⬜ |

## Blok D — Table Format Lakehouse (038-048)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 038 | Anatomi Table Format: Metadata Log, Manifest, dan Data File | metadata log, manifest list, snapshot isolation | ⬜ |
| 039 | Snapshot dan Time Travel: Membaca Tabel pada Versi Tertentu | snapshot id, time travel, snapshot expiry | ⬜ |
| 040 | Copy-on-write vs Merge-on-read: Trade-off Latensi Baca dan Tulis | COW vs MOR, delete file, compaction requirement | ⬜ |
| 041 | Partitioning di Lakehouse: Identity, Bucket, dan Truncate Transform | identity transform, bucketing, hidden partitioning | ⬜ |
| 042 | Clustering Data: Z-order dan Hilbert Curve untuk Query Multi-dimensi | z-order curve, hilbert curve, range clustering | ⬜ |
| 043 | Compaction dan Small File Problem: Menjaga Jumlah File Tetap Wajar | target file size, bin-packing, compaction job | ⬜ |
| 044 | Schema Evolution: Menambah Kolom, Memperluas Tipe, dan Rename | column add, type widening, rename safety | ⬜ |
| 045 | Positional Delete vs Deletion Vector: Cara Table Format Menghapus Baris | delete file, deletion vector, rewrite trade-off | ⬜ |
| 046 | Evolusi Spec Partisi: Menambah Kolom Partisi Tanpa Rewrite | partition evolution, spec id, routing rule | ⬜ |
| 047 | Branching dan Tagging Snapshot: Release, QA, dan Cherry-pick | snapshot tag, branch, cherry-pick commit | ⬜ |
| 048 | Iceberg, Delta, Hudi: Perbandingan Konsep di Atas Simulator | manifest tree, delta log, file grouping | ⬜ |

## Blok E — Data Mesh, Contract, Governance, dan Lineage (049-062)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 049 | Anatomi Data Contract: Schema, Semantics, SLA, dan Kepemilikan | schema, semantic contract, freshness SLA | ⬜ |
| 050 | Kontrak Antara Produsen dan Konsumen: Alur Review Perubahan | producer-consumer, breaking change policy, review flow | ⬜ |
| 051 | Kompatibilitas Schema: Backward, Forward, dan Full | backward compatible, forward compatible, compatibility check | ⬜ |
| 052 | Menerapkan Kontrak dalam Kode: Validasi Schema saat Load dan di CI | schema registry simulasi, validate on write, CI gate | ⬜ |
| 053 | Data Product: Boundary, Owner, dan Service Level Objective | domain ownership, input-output port, SLO | ⬜ |
| 054 | Data Mesh Federated: Governance Terdesentralisasi dan Platform Self-service | federated governance, platform self-service, domain autonomy | ⬜ |
| 055 | Data Quality sebagai Gerbang: Expectation Suite dan Quarantine dengan Polars | expectation suite, quarantine, blocking vs non-blocking | ⬜ |
| 056 | Observability Data: Freshness, Volume, Distribution, dan Schema Drift | freshness metric, volume anomaly, distribution drift | ⬜ |
| 057 | Lineage Kolom: Melacak Asal Setiap Field dari Sumber ke Mart | column-level lineage, parse SQL, transitive closure | ⬜ |
| 058 | OpenLineage dan Marquez: Model Job, Run, dan Dataset | run event, job-dataset graph, facade schema | ⬜ |
| 059 | Catalog dan Discovery: Metadata Teknis, Bisnis, dan Operasional | metadata teknis, business glossary, search index | ⬜ |
| 060 | Access Control Berbasis Atribut dan Tag: Policy as Code di Atas Simulator | ABAC policy, tag-based mask, policy evaluation | ⬜ |
| 061 | Klasifikasi Data dan Masking: Deteksi PII serta Tokenization | PII detection, tokenization, format-preserving masking | ⬜ |
| 062 | Audit Trail dan Access Log Data: Siapa Mengambil Apa Kapan | access log, immutable audit, retention kebijakan | ⬜ |

## Blok F — Performance Tuning dan Perencanaan Biaya (063-074)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 063 | Profiling Query dengan EXPLAIN ANALYZE: Membaca Profil Waktu Nyata | actual time, rows per operator, operator tree | ⬜ |
| 064 | Memilih File Format dan Kompresi: Parquet, Zstd, dan Ukuran Row Group | zstd vs snappy, row group size, throughput baca vs tulis | ⬜ |
| 065 | Join Strategi di DuckDB: Hash, Index, dan Nested Loop | hash join, index join, join order | ⬜ |
| 066 | Partition Pruning dan Predicate Pushdown: Filter yang Dijalankan Sebelum Scan | min-max zonemap, filter pushdown, statistics | ⬜ |
| 067 | Statistik Tabel dan Kardinalitas: Ketika Optimizer Menyasar Salah | histogram, distinct count, estimate vs actual | ⬜ |
| 068 | Materialized View dan Cache: Kapan Hasil Layak Disimpan | incremental refresh, cache invalidation, staleness | ⬜ |
| 069 | Pola yang Menghalangi Optimizer: Fungsi Opaque, UDF, dan Order By di Subquery | opaque function, optimizer barrier, rewrite pattern | ⬜ |
| 070 | Benchmark yang Jujur: Cold vs Warm Cache serta P50 dan P99 | cold cache, warm cache, percentile | ⬜ |
| 071 | Kapasitas dan Sizing: Dari Volume Data ke Jumlah Core dan Memori | throughput per core, memory footprint, sizing model | ⬜ |
| 072 | Perencanaan Biaya: Warehouse Credit, Serverless, dan Model On-demand | cost per TB scanned, idle cost, workload right-sizing | ⬜ |
| 073 | FinOps untuk Data: Chargeback, Showback, dan Budget Alert | chargeback model, showback report, budget alert | ⬜ |
| 074 | SLA dan SLO Pipeline: Freshness, Latency, dan Error Budget | freshness SLO, latency budget, error budget | ⬜ |

## Blok G — Keandalan Pipeline dan Schema Evolution (075-087)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 075 | Backfill yang Aman: Window Terbatas, Idempotent Replay, dan Validasi | backfill window, idempotent replay, validasi hasil | ⬜ |
| 076 | Orkestrasi Lanjutan: Dependensi, Sensor, dan Trigger Data-Aware | task dependency, data sensor, data-aware scheduling | ⬜ |
| 077 | Skedul Berbasis Data: Menjalankan Job Saat Data Sudah Ada, Bukan Saat Jam Menunjuk | data-aware trigger, arrival detection, completeness check | ⬜ |
| 078 | Dead Letter Queue dan Poison Message: Mengisolasi Baris yang Gagal | DLQ, poison message, retry dengan exponential backoff | ⬜ |
| 079 | Schema Registry dan Manajemen Evolusi Tipe di Produksi | registry simulasi, subject version, compatibility setting | ⬜ |
| 080 | Testing Data Pipeline Lanjutan: Unit Test Transform dan Fixture Anonim | transform unit test, anonymized fixture, contract test | ⬜ |
| 081 | Data Diff dan Reconciliation: Membandingkan Sumber dan Target | hash diff, count reconciliation, tolerance | ⬜ |
| 082 | Manajemen Konfigurasi dan Secret: Environment, Parameter, dan Rotasi | config layering, secret rotation, no secret in code | ⬜ |
| 083 | Disaster Recovery Pipeline: RTO, RPO, dan Drill Pemulihan | RTO, RPO, recovery drill, runbook | ⬜ |
| 084 | Schema Evolution di Produksi: Migrasi Kolom Tanpa Downtime | expand-contract, dual read, backward-compatible rollout | ⬜ |
| 085 | Migrasi Data Antarsistem: Dual Write, Shadow Read, dan Cutover | dual write, shadow read, cutover checklist | ⬜ |
| 086 | Runbook dan Postmortem untuk Insiden Data | runbook, blameless postmortem, incident metric | ⬜ |
| 087 | Replay dan Restate: Memperbaiki Logika Tanpa Merusak Data Turunan | reprocessing isolation, versioned logic, restatement | ⬜ |

## Blok H — Feature Pipeline dan Capstone (088-100)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 088 | Feature Pipeline: Point-in-Time Join yang Benar untuk Training Set | point-in-time join, feature leakage, as-of join | ⬜ |
| 089 | Batch Feature Computation dengan Polars: Window, Lag, dan Agregasi Bergulir | rolling window, lag feature, groupby dynamic | ⬜ |
| 090 | Streaming Feature: Online Aggregation dan Sink Key-Value Simulan | online aggregation, kv sink, update latency | ⬜ |
| 091 | Konsep Feature Store: Offline Store vs Online Store dan Konsistensinya | offline store, online store, training-serving skew | ⬜ |
| 092 | Training-Serving Skew: Menyelaraskan Logika Batch dan Real-time | shared definition, parity test, skew detection | ⬜ |
| 093 | Feature Freshness dan Lookback: Seberapa Sering Hitung Ulang | freshness requirement, lookback window, compute cost | ⬜ |
| 094 | Versioning Feature dan Dataset: Snapshot, Hash, dan Reproducibility | dataset version, content hash, reproducible training | ⬜ |
| 095 | Validasi Feature dan Drift: Skema, Range, dan Distribusi | feature schema, range check, distribution drift | ⬜ |
| 096 | Pipeline Label dan Sample: Membangun Dataset Supervised dari Event Log | label window, negative sampling, censoring | ⬜ |
| 097 | Latency Budget Online Path: Precompute vs On-the-fly | precompute, on-the-fly, p99 latency | ⬜ |
| 098 | Backfill Feature Historis: Membangun Training Set dari Log | historical backfill, point-in-time replay, gap handling | ⬜ |
| 099 | Capstone I: Merancang Platform Mini Lakehouse dengan CDC dan Kontrak | desain arsitektur, data contract, table format simulasi | ⬜ |
| 100 | Capstone II: Pipeline End-to-End dari Log CDC sampai Feature Serving | cdc ke lakehouse ke feature, observability, runbook | ⬜ |
