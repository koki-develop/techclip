# 産業用コントローラの基盤CODESYSに重大な認証不要の脆弱性、ネットワークアクセスのみでコード実行可能
Tags: Security

- Critical CODESYS Flaw Lets Hackers Take Over Industrial Controllers Without a Password (2026-12-03)
  https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html
- In Other News: Exploited Veeam Bugs, AI-Assisted Linux Hacking, PLC2Shell Vulnerabilities (2026-12-04)
  https://www.securityweek.com/in-other-news-exploited-veeam-bugs-ai-assisted-linux-hacking-plc2shell-vulnerabilities/

産業用プログラマブルロジックコントローラ(PLC)で広く使われるランタイム「CODESYS Control」に、「PLC2Shell」と呼ばれる約40件の脆弱性が発見された。研究機関Limes Securityによると、最も深刻なCVE-2026-127148(CVSS 9.8)はメモリ破壊の脆弱性で、ネットワークアクセスがあれば認証なしに遠隔コード実行が可能になる。研究者は実際の物理プロセスを操作できる動作確認済みのエクスプロイトも開発しており、産業制御システム全般への実害リスクが指摘されている。
