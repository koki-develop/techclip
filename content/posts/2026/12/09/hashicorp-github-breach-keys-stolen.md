---
date: "2026-12-09T17:26:28+09:00"
title: "HashiCorpのGitHub bot 2件が侵害、Vault・Terraformのリリース署名鍵が窃取される"
description: "HashiCorpのGitHub botアカウントが侵害され、Vaultや主要Terraformプロバイダーなど12リポジトリでリリース署名鍵や認証トークンが窃取された。"
tags:
  - Security
references:
  - "https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/"
  - "https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk"
  - "https://www.scworld.com/brief/hashicorp-bot-accounts-compromised-in-credential-theft-incident"
---

## 概要

HashiCorpの2つのGitHub botアカウント「hc-github-team-secure-vault-core」と「hashibot-web」が侵害され、Vault、Packer、developer portal、AWS・Google・Azure向けTerraformプロバイダーなど合計12のリポジトリに悪意あるGitHub Actionsワークフローが展開された。セキュリティ企業Aikidoの調査によると、攻撃者はこれによりリリース署名用の本番・ステージング鍵、Signoreの署名サービス認証情報、Artifactoryトークン、Terraform Registry同期トークン、複数のGitHubトークン、AWSアクセスキーやAzureサービスプリンシパル証明書、developer.hashicorp.com用のVercel APIトークン、HCP VaultのOIDCトークンなど広範な認証情報を窃取したとみられる。IBM傘下のHashiCorpおよびIBMからは、2026年12月7日の報道時点で公式な声明は出されていない。

## 攻撃の経緯と手法

Aikidoの分析では、攻撃は2026年12月5日13時59分(UTC)にVaultリポジトリへ試験的なブランチが push されたことから始まり、その後3時間足らずで残り11のリポジトリへ被害が拡大した。14時21分から18時47分の間には2つ目のbotアカウントが直接のブランチ作成やコード変更を通じて攻撃を深化させ、14時37分には攻撃者が自前のVPS(IPアドレス82.47.0.124)からWebhookの送信先をテストしていたことも確認されている。手口としては、GitHubのシークレットやAWS・Azure・GCP向けOIDCトークンを収集するワークフローの埋め込みに加え、`zz_probe_*_test.go`という名称のGoテストファイルを作成してジョブの環境変数を捕捉したり、ビルドスクリプトを改変して環境情報をWebhookサービスへ送信したりする手法が使われた。さらに、窃取した情報をBase64やHex形式でエンコードし、GitHub側のシークレットマスキング機能を回避した上で公開ジョブログに記録するなど、直接のHTTP POST、トンネル、Webhook、アーティファクト、ログという5つの経路を使い分けて情報を外部に持ち出していたという。

## 利用者への影響と今後のリスク

Aikidoは、デフォルトブランチやリリースブランチ、すでに公開済みのソフトウェアリリース、本番の開発者向けWebサイトには悪意あるコードが混入した形跡はないと説明している。しかし、リリース署名に使われる鍵そのものが窃取されたため、問題は「今後」のリリースに移る。同社は「HashiCorpが鍵のローテーションを確認するまでは、対象プロジェクトの次回リリースこそが危険である」と指摘し、署名鍵が差し替えられるまでは新しいリリースを無条件に信頼すべきではないとの見方を示した。Vault、Packer、各Terraformプロバイダーを利用する組織に対しては、バージョンを固定しコミットのロックファイルを維持すること、Dependabotや`latest`タグによる自動アップグレードを一時停止すること、新しいリリースを複数の経路で検証すること、通常と異なるタイミングのリリースや変更履歴(changelog)が欠落したリリースを警戒すること、といった対策が推奨されている。ソフトウェアサプライチェーンの中核を担うHashiCorpの認証情報が侵害された今回の件は、CI/CDパイプラインにおけるbotアカウント管理やシークレット保護のあり方に改めて警鐘を鳴らす事例となった。
