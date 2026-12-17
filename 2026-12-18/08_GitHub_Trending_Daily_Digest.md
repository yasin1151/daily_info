
**[GitHub Trending · 12月18日] 今日榜单几乎被 agent skills 占满**

blogwatcher 今日只发现 2 条新项目（gemini-skills、openpilot），我已将它们补全并标记为已读；其余信息由我直接抓取 trending 页面和 GitHub API 校验后补充。

---

## 1. openai/plugins — 官方 Codex 插件示例合集
- **简介**：这是 OpenAI 官方的 Codex 插件仓库，每个插件都放在 `plugins/<name>/` 下，并包含 `plugin.json` 清单；插件内还可以带 `skills/`、`.mcp.json`、`agents/`、`commands/`、`hooks.json` 等配套内容。带完整示例的插件包括 figma、notion、build-ios-apps、build-macos-apps、expo、netlify、remotion、google-slides 等。
- **为什么值得关注**：这次提交的实质是 OpenAI 对“把技能（skills）、MCP 和命令打包成一个可安装单元”这件事给出了官方目录结构和市场约定（`.agents/plugins/marketplace.json`）。也就是说，插件市场开始按正式规范运作，不再只是民间创作者自行编写 prompt 了。
- **Stars**：11,202（今日 +1,238）｜JavaScript
- **链接**：https://github.com/openai/plugins

## 2. mattpocock/skills — “给真工程师的技能，不是 vibe coding”
- **简介**：由 TypeScript 圈里的 Matt Pocock 发布，包含他 `.agents` 目录中每天自己使用的一套小型、可组合、可手工修改的技能包；支持 Claude Code、Codex 等，可通过 `skills.sh` 或 plugin 安装。README 中他直接批评同类方案：“GSD、BMAD、Spec-Kit 想接管流程，但一旦接管，就夺走了你的控制权，流程中的 bug 也很难排查。” 仓库还带上了一个 6 万人的 newsletter 引流。
- **为什么值得关注**：这是今天榜单上最典型的技能包，也最需要提高警惕。它一天涨星 1,341，总星数 35 万，已经像是新的刷星方式：技能包的传播力和作者个人渠道、newsletter 绑定，实际价值和 star 数很可能不挂钩。
- **Stars**：350,813（今日 +1,341）｜Shell ｜MIT
- **链接**：https://github.com/mattpocock/skills

## 3. obra/superpowers — 给 coding agent 的完整开发方法论
- **简介**：由一套可组合的 skills 和一段“开场强制指令”组成。agent 一开始不会直接写代码，而是先停下来问“你到底想做什么”，和你反复确认需求，再把规格拆成小段你确实能读完的规格，然后生成一份“给没有品位、没有判断、没有测试习惯的初级工程师”也能执行的实现计划，并强调真正的红绿 TDD、YAGNI 和 DRY。
- **为什么值得关注**：它的 README 列出十多家接入方（Claude Code、Codex App/CLI、Cursor、Gemini CLI、Copilot CLI、Kimi Code、OpenCode、Antigravity、Devin CLI，也包含 Hermes Agent）。这个现象很能说明问题：现在“agent 方法论”是可以跨厂商复用的中间层，各家 CLI 只负责底层运行。
- **Stars**：339,767（今日 +576）｜Shell ｜MIT
- **链接**：https://github.com/obra/superpowers

## 4. BitterSecurity/Decepticon — 自主红队（Red Team）攻击 agent
- **简介**：这是一个 Python 的自主红队（Red Team）渗透 agent，提供 CLI 和 Docker Compose 栈，以 Apache-2.0 开源。README 开篇就自嘲：“又一个 AI hacker？让我猜——它跑一遍 nmap 然后写份报告。”
- **为什么值得关注**：今天涨星最猛的项目（+1,432，总星数 19k）。AI 安全和攻击类工具正从“研究 demo”变成“有安装器、有发布版本、能自己部署”的产品，这类项目的 star 曲线往往领先于安全圈的实际讨论，值得单独跟一波。
- **Stars**：19,133（今日 +1,432）｜Python ｜Apache-2.0
- **链接**：https://github.com/BitterSecurity/Decepticon

## 5. shanraisshan/claude-code-best-practice — Claude Code 实践合集
- **简介**：标题就是主张：“from vibe coding to agentic engineering — practice makes claude perfect”（从 vibe coding 到 agentic engineering 的转变，靠练习让 Claude 变得完美）。由于使用 HTML 和文档的形式，它更像一本可以照着执行的教程和清单库。
- **为什么值得关注**：+1,270 的日增量说明“怎么用好 agent”的需求已经比“造 agent”更大；这类纯内容仓库上榜，本质上是大家在为可复用的工程习惯找现成答案。
- **Stars**：72,467（今日 +1,270）｜HTML ｜MIT
- **链接**：https://github.com/shanraisshan/claude-code-best-practice

## 6. google-gemini/gemini-skills — Gemini API 官方技能库 🆕
- **简介**：这是 Google 官方提供的 Gemini API、SDK 和模型交互技能库，其中 `gemini-api-dev` 覆盖文本生成、多轮对话、流式输出、function calling、结构化输出、图像/音乐生成和 Gemini 3 的 thinking 参数。官方给出了评估数据：加入技能后，agent 生成“符合最佳实践的 API 代码”的正确率从基础值提升到 87%（Gemini 3 Flash）和 96%（Gemini 3.1 Pro）。
- **为什么值得关注**：这是唯一一个官方公开量化了“skills 到底有没有用”的项目：把技能包写进官方仓库之前，先给出正确率。对做 Agent 的人来讲，这比社区技能包更有参考价值：模型的自我知识已经过时，现在要靠外部技能包来补充。
- **Stars**：5,930（今日 +242）｜Python ｜Apache-2.0
- **链接**：https://github.com/google-gemini/gemini-skills

## 7. Zaneris/passenger — 开源 C#/.NET IDE（含给 AI agent 用的工具）
- **简介**：这是一个跨平台、免费开源的 C#/.NET IDE，包含 step-back 调试、Hot Reload、CPU/内存 profiler、数据库工具、XAML 实时预览、Godot 游戏和容器，并明确提供“你的 AI coding agent 也能调用的工具”。
- **为什么值得关注**：这是传统 IDE 与 agent 结合的正向做法：把调试器和 profiler 这类只能由 IDE 提供的能力做成 agent 可调用的工具，而非让 agent 自己猜。Star 数不多（2.1k），但思路比 star 数更有价值。
- **Stars**：2,150（今日 +388）｜C# ｜MIT
- **链接**：https://github.com/Zaneris/passenger

## 8. commaai/openpilot — 机器人/辅助驾驶操作系统 🆕
- **简介**：一个开源的驾驶辅助系统，目前适配 300 多款车型，其定位已改为 “an operating system for robotics”。
- **为什么值得关注**：这是一个老项目（2016 年，65k 星），今天重新上榜 +264。它和 AI agent 那条线无关，但看点是端侧视觉模型与量产车辆控制闭环的长期样本。
- **Stars**：65,295（今日 +264）｜Python ｜MIT
- **链接**：https://github.com/commaai/openpilot

## 附：非 AI 但值得扫一眼
- **aquasecurity/trivy**｜40,796（+366）｜Go — 容器、K8s、仓库、云里的漏洞、错误配置、密钥、SBOM 扫描，仍是 CI 里的标配，一直在被新需求重新发现。https://github.com/aquasecurity/trivy
- 今天的榜首中，gofiber/fiber（40,960，+388）、danieldaeschle/rusty-teams（3,047，+669）是非 AI 的。

---

**一句话读数**：榜单前五里有五项是 agent skills 或 agent 方法论相关（mattpocock/skills、obra/superpowers、openai/plugins、gemini-skills、claude-code-best-practice），今日合计 +4.7k stars。竞争重点已经从“谁的 agent 框架更强”转向了“谁的技能包和方法论会被装进更多人的 agent”，同时出现了两个 30 万量级、明显带引流渠道的技能仓库。这种 star 数规模，很可能已经超过真实使用规模，建议关注时更看重“官方是否给出评测数据”，例如 gemini-skills 那种 87%/96% 的正确率，而非 star 数本身。
