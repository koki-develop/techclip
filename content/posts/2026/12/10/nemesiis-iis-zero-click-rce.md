---
date: "2026-12-10T05:20:20+09:00"
title: "IIS狙うゼロクリックRCE「NemesIIS」、公開数時間で悪用開始 Patch Tuesdayで緊急対応"
description: "Microsoft IISとASP.NETを標的とするCVSS9.8の脆弱性「NemesIIS」が発覚し、公開から数時間で実環境での悪用が始まった。"
tags:
  - Security
references:
  - "https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/"
  - "https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/"
  - "https://www.helpnetsecurity.com/2026/12/09/nemesiis-cve-2026-142748-december-2026-patch-tuesday/"
---

## 概要

Microsoftの.NET Framework上で動作するASP.NETアプリケーションに、CVSS9.8の重大なリモートコード実行脆弱性「NemesIIS」(CVE-2026-142748)が発覚した。未認証の攻撃者が特別に作成した単一のHTTPリクエストを送るだけで、対象のWebアプリケーションの権限でコードを実行できる。ユーザー操作や事前の認証、特定のアプリケーション構成も不要であり、Microsoftは「An unauthenticated attacker could send a specially crafted request to an affected ASP.NET application running on .NET Framework that allows runtime compilation」と説明している。12月のPatch Tuesdayで修正パッチが提供されたが、技術詳細の公開からわずか数時間で実環境での悪用が観測されており、対応の緊急性が高い。

## 技術的な詳細

脆弱性の本質は、メモリ破壊ではなくASP.NETのランタイムコンパイルパイプラインに存在するロジック上の欠陥にある。ランタイムコンパイルを許可するASP.NET Framework(.NET Framework 3.5および4.6.2〜4.8.1)上のアプリケーションが対象で、Windows 10、Windows 11、Windows Server 2012〜2025の広範なバージョンに影響する。一方でASP.NET Coreおよび.NET 5以降は影響を受けない。IISそのものに加え、同基盤を利用するExchange Server、SharePoint Server、Remote Desktop Web Access、WSUS、Citrixポータルなど多くの製品にも波及し、実行権限はアプリケーションによって異なるものの、Exchangeでは SYSTEM 権限、WSUSでは Network Service 権限でのコード実行が可能になるとされる。WatchTowrの脅威インテリジェンス責任者は「ASP.NET on the .NET Framework is everywhere...powering everything from bespoke internal web applications to enterprise applications」と述べ、影響範囲の広さを指摘した。

発見者はSearchlight Cyber(Assetnote)のAdam Kuesで、OpenAIの「Daybreak」モデルおよびCodexを活用して発見・分析を行った点も注目される。Searchlight CyberはMicrosoftに12月2日に報告し、Microsoftは12月8日から9日にかけての2026年12月のPatch Tuesdayで修正パッチを配布した。パッチ適用には再起動が必要となる。

## 悪用の広がりと対応

技術詳細の公開から数時間後の12月8日深夜(現地時間)には、既に実環境での悪用が始まっていた。GreyNoiseは12月9日までに約220件の悪用関連イベントを検知し、Huntressは約200組織・約400台のIISサーバーが標的にされ、攻撃者が探索コマンドを実行していたと報告している。また、別のマネージド検知・対応企業Blackpointは、NemesIISの悪用を通じて「TDGate」と呼ばれるリモートアクセス型トロイの木馬(Windows版)が展開されていたことを確認している。セキュリティ研究者のKevin Beaumontは「Ransomware groups and such will love this」とコメントし、メモリ誤用に依存しない再現性の高い悪用が可能であることから、インターネットに公開されたホストは1〜2日以内にパッチを適用するよう推奨した。

なお、同じ12月のPatch Tuesdayでは1,300件を超える脆弱性が修正され、既に悪用が確認されているExchange Serverのゼロデイ(CVE-2026-145693)や、Azure APIMの認証情報窃取に関わる脆弱性(CVE-2026-139934)、ネットワーク到達可能なRCEの条件を満たす「ワーム可能」な脆弱性17件も含まれている。パッチを即座に適用できない組織に向けては、Azure WAFの暫定ルールによる緩和策も案内されており、NemesIISを含む重大な脆弱性群への迅速な対応が引き続き求められる。
