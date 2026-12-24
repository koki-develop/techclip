# 公式Milvus Python SDK「pymilvus」がPyPIで乗っ取られ、認証情報窃取コードが混入
Tags: OSS, Security, AI

- pymilvus Compromised: PyPI 3.0.6 Credential Stealer (2026-12-22)
  https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer
- Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials (2026-12-22)
  https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html
- That's Awkward - Official Milvus SDK on PyPI Hijacked, delivers a Credential Stealer that doesn't actually work (2026-12-22)
  https://research.jfrog.com/post/pymilvus-pypi-compromise/

月間330万ダウンロードを誇るベクトルデータベースMilvusの公式Python SDK「pymilvus」のリリースパイプラインが乗っ取られる事件が発生した。CIボットアカウント「sre-ci-robot」が侵害され、レビューを経ずにクラウドやAIコーディングツールの認証情報を狙う窃取コードを含むバージョン3.0.6がPyPIに公開された。実装のバグにより実際のデータ窃取は発生しなかったとみられるが、約30分間公開された後、翌日に修正版3.0.7がリリースされた。
