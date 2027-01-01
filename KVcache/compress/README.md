# KV Cache — compress

既存modelのKV cacheをquantization、token selection / eviction、merging等で圧縮し、memory footprint・memory bandwidth・decode latencyを削減する論文の要約と更新履歴。

## 更新履歴

### 2027-01-01

- **[CriticalKV](2025-2502.03805-criticalkv.md)** — ICML 2026 Main; cited: 未確認（公式採択fallback）; 自動・Historical  
  attention出力摂動の上界に基づき、attention weightと射影後Value normでKVを二段階選択する。既存evictionの同一budgetにおける品質を改善。
- **[ForesightKV](2026-2602.03203-foresightkv.md)** — ICML 2026 Main; cited: 未確認（公式採択fallback）; 自動・Historical  
  Future attentionを使うGolden Evictionから小型scorerを学習し、低entropy tokenのloss急増を抑えるGRPOで長文reasoningの動的KV evictionを改善する。
- **★ [KVzip](2025-2505.23416-kvzip.md)** — NeurIPS 2025 Main; cited: 76（Scholar Feed、2026-10-15の既存記録・最新値未確認）; 既存要約再照合・索引復旧  
  Context再構成時のmax cross-attentionからKVを圧縮し、同一contextに対する多様なqueryで再利用する。再構成ablation記述を訂正。

### 2026-12-30

- **[xKV: Cross-Layer KV-Cache Compression via Aligned Singular Vector Extraction](2025-2503.18893-xkv.md)** — cited: 未確認（ICML 2026公式採択fallback）; 自動・Historical  
  隣接層のKVを共有低ランク基底で圧縮し、選択的復元によってdecode時の計算・メモリアクセスを削減する。追加学習不要。

### 2026-12-13

- **[Behavior-Preserving KV Cache Compression](2026-2610.06479-behavior-preserving.md)** — EMNLP 2026 Main; cited: 未確認。出力分布への影響を近似してKV evictionを行う（暫定版・本文再照合が必要）。
- **[SurrogateKV: Representation-Preserving KV Cache Compression for Long-Context LLMs](2026-surrogatekv.md)** — Findings of EMNLP 2026; cited: 未確認。連続領域の代理KVによる既存evictionの補完（暫定版・本文再照合が必要）。


### 2026-12-06

- **[The Pitfalls of KV Cache Compression](2026-pitfalls-of-kv-cache-compression.md)** — ACL 2026 Main; cited: 未確認（公式採択fallback）。複数指示の不均一な劣化とFair Evictionを分析（詳細実験の追記が必要）。


### 2026-12-04

- **[TaskPress](2026-2608.03276-taskpress.md)** — EMNLP 2026 Main; cited: 未確認（公式採択 fallback）。task guideとValue量子化scaleを用いたquery非依存のKV eviction。


### 2026-11-28

- **[VisCache](2026-2608.24063-viscache.md)** — cited: 未確認; EMNLP 2026 Main（採択fallback）; 自動・Historical  
  Keyframe選択と層別の非対称KV圧縮を組み合わせる。追加学習不要。要約では最大2.35倍の高速化、KV残存率19–28%を報告。

※ 暫定要約を含む。原論文・実験表・付録の照合が未完了の箇所があり、要約・編集上の誤りの可能性がある。

### 2026-10-23

- **★ [DMC](2024-2403.09636-dmc.md)** — cited: 129 / Scholar Feed; ICML 2024 Main  
  KVをappendするか直前のKVにmergeするかをモデルが学習し、head・layerごとに動的な圧縮率を実現する。追加パラメータは不要だが継続事前学習を要する。

- **[LAVa](2025-2509.09754-lava.md)** — cited: 12 / Scholar Feed; Findings of EMNLP 2025  
  attention outputの情報損失を基準にtoken選択・head budget・layer budgetを統一的に最適化する。attention scoreとValue normを組み合わせて重要度を評価する。

- **★ [L2 Norm-Based KV Compression](2024-2406.11430-l2norm-kv.md)** — cited: 86 / Scholar Feed; EMNLP 2024 Main  
  KeyのL2 normが小さいtokenほどattentionが高くなるという経験的相関を利用し、normの大きいKVを削除する。attention mapを必要とせずFlashAttentionと併用しやすい。

### 2026-10-22

- **★ [FastGen](2023-2310.01801-fastgen.md)** — cited: 528 / Scholar Feed; ICLR 2024  
  Attention headごとのpatternに応じてspecial token・local window・heavy hitter・full cacheなどの保存policyを切り替える。headごとに重要なKVの種類が異なる点を利用する。

- **★ [HeadKV](2024-2410.19258-headkv.md)** — cited: 99 / Scholar Feed; ICLR 2025  
  retrieval能力だけでなくcontextual reasoningへの寄与も考慮してhead別のKV budgetを配分する。低budgetでの品質維持を狙う。

- **[R-KV](2025-2505.24133-rkv.md)** — cited: 25 / Scholar Feed; NeurIPS 2025 Main  
  reasoning中に生じる反復的なKVの冗長性をKey similarityで測り、attention importanceと組み合わせてevictionする。長いChain-of-ThoughtのKV圧縮を対象とする。

### 2026-10-16

- **[TurboQuant](2025-2504.19874-turboquant.md)** — cited: 未確認 (ICLR 2026 Main venue fallback)  
  ランダム回転と量子化器を組み合わせ、QK内積の誤差を抑えながらKV cacheを低bit化する。残差補正によって長文推論の品質維持を狙う。


### 2026-10-14（未登録分の反映）

- **★ [KVQuant](2024-2401.18079-kvquant.md)** — cited: 642 (Scholar Feed, previous survey); NeurIPS 2024. Pre-RoPE low-bit KV quantization.  
  RoPE適用前のKeyとValueの分布差を利用した低bit KV量子化。attention精度を維持しながらcache容量と転送帯域を削減する。
- **★ [RazorAttention](2024-2407.15891-razorattention.md)** — cited: 107 (Scholar Feed, previous survey); arXiv 2024. Retrieval-head-aware KV compression.  
  長距離情報を検索するretrieval headを識別し、それ以外のheadのKVを大幅に圧縮する。headごとの役割差を利用して品質低下を抑える。

### 2026-10-14

- **[Palu](2024-2407.21118-palu.md)** — cited: 45 (Scholar Feed, previous survey); ICLR 2025. Post-training low-rank latent KV caching.  
  KVを低ランクlatent表現で保持し、attention時に必要な情報を再構成するpost-training圧縮。モデル全体の再学習を避けながらcacheを小さくする。
- **★ [ThinK](2024-2407.21018-think.md)** — cited: 69 (Scholar Feed, previous survey); ICLR 2025. Query-driven Key channel pruning.  
  Queryに対する重要度からKeyのchannelを選び、token方向ではなくfeature次元方向にKV cacheを削減する。
- **★ [CacheGen](2023-2310.07240-cachegen.md)** — cited: 305 (Scholar Feed, previous survey); SIGCOMM 2024. Bandwidth-adaptive compressed KV transport.  
  KV cacheを圧縮して転送するための符号化方式と帯域適応を組み合わせ、GPU間・階層間のKV転送コストを削減する。

### 2026-10-13

- **★ [MiniCache](2024-2405.14366-minicache.md)** — cited: 146 (Scholar Feed); NeurIPS 2024. Cross-layer KV merging.  
  隣接layer間で類似するKV表現をmergeし、layer方向の冗長性を削減する。必要時には統合表現から各layerのKVを復元する。
- **★ [GEAR](2024-2403.05527-gear.md)** — cited: 188 (Semantic Scholar secondary report); 2024 preprint. Low-rank and sparse quantization error correction.  
  低bit量子化で生じる誤差を低ランク成分とsparseな外れ値成分で補正し、圧縮率と生成品質を両立する。

### 2026-10-12

- **[RocketKV](2025-2502.14051-rocketkv.md)** — cited: 38 (Scholar Feed); ICML 2025. Two-stage KV compression and sparse decoding.  
  Prefill後のKV圧縮とdecode中のsparse attentionを組み合わせる二段階方式。保持するKVと実際に参照するKVを段階的に絞る。

### 2026-10-05

- **[DynamicKV: Task-Aware Adaptive KV Cache Compression for Long Context LLMs](2024-2412.14838-dynamickv.md)** — cited: **39**（citation source: ResearchGate; venue: Findings of EMNLP 2025）  
  task/inputごとに異なるattention patternを使い、global budgetをlayer間でruntimeに動的配分するtraining-free compression。PyramidKVのstatic layer allocationをtask-awareに拡張。

- **[Ada-KV: Optimizing KV Cache Eviction by Adaptive Budget Allocation for Efficient LLM Inference](2024-2407.11550-adakv.md)** — cited: **未確認**（citation source: Google Scholar信頼値未取得; venue fallback: NeurIPS 2025）  
  eviction errorの理論boundを動機に、各attention headへadaptiveにKV budgetを配るplug-and-play allocator。SnapKV/PyramidKV等と組み合わせ可能。

- **[ZipCache: Accurate and Efficient KV Cache Quantization with Salient Token Identification](2024-2405.14256-zipcache.md)** — cited: **未確認**（citation source: Google Scholar信頼値未取得; venue fallback: NeurIPS 2024）  
  normalized attention saliencyとprobe-based estimationを使い、重要tokenを高precisionで保持するmixed-precision KV quantization。

### 2026-10-01

- **★ [PyramidKV: Dynamic KV Cache Compression based on Pyramidal Information Funneling](2024-2406.02069-pyramidkv.md)** — cited: **425**（citation source: Semantic Scholar-derived third-party aggregation; venue: COLM 2025）  
  lower layerでは広く、upper layerでは少数critical tokenへattentionが集中するPyramidal Information Funnelingを利用し、layer-wiseに非均一なKV budgetを割り当てるtraining-free compression。full KVの12%で同等性能、0.7%の極端な圧縮でも既存法を大きく上回る。

### 2026-09-30

- **★ [Keyformer: KV Cache Reduction through Key Tokens Selection for Efficient Generative Inference](2024-2403.09054-keyformer.md)** — cited: **166**（citation source: Scholar Feed; venue: MLSys 2024）  
  recent tokensを保護しつつGumbel-regularized attention scoreでkey tokenを選択するtraining-free KV eviction。eviction後のattention-score distribution shiftを補正し、50% KV cacheで最大2.1×のlatency改善と2.4×のtoken-generation throughput向上を報告する。

### 2026-09-24

- **[Scissorhands: Exploiting the Persistence of Importance Hypothesis for LLM KV Cache Compression at Test Time](2023-2305.17118-scissorhands.md)** — cited: **未確認**（citation source: Google Scholar信頼値未取得; venue fallback: NeurIPS 2023）  
  過去のattentionで重要だったtokenは将来も重要であり続けやすいというPersistence of Importanceに基づき、recent tokenを保護しつつpivotal KVを保持するtraining-free online eviction。最大約5×、4-bit quantization併用で最大約20×のKV compressionを報告する。

- **[Efficient Streaming Language Models with Attention Sinks](2023-2309.17453-streamingllm.md)** — cited: **未確認**（citation source: Google Scholar信頼値未取得; venue fallback: ICLR 2024）  
  sliding windowで初期tokenを捨てると性能が崩れるattention sink現象を分析し、少数のinitial sink tokenとrecent windowだけを保持する固定KV budgetのstreaming inferenceを提案。4M+ tokenのstreamingと最大22.2×のspeedupを報告する。

### 2026-09-22

- **[H2O: Heavy-Hitter Oracle for Efficient Generative Inference of Large Language Models](2023-2306.14048-h2o.md)** — cited: **未確認**（citation source: Google Scholar信頼値未取得; venue fallback: NeurIPS 2023）  
  累積attention scoreの高いHeavy Hitterとrecent tokenを優先保持するdynamic KV eviction。20% heavy-hitter設定でFlexGen比最大3×、DeepSpeed Zero-Inference / HF Accelerate比最大29×のthroughputを報告し、後続attention-based KV compressionの基点となった。

### 2026-09-20

- **[KIVI: A Tuning-Free Asymmetric 2bit Quantization for KV Cache](2024-2402.02750-kivi.md)** — cited: **未確認**（citation source: **未確認**; venue fallback: ICML 2024）  
  KeyとValueでoutlier構造が異なることを利用し、Keyをper-channel、Valueをper-tokenで非対称2-bit量子化するtuning-free KV cache圧縮。peak memoryを2.6×削減し、batch拡大により2.35〜3.47×のthroughput向上を報告する。

- **[SnapKV: LLM Knows What You are Looking for Before Generation](2024-snapkv.md)** — cited: **未確認**（citation source: **未確認**; venue fallback: NeurIPS 2024）  
  prompt末尾のobservation windowから各attention headがgeneration中に重視するtoken位置を推定し、重要KVだけをcluster-awareに残すfine-tuning-free compression。16K contextで8.2×のmemory efficiencyと3.6×のgeneration speedupを報告する。
