---
date: "2026-12-30T05:18:09+09:00"
title: "Google、クリスマス休暇中のサイバー攻撃でGemini 4のモデルコード窃取を確認"
description: "Googleは、従業員認証情報の脆弱性を悪用した攻撃者が12月24〜25日にGemini 4のテスト用モデルコードを盗み出したことを確認し、顧客データや他モデルへの影響はないとしている。"
tags:
  - Security
  - AI
references:
  - "https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html"
  - "https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/"
  - "https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html"
---

## 概要

Googleは12月29日、クリスマス休暇中の12月24〜25日にかけて発生したサイバー攻撃により、Gemini 4の「Hydrogen」および「Carbon」と呼ばれるモデルのコードが外部に盗み出されたことを確認したと発表した。攻撃者は従業員の認証情報に関する脆弱性を悪用し、本番環境から切り離されたスタンドアロンのクラウドテスト環境に侵入したという。Googleのセキュリティチームは侵入を検知後、速やかにアクセスを遮断した。

## 侵害の範囲と対応

Googleは、モデルの改ざんや内部関係者の関与、さらには顧客・ユーザーデータや学習データへの不正アクセスの痕跡は確認されていないと強調している。次世代モデルへのアクセスもなかったとしており、被害はテスト環境にあったコードの窃取にとどまるとの見解を示した。現在は法執行機関と協力して調査を継続しており、得られた知見を業界全体での脅威インテリジェンス共有に役立てる方針も明らかにしている。Google幹部は、AI企業のコードへのアクセス・抽出を狙う試みが多発している状況に言及し、模倣・蒸留対策として自動検知の仕組みやアンチ蒸留サンプリング技術で対抗していると説明した。

## 業界への波紋

この事案は、Anthropic、OpenAIなどと開発競争を繰り広げるAI企業全般が直面するサイバー攻撃リスクの高まりを象徴する出来事として報じられている。報道を受けてAlphabetの株価は一時約1.6%下落する一方、サイバーセキュリティ企業のCrowdStrikeやPalo Alto Networksの株価は上昇するなど、市場はセキュリティ需要の高まりとして反応した。Googleは「急速に動く敵に対抗するには集団的な防御が必要」との立場を示しており、業界標準の底上げに向けた取り組みを進めるとしている。
