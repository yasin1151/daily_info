
**AI Builders Digest — 2026-12-12**

数据源：16 位 builder / 34 条帖子 / 1 期播客（feed 生成于 2026-12-11）

今天的主题很清楚：coding agent 的入口在从 IDE 挪到「随口说」，而引擎侧真正的工作从「搭 harness」变成了「写 eval」。

---

### 一、X / Twitter

**Boris Cherny（Anthropic，Claude）— Duet 转正，语音直接产出 PR**

Duet 从 research preview 走向正式发布，Pro / Max / Ultra / Team 套餐不再有 waitlist。他描述自己的用法：散步时对着 Duet 把 to-do list 讲一遍，回到电脑前 Claude 已经把 PR 开好，或者代码直接落地可用；在同一个线程里可以起 Project、起 Claude Code session，也能查看跑在本机上的 session。

为什么值得看：语音 → 任务拆解 → 可用的 PR，这条链路一旦稳定，coding agent 的入口就不再是 IDE 或终端，而是「你说话的地方」。这也是 1870 赞的原因——它描述的是使用方式的改变，不是功能点。

https://x.com/bcherny/status/2131105499487887415

**Claude 官方（Anthropic）— 少问三分之一**

Duet 已上 iOS / Android / Mac / web，企业版可申请 private beta。关键改动是：启动邮件、日历、文档类工作前的确认提问减少了约三分之一，并且可以一次性告知哪些步骤可以免问；付款、删除这类高风险动作仍然要审批。

为什么值得看：审批疲劳是 agent 落地最真实的摩擦力。Anthropic 在调的其实是「问多少」这条曲线，这比模型涨点更决定 agent 能不能进入日常流程。

https://x.com/claudeai/status/2131090975585914994

**Thibault Sottiaux（OpenAI，Codex & ChatGPT）— 当日互动量最高**

「Entering an era of leaps and breakthroughs」，2768 赞、1932 条回复，同一条还在征集「What else should we improve?」。帖子本身只有一句话配图，没给细节，但回复区的量级说明 Codex 侧有一批用户在集中反馈。

https://x.com/thsottiaux/status/2131156698006159392

**Nan Yu（OpenAI，Codex）— 做减法**

他直接承认 app 变得太复杂，设计团队做了一轮大幅简化，说 codex 现在手感好多了，会继续推质量和可用性。另一条自嘲「product manager」拿了 1152 赞。

为什么值得看：工具链开始从「堆功能」转向「减功能」，这通常是产品进入日常使用阶段的信号，而不是 demo 阶段。

https://x.com/thenanyu/status/2131080812401737931

**Guillermo Rauch（Vercel CEO）— 我们的工作从 DX engineering 变成 eval engineering**

Vercel 用 harborframework（powering terminal-bench）做了一套更难的 Next.js stealth eval，题目取自他们自己在 Vercel 代码库里解过的真实边缘 case——那种最终导致产品缺陷的细节。结论：Fable 的 IQ 最高，Neon 是当下性价比最好的模型；但模型还差得远。他的原话是团队的工作已经从「DX engineering」转向「eval engineering」，目的是让 agent 表现尽可能好。

为什么值得看：这是一家一线基础设施公司公开承认，现在最核心的工程投入是评测体系而不是开发体验。对任何做自研引擎的人来说，这句话比模型榜单有用。

https://x.com/rauchg/status/2131082259918938388

**Peter Yang（AI 教程作者）— antigravity 正在憋 harness 大版本**

他和 antigravity 团队的 Kevin Hou 吃饭，把各种缺失功能当面吐槽了一遍，对方的暗示是他们正在 harness 上做一个大东西，「相当于从 Gemini 3.5 到 Neon 那一跳」。

为什么值得看：2026 年的竞争焦点明显从模型转到 harness（同一个模型，不同 harness 效果差一个代际），这条是来自竞争对手内部的侧面确认。

https://x.com/petergyang/status/2131183066236465495

**Amjad Masad（Replit CEO）— 拿开源数据训的模型就该开源**

他的主张：AI 用公开数据训练，就应该是公共品。至少 pretrained base model 要公开，公司可以在私有数据和私有环境上做 post-training 并保留私有。他说 Replit 在 22–23 年最早训 coding model 时就想得很清楚——既然模型是用开源代码训的，它就必须开源。另一条更出圈：他做了件 T 恤，上面印着一整个从 Hugging Face 下下来的模型权重，「COME AND TRACE IT」，致敬 90 年代抗议政府限制加密的 RSA T 恤，1887 赞。

为什么值得看：开放权重之争已经从推特吵架变成产品和文化符号，并且和下面 Garry Tan 那条形成同一阵营的呼应。

https://x.com/amasad/status/2131273343470915880
https://x.com/amasad/status/2131109776130252818

**Garry Tan（YC 总裁兼 CEO）— Keep open weight models legal**

一句「Keep open weight models legal」，另一条说 speech-to-speech 对多模态模型干真活是件大事。

https://x.com/garrytan/status/2131265227027312837

**Aaron Levie（Box CEO）— 企业 AI 的四类套利机会**

长帖，核心不是技术而是速度：企业落地 AI 之所以难，除了技术和流程改造本身，还因为变化太快——几乎每周都有新的 harness 最佳实践、新模型、新解锁的能力类别、新的安全范式、新的 agent 编排方式；有些进展是在旧想法上叠加，有些则直接抹掉旧系统，光是「跟得上」就已经极难。所以「把 AI 前沿接到公司真实业务」这件事有巨大的套利空间。他列了四类：企业内部的 AI / FDE 角色；帮企业导入最佳实践的部署公司；交付端到端方案而非横向积木的应用 AI 公司；agent-native、直接把结果交付给客户的服务公司。

为什么值得看：这是目前对企业 AI 服务市场结构拆得最清楚的一版，四类机会分别对应不同的护城河。

https://x.com/levie/status/2130921538115469704

**Matt Turck（FirstMark VC，MAD Podcast）— 每一段软件都要被持续重写**

他和 Factory CEO MatanSF 的对话，章节本身就是一份 agent 工具链的问题清单：agents 做「针尖找针」这类活非常强；工程师会变成安全工程师；炫耀「我跑了 50 个 agent」没抓住重点；IDE 没死但不是未来；企业落地从 cyber 开始；代码变多但产出不变、review 成了瓶颈；agent 可以跑几周（Missions / Workstreams）；长跑 agent 的 context rot；model-agnostic 的 harness 表现更好；以及「给 agent 一台电脑」还是「给一堆 MCP 工具」；模型厂会不会把 harness 吞掉。他还提到 Factory 部分团队 70% 代码是 AI 写的。

https://x.com/mattturck/status/2131126601186189373

**Madhu Guru（Meta，AI Sr Director，前 Google Gemini/Veo）— 装懂也要能泛化**

一篇很尖的自嘲：模型智能在指数增长，「我们装懂的能力跟得上吗」？过去一年大家在 X 上假装对 Navier-Stokes、黎曼猜想很有想法，还自信地讨论 P = BQP；但装懂也得跨领域泛化——很快生物、医学、材料会有突破，我们得在几小时内对所有这些形成强观点。结尾一句「prepare.」

为什么值得看：一线研究者对「AI 进展 vs 人类理解」的吐槽，也侧面说明下一波预期突破在科学领域而不是聊天。

https://x.com/realmadhuguru/status/2131193127457403283

**Josh Woodward（Google VP，Google Labs / Gemini）— 眼镜开卖**

41 克、单次充电 9 小时、70+ 语言实时翻译、带物理关闭开关，音频质量适合通勤打电话和听音乐。

https://x.com/joshwoodward/status/2131074439009947711

---

### 二、Podcast

**Latent Space × Syntax.fm：Inside Lovable — Engineering the $13B Vibe Coding Machine**
嘉宾：Fabian Hadin，Lovable CTO 兼联合创始人（13B 估值、600M ARR、用户累计建了 7000 万个项目）

这期信息密度很高，几乎全是引擎工程细节，挑最能用的说：

**多 agent 的真实形态。** 起点极简陋：一条 prompt、一次回复、用 regex 把代码从回复里抠出来。现在是可以互相调用的多个 agent，agent 可以 fork、它跑的「电脑」也可以 fork，能并行开 100 个 agent 探索同一个问题的不同解法，再合并回一个方案给用户。他们早期就做 RAG：某个库报错，通常是因为模型训练数据里的库版本过时，那就把最新文档注入进去。

**能不能 scale 到 100/1000 个 agent，取决于「能不能验证」。** 这是全场最硬的一句。编译错误、类型错误容易验证，所以好并行；但 Lovable 80% 的用户是来做一个能赚钱的生意，那时候要验证的是「你有没有给用户创造价值」——这只能靠产品指标（付费、留存、转化）当信号，靠 agent 自己去 fan out 试落地页文案、onboarding 流程、产品结构。

**最惨的教训：不要为未来的模型设计系统。** 他们早期过度投资于「等下一代模型来了就能用」的架构，结果投过头了。他现在到处给的建议是 build for what works today，因为把当下模型的智力榨出来本身就有巨大价值。配套的做法叫 de-harnessing：为一个模型精心调过的 harness，换个模型或新一代就全废，所以他们把系统做得能快速适配任何模型，而不是把某个模型调优到极致。

**自研路由 + 按 output token 计费。** 有自研 routing 模型：改个按钮颜色这种请求没必要上大模型，走小模型甚至自己 fine-tune 的开源模型，既快又便宜，不确定才路由到最强模型。定价从「一条消息一个 credit」改成按实际 output token 计费——起因是新模型话变多，毛利率直接被打穿。

**一个工程师一周把 Vite 用 Rust 重写。** 项目叫 Orange Juice。逻辑很干净：build tool 是可验证的，输入输出对得上就行。动机是资源——本地开发不在乎几百 MB 内存，但乘以每天百万次就在乎了。已经开源。他顺带说，以后会有越来越多公司 fork 开源项目为自己的场景做优化，同时持续 rebase 上游，这是 AI 时代一件新的事。

**现在的瓶颈不是架构，是全世界 DRAM 的产能。** 下一 frontier 是现实世界的业务动作：注册公司、开银行账户、给自己一张信用卡、也给 agent 一张信用卡。

**对「AI 生成的东西长得都一样」的回应。** 他说 slop 不是一开始就是 slop，是看多了才认出来；所以设计团队跑了大规模 eval，让初始生成更有主见，避免用户没品味时掉进「紫色 slop」。

另外两个值得记的商业判断：一是不靠 Codex / Claude Code 的订阅补贴也能留住用户，因为代码写完之后还要托管、数据库、支付、分析，Lovable 全包了；二是内部曾有一份 memo 叫「Kill CMS」——有了自然语言加实时预览的编辑体验，传统 CMS 没必要存在。

https://www.youtube.com/watch?v=BSh9_j5MtOA

---

一句话收束：这周所有人的动作都指向同一件事——模型能力已经不是瓶颈，能不能验证 agent 干得对不对、能不能让 harness 不随模型换代作废，才是自研引擎真正要解决的问题。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
