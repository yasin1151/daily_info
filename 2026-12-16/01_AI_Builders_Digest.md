
AI Builders Digest — 2026-12-16

主线：今天的信号集中在「agent 从演示品变成能长期挂着跑的工具」。OpenAI 放出 Skydive（快速 computer use），Google 把 Gemini agent 做成一条连续对话线程并免费开放，Vercel 给 agent 域名接上部署基础设施，Anthropic 让 Claude 直接生成桌面 Widget。反过来，一条播客讲了另一面：真正的瓶颈不是算力，而是数据策展。

X / TWITTER

**OpenAI CEO Sam Altman** 连发两条预告 + 一条体验感言，核心是今天放出的 Skydive：极快，跑通的时候「像超人一样」，并称这是「技术还能变好多少」的一个小提醒。他把另一条称为「圣诞礼物」（不是）。这是今天讨论度最高的东西（单条 1.6 万赞）。
https://x.com/sama/status/2132570430586376613

**OpenAI Codex & ChatGPT 负责人 Thibault Sottiaux** 补了落地细节：Skydive 先上 macOS，Windows 随后；先给所有 Pro 和 Business 100 套餐，假期期间会给部分 Plus 用户放量，理由很直白，「这东西非常吃算力」。他另发了一条「48 天后 / 旁白：结果人家确实 lock in 了」的调侃，指向同一波更新。
https://x.com/thsottiaux/status/2132558049995010532

**Google VP、负责 Google Labs / Gemini App 的 Josh Woodward** 宣布新版 Gemini agent 上线：一个连续的对话线程，像给信任的助手发消息，既能答快问题也能派后台任务，免费，今天起在美、加、澳、韩铺开。他提到一个内部阈值判断法：上周临时关掉时，用户抱怨并要它回来，说明过了临界点。普通聊天不受影响，仍在写代码和深度工作上最好用，同时他们在内部测试一套能和今天 agentic harness 对齐的升级版 chat harness。
https://x.com/joshwoodward/status/2132521071551402326

**AI 教程作者 Peter Yang** 实测 Skydive 打星际 2：能赢 Easy、可能赢 Medium，打不过 Hard；宏观好、微操差。他给出的归因是，真正解锁「更快的 computer use」的是原生理解视频和音频的模型，OpenAI 和 Gemini 现在都有了。并提醒这方向的先行者是 Farza 和 Clicky，六個月前就开始做了。
https://x.com/petergyang/status/2132709803478905193

**Every CEO Dan Shipper** 发了 Skydive 的 vibe check（627 赞），另外吐槽了一句：名人署名社论本来就大多是代笔，只是现在更便宜了。
https://x.com/danshipper/status/2132636143149887702

**Swyx（smol.ai / Cognition）** 给了个反面参照：六个月前 computer use 还被认为是「太慢了，得换新的训练范式」。他另外补了一句切换模型不是简单替换，「它们长处不同」。
https://x.com/swyx/status/2132643502832169199

**Anthropic 官方账号 Claude** 上线 Home Screen Widgets（beta，Pro / Max / Ultra，iOS 26.4+ / Android 12+）：描述你想要看什么，比如下一个会议要点、匹克球比分，Claude 就把 Widget 造出来，还能接上你连接的应用并保持更新；Android 上还能滚动和输入。单条 7.1 万赞，是今天互动最高的产品发布。
https://x.com/claudeai/status/2132534213522149429

**Vercel CEO Guillermo Rauch** 宣布 @bot 接入 Vercel：「最好的 agent 接口跑在最好的部署基础设施上」，并且一支 bot 团队现在可以端到端搭建并运营任何类型、任何规模的在线生意，从 1 个访客到 10 亿。（1520 赞，对 agent 工具链是个明确的信号）
https://x.com/rauchg/status/2132615010811851148

**OpenClaw 的 Peter Steinberger** 认为 Astra 原生理解音频视频之后，一大批用例同时变得更好、更快、更便宜，不再靠转写之类的技巧，「这还只是开始」（2407 赞）。
https://x.com/steipete/status/2132570587646365909

**Anthropic 研究员 Alex Albert**：一个看着你干活、实时教你搭任何东西的 AI，像自己小时候的梦想。以后架个摄像头就能实时被指导任何事，从焊接焊点到挥杆。趋势判断一致：从文本 chat 走向「观察+实时反馈」。
https://x.com/alexalbert__/status/2132636504531046574

**SPC 合伙人、Dropbox 前 CTO Aditya Agarwal**：他认为 Apple 还没意识到自己的软件、操作系统、应用栈正在被颠覆到什么程度，顺便嘲讽 SiriAI 连语音转文字都做不好。
https://x.com/adityaag/status/2132698868924170478

**Box CEO Aaron Levie**（今天最重要的一条结构性观点）：未来护城河不再是你组织的数字产出，因为任何数字内容的处理和生产时间都被加速了至少 100 倍，产出本身会被抹平。剩下的护城河只能是那些模型加速不了的东西：物理定律限制、用户网络效应、客户信任、大量数据的积累、监管与 IP、以及来自客户反馈回路但进不了模型的经验。
https://x.com/levie/status/2132709049334734938

**FirstMark 的 Matt Turck** 观察：谈薪时候选人现在直接让 AI 写「我该拿什么、全部列出来」的邮件，导致条款和金额同时通胀。
https://x.com/mattturck/status/2132569245603045706

PODCASTS

**Unsupervised Learning — Ep 99: What's Next for AI Training Data: Synthetic Data, RL & Owning Your Model**
https://www.youtube.com/watch?v=dL4GstJ-s-Y

一句话结论：所谓「数据墙」被严重高估，公共互联网远没被榨干，而合成数据的正确做法是「改写」，不是「让大模型凭空生成」。

嘉宾是刚成为 unicorn 的 Datalogy 创始人 Ari（凭记忆的播客主持人 Jacob Efron，从神经科学博士转做 ML）。他直接反驳了 Ilya 关于 pre-training 已死、数据被用尽的判断，并给出一个漂亮的证据：多个公开数据集都是 Common Crawl 的不同过滤版本，训出来的模型性能相近，但它们选中的数据几乎完全不重叠，说明大家都在过度过滤，各自把别人用得上的数据丢掉了。他的比喻是手挤橙子：榨完觉得渣子没用了，丢进榨汁机还能再榨出三倍的量。

合成数据有两条路，他强烈站在第二条。第一条「生成式」是让前沿模型写一本数学教科书给你训（如微软的 Textbooks Are All You Need），本质是伪装成数据的蒸馏，学生永远超不过老师，错误会一起传下去，反复迭代必然 mode collapse。第二条「改写（rephrasing）」是挑一个真实高质数据点（比如一篇关于收购失败的新闻），让模型把它改写成阅读理解题、NotebookLM 式双人播客、CNBC 式点评，一二十个不同格式。关键差别是信息来自那条原始数据，不来自模型，所以改写用很小的便宜模型就够，训出来的模型能超过改写者本身。踩坑点是指定哪些数据点做增强比怎么改写更关键，随机挑子集做是中性甚至有害。

RL 环境上他讲了两条硬标准。一是「金发姑娘区」：太难题目全零奖励，太简单饱和后也是浪费算力。二是可 hack 性。他拿自己读博时训练猴子的经历举例：本该靠理解抽象概念才能解的任务，猴子发现其中一个屏幕亮度高了 0.5%，直接靠这个拿到 75% 正确率。他的判断是「models are the ultimate reward hackers，模型是终极的 reward hacker」，并点名 Harvey Lab 这类 agentic benchmark 能被纯格式技巧刷出来。RL 是刀尖上的活，做错了是明确在教模型错的东西。

再往上是商业判断：给定成本下，专用模型永远打赢通用模型；能用的点是那种规模化的产品、推理成本开始吃掉毛利的时候，一家公司通常 3 到 10 个关键任务值得训自己的模型，大型金融机构最终也就几十到几百个，他不相信会到几万个。他自己 2027 年底前，企业只需要很少的 AI 人才就能走通这条路。控制权才是核心动因：在别人的 API 上搭，前沿实验室会来跟你竞争、吃掉你的差异化、拿走你的毛利，最后涨价或断供。为此他们做了数据策展的自主研究 agent，独立发现的 recipe 比现有最佳方案 token 效率高上百倍，超过 Claude Code 等 harness，不需要人介入。他还提到一个反直觉发现：DataSmith 找到的提升编码性能最好的办法，是加更多数学数据。

其他值得记的细节：文本上他们比最好的公开数据集算力效率高 6 到 20 倍，VLM 上超过 100 倍，因为 VLM 数据集目前质量差得多；量化机构（如 HRT，本轮也是投资人）要用 LLM 做回测就必须有严格知识 cutoff 的自研模型，「当今 2026 年的模型什么都知道，它会作弊」；他认为数据供应商这门生意有期限，实验室越来越担心信息从供应商流出去，Applied Compute 被 Palo Alto 收购在他看来是「企业自持模型」这件事的验证。

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
