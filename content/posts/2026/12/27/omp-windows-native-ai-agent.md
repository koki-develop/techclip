---
date: "2026-12-27T17:19:16+09:00"
title: "WSL不要のRust製AIコーディングエージェント「omp」公開、LSP/DAP搭載で60以上のAIプロバイダーに対応"
description: "Stencil Labsが無料でオープンソースのAIコーディングエージェント「omp」を公開し、WSLなしでWindowsにネイティブ対応しつつIDE相当の解析・デバッグ機能を備えた。"
tags:
  - OSS
  - AI
references:
  - "https://gigazine.net/news/20261221-omp/"
---

## 概要

Stencil Labs, Inc.は、無料でオープンソースのAIコーディングエージェント「omp」を公開した。MIT Licenseのもとで商用利用を含め完全無料で提供され、約8万行のRustで書かれたコアを中心に構成されている。最大の特徴は、macOS・Linuxに加えてWindowsのx64・arm64環境でもネイティブに動作する点で、WSL（Windows Subsystem for Linux）を導入しなくてもWindows上で直接実行できる。ripgrepなどの検索ツールや独自実装のBash 5.3エンジンを統合しており、外部シェルに依存せずに検索やシェル処理を完結させられる。ompはMario Zechner氏が開発した「Pi」から派生したツールで、Piのスリムな構成とは対照的に機能を広く積み上げつつも、OpenCodeより動作が良く開発も活発だと評価されている。

## IDE相当の解析・デバッグ機能

ompはLSP（Language Server Protocol）の14種類の操作に対応し、DAP（Debug Adapter Protocol）経由では28種類の操作をサポートする。lldb-dap、dlv、debugpyといった主要言語のデバッガーに接続でき、単なるコード生成にとどまらずIDEに近い解析・デバッグ体験を提供する。コード検索には50以上の言語文法に対応したTree-sitterによるAST検索を採用しており、構文構造を踏まえた正確な検索・編集が可能だ。編集面では独自の「Hashline」方式を採用し、Grok 4 Fast基準で出力トークンを従来比61%削減したとしている。また`ast_edit`機能では置換内容を事前にプレビュー確認してから適用できるため、意図しない変更を防ぎやすい。

## 連携機能とエコシステム

ompはサブエージェント機能を備え、複数のAIを並列に動作させるワークフローに対応する。さらにZedなどのエディタとはACP（Agent Client Protocol）を介して連携できる。AIプロバイダーについては60以上に対応しており、Ollamaのようなローカル実行環境やノーコードでの接続もサポートする。インストールはPowerShellから`irm https://omp.sh/install.ps1 | iex`を実行するだけで完了し、ソースコードはGitHubリポジトリ（can1357/oh-my-pi）で公開されている。

## 評価と今後

Hacker Newsでの反応では、「OpenCodeの代わりに試したところ、モデル設定以外の調整なしで簡単に使い始められた」と使い勝手の良さを評価する声が上がっている一方で、独自のHashline編集方式の信頼性や、搭載機能の多さゆえの複雑さを懸念する意見も出ている。WSL不要でWindowsにネイティブ対応し、IDE相当の解析・デバッグ機能を無料のオープンソースで提供する点は、既存のAIコーディングエージェントとの差別化要因となりそうだ。活発な開発が続いていることから、今後の機能拡充や安定性の向上にも注目したい。
