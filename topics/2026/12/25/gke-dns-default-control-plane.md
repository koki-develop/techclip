# GKE 1.38以降、新規クラスタでDNSベースのコントロールプレーンアクセスがデフォルト化、IPベースは無効に
Tags: Cloud

- GKE release notes: DNS-based control plane access enabled by default for new clusters (2026-12-22)
  https://docs.cloud.google.com/kubernetes-engine/docs/release-notes

Google Kubernetes Engine(GKE)のバージョン1.38以降では、IPエンドポイント関連のフラグを指定せずに新規クラスタを作成すると、DNSベースのコントロールプレーンアクセスがデフォルトで有効化され、従来のIPベースのアクセスは無効化されるようになった。既存クラスタには影響しないが、Terraformでクラスタを管理しているユーザーは互換性のためterraform-provider-google 8.13.0以降への更新が必要となる。
