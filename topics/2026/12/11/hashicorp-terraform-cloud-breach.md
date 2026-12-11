# HashiCorp、クラウド版Terraform(HCP Terraform)への不正アクセスを確認しサービスを一時停止
Tags: Cloud, Security

- HashiCorp confirms Terraform cloud breach, suspends services (2026-12-09)
  https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/
- HashiCorp has identified unauthorized access within the HCP Terraform environment (2026-12-09)
  https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W
- HCSEC-2026-64 - Security Update Regarding HashiCorp CI Systems (2026-12-09)
  https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844

HashiCorpは、12月5日に発覚したGitHub botアカウント経由のCIシステム侵害事案の調査を進める中で、クラウド版の「HCP Terraform」(旧Terraform Cloud)環境内でも不正アクセスを確認した。同社はHCP TerraformとHCP Waypointのサービスを一時停止し対応にあたっている。セルフホスト型のVaultやTerraform本体などの製品自体は影響を受けていないとしているが、顧客にはTerraform依存関係のロックファイル固定や自動アップグレードの一時停止を推奨している。
