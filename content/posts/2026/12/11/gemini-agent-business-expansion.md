---
date: "2026-12-11T05:20:18+09:00"
title: "Google、Geminiエージェントを全世界の企業に展開、「Minis」とマルチモデル対応で自律業務を拡張"
description: "GoogleがGeminiエージェントを全世界の企業向けに展開し、SalesforceやJiraとの連携強化と専用アシスタント「Minis」、Anthropic・OpenAIモデルへの対応を発表した。"
tags:
  - AI
references:
  - "https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/"
  - "https://www.heise.de/en/news/Google-opens-Gemini-for-business-to-companies-worldwide-11555407.html"
  - "https://techcrunch.com/2026/12/09/google-launches-gemini-minis-cute-assistants-like-dots-and-muse-meant-to-help-you-with-work/"
---

## 概要

Googleは12月9日、Geminiエージェントを世界中の企業向けにWeb・モバイル双方で展開すると発表した。Sundar Pichai CEOは「Geminiに知ってほしいという要望から、Geminiに実行してほしいという要望へのシフトが起きている」と述べ、単なる情報検索から自律的な業務実行へと利用の重心が移っていると強調した。エージェントはGmailのAI InboxやGoogle Workspaceに直接組み込まれ、ワンクリックでの起動により返信の作成やスケジュール調整といった複数ステップの業務を代行する。社内のBigQueryや業務アプリケーション、クラウドサービス上のデータにもアクセスでき、担当者が接続を切った後も処理を継続できる点が特徴とされる。

## 「Minis」という新しいアシスタント像

今回の発表の柱となるのが、プレビュー版として投入された専用アシスタント「Minis」だ。個人の業務を拡張する「Personal Minis」と、部門をまたいで調整を行う「Team Minis」の2種類があり、オンボーディングや週次のパイプラインレポート作成といった定型業務の自動化を、コーディング不要で実現する。各Minisは専用のメールアドレスとGoogle Driveアカウントを持ち、ユーザー自身の権限の範囲内で動作するため、人間の同僚と同じように協業できる設計になっている。Google CloudのJamie de Guerre(Senior Director of Product Management, Cloud AI)は「ユーザーはMinisを人間のチームメイトと同じように協業相手として扱える」と説明し、Team Minisはグループチャットへの参加や複雑なプロジェクトの並行タスクへの分割、複数システム間の引き継ぎもこなせるとしている。この「かわいらしい」アシスタント像は、Metaが2026年夏に投入した「Muse」やOpenAIが9月に発表した「Dots」と同様の潮流に位置づけられ、TechCrunchは業界で広がる「AIのキャラクター化(cutewashing)」という文脈の中でこの動きを紹介している。

## 外部サービス連携とマルチモデル対応

GeminiエージェントはJira、Microsoft 365、Salesforce(Salesforce Data 360含む)、ServiceNow、Slack、Databricks、Snowflake、Tableauといった主要な業務サービスと直接連携する。Google Cloudは、クローズドソースのフロンティアモデルを三社分すべて単一プラットフォーム上で提供する唯一のハイパースケーラーであると位置づけており、モデル面でもGemini 4ファミリー(新モデル「Neon」を含む)を標準としつつ、AnthropicのClaude Opus 5.5・Sonnet 5.5への対応を既に開始し、OpenAIのモデルも翌週にはプレビュー展開するとしている。エージェントはタスクごとに最適なモデルを自動選択するマルチモデル・オーケストレーション機能も備える。

## 導入実績と今後の展望

Googleによれば、Geminiはすでにフォーチュン100企業の約9割で利用されており、ナレッジワーク向けサービスの契約シート数は1億を超えるという。エージェント型コーディングを利用するエンジニアは、4週間でコード提出数が35%以上増加し、ロールバック率は30%低下したと報告されている。また社内情報検索機能のKnowledge Catalogは、従来比で約4倍の精度向上、最大33%のレイテンシー削減、トークン使用量の75%削減を実現したとしている。今回の世界展開は10月に発表されたGeminiエージェント拡張の延長線上にあり、OpenAIやMicrosoft、Salesforceなど他社のエージェント型AI戦略との競争が一段と激化する中での動きといえる。
