---
date: "2027-01-01T05:17:02+09:00"
title: "FastAPIがMCPサーバーをネイティブ統合、app.mcp()でAPI関数をそのままAIツール化"
description: "Python製WebフレームワークFastAPIの0.169.0がリリースされ、app.mcp()とFastMCPによるMCP(Model Context Protocol)サーバーの組み込みサポートが追加された。"
tags:
  - OSS
  - Programming Languages
references:
  - "https://github.com/fastapi/fastapi/releases/tag/0.169.0"
---

## 概要

Python製Webフレームワーク**FastAPI**の新バージョン0.169.0が12月27日にリリースされ、**MCP(Model Context Protocol)**サーバーを組み込みでサポートする`app.mcp()`が追加された。作者のSebastián Ramírez(tiangolo)氏によるPR #17036で実装されたもので、内部的には`fastmcp-slim`パッケージ(バージョン4.2.11以上)をラップしている。`mcp`エクストラを付けて`uv add "fastapi[standard,mcp]"`のようにインストールすることで利用できる。既存のPython関数に`@mcp.tool`デコレータを付けるだけでAIエージェント向けのツールとして公開でき、関数のdocstringと型アノテーションからFastMCPが自動的にツールの説明と引数情報を生成する点が特徴だ。

## 技術的な詳細

基本的な使い方は、`FastAPI()`インスタンスから`mcp = app.mcp()`でFastMCPサーバーを作成し、デフォルトでは`/mcp`パスにStreamable HTTPトランスポートとしてマウントされる。パスは`app.mcp("/assistant")`のように引数で変更可能だ。接続確認には`fastmcp` CLIが使え、`fastmcp list http://127.0.0.1:8000/mcp`でツール一覧を、`fastmcp call ... get_stock item=plumbus`で実際の呼び出しを試せる。

注目すべきは、依存関係の少ない単純な関数であれば`@app.get()`と`@mcp.tool`を同じ関数に重ねて付けることができ、1つの実装をREST APIのパスオペレーションとMCPツールの両方として公開できる点だ。一方でFastAPIの`Depends()`による依存性注入は、認証用のものも含めてMCPツール側には自動的には適用されない。これはFastAPIのグローバル依存関係で保護されたエンドポイントであっても、対応するMCPツールは無防備なまま外部に開かれてしまう可能性があることを意味する。公式ドキュメントはこの点を明示的な警告として記載しており、MCPサーバーを保護するには`app.mcp(auth=...)`でFastMCPの認証プロバイダを渡すか、FastMCP独自の依存性注入である`MCPDepends`(`fastmcp.dependencies`からインポート)をFastAPIの`Depends()`と同じ`Annotated`型の中で併用する必要があるとしている。

## 背景と今後

MCPはAIアシスタントがツールを発見・利用するためのプロトコルで、既にSSE(Server-Sent Events)のドキュメントからMCPへの言及が整理されるなど、FastAPI全体としてAIエージェント連携を見据えた整備が進んでいる。本番環境へのデプロイ時には環境変数`FASTAPI_PUBLIC_URL`にアプリの公開URLを設定することで、FastMCPがそのホスト宛てのリクエストを受け付けられるようになる。なお、FastAPI Cloudにデプロイする場合はこの変数は自動的に設定される。Windows上のフリースレッドビルド(Python 3.15t)では、MCPが依存する`pywin32`に対応するホイールが提供されていないため、CIでは当該環境のみMCPを除いたテストグループに切り替える対応も行われている。既存のPython API関数へ追加実装なしにAIツール化の道を開く今回の変更は、FastAPIを使う多くのサービスにとってAIエージェント統合のハードルを一段と下げるものになりそうだ。
