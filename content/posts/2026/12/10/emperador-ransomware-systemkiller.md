---
date: "2026-12-10T17:28:07+09:00"
title: "ランサムウェア集団Emperador、署名済みドライバーを悪用する新ツール「SystemKiller」で30社超のセキュリティ製品を無効化"
description: "新興ランサムウェア集団EmperadorがBYOVD型ツール「SystemKiller」を用いて30社以上のセキュリティ製品をカーネルレベルで無効化していることが、Symantecの調査で判明した。"
tags:
  - Security
references:
  - "https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/"
  - "https://cyberscoop.com/systemkiller-byovd-tool-emperador-ransomware-symantec/"
  - "https://cybersecuritynews.com/emperador-ransomware-uses-systemkiller/"
---

## 概要

2026年8月から活動する新興ランサムウェア集団Emperadorが、Microsoft署名済みカーネルドライバー「KSLDriver.sys」を悪用するBYOVD(Bring Your Own Vulnerable Driver)型の新ツール「SystemKiller」を使用していることが、Symantecの調査で判明した。KSLDriver.sysは2011年9月に署名された古いドライバーで、カーネルレベルで動作するためセキュリティソフト自身を強制終了させることができる。SystemKillerはMicrosoft、CrowdStrike、SentinelOne、Symantec、Sophos、ESET、Kaspersky、McAfee、Trellix、Trend Micro、Bitdefenderに加え、Qihoo 360・Tencent・Huorongといった中国系ベンダーも含む30社以上の製品を標的とし、暗号化前に防御を無効化する。Emperadorはこれまでに60社以上を被害者と主張しており、Nestléに対しては8,000万ドルの身代金を要求したと報じられている。

## 技術的な詳細

SystemKillerはオープンソースツール「DefenderKiller」を改造したものとされ、内部に1,210件のハッシュ化されたプロセス名のリストを保持する。Symantecはこのうち138件をセキュリティ関連ソフトウェアと特定したが、残る1,072件は未解明のままだという。対象プロセスは5秒ごとに強制終了され、セキュリティソフトの再起動を防ぐ。従来のBYOVDツールと異なり、SystemKillerは脆弱なドライバー自体を実行ファイル内にエンコードして同梱している点が特徴で、SymantecのアナリストDick O'Brienは「脆弱なドライバーが実行ファイル内にエンコードされ同梱されている点がより興味深い」と指摘する。また、暗号化ペイロードとは別のプロセスとして動作する点も、同様の手口を用いるBlack Bastaとの相違点とされる。

暗号化ペイロード自体はRustで書かれ、Windows・Linux双方で動作する。ChaCha20暗号方式を採用し、32バイトのハードコードされた鍵を使用、既定では4,096バイト単位の部分暗号化を行うほか全体暗号化モードも備える。処理速度は10万ファイルあたり103.47秒と報告されている。さらにWindowsのシャドウコピーの削除やバックアップカタログの除去など、復旧を妨害する機能も組み込まれている。

## 攻撃の実例と帰属

2026年11月には、アジアの金融サービス企業とその関連先であるハイテク機器メーカーの双方が同時に標的となった事例が確認されている。攻撃者は展開の4日前にメーカーのVPNおよびファイアウォールの管理インターフェースに対して認証情報の試行を行っており、ランサムウェアとSystemKillerはおよそ1分の間隔で両社のシステムに出現した。これは侵害済みの認証情報を用いた横展開があったことを示唆している。

Emperadorの攻撃対象はCIS地域の12か国を除外しており、ロシア系の攻撃者である可能性が指摘されている。また一部の攻撃スクリプトにはAI支援による開発を示すパターンが見られたとされるが、確定的な証拠はないという。

## 防御上の含意

Symantecは、同社製品がSystemKillerを完全にブロックし、検証した事例では2台を除く全コンピューターで暗号化ペイロードを封じ込めたと報告している。署名済みドライバーであっても安全性を保証しないことが改めて示された事例である。BYOVD手法はカーネルレベルで動作するためセキュリティ業界にとって依然大きな課題だが、検知・防御能力は改善が進んでいるという。
