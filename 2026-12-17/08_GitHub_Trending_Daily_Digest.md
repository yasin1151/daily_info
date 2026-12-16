
# GitHub Trending 今日热门 · 2026-12-17

来源：GitHub Trending 日榜（全语言和 Python，since=daily）。今日共抓取 21 个去重仓库，其中 16 个与 AI、Agent、LLM 或开发工具有关。blogwatcher 今日有 4 条新条目（claude-code-best-practice、passenger、vllm-ascend、fiber），已全部纳入并标记为已读。

---

## 一、今日新增 Stars 最高

**1. BitterSecurity/Decepticon：面向红队的自主黑客 Agent（今日新增第一）**
- 语言：Python｜Stars：**17,869**（今日 **+2,615**）
- 项目简介：面向红队（Red Team）的自主渗透攻击 Agent；README 明确指出，所有 Decepticon 正在用 Rust 重写，并且正在制作 Windows、Linux、macOS 的桌面客户端。
- 为什么值得关注：它连续两天保持在榜单前列（昨日 +1,689，今日 +2,615）；安全领域正从“Agent 提供建议”转向“Agent 直接执行”,并在单日内超过视频类项目，说明市场对“能自己干活的攻击 Agent”兴趣很高。
- 链接：https://github.com/BitterSecurity/Decepticon

**2. heygen-com/hyperframes：AI 视频编辑器，用 HTML 写视频**
- 语言：TypeScript｜Stars：**108,507**（今日 **+2,126**）
- 项目简介：HeyGen 开源 AI 视频编辑器。可以编辑自己的素材，也可以让 Claude Code 或 Codex 直接生成或重新剪辑视频；用 HTML 编写、渲染成 MP4，并配有免费的 Studio 应用。
- 为什么值得关注：它连续三天在榜单上（106.6k → 108.5k），说明这种“用 coding agent 产出视频”的路线已经形成稳定需求，并非短期爆发。
- 链接：https://github.com/heygen-com/hyperframes

**3. mattpocock/skills：从工程师自己的 .agents 目录导出的 Skills 仓库**
- 语言：Shell｜Stars：**349,544**（今日 **+1,313**）
- 项目简介：TypeScript 教育者 mattpocock 把自己 `.agents` 目录里的技能直接公开，定位是“给真正工程师用的 skills”。
- 为什么值得关注：接近 35 万星，已是被最多人复制的 skills 参照物；这说明这一层真正值钱的是工程方法论，并非 prompt。
- 链接：https://github.com/mattpocock/skills

**4. shanraisshan/claude-code-best-practice：Claude Code 最佳实践总索引（今日新上榜）**
- 语言：HTML｜Stars：**71,237**（今日 **+899**）
- 项目简介：一份极其详尽的功能文件与用法对照表，覆盖 Subagents、Commands、Skills、Hooks、MCP、Plugins、Memory、Settings、CLI flags 等全部配置项；每个条目都给出对应的路径（例如 `.claude/skills/<name>/SKILL.md`）、官方链接与“已实现”示例。它还提供一套 Command → Agent → Skill 的编排工作流以及 **84 条 tips and tricks**，其中包含 Boris Cherny（Claude Code 作者）在 X 与播客上的原话转述；README 还标注，本仓库自身由 Claude Code 每日更新。
- 为什么值得关注：它把“Claude Code 能做什么”从零散的推文整理成可检索的说明书，一天新增 899 星、总数达到 7.1 万；这是典型的工程经验积累型仓库，比单个 prompt 更有长期参考价值，适合对 Claude Code 能力边界做体系化了解。
- 链接：https://github.com/shanraisshan/claude-code-best-practice

**5. openai/plugins：Codex 官方插件示例集**
- 语言：JavaScript｜Stars：**10,053**（今日 **+621**，昨日 +232，今日加速）
- 项目简介：OpenAI 维护的 Codex 插件示例集合。每个插件位于 `plugins/<name>/`，必须有 `.codex-plugin/plugin.json` 清单，可选附带 `skills/`、`.app.json`、`.mcp.json`、`agents/`、`commands/`、`hooks.json` 等；默认插件市场在 `.agents/plugins/marketplace.json`，**使用 API key 登录的用户另有独立的 `api_marketplace.json`**。仓库中已有 figma、notion、build-ios-apps、build-macos-apps、build-web-apps、expo、netlify、remotion、google-slides 等示例。
- 为什么值得关注：今日 +621（昨日仅 +232），说明官方插件机制开始引起关注。规范细节值得关注：按登录方式拆分插件市场，意味着后续可能出现付费或授权插件通道。
- 链接：https://github.com/openai/plugins

**6. jamwithai/production-agentic-rag-course：从零搭建生产级 RAG 的课程仓库**
- 语言：Python｜Stars：**10,878**（今日 **+170**）
- 项目简介：7 周课程，Build 一个 arXiv 论文策展助手：Docker、FastAPI、PostgreSQL、OpenSearch、Airflow 做基础设施 → 自动抓取解析论文 → 先实作 BM25 关键词检索，再加向量做混合检索（README 明确反“上来就 embedding”的教程路线）。
- 为什么值得关注：11k 星说明“生产 RAG 工程化”仍是最大的学习缺口，卖点在于检索基础、而非 AI 噱头。
- 链接：https://github.com/jamwithai/production-agentic-rag-course

---

## 二、今日新上榜的其余 3 个项目（blogwatcher 新条目）

**7. Zaneris/passenger：开源 C#/.NET IDE，把 IDE 本身当 Agent 的 MCP 后端**
- 语言：C#｜Stars：**1,879**（今日 **+521**）
- 项目简介：基于 Avalonia 的跨平台（Win、macOS、Linux）C#/.NET IDE，MIT 许可，无账号、无许可密钥、无遥测。内置 Roslyn 编辑器、可回溯的 Step Back 调试器、Hot Reload、CPU、内存 profiler、XAML 设计器与容器、Aspire 支持。关键差异：它自带 MCP server（`--mcp-attach` 接管你开的窗口，或 `--mcp FOLDER` 为 Agent 单开无窗口实例），Claude Code、Codex、Copilot、Antigravity、Grok Build、OpenCode 等都可通过 MCP 调用调试器、profiler、数据库与热重载。
- 为什么值得关注：这是“IDE 不只是给人用，也是给 Agent 用的运行时”的清晰实例：Agent 从改文件升级到设置断点、读取变量、点击界面、读取日志。加上“允许一次或允许本会话”的权限交互设计，属于 Agent 与开发工具融合的新形态。
- 链接：https://github.com/Zaneris/passenger

**8. vllm-project/vllm-ascend：vLLM 在华为昇腾 NPU 上的硬件插件**
- 语言：Python｜Stars：**3,356**（今日 **+6**）
- 项目简介：vLLM 官方组织下社区维护的硬件插件，让 vLLM 跑在昇腾 910 系列上（支持 Atlas 800I A2、A3、300I Duo、950PR以及950DT），当前稳定版 v0.30.0.post2，依赖 CANN 9.2.1。
- 为什么值得关注：今日增量极小（+6），上榜更多是“被检索到”而非爆发，但它是国产算力运行主流推理框架的官方路径，属于必须持续跟踪的基础设施层。
- 链接：https://github.com/vllm-project/vllm-ascend

**9. gofiber/fiber：Express 风格的 Go Web 框架**
- 语言：Go｜Stars：**40,660**（今日 **+124**）
- 项目简介：建立在 fasthttp 之上的 Go Web 框架，API 沿用 Express 的设计。
- 为什么值得关注：与 AI 无关，但 40k 星的项目上榜通常与某个新版本或性能讨论有关；另外，所有 AI 应用的 API 层大量使用 Fiber，它的动态值得开发者领域留意。
- 链接：https://github.com/gofiber/fiber

---

## 三、Agent / Skills / 插件生态（Python 榜）

- **wshobson/agents**｜Python｜**43,845★**（今日 **+203**）：把 plugins、agents、skills、commands 用 Markdown 写一次，再由生成器适配 Claude Code、Codex CLI、Cursor、OpenCode、Antigravity CLI、GitHub Copilot、Pi，并带校验与 evals。它是一套“多宿主 skills 编译”的方案，而不是又一个 prompt 库。
- **anthropics/knowledge-work-plugins**｜Python｜**38,312★**（今日 **+181**）：Anthropic 官方的知识工作者插件仓库，面向 Claude Cowork，覆盖文档、研究、会议类工作流。官方亲自为“非程序员”铺设插件，与开发者侧的 skills 目录形成两条并行分发路线。
- **beenuar/AiSOC**｜Python｜**9,040★**（今日 **+51**）：开源 AI 安全运营中心，功能包括告警融合、LLM-agent 分诊、MITRE ATT&CK 调查、每一步可回放的决策账本；它支持自托管、无需 API key，并自带 MCP server。它的卖点是“Agent 可审计”，而非检测率。

---

## 四、MLOps、数据工程与其它 AI

- **google-research/timesfm**｜Python｜**36,451★**（+56）：Google Research 的时序基础模型，用于预测。
- **commaai/openpilot**｜Python｜**64,833★**（+314）：机器人的操作系统，为 300 多款车型升级辅助驾驶。
- **apache/superset**｜Python｜**75,978★**（+35）：数据可视化与探索平台，仍是 BI 侧事实标准。
- **Zie619/n8n-workflows**｜Python｜**57,556★**（+26）：网友收集的 n8n 工作流集合，反映自动化编排的存量需求。
- **aquasecurity/trivy**｜Go｜**40,472★**（+77）：容器、K8s、代码仓库与云环境的漏洞、配置错误、密钥、SBOM 扫描工具。

## 五、其他上榜（非 AI 领域）

- **horizon-rust/horizon**｜Rust｜**14,794★**（+1,040）：用 Rust 重写的 Minecraft 26.3，今天增量排名第四。
- **danieldaeschle/rusty-teams**｜Rust｜**2,589★**（+830）：原生 Microsoft Teams 客户端，主要卖点是比 Electron 版快。
- **wagtail/wagtail**（20,767★，+15）、**odoo/odoo**（56,533★，+22）：仍属长尾条目。

---

## 今天的四点观察

1. **榜首易主：红队 Agent 超过 AI 视频。** Decepticon 从昨日 +1,689 到今日 +2,615，超过 hyperframes；安全的自动化执行方向热度持续升温。
2. **Skills 与插件目录是今天的主战场，而且方法论正在比 prompt 更值钱。** claude-code-best-practice（7.1 万，+899，索引类仓库）、mattpocock/skills（34.9 万）、wshobson/agents（4.4 万）、anthropics/knowledge-work-plugins（3.8 万）、openai/plugins（1 万，单日加速至 +621）五个项目同时正在榜单上，方向和昨天一致但更集中。
3. **openai/plugins 的 README 透露了制度化信号：** 插件市场按登录方式拆分（普通登录与 API key 登录各自有一个 marketplace.json），并确定 plugin.json 清单文件加可选 skills、mcp、agents、hooks 的标准结构。插件从社区自发行为变成平台分发渠道的两个条件（规范与清单文件、分发市场）都已具备。
4. **IDE 开始成为 Agent 运行时的一部分。** Passenger 用 MCP 把调试器、Hot Reload、profiler、数据库暴露给外部 agent，提供 `--mcp-attach`（接管人工窗口，每次变更需授权）与 `--mcp FOLDER`（Agent 独占、不需人工值守）两种模式；权限设计（Allow Once / Allow for This Session / Deny）值得参考。同一天，国产昇腾 NPU 插件 vllm-ascend 新上榜，属于底层算力适配的常驻项目。

已标记 blogwatcher 中这 4 条未读条目为已读（剩余未读 0）。
