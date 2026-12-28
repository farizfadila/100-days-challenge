# ROADMAP — 100 Days Challenge: Data Engineer (Intermediate)

Roadmap lengkap 100 topik. Series disusun dalam blok tema yang saling membangun: warehouse lokal dan pemodelan dimensional → ELT dengan transformasi SQL → orchestration dengan DAG runner buatan sendiri → incremental loading, idempotensi, dan CDC → streaming fundamental dengan broker simulasi → data contract dan kerangka mutu → Docker dan CI/CD → katalog, performa, biaya, dan capstone. Setiap topik menghasilkan: notebook tereksekusi (`source/`), modul PDF komprehensif (`modul/`), dan aset Medium post (`medium-post-asset/`).

Status: ✅ selesai · 🔧 dikerjakan · ⬜ terjadwal

Folder seri: `Data Engineer - Intermediate Level/`. Setiap topik dirilis ke repo produksi sebagai folder `NNN - Judul Topik/` berisi `source/` dan `modul/`.

## Blok A — Warehouse Lokal dan Pemodelan Dimensional (001-014)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 001 | Data Warehouse di Laptop: Arsitektur dan Konsep Inti | OLTP vs OLAP, staging dan mart, penyimpanan kolom, DuckDB sebagai warehouse | ⬜ |
| 002 | Kimball vs Inmon: Dua Aliran Desain Warehouse | top-down, bottom-up, conformed dimension, pemilihan pendekatan | ⬜ |
| 003 | Skema Bintang: Fact Table, Dimension Table, dan Granularitas | grain, degenerate dimension, surrogate key, additive measure | ⬜ |
| 004 | Membangun Skema Bintang di DuckDB dari Data Mentah | DDL, surrogate key, foreign key, urutan load | ⬜ |
| 005 | Slowly Changing Dimension Tipe 2 dengan SQL Murni | effective date, is_current, merge logika, riwayat perubahan | ⬜ |
| 006 | SCD Tipe 1, Tipe 3, dan Tipe 6: Memilih sesuai Kebutuhan | overwrite, kolom nilai lama, pendekatan hibrida, trade-off | ⬜ |
| 007 | Tiga Jenis Fact Table: Transaction, Periodic Snapshot, dan Accumulating Snapshot | additive vs semi-additive, grain, pemilihan jenis | ⬜ |
| 008 | Dimensi Role-Playing, Junk, dan Hierarki Bertingkat | banyak foreign key ke dimensi sama, atribut flag, ragged hierarchy | ⬜ |
| 009 | Dimensi Tanggal: Membangun Kalender untuk Analisis | date spine, minggu fiscal, hari libur, indikator akhir pekan | ⬜ |
| 010 | Evolusi Skema: Tambah Kolom, Backfill, dan Deprekasi | add column, backfill historis, kolom usang, kontrak perubahan | ⬜ |
| 011 | View dan Fungsi SQL untuk Logika Transformasi yang Dipakai Ulang | create view, fungsi SQL, encapsulation aturan bisnis, keterbacaan query | ⬜ |
| 012 | Materialized View: Konsep dan Simulasi Refresh di DuckDB | tabel hasil query, refresh bertahap, staleness, biaya penyimpanan | ⬜ |
| 013 | Desain untuk Dashboard: Agregat Mart dan Latensi Query | agregat mart, query dashboard, trade-off penyimpanan, latensi | ⬜ |
| 014 | Studi Kasus: Warehouse Retail Sintetis di DuckDB | staging ke mart, validasi skema, query analitik | ⬜ |

## Blok B — ELT dan Transformasi SQL (015-028)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 015 | ETL vs ELT: Memindahkan Transformasi ke Warehouse | push-down compute, transformasi SQL, trade-off biaya, kapan tetap ETL | ⬜ |
| 016 | Memuat CSV dan Parquet ke DuckDB: Pola Load Cepat | read_csv_auto, deteksi skema, copy to, baris ditolak | ⬜ |
| 017 | Pola Staging: Tabel Transient dan Kolom Audit | staging table, append vs replace, run id, loaded_at | ⬜ |
| 018 | Transformasi Bertingkat: Staging, Intermediate, dan Mart | layer transform, dependensi antar layer, konvensi penamaan | ⬜ |
| 019 | MERGE di DuckDB: Upsert Tanpa Duplikat | merge into, when matched, when not matched, deduplikasi | ⬜ |
| 020 | Deduplikasi dan Aturan Survivalship: Menentukan Baris yang Bertahan | row_number, aturan survivalship, tie-break, latest record | ⬜ |
| 021 | Transaksi di DuckDB: Atomic Load dan Swap Tabel | begin commit rollback, batch commit, swap tabel atomik, partial load | ⬜ |
| 022 | Parameterisasi Query dan Pencegahan Injeksi SQL | prepared statement, bind parameter, identifier quoting, parameter tanggal | ⬜ |
| 023 | Date Spine dan Zero-Filling dalam Transformasi | date spine, tabel periode, zero-filling, pengisian celah waktu | ⬜ |
| 024 | Window Function untuk ELT: Cohort, Retensi, dan Perbandingan Periode | cohort matrix, retensi, period-over-period, year-to-date | ⬜ |
| 025 | SQL Templating: Macro, ref, dan Kompilasi Model | render template, resolusi ref, macro sederhana, urutan kompilasi | ⬜ |
| 026 | Membangun Mini dbt: Runner Transformasi Berbasis File SQL | folder models, dependency graph, run dan build, log eksekusi | ⬜ |
| 027 | Menguji Model SQL: Uniqueness, Not Null, dan Referential Integrity | test deklaratif di YAML, compile query test, query test otomatis, laporan hasil | ⬜ |
| 028 | Studi Kasus: Proyek ELT End-to-End dari CSV ke Mart | staging, dimensi, fakta, mini dbt run, laporan hasil | ⬜ |

## Blok C — Orchestration: Membangun DAG Runner (029-040)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 029 | Konsep Orchestration: DAG, Task, dan Scheduler | task dependency, dag run, upstream dan downstream, istilah Airflow | ⬜ |
| 030 | Mendeklarasikan DAG di Python: Task, Dependency, dan Topological Sort | decorator task, topological sort, deteksi siklus, level paralel | ⬜ |
| 031 | Task Runner: Status, Retry, dan Timeout | task state, retry policy, exponential backoff, timeout | ⬜ |
| 032 | State Eksekusi di SQLite: Tabel Run dan Task Instance | run log, task instance state, query riwayat run, idempotent state store | ⬜ |
| 033 | Backfill dan Catchup: Menjalankan Rentang Tanggal | logical date, backfill range, idempotensi per tanggal, urutan eksekusi | ⬜ |
| 034 | Sensor: Task yang Menunggu File atau Kondisi | poke, poll interval, timeout, mode reschedule | ⬜ |
| 035 | Cron Expression: Membaca dan Menghitung Jadwal Berikutnya | parser cron, next run time, timezone, interval schedule | ⬜ |
| 036 | Scheduler Loop: Catchup dan Anti-Overlap | interval loop, catchup, anti-overlap, heartbeat | ⬜ |
| 037 | Rerun dan Clear State: Memulihkan Run yang Gagal | clear task state, resume dari titik gagal, task state machine | ⬜ |
| 038 | Notifikasi dan Alerting: Callback pada Sukses, Retry, dan Kegagalan | on failure callback, webhook lokal, isi alert, alert fatigue | ⬜ |
| 039 | Log per Task: Menangkap stdout dan Menyimpan Artefak Run | capture stdout, folder artefak per run, log terstruktur | ⬜ |
| 040 | Studi Kasus: Menjadwalkan Pipeline ELT dengan DAG Runner | jadwal cron, retry, state SQLite, alert kegagalan | ⬜ |

## Blok D — Incremental Loading, Idempotensi, dan CDC (041-053)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 041 | Full Load vs Incremental Load: Kapan Beralih | ukuran data, biaya compute, jendela beban, watermark | ⬜ |
| 042 | Incremental Berbasis Watermark: updated_at dan High-Water Mark | watermark kolom, buffer overlap, late-arriving data, penyimpanan watermark | ⬜ |
| 043 | Pola Delta Load: Delete-Insert dan Partition Overwrite | delete-insert, overwrite where, atomic swap | ⬜ |
| 044 | Idempotensi dalam Praktik: Pipeline yang Aman Dijalankan Ulang | natural key, efek samping eksternal, output deterministik, safe rerun | ⬜ |
| 045 | Data Telat dan Restatement: Memperbaiki Agregat yang Sudah Dihitung | late-arriving data, lookback window, restatement, backfill terkontrol | ⬜ |
| 046 | Change Data Capture I: Audit Column dan Trigger di SQLite | audit column, after update trigger, tabel audit, polling interval | ⬜ |
| 047 | Change Data Capture II: Snapshot Differencing dengan Hash Baris | hash baris, full outer join, klasifikasi insert update delete | ⬜ |
| 048 | Change Data Capture III: Simulasi Log-Based CDC dengan WAL Sintetis | write-ahead log, change event, offset, urutan perubahan | ⬜ |
| 049 | Menerapkan Change Event ke Warehouse secara Idempoten | replay urut, checkpoint offset, idempotent apply, urutan foreign key | ⬜ |
| 050 | Menyetel Performa Load: Batch Size, Memori, dan Thread | batch size, memory limit, thread, benchmark sintetis | ⬜ |
| 051 | Memilih Strategi CDC: Biaya, Latensi, dan Kompleksitas | audit column vs trigger vs log, trade-off, kompleksitas operasional | ⬜ |
| 052 | Rekonsiliasi Sumber dan Target: Row Count, Checksum, dan Sampel | row count, checksum kolom, perbandingan sampel, toleransi | ⬜ |
| 053 | Studi Kasus: Pipeline Incremental Harian dengan CDC Audit Column | watermark, merge, rekonsiliasi, laporan baris diproses | ⬜ |

## Blok E — Streaming Fundamental dengan Broker Simulasi (054-066)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 054 | Batch vs Streaming: Model Mental, Latensi, dan Biaya | event, latensi end-to-end, biaya compute, kapan streaming diperlukan | ⬜ |
| 055 | Anatomi Sistem Streaming: Producer, Broker, Topic, dan Partition | producer consumer, topic dan partition, offset, consumer group | ⬜ |
| 056 | Membangun Broker Mini: Topic, Partition, dan Offset | append-only log, partisi berbasis key, penyimpanan offset, retensi | ⬜ |
| 057 | Producer dan Consumer: Key, Partitioner, dan Commit Offset | partitioner, ack, batching producer, commit manual dan otomatis | ⬜ |
| 058 | Consumer Group dan Rebalance Sederhana | penugasan partisi, rebalance, offset per grup, strategi assign | ⬜ |
| 059 | Delivery Semantics: At-Most-Once dan At-Least-Once | commit sebelum vs sesudah proses, duplikat, event hilang, trade-off | ⬜ |
| 060 | Deduplikasi di Consumer: Menuju Exactly-Once Efektif | event id, idempotent sink, state deduplikasi, jendela deduplikasi | ⬜ |
| 061 | Event Time vs Processing Time: Mengapa Urutan Event Berantakan | event time, processing time, latensi, out-of-orderness, sumber keterlambatan | ⬜ |
| 062 | Watermark dan Allowed Lateness: Menutup Jendela dengan Data Telat | watermark generator, allowed lateness, update hasil akhir, trade-off kelengkapan vs latensi | ⬜ |
| 063 | Windowing I: Tumbling, Hopping, dan Session Window | tumbling window, hopping window, session window, agregasi per jendela | ⬜ |
| 064 | Windowing II: Sliding Window, Trigger, dan Hasil Awal | sliding window, trigger emit, hasil awal dan koreksi, agregasi incremental | ⬜ |
| 065 | State dan Checkpoint: Menyimpan Progres Consumer | state store lokal, checkpoint interval, offset dan state atomik, skenario pemulihan | ⬜ |
| 066 | Studi Kasus: Pipeline Streaming Mini untuk Transaksi Sintetis | generator event, broker mini, window agregat, sink parquet | ⬜ |

## Blok F — Data Contract dan Kerangka Mutu (067-076)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 067 | Konsep Data Contract: Skema, Semantik, dan SLA | skema, semantik kolom, SLA, peran produsen dan konsumen | ⬜ |
| 068 | Menulis Data Contract: JSON Schema dan PyArrow Schema | json schema, pyarrow schema, validasi skema, pesan pelanggaran | ⬜ |
| 069 | Kompatibilitas Skema: Backward, Forward, dan Breaking Change | backward compatible, forward compatible, perubahan additive, breaking change | ⬜ |
| 070 | Kontrak di Sekitar Pipeline: Validasi Input dan Output | validasi batas antar sistem, fail fast, quarantine data, laporan pelanggaran | ⬜ |
| 071 | Great Expectations: Konsep Expectation, Suite, dan Validation | expectation, suite, validation result, data docs, checkpoint | ⬜ |
| 072 | Mini Great Expectations: Expectation sebagai Kode dengan DuckDB | pustaka expectation kecil, validasi via SQL, hasil validasi, laporan HTML | ⬜ |
| 073 | Kerangka Mutu Data: Dimensi Mutu dan Tingkat Keparahan | completeness, consistency, severity, blocking vs warning, kebijakan gate | ⬜ |
| 074 | Anomaly pada Metrik Mutu: Volume, Freshness, dan Distribusi | volume anomaly, freshness check, musiman sederhana, perubahan distribusi | ⬜ |
| 075 | Data Quality Gate: Menghentikan Pipeline saat Mutu Gagal | gate sebelum publish, kebijakan warning vs error, isolasi dataset, notifikasi | ⬜ |
| 076 | Studi Kasus: Suite Mutu untuk Warehouse Retail Sintetis | suite per tabel, hasil validasi, gate di pipeline, laporan mutu | ⬜ |

## Blok G — Docker dan CI/CD untuk Pipeline Data (077-086)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 077 | Docker untuk Pipeline Data: Image, Container, dan Layer | dockerfile instruction, layer caching, image vs container, isolasi lingkungan | ⬜ |
| 078 | Menulis Dockerfile untuk Skrip ETL: Praktik yang Baik | multi-stage build, urutan layer, ukuran image, non-root user | ⬜ |
| 079 | Menjalankan Pipeline di Container: Bind Mount, Env, dan Exit Code | bind mount, environment variable, exit code, container sekali jalan | ⬜ |
| 080 | Docker Compose: Pipeline, Database, dan Scheduler sebagai Service | definisi service, depends_on, healthcheck, jaringan antar service | ⬜ |
| 081 | Simulator Container Ringan: Menjalankan Skrip dalam Lingkungan Terisolasi | dockerfile parser, simulasi layer dan cache, lingkungan terisolasi, mount simulasi | ⬜ |
| 082 | CI untuk Pipeline Data: Job, Artifact, dan Trigger | job, artifact, trigger on push, status check, cache dependensi | ⬜ |
| 083 | Menulis Workflow CI: lint, test, dan build dalam Satu Pipeline | workflow yaml, dependency antar job, fail fast, laporan tes | ⬜ |
| 084 | Simulator CI Lokal: Runner untuk Workflow YAML Mini | yaml, urutan job, exit code, folder artefak, ringkasan hasil | ⬜ |
| 085 | CD untuk Pipeline Data: Promosi Dev, Staging, dan Produksi | environment promotion, gate mutu, rollback, manual approval | ⬜ |
| 086 | Studi Kasus: Pipeline ELT dengan Dockerfile dan CI Mini | dockerfile, runner CI mini, tes otomatis, artefak rilis | ⬜ |

## Blok H — Katalog, Performa, Biaya, dan Capstone (087-100)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 087 | Katalog Data dan Metadata: Jenis Metadata dan Kegunaannya | technical metadata, operational metadata, business metadata, discovery | ⬜ |
| 088 | Katalog Mini: Inventaris Tabel dan Data Dictionary | inventaris tabel, data dictionary, pemilik tabel, pencarian sederhana | ⬜ |
| 089 | Lineage Data: Melacak Asal Kolom dari Sumber ke Mart | lineage graph, column-level lineage, pemetaan kolom, visualisasi graf | ⬜ |
| 090 | Metadata Operasional: Volume Run, Freshness, dan Riwayat Query | volume per run, freshness, riwayat run, statistik pemakaian tabel | ⬜ |
| 091 | Pencarian di Katalog: Kata Kunci, Tag, dan Peringkat Penggunaan | kata kunci, filter tag, peringkat berbasis penggunaan, riwayat query | ⬜ |
| 092 | Performa Query di DuckDB: EXPLAIN dan Query Plan | explain analyze, scan dan hash join, estimasi kardinalitas, memori terpakai | ⬜ |
| 093 | Membaca Query Plan: Filter Pushdown, Join Order, dan Statistik | filter pushdown, join order, aggregate pushdown, statistik kolom | ⬜ |
| 094 | Desain File Parquet untuk Performa: Row Group, Sort Order, dan Kompresi | row group size, sort order, zstd vs snappy, predicate pushdown | ⬜ |
| 095 | Masalah File Kecil dan Compaction pada Data Berbasis File | banyak file kecil, overhead metadata, compaction, ukuran file target | ⬜ |
| 096 | Model Biaya Data: Komputasi, Penyimpanan, dan Egress | trade-off compute vs storage, on-demand vs reserved, egress, biaya tersembunyi | ⬜ |
| 097 | Estimasi Biaya sebelum Membangun: Contoh dengan Tarif Sintetis | estimasi volume, tarif sintetis, simulasi biaya per run, perbandingan skenario | ⬜ |
| 098 | Capstone I: Perencanaan Arsitektur dan Data Contract | requirement, arsitektur batch, data contract, rencana uji | ⬜ |
| 099 | Capstone II: Implementasi Incremental dan Orchestration | CDC audit column, mini dbt, DAG runner, scheduler loop | ⬜ |
| 100 | Capstone III: Mutu, CI, Katalog, dan Retrospektif | quality gate, CI mini, katalog mini, retrospektif pembelajaran | ⬜ |
