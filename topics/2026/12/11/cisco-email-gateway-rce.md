# Cisco Secure Email Gatewayの未認証RCE脆弱性が実環境で悪用、root権限奪取の恐れ
Tags: Security

- Attackers exploit Cisco Secure Email Gateway flaw that enables root access (CVE-2026-131530) (2026-12-10)
  https://www.helpnetsecurity.com/2026/12/10/cve-2026-131530-cisco-email-gateway-exploitation/
- Hackers Exploit Cisco Secure Email Gateway Flaw That Can Grant Full Root Access (2026-12-10)
  https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html
- Cisco Secure Email Gateway remote code execution vuln under active exploit, says CISA (2026-12-10)
  https://www.theregister.com/patches/2026/12/10/cisco-secure-email-gateway-remote-code-execution-vuln-under-active-exploit-says-cisa/5315861

Cisco Secure Email GatewayのAnti-Spam解析ロジックに存在する脆弱性(CVE-2026-131530)が実環境で悪用されていることが判明した。悪意あるSMTPヘッダーを含む1件のメールを送信するだけで、未認証の攻撃者がroot権限でコマンドを実行できる。Ciscoはパッチをリリースしたが回避策は提供しておらず、CISAは既知の悪用済み脆弱性(KEV)カタログに追加し連邦機関に12月12日までの対応を義務付けた。攻撃者がroot権限でログの痕跡を消去できる可能性も指摘されている。
