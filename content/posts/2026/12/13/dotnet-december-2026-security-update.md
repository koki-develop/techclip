---
date: "2026-12-13T17:24:57+09:00"
title: "Microsoftが.NET月例更新で26件のCVEを修正、QUICに深刻度9.8の脆弱性"
description: "Microsoftが.NET 10.0.16と11.0.1を公開し、QUIC実装の深刻度9.8の脆弱性を含む26件のCVEを修正した。"
tags:
  - Programming Languages
  - Security
references:
  - "https://support.microsoft.com/en-us/servicing/dotnet/net-10/2026/net-10-0-update-december-8-2026"
---

## 概要

Microsoftは12月8日、.NET 10.0.16と.NET 11.0.1（.NET 11としては初の修正リリース）を公開した。今回の月例更新ではセキュリティ修正と通常の不具合修正をあわせて提供しており、セキュリティ面では計26件のCVEが修正されている。中でも注目すべきは、QUIC実装に存在するCVSS深刻度9.8の脆弱性で、該当環境を使うチームには早急な適用が推奨される。なお今回修正されたCVEはいずれも悪用が確認された形跡はなく、CISAの既知悪用脆弱性（KEV）カタログにも登録されていない。

## 深刻度9.8のQUIC脆弱性

最も深刻なのはCVE-2026-135352（CVSS 9.8、Microsoft QUIC Remote Code Execution Vulnerability）で、Windows上のMicrosoft QUIC実装（msquic.dll）に存在するUse-After-Freeの欠陥だ。msquic.dllは.NETでHTTP/3を支える基盤コンポーネントとして、ランタイムに同梱される形で提供されている。この脆弱性はネットワーク経由で到達可能であり、攻撃に特権や事前の認証、ユーザー操作を必要としない点が深刻度を押し上げている。HTTP/3やQUICを直接利用するアプリケーションほど影響を受けやすいとされ、関連するCVE-2026-139922（CVSS 8.1、同じくQUICのRCE）も合わせて修正された。

## そのほかの主な修正

RCE（リモートコード実行）系の脆弱性は他に、Windows上の非同期ソケット呼び出しにおけるバッファのライフタイム管理の不備であるCVE-2026-133293（CVSS 8.1）があり、これで今回修正されたRCEは計4件となる。このほか、NuGetのパッケージソースマッピングの不整合に関するCVE-2026-136567（CVSS 7.5）、Linux環境でのNegotiate認証における権限昇格の問題であるCVE-2026-133290（CVSS 7.5）、Blazor Serverのデータサーキットが露出する可能性のあるCVE-2026-133297（CVSS 5.9）などが含まれる。残る17件はサービス拒否（DoS）系の脆弱性で、MVCのモデルバインディングにおけるコレクション処理、XMLフォーマッタ、Newtonsoft.Json入力時のバリデーション制限、KestrelのHTTP/2・HTTP/3向けデータレートチェック、SignalRのWebSocketクリーンアップ処理など、ASP.NET Coreのウェブスタック全般に及んでいる。

## 対応にあたっての注意点

共有フレームワークに含まれないMicrosoft.AspNetCore.Grpc.JsonTranscoding、System.Security.Cryptography.Cose、System.Net.Http.WinHttpHandlerの3パッケージについては、ランタイムの自動更新だけでは修正が反映されないため、NuGetパッケージを10.0.16または11.0.1系に手動で更新したうえで、アプリケーションの再ビルド・再デプロイが必要になる。今回のCVEはいずれも悪用実績がなく緊急のゼロデイ対応は不要だが、HTTP/3やQUICを利用するシステムでは優先的な適用が望ましい。なお、.NET 8および.NET 9は2026年11月10日にサポートを終了しており、これらを使い続けている場合は速やかに.NET 10または.NET 11への移行が求められる。
