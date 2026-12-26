---
date: "2026-12-27T05:17:29+09:00"
title: "サードパーティスクリプト経由の決済情報窃取「QuickFetch」がDigiCertやBarnes & Nobleなど100以上のサイトを侵害"
description: "攻撃グループ「QuickFetch」が外部ベンダーのJavaScriptを改ざんし、WebRTCで検知を回避しながらDigiCertやBarnes & Nobleなど100以上のECサイトからクレジットカード情報を窃取していたことが判明した。"
tags:
  - Security
references:
  - "https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/"
  - "https://sansec.io/research/quickfetch-supply-chain-attacks"
  - "https://cybersecuritynews.com/quickfetch-payment-card-attacks/"
  - "https://breachnews.com/cyber-attacks/quickfetch-supply-chain-skimming-digicert-barnes-noble/"
---

## 概要

セキュリティ企業Sansecの調査により、「QuickFetch」と呼ばれる攻撃グループが、DigiCertやBarnes & Nobleをはじめとする100以上のサイトの決済ページにクレジットカード情報を窃取するスキマーを仕込んでいたことが判明した。従来型のスキミング攻撃が標的サイト自体の脆弱性を突くのに対し、QuickFetchはサイトが読み込む外部ベンダーのJavaScriptファイルを改ざんするサプライチェーン型の手口を採用している点が特徴で、直接の脆弱性を持たないサイトでも被害が連鎖的に広がった。DigiCertでは2026年12月22日、翻訳サービスOneLink(TransPerfect提供)のカスタムJavaScriptにスキマーコードが仕込まれているのが発見され、ショッピングカートのカード番号・有効期限・セキュリティコード・氏名・住所・電話番号・メールアドレスを窃取する設計だった。Barnes & Nobleでは前日の12月21日、プライバシーソフトウェアを提供するClaripがホストする2本のスクリプトが改ざんされ、Barnes & Noble本体に加えSparkNotes、Paper Source、Music & Arts、Musician's Friendなど複数の関連サイトに影響が及んだ。いずれのケースも発覚当日ないし翌日には改ざんコードが削除・修正されている。

## 検知を困難にするWebRTCの悪用

QuickFetchの手口の核心は、2026年10月以降に導入されたWebRTCを使った情報送信にある。WebRTCはビデオ通話などに使われるブラウザ標準技術で、通常のHTTPリクエストとして扱われないため、ネットワーク監視ツールやContent Security Policyの`connect-src`ディレクティブといった一般的な防御策では窃取通信を検知できない。スキマー自体もファイルとして現れることがなく、攻撃者はAmazon S3、Microsoft Azure、Google Cloudといった正規のクラウドストレージに保存された特定顧客向けのファイルだけをピンポイントで書き換える「often changes only one customer's file」という慎重な手口を取る。さらに読み込まれたローダーはページのURLを確認し、ショッパーが決済ページを閲覧している場合にのみ動作するため、通常のクロールやセキュリティスキャンでは発見されにくい。すべての攻撃で盗んだカード情報の暗号化に同一のRSA鍵が使われていることが、各事案を単一グループの犯行と結びつける決め手となった。

## 拡大する被害とタイムライン

Sansecのフォレンジックチームによると、QuickFetchの活動は2026年6月5日、イギリスの小規模なウェブショップでの検出が最初の兆候だった。6月から9月にかけて、主にイタリアやフランスの小規模店舗72件(42件がPrestaShop、19件がOpenCartを運営)が被害に遭った後、10月からはFandangoなど大手企業を狙ったサプライチェーン攻撃へと手口を拡大。12月に入るとGap(Old Navy、Banana Republic、Athletaを含む、12月7日・10日)、Lowe's(12月15日、CDN上のファイルを改ざん)、Barnes & Noble(12月21日)、DigiCert(12月22日)と立て続けに大手ブランドが標的となった。このほかSpectrum、The Children's Place、PacSun、Penn Station、さらに多数のサイトが利用するアクセシビリティウィジェットUserWayなども被害リストに含まれており、確認された標的は準備段階のものを含め100以上、主要企業だけで20社を超える。

## 今後の対策への示唆

今回の一連の事案は、サイト自体のセキュリティが堅牢であっても、埋め込んだ第三者スクリプトが攻撃経路になり得ることを改めて示した。加盟店にとっては、サーバー上のコードだけでなく、買い物客のブラウザで実際に何が実行されているかを確認することが優先されるべきであり、PCI Security Standards Councilも決済ページで動作するスクリプトの許可制導入、整合性の継続的な検証、未承認の変更を検知する仕組みの導入を推奨している。WebRTCを使った検知回避という新たな手口が実用化されたことで、今後は多くの企業がブラウザ側の挙動監視やスクリプトの実行権限管理といった、従来とは異なる防御層の強化を迫られることになりそうだ。
