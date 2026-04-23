# 2026-04-23 · Discord ChatBot 接入 + 审核通知链路

> 负责人：@longsizhuo
> 关联 PR：[involutionhell-backend#18](https://github.com/InvolutionHell/involutionhell-backend/pull/18) · [InvolutionHell/ChatBot](https://github.com/InvolutionHell/ChatBot)
> 状态：**已上线**（Oracle 主站 nohup 跑，systemd 待接入）

## 一句话概述

把 `involutionhell` Discord 群的链接分享接入主站 `shared_links`：群友直接贴链接自动收录，`/share` 斜杠命令主动推荐，同时解决"FLAGGED 内容没人看得到 / 管理员看不到待审队列"两个老问题。

## 背景

`Community-Shared-Links` 墙上线后暴露两个问题：
1. **没人愿意贴链接** —— 从 Discord 群复制 → 打开主站 → 填 URL → 点提交，摩擦太大。但 Discord 群每天都有人自发分享。
2. **审核队列无人看** —— `PENDING_MANUAL` / `FLAGGED` 只能通过 `GET /api/admin/community/links/pending` 拉，没通知机制，堆多了也没人知道。

两件事并到一个改动里：Discord Bot 做搬运工 + 打通审核告警链路。

## 架构总览

```
Discord 群（involutionhell）
  │
  ├─ 群友发消息带链接 → ChatBot 监听（频道白名单内）
  └─ /share <url>      → ChatBot 收到 Interaction
           │
           ▼
  ChatBot（Oracle 主站，nohup）
           │ POST /api/community/links/internal
           │ header X-Internal-Key: <shared secret>
           ▼
  involution-hell-backend（127.0.0.1:8080, 不经 Caddy）
           │
           ├─ UrlNormalizer 规范化 + 去重
           ├─ insert shared_links (status=PENDING, submitter_id=discord-bridge)
           └─ @Async SharedLinkEnrichmentWorker
                ├─ OgFetchService 抓 OG
                ├─ ClassificationService → DeepSeek 分类 + 安全审查
                └─ 决定终态：
                   ├─ APPROVED        （白名单 + 无 flag）→ 主站 /feed 公开
                   ├─ PENDING_MANUAL  （非白名单）       → 人工待审
                   └─ FLAGGED         （nsfw/ad/flame）  → 人工待审 + ⚡ 实时告警
                                                                │
                                                                ▼
                                                     AlertWebhookClient
                                                     POST 127.0.0.1:6200/alert/flagged
                                                                │
                                                                ▼
                                                    ChatBot 内嵌 aiohttp
                                                     ├─ Discord 管理员频道 embed
                                                     └─ Gmail SMTP 邮件
```

## 关键决策

### 1. Bot 不直连 DB，只调 API

第一版原本打算 Bot 直接写 Postgres（另起 `share.submission` 表），被打回。理由：绕开 `SharedLinkEnrichmentWorker` = 绕开 AI 审核 + 白名单 + 举报 + 归档 = 合规性归零。**最终 Bot 调 API，所有机器人渠道的内容走同一套审核管线**，和网站用户手动提交无差别。

### 2. discord-bridge 固定 submitter

Discord 用户不在 `user_accounts` 里。选项：
- A. 给每个 Discord 用户建行（需映射 Discord ID ↔ user_accounts.github_id，迁移脏）
- B. **所有 Discord 提交共用一个系统账号 `discord-bridge`，真实分享人名放 `recommendation` 字段**（采用）

选 B 的代价：展示层要在 `recommendation` 里解析 "来自 Discord @xxx" 前缀。`submitter_id` FK 不再是真实用户，但**审核 / 举报 / 归档**仍然正常工作，主站 `/u/{id}/shares` 看不到这些提交（不希望在）。

`discord-bridge` 硬性禁用：`password_hash='!'`（非法 hex，口令校验永远失败）+ `enabled=FALSE`（即便未来误重置密码也挡住登录）。每次启动 `ON CONFLICT DO UPDATE` reconcile 这两列。

### 3. 两套通知路径，不同优先级

| 事件 | 触发 | 通道 |
|---|---|---|
| **FLAGGED**（AI 高置信度命中 nsfw/ad/flame） | 即时 | ① Discord `#moderator-only` embed ② 邮件到所有 admin |
| **PENDING_MANUAL**（非白名单堆积） | 每日 09:00 (Asia/Shanghai) | digest：Discord + 邮件，含 10 条最久未处理示例 |
| **APPROVED** | 无 | 不打扰 |

实现上：
- FLAGGED 走 backend `AlertWebhookClient` @Async POST 到 ChatBot 的 `/alert/flagged` endpoint
- digest 是 ChatBot 的 `@tasks.loop(time=...)` 定时任务，自己拉 `GET /api/community/links/internal/summary`

两条链路共享 `INTERNAL_API_KEY`。`webhook-url` 配置留空时 backend 静默跳过；`DIGEST_EMAIL_TO` 留空时 bot 只推 Discord。

### 4. 白名单扩充

原白名单只有公众号/知乎/小红书/36kr/掘金/少数派 9 个域名。Discord 群日常分享里 **arxiv 论文、github 项目、huggingface 模型**占大头，之前全走 PENDING_MANUAL 挤队列。

新加：`arxiv.org` / `www.arxiv.org` / `github.com` / `huggingface.co`。AI 的 nsfw/ad/flame 仍作兜底。

### 5. /share 的 UX 取舍

初版设计显示"✅ 已收录 状态:审核中 ID:42"风格 embed。被用户反馈：**"这不如直接贴"**。Discord 原生对任意 URL 自动 unfurl 出大卡 OG 预览，自己做 embed 反而绕开了这个特性。

**最终版**：`/share` 回复的消息正文直接就是 URL（触发 Discord 原生预览），下面跟一行 `-#` subtext 小字 `✅ 已收录到 [内卷地狱分享库] · #123 · by xxx`。删掉"审核中"文案——API 200 就是入库了，`PENDING_MANUAL`/`FLAGGED` 是展示层决定，告诉用户反而让人觉得失败。

## API 设计

统一在 `/api/community/links/internal/**`，走 `X-Internal-Key` header 鉴权（`SaTokenConfigure` 对此路径放行，Controller 自己校验密钥）。

| 端点 | 用途 |
|---|---|
| `POST /internal` | 桥接提交。跳过 24h 限频，固定 `submitter=discord-bridge`，`recommendation` 自动前缀"来自 Discord @label" |
| `GET  /internal/{id}` | 查单条（Bot 原本用于轮询 enrichment 状态，后因 `/share` 改用 Discord 原生 unfurl 已不主动调用，但保留给未来场景） |
| `GET  /internal/summary` | 审核摘要（PENDING_MANUAL / FLAGGED / APPROVED 24h 新增 + N 条最久未处理样本），供每日 digest 用 |

密钥比较用 `MessageDigest.isEqual`（constant-time），避免 timing side-channel。未配置 key 时接口整体返回 503，防裸奔。

## 部署

两个组件都在 Oracle 主站 `api.involutionhell.com` 这台：

- **backend**：docker compose（`/home/ubuntu/involution-hell/`），`involutionhell-backend:latest`
- **ChatBot**：`/home/ubuntu/ChatBot/`，`uv run chat-bot`（nohup 跑，systemd 待接）

两边共享 `/home/ubuntu/involution-hell-project/backend/.env` 作为单一 .env 源：
- `INTERNAL_API_KEY` —— 共享密钥（双向鉴权）
- `DISCORD_BOT_TOKEN` / `DISCORD_WATCH_CHANNEL_IDS` / `DISCORD_GUILD_ID`
- `GMAIL_USER` / `GMAIL_APP_PASSWORD` / `DIGEST_EMAIL_TO`（支持逗号分隔多地址）
- `COMMUNITY_ALERT_WEBHOOK_URL=http://127.0.0.1:6200/alert/flagged`
- `DISCORD_ADMIN_CHANNEL_ID`（留空则只发邮件）

### 部署后坑

1. **docker build 副本目录**：`/home/ubuntu/involution-hell/` 是部署副本，src 是旧的。**build 必须在 `/home/ubuntu/involution-hell-project/backend/`**，否则新代码进不去镜像。
2. **Gmail App Password 带空格**：`.env` 里必须加引号 `GMAIL_APP_PASSWORD="yfti yosy ezot dxoe"`，否则 shell source 时会把第二个 token 当命令。
3. **SPRING_DATASOURCE_URL 容器 vs 宿主机**：项目 backend .env 里是 `127.0.0.1`（dev），部署 .env 里必须是 `postgres`（compose service hostname）。两个 .env **不能直接互拷**。

## 测试

**backend（PR #18）**
- 单元：`SharedLinkEnrichmentWorkerTests` × 8
- 集成：`SharedLinkInternalControllerIntegrationTests` × 10（覆盖 3 端点 × 鉴权分支 + 409/400/404/sampleLimit）
- 总：`community/` 包下 41 tests all green

**ChatBot（main 分支）**
- 42 tests all green：
  - config 解析（watch_channel_ids / guild_id 空值降级 / email 三字段齐全）
  - email_sender 多收件人 + 异常兜底
  - digest `_parse_hhmm` 合法 / 非法降级
  - listener + commands 两套 URL 正则
  - alert_server aiohttp TestClient × 5（鉴权 + payload 解析）
  - api_client submit + fetch_link + fetch_summary

不写 Discord Cog 完整流程（`on_message` / `Interaction`）的测试：discord.py 一整套 mock 成本远高于收益，E2E 由真实 Discord server 覆盖。

## 已知 follow-up

- [ ] ChatBot 接入 systemd（现在 nohup 跑，Oracle 重启会丢）
- [ ] 前端 `/feed` 页面展示 `recommendation` 中的 "来自 Discord @xxx" 前缀，做为提交源标签
- [ ] 域名黑名单机制（目前只有白名单 + AI flag 兜底，没有硬黑）
- [ ] FLAGGED 邮件改 HTML 样式（当前纯文本）
