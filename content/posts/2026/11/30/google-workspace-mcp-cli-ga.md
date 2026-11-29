---
date: "2026-11-30T08:07:22+09:00"
title: "Google、Workspace向けMCPサーバーとCLIを正式リリース、2027年2月にはAPI直接アクセスを制限へ"
description: "GoogleがGmailやDriveなど8サービスに対応する「Google Workspace MCPサーバー」と公式CLI「gwscli」を正式リリースし、2027年2月からAIエージェントによるREST API直接呼び出しを制限する方針を発表した。"
tags:
  - OSS
  - AI
references:
  - "https://www.publickey1.jp/blog/26/google_workspace_mcpgoogle_workspace_cli.html"
  - "https://gigazine.net/news/20261127-google-workspace-ai-tools-mcp/"
---

## 概要

Googleは2026年11月24日、AIエージェント向けの新しいインターフェースとして「Google Workspace MCPサーバー」と公式CLI「gwscli」の正式版をリリースした。対応するのはGmail、Google Drive、Docs、Sheets、Slides、Calendar、Chat、Tasksの8サービスで、Google Keepも近日対応予定とされている。これに合わせてGoogleは、AIエージェントによるWorkspace REST APIへの直接呼び出しを2027年2月1日以降制限し、MCPサーバーまたはCLI経由のアクセスに一本化する方針を明らかにした。背景には、AIエージェントが自律的にタスクを実行する過程でユーザーの意図しない操作や機密情報の外部送信を引き起こすリスクがあり、従来のAPIアクセス権限管理だけでは安全性を確保しきれないという問題意識がある。

## MCPサーバーとCLIの機能

Google Workspace MCPサーバーはGoogleが提供するマネージドサービスで、AIエージェントはローカル環境からコマンドライン経由で接続できる。Enterpriseプランや課金設定を必要とせず1クリックで利用を始められる「Personal Modeセットアップ」を備え、無料ティアでは製品ごとに1日5,000リクエストまで利用可能だ。セキュリティ面では、メール送信や共有操作などの重要なアクションに対してHITL(Human in the Loop)による確認を挟む仕組みを搭載し、ユーザー確認・監査ログ・管理者向けの管理機能をデフォルトで備える設計になっている。従来のRESTful APIを直接呼び出す方式と比べてトークン効率も改善されているという。

## アクセス制限の狙いと移行への影響

2027年2月1日以降は、AIエージェントによるWorkspace REST APIの利用上限が、有料プランであっても無料プランと同水準に制限される。Googleはこの制限と並行して、開発者にMCPサーバーまたはCLIの使用を求めることで、管理者が重要な操作の実行前にユーザーの明示的な承認を要求できる仕組みを導入し、「最終判断を人間が下せる」体制を整える狙いだとしている。なお当初はGmail向けMCPサーバーでのメール送信などの機能がGoogleパートナーに限定されていたが、ドキュメント更新により一般提供の対象に加わったことで、利用できる開発者の範囲が広がった。既存のREST API連携を前提にAIエージェントを開発している企業や開発者にとっては、今回の正式リリースを機にMCPサーバーやCLIへの移行を検討する時期に入ったといえる。
