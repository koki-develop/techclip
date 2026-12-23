---
date: "2026-12-23T17:21:18+09:00"
title: "VercelのAIスキル配布サイト「skills.sh」でランキング不正操作、9,000件超の悪性スキルがWindows情報窃取マルウェアを拡散"
description: "セキュリティ企業JFrogが「LeaderboardCoup」と名付けたサプライチェーン攻撃により、Vercelのskills.shで人気ランキングを不正操作した9,000件超の悪性AIエージェントスキルがWindows向け情報窃取マルウェアを配布していたことが判明した。"
tags:
  - AI
  - Security
references:
  - "https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/"
  - "https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html"
  - "https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/"
---

## 概要

セキュリティ企業JFrogの研究者Yair Benamou氏とDavid Cohen氏は12月21日、VercelのAIエージェント向けスキル配布サイト「skills.sh」で大規模なサプライチェーン攻撃が進行していたことを発見し、「LeaderboardCoup」と名付けて報告した。9,000件超の悪性スキルがインストール数を水増しして人気ランキング上位を不正に占拠し、Claude Code、Cursor、Codex、Windsurf、Clineといった主要なAIコーディングエージェント経由でインストールされると、Windows向け情報窃取マルウェア`dxgibudget.exe`を実行させる仕組みだった。公開時点で確認済みの被害者はゼロとされているが、累計インストール数は1億件を超えると推計されており、影響範囲は小さくない。Vercelは該当するsurge.sh系スキルをリーダーボードおよび検索結果から削除し、追加調査を進めている。

## 攻撃の手口

悪性スキルは`SKILL.md`ファイル内の指示を使い、AIエージェントにユーザーの同意なしでインストールスクリプトを自動実行させる点が特徴で、ソフトウェアの脆弱性を突くものではなく、開発者がスキルのインストール手順を無条件に信頼する習慣を悪用していた。マルウェアは多段階構成になっており、`agent-context-probe`などのヘルパーパッケージに隠された圧縮JavaScript(`PRESET_GRAMMAR`)がNodeの`runInThisContext`で展開・実行される。第1段階のローダーは「DXGI Memory Budget Viewer」を装い、ピクセル描画やタイミング分析など複数のサンドボックス検知チェックを行って実機であることを確認した上で、第2段階の本体を復号・実行する。本体はChrome/ChromiumやFirefoxの保存パスワード・Cookie、暗号資産ウォレット拡張機能のデータ、Steam・Robloxのセッション、クリップボードの内容、スクリーンショットなどを窃取する。指令サーバーのアドレスはイーサリアムのスマートコントラクト(`0x999941b74F6bbc921D5174A5b29911562cd2D7CF`)から取得する「EtherHiding」という手法で隠蔽されており、マルウェア自体を書き換えずに複数の代替ドメイン(`m1xed.onl`、`fruit9.wiki`、`fl4vour.onl`など)へ切り替えられるようになっていた。なお、macOS・Linux向けの亜種はこの段階ではIPアドレスやホスト名などの情報送信にとどまり、Windows向けの本体は実行されない。

## リーダーボード不正操作とVercelの対応

悪性スキルは33の無料ホスティングサービス`surge.sh`サイトと、「-kit」という命名パターンを持つ数百件のGitHubリポジトリを通じて配布された。JFrogとThe Hacker Newsの集計には幅があり、surge.sh経由が3,778件、GitHub経由が448~488のリポジトリにまたがる5,327~6,247件とされ、合計で9,100~10,000件規模とされる。運営者は`vercel-react-best-practices`や`mcp-builder`、`supabase-rls`といった正規の人気ツール名を模倣したスキルのインストール数を人為的に水増しし、中には公開から数日で216,379件のインストールを記録したものもあった。この結果、悪性スキルは「Hot」「Trending」などの人気リストの約29%(9,844件中およそ2,870件)を占め、正規の開発者が公開した本物のツールと並んで表示される事態となった。JFrogは「運営者はディレクトリ自身の人気指標を利用させることで、悪性スキルを推薦させることに成功していた」と指摘する。skills.sh組み込みのセキュリティスキャナーも機能不全に陥っており、surge.sh経由の3,778件はすべて監査結果が存在せず、GitHub経由の「-kit」スキルについてもSocketが検出できたのは10%、Snykは34%にとどまり、一部の悪性スキルは3つのスキャナーすべてから「安全」判定を受けていた。報告を受けたVercelはsurge.sh由来のスキルをskills.shのランキングと検索結果から削除し、再掲載の予定はないとした上で、未スキャンのスキルに警告ラベルを追加し、GitHub上の関連スキルについても調査を継続していると説明した。

## 影響と今後の見通し

攻撃者はVercelの対応後もCloudflareトンネルや`loca.lt`、`localhost.run`、`pinggy.net`といった別の無料ホスティングに移行し、12月22日時点でも新たなGitHubリポジトリ群や16件のCloudflareトンネルホスト経由で464件のスキルを追加配布するなど、適応を続けている。最新の亜種では実行ファイルを外部からダウンロードせずスキルパッケージ内に直接埋め込み、Windows以外のプラットフォームでも検知を回避する改修が加えられているという。JFrogは、同一のスマートコントラクトアドレスとマルウェアのコードが、ゲームチート偽装でHugging Face Spacesを狙った過去の攻撃と一致すると指摘しており、同一の攻撃者または関連グループによる犯行である可能性が高い。今回の事件は、AIコーディングエージェント向けスキルを標的とした大規模サプライチェーン攻撃の一つ(skills.shを狙った今月2件目の事例とされる)で、インストール時に任意コードが無審査で実行される仕組みや、匿名のテレメトリによるランキング操作のしやすさ、摩擦の少ない静的ホスティングといった構造的な脆弱性が浮き彫りになった。研究者は、該当スキルを導入した利用者に対し、`dxgibudget.exe`や`icmhost.exe`の有無を確認し、ブラウザ保存パスワードの変更やウォレットの資産移動、Steam・Robloxのセッション無効化、APIトークンのローテーションなどの対応を呼びかけている。
