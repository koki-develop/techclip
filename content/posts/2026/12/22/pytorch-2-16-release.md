---
date: "2026-12-22T05:17:33+09:00"
title: "PyTorch 2.16がリリース、分散学習の暗号化対応とApple SiliconのMetal移行が本格化"
description: "PyTorch 2.16が正式リリースされ、分散通信のTLS暗号化やMooncakeバックエンド、Apple Silicon向けMetalカーネルへの移行、MXFP8/NVFP4量子化対応などが加わった。"
tags:
  - OSS
  - Programming Languages
references:
  - "https://dev-discuss.pytorch.org/t/pytorch-2-16-0-general-availability/3689"
  - "https://pytorch.org/blog/pytorch-2-16-release-blog/"
  - "https://github.com/pytorch/pytorch/releases/tag/v2.16.0"
---

## 概要

機械学習フレームワークPyTorchの開発チームは12月17日、最新バージョン「PyTorch 2.16」を正式リリースした。前バージョンの2.15から597人のコントリビューターによる3,206件のコミットを経た大型リリースで、分散学習基盤の刷新、Apple Silicon向け性能最適化、新たな低精度量子化フォーマットへの対応など、研究用途から大規模本番運用まで幅広い改善が盛り込まれている。PyTorchの2.xシリーズは研究主導のフレームワークから、ハードウェアを問わず大規模な学習・推論を支える統合プラットフォームへと進化を続けており、2.16はその流れをさらに推し進める内容となった。

## 分散学習:Mooncakeバックエンドと通信の暗号化

今回の目玉の一つが、分散学習・推論基盤の強化である。2.15でプロトタイプとして導入された`torch.distributed._transport`に、新たに「Mooncake」バックエンドが追加された。これにより、推論エンジンとトレーナー間での重みやテンソルの転送に既にMooncakeを利用しているチームも、転送層を変更せずに移行できるようになる。あわせて、1つのトランスポートインスタンスから複数ピアへ接続できる「multi-peer」機能、サイドバンド通信を介さず直接シグナリングを行う通知API、メモリの一部だけを登録・利用できるスライス機能なども追加された。

セキュリティ面では、分散学習の通信を暗号化するオプトイン機能が加わった点も重要だ。これまで平文でやり取りされていたランデブー用の`TCPStore`は、証明書による相互認証、またはTLS 1.3の事前共有鍵による暗号化に対応した。またNCCL 2.32.3では、TCPソケット通信をTLS 1.3の事前共有鍵で暗号化できるようになった(ただしRDMA/NVLink通信は対象外で、TLS対応版のNCCLを別途ソースからビルドする必要がある)。このほか、`torch.distributed.functional_collectives`モジュールが安定版となり自動微分に対応したほか、Pythonだけでプロセスグループバックエンドを実装できる`dist.BackendBase`が追加されるなど、分散APIの公開・整理が進んだ。FSDP2についても、非ゼロ次元でのシャーディングを高速化する新しいネイティブコピー処理や、不均等シャーディングのサポートが加わり、Mixture-of-Experts(MoE)構成の学習でメモリ使用量を削減している(64GPU構成のEP64レシピでは、初回ステップでメモリ不足を起こしていた6.17GiBの連続確保が不要になったという)。

## Apple SiliconのMetal移行とベンチマーク

Apple Silicon向けの最適化も大きく進展した。2.14・2.15から続く移行作業により、attention、LSTM、FFT、正規化処理などの重い演算がMPSGraph経由からネイティブMetalカーネルへと置き換えられている。公表されたベンチマークによれば、attentionは55種類のbf16形状での幾何平均でM5 Proで2.44倍、M3 Ultraで2.07倍高速化し、prefillカーネルは任意のヘッド次元に対応した。LSTMは順伝播が1.34倍、逆伝播が1.70倍高速化し、FFTは複素数変換が1.64倍、実数から複素数への変換が2.27倍、layer normの逆伝播は3.45倍高速化したという。あわせてMXFP8・NVFP4のブロックスケール量子化による行列演算(`_scaled_mm_v2`)にも対応し、macOS 27上ではMetal 4.1のネイティブFP8命令を利用することで、従来M5 Proで約3.6TFLOPSに留まっていたFP8演算の性能上限を解消したとしている。

## その他の改善点と互換性への影響

コンパイル関連では、C++で実装されたFakeTensorにより演算あたり平均22倍の高速化を達成し、`torch.compile`のコンパイル時間を最大30%短縮できるようになった(オプトイン機能)。また、AOTInductorでコンパイルしたモデルをCUDA Graphで実行できるようになったほか、`torch.compiler.precompile`によるアヘッドオブタイム方式のキャプチャ機能も、グラフブレークや形状依存の分岐、複数回呼び出しに対応するなど強化されている。プラットフォーム面ではCUDA 13.5とROCm 10.1/10.2向けのwheelが追加され、Intel GPU(XPU)でもattentionやMoE、低精度演算のサポートが拡充された。

一方で後方互換性に影響する変更も多い。レガシーNCCLバックエンドがオープンソースビルドから完全に削除されたほか、長らく性能・堅牢性の問題を抱えていたNNPACKも削除され、畳み込み処理はim2col+BLAS経由のパスに一本化された。`torch.distributed.nn.functional`は非推奨となり、`functional_collectives`への移行が推奨される。ROCm 7.14・10.0向けwheelの提供も終了した。PyTorchチームは12月18日にQ&A形式のウェビナーを開催し、Meta、Thinking Machines Lab、Intelのエンジニアが今回の新機能について解説する予定で、今後も分散学習の暗号化対応やApple Silicon最適化がさらに拡充される見通しだ。
