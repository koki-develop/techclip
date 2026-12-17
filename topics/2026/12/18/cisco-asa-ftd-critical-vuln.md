# CiscoのASA/FTDファイアウォールに最大深刻度の脆弱性、回避策なく実攻撃で悪用
Tags: Security

- Cisco warns of max severity ASA, FTD firewall flaw exploited in attacks (2026-12-16)
  https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/
- Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls (2026-12-16)
  https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html
- Code Execution Flaw in Cisco Firewalls Exploited in Attacks (2026-12-16)
  https://www.securityweek.com/code-execution-flaw-in-cisco-firewalls-exploited-in-attacks/

Cisco Secure FirewallのASA/FTDに搭載されたVPN WebサーバーにCVSS10.0の深刻なリモートコード実行脆弱性(CVE-2026-131524)が存在することが判明した。無認証での悪用が11月から実際の攻撃で確認されており、回避策は存在しないため早急なアップデートが求められている。修正自体は9月のハードニングリリースで提供済みだったが、個別のCVE採番と公開アドバイザリは12月まで行われなかった。CISAは12月16日にKEVカタログへ追加し、連邦機関に12月19日までのパッチ適用とフォレンジック調査を義務付けた。
