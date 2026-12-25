# ScyllaDB Cloudがゼロデイ脆弱性を突かれ侵害、顧客データとソースコードが流出
Tags: Security, Cloud

- ScyllaDB Cloud Breach Exposes Customer Data and Source Code (2026-12-24)
  https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/
- Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins (2026-12-23)
  https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html

ScyllaDB Cloudの内部ビルド監視ツールに存在したゼロデイのSSRF脆弱性を突かれ、攻撃者がJenkinsの管理者トークンを窃取して開発・CI/CD・本番環境の制御プレーンに侵入し、一部顧客のデータベースクラスターを含む顧客データとソースコードが流出した。11顧客に影響があり、ScyllaDBがJenkins上から該当認証情報を削除した後も発行元サービス側で失効していなかったため、攻撃者が再び侵入することに成功していたことも判明した。盗まれた情報にはデータベースパスワードやクラウドアカウントのロール認証情報、認証プロバイダーの鍵などが含まれ、同社はFBIとイスラエルのサイバー当局に報告している。
