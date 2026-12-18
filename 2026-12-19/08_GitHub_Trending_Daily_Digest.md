
**[GitHub Trending · 12月19日] 榜单仍是 skills 天下，新面孔来自视频、会议记录、数据目录和物理仿真**

今天日榜 13 个项目，其中 11 个与 AI、Agent 或数据基础设施相关。榜前几名的八个项目中，有五个仍是 agent skills 类和方法论类仓库，分别是 mattpocock/skills、openai/plugins、claude-code-best-practice、obra/superpowers、gemini-skills；这些项目昨天已详细写过，今天只更新它们的增量。blogwatcher 今日只报告了 4 条新条目（cinetic、unitycatalog、anarlog、NVIDIA/physicsnemo），已全部纳入并标记为已读；其余内容由我直接抓取 trending 页面，并用 GitHub API 和 release 信息校验后补充。

---

## 1. Leonxlnx/cinetic — 让 coding agent 拍「发布会短片」的技能包
- **简介**：一个面向 coding agent 的 motion design 技能（v3.0.0，12 月 16 日发布）。你给一句 brief（发布片、功能演示、产品更新、科普），Cinetic Studio 让 agent 写脚本、做美术、按音乐卡点剪辑，并自己检查导出结果；交付物是**成片 + 可以改的工程代码**。本地渲染依赖 Python 3.10+、FFmpeg，以及 skia-python／opencv／uharfbuzz 这类绘图库，默认 1920×1080@60fps。安装方式就是 `npx skills add Leonxlnx/cinetic --skill cinetic-studio`，或作为 Codex CLI／Claude Code 插件安装。
- **为什么值得关注**：这是「技能军火库」第一次大规模超出编程范畴，去支持创意生产。它跟写代码的技能有个本质区别：视频的验收标准是可测量的（基线、字距、节拍、导出帧检查），所以 README 里大量篇幅是“量出来的”制作规范；这类技能正在把“审美”拆成 agent 能执行的检查项。项目 9 月底开源，不到 3 个月攒到 4 千星，今天 +768，说明有人认可这条路。
- **Stars**：3,972（今日 +768）｜TypeScript｜MIT
- **链接**：https://github.com/Leonxlnx/cinetic

## 2. fastrepl/anarlog — 本地优先的开源 AI 会议记录本（原 hyprnote）
- **简介**：Granola 的开源替代（仓库由 fastrepl/hyprnote 改名而来，星数延续）。核心卖点是**不发机器人进会议**：直接采集本机音频，实时转写跑在 Apple Silicon 本地（Intel/Windows/Linux 走批量 Whisper），笔记和转写存在本地 SQLite，导出 Markdown 随手可取。BYOK，接自己的 API key 或任意 OpenAI 兼容的本地服务（Ollama／LM Studio）。昨天的 v2.0.20 加了三件事：检测到别的应用占用麦克风时问「是不是忘了录」，5 秒倒计时自动开录；新增 Scaleway 和 Zoom Scribe 两个自带 key 的转写通道；「自动生成摘要」可以关掉。Rust + GPUI 原生桌面端。
- **为什么值得关注**：这个项目正好落在“会议记录该不该上云”的中间位置：能全本地就全本地，但每一步都明确告诉你哪些数据会去哪里。它把“忘了点录制”这类人容易漏掉的动作做成了产品功能，比再堆一个模型更实用。做本地 AI 应用的人可以拿它当隐私边界说明的参考样本。
- **Stars**：10,541（今日 +16）｜Rust｜MIT
- **链接**：https://github.com/fastrepl/anarlog

## 3. unitycatalog/unitycatalog — 给数据、AI 和 agent 用的统一目录（新增 Context/Ontology 层）
- **简介**：Databricks 2024 年开源、现在挂在 LF AI & Data 沙箱下的多模态目录，兼容 Hive Metastore API 与 Iceberg REST Catalog API，同一个接口就能管理表格、文件、函数、模型和 agent。0.8.0（12 月 10 日）加了 S3 兼容存储（MinIO／Ceph／RustFS）与 GCS 服务账号凭证、OPA 可插拔授权、版本化数据库迁移，以及 Spark 4.3 适配。真正的新变化在定位上：README 现在自称“data, AI, and agents 的治理与本体平台”，并挂了一个 **Unity Ontology** 原型（1.0 进主线），把业务定义（Pages）、外部知识（Snippets）、Domains、RDF/OWL 交换格式，连同**内置 MCP endpoint** 一起收进目录。
- **为什么值得关注**：它把“数据目录”往“agent 的上下文层”推了一步。ontology 文档开头那句话说得很直白：问两个 agent 上月流失多少客户，一个把测试账号算进去、一个不算，但都言之凿凿；真正决定答案的规则躺在没人打开的 wiki 里。把定义和规则、关系和数据位置放在一个可治理的地方，并通过 MCP 提供给 agent，是数据和 AI 两条链路目前最缺的一块拼图。
- **Stars**：3,996（今日 +112）｜Java｜Apache-2.0
- **链接**：https://github.com/unitycatalog/unitycatalog

## 4. NVIDIA/physicsnemo — 用 PyTorch 做物理仿真与科学计算
- **简介**：NVIDIA 的 Physics-AI 框架（v2.3.0，11 月 21 日），提供可复用的库组件和端到端训练配方，`pip install "nvidia-physicsnemo[cu13]"` 即可装上。仓库自带一整套跑通的例子：统一外气动（AB-UPT 表面、体积、联合配置）、StormCast 区域天气生成式预报、半导体封装底填流动、结构力学碰撞、主动学习气动优化。
- **为什么值得关注**：这是今天榜单里唯一的重资产科学计算项目（2023 年就开源，3803 星）。值得看的是它把“仿真数据 + 物理约束 + 神经算子”封装成能直接训练的 recipe，而不是又发一篇论文；对有 CFD／CAE 场景的团队来说，它是评估“能不能用 AI 替代部分求解器”的现成起点。今日仅 +37，更多是老项目被重新检索到。
- **Stars**：3,803（今日 +37）｜Python｜Apache-2.0
- **链接**：https://github.com/NVIDIA/physicsnemo

---

## 5. 昨天已写、今天仍在榜的（只记增量）
- **mattpocock/skills**｜352,009（**+1,242**）— 个人 `.agents` 目录打包成的技能集，“给真工程师的技能”。日增仍排第一。https://github.com/mattpocock/skills
- **openai/plugins**｜11,976（**+1,117**）— OpenAI 官方插件示例合集，`plugin.json` + skills/mcp/agents/hooks 的标准结构与 marketplace 约定。https://github.com/openai/plugins
- **shanraisshan/claude-code-best-practice**｜73,528（**+1,179**）— “from vibe coding to agentic engineering” 的实践清单。https://github.com/shanraisshan/claude-code-best-practice
- **obra/superpowers**｜340,418（**+715**）— 先问需求再拆规格的 agent 开发方法论，跨十余家 CLI 接入。https://github.com/obra/superpowers
- **google-gemini/gemini-skills**｜6,558（**+711**，昨天 +242，涨速明显加快）— 唯一给出评测数据的官方技能库（87% / 96% API 代码正确率）。https://github.com/google-gemini/gemini-skills
- **commaai/openpilot**｜65,824（**+715**）— 2016 年起的老项目，现定位「机器人的操作系统」，支持 300+ 车型。https://github.com/commaai/openpilot

## 附：非 AI 但可以扫一眼
- **php/php-src**｜41,977（+41）— PHP 解释器本体。https://github.com/php/php-src
- **aquasecurity/trivy**｜41,086（+320）— 容器／K8s／仓库漏洞与 SBOM 扫描，CI 标配。https://github.com/aquasecurity/trivy
- **vllm-project/vllm-ascend**｜3,506（+30）— 昇腾 NPU 上的 vLLM 插件，12 月 17 日已写过。https://github.com/vllm-project/vllm-ascend

---

**一句话读数**：今天榜单的星数几乎全被 5 个 skills 类仓库包了（合计约 +5.0k），创新点不在“又一个 skill”，而在 skills 开始往非编程产出扩散——cinetic 用一套可测量的制作规范让 agent 交片子。另外三个新面孔分别指向三个不同方向：本地优先的会议记录（anarlog，改名后首次上榜）、数据目录往 agent 上下文层演化（unitycatalog 的 ontology + 内置 MCP）、以及科学计算的老牌框架被重新检索（physicsnemo）。看这类榜单，值得盯的不是 star 增量，而是“官方有没有给验收标准或评测数据”。
