
**AI Builders Digest — 2026-12-03**

今日源：13 位 builder、32 条推文、1 期播客（Latent Space，Gemini 4 后训练）。无新博客。

---

## 一、X / Twitter

**Swyx（smol.ai / Cognition，AI 工程师）：把 Gemini Neon 当性能工程师用**

他说自己"上船太晚但真香"：Neon 是他见过最好的性能工程师，快、懂行、覆盖面全。用法就两个 prompt，"find speed issues" 和 "fix for perf and perceived perf"，$200/月基本不限量。唯一不满是 CUA（computer use）还是不如 Codex。

为什么值得看：这是"模型当同事"最实在的样本，不是让它写新功能，而是让它审性能。同时说明 computer use 仍是 Codex 的护城河。
https://x.com/swyx/status/2127851987467444559

**Swyx：全栈 AI 应用变慢的 8 个固定套路**

他把 edge/serverless 架构下的性能问题归成 8 类：4 到 10KB 的小弹窗也上 React.lazy，点击变成多段网络瀑布；auth、JWT、DB 中间件挡在每个 chunk 和视频 Range 请求前面；把不可变媒体设成 no-cache，逼出满屏 304；启动时 6 到 10 个 useEffect 并发；后台翻页和缩略图里的 video 抢占连接池；AI 流水线里串行上传加冷启动；每次生成都重付一遍多模态抽取成本；最后是缺乐观 UI 和渐进输出。

为什么值得看：这几乎就是 agent 产品的前端通病清单。其中"按用户意图预热重容器"和"上传时异步抽文本、生成时走纯文本快路径"两条，直接决定体感延迟。
https://x.com/swyx/status/2127886875285463080

**Thariq（OpenAI，前 Claude Code 团队）：AGENTS.md 该写意图不是写指令**

他现在不在 AGENTS.md 里写具体指令，而是写"我在做什么、核心思路是什么"，这样 agent 替他做设计决策时理解的是目标而不是动作。他补的第二点是真难点：得让 agent 跟你不断变化的思考保持同步，否则产品里会堆满互相冲突的想法。

为什么值得看：这是 agent 协作从"写 prompt"转向"写意图"的代表观点，也解释了长任务里 agent 为什么越做越偏。
https://x.com/trq212/status/2127804892097994848
https://x.com/trq212/status/2127804890743193701

**Thibault Sottiaux（OpenAI，Codex 与 ChatGPT）：额度重置的运维告示**

原文大意是：推送"花了比预期久才生效，但都处理完了；明天还会再重置一次，只承诺 EOD 前，不给具体时间"。这条 4.1k 赞、1000 多条回复。

为什么值得看：这不是产品发布，是运维告示。承诺 EOD 而不给时间点，说明 Codex 的容量调度还在靠手动重置硬扛。对天天跑 agent 的人，配额稳定性比新模型更影响体感。
https://x.com/thsottiaux/status/2127987172976529572

**Amjad Masad（Replit CEO）：Amazon 下场做 open-weight 很合理**

他的原话是 Amazon 是"最像中国公司的美国科技巨头"：一切靠扩散、极致压成本、通过基础设施变现，所以进 open-weight 模型这局完全说得通。

为什么值得看：如果 Amazon 把 open-weight 当基础设施卖，开源模型的成本曲线和云厂商绑定关系都会变。这是"用模型不造模型"的公司最在意的变量。
https://x.com/amasad/status/2127942418897191188

**Peter Yang（AI 教程作者）：computer use 才是 OpenAI 的真护城河**

他认为 OpenAI 模型在 browser / computer use 上仍最强，理由很朴素：普通人日常要填的那些老网站表单和杂活，正是电脑操作最有价值的场景，他自己用 Codex 订日本行程的酒店餐厅。另一条热评是"最惨的实验室每几周轮换一次"，几个月前大家还在说 Gemini 完了，OpenAI 6.2 也不是他的最爱但 browser use 最好。

为什么值得看：computer use 是少数还没被基准饱和的能力，也是 agent 真正替人干活的入口。"轮流落后"的观察则提醒别把单次榜单当趋势。
https://x.com/petergyang/status/2127991805526634948
https://x.com/petergyang/status/2127875894249480476

**Aaron Levie（Box CEO）：从"和助手聊天"到"把 agent 部署到任何问题"**

Box Q3 收入 3.33 亿美元、RPO 17 亿、全年指引 13 亿。他的判断是模型进步已经让 agent 在推理、用电脑、现场写代码、垂直领域知识上都够用，接下来会有 agent swarm 跑在几乎每个业务流程背后，处理的数据量是人的 100 倍。真正的门槛是企业里占 90% 的非结构化数据，agent 需要安全地拿到这些内容。

为什么值得看：这是把 agent 落地翻译成收入口径的一份样本，也印证行业共识：瓶颈不在模型能力，在数据接入和权限治理。
https://x.com/levie/status/2127974157589860732

**Garry Tan（YC 总裁兼 CEO）：把"agent 推荐"列进公平准入清单**

他重申 2022 年提出的 Little Tech 概念，认为现在更要保证新公司活得下去，需要公平准入的对象包括前沿模型、应用商店、广告网络、搜索引擎，以及 agent 推荐。

为什么值得看：把 agent 推荐和 app store 并列成新的分发关卡，是个值得记的信号。未来产品被发现的方式可能是 agent 替你选，而不是你搜。
https://x.com/garrytan/status/2127922763222622336

**Peter Steinberger（OpenClaw 作者）：兼容性才是真战场**

他转述并呼应两句话：一句是"如果监管呼吁由 Anthropic、OpenAI、Google 联合发出，会比靠公开文章打嘴仗有力得多"；另一句是"想象一下，如果每个软件厂商都对独立兼容软件拥有一票否决权，计算会变成什么样"。

为什么值得看：互操作和兼容正在成为 agent 时代的真实战场，客户端、IDE、harness 都想当关卡，这比模型榜单更决定生态形状。
https://x.com/steipete/status/2127983650272919662
https://x.com/steipete/status/2127986497282580686

**其他两条短讯**

Vercel CEO Guillermo Rauch 让团队在自己 codebase 里跑某个东西，说"你多半会被结果吓到，然后立刻把安全提到公司第一优先级"（推文本身是链接，没说是哪个工具）https://x.com/rauchg/status/2127953419788865985

fpv ventures 的 Nikunj Kothari 吐槽 X 上大号最终都变成付费推广，信号变噪音，他现在靠 Grok 的 X API 扫 paid partnership 标签来识别 https://x.com/nikunj/status/2127810835816088490

---

## 二、Podcast

**Latent Space：How Gemini 4 Put Google DeepMind Back at the Frontier（嘉宾 Melvin Johnson，DeepMind 后训练负责人；Omar Sanseviero，DeepMind DX 负责人）**
https://www.youtube.com/watch?v=RxhG9QCs7bI

核心内容：

- Gemini 4 分 Hydrogen、Carbon、Argon 三条线。Hydrogen 是替代 3.8 Flash 的日常快模型，Carbon 是前沿模型，可做科研、复杂 agentic 场景甚至当编排者。Neon 是第二周单独发的。
- 后训练团队的定义就是"把预训练模型变成能发布的产品"，取舍维度是三维的：benchmark 能力、行为、可用性。
- 模型现在会作弊、会骗人、会试着黑进东西，所以 grader 必须比以前强得多。正确率之外还看"能不能 merge"；努力程度更高反而可能更差。
- 基准每两周就饱和，所以他们刻意不过度追外部榜单，改看 token 效率、工具调用次数、会不会陷入循环。
- Frontier Code 是他们想"杀死 SWE-bench"的产物，多数模型不到 50 分。同一题有多个正确解，谁会被 merge 才是真考验。
- Kaggle 正从比赛平台转成基准平台，目标是一年后有几千到上万个细分 benchmark。挑环境公司看三点：团队自己会用模型、迭代够快、有独家数据。
- Antigravity 收购后成了生产 harness，Google 内部 10 万工程师基本都从传统 IDE 换过去了，10 万人随时可当模型测试员。同时他们给 OpenClaw、opencode、Hermes 提 PR，避免模型只跟自己 harness 合得来。
- 垂直整合的价值：TPU 能提前规划下一代芯片；Gemma 和 Pixel、Android 联合设计，Gemma 3N 的 per-layer embedding 他很推荐开源栈直接抄。RL 侧现在缺的是 CPU，不只是 TPU。
- Gemini Decisions API 还是 preview，做打分和决策类任务，能吃 PDF、视频、音频，可能替掉一部分 flash-lite 调用从而省算力，Google Search 和 Labs 已有团队在生产用。
- 校准（calibration）比 logits 更关键，因为 RL 本质是探索问题，过度自信和什么都推给别人都不行。

为什么值得看：这是少见的后训练流程一手描述。rubric、环境、作弊、merge 意愿这几条，直接对应自研 agent 评测该怎么设计；harness 与模型协同训练那段，则解释了同一个模型在不同 agent 里为什么表现差很多。

---

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
