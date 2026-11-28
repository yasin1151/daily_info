
r/LLM 今日速递（2026-11-29）

Reddit 主站与 redlib 实例在本机仍不可达，以下内容来自归档快照，评论赞数为抓取时的快照值，可能滞后于实时票数。

## 1. 少想一点真的更聪明吗：Meta 与 UkisAI 的推理压缩路线被拆开看

21 小时前 · 3 条评论

**摘要：** 有用户把 Meta 关于推理模型「过度思考」的论文和 UkisAI Swift 的技术报告放在一起对比，指出两者其实混了两种失败模式：过度思考是模型已经算对却反复自我怀疑、最终把答案改错；循环则是一直重复同一段推理直到把 token 烧完。Meta 的做法是在解码阶段对「wait」「but」这类犹豫词加惩罚，Swift 则自建 token 列表并用 LoRA 把这种行为写进权重，结果是思考 token 少了 24% 到 51%，但 AIME 从 98.7 掉到 94.0，Swift 1.5 靠 GSPO 强化学习和蒸馏只追回到 96.0。发帖人真正的问题是：token 变少能不能等同于「推理变好」？他建议用贪心解码或更低温度复测，因为循环通常在低温下最严重。对做推理部署的团队来说，这提醒压缩思考长度的收益必须和准确率一起算账，不要把「输出更短」当成能力提升。

**高赞评论：**

- u/TheSecondaryHandling（赞数 1·归档快照）：「Shorter chains look nice on paper but a 4.7 point drop on AIME is a pretty steep price for token savings」——省 token 的账不能只看纸面，AIME 掉 4.7 分对本来已经很强的基座模型来说是硬代价。立场说明：这是全场最直接的成本与能力换算，适合当作压缩思考长度前的红线参考。
- u/awizemann（赞数 1·归档快照）：他做了跨模型工具调用测试，结论是「the larger models with any thinking underperformed the smaller models with low thinking every time」；小模型低思考档多次拿到 97-100% 工具准确率，DeepSeek flash 每次都命中，而大模型会「second-guessed their first correct tool choice」，先把对的工具否掉、绕一圈再选错。立场说明：这是帖内唯一的一手实验，说明推理档位不是越高越好。
- u/ea_man（赞数 1·归档快照）：「evaluate the reasoning of your old harness sessions in order to discover pathological behaviors」，建议用另一个模型回看历史会话的推理轨迹找出病态模式，再用 APPEND.md 或 LoRA 去纠。立场说明：给的是可落地的诊断路径，而不是继续加 prompt。

原帖：https://www.reddit.com/r/LLM/comments/1y7a0zi/

## 2. 100 美元的 Sakana 订阅：两个 prompt 烧完 5 小时限额

35 小时前 · 3 条评论

**摘要：** 一位用户花 100 美元订阅 Sakana AI，主要拿来做分段式的编码任务，结果体验很差：5 小时限额「大约两个 prompt 就烧完」，上面还叠着周限额；编码输出比 Claude Pro 和 Max 慢十倍到二十倍（他自己承认是主观感受、没做系统 benchmark），返工更多，折算下来每个可用结果的成本高好几倍；同样的 20 美元档，ChatGPT 和 Claude 的功能与额度都明显更多。他向客服申请退款被拒，于是发帖问是不是自己踩到了个例。评论区的反驳值得看：有人指出 Sakana 做的是另一门生意，价格对标大厂 API 而不是补贴型订阅，深度和文风更好但确实不适合写代码，问题在于产品没把「别拿来写代码」讲清楚。这条对评估订阅性价比的人有直接参考价值：限额口径、退款政策和适用场景都该在付钱前确认。

**高赞评论：**

- u/jonahbenton（赞数 2·归档快照）：「Sakana is in a different business」，他长期用 fugu、marlin 做研究和分析类工作，价格「equivalent to API pricing from the big labs」，比补贴订阅贵，但深度和语言质感明显好于 Anthropic 和 OpenAI，读报告不会被 Claude 腔折磨，慢是因为背后跑的是 agentic workflow。立场说明：这是帖内唯一的一手长期使用反馈，把「贵」翻译成了「定位不同」。
- u/theapostaat（楼主，赞数 1·归档快照）：他说自己其实很受 Sakana 论文启发，问题是厂商没有明说「don’t use it for coding」，「if they expect some other use cases - perfect, but it should be spoken directly」。立场说明：楼主把矛头从能力转向信息披露，这是订阅纠纷里更常见也更可解的部分。
- u/jonahbenton（回复，赞数 2·归档快照）：「they were not at all set up to do, so it has just been bolted on」，他认为市场被编码 harness 的价格锚住，Sakana 被迫上一个自己并不擅长的产品形态，真正优势在 RSI as a service。立场说明：这条解释了「论文很强、产品却难用」的落差从哪来。

原帖：https://www.reddit.com/r/LLM/comments/1y6r3nf/

## 3. 「load bearing assumption」这句 AI 腔到底从哪学来的

9 小时前 · 3 条评论

**摘要：** 有用户注意到 Claude 反复使用「load bearing assumption」这类说法，而他确信没人日常这么讲，于是发问：这些在训练语料里几乎不存在的口头禅是从哪来的？评论区给了三条线索：一是实验室会把模型训练成特定语域（register），而这个语域里的文本天然爱用这类短语；二是后训练阶段的强化学习会放大某些表达，且预训练问答数据可能外包给使用地方英语方言的团队；三是最具体的考据——这个词出自 Assumption-Based Planning 一书，先在企业咨询和 PMI 体系里流行，再于大企业内部层层扩散、最后溢出到公开文本，模型只是把它放大了。讨论的价值不在猎奇，而在提醒做提示工程和文风控制的人：模型的「AI 味」往往是训练数据里真实存在的小圈子用语被过采样，定位来源比反复下禁令更有效。

**高赞评论：**

- u/InterstitialLove（赞数 1·归档快照）：「We train them to speak in a specific register」，他指出很少有人自称 Claude，是训练把模型推向某个语域，而这个语域里的文本本来就会说这类话。立场说明：把口头禅归因到语域而不是模型「人格」，是更可操作的解释。
- u/julkopki（赞数 1·归档快照）：「databases of pre-training Q&A, creation of which reportedly got outsourced」，他认为后训练强化学习和外包的预训练问答数据共同塑造了这种口音。立场说明：指向数据供应链，解释了同类表达为何跨模型反复出现。
- u/9Blu（赞数 1·归档快照）：「It comes from the book Assumption-Based Planning and was used in consulting and corporate speak well before AI」，他说自己当 IT 顾问时就多次听到，这类短语在大企业内部层层下传再外溢，模型只是过度放大了。立场说明：这是全场唯一有出处的一手考据，直接否掉「模型自创词」的假设。

原帖：https://www.reddit.com/r/LLM/comments/1y7mop4/

本轮 r/LLM 新帖评论极薄：166 个未推候选里只有 3 个帖子达到「3 条实质评论」，其余热门帖（GLM-5.4 编码、Step 5 预览、Context marker、Sakana 之外的硬件帖）评论要么全是调侃，要么不满 3 条，按要求未凑数。
