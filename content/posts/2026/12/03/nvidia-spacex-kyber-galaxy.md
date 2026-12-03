---
date: "2026-12-03T17:30:51+09:00"
title: "NVIDIAとSpaceXが軌道上AI基盤「Kyber Galaxy」を発表、Starmind衛星網で2027年打ち上げへ"
description: "NVIDIAとSpaceXがRubin GPUとVera CPUを統合した宇宙仕様サーバー「Kyber Galaxy」を発表し、SpaceXの軌道上データセンター網「Starmind」に搭載すると明らかにした。"
tags:
  - AI
  - Cloud
  - Other
references:
  - "https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex"
  - "https://www.space.com/space-exploration/satellites/the-heart-of-starmind-nvidia-announces-new-computing-platform-for-spacex-ai-satellites"
  - "https://www.cnbc.com/2026/12/01/nvidia-kyber-galaxy-spacex-space.html"
---

## 概要

NVIDIAは12月1日、SpaceXと共同開発した軌道上向けAIコンピューティング基盤「NVIDIA Space Computing」と、その中核となるサーバーラック「Kyber Galaxy」を発表した。地上向けの「Vera Rubin NVL72」と同構成のRubin GPU72基・Vera CPU36基をNVLinkで統合しながら、地上版の3分の1のサイズに収めた宇宙仕様機で、SpaceXが構築中の軌道上データセンター網「Starmind」に搭載される。初号機は2027年にSpaceXのロケットで打ち上げられる計画だ。

## 技術的な詳細

Kyber Galaxyは、ケーブルを排した高密度設計により地上版と同等の計算密度を実現しつつ、放射線耐性やシングルイベントアプセット（SEU）からの復旧機能など宇宙向けの耐久設計を備える。電源は100%太陽光発電でまかない、冷却は液冷ループと展開式ラジエーターで宇宙空間へ排熱する構成となっている。ソフトウェア面ではCUDAエコシステムをそのまま軌道上に拡張し、GeoNeMoツールキットやcuGeo、cuRF、TensorRT-LLM、cuDNNといったライブラリ群を地上と同一の開発体験で利用できるようにした点が特徴で、地上向けアプリケーションをそのまま軌道上でも展開できるとしている。

## 衛星網「Starmind」とのつながり

SpaceXはFCCから低軌道に最大100万基の「Starmind」衛星を展開する承認を得ており、Kyber Galaxyはこの衛星網で衛星データを軌道上で直接処理する役割を担う。SpaceXはStarshipの完全再使用化により、前例のない規模での軌道上コンピューティングが経済的に成立すると説明しており、2030年までにStarshipを年間約1万1000回（1日30回）打ち上げる目標を掲げている。NVIDIAのIan Buck副社長は「軌道上の新たなデータセンターは、地上の需要に応えるための推論キャパシティを追加するものだ」と述べ、災害対応や気候観測、地理空間研究など地上の需要を支える位置づけを強調した。

## 背景と今後の見通し

両社の関係は深く、SpaceXはNVIDIA製GPUのみでコンピューティング基盤を構築していると公言する主要顧客であり、NVIDIAはxAIへの投資を通じてSpaceXに一定の資本関係も持つ。SpaceXは既に400億ドル規模のGPU調達に関する資金調達契約を結んでおり、2027年前半の完了が見込まれている。今回の発表は宇宙仕様NVIDIAシステムの参照アーキテクチャを確立するものでもあり、NVIDIAは他のパートナー企業にも次世代の軌道上コンピューティング基盤の開発を呼びかけている。一方でStarcloud、Google、Cowboy Space、Blue Originなども同様の軌道上データセンター構想を進めており、宇宙を舞台にしたAIインフラ競争が本格化しつつある。
