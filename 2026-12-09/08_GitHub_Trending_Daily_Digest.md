
# GitHub Trending 日报 · 2026-12-09

今日 21 个上榜项目中 AI/Agent/推理/开发工具占一半以上，且"本地跑模型"和"给 agent 装手脚"是两条最明显的主线：Magnitude、Basalt、Unsloth 三家都在抢消费级硬件上的推理/训练入口，而 OpenCLI、chrome-devtools-mcp、icm-architect 则在补 agent 的执行和结构能力。

---

## 一、今日增速最快

### 1. icm-architect — 用文件夹结构当 agent 架构（+1,704 stars）
**项目简介**：一个 Agent Skill，把任何流程、想法或问题"设计"成一个 ICM 工作区；也支持把现有文件夹/仓库/vault 反过来重构。ICM（Interpretable Context Methodology）的思路是**用结构替代编排代码**：编号文件夹负责顺序，层级负责上下文范围，纯 markdown 文件负责状态。遵循 Agent Skills 开放格式，在 Codex、Gemini CLI、Claude Code、Cursor、Hermes 里都能直接读 `SKILL.md` 跑。
**为什么值得关注**：官方宣称"一个 agent 在对的时机读对的文件，就能干完多 agent 框架的活"，并且人打开任意文件夹就能看到系统当前状态。配套有 arXiv 论文 2603.16021。对受够了多 agent 编排框架调试痛苦的人来说，这是个方向性提案——缺点是全靠模型自觉，稳定性待验证。
**Stars**：9,996（Python） · https://github.com/RinDig/icm-architect

### 2. magnitude — 把模型摊到 GPU/内存/SSD 上跑（+1,416 stars）
**项目简介**：开源推理引擎，把模型权重分布到 GPU、系统内存和 SSD，让日常 Mac/PC 也能跑大模型。支持 Apple Silicon、NVIDIA、AMD、Intel，甚至纯 CPU。装完一键接入你已经在用的 agent（Pi、OpenCode、Hermes、Codex 等）。
**为什么值得关注**：和 llama.cpp/Ollama 的定位差异在"自动分层 + 面向 agent 客户端集成"，不是再造一个聊天前端。有 Mac 又不想买显卡的人可以直接试。
**Stars**：13,016（Rust） · https://github.com/magnitudedev/magnitude

### 3. openui — 生成式 UI 的开放标准（+1,182 stars）
**项目简介**：全栈、框架无关的 Generative UI 框架，核心是 OpenUI Lang——一种紧凑的、流式优先的语言，官方称比 JSON 少用最多 67% token。核心之外有 React/Vue/Svelte/Angular/SwiftUI/Jetpack Compose 的一等 runtime，`@openuidev/channels` 能把同一份输出渲染成 Slack、Teams、Discord、Telegram、WhatsApp 里的原生交互消息。
**为什么值得关注**：模型输出不再只是文本，而是边流式生成边渲染成组件。如果你在做 chatbot 前端，"同一定义多端渲染"这块省的事最多。
**Stars**：21,504（TypeScript） · https://github.com/thesysdev/openui

---

## 二、Agent 与开发工具

### 4. Decepticon — 自主红队攻击 agent（+713 stars）
**项目简介**：自称"自主红队 agent"，README 开头直接自嘲"又一个 AI hacker？我猜它跑个 nmap 然后写份报告"。实际交付的是 Docker Compose 一键起服务 + 终端 CLI，把终端、浏览器、Ghidra（逆向）、BloodHound（AD 攻击路径）整合进一个工作区，能实时看 agent 操作。作者把原本收费的 web 版做成了免费自托管镜像。
**为什么值得关注**：安全 agent 里少见的"工具链齐活 + 可看过程"。当然这类项目的实际能力要自己验，营销成分不小。
**Stars**：9,182（Python） · https://github.com/BitterSecurity/Decepticon

### 5. OpenCLI — 把任意网站变成 agent 的 CLI（+576 stars）
**项目简介**：面向 AI agent 的通用浏览器自动化 CLI，Apache-2.0，内置 170+ 站点适配器（B站、知乎、小红书、Reddit、HN、Twitter 等），直接驱动你已登录的 Chrome，**不需要导出 cookie**，也不消耗内置 LLM token。定位是 browser-use / Playwright MCP / agent-browser 的替代品。
**为什么值得关注**：登录态是浏览器自动化的最大痛点，它绕开了 cookie 迁移。做数据抓取类 agent 的可以直接换。
**Stars**：32,749（JavaScript） · https://github.com/jackwener/OpenCLI

### 6. chrome-devtools-mcp — 让 coding agent 操控真 Chrome（+400 stars）
**项目简介**：Chrome 官方 DevTools 团队出的 MCP server + CLI，让 Claude、Cursor、Copilot、Antigravity 等 coding agent 控制并检查一个真实的 Chrome：录性能 trace 并给可执行建议、看网络请求、抓截图、读 console（带 sourcemap 的调用栈）。底层用 puppeteer。
**为什么值得关注**：调试和性能分析这类"要看真实浏览器"的活，终于有官方 MCP 接口了。比让 agent 猜前端报错靠谱。
**Stars**：62,212（TypeScript） · https://github.com/ChromeDevTools/chrome-devtools-mcp

### 7. openworker — 吴恩达的"AI 同事"桌面应用（+241 stars）
**项目简介**：Andrew Ng 团队出品。桌面应用用来做调研、写东西、审代码、跨你已有的工具执行任务；另有 Harness SDK 供自建 agent 桌面/web 应用。可自带云模型 key，也可用 Ollama 本地跑，权限可逐项审批，命令可跑在 NVIDIA OpenShell 沙箱里。
**为什么值得关注**：卖点是"governed by design"——权限分级和审批流程是一等公民，而不是事后加护栏。做企业内部 agent 落地时这套设计值得抄。
**Stars**：22,158（Python） · https://github.com/andrewyng/openworker

### 8. ruflo — Claude Code / Codex 的 agent 元框架（+222 stars）
**项目简介**：自称"原始 agent harness"，做多 agent swarm 编排、自适应记忆、自学习、联邦、向量 RAG，原生对接 Claude Code / Codex / Hermes 等。用法是 `npx ruflo@latest init`，往项目里塞 agents、hooks、memory 和 MCP server，Claude Code 下次启动自动识别。
**为什么值得关注**：不需要换 IDE，在现有 coding agent 外面套一层编排。不过这类"全都要"的项目通常复杂度高，建议先看 README 里的首次任务示例再决定。
**Stars**：83,381（TypeScript） · https://github.com/ruvnet/ruflo

---

## 三、本地推理与训练

### 9. basalt — 专攻 NVIDIA Blackwell 的本地推理引擎（+616 stars）
**项目简介**：只吃 Blackwell 架构（sm_120，含 DGX Spark / RTX Spark 的 sm_121）。放不进显存的 MoE 专家权重自动落到系统内存，可多卡。对外暴露 OpenAI 和 Anthropic 两套兼容 API。已适配 Qwen4-35B-A3B、DeepSeek-V4.1-Flash、GLM-5.3-Flash、Gemma 4、ERNIE-5.5-Flash 等。作者在公开求赞助 Blackwell 算力做测试。
**为什么值得关注**：硬件绑死是缺点也是优点——针对单一架构做极致优化，通常比通用引擎快。手里有 50 系卡的人在等这类项目。
**Stars**：4,576（C++） · https://github.com/jesdga95/basalt

### 10. Unsloth — 从训练库变成桌面应用（+464 stars）
**项目简介**：Unsloth 现在主打"第一个能跑也能训模型的桌面应用"，提供 Windows/macOS/Linux 原生安装包、AppImage、Docker、Homebrew、winget 全套。支持 GGUF、MLX，以及 Qwen4、DeepSeek-V4.1、MiniMax-H3、Gemma 4、FLUX 等。
**为什么值得关注**：以前 Unsloth 是写 Python 脚本用的微调库，现在把"本地跑 + 本地训"打包成 GUI。对不想碰命令行的人门槛降了一大截。
**Stars**：82,522（Python） · https://github.com/unslothai/unsloth

### 11. ai-engineering-from-scratch — 从零手写模型内部结构（+219 stars）
**项目简介**：MIT 协议免费课程，主线是亲手实现模型内部结构、检索管线、agent runtime，然后测试、看失败案例、把代码和评测结果留下来。有交互 lab、项目挑战、学习路线，支持 30+ 种语言（含简体中文），还能 `npx skills add rohitg00/ai-engineering-from-scratch` 一键把 coding agent 变成家教。
**为什么值得关注**：不是"调 API 教程"，而是真让你写 attention 和 RAG。想补底层的人可以拿它当系统课。
**Stars**：82,363（Python） · https://github.com/rohitg00/ai-engineering-from-scratch

---

## 四、其他上榜（非 AI 主线，简述）

- **helm** 30,717 / **flux2** 8,682 / **rancher** 26,199 / **harbor** 30,017 — K8s 包管理与 GitOps 老面孔，无新变化
- **elasticsearch** 79,082（+71）/ **prometheus** 68,391（+42）/ **loki** 29,510（+28）— 数据与可观测性三件套，量级稳定
- **prettier** 52,650（+17）/ **nodejs/node** 123,738（+79）/ **meshoptimizer** 9,300（+54）— 常规波动

---

**一句话总结**：今天真正的新东西是"agent 的执行层"——OpenCLI 给它手（操控浏览器）、chrome-devtools-mcp 给它眼（看真实浏览器内部）、icm-architect 给它骨架（文件夹即架构）；同时 Magnitude 和 Basalt 在争"平民硬件跑大模型"这个入口。想立刻上手的，优先看 Magnitude（Mac 可用）和 OpenCLI（装完就能驱动已登录的 Chrome）。

*已标记 8 条 blogwatcher 条目为已读。*
