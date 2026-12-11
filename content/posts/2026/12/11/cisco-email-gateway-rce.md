---
date: "2026-12-11T17:25:56+09:00"
title: "Cisco Secure Email Gatewayにroot権限奪取の脆弱性、CVSS 6.5でもCriticalと判定されCISAが悪用を確認"
description: "Cisco Secure Email GatewayのAnti-Spam解析ロジックに存在する脆弱性CVE-2026-131530が実環境で悪用されており、CISAが連邦機関に12月12日までの対応を義務付けた。"
tags:
  - Security
references:
  - "https://www.helpnetsecurity.com/2026/12/10/cve-2026-131530-cisco-email-gateway-exploitation/"
  - "https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html"
  - "https://www.theregister.com/patches/2026/12/10/cisco-secure-email-gateway-remote-code-execution-vuln-under-active-exploit-says-cisa/5315861"
---

## 概要

Cisco Secure Email Gateway(旧IronPort、AsyncOSベース)のAnti-Spam解析ロジックに存在する脆弱性(CVE-2026-131530)が、実環境で悪用されていることが判明した。未認証の攻撃者が悪意あるSMTPヘッダーを含む1件のメールを送信するだけで、対象アプライアンス上でroot権限のコマンドを実行できる。CiscoはCVSS基本スコアを6.5(Medium)と算出しているが、影響の大きさから自社の深刻度評価では最高ランクの「Critical」とした。米CISAは12月9日付で既知の悪用済み脆弱性(KEV)カタログに本脆弱性を追加し、連邦機関に対して12月12日までの対応を義務付けている。

## 技術的な詳細

脆弱性はAsyncOSのAnti-Spamエンジンが特定のSMTPヘッダーを解析する処理の保護不足に起因する。Ciscoは「攻撃者は、特定のSMTPヘッダー内に任意のコードを隠した、巧妙に作成された電子メールメッセージを送信することでこの脆弱性を悪用できる」と説明している。個別にはMedium相当とされる複数の弱点が連鎖することでroot権限への昇格に至る点が特徴で、認証や利用者の操作を一切必要としない。影響を受けるのは、Anti-Spamエンジンのバージョンが3.13.3-118より古い、物理・仮想のSecure Email Gatewayアプライアイアンス全般で、設定内容によらず脆弱とされる。一方でクラウド型のSecure Email Cloud Gatewayについては、Help Net SecurityとThe Hacker Newsは対象外(既に自動パッチ適用済み)としているが、The Registerはクラウド型サーバーも影響を受けたと報じており、報道間で記述に相違がある。なお、Secure Email and Web ManagerおよびSecure Web Applianceはいずれの報道でも対象外とされている。

## Ciscoの対応とCISAの動き

Ciscoは本脆弱性に対応するAnti-Spamエンジン3.13.3-118以降を既にリリースしており、適用にソフトウェアの更新や機器の再起動は不要だとしている。自動更新を有効にしている顧客は対応不要だが、無効にしている場合は手動での適用が必要となる。一方で、パッチ以外の回避策は提供されておらず、Ciscoも「この脆弱性に対処する回避策はない」と明言している。この状況を受けてCISAはKEVカタログへの追加を決定し、連邦機関に12月12日までの対応期限を課した。発見の経緯についてはCisco自身の内部セキュリティスキャンによるもので、外部研究者によるクレジットは報じられていない。

## 影響と今後の対策

最も懸念されるのは、root権限を得た攻撃者がシステムログから侵害の痕跡そのものを消去・改ざんできる点だ。Ciscoはこの点を明確に警告しており、通常のログ確認だけでは侵害の有無を断定できない可能性がある。対応としてCiscoは、`esa-appliance> grep "System Security" system_logs`コマンドでシステムログを確認し、「Suspected compromise indicator was found」などの表示がないか調べることを推奨している。ただし該当の表示がないことは安全の保証にはならないため、ネットワークやファイアウォールなど外部のログとの突き合わせ、デバイスからの予期しない外部アップロードの有無、不審なIPアドレスからのダウンロード履歴の確認も併せて求めている。さらに、クラスタ構成でSSH鍵を共有しているメンバー機は二次被害のリスクがあるため、侵害が疑われる場合は認証情報の更新やクラスタメンバーの復旧も必要になる。パッチ適用済みでも侵害発生後の対応までは完了しないため、組織はアップデートと並行して侵害調査を進める必要がある。
