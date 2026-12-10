
# r/LLM 每日速览 · 2026-12-11

抓取说明：Reddit 全端点在本机被网络层封锁（www/old/redlib 全部 http=000），本期改走 arctic-shift 归档 API 取帖子与评论。赞数是归档快照，可能滞后于线上真实分数，文中标 1 的多为入库默认值，不作"高赞"排序依据。r/LLM 昨日（12-10）只有 14 个新帖，其中仅 2 帖达到 3 条以上有效评论，故第 3 条为评论质量更高的补读帖（已注原发日期）。

---

## 1. 单张 B300 把 Qwen4-35B-A3B 跑到 3 万 tok/s，连"加了更慢的 flag"都写出来了

**摘要：** 有人用一天时间在单张 B300 上调 Qwen4-35B-A3B 的 vLLM 推理，1024 并发下聚合输出达到 30,244 tok/s，256 并发 21,672，而同一套基线配置只有 13,916；作者用 144 道固定检查题确认质量没有下降。帖子按尝试顺序列了每一次改动，包括加了反而更慢的那些，例如推测解码用 3 个 draft token 单请求更快、一上负载就落后，改成 1 个 draft 并共享索引后 256 并发涨了 16%。模型本身的结构是 35B 总参数、每 token 只激活 3B，40 层里 30 层是 Gated DeltaNet，用固定大小状态替代不断增长的 KV cache，只有 10 层稀疏注意力保留 KV，单卡可容纳约 3000 万 token。为什么值得关注：这是罕见的把失败项一并公开的推理调优实测，配置可以直接抄；但作者已声明正文与配图由 AI 生成，数字仍需自行复核。

**高赞评论：**

- u/Ariquitaun（赞数 1·归档快照）："Conversely, did you try the newer MTP head? It does increase acceptance rates of MTP 2 and 3." 追问是否试过更新的 MTP 头，指出后者的 draft 接受率更高。立场说明：全场唯一的技术追问，暗指作者可能用了旧版 draft 头，投机解码的收益还没吃满。
- u/bartsimpsonwin（赞数 1·归档快照）："God damn. What are the prefill numbers?" 惊叹之余直接要 prefill 数据。立场说明：抓到了这份报告的空缺——全文只讲 decode 吞吐，没给 prefill 与首 token 延迟，而这两项决定真实服务体验。
- u/Stock_Test2326（赞数 1·归档快照）："I don't think my 48GB M4 Pro can handle these. Am getting 96 TPS" 对照自己的 48GB M4 Pro，实测只有 96 tok/s。立场说明：代表绝大多数个人开发者，说明这类 B300 级别的调优结论离本地硬件还有三个数量级的距离。

**原帖：** https://www.reddit.com/r/LLM/comments/1ygu3ja/

---

## 2. 美国草案法案可能限制开放权重发布，评论区没人谈条款，全在谈"管不住"

**摘要：** 有人贴出一份美国草案法案的 PDF，内容可能限制开放权重模型的公开发布，帖内没有正文只有链接，全部讨论都在评论区。实际反应几乎不涉及条文：分数最高的一条来自非美用户，把当下趋势类比 1930 年代的德国；其次是"无所谓，真禁了公司就把训练搬去中国"的地缘外流论；剩下大量是把权重当盗版资源的冷嘲，说自己照旧去 BT 站下载。没有人引用具体条款，也没有人讨论合规路径、缓冲期或对微调与再分发的影响。为什么值得关注：开放权重能不能合法发布，直接决定本地部署、微调和二次分发的整条链路，这条帖的价值恰恰在于它暴露了社区第一反应是"管不住"而不是"要合规"，也说明目前还没有人真正读到条款细节，后续得看正式文本而不是情绪。

**高赞评论：**

- u/Educational-Yam9745（赞数 6·归档快照）："Gentlemen, Americans - what is happening in your country?" 然后称整个局面让他想起 1930 年代的德国。立场说明：本帖最高分，情绪化但代表非美视角的真实震惊，说明这类立法在国际开源社区里被当成政治信号而非技术监管。
- u/joe9439（赞数 2·归档快照）："It kind of doesn't matter. Companies will move to China if it becomes illegal to do productive things in the US." 认为立法无所谓，真违法了公司会把训练搬走。立场说明：这是评论区最完整的一条论证——把管制问题转换成资本外流问题，也解释了为什么大家不讨论合规。
- u/Pale-Fail-4028（赞数 2·归档快照）："oh no i will just pirate things on torrent sites good luck trump" 调侃照旧去 BT 站下权重。立场说明：最典型的社区反应，把模型权重等同于盗版资源，认为执法在技术上不可行；这类调侃占了回复的多数，也是这条帖技术信号偏低的原因。

**原帖：** https://www.reddit.com/r/LLM/comments/1yhibyx/

---

## 3. 补读（原发 2026-10-19）：意大利法律小模型 legal-it-8b，评论区的价值全在"该用规则的地方别用模型"

**摘要：** 一个欧洲团队把 Mistral 的 Ministral-3-8B（Apache 2.0）微调成意大利法律专用模型 legal-it-8b：用公开立法文本构造约 1.9 万条开卷问答做监督微调，再用程序化奖励做 GRPO，全程跑在 EuroHPC 的 Leonardo 超算上；429 道留出题正确率 89.0%，同检索条件下基座是 80.9%，Q4_K_M 量化后仅 5.2GB，可本地跑。作者自己划了边界：它是为 RAG 设计的，纯聊天里没有法条进上下文就会自信编造条文。评论区的价值在两条反驳而非夸奖：有人实测租约问题漏掉一半前提后，法条引对了但短租解约通知期算错；另一位直接说通知期这种数字应该编译成规则而不是问模型，"缺文本就拒答"也该做成模型之前的确定性检查，而不是训练一个会猜的弃答。为什么值得关注：它把专用小模型、检索、规则三层怎么分工的成本结构摊开了，也点出这类模型最常见的失效方式。

**高赞评论：**

- u/CuriousAdaptation1（赞数 2·归档快照）："it nailed the specific Civil Code articles but got the notice period wrong for a short-term lease when I left out half the relevant stuff from the prompt" 说民法典条文引得很准，但漏掉一半前提后短租解约通知期算错。立场说明：真实用户的第一手失效复现，说明 RAG 依赖不是抽象风险，少给一半材料就直接体现在数字上。
- u/New_Technician_7041（赞数 1·归档快照）："you need the statute compiled to rules. The model explains and cites, the rule gives the number." 主张把法条编译成规则，模型只负责解释与引用。立场说明：这条把问题从"模型不够准"提升到架构分工——可归约为条件与金额的法律条款应该走 OpenFisca 这类规则引擎，并认为"缺条文时拒答"该在模型之前做确定性检查，而不是训练模型学会 abstention。
- u/Antheas（赞数 1·归档快照）："For my reference, how many GPUs of which type and how long did it take to do?" 询问用了多少张什么型号的卡、训练多久。立场说明：复现者最关心的成本问题，而帖子里只写了超算名字没给机时，说明这类"欧洲自研小模型"叙事里最缺的仍是可核对的算力账单。

**原帖：** https://www.reddit.com/r/LLM/comments/1x9d6eo/
