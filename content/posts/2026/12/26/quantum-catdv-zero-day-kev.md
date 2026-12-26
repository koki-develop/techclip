---
date: "2026-12-26T17:19:11+09:00"
title: "CISA、Quantum CatDV Serverの悪用済みゼロデイ2件をKEVカタログに追加、連邦機関に12月26日までの対応を命令"
description: "CISAがメディア資産管理ソフトQuantum CatDV Serverの認証不備とSQLインジェクションの2脆弱性を既知の悪用脆弱性カタログに追加し、連邦機関に緊急対応を命じた。"
tags:
  - Security
references:
  - "https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html"
  - "https://www.securityweek.com/cisa-orders-urgent-fixes-for-two-quantum-catdv-zero-days/"
  - "https://securityaffairs.com/206312/security/u-s-cisa-adds-quantum-catdv-server-and-six-apart-movable-type-flaws-to-its-known-exploited-vulnerabilities-catalog.html"
---

## 概要

米国CISA(サイバーセキュリティ・インフラセキュリティ庁)は、メディア資産管理ソフトウェア「Quantum CatDV Server」に存在する2件の脆弱性を、実際の悪用が確認されたとして既知の悪用脆弱性(KEV)カタログに追加した。1件は認証不備により未認証のリモート攻撃者が管理者アカウントを作成できる重大な欠陥(CVE-2026-156441、CVSS 9.1)、もう1件は認証済みの高権限ユーザーがデータベースを操作できるSQLインジェクション脆弱性(CVE-2026-156442、CVSS 7.7)で、いずれもバージョン10.8.1より前のCatDV Serverが対象となる。CISAの指令により、連邦民間機関は12月26日までの対応が義務付けられた。

## 悪用の実態

報告によると、身元不明の脅威アクターが少なくとも1つの顧客環境で、まず認証不備を突いて不正な管理者アカウントを作成し、認証済みアクセスを獲得した。その後、CatDVのレポート機能を悪用してサーバー上にファイルを書き込むという手口が確認されている。Quantumはこの事態を受け、パッチ未適用の顧客に対し、修正版10.8.1を適用するまでサーバーを即座にオフラインにするよう勧告した。

## 関連する脆弱性とCISAの指令

同じタイミングで、CISAはブログソフト「Six Apart Movable Type」の脆弱性もKEVカタログに追加している。OSコマンドインジェクション(CVE-2026-125615、CVSS 9.8)と情報開示(CVE-2026-144980、CVSS 8.7)の2件で、こちらも野生での悪用が確認されており、修正版はブランチごとに9.3.3、9.0.13、8.8.9が用意されている。KEVカタログへの追加は、連邦機関に対するBinding Operational Directive(拘束的運用指令)に基づき是正期限を伴う強制力を持つが、CISAは民間組織に対しても同様のカタログ確認と優先的な対応を推奨している。メディア資産管理システムやコンテンツ管理システムは、社内外に広く接続される性質上、一度侵害されると情報漏えいや二次攻撃の足がかりとなりやすく、今回のように修正版公開から日を置かず実際の攻撃が観測される事例は、パッチ適用の遅れが直接的なリスクに直結することを改めて示している。
