# DNSSEC検証の脆弱性で主要DNSリゾルバが偽造応答を正当と誤認
Tags: Security

- DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers (2026-12-23)
  https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html
- A Valid Signature in the Wrong Zone: DNSSEC Insights From ACM CCS 2026, DNS-OARC 47 and IETF 127 (2026-12-22)
  https://unit42.paloaltonetworks.com/dnssec-insights-acm-ccs-2026/
- A Valid Signature in the Wrong Zone: DNSSEC and Agent Discovery (2026-12-24)
  https://labs.cloudsecurityalliance.org/research/csa-research-note-dnssec-cross-zone-wildcard-forgery-2026122/

BIND、Knot Resolver、PowerDNS Recursor、Unboundなど主要なDNSSEC検証実装に脆弱性が発見された。登録者が所有する署名済み子ゾーンを悪用し、親ゾーンに存在しない名前への問い合わせに対して「認証済み(AD)」フラグ付きの偽造応答を返させる「クロスゾーン・ワイルドカード・キャッシュポイズニング」という手法で、DNSSEC検証をすり抜けられることが、Purdue大学やUC Irvineなどの研究チームにより報告された。研究者らは、AIエージェント同士がDNSを使って互いを発見・検証する新興プロトコルへの影響も懸念している。
