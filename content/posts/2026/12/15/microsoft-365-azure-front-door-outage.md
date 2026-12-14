---
date: "2026-12-15T05:20:53+09:00"
title: "Azure Front Doorのルーティング障害でTeamsやOneDriveが停止、西欧州中心に広範囲へ波及"
description: "Azure Front Doorのネットワーキング・ルーティング層で障害が発生し、Microsoft 365のTeamsやOneDrive、SharePointなどが西欧州を中心に広範囲でアクセス不能となった。"
tags:
  - Cloud
references:
  - "https://techcrunch.com/2026/12/14/microsoft-is-investigating-a-new-outage-affecting-microsoft-365-services-including-teams"
  - "https://gulfnews.com/technology/microsoft-365-outage-follows-azure-disruption-teams-and-onedrive-affected-1.500783663"
---

## 概要

Microsoftは12月14日、Microsoft 365の各サービスで発生した新たな障害の調査を進めていると発表した。原因は「Azure Front Door networking and routing layer in West Europe」の問題とされ、Teams、SharePoint Online、OneDrive for Business、Office for the Web、Microsoft 365管理センター、Microsoft Defender for Office 365、Microsoft Graphなど広範なサービスに影響が及んだ。障害発生時刻は米太平洋時間午前9:49頃で、報告の大半は西欧州からのものだが、米国やアラブ首長国連邦からも一部報告があり、Outlookは今回の障害対象には含まれていないという。

## 原因とMicrosoftの対応

Azure Front DoorはMicrosoftのグローバルなコンテンツ配信・ルーティングサービスであり、そのルーティング層での不具合がMicrosoft 365側の広範なサービス停止につながった形だ。Microsoftは診断データの分析を通じて根本原因の特定を進めつつ、トラフィックを代替インフラへ迂回させるフェイルオーバーの検討・実施を進めており、一部サービスでは復旧が確認されているという。同社はインシデント参照番号「MO1591835」を通じて状況を追跡できるとしており、ユーザーには公式ステータスページでの最新情報確認を呼びかけている。なお、なお、1日前に発生したAzure Storage障害についてMicrosoftは「no evidence of a cybersecurity incident(サイバーセキュリティ事案の証跡はない)」との見解を示し、サイバー攻撃ではなく内部的な技術的要因による障害と位置付けていた。

## 相次ぐ大規模障害という文脈

今回の障害は、わずか1日前に発生したAzure Storageの大規模障害に続くものであり、Microsoftのクラウド基盤にとって短期間で2件目となる深刻な障害となった。この前日のAzure Storage障害では、インドのインディゴ航空で287便がキャンセルとなり、約51,000人の乗客に影響が及ぶなど、航空業界を含む実社会のオペレーションにまで波及していた。さらに11月にはOutlookとTeamsがグローバルに1日以上にわたり停止する障害も起きており、Microsoft 365・Azureの基盤サービスにおける可用性への懸念が短期間で繰り返し表面化している状況だ。

## 影響と今後の注目点

企業の業務基盤として広く使われるTeamsやOneDrive、SharePointが停止したことで、西欧州を中心に多くの組織でコラボレーションやファイル共有業務に支障が出たとみられる。今回の障害はAzure Front Doorというルーティング層という、特定リージョンに留まらず複数サービスへ横断的に影響し得るコンポーネントで発生した点が特徴であり、単一障害点としての脆弱性が改めて浮き彫りになった形だ。短期間での重大障害の連続を受け、Microsoftが根本原因の恒久対策や冗長性強化をどう示すかが今後の焦点となる。
