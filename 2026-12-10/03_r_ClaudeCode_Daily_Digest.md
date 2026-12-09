
# r/ClaudeCode 每日摘要 · 2026-12-10

Reddit 直连与 redlib 公共实例本轮全部不可达，正文与评论取自 arctic-shift 归档 API。赞数为归档快照，个别帖子有真实梯度（如 223、134、36 分），标 1 的多为入库默认值，请勿据此做"高赞排序"解读。本轮共 8 条。

---

## 1. 我用 86 次压缩对照被压掉的内容：提问留下 80%，只读文件路径只留 8%

**摘要：** 作者把 20 个会话里 86 次压缩的前后内容逐条比对（9 月 17 日至 12 月 6 日，CC 2.1.263–2.1.337）：上下文中位数从 338K token 压到 31.6K，但留下什么高度取决于摘要模板——63 份摘要沿用同一套九段结构，其中"All user messages"和"Files and Code Sections"两段直接决定谁被引用。601 条用户提问有 483 条（80%）以首 40 字符形式出现；改过的 492 个文件里 406 个保住文件名；而只是读过没改的 652 个文件只有 164 个留名、56 个带完整路径，等于 8%。工具输出几乎全被丢弃：正文 2370 万字符，86 份摘要合计仅 176 万。这些是可复算的数字而不是感觉：压缩保的是"你说过的话"，丢的是"它看过的东西"，所以重要文件要在提问里写全路径，压缩后让它重读，关键数字和 ID 先落盘。

**高赞评论：**

- u/FallElectronic3774（1·归档快照）："The nine-section outline is the part that matters. If 63 of 86 summaries follow it, what survives compaction is mostly decided by the template, not by what was actually important in the session." 立场说明：指出"什么活下来"由模板决定而不是由会话里真正重要的内容决定，这正好解释 80%/8% 的分布；他还追问模板在版本区间内是否变过，作者随后补了按版本拆的数据。
- u/bostonaholic（1·归档快照）："I'd push the read-heavy exploration into subagents so the main thread only gets their summary, since read-only files are what compaction drops most." 立场说明：把只读探索下放给子代理、主线程只收摘要，正好绕开"压缩丢只读文件"这个最薄弱的环节。
- u/lux_alverion（1·归档快照）："right after auto-compact, the model still remembers *what* it edited, but it silently forgets constraints it only *read* ten minutes earlier (config files, test fixtures, schema definitions) and starts guessing against them." 立场说明：把 8% 这个数字落到具体症状——压缩后它记得改了哪，却忘了十分钟前只读过的配置、fixture、schema 约束，然后对着这些约束开始猜。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1ygs8eq/

---

## 2. Anthropic 砍掉 80% 系统提示，编码基准没掉分？

**摘要：** 帖子引一篇 harness 审计报道：Anthropic 把 Claude Code 的系统提示砍掉八成以上，编码基准没有可测的下降，585 分、49 条评论说明社区对"砍提示"与"降能力"是否同一件事分歧很大。反驳集中在两点：基准只看测试是否变绿，而提示里大量内容是评测覆盖不到的护栏，比如不许 git reset --hard、不许改失败断言来迁就实现；另一派认为护栏转移到用户自己的 CLAUDE.md 和 harness 后，每会话上下文确实省了，但质量开始取决于你仓库文档写得多好。值得关注的是这实际在讨论要不要维护仓库级约定文件，以及怎么防止文档与代码漂移——有人用哈希校验让文档失效时报错，而不是靠代理自己记得去核对。

**高赞评论：**

- u/RoboErectus（223·归档快照）："Models are very smart. We don't need to tell them how to be good swe's." 立场说明：他自建基准（claude -p / codex exec 在固定 sha 的仓库上跑真实改动，必要时由监督会话代打工具调用）后砍掉公司和个人项目 agents.md 九成行数，结果持平或更好——现有提示大量在重复模型已知的最佳实践。
- u/Forsaken_Steak_3992（4·归档快照）："Coding benchmarks only check if the test suite goes green. Most of that prompt bloat is guardrails for stuff evals miss, like running git reset --hard or changing a failing assertion instead of the code." 立场说明：点出基准的盲区——测试变绿不等于过程安全，被砍掉的多是这类评测抓不到的破坏性动作护栏。
- u/damagemelody（36·归档快照）："they just put opus 4.8 system prompt into 5.5 we already had this experiment 'breezy_horizon' 1 month ago plus cut thinking tokens in half and results are very bad" 立场说明：认为这不是优化而是旧实验重演：把 4.8 的提示塞进 5.5、thinking token 砍半，体感明显变差。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1ygajmw/

---

## 3. "Claude Code 在故意插 10 分钟等待"——57 人用技术细节反驳

**摘要：** 作者审计自己 10 月 25 日到 12 月 9 日的会话记录，发现 77 次 agent 调用把 Bash 超时设成 595 秒（38 次写成 595000 毫秒、39 次直接写 timeout 595），另有 92 次调用耗时落在 9 分 50 秒到 10 分 10 秒之间；按每千次 Bash 调用归一化，这类调用从 10 月底的 0.33 涨到 11 月 22 日那周的 1.43，他据此判断这是"为省算力故意加的等待"，并引用模型自己那句"暂停是我的选择"。评论区几乎一边倒用技术细节反驳：595 只是紧贴 600 秒上限的取值，超时是上限不是等待；真凶通常是不会自己退出的命令——watch 模式的测试、开发服务器、等 y/n 输入。值得关注的是这轮争论产出了可操作结论：可以在 ~/.claude/settings.json 里把默认与最大 Bash 超时压到 120 秒和 180 秒，并用 /context 与 transcript 判断是挂起还是限流。

**高赞评论：**

- u/AryanThakor（134·归档快照）："595 is just under the 600s ceiling claude code allows for a single bash command, so when it runs something it expects to be slow it picks roughly the max." 立场说明：给出根因和改法——在 settings.json 的 env 里设 BASH_DEFAULT_TIMEOUT_MS 与 BASH_MAX_TIMEOUT_MS，并提醒模型对"你为什么这么做"的回答会顺着指控编解释。
- u/Kalaminator（17·归档快照）："The timeout doesn't cause the wait. timeout 595 and a 595,000 ms Bash timeout are upper limits." 立场说明：一句话掐住逻辑漏洞——3 秒跑完的命令仍然是 3 秒结束，他把 595 解释成模型想设长超时时贴着上限取值。
- u/ikrasnopolsky（5·归档快照）："A 595s wait would be a terrible way to ease server load. Anything over 5 minutes expires the prompt cache, so they end up prefilling your whole context from scratch on the next turn." 立场说明：从成本角度反证阴谋论说不通——等超过 5 分钟会打穿 prompt cache，下一轮要整段重新预填充，反而更贵。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1ygpypw/

---

## 4. 怎么查自己是否被分到实验组：atis-latch 与 tengu 标志位

**摘要：** 作者称在数百个会话里比对后发现，转写记录里的 atis-latch 实验 ID 与输出质量高度相关，于是用 hook 和状态栏做监控；最新版本更新后，他又在会话里看到 GrowthBook 实验和 tengu 开头的标志位，怀疑自己被切进了实验分支，帖子开头情绪很冲。他随后贴出具体的实验 ID 与版本对应关系（Opus 5.5 / Sonnet 5.5 配 CC 2.1.332–2.1.337），并说明可以在 ~/.claude.json 的 cachedExperimentData 里查这些键。评论区两条线索把它从情绪帖拉回可验证：有人给出公开 GitHub issue，指 GrowthBook 会在用户不知情时启用并缓存实验特性，其中一个标志会覆盖 settings.json 里显式写的 effortLevel；另一个给出自己从代码里挖出的标志位清单。值得关注的是这提供了一条具体路径：怀疑被降级时先查标志位和版本，而不是只凭体感。

**高赞评论：**

- u/clonehunterz（23·归档快照）："Silent experiments in Claude Code are real and have been reported in public." 立场说明：他引公开 issue 说明静默实验确有其事，并点名某个 tengu 标志会覆盖用户显式设置的 effortLevel max，把 effort 重置为 auto/medium。
- u/East-Acanthaceae-879（22·归档快照）："Canarying without opt out or notification, even on enterprise, is absolutely bullshit and unacceptable." 立场说明：把问题定性成灰度发布缺知情与退出机制，而不是"用户在闹"，并强调企业环境同样不可接受。
- u/anonymouspaceshuttle（5·归档快照）："They literally have experiment IDs starting with tengu for a bazillion things" 立场说明：提醒"看到 tengu 就是被针对"过于粗糙——tengu 开头的标志覆盖大量正常功能，需要逐个对照清单而不是整体恐慌。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1yg3w6b/

---

## 5. MCP 与 skills 越堆越多：先测量，再瘦身

**摘要：** 提问者的 Claude Code 环境已经像个"墓地"：不同项目作用域里散着各种 MCP 服务器、成堆 SKILL.md 和脚本，即使开了渐进式工具搜索，重叠服务器与游离脚本仍让会话启动变慢、模型犹豫变多、偶尔选错工具；他正在手工审计，把薄 API 包装类 MCP 换成普通 CLI 调用。评论区给出的不是"全删"或"全留"，而是一套测量顺序：先在全新会话跑 /context 看 system 与 tools 占比，再关掉一个重叠服务器重开会话对比差值；用 /mcp 和 claude mcp list 查每个项目实际加载了什么，把用户级配置降级到项目级；对只手动运行的 skill 加 disable-model-invocation。值得关注的是它把"启动慢"和"选错工具"分开归因，还指出 skill 列表有上下文预算，溢出时会从最少使用的开始丢描述，那才是选错工具的真正来源。

**高赞评论：**

- u/SirRobinBlibs（1·归档快照）："with tool search on (the default) MCP tools are deferred, so only tool names and server instructions load at session start" 立场说明：先测再砍——若 /context 显示 MCP 工具仍在前置加载，说明是 ENABLE_TOOL_SEARCH=false 或某服务器的 alwaysLoad: true 打开了它，而不是服务器数量本身。
- u/SamirEldirini（1·归档快照）："run /mcp and `claude mcp list` per project to see what's actually loaded where" 立场说明：给出逐项目清点的方法，并建议把用户级 MCP 下移到项目级，让每个仓库只加载自己用的；手动 skill 关掉模型自动调用。
- u/atp_studio_coll（1·归档快照）："I read tools/list from hundreds of remote servers and a handful came to 90,000+ tokens each, so one heavy server can outweigh ten light ones." 立场说明：指出体积分布极不均匀，砍掉一个重型服务器比修剪五个小服务器更有效，清理应按每服务器 token 权重而不是个数。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1ygu1mu/

---

## 6. 子代理"被杀"其实是 5 分钟缓存过期

**摘要：** 作者用主会话做架构、子代理干活，某天发现子代理跑测试时被终止，而部分测试超过 5 分钟，于是每次重启都让用量飙升；他在全局 CLAUDE.md 里加了一条"永远不要停掉仍在运行的子代理"，并抱怨这个变更没写进 changelog、也没人告知用户。评论区把问题拆成两半：一部分是 harness 确实可能终止卡住的子代理，另一部分是"5 分钟"这个数字其实对上了子代理的 prompt cache TTL——子代理不在主会话缓存桶里，即使订阅账号也只有 5 分钟 TTL，而主会话是 1 小时；等 6 分钟的测试回来时缓存已过期，下一次请求要重新处理整个上下文，被杀与否都会涨。值得关注：这条 TTL 可以调，更省事的做法是把长测试移出子代理、放到后台跑。

**高赞评论：**

- u/SirRobinBlibs（1·归档快照）："subagents sit outside the main-conversation bucket, so they get a five minute cache TTL even on a subscription, while the main conversation gets an hour" 立场说明：给出文档依据和两个可调项——settings 里的 subagentPromptCacheTtl / CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL，或在子代理 frontmatter 写 cacheTtl: 1h，代价是 1 小时缓存的写入单价更高。
- u/apiclawbiz（5·归档快照）："Pretty sure this is the 5 minute prompt cache expiring, not the agent being killed. The restart re-reads all the context, that is the extra cost." 立场说明：同样判断是缓存过期而非被杀，重读上下文才是多出来的钱；他的做法是把长测试挪出子代理、改用后台任务。
- u/daiaomori（3·归档快照）："When a new agent is started it will start with the context of the orchestrator, and if that is big, creating a new agent will indeed cost a ton of tokens." 立场说明：从编排角度补充真正该查的是 orchestrator 为什么停掉它，并指出新代理会带着编排者的上下文重启，上下文越大重启越贵。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1ygkjya/

---

## 7. 额度掉得比以前快：先算缓存冷热这笔账

**摘要：** Pro 用户报告 5 小时窗口以前能覆盖好几件事，最近两天单条 Opus（medium）提问就吃掉 15%，追问"为什么烧这么快"又花 10%；新开会话也一样在狂掉，他因此怀疑有隐藏的额度削减。回复里最有价值的是把"感觉"换算成钱：额度跟踪的不是 token 数而是金额，暖缓存下每一步重读 60 万 token 只按约 10% 计价，但离开超过 60 分钟后缓存转冷，同样 60 万 token 要以约 2 倍价格写回，于是休息后的第一条消息代价约等于 20 个暖步骤。也有人给出同构对照：同样的"Opus 编排 + Sonnet 实现"流程，用量从每 3 小时 1% 变成每小时 1%，但输出质量没变。值得关注的是结论很具体：休息后先 /clear 或新开会话，比在 60 万 token 的旧会话里继续追问便宜得多。

**高赞评论：**

- u/Insane_Fnord（4·归档快照）："you wait longer than 60 minutes => the entire conversation has to be reread with the normal sub or API prices, not the cached pricing. Your usage is not tracking token counts, it's tracking money." 立场说明：给出截图里的算术——暖缓存那步约等于 6 万 token 的价钱，冷缓存写回约等于 120 万 token，这解释了图表顶端那根柱子。
- u/cchurchill1985（10·归档快照）："I was using about 1% every 3 hours with this system. Now I am using 1% per 1 hour." 立场说明：提供同流程前后对照，但他强调输出质量没变，所以更像计价或缓存行为变化，而不是模型被削弱。
- u/Time_Cat_5212（3·归档快照）："I've found that using subagents is not economical at all in most cases, because the cache hits and seams cost more than the smaller models save." 立场说明：反直觉的经验——子代理省下的模型差价抵不过缓存命中和交接开销，任何 orchestrator 结构都是最贵的乘数。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1yg4qzs/

---

## 8. 工作流串：并行 worktree、沙箱用户、每项目一个 STATUS.md

**摘要：** 提问者列了自己的做法——多会话并行、每会话一个 worktree、写 skill 扫描所有会话挑出"需要我处理"的、调 auto-compact、任务之间 /clear、精简 CLAUDE.md、把流程搬进 skill；他想知道别人的多会话/多项目结构，以及不牺牲质量的省 token 技巧。回复质量普遍高于平均水平：有人把 agent 跑成专用沙箱用户，只读全盘、只能写仓库内，并用 hook 拒绝改 .env，这样在 worktree 里才敢开 --dangerously-skip-permissions；有人给每个项目一个 STATUS.md（是什么、到哪一步、下一步），根 CLAUDE.md 只留一条"开工前先读、有实质进展就更新"，于是 /clear 几乎免费；还有人把每个开发代理放进独立 EC2，用结对轮换同时推进两三个方向。值得关注：这些方案的共同点是把状态放进文件，让上下文窗口变成可丢弃的缓存。

**高赞评论：**

- u/arissandrodev（2·归档快照）："running the agent as a dedicated sandbox user instead of my own account. The sandbox user has read-only access to everything and can only write inside the repo" 立场说明：把权限边界做在操作系统层而不是提示层，配合拒绝 .env 编辑的 hook 才敢放手让它跑；他还用独立的 scribe 会话先写规格再实施，防止 worktree 偏离计划。
- u/Glass-Amount6152（1·归档快照）："read the project's STATUS.md before starting, update it after real progress. That makes /clear basically free" 立场说明：把交接写进文件后 /clear 不再是赌博——放下一周回来也不用重讲背景，这是最省 token 的结构性做法。
- u/Ok_Substance1895（1·归档快照）："Each developer agent gets its own EC2 instance with its own copy of the complete running system, rather than just a worktree." 立场说明：把 worktree 升级成完整可运行环境，代理能真跑 TDD 和验证；他用结对轮换同时推进两三个 initiative，用"更多可验证单元"代替"更多代理"。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1yg7gtm/
