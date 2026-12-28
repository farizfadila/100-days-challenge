# ROADMAP — 100 Days Challenge: Data Science (Intermediate)

Roadmap lengkap 100 topik untuk pembaca yang sudah nyaman dengan pandas dan model dasar. Series disusun dalam blok tema yang saling membangun: statistika untuk pemodelan → regresi dan klasifikasi di luar dasar → feature engineering → validasi, leakage, dan tuning → metrik, threshold, dan kelas tidak seimbang → tree ensemble → unsupervised learning dan time series dasar → explainability, analisis kesalahan, experiment tracking, dan capstone. Setiap topik menghasilkan: notebook tereksekusi (`source/`), modul PDF komprehensif (`modul/`), dan aset Medium post (`medium-post-asset/`).

Status: ✅ selesai · 🔧 dikerjakan · ⬜ terjadwal

Folder seri: `Data Science - Intermediate Level/`. Setiap topik dirilis ke repo produksi sebagai folder `NNN - Judul Topik/` berisi `source/` dan `modul/`.

## Blok A — Statistika untuk Pemodelan (001-014)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 001 | Dari EDA ke Model: Memeriksa Data sebelum Training | dtype, index duplikat, NaN implisit, sanity check | ⬜ |
| 002 | Distribusi untuk Pemodelan: Binomial, Poisson, dan Eksponensial | pmf vs pdf, scipy.stats, simulasi data hitungan | ⬜ |
| 003 | Confidence Interval Klasik: Standard Error dan Margin of Error | distribusi t, CI mean dan proporsi, lebar CI vs n | ⬜ |
| 004 | Uji Hipotesis: p-value, Significance Level, dan Kesalahan Tipe I dan II | one dan two-sample t-test, scipy.stats, interpretasi | ⬜ |
| 005 | Uji Nonparametrik: Mann-Whitney, Wilcoxon, dan Kruskal-Wallis | rank-based, asumsi normalitas, kapan memakai | ⬜ |
| 006 | Chi-Square, ANOVA, dan Effect Size | uji proporsi, variasi antar kelompok, Cohen's d, eta squared | ⬜ |
| 007 | Asosiasi Antar Variabel: Cramér's V, Point-Biserial, dan Phi | tabel kontingensi, tipe variabel campuran, pemilihan ukuran | ⬜ |
| 008 | Transformasi Variabel: Log, Square Root, dan Box-Cox | skewness, stabilisasi variance, interpretasi koefisien | ⬜ |
| 009 | Multikolinearitas dan VIF pada Regresi Berganda | korelasi antar prediktor, VIF, koefisien yang tidak stabil | ⬜ |
| 010 | Interaksi dan Efek Moderasi dalam Regresi | interaction term, interpretasi koefisien, plot efek | ⬜ |
| 011 | Outlier dan Influential Points: Leverage dan Cook's Distance | studentized residual, leverage, keputusan keep atau flag | ⬜ |
| 012 | Variabel Hilang dan Bias Spesifikasi dalam Regresi | prediktor penting yang ditinggalkan, koefisien bias, pemeriksaan domain | ⬜ |
| 013 | Sampling Berstrata dan Ukuran Sampel untuk Margin of Error | stratified sampling, finite population correction, perhitungan n | ⬜ |
| 014 | Latihan Statistika Terpadu: Menguji Hipotesis pada Dataset Bundled | dari hipotesis ke kesimpulan, effect size, laporan hasil | ⬜ |

## Blok B — Regresi & Klasifikasi di Luar Dasar (015-030)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 015 | Regresi Linear Berganda: Interpretasi Koefisien yang Bisa Dipercaya | koefisien terstandarisasi, prediktor kategorikal, holding constant | ⬜ |
| 016 | Regresi Polinomial: Degree, Ekstrapolasi, dan Overfitting | PolynomialFeatures, pemilihan degree, visual check | ⬜ |
| 017 | Regresi untuk Data Hitungan: Poisson dan Overdispersi | link log, PoissonRegressor, rate vs count, deviance residual | ⬜ |
| 018 | Klasifikasi Multi-Kelas: Regresi Logistik Multinomial dan One-vs-Rest | softmax, predict_proba per kelas, perbandingan strategi | ⬜ |
| 019 | Naive Bayes: Asumsi Independensi dan Kapan Ini Bekerja | GaussianNB, BernoulliNB, laplace smoothing, prior vs likelihood | ⬜ |
| 020 | Klasifikasi Teks Klasik: Bag-of-Words dan TF-IDF | CountVectorizer, TfidfVectorizer, n-gram, kosakata | ⬜ |
| 021 | Pipeline Teks: TF-IDF dan Regresi Logistik untuk Sentimen Sintetis | end-to-end teks, ukuran vocabulary, inspeksi koefisien kata | ⬜ |
| 022 | K-Nearest Neighbors Revisited: Efek k, Bobot, dan Metrik Jarak | weighted kNN, minkowski, efek banyak fitur pada jarak | ⬜ |
| 023 | SVM Praktis: Peran C, gamma, dan Scaling pada Kernel RBF | decision boundary, grid C dan gamma, scaling wajib | ⬜ |
| 024 | Discriminant Analysis: LDA dan QDA sebagai Pembanding LogReg | covariance, boundary linear vs kuadratik, asumsi distribusi | ⬜ |
| 025 | Regresi Tahan Outlier: Huber, RANSAC, dan Theil-Sen | robust loss, inlier mask, perbandingan dengan OLS | ⬜ |
| 026 | Target Terskew: Log-Target dan Bias saat Transformasi Balik | log1p, inverse transform, koreksi smearing, residual | ⬜ |
| 027 | Interval untuk Koefisien: Standard Error, t-statistik, dan p-value | OLS dengan NumPy, rumus SE, scipy.stats.t, interpretasi | ⬜ |
| 028 | Klasifikasi Multi-Label: OneVsRest dan Prediksi Banyak Label | MultiLabelBinarizer, OneVsRestClassifier, predict_proba multi-label | ⬜ |
| 029 | Partial Least Squares: Regresi saat Prediktor Banyak dan Saling Korelasi | PLSRegression, n_components, perbandingan dengan PCA plus OLS | ⬜ |
| 030 | Latihan Terpadu: Memilih Model Klasik untuk Data Tabular Bundled | CV perbandingan, tabel hasil, pemilihan berbasis bukti | ⬜ |

## Blok C — Feature Engineering & Feature Selection (031-040)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 031 | Feature Engineering Numerik: Rasio, Log, dan Agregasi | fitur domain, interaksi manual, skala | ⬜ |
| 032 | Binning dan Discretization: KBinsDiscretizer dan Bin Kuantil | equal-width vs quantile, kapan binning membantu | ⬜ |
| 033 | Encoding Kategorikal: One-Hot, Ordinal, dan Frequency Encoding | kardinalitas tinggi, handle_unknown, urutan bermakna | ⬜ |
| 034 | Fitur Kalender: Encoding Siklik dan Label Hari Libur Sintetis | sin dan cos, hari dalam minggu, efek libur | ⬜ |
| 035 | Fitur dari Teks: Panjang, Jumlah Kata, dan Pola Reguler | regex feature, panjang teks, fitur boolean | ⬜ |
| 036 | Feature Selection Filter: Korelasi, Mutual Information, dan Chi-Square | SelectKBest, mutual_info_classif, redundansi fitur | ⬜ |
| 037 | Feature Selection Wrapper: RFE dan SelectFromModel | RFE, feature_importances_, stabilitas seleksi | ⬜ |
| 038 | Scaling Lanjutan: RobustScaler, PowerTransformer, dan Normalizer | efek outlier, Yeo-Johnson, normalisasi per sampel | ⬜ |
| 039 | ColumnTransformer: Preprocessing Numerik dan Kategorikal dalam Satu Pipeline | make_column_selector, get_feature_names_out, gabung langkah | ⬜ |
| 040 | Latihan Feature Engineering Terpadu: Menaikkan Skor Tanpa Ganti Model | baseline vs engineered, ablation per fitur, catat kontribusi | ⬜ |

## Blok D — Validasi, Leakage, Pipeline, dan Tuning (041-052)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 041 | Data Leakage: Gejala Skor Terlalu Tinggi dan Cara Mendeteksinya | target leakage, duplikat, timestamp, audit fitur | ⬜ |
| 042 | Preprocessing Aman dari Leakage: Semua di dalam Pipeline | fit pada train saja, imputasi dan scaling, transform pada test | ⬜ |
| 043 | StratifiedKFold dan RepeatedKFold: Variasi Skor Antar Fold | cross_validate, standar deviasi antar fold, stratified, repeat | ⬜ |
| 044 | Cross-Validation Berkelompok: GroupKFold untuk Data Berulang | grup pelanggan atau pasien, grouped split, perbandingan random split | ⬜ |
| 045 | Membandingkan Dua Model: Selisih Skor Antar Fold yang Berpasangan | paired fold, rata-rata selisih, kesimpulan yang hati-hati | ⬜ |
| 046 | GridSearchCV: Membangun Ruang Pencarian yang Wajar | param_grid, scoring, refit, waktu komputasi | ⬜ |
| 047 | RandomizedSearchCV dan Distribusi Parameter | distribusi log-uniform, n_iter, budget pencarian | ⬜ |
| 048 | Scoring di Cross-Validation: Memilih Metrik sebelum Tuning | make_scorer, multi-metric, refit, metrik yang selaras tujuan | ⬜ |
| 049 | Kurva Validasi dan Learning Curve: Kapan Menambah Data Membantu | validation_curve, learning_curve, gap train dan validasi | ⬜ |
| 050 | Random State dan Reproducibility di Setiap Tahap | random_state, seed pipeline, determinisme notebook | ⬜ |
| 051 | Tuning Pipeline: Nama Parameter dengan Double Underscore | param_grid bertingkat, step__param, grid gabungan | ⬜ |
| 052 | Latihan Validasi Terpadu: Dari Data Mentah ke Skor yang Bisa Dipercaya | pipeline, CV, tuning, laporan singkat | ⬜ |

## Blok E — Metrik Evaluasi, Threshold, dan Kelas Tidak Seimbang (053-062)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 053 | Biaya Kesalahan: Cost Matrix dan Expected Cost dari Confusion Matrix | biaya FP dan FN, expected cost, membandingkan keputusan | ⬜ |
| 054 | ROC Curve dan AUC: Membaca Kurva di Balik Angka | FPR, TPR, roc_auc_score, baseline diagonal | ⬜ |
| 055 | Precision-Recall Curve dan Average Precision untuk Kelas Langka | PR curve, average precision, kapan PR lebih informatif | ⬜ |
| 056 | Memilih Threshold Klasifikasi dari Biaya dan Kapasitas | predict_proba, threshold sweep, presisi tetap, kapasitas operasional | ⬜ |
| 057 | Log Loss dan Brier Score: Mengevaluasi Probabilitas, Bukan Hanya Label | predict_proba, log loss, brier score, pembanding akurasi | ⬜ |
| 058 | Kelas Tidak Seimbang: Mengapa Akurasi Menyesatkan dan Apa yang Dilakukan | class_weight, resampling sederhana, stratifikasi, baseline | ⬜ |
| 059 | Resampling di dalam Cross-Validation tanpa Leakage | sampler hanya pada fold train, pipeline, skor yang jujur | ⬜ |
| 060 | Metrik Multi-Kelas dan Multi-Label: Macro, Micro, dan Hamming Loss | classification_report, averaging, kelas minoritas tersembunyi | ⬜ |
| 061 | Metrik Regresi Tambahan: MAPE, RMSLE, dan Median Absolute Error | skala relatif, log error, outlier pada residual | ⬜ |
| 062 | Evaluasi per Segmen: Metrik per Kelompok dan Ketimpangan Error | slice metric, groupby, segmen lemah, pelaporan | ⬜ |

## Blok F — Tree Ensemble dan Model Berbasis Pohon (063-072)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 063 | Decision Tree Lanjutan: Cost-Complexity Pruning dengan ccp_alpha | ccp_alpha, alpha path, min_samples_leaf, validasi | ⬜ |
| 064 | Dari Bagging ke Random Forest: Cara Kerja dan Hyperparameter Utama | bootstrap, max_features, n_estimators, selisih dengan pohon tunggal | ⬜ |
| 065 | Feature Importance Pohon: Impurity-Based dan Keterbatasannya | feature_importances_, bias fitur bernilai banyak, validasi silang | ⬜ |
| 066 | Gradient Boosting dengan HistGradientBoosting: Parameter Inti | learning_rate, max_iter, early stopping, native missing | ⬜ |
| 067 | Perbandingan Ensemble Tabular: Random Forest vs Boosting vs Bagging | validasi silang, waktu training, stabilitas, bukti | ⬜ |
| 068 | Extra Trees dan Random Patch: Variasi Randomization dalam Ensemble | ExtraTreesClassifier, random threshold, bootstrap feature | ⬜ |
| 069 | Voting Ensemble: Hard Voting dan Soft Voting | VotingClassifier, rata-rata probabilitas, keragaman model | ⬜ |
| 070 | Stacking Ensemble: Meta-Learner di Atas Base Model | StackingClassifier, out-of-fold prediction, cv=5 | ⬜ |
| 071 | Fitur Kategorikal untuk Model Pohon: Ordinal Encoder vs Native Categorical | OrdinalEncoder, categorical_features, perilaku split | ⬜ |
| 072 | Latihan Ensemble Terpadu: Model Tabular yang Kuat dan Stabil | pipeline, tuning, stacking, laporan perbandingan | ⬜ |

## Blok G — Unsupervised Learning & Time Series Dasar (073-084)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 073 | Scaling dan Metrik Jarak: Euclidean, Manhattan, dan Cosine | efek skala, cosine_similarity, pairwise distance | ⬜ |
| 074 | K-Means: Inersia, Elbow Method, dan Silhouette Score | KMeans, n_init, elbow, silhouette | ⬜ |
| 075 | Hierarchical Clustering dan Cara Membaca Dendrogram | AgglomerativeClustering, linkage, cut height | ⬜ |
| 076 | DBSCAN untuk Klaster Berbentuk Tidak Beraturan | eps, min_samples, noise label | ⬜ |
| 077 | Gaussian Mixture Model dan Klaster Probabilistik | GaussianMixture, BIC, AIC, responsibility | ⬜ |
| 078 | PCA: Reduksi Dimensi dan Interpretasi Komponen Utama | explained_variance_ratio, scree plot, loadings | ⬜ |
| 079 | Studi Kasus Segmentasi: Clustering End-to-End dari Skala hingga Profil | preprocessing, pemilihan k, profiling klaster, penamaan segmen | ⬜ |
| 080 | Time Series Dasar: Trend, Musiman, dan Residual pada Data Sintetis | decompose, period, plot komponen, autokorelasi dasar | ⬜ |
| 081 | Baseline Forecasting: Naive, Seasonal Naive, dan Moving Average | drift, seasonal naive, error per horizon, mengalahkan baseline | ⬜ |
| 082 | Validasi Deret Waktu: TimeSeriesSplit dan Walk-Forward tanpa Kebocoran | split berurutan, gap, horizon, evaluasi bergulir | ⬜ |
| 083 | Fitur Lag dan Rolling Window untuk Forecasting Model Tabular | lag, rolling mean, direct forecasting, leakage via jendela | ⬜ |
| 084 | Latihan Terpadu: Forecast Musiman Sintetis dari Baseline hingga Model | baseline, fitur lag, walk-forward, laporan | ⬜ |

## Blok H — Explainability, Analisis Kesalahan, Experiment Tracking, dan Capstone (085-100)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 085 | Permutation Importance: Mengukur Kegunaan Fitur pada Model Terlatih | permutation_importance, penurunan skor, stabilitas antar fold | ⬜ |
| 086 | Partial Dependence Plot untuk Melihat Efek Marginal Fitur | PartialDependenceDisplay, 1D dan 2D, heterogenitas | ⬜ |
| 087 | Individual Conditional Expectation: Variasi Efek per Baris | ICE plot, cluster, interaksi antar fitur | ⬜ |
| 088 | Menjelaskan Model Teks: Kata dan N-gram yang Menggerakkan Prediksi | koefisien kata, kontribusi positif negatif, review manual | ⬜ |
| 089 | Membaca Model Linear: Koefisien, Odds Ratio, dan Efek per Satuan | koefisien terstandarisasi, odds ratio, interval, plot | ⬜ |
| 090 | Analisis Kesalahan Klasifikasi: Segmentasi Error dan Inspeksi Sampel Salah | slice error, review prediksi salah, kategori kesalahan | ⬜ |
| 091 | Analisis Residual Regresi: Pola, Heteroskedastisitas, dan Perbaikan | residual vs fitted, scale-location, transformasi target | ⬜ |
| 092 | Melacak Eksperimen dengan MLflow: Parameter, Metrik, dan Artefak | log_param, log_metric, tracking UI, artifact | ⬜ |
| 093 | Memilih Model Final: Skor, Kompleksitas, dan Biaya Inferensi | latency, memory, trade-off, keputusan | ⬜ |
| 094 | Dari Notebook ke Training Script: Config dan Fungsi Train-Eval | argparse, config ringan, fungsi, output terstruktur | ⬜ |
| 095 | Refactoring Kode Data: Fungsi Murni, Type Hints, dan Validasi Input | pure function, type hints, assert input, docstring | ⬜ |
| 096 | Capstone I: Definisi Masalah, Baseline, dan Rencana Eksperimen | problem framing, baseline dummy, rencana eksperimen | ⬜ |
| 097 | Capstone II: EDA, Pembersihan, dan Feature Engineering Terukur | audit data, fitur, ablation, catat kontribusi | ⬜ |
| 098 | Capstone III: Pelatihan, Validasi, dan Tuning Model | pipeline, CV, tuning, tabel hasil | ⬜ |
| 099 | Capstone IV: Evaluasi Mendalam dan Analisis Kesalahan | metrik per segmen, threshold, error analysis, explainability | ⬜ |
| 100 | Capstone V: Laporan Akhir dan Model Final yang Bisa Dipertanggungjawabkan | ringkasan, rekomendasi, keterbatasan, reproducibility | ⬜ |
