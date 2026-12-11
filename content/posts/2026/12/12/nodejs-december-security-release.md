---
date: "2026-12-12T05:21:18+09:00"
title: "Node.js、HTTP/2やTLSに影響する18件の脆弱性を修正する12月セキュリティリリースを公開"
description: "Node.jsプロジェクトが全サポートラインに緊急セキュリティリリースを公開し、HTTP/2のuse-after-freeやTLSクライアント証明書検証の不備などHighレベル4件を含む18件の脆弱性を修正した。"
tags:
  - Programming Languages
  - OSS
references:
  - "https://nodejs.org/en/blog/vulnerability/december-2026-security-releases"
---

## 概要

Node.jsプロジェクトは12月9日、サポート対象の全リリースライン(v22.24.0、v24.24.0、v26.15.0)に向けて緊急セキュリティリリースを公開した。今回の修正対象はHighレベル4件、Mediumレベル13件、Lowレベル1件の合計18件に及び、特にHTTP/2実装のuse-after-freeとTLSクライアント証明書の再ネゴシエーション時の検証不備は、リモートからのサービス停止や認証バイパスにつながる恐れがあるため、該当バージョンを利用する開発者には速やかな更新が推奨される。

## Highレベルの脆弱性

最も深刻度が高いのはHTTP/2の`respondWithFD()`に関するuse-after-free(CVE-2026-143941)で、ファイル読み込み中のストリームをクライアントが`RST_STREAM`でリセットすると、libuvのスレッドプールが解放済みの`uv_fs_t`リクエストを参照してしまい、認証なしのリモート攻撃者がサーバーをクラッシュさせられる。TLSでは、クライアント証明書を再ネゴシエーションで信頼されない証明書に切り替えても`authorized`フラグが`true`のまま残ってしまう不備(CVE-2026-143942)が見つかり、`rejectUnauthorized: false`設定のサーバーでなりすましが可能になる。また、ブラケット形式のIPv6リテラル(`[::1]`など)がホスト名として扱われIP SANでの照合を回避できる問題(CVE-2026-143943)は、過去に修正されたCVE-2026-106072の修正が不完全だったことに起因する。さらにcrypto周りでは、暗号化されたPEM公開鍵に`Proc-Type`/`DEK-Info`ヘッダが含まれる場合にOpenSSLが標準入力からパスフレーズを同期的に読み込もうとし、イベントループ全体をブロックしてしまうDoS(CVE-2026-143948)も修正された。

## 中〜低レベルの脆弱性と対応

Mediumレベルでは、HTTP/2のセッションハングやメモリ上限バイパス、プロキシ認証情報の漏洩、PSKチケットやCRL失効チェック、SNIコンテキストのCA継承といったTLS/mTLS関連の不備など13件が修正された。なおCVE-2026-143946はPermission Model下でのTOCTOU(Time-of-Check to Time-of-Use)レース条件で、v26.x系のみに影響する。Lowレベルの1件(CVE-2026-123873)は、`v8.setHeapSnapshotNearHeapLimit()`が宛先ディレクトリの権限チェックをコールバック登録時にしか行わず、`process.chdir()`後に書き込み先が変わるとPermission Modelの`--allow-fs-write`制限を回避してヒープスナップショットを書き出せてしまう問題で、メモリ上の機密情報が露出するリスクがある。これらに加え、HTTPパーサのllhttp、TLS/暗号化を担うOpenSSL、HTTPクライアントのundici、圧縮ライブラリのzstdといった依存コンポーネントも全リリース系統で更新されている。

開発者には`node@latest`への更新が強く推奨されるほか、全バージョンの利用者は`--allow-fs-write`環境での`process.chdir()`後のファイル操作や`v8.setHeapSnapshotNearHeapLimit()`の利用箇所を再確認する必要がある。TLS/mTLSサーバーを運用する場合は`server.addContext()`でのCA・CRL設定や外部セッションキャッシュの実装、PSKコールバックを複数の`SecureContext`で共有する構成を見直すべきであり、HTTP/2サーバーでは`stream.respondWithFD()`の使用状況と`maxSessionMemory`の設定を点検することが望ましい。
