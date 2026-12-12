---
date: "2026-12-12T17:24:44+09:00"
title: "Go 1.27.5/1.26.12がセキュリティリリース、net/httpなど6件のCVEを修正"
description: "Go言語の1.27.5および1.26.12がリリースされ、net/http、encoding/json、mime/multipartなど標準ライブラリに存在した6件のCVEを修正した。"
tags:
  - Programming Languages
  - Security
references:
  - "https://github.com/golang/go/issues?q=milestone%3AGo1.27.5+label%3ACherryPickApproved"
  - "https://groups.google.com/g/golang-announce/c/m-SiZ8ZdQyI"
---

## 概要

Go言語の開発チームは12月8日、マイナーリリースとなるGo 1.27.5およびGo 1.26.12を公開した。今回は標準ライブラリに存在した6件のセキュリティ脆弱性(CVE-2026-97044、CVE-2026-97047、CVE-2026-97048、CVE-2026-97049、CVE-2026-97050、CVE-2026-97053)を修正する、セキュリティ専用のリリースとなっている。影響範囲はnet/http、net/http/httputil、encoding/json、mime/multipartなど、Webアプリケーションやプロキシで広く使われるパッケージに及ぶ。

## 修正された脆弱性の詳細

最も注目されるのはCVE-2026-97053で、net/httpクライアントがHTTPSプロキシ経由で暗号化されていないHTTP要求を送信する際、プロキシへの暗号化接続がターゲットホストのアドレスの下に誤ってキャッシュされてしまう問題だった。この結果、後続のHTTPS通信がプロキシから観測され得る状態になっていた。発見者はSEAL・CertiKのDickson Wu氏。

CPU消費を狙ったDoS系の脆弱性も複数修正されている。CVE-2026-97044は、Unicodeホスト名をASCIIに変換する際にDNSラベルの最大長を制限していなかったため、長い無効なホスト名の処理で過剰なCPUを消費する不具合。CVE-2026-97047はhttputil.ReverseProxyが、バックエンドから返される大量のトレーラーを非効率に処理してしまい、CPU枯渇型のDoSを招く可能性があった。

メモリ関連の脆弱性としては、CVE-2026-97050がencoding/jsonのレガシーなエラーセマンティクスを有効にした場合、悪意ある入力によって大量のエラーオブジェクトが構築され、入力サイズに不釈合なCPU・メモリを消費する問題。CVE-2026-97049はmime/multipartで、フィールド名が短くヘッダ自体が長い場合、ヘッダ全体がメモリに保持される一方、パース制限には実際のフィールドデータ分しか計上されないという不整合があった。CVE-2026-97048は、net/http・net/http/httputil・mime/multipartにまたがる問題で、RFC 2231形式の継続パラメータを多数含む不正なContent-TypeまたはContent-Dispositionヘッダがパース時に過剰なメモリ割り当てを引き起こしていた。

## 対応と影響

これら6件のうち、CVE-2026-97050とCVE-2026-97048はAnthropicとAda Logicsが報告しており、残りはSEAL・CertiK、KC1zs4、Tencent KeenSecurityLab、Thinnawarth Mathurosといった複数の個人・組織からの報告に基づく。いずれもリモートから到達可能なDoSないし情報漏えいのリスクがあり、特にnet/httpとhttputil.ReverseProxyはリバースプロキシやAPIゲートウェイなど本番環境で広く使われているため、影響範囲は小さくない。

Go 1.27.5/1.26.12は通常のGoコマンドでのアップグレード、または公式ダウンロードページから入手できる。標準ライブラリの脆弱性はアプリケーション側のコード変更なしにGo本体の更新のみで修正されるため、該当パッケージを利用するプロジェクトは速やかなアップデートが推奨される。
