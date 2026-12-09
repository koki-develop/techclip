# HashiCorpのGitHub botアカウントが侵害、Vault/Terraformのリリース鍵が窃取される
Tags: Security

- HashiCorp GitHub breach exposes keys used to publish software (2026-12-07)
  https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/
- Stolen HashiCorp release keys put Terraform and Vault users at risk (2026-12-07)
  https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk
- HashiCorp bot accounts compromised in credential theft incident (2026-12-07)
  https://www.scworld.com/brief/hashicorp-bot-accounts-compromised-in-credential-theft-incident

HashiCorpの2つのGitHub botアカウント(hc-github-team-secure-vault-core、hashibot-web)が侵害され、Vaultや主要Terraformプロバイダーを含む12のリポジトリに悪意あるGitHub Actionsワークフローが展開された。攻撃者はこれによりリリース署名用の本番・ステージング鍵やArtifactoryトークンなどの認証情報を窃取したとみられ、ソフトウェアサプライチェーンへの影響が懸念されている。
