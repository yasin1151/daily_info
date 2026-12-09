
# AI Builders Digest — 2026年12月10日

> 数据抓取于 12月9日（新鲜 feed，非缓存）。今日主线：Agent 时代的软件该"变笨"、skill 文件成为 agent 的记忆载体、Agent 支付真实流水惨不忍睹、安全事件密集爆发。

## X / Twitter

**OpenAI Codex 负责人 Nan Yu：Agent 越聪明，软件就该越"笨"**
> "as agents get smarter, software should get dumber. the biggest test of incumbents is whether they are willing to drop features that were loved by legacy users"（55赞）

Agent 直接调用能力，不再需要为人类操作习惯堆出来的 UI 拐杖。真正的考验是老牌厂商敢不敢砍掉"老用户深爱、但只为人工操作而存在"的功能——你的护城河可能正是你的包袱。这是 agent-native 产品设计最核心的矛盾。
https://x.com/thenanyu/status/2130479161462673828

**YC 总裁 Garry Tan：他对 agent 说的魔法词是「skillify」**
> "My favorite magic word to my agents these days is 'skillify'. If I want the agent to do something better, it will remember it in its skill file and just do it like that from now on. In-context learning is the most underrated thing any plain user of AI can use 1000x more."（272赞）

这就是 Claude Skills / AGENTS.md 那套思路的用户侧表述：不改模型，让 agent 把流程沉淀成本地技能文件。对自研引擎来说，"技能文件 + 自动沉淀"可能比继续磨 prompt 更值得投入。他另一条还提到 "agent swarms are amazing at building hardware now"。
https://x.com/garrytan/status/2130360804856004849
硬件那条：https://x.com/garrytan/status/2130361115351928932

**OpenAI（Codex & ChatGPT）Thibault Sottiaux 只发了一句，却拿到 6391 赞**
> "Someone said 'big' on slack, and I agree"

全 feed 互动最高的一条，零信息量。Codex 侧近期大概率有发布。纯信号，先记着。
https://x.com/thsottiaux/status/2130209164953841732

**Peter Yang：AI 之后，老板不知道公司到底在发什么**
> "Before AI: Too many meetings, too many docs, not enough shipping. After AI: Agents and teams shipping nonstop, and many leaders have no idea what's going out the door."（55赞）

这不是效率问题，是治理问题。产出速度超过人类审阅带宽后，组织对输出失去可见性——对做 agent 工具链的人，这是一个明确的产品缺口：变更审计、来源追溯、谁批准了什么。
https://x.com/petergyang/status/2130426069107019928

**Claude 官方接入 QuickBooks（12470 赞，全 feed 最高）**
可以分类企业交易、对账、管理账单。"你审核并批准后才会保存"，美国全部套餐可用。这是 agent 进入高价值、强审计场景的样板——注意它把人类审批点显式保留在了流程里。
https://x.com/claudeai/status/2130290328305565878

**Google VP Josh Woodward 发布 Nano Banana 3 x Flow**
新增：透明度控制（用户最想要的功能）、物体分割（他自己最爱）、字体颜色与样式控制、拖拽移动、标注即修改、视觉理解。
https://x.com/joshwoodward/status/2130413153288876277

**Replit CEO Amjad Masad：AI 正在淹没人类校验系统**
引用 Knuth 的 2.56 美元找错悬赏：
> "从今年 5 月左右开始，不再是涓涓细流……一封邮件附了 17 个错误，另一封 91 个，然后超过 200 个。他不得不暂停悬赏，才能干点别的。"（533赞）

另一条只有四个字 "The Mechanical Turk"（2286赞）。AI 让"提交问题"的成本趋零，人类维护者的注意力成了新瓶颈。开源、bug bounty、内容审核、客服，都是同一道题。
https://x.com/amasad/status/2130330124990222784
https://x.com/amasad/status/2130353443886035236

**Vercel CEO Guillermo Rauch 评 Kimi**：「Kimi mogged Kimi」（295赞）——指 Kimi 新一代模型把自己的上一代按在地上。同期还有一条 "Jolly release"。
https://x.com/rauchg/status/2130362496536260747

**Zara Zhang：灵感全存在各处，真要做东西时一个都找不到**
Pinterest、书签、截图、相机胶卷、Apple Notes 里的收藏，等到动手时对不上号。她正在找"重度 Pinterest 用户 + 非专业设计师 + 想让 AI 产出好看点"的人聊，主题是怎么让产出不像 "AI slop"。
这是"个人上下文/记忆层"最真实的痛点描述：不是缺信息，是缺检索与匹配。
https://x.com/zarazhangrui/status/2130522797474779252

## 播客

**Latent Space｜The State of Agentic Commerce — Apify CEO Jan Čurn**
https://www.youtube.com/watch?v=RgKcyG61-3Y

这期信息密度很高，几条硬数据：

1. **Agent 支付现状基本是零。** x402 协议全球月流水约 150 万美元，他原话"nothing"；Stripe/Tempo 的 MPP 开放协议只有约 1500 美元。"现在真的只是原型阶段。" 现实是所有 agent 都用固定 API key + 信用卡月订阅——用户登一次网页复制 key 粘进代码，然后再也不回来。
2. **那为什么还提前做：** Apify 是可变计费（按事件、按算力），把开放式计费映射到 agent 支付标准是非平凡工程。早做是为了风来了不必再花半年重建计费系统，已和 Stripe 合作支持 MPP。
3. **Apify 的真实规模：** 10 万个工具、5000 名社区开发者、约 10 万客户、近 8000 万美元 ARR、同比 3 倍增长，每月付给创作者 200 万美元（去年同期的 4 倍）。
4. **"工具界的 OpenRouter"，但明确不做 LLM router。** 理由是创新者窘境与聚焦。他认为 OpenRouter 的护城河是网络效应——供给带来需求的正循环，"这是你无法凭空生成的东西"，所以 Stripe 才付了那么高溢价。推论：写软件成本趋零的时代，剩下的壁垒是网络、分发、物理世界算力。
5. **安全是他现在最焦虑的事。** "我认为系统总体上是无法被保护的了。" 他透露 Apify 两天前刚出事、调查仍在进行（影响有限，已第一时间通知客户），入口点已封堵，正在重构大块基础设施。访谈中也提到 Fireworks 攻破 Notion 引发的事故，"现在入侵系统太便宜了"。
6. **2027 的赌注是 AX（agent experience）：** 一切能力通过 MCP 以纯文本、去废话暴露，接进所有连接器（最近上了 Lovable）。因为"软件生产成本趋零后，分发才是真正的瓶颈"。他还补了一句很务实的观察：5000 人大会你一个人都见不到，小场子才有用。
7. **Agent 电商何时引爆：** 等 Claude 或 ChatGPT 原生支持钱包的那一刻，比如"每次对话 5 美元"的勾选框。ChatGPT 和 Grok 其实已经有钱包，只是没人用（Grok 那边只用来发创作者奖励）。

---

今日无 blog 更新。Swyx、Dan Shipper 当日仅转发/低信息量闲聊，未收录。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
