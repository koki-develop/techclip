# MongoDB Ops Managerに重大な脆弱性、未認証で管理者パスワードをリセット可能
Tags: Security, Cloud

- Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords (2026-12-23)
  https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html

自己登録機能が有効なMongoDB Ops Managerにおいて、ユーザー名の大文字小文字の処理不備による脆弱性(CVE-2026-155101、CVSS 9.8)が発見された。未認証の攻撃者がこの不備を悪用し、Global Ownerアカウントのパスワードをリセットして管理者権限を奪取できる恐れがあり、早急なパッチ適用が推奨されている。
