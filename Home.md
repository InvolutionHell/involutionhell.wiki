Welcome to the involutionhell wiki!

## 开发者文档（人工维护）

- **[Events Feature](./Events-Feature)** — 活动（Events）功能：Schema、API、权限、扩展指引、常见坑
- **[Frontend Auth And Admin](./Frontend-Auth-And-Admin)** — 前端 satoken 双写 / AdminGuard 角色判定 / /admin 页面体系 / Chat 持久化走后端 / 跨域 rewrite 策略

## 设计提案（实施前对齐）

- **[Community Shared Links](./Community-Shared-Links)** — 社区分享链接墙：首页轻量入口 + 后端 OG 抓取 + DeepSeek 异步分类审核 + 白名单免审 + 失效 Archive 策略（实施中）

## 改动日志（按时间倒序）

- **[2026-04-23 Discord ChatBot 接入 + 审核通知链路](./Changelog-2026-04-23-Discord-ChatBot)** — Discord 群 ↔ 主站 `shared_links` 桥接 / internal API + X-Internal-Key / discord-bridge 系统账号 / FLAGGED 实时 webhook + 每日 PENDING_MANUAL digest / arxiv/github/huggingface 加入白名单 / `/share` 让 Discord 原生 unfurl / 上线当晚补：webhook 容器 → 宿主机 hostname 解析 + iptables / ad flag 降敏 prompt / 用户感知 UX（即时 @ 感谢 + 异步最终状态通知）
- **[2026-04-17 自建基础设施重构](./Changelog-2026-04-17-Self-Hosted-Infra)** — Neon→自建 PG / pgAdmin forward_auth / satoken cookie 跨子域 / Infisical 接管密钥 / .env 瘦身 / 开发者 & 管理员入口分离

## 自动化 Codebase 导览

整站 codebase 导览由 Zread 维护：[WIKI](https://zread.ai/InvolutionHell/involutionhell.github.io/)
