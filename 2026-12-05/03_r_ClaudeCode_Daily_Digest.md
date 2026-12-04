
# r/ClaudeCode 每日精选 · 2026-12-05

Reddit 全端点仍被网络层封锁（www/old/redlib 均 http=000），本篇内容经 arctic-shift 归档通道抓取。帖内赞数为归档快照，可能滞后于实时值；标「归档快照」的分数不代表当前排序。

---

## 1. 自动压缩才是"Claude 变傻"的主因：约束丢了，它还在自信执行

**摘要：** 有用户指出，空闲自动压缩（idle compaction）会静默丢掉你在长会话里辛苦建立的约束和规范，然后 Claude 继续自信地按"它以为的"任务推进。他的建议很直接：如果发现自己总在跟模型争论同一件事，就关掉这个功能。评论区把机制补全了：一是缓存过期成本，快速回复便宜得多，隔一小时以上再回会用掉约十倍 token，于是有人用"能不能在缓存过期前回完"来决定同时开几个会话；二是约束要落到 CLAUDE.md，因为该文件在压缩后会重新加载，而两小时前在对话里达成的约定最多剩一行摘要；三是让 orchestrator 在 400k/500k 时主动要一份干净的压缩提示词，专门 agent 用完即弃。值得关注的是，这套说法把"模型变笨"的体感翻译成了三件可操作的事：控制会话长度、把规则文件化、用交接替代反复压缩。

**高赞评论：**

- u/muhuhaha（赞数 139·归档快照）："basically if you reply quickly it uses a lot less tokens, if you don't reply for roughly an hour or more, it uses 10x the tokens"，并说自己靠"能否在缓存过期前回完"来限制同时开几个会话，长任务前先让模型 "prep handoff so we can continue in fresh" 会话。立场说明：把缓存 TTL 当成排班约束，是这串里最可执行的省钱办法。
- u/Inner_Storage_3374（赞数 34·归档快照）："keeping the rules in CLAUDE.md instead of the chat"，理由是那个文件压缩后会重新加载，而对话里的约定最多剩一行摘要。立场说明：约束只有落到文件才有持久性。
- u/momentum77（赞数 30·归档快照）：长期 orchestrator 在 "around 400k and 500k context usage" 时主动索要一份干净的压缩提示词，各类 agent 用完即弃，由 Prime 会话维持全局。立场说明：分层加定期重写摘要，比让模型自己压缩可控。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1ybbufb/

---

## 2. 380 个基准跑出来的模型路由：Opus 指挥 Haiku 可省六成，但合并是暗坑

**摘要：** 作者在真实开源代码库上跑了约 380 个基准，对比 Opus 自己做、Opus 指挥 Haiku/Sonnet 子代理、以及禁止代理等多种组合，最后做成一个按任务类型自动选模型的 skill。他的结论是不少任务交给 Haiku 子代理能省到六成成本，前提是把每个工作单元的上下文压在 100k 以下，并控制合并成本。评论区最有价值的是反对意见：小模型的合并常常把省下的钱吃掉，因为需要一个智商更高的模型去筛掉噪音；也有人自测把任务拆到 64 个 Haiku、每个窗口严格低于 100k 后，去掉最后的 Opus 审查能省约 86% 费用，代价是多留 4.5% 的错误。还有一条实操提醒：Haiku 子代理的起始上下文可能已经有 75k，因为工具集默认全开，换成受限工具的 lean-worker 后降到 15k。值得关注的点是，它把"用便宜模型"从口号变成了可验证的调度策略和失败边界。

**高赞评论：**

- u/puts_on_rddt（赞数 26·归档快照）："the merge cost is always what makes it unfeasible because you need a higher IQ model to sort through the noise"，他的做法是让强模型只负责审查和合并。立场说明：省钱的边界在合并环节，不在生成环节。
- u/NFN25（赞数 6·归档快照）：提醒先查 Haiku 子代理的起始上下文，他忘了可以建受限工具的 agent 类型，结果 "my haiku agents were all starting with 75k context immediately"，改成 lean-worker 后降到 15k。立场说明：子代理的工具集会直接变成固定开销。
- u/Reijima（赞数 6·归档快照）：自测 100/377/725 个代码文件，拆到 64 个 Haiku 且每个上下文严格低于 100k，"removing opus reviewer at the end remove around 86% of the cost"，错误只多约 4.5%。立场说明：这是少数同时给出量级和代价的复现。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1yae4v4/

---

## 3. Claude Code 连续三次压缩就杀会话：一篇实测与三条工程化替代

**摘要：** 帖子引述 UT Austin 实验室的测量：Claude Code 在压缩后上下文立刻重新填满、连续三次就结束会话。他们的实验里，Opus 5.5 用 100K 预算搭一个 Mastodon 风格服务，原版在 22 步内压缩 6 次并撞上规则，收尾时 150 个测试 0 通过；换成允许 agent 自己决定何时压缩、保留什么的包装层后，同一模型跑 128 步、压缩 10 次，最后 147/150 通过。评论区的经验比论文更实用：不要相信压缩摘要，改成每个工作目录放一个 handoff 文件，由 SessionStart hook 注入、空闲时另一个 hook 写回；长任务则靠 PLAN.md/STATE.md 把状态外置，压缩只用于撑到下一个存档点。值得关注的是，它解释了长跑任务为什么会在中途"突然全崩"，也给出了不改源码就能落地的替代路径。

**高赞评论：**

- u/CandidSystem6155（赞数 2·归档快照）："We keep a handoff file per working folder, a SessionStart hook injects it into the next session"，会话空闲时再写回，压缩只当作通往存档点的临时手段。立场说明：hook 加文件是长跑任务最省事的组合。
- u/bostonaholic（赞数 2·归档快照）："Z3 checking the policy before it loads" 是让 agent 自己写规则也安全的关键，但 0/150 主要说明三次压缩的硬规则不适合长任务，他想看抬高限制后的对照实验。立场说明：对结论保持方法论上的怀疑。
- u/Long-Barracuda-7521（赞数 2·归档快照）：失败模式与任务难度无关——"the original task description is simply not in the context any more"，解法是外部化状态：PLAN.md/STATE.md 写清已完成、下一步、以及验证上一步的确切命令。立场说明：压缩摘要不可信，状态必须落在仓库里。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1yco8qv/

---

## 4. 违禁词表治不了 AI 味：把风格检查挪到 PostToolUse hook

**摘要：** 提问者每天花两小时重写 Claude 生成的 markdown，客户直说他们的交接文档"像通用机器人写的"。他往项目指令里塞了长长的违禁词和句式清单，前两个文件还听话，上下文一满就故态复萌。最高赞的回答反直觉：把词表从指令里拿掉，改成文件里一行一个正则，用 PostToolUse hook 在 Write|Edit 之后 grep 每个写出的 .md，命中就把匹配行打到 stderr 并 exit 2，Claude 收到后自己改。其他补充包括：给一两段自己写的文档当语气样本，把写作单独放到干净上下文的会话或子代理里跑，并要求模型列出它改过的句子而不是静默编辑。值得关注的是，"规则靠提示词"和"规则靠钩子强制"在这里划出了清晰分界，同一套思路可以直接套到 lint、格式和命名检查上。

**高赞评论：**

- u/Disastrous-Monk4067（赞数 9·归档快照）："Project instructions are context, nothing enforces them"，长违禁词表正是上下文填满后第一个被丢掉的东西；改成文件加正则加 hook 后，由 Claude 自己修。立场说明：把软约束变成硬失败，是这串里最有价值的一条。
- u/Champoussin_Squart（赞数 6·归档快照）：长违禁词表只会撑大上下文、让模型忘得更快，他的做法是每个文件写完就清一次会话。立场说明：宁可清上下文，也不要堆规则。
- u/aaronsuns（赞数 3·归档快照）：违禁词表常被近义词替换，看起来像规则失效；更有效的是给语气样本，并把写作放到新会话或子代理，让风格指南待在干净上下文的顶部。立场说明：规则在上下文里的位置，比词表长度更决定服从度。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1ycpoao/

---

## 5. 用 Jira 工单管理多 agent：先定谁是主，再谈上下文

**摘要：** 提问者让 Claude 和 Codex 通过 Jira 工单互相通信来管理上下文，但 agent 仍会漏掉条目、看不到长期目标，额度每周见底。回答给出两种成熟做法：一是只让一个 agent 当家，它只负责写提示词，其他 agent 把代码推到独立分支，由主 agent 逐支验证再合并，这样没有一个 agent 需要知道全部；二是把流程拆成概念、规格、工单、实现、独立审查，实现之后由没有会话偏见的另一个 agent 审查，能稳定找出漏掉的边界条件和逻辑错误。还有人指出，让 agent 去编排会话本身很快烧钱，不如把工单排成泳道、用 routine 串起来。值得关注的是，多 agent 的成本大头是协调而不是生成，拓扑和审查边界比换模型更省钱。

**高赞评论：**

- u/Electronic_Pen_6584（赞数 3·归档快照）：每个任务实现后由一个独立会话的 agent 审查，"without facing the confirmation bias of having the full session details"，能有效找出缺失的边界条件。立场说明：审查者必须不带实现者的上下文。
- u/Pixelplanet5（赞数 1·归档快照）："the key is to have only one take the lead"，主 agent 只写提示词，其他 agent 推分支、由主 agent 验证合并。立场说明：单点权威加分支隔离，是多 agent 最省心的拓扑。
- u/Time_Cat_5212（赞数 1·归档快照）：用 GitHub webhook 的 routine 串工单，比让 agent 编排会话便宜得多，因为 "having an agent orchestrate sessions gets pretty expensive pretty quickly"。立场说明：能不烧 token 的编排就不要交给模型。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1yb5y4a/

---

## 6. Claude 当工头、本地模型当工人：省的是输出 token，贵的是审查

**摘要：** 作者做了一个 Claude Code 插件加 CLI：Claude 写规格（目标加上证明完成的检查），本地 GPU 上的模型在沙箱里干活，Claude 再审 diff。他量出的分界线是：约 300 行的模块加测试能省一半输出 token，而几行的修补交给本地模型反而更贵，所以小修仍由 Claude 自己做。后面 21 个功能是"上一个 Hank 造下一个 Hank"，由 Opus 设计与审查。评论区的反驳相当尖锐：输出 token 本来就是便宜的那一半，真正贵的是读本地模型的 diff 和过程记录；300 行模块是最容易审查的情形，而"几行就亏"的阈值是在作者自己的仓库上调出来的。也有人分享更粗糙的版本：改写、摘要、正则交给本地模型，可编辑文件的小任务交给同机 agent，并加了暂停状态以免和游戏抢显卡。值得关注的是，本地模型这条路必须按评审成本算账。

**高赞评论：**

- u/RemotePiano8560（赞数 2·归档快照）："output tokens are the cheap half, the input and the review is where it actually hurts"，而且还要额外读本地模型的 diff 和过程记录。立场说明：把成本核算从生成侧搬到评审侧，是这类方案最容易漏的账。
- u/Visual_Winter_6897（赞数 2·归档快照）：清晰规格加 diff 审查才是真正起作用的部分，但建议同时统计失败重试，而不只是记省下的 token。立场说明：没有失败率的省钱数字不可信。
- u/Excellent-Issue-5956（赞数 1·归档快照）：他跑了更粗糙的版本，本地模型接改写与正则，同机 agent 接可编辑文件的小任务，并加了暂停状态——"a heartbeat older than 30 seconds counts as down"，因为同一台机器还要打游戏。立场说明：真实落地的坑在共享算力和环境切换，不在模型能力。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1ycosku/

---

## 7. skill-creator 一跑就把额度抽干：评估子代理继承了什么

**摘要：** 用户做了两周项目，想把过程中学到的方法固化成 skill，结果一用 skill-creator，测试阶段拉起一堆子代理，当场把会话额度耗尽。评论给出了三条具体解释：不要在已经跑了两周的会话里做这件事，那个上下文本来就重，评估子代理的摘要又全部灌回主上下文；并发上限只是把同样的活排队，需要八次评估就还是付八次；子代理默认继承会话的模型和 effort，所以 Opus 加 high 之下，八个评估全是 Opus 加 high。替代路径是手写一个短 SKILL.md，写清触发描述和步骤，把评估放到 Sonnet 或更低的 effort 上跑。值得关注的是，skill 化本身有成本，自用型 skill 通常不值得付全套评估费，记忆只能当草稿本，不能当持久存储。

**高赞评论：**

- u/KingYF1（赞数 2·归档快照）："Don't run skill-creator in the session you've already been working in for two weeks"，评估 swarm 把每个子代理摘要灌回主上下文，这才是爆额度的原因；自用就直接手写 SKILL.md。立场说明：要同时考虑工具的执行位置和当前上下文状态。
- u/Excellent-Issue-5956（赞数 1·归档快照）："an agent only gets something different if it's set when it starts"，会话在 Opus/high，八个评估也就都是 Opus/high，可以显式指定评估用 Sonnet 或降 effort。立场说明：子代理继承设置是最容易被忽略的隐性成本。
- u/tarquas80（赞数 1·归档快照）：他也遇到过 "spawning like 100 subagents for skill evals"，解法是限制并发子代理数量并要求只跑少量评估。立场说明：并发限制只是止痛药，评估规模本身仍要压。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1y6wrbk/

---

## 8. 20 美元档到底够不够：带模型和上下文口径的用量样本

**摘要：** 提问者想买 20 美元档来写自己的工具，但找不到可靠口径：有人说几小时就用完周额度，有人说几天都用不动。回答基本同意没有通用数字，但给出了可对照的锚点：一位用户用 Opus 5.5 medium 当编排、Sonnet 5.5 写大部分代码，每天两到四小时、每次会话跑到 300-500k token，20 美元档基本不撞周额度；另一位指出 Pro 大约给七个 5 小时窗口，若把单个窗口在两小时内烧完，扣掉睡眠和生活，四十小时就能烧完整周；还有人只跑 Opus 会在两三天内耗尽周额度。评论还提醒，别人嘴里的百分比不可迁移，因为"大仓库跑 Opus"和"写两百行脚本"根本不是同一件事，而"我两小时就撞限"从不说明模型档位和拖了多少上下文。值得关注的是，决定消耗的是模型档位与会话长度，不是写了多少行代码。

**高赞评论：**

- u/Wilbis（赞数 3·归档快照）：Opus 5.5 medium 编排加 Sonnet 5.5 主力，会话跑到 "about 300-500k tokens"，20 美元档够用；若全程 Opus，"would run out of weekly limit within 2-3 days"。立场说明：少见的带模型与上下文口径的样本。
- u/Unhappy-Nature-2119（赞数 3·归档快照）："the % numbers people throw around won't transfer to you"，大仓库跑 Opus 和写两百行脚本不是一回事，"hit my limit in 2 hours" 也从不说明模型和上下文规模。立场说明：报额度必须带上下文，否则无法比较。
- u/Astro_14477（赞数 2·归档快照）：他在 Pro 上 "burnt a 5 hour session in 2 hours"，而 Pro 一周大约七个 5 小时窗口，扣掉睡觉和生活，四十小时就能烧完。立场说明：窗口数量乘以使用强度，才是可计算的模型。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1yc1ukr/
