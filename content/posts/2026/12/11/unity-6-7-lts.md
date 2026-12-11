---
date: "2026-12-11T17:25:56+09:00"
title: "Unity 6.7 LTSが公開、CoreCLR試験導入とSurface Cache GIでUnity 7への橋渡しに"
description: "Unity Technologiesが長期サポート版「Unity 6.7 LTS」を公開し、CoreCLRの試験的導入やリアルタイムGI、ニューラルテクスチャ圧縮など次期「Unity 7」を見据えた新機能を搭載した。"
tags:
  - Programming Languages
  - OSS
references:
  - "https://forest.watch.impress.co.jp/docs/news/2163856.html"
---

## 概要

Unity Technologiesは12月9日、ゲームエンジンの長期サポート版「Unity 6.7 LTS」を公開した。今回のリリースは「Unity 6」ファミリーの締めくくりとなるバージョンであり、2027年初頭に登場予定の次世代版「Unity 7」への架け橋と位置付けられている。LTS版として今後2年間、定期的なバグ修正パッチと重要なプラットフォームアップデートが提供される予定で、既存プロジェクトの土台として長期的に使われることが想定されている。

## Unity 7を見据えた新機能

今回のリリースで最も大きな変更は、スクリプトランタイムを「Mono」から「CoreCLR」へ切り替える準備が始まったことだ。Windows・macOS・Linux向けビルドでは、CoreCLRを試験的に選択できるようになった。Unity 7での本格移行に備え、開発者は「Project Auditor」を使ってMono固有の挙動に依存している箇所を洗い出しておく必要がある。

グラフィックス面では、Universal Render Pipeline(URP)向けに「Surface Cache GI」が実装された。これはリアルタイムに間接光を計算する仕組みで、従来必要だったライトマップのベイク作業を不要にする。さらにテクスチャ圧縮技術「Neural Texture Compression(NTC)」も試験的に導入され、公開されているサンプルシーンではテクスチャメモリを約30%削減できたと報告されている。

## その他の改善と今後の見通し

このほか、Steam配信の効率化やAndroid・iOS向けビルドの軽量化、セキュリティ強化なども行われた。いずれも大規模な機能追加というより、次期メジャーバージョンに向けた足場固めの色合いが強い。

Unity 6.7 LTSは単体で見ると地味な改善が中心だが、CoreCLR移行や新しいレンダリング・圧縮技術はいずれもUnity 7で前提となる基盤技術とみられる。既存プロジェクトを運用する開発者にとっては、今のうちにProject Auditorでの依存箇所の確認やSurface Cache GI・NTCの試験利用を進めておくことが、来年のUnity 7移行をスムーズにする鍵になりそうだ。
