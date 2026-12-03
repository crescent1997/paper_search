---
title: "Transition Overlap: Construction-Time Conditioning for Position-Independent KV Cache Reuse"
summary: "構築時の一時的な文脈による非prefix KV再利用の補正"
authors_affiliations: ["Liang Xu — Beijing Normal University","Zhichun Wang — Beijing Normal University","Xuetao Tian — Beijing Normal University"]
published: "2026-10"
publication_status: "Findings of EMNLP 2026"
topics: ["reuse","PIC","RAG"]
cited: null
citation_source: "未確認（公式採択 fallback）"
url: "https://aclanthology.org/2026.findings-emnlp.1520/"
code: "https://github.com/boyoi/Transition-Overlap"
last_checked: "2026-12-04"
---

# Transition Overlap: Construction-Time Conditioning for Position-Independent KV Cache Reuse

## 概要・問題設定
独立文書のKV連結では位置座標と文脈の不一致が生じる。RoPE補正だけでは文脈依存誤差を解消できない。

## 手法・先行研究との差
幾何誤差Gと動的誤差Dを分離する。隣接位置のKV差分をdense referenceと比較するsmoothness gapを診断に利用する。概念的には誤差ベクトルの隣接差分が大きい場所を検出するもので、絶対誤差や品質の十分条件ではない。
SSOは自身の短いprefixを、CSOは既知の先行segmentの末尾を一時的に付加してforwardし、元segmentのKVのみ保存する。保存長は不変だが構築計算は増える。CacheBlendの散在token再計算、EPICの境界再計算とは介入時点が異なる。追加学習不要。

## Experiment Setup
Qwen3-4B、Mistral-7B-Instruct、Llama3.1-70B-Instruct。Needle、HotpotQA、MuSiQue、2WikiMQA、SAMSum。F1、ROUGE-L、TTFTを評価。offlineとonline-parallelでは計測範囲が異なる。

## Main Results
Fig.1: MuSiQueでCacheBlend-15はEPIC-16の境界tokenの99.5%をカバーするがF1は相対64%。
Table 1: HotpotQAのCSO-16はF1 0.317、wall time 0.477秒、EPIC-16は0.313、0.509秒。Appendix HではEPIC比1.01–1.62倍（有意な9/10条件）。
## 主要ablation
Fig.8: 同一予算のrandom tokenに対しSSOのsmoothness gapは22.2%低下。位置補正はKeyに効くがValueへの効果は小さい。
## Limitations
CSOは先行segmentが未知のoffline retrievalには直接適用できない。SSOは先頭が数値や固有名詞の場合に弱い可能性がある。診断にはdense referenceが必要。並列wall timeと総FLOPsは区別する必要がある。
## Taxonomy・関連研究
reuse / construction-time / approximate non-prefix / training-free。
[CacheBlend](2024-2405.16444-cacheblend.md)、[EPIC](2024-2410.15332-epic.md)、[Block-Attention](2024-2409.15355-block-attention.md)、[ProphetKV](2026-2602.02579-prophetkv.md)。
## 確認状況
arXiv ID、引用数は未確認。公式採択fallback。コードURLは論文記載、実行未検証。
