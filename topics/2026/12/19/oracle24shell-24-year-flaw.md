# Oracle Databaseに24年間存在した重大な脆弱性「Oracle24Shell」が発覚
Tags: Security

- 24-Year-Old 'Oracle24Shell' Database Flaw... (2026-12-16)
  https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html
- 24-year-old Oracle24Shell database flaw lets remote hackers run commands (2026-12-16)
  https://www.bleepingcomputer.com/news/security/24-year-old-oracle24shell-database-flaw-lets-remote-hackers-run-commands/
- Oracle squashes critical database bug that's been lurking since 2002 (2026-12-17)
  https://www.theregister.com/security/2026/12/17/oracle-squashes-critical-database-bug-thats-been-lurking-since-2002/5317373

2002年リリースのOracle Database 9.2.0.1から存在し続けていた、認証不要のリモートコード実行脆弱性「Oracle24Shell」(CVE-2026-127507)が発覚した。XML DB(XDB)コンポーネントの認証ヘッダー解析処理における整数アンダーフローが原因で、デフォルト設定のTCPポート経由でOSコマンドを実行できる。19c/21c/23aiなど広範なバージョンが影響を受け、あまり精査されてこなかったコンポーネントであったために20年以上発見されずに残っていたとみられている。
