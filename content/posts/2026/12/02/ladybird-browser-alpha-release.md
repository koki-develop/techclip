---
date: "2026-12-02T05:25:17+09:00"
title: "ゼロから独自開発のブラウザ「Ladybird」がアルファ版に到達、Mac・Linuxで利用可能に"
description: "既存エンジンをフォークせず独自開発された次世代ブラウザ「Ladybird」がアルファ版に到達し、macOSとLinuxで利用できるようになった。"
tags:
  - OSS
references:
  - "https://www.publickey1.jp/blog/26/javascriptwebladybirdmaclinux.html"
---

## 概要

非営利団体Ladybird Browser Initiativeが開発するWebブラウザ「Ladybird」が、11月23日にアルファ版へ到達した。ChromeやFirefox、Safariのいずれのエンジンもフォークせず、レンダリングエンジンからJavaScriptエンジンまでをすべてスクラッチで実装している点が最大の特徴で、既存ブラウザの系譜に依存しない「第4のエンジン」として注目されている。アルファ版はmacOSとLinux向けに公開され、Windows版は今後のリリースが予定されている。

## 開発の背景と体制

Ladybirdはもともと、独自OSを一から作る個人プロジェクト「SerenityOS」の一部として、ブラウザ機能を提供するために開発が始まった。2024年にブラウザ単体の独立プロジェクトへと転換し、Ladybird Browser Initiativeが設立されて開発を主導する体制となった。同団体の設立には、GitHubの創業者兼元CEOであるChris Wanstrath氏と、NokiaやAppleでWebKitの開発に携わったAndreas Kling氏が関わっている。著名な開発者が非営利の立場で独自エンジン開発を支えている点も、プロジェクトの特徴の一つだ。

## 技術的な特徴

Ladybirdは独自のレンダリングエンジン「LibWeb」と、独自のJavaScriptエンジン「LibJS」を中核に構成されている。既存エンジンのコードを流用せずに実装されているため、Web標準への準拠やパフォーマンスを自前で積み上げていく必要があり、開発難易度は高い。今回到達したアルファ版では、多くのWebサイトの表示やJavaScriptの実行が可能になっているとされる一方で、一部のサイトでは正常に動作せずクラッシュするケースもあると報告されており、まだ実用段階には達していない。

## 今後の展望

現時点での対応プラットフォームはmacOSとLinuxのみで、Windows版は今後のリリースが予定されている。ChromiumベースのブラウザがWebエンジンの事実上の標準となっている中、Ladybirdのような独立したスクラッチ実装が成熟していくかどうかは、Web標準の多様性やブラウザエンジンの一社依存リスクを考える上でも注目される。アルファ版はあくまで開発途上の成果物であり、安定性や対応サイトの拡大が今後の課題となる。
