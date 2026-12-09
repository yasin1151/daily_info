
## GitHub Trending 日报｜2026-12-10

今日榜单 12 个项目，10 个与 AI 相关。三条主线：**本地/端侧推理**（Magnitude、Locally Uncensored）、**Agent 记忆与上下文治理**（Hindsight、ruflo、Context Mode）、**Agent 落到具体业务**（LangBot 做 IM 机器人、Sellbird 做外贸外呼、Decepticon 做渗透测试）。

---

### 新上榜（5 个）

**1. Hindsight — 会"学习"而不是只"回忆"的 Agent 记忆系统**
`hindsightai/hindsight` ｜ Python ｜ ⭐ 68,328（+1,563 today）

老牌向量数据库公司 Vectorize 改名 Hindsight AI 后开源的核心项目。它把问题定义得很直接：现有 agent memory 大多在做"检索历史对话"，本质还是高级 RAG；Hindsight 要做的是让 agent 从经历里提炼出可复用的经验，跨会话累积。README 直接点名要替代 RAG 和知识图谱两套路线，并给了 arxiv 论文（2512.12818）和公开 benchmark 站点。

值得关注：记忆层是今年 agent 工程化最卷的战场，这个项目带着论文+benchmark+云服务一起上，MIT 协议，属于"可以直接拿去替换自己 memory 模块"的成熟度。首次上榜就 1563 stars/天，说明社区确实在找这个答案。

https://github.com/hindsightai/hindsight

**2. Locally Uncensored — 面向普通人的本地 AI 全家桶桌面应用**
`PurpleDoubleD/locally-uncensored` ｜ TypeScript ｜ ⭐ 6,291（+463 today）

一个桌面 app 塞进四件事：本地对话、图片生成、视频生成、coding agent。卖点是"不碰 Docker、不开终端、不写配置文件"，装完选个模型就能用。8GB 内存的普通 PC 能跑对话，出图要 6–8GB 显存，大视频模型要 12GB 以上；显存不够可以切到官方的 LU Cloud 按额度付费（€15 起，不订阅）。支持 Win 10/11、macOS 14+ Apple Silicon、Linux、Android。

值得关注：本地 AI 的瓶颈早就不是模型，而是"部署门槛"。这类一体化封装是让非技术用户真正用上本地的关键一环。但名字里的"uncensored"意味着它主打无审查模型搭配，企业场景基本无缘；AGPL-3.0 协议对商用集成也有约束。

https://github.com/PurpleDoubleD/locally-uncensored

**3. LangBot — 生产级多平台 IM 智能机器人平台**
`langbot-app/LangBot` ｜ Python ｜ ⭐ 20,580（+387 today）

国内团队做的老项目（2022 年至今），一套代码把 LLM 接到 Discord、Telegram、Slack、LINE、QQ、微信/企业微信、飞书、钉钉、KOOK。内置 RAG 知识库，可直接对接 Dify、Coze、n8n、Langflow、Deerflow；最近在推可视化 Workflow（用一句话描述，Workspace 助手在画布上搭好、自测、上线）。号称生产可用：访问控制、限流、敏感词、监控、异常处理都有。

值得关注：这是今天榜单里少数"能直接上生产"的项目，不是 demo。对需要在国内 IM 生态（企微/飞书/钉钉/公众号）落地 agent 的团队来说，比自己从零对接各平台 SDK 性价比高得多。中文文档齐全也是加分项。

https://github.com/langbot-app/LangBot

**4. Sellbird（原 Harvey）— 跑在你 Claude/ChatGPT 订阅里的开源外贸外呼平台**
`ethanplusai/sellbird` ｜ Python ｜ ⭐ 9,765（+241 today）

流程很完整：找到需要你产品的公司 → 找到决策人 → 验证邮箱真实性 → 逐封写个性化 cold email → 发送 → 处理回复。全部跑在本地，默认所有外发动作必须你点确认。0.5 版把入口搬进了 Claude Code / Claude 桌面 / Codex：`sellbird connect` 之后问 agent"有什么在等我处理"，它会用卡片回你进展，审批、发送、付款永远是你的点击。

值得关注：这是"agent 直接在真实业务里干活"的典型样本，而且刻意做了权限隔离——agent 有自己的受限 key，每次调用都记日志，可一键切断。风险也在这：cold email 外呼本身踩在 GDPR / CAN-SPAM / 国内反垃圾邮件规定的边缘，批量自动化写发邮件容易被域名拉黑，用之前得想清楚合规和发件域名的隔离。

https://github.com/ethanplusai/sellbird

**5. ai-money-maker-handbook — AI 副业赚钱方法合集**
`XiaomingX/ai-money-maker-handbook` ｜ CSS ｜ ⭐ 9,662（+217 today）

中文 awesome 类仓库，收 AI 副业案例、工具、平台，外加一堆出海/融资/运营的科普文章索引（MAU、ARR、PMF、SAFE、VIE、LTV/CAC 等）。作者的核心观点：做内容搞流量、卖铲子而非挖金子、没钱就花时间、做能持续收益的资产而不是卖时间。

值得关注：榜单里唯一的中文内容型项目，217 stars/天说明"AI 变现"的焦虑需求真实存在。但要说清楚——这是链接合集，不是方法论，质量参差，融资条款那部分当科普读可以，别当决策依据。

https://github.com/XiaomingX/ai-money-maker-handbook

---

### 持续霸榜（5 个）

**6. Magnitude — 把模型摊到 GPU + 内存 + SSD 上的本地推理引擎**
`magnitudedev/magnitude` ｜ Rust ｜ ⭐ 14,746（**+1,585 today，今日第一**）

开源推理引擎，思路是"别只盯着显存"：把 MoE 的专家权重按需从内存和 SSD 流式加载，在整台机器的资源上跑模型。按你的具体芯片现场编译优化 kernel，Apple Silicon / NVIDIA / AMD / Intel / 纯 CPU 都支持。一键接入 Pi、OpenCode、Hermes、Codex 等现成 agent 客户端，各平台有安装包。

值得关注：本地跑大模型的现实约束就是显存，这个方向（expert offloading + 按硬件编译）是今年最务实的解法之一。一天涨 1585 stars 且带完整安装器，不是纯概念项目。Mac 用户尤其值得试。

https://github.com/magnitudedev/magnitude

**7. Decepticon — 自主红队渗透 agent**
`BitterSecurity/Decepticon` ｜ Python ｜ ⭐ 9,908（+602 today）

自主渗透测试 agent，把终端、浏览器、Ghidra、BloodHound 串在一起，让 agent 自己跑完整条攻击链，你可以在浏览器里看它实时操作。README 开头自嘲"又一个 AI 黑客？让我们猜——它跑个 nmap 然后写份报告"，显然是想撇清那类玩具项目。正在全量迁移到 Rust，并做 Win/Linux/macOS 桌面版；原来收费的 web workspace 现在以免费自托管 Docker 镜像放出来了。

值得关注：安全领域的 agent 落地比通用 coding agent 更硬核，因为它必须真的操作工具并验证结果。涨幅 602/天说明红队自动化是真需求。注意：只在自己的授权环境里用。

https://github.com/BitterSecurity/Decepticon

**8. ruflo — 给 Claude Code / Codex 套的 agent meta-harness**
`ruvnet/ruflo` ｜ TypeScript ｜ ⭐ 83,788（+470 today）

`npx ruflo@latest init` 一条命令，把一套 agents、hooks、memory 和 MCP server 注入你的项目，Claude Code 下次启动就认。核心卖点是 swarm：多 agent 分工协作跑一个真实任务（README 的例子是"找最危险的模块、给它写测试、总结改了什么"），配 Mission Control 看每次运行。Codex 等 MCP 客户端同样能用。

值得关注：这是今天榜单最"重"的项目——8.3 万 stars，作者 ruvnet 就是 claude-flow 的作者，等于把多 agent 编排做成了即插即用的基础设施层。如果你已经在用 Claude Code/Codex 但嫌单 agent 干大活不够，这是最省事的升级路径。

https://github.com/ruvnet/ruflo

**9. unsloth — 本地训练/微调 LLM 与扩散模型**
`unslothai/unsloth` ｜ Python ｜ ⭐ 82,849（+344 today）

老牌项目，主打省显存、快 2–5 倍的 LoRA/QLoRA 微调，现在扩到本地 UI 跑模型和训练，支持 GGUF、MLX，以及 Qwen4、DeepSeek-V4.1、MiniMax-H3、Gemma 4、FLUX 等一批新模型。

值得关注：模型迭代越快，微调工具的适配速度越值钱。它每次新模型发布后能第一时间跟上，这是 8 万 stars 的真正护城河。

https://github.com/unslothai/unsloth

**10. Context Mode — 把工具输出挡在上下文窗口之外**
`mksglu/context-mode` ｜ JavaScript ｜ ⭐ 35,371（+175 today）

本地插件，支持 11 个 coding agent（Claude Code、Codex、Pi 等）。原理是把 grep/读文件/跑命令这些工具的原始输出放进沙箱 + SQLite FTS5，agent 只拿到检索后的结果，README 声称上下文字节数减少 99%。数据全留在本机，插件永久免费（另有收费的 Gateway 托管服务做跨会话记忆）。

值得关注：上下文窗口被工具输出挤爆是 coding agent 的头号实际痛点，这个方案从"减少喂进去的字节"而不是"加大窗口"切入，方向对。352 个 star/天说明它踩中了集体痛点。装它之前建议先看清它的 hook 机制会拦截哪些工具调用。

https://github.com/mksglu/context-mode

---

*已抓取 12 个项目，筛出 AI/Agent/LLM/开发工具相关 10 个，榜单已标记为已读。*
