# KubernetesのAPIサーバーに重大なRCE脆弱性、CVSS8.8で修正版公開
Tags: Security, Cloud

- [kubernetes] CVE-2026-124275: kube-apiserver remote code execution via data race (2026-12-08)
  https://www.openwall.com/lists/oss-security/2026/12/08/19
- Two Kubernetes Vulnerabilities Could Let Attackers Execute Code and Steal Cluster Secrets (2026-12-09)
  https://cybersecuritynews.com/two-kubernetes-vulnerabilities/
- [Security Advisory] CVE-2026-126533: crafted owner references can disclose the garbage collector's service account token (2026-12-08)
  https://discuss.kubernetes.io/t/security-advisory-cve-2026-126533-crafted-owner-references-can-disclose-the-garbage-collectors-service-account-token/35805

Kubernetes Security Response Committeeが2件の脆弱性を公開した。CVE-2026-124275はCRDのJSONPath処理に起因するkube-apiserverのデータレースによる遠隔コード実行(CVSS8.0)、CVE-2026-126533は所有者参照(owner references)を悪用してガベージコレクタのサービスアカウントトークンを窃取できる脆弱性(CVSS8.8)。現時点で悪用報告はないが、v1.35.12/v1.36.8/v1.37.4への早急なアップグレードが推奨されている。
