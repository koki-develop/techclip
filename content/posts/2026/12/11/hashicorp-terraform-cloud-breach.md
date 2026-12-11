---
date: "2026-12-11T17:25:56+09:00"
title: "HashiCorpのCIシステム侵害がHCP Terraformにも波及、クラウドサービスを一時停止"
description: "HashiCorpはCIシステムへの侵害調査の過程でHCP Terraform環境への不正アクセスを確認し、同サービスとHCP Waypointを一時停止した。"
tags:
  - Cloud
  - Security
references:
  - "https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/"
  - "https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W"
  - "https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844"
---

## 概要

HashiCorpは12月5日、自社のCI(継続的インテグレーション)システムにおいて不正な活動を検知したと発表した。同社はその後の調査を通じて、クラウド版の「HCP Terraform」(旧Terraform Cloud)環境内でも不正アクセスが発生していたことを確認し、12月9日午前8時13分(現地時間)、HCP TerraformとHCP Waypointのサービスを一時停止する対応に踏み切った。侵害の発端はGitHubのbotアカウントを経由したCIシステムへの侵入とされており、クラウドサービスへの影響はこの初期侵害の調査過程で判明したものである。

## 影響範囲と調査結果

HashiCorpが12月9日公開の最新のセキュリティ公告(HCSEC-2026-64)によると、影響を受けたのはHCP Terraform環境とCI/CDインフラ、ソフトウェア署名プロセスに限られる。一方、Vault、Terraform本体、Packer、Boundary、Consul、Nomadといったセルフホスト型・オンプレミス製品や、releases.hashicorp.comで公開済みの製品バイナリ、HashiCorp管理のTerraformプロバイダおよびVaultプラグインには侵害の痕跡は確認されていない。なお、サードパーティ製プロバイダはHashiCorpのCI・署名プロセスを利用していないため今回の調査対象外とされている。同社は署名鍵「Signore1」についても調査を行い、鍵自体が侵害された証拠は見つからなかったとしている。コミット、マージ、GitHub Actionsのログを精査した結果、不正な署名活動も確認されず、「公開済みのコミュニティ版・エンタープライズ版のリリースは侵害されていない」と結論付けた。調査では侵害に関連する侵害指標(IoC)として、複数のIPアドレス(154.192.25.245、32.197.127.15、84.75.40.249)とドメイン(euploading.com、app.lhr.life)も公表されている。

## 対応状況と顧客への推奨事項

HashiCorpはHCP TerraformおよびHCP Waypointの一時停止により不正アクセスの活動を封じ込めたとしており、サービス復旧については今後継続的に状況を更新するとともに、データへの影響が確認された顧客には個別に連絡するとしている。顧客に対しては、活動ログの不審な挙動の確認、Terraformのロックファイルによる依存関係の固定、公式のTerraform Registryからのプロバイダ利用、調査が完了するまでの自動アップグレードの一時停止を推奨している。侵害の発覚からセキュリティ公告の初版公開(12月7日)、そして今回のHCP Terraformに関する更新(12月8~9日)まで、HashiCorpは段階的に情報を開示してきた形だ。

## 今後の見通し

今回の事案は、GitHubのbotアカウントという比較的目立たない経路からCIシステムに侵入され、そこからクラウドサービスの運用基盤にまで影響が及んだ点が特徴的である。HashiCorpの製品自体や公開リリースの完全性は保たれていると説明されているものの、HCP Terraformを利用する企業にとっては、インフラのコード管理を担う中核サービスの停止は業務への影響が大きい。サービスの全面復旧とともに、不正アクセスによる顧客データへの実際の影響範囲が今後明らかになるかが注目される。
