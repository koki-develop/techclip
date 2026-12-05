# OpenSSL 4.1.1/4.0.4/3.5.10がリリース、メモリ消費やECH証明書検証不備など16件のCVEを修正
Tags: OSS, Security

- OpenSSL Security Advisory [1 December 2026] (2026-12-01)
  https://openssl-library.org/news/secadv/20261201.txt
- OpenSSL 4.1.1 Released With Fixes for 16 Security Vulnerabilities (2026-12-01)
  https://linuxiac.com/openssl-4-1-1-released-with-fixes-for-16-security-vulnerabilities/

OpenSSLプロジェクトが4.1.1、4.0.4、3.5.10の3系統を一斉リリースし、計16件の脆弱性(モデレート3件、ロー13件)を修正した。ECH(Encrypted Client Hello)におけるサーバー名・クライアント証明書の検証バイパス、ASN.1再エンコード時のヒープバッファオーバーフロー、TLSハンドシェイク中の無制限メモリ消費によるサーバーのメモリ枯渇など、広く利用されるこのライブラリの複数の問題が対応された。
