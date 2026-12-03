# DjangoにGeoDjango経由の重大RCE脆弱性「Django4Shell」が発覚、修正版公開
Tags: Security

- New Django4Shell Vulnerability Enables RCE (2026-12-02)
  https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html
- PythonのWebフレームワーク「Django」に「Django4Shell」、リモートコード実行のおそれ (2026-12-03)
  https://forest.watch.impress.co.jp/docs/news/2161417.html

Django開発チームは、GeoDjangoのRasterFieldに起因するリモートコード実行の重大な脆弱性「Django4Shell」(CVE-2026-124827、CVSS 9.0)を含む計7件の脆弱性を修正するセキュリティパッチ(v6.1.4、v6.0.11、v5.2.20)を公開した。スタッフ権限を持つ攻撃者が巧妙に作成したJSONラスターデータを使って任意のファイル書き込みとコード実行を行える恐れがあり、SQLインジェクションなど他の脆弱性も同時に修正された。
