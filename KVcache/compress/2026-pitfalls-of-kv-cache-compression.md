---
title: "The Pitfalls of KV Cache Compression"
summary: "複数指示に対するKV evictionの不均一な影響とFair Eviction"
authors_affiliations: ["Alex Chen", "Renato Geh", "Aditya Grover", "Guy Van den Broeck", "Daniel Israel — UCLA（全著者）"]
published: "2026-07"
publication_status: "ACL 2026 Main"
topics: ["compress", "instruction following", "security", "eviction"]
cited: null
citation_source: "未確認（公式採択fallback）"
url: "https://aclanthology.org/2026.acl-long.1926/"
code: "https://github.com/alexluchen/pitfalls-of-kv-cache-compression"
last_checked: "2026-12-06"
---

# 概要
KV削除の影響を複数指示の遵守という観点で検討する。平均精度が維持されても個別指示が失われる可能性を示す。

## 問題設定・先行研究との差
通常の長文QAと異なり、複数の制約を同時に満たす必要がある。指示固有の難易度と、削除率の指示間の偏りを区別する。

## 手法
長さ n のKVから b 個を残すとき、削除率 r=1-b/n とする。Fair Evictionでは指示単位の削除予算を制御し、一部の指示への削除集中を抑える。モデル重みの変更ではなくeviction policyの変更である。

## Experiment Setup
- Llama3 8B、Qwen2.5 14B、greedy decoding。
- 修正版IFEvalの541 prompts。
- KVPressによるStreamingLLM、H2O、K-Norm、SnapKV、TOVA。
- 指示別accuracy、非圧縮時で正規化したaccuracy、Spearman順位相関。
- system promptの評価では通常指示の遵守と情報保護を別々に測定。漏洩指標はROUGE-L recall。

## Main Results
Figure 2: 単一指示と複数指示では圧縮に伴う精度変化が異なる。複数指示で順位相関の低下が早い。
Figure 3: モデルとeviction policyの双方によって劣化傾向が変わる。
Figure 4: 通常指示の遵守と情報保護の性能は一致しない。平均accuracyだけでは安全性を評価できない。
Fair Evictionは指示間の偏りを抑える方向の改善策である。

## 主要ablation・分析
単一指示と複数指示の比較、モデル変更、eviction policy変更、指示順序の比較を実施。指示順序も結果に影響する。個別図の正確な数値およびFair Evictionの詳細な実装・定量結果は未精査であり追記が必要。

## Limitations
offline compressionが中心でonline evictionへの一般化は未確認。ROUGE-L recallは意味的漏洩を完全に捉える指標ではない。指示単位の均等な削除率は安全性の保証ではない。実装の動作検証は未実施。

## Taxonomy
compress / token eviction / instruction-aware / failure analysis。

## 関連研究
- [StreamingLLM](2023-2309.17453-streamingllm.md)
- [H2O](2023-2306.14048-h2o.md)
- [SnapKV](2024-2404.14469-snapkv.md)
- [K-Norm](2024-2406.11430-l2norm-kv.md)
- [TaskPress](2026-2608.03276-taskpress.md)

## 確認状況
[公式PDF](https://aclanthology.org/2026.acl-long.1926.pdf)。arXiv ID・引用数未確認。詳細度は暫定版。
