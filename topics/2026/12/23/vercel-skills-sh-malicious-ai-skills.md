# Vercelのスキル共有サイト「skills.sh」で9,000件超の悪性AIエージェントスキルが拡散、Windows情報窃取マルウェアを配布
Tags: AI, Security

- Vercel removes 9,100 malicious AI skills stealing Windows credentials (2026-12-22)
  https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/
- Over 9,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer (2026-12-21)
  https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html
- LeaderboardCoup - Massive skills.sh campaign uses 8,000+ "top rated" malicious skills to deliver a Windows infostealer (2026-12-21)
  https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/

JFrogが「LeaderboardCoup」と名付けたサプライチェーン攻撃により、VercelのAIエージェント向けスキル配布サイト「skills.sh」で9,000件超の悪性スキルがランキング上位を占拠していたことが判明した。インストール数の水増しでリーダーボードを不正操作し、導入時に`dxgibudget.exe`という情報窃取マルウェアを実行させてWindowsの認証情報やブラウザ保存パスワード、暗号資産ウォレット情報を盗んでいた。Vercelは該当スキルを削除済みとしている。
