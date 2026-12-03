
# r/ClaudeCode 每日推送 · 2026-12-04

说明：Reddit 全端点仍被 IP 层封锁，本轮通过 arctic-shift 归档接口抓取正文与评论树。赞数为入库时的归档快照，普遍偏低（大量记为 1 分），不代表真实热度；排序依据是评论内容质量与讨论轮次，不是分数。下文英文引号内均为原帖原话。

---

## 1. 什么时候该直接 /clear，而不是让 Claude 自己 compact

**摘要：**
楼主的观察很具体：一个会话一旦触发过两三次自动压缩，Claude 就开始忘记会话早期那些细微约束，明显变糙。他现在的做法是把每个功能或 bug 修当成一次"单会话冲刺"——改完、提交、立刻 /clear，然后开下一条。评论区因此分成两派吵起来：一派坚持压缩不可信、必须自己写交接文档；另一派认为根本不需要交接，把规格和文档写清楚就够。最有意思的是反方 u/ldn-ldn 被投到 -4 分，理由是"你不需要 handoff，你需要正经 specs 和 docs"，还被楼里 18 年老工程师当面顶回去。值得关注的是这场争论真正落地的分歧点：交接文档到底该写"我停在哪里"，还是该写"我们为什么选 X 不选 Y"。

**高赞评论：**
- u/mr-pipey（3赞）：「Compacting is too ill-defined for me to trust that what passes over is what I actually want in the context.」立场说明：他的方案是让会话在工作过程中持续维护一份 md 交接文档，下一个全新会话直接读它——好处是文档落盘，信息可以保留也可以主动丢弃，比赌压缩留对了东西可控。
- u/Nonomomomo2（3赞）：「I literally just described a token hungry use case that has nothing to do with specs.」立场说明：他举了自己做渲染管线的例子（抓 Pinterest 风格、控 Blender、出图、自评再循环），认为这种任务天然超出一个会话容量，嘲讽他"过度工程"的 u/ldn-ldn 是把规格化当万能药。
- u/finallyclearsky（3赞）：「previous context is actively detrimental (I like to call it bias poisoning)」立场说明：他给了个可操作的判据——只在大而连续的多阶段计划实施时才压缩；研究、debug、开新功能时旧上下文反而是毒，会诱导 agent 重复走不通的老路。

原帖链接：https://www.reddit.com/r/ClaudeCode/comments/1ybnngl/

---

## 2. 「400K 自动压缩是算力瓶颈」的阴谋论，被一句配置打散

**摘要：**
楼主把近期一连串现象串成一条叙事：模型变笨、要"慢下来"、封号潮、下一代模型在路上、当年没抢到硬件——结论是训练和推理抢同一批算力，所以他们正在推理侧省钱，400K 自动压缩就是省钱手段。评论区第一条就把这个叙事拆了：400K 只是默认值，你自己可以改成任意数字。但真正有价值的不是这句反驳，而是后面的分裂——一部分人认定 20 万到 25 万 token 之后注意力就明显退化，跑满 1M 属于"懒惰工程"；另一部分人说自己一个典型会话光读完集成点的文件、文档和推演就已经 30 万 token 了，还没写第一行代码，"我根本不在乎什么 self-attention"。这条帖子是观察社区对上下文窗口态度分化的好样本。

**高赞评论：**
- u/kubblegum（21赞）：「you do know you can change the limit from 400k to anything you want right? That 400k is just the default」立场说明：最直接的信息纠偏——把"平台在悄悄削弱我们"的归因拉回到一个可改的配置项，也顺带说明很多人根本没看过自己的设置。
- u/pceimpulsive（12赞）：「Running sessions up to 1m is a red flag for lazy engineering/prompt/skill usage to me!」立场说明：他主张压缩应该是例外而非常态，自己四周内只压缩过两三次（几百个会话），并把长会话归因为拆分工作、写 skill 的功夫没做到位。
- u/LawfulnessLocal4934（5赞）：「it's already hitting around 300k context before writing a single line of code」立场说明：反方最硬的一条经验反驳——真实项目的集成点、文档和推理成本让 30 万 token 只是起步线，因此"跑满 1M 就是懒"在复杂项目里并不成立。

原帖链接：https://www.reddit.com/r/ClaudeCode/comments/1ybtshb/

---

## 3. 问一句「项目现在到哪了」吃掉 9% 会话额度

**摘要：**
楼主用 Sonnet 5.5 低档位，只问了一句"项目现在到哪了"，就消耗了当前会话的 9%，质疑 token 消耗已经失控。评论区的一致反应是：这不是 bug，这是最贵的问题之一。原因很朴素——低 effort 只影响思考预算，不影响它为了回答而打开、读取多少文件和历史；再加上如果上一个会话结束时没留交接，它只能靠现读。还有人指出缓存：会话闲置太久缓存过期，整段上下文要重新按全价读入，这才是 9% 的主要来源。给出的处方也高度一致且便宜：让 agent 每完成一个任务就维护一份很短的 progress.md，下次只让它读这份文件，而不是重新巡逻整个项目。

**高赞评论：**
- u/Brapchu（15赞）：「Depending on how big the project has gotten that is quite literally the worst question you can start a session with.」立场说明：他把问题归因到流程而不是模型——会话开头就问全局状态，等于逼模型现场重建整个项目的认知，成本自然失控。
- u/Curious-Strategy-840（6赞）：「We'll never know what took your 9%」立场说明：他指出这类抱怨无法归因的本质：同一个模糊提问，模型今天可能只读交接、明天可能翻 470 个文件和上千条提交记录，消耗差异巨大，抱怨"变贵了"前先看它做了什么。
- u/called9527（3赞）：「it has to go open and read a bunch of files to answer it. low effort doesn't change how much it reads.」立场说明：这条把机制说清了——effort 档位管的是思考，不管读取；并给出低成本替代：维护一份短的 progress.md，让它只读那一份。

原帖链接：https://www.reddit.com/r/ClaudeCode/comments/1y7p8va/

---

## 4. 多个会话共用 Playwright MCP：登录态怎么不打架

**摘要：**
楼主把非编码工作也压在 Claude Code 上，靠 Playwright MCP 驱动一个已登录的浏览器，结果第二个会话直接报"Browser is already in use"——持久化 profile 只能被一个浏览器实例占用。他现在的方案是一套登录配一个 MCP server 加独立 user-data-dir，再加一个无登录的隔离实例给所有会话共用，代价是每加一个登录就要手工多配一条 server、多登一次，而且没有任何东西阻止两个会话同时抓同一个 profile。评论区给出了他漏掉的第三种解法，也是全场最高赞：自己先起一个带远程调试端口的 Chrome，让所有 MCP 条目通过 CDP 端点挂上去。更值得记的是两个反复出现的提醒——profile 锁只保护浏览器、不保护账号，以及这套东西最终靠约定而不是锁。

**高赞评论：**
- u/Starks1293（4赞）：「they all attach to the same running browser so they share the logins, and theres no profile lock to fight over because none of them launches its own」立场说明：他补了楼主清单里缺的 CDP 方案，同时点出两个坑：新版 Chrome 在默认 profile 上会忽略调试端口，以及多会话共用一个浏览器必须约定各开各的标签页。
- u/zzunkie（2赞）：「that session splits into its own profile with a copy of the default cookies so it does not log out or switch accounts in the others」立场说明：折中做法——平时共用默认 profile，只在实际输密码或验证码那一刻分裂出独立 profile，避免一个会话把其他会话登出或切账号。
- u/YouthRealistic7125（1赞）：「one session owns one thing」「it's a convention, not a lock」立场说明：他干脆不用 Playwright 跑登录站点，改用 Chrome 扩展让每个会话独占一个标签组，并承认账号层面的并发冲突根本没有技术锁，只能靠"一个会话只碰一件事"的约定。

原帖链接：https://www.reddit.com/r/ClaudeCode/comments/1ybxcmk/

---

## 5. 谁来 review .mcp.json、CLAUDE.md 和 skills 的改动？

**摘要：**
一条被低估的治理帖。楼主转述：某 70 人团队盘了一遍 agent 到底连了什么，发现跨仓库和笔记本共 14 个 MCP server，其中 3 个是社区 server、没人读过，配置散在 9 个仓库里，没人 review、也没有 owner；现在他们按 CI 配置的标准来管 MCP，维护一份批准列表。同一周另有两个帖子描述同类缺口：一个团队的 .cursor/rules 和 CLAUDE.md 不一致，同一项目跑出不同结果；另一个团队共享 skills，输出仍随执行者变化。这三类文件都能左右 agent 行为，但 CODEOWNERS 通常只覆盖代码。评论区的技术增量很实在：光 review .mcp.json 没用，因为批准动作存在每个人本地的 settings.local.json 里。

**高赞评论：**
- u/RealFullMetal（1赞）：「reviewing .mcp.json alone doesnt tell you what's actually connected on each laptop」立场说明：他点破了审查的假安全感——仓库文件只是"可以申请批准"的清单，真正连了什么记在每人本地的 settings.local.json，所以同一 commit 的两台机器可能连的服务不同。
- u/bostonaholic（1赞）：「I'd put more weight on a CI check than on who reviews.」立场说明：主张把重心从"谁看"移到"机器拦"：维护带版本锁的 MCP 批准列表，遇到未批准的 server 或 skill 直接让构建失败，人只判断改动合不合理。
- u/CandidSystem6155（1赞）：「the check we trust runs on the git diff, since our Edit/Write hook never saw a sed -i」立场说明：来自小团队的实战细节——Edit/Write hook 只看得见通过工具做的改动，一条 sed -i 就绕过去了，所以他们把可信检查压在 git diff 上。

原帖链接：https://www.reddit.com/r/ClaudeCode/comments/1yb1g8t/

---

## 6. 3,548 次 MCP Code Mode 实测：首轮 token 只降 2.2%，收益全在中途

**摘要：**
一份少见的带数据的实测。作者用 v2.1.323 的实验性 Code Mode（模型写一段 JS 串起多次工具调用）在 MCP 层自建等价实现，统计 9 天、145 个会话、3,548 次 run_script：tools/list 从 644KB 降到 65KB（-89.9%），但匹配会话的首轮输入 token 只从 62,864 降到 61,482（-2.2%），原因是原生 ToolSearch 早就在首轮藏掉了 338 个 schema 中的 336 个。真正的收益在中途——平均工具返回体积降 81.1%（5.3 倍），读密集型会话全量 token 降 20% 到 33%。意外发现是模型主动把浏览器 DOM 快照、Gmail、Slack 这类噪音大的调用塞进 JS 里先过滤。他同时列了三个实践坑，其中最要命的是权限：宿主只看得到 run_script。

**高赞评论：**
- u/Live-Distribution125（1赞）：「ToolSearch was already doing your job, you just added a gateway in front of it.」立场说明：最尖锐的质疑——首轮那 2.2% 说明原生能力已经覆盖了这部分，等于在 ToolSearch 前面又套了一层网关，复杂度是否值得要打问号。
- u/Independent-Sir3234（1赞）：「the real context tax shows up mid-session when raw JSON blobs hit the transcript on every loop step」立场说明：他认为多数人跑 MCP 网关基准时只看首轮 token，恰恰漏掉了真正的上下文税在中途；同时追问 20 次调用上限下第 14 次抛错时如何报告哪些已生效。
- u/KingYF1（1赞）：「a session-level allow on that tool is not an allow on whatever it calls inside」立场说明：把权限洞说透——宿主只批准 run_script 等于没批准它内部调用的写操作；他的做法是把授权下沉到 broker，逐次 callTool 校验，且失败时必须返回结构化清单说明哪些调用已落地，不能从头重试。

原帖链接：https://www.reddit.com/r/ClaudeCode/comments/1ybt560/

---

## 7. 「问 Claude 怎么省 token」这条建议，被模型自己的无知打脸

**摘要：**
楼主给的偏方很短：直接问 Claude 该怎么改工作流才能省 token，然后再让它教你为什么这样能省。评论区第一条就是警告：模型对自己 token 成本的自知之明很差，会一本正经地编出省 token 技巧。真正省下来的是最不性感的做法——在不同任务之间清会话，别拖着一个巨型对话跑一整天，带简短摘要的新上下文胜过任何聪明提示词。第二个被反复提的点是"想清楚再动手"：同一功能迭代六遍、反复重构脚本才是最贵的。最有分量的一条来自一位 1984 年就开始写代码的老手，他真的按这个偏方做了：让 Claude 描述自己执行步骤，发现定向、约束排序、勘察这几步可以搬进确定性代码，最好情况下省掉 90% token。

**高赞评论：**
- u/PolyKernel（10赞）：「models are kinda bad at knowing their own token costs and will confidently invent tips」立场说明：直接否掉偏方的可靠性前提，并给出他自己实测最有效的替代：任务之间清会话，用短摘要重开，而不是相信模型对自身成本的判断。
- u/No-Opinion-5425（6赞）：「Spend more time thinking before executing.」立场说明：他认为被所有人忽略的最大开销是返工——同一功能改六遍、脚本反复重构，成本远超任何提示词层面的微调。
- u/akienm（1赞）：「those first three, and some of the fourth can be done in deterministic code」立场说明：把偏方真正落地的一条——让模型自述执行步骤后，把其中确定性的部分（定向、约束排序、勘察）搬进构建前的脚本，最理想情况省 90% token；他强调关键在后半句"然后教我这个为什么有效"。

原帖链接：https://www.reddit.com/r/ClaudeCode/comments/1y6b5i7/

---

## 8. Claude Code 与 Copilot CLI 交替跑同一个项目

**摘要：**
楼主是 Claude Pro 用户，5 小时窗口两小时就见底、周额度三天用完，一批做到一半的项目只能等重置，于是想用价格大约一半的 Copilot Pro 接着做，也清楚两边不共享记忆，打算靠交接笔记换手。评论区整体认可这条路可行，但把"交接笔记"这个含糊概念拆得更细，给出的都是可以直接抄的规则：不要等到额度快耗尽才写，因为那时 Claude 已经写不动了，要在每完成一步就更新并随代码提交；笔记要分两份——"我停在哪"很快过期，"我们为什么选 X 不选 Y"才是真正值钱、真正怕丢的部分，应该放进两边都会读的 AGENTS.md；还有一条容易被忽略的纪律：换工具要发生在任务之间，不要在任务中途切。

**高赞评论：**
- u/kaijurules（1赞）：「have it update a HANDOFF.md after every finished step and commit that with the code」立场说明：最关键的执行顺序问题——交接不能等到换手那一刻写，因为窗口耗尽后 Claude 已经无法产出；规则文件则放进 AGENTS.md，让 CLAUDE.md 只留一行引用。
- u/WillTrick2509（1赞）：「What actually hurts to lose is decisions」立场说明：他把交接拆成"我在哪"和"为什么这么定"两类，指出后者才是换工具时真正丢失的东西，并提醒 CLAUDE.md 首行要写 @AGENTS.md，否则 Claude 会跳过 AGENTS.md。
- u/No-Drawing9451（1赞）：「switch tools between tasks, not in the middle of one」立场说明：一条很实用的纪律——半成品改动换手会丢掉它当时的状态，因此让每个任务在开始它的工具里跑完，只在任务边界换工具，笔记只留"做完什么、下一步"。

原帖链接：https://www.reddit.com/r/ClaudeCode/comments/1ybd4c1/
