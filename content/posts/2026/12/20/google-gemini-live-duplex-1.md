---
date: "2026-12-20T17:19:19+09:00"
title: "Google、同時に見て聞いて話す初のフルデュプレックスAIモデル「Gemini Live Duplex 1」を発表"
description: "GoogleがフルデュプレックスAIモデル「Gemini Live Duplex 1」と次世代音声対話モデル「Gemini Live 1」を発表し、AI Studioと開発者向けAPIで提供を開始した。"
tags:
  - AI
references:
  - "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/"
  - "https://thenewstack.io/gemini-live-duplex-voice/"
  - "https://www.neowin.net/news/google-launches-gemini-live-1-and-its-first-full-duplex-voice-ai-model/"
---

## 概要

Googleは12月16日、見る・聞く・話すを同時にこなせる初のフルデュプレックスAIモデル「Gemini Live Duplex 1」と、70以上の言語に対応する次世代リアルタイム音声対話モデル「Gemini Live 1」を発表した。両モデルはGoogle AI Studioおよび開発者向けのLive Interactions APIを通じてすでに提供が始まっており、Gemini Live 1はGeminiアプリのモバイル版にも統合されている。従来の音声AIは発話の順番が交互に区切られる「ターンテイク」方式が基本だったが、Duplex 1は会話中に割り込んで訂正したり、ユーザーの発話に重ねて反応したりできる点が最大の特徴で、人同士の会話に近い自然なやり取りを目指している。

## Gemini Live Duplex 1がもたらす「同時性」

Gemini Live Duplex 1は、音声と映像を連続的なストリームとして常時処理し続けることで、話者交代のタイミングを待たずに反応できる設計になっている。具体的には、ユーザーが話している最中でも「mm-hmm」といった相槌を挟むアクティブリスニングや、双方向の割り込みによる即座の訂正が可能で、ブレインストーミングやライブディベート、画面共有をしながらのフィードバックといった、従来のターンテイク型音声AIでは不自然になりがちな対話シーンでの活用が想定されている。現時点では主に英語に最適化されているが、2,000種類以上の音声から選べる点はGemini Live 1と共通している。ベンチマークでは、Artificial Analysis Speech-to-Speech IndexやFull-Duplex-Bench v1.5で高いスコアを記録しており、Googleは自然な対話の実現度において業界をリードする結果だとしている。

## Gemini Live 1の強化点

一方のGemini Live 1は、すでに本番環境で使われてきた音声対話モデルの改良版にあたり、「より温かみのある自然で表現豊かな音声」への刷新と、70以上の言語への対応拡大が図られた。多言語でのタスク完了率は従来の79.2%から88.0%へと向上しており、推論中であってもスムーズにナレーションを継続できる点が強化されたという。Agora、LiveKit、Vercelなど複数の開発プラットフォームとの統合も進んでおり、既存のアプリケーションに音声対話機能を組み込みやすくなっている。

## 今後の展望

Googleは両モデルを非同期のタスク処理にも活用できるとしており、単なる音声アシスタントの延長ではなく、映像・音声・言語理解を統合したマルチモーダルな対話エージェントとしての方向性を示している。Duplex 1が現状英語中心である点から、多言語対応や一般提供範囲の拡大が今後の焦点になるとみられる。なお、今回参照した一部の記事（The New Stack、Neowin)は配信元の制限によりアクセスできなかったため、詳細な専門家コメントや料金体系については今後の続報を確認したい。
