---
date: "2026-12-12T05:21:18+09:00"
title: "Microsoft、IISの悪用済みゼロデイCVE-2026-105519に定例外パッチを公開"
description: "MicrosoftはIISのパス等価性に起因する脆弱性CVE-2026-105519（CVSS 8.1）が既に悪用されているとして、定例外の緊急パッチを公開した。"
tags:
  - Security
references:
  - "https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/"
  - "https://www.helpnetsecurity.com/2026/12/11/microsoft-iis-cve-2026-105519-exploitation/"
  - "https://www.securityweek.com/microsoft-ships-out-of-band-fix-for-another-exploited-iis-flaw/"
---

## 概要

Microsoftは、Internet Information Services(IIS)の「パス等価性の不適切な解決」に起因する脆弱性CVE-2026-105519(CVSS 8.1)が既に悪用されていることを確認し、定例の月例更新を待たずに緊急パッチを公開した。悪用対象となるのは、ASP.NETフォーム認証と構成ベースのアクセス制限を併用しているアプリケーションで、未認証の攻撃者が特別に加工したリクエストを送ることでアクセス制限を回避できる。影響範囲は構成に依存し、機密情報の漏洩、本来アクセスできない機能への到達、サービス拒否(DoS)、さらには遠隔コード実行(RCE)にまで及ぶ可能性があるという。Microsoftは「本脆弱性は既に公に開示され、実際に悪用されているため、定例スケジュール外で本更新を公開する」と説明しており、米CISAも既知悪用脆弱性(KEV)カタログに追加し、連邦機関に対して12月13日までの対応を義務付けた。

## 技術的な詳細

セキュリティ企業Censysの調査によると、インターネットに公開されているIISサーバーは全世界で約200万台、IIS関連のWebプロパティは約1,780万件に上る。ただし今回の脆弱性が成立する条件(フォーム認証ベースのログインパターン)に合致するのは、ホスト数で約72,000台、プロパティ数で約52万件程度に絞られるとみられ、全IIS環境のうち一部に限られるものの、無視できない規模であることに変わりはない。対応にあたっては単に更新パッチを適用するだけでは不十分で、システムの再起動に加え、パッチ適用前に攻撃者が取得し得たASP.NETのmachine keyをローテーションすることが推奨されている。これを怠ると、パッチ適用後も攻撃者が窃取済みの鍵を使って持続的なアクセスを維持できてしまう恐れがある。

## 他のIIS関連脆弱性との関連

今回のCVE-2026-105519は、今月すでに公表されている複数のIIS/ASP.NET関連脆弱性に続くものだ。火曜日には.NET Frameworkの欠陥である「NemesIIS」(CVE-2026-142748)に対する修正が公開されており、こちらは開示から数時間で悪用が確認されるなど対応の速さが求められた。さらにASP.NETのmachine key値を露出させる「IIS2Bleed」と呼ばれる手法も報告されており、これはmachine keyの漏洩を他の脆弱性と連鎖させることでRCEにつながりうるとされる。あわせて同月にはExchange Serverのゼロデイ(CVE-2026-145693)も公表されており、IIS関連基盤を標的としたゼロデイ悪用が短期間に相次いでいる状況だ。セキュリティ研究者のKevin Beaumont氏は「Microsoftはおそらく、IISを改めて強化できないか深く見直す必要があるだろう」と指摘しており、今後もIISを含むMicrosoftのWeb関連基盤への集中的な調査・対応が続くとみられる。
