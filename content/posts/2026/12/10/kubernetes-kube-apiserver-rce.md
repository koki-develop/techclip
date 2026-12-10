---
date: "2026-12-10T17:28:07+09:00"
title: "Kubernetesに2件の高深刻度脆弱性、kube-apiserverのRCEとサービスアカウントトークン窃取に注意"
description: "Kubernetes Security Response CommitteeがCRD処理のデータレースに起因するRCEと、owner referencesを悪用したトークン窃取という2件の脆弱性を公開し、早急なアップグレードを呼びかけている。"
tags:
  - Security
  - Cloud
references:
  - "https://www.openwall.com/lists/oss-security/2026/12/08/19"
  - "https://cybersecuritynews.com/two-kubernetes-vulnerabilities/"
  - "https://discuss.kubernetes.io/t/security-advisory-cve-2026-126533-crafted-owner-references-can-disclose-the-garbage-collectors-service-account-token/35805"
---

## 概要

Kubernetes Security Response Committeeは12月8日、kube-apiserverおよびkube-controller-managerに影響する2件の脆弱性、CVE-2026-124275（CVSS 8.0）とCVE-2026-126533（CVSS 8.8）を公開した。いずれもOpenAIが発見し、Chris Ayoubが報告したもので、現時点で実際の悪用報告はないものの、認証済みユーザーによる権限昇格やクラスタ内シークレットの窃取につながる深刻な内容であり、v1.37.4、v1.36.8、v1.35.12への早急なアップグレードが推奨されている。影響を受けるバージョンは両脆弱性ともv1.37.0〜1.37.3、v1.36.0〜1.36.7、v1.35.11以前と共通しており、`k8s.io/client-go`を利用するクライアント側も同様に対応バージョンへの更新が必要となる。

## CVE-2026-124275: CRDのJSONPath処理に起因するRCE

CVE-2026-124275は、CustomResourceDefinition（CRD）の`additionalPrinterColumns[].jsonPath`でrangeキーワードを含むJSONPath構文を解析する際に、解析済みJSONPathを複数のgoroutineで共有する`k8s.io/client-go/util/jsonpath`コンポーネントでデータレースが発生する脆弱性だ。CRDの作成・更新権限とそのカスタムリソースの読み取り権限を持つ認証済みユーザーが、この競合状態を悪用することでkube-apiserverプロセスとして任意のコードを実行できる可能性がある。コード実行が成立するかどうかはAPIサーバーの特定のビルドやプロセッサアーキテクチャに依存するが、影響を受けるビルドではいずれの場合もクラッシュが発生しAPIアクセスが中断されるとされる。パッチ適用までの緊急対応としては、ValidatingAdmissionPolicyによりrangeキーワードを含むCRD更新を拒否する、あるいは既存のCRDに該当パターンがないかを`kubectl get crd`で事前に確認することが推奨されている。

## CVE-2026-126533: owner referencesを悪用したトークン窃取

もう一方のCVE-2026-126533は、ガベージコレクタがowner referenceの参照名を検証する際の不備に起因する。owner referenceの名前に「/」「%」「.」「..」などを含む不正な値を設定すると、ガベージコレクタが`pods/proxy`、`services/proxy`、`nodes/proxy`といったプロキシサブリソースへ誘導され、その過程でガベージコレクタ自身のサービスアカウントトークンが外部に露出してしまう。攻撃にはリソースの作成権限と、ガベージコレクションが有効な環境であること、`--use-service-account-credentials=true`で動作していること（kubeadmの標準構成はこれに該当）が前提となる。窃取されたトークンはシークレットの読み取りに限らず、namespaceを超えたリソースの修正・削除も可能になるため、影響範囲は広い。検出のためには監査ログでgeneric-garbage-collectorによる「proxy」サブリソースへのアクセスや、owner reference名に「/」「%」を含む異常なリクエストを監視することが有効とされている。

## 対応と今後の展望

両脆弱性とも、CRDやガベージコレクションといったKubernetesクラスタ運用の基盤部分に関わるため、修正版へのアップグレードが最も確実な対策となる。アップグレードが即座に行えない組織に対しては、ValidatingAdmissionPolicyによる入場制御や監査ログの強化といった一時的な緩和策が示されており、CRD修正権限を持つユーザーの棚卸しや、不審なowner reference名を拒否するポリシーのテスト導入が推奨されている。クラスタ管理者は自組織のKubernetesバージョンと`client-go`の利用状況を確認し、優先度を上げてパッチ適用を進める必要がある。
