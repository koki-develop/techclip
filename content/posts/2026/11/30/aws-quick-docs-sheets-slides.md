---
date: "2026-11-30T17:26:13+09:00"
title: "AWS、AIエージェントが「同僚」として働く文書スイート「Quick Docs/Sheets/Slides」を発表"
description: "AWSはre:Invent 2026で、AIエージェントと人間が同一ファイル内で共同作業できる文書スイート「Quick Docs」「Quick Sheets」「Quick Slides」を発表し、Microsoft 365やGoogle Workspaceへの対抗姿勢を鮮明にした。"
tags:
  - Cloud
  - AI
references:
  - "https://www.geekwire.com/2026/amazon-takes-on-microsoft-365-and-google-docs-with-its-own-ai-native-docs-spreadsheets-and-slides/"
  - "https://www.cnbc.com/2026/11/30/aws-quick-docs-sheets-slides-microsoft.html"
---

## 概要

AWS re:Invent 2026の開幕に合わせ、AmazonはAIエージェントが「同僚」として文書作成に直接関与する新しい生産性スイート「Quick Docs」「Quick Sheets」「Quick Slides」を発表した。AWSでagentic AIを担当するSwami Sivasubramanian氏は、既存製品にAIを後付けするのではなく、人間とAIエージェントが同じファイル内で共同作業できるようゼロから設計したと説明し、Microsoft 365やGoogle Workspaceに対抗する姿勢を鮮明にした。Quick Docsは12月にプレビュー提供を開始し、Quick SheetsとQuick Slidesは2027年1月にプレビューが始まる。価格は既存のQuickサブスクリプション(Professionalが月額20ドル、Enterpriseが月額40ドル)に含まれ、追加費用は発生しない。

## AIエージェントとの協業の仕組み

Sivasubramanian氏によれば、従来のQuickユーザーは生成した文書をWordやExcelにエクスポートし、変更を再度インポートするという非効率な運用を強いられていた。新スイートではエージェントが割り当てられたタスクを実行し、編集提案を表示して人間の承認を待ち、自分の作業位置を独自のカーソルで可視化するなど、人間の共同編集者と同様に振る舞う。Quick Sheetsは500以上の関数とピボットテーブルに対応し、AWSデータベースの新規レコードなど外部データの変更も自動的に反映される。Amazonの財務チームが実際にこの仕組みを使い、顧客目標設定にかかる時間を6時間からおよそ10分に短縮したという事例も紹介された。Microsoftファイル形式とのインポート・エクスポートにも対応しており、既存のWord・Excel・PowerPoint資産との相互運用性は保たれている。

## Microsoft・Googleとの競合構図

MicrosoftはCopilotや月額99ドルのCopilot Coworkなど既存Officeアプリへの統合を進め、GoogleもGeminiをWorkspaceに組み込む戦略を取っている。これに対しAWSはAI-nativeな設計を前面に打ち出し、既存のQuickサブスクリプション料金内で提供することで差別化を図る。Gartnerのアナリストは、大企業がMicrosoft 365やGoogle Workspaceから完全に移行する可能性は低いとしつつも、中小企業にとっては有力な代替選択肢になり得ると指摘する。一方でCNBCの報道は、長年にわたりMicrosoft Officeが職場の生産性ソフトウェアの中心的地位を他社製品に奪われた例はないと慎重な見方も示している。今回の発表は、Microsoftのメールサービスで長時間の障害が発生した直後というタイミングでもあり、単一ベンダーへのツール依存のリスクを浮き彫りにした側面もある。

## 背景と開発体制

Amazonは過去にWorkDocs(2025年)やChime(2026年)を終了させ、WorkMailも2027年に終了予定であるなど、生産性ツール市場では撤退が続いていた。その一方でAmazon Connectのように10億ドル規模の事業に成長した例もあり、Quickシリーズは社内で15万人以上の従業員が月間で利用する規模にまで拡大しているという。興味深いのは、これらのアプリケーション自体が「Swarmi」と呼ばれる多数のAIエージェント群によって開発された点だ。少数のAmazonエンジニアがAIエージェントの支援を受けて基盤エンジンを構築する、いわゆる「ソフトウェアファクトリー」型の開発モデルが採用されている。

## 今後の展望

Gartnerのアナリストが指摘するように、真の課題は技術的な完成度よりも、企業の従業員がAIをチームメイトとして受け入れる準備ができているかという採用側の姿勢にある。AWSはAzureの急成長という競争環境の中で、クラウド基盤だけでなく生産性ソフトウェアの領域でも存在感を示そうとしており、2027年1月にQuick SheetsとQuick Slidesのプレビューが始まった後、実際の企業導入がどこまで進むかが今回の戦略の成否を左右しそうだ。
