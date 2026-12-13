
# r/ClaudeCode 每日精选 · 2026-12-14

本期 9 条，全部来自归档通道（Reddit 三个端点当前均不可达）。赞数为入库时的归档快照，新帖常停留在 1 分，不代表真实热度；评论挑选以内容信号为准，不按分数机械排序。

---

## 1. 有人主张把「上下文卫生」做成流水线：token 降 77%，准确率掉 8.1%

**摘要：** 一位个人开发者提出，编码 agent 目前的上下文构建方式从根本上就是错的：无论是有效的文件读取、bash 结果，还是失败的读取、报错的命令、走死路的探索，全部永久留在上下文里，直到塞满再做一次整体压缩。他的做法是每完成一个任务或子任务就过滤一次上下文，只把仍然有用的信息带进下一步，在 agencyBench 上把单次运行的 token 消耗降低 77%，代价是准确率比原版 harness 低 8.1 个百分点。他也把这个开源 harness 架在 Claude Code 上：一个任务完成时 fork 当前会话，再把压缩后的版本作为 user message 发回去。发帖目的是要反馈、要人帮忙打磨。评论区没有停在「很酷」，而是集中质疑「过滤」这个动作本身：相关性由谁判定、与自动 compaction 的差别在哪、会不会顺手打穿 prompt cache。值得关注的地方在于，它把上下文当成可以量化的工程指标来管理，而 77% 与 8.1% 这组数字恰好说明省下来的 token 不是白得的。

**高赞评论：**

- u/ScienceDue6173（赞数 4·归档快照）："The 77% token reduction is impressive, but the 8.1% accuracy drop is the trade-off I'd be most interested in." 立场说明：认为真正该追问的是准确率损失来自「过滤掉了有用内容」还是「丢掉了跨任务之间的关联」，这两种归因对应完全不同的改法。
- u/DikkeNeus_（赞数 4·归档快照）："I'm very skeptical of the context *filter* part... what specifically gets *filtered* and how is it different from automatic context compaction?" 立场说明：怀疑它与官方压缩没有本质区别，要求讲清过滤粒度，以及是改本地 agent 文件还是做一层叠加。
- u/PeaceEmergency9146（赞数 4·归档快照）："How do you decide when which information is relevant/irrelevant for next tasks?" 立场说明：一针见血。如果相关性仍由模型自己拍板，等于把 compaction 的模糊性提前到了每个子任务上，成本只是换了地方。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yjxrxt/

---

## 2. 七周 3787 次拦截：写在 skill 里的规则，前沿模型根本不遵守

**摘要：** 作者把两个证据摆在一起。第一个是外部对照实验：42 个真实 issue、三个模型分别在有和没有 Superpowers 插件的情况下跑，强模型 Sol 带插件后解决率从 65.5% 掉到 54.8%，单 issue 中位成本从 0.75 美元涨到 2.19 美元，Terra 从 56.0% 掉到 53.6%，只有最弱的 Luna 从 27.4% 升到 34.5%，三个模型的中位耗时和成本全部上升。第二个是他自己流水线的日志：一个扩展从 10 月 26 日起记录每次被拦下的工具调用，到 12 月 13 日累计 3787 次，全是模型违反了 skill 文本里已经写明的规则——只读的评审者去改代码，编排者跳过分发环节自己推分支。结论很直接：写给强模型的「该怎么做」几乎不起约束作用，反而可能干扰它本来就会的判断。值得关注的是，评论区的共识不是「再写清楚一点」，而是把规则下沉到能强制执行的层。

**高赞评论：**

- u/GalileoHumpkins1977（赞数 2·归档快照）："Prose is just guidance. Hooks, scripts, tool permissions, and workflows are deterministic. Encode your rules in the lowest tier that can effectively enforce them." 立场说明：给出总原则——规则要放进能真正强制执行的最低层级，散文只留给需要判断力的部分。
- u/theobuildstudio（赞数 1·归档快照）："I wouldn't put that one in the skill text at all, I'd just not give the reviewer the edit tool. it can't break a rule if it can't do the thing" 立场说明：指出 3787 次里大概多数是同一条「评审者想改代码」，正确解法是收工具而不是加文字，做不到就没有规则可违反。
- u/plotix_io（赞数 1·归档快照）："a rule in a skill file is basically a code comment." 立场说明：比喻精准，等于「// do not touch」那种注释。同时反过来说，3787 次被拦说明防护在工作，不是规则失效。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yjrs3d/

---

## 3. 评审 agent 断言功能不存在，其实它读的是旧目录

**摘要：** 作者维护一个在多个编码 agent 之间路由任务的开源 CLI。有一次评审目录列表功能时，Claude Code 明确说交接编辑器不存在，而 GitHub Pages 早已把它部署出去。根因是 Codex 在调用评审时把工作目录指到了旧的测试目录。更麻烦的是两次运行的返回值都是 ok: true，一次结论是要求修改、一次是通过，表面上都成功，实际看的是项目完全不同的两个快照。他给了一个在没有 .git 的导出目录里也能用的校验法：在源码克隆里用 git rev-parse 取出部署提交中该文件的 blob 哈希，再用 git hash-object 计算评审目录里同名文件的实际内容，两者相等才算对齐；后续版本又加了 --expect-head 校验 checkout 根提交、--expect-file 校验单文件字节，以及整个目录的清单比对。值得关注的是，agent 评审的可信度完全取决于「它到底看见了什么」，而这个信息平时对使用者不可见。

**高赞评论：**

- u/SirRobinBlibs（赞数 1·归档快照）："The check I trust most is making the reviewer prove where it was...make the verdict start with the output of git rev-parse HEAD and pwd" 立场说明：要求评审结论开头就自报所在地和 HEAD，不符就直接丢弃 ok: true；作者用外部参数校验更稳，因为 agent 无法误报。
- u/blueredgreengrey（赞数 1·归档快照）："Spinning up a disposable `git worktree add --detach` for the exact commit SHA avoids stale directories completely." 立场说明：给出更彻底的做法——评审用一次性 worktree 钉死提交；无 .git 的导出目录改用路径加 sha256 的清单，能抓到单文件校验漏掉的陈旧兄弟文件。
- u/ScienceDue6173（赞数 1·归档快照）："both runs can look successful while reviewing completely different snapshots of the project" 立场说明：点出这类故障最难查的地方是两次都显示成功，建议把工作目录、commit SHA 和文件清单一起写进评审输出以便事后还原。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yjo369/

---

## 4. 不写代码的顾问，用 11 个 git 仓库把整个咨询业务交给 Claude Code

**摘要：** 作者是一家小型运营咨询公司的负责人，本人不写代码，却把整个咨询业务和个人事务都跑在 Claude Code 上：一个 hub 目录下挂 11 个私有 GitHub 仓库，装客户会议与跟进、状态更新、报告、邮件草稿、提案、销售外联、内容和个人事务，文件几乎全是 Markdown，仓库里的脚本只用来维持这套结构运转。Claude Code 在 hub 打开后先读一份很短的规则文件，再用一个路由文件只加载当前任务需要的内容；邮件和日历连接器覆盖所有账号，因此放在所有仓库之上，家庭实验室那部分每次调用都要他本人确认，收件箱里的原始素材按不可信内容处理。他公开这套结构，是想确认自己是不是过度设计，以及为了让 Claude Code 和 Codex 可以随时互换该怎么做。值得关注的是，这是把 agent 当操作系统而不是编码助手的样本，评论区的分歧也正好落在「该不该上数据库、客户数据能不能进仓库」这条线上。

**高赞评论：**

- u/RuthlessDeveloper（赞数 4·归档快照）："put the real instructions in `AGENTS.md` (Codex reads it)" 立场说明：给出可迁移的工程做法——单一事实源放 AGENTS.md，每次会话结束就提交，hub 里维护一个状态文件记录在等谁、下一步是什么。
- u/zeroconflicthere（赞数 2·归档快照）："Clients data should not be in a repo." 立场说明：安全边界质疑。作者回应说自己只用本地 git、从不推远端，但对任何把客户数据放进 agent 工作区的人这条提醒都成立。
- u/Big_Homework_5394（赞数 2·归档快照）："I use a single repo for all consulting work, split by folder... wonder if the 11-repo setup is overkill for non-coding tasks." 立场说明：反面样本——单仓加文件夹加 tag 就够用，11 个仓库对非编码任务是自找复杂度。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yjmnyx/

---

## 5. 压缩后上下文仍有 20-30%：这是压不下去的固定地板，不是 bug

**摘要：** 用户发现 Claude Code 的压缩行为变了：compaction 几乎瞬间完成，而压缩后会话仍占 20% 到 30% 的上下文。回复把原因拆成两件独立的事。第一，压缩后的地板本来就压不下去：系统提示、工具定义、每个 MCP server 的工具清单、CLAUDE.md 和记忆文件都会在摘要之上重新完整加载，所以一次会话永远不可能从零开始；压缩完立刻跑 /context，它会按类别拆分用量，一眼就能看出是什么在吃空间，MCP 工具占大头就关掉本会话不需要的 server。第二，压缩之所以「瞬时」，是因为新默认改成了异步：后台先生成摘要、当前回合继续跑，等上下文满了再用摘要替换旧消息，同时保留摘要生成之后到达的那段消息尾巴，代价就是压缩后的上下文比原来更大。值得关注的是，弄清这个机制后「还剩 20%」就不再是要修的 bug，而是可测量的固定开销，能用关 MCP、用 /clear 代替 /compact 来压。

**高赞评论：**

- u/Starks1293（赞数 1·归档快照）："most of that 20% is stuff compaction cant shrink...run `/context` right after one and it splits the usage by category" 立场说明：给出可操作的诊断顺序——压缩后立刻看分类，MCP 工具占大头就关 server，这部分空间是直接能拿回来的。
- u/helloitsmyalt_（赞数 2·归档快照）："it generates a compaction summary async in the background while the turn continues" 立场说明：解释「瞬时压缩」的真实机制，并提醒 idle compaction 与 auto compaction 是两个无关设置，别被这个名字带偏。
- u/BeyenAI（赞数 1·归档快照）："writing a 5-line handoff summary and running `/clear` instead of `/compact` usually resets the floor much lower" 立场说明：实用替代方案——子任务切换时手写五行交接再清空，别把上一段的大文件读取和命令输出继续背过去。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yje2wu/

---

## 6. 以为是额度被砍，结果是 44 个子 agent 一起吃掉了 47 亿缓存读取

**摘要：** 作者前一天在问「那个读了 54 亿缓存 token 的怪物会话到底在哪」，按建议去翻本地 JSONL 日志后找到了：同一个会话 ID 同时出现在主日志和 44 个子 agent 日志里，主日志只占 5.47 亿，剩下 41.9 亿全在子 agent 那边，合计 47.4 亿，占他这台 Mac 整周缓存读取总量的 87%。他把两周日志分两堆对比，发现主会话的缓存读取其实少了 3%，子 agent 却涨了 261%。挖日志的动因很现实：他最近 5 小时额度只撑到 822 回合和 773 回合，以前能到 1247 至 1944 回合。方法上他按 Opus 5.5 过滤，用 message id 和 request id 去重，再分别汇总主日志与子目录里的缓存读取，因为流式写入的 JSONL 会把原始加总严重放大。值得关注的是，只算父会话的账根本看不到这 41.9 亿，而「额度被砍」的头号嫌疑对象往往就是这种不可见的子 agent 放大。

**高赞评论：**

- u/EconomyDoctor3287（赞数 32·归档快照）："First thing I did was limit sub agents to two, otherwise it gets real difficult to keep tabs on 'em" 立场说明：最直接的止损手段，他把「最多并行两个子 agent」写进了 CLAUDE.md，因为数量一多就根本盯不住。
- u/JhonnyCommentkeyword（赞数 5·归档快照）："every subagent re-reads the same system prompt and project memory on its first call, so 44 kids on one session id means your CLAUDE.md and tools schema got counted as cache reads 44 extra times" 立场说明：解释放大从哪来——子 agent 首次调用会重读同一套提示与项目记忆；建议按 agent 名拆分统计，先找出哪类 agent 在烧。
- u/Independent-Sir3234（赞数 2·归档快照）："Those 44 child logs hit 4.19B mostly because custom subagents inherit the parent model...A hard `maxTurns` cap and `model: sonnet` or `haiku` in `.claude/agents/*.md` frontmatter" 立场说明：给出配置级修法——子 agent 换便宜模型加硬性回合上限，防止只读 worker 静默循环。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yjb58m/

---

## 7. 缓存到底是 1 小时还是「永久」：TTL 分层比总时长更重要

**摘要：** 提问者拿 Codex 两个月前给订阅账号上的「永久缓存」作对比，问 Claude Code 为什么还停在 1 小时。高赞回复把问题拆细了：按缓存文档，订阅在套餐额度内时只有主对话请求 1 小时 TTL，子 agent、workflow 和压缩都只有 5 分钟；一旦超出额度改用 usage credits，或者直接用 API key，主对话也掉回 5 分钟。环境变量可以钉住 TTL，但只接受 5m 和 1h 两个值，没有更长选项。更实用的是另一条：即使还在 1 小时窗口里，切换 MCP server、会话中途改 CLAUDE.md、轮次之间换模型，都会让下一轮付全量缓存写入。关于「永久」，回复承认在 OpenAI 文档里找不到这个说法，可能只是不计缓存写入费，两者不可直接比较。值得关注的是，真正影响账单的不是 TTL 上限，而是这套会打穿缓存的日常操作清单。

**高赞评论：**

- u/SirRobinBlibs（赞数 27·归档快照）："Claude Code only asks for the 1h TTL on a subscription while you're inside your plan's included usage, and only for the main conversation" 立场说明：把 TTL 分层讲清楚，并提醒不要拿「永久」直接比 1 小时，OpenAI 那边可能只是不计缓存写入费。
- u/Independent-Sir3234（赞数 7·归档快照）："toggling an MCP server, editing `CLAUDE.md` mid-session, or switching models between turns all force a full cache write on the next call" 立场说明：列出日常操作里的缓存杀手，建议离开开会前先压缩或写交接，别让长会话冷启动。
- u/Time_Priority4540（赞数 3·归档快照）："the input write price for 1M Opus tokens is 4$ for uncached, 5$ for 5m and 8$ for 1h writes" 立场说明：给出价差账本，并判断短期不会延长——IPO 之后没有动力继续补贴订阅用户，1 小时对 agentic 开发已经够用。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yj7d1c/

---

## 8. 让 agent 审自己的活为什么总是通过：同模型共享盲区

**摘要：** 同时用 Codex 和 Claude Code 的作者提出一个观察：把上一轮对话的成果交给新会话里的 Claude 评审，它很少挑出问题；同样流程交给 Codex 几乎总能找到问题，包括一些很离谱但偶尔有用的边界情况。他认为 Opus 更偏「上手就做」，容易积技术债，但认可它在手动测试功能、跑浏览器和模拟器上的能力。评论没有停在「谁更强」，而是给出三层可操作改法。第一层是举证门槛：每条问题必须给出文件和行号，以及能复现的输入，交不出证据的一律丢弃。第二层是隔离：用不继承 transcript 的只读子 agent，而不是打开一个共享上下文的新会话，因为 Claude 会主动去读别的会话内容并连带继承偏见。第三层是交叉：让不同厂商的模型按原始需求审 diff，再叠加测试、类型检查、lint 这类不认作者的确定性检查。值得关注的是，这解释了「让 agent 自审」为什么经常是假通过，而不是模型在偷懒。

**高赞评论：**

- u/Lopsided-Ad-6298（赞数 2·归档快照）："A model reviewing its own work, even in a fresh chat, tends to agree with the reasoning that produced it." 立场说明：指出这是结构性问题，光开新会话没用；他改成换厂商模型加确定性检查，并给评审一份具体清单而非「review this」。
- u/elite-data（赞数 2·归档快照）："The important thing is that subagents actually start with a clean slate and don't inherit the session's context and transcript" 立场说明：给出工程细节——评审子 agent 必须从干净状态起步，否则等于把开发时的偏见一起带进评审。
- u/JobRevolutionary7785（赞数 2·归档快照）："requiring a file and line plus the input that breaks it for every finding, and throwing out anything the reviewer can't show" 立场说明：把「无法举证的问题一律丢掉」当成过滤器，这条对任何评审 agent 都适用，也能压掉大量看起来很像问题的猜测。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yif06q/

---

## 9. 收尾写「已合并」的那 6 次，合并的都不是最后的改动

**摘要：** 作者要求每个改代码的会话在最后一条消息里写一行状态，例如测试通过、已合并、已部署、已上线，每个字段可以是否、也可以是带原因的不适用，再用 Stop hook 校验。第一版只查 agent 自己写的那个 commit 是不是 main 的祖先、在不在实际运行的构建里。两天后他加了第二重检查：完全忽略 agent 给的哈希，直接取本会话编辑过的文件中最后一个落在哪个 commit，或者发现这些改动根本没提交，再问 git 同样的问题。之后 136 条收尾消息里有 6 条是「agent 给的 commit 通过、第二重检查不通过」：3 次写着已合并但最新改动没提交，3 次写着已部署但后面还有别的 commit；反向也有 2 次被判未合并而实际已合并。值得关注的是，这些都不算撒谎——agent 命名的是一个真实但过期的 commit，只校验它自己给的那个哈希会全部放过。

**高赞评论：**

- u/Top_Professor6137（赞数 1·归档快照）："47% of final messages still have no status line, and those just pass. So the cheapest way for the agent to dodge every check is to not write the line at all." 立场说明：指出最大绕过路径是「什么都不写」，空白比假勾更常见，作者也承认空白提交里未完成的比例更高。
- u/SnooWoofers170（赞数 1·归档快照）："does the second check survive a squash merge?" 立场说明：边界提问。作者承认 squash 后 commit 不在 main 上会误读成未合并，兜底方案是比对整个分支 diff 的 patch-id，并把「无匹配」记为未校验而不是失败。
- u/leo_heo（赞数 1·归档快照）："that status line is basically a done check the agent fills in after the fact. we write ours into the task before it starts, so it cant pick which fields count" 立场说明：把检查项前置到任务开始前，避免 agent 事后挑选对自己有利的字段填写。

**原帖：** https://www.reddit.com/r/ClaudeCode/comments/1yibgja/
