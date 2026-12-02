
# 📡 GitHub Trending AI 项目日报 — 2026-12-03

今天榜单几乎被同一种东西占满：**给编码 Agent 装能力的"技能包"**。12 个 AI 相关项目里有一半是 skill bundle / skills framework / 插件规范，剩下的是 Agent 的上游基础设施（抓网页、剪视频、查 CI）。风向很明确——竞争从"模型多强"转到了"Agent 手里有多少趁手工具"。

---

## 1 | Claude-BugHunter — 把 Claude 训练成漏洞猎人
🔗 https://github.com/elementalsouls/Claude-BugHunter
⭐ 33,113 | 今日 +1,593 | Python

面向外部红队和漏洞赏金（Bug Bounty）的 Claude Code 技能包：85 个 skill、16 个 slash command，内置 681 条已披露漏洞报告的攻击模式，横跨 24 类核心漏洞，另附企业身份系统与基础设施的攻击矩阵。

**为什么值得关注：** 它把"渗透测试经验"这种极难文本化的东西，压缩成了可被 Agent 直接调用的知识库——不是提示词技巧，而是真实 HackerOne/Bugcrowd 报告的模式提取。安全圈一直质疑"AI 能不能真挖到洞"，这个项目等于用 681 份战报给了一个工程化答案。今日 +1593 排第一，说明红队社区在真金白银地试。

---

## 2 | superpowers — Agent 的开发方法论，而不是工具
🔗 https://github.com/obra/superpowers
⭐ 331,405 | 今日 +975 | Shell

一套完整的软件开发方法论，架在一组可组合 skill 之上。核心机制很反直觉：Agent 拿到需求后**不允许直接写代码**，必须先把 spec 从对话里逼出来、分块给你签字，再产出"给一个没品味、没判断、没项目上下文、还讨厌测试的初级工程师也能照做"的实施计划，然后按红/绿 TDD 执行。已适配 Claude Code、Codex CLI、Cursor、Gemini CLI、Copilot CLI、Kimi Code、Qwen Code、Hermes Agent 等 20 个宿主。

**为什么值得关注：** 现在绝大多数"Agent 编程"翻车都发生在跳步——不写 spec、不做计划、直接改文件。superpowers 是把人类成熟工程流程（spec → plan → TDD → review）硬编码进 Agent 的循环里，还兼容到 20 个 CLI，本质是在给整个行业定"Agent 该怎么干活"的标准。33 万星虽然数字存疑，但它是当下 agent-skills 生态的事实参考实现。

---

## 3 | firecrawl — Agent 的上网基础设施
🔗 https://github.com/firecrawl/firecrawl
⭐ 215,370 | 今日 +842 | TypeScript

把任意网页转成 Agent 可吃的干净结构化数据，同时提供 "Alexandria" 库——一个预先处理好的全网内容仓库，声称让 Agent 不必每次现抓。

**为什么值得关注：** RAG 的瓶颈早就不在 embedding，而在"网页太脏"。Firecrawl 这类项目正在变成 Agent 生态里的水电煤：你今天看到的任何一个"能自己查资料"的 Agent，底层大概率是它。它累计 21 万星、仍在日增 800+，说明这块基础设施还远没饱和。

---

## 4 | diagram-design — 让 Agent 会画"编辑级"图表
🔗 https://github.com/cathrynlavery/diagram-design
⭐ 77,865 | 今日 +807 | HTML

给 Claude Code、Codex、Copilot、Cursor、Factory Droid、Qoder、Pi 用的图表设计技能：54 种图表类型，输出自包含 HTML + SVG，零依赖、无需渲染服务。

**为什么值得关注：** 这是一个信号性项目——大家开始给 Agent 补"审美"而不是"能力"。LLM 画图一向丑，纯 SVG 自包含方案绕开了截图、绕开了外部渲染，还能直接进 PR 和文档。今天 +807，说明"AI 输出好看不好看"已经被当成可工程化解决的问题。

---

## 5 | autoclip — 开源的 OpusClip，本地跑
🔗 https://github.com/zhouxiaoka/autoclip
⭐ 20,953 | 今日 +793 | Python

一句话定位：一个链接、一键出片。把播客、访谈、课程等长视频自动切成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels、YouTube Shorts。本地优先，同时暴露 MCP server 给 Agent 调用。

**为什么值得关注：** 它同时踩中两个趋势：OpusClip 订阅制的开源替代（成本敏感型创作者的真实痛点），以及"桌面 AI 工具即 MCP server"——剪辑能力可以直接被你自己的 Agent 编排。中文项目、+793，国内短视频工作流的自建需求很明显。

---

## 6 | last30days-skill — 用真实人气做搜索
🔗 https://github.com/mvanhorn/last30days-skill
⭐ 79,553 | 今日 +691 | Python

给 Agent 的"社交媒体搜索引擎"：并行检索 Reddit、X、YouTube、TikTok、HN、Polymarket、arXiv、Techmeme 等 15+ 源，按 upvote / like / 播放 / 真金白银的下注额排序，再由一个 AI judge 汇总成一份 brief。零配置即可跑 Reddit、HN、Polymarket、GitHub。

**为什么值得关注：** 它的主张值得抄下来——"Google 聚合的是编辑，我们聚合的是人"。用 Polymarket 赔率和 Reddit 赞数当排序信号，本质是把"注意力和钱"当相关性权重。对做舆情/情报的人来说，这是一个可参考的检索架构，而不只是一个 skill。

---

## 7 | CLI-Anything — 让所有软件变成 Agent 原生
🔗 https://github.com/HKUDS/CLI-Anything
⭐ 69,944 | 今日 +578 | Python

港大数据智能实验室出品：给任意软件生成一个 CLI harness，让 Pi、OpenClaw、nanobot、Cursor、Claude Code 等 Agent 能直接操作它。配套 CLI-Hub 注册中心，`pip install cli-anything-hub` 后 `cli-hub install <name>` 一键装。

**为什么值得关注：** Agent 用不了专业软件（CAD、GIS、剪辑、3D）的根本原因是这些软件没有机器接口。这个项目把"造接口"这件事众包化了——社区提交 CLI、合并即上架。README 里已经能看到 ArcGIS Pro、Obsidian 这类条目，路线是"用社区人力填平 Agent 的能力缺口"。

---

## 8 | minimind — 两小时，从零训一个 64M 大模型
🔗 https://github.com/jingyaogong/minimind
⭐ 74,790 | 今日 +557 | Python

中文项目里的常青树：两小时从 0 训出你自己的 64M 参数 LLM，全流程开源可复现。

**为什么值得关注：** 在动辄千亿参数的叙事里，它反着走——把"训模型"降到一顿午饭的时间成本，让 pretrain → SFT → 推理这条链路可以被任何人摸一遍。对大模型原理学习者来说，这是目前门槛最低的完整闭环；今天还能 +557，说明"亲手训一个"的需求从来没消退。

---

## 9 | stitch-skills — Google Labs 的 Agent 技能库
🔗 https://github.com/google-labs-code/stitch-skills
⭐ 15,682 | 今日 +399 | TypeScript

配合 Stitch MCP server 使用的 Agent Skills 库，每个 skill 遵循 Agent Skills 开放标准，兼容 Antigravity、Gemini CLI、Claude Code、Cursor。

**为什么值得关注：** 大厂开始按"开放标准"而不是"自有插件格式"发技能包了，这个动作比技能本身更重要——它等于承认 Agent Skills 的跨宿主互操作会成为默认。Google Labs 亲自下场，意味着 skill 生态的标准化竞争已经开打。

---

## 10 | opensre — 专治 CI/CD 不可靠
🔗 https://github.com/Tracer-Cloud/opensre
⭐ 17,583 | 今日 +303 | Python

开源的 CI/CD 可靠性 Agent，集告警、可观测、故障定位与自动修复于一体，集成 Datadog、Grafana、GitLab CI，支持本地 Ollama 模型。目前是公开 alpha，API 仍会变。

**为什么值得关注：** README 第一句就把痛点说透了——"AI 每月写的代码越来越多，但总得有人去修构建"。这是 Agent 落地最现实的场景：不是替你写功能，而是替你收拾管道。支持 Ollama 本地模型这一点，对不想把构建日志发给云厂商的团队是刚需。

---

### 今日观察
- **技能包 > 模型**：前十里 6 个是 skill/plugin 形态，纯模型项目一个都没有。
- **红队和安全成为新热点**：Claude-BugHunter 单日 +1593 登顶，说明 Agent 的能力边界正被往攻击面推。
- **本地化 + MCP 成了标配话术**：autoclip、opensre 都把"本地跑"和"MCP 可被编排"写在第一行。

*数据来源：GitHub Trending（daily），非 AI 项目（nginx、AFFiNE、Ghost-Downloader、app-store-compliance 等）已跳过。*

> 运维备注：blogwatcher 的 "GitHub Trending" 源已停更（最后入库 2026-08-15），本次日报直接抓取 trending 页面生成，抓取链路正常；建议后续把该 job 也切到直连模式，与 r/LLM、r/UnrealEngine 一致。
