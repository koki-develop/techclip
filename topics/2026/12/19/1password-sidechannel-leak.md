# 1Passwordブラウザ拡張にサイドチャネル脆弱性、個人情報が漏えいする恐れ
Tags: Security

- Side-channel attack could leak 1Password vault data to any site (2026-12-18)
  https://www.bleepingcomputer.com/news/security/side-channel-attack-could-leak-1password-vault-data-to-any-site/
- 1Password Autofill Leaked Name, Email & Card Digits (2026-12-17)
  https://www.terra.security/blog/1leak-1password-autofill-leak
- 1Password autofill flaw lets websites see users' email addresses (2026-12-18)
  https://cyberinsider.com/1password-browser-extension-autofill-data-leak/

セキュリティ企業Terraの研究者が、Chromium版1Passwordブラウザ拡張機能のオートフィルメニューの高さを測定することで、どのウェブサイトからでも保存された氏名・メールアドレス・クレジットカード番号の一部を15〜30秒ほどで推測できる手法を発見した。12月15日リリースのバージョンでカード番号と氏名の漏えいは修正されたが、デフォルト設定ではメールアドレスが依然として漏えいする可能性があると指摘されている。
