# Grafanaの「SQL Expressions」機能に重大な脆弱性、閲覧者権限でも任意コード実行の恐れ
Tags: Security, OSS

- Grafana Patches Critical SQL Expressions Flaw That Could Let Viewers Execute Arbitrary Code (2026-12-23)
  https://thehackernews.com/2026/12/grafana-patches-critical-sql.html
- CVE-2026-142621: RCE in SQL Expressions via Memory Corruption (2026-12-22)
  https://grafana.com/security/security-advisories/cve-2026-142621/

Grafanaでデフォルト有効になっている「SQL Expressions」機能に、競合状態に起因するメモリ破損の脆弱性(CVE-2026-142621、CVSS 9.2)が見つかった。再帰的なCTEを含む細工したSQLを送信することで、Viewer権限のユーザーや匿名アクセスで閲覧者権限が付与される利用者でもサーバーをクラッシュさせたり任意コードを実行させたりできる恐れがある。発見はOpenAIによるもので、修正版(v13.4.1など)へのアップデートまたはsqlExpressions機能の無効化が案内されている。
