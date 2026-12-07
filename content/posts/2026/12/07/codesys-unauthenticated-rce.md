---
date: "2026-12-07T17:25:37+09:00"
title: "産業用PLCランタイムCODESYSに認証不要の遠隔コード実行、約40件の脆弱性「PLC2Shell」が発覚"
description: "産業用コントローラの基盤ソフトウェアCODESYSに、ネットワークアクセスのみで認証不要の遠隔コード実行を許す重大な脆弱性が見つかり、物理プロセスを操作可能な実証エクスプロイトも確認された。"
tags:
  - Security
references:
  - "https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html"
  - "https://www.securityweek.com/in-other-news-exploited-veeam-bugs-ai-assisted-linux-hacking-plc2shell-vulnerabilities/"
---

## 概要

産業用プログラマブルロジックコントローラ(PLC)のランタイムとして世界的に広く使われている「CODESYS」に、約40件の脆弱性が新たに発見された。研究機関Limes Securityが主導した調査プロジェクト「PLC2Shell」によるもので、このうち11件にCVE番号が付与されている。最も深刻なCVE-2026-127148はCVSS 9.8のメモリ破壊(境界外書き込み)の脆弱性で、コントローラのオンラインサービス用インターフェースにネットワークアクセスできる攻撃者であれば、認証や利用者の操作を一切介さずに任意コードを遠隔実行できる。CODESYSは500社以上のメーカーが手がける約1,000種類のデバイスに採用されており、世界で1,000万台超のコントローラが稼働しているとみられることから、影響範囲の大きさが懸念されている。

## 技術的な詳細と実証された脅威

脆弱性の影響を受けるのは、CODESYS Control RTE/Win、Runtime Toolkit、Gateway、HMI、Safety SIL2、Development Systemなど13製品(バージョン3.0.0.0~3.5.22.50)と、Control for Linux SL、Raspberry Pi SL、WAGOのPFC100/200・PLCnext・タッチパネルなどLinuxベースの13製品(バージョン3.5.0.0~4.24.0.0)。研究者は、Windows・Linux・VxWorksの各ランタイムに加え、Schneider Electric製のModicon M241という実機のPLCに対しても動作確認済みのエクスプロイトを実演し、攻撃者が実際の物理プロセスを制御できることを示した。発見にはLimes SecurityのほかNozomi NetworksのLuca Borzacchielloらも関わっている。

## 開発者の対応と残る課題

脆弱性は2026年7月にCERT@VDE経由でCODESYS側に報告済みで、Windows/Linuxランタイム向けには修正版3.5.22.50が既にリリースされている一方、Linuxベース製品向けの修正版4.24.0.0は2026年12月中の提供が予定されている。ただし今回CVEが付与されたのは全体のごく一部で、残る約30件の脆弱性は来年の学会発表を待つ形で協調的開示(コーディネーテッド・ディスクロージャー)の対象として非公開のままとなっている。CODESYSのような基盤ソフトウェアは多数のベンダーの製品に組み込まれているため、実際の修正が現場に行き渡るには各メーカーによるファームウェア更新の提供を待つ必要があり、パッチ適用の完了までには時間がかかると見られる。SecurityWeekの同時期のまとめ記事でも、Veeamの脆弱性(CVE-2026-58072、CVE-2026-58073)が既に悪用されている件やAIを使ったLinux侵入の高速化と並び、このPLC2Shellの問題が重大な脅威動向として取り上げられている。
