# Redisがセキュリティ侵害を受け、顧客データベースバックアップとCI/CDシークレットが流出
Tags: Security, OSS

- Redis suffers security breach exposing customer database backups (2026-12-17)
  https://www.bleepingcomputer.com/news/security/redis-suffers-security-breach-exposing-customer-database-backups/
- Redis breach exposes customer backups and CI/CD secrets across GitHub repos (2026-12-17)
  https://www.csoonline.com/article/4262596/redis-breach-exposes-customer-backups-and-ci-cd-secrets-across-github-repos.html
- Two Redis Engineers' GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key (2026-12-16)
  https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html

Redisの開発・リリースインフラが12月13日に侵入を受け、2名のエンジニアのGitHubアカウントが乗っ取られた。攻撃者は盗んだGitHubトークンを使い9つの公開リポジトリに悪意あるワークフローを仕込み、Linuxパッケージ署名鍵を狙った。結果として26件の顧客データベースのバックアップ(合計8.4MB)やCI/CD関連のシークレットが流出したことが判明している。
