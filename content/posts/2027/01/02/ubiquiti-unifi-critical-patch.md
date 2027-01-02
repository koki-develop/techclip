---
date: "2027-01-02T17:18:51+09:00"
title: "Ubiquiti、UniFi OSの重大な認証バイパス脆弱性を含む10件の脆弱性を修正"
description: "UbiquitiがUniFi OSに存在する認証バイパスや情報漏えいなど重大な脆弱性10件を修正し、ルーターやゲートウェイ、ファイアウォールのユーザーに緊急のアップデート適用を呼びかけている。"
tags:
  - Security
references:
  - "https://thehackernews.com/2026/12/ubiquiti-patches-critical.html"
---

## 概要

Ubiquitiは、同社のUniFi OSに存在する10件のセキュリティ脆弱性を修正するアップデートを公開した。中でも深刻度が高いのは、CVSSスコア9.6を記録したファイルパス制御の不備（CVE-2026-162355）と認可欠落の脆弱性（CVE-2026-162356)で、いずれも外部ディレクトリのユーザーアカウントに不正な変更を加えるために悪用されうる機密情報の取得につながる。さらに、CVSSスコア9.0のセッション分離に関する脆弱性（CVE-2026-162357）は認証バイパスを引き起こし、特定の条件下でホストデバイスへの不正アクセスを許してしまう。対象となるのはCloud Keys、NVR、ENAS、Dream Machines/Routers/Wall、Cloud Gateways、Enterprise Firewallsなど、Ubiquiti製ネットワーク機器の広い範囲に及ぶ。

## 脆弱性の詳細

今回修正された脆弱性のうち、CVE-2026-162358（CVSSスコア7.8）は権限設定の誤りによるもので、ローカルアクセスを持つ攻撃者が権限昇格を実行できる可能性がある。また、CVE-2026-162359から162361（いずれもCVSSスコア7.1）は認可欠落の脆弱性で、ユーザーアカウントの変更やディレクトリ機能の改ざんに利用されうる。これらの脆弱性は、William Berthier氏、Dague OffensiveのRafael Cardoso Lino氏、GitHubユーザーの@mrea-st氏、Le Nguyen Khang氏、bugbunny.aiによって報告された。Ubiquitiによれば、現時点で野生におけるエクスプロイトの証拠は確認されていないが、認証バイパスや情報漏えいにつながる脆弱性の深刻度を踏まえ、緊急のパッチ適用が推奨されている。

## 対応バージョンと推奨対応

Cloud Keys、NVR、ENAS、Dream Machines/Routers/Wall、Cloud Gateways、Enterprise FirewallsはUniFi OSバージョン6.1.13以降で修正済みとなる。Express 7はバージョン5.2.18以降、UniFi OS Serverはバージョン6.0.27以降でそれぞれ対応している。これらの機器を運用する管理者は、影響を受けるバージョンを利用していないか確認し、速やかに最新版へアップデートすることが求められる。特に認証バイパスや権限昇格につながる脆弱性が含まれているため、インターネットに露出したUniFi機器を運用している組織は優先的な対応が望ましい。
