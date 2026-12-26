# Microsoft、Windows 11/ServerのSMB署名を回避できる未修正の脆弱性を公表、緩和策を案内
Tags: Security

- Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server (2026-12-24)
  https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html
- Microsoft shares mitigations for unpatched Windows SMB flaw (2026-12-24)
  https://www.bleepingcomputer.com/news/security/microsoft-shares-mitigations-for-unpatched-windows-smb-flaw/
- ADV260003 – Security Update Guide: SMB AES-GMAC Signing Nonce Reuse (CVE-2026-126983) (2026-12-23)
  https://msrc.microsoft.com/update-guide/vulnerability/ADV260003

Microsoftは、Windows 11(23H2〜26H2)およびWindows Server 2022/2025に影響する未修正の脆弱性(CVE-2026-126983、CVSS 7.4)を公表した。SMB 3.1.1がAES-GMAC署名を使用する際にナンスが再利用される不具合があり、通信を傍受した攻撃者が署名を偽造してSMBセッションの完全性保護を回避できる。修正プログラムは開発中で未提供のため、SMB暗号化の強制、AES-GMACの無効化、SMBマルチチャネルの無効化といった暫定的な緩和策の適用が呼びかけられている。
