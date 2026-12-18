
AI Builders Digest — 2026-12-19

## 今日主线
本期最重的一条是 Latent Space 对 LangChain 的年度访谈（Harrison Chase + Julia Schottenstein）：他们发布了 Raven One —— 号称市场上第一个「轨迹模型」，并系统讲了 persistent agent、goal engineering、skill 与 memory 的分工。对做自研引擎和 agent 工具链的人来说，这份内容几乎就是一份技术债清单。

## 播客

**Latent Space — The State of Agent Engineering（Harrison Chase & Julia Schottenstein，LangChain）**
https://www.youtube.com/@LatentSpacePod

- **Raven One：首个「轨迹模型」**。专门用来分析 LangSmith trace，可吃进最多 500 万 token 的 trace，比 Opus 便宜约 450 倍，做法是两阶段（先 projection 再 decision）处理超长上下文。主持人 Swyx（本期对话者）认为这是 "agent lab" 趋势的印证：不训基础模型，但当你有足够强的「工作该怎么做」的观点后，你会开始训自己的模型。他自己已经在用 Raven One 分析 Claude Code / Codex / Anti-Gravity 的 agent 轨迹。
- **盘子**：Series C、30 亿美元估值、400 人、7000 客户。Workday 称 6 亿美元收入跑在 agent 上（其业务里增长最快的一块），LinkedIn 的 talent assistant 约 5 亿美元业务建在其 stack 上。
- **统一框架：agent 的行为**。设计的行为（prompt + tools）→ 观察到的行为（observability）→ 改进闭环（Engine：发现→聚类→定级→提 PR 和 eval）→ 被治理的行为。治理最实在的部分其实是成本控制，其次才是 guardrail、身份与授权（agent 代表谁、用什么凭证）。
- **下一个范式：persistent / proactive agent**，围绕 goal 而非 task（Julia 六个月前造了 "engines" 这个词）。实操关键是 goal engineering：必须定义「什么算成功」，否则会出现「目标是消灭所有 bug，它把代码库删了」这种字面正确的结果；而且要围绕「人脑子里那部分知识」设目标，因为只有那部分有反馈空间。
- **记忆是最被低估的空白**。skills 属于程序性记忆，事实型语义记忆还很早期，skill 的自动更新/自动学习没有好配方。GTM agent 约 50 个 skill、3 个工程师全职维护；skill 塞太多会挤占描述。另一句狠话：memory 就是 lock-in，因为它不可迁移。
- **自研 harness 的技术债清单**：KV cache 管理、memory 需要 heartbeat/cron、async subagent 需要知道 agent 跑在哪（agent-to-agent 协议还没有事实标准）、browser use 与 sandbox。他们的判断是 harness 正越来越紧地绑到基础设施层，现在很少公司从零写 harness；为了管 trace 他们自己从零写了数据库。
- **内部 agent 的三个未决问题**：要不要合成一个 agent（还是 router + 子 agent）；要不要自定义 UI 与 system of record；同步 vs 异步（判断：同步交互通用横向 agent 更强，因为人在回路里给上下文；长期后台重复任务才是垂直 agent 的天下，因为记忆重要）。企业真正的坎是 auth/权限和 "multiplayer"——同一个 agent 对不同人要有不同行为，记忆层的隔离目前只能靠 prompt。
- **两个可以照抄的动作**：把 Engine 反向用在做工具的人身上——拿一堆 agent 去跑自己的 API，看 API 是否「对 agent 友好」；以及那句 "if you're not one of the world's top companies, please just have an MCP."
- **预测**：一年内会出现更多 "company org harness" / "employee in a box"；他们觉得自己现在距 persistent agent 的「Claude Code 时刻」大概只有三个月。

## X

**Vercel CEO Guillermo Rauch** — Workflows 现在能承载无限长的序列（比如一次 agent run），靠新的 QuickJS snapshotting，理论上可零开销跑无限步。他拿自己写的「AI 模型互相下棋」小应用做验证：LLM 调用会失败、机器会崩，但流程能一直跑下去。
为什么重要：长时运行 agent 的核心难题是持久性与恢复，这是基础设施层在补的缺口。
https://x.com/rauchg/status/2133712718234583402

**Replit CEO Amjad Masad** — 用 Replit 的「安全扫描 swarm + 验证 + 修复」闭环扫自己的代码库，底层是 OpenAI 的 Daybreak 网络安全模型。
为什么重要：coding agent 从「写代码」扩到「审计/攻防」闭环，并且明确用专用模型。
https://x.com/amasad/status/2133615533434294637

**Claude（Anthropic 官方）** — 在 Claude Platform 上做产品的公司，现在可以给符合条件的客户提供零数据保留（ZDR）+ Enterprise Frontier Safeguards，公测中。
为什么重要：把 agent 接进企业流程时，数据保留政策常是最后一道关卡。
https://x.com/claudeai/status/2133640163351777650

同批还有手机端实时语音翻译（beta，Pro/Max/Ultra），以及 60 种语言听写、50 种语言语音模式。
https://x.com/claudeai/status/2133624242889687348

**Codex & ChatGPT（OpenAI）Thibault Sottiaux** — "So many tokens, such little time"（7 千赞），另一条是 "Send this to your admin"。
为什么重要：疑似在讲 Codex 额度与企业侧配额调整，是这周互动最高的 builder 发言；具体数字在链接里，正文没写。
https://x.com/thsottiaux/status/2133735828254077216

**Swyx** — Thinky 是最让人兴奋的美国 neolab，理由是它紧跟 Gemini Live duplex、OpenAI Skydive 之后开始发「交互模型 API」；他很在意 Murati 和 Soumith 在 100 倍体量差距下跟大实验室打。
为什么重要：realtime/duplex 之后，「interaction model API」正在变成独立产品层，而不是一个功能。
https://x.com/swyx/status/2133743419722019090

**Every CEO Dan Shipper** — GPT-6.3 Astra Persistent 做文案编辑很强：对 Astra 6.3 high 和 6.2 high，各跑 3 次 × 12 份稿子，找到的有用修改多 36%。
为什么重要：「Persistent」这个变体命名 + 用可复现小实验比模型，是当前的评测主流姿势。
https://x.com/danshipper/status/2133657300233748901

**Box CEO Aaron Levie** — 模型变强改变了项目排期：一年前该做的大规模 ERP 迁移/代码现代化，今天再开反而更超前，因为模型能力是 10 倍；规划时要假设周期内会有几代模型升级，原本一年的活可以按六个月排。
为什么重要：「等模型」策略最直白的表述，直接影响自研项目该自建还是该等。
https://x.com/levie/status/2133449114579050827

**YC CEO Garry Tan** — 机器递归自我改进是必然，但更重要的问题是：人怎么用机器递归地改进自己的生活。
https://x.com/garrytan/status/2133695534070480973

**MAD Podcast Matt Turck** — 与 Kenneth Stanley（前 OpenAI open-endedness 研究负责人）谈「AI 解决问题 vs 选择问题」，核心吐槽是 LLM 正 drowning in dogma，附完整时间轴。
为什么重要：这是一条与当前 scaling 路线正交的分支，适合作反方视角。
https://x.com/mattturck/status/2133647618513219871

**Google Labs** — Pillowfort 在 63 个国家上线，Nano Banana 3 已接入 Pillowfort（游戏/创作向）。
https://x.com/GoogleLabs/status/2133669705932325112

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
