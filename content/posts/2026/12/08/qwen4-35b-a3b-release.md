---
date: "2026-12-08T05:18:27+09:00"
title: "Alibaba、活性化3Bで56B級の性能を出す「Qwen4-35B-A3B」をApache 2.0で公開"
description: "AlibabaのQwenチームがQwen4シリーズ初のオープンウェイトモデル「Qwen4-35B-A3B」をApache 2.0ライセンスで公開し、ノートPCでも動作する高効率なマルチモーダル推論を実現した。"
tags:
  - AI
references:
  - "https://huggingface.co/blog/qwen4"
  - "https://venturebeat.com/technology/qwen4-35b-a3b-stuns-a-small-fast-cheap-apache-2-0-open-weights-model-that-can-run-locally-on-standard-laptops"
---

## 概要

AlibabaのQwenチームは12月4日、「Qwen4」シリーズ初のオープンウェイトモデル「Qwen4-35B-A3B」をApache 2.0ライセンスで公開した。テキスト・画像・動画を扱うマルチモーダルなMixture-of-Experts(MoE)モデルで、コンテキストウィンドウは100万トークンに達する。総パラメータ数は56.8Bに及ぶ一方、1トークンの推論時に活性化するのはわずか3B前後にとどまり、この効率性によってノートPCでも動作する低コスト・高速な推論を実現した点が注目を集めている。

## アーキテクチャの特徴

モデルの内部構成は、256個のエキスパート(8個のルーティング対象専門家と1個の共有専門家)を持つ35B規模のコア言語モデル、バイグラムやトライグラムを蓄える20B規模のn-gram埋め込みテーブル(層ごとの埋め込み、PLE)、そして投機的デコーディング用の2B規模のMulti-Token Prediction(MTP)ヘッドから成る。さらに40層のハイブリッドアテンション構造を採用し、線形アテンションの"Gated DeltaNet"とスパースアテンションの"Qwen Sparse Attention(QSA)"を組み合わせることで、複数の残差ストリームを介した効率的な情報処理を可能にしている。

## ベンチマークとローカル実行性能

量子化版では18〜25GBのメモリで動作し、24GBのMacBook Air/Pro、32GB RAM搭載のミドルレンジWindowsノートPC、NVIDIA RTX 4090を搭載したデスクトップ環境でも実行可能とされる。これは前世代のQwen3.8-Flash-Nextが要求するメモリ量の4〜5分の1に相当する大幅な効率改善だ。性能面では、Artificial Analysis Intelligence Index v5.0.2において25ポイントを記録し、Alibabaの発表によれば「わずか3分の1のサイズでQwen3.8-Flash-Nextに匹敵する」水準に達した。特にコーディングや自動化タスクで強みを発揮する一方、冗長な出力や専門的な医療推論は弱点として挙げられている。

## エコシステム展開とライセンスの意義

リリース初日からtransformers、llama.cpp、vLLM、SGLang、MLXといった主要な推論フレームワークが対応しており、AWS SageMaker AI、Google Cloud、Hugging Face Inference Endpoints、Dell Enterprise Hubといったクラウド環境でも利用できる。API提供のQwen Cloudでは入力トークン100万あたり0.06ドルから利用可能で、コンテキストキャッシュにより再利用時のコストを95%削減できるという。独立したテストでは、Intelligence Indexの1タスクあたり平均0.55ドル程度のコストと報告されている。Apache 2.0という許諾範囲の広いライセンスは、企業がモデルをダウンロード・ファインチューニング・蒸留し、商用製品に組み込むことを容易にするものだ。Alibabaの近年のリリースではより制約の強いコミュニティライセンスが採用される例もあったため、データ主権やコンプライアンスを重視する企業にとって、この方針転換は導入のハードルを下げる要因になりそうだ。
