---
date: "2026-12-18T05:16:51+09:00"
title: "Cisco ASA/FTDにCVSS10.0の実攻撃済み脆弱性、修正は9月に提供済みも開示は12月まで遅延"
description: "Cisco Secure FirewallのASA/FTDに搭載されたVPN Webサーバーに無認証でroot権限のコード実行が可能なCVSS10.0の脆弱性が見つかり、11月から実攻撃での悪用が確認された。"
tags:
  - Security
references:
  - "https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/"
  - "https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html"
  - "https://www.securityweek.com/code-execution-flaw-in-cisco-firewalls-exploited-in-attacks/"
---

## 概要

Ciscoは12月16日、同社のSecure Firewall ASA(Adaptive Security Appliance)およびFTD(Firewall Threat Defense)ソフトウェアのVPN Webサーバーに、CVSSスコア10.0という最大深刻度の脆弱性(CVE-2026-131524)が存在すると発表した。原因はVPN Webサーバーがメモリ上の内部バッファを適切に扱えていないことによるヒープベースのバッファオーバーフローで、リモートアクセスVPN機能(SSL VPNまたはクライアントサービスを有効化したIKEv2リモートアクセスVPN)を有効にしたデバイスが対象となる。認証情報を一切持たない攻撃者が、ネットワーク越しにroot権限で任意のコードを実行できるほか、デバイスをクラッシュさせることも可能であり、回避策は存在しない。CiscoのPSIRT(Product Security Incident Response Team)は11月の時点で実際の攻撃による悪用を把握していたとしており、少なくとも1か月以上、脆弱性が公表されないまま悪用が続いていたことになる。

## 発見から公表までの経緯

今回最も注目すべき点は、修正プログラム自体はすでに9月のハードニングリリースで配布済みだったにもかかわらず、個別のCVE採番と詳細なアドバイザリの公開が12月16日まで行われなかったことだ。Ciscoは2026年6月以降、複数の脆弱性をグループ化したリリースで修正を配布し、個々のCVEを後からまとめて開示する運用に移行しており、今回もこの方式が踏襲された形となる。なお、Ciscoはこの脆弱性を顧客対応のTAC(Technical Assistance Center)サポートケースを処理する過程で自社として発見したとしており、攻撃者がいつ、どのような経緯で脆弱性を特定して攻撃を開始したかについては明らかにしていない。影響を受けるリリースはASAで133、FTDで60に上り、最も古いものはASA 9.16.1、FTD 7.0.0までさかのぼる。修正済みバージョンはASAが9.20.4.54、9.22.3.50、9.24.10.3など、FTDも対応するバージョンが用意されており、古いリリーストレインを使っているユーザーは修正版への移行が必要となる。

## CISAの対応とフォレンジック調査の要請

米国のCISA(Cybersecurity and Infrastructure Security Agency)は12月16日、本脆弱性をKEV(Known Exploited Vulnerabilities)カタログに追加し、連邦文民機関に対して12月19日までの対応を義務付けた。特徴的なのは、この対応要求が単なるパッチ適用にとどまらない点だ。CISAはBOD(Binding Operational Directive)26-04に基づき、本脆弱性をフォレンジック調査(forensic triage)の対象として位置づけており、パッチ適用前にSSL VPNやIKEv2クライアントサービスを有効にしていたすべてのASA/FTDデバイスについて、侵害の痕跡がないかを確認するよう求めている。これは、パッチを当てるだけでは脆弱性そのものは解消されても、すでに侵入された形跡までは消えないという判断に基づくものであり、11月から長期間悪用が続いていたことを踏まえた異例の厳格な対応といえる。

## 影響と今後の見通し

ASA/FTDは企業や官公庁のネットワーク境界で広く使われるファイアウォール兼VPNゲートウェイであり、今回のようなroot権限での無認証リモートコード実行は、組織内部への侵入口として最も危険度の高い部類の脆弱性に当たる。回避策が存在しないため、対象デバイスの管理者は速やかな修正版への更新が唯一の対策となる。また、Ciscoの脆弱性開示プロセスがハードニングリリースと個別CVE公開の間にタイムラグを抱えている実態が改めて浮き彫りになったことで、今後は修正提供から正式な脆弱性情報公開までの期間短縮や、ユーザー側でのハードニングリリース内容の継続的な精査がより重要になるとみられる。CISAによるフォレンジック調査の要請は連邦機関向けだが、民間企業においても同様にパッチ適用と並行した侵害有無の確認が推奨される。
