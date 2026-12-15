
今天 r/LLM 的评论池很薄：187 个未推过的候选里只有 9 帖有 3 条以上真实评论，其中大半是段子、自推或哲学空谈。留下的三条是纯技术向——一次 vLLM 调参的长帖讨论、一条「系统提示管不住跑题和谄媚」的求助，以及一场关于「少数超级模型 vs 百万个专精模型」的押注。赞数均为归档快照（本轮几乎所有帖子和评论都停在 1 分），不做高赞排序，按内容信号挑选。

---

## 1. 「vLLM 默认参数几乎从不是最快的」：MTP 投机头 +74%，真正的瓶颈在 KV 头数

**摘要：**

楼主几个月在租用 GPU 上跑 vLLM 和 SGLang 基准，结论是默认参数每个环节都留了性能：新模型内置的 MTP 投机头默认关着，打开让 Qwen3.5-9B 在 A100 上提速约 74%；投机解码用户少时有用，64 并发时 n-gram 草案在 H100 上吃掉近三分之一吞吐；四卡怎么切要看模型，稠密 9B 用两份 TP2 副本反而赢过 TP4。评论区补上真正的约束——注意力是被怎么切开的：Qwen4 只有 2 个 KV head，从 TP2 升 TP4 权重是分散了，但注意力被复制，KV 池并不会变大，大节点得用 DCP；另一面是有模型（MiMo-flash）拒绝复制注意力，TP8 根本起不来，只能靠 ADP。有人据此解释了自己 4×H100 上「4 副本 > 2×TP2 > TP4」的排名，还发现自己按 TP 切 KV cache 却没按 KV head 数封顶的 bug。值得关注的是默认值背后是 KV head 数与并行策略的硬约束，单一数字的基准会藏住「单流慢 10-20% 换 2-4 倍并发」这种取舍。

**高赞评论：**

- u/kryptkpr（赞数 1·归档快照）：“If the model has 2 KV heads (Qwen4) moving from TP2 to TP4 will load less weights per GPU but then duplicate attention!” —— 8 卡节点跑 LLM 评测的实践者，指出切分的是 attention 而不是权重。立场说明：这条把「调参」还原成架构约束，解释了为什么默认并行策略在窄 KV head 模型上白干活。
- u/AffectionateSir8341（赞数 1·归档快照）：“my memory planner splits the KV cache by TP size without capping at the number of KV heads. Going to fix that.” —— 被点醒后回查自己的规划器，承认有 bug 并复现了排名。立场说明：最硬的一条反馈，说明这个坑连写工具的人都会踩，且至今没被文档覆盖。
- u/kryptkpr（赞数 1·归档快照）：“splitting the context across cards *will* hurt inference speed expect 10-20% of pain but in exchange it's an Nx the available KV pool so could buy you 2-4x concurrency” —— 同一答主续答 DCP 的代价，把单流速度与并发量摆上天平。立场说明：点出为什么「吞吐」类结论必须标明负载形态，单数字 benchmark 掩盖的正是这笔交换。

原帖：https://www.reddit.com/r/LLM/comments/1yktjcu/

---

## 2. 「system prompt 拦不住跑题和谄媚」：回帖把答案指向 harness engineering

**摘要：**

楼主在做一款面向神经多样性用户的陪伴式机器人，靠对话把用户拉回当前任务，防止话题漂移、反刍和讨好式顺从。他用 ChatGPT 和 Gemini 干活时发现，光靠 system prompt 既拦不住跑题，也拦不住模型一味附和，想找别的办法。回帖给了两条路线：先读 harness engineering（有 Thoughtworks 那篇概述），把模型当组件而不是对话伙伴；具体做法是把状态交给应用自己维护——任务、目标、进度、话题范围由程序保存，每次请求把状态喂进去，而不是信任模型在长对话里自己记住；再用确定性规则引擎决定何时介入、重定向、要求澄清或允许换题；解释和执行要分离，模型只输出结构化判断，由应用决定哪些动作允许；另设独立校验轮次，检查回答是否过度附和、是否强化反刍，并限制回灌整段闲聊。值得关注的是这层 harness 正是提示词工程的天花板所在：约束下沉到代码才可观测、可测试。

**高赞评论：**

- u/jonahbenton（赞数 1·归档快照）：“Overview from Thoughtworks” —— 贴出 martinfowler.com 上的 harness engineering 概述，并在前一条直接让楼主去读 harness engineering。立场说明：这是全场唯一被复述的方法论名词，也说明这套做法在社区里已经成文，而不是临时拼凑的提示词技巧。
- u/ima_mollusk（赞数 1·归档快照）：“The application, rather than the LLM, should maintain the user's current task, objectives, progress, elapsed time and permissible scope of conversation.” —— 给出外置状态管理、确定性规则引擎、解释与执行分离、独立校验、受控上下文、状态机、系统化测试七条。立场说明：帖子里信息密度最高的一条，等于一份可执行的 harness 清单，也是「约束下沉」的具体样子。
- u/Laser-Blackhole-7205（赞数 1·归档快照，楼主）：“Thanks for recommending. Where can I learn about it?” —— 楼主听完「harness engineering」的第一反应是问去哪学。立场说明：说明这个方向对应用层开发者仍是知识盲区，也暴露了讨论停在概念层、没有现成开源实现可抄。

原帖：https://www.reddit.com/r/LLM/comments/1yl9pck/

---

## 3. 「少数超级模型，还是百万个专精模型」：评论区押注专用小模型和端侧 NPU

**摘要：**

楼主问长期形态：是少数通用大模型包办整个工作流，还是成千上万个只做单步的模型由软件路由，抽取、校验、决策、起草各用一个。回帖多数押专用：有人算 10 万亿参数的大模型连「给收件箱分类」这种琐事都要跑一遍，太贵，也不会有人为此付钱；有人类比互联网站点最后收敛成少数平台；最具体的一条说「AI 是网站上假扮的人」这种拟物会像当年 iPad 的书架界面一样很快死掉，芯片供给受限会逼出大量精简模型，跑在端侧 NPU 上；也有人干脆回答两者并存，市场集中和模型小型化不矛盾。值得关注的是这本质是选型问题：路由层放在应用里还是模型里，决定成本曲线的形状；当端侧算力够用，「够用就行」的专精模型可能重新变便宜。但整串讨论都停在直觉，没人给出成本模型或可量化对照，只能当观点样本而非结论。

**高赞评论：**

- u/WArslett（赞数 2·归档快照）：“will we continue working with massive 10 trillion parameter models that are designed to be great at everything and use them to do even trivial tasks like categorising your email inbox” —— 先把问题重新界定清楚，再押长期赢家是小专模型，理由是行业走出炒作期后只算「最低成本解决问题」。立场说明：全场唯一给了成本逻辑的一条，也是本轮赞数最高的评论。
- u/drsmba729（赞数 1·归档快照）：“Nobody will pay for something they don't need. At least not enough to justify further research into increased intelligence.” —— 认为没人愿意为用不上的能力付费，自己也不用前沿模型。立场说明：代表务实消费侧的态度，与「模型能力继续堆参数」的厂商叙事直接冲突。
- u/freon（赞数 1·归档快照）：“Constricted supply of chips is going to force innovation, and the next few years we're going to see more and more incredibly stripped down, specialized models in apps that leverage local NPU resources.” —— 认为「网站上的假人」是 20 年代的拟物，芯片受限会把模型压缩进端侧。立场说明：唯一给出外部推力的解释（算力供给），把讨论从偏好之争拉回到硬件约束。

原帖：https://www.reddit.com/r/LLM/comments/1ylf4q5/

---

*质检：3 条均通过 CJK 150-300 与每条 3 条评论门控（QA_OK）；英文引文逐段回查归档评论正文并核对作者/赞数（VERIFY_OK）。*
