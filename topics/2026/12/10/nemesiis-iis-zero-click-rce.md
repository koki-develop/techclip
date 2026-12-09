# Microsoft IIS/ASP.NETにゼロクリックRCE脆弱性「NemesIIS」、公開から数時間で悪用
Tags: Security

- NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks (2026-12-09)
  https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/
- Microsoft 'NemesIIS' Vulnerability Exploited Within Hours of Disclosure (2026-12-09)
  https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/
- Microsoft fixes NemesIIS, a one-request RCE hitting IIS, SharePoint and Exchange (CVE-2026-142748) (2026-12-09)
  https://www.helpnetsecurity.com/2026/12/09/nemesiis-cve-2026-142748-december-2026-patch-tuesday/

CVSS9.8の重大な脆弱性「NemesIIS」(CVE-2026-142748)が発覚。未認証の単一HTTPリクエストだけでIIS/ASP.NETサーバー上でリモートコード実行が可能で、同基盤を利用するSharePointやExchangeにも影響が及ぶ。12月のPatch Tuesdayで修正版が提供されたが、技術詳細の公開からわずか数時間で実環境での悪用が観測された。
