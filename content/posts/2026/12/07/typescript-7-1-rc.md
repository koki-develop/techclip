---
date: "2026-12-07T17:25:37+09:00"
title: "TypeScript 7.1のRCが公開、Go移植の最適化で最大2.2倍の高速化とメモリ使用量半減を実現"
description: "MicrosoftがTypeScript 7.1のリリース候補を公開し、Goベースのネイティブコンパイラの最適化によってビルド速度とメモリ効率を大幅に改善した。"
tags:
  - Programming Languages
references:
  - "https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/"
---

## 概要

Microsoftは12月4日、TypeScript 7.1のリリース候補(RC)を公開した。`npm install -D typescript@rc` で試すことができ、大きな問題が見つからなければ2週間程度で正式版がリリースされる見込みだ。TypeScript 7系ではコンパイラをGoに移植したネイティブ実装への移行が進められており、今回のRCはそのパフォーマンス面での成果を強く打ち出す内容となっている。90近い最適化が盛り込まれ、ユニオン型の構築処理や言語サーバー(LSP)の応答性が特に改善された。

## パフォーマンス改善の詳細

公開されたベンチマークでは、実際のオープンソースプロジェクトを用いた計測結果が示されている。Blueskyのコードベースでは1.2倍の高速化とメモリ使用量28.0%削減、MUIのドキュメントサイトでは2.2倍の高速化とメモリ使用量49.2%削減、VS Codeでは1.3倍の高速化とメモリ使用量26.6%削減を記録したという。プロジェクトの型構造によって効果の大きさは異なるものの、いずれも大規模な実コードベースで無視できない改善が得られている点が特徴だ。

## 新機能とAPI拡張

性能面以外にも複数の新機能が追加された。環境固有のインポートに型情報を付与する「Import Attributes in Ambient Modules」、WebAssemblyモジュールを事前解析段階で取得できる「Source Phase Imports」構文(`import source ... from './thing.wasm'`)、そして新しい安定ターゲットとなる `--target es2026` では `Math.sumPrecise()` や `Iterator.concat()`、`Map`/`WeakMap` の `getOrInsert()` など最新のECMAScript機能がサポートされる。またコンパイラ自体を細分化した新API体系(`typescript/sync`、`typescript/async`、`typescript/fs`、`typescript/ast`)が導入され、`using` 構文を使った簡潔な記述でプログラムを扱えるようになった。VueやAstro、Svelteのような単一ファイルコンポーネント形式に対応する「Content Mappers」も追加されている。

## WebAssemblyサポートと今後の展望

今回のRCで特筆されるのが、新パッケージ `@typescript/typescript-wasip1-wasm` によるWebAssembly環境での実験的サポートだ。これによりブラウザやVS Code for Webなど、従来はNode.js実行環境を前提としていた場面でもTypeScriptコンパイラを動作させられる可能性が広がる。一方で、条件型の分布処理における型チェックがより厳密になり、これまで許容されていた一部のコードがエラーになる挙動変更も含まれているため、既存プロジェクトでのアップグレード時には注意が必要だ。正式版のリリース後は、次期バージョンとなるTypeScript 7.2の開発フェーズに移る予定とされている。
