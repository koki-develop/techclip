---
date: "2027-01-02T17:18:51+09:00"
title: "Cloudflare、Workers AI向け推論エンジン「Infire」をOSS化、H200でSGLang比最大44%高速化"
description: "CloudflareがRust製LLM推論エンジン「Infire」をApache 2.0でオープンソース化し、prefillとdecodeを分離する設計でGPU利用効率と性能を高めたことを明らかにした。"
tags:
  - OSS
  - AI
references:
  - "https://www.infoq.com/news/2026/12/cloudflare-infire-rust-inference/"
---

## 概要

Cloudflareは、自社のWorkers AI向けに構築したRust製LLM推論エンジン「Infire」をApache 2.0ライセンスでオープンソース化した。同社はGPU上でprefill（プロンプト処理）とdecode（トークン生成）を同じGPUで実行すると資源の競合が生じ、利用効率が下がるという課題に着目し、両フェーズを分離するアーキテクチャを採用した。8基のNVIDIA H200 GPU上でKimi K2.7 Codeを動かした検証では、SGLang 0.5.18と比較してprefillが最大約44%、decodeも約14%高速化したとしている。型安全かつメモリ安全で高性能な推論基盤に関心を持つエンジニア向けの参考実装として公開された形だ。

## アーキテクチャの特徴

Infireはrouter、prefillサーバー、decodeサーバーの3コンポーネントで構成される。routerがリクエストを受け付けて実行を調整し、prefillサーバーがプロンプトを処理してKVキャッシュを生成、decodeサーバーがそのKVキャッシュを使って出力トークンを生成する。prefillとdecodeはそれぞれ専用のマシン上で動作し、各フェーズに最適化したハードウェアを割り当てられる設計になっている。KVキャッシュの転送にはMooncakeのTransfer EngineによるRDMAを利用しており、CPUメモリを経由する転送を避けることでオーバーヘッドを抑えている。対応モデルは当初のLlama 3.1-8Bから、Llama 4、Kimi K2.5、Kimi K2.7 Codeへと拡大してきた。

## 開発の裏側と今後

Cloudflareによれば、GPUカーネルのチューニングにはAIエージェントを活用し、コード変更とベンチマーク実行を繰り返すサイクルで最適化を進めたという。ただし、デプロイや監視においては依然として人間による監督が不可欠だとも述べている。なお、InfireはGitHub上で公開されたものの、新規モデルへの対応を含む積極的なメンテナンスは行わない方針であり、最新のモデルアーキテクチャや高度なサービング機能には対応していない点には注意が必要だ。LinkedIn上ではLaxmi Yadav氏が、推論性能はモデル選定だけで決まるものではなく、バッチング、KVキャッシュ管理、メモリ帯域、スケジューリング、サービングアーキテクチャといった要素が遅延やスループットに大きく影響すると指摘しており、Infireの公開はこうした設計上の工夫を具体的に示す事例として注目されている。
