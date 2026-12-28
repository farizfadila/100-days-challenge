# ROADMAP — 100 Days Challenge: Data Engineer (Beginner)

Roadmap lengkap 100 topik. Series disusun dalam blok tema yang saling membangun: shell dan format data → SQL dasar dengan DuckDB → Python untuk data → pandas, Polars, dan PyArrow → pemodelan data dan basis data → ETL sederhana → pengujian, git, mutu data, dan proyek akhir. Setiap topik menghasilkan: notebook tereksekusi (`source/`), modul PDF komprehensif (`modul/`), dan aset Medium post (`medium-post-asset/`).

Status: ✅ selesai · 🔧 dikerjakan · ⬜ terjadwal

Folder seri: `Data Engineer - Beginner Level/`. Setiap topik dirilis ke repo produksi sebagai folder `NNN - Judul Topik/` berisi `source/` dan `modul/`.

## Blok A — Shell, Filesystem, dan Format Data (001-014)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 001 | Anatomi Pipeline Data: Extract, Transform, Load, dan Peran Data Engineer | alur data dari sumber ke konsumen, komponen pipeline, batch vs realtime, notebook pertama | ⬜ |
| 002 | Shell untuk Data Engineer: Navigasi Direktori dan Perintah Dasar | navigasi direktori, ukuran folder dan disk, glob pattern, find dan xargs | ⬜ |
| 003 | Manipulasi Teks di Shell: grep, sed, awk, dan wc | filter baris, hitung baris dan kata, ekstraksi kolom dengan awk | ⬜ |
| 004 | Pipa dan Redireksi: stdout, stderr, dan Exit Code | pipe, redirect ke file, exit code, head tail dan sort uniq | ⬜ |
| 005 | Filesystem, Path, dan Encoding: Teks vs Biner | path absolut dan relatif, byte dan karakter, UTF-8 vs Latin-1, newline | ⬜ |
| 006 | CSV: Parsing, Delimiter, Quoting, dan Masalah Klasiknya | header, escape karakter, pemisah desimal, encoding error, tebakan tipe yang salah | ⬜ |
| 007 | JSON: Struktur Bersarang, Tipe, dan Flattening | objek vs array, field bersarang, json_normalize, struktur list dan dict | ⬜ |
| 008 | JSON Lines dan Data Log: Satu Baris Satu Record | NDJSON, parse bertahap, app log, perbandingan dengan CSV | ⬜ |
| 009 | XML dan Format Berbasis Tag: Kapan Masih Dipakai | hirarki tag, atribut, konversi ke tabel, ElementTree | ⬜ |
| 010 | Excel: Membaca Sheet, Header, dan Sel Bermasalah | multi sheet, merged cell, tipe campuran, openpyxl | ⬜ |
| 011 | Dari Baris ke Kolom: Parquet dan Arrow sebagai Format Kolom | row vs columnar, skema tipe, kompresi, kapan memakai parquet | ⬜ |
| 012 | Skema dan Tipe Data: Integer, Float, Timestamp, dan Null | overflow, presisi float, timezone, missing value | ⬜ |
| 013 | Unicode, Locale, dan Format Angka serta Tanggal | UTF-8, format tanggal antar negara, pemisah desimal, normalisasi teks | ⬜ |
| 014 | Studi Kasus: Menjelajahi Folder Data Mentah dengan Shell | inspeksi berkas, hitung ukuran dan baris, dokumentasi temuan | ⬜ |

## Blok B — SQL Dasar dengan DuckDB (015-030)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 015 | DuckDB untuk Pemula: Koneksi, Tabel, dan Query Pertama | database in-memory, file .duckdb, baca CSV langsung, ekstensi otomatis | ⬜ |
| 016 | SELECT, FROM, WHERE: Menyaring Baris dengan Kondisi | operator perbandingan, AND dan OR, NULL dalam filter, precedensi | ⬜ |
| 017 | ORDER BY, LIMIT, dan DISTINCT: Mengatur Hasil Query | sorting multi kolom, deduplikasi, paginasi sederhana, NULL dalam sort | ⬜ |
| 018 | Fungsi Agregasi: COUNT, SUM, AVG, MIN, dan MAX | agregasi dasar, perilaku NULL, ROUND, COUNT vs COUNT DISTINCT | ⬜ |
| 019 | GROUP BY dan HAVING: Merangkum per Kategori | grouping multi kolom, filter agregat, alias, jumlah grup | ⬜ |
| 020 | JOIN I: INNER dan LEFT Join antar Dua Tabel | kunci join, baris tak cocok, duplikasi hasil, pemilihan kolom | ⬜ |
| 021 | JOIN II: RIGHT, FULL, CROSS, dan Self Join | anti join, cartesian product, hierarki dengan self join, validasi kunci | ⬜ |
| 022 | UNION, INTERSECT, dan EXCEPT: Menggabungkan Hasil Query | set operation, UNION ALL vs UNION, kesesuaian kolom, anti join dengan EXCEPT | ⬜ |
| 023 | Subquery dan CTE: Memecah Query Kompleks | subquery skalar, WITH, CTE berantai, keterbacaan query | ⬜ |
| 024 | Window Function I: ROW_NUMBER, RANK, dan LAG | partisi, urutan, perbandingan antar baris, perbedaan dengan GROUP BY | ⬜ |
| 025 | Window Function II: Running Total dan Moving Average | frame ROWS vs RANGE, agregat kumulatif, rata-rata bergerak | ⬜ |
| 026 | Fungsi Tanggal dan Waktu di SQL | DATE_TRUNC, EXTRACT, interval, selisih hari, tanggal kalender | ⬜ |
| 027 | Fungsi String dan Ekspresi Kondisional | CASE WHEN, COALESCE, TRIM dan SPLIT, REGEXP | ⬜ |
| 028 | Tipe Data, CAST, dan Konversi yang Aman | CAST vs TRY_CAST, varchar ke numerik, presisi desimal, kegagalan konversi | ⬜ |
| 029 | Pivot dan Unpivot di SQL: Mengubah Bentuk Hasil | pivot manual, UNPIVOT, agregat bersyarat, kolom dinamis | ⬜ |
| 030 | Studi Kasus: Menjawab Pertanyaan Bisnis dengan SQL | dataset penjualan sintetis, query bertingkat, interpretasi hasil | ⬜ |

## Blok C — Python untuk Data (031-048)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 031 | Lingkungan Kerja Python: Interpreter, REPL, dan Eksekusi Skrip | interpreter, ipython, menjalankan skrip, struktur folder proyek | ⬜ |
| 032 | Struktur Data Python: list, dict, tuple, dan set | iterasi, mutabilitas, dict dan set, pemilihan struktur | ⬜ |
| 033 | Fungsi dan Argumen: Parameter, Default, dan Scope | args dan kwargs, nilai kembali, scope lokal vs global, fungsi murni | ⬜ |
| 034 | Type Hints: Anotasi Tipe untuk Kode Data | Optional dan Union, tipe koleksi, anotasi fungsi, pemeriksaan statis | ⬜ |
| 035 | pathlib: Mengelola Path Secara Modern | Path, glob, mkdir, penulisan dan pembacaan file | ⬜ |
| 036 | Membaca dan Menulis File di Python: open, csv, dan json | mode file, context manager, encoding, newline | ⬜ |
| 037 | datetime dan zoneinfo: Waktu dalam Data | timestamp, timezone, ISO 8601, selisih durasi | ⬜ |
| 038 | Exception Handling: try, except, dan Validasi Input | jenis error, raise, pesan error yang informatif, fail fast | ⬜ |
| 039 | logging: Mencatat Peristiwa Pipeline | level logging, handler, format log, logger vs print | ⬜ |
| 040 | Modul dan Paket: Mengorganisasi Kode Pipeline | import, __init__.py, struktur folder src, relative import | ⬜ |
| 041 | dataclass, namedtuple, dan Enum untuk Struktur Record | dataclass, frozen, default value, enum sebagai konstanta | ⬜ |
| 042 | Iterator dan Generator: Memproses Data sebagai Aliran | yield, lazy evaluation, jejak memori, pipeline generator | ⬜ |
| 043 | argparse: Skrip Baris Perintah yang Terdokumentasi | argumen wajib dan opsional, help, exit code | ⬜ |
| 044 | Comprehension, lambda, dan sorted: Menulis Singkat dengan Jelas | list comprehension, lambda sebagai key, sorted dan groupby | ⬜ |
| 045 | Virtual Environment dan Dependensi: requirements.txt | venv, pip freeze, pin versi, reproduksi lingkungan | ⬜ |
| 046 | Regular Expression untuk Data Engineer: Pola dan Pembersihan Teks | modul re, grup tangkapan, substitusi, validasi pola | ⬜ |
| 047 | Proyek Mini: Skrip Konversi CSV ke Parquet dengan CLI | cli, logging, penanganan error, struktur folder | ⬜ |
| 048 | Studi Kasus: Parsing Log Aplikasi dengan Python Murni | baca bertahap, regex, agregasi dengan dict, laporan ringkas | ⬜ |

## Blok D — Pemrosesan Data dengan pandas, Polars, dan PyArrow (049-062)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 049 | pandas Dasar: DataFrame, Series, dan Index | Series vs DataFrame, seleksi kolom, head info describe, dtypes | ⬜ |
| 050 | Seleksi dan Filter di pandas: loc, iloc, dan query | boolean mask, loc vs iloc, query string, isin | ⬜ |
| 051 | Membersihkan Data dengan pandas: Duplikat, Null, dan Tipe | drop_duplicates, fillna, astype, to_datetime, peringatan SettingWithCopy | ⬜ |
| 052 | Transformasi Kolom: Operasi Vektor, apply, dan map | operasi vektor, apply per baris, map ke kategori, kolom turunan | ⬜ |
| 053 | groupby dan agg di pandas: Merangkum per Kelompok | agregasi multi, transform, pivot_table, crosstab | ⬜ |
| 054 | merge di pandas: Panduan Praktis dan Validasi Hasil | parameter how, validasi one-to-many, indikator merge, baris tak cocok | ⬜ |
| 055 | Polars dari Nol: Expression API dan Lazy Frame | expression, select dan filter, lazy vs eager, collect | ⬜ |
| 056 | Polars Lanjutan: group_by, join, dan Expression Over | group_by, join strategy, over expression, when then otherwise | ⬜ |
| 057 | Polars vs pandas: Perbandingan pada Data Sintetis | benchmark baca dan transform, jejak memori, konversi antar framework | ⬜ |
| 058 | PyArrow: Table, Schema, dan Memori Kolom | Arrow Table, schema, konversi ke pandas dan polars, RecordBatch | ⬜ |
| 059 | Membaca dan Menulis Parquet dengan PyArrow dan DuckDB | row group, kompresi, pemilihan kolom, filter pushdown | ⬜ |
| 060 | CSV vs JSON vs Parquet: Perbandingan Ukuran dan Kecepatan | ukuran file, waktu baca, kehilangan tipe, pemilihan format | ⬜ |
| 061 | Data Waktu dalam Pipeline: resample, rolling, dan Join Waktu | resample, rolling window, shift dan diff, merge_asof | ⬜ |
| 062 | Studi Kasus: Membersihkan Dataset Transaksi Sintetis | pembersihan bertahap, aturan bisnis, laporan mutu, ekspor parquet | ⬜ |

## Blok E — Pemodelan Data dan Basis Data (063-074)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 063 | Memodelkan Data: Tabel, Kolom, dan Relasi | relasi dan tupel, baris dan kolom, tipe data kolom, dari spreadsheet ke tabel | ⬜ |
| 064 | Primary Key, Foreign Key, dan Integritas Data | kunci primer, kunci asing, constraint, orphan record | ⬜ |
| 065 | Normalisasi I: Bentuk Normal Pertama dan Kedua | 1NF, 2NF, dependensi fungsional, anomali update | ⬜ |
| 066 | Normalisasi II: Bentuk Normal Ketiga dan Denormalisasi | 3NF, kandidat kunci, denormalisasi terkontrol, trade-off | ⬜ |
| 067 | SQLite dengan SQLAlchemy: Engine, Connection, dan Reflection | create_engine, MetaData, reflection, text dan execute | ⬜ |
| 068 | DDL di SQLite: CREATE TABLE, ALTER, dan DROP | tipe data SQLite, CREATE TABLE, ALTER TABLE, IF EXISTS, DROP | ⬜ |
| 069 | CRUD dengan SQLAlchemy Core dan ORM | insert select update delete, session, pemetaan class ke tabel | ⬜ |
| 070 | Transaksi dan ACID: BEGIN, COMMIT, dan ROLLBACK | atomicity, isolation, savepoint, konsistensi setelah gagal | ⬜ |
| 071 | Constraint: NOT NULL, UNIQUE, CHECK, dan FOREIGN KEY | validasi di tingkat database, ON DELETE, pesan error constraint | ⬜ |
| 072 | Index di SQLite: EXPLAIN QUERY PLAN dan Biaya Tulis | CREATE INDEX, query plan, table scan vs index scan, biaya tulis | ⬜ |
| 073 | ERD dan Dokumentasi Skema: Membaca dan Menggambar | kardinalitas, notasi crow's foot, relasi antar tabel, gambar skema | ⬜ |
| 074 | Studi Kasus: Merancang Skema untuk Toko Online Sintetis | kebutuhan analisis, normalisasi, tabel dan relasi, DDL di SQLite | ⬜ |

## Blok F — ETL: Membangun Pipeline Sederhana (075-086)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 075 | Pola ETL: Extract, Transform, Load dalam Satu Skrip | pemisahan tahap, satu fungsi per tahap, kontrak data antar tahap | ⬜ |
| 076 | Extract dari Banyak File: glob, Loop, dan Penanganan Error | validasi keberadaan file, partial failure, daftar file gagal, file dilewati | ⬜ |
| 077 | Transformasi Bertahap: Fungsi Murni dan Rantai Transformasi | fungsi murni, rantai transform, kolom turunan, logging per tahap | ⬜ |
| 078 | Load ke SQLite dan Parquet: Insert Batch dan Overwrite | insert batch, insert or replace, overwrite file, atomic rename | ⬜ |
| 079 | Konfigurasi Pipeline: Environment Variable dan File Config | os.environ, file konfigurasi toml, kredensial tidak di-hardcode | ⬜ |
| 080 | Observability Dasar: Run ID, Durasi, dan Jumlah Baris | run id, durasi per tahap, jumlah baris masuk dan keluar, exit code | ⬜ |
| 081 | Menjadwalkan Skrip: Loop dengan sleep dan Crontab | interval, crontab entry, overlap run, rotasi log | ⬜ |
| 082 | Menjalankan Ulang Skrip dengan Aman: Truncate and Reload | truncate and reload, primary key dedup, overwrite file output | ⬜ |
| 083 | Validasi Input dan Output: Checklist Sebelum Load | cek skema, cek null, cek jumlah baris, fail fast | ⬜ |
| 084 | Menangani Kegagalan: Retry, Dead Letter File, dan Notifikasi | exponential backoff, isolasi baris gagal, ringkasan error, notifikasi sederhana | ⬜ |
| 085 | Struktur Proyek Pipeline: Folder, Penamaan, dan README | layout folder, konvensi penamaan, README, data tidak masuk git | ⬜ |
| 086 | Studi Kasus: Pipeline Batch Harian dari CSV ke SQLite | jadwal, idempoten, log, validasi output | ⬜ |

## Blok G — Pengujian, Git, Mutu Data, dan Proyek Akhir (087-100)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 087 | pytest untuk Fungsi Data: Tes Pertama untuk Skrip ETL | assert, fixture, tes fungsi transform, pytest -v | ⬜ |
| 088 | Fixture dan Isolasi: Database dan File Sementara | tmp_path, fixture SQLite in-memory, setup dan teardown | ⬜ |
| 089 | Refactor Aman: Mengubah Kode ETL dengan Jaring Pengaman Tes | red green refactor, tes regresi, cakupan tes, pemilihan tes dengan -k | ⬜ |
| 090 | Git untuk Data Engineer: commit, Branch, dan Log | staging, commit atomik, branch, git log dan diff | ⬜ |
| 091 | Git Kolaborasi Dasar: Merge, Konflik, dan Pull Request | resolve conflict, pull request, conventional commit, git stash | ⬜ |
| 092 | Kualitas Kode: Linter, Formatter, dan Pre-commit | ruff, format otomatis, pre-commit hook, perbaikan gaya | ⬜ |
| 093 | .gitignore, File Besar, dan Data dalam Repository | pola gitignore, data tidak masuk git, artefak yang diabaikan, git lfs konsep | ⬜ |
| 094 | Mutu Data I: Kelengkapan, Keunikan, dan Validitas | completeness, uniqueness, validity, pengukuran sederhana | ⬜ |
| 095 | Mutu Data II: Konsistensi, Akurasi, dan Ketepatan Waktu | consistency antar tabel, accuracy, timeliness, freshness | ⬜ |
| 096 | Pemeriksaan Mutu Sederhana: Fungsi assert di dalam Skrip ETL | fungsi cek, assert dan Exception, pesan kegagalan, laporan JSON | ⬜ |
| 097 | Melacak Mutu dari Waktu ke Waktu: Skor dan Tren Sederhana | skor mutu per run, perbandingan antar run, visualisasi tren, ambang batas | ⬜ |
| 098 | Proyek Akhir I: Perencanaan Pipeline dan Skema Data | requirement, skema sumber dan target, generator data dummy | ⬜ |
| 099 | Proyek Akhir II: Implementasi ETL, Penjadwalan, dan Logging | extract transform load, jadwal, log, idempotensi | ⬜ |
| 100 | Proyek Akhir III: Pengujian, Dokumentasi, dan Retrospektif | pytest, README, laporan mutu, retrospektif pembelajaran | ⬜ |
