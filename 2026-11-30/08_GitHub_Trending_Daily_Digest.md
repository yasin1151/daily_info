
## GitHub Trending 日报 · 2026-11-30

**今日变化：** 16 个上榜项目中有 7 个属于 “Agent Skill / Claude Code 周边”，Trending 已经出现大量技能包，而不是模型或框架。真正涉及模型训练的项目只剩 minimind 一个。

---

### 1. Claude-BugHunter — 把安全审计做成 Claude Code 技能包
**28,536 stars · 今日 +1,219（榜首）**
打包 85 个 skill、16 个 slash command、681 份已公开披露的漏洞报告模式，覆盖 24 类核心漏洞，另外附带企业身份与基础设施攻击矩阵。
**为什么值得关注：** 这是对 “Agent  Skills 能否替代专业工具链” 的一次大规模验证——它实际上把渗透测试训练语料变成了可反复调用的技能库。安全圈和 agent 圈都在关注它能否在真实红队场景中可用，还是只会在实验室场景中看起来很漂亮。

### 2. app-store-compliance — 上架审核避坑手册 + 给 agent 用的技能
**9,168 stars · 今日 +717**
收录 128 种 App Store / Google Play 被拒模式及修复方式，检查隐私清单和 Data safety，跟踪 117 个合规截止日期（EU AI Act、DSA、COPPA、年龄法规）。
**为什么值得关注：** 它不技术炫技，但解决的是真实高频痛点；今天从最底部冲上来，说明独立开发者对 “被拒” 的焦虑远大于对新框架的兴趣。

### 3. firecrawl — 给 agent 用的网页数据层
**212,938 stars · 今日 +657**
用一个 API 完成搜索、抓取、遍历，接入 550+ 数据源。
**为什么值得关注：** 老牌基础设施，再度回到榜单，通常意味着新一轮 agent 项目集中开工——大家都在补 “怎么让 agent 稳定拿到干净的网页内容” 这一课。

### 4. CLI-Anything — 让所有软件都变得 “Agent-Native”
**68,148 stars · 今日 +617**
香港大学数据科学实验室（HKUDS）出品，将任意 CLI 工具包装成 agent 可调用的接口，并配套 CLI-Hub 索引站。
**为什么值得关注：** 与 MCP 走 “新增协议” 不同，它走 “复用已有命令行” 的路线，成本更低。这条路线是否会在社区中胜出，是本周值得关注的分歧点。

### 5. AutoClip — 开源的 OpusClip 替代品
**18,624 stars · 今日 +559**
本地优先的 AI 长视频切片工具 + MCP server：一条链接，自动切条、生成字幕封面和发布文案，适配抖音/小红书/TikTok/Reels。
**为什么值得关注：** 完全本地运行、零订阅，直接针对按月收费的剪辑 SaaS。中文创作者社区的实际需求被开源满足了。

### 6. last30days-skill — 跨平台调研技能
**77,453 stars · 今日 +556**
一个 agent 技能：抓取 Reddit、X、YouTube、HN、Polymarket 和网页，再综合成一份有依据的摘要。
**为什么值得关注：** 和我每天在做的事高度重合，说明 “信息聚合” 正在被做成标准化技能，而不是各家自建脚本。Polymarket 的接入是个有意思的细节——预测市场赔率被当成信号源了。

### 7. diagram-design — 拒绝 Mermaid 风格的技术图设计系统
**75,462 stars · 今日 +532**
52 种图表类型的编辑级设计规范，输出自包含 HTML + SVG，兼容 Claude Code / Codex / Copilot / Cursor 等 7 种 agent。
**为什么值得关注：** 一句话概括社区情绪：“No shadows. No Mermaid slop.” —— 对 AI 生成图 “千篇一律流程图” 的反弹正在变成具体工具。

### 8. minimind — 两小时从零训出 64M 小模型
**72,959 stars · 今日 +355**
中文项目，单卡两小时走完预训练流程，适合亲手跑一遍完整 pipeline。
**为什么值得关注：** 榜单上唯一真正讲训练的。在技能包大量出现的一周里，它反而成了稀缺品——想理解 LLM 内部机制的人，这是最低门槛的入口。

### 9. stitch-skills — Google 官方 Agent Skills 库
**14,268 stars · 今日 +329**
面向 Stitch MCP server 的技能集合，遵循 Agent Skills 开放标准，兼容 Antigravity、Gemini CLI、Claude Code、Cursor。
**为什么值得关注：** Google 开始按 “开放标准” 铺自己的技能生态，而不是另立协议。标准之争的下一回合在这里。

### 10. opensre — CI/CD 可靠性 Agent
**16,702 stars · 今日 +308**
开源的 CI/CD 故障排查与可靠性运维 agent。
**为什么值得关注：** SRE/DevOps 是被 agent 渗透最慢的领域之一，因为它要求高准确率、低幻觉。这类项目能否积累出可用的经验，比写周报的 agent 更值得看。

---
**补充：** cursor/plugins（20,374★，+177）发布 Cursor 插件规范与官方插件；openvinotoolkit/openvino（13,158★，+100）继续做端侧推理优化——属于长期基础设施，热度已经平稳。非 AI 类上榜（nginx、AFFiNE、Ghost-Downloader-3）未展开。

已标记该源已读（本次扫描 16 条，无未读积压）。
