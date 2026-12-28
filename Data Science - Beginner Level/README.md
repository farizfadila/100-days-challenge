# ROADMAP — 100 Days Challenge: Data Science (Beginner)

Roadmap lengkap 100 topik untuk pembaca yang baru mulai bekerja dengan data. Series disusun dalam blok tema yang saling membangun: Python dan Jupyter → pandas → pembersihan data → statistika deskriptif dan probabilitas → visualisasi → SQL dari Python → model pertama dengan scikit-learn → proyek akhir end-to-end. Setiap topik menghasilkan: notebook tereksekusi (`source/`), modul PDF komprehensif (`modul/`), dan aset Medium post (`medium-post-asset/`).

Status: ✅ selesai · 🔧 dikerjakan · ⬜ terjadwal

Folder seri: `Data Science - Beginner Level/`. Setiap topik dirilis ke repo produksi sebagai folder `NNN - Judul Topik/` berisi `source/` dan `modul/`.

## Blok A — Python & Jupyter untuk Kerja Data (001-012)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 001 | Setup Lingkungan Kerja: Python, venv, pip, dan Jupyter Notebook | virtual environment, instalasi paket, kernel, eksekusi sel | ⬜ |
| 002 | Python untuk Data I: Variabel, Tipe Data, dan List | int, float, str, boolean, list, index dan slice | ⬜ |
| 003 | Python untuk Data II: Dictionary, Kondisi, dan Loop | dict, if elif, for, enumerate, range | ⬜ |
| 004 | Python untuk Data III: Fungsi, List Comprehension, dan Modul | def, return, comprehension, import, package | ⬜ |
| 005 | Membaca dan Menulis File CSV serta JSON dengan Python | open, encoding, csv module, json, newline | ⬜ |
| 006 | NumPy I: Array, dtype, dan Operasi Vektor | np.array, shape, dtype, vektorisasi vs loop | ⬜ |
| 007 | NumPy II: Agregasi, Sorting, dan Bilangan Acak Ber-Seed | axis, sum dan mean, argsort, default_rng | ⬜ |
| 008 | Jupyter untuk Eksplorasi: Magic Command, Markdown, dan Inspeksi Objek | %timeit, ? dan ??, sel markdown, output display | ⬜ |
| 009 | Struktur Notebook yang Rapi: Urutan Eksekusi dan Restart-and-Run-All | hidden state, urutan sel, Restart and Run All, penamaan file | ⬜ |
| 010 | Debugging Kode Data: Error Umum dan Cara Membaca Traceback | TypeError, KeyError, IndexError, print dan assert | ⬜ |
| 011 | Mengatur File dengan pathlib: Folder data dan output | Path, mkdir, relative path, struktur proyek | ⬜ |
| 012 | Latihan Campuran: Program Kecil untuk Membaca Data Sintetis | gabungan I/O, dict, NumPy, validasi input | ⬜ |

## Blok B — Pandas Inti: Mengolah Data Tabular (013-026)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 013 | Pandas I: Series, DataFrame, dan Index | pd.Series, pd.DataFrame, index, dtype kolom | ⬜ |
| 014 | Pandas II: Memilih Baris dan Kolom dengan loc serta iloc | loc, iloc, boolean mask, isin | ⬜ |
| 015 | Pandas III: Filter, Urut, dan Membuat Kolom Baru | kondisi majemuk, sort_values, assign, apply ringan | ⬜ |
| 016 | Pandas IV: GroupBy dan Agregasi | groupby, agg, named aggregation, reset_index | ⬜ |
| 017 | Pandas V: Menggabungkan Tabel dengan merge dan concat | inner dan left join, validasi kunci, axis | ⬜ |
| 018 | Pandas VI: Bekerja dengan Tanggal dan Waktu | to_datetime, dt accessor, resample harian, timedelta | ⬜ |
| 019 | Pandas VII: Manipulasi Teks dan Kategori dengan Accessor str | str.strip, str.contains, str.split, astype category | ⬜ |
| 020 | Pandas VIII: Tabel Pivot dan Crosstab | pivot_table, margins, crosstab, melt | ⬜ |
| 021 | Pandas IX: rolling, shift, dan cumsum untuk Data Urut | rolling mean, shift lag, cumsum, expanding | ⬜ |
| 022 | Pandas X: Method Chaining untuk Alur yang Bersih | chain, assign, pipe, keterbacaan kode | ⬜ |
| 023 | Membaca Data dari Banyak Format: CSV, Excel, JSON, dan Clipboard | read_csv parameter, dtype, parse_dates, header | ⬜ |
| 024 | Menyimpan Hasil: to_csv, to_excel, dan to_json | index=False, sheet, encoding, nama file | ⬜ |
| 025 | Performa Dasar Pandas: iterrows vs Vektorisasi | %timeit, vektorisasi, dtype downcast, memory_usage | ⬜ |
| 026 | Latihan Pandas Terpadu: Laporan Penjualan Sintetis dalam Satu Alur | baca hingga tabel ringkas, tanpa loop baris | ⬜ |

## Blok C — Data Cleaning & Kualitas Data (027-040)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 027 | Mengenali Data Kotor: Audit Kualitas Data Pertama | duplikat, missing, inkonsistensi, nilai mustahil | ⬜ |
| 028 | Missing Values: Mendeteksi, Menghitung, dan Memutuskan | isna, dropna, pola missing, dampak baris hilang | ⬜ |
| 029 | Imputasi Sederhana: Mean, Median, dan Modus | fillna, groupby transform, kapan imputasi merusak | ⬜ |
| 030 | Duplikat: Mendeteksi dan Membersihkan Tanpa Kehilangan Data | duplicated, subset, keep, validasi sebelum sesudah | ⬜ |
| 031 | Tipe Data yang Salah: Konversi Kolom dengan astype dan to_numeric | errors coerce, kategorikal, boolean, parse angka | ⬜ |
| 032 | Membersihkan Teks: Whitespace, Kapitalisasi, dan Nilai Standar | str.strip, str.title, replace, mapping nilai | ⬜ |
| 033 | Outlier Pertama: Boxplot, IQR, dan Z-score | IQR fence, z-score, keputusan keep flag remove | ⬜ |
| 034 | Inkonsistensi Antar-Tabel: Normalisasi Kunci Gabung | strip, lower, merge indicator, unmatched key | ⬜ |
| 035 | Validasi Data dengan assert dan Tabel Pemeriksaan | assert, custom check, laporan kualitas | ⬜ |
| 036 | Merapikan Struktur: rename, reorder, dan Konvensi Penamaan Kolom | rename, reindex, snake_case, data dictionary | ⬜ |
| 037 | Pola Teks dengan Ekspresi Reguler untuk Kolom Kotor | str.extract, str.match, pola dasar regex | ⬜ |
| 038 | Data Long vs Wide: melt dan pivot untuk Bentuk yang Tepat | melt, pivot, id_vars, kapan bentuk salah | ⬜ |
| 039 | Studi Kasus: Membersihkan Dataset Sintetis Penuh Masalah | multi-masalah, log perubahan, before after | ⬜ |
| 040 | Dokumentasi Pembersihan: Mencatat Setiap Perubahan Data | changelog, fungsi bersih, reproduksibilitas | ⬜ |

## Blok D — Statistika Deskriptif & Intuisi Probabilitas (041-054)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 041 | Tipe Variabel dan Skala Pengukuran | nominal, ordinal, interval, rasio, implikasi ke metode | ⬜ |
| 042 | Ukuran Pemusatan: Mean, Median, dan Modus | mean, median, mode, skew, kapan mean menyesatkan | ⬜ |
| 043 | Ukuran Sebaran: Range, IQR, Variance, dan Standard Deviasi | range, IQR, var, std, satuan | ⬜ |
| 044 | Ukuran Bentuk dan Posisi: Skewness, Kurtosis, dan Quantile | skew, kurtosis, quantile, percentile | ⬜ |
| 045 | Ringkasan Cepat: describe, value_counts, dan Tabulasi Frekuensi | describe, value_counts, normalize, tabel frekuensi | ⬜ |
| 046 | Binning Data: cut, qcut, dan Histogram Manual | cut, qcut, jumlah bin, distribusi frekuensi | ⬜ |
| 047 | Dua Variabel Numerik: Covariance dan Korelasi Pearson | cov, corr, scatter, interpretasi | ⬜ |
| 048 | Korelasi Berbasis Rank: Spearman dan Kendall | spearman, kendall, rank, hubungan monotonic | ⬜ |
| 049 | Korelasi Bukan Kausalitas: Korelasi Palsu pada Data Sintetis | korelasi palsu, faktor ketiga, kehati-hatian menyimpulkan | ⬜ |
| 050 | Probabilitas Dasar: Ruang Sampel, Kejadian, dan Komplemen | simulasi dadu dan koin, frekuensi relatif, aturan komplemen | ⬜ |
| 051 | Probabilitas Bersyarat dan Teorema Bayes secara Intuitif | probabilitas bersyarat, base rate, tabel kontingensi | ⬜ |
| 052 | Expected Value dan Variabel Acak melalui Simulasi | ekspektasi, variasi, simulasi Monte Carlo kecil | ⬜ |
| 053 | Distribusi Normal: Z-score, Aturan 68-95-99.7, dan Simulasi | mean, std, z-score, empirical rule | ⬜ |
| 054 | Populasi dan Sampel: Mengapa Rata-rata Sampel Bergoyah | df.sample, variasi antar sampel, ukuran sampel | ⬜ |

## Blok E — Visualisasi Data dengan Matplotlib (055-066)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 055 | Matplotlib dari Nol: Figure, Axes, dan Dua Cara Berplot | pyplot vs OO interface, fig dan ax, show vs savefig | ⬜ |
| 056 | Line Chart untuk Tren Waktu pada Data Sintetis | plot, xlabel, ylabel, rotasi label, multi-line | ⬜ |
| 057 | Bar Chart dan Grouped Bar untuk Perbandingan Kategori | bar, barh, sorted bars, label nilai | ⬜ |
| 058 | Histogram: Memilih Jumlah Bin dan Memahami Bentuknya | hist, bins, density, skew dan multimodal | ⬜ |
| 059 | Boxplot untuk Menyelidiki Sebaran per Kelompok | boxplot, IQR, outlier marker, subplots | ⬜ |
| 060 | Scatter Plot dan Hubungan Dua Variabel Numerik | scatter, alpha, colormap, overplotting | ⬜ |
| 061 | Elemen Plot yang Rapi: Judul, Label, Legend, dan Grid | legend tanpa bingkai, grid alpha, spine, constrained_layout | ⬜ |
| 062 | Subplots dan Layout: Menyusun Beberapa Plot dalam Satu Figure | subplots, sharey, suptitle, label panel (a)(b) | ⬜ |
| 063 | Warna, Gaya, dan Aksesibilitas dalam Plot | colormap, palet kategorikal, kontras, colorblind-safe | ⬜ |
| 064 | Visualisasi Distribusi: Violin Plot, Strip Plot, dan ECDF | violinplot, strip plot, ECDF kumulatif | ⬜ |
| 065 | Heatmap Korelasi dan Tabel Angka sebagai Visual | imshow, annot, mask segitiga, colormap diverging | ⬜ |
| 066 | Menyimpan dan Menyusun Plot untuk Laporan | savefig dpi, format png vs svg, nama file figur | ⬜ |

## Blok F — SQL Dasar dari Python (067-074)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 067 | SQLite di Python: Membuat Database dan Tabel Pertama | sqlite3, connect, execute, CREATE TABLE, INSERT | ⬜ |
| 068 | SELECT, WHERE, dan ORDER BY untuk Menyaring Data | SELECT, WHERE, ORDER BY, LIMIT, alias | ⬜ |
| 069 | Agregasi SQL: GROUP BY, HAVING, dan Fungsi Agregat | COUNT, SUM, AVG, GROUP BY, HAVING | ⬜ |
| 070 | JOIN di SQL: Menggabungkan Dua Tabel dengan Benar | INNER JOIN, LEFT JOIN, cross join, duplikasi baris | ⬜ |
| 071 | Subquery dan CTE: Menulis Query Bertingkat yang Rapi | WITH, subquery, EXISTS, readabilitas | ⬜ |
| 072 | Window Function di SQLite: ROW_NUMBER, RANK, dan AVG OVER | OVER, PARTITION BY, frame, peringkat dalam grup | ⬜ |
| 073 | DuckDB di Python: Query SQL Langsung pada DataFrame Pandas | duckdb, register df, FROM df, read_sql | ⬜ |
| 074 | SQL vs Pandas: Menerjemahkan Operasi yang Sama | merge vs JOIN, groupby vs GROUP BY, kapan memakai yang mana | ⬜ |

## Blok G — Machine Learning Pertama dengan scikit-learn (075-092)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 075 | Apa Itu Model Prediktif: Data Berlabel, Fit, dan Predict | X dan y, fit, predict, klasifikasi vs regresi | ⬜ |
| 076 | scikit-learn Pertama: Estimator API dan Alur Latih-Prediksi | fit, predict, score, random_state, sanity check | ⬜ |
| 077 | Train-Test Split: Mengapa Model Tidak Boleh Melihat Data Uji | stratify, selisih skor latih dan uji, overfitting pertama | ⬜ |
| 078 | K-Nearest Neighbors: Klasifikasi dari Tetangga Terdekat | jarak, pilihan k, decision boundary, efek scaling | ⬜ |
| 079 | Feature Scaling: StandardScaler dan MinMaxScaler | mean 0 std 1, rentang 0-1, fit di data latih saja | ⬜ |
| 080 | Regresi Linear Pertama: Garis Terbaik dengan Kuadrat Terkecil | slope, intercept, residual, R² | ⬜ |
| 081 | Klasifikasi dengan Regresi Logistik: dari Logit ke Probabilitas | sigmoid, threshold 0.5, koefisien, predict_proba | ⬜ |
| 082 | Evaluasi Klasifikasi: Confusion Matrix, Precision, Recall, dan F1 | TP FP FN TN, akurasi menyesatkan, trade-off precision recall | ⬜ |
| 083 | Evaluasi Regresi: MAE, RMSE, dan R² dalam Satuan yang Bisa Dibaca | satuan target, RMSE vs MAE, baseline rata-rata | ⬜ |
| 084 | Decision Tree: Aturan If-Then yang Bisa Dibaca Manusia | plot_tree, max_depth, gini, overfitting saat depth naik | ⬜ |
| 085 | Baseline Sederhana: DummyClassifier dan DummyRegressor | strategi most_frequent, mean, model harus mengalahkan baseline | ⬜ |
| 086 | Encoding Kategori: One-Hot dan Ordinal untuk scikit-learn | get_dummies, OneHotEncoder, handle_unknown, urutan ordinal | ⬜ |
| 087 | Underfitting dan Overfitting melalui Kedalaman Pohon Keputusan | sweep max_depth, skor latih vs uji, kedalaman optimal | ⬜ |
| 088 | Validasi Silang Pertama: cross_val_score untuk Menilai Model | KFold, cross_val_score, stratified, rata-rata skor | ⬜ |
| 089 | Pipeline scikit-learn Pertama: Scaling dan Model dalam Satu Objek | Pipeline, fit sekali, mencegah langkah terlewat | ⬜ |
| 090 | Menyimpan dan Memuat Model dengan joblib | dump, load, versi sklearn, reproduksibilitas | ⬜ |
| 091 | Membaca Classification Report dengan Waspada pada Kelas Jarang | value_counts target, classification_report, macro avg, kelas jarang | ⬜ |
| 092 | Latihan ML Terpadu: Klasifikasi Dataset Bundled dari Nol hingga Ringkasan | load_breast_cancer, pipeline, evaluasi, ringkasan angka | ⬜ |

## Blok H — Proyek Akhir: End-to-End & Komunikasi Hasil (093-100)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 093 | Proyek Akhir I: Merumuskan Pertanyaan dan Membangun Dataset Sintetis | pertanyaan analisis, skema tabel, generator ber-seed | ⬜ |
| 094 | Proyek Akhir II: Pembersihan Data dan Pencatatan Perubahan | audit kualitas, fungsi cleaning, changelog | ⬜ |
| 095 | Proyek Akhir III: EDA dan Visualisasi yang Menjawab Pertanyaan | distribusi kunci, perbandingan grup, chart terpilih | ⬜ |
| 096 | Proyek Akhir IV: Query SQL untuk Ringkasan Antar Tabel | sqlite3, join, agregasi, cross-check dengan pandas | ⬜ |
| 097 | Proyek Akhir V: Model Pertama dan Baseline pada Data Proyek | train-test split, pipeline, dummy vs model | ⬜ |
| 098 | Menulis Narasi Data: Dari Angka ke Kesimpulan yang Jelas | angka kunci, struktur hasil, kalimat lugas, hindari overklaim | ⬜ |
| 099 | Proyek Akhir VI: Menyusun Notebook End-to-End yang Bisa Diikuti Orang Lain | struktur notebook, markdown naratif, ringkasan angka, Restart and Run All | ⬜ |
| 100 | Menutup Proyek: README Proyek, Struktur Folder, dan Langkah ke Intermediate | README proyek, struktur folder, peta keterampilan, langkah lanjut | ⬜ |
