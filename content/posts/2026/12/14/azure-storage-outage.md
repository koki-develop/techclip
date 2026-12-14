---
date: "2026-12-14T17:29:14+09:00"
title: "Azure Storageが大規模障害、ホストエージェントのメモリ破損で6大陸37リージョンに影響"
description: "Microsoft Azure Storageでホストエージェントのメモリ破損が原因の大規模障害が発生し、6大陸37リージョンでVirtual MachinesやCosmos DBなど12以上のサービスが停止した。"
tags:
  - Cloud
references:
  - "https://tollbit.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267"
  - "https://www.digitaltrends.com/computing/microsoft-azure-down-impacting-over-250-flights-and-multiple-services-in-over-37-regions/"
---

## 概要

2026年12月13日17時30分(UTC)頃、Microsoft Azureで大規模障害が発生した。原因はAzure Storageのホストエージェント「RDAgent」内部で発生したメモリ破損で、これによりコンポーネントが予期せず終了したり起動に失敗したりし、サーバーが不健全な状態に陥った。影響は中国を除くほぼすべてのAzureロケーション、6大陸にまたがる37リージョンに及び、Virtual Machines、Virtual Machine Scale Sets、Azure SQL Database、MySQL、Cosmos DB、Azure Data Explorer、EventHubs、Key Vault、Logic Apps、Service Bus、Web Apps、Azure Backup、Azure Container Registryなど、少なくとも12のサービスが利用不可になった。Microsoftはサイバー攻撃の痕跡は確認されていないと明言している。

## 原因と復旧の経緯

Microsoftの説明によると、障害の引き金になったのは最近のソフトウェアまたは設定変更に含まれていたとみられる不具合で、これがホストエージェントのメモリ破損を引き起こした。更新のデプロイ活動を一時停止したところ、新規のサーバー障害発生率が安定したことが、その裏付けとなっている。検証済みの復旧手順はホストエージェント自体を修正し、サーバーを再起動せずに正常な状態へ復帰させるというものだった。復旧は段階的に進み、UTC午前0時50分時点で仮想マシンの約50%、同1時31分時点で約80%が復旧したと報告されている。Microsoftは当初、完全復旧までに最低3時間はかかるとの見積もりを示していたが、これはあくまで暫定的な数字であり確定した復旧時刻ではないと注意を促していた。実際には復旧完了までに約11時間を要している。

## 実社会への影響

障害の影響は単なるクラウドサービスの停止にとどまらなかった。インドのIndiGo航空では250〜260便以上が欠航する事態となり、予約システムや運航管理にも深刻な支障が生じた。北米、南米、ヨーロッパ、アジア、アフリカ、オーストラリアの6大陸にわたって広範囲の企業システムが影響を受けており、Azure Storageという基盤サービスの障害が、いかに多くの下流サービスと実社会の活動に連鎖的な影響を及ぼすかを改めて示す結果となった。

## 背景と今後の課題

今回の障害は、Microsoftにとって今年立て続けに発生している大規模障害の一つに過ぎない。11月にはOffice 365で障害が発生し、10月にはExchange Admin Center、9月にはハイブリッドクラウド関連の障害が起きており、いずれも不適切なコード変更が原因とされている。短期間で同種の障害が繰り返されていることから、変更管理プロセスやデプロイ前の検証体制そのものに課題が残っている可能性が指摘される。基盤サービスであるAzure Storageへの依存度が高いユーザーほど影響が大きくなるため、マルチリージョンやマルチクラウドによる冗長化の重要性が改めて浮き彫りになったと言える。
