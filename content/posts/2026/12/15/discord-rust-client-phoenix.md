---
date: "2026-12-15T17:27:17+09:00"
title: "DiscordがElectron/React Nativeを全廃、Rust製新クライアント「Phoenix」をNitro会員向けに先行提供"
description: "DiscordがElectronとReact Nativeを廃止しRustでゼロから再構築した新クライアント「Phoenix」の早期アクセスをNitro加入者向けに開始し、メモリ使用量を大幅に削減した。"
tags:
  - Other
references:
  - "https://arstechnica.com/gadgets/2026/12/discord-is-ditching-electron-for-a-new-rust-based-client/"
  - "https://www.macrumors.com/2026/12/10/discord-rebuilt-app/"
  - "https://www.tomshardware.com/software/applications/discord-rebuilt-using-rust-to-reduce-impact-on-pc-resources-and-gaming-performance-early-access-program-up-to-10x-less-resource-intensive-using-less-ram-and-cpu"
---

## 概要

Discordは12月10日、長年利用してきたElectron（PC版）およびReact Native（モバイル版）ベースのクライアントを廃止し、ゼロから再構築したRust製新クライアント「Phoenix」の早期アクセスをNitro加入者向けに開始した。設定メニューから有効化でき、起動速度の向上とメモリ・CPU使用量の大幅な削減を謳っている。フォーラムに寄せられたユーザー報告では、Mac版でメモリ使用量が840MBから240MBへと大きく減少したとの声があり、バージョン番号も2.0.xxxx系に更新された。早期アクセスはまずNitro加入者から段階的に展開され、フィードバックとバグ報告を踏まえて対象を拡大していく計画だ。

## 技術的背景

DiscordのCTOであるStanislav Vishnevskiyによると、同社はインフラや音声技術の一部についてすでに2018年からRustを採用してきた経緯があり、今回の「Phoenix」はこれをUI層にまで拡張したものとなる。注目すべきは採用したUIフレームワークで、多くの観測者が予想していたTauriではなく、コードエディタ「Zed」の開発チームによるGPU加速UIフレームワーク「GPUI」を採用した点だ。TauriがOSのWebViewを介してブラウザエンジンに依存するのに対し、GPUIはブラウザを完全に排除したネイティブ描画を実現しており、これがElectron比での大幅な軽量化につながっているとみられる。モバイル版についてもReact Nativeを廃止し、ネイティブUIを維持しつつRustで書かれたアプリコードをデスクトップ版と共有する構成になるという。

## パフォーマンスと今後の展望

初期ビルドのWindows 11環境での計測では、アイドル時のメモリ使用量が約290MBにとどまり、現行のElectronクライアントが1〜2GBを消費する（過去には4GB超過時の自動再起動機能がテストされたこともある）のと比べて劇的に軽量だと報告されている。別の計測例ではElectron版の607MBに対しPhoenixは58MBと、最大で10分の1程度にまで資源消費を抑えられたとする報告もある。ただし現時点では単一ビルドでの短時間の検証にとどまり、音声通話やスクリーン共有を含む長時間利用時の実際の挙動や、未実装の機能が残っている点には注意が必要だと指摘されている。正式なリリース時期は明らかにされていないが、Discordは段階的なテストを重ねて対象ユーザーを広げていく方針で、この取り組みが成功すればSlackやTeamsなど同様にElectronに依存する他のチャットアプリにとっても軽量化圧力が強まる可能性がある。
