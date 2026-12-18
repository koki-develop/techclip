# FortiWebの脆弱性悪用でパッチ適用後も生き残る不正管理者アカウントが発覚
Tags: Security

- Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching (2026-12-17)
  https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html
- Hackers exploit critical FortiWeb flaw to create rogue admin accounts (2026-12-17)
  https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-fortiweb-flaw-to-create-rogue-admin-accounts/

FortiWebの認証バイパス脆弱性CVE-2026-142383(CVSS9.8)が悪用され、攻撃者が不正な管理者アカウントを作成していることが明らかになった。これらのバックドアアカウントはベンダーのパッチを適用した後も設定上に残存するケースがあり、根本的な対策には既存アカウントの棚卸しと認証情報の再発行が必要だと指摘されている。同社製品では今月すでにFortiManager/FortiAnalyzerの認証バイパスも実環境で悪用されており、立て続けの脆弱性対応が求められている。
