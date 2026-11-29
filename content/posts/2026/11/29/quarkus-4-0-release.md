---
date: "2026-11-29T18:08:51+09:00"
title: "JavaフレームワークQuarkus 4.0が正式リリース、Vert.x 5移行とHTTP/3対応で次世代へ"
description: "QuarkusがVert.x 5やJackson 3を基盤に採用したメジャーバージョン4.0を公開し、新機能「Quarkus Data」やHTTP/3対応を追加した。"
tags:
  - Programming Languages
references:
  - "https://quarkus.io/blog/quarkus-4-0-released/"
---

## 概要

クラウドネイティブJavaフレームワーク「Quarkus」の開発チームは11月25日、メジャーバージョン4.0を正式にリリースした。約2年間の開発期間を経て、1,295人のコントリビューターが参加した大規模なアップグレードとなっており、公式の移行ガイドも「通常のマイナーリリースより長い」と明記するほど変更範囲が広い。最低動作要件はJava 21に引き上げられ(Java 17のサポートは終了)、Java 25の利用が推奨されている。

## 基盤ライブラリの刷新

4.0最大の変更は、ネットワーク層の基盤をVert.x 5へ移行したことだ。Vert.x 5ではコールバックベースのAPIが廃止され、`Future`を用いた非同期処理に統一されている。これに伴いNetty 4.2へのアップグレードも行われ、適応的メモリアロケーターがデフォルトで有効化された。さらにJackson 3への移行はAPIと既定動作の両面で変更が大きく、移行作業の中でも特に影響が大きい部分とされている。データ層ではHibernate ORM 8.0、Hibernate Reactive 5.1、Hibernate Search 9.0を採用し、CDIも5.0へ更新され`@Reserve`、`@Eager`、`@AutoClose`といった新アノテーションが追加された。Jakarta REST 4への対応により、EntityPartの改善やJSON Patch・JSON Merge Patchのサポートも加わっている。

## 新機能とObservability強化

新機能としては、PanacheとJakarta Dataリポジトリの簡潔さを統合した次世代データアクセス層「Quarkus Data」が導入された。ネットワーク面では新拡張`quarkus-http3`によりQUIC上でのHTTP/3通信に対応し、既存のHTTP/1.1・HTTP/2との自動的な共存が可能になっている。また、プロパティ設定だけで全てのブロッキングエンドポイントをvirtual thread上で実行できるようになり、スレッドモデルの選択肢が広がった。Observability面ではMicrometer Observation APIに対応する`@Observed`アノテーションが追加され、Dev UIには統合Observabilityダッシュボードが組み込まれた。OpenTelemetryによるメトリクスとログ収集も安定版となりデフォルトで有効化されている。セキュリティ分野では、ポスト量子鍵交換への対応や新しいSPIFFE Client拡張、OIDC認証オプションの追加などが行われた。

## 移行時の注意点と今後

既存アプリケーションの移行では、Vert.x APIを直接利用しているコードへの影響が大きく、コールバック廃止に伴う書き換えが必要になる。gRPC拡張もVert.xのgRPCスタックを採用する形で再実装されており、注意が必要だ。また、OpenTelemetryのデフォルトサンプリング率が100%から10%に変更された点も、本番環境で挙動を確認すべきポイントとなる。すぐに4.0へ移行できない場合に向けては、Quarkus 3.40が2027年9月末まで、Quarkus 3.33が2027年3月末まで、それぞれLTSとしてサポートが継続される。開発チームはAI coding agentsとの連携強化やQuarkus Agent MCPの活用を推奨しており、今後はAI統合開発への対応がさらに進む見通しだ。
