# Kubernetes、v1.38でAPIサーバーのメモリ割り当てを削減しPod更新の書き込みスループットを2.7倍に改善
Tags: Cloud

- Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations (2026-12-29)
  https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/

Kubernetes 1.38において、SIG API MachineryとSIG Scalabilityがメモリ割り当てを削減する最適化を行い、Pod更新時の健全な書き込み上限を秒間1,800クエリから4,800クエリへと2.7倍に引き上げた。あわせて秒間1,000クエリ処理時のCPU使用量を54%削減し、大規模クラスターでのAPIサーバー性能を大幅に改善した。
