
# r/LLM 今日推送 · 2026-12-07

本轮 Reddit 全端点（www / old.reddit / redlib 公共实例）仍然 `000`，改走 arctic-shift 归档通道取帖与评论。两点先说清楚：

- **赞数是归档快照**：本轮几乎所有帖子与评论的分数都停在 1，个别出现 7 / 5 的小梯度，已逐条标注，不做「高赞排序」结论。
- **今日讨论极薄**：跨 15 天窗口扫了 190 个有评论的帖子、367 条帖子元数据，去重后真正剩下来且达到「3 条以上不同用户评论」的只有 1 帖，因此只有 1 条正片 + 4 条速览线索。

## 1. 问模型要「随机数」它总给你 7：训练分布、mode collapse 与「它根本不是随机数生成器」

**摘要：** 一位用户做了个朴素的对照实验：同一个问题（要一个 1–10 的随机数）分别丢给 ChatGPT 和 Claude，两边给的数字一模一样；隔一天再问 ChatGPT，数字还是没变，于是他怀疑模型内部有张固定答案表。评论区把成因拆成三层：一是训练目标，模型优化的是语言损失，而文本本身有频率，「人类最可能怎么答」比均匀抽样更容易压低 loss，于是人类答随机数时的偏置（最常 7、其次 3）被原样复刻；二是 mode collapse，高概率路径反复收敛到同一输出；三是能力边界——不调用代码里的随机函数时它只是在续写而非抽样，除当前会话外也没有记忆，所以跨会话重复同一组数字并不神秘。它的价值在于把「模型是概率续写器」从口号变成可复现的日常现象：评测、A/B 分流、抽样这类需要真随机的环节必须外接工具，而不是靠提示词。

**真实评论（归档 3 条，赞数为快照）：**

- u/Rbot25（赞数 7·归档快照）："when you ask people to give you a random number, the most likely answer is 7 and then 3, LLMs are trained to replicate people, that includes their biases" 并补了一句 "If you actually ask it to use tools it will generate a random number." 立场说明：把「复刻人类偏置」和「要真随机就得上工具」两件事一次讲透，是这帖最可操作的结论——需要随机性时别靠提示词，直接让它调用函数。
- u/Vxtzq1（赞数 5·归档快照）："Some continuations are more frequent than others on the web, and the model therefore gets a lower language loss by predicting generic text rather than creative text" 立场说明：从训练目标层面解释成因，指出压低 loss 与产出「有创造性、不落俗套」的内容天然冲突，是评论区最完整的技术解释。
- u/2053_Traveler（赞数 1·归档快照）："Language models are not a calculator. And not a computer. And it has no memory, only your chat thread." 立场说明：用「人给随机数也不随机」做类比，同时点出模型只能看到当前上下文——这正好解释了为什么换个会话、换个模型，数字依旧原样复现；分数低但信息量在三人之上。

**原帖：** https://www.reddit.com/r/LLM/comments/1ye7ggz/

---

### 速览（今日 r/LLM 其他值得点开的新帖，归档评论 0–1 条，凑不齐三条真实评论，故不单独立条）

- **Qwen4-35B-A3B 在 M1 Max / 32GB 上跑到 68 tok/s 的完整实测**（5.3 小时前，0 分）：3-bit MLX 量化、oMLX 0.8.5，短提示 65–68 tok/s，96–99k 上下文 prefill 173–176 秒、decode 38–41 tok/s，缓存后首 token 3–17 秒；128k 上下文上限，~150k 直接内存中止；模型占约 18GB，96k 时 wired peak 27GB；作者自评 17 项任务 33/34，与 4-bit 持平，附完整配置和启动参数。https://www.reddit.com/r/LLM/comments/1yegaqq/
- **Qwen4-35B-A3B 发布**（64.3 小时前，2 分）：标题称原生 1M token 上下文、支持图像与视频，但帖文只有外链、归档 0 评论，只能当线索。https://www.reddit.com/r/LLM/comments/1ychofz/
- **单例医疗 RAG 对照：给证据比多思考更划算**（163.7 小时前，15 分）：本地 MLX LingSante-3.1-flash 在同一病例上，无检索无思考 68.3%，只思考 71.7% / 430 秒，给证据不思考 81.7% / 141 秒，而「证据+思考」直接耗完 8192 token 没给出答案；作者自己标注仅单例、rubric 主观、不是临床基准。https://www.reddit.com/r/LLM/comments/1y8xtyd/
- **MiniMind v3：64M 参数从零训 2 小时**（20.9 小时前，7 分）：GitHub 项目帖，唯一评论认同「sub-100M 参数练手」是理解小模型行为的好路子，适合当本地推理/训练入门素材。https://www.reddit.com/r/LLM/comments/1ydyqjq/
