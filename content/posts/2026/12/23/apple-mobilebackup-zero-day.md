---
date: "2026-12-23T17:21:18+09:00"
title: "Apple、標的型攻撃で悪用された疑いのある「MobileBackup」ゼロデイをiOS 27.3.1で緊急修正"
description: "Appleは特定個人を狙った高度な標的型攻撃で悪用されていたMobileBackupコンポーネントの脆弱性(CVE-2026-145459)を含む3件の脆弱性を修正するiOS/iPadOS 27.3.1を公開した。"
tags:
  - Security
references:
  - "https://www.bleepingcomputer.com/news/security/apple-patches-mobilebackup-zero-day-flaw-exploited-in-attacks/"
  - "https://cyberscoop.com/apple-patches-ios-27-3-1-zero-day-cve-2026-145459-mobilebackup/"
  - "https://www.bitdefender.com/en-us/blog/hotforsecurity/apple-iphone-zero-day-targeted-attacks-ios-27-3-1"
---

## 概要

Appleは12月21日、iPhoneとiPadのバックアップ機能「MobileBackup」に存在するゼロデイ脆弱性(CVE-2026-145459)を修正する緊急アップデート、iOS/iPadOS 27.3.1を公開した。この脆弱性は、特定の個人を狙った「極めて高度な」標的型攻撃で既に悪用されていた疑いがあるとされ、The Citizen Labの関与から一部のセキュリティ研究者は商用スパイウェアとの関連を推測しているが、具体的な攻撃主体や標的は公表されておらず、既知のスパイウェア活動との確証されたつながりは確認されていない。対象はiPhone 11以降、iPad第4世代以降で、Appleはユーザーに速やかなアップデート適用を呼びかけている。

## 技術的な詳細

CVE-2026-145459は、MobileBackupがバックアップ処理中に悪意のあるSQLiteデータベースを処理する際、任意のコードが実行されてしまうという欠陥だった。Appleはデータベースを扱うフォルダへのアクセスを制限することでこれを修正した。発見・報告したのはOpenAIのMaddie Stone氏とThe Citizen LabのBill Marczak氏で、Citizen Labの関与は商用スパイウェアによる悪用を強く示唆するものとなっている。

今回のアップデートでは、MobileBackupの脆弱性に加え、2件の脆弱性も同時に修正された。一つはWebKit(Safariのレンダリングエンジン)に存在するCVE-2026-145443で、Private Relayを有効にしていてもウェブサイトがユーザーの実IPアドレスを特定できてしまうというもの。これは8月に一度修正されたものの、iOS 27.3で再発していた。もう一つはBoringSSL(暗号化ライブラリ)の証明書検証エラーであるCVE-2026-114015で、深刻度は10点満点中8.1と3件の中で最も高く、ネットワーク上の有利な位置にいる攻撃者が通信を傍受できる可能性があった。

## 背景と今後の見通し

MobileBackupの脆弱性は、Appleが2026年中に修正したゼロデイとしては3件目であり、2月と9月にも同様の悪用事例が確認されている。標的型攻撃に悪用されるゼロデイは、ジャーナリストや人権活動家、政府関係者など特定の個人を狙うケースが多く、一般ユーザーへの直接的なリスクは限定的とみられるものの、商用スパイウェア業界の活発化を示す事例として注目されている。Bitdefenderは、ここ数週間でiMessageや暗号資産関連の脆弱性も相次いで発覚しているとし、モバイル端末を狙った攻撃手法の拡散が一般ユーザーにもリスクを広げつつあると指摘しており、iPhoneユーザーに対してアップデートの継続的な適用と警戒を呼びかけている。
