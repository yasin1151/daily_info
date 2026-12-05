
r/LLM 今日热帖（2026-12-06）

说明：Reddit 各端点在本机仍被 IP 层封锁，本期内容与赞数取自 arctic-shift 归档快照，赞数可能滞后于线上真实值，已标注「归档快照」。

---

## 1. 怎么让开源模型判断「该去搜，而不是凭记忆答」

**摘要：** 楼主在跑 Qwen、gpt-oss 这类开源模型并挂了网页搜索工具，问题是模型分不清哪些知识已经过期。他举的例子很具体：问「英国驾照怎么续」，收费和流程早已变化，模型却自信地按训练时的记忆回答；问「Kimi Antonelli 这个赛季表现如何」，它给出的也是训练截止时的状态。他在帖里征集三种做法的实战经验：让模型自己决定是否调工具、外挂一个独立的路由器/分类器、还是对特定主题无条件强制搜索，以及怎么避免反向的过度搜索。高赞回复给出的思路是不依赖模型自评置信度，而是按问题类别强制路由——现行流程、资格条件、积分榜、截止日之后发生的事件一律走搜索，静态操作指南留在记忆里。这比让模型「感觉自己不知道」靠谱，因为模型恰恰在过期知识上最有信心。对做 Agent 和 RAG 的人来说，这是搜索触发策略的设计题，直接决定延迟、成本和幻觉率。

**高赞评论：**

- u/BroccoliAmbitious524（赞数 2·归档快照）：“The hard cases are not missing the word fee.”… 后面指出英国驾照续期属于会变的官方流程、“this season”属于实时状态，所以应该用路由器对这几类强制搜索，静态教程才留在记忆里。立场说明：这是全帖最有工程价值的一条，把「模型判断该不该搜」换成「按问题类别硬编码路由」，绕开了模型自信度不可靠的问题。
- u/ixid（赞数 1·归档快照）：“Why decide? Use a cheap model to research any question like this.” 立场说明：主张干脆不做判断，直接用便宜模型承担检索，属于用成本换确定性的思路，和上一条的精细路由相反，适合预算宽松但要求低延迟误判的场景。
- u/RemarkableRadish6547（赞数 1·归档快照）：“In chat, I just tell it to do a web search and provide the url in its answer.”… 并补充 agent 场景更难，因为模型正忙着做事、自以为知道答案，而你不在对话里。立场说明：点出聊天和 Agent 的关键差别——聊天里可以人工纠偏，Agent 跑了就没有干预点，这也是搜索触发必须前置到 harness 层的原因。

原帖链接：https://www.reddit.com/r/LLM/comments/1yctrin/

---

## 2. 2026 年 12 月 5 日，哪个模型最适合写代码

**摘要：** 楼主问得很直白：如果手里有一百美元以上的预算要动手做东西，会选哪个模型。这种问题几乎每周都会出现一次，但这次的回复给出了比较成体系的分类，而不是一句「某某最强」。得票最高的回答把「最好」拆成四个岗位：干活主力选 DeepSeek v4.1 1017，同类还有 MiniMax M4 和 Gemini Neon；架构设计偏 Fable 5.x，但这位回复者个人更愿意用 GLM 5.3-5.4；前端开发他听到的口碑是 Kimi K3.x；本地免费档则是刚发布的 Qwen 4 36B A3B。结论是别追最强，选一个便宜够用、贴合预算的即可，按这个标准 DeepSeek 因为价格极低排第一。另一条回复讲了真实工作流：先用 Gemini 网页版处理资料和出计划，再把交接用的提示词粘到 Antigravity Neon High，这个周末 Google 额度被抽干后改用 OpenCode Go 跑 GLM 5.3 做编排加子代理，同时在自己 6700 XT 上测本地模型。分歧点在于有人被 DeepSeek 坑过就完全避开，有人觉得它便宜到没得挑——这正是当前模型选择的核心矛盾：能力差距在缩小，价格、额度和踩坑经历在放大。

**高赞评论：**

- u/Effective-Giraffe655（赞数 4·归档快照）：“That's a pretty vague question, because \"best\" can be in different categories”… 随后按 workhorse / architect / frontend / local free 四类分别点名 DeepSeek v4.1 1017、Fable 5.x、GLM 5.3-5.4、Kimi K3.x、Qwen 4 36B A3B。立场说明：把「哪个模型最好」还原成「哪个岗位配哪个模型」，是全帖信息量最大的一条，也解释了为什么单一榜单没法回答这类问题。
- u/6700XT_Dude（赞数 1·归档快照）：“I start with Gemini webgui to process my research … and formulate a plan”… 之后把交接提示词粘进 Antigravity Neon High，周末 Google 额度耗尽后转向 OpenCode Go 上的 GLM 5.3 做编排，并在 6700 XT 上跑本地模型做基准。立场说明：这是可复制的工作流拆解，重点是规划与执行分给不同模型、并且始终留一条本地或免费额度的退路，比单纯推荐型号更有参考价值。
- u/Shockzort（赞数 2·归档快照）：“Opus 5.5 medium - high is best all rounder.” 并说自己每天用 Claude 和 codex，之前试过 kimi 2.8、GLM 5.2 和 mimo，性价比最高的还是 claude。立场说明：代表「一体化订阅省心派」，与前面按任务拆模型的做法形成对照，也提示订阅制在额度与切换成本上的隐性优势。

原帖链接：https://www.reddit.com/r/LLM/comments/1ydl519/
