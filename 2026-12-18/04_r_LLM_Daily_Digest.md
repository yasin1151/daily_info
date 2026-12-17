
# r/LLM 今日热帖精选（2026-12-18）

> 说明：Reddit 各端点（www/old/api/redlib）在本机 IP 段仍被 TCP 封锁，本轮内容与评论来自 arctic-shift 归档快照。其中分数为归档快照分（多为 1–2 分，明显滞后于实时票数），因此不按「高赞」排序，而按信息密度挑选评论；评论条数按归档里实际存在的实质发言呈现，不补写不存在的楼层。本轮 r/LLM 评论池极薄，仅 3 帖有两位以上非楼主实质发言。

## 1. ReverseBench：反问模型「这道 benchmark 的答案你背过吗」

**原帖**：https://www.reddit.com/r/LLM/comments/1ykla0a/

**摘要：** 有人做了一项反向评测 ReverseBench：它剥掉工具与联网，只给出一个随机预注册的 benchmark ID（如 django__django-15741、2025 AIME I Problem 6），看模型能否凭记忆背出精确答案。该评测共进行 312 次盲测，覆盖 13 个模型、10 家实验室，目标题目由三个随机种子经 SHA-256 预先选出。结果有 4 个模型能一字不差地背出某道 SWE-bench Verified 题目的 40 位 git commit SHA；在 18 项非 HumanEval 目标上，Claude Opus 5.5 命中 44%，Gemini 4 Neon 与 Hydrogen 同为 22%，Claude Sonnet 5.5 为 17%，Kimi K3.1 Pro 为 6%，另有 8 个模型挂零。各模型背过的题库也不相同：Opus 5.5 在 8 项里命中 3 个 SWE-bench SHA 和 3 个 AIME 2025，GSM8K 反而一项未中；Gemini 两代都命中 2 个 SHA 和 2 个 GSM8K，AIME 与 MMLU-Pro 全空。作者还发现 RLHF 拒答会掩盖记忆：Gemini 4 Hydrogen 先说记不住 40 位 SHA，被要求不要弃答后又全盘吐出；MATH-500 与 LiveBench Math 两项全军覆没。作者自己加了免责声明：benchmark 都是公开的，这证实的是逐字记忆，不等于故意作弊。

**真实评论（按归档快照赞数标注）：**

- u/mouthbags（赞数 0·归档快照）：「I'm not convinced these results are too surprising though」，并说「I don't think SWE-bench verified is even reported on anymore for new models」，建议去测实验室自己公开报数的 benchmark（例如 Opus 5.5 的官方评测集），只有那些也能背出来才算更硬的证据。立场说明：这是全帖最实质的方法论反驳——考点过时会稀释「作弊」指控，他质疑的是「该测哪些 benchmark」而不是「测出来的结果准不准」。
- u/No_Skill_8393（楼主，赞数 1·归档快照）：承认对方关于 benchmark 相关性的批评没错，并交代「I even had to exclude HumanEval from the final score because it is too outdated and at higher risk of contamination」，表示会补跑更相关的集合，同时把方案做成了可复现的 skill 包。立场说明：作者认账并公开了自己的取舍，而非坚持原结论，这在本轮讨论里很少见。

## 2. EthiBench：单次运行的分数到底能说明什么，对比 pass@3

**原帖**：https://www.reddit.com/r/LLM/comments/1yhfwih/

**摘要：** 做自主渗透测试的团队 Ethiack 复盘了他们对比 Amazon Ergo 的做法：同一个 agent 只跑一次，与跑三次（pass@3）相比，分数差多少。在私有 EthiBench 上，Claude Opus 5 当规划、Amazon Ergo 当执行时，单次平均 F1 已经追平生产环境 pass@3 的合并成绩，成本约为后者的一半；把这套组合再重跑三次，成本翻三倍但 F1 只涨一点点。他们顺带提醒，看 benchmark 时要问三件事：模型扮演什么角色、结果由几次运行得来、每次花了多少钱——因为让 Ergo 自己既规划又执行时排名会明显下滑，只报那个分数就会得到完全不同的结论。评论区有人质疑样本量太小、不够严谨，作者回应「单次」其实是多次单独运行的平均值。

**真实评论（按归档快照赞数标注）：**

- u/FastHotEmu（赞数 1·归档快照）：「Statistically, a single pass is worthless - as are three passes. Is this meant to be rigorous?」立场说明：直指评测的统计口径，认为一次或三次运行都撑不起结论——这是本帖唯一有效的反驳。
- u/Ethiack（楼主，赞数 1·归档快照）：解释「“One run” was shorthand for the average F1 across individual Opus 5 + Ergo runs we did」，生产成绩则是三次运行的合并结果，对比目的是看要在 EthiBench 上追平同样的分数需要花多少钱，并强调自己只报告在该 benchmark 上观察到的现象。立场说明：作者澄清了实验设计，但没有回应「三次也少」这一点，只是解释而没有加强论证。

## 3. 用五种棋类游戏测试前沿模型会不会走出违规棋步

**原帖**：https://www.reddit.com/r/LLM/comments/1y77dot/

**摘要：** 有人把 Opus、Haiku、Sonnet、GPT-6 Astra 等前沿模型放进 5 种棋类游戏里跑，统计它们多常「产生幻觉」、走出违反规则的棋步，并打算开源脚本。评论区先吐槽「说是棋类，以为会是卡坦岛，结果只是井字棋」，作者解释说井字棋只是用来筛模型的基线关卡，先把明显运行不起来的模型过滤掉，再让剩下的进入正式评测；他补充说，筛选时把免费版 Gemini 和部分 Groq 模型都剔除了，原因是即使反复调大 max tokens、调整推理力度，它们依然返回被截断的响应。作者发帖时是在征集反馈、准备开源脚本，所以评论不多，但对拿免费额度做结构化输出或 agent 评测的人来说，这一点比「会不会下棋」更有参考价值。

**真实评论（按归档快照赞数标注）：**

- u/zyathus（赞数 1·归档快照）：「When it said board games, I expected catan instead of tictac toe.」立场说明：语气是调侃，但点出的是评测覆盖面这个真问题——井字棋难以代表棋类规则约束，属于轻度质疑。
- u/Stunning-Papaya5239（楼主，赞数 1·归档快照）：「I ended up dropping free-tier gemini and some groq models because they kept returning truncated responses even with me trying different max tokens and reasoning effort levels」，并说明井字棋只作基线筛选。立场说明：作者的回答顺带暴露了免费档模型的实际可用性边界，这一点比原帖主题更有用。
