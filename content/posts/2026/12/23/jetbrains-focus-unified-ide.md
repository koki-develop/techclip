---
date: "2026-12-23T05:17:35+09:00"
title: "JetBrains、言語別IDE群を統合する新IDE「Focus」を発表、コア機能無料化とAIエージェント標準搭載へ"
description: "JetBrainsが既存IDE製品群を統合する新IDE「JetBrains Focus」を発表し、基本機能の無料化とAIエージェント統合機能「JetBrains Air」の標準搭載、AIエージェント向けコード解析ツール「IDE CLI」を打ち出した。"
tags:
  - OSS
  - Programming Languages
references:
  - "https://www.publickey1.jp/blog/26/jetbrainsidejetbrains_focusai.html"
  - "https://thenewstack.io/jetbrains-agentic-sdlc-announcement/"
---

## 概要

JetBrainsは、26年にわたるIDE開発の蓄積を踏まえ、IntelliJ IDEA、PyCharm、PhpStorm、RubyMineなどプログラミング言語ごとに分かれていた既存IDE製品群を統合する新世代IDE「JetBrains Focus」を発表した。基本レベルの機能、具体的にはエディタとバージョン管理機能を無料で提供し、特定の言語に限らずすべてのプログラミング言語に対応する。あわせてAIエージェント統合機能「JetBrains Air」を標準搭載するほか、AIエージェント向けのコマンドラインツール「IDE CLI」も新たに発表された。

## JetBrains AirとIDE CLIが示す開発思想の転換

JetBrains Airは、Claude、Codex、JetBrains AI自身の技術など複数のAIエージェントを活用した開発フロー構築を支援する、Focusの基本機能に含まれる機能である。一方のIDE CLIは、型情報・参照関係・依存関係といった決定論的なコード解析結果をAIエージェントに提供するコマンドラインツールで、任意のAIエージェントやエディタから呼び出せるよう設計されている。この背景には、AIエージェントがコードの大部分を生成するようになり、ビルドや設計、テストのオーケストレーション、バグ調査といった作業がエディタのウィンドウの外で行われることが増えているという認識がある。JetBrainsの製品チームは「多くの人がIDEとして思い描いているものはなくなりつつある」と述べており、Focusは人間とAIエージェントの双方に等しく対応することを目指して設計されているという。

## 既存製品との互換性と今後の展開

JetBrainsは、既存プロジェクトやプラグイン、ライセンスとの完全な互換性を維持しながら段階的に移行を進める方針を示している。コード解析、デバッガー、プロファイラーといった高度な機能はプラグインとして提供される予定だ。IntelliJ IDEA、PyCharm、GoLandなど既存のIDE製品については、AIをソフトウェア開発ライフサイクル(SDLC)に関与させたくない開発者向けに当面維持されるとしており、既存ユーザーがすぐに影響を受けることはない。JetBrainsは来年からIDE開発の取り組みを全面的にFocusへシフトしていく計画で、EAP(早期アクセスプログラム)は2027年初頭に開始される予定である。
