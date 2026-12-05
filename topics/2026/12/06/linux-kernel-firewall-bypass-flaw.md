# Linuxカーネルに21年前からの重大脆弱性、特殊なIPv6パケットでファイアウォールを回避可能
Tags: Security

- Critical 21-Year-Old Linux Kernel Flaw Lets Attackers Bypass Firewalls with Crafted IPv6 Packets (2026-12-03)
  https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html

Linuxカーネルのnetfilter接続追跡機能に2006年から存在していた脆弱性(CVE-2026-139281、CVSS 9.1)が発見された。特殊な形式のIPv6フラグメントパケットを送ることで、iptablesやnftablesなどステートフルファイアウォールのルールを回避できることが判明した。20年以上にわたり広範なLinuxシステムに影響してきた可能性があり、影響範囲の大きさから注目されている。
