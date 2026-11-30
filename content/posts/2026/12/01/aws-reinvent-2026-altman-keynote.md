---
date: "2026-12-01T05:18:55+09:00"
title: "AWS re:Invent 2026が開幕、Altman氏登壇とTrainium約2GW契約でMicrosoft・Nvidia対抗を鮮明に"
description: "AWSの年次カンファレンスre:Invent 2026がラスベガスで開幕し、OpenAIのSam Altman CEOがキーノートに登壇するとともに、約2ギガワット規模のTrainiumチップ利用契約やMicrosoft・Nvidiaを意識した新製品群が明らかになった。"
tags:
  - Cloud
  - AI
  - Other
references:
  - "https://www.techtimes.com/articles/331811/20261130/aws-reinvent-2026-starts-monday-sam-altman-joins-ceo-keynote-openai-holds-2-gw-aws-chip-deal.htm"
  - "https://finance.yahoo.com/technology/article/amazon-takes-aim-at-microsoft-and-nvidia-as-its-cloud-conference-kicks-off-151806551.html"
---

## 概要

AWSの年次最大カンファレンス「AWS re:Invent 2026」が11月30日（月）からラスベガスで開幕した。5日間の会期中に60,000人以上が参加し、2,200以上のセッションが予定されている。中でも注目を集めているのが、12月1日（火）午前11時30分（東部時間）に行われるAWS CEOのMatt Garman氏によるメインキーノートで、OpenAIのSam Altman CEOが登壇することが明らかになっている。AWSはAltman氏が具体的に何を語るかを明らかにしていないが、その背景にはOpenAIとAWSの間で結ばれた大規模なインフラ契約がある。

## OpenAIとAWSの巨大契約、約2GWのTrainium活用

OpenAIはAWSの自社AIチップ「Trainium」を約2ギガワット（GW）規模で利用することにAWSと合意している。この契約は段階的に拡大してきた経緯がある。2025年11月にはまず7年間・380億ドル規模のコンピュート契約を締結し、2026年2月27日にはさらに500億ドルの投資契約（150億ドルを先払い、350億ドルを後払い）を追加で発表した。この時点で2026年2月の追加契約自体が1000億ドル規模となり、これまでの契約（380億ドルのコンピュート契約、500億ドルの投資契約）と合わせた総額は1880億ドル規模に達し、OpenAIはAWSを「OpenAI Frontier」の独占的なサードパーティクラウド提供者として指定している。

最新世代の「Trainium3」は3ナノメートルプロセスで製造され、144GBのHBM3eメモリを搭載する。最大144チップを連結する「Trn3 UltraServer」構成では362ペタフロップスの性能を実現するという。一方でAWSのPeter DeSantis氏は、台湾のTSMCにおける製造容量不足が「Amazonにとって最大の制約」になっていると述べ、2GW規模の供給がチップ生産能力に左右される状況も明らかにしている。

## MicrosoftとNvidiaを狙う新戦略

AWSは今回のカンファレンスで、クラウドの枠を超えてMicrosoftとNvidiaの双方に挑む姿勢を鮮明にした。生産性ツール分野では、Microsoft Officeと直接競合する「Quick Docs」「Quick Sheets」「Quick Slides」を発表。いずれもAIエージェント機能を備え、ユーザーがドキュメント内でチャット形式で指示を出すことで、文章の修正やスプレッドシート分析、営業予測の自動更新などを行えるという。

さらにAmazonは、Nvidiaへの対抗色を強めるためTrainiumチップの外販にも踏み出す。現在はクラウド経由のみで利用可能だが、2027年後半からは企業が自社データセンターにハードウェアを購入・設置して運用できるようになる計画だ。Amazon CEOのAndy Jassy氏は、このチップ事業単独でも「独立企業であれば年間約500億ドルの売上規模に相当する」と述べ、事業の大きさを強調している。ただしBloombergの報道によれば、ある企業がAIモデルをTrainium上で動作させることに失敗し、Nvidia製チップにとどまった例もあるとされ、次世代の「Trainium4」でこうした信頼性のギャップを解消できるかが今後の課題となる。

## 技術発表とガバナンスを巡る論点

技術面では、AIエージェント実行基盤「AgentCore Runtime」が目を引く。セッションごとに独立したFirecracker仮想マシン上で動作し、最大8vCPU・32GBメモリ・8時間のランタイムに対応、スナップショットからの起動は最大15倍高速化されるという。Data & AI Keynoteでは、本番環境でのエージェント展開や、新たなビルディングブロックとなる「context」（詳細は未発表）、再設計されたデータベース・アナリティクス機能が取り上げられる見通しだ。Trainiumアーキテクチャの責任者であるRon Diamant氏も技術キーノートに登壇し、エージェント型ワークロード向けインフラについて語る予定となっている。

一方でAltman氏自身は、AIモデルのリリース前に政府の承認を必須とする規制には反対の立場を示しつつ、AI開発のペースを緩める別の規制の必要性は支持するという、やや込み入った姿勢を取っていることも報じられている。AWSとOpenAIの関係強化、生産性ツールやチップ外販によるMicrosoft・Nvidiaへの対抗という複数の動きが重なる今回のre:Invent 2026は、クラウド・AIインフラ市場の勢力図に影響を与える発表が続くとみられる。キーノートは無料でオンライン視聴できる。
