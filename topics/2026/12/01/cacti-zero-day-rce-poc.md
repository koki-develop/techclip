# 未修正のCactiゼロデイ脆弱性「4HTTP2SHELL」、公開PoC後に実際の攻撃で悪用確認
Tags: Security, OSS

- Unpatched Cacti Zero-Day With Public PoC Gives Remote Code Execution (2026-11-27)
  https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/
- Unpatched Cacti Zero-Day Enables RCE in Just Four HTTP Requests via Guest Access (2026-11-27)
  https://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html
- '4HTTP2SHELL' Cacti Vulnerability Exploited in Attacks (2026-11-30)
  https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/

ネットワーク監視ソフトウェア「Cacti」に、ゲストアカウントが持つ権限を足がかりとしたSQLインジェクションを経由し、わずか4回のHTTPリクエストで未認証のリモートコード実行が可能になる脆弱性「4HTTP2SHELL」が発見された。修正パッチが未提供のまま公開PoCが公開され、その後セキュリティ企業Previdianによって実際の攻撃が観測されたと報告されている。PoC公開からわずか1日で約1,800件の悪用試行が確認されたという。
