# OpenWrt、13年間放置されていたルーターのroot権限奪取の脆弱性を修正
Tags: Security, OSS

- OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access (2026-12-22)
  https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html
- OpenWrt Router Flaw: Patch uhttpd and Restrict Local Network Access (2026-12-22)
  https://linuxsecurity.com/features/openwrt-vulnerability-router-management-access
- OpenWrt uhttpd Root RCE via ubus List (GHSA-788h-w5m4-j5xv) (2026-12-22)
  https://blog.ostorlab.co/openwrt-uhttpd-ubus-list-rce-ghsa-788h-w5m4-j5xv.html

オープンソースルーターファームウェアOpenWrtが、デフォルトのWebサーバuhttpdに存在するCVSS 9.8の重大な脆弱性を修正したバージョン25.12.7をリリースした。ubusのlistメソッドにおけるヒープオーバーフローに起因し、ローカルネットワークから認証なしでroot権限のコマンド実行が可能という2013年から存在していた欠陥で、発見したOstorlabは早急な更新とローカルネットワークからの管理画面アクセス制限を呼びかけている。
