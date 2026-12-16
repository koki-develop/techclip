# Kubernetes、最新メジャーリリース「v1.38」を公開、Pod無停止リサイズやGPU分割管理が安定版に
Tags: Cloud, OSS

- Kubernetes v1.38: The Lotus of the Heart (2026-12-16)
  https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/
- Kubernetes 1.38 Makes Pod Resource Resizing, GPU Partitioning Stable (2026-12-16)
  https://linuxiac.com/kubernetes-1-38-makes-pod-resource-resizing-gpu-partitioning-stable/
- Kubernetes 1.38 conditional authorization, explained with Cedar (2026-12-16)
  https://thenewstack.io/kubernetes-conditional-authorization-cedar/

Kubernetesの最新メジャーリリースv1.38「The Lotus of the Heart」が公開された。69件の機能強化が盛り込まれ、うち12件がStable(安定版)に昇格。Podのリソース指定をダウンタイムなしで変更できる「インプレースリサイズ」や、GPUをDynamic Resource Allocationで細かく分割管理できる機能が安定版入りしたほか、AWSのCedarを用いた条件付き認可(conditional authorization)がアルファ機能として新たに追加された。Windows向けCPU/メモリ/トポロジーマネージャのベータ化や非推奨APIの削除など、複数の破壊的変更も導入されている。
