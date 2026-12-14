
AI Builders Digest — 2026-12-15

本期收录 12 位 builder 的 28 条推文和 1 期播客。今天的主线只有一条：写代码的成本已经大幅下降，代价是产品里出现了大量自动生成的内容，稀缺的东西从“做出来”变成了“删掉它”和“判断哪一条值得留”。Basecamp CEO Jason Fried 的播客是本期核心。

## X / Twitter

**OpenAI（Codex & ChatGPT）Thibault Sottiaux** 第二次向私信随机发 500 个兑换码，并说“Doing this again, now with DMs fully open as that wasn't fair otherwise”。第一条公告有 11,840 个赞、4,772 条回复，评论区基本在刷自己想要的码。他还发了一句“Some fun things people said or tried”，展示收到的各种请求。Codex 正在通过个人账号大量发码来拉新，围绕配额和邀请码的社区热度已经接近抢购。
https://x.com/thsottiaux/status/2132339476580172101

**OpenAI（原 Claude Code 团队）Thariq** 的一句“gonna need to build streamer mode into Codex”拿到 6,556 个赞，他随后又贴出“Anti-vibe coding vibecoding club”（1,502 个赞），并说自己“just trying to mess around with streaming and vibecoding with Codex”。把 Codex 当直播工具用的人越来越多，产品端才意识到需要“主播模式”，例如隐藏敏感信息、使用大字号视图。这个需求很具体，也容易被忽略：agent 的界面正在从 IDE 走进直播和演示场景。
https://x.com/trq212/status/2132281813284602212

**Peter Yang** 引述 Linear CEO Karri Saarinen 的一段话，是本期最值得注意的产品观察：“People are running a lot of agents, but at the end of the day they feel confused and wonder, 'What did I actually accomplish?'” Karri 的解释是：人们喜欢 to-do 应用，是因为一天结束可以打勾，感觉自己真的做了什么；他的解法是把项目放进 workbench，让上下文持续汇入，自动生成 issue 并收集已经做的工作。agent 的产出很快，但人的“完成感”没有同步增长，这是目前 agent 工具链中没人解决好的界面缺口。
https://x.com/petergyang/status/2132279447936254228

同一位 Peter Yang 还贴出实测：用 GPT-6.3 Astra Ultra 的 persistent mode 重做 GTA 6 预告片的 4 个镜头，“it used only 3% of my Pro limit”。他评价人物在车里仍有点僵，但一小时的产出已经“pretty good”。长时运行的 agent 用来制作视频，成本数据已经可以拿到台面上计算。
https://x.com/petergyang/status/2132254033054498842

**YC CEO Garry Tan** 的这条 2,400 赞：在人人能生成的时代，他仍然认为“you still have moats. Your taste. Your agency. Your personal and company brain. Your own skill files. Your own deterministic tests for agent output.” 并发问“You really should be making your own gstack. You should be using gbrain.”，随后贴出可自托管的开源版本，并说它能“work with your existing agents whatever it is”。这是把“个人和公司的记忆、skill 文件、针对 agent 输出的确定性测试”当作真正的生产材料来建设，和自研引擎、Agent 工具链的关切高度重合。
https://x.com/garrytan/status/2132175412239483178

**Box CEO Aaron Levie** 一篇长推：游戏、动画、电影、建筑、实体产品设计、营销等创意行业“are about to undergo massive transformation”，因为 agent 能以极小成本产出顶级质量内容。他列出五点，最具体的是“The storyboarding process on anything will be 10X faster and 10X richer in quality”，以及独立制作人的窗口期（“Fantastic time to be an indie producer (assuming you can get distribution)”）。结尾回到老结论：“Experts with taste will always still get ahead the most. There will be tons of slop.” 软件之后，下一个被成本下降冲击的是内容制作，但分发仍是瓶颈。
https://x.com/levie/status/2132346105824502059

**Vercel CEO Guillermo Rauch** 公开支持 vibe coding，并且直接反驳“专家”：“We're already seeing people who have never touched code build mind-blowing things... This will make some 'experts' extremely mad.” 他用 Steve Jobs 做 iPhone 是先从用户体验倒推工程打比方，又讽刺只写 add(2,2)==4 测试的工程师“Forest or trees”，最后落到“Focus on shipping.”（1,677 赞）
https://x.com/rauchg/status/2132198167341109454

同一位还观察到 X 的自动翻译“is genius”，让他第一次读到日文、中文用户的原创内容（1,394 赞）。这类产品层面变化也值得记：跨语言信息流正在改变谁的观点能被看到。
https://x.com/rauchg/status/2132268668138688620

**Replit CEO Amjad Masad** 把叙事从写代码转到安全：“Much of the world's critical infrastructure runs on aging software because modernizing it was economically infeasible. AI is changing software economics, ultimately tilting the balance of power toward cyber defenders.” 他为 Semafor 写了“self-healing software”这一时代。改造成本长期压着遗留系统的现代化，agent 把这笔账颠覆了，防御方第一次拿到成本优势。
https://x.com/amasad/status/2132195021084610570

**swyx（smol_ai / Cognition）** 那本 6 年前写的 Coding Career 意外成了“假设 coding 已解决之后还剩下什么”的书：“it mattered before, but it REALLY matters more now”。书和有声书全免费，印刷版按成本价卖（排版由 GPT6 Astra 同步处理，内容全是人写的）。331 赞。coding 被解决后剩下的能力是判断、写作和分发，和 Garry Tan 的 taste 论、Levie 的结论是同一条线。
https://x.com/swyx/status/2132179190464340183

**FPV Ventures 合伙人 Nikunj Kothari** 对 2027 年的判断：“2027 is going to be the year where mankind will start using tokens to rewrite every single fundamental building block of technical architecture written by humans”，同时还要用“a LOT of tokens”去给公司打补丁、防坏人。他认为市场“still hasn't truly priced it in yet”。安全 token 支出正在成为下一个独立的预算科目。
https://x.com/nikunj/status/2132287124024303811

**Zara Zhang** 引用 Harvard Magazine：2025 到 2026 年哈佛 CS 专业人数下降 25%，哲学专业在增长。人才供给的转向比就业市场慢一拍，但值得记。
https://x.com/zarazhangrui/status/2132319249083588905

**Nan Yu、Dan Shipper** 本期没有实质内容（Dan Shipper 只有一句 evergreen tweet 和实验说明链接），略过。

## PODCASTS

**AI & I by Every — Is the SaaSpocalypse Real? With Basecamp CEO Jason Fried**（2026-12-04）

一句话结论：Fried 把“任何人都能生成任何东西”当作既定事实，所以 Shape Up 的核心从“先想清楚再花六周”变成了“先做出来再 ruthless editing”：灵感（Appetite）从六周缩到六天，产品纪律反而更重要。

一年前 37signals 还是“用 AI 查文档但不让它写代码”的典型，DHH 那句“我每次用 AI 都感觉能力从指尖漏出去”就是当时的态度。现在整个公司都在用，变化最直接的是性能目标：Hey 邮箱的后端被几周重写完，六个原生平台（Linux、Mac、Windows、iOS、Android、iPad）从零同时重建，原本要一年半，现在撑十周，因为“exploration 现在太便宜了，what if 变成 let's find out”。客服团队开始提 PR。连小功能都改成 demo 文化：想提想法，不要说 pitch，直接“Go make it, we can look at it together”；pitch 是抽象，他更愿意看真的东西。

但他反复强调“Suburban sprawl in your product”：一切都能加进去时，产品会长成一团各有各功能的郊区，而不是走路十分钟什么都有的城市。“A product still has to be an idea. It still has to have a vision. It still has to have edges. It still has to be a complete idea.” 这句话是本期最值得抄下来的一句。

更关键的产品问题：agent 的“双速”。Basecamp 的 activity 视图以前是他每天扫一遍全公司进度的地方，现在完全被 agent 活动淹没，人类活动根本看不见，尽管人类的工作量没减。“Normally you'd ask someone something and they get back to you tomorrow... now you ask an agent, you get back in 30 seconds with a long answer.” 他们的临时方案是加一个“hide agent activity”的开关，但他自己承认这只是“有客人来就把垃圾塞进衣柜”，长期解还没有。两个月前是“agent 能不能接入”，现在是“人类还是这片界面的主角吗”。

关于 agent 使用方式，Fried 的做法几乎和主流相反：他不跑长时间的 agent（“I don't like a three-day sprint and then show me the results”），而是两三分钟一个改动，看、调、再改，像当年手写 CSS 时改个词就刷新。他最看重的词是 discernment（判断力）：agent 像“little puppies, they just want to please you”，会给你带来事故车、九手车，因为“你说过的参数”之外的东西它不推。所以他把 agent 放在发散位（要五个古怪点子），细节的最后 1 毫米自己当裁缝。

关于 SaaSpocalypse，他的回答比标题冷静：新付费产品极难启动（“you've got this vehicle that's already going down the highway. It's a lot harder to merge onto the highway these days”），涨价空间高的产品最危险，而 79 美元不限人数的 Basecamp 反而安全。更硬的论点是“group software”：一群人要认同同一套规则才能协作，“比一个人用自己做的工具难一百倍”，所以软件像宪法，成本塌了也不会失效。他很坦白地说，自己这条职业路径今天大概走不通了，“my career couldn't happen today”。

Dan Shipper 的补充判断：SaaSpocalypse 被过度渲染；现在处在“token 预算”时代，能高效地花掉大量 token 的团队会稀缺；模型的默认能力一发布就会被所有人同时拥有，价值全在“default prompt 到不了的地方”；有一天我们不会再提“AI 做的”，就像我们不说“这是我笔记本做的”。

https://www.youtube.com/watch?v=8EVMh017XPk
