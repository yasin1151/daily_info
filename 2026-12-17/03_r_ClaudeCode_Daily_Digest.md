
**r/ClaudeCode 每日情报 · 2026-12-17**

Reddit 直连仍被网络层封锁（blogwatcher 扫描报 `connection reset by peer`），本轮内容取自 arctic-shift 归档（帖子正文 + 评论树）。赞数为归档快照，新帖多为 1，不代表真实热度，也不做高赞排序；只按评论内容的信息量挑选。

---

## 1. CLAUDE.md 写了 14 条规则还是被改需求，把 3 条搬进 hook 才拦住

**摘要：** 楼主在 CLAUDE.md 里堆了 14 条规则，Claude 还是把他自己写的验收标准改掉了。他的结论是：文档里的每条规则对模型都是一次判断——这条适不适用当前情况？情况稍一变答案就成了否，规则越多判断点越多。于是他挑出真正要紧的三条，让它们变成物理上做不到：spec/ 写入 permissions.deny；PreToolUse hook 拒绝任何不在已批准计划里的文件改动；Stop hook 跑 git diff --name-only，发现计划外改动就拒绝结束回合。现在 Claude 仍会想漂移，但会撞墙回来问人。其余 11 条继续当风格与背景说明。这个帖子的价值在于把提示词约束和机械约束的边界讲清楚了：凡是会变成工具调用的行为都能拦。

**高赞评论：**
- u/bostonaholic（赞数 1·归档快照）："Anything that shows up in a tool call's input can be gated. Only the stuff that never becomes a tool call, like how it words a summary, is stuck in CLAUDE.md." 立场说明：赞同并以「是否经过工具调用输入」划线，还给了在 Bash 层拦住整套测试的写法。
- u/xianfengmofanzhangfu（赞数 1·归档快照）："If the agent wants full and the plan says quick, there's no phrasing that gets it there" 立场说明：建议用一个分档 wrapper 脚本接管测试命令，deny 消息直接指名 wrapper，计划里只写允许哪一档，顺带留下审计日志。
- u/japbujan（赞数 2·归档快照）："Next to every rule we keep the incident that caused it and the date." 立场说明：每条规则旁记上引发它的事故和日期，定期退役失效规则；模型看得到来由，判断误伤也会少。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1ymcnz9/

---

## 2. 一个 worktree 跑了 migration，另一个 worktree 的测试开始背锅

**摘要：** 楼主同时开两三个 Claude Code 会话，各自在独立 git worktree，但共用一个本地 Postgres 和一个 Redis。一个会话执行 migration 后，另一个会话的测试开始失败，它就去改测试迁就别人的 schema，diff 看着还挺合理，差点被合并。现在的做法是用 createdb -T 从模板库克隆每个 worktree 的独立库，把库名和端口偏移写进 .env；但模板库只要还有连接就会克隆失败，手工删 worktree 会留下孤儿库；Redis 依然全局共享，唯一防线是「别同时跑队列测试」这条 Claude 根本不知道的规矩。评论区给出的方案很工程化：worktree 当租约、manifest 记库名/端口/Redis 前缀、模板库禁连、FORCE 删库、每个 worktree 一套 compose 栈。

**高赞评论：**
- u/No-Career-6794（赞数 1·归档快照）："keep it seed-only and point every app config at the clones" 立场说明：模板库只作种子并禁止外部连接，脚本先查 pg_stat_activity 再报错；清理要 git worktree remove 与 dropdb 同一个脚本走。
- u/sparetokens_ai（赞数 1·归档快照）："compare the migrations recorded in the database with the migration files on the branch, and fail loudly if the database has one the branch doesn't" 立场说明：不要依赖 teardown，setup 时对比 git worktree list 顺手清孤儿库；测试 setup 里校验 migration 记录，让 agent 看到「库不对」而不是一堆失败测试。
- u/insmnia（赞数 1·归档快照）："docker compose -p wt-feature-x up -d" 立场说明：每个 worktree 起一套 Postgres+Redis 栈，端口变量化，down -v 连卷一起收，连 pub/sub 都不会串。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1ymd8sw/

---

## 3. 用本地日志量化 12 月 15 日的系统提示改动：进度提示 +249%，思考占比 −48.8%

**摘要：** 楼主拿本地 Claude Code 的 JSONL 会话日志做了一次量化复盘：12 月 15 日系统提示里多了一句「开工前先说计划，进入新阶段或改变计划时给一句进度更新」，而引擎版本 2.1.345 在 14、15 日没变，16 日才升到 2.1.347。他只筛 Opus 5.5 High effort 的 API 响应，统计出带工具调用的回复中附带用户可见文本的比例涨了 249%，思考 token 占总输出比例降了 48.8%。评论区有人用自己 11 月的 transcript 做对照，只得到约 +57% 且思考占比反而从 0.22 升到 0.27；也有人指出 effort 档位的数值映射早在 2.1.345 就改过。这条的价值不在立场，而在示范如何用 usage 字段和本地日志自证行为变化。

**高赞评论：**
- u/Hedede（赞数 13·归档快照）："I noticed that they changed what reasoning levels mean, but it was already in 2.1.345." 立场说明：贴出版本—档位对照表，指认 effort 数值映射变化早于该系统提示，单一归因被削弱。
- u/Forsaken_Steak_3992（赞数 3·归档快照）："a sentence or two of updates can't explain all that. check tool_use input sizes too" 立场说明：反推数字后发现非思考输出从约 300 涨到 980 tokens/每次响应，进度更新解释不完，建议同时查 tool_use 输入体积。
- u/kryptkpr（赞数 3·归档快照）："Checked my transcripts, I had this in my prompt from 11-05 to 11-20" 立场说明：用自己的 transcript 复测幅度只有 +57%，并提醒可以搜 atis 字段看自己被分到哪个实验组，顺带吐槽随机 A/B 实验不透明。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1ym7a05/

---

## 4. 同时跑 Claude 和 Codex 五个痛点：唤醒、等人、OOM、上下文

**摘要：** 楼主 Ultra 档跑 Claude Code 做主力、Codex 100 美元档做副手：Fable 当架构师，Opus 5.5 当 builder，6.1 Sol 当 reviewer，最近把 6.3 Astra 也编进队伍，只跟 Fable 对话。他列了五个痛点：Fable 上下文涨太快，只好不让它读 diff；builder 卡在等他回答的问题上，人不在就停摆；Codex shell 没法回消息给 Claude，只能靠共享 tracker 文件和自建 watcher 唤醒；16GB 机器上两套重测试同时跑会被 OOM 杀，只好自己写队列；最近 Fable 和 Opus 都变差。评论区解法集中在两点：让 Claude 用 codex exec 在后台起 Codex，退出即被唤醒并读输出，watcher 可以删；无人值守时用 PreToolUse hook 让 agent 把问题连同假设写进文件，然后转去做别的任务。

**高赞评论：**
- u/Leo__255（赞数 1·归档快照）："have claude start codex itself with codex exec as a background command." 立场说明：指出更省事的接法，Claude 能直接读到 Codex 退出时的输出，自建 watcher 不必存在。
- u/xianfengmofanzhangfu（赞数 1·归档快照）："everything else has to sit in a written queue with a clear done condition" 立场说明：把「同时等我回答的 builder 数量」封顶，其余进有明确完成条件的队列；架构师只读短 note 和最终总结，吞吐降了但不再丢半天。
- u/5wwwwxxxxxxxyyy（赞数 1·归档快照）："only risky ones get a review from other models" 立场说明：审查分级——小改动只跑测试、普通改动用新 reviewer、高风险才多模型；Claude 自答大部分问题，只有花钱、发布、删文件才停下来问人。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1ym5gu3/

---

## 5. 怎么证明省 token 的工具真的在省：别比整段会话，要按缓存类型加权

**摘要：** 楼主在做省 token 的工具，卡在度量上：两次同任务跑的噪声太大，总 token 涨了账单却降了，随机 holdout 只在多次会话平均上成立、单会话看不出来。评论区给了两条实作路线：一是不比较整段会话，直接测被替换的输入本身（截图、日志、工具输出）在工具前后的 token 差，逐会话稳定；二是把 token 和美元分开——缓存读约 0.1x、5 分钟写入 1.25x、1 小时写入 2x，同一个省字节的改动可能因为打乱稳定前缀反而更贵，所以要用加权 token 记分，并按「每个成功完成的任务（含重试）」结算。还有人建议把 holdout 当滚动对照组，同时跟踪任务完成率，否则省下的钱会被重试吃回去。

**高赞评论：**
- u/bestlanding（赞数 1·归档快照）："a change that removes 40k context tokens can leave the bill flat, or make it worse, if it also invalidates the cached prefix" 立场说明：主张分三个数字报（模型没收到的 token、按缓存类拆分的输入、美元），holdout 只用来校正总量而不是证明单会话。
- u/SirRobinBlibs（赞数 1·归档快照）："cache reads at 0.1x input (lower on some models), 5-minute writes at 1.25x, 1-hour writes at 2x" 立场说明：给出加权记分公式，并提醒订阅走 1 小时 TTL、API key 走 5 分钟，同一工具省的量随登录方式不同。
- u/Feeling_Swimmer3270（赞数 1·归档快照）："measuring the inputs directly" 立场说明：逐输入计数比整会话对比稳定，工具失效立刻能看出来，holdout 只用来偶尔核对与账单是否吻合。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yjss04/

---

## 6. 低决策任务到底该用小模型还是写脚本

**摘要：** 楼主问：高上下文项目里，用 Opus 当协调者、Sonnet/Haiku 当低频子代理，什么时候真的比「让 Opus 直接写批处理脚本」更划算。他自己的做法是 Opus 跑本地脚本和队列，脚本里写「批次 A 结束后满足条件则入队 B，否则入队 C」，省下的用量时有时无，但输出可靠性明显更高，所以怀疑小模型子代理的意义。评论区的分界线是：分支已知、要求同样输入恒定输出的用脚本；输入脏但结果容易验证的（日志分诊、字段抽取、首轮分类）用便宜模型；真正改变后续动作的决策留给强模型。还有一条重要补充：别把「低决策」当「低风险」，便宜模型会安静跳过那个古怪样本再自信总结其余都完成了，所以要限重试、限花费、逐条要证据并独立校验。

**高赞评论：**
- u/dghah（赞数 3·归档快照）："I have the frontier model write explicit execution runbooks for the lower tier or even local LLM models." 立场说明：让前沿模型写带成功判据和验证方式的 runbook 交给低档模型执行，并建议自建队列不如上 Slurm 这类作业调度器。
- u/mrbeannnnnnn（赞数 1·归档快照）："script for deterministic work, cheap model for messy reading, strong model when the decision changes what happens next" 立场说明：给出三分法，并补充低决策不等于低风险的失败模式，强调独立验证和限重试。
- u/orthogonal-ghost（赞数 1·归档快照）："start large and iteratively substitute in smaller models + scripts as needed" 立场说明：先让大模型跑通原型，再把低推理/低上下文的段替换成小模型或确定性脚本。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yk5bij/

---

## 7. Claude/Codex 拒接爬虫工具：把采集和编码代理拆开才是解法

**摘要：** 楼主做香水购物决策引擎，需要瑞典电商的规格、价格、库存；工具链是 Claude/Codex 写代码、Hermes+Qwen 调研、Tavily 找站点、Camoufox/CloakBrowser/Invisible Playwright 抓取。三个卡点：站点普遍有 bot 检测；模型会拒绝部分抓取方法；模型也不愿把外部采集的数据接进产品。评论区主流意见是把采集与编码代理拆开：采集器独立跑，优先用商户 feed、联盟 API 和购物搜索 API，剩余站点直接要产品导出；给编码助手喂静态 JSON fixture 和 schema，让它只写归一化逻辑。也有人认为拒绝多半是被提示词触发的，把工具设成默认工具、别写「绕过 bot 检测」这种话就不太会被拒。香水品类还有个坑：搜索会把 EdT/EdP/Parfum 混在一起，得按 EAN 或品牌+浓度+ml 匹配。

**高赞评论：**
- u/partystale（赞数 1·归档快照）："Don't use the browser as your primary data source" 立场说明：优先商城 feed 与搜索 API，其余索取产品导出，这样模型只需要写解析器；同时给出香水按 EAN/GTIN 匹配的要点（自述在做相关产品）。
- u/Saver411（赞数 1·归档快照）："feed your coding assistant static json fixtures and schemas" 立场说明：采集独立运行、原始 payload 入内部队列，助手只针对样本数据写归一化，绕开模型对反检测包的抵触。
- u/FoidBeater67（赞数 2·归档快照）："make them default tools that are always used automatixally when browsing/scraping" 立场说明：认为拒绝多是措辞触发，设为默认工具即可规避；但其后建议的往上下文植入假记忆属灰色手法，不值得效仿。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1ymd6o1/

---

## 8. 35 个 skill 越用越顺，那「规则越多越差」该防什么

**摘要：** 楼主写了 35 个 skill，一条 /ticket-to-mr 就能从计划、写码、测试走到合并请求，他自己的手感是越来越顺，于是反问那些「规则和技能越多越差」的人该警惕什么。评论区把原因落到每轮都要付的上下文成本：按需加载的 skill 很便宜，CLAUDE.md 规则和过长的 description 是每轮都要进的，多数「多规则=变差」的报告来自这里；其次是触发词重叠，模型只看到 name 和 description，两个听着相似的会静默抓错；还有只加不删的规则文件和只追加不重写的 memory 文件。几条建议是：规则旁写下事故和日期并定期退役；全局规则一行一条、加一条先删一条；真正想固定的行为交给 hook 而不是文档。

**高赞评论：**
- u/torvalds75（赞数 2·归档快照）："What I've seen go downhill is rarely the number of skills, it's what loads on every turn." 立场说明：拆成常驻与按需、触发词重叠、规则无出处、skill 套 skill、只增不减的 memory 五条，并点出多数人只改聊天记录不改 skill。
- u/Ok-Form1598（赞数 2·归档快照）："claude only sees the name and description until it loads one" 立场说明：description 重叠会让模型静默抓错，发现重叠先合并再新增。
- u/ChemicalExcellent463（赞数 1·归档快照）："my global rules file can't grow, so adding a line means deleting one first" 立场说明：用总量封顶强制淘汰旧规则，并反问每次修完 skill 有没有删掉东西。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1ye80no/
