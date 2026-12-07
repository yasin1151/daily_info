
r/LLM 今日讨论量极低：近 80 小时的 23 个新帖里只有 2 个有实质回复，其余基本是 0 评论；第三条为 10 月中旬未推送过的技术长帖（补读，已标日期）。Reddit 三端点（www / old / redlib）今日全部 `000`，内容经 arctic-shift 归档通道获取；赞数均为归档快照（0–2 分），不代表真实热度，评论按归档顺序取信号最高者。

## 1. Gemini Ultra 与 Claude Ultra 的额度对决：12 月 1 日缩减后谁更耐烧

**原帖：** Gemini Ultra vs Claude Ultra plans in usage limits（r/LLM，2026-12-07，帖 6 赞·归档快照）

**摘要：** 一位用户要在 Google 与 Anthropic 的旗舰订阅档（5x / 20x）之间二选一。他的理由是 Gemini 4 Neon 与 Opus 5.5 性能已经接近，所以把同样的钱能干完多少活当作决胜项，并强调不要用 API 单价换算，因为单价比不等于实际产能。评论区给出的信息相当实在：12 月 1 日额度缩减之后，Ultra 5x 的体感退回过去的 Pro 档，即便把缓存和上下文都优化好，也只够撑五天，而 Neon 的配额处在低到中档。另一位用户先追问用途——营销文案、销售物料、信息图、表格与数据处理，说明额度消耗和任务类型强相关；还有人直接否定两家性能接近这个前提，称自己同时持有三家最高档账号外加本地 TEE 环境，认为两者不是可以互相替代的同类。值得关注的是订阅配额在 12 月普遍收紧，选档前应按自己的实际负载换算，而不是看榜单排名。

**高赞评论：**

- u/Pokeasss（1赞·归档快照）："I have ultra 5x and after the dec 1 limit reductions it feels like the Pro account did, Neon low to mid and you barely make it 5 days, given you have everything optimized." — 全帖最有价值的一条实测：缩减之后 5x 档的产能已经掉到旧 Pro 档水平，且这是在缓存与上下文都优化过的前提下，说明优化空间基本耗尽。
- u/Devon_Fan1000（1赞·归档快照）："What are you doing with these plans? Creating marketing copywritings, sales collateral and lead magnet type assets, infographics, decks and other office documents, etc?" — 提问者把问题拉回工作量本身：文案、表格、文档类任务的 token 结构完全不同，不先说用途就没法比额度，等于指出原帖缺了关键变量。
- u/marketflex_za（0赞·归档快照）："the two are not even nearly the same - or neck and neck" — 直接否定性能接近这个前提，称自己同时持有 Anthropic、OpenAI、Google 最高档账号再加本地 GPU TEE 环境，认为两家不是同类替代；措辞很冲，随后又道歉并承诺补一份正经回答，属于社区里反对用额度当唯一指标的典型立场。

**链接：** https://www.reddit.com/r/LLM/comments/1yehlaq/

## 2. 做研究该用哪个模型：小模型检索 + Sakana 编排的分层答案

**原帖：** Looking for Best LLM for research（r/LLM，2026-12-07，帖 1 赞·归档快照）

**摘要：** 有人求最适合做研究的模型，回复给出的是一套按深度分层的成本方案：日常的高层网络检索，用高量化的小模型（qwen flash next）就够；需要更深的调研工作流时，转用日本厂商 Sakana 的 Fugu，它的价值不在模型本身，而在围绕模型搭的 agentic 团队与流程编排。楼层还提到更贵的 Marlin 研究产品适合长时间、大主题、要求精确且连贯的深度工作，并形容 Sakana 的产出语言更像人、少了一些 Claude 味。另一位用户反问 Perplexity 是否仍是这个场景的首选，并认为 Claude 的深度研究现在也相当能打。值得关注的点是：研究型任务的钱主要花在检索编排与综合环节，而不是最大的那个模型；同一预算下先分清广度检索和深度综合两档需求，比直接买最贵档位更省钱。

**高赞评论：**

- u/jonahbenton（2赞·归档快照）："Smart local models like qwen flash next (at high quant) are good enough for high level web based research" — 这条把研究拆成两层：浅层检索用本地高量化小模型即可，省下的预算投到深度综合，是少见的直接给出成本分界的回答。
- u/jonahbenton（2赞·归档快照）："less Claude compressed" — 同一楼层对 Sakana 产出的评价：语言更像人写的、少了 Claude 那种压缩感，指向的是编排层与写作风格而非模型能力差距。
- u/Devon_Fan1000（1赞·归档快照）："Isnt perplexity the best known for this?" — 提醒还有更成熟的检索型产品路线，并补一句 Claude 的深度研究现在也够用，代表社区里认为专用检索工具仍被低估的一派。

**链接：** https://www.reddit.com/r/LLM/comments/1yeemgw/

## 3. 48GB MacBook 上的本地私人助理：Gemma 4 与 Qwen 35B A3B 的实际分工（10 月旧帖补读）

**原帖：** Local personal assistant/daily use model（r/LLM，2026-10-16，帖 2 赞·归档快照）

**摘要：** 一位开小型设计工作室的用户，想在 48GB 内存的 MacBook Pro 上跑本地模型当私人助理：查医学 PDF 手册里的剂量与滴定方案、跨设备同步、还要有长期记忆。回复给的选型很具体：Gemma 4 26B 适合闲聊和图像理解，但真正让它做 agentic 任务时会出现思考循环和工具调用失败；Qwen 3.6 35B A3B 在操作文件、执行动作上明显更强，而写人文类内容仍是 Gemma 的强项。服务层建议用 Open WebUI，自带对话记忆与文档 RAG，再配 Tailscale 从手机访问；还要注意这类本地方案一关掉应用就全忘了，重要信息必须自己做持久化存储，跨设备最省事的做法是把笔记本当常开服务器。值得关注：48GB 统一内存已能覆盖 27B 到 35B A3B 这一档，瓶颈从显存转到了记忆持久化和工具调用可靠性。

**高赞评论：**

- u/Lies_Occasionally（2赞·归档快照）："struggles with thinking loops and tool-calling failures when trying to have it to agentic stuff" — 指出 Gemma 4 26B 的短板正好落在 agentic 场景，并补一句 Qwen 3.6 35B A3B "much stronger for having it actually perform actions"，是整帖最实用的分工结论。
- u/Commercial_Rip7482（2赞·归档快照）："most local setups forget everything when you close the app unless you build some kind of persistent storage for the important bits" — 把本地方案真正的痛点挑明：模型能力不是门槛，跨会话记忆的持久化才是，需要用户自己工程设计。
- u/jeffyclassify（1赞·归档快照）："Pair it with something like Tailscale and you've got access from your phone too" — 补上跨设备访问的最省事组合：Open WebUI 提供界面与文档 RAG，Tailscale 负责内网穿透，不必自建服务端。

**链接：** https://www.reddit.com/r/LLM/comments/1x6v0lh/

---

抓取说明：Reddit 全端点今日 `http=000`（IP 层封锁），改走 arctic-shift 归档；共扫 668 个候选（8 个时间窗口）、去重 264 个历史已推 id，对 91 个候选拉取评论树。近 80 小时的新帖中，评论区有料的仅上面前两条，其余 21 帖为 0 评论（归档评论入库是即时的，非抓取延迟）。本地质检：3 节摘要 CJK 260/242/234 字、评论 3+3+3 条、10 条英文引文逐条回查归档原文与作者，全部命中。
