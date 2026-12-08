---
date: "2026-12-09T05:19:04+09:00"
title: "Microsoft、2026年12月パッチチューズデーで過去最多1,500件超の脆弱性を修正 Exchangeの悪用済みXSSは依然未修正"
description: "Microsoftが2026年12月のパッチチューズデーで過去最多規模となる脆弱性を修正したが、積極的に悪用されているExchange Serverのクロスサイトスクリプティング脆弱性には正式な修正パッチを提供していない。"
tags:
  - Security
references:
  - "https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/"
  - "https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/"
  - "https://cybersecuritynews.com/microsoft-december-2026-patch-tuesday/"
---

## 過去最多規模の脆弱性修正

Microsoftは12月8日(米国時間)、12月のパッチチューズデーを公開し、集計方法により報道各社で数字に差があるものの1,300件台から1,541件に及ぶ脆弱性を修正した。これは単月としては過去最多の規模で、重要度別では重大(Critical)が105件、重要(Important)が1,200件超を占める。種類別では権限昇格(Elevation of Privilege)が563~564件と最多で、リモートコード実行(RCE)が394件、情報漏えいが224件、サービス拒否が76件と続く。対象製品はWindowsが811件と最も多く、Officeが220件、SQL Serverが100件超、さらにSharePoint、Exchange、Azure、Defender、.NET、Visual Studio、PowerShellなど広範に及ぶ。

## 4件のゼロデイ、悪用と事前公開が混在

今回のリリースには、実際に悪用されたものと修正前に詳細が公開されたものを合わせて4件のゼロデイが含まれる。Azure API Managementの CVE-2026-139934 は、特殊なリクエストによりシークレット管理を含む管理操作を実行できる脆弱性で、ノルウェーのエネルギー企業を標的とした攻撃での悪用が確認されていた。修正自体は11月19日に先行して適用済みで、今回はその悪用実態が明らかにされた形だ。Microsoftは影響を受けた顧客に対し、資格情報のローテーションと不審な活動の調査を呼びかけている。

もう一つの悪用確認済みの脆弱性が、Exchange Serverのクロスサイトスクリプティング(XSS)脆弱性 CVE-2026-145693 で、認証されていない攻撃者がユーザーのセッション内でスクリプトを実行できる。残る2件、Windows Narratorの CVE-2026-135312(物理アクセスを持つ攻撃者がサインイン制限を回避し、サインイン画面のコンテキストでコードを実行できる、いわゆる「FastUnlock」)と Microsoft Entra Connect の CVE-2026-20961(オンプレミスのActive Directoryとクラウドの同期機能を悪用し、Entraテナントの管理者権限まで昇格できる「Syncjacking」)は、いずれも悪用は観測されていないものの修正前に詳細が公開された。Entra Connectサーバーはオンプレミスとクラウドテナントを橋渡しする高い信頼度のアカウントを保持しているため、重要度評価は「重要」止まりながら、実際の危険度は侮れないと指摘されている。

## 未解決のまま残るExchangeゼロデイ

4件のうち運用上の懸念が最も大きいのが、唯一正式な修正パッチが提供されなかった CVE-2026-145693 だ。Exchangeのゼロデイは今月修正されておらず、パッチが提供されるまでMicrosoftの緩和策を維持する必要があるとされており、実際の攻撃での悪用が続いているにもかかわらず、現時点での対応は緩和策の適用に留まっている。Exchange Serverを運用する組織は、この緩和策が自社環境に適用済みかどうかを改めて確認する必要がある。

## 優先対応すべき脆弱性

専門家は、2件の公開済みゼロデイ(Narrator、Entra Connect)に加え、重大なRCE脆弱性とインターネットに公開されたサーバーに影響する更新を優先するよう勧告している。重大なRCEの具体例としては、Excelの CVE-2026-130146 と CVE-2026-130217、Outlookの CVE-2026-130273、SharePointの CVE-2026-130196、Exchange Serverの CVE-2026-118158 などが挙げられ、いずれもドキュメント処理や外部公開サービスを介して悪用されるリスクがある。IT管理者はMicrosoftのSecurity Update Guideで影響を受けるバージョンを確認し、Exchangeの緩和策維持と合わせて、環境全体への修正適用を速やかに進める必要がある。
