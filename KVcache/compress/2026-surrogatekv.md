---
title: "SurrogateKV: Representation-Preserving KV Cache Compression for Long-Context LLMs"
summary: "連続領域の代理KVによる既存evictionの補完"
authors_affiliations: ["Junwon Kim","Junghyun Ryu","Farid Talibli","Jungmin So","Youngjae Kim","所属: 西江大学（個別対応未再確認）"]
published: "2026-10"
publication_status: "Findings of EMNLP 2026"
topics: ["compress","KV cache"]
cited: null
citation_source: "未確認（過去の公式採択確認記録によるfallback）"
url: "https://aclanthology.org/2026.findings-emnlp.1580/"
code: "https://github.com/kimjunewon/SurrogateKV"
last_checked: "2026-12-13"
---

# SurrogateKV: Representation-Preserving KV Cache Compression for Long-Context LLMs

## 概要・問題設定
低重要度tokenを完全に削除すると領域単位の情報が失われる。連続領域を代理KVとして保持することで予算内の表現能力を改善する。

## 先行研究との差・手法
SnapKV、DynamicKV、Ada-KVなどの予算配分と、領域の表現形式の決定を分離する。RAW（元KV）、SURROGATE（代理KV）、DROP（削除）を選択する。recent-query salienceを領域選択に用いる。類似度だけに基づくmergingとは異なる。代理KVの厳密な構築式と割当アルゴリズムは未再確認。
Prefill後に圧縮し通常のAttentionでdecodeする。追加学習・専用attention operatorは不要と報告されている。

## Experiment Setup
LongBench、NIAH。128および512 slots/layerの比較。モデル・GPU・生成設定の詳細は未再確認。

## Main Results
過去の本文確認記録に基づく値（今回再照合できていない）。
- NIAH 128 slots/layer: SnapKV 87.51%、SurrogateKV-Snap 98.84%。
- LongBench 512 slots/layer: Ada-KV 40.77、SurrogateKV-Ada 41.26。Full KV性能の98.4%を維持、prefill KV保持率10.5%。
- Full KVとAda-KVの性能差の42.5%を解消したとの報告。絶対改善幅は0.49ポイント。

## 主要ablation・分析
Figure 3の512 slotsでの上位5 chunkへのattention mass変化幅（ポイント）: H2O 5.96、SnapKV 3.79、PyramidKV 4.00、DynamicKV 3.35、Ada-KV 3.55。
SnapKVで削除された連続32 tokenのKey・Valueのcosine coherenceはランダム削除位置より高いとの分析。これは代理表現を用いる動機であり、代理KV自体の効果を分離したablationの数値は未精査。

## Limitations
代理KVは元の全queryに対するattentionを厳密には保存しない。圧縮時の追加計算とdecodeの高速化を分けて評価する必要がある。non-prefix reuseの文脈誤差は対象外。コード実行未検証。

## Taxonomy・関連研究
compress / token eviction / surrogate representation / merging。
[SnapKV](2024-2404.14469-snapkv.md)、[Ada-KV](2024-2407.11550-adakv.md)、[DynamicKV](2024-2412.14838-dynamickv.md)、[PyramidKV](2024-2406.02069-pyramidkv.md)、[RazorAttention](2024-2407.15891-razorattention.md)。

## 確認状況
[公式PDF](https://aclanthology.org/2026.findings-emnlp.1580.pdf)。2026-12-13の再取得失敗。過去の調査記録に基づく暫定版。arXiv ID・引用数未確認。
