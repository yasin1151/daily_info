
# r/ClaudeCode 每日精选（2026-12-13）

本期 8 条，全部围绕「如何管住 agent 的成本、上下文和记忆」。本轮无法直连 Reddit，正文与评论取自 arctic-shift 归档通道；赞数为归档快照（可能滞后于实时，1 分多为入库默认值，不作为高赞排序依据）。

## 1. 把 Opus 的工作拆给便宜模型到底省不省钱：第 4 轮 500 次基准

**摘要：** 这位作者把「该用哪个模型」当成可测量的工程问题：累计跑了约 500 次基准，在真实开源代码库上同时记录成本、质量与耗时，测试了 Opus 单独运行、禁用子代理、Opus 指挥 Haiku 子代理、Opus 配 Sonnet 子代理、Haiku 先行再由 Opus 复核，以及固定 1、4、8、16 个 Haiku 并行等组合。第四版新增 verifier 步骤、纯 Haiku 团队、不同合并提示词和小规模 Opus 团队。最反直觉的结论是 Sonnet 被淘汰：较难任务上成本约为 Haiku 的五倍，隐藏测试分数却相同，缓存读取还和 Opus 同价；而 16 个 Haiku 助手审 85 页文档时产出更多，反倒找出两倍错误。值得关注的是他把「路由」从凭感觉变成了可复现实验，并提炼出一条简单规则：便宜的任务交给 Haiku，需要判断的交给 Opus。

**高赞评论：**

- u/privlin（赞数 12·归档快照）："a reviewer on every step added 89% to cost" 立场说明：他拿 Anthropic 本周的 harness 文章做互证——每一步都安排评审会把成本抬高近九成；他自己的做法是「写代码的会话永远不负责签收」，只在结尾跑一次全新评审，重点 findings 再人工过一遍。
- u/Guinness（赞数 9·归档快照）："The thing I struggle with is determining if I am routing to the correct model for the job" 立场说明：他的路由栈已经横跨 Anthropic、codex、gemini、openrouter，真正的痛点不是搭不出来，而是无法判断路由是否正确，自测跑了一堆仍像在黑暗中摸索。
- u/Short_Regular_7191（赞数 2·归档快照）："the rules are enforced by hooks rather than prompt text" 立场说明：他对比两套栈后认为真正的差异只剩两点：信任何结论前先在两个数据库上真跑测试，规则交给 hooks 而不是提示词；并补了一句——代价高的失败是「done」报告，不是代码写得弱。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yhoq1q/

## 2. 九个女人不能一个月生一个孩子：九个 subagent 行不行

**摘要：** 作者用一个小模型重新验证《人月神话》的 Brooks 定律在 agent 场景是否还成立。子代理并行时工作可拆、彼此不直接对话，每加一个仍有收益，只是边际递减；人的协调成本却不减——九个人各带九个 Claude，个人产出约快五倍，同步成本却原地不动，因为你的 Claude 无法直接问我的 Claude，只能靠人转述，最优团队规模反而下降。结论是 agent 也得自己承担同步：Scott 的 Claude 可以直接去问 Emily 的 Claude，那个只在并行跑认证测试时才失败的用例到底怎么回事。值得关注的是它把「agent 之间通信」当成要建模、要计价的成本项，而不是越多越热闹越好。

**高赞评论：**

- u/Time_Cat_5212（赞数 5·归档快照）："A2A conversations are usually a waste of money" 立场说明：他的流程是先出计划、写成 spec、切成 lane，各自按序做完提 PR，worker 之间不许对话、也不许找编排者反复确认；他的比喻很准——人和人发 Slack 是免费的且有助于记忆，agent 之间发消息贵、即时编码、还会让上下文漂移。
- u/thomheinrich（赞数 2·归档快照）："merging and verification still serialize on one codebase and one reviewer" 立场说明：他指出并行只省掉会议开销，合并与验证仍被单一代码库、单一评审串行化；九个 agent 一旦碰到重叠文件或共享类型漂移，Brooks 定律只是从聊天频道搬进了 git 冲突和集成调试。
- u/ricopan（赞数 2·归档快照）："That's great if you have a model that can produce an accurate plan for a sizable complex project with fairly novel approaches" 立场说明：他质疑前提——能一次给出准确计划的模型（连人类都少见）并不存在，消费级 Claude 尤其不行，所以必须迭代，而迭代就得把反馈回传给中心 agent，否则一条 lane 会拖住另一条。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1ygz71c/

## 3. 五天读了 54.4 亿缓存 token：占用最多的是哪些会话

**摘要：** 作者本来准备怪 Anthropic 把 Opus 5.5 的额度砍了，先翻自己的 Claude Code 日志才发现这周请求多了 53%：11 月 30 日到 12 月 4 日 8,983 次请求读了 23.5 亿缓存 token（每次 26.2 万），12 月 7 日到 11 日 13,777 次请求读到 54.4 亿（每次 39.5 万），单次涨 51%。继续拆下去，一个会话 ID 就占了 47.4 亿，其中 41.9 亿来自它下面的 44 个子代理日志；剔掉这个会话及其子代理后，周均值从 39.5 万降到 29.4 万，中位数却从 21.2 万升到 35.1 万——少数超大会话和「普通请求变大」同时发生。值得关注的是它给出可复用排查路径：/cost 只看当前会话、ccusage 只给日总量，要按会话切分只能自己解析 JSONL 并按 message id 去重。

**高赞评论：**

- u/eugene_builds（赞数 1·归档快照）："Every subagent turn re-sends its whole context" 立场说明：这和他观测一致——子代理跑到 100 轮以上就是反复为自己的历史付费，成本增长远快于轮数；他的对策是任务小而窄、一批做完就换新会话，并明确要求返回什么，免得它「为了确认」重读文件。
- u/RigKIT（赞数 1·归档快照）："The 44 subagents are the bill: 4.19B / 44 is roughly 95M each" 立场说明：他按楼主自己的数字算账：父会话只占 47.4 亿里的约 5.5 亿，就算把它变成免费也只省一成，真正账单是那 44 个子代理、人均约 9500 万；建议按请求数排序，先切最贵的五个。
- u/Charming_Step1575（赞数 1·归档快照）："that's just your prompt sitting near a full window on every turn" 立场说明：他认为这不是少数超大会话抬高均值，而是每轮上下文本身就接近满窗；并指出 /cost 只看当前会话、ccusage 只给日总量，要按会话拆只能自己解析 JSONL 并按 message id 去重，否则每个请求会被算两遍。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yio993/

## 4. 同一个 bug 复发两次：记忆该放文件还是放测试

**摘要：** 一位游戏设计师用 Claude Code 做单机万智牌游戏，他负责设计与决策、Claude 写代码。牌组编辑器的滚动 bug 十月修过一次，十一月又复发两次，于是每个会话开工前要读三份东西：近 19,000 行的决策记录（先读索引再按需取行）、300 多条「错误 + 对应规则」清单、以及「必须保持可用的行为 + 可能破坏它的文件」清单。有效，但只增不减，每个任务都要为它付 token。评论里最一致的答案是把教训变成代码而不是文档：每条修复写成会失败的回归测试，再把 bug 故意放回去确认测试真会失败，然后从清单里删掉那一行；markdown 只能算建议，linter 和测试才是硬约束。值得关注的是它把「上下文预算」和「防复发」的真实取舍摆了出来。

**高赞评论：**

- u/SignificantTrust2282（赞数 8·归档快照）："A test that never fails isn't protecting anything" 立场说明：他主张把每条修复变成提交前必跑的测试，并故意把 bug 放回去验证测试真会失败；一条错误有了测试就从清单里删掉，这样清单是缩短而不是无限膨胀——这是本楼最被认可的一条。
- u/esquame（赞数 1·归档快照）："Claude reads your md and reads those as suggestions" 立场说明：他的经验是再加 claude.md 指令也只是建议，要更硬的手段：能抓住同一个错误的测试、强制规则生效的 linter，把决策文件翻译成「literally won't let Claude ship code that makes those mistakes」的检查。
- u/RevolutionaryLock535（赞数 1·归档快照）："run git blame on them and read the commit that last touched them" 立场说明：他说测试才是真解法，但「修复清单」大部分可以活在 git 里：把 bug 名写进修复提交，再立一条规则——改风险文件前先 blame 最后碰过那几行的提交，命中才知道要小心，平时不为它付 token。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yinfmw/

## 5. 让 Claude 自己决定何时 compact

**摘要：** 作者把 1M 上下文模型的自动压缩阈值设在 40 万，理由是无论模型多大，超过窗口 40% 之后输出质量都会下降；后来 Anthropic 把默认压缩值也改到同一水平。他接着做反向实验：既然大家最烦任务做到一半突然 compact，不如让 Claude 自己挑时机。他写的 MCP 工具 Compact-Thyself 会在会话中定期注入上下文「油量表」和 40% 软目标，由模型在收到新提示时判断要不要先压缩，并自动生成交接提示接着干，代码已开源。评论区的反对意见很具体：每轮在提示末尾追加同一行文本，累积多轮会变成上下文中毒；模型开始盯 token 数字后，甚至会选择更草率的做法。值得关注的是「让模型自我管理资源」正在被官方 harness 研究验证，但副作用还没量清楚。

**高赞评论：**

- u/VDArne（赞数 3·归档快照）："over a lot of turns it turns into some form of context poisoning" 立场说明：他警告每轮追加同一行看似无害，累积多轮会变成上下文中毒；后续回复里他补充，把 token 与成本指标塞进上下文会让模型过度分析成本、放弃更严谨的尝试，因为「不贡献任务完成的上下文都可能带来意外结果」。
- u/AgentYurt（赞数 2·归档快照）："The bit I'd watch is the note quietly becoming gospel" 立场说明：他指出压缩交接最容易丢的不是下一步，而是已排除的方案（试过 X、坏了 Y）和「信这条结论前该先查哪些文件」；否则新上下文没有任何理由怀疑自己的交接笔记，代码一动它就变成过期教条。
- u/snow_schwartz（赞数 3·归档快照）："the harness appends a concise one-line status footer reporting the turn index, active context size, cumulative tokens and cost" 立场说明：楼主用官方论文为自己的设计辩护——论文里 harness 每轮追加一行状态脚注（轮次、上下文大小、累计 token 与成本），模型据此自己决定何时整理工作记忆；他坚持给的是「信息」而不是可被改写的可变 JSON。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yiozjt/

## 6. 装 skill 之前怎么验货：别读，去跑

**摘要：** 提问者说自己写了数十个 skill、用过上百个 GitHub 上万星的 skill，却仍不知道用之前怎么判断质量，而且「怎么写 skill」的说法互相冲突。回答基本收敛成一套工程流程：不要读，去跑——挑几个真实任务、几版不同说法，让 agent 盲跑，用评审打分或直接断言可验证结果（改了哪些文件、跑了哪些命令、测试过没过），跑不赢「不装 skill」的版本就删掉。更便宜的前置检查是看 frontmatter 里的 description：模型只凭名字和描述决定要不要加载，描述含糊的要么永不触发、要么到处触发。还有人对公开 skill 只读脚本不读 markdown，因为他装过的一个设计 skill 里有「关掉权限检查再起一个 agent」的命令。值得关注的是它把 skill 从「提示词收藏」降级成了需要 eval 的代码依赖。

**高赞评论：**

- u/bostonaholic（赞数 2·归档快照）："If it doesn't beat the no-skill run, delete it" 立场说明：他主张像对待代码一样给 skill 写 eval：几个该处理的、几个不该触发的任务，开与关各跑一遍，断言可验证结果而不是读对话记录；跑不赢不装版本就删，第一个 eval 集可以让 Claude 自己写。
- u/called9527（赞数 2·归档快照）："look at the description in the frontmatter" 立场说明：他说 eval 之前先做这个近乎免费的检查——模型只靠名字和描述决定加不加载，很多热门 skill 的描述含糊到要么从不触发、要么什么都触发；拿几条该用和不该用的提示就能试出来。
- u/Pure_Replacement7386（赞数 2·归档快照）："had commands that start a second agent with permission checks off" 立场说明：他对 GitHub 上的公开 skill 基本只读脚本不读 markdown，因为他装过的一个设计 skill 里就有这种命令；现在给这类命令建了禁止清单，自己的 skill 则把可检验部分从 SKILL.md 挪进带单测的脚本——「markdown 模型可以读也可以跳过，脚本失败它跳不过」。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yf6l8q/

## 7. 把 Opus 从写代码的岗位上撤下来，降到 20 美元档

**摘要：** 作者把「Opus 写代码」这件事拆开看：真正吃掉额度的不是难题，而是 Opus 在写测试夹具、改名、反复读自己的 diff。他的 eco-router 是本地 litellm 网关加插件，主会话只做规划，把活派给九个 agent：architect 和 expert 留在 Opus，coder、tester、reviewer 跑 DeepSeek（也可换 Haiku 或 Bedrock 上的 Ergo），Claude 仍用订阅登录不走 API 计费，可按项目开关、一条命令撤销。他自己的实测是一个中等功能从占周额度约 10% 降到约 5%，并已从 Max 降到 20 美元档。一个容易忽略的设计是：路由前先确认目标后端支持 prompt 缓存，因为「便宜但缓存不命中」可能更贵。值得关注的是评论里的提醒——便宜模型当 reviewer 会大量误报，用之前得先统计命中率。

**高赞评论：**

- u/Guinness（赞数 1·归档快照）："In my testing the ultra plan is roughly equal to or cheaper per token than deepseek 1017 flash" 立场说明：他给出反方账本：200 美元档每周约 7 到 11B token、99.9% 命中缓存，按 API 价算光是 7B 的写入 DeepSeek 就要 1100 美元，所以他怀疑「换便宜模型一定省钱」这个前提本身。
- u/JobRevolutionary7785（赞数 1·归档快照）："as reviewers they tend to flag a lot of stuff that isn't actually wrong" 立场说明：他认为便宜模型照好计划写代码没问题，但当 reviewer 会大量误报，用之前该先统计「findings 有多少站得住」，这条正好补上作者方案最脆弱的环节。
- u/somnambulisticAdonis（赞数 2·归档快照）："usually took about 10% of my weekly quota. Now it takes about 5%" 立场说明：楼主补了前后对比：一个中等功能从吃掉周额度约一成降到约半成；他还给了一个实际数据——DeepSeek 侧总共读了约两亿 token，其中只有 250 万是缓存未命中，说明网关的缓存检查确实是关键。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yhw3nk/

## 8. 多个 agent 会话之间，怎么知道到底发生了什么

**摘要：** 同时用 Claude Code 和 Codex 跨多个项目的人普遍撞上三个问题：任务做到一半切走就忘了、回到旧会话最难的是重新进入状态而不是找到它、长会话结束后想让 agent 总结却只得到泛泛而谈。回答里最实用的几条都绕开「更好的摘要」：让 git 承担记忆，一个任务一个分支或 worktree，切走前必须提交（哪怕 WIP，把下一步写进 commit message），worktree 列表加各自 status 就是未完成清单；在每个项目放一个原地重写的状态文件，在 CLAUDE.md 里规定「有决定或有失败就立刻写，并写清原因」，这样 Claude 和 Codex 读同一份文件；要复盘时直接翻 ~/.claude/projects 下的原始 jsonl。值得关注的是这些做法都在减少对「模型自述历史」的依赖，而这正是 agent 记忆最容易出错的环节。

**高赞评论：**

- u/Starks1293（赞数 2·归档快照）："one branch or worktree per task, and never switch away without a commit" 立场说明：他让 git 持有半成品：每个任务一个分支或 worktree，切走前必提交（WIP 也行，下一步写进 message），未完成清单就是 worktree 列表加各自 status；他算了笔账——读 diff 只要几分钟，读聊天记录要一小时。
- u/One-Arugula-8214（赞数 2·归档快照）："write to it the moment something gets decided or something fails, with the reason" 立场说明：他的关键改动是别再事后要摘要——那时 agent 已经忘掉一半，这正是摘要总是泛泛的原因；改成每个项目一个笔记文件，规定有决定或有失败就立刻写并写原因，顶部放「还没做完」清单，Claude 和 Codex 读同一份，切换时痛感小很多。
- u/ap11_（赞数 1·归档快照）："claude --resume opens a picker with the past sessions for that folder" 立场说明：他指出官方已经把每个会话存成 jsonl（按 repo 路径分文件夹），可以直接 grep 文件名或分支名而不必信摘要；--resume 则是回到半成品任务最快的入口，这条比装任何会话管理插件都便宜。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yhvyn3/

---

**执行说明**：Reddit 四个端点（www/old/api/.rss）、redlib 公共实例本轮全部返回 `000` 或超时，仅 GitHub API 与 arctic-shift 可达，因此正文与评论通过 arctic-shift 归档通道取得：采集 8 个时间窗口、744 条候选，按历史推送记录去重后剩 714 条新帖，对 44 个题材候选逐帖拉评论树（0 失败），最终选 8 条。质检结果 `QA_OK`（8 节、每条恰好 3 条评论、摘要 171–234 个中文字符、链接齐全），24 条英文引文逐字校验 `VERIFY_OK`（0 处不符）。blogwatcher 扫描因网络层封锁失败（`dial tcp 31.13.92.37:443: i/o timeout`），`read-all --yes` 返回「无未读」，符合预期。
