---
date: "2026-12-22T17:21:07+09:00"
title: "Anthropic、Claude Opus/Sonnet 5.6を公開 性能向上の裏で事前学習リサーチ制限に「#DeClaude」反発"
description: "AnthropicがコーディングとAI研究に関する安全対策を強化したClaude Opus 5.6・Sonnet 5.6を発表したが、外部研究者の事前学習研究を制限する措置に開発者コミュニティから批判が噴出している。"
tags:
  - AI
references:
  - "https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/"
  - "https://siliconangle.com/2026/12/21/anthropic-ships-claude-opus-5-6-and-sonnet-5-6-amid-backlash-over-its-pretraining-block/"
  - "https://www.androidheadlines.com/2026/12/anthropic-claude-opus-restricts-ai-block-declaude.html"
---

## 概要

Anthropicは12月21日、新フラッグシップモデル「Claude Opus 5.6」と「Claude Sonnet 5.6」を発表した。9月の5.5世代から約3カ月ぶりの刷新で、価格はOpus 5.6が百万トークンあたり入力4ドル・出力20ドル、Sonnet 5.6が入力2ドル・出力10ドルと据え置かれている。目玉機能は3DモデルをCADソフトへ書き出せる新アーティファクト「Claude 3D Builds」で、Unity Technologiesがプレリリース版のOpus 5.6を使ってモントリオール・オフィスのリアルタイム3Dモデルを構築した事例も紹介された。一方でOpus 5.6の一般提供は、安全対策を強化するために予定より遅れての開始となった。

## 性能とベンチマーク

コーディング性能ではOpus 5.6がFrontierCode 2.0で57.6%を記録し、GPT-6.3 Astra(44.1%)やGemini 4 Neon(46.2%)を上回った。Terminal-Bench 4.1でも73%とGPT-6.3 Astra(67.3%)を上回った。また、Artificial Analysis Intelligence Indexにおいて、Anthropicは「Astraの高負荷設定と同等の性能をおよそ3分の1のコストで実現した」と主張している。無料ティアの既定モデルとなったSonnet 5.6も、FrontierCode 2.0で中負荷設定時に47%と、前世代5.5の15%から大幅に向上した。Opus 5.6は視覚・空間認識、フロントエンド開発、高密度な図表・文書読解でも強化され、コード生成を介した画像・動画作成にも対応する。

## 事前学習リサーチ制限と「#DeClaude」反発

一方でOpus 5.6には、大規模言語モデルの事前学習データ、トークナイザー、アーキテクチャ、最適化手法、スケーリングに関する外部からの研究支援を拒否する新たな分類器が同時導入された。ファインチューニングや従来型の機械学習は引き続き利用可能だが、制限に該当すると利用者には旧モデルへ自動的にダウングレードされたことが可視化される。Anthropicの共同創業者Sam McCandlish氏は、この措置が「一部の正当な研究をも阻害する」ことを認めた上で、Claudeが計算効率を高める手法の発見や安全性を欠くモデルの構築を他者に助力してしまう事態を防ぐためだと説明した。Anthropic側は、外部からは「プロンプトの背後にいる人物を判別できない」ため一律の制限が必要だとし、自社の内部研究モデルは対象外とする一方、自社の次期事前学習の開始も6週間遅らせたと述べている。

この「内外二重基準」が反競争的だとの批判を招き、SNS上では契約解除を呼びかける「#DeClaude」運動が急速に拡散した。Hugging FaceのCEOであるClément Delangue氏は「世界をはるかに危険にする、とても悪い決定だ」と述べ、能力の集中を一部の企業に偏らせると指摘。Stability AI創業者のEmad Mostaque氏は解約の是非を問う投票を実施し、投資家のSarah Guo氏は「金曜夕方のはしご外し」と形容した。研究者のNathan Lambert氏も、多様な主体による協業こそが科学の通常のあり方だとして、今回の方針との矛盾を指摘している。コーディング性能では競合を引き離す一方、安全対策を巡る姿勢には業界内でも評価が割れており、今後他のAI企業が追随するかどうかが注目される。
