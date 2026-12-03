# GitHub Actions、フォークからのシークレット漏洩を防ぐため「pull_request_target」イベントを対象リポジトリでデフォルトブロックへ
Tags: Security, OSS

- GitHub Actions will block pull_request_target by default in affected public repos (2026-12-02)
  https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/

GitHubは、フォークから送られた信頼できないコードがビルドパイプラインを侵害するリスクを防ぐため、対象となるパブリックリポジトリにおいて`pull_request_target`イベントによるワークフロー実行をデフォルトでブロックする変更を開始した。`pull_request_target`で起動するワークフローはベースリポジトリのコンテキストで実行されリポジトリのシークレットにアクセスできてしまうため、長年指摘されてきたコードインジェクションによる漏洩リスクに対応する。リポジトリ管理者は安全な代替手段への移行や、必要な場合にイベントを許可するポリシーの設定が求められる。
