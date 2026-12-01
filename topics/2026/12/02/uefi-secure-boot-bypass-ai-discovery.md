# GoogleとAnthropicのAIが18年来のUEFI脆弱性を発見、Secure Boot回避が可能に
Tags: Security, AI

- Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot (2026-12-01)
  https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html
- Anthropic AI Uncovers Critical Server Firmware Bug Missed for 18 Years (2026-12-01)
  https://www.esecurityplanet.com/artificial-intelligence/news-anthropic-google-edk-ii-firmware-flaw/
- Anthropic Model Finds 18-Year-Old Pre-Boot Firmware Flaw (2026-11-30)
  https://unite.ai/anthropic-model-finds-18-year-old-pre-boot-firmware-flaw

AnthropicとGoogleは、ファームウェア基盤EDK IIのPXEドライバに18年前から存在していた重大なバッファオーバーフロー脆弱性(CVE-2026-97631、CVSS 9.5)を、それぞれ独自のAIモデルを用いて発見した。ネットワークブート時にSecure Bootを回避してOS起動前にコード実行が可能になる欠陥で、TianoCoreは10月15日に参照コードを修正済みだが、各ベンダーのファームウェアへの反映には数カ月かかる見込み。回避策としてPXEブートの無効化などが挙げられている。
