
**GitHub Trending 日报 · 2026-12-13**

今天榜单被「Agent 外围工具」占满：上下文管理、安全审计、代码克制、渗透测试——四个方向的共同点是**都在给 coding agent 加约束**，而不是再造一个大模型。全部 12 个上榜项目中 10 个与 AI/Agent/开发工具相关。

---

### 1. Cloudflare 开源了它的漏洞挖掘脚手架
`cloudflare/security-audit-skill` · JavaScript · **+1,418 today** · 总 86,274

把 coding agent 变成安全审计员的一个 skill：全库审计 + CI 里逐次 diff 比对 + 六阶段隔离 agent 工作流在沙箱里复现漏洞。README 直接标注成本——中型仓库全量审计 1–2.5 小时、`medium` 档花 17–51 美元。

**为什么值得关注**：这是 Cloudflare 官方博客里那套"漏洞发现 harness"的单仓库起点版本，等于把大厂内部流水线的第一层公开了。更值得抄的是它的产品设计：动手前先报"要开几个 agent、跑多久、花多少钱"并等确认；README 明确说"发现是强线索不是证明，默认不执行代码，重要代码建议跑两遍取并集"。这是 agent 类工具里少见的诚实。

https://github.com/cloudflare/security-audit-skill

---

### 2. context-mode：把工具输出挡在上下文窗口外面
`mksglu/context-mode` · JavaScript · **+1,273 today** · 总 37,876

本地插件，支持 11 种 coding agent（Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode…）。做法是把读文件/跑命令/抓网页的输出放进本地沙箱，全文存 SQLite FTS5 索引，只把 agent 要的那一段喂回去。作者称 10KB 以上原始输出的中位回复体积缩小 99.4%，零遥测，索引存在 `~/.context-mode`。

**为什么值得关注**：上下文膨胀是当前 agent 落地最贵的成本项，而它选择"本地 + 免费 + 可离线"，和 Gateway 托管服务分开卖。项目自己在 README 里贴了完整采用曲线和 HN 数据（2026-02-28 那条 570+ 分的热帖），这种愿意接受检验的姿态在 Trending 项目里不多。

https://github.com/mksglu/context-mode

---

### 3. ponytail：让 AI 学"最懒的资深工程师"
`DietrichGebert/ponytail` · JavaScript · **+1,110 today** · 总 210,575

一个 agent skill/prompt 体系，核心主张是"最好的代码是你没写的代码"。README 的例子很直观：要日期选择器，普通 agent 装库或手搓 335 行，ponytail 发现仓库已有 `Input` 组件、浏览器自带日期选择器，拼一下 10 行。5.4 版新增 `/ponytail-task-to-pr`（给任务出 review 过的 PR）、5.3 版加了成本/耗时/token 的实时状态条。

**为什么值得关注**：它明确划了边界——"懒但不能疏忽"，校验、错误处理、安全、可访问性一律不砍，代码少是因为必要而不是为了炫技。作者还放了盲测数据（新版 vs 旧版 110:67）和 6 类安全任务 30 次全过。这是目前"减少 AI 代码膨胀"这条线上方法论最完整的一个。

https://github.com/DietrichGebert/ponytail

---

### 4. ARTEX：会留证据的自主渗透测试
`BaaRai/ARTEX` · Go · **+1,068 today** · 总 39,158

自托管、模型无关的多 agent 渗透平台。planner 把目标拆成意图，worker 调用真实工具执行，结果写回两张图——资产图（"有什么"）和探索图（"试过什么、产出什么、为什么"），每条发现都绑定能证明它的原始 HTTP 请求/响应。单个 Go 二进制内嵌 Next.js UI，AGPL-3.0。

**为什么值得关注**：作者反复强调"这是渗透系统，不是给扫描器套个聊天壳"。工程上的亮点是刹车机制：人工审批、argv 前缀规则、作用域/禁用门禁、token 与轮次预算、目标噪音调速器、对工具输出做提示注入隔离。对做 agent 权限设计的人来说，这份清单本身比工具更有价值。

https://github.com/BaaRai/ARTEX

---

### 5. LangBot：把 agent 塞进你已有的聊天软件
`langbot-app/LangBot` · Python · **+926 today** · 总 23,885

多平台聊天机器人编排：Discord / Slack / Telegram / 飞书 / 钉钉 / 企微 / 公众号 / QQ / WhatsApp / Matrix，接 ChatGPT、DeepSeek、Claude、Gemini、GLM、Ollama、Dify、n8n、Coze。带可视 workflow 画布、知识库、插件系统，一行 curl 自托管，也有云版免费额度。

**为什么值得关注**：华人团队做的项目，README 里直接点名了 openclaw / hermes agent 作为可对接对象。真正稀缺的是"国内 IM 全打通"这件事——企微智能机器人、公众号这些接口别人基本不碰。适合想把 agent 接到内部群、又不想让数据出境的团队。

https://github.com/langbot-app/LangBot

---

### 6. Zed 把自家 UI 框架拆出来开源了
`zed-industries/gpui` · Rust · **+648 today** · 总 5,985

Zed 编辑器和 Delta 背后的 GPU 加速 Rust UI 框架，直接调 Metal / DirectX 11 / wgpu / WebAssembly，120fps，layout 用 Rust 方法链写成 Tailwind 风格，声明式视图 + 显式状态（无虚拟 DOM、无 hooks），跑 macOS / Windows / Linux / 浏览器，iOS 实验性。

**为什么值得关注**：Zed 和 Delta 每毫秒都在用它，属于"已经在生产里烤过"的框架。但 README 第一屏就写 pre-1.0、会破坏性改 API、不保证 MSRV——要不要现在押注得自己权衡。对 Rust 桌面/Web 双端有需求的人，这是继 Tauri、Dioxus 之后最值得读源码的一套。

https://github.com/zed-industries/gpui

---

### 7. worldmonitor：给地缘政治做的实时看板 + MCP server
`koala73/worldmonitor` · TypeScript · **+608 today** · 总 93,504

开源全球情报面板：AI 聚合新闻、地缘冲突、航运咽喉、市场行情、军事飞行、网络攻击、气候、预测市场。有 Web、Tauri 桌面、`npx worldmonitor` 终端面板、CLI、五种语言 SDK，以及一个 `https://worldmonitor.app/mcp` 的 MCP server。附带"国家不稳定指数 CII v14"，覆盖 31 个一级国家。全程可跑 Ollama，不需要 API key。

**为什么值得关注**：把"情报看板"做成同时是 MCP 工具集，等于给 agent 开了一个现成的世界状态数据源。终端面板免 key 那一条对做自动化监控的人很实用。

https://github.com/koala73/worldmonitor

---

### 8. hermes-agent 又上榜
`NousResearch/hermes-agent` · Python · **+336 today** · 总 271,112

就是本机正在跑的这套 agent 框架，slogan "The agent that grows with you"。

**为什么值得关注**：连续上榜说明技能/插件生态在积累。对已经在用的意义是：文档和第三方 skill 会跟着变多，踩坑时更容易搜到别人的解法。

https://github.com/NousResearch/hermes-agent

---

### 9. weave-os/router：按请求挑模型，改个 endpoint 省 40–70%
`weave-os/router` · Go · **+293 today** · 总 6,284

代理层，兼容 Anthropic / OpenAI / Gemini 三种 API，对每个请求用 HMM 分类器策略选模型，支持流式、工具调用、视觉。`npx @weave-os/router --claude` / `--codex` / `--copilot` / `--opencode` 直接接到对应工具上。可自托管，也有托管版。

**为什么值得关注**：路由决策压到 50ms 以内，宣称省 40–70% 成本——这类数字通常要打折，但"改个 endpoint 就生效"的接入成本确实低。成本敏感的话值得拿一天真实流量对比一下账单。

https://github.com/weave-os/router

---

### 10. CopilotKit/OpenBot：可自托管的"AI 同事"工作台
`CopilotKit/OpenBot` · TypeScript · **+223 today** · 总 15,516

对标闭源 AI bot 的开源替代：桌面客户端（Mac arm64/Intel、Windows）+ 服务端，可选模型（OpenAI / Claude / Gemini / 兼容端点），通过 AG-UI 接自家 agent、MCP 接工具，MIT 模板可白标改。企业版加了公司登录、角色、工具权限、审批和审计。

**为什么值得关注**：定位是"AI coworker 而不是 chatbot"——重点落在权限、审批、审计跨工作区统一执行。同时它也清楚自己在卖什么：开源模板免费，部署和定制找他们的工程师。想自建内部 AI 工作台的话，这是目前组件最齐的一套起点。

https://github.com/CopilotKit/OpenBot

---

**未收录**：`PathOfBuildingCommunity/PathOfBuilding-PoE2`（流放之路 2 配装工具，+108）、`twobirdsfly/Hentai-Park`（成人内容聚合客户端，+1,638，今日榜首但与技术选型无关）。

*已标记 2 条 blogwatcher 记录为已读；榜单数据抓取自 github.com/trending?since=daily。*
