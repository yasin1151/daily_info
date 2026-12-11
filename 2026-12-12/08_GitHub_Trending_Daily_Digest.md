
# GitHub Trending 日报 · 2026-12-12

今天热榜的结构和昨天不同：前排出现了一批「给 agent 立规矩」的 skill 类仓库（Ponytail、Cloudflare 安全审计 skill、卡兹克 skill 合集、Salesforce skill 库），加上一个模型路由器和一套把 Xcode 搬到 Linux 的工具链。下面先讲今天真正的新面孔（AI / Agent 方向优先），最后附昨日已推、今天仍在榜的更新。数据取自 GitHub Trending 日榜 + GitHub API，社区反应取自 Hacker News 对应讨论帖。

---

## 1. Ponytail — 让 AI 像「最懒的资深工程师」那样少写代码
- 仓库：DietrichGebert/ponytail（JavaScript，MIT，209,355 stars，今日 +645）
- 简介：一个装在 coding agent 里的 skill，角色设定是「公司里资历比版本控制还老的那个资深开发」：你给他五十行，他不说话，把它换成一行。Ponytail 5 重写后的自报数据是：代码量 -53%、耗时 -41%、成本 -26%、token -45%，同时高风险逻辑带测试的比例 98%（不用它时 68%）。基准是在 Claude Code 里跑 39 个任务，其中包含一个真实的 FastAPI + React 仓库，模型 Opus 5.5，每项 5 次。作者强调规则从来不是「token 最少」，而是「只写任务需要的东西，但绝不砍验证、错误处理、安全和可访问性」——代码短是结果，不是目标。39 个任务之外还单独测了 6 个安全任务（SQL 注入、路径穿越、伪造 token、限流、畸形 CSV 行、缓存），30 次全过。
- 社区反应（HN 首发讨论 98 分）：最尖锐的质疑来自 u/9NRtKyP4：「为一个 prompt 搞这么大一个仓库，这不就是新的 leftpad 吗？」u/donatj 附议，说整套东西本质上就是几条规则加一堆针对各插件系统的样板，自己一句 prompt 就能代替。另一派是实用派：u/usernamed7 看到 README 里「你要个日期选择器 → 就写 `<input type="date">`」直接说「这就是我」；u/Neywiny 说本地模型和免费模型「特别爱干这个 skill 明确禁止的事」，比如给一个无参函数套个无参 lambda 再调用。也有老工程师视角的保留：u/wiradikusuma 指出真正的资深工程师能这么干是因为有经验和上下文，「`<input type="date">` 在这个场景够用，另一个场景可能要更花哨的」。
- 为什么值得关注：这是目前把「反过度设计」写成可加载指令集里传播最广的一个（20 万星，6 月建仓到现在），争议点也很典型——批评者说它是个 prompt 撑起的大仓库，支持者说 agent 确实需要被明确禁止加戏。真要用，建议只取它的规则文本，别把整套插件骨架拖进项目。
- 链接：https://github.com/DietrichGebert/ponytail

## 2. Cloudflare security-audit-skill — 把 agent 变成安全审计员
- 仓库：cloudflare/security-audit-skill（JavaScript，85,163 stars，今日 +453，fork 5,874 / open issue 161）
- 简介：Cloudflare 官方开源的 coding agent skill。用法就是在仓库里对 agent 说「security audit this codebase」或「security review of this branch against main」，agent 会自己选工作流、读代码，并在真正起 agent 之前告诉你它打算跑什么、起几个 agent、跑多久、花多少钱。深度模式是六阶段、多个隔离 agent 在沙箱里复现漏洞。产出是一份缺陷报告，每条带攻击路径、影响、修复建议，以及第二个独立 agent 的复核结论；只有仓库外信息才能回答的问题会单独列给 owner。它是 Cloudflare 内部「漏洞发现 harness」的起点版本，那套东西后来长成了跨机群的多阶段系统，这个 skill 是单仓版。
- 为什么值得关注：这是少见的把成本直接写进 README 的 agent 产品——中等规模仓库完整审计 1-2.5 小时、$17-51（medium 强度），小仓库 20-40 分钟。作者还明确写了两条限制：默认模式不执行代码，所以结论是「强线索」而不是「证明」，动手前要自己确认；同一份代码跑两次找出的缺陷不一样，重要代码建议跑两遍再合并结果。这两句比任何营销文案都更有信息量。
- 链接：https://github.com/cloudflare/security-audit-skill

## 3. xtool 2.0 — 不用 Mac 也能构建 iOS 应用
- 仓库：xtool-org/xtool（Swift，17,454 stars，今日 +531，open issue 142）
- 简介：跨平台 Xcode 替代品，用 SwiftPM 在 Linux、Windows（WSL）、macOS 上构建并部署 iOS 应用，签名、安装、调用 Apple Developer 服务都能在命令行完成。2.0 beta 新增了热重载、直接构建 Xcode 工程、以及编译 macOS 应用。
- 为什么值得关注：它解决的是很具体的一类摩擦——CI 里想跑 iOS 构建就必须有一台 macOS runner。虽然今天热榜把它归到开发工具而不是 AI，但对做 agent 工具链的人有直接价值：给 agent 一个能在 Linux 容器里跑的 iOS 构建闭环。HN 上 2025 年的首发帖拿过 195 分，是老项目的二次冲榜，不是新东西。
- 链接：https://github.com/xtool-org/xtool

## 4. ai-money-maker-handbook — 中文 AI 副业合集，一天涨 1,312 星
- 仓库：XiaomingX/ai-money-maker-handbook（CSS，12,096 stars，今日 +1,312，今日新增第二高）
- 简介：不是代码项目，是中文「兼职赚钱方案博物馆」：AI 副业案例、工具、平台、跨境出海技术栈、独立开发者项目清单，外加一整套写给 0-1 岁创业者的商业基础文章（MAU/ARR/PMF、SAFE、LTV/CAC、烧钱率、ESOP、PLG 与 SLG）。开篇给的四条建议是「做内容搞流量、卖铲子而非挖金子、不想花钱就花时间、做资产而不是卖时间」。
- 为什么值得关注：昨天它 +1,193，今天 +1,312，连续两天高位，说明中文圈对「用 AI 赚钱」的注意力还在加速，而榜单上真正在涨的工程类项目增速反而更慢。当作情绪指标看，不当技术项目看。
- 链接：https://github.com/XiaomingX/ai-money-maker-handbook

## 5. khazix-skills — 中文作者自用的 7 个 AI Skill 合集
- 仓库：KKKKhazix/khazix-skills（Python，23,447 stars，今日 +175，open issue 仅 9）
- 简介：「数字生命卡兹克」把自己每天在用的 skill 开源了，遵循 Agent Skills 开放标准，Claude Code、Codex、Qoder、Kimi Code、iFlow、CodeBuddy、Cursor 等 40+ 支持该标准的 agent 都能装。七个：agent-cast（把你电脑上装的其他 AI 叫过来一起出方案、干活、审改动）、leader（把一句模糊想法收敛成清晰目标，让 agent 自己跑几小时）、storage-analyzer（一句话扫全机磁盘、三色分级、网页上一键移废纸篓）、aihot（让 agent 一句话拿到 aihot.news 的每日 AI 日报，无需 API key）、neat-freak（干完活跑 `/neat`，对齐项目文档、CLAUDE.md、agent 记忆并审计规则有没有被执行）、hv-analysis（横纵分析法，输出万字 PDF 研究报告）、khazix-writer（用作者本人的口吻写公众号长文）。
- 为什么值得关注：skill 生态目前最大的问题是「英文圈的 skill 都在解决英文圈的工作流」，这个合集补的是中文内容生产 + 多模型协作这一段。作者自己的定位也很克制——「都是在自己项目里跑通了一段时间，确实省事，才搬出来」。
- 链接：https://github.com/KKKKhazix/khazix-skills

## 6. sf-skills — Salesforce 官方 agent skill 库，今天突然起量
- 仓库：forcedotcom/sf-skills（Python，1,504 stars，今日 +213，昨天仅 +4）
- 简介：Salesforce 官方的 skill / plugin 库，覆盖 Agentforce agent、Lightning 应用、Flow、Apex、SOQL、LWC、UI bundle、对象与字段、权限集；builder plugin 还把 agent、hook、command、MCP server 一起打包，各客户端按 manifest 加载自己支持的部分。针对 Agentforce Vibes 优化，但任何支持 skill 的 AI 工具都能用。
- 为什么值得关注：从 +4 跳到 +213，是典型的「企业内部推广落地」曲线，不是社区自发传播。对做企业 agent 的人来说，这份库的价值在于它把一整套 CRM 平台的领域知识（对象权限、Apex 边界、Flow 编排）变成了 agent 可读的指令，这也是今年 agent 落地最缺的一层。
- 链接：https://github.com/forcedotcom/sf-skills

## 7. Weave Router — 每个请求挑一个模型，用换 endpoint 的方式省 40-70%
- 仓库：weave-os/router（Go，6,009 stars，今日 +93，open issue/PR 523）
- 简介：一个代理，为每个 API 请求选模型，兼容 Anthropic、OpenAI、Gemini 三家协议，可直接接 Claude Code、Codex、Copilot、OpenCode、Pi（`npx @weave-os/router --claude`）。策略是 HMM 分类器，从已启用的模型里挑，支持流式、tool call、视觉。可自托管带自己的 key，也可以用官方托管版（另有 $10/月的 Weave Max）。
- 社区反应（HN 首发 216 分，创始人在场回复）：最强的一击是缓存成本。u/stpedgwdgfhgdd 直接问：「这些路由器我不理解的是，你会多出一堆 cache miss（5 分钟 TTL）。而如果用缓存是关键的，那这个路由器在开发时到底怎么换算成钱？」创始人 u/adchurch 承认这点并说路由器是 cache-aware 的：「一旦开始用一个模型，切到另一个模型的阈值会更高，因为 cache miss 的额外成本要值得省下的钱或换来的质量。」u/alansaber 顺势推断「那实际上你只在两个模型之间路由」，创始人回：主 agent loop 通常 1-3 个模型，但 subagent 有全新的上下文窗口，路由自由度更大。另一派直接否定路由本身：u/echelon 说「或者根本不路由，实际做法是选一个用到 API 挂掉或者性能出问题为止」，u/port11 则用产物化工作流替代路由——Opus 出计划，交给 Pi 上的 M3 跑（99.9% 缓存命中），Pi 再写总结文件回给 Opus 审查。
- 为什么值得关注：模型路由的经济学不成立在「省单价」，成立在「subagent 和简单会话可以降档」。这个讨论把关键约束（缓存 TTL）摆到了台面上，接之前先算一下自己的 cache 命中率。另外它 523 个 open issue/PR 对 6 千星来说偏高，观望一下稳定性。
- 链接：https://github.com/weave-os/router

## 8. PraisonAI — 完全离线的 agent 框架（今日几乎没动）
- 仓库：MervinPraison/PraisonAI（Python，10,038 stars，今日 +24）
- 简介：跑在自己电脑上、可以完全离线的 Python agent 框架：teams / workflows / memory / tools，另有 bot（Telegram、Discord、Slack、WhatsApp 常驻）和 code（终端里读改代码）。面向受监管行业那套「先在自己模型上跑，通过测试才迁移」的私有 AI 流程。
- 为什么值得关注：它是这个方向里的老项目（2024 年 3 月建仓，2M+ 下载、600+ 次发布），今天只涨 24 星，属于惯性在榜。放进来是因为它是「数据不出内网」这条需求线里少数还在维护的框架；如果你只是想要离线 agent，它是候选之一，但没有今天的新闻性。
- 链接：https://github.com/MervinPraison/PraisonAI

---

## 昨日已推、今日仍在榜（只更新数字）

- **LangBot**（23,003，+1,555，今日新增全场第一）：多渠道 IM agent 编排，昨天 +845，今天翻倍。企业侧需求还在放大。https://github.com/langbot-app/LangBot
- **Hindsight**（70,786，+1,288）：会学习的 agent 记忆系统，昨天全场第一，今天第二。https://github.com/hindsightai/hindsight
- **GPUI**（5,376，+1,078）：Zed 那套 Rust GPU UI 框架，连续第二天大涨，Rust 桌面端少见的热度。https://github.com/zed-industries/gpui
- **World Monitor**（92,908，+673）：全球情报看板 + MCP server，AGPL 注意商用条款。https://github.com/koala73/worldmonitor
- **Context Mode**（36,755，+469）：把工具输出挡在 agent 上下文之外的本地插件。https://github.com/mksglu/context-mode
- **MiniMax Code**（3,321，+413）：国产 coding agent 的完整 harness（TUI/CLI/SDK/ACP + Bunny 多工作线协调）。https://github.com/MiniMax-AI/minimax-code

---

**今日一句话**：今天的热榜不奖励「更大的模型」，奖励「给 agent 立规矩」——Ponytail 教它少写、Cloudflare 教它审自己、卡兹克和 Salesforce 把各自领域的工作流固化成 skill。同时榜单在提醒一件事：skill 类项目的争议从来不是功能，而是「几条规则值不值得一个仓库」。

已读标记：4 条新条目（khazix-skills / PraisonAI / weave-os/router / PathOfBuilding-PoE2）已标记完成，追踪列表当前无未读。
