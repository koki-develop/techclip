# Apache Software Foundation、公開Syncopeデモ環境経由で侵害を受け内部システムとバックアップ・認証情報が流出
Tags: Security, OSS

- Apache Software Foundation Breached via Public Syncope Demo, Exposing Backups and Credentials (2026-12-30)
  https://thehackernews.com/2026/12/apache-software-foundation-breached-via.html
- Apache Software Foundation discloses breach, resets credentials (2026-12-30)
  https://www.bleepingcomputer.com/news/security/apache-software-foundation-discloses-breach-resets-credentials/
- Apache Software Foundation Hacked via Public Demo, Exposing Internal Backups and Credentials (2026-12-30)
  https://cybersecuritynews.com/apache-software-foundation-breach/

Apache Software Foundation(ASF)は、12月8日に発見された侵害を公表した。公開されていたApache Syncopeのデモ環境が管理者権限を付与する設定になっていたことと、デフォルトで含まれるConnIdのCMDコネクタの欠陥(CVE-2026-149407)を組み合わせた攻撃により、攻撃者が内部システムとバックアップに保存された認証情報にアクセスした。ASFは影響を受けた認証情報をすべてリセットしたと説明しており、プロジェクトのソースコード自体への改ざんは確認されていないとしている。
