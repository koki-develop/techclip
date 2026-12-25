# Google、Debianの標準パッケージ「Anacron」に1年間潜伏していたバックドアを発見
Tags: Security

- Google finds year-old Anacron backdoor affecting Debian, Ubuntu, Kali Linux (2026-12-25)
  https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/
- Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian (2026-12-25)
  https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html
- CVE-2026-159651: Frequently asked questions about the anacron supply chain backdoor (2026-12-25)
  https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor

Googleのセキュリティ研究者が、Debianの標準パッケージ「Anacron」(バージョン2.3-46〜2.3-53)に約1年前から仕込まれていたバックドア(CVE-2026-159651)を発見した。root権限で任意の4KBペイロードを実行できる仕組みで、過去のXZ Utilsバックドア事件との類似性が指摘されている。影響はDebian testing/unstable、Ubuntu 26.10、Kali Linuxに及び、Debianセキュリティチームは修正版を速やかにリリースした。発見時点で実際の悪用は確認されていない。
