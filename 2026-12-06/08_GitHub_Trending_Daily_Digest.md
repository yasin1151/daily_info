
# GitHub Trending 日报 · 2026-12-06

今日榜单 14 个项目，11 个与 AI / Agent / 开发工具相关。两条主线很明显：一是**本地推理栈在消费级硬件上全面铺开**（omlx、Strata、unsloth、llama.cpp 一口气占了四席），二是**Agent 工程化的"配置文件"生态**正在成型——skills、DESIGN.md、Cursor 插件、MCP 这类"给 agent 看的东西"开始独立成为热门仓库。

以下按今日新增 stars 排序。

---

## 1. awesome-design-md ｜+1,682 ★ / 共 134,752
**DESIGN.md 设计系统合集：往项目里丢一个 md，agent 就能还原某家网站的 UI**
收集了 134 个知名开发者产品的设计系统分析，每份是一个纯文本 `DESIGN.md`，里面是配色 token、间距规则、组件规范。丢进项目根目录，对 AI coding agent 说"照这个风格做一个页面"即可。README 强调不是表面模仿，而是带真实的 token 和规则深度。
**为什么值得关注**：这是"用 markdown 当 agent 接口"思路最直接的落地案例——不需要 Figma 导出、不需要 JSON schema、不需要任何工具链。它解决的是生成式 UI 最烦的老问题：agent 每次生成都风格漂移。今天 +1,682 是全场最高。
https://github.com/VoltAgent/awesome-design-md

## 2. mattpocock/skills ｜+1,117 ★ / 共 340,450
**"给真工程师用的 agent skills"，作者 Matt Pocock（Total TypeScript 作者）**
作者的原话很直白：*"My agent skills that I use every day to do real engineering - not vibe coding."* 他批评 GSD / BMAD / Spec-Kit 这类流程框架"帮你接管流程，但同时夺走了控制权，流程出 bug 时你无从下手"。他的 skills 刻意做小、可组合、易改、不绑定模型。安装方式：Claude Code 一条 `claude plugin install mattpocock-skills@claude-plugins-official` 自动更新，或者用 skills.sh 拷成可手改的文件。
**为什么值得关注**：今天 skills 类项目里口碑最硬的一个，代表"反框架"派——不要重型方法论，要小而可控的原子能力。作者 newsletter 号称 6 万开发者订阅，社区影响力不小。
https://github.com/mattpocock/skills

## 3. thesysdev/openui ｜+969 ★ / 共 18,176
**生成式 UI 的开放标准：为流式输出设计的紧凑语言，比 JSON 省最多 67% token**
框架无关的核心 + React / Vue / Svelte / Angular 一等公民 runtime，React 还自带组件库和现成聊天界面。核心卖点是 OpenUI Lang 用比 JSON 少最多 67% 的 token 描述同一套 UI，并且是为流式场景设计的（边生成边渲染）。
**为什么值得关注**：现在做 AI 生成界面的方案要么塞 JSON（token 贵、流式解析痛苦），要么直接吐 HTML（不可控）。它想切的是"生成式 UI 的中间表示层"这个标准位。另注：README 顶部专门声明"OpenUI 没有官方加密货币"，说明已被蹭发币蹭到需要澄清。
https://github.com/thesysdev/openui

## 4. Niko1221/Strata ｜+787 ★ / 共 51,957
**消费级硬件跑大模型：Windows / Linux / Mac 一键安装，Intel、AMD、NVIDIA、Apple 全支持**
口号是 "Run powerful AI on your own computer"，本地聊天、写代码、处理图片，不需要账号。推荐模型是 ISTA-DASLab 的量化版，其次 Unsloth 等。给 Qwen4-35B-A3B 做了三档打包：Compact 11.49 GB（12 GiB 显卡）、Balanced 22.64 GB（24 GiB）、Ultra 28.08 GB（32 GiB）。
**为什么值得关注**：真正的差异化在硬件覆盖——大多数本地推理方案只照顾 NVIDIA 或 Apple Silicon，它把 Intel / AMD 核显和独显也算进来了。今天 +787，说明"我手上这台旧机器能不能跑"是大量人的真实需求。
https://github.com/Niko1221/Strata

## 5. Infisical/infisical ｜+513 ★ / 共 31,942
**开源密钥管理平台，现在明确把 "AI Agents" 写进了定位**
原简介只有一句：*"Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents."* 传统强项是 secrets / 证书 / 访问管理，新增的是 AI agent 的凭证治理。
**为什么值得关注**：这个措辞变化本身是个信号——agent 拿着长期 API key 到处跑已经是安全事故的高发来源，密钥管理厂商开始把 agent 当作独立的一类身份来管。做 agent 上生产的话，这块迟早要补。
https://github.com/Infisical/infisical

## 6. free-claude-code ｜+388 ★ / 共 77,234
**把 12 种编码 agent 接到 61 家模型供应商，主打"每月 13 亿+ 免费 token"**
支持的 harness 列表长得离谱：Claude Code、Codex、Pi、OpenCode、Cline、Hermes、DeepSeek Harness、Grok Build、Muse Code、Aider、Antigravity CLI、VS Code Chat。保留原生流式、工具调用和交错思考。对外提供四种 API 形态（Anthropic Messages、OpenAI Chat Completions、OpenAI Responses、Gemini），终端 / 桌面 / IDE / 手机（Discord、Telegram，支持本地 Whisper 语音转写）/ 浏览器都能用。AGPL v3，README 明确声明与 Anthropic 无关。
**为什么值得关注**：把"harness 和模型解耦"做成了产品。社区的关注点基本都在"免费额度到底怎么来的、能撑多久"，以及合规风险——项目自己写了"遵循各供应商 TOS，一旦不允许就下架对应集成"，这句话本身就是风险提示。
https://github.com/Alishahryar1/free-claude-code

## 7. chrome-devtools-mcp ｜+346 ★ / 共 60,965
**Chrome DevTools 官方出给 coding agent 的 MCP server**
官方维护，让 agent 能直接操作 DevTools 协议——读控制台、看网络请求、抓性能指标、驱动页面，而不是靠截图猜。
**为什么值得关注**：这是"浏览器调试能力"的官方正门。之前社区自己攒的 puppeteer MCP 一大堆，但性能和 console 的真实读数一直不准。官方下场意味着 agent 做前端调试 / 复现 bug 有了可信的观测面。
https://github.com/ChromeDevTools/chrome-devtools-mcp

## 8. cursor/plugins ｜+276 ★ / 共 21,889
**Cursor 官方插件规范 + 官方插件仓库**
每个插件是根目录下独立文件夹，带自己的 `.cursor-plugin/plugin.json` manifest。仓库里已经有一批相当有意思的：`thermos`（核弹级分支审查，深度安全/正确性审计 + 并行 subagent）、`orchestrate`（把大任务拆给云端并行 agent：planner / worker / verifier + 结构化交接）、`ralph-loop`（Ralph Wiggum 式自指迭代循环）、`cli-for-agent`（教你怎么设计 agent 能可靠调用的 CLI：flags、带示例的 help、幂等、dry-run）、`advisor`（重大决策前咨询更强模型），还有 Gmail / Drive / Sheets / Calendar 等第三方集成。
**为什么值得关注**：插件清单本身就是一份"agent 工作流设计模式"清单。`cli-for-agent` 那一条尤其值得单独读——大部分 agent 工具失败的根因就是 CLI 没为 agent 设计。
https://github.com/cursor/plugins

## 9. unslothai/unsloth ｜+175 ★ / 共 81,190
**本地跑模型 + 训模型的一体化 UI**
支持 GGUF、MLX，模型列表是 Qwen4、DeepSeek-V4.1、MiniMax-H3、Gemma 4、FLUX 等。定位从"2-5x 更快的 LoRA 微调库"扩到了带界面的本地全流程。
**为什么值得关注**：微调这块 unsloth 一直是显存效率的默认答案，现在补上了 UI 层，等于把"下载 → 跑 → 微调"收进一个壳里。和老用户认知里的纯 Python 库形象差别挺大。
https://github.com/unslothai/unsloth

## 10. llama.cpp ｜+169 ★ / 共 137,617
**C/C++ 的 LLM 推理实现，老面孔持续在榜**
今天 +169，属于长期基本盘。
**为什么值得关注**：它上榜本身不算新闻，但配合 omlx、Strata、unsloth 同时在场，说明整个榜单的本地推理热度是成片的，不是单点。
https://github.com/ggml-org/llama.cpp

## 11. omlx ｜+75 ★ / 共 24,466
**专为 Mac 优化的 LLM 推理服务：连续批处理 + 分层 KV 缓存，从菜单栏管理**
Apache 2.0，Python 3.11–3.13，只支持 Apple Silicon。核心是 continuous batching 和 tiered KV caching，加 SSD 缓存层，然后把服务起停、模型切换全放进 macOS 菜单栏。
**为什么值得关注**：Mac 上的本地推理方案长期缺一个"能当服务用"的东西——多数是脚本起个进程，没有批处理也没有缓存分层。它把服务器侧的调度技术搬到了笔记本上，还顺手做了个菜单栏 GUI。作者是个人开发者，有中/英/韩三语 README。
https://github.com/jundot/omlx

## 12. wacrm ｜+156 ★ / 共 3,252
**可自托管的 WhatsApp CRM 模板：共享收件箱、联系人、销售管线、群发、无代码自动化**
定位就是"fork 它、换成你的品牌、自己部署"。非 AI 项目，但今天两个 blogwatcher 新条目之一。
**为什么值得关注**：如果你在做客服/销售侧的 agent，这是个现成的 WhatsApp 渠道骨架——真正的价值是拿它当"agent 接进 WhatsApp 业务流程"的底座，而不是当 CRM 用。
https://github.com/ArnasDon/wacrm

## 13. figma/mcp-server-guide ｜+36 ★ / 共 2,386
**Figma 官方 MCP server 使用指南**（今天另一个新条目）
教怎么把 Figma 设计稿通过 MCP 喂给 agent。
**为什么值得关注**：和上面的 DESIGN.md 正好是同一个问题的两条路——一条是把设计意图压缩成 markdown 给 agent 读（轻、便宜、靠 agent 理解），一条是接 MCP 拉真实设计数据（重、精确、需要 Figma 账号和网络）。今天两种方案同日上榜，很有意思。
https://github.com/figma/mcp-server-guide

---

**其余上榜**：`bitcoin/bitcoin` +309（Bitcoin Core 主仓库，非 AI 相关，今日唯一挤进前列的非 AI 项目）。

---

### 今日观察

1. **"给 agent 的配置文件"成了独立品类。** DESIGN.md（+1,682）、skills（+1,117）、cursor plugins（+276）、两个 MCP 项目同框。共同点是：不写代码，只写 agent 能读的规范/清单/插件描述。这类仓库的 star 增速已经超过不少真正的推理框架。
2. **本地推理从"能跑"卷到"能当服务跑"。** omlx 的 continuous batching + 分层 KV cache、Strata 的跨厂商硬件矩阵、unsloth 的 UI 化，三家都在解决同一个问题：本地模型不是 demo，是要接进日常工作流的。而且今天的方案全在强调 Apple Silicon 和消费级显卡，不是 A100。
3. **反框架情绪在抬头。** Matt Pocock 那句"not vibe coding"、以及对 Spec-Kit / BMAD 这类流程框架的公开批评拿到 +1,117，说明一部分工程师对"给 agent 套重型方法论"已经不耐烦了，开始回到"小而可改"的路子。
4. **免费 token 套利仍是流量密码，但风险在明面上。** free-claude-code 的 13 亿免费 token 是全场最抓眼的数字，项目自己也把"遵循 TOS、随时可能下架某供应商"写进 README——用它之前最好先想清楚依赖风险。

*已标记 2 条新条目为已读。*
