---
date: "2026-12-06T17:20:43+09:00"
title: "AWS、分析サービスのクエリ言語をDuckDB SQLに統一へ、Athenaは最大2倍高速化"
description: "AWSがAthena・EMR・Redshiftのクエリ言語をDuckDB SQLに統一する方針を発表し、Athenaでは最大2倍の高速化と50%のコスト削減を実現するという。"
tags:
  - Cloud
references:
  - "https://www.publickey1.jp/blog/26/awsduckdb_sqlawsamazon_athenaamazon_emramazon_redshift.html"
---

## 概要

AWSはre:Invent 2026にて、分析系サービスのクエリ言語を「DuckDB SQL」に統一する方針を発表した。Amazon Athena、Amazon EMR、Amazon Redshiftが共通のクエリ言語で利用可能になり、まずAthenaではDuckDB採用版が従来版比で最大2倍の高速化、100GB以上のデータ処理で最大50%のコスト削減を実現するという。AWSのCEOであるMatt Garman氏は基調講演で「DuckDBは欠かせない存在です。次世代のデータ分析基盤にしようと考えています」と述べ、DuckDB SQLをAWS全体の標準クエリ言語に位置づけることを明言した。

## DuckLabsの買収と開発体制

今回の方針転換の背地にあるのは、AWSが2026年8月に実施したDuckDBの開発元DuckLabsの買収だ。買収にあたってはDuckDBがMITライセンスのオープンソースとして維持されることが約束されており、オランダ・アムステルダムを拠点とするDuckLabsチームが引き続き開発をリードする体制となる。単一マシン上での高速分析から大規模分散処理まで幅広い規模に対応できるプラットフォームへの進化を目指す「DuckDB Scales」の発表も、この統合の技術的な土台となっている。

## 各サービスへの統合状況と今後の展望

現時点でDuckDB SQL統合が実現しているのはAmazon Athenaのみで、EMRとRedshiftへの統合は今後展開される予定とされている。AWSはさらに、EMR（Apache Spark、Hadoop、Trino、Apache Flinkなどのオープンソースフレームワークで大容量データを分散処理するサービス）やRedshiftへの採用に加え、それ以外にも多くのAWSサービスでDuckDBが採用される予定であることを明らかにしている。これが実現すれば、AWSのデータ分析サービス全体で単一のクエリ言語が使えるようになり、サービス間を移動する際の学習コストや実装の手間が減り、開発効率とユーザー体験の向上につながると見込まれる。
