
AI Builders Digest — 2026-12-06

今天分量最重的是一条播客：Anthropic 押注的 AI 服务公司 Ode 第一次公开露面，讲清楚了两件事，agent 落地的钱到底怎么赚，以及什么时候才真的该上 agent 而不是确定性 pipeline。X 上主要在吵两个问题：agent 该跑在云上还是你自己的电脑上，"以 agent 为中心建公司"到底能省掉多少人。

## X / 推特

**Peter Yang（做实用 AI 教程和访谈）**
两条推正好构成一场争论，值得一起看。他说自己的工作方式已经变成"给 agents 一些很模糊的 prompt，让它们去挑有野心的任务，然后我去打一关 GTA 6，在手机上抽查进度"。但同一天他又唱反调：不太理解云端 agent 线程在日常知识工作里的价值，"它们用不了我的主浏览器和电脑，任何需要保持登录的网站都很痛苦"，做视频剪辑也不想为了改几刀就把几十 GB 素材传上云。他自己留了口子："我理解云端线程在写代码上很强，我是不是漏了什么？" 这条 206 赞、113 条回复，是当天争议最集中的一条。
https://x.com/petergyang/status/2128900038587998660
https://x.com/petergyang/status/2128920435064816074

**Guillermo Rauch（Vercel CEO）**
Vercel 的 AI Gateway 在送免费 tokens，但附了条件：推理必须在美国境内、由一家主要实验室提供，且不是 ZDR（零数据留存）。对做多模型路由的人来说，这是把合规约束直接当成促销卖点的一个样本。
https://x.com/rauchg/status/2129060506384380266

**Aaron Levie（Box CEO）**
他的判断是：今天才起步、且以 agent 为核心来设计工作流的公司，对同行业的传统企业有结构性优势。原话意思是，当大部分执行由 agent 完成时，"你怎么驱动工作流、怎么管理信息让 agent 和人协作、甚至怎么定义产出和目标"全都要重新设计，而不只是在旧流程上挂一个 AI。规模感给得很直白：10 人公司越来越像 100 人公司，1000 人公司最终会有 1 万人的产出。他预期会冒出一批从第一天就这么搭的新公司，也会看到邻近玩家借 AI 扩大野心、跨界进新品类。这条互动不高，但属于会被反复引用的框架。
https://x.com/levie/status/2129092696388354389

**Garry Tan（YC 总裁兼 CEO）**
他转发一家公司的数据并下结论："7 个月从 0 到 8000 万美元年化收入，3 个联合创始人，一支 agent 舰队。靠 agentmaxxing 扩张的新时代到了。" 1403 赞。YC 掌门人用这种口径描述增长范式，对接下来一年的融资叙事会有实际影响。
https://x.com/garrytan/status/2128996104624832709

**Dan Shipper（Every CEO）**
两条都很实用。一：如果你每次换模型都要手改 prompt，那就去用 DSPy，"你给例子和打分方式，它替你写 prompt"，Every 负责 evals 的 hammer_mt 写了一份指南。二：他访谈 Basecamp 的 Jason Fried，全是 agent 落地的一手细节。HEY 正在被重写成 6 个原生 app，约 10 周完成，过去要一年以上；客服团队第一次开始提交 PR。Fried 认为"SaaSpocalypse 这个词太宽"：每月付 79 美元的 Basecamp 用户没动力自己造，而且"给自己做一个"比"给 60 个人赖以为生的业务造一个"容易一千倍。Shape Up 的 appetite 变小了但纪律得留着，否则产品会变成"郊区蔓延"。他还说现在探索太便宜，员工有想法不用写 pitch，"just go make it"。最狠的一句是"为两个物种设计"：agent 又快又多，会把人类的声音淹没。
https://x.com/danshipper/status/2128932460205388143
https://x.com/danshipper/status/2128905274945872095

**Swyx（smol.ai、Cognition 等，Latent Space 播客）**
他指出 Forward Deployed Engineering 是增长最快的技术岗位类别（引 Lenny 的数据），并借此放出 Latent Space 新一期，也就是下面这条播客。Ode 团队第一次公开讲话，讲了从 Fractional 一路拿到 Ant、Blackstone、Hellman & Friedman、Goldman Sachs 等 15 亿美元的全过程，用的是一支约 100 人的团队，做的是服务业。
https://x.com/swyx/status/2128964891298144590

**Google Labs**
Project Genie（Genie 4）对 Google AI Ultra 订阅者开放，AI Pro 用户可以排队。他们强调是和导演、艺术家一起打磨的，要做成"讲故事的人思考的方式"。世界模型类产品正在从 demo 走向订阅制分发。
https://x.com/GoogleLabs/status/2128938416318677249

**一条轻松的（Thariq / Nan Yu）**
OpenAI 的 Thariq 说他和 swyx 在聊"为什么那么多做 pretraining 和 RL 的负责人，以前都是游戏公会会长"，把游戏当成成就的代理指标。Nan Yu 补了一句："我永远看好有成就的 WoW 和 Magic 玩家。" 顺带一提，Thariq 另一条"感谢 AI 公司最近对公众的透明度，有些东西不久前还是被严格保守的秘密"拿到 2547 赞，是当天互动最高之一，但他没点名具体是哪件事。
https://x.com/trq212/status/2128900569637208571
https://x.com/thenanyu/status/2129013217884270813
https://x.com/trq212/status/2128935186499063961

## 播客

**Latent Space：Inside Ode with Anthropic's $1.5B AI Services Bet（Eddie Siegel 与 Hugh Wimberly）**
https://www.youtube.com/watch?v=KpqDOP3YoTo

一句话背景：Ode 前身是 Fractional，做 AI 服务交付，现在成了 Anthropic 与 Blackstone、Hellman & Friedman、Goldman Sachs、Ant 等的合资公司，融资 15 亿美元，团队约 100 人。他们押的命题很直接："我们认为现在真的可以建一家万亿美金级别的服务业公司。"

**为什么实验室需要养一家服务公司**
Eddie 的解释是，Anthropic 能提供很好的 primitives，但"如果你是前面说的那种医疗公司，你不可能只是买一个 Claude 就完成转型"。Anthropic 的客户需求远超其自身交付能力，原话是"以我们目前的人头，面前是一个世纪的工作量"，所以需要一家能超高速扩张的公司来接住需求。有意思的是他们保留了独立性，是合资而不是被收购，理由之一就是不想变成"只用某一家工具"的团队。

**单位经济学：小队，且只有小队**
最反直觉的论点是人效。"四个对的人，配上对的技术、对的初始条件和客户 buy-in，可以在几个月内对一家公司产生十亿美金级的影响。" pod 通常是两三个工程师加一个前 deployed PM。对比给得很狠：他们见过传统服务商派 30 多人做几个月，最后交付的"源码"是塞在 Word 文档里一页页贴过去的。而且他明确说这靠 Claude Code 才成立："如果不能委派这么多工作、产出高这么多，我们做不到。"反过来他批评人海计费模式："你的工作在 Claude Code 下当然容易了一倍，现在你得找两倍的工作量，才能报同样的工时。这是我们不想待的位置。"

**FDE 的定义之争，以及他们招谁**
Jesse Zhang 那句"FDE 的工作是吃进痛苦、排泄出产品"被拿出来讨论，Ode 的反应是"这是 Palantir 视角"。他们招的不是解决方案架构师，而是通用型工程师：团队一半是前创始人，约 80% 有 10 年以上通用软件工程经验，进来之后再训练成 AI 工程师。核心约束是供给而不是需求："世界上能说'我去过五家公司、用 AI 改造过它们'的人非常少，你招不到。"所以扩张上限大约是每年 6 倍。

**最硬的技术判断：什么时候才配用真 agent**
这段是全场最有价值的部分。agents 这个词最热的时候，他们给客户的建议是"别想太多，现在还没准备好"。做法是尽量约束问题、给尽可能少的 agency，用一串离散步骤（很多是确定性的）拼成 pipeline。当年市场上最 agentic 的东西是 Devin，"我们试了，把它 fire 了"，然后一直等到"it's actually good now"的时刻才回头。转折点来自 evals：每个 engagement 都建一套 eval，从最简单的做法开始，"然后有一天，得分最高的那个东西是一个真正的 agent，给 agent 一套工具让它自己决定做什么，胜过了所有 pipeline。我们这才说，现在到时候了，要改掉所有做法。"结论是要保持 nimble，不要重复同一套实现。

**明确不建平台**
被问"你们积累的东西不沉淀成平台吗"，答案是否定的："The model is the platform." 他补了一句更本质的："那是不理解 code 已经变便宜这件事。" 知识和经验长在人身上，不在代码里，所以他们的扩张方式是招人和并购（最近收了 Casper Studios 补服务线），不是做产品。

**客户最常提的三个伪需求**
一是跟业务 case 松散连接，只是"被告知必须上 AI"，于是把公司一百年积累的所有表面都塞给 AI。二是"我们数据太乱，要先做一个大一统数据项目"，这在很多情况下是借口，因为"agents 很擅长读非常非结构化的东西"。三是 code modernization，名声很响，但"我们从没亲眼见过今天的技术能可靠地做到"，他们接的第一个这类项目客户称价值 30 亿美元/年，所以设了中间里程碑，而不是等一年。
另一个反直觉的落地经验是 change management：让用户在昨天就登录的同一个 UI 里看到表单已经被预填好，远好过让他们去用一个新 chatbot，"那感觉像几年前跟 Alexa 说话"。

**两个具体案例**
一家做合规工作流软件的公司，新客户 onboarding 要几个月，其中上百小时都耗在 UI 里点配置。Ode 做了个 copilot，把往来邮件、需求文档、客户手上现成的 PDF 喂进去，推断出配置，直接调内部 API 完成设置。另一个是医疗编码，按超出成功标准的收益分成，他们估算医院最终会比以前多拿到数十亿美元。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
