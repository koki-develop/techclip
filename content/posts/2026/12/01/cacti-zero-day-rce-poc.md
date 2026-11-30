---
date: "2026-12-01T05:18:55+09:00"
title: "Cactiのゼロデイ「4HTTP2SHELL」、公開PoCから1日で約1,800件の攻撃試行"
description: "ネットワーク監視ソフトCactiの未修正SQLインジェクション脆弱性「4HTTP2SHELL」が公開PoC後に実際の攻撃で悪用され、わずか1日で約1,800件の試行が観測された。"
tags:
  - Security
  - OSS
references:
  - "https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/"
  - "https://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html"
  - "https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/"
---

## 概要

ネットワーク監視ソフトウェア「Cacti」のCore 1.2.31に、ゲストアカウントの権限を足がかりとしてわずか4回のHTTPリクエストで未認証のリモートコード実行（RCE）に至る脆弱性「4HTTP2SHELL」が見つかった。修正パッチが提供されないまま技術解説と動作デモ付きのPoCがGitHub上で公開され、その翌日には実際の攻撃による悪用が観測されている。セキュリティ企業Previdianによれば、PoC公開からおよそ1日で約1,800件の悪用試行が確認されたという。CVSSスコアは8.8と評価されているが、本稿執筆時点でCVE番号はまだ割り当てられていない。

## 脆弱性の技術的詳細

今回の脆弱性の正体は、ゲストアカウントが有効な環境で成立する「セカンドオーダーSQLインジェクション」だ。攻撃者はまず`auth_profile.php?action=update_data`を呼び出し、本来数値のみを想定している`preview_graphs_per_page`設定に不正なSQL文字列を書き込む。この値は保存時に検証されず、後にユーザーが`graph_view.php`でデフォルトのグラフ表示フィルタを読み込んだ際に実行されてしまう。発動したSQLインジェクションはUPDATE文を用いてポーラー（poller）テーブルのレコードを改ざんし、最終的に`graph_realtime.php`がそのレコードを読み込んで検証なしに`popen()`関数へ渡すことで、OSコマンドの実行に至る。発見した研究者は、ゲストによる数値設定への任意文字列書き込み、保存値の検証バイパス、SQL LIMIT句でのスタックドステートメント許可、ポーラー実行時のコマンド文字列の無検証という4つの設計上の欠陥がこの攻撃を可能にしていると説明している。

## 公開の経緯と実際の攻撃

この脆弱性は、オンラインハンドル「ek0ms savi0r」を名乗る研究者（Church of Malware所属）が感謝祭当日にGitHubリポジトリ「Sad Girls 0day Club」で技術解説とPoC、デモ動画を公開したことで広く知られることになった。研究者はベンダー対応への不満を動機の一つとして挙げ、事前通知なしでの公開に踏み切ったという。なお、これとは別にバングラデシュのエンジニアMd. Amdadul Bari Imad氏が11月19日に非公開でこの脆弱性をCacti側へ報告していたことも確認されており、GitHub Security AdvisoryのID（GHSA-5x85-g4vc-gq53）も発行されている。PoCが公開された直後の11月27日には実際の悪用が始まり、Previdianはおよそ1,800件の攻撃試行を観測、セキュリティ企業WatchTowrも実際の攻撃が進行中であると警告した。

## ベンダー対応と推奨される対策

Cacti開発チームは公開から短時間で対応し、11月28日に複数ブランチへパッチをマージ（PR #9013、#9014、#9015）、1.2.31メンテナンスブランチにセキュリティ修正を取り込んだ。この修正はゲストユーザーによるプロファイル・グラフ表示設定の保存を制限し、グラフ設定への追加検証を導入するもので、正式な修正は次期リリース1.2.32に含まれる予定だ。パッチ適用までの間、Cactiの運用者にはゲストアクセスの無効化、信頼できるネットワークからのみのアクセス制限、`settings_user`テーブルなどユーザー設定の予期しない変更の確認、最小権限ポリシーの徹底が推奨されている。本番環境へのパッチ適用前には、ラボ環境での事前テストも強く勧められている。
