---
date: "2026-12-10T05:20:20+09:00"
title: "上海MiniMax、2.74兆パラメータの新モデル「M4」を発表、非NVIDIAチップでの高速推論を実証"
description: "上海のAI企業MiniMaxが非NVIDIA製チップ向けに最適化した2.74兆パラメータの新モデル「MiniMax M4」をAPI公開し、HuaweiのAscend 950DT上でNVIDIA GB300に迫る推論性能を達成したと発表した。"
tags:
  - AI
references:
  - "https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come"
  - "https://gigazine.net/gsc_news/en/20261204-minimax-m4/"
  - "https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits"
---

## 概要

上海のAI企業MiniMaxは12月3日、総パラメータ2.74兆(アクティブ660億)のMixture-of-Experts(MoE)モデル「MiniMax M4」をAPI経由で公開した。中国産オープンウェイトモデルとしては最大規模で、100万トークンのコンテキストウィンドウと、6.31億パラメータのVision Transformerによるマルチモーダル対応を備える。最大の特徴は、HuaweiのAscend 950DTやAlibabaのT-Head Zhenwu M890といった非NVIDIA製チップ向けに最適化されている点だ。米国による対中輸出規制でNVIDIAの最新Blackwell系チップが入手できない中国のAI企業にとって、自国製アクセラレータでフロンティア級モデルを動かせることを示す意味合いが大きい。オープンウェイト版はセキュリティ評価を経て数週間以内に公開予定とされている。

## KVキャッシュ技術とハードウェア最適化

M4の技術的な核心は、新開発の「MiniMax Sparse Attention 2(MSA2)」と「MFlashKV」という2つの仕組みだ。MSA2はKVヘッドを共有することでトークンあたりのKVキャッシュ容量を4分の1に削減し、FP8でのデコード速度を初代のスパースアテンション比で8倍、プリフィルを4.48倍に高速化した。さらにMFlashKVは、アクセス頻度の高いデータのみをHBMに残し、大部分のKVキャッシュをSSDにオフロードすることで、メモリ容量が限られるチップでも巨大パラメータモデルを動作させられるようにしている。これはAscend 950DT(HBM容量144GB、帯域幅4TB/s、FP4性能2PFLOPS)がNVIDIA GB300(HBM容量288GB、帯域幅8TB/s、FP4性能15PFLOPS)に比べてスペック面で大きく劣ることを踏まえた設計であり、Tom's Hardwareの分析によれば、ユーザーあたり100トークン/秒の条件下でAscend 950DTは1,589トークン/秒(チップあたり)を記録し、GB300上のGLM-5.3(1,191トークン/秒)やKimi K3.1 Pro(517トークン/秒)を上回った。ただし同じ条件でGB300上のDeepSeek V4-Pro(1,626トークン/秒)にはわずかに及ばず、ユーザー数が125トークン/秒を超えて増えるとAscend側のスループットは急速に低下する。Gigazineが報じる「NVIDIAチップ搭載の競合AIの3倍の処理能力」という評価は、MiniMax自身による950DTの実測値とSemiAnalysisによるGB300側ベンチマークという出処の異なるデータを比較したものであり、Tom's Hardwareも数値は独立検証されていないと注意を促している。

## ベンチマークと実用性能

MiniMaxによれば、M4はオープンウェイトモデルを対象とした30のベンチマークのうち27でトップとなり、DeepSeek、Moonshot AI(Kimi)、Zhipu AI(GLM)などの競合を上回ったという。個別のスコアでは、OSWorld v2.1で80.0(Claude Opus 5.5は81.8)、金融分野のFrontier Financeで64.1(Claude 57.2、Gemini 4 Neon 66.6)、チップ設計を評価するRazavi-Benchで94.3(Claude 97.7、Gemini 4 Neon 97.5)などを記録し、トップクラスの独自モデルに匹敵する場面もある一方、コーディング評価のFrontierCode-AA 2.0では33.0とClaude(46.9)やGemini(44.4)に見劣りする結果も出ている。オープンモデル限定の指標では、Agent Arena Indexで1194点の1位、ウェブサイト生成を評価するDesign Arenaでも1位を獲得した。実用面では、本番環境のリポジトリに仕込まれた556件の既知脆弱性のうち48.2%を1回のパスで検出したほか、7,877ページの財務資料から1,078行のLBOモデルを数式エラーゼロで2時間以内に生成、62万行超の保険元帳から2万件超の数式を含む25シート構成のワークブックを3時間で構築するなど、金融・チップ設計分野での長時間タスク遂行能力を示した。開発手法としては、28種の専門モデルをそれぞれ強化学習で鍛えた上で統合する手法を採用し、専門知識や長時間タスクの性能向上につなげたという。

## 価格体系とライセンス、今後の展望

API価格は入力100万トークンあたり0.80ドル、出力3.10ドル、キャッシュ読み込み0.05ドルで、出力コストはOpenAIのGPT-6.2 Sol(10ドル)の3.2分の1、GoogleのGemini 4 Neon(15ドル)の4.8分の1、Anthropic Claude Opus 5.5(20ドル)の6.5分の1にあたる一方、Amazon Ergo 1.0(3.00ドル)とはほぼ同水準だ。ライセンスは重み公開後、MiniMax Community Licenseに準じる見込みで、商用利用時には「Built with MiniMax」の表示義務があり、年間売上2,000万ドルを超える企業には別途商用ライセンスが必要になるほか、軍事・有害用途は禁止される。これはMITライセンスで公開し売上上限を設けないDeepSeekや、改変MITライセンスのMoonshot AI、大規模MaaS事業者にセキュリティ審査を課すZhipu AIとは異なる姿勢だ。オープンウェイトの公開時期は未定だが、公開後は独立した検証が可能になり、ベンダー発表の性能値がどこまで裏付けられるかが注目される。非NVIDIA製チップでのフロンティア級モデル運用が実証された意味は大きく、半導体の調達制約が今後のAI開発競争を左右する要因になりうることを示す事例として注視されている。
