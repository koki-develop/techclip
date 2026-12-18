---
date: "2026-12-19T05:17:26+09:00"
title: "TypeScript 7.1がリリース、ネイティブコンパイラでビルド最大2.2倍高速化"
description: "MicrosoftはTypeScript 7.1を正式リリースし、ネイティブ移植コンパイラによる高速化とメモリ削減に加え、Vue/Svelteなど独自形式に対応するcontent mapperや新APIを追加した。"
tags:
  - Programming Languages
references:
  - "https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/"
  - "https://gihyo.jp/article/2026/12/typescript-7-1"
---

## 概要

Microsoftは12月17日、TypeScript 7.1を正式リリースした。今年7月に公開されたネイティブ移植版のTypeScript 7.0から約5か月ぶりのマイナーアップデートとなる今回は、ベータ版・リリース候補版を経て、さらなる高速化とメモリ使用量の削減を中心に据えた内容となっている。あわせて、Vue・Svelte・Astroなど独自形式のファイルを扱うためのcontent mapperや、用途別に分割された新しいモジュール式APIも追加された。

## パフォーマンスの改善

TypeScript 7.0でGo言語によるネイティブコンパイラへの移植が行われ、JavaScript版のTypeScript 6系と比べて約10倍の高速化が実現していたが、7.1ではそこからさらなる上積みがあった。Microsoftによれば、実プロジェクトでのビルド時間は17〜54%短縮され、メモリ消費量は27〜49%削減されたといい、「多くのプロジェクトでは、約25%速く、メモリ使用量も約25%少なくなる」としている。具体例として、mui-docsでは7.0比で2.2倍の高速化とメモリ使用量49.2%減、sentryでは1.4倍の高速化と27.7%減、VS Code自体のビルドでも1.3倍の高速化と26.6%減を記録したとされ、プロジェクトの規模や構成によって改善幅に差が出ている。

## 新機能とAPIの変更

言語機能としては、アンビエントモジュール宣言でのインポート属性に対応し、JSON・テキスト・CSS・バイナリなどのインポート時にメタデータを明示的に指定できるようになった。また、WebAssemblyモジュールなどを見据えたソースフェーズインポート(`import source`)にも対応したほか、`Math.sumPrecise()`や`JSON.rawJSON()`、`Uint8Array`の変換ユーティリティなど複数の新標準ライブラリメソッドを含む`--target es2026`が安定版として利用可能になった。ツール面では、Vue・Astro・Svelte・Ember・MDXといった単一ファイルコンポーネント形式を仮想的なコードに変換し、ソース位置を保ったままエラー報告や補完を可能にするcontent mapperの仕組みが新設された。ただし、content mapperの実行にはコマンドラインでは`--runExternalCode`フラグが、VS Codeではワークスペースの信頼設定とcontent mapperの実行許可がそれぞれ必要になるなど、セキュリティ面の配慮もなされている。さらに、`typescript/sync`・`typescript/async`・`typescript/fs`・`typescript/ast`という用途別のモジュール式APIエントリーポイントが追加され、プロジェクトの状態を保持して再コンパイルを省くスナップショット機能も利用できるようになった。なお、条件型における分配的型パラメータの挙動がより厳格化されており、従来の緩い分配に依存していたコードは修正が必要になる場合がある。

## 今後の展望

Microsoftは次期バージョンのTypeScript 7.2でも、引き続きビルド速度とメモリ効率の改善を優先課題とする方針を示している。実験的に提供されたWebAssemblyサポートにより、ブラウザやVS Code for the Web上でのTypeScript実行も可能になっており、今後はネイティブ化による恩恵をエディタ環境やWeb上の開発体験にも広げていく流れが続きそうだ。
