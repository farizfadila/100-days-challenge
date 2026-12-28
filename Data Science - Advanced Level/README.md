# ROADMAP — 100 Days Challenge: Data Science (Advanced)

Roadmap lengkap 100 topik. Series disusun dalam blok tema yang saling membangun: fondasi statistika → machine learning inti → deep learning & PyTorch → NLP/LLM → time series → unsupervised/recommender → MLOps → frontier. Setiap topik menghasilkan: notebook tereksekusi (`source/`), modul PDF komprehensif (`modul/`), dan aset Medium post (`medium-post-asset/`).

Status: ✅ selesai · 🔧 dikerjakan · ⬜ terjadwal

Folder seri: `Data Science - Advanced Level/`. Setiap topik dirilis ke repo produksi sebagai folder `NNN - Judul Topik/` berisi `source/` dan `modul/`.

## Blok A — Fondasi Statistika & Inferensi Lanjutan (001-015)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 001 | Estimasi & Bootstrap: Bias, Variance, dan Confidence Interval dari Nol | estimator, CLT via simulasi, bootstrap nonparametrik, BCa | ✅ |
| 002 | A/B Testing Modern: Power Analysis, CUPED, dan Peeking Problem | MDE, ukuran sampel, variance reduction, sequential testing | ✅ |
| 003 | Multiple Hypothesis Testing: p-hacking, Bonferroni, hingga FDR | family-wise error, Benjamini-Hochberg, q-value | ✅ |
| 004 | Missing Data: MCAR, MAR, MNAR, dan Imputation dengan MICE | mekanisme missing, simple vs multiple imputation, sensitivitas | ✅ |
| 005 | Causal Inference I: DAG, Confounding, dan Propensity Score | asumsi identifikasi, PSM, IPW, matching diagnostics | ✅ |
| 006 | Causal Inference II: Difference-in-Differences & Synthetic Control | parallel trends, event study, SCM | ✅ |
| 007 | Bayesian Inference: dari Prior ke Posterior dengan MCMC Manual | conjugate prior, Metropolis-Hastings, Gibbs, diagnostics | ✅ |
| 008 | GLM Lanjutan & Robust Inference: Sandwich Estimator & Bootstrapped SE | link function, heteroskedastisitas, robust SE | ✅ |
| 009 | Regularization: L1, L2, ElasticNet, dan Geometri Sparsity | ridge/lasso geometri, CV, path regularization | ✅ |
| 010 | Dari NumPy ke PyTorch: Autograd dan MLP dari Nol | computational graph, autograd, MLP training loop | ✅ |
| 011 | Nonparametric Methods: KDE, Splines, dan GAM | bias-variance bandwidth, smoothing, additive models | ⬜ |
| 012 | Resampling & Validasi: Jackknife, Permutation Test, dan CV yang Benar | data leakage, nested CV, grouped split | ⬜ |
| 013 | High-Dimensional Statistics: Curse of Dimensionality & Concentration | distance concentration, noise accumulation, sparsity | ⬜ |
| 014 | Decision Theory: Loss, Risk, dan Bias-Variance Secara Formal | Bayes estimator, minimax, admissibility | ⬜ |
| 015 | Statistical Learning Theory: VC Dimension & Generalization Bound | ERM, VC dim, margin bound, regularization sebagai kontrol kompleksitas | ⬜ |

## Blok B — Machine Learning Inti (016-030)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 016 | Ensembles: Random Forest, Bagging, dan Mengapa Variance Turun | bootstrap aggregating, OOB error, feature importance | ⬜ |
| 017 | Gradient Boosting: XGBoost & LightGBM dari Perspektif Matematis | functional gradient descent, shrinkage, second-order | ⬜ |
| 018 | SVM & Kernel Methods: dari Margin hingga Kernel Trick | margin maksimum, dual, RKHS | ⬜ |
| 019 | Kalibrasi Probabilitas: Platt Scaling, Isotonic, dan Brier Score | reliability diagram, ECE, kalibrasi di workflow | ⬜ |
| 020 | Feature Engineering Sistematis & Target Encoding | encoding kategorikal, leakage-safe target encoding, hashing | ⬜ |
| 021 | Imbalanced Learning: SMOTE, Class Weight, dan Threshold Optimization | resampling, cost-sensitive, PR vs ROC | ⬜ |
| 022 | Model Interpretation: SHAP, LIME, dan Partial Dependence | Shapley value, additivity, batas interpretasi | ⬜ |
| 023 | Interpretability vs Explainability: Surrogate & Counterfactual | global vs local, prototype, counterfactual explanations | ⬜ |
| 024 | Optimasi Konveks & Subgradient: Dasar Matematis Training | convexity, proximal operator, konvergensi | ⬜ |
| 025 | Learning Curves & Error Analysis: Kerangka Diagnostik Sistematis | diagnosa bias/variance, segmentasi error, error taxonomy | ⬜ |
| 026 | Hyperparameter Optimization: Grid, Bayesian, dan Hyperband | TPE, successive halving, budget-aware search | ⬜ |
| 027 | Metric Design: Ranking, Multi-Objective, dan Business Metrics | NDCG, trade-off precision/recall, proxy metric | ⬜ |
| 028 | Gaussian Processes: Kernel Regression Bayesian | GP prior, posterior, hyperparameter marginal likelihood | ⬜ |
| 029 | Survival Analysis: Kaplan-Meier, Cox, dan Censored Data | censoring, hazard, PH assumption | ⬜ |
| 030 | Anomaly Detection: Isolation Forest, LOF, dan Statistical Bounds | density-based, isolation, EVT intro | ⬜ |

## Blok C — Deep Learning & PyTorch (031-050)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 031 | Training Dynamics: Initialization, BatchNorm, dan Optimizer | init scheme, normalisasi, SGD→Adam→AdamW | ⬜ |
| 032 | Regularization Deep Learning: Dropout, Weight Decay, Label Smoothing | implicit regularization, augmentation, mixup | ⬜ |
| 033 | Learning Rate Schedules & Loss Landscape | warmup, OneCycle, cosine, efek ke loss surface | ⬜ |
| 034 | Backpropagation Mendalam: Computational Graph & Gradient Flow | chain rule, vanishing/exploding, checkpointing | ⬜ |
| 035 | CNN: dari Filter hingga ResNet | convolution arithmetic, receptive field, residual | ⬜ |
| 036 | Arsitektur Efisien: Depthwise Separable & EfficientNet | FLOPs vs parameter, compound scaling | ⬜ |
| 037 | RNN & LSTM: Sequence Modeling Klasik | BPTT, gating, gradient flow | ⬜ |
| 038 | Attention & Transformer: QKV hingga Multi-Head | self-attention, positional encoding, kompleksitas | ⬜ |
| 039 | Transfer Learning: Freezing, Discriminative LR, dan Fine-tuning | layer-wise LR, BN stat, catastrophic forgetting | ⬜ |
| 040 | Mixed Precision, torch.compile & Profil Performa | AMP, graf compile, memory profiling | ⬜ |
| 041 | Tabular Deep Learning: Embeddings & FT-Transformer | categorical embedding, attention tabular | ⬜ |
| 042 | Generative Models I: Autoencoder & VAE | ELBO, reparameterization, posterior collapse | ⬜ |
| 043 | Generative Models II: GAN & Mode Collapse | minimax, Nash equilibrium, stabilisasi | ⬜ |
| 044 | Diffusion Models: Noise Schedule hingga Denoising | forward/reverse, DDPM, score matching | ⬜ |
| 045 | Self-Supervised Learning: Contrastive & Masked Modeling | InfoNCE, SimCLR/MAE idea, augmentasi | ⬜ |
| 046 | Graph Neural Networks: Message Passing | spectral vs spatial, over-smoothing | ⬜ |
| 047 | Neural Architecture Search & AutoML | search space, weight sharing, proxy task | ⬜ |
| 048 | Uncertainty dalam Deep Learning: MC Dropout & Deep Ensembles | epistemic vs aleatoric, calibration DL | ⬜ |
| 049 | Scaling Laws & Compute-Optimal Training | power law, Chinchilla, compute budget | ⬜ |
| 050 | Capstone Deep Learning: Pipeline Training End-to-End | data→model→eval→export, reproducibility | ⬜ |

## Blok D — NLP & LLM (051-065)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 051 | Tokenization: BPE, WordPiece, dan Dampaknya ke Model | subword algorithm, vocab, edge case | ⬜ |
| 052 | Word Embeddings: dari Static ke Kontekstual | word2vec, GloVe, kontekstual, bias | ⬜ |
| 053 | Pretraining LLM: Objective, Corpus, dan Scaling | MLM/CLM, data pipeline, scaling | ⬜ |
| 054 | Fine-tuning LLM: LoRA, QLoRA, dan PEFT | rank decomposition, quantized adapter | ⬜ |
| 055 | RLHF & DPO: dari Reward Model ke Policy | preference data, reward hacking, direct preference | ⬜ |
| 056 | Prompt Engineering & In-Context Learning Secara Sistematis | pattern, chain-of-thought, evaluasi prompt | ⬜ |
| 057 | RAG: Chunking, Embedding Retrieval, dan Reranking | indexing, hybrid search, eval RAG | ⬜ |
| 058 | Evaluasi LLM: Benchmark, LLM-as-Judge, dan Contamination | metric otomatis, human eval, data leakage | ⬜ |
| 059 | Inference Optimization: Quantization, KV Cache, Batching | INT8/INT4, continuous batching, serving | ⬜ |
| 060 | Structured Output & Function Calling | constrained decoding, schema, tool API | ⬜ |
| 061 | LLM Agents & Tool Use: Planning, Memory, Multi-step | ReAct, planner-executor, memory design | ⬜ |
| 062 | Multimodal: CLIP dan Vision-Language Model | contrastive multimodal, VLM architecture | ⬜ |
| 063 | Small Language Models & Knowledge Distillation | distillation logit, task-specific compress | ⬜ |
| 064 | Guardrails, Safety, dan Red-Teaming LLM | jailbreak taxonomy, filter, eval safety | ⬜ |
| 065 | Capstone LLM: Production RAG | end-to-end, eval suite, monitoring | ⬜ |

## Blok E — Time Series & Forecasting (066-078)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 066 | Fondasi Time Series: Stationarity, ACF/PACF, Dekomposisi | trend/seasonal, differencing, STL | ⬜ |
| 067 | ARIMA & SARIMAX: Teori sampai Implementasi | Box-Jenkins, order selection, exog | ⬜ |
| 068 | Exponential Smoothing & ETS | error-trend-seasonal, state space | ⬜ |
| 069 | Prophet & Regresi Aditif untuk Seasonality | changepoint, holiday effect, batasan | ⬜ |
| 070 | Feature Engineering Time Series | lag embedding, rolling stat, calendar feature | ⬜ |
| 071 | Gradient Boosting untuk Forecasting | recursive vs direct, pitfalls | ⬜ |
| 072 | Deep Learning untuk Time Series: LSTM, TCN, N-BEATS | windowing, normalisasi, arsitektur | ⬜ |
| 073 | Transformer untuk Time Series | patching, channel independence | ⬜ |
| 074 | Hierarchical Forecasting & Reconciliation | bottom-up, MinT, coherence | ⬜ |
| 075 | Anomaly Detection Time Series | residual-based, seasonal decomposition | ⬜ |
| 076 | Evaluasi Forecasting: Backtesting & TS Cross-Validation | rolling origin, MASE vs MAPE | ⬜ |
| 077 | Probabilistic Forecasting: Quantile & Conformal | pinball loss, conformal prediction | ⬜ |
| 078 | Capstone Forecasting: Pipeline End-to-End | data→fit→backtest→deploy | ⬜ |

## Blok F — Unsupervised & Recommender Systems (079-088)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 079 | Clustering: K-Means, Hierarchical, DBSCAN, HDBSCAN | metric clustering, stability, validasi | ⬜ |
| 080 | Dimensionality Reduction: PCA, t-SNE, UMAP | linear vs manifold, kegunaan & risiko visual | ⬜ |
| 081 | Topic Modeling: LSA, LDA, BERTopic | coherence, hyperparameter, interpretasi topik | ⬜ |
| 082 | Association Rules & Sequential Pattern Mining | support/confidence/lift, GSP ide | ⬜ |
| 083 | Recommender I: Collaborative Filtering & Matrix Factorization | user/item-based, SVD, implicit feedback | ⬜ |
| 084 | Recommender II: Two-Tower & Deep Recsys | candidate generation, ranking, feature crossing | ⬜ |
| 085 | Bandits: Exploration-Exploitation, UCB, Thompson Sampling | regret, contextual bandit | ⬜ |
| 086 | Evaluasi Offline Sistem Interaktif | off-policy evaluation, propensity score | ⬜ |
| 087 | Out-of-Distribution Detection | Mahalanobis, energy score, OOD vs anomaly | ⬜ |
| 088 | Capstone Recsys: Sistem Rekomendasi End-to-End | data→model→offline eval→serving | ⬜ |

## Blok G — MLOps & Production (089-097)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 089 | Experiment Tracking & Reproducibility | MLflow, data versioning, determinisme | ⬜ |
| 090 | Data Validation & Drift Detection | schema check, PSI, drift vs decay | ⬜ |
| 091 | Model Serving: FastAPI, Batch vs Realtime | latency budget, async, model registry | ⬜ |
| 092 | Model Monitoring & Observability | metric produksi, alerting, feedback loop | ⬜ |
| 093 | Feature Store & Data Versioning | offline/online consistency, point-in-time | ⬜ |
| 094 | CI/CD untuk Machine Learning | test model, staging, canary | ⬜ |
| 095 | Model Compression: Pruning, Quantization, Distillation | magnitude pruning, PTQ vs QAT | ⬜ |
| 096 | Testing ML Systems | data test, model test, contract test | ⬜ |
| 097 | Cost & Latency Optimization Inference | batching, caching, hardware trade-off | ⬜ |

## Blok H — Frontier & Grand Capstone (098-100)

| Hari | Topik | Fokus | Status |
|---|---|---|---|
| 098 | Federated Learning & Differential Privacy | secure aggregation, DP-SGD, budget privasi | ⬜ |
| 099 | Causal ML: Uplift Modeling & Heterogeneous Effect | CATE, meta-learner, uplift evaluation | ⬜ |
| 100 | Grand Capstone: Proyek Data Science End-to-End | dari problem framing hingga production | ⬜ |
