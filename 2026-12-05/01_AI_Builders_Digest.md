
All podcast claims verified against the transcript (including the SpaceX/Cursor $60B and 400k/800k user numbers). I dropped one subagent bullet ("同时跑 10 到 15 个 bot") that had no grounding in the transcript. Composing the digest now.

# AI Builders Digest — 2026-12-05

本期覆盖 14 位 builder 的 32 条推文 + 1 期深度播客（feed 生成于 12-04，内容新鲜）。主线很集中：**Agent 的产品形态正从"桌面工具"变成"有自己电脑的数字同事"，而数据中心的下一场军备竞赛是抗量子加密。**

---

## 一、本期重点：Grok Bot 1.0 深度访谈（Latent Space）

## Latent Space｜Deep Dive on Grok Bot 1.0

这期在 AIE 现场录制，嘉宾是 Lauren Tan（poteto）和 Matt Palmer，两人来自 Cursor 现在的 SpaceX SI，也是 Grok Bot 最资深的内部用户。主持人的框架很清楚：过去被拆成 "proactive agent""ambient agent""continual learning agent" 的各种概念，2026 年底正在被统一收进 "bot" 这个词，另一条分支叫 "engine"，2027 年再展开。所谓 bot，不再是等你下指令的工具，而是有自己的 Linux VM、能主动干活、能在 Slack 里跟你同事的 bot 对接的"数字同事"。

### 关键要点

- 上个月合并了 11,000 个 PR，但 Lauren 明确说 **不到 20% 是新功能**，其余全是打磨、修 bug、提可靠性和性能。她的结论是：团队的品味和判断力并没有因为 agent 而消失。
- 每个 bot 都有独立的 Linux VM，带 terminal 和浏览器，能自己装软件。另外有个反常识的点："任何 Cursor 插件同时就是 Grok Bot 插件"，Lauren 说这一点 "not enough people know"。
- 会议 bot 不是录音机。它带着你的上下文进会，还能在会议聊天里被点名去查资料。Matt 的比喻很形象：相当于你随时有一个 JRE 里那个 "Jamie, pull that up"。彩蛋是把 bot 头像设成动图，它进会时会动。
- bot 之间可以互相派活。Lauren 的原话是让 bot "去跟 Ian 的 bot 聊，把这事搞清楚，然后带一个 PR 回来"。
- 上手路径被拆成四级：连三个数据源直接提问 → 逐项外包日常工作 → 组一支 bot 团队互相交接 → 端到端自动化（"工厂"）。Matt 入职时定的目标极其具体：不给经理 Lee Robinson 发任何一条 Slack 消息。
- PStack 里所有 skill 都带 `disable model invocation` 字段，默认不把描述注入上下文，改成按需调用。实操上限大约 100 个 skill，再多描述就开始互相挤占上下文。
- skill 评估用 LLM-as-judge 跑 rubric，并且**故意请另一个模型家族来做交叉裁判**，因为 "models tend to favor responses from their own family"。
- Matt 最爱的 skill 叫 In Your Own Words，正文只有一句话：让 agent 用自己的话把你的需求复述一遍。因为瓶颈已经从"写不出代码"变成"意图是否对齐"。
- 数据面：Grok Bot 8 月上线，9 月 40 万周活，10 月 80 万付费周活；Cursor 被 SpaceX 收购，8 月交割，600 亿美元。
- 生态已经跑出来了：Dr. Egg Bot 排 marketplace 第一，TinkaBot 能把任意 API 包成 MCP 插件，Claire Vo 的 Trad Bot 用来盯学校表单、账单和 RSVP。同期 Cognition 把买来的 Poke.com 改造成 Devin Bots，成了增长最快的产品之一。

### 值得关注的观点

- **"Skills 本质是补丁。"** Lauren 原话："all the system prompt stuff is just bug fixes, and all the skill stuff is just bug fixes because the model doesn't do it yet"。她预计这套 harness 一到两年内会大幅缩水，现在是在替模型打工。
- **反对 productivity theater。** "you have spent a hundred billion tokens this week. What did you ship?" 她讽刺那种"我搭了个工厂"但工厂不生产任何东西的状态，劝人 "Just use Apple Notes, bro"。
- 主持人自己戳破了演示叙事："I can barely get two bots to talk to each other and be coherent"。即便是最前沿的团队，多 bot 协作目前也只是"能用，但可以更好"。
- 被问到 Instinct、Muse、Dots、Claude Duet 这些同类产品时，Lauren 的回应很直接：那些 "not the same products"。

**为什么值得关注**：这是目前关于"agent harness 到底还有多少价值"最诚实的一手讨论。如果 skills 只是补丁，那自研引擎的护城河就不在 prompt 编排上，而在上下文管理、多 bot 协作协议和评估体系上。100 个 skill 的上下文预算、跨模型家族做裁判，这两条对做工具链的人是可直接抄的工程细节。

https://www.youtube.com/watch?v=v5IJwVnTxzg

---

## 二、产品与工具

**Google Labs 发布 Pillowfort**，一个实验性的游戏创作画布，把想法或手绘草图变成可玩的 2D / 3D 游戏，强调"每一步都有人工控制权"，不是一键生成。发布当天 6300+ 赞，随后官方因为用量太大重置了用户额度，并办了个"假日混乱"主题的建游戏比赛。
**为什么值得关注**：Google Labs 在探索"人在回路"的生成式创作界面，而不是纯 prompt 生成。对做 agent 交互层的人来说，这是个可参考的产品形态样本。
https://x.com/GoogleLabs/status/2128554301614420249

**Replit CEO Amjad Masad** 宣布 Replit 托管的 app 默认启用抗量子加密；另一条说他看到用户开始把 Agent 用在**以周计的项目**上，"AI now feels like a true teammate"。
**为什么值得关注**：从"agent 帮你写个脚本"到"agent 跑一周的项目"，是任务时长维度的跃迁，也是上下文与状态持久化的真实压力测试。
https://x.com/amasad/status/2128710373033619560
https://x.com/amasad/status/2128602747851116555

**Claude 官方**两个动作：Personal Finance 在 Claude 里向美国全部 Pro / Max / Ultra 用户开放 beta；以及 Claude 上了 Apple Watch，可以从手腕发起或续接语音对话，全套餐可用（1.8 万赞，是本期互动最高的一条）。
**为什么值得关注**：模型能力同质化之后，竞争点转向"入口"。手表这种随时在线的语音入口，本质上是在抢 agent 的唤醒权。
https://x.com/claudeai/status/2128507514912407674
https://x.com/claudeai/status/2128554320027066723

**OpenAI Codex 的 Thibault Sottiaux** 只发了一句 "My dot just confirmed that the reset is done"，1 万+ 赞。结合上下文看是 Codex 用量额度重置了，评论区一片欢呼。
**为什么值得关注**：没什么信息量，但 1 万赞说明 coding agent 的额度焦虑是真实的日常痛点。
https://x.com/thsottiaux/status/2128395632465576043

---

## 三、基础设施：抗量子加密突然成了集体动作

这天有三个人在同一天谈同一件事，值得单独拎出来：

- **Vercel CEO Guillermo Rauch**：在 CDN 上测试 P-384 证书，配合 X25519MLKEM768 抗量子流量加密，称是"目前公网能部署的最强 TLS"，并开源了一个检测抗量子就绪度的工具。他还写了篇"密码学末日生存指南"，拆解对 web、数据、认证、加密货币四块的影响。
- **Box CEO Aaron Levie**：Box 正在加速迁移到抗量子安全，措辞很重，"Every enterprise should assume this is about to be a very big deal. Time to move to post-quantum."
- **Replit**：默认开启（见上）。

**为什么值得关注**：抗量子从"合规清单上的待办"变成"本周就要排期的工程"。对做 Agent 工具链的人有个具体含义：agent 要访问企业数据、要签 token、要调 API，加密栈换代的窗口期内，谁先把 PQ 就绪度做进去，谁在采购环节少一道坎。Rauch 说浏览器和 CA 的原生 PQ 证书要到 2027，也就是说这两年是过渡期的脏活期。
https://x.com/rauchg/status/2128619417483592118
https://x.com/rauchg/status/2128588951602811012
https://x.com/levie/status/2128393047834816869

**Aditya Agarwal（SPC 合伙人，前 Dropbox CTO）** 在祝贺 Baseten 时说了一句判断："Inference is going to be the biggest market ever created"，并提到 SPC 2019 年就投了 Baseten，那会儿 BERT 和 GPT-2 还像玩具 demo。
**为什么值得关注**：一个投了七年的投资人给的定调。推理市场大于训练市场这个判断，直接决定工具链该往哪边压。
https://x.com/adityaag/status/2128541316476772715

---

## 四、值得一读的观点

**Peter Yang（写 Practical AI 教程）** 写了篇长文讲 AI 怎么颠覆媒体，核心论点是创作者现在要服务两个读者：**人和 agent**。他列的几条很扎心：人和 agent 的需求根本不同，人要 TL;DR，agent 乐意读 100 页；付费墙有天花板，订阅者更愿意为福利和社群付钱而不是为了读完一篇文章；agent 正在连广告和赞助一起吃掉，而全行业都靠"人亲眼看到广告"活着，没人想清楚 agent 流量怎么变现。他的结论是内容要往马斯洛上层走，去做情绪和归属感，因为"真人连接"在分不清对面是人还是 agent 的世界里只会更值钱。
**为什么值得关注**：这不是抽象预测，是内容行业正在发生的收入结构变化。
https://x.com/petergyang/status/2128547882261532843

**Peter Yang 另一条**引用了 Ramp 的数据，说最让他意外的是 OpenAI 在增长上落后 Anthropic 十二个位次。
https://x.com/petergyang/status/2128634684859097546

**Matt Turck（FirstMark VC，MAD Podcast）** 放出与 Nathan Lambert 的对谈，话题密度很高：Google 的回归、什么让一个 AI 研究 lab 的文化能赢、Anthropic 的文化与安全盲点、Dario 关于"放慢前沿"的新文章、lab 该不该把最好的模型留在内部、**为什么可读的思维链正在消失**、coding 之后 AI 下一个自动化什么、为什么他怀疑"纯软件奇点"、离开 Allen Institute 创办非营利的 Trillium、开放 post-training 研究的真实成本、开源模型如果不便宜为什么还要用、以及"美国 AI，中国根"到底谁在蒸馏谁。
**为什么值得关注**：议程本身就等于一份当下 AI 研究界的问题清单。特别是"可读 CoT 消失"和"开源模型的经济学"两段，对做 agent 可观测性和模型选型的人直接影响决策。
https://x.com/mattturck/status/2128599927366300118

**Nikunj Kothari（FPV Ventures 合伙人）** 发了条很长的吐槽，讲创始人报 ARR 的花活：号称 ARR 是 xM，问上月实际到账多少，答案是 1/50；号称 18 个月 runway，细问发现只有在合同全额兑现的情况下才成立，否则 4 个月；号称盈利，细问是"把这几项去掉之后净额为正"。他的落点是"资本可能充裕，但你的时间和声誉不是"。
**为什么值得关注**：AI 时代 metrics 通胀的现场记录。融资环境热的时候这类故事会系统性增多，看项目的可以当 checklist 用。
https://x.com/nikunj/status/2128534336895111609

---

## 五、其他快讯

**Swyx** 澄清 Latent Space 正在招全职记者、制片和研究员，覆盖创业公司、企业、模型与产品评测三个方向，SF 优先、美国远程可接受。
https://x.com/swyx/status/2128659841426325550

（本期 Nan Yu 的三条、Garry Tan 的两条、Dan Shipper 的一条均为无上下文的短引用或活动推广，信息量不足，未收录。）

---

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
