---
date: "2026-12-03T05:25:01+09:00"
title: "AWSとAnthropic、ClaudeをオンプレミスデータセンターへAI Factories経由で提供、Bedrockのマネージドエージェントも発表"
description: "AWSとAnthropicが提携を拡大し、AI Factories経由で企業の自社データセンターにClaudeを展開できるようにするとともに、Bedrock上でフルマネージドなエージェントを実行する新サービスを発表した。"
tags:
  - AI
  - Cloud
references:
  - "https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/"
  - "https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents"
---

## 概要

AWSとAnthropicは12月1日から2日にかけて、re:Invent 2026の場で提携拡大を発表した。目玉は、Anthropicのフロンティアモデル「Claude」を企業自身のデータセンター内で実行できるようにする「AWS AI Factories」経由のオンプレミス提供で、Claudeがオンプレミス環境で使えるようになるのは今回が初めてとなる。あわせて、Amazon Bedrock上でフルマネージドなエージェントを自律的に実行する新サービス「Claude Managed Agents for Amazon Bedrock」もプレビュー公開された。データ主権やレイテンシーの要件が厳しい金融・法務・エネルギーなどの規制業界にとって、クラウド依存なしにフロンティアAIを利用できる選択肢が広がる。

## AWS AI Factoriesの仕組み

AI Factoriesは、AWSの管理下でAWS TrainiumチップやNvidia GPU、高速ネットワーキング、ストレージ、データベースなどを組み合わせ、顧客自身のデータセンター内で稼働する「フルマネージドなAWS AIシステムおよび支援インフラ」として提供される。利用するAPIはクラウド版と同じAmazon Bedrock APIのため、既存のBedrock向け実装をそのままオンプレミス環境に移行しやすい設計になっている。

この仕組みを支える技術的な核が、新しい「AWS Nitro v7」ハードウェアによる「Zero Operator Access」だ。Nitro v7はワークロードを分離し、プロンプトや出力、アップロードされたファイルを含む企業データに、モデル提供者（Anthropic）もAWS自身もアクセスできないようにする。報道によれば、この厳格なデータ分離の保証があったからこそ、Anthropicは自社の非公開モデルをオンプレミス環境で稼働させることを承認したとされている。

## Claude Managed Agentsとエージェントの自律運用

もう一つの新サービス「Claude Managed Agents for Amazon Bedrock」は、AWSが運用を担うフルマネージドのエージェントサービスで、複数ステップにわたる長時間タスクを自律的に処理できる。セッションをまたいで学習内容を保持するメモリストア機能も備える。こちらも顧客データはAWS環境内に留まり、Anthropicはアクセスできない点が強調されている。

## 導入企業の反応と今後の展望

トルコの金融大手Akbankは、「トルコで必要とする主権的インフラを構築する重要な機会」としてAI Factoriesを評価しているとAkbankのGökhan Gökçay氏が述べている。ブラジルの法務テック企業Forlexのダニエル・ビシュエッティ氏も、「データ主権を損なうことなくフロンティアAIを導入し、自信を持ってスケールできるようになる」とコメントしており、エネルギー大手Petrobrasも含め、規制が厳しい業界での早期採用が進んでいる。

この提携は、規制産業向けのセキュリティ上の懸念に応えつつClaudeの市場リーチを広げる狙いがある一方、企業がオンプレミス用途で選びがちなオープンソースモデルに対し、Anthropicが競争力を保つための布石でもある。クラウド非依存のフロンティアAI活用が、データ主権とレイテンシーの要件を満たす新たな標準になっていくかが今後の注目点だ。
