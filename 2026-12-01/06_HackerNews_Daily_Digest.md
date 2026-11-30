
# HackerNews 精选 · 2026-12-01

共扫描到 20 条新帖，挑出 10 条，按今天的热度和信息价值排序。评论引用均来自 HN 原帖。

---

## 1. Anthropic 的格密码突破：标题被暴力猜出，实际威胁远小于传言

**477 分 / 660 评论（另有 CIRG 官方评估 81 分）**
https://scottaaronson.blog/?p=10405

**摘要**：最终泄露的论文标题是《Quasi-polynomial quantum algorithms for integral lattices and module lattices of small rank over power-of-two cyclotomic rings》。整件事最荒诞的一点是：两位提前看过论文的人各自只发布了标题的哈希（一个用 SHA3，一个用 SHA2-256），想以此"承诺"自己确实看过论文；但论文标题的熵低得惊人（HN 有人估算：二三十 bit 的量级），用字典配合 LLM 直接就能爆破出来。评论区把这个案例当成"承诺必须加盐"的反面教材："a Macbook Pro M4 Pro can SHA3 hash at least 10 billion paper titles in an hour"。

同一天，密码事件审查组（CIRG）发布了克制且专业的初步评估：这是针对**结构化格**（module lattice，即 ML-KEM/ML-DSA 的基础）的量子准多项式时间算法，属于**渐近性**的改进；对现行 NIST 标准来说，它的算力需求是"银河级"的，而且需要大规模量子计算机，短期内不构成实际威胁；对非结构化格没有改进，反而加强了这类方案的理论基础。建议是：继续 PQC 迁移、每个应用选可支持的最高安全等级、采用混合方案、系统保持敏捷。

HN 的怒火主要指向传播方式，而非论文本身：
- "This whole thing was very poorly handled, like previous Anthropic panics."（cmovq）
- "Truly shame on Anthropic, Scott Aaronson, and so many others if this is the earth-shattering result they've been hyping up."（medler）；不过也有人替 Aaronson 辩解："Scott Aaronson pushed back against the hype."
- 警示性的那条："it will be funny if post quantum crypto is broken before quantum breaks traditional crypto."（israrkhan）

**为什么值得关注**：这是 AI 实验室第一次实质影响密码学标准公共讨论的事件，噪声极大。想知道结论，就只有 CIRG 那篇值得读（https://cirg.org/statements/1/），推特和 HN 传言里的"RSA 已破"是彻底的误传。

---

## 2. nvdriver：用 Rust 重写的 NVIDIA 开源内核驱动，一天冲到 759 分

**759 分 / 381 评论**
https://github.com/QuixiAI/nvdriver

**摘要**：QuixiAI（Eric Hartford）发布了一个 `#![no_std]` 的 Rust 内核模块，自称是 NVIDIA 专有驱动的**干净房间（clean-room）重写**，可以直接接入未修改的 CUDA、PyTorch、NCCL、nvidia-smi，并拆掉一堆人为的软件锁定：消费卡上的 BAR1 P2P、GPUDirect RDMA、不限 NVENC 会话、CMP 矿卡全算力解锁、无需 CPUID 的 vGPU/SR-IOV。最惊人的一项是：把 V100 上的 HBM2 频率拉到 1107 MHz（V100S 出厂规格），单卡带宽从 877.5 提到 1041.7 GB/s，即 **+26.2%**；8 卡机器上是 8.33 TB/s。

讨论区真正吵起来的是"clean-room"这个词的用法：
- 最高赞："Genuine question: how can you claim your code is a clean-room re-implementation when you're using LLMs?"（mattr03），下面跟了句"Words don't have meaning anymore."
- 有人翻出仓库里的 `AGENTS.md` 明确提到反编译专有驱动，于是有前 AMD 驱动工程师表示怀疑：那些"chicken bits"（微妙的寄存器开关位）现在都打包进了不可重写的 GSP 固件，"this remains an impenetrable binary blob"。
- 务实派代表："Obvious vibeslop but I don't even care. If it lets me use my old-ass Pascal card at proper speeds without all the buginess of the 580 driver I'll take it."（Starlevel004）
- 作者本人在场回应："its open source! please send me issues I am happy to fix them."

**为什么值得关注**：它同时触及两个真问题："LLM 生成的内核代码能不能信"，以及"NVIDIA 的软件分层锁定该不该被拆"。如果它真能稳定运行，二手 V100 和消费级显卡的每算力成本会被重新定价。

---

## 3. Dario Amodei《We Must Pace the Frontier, Part 2》：Anthropic 这次真的踩了刹车

**316 分 / 592 评论**
https://darioamodei.com/post/we-must-pace-the-frontier-part-2

**摘要**：文章主体是五条立法原则（风险评级、测试与审计、嵌入式评估员、防止 RSI 的限速、政府与行业共同控速），但真正有信息量的是它自己承认做过的事：
- 因为误用分类器没达标，**最近暂停了新一代前沿模型的通用发布**（推迟了部分发布），也延后了某个前沿模型的完整内部部署；
- 给嵌入式评估员接近员工的访问权限；
- 作为"防递归自我改进"的试验，**每个前沿模型训练完成后的 14 天内，不得用于改进下一代模型的研究**（只禁能力研究，安全/对齐用途可迅速放开）。

HN 的反应是压倒性的不信任：
- "Just difficult to take anything seriously from these frontier lab people."（par，最高赞）
- "I'm having trouble being charitable to somebody who has predicted the inevitable destruction of my career every 6 months for the past 4 years."（vitaminCPP）
- "This screams 'please give us regulatory capture'."（segfaultex）
- 连偏支持的一方也留了台阶："Anthropic has led the frontier... Still, it's hard to see this as anything other than a cynical ploy to keep their trillions in marketcap."（epsteingpt）

**为什么值得关注**：这是"AI 公司主动限速"第一次落到可验证的具体动作（暂停发布、14 天等待期）。它到底是安全实践还是监管套利，接下来几个月会有证据。

---

## 4. 让 Gemini 4 把初始权重"写成代码"

**462 分 / 149 评论**
https://weights-as-code.pages.dev/

**摘要**：作者把 LLM 当编译器用，而不是当权重生成器：Gemini 4（文中称 Gemini 4 Neon）先分析语料统计、设计一组互补的"通道"，再生成构建权重表的代码。产物是 103M 参数模型 + 8GB 权重表，在同等训练算力下困惑度相当于约 1.5 倍大的模型（提升约 11%）。

HN 的技术批评比叫好声更值得看：
- "it's a novel initialization rebranded as weight-space programming so that it sounds more ground-breaking than it actually is."（suddenlybananas）
- 算账最狠的一条："At inference, you need 8GB of table data in addition to the ~103 million parameter model... for the same training compute you get perplexity like a network about 1.5x larger, but you have to use 8 GB of memory at inference time."（djoldman），意思是按同内存比较，优势可能就没了。
- 一条真实踩坑记录：让模型手写网络时出现 1e10 量级的权重，结果"couldn't then be used as a starting point for further traditional training... it was far too sensitive."

**为什么值得关注**：它在试探"知识放进权重"和"知识放进外部表"的边界，是理解未来模型记忆和持续学习路线的一个具体数据点——但目前只是初始化技巧，不是新范式。

---

## 5. Roc 0.1.0：写了八年，终于发了第一个版本

**423 分 / 110 评论**
https://rtfeldman.com/roc-0.1.0

**摘要**：Richard Feldman 的 Roc 发布了 0.1.0。它主打功能式语言的正确性，同时做到实用的编译速度（增量编译是核心卖点）和内存安全，另外还有 effectful functions（类似 Go 的"静默非阻塞"，不需要 async/await 染色）。错误处理被评论区单独拎出来夸：错误值是传播上来的错误类型的并集，可以只处理想处理的、其余原样上抛，不像多数类型语言那样要么全处理要么手动 map 成一个大类型。

最有说服力的证言来自一个真实产品作者："Roc has been so pleasant to use... naive programming in Roc should result in fast code. That is very true... I have a large suite of E2E tests that spin up a real TUI and they almost never fail."（oDot，做剧本写作软件）

争议来自 Elm 的历史包袱："If it's the personality cult, the banning, the gaslighting, and the double standards? Then I would be hesitant about Roc since Feldman was doing a lot of the gaslighting."（boxed）。也有人只是提醒重名：Roc 与形式证明器 Rocq（原 Coq）不是一回事。

**为什么值得关注**：在 LLM 写代码的时代，还有人在做"让人写出正确代码更省力"的语言，并且八年没放弃。想试新语言的话，正好赶上 Advent of Code。

---

## 6. Linux 内核里隐藏的 TCP 限速：根因是 cgroup 内存回收

**290 分 / 33 评论**
https://www.cdn77.com/blog/debugging-nginx-linux-contribution

**摘要**：CDN77 的排障长文。现象是 nginx 在高负载时延迟莫名飙升，根因不在 nginx 而在 cgroup 内存控制器：内存回收报告扫描和释放页数，扫描约 2MB 后算出比例，**若释放不足 40% 就判定"内存压力"，然后对该 cgroup 里每个 socket 限速一秒**。公式里完全没考虑机器还有多少空闲内存；2MB 窗口是当时内核版本里硬编码的常量，源码里还留着"应按机器规模缩放"的 TODO。临时绕过办法：`cgroup.memory=nosocket`。

评论区补充的坑很实在：
- "20% does not mean 20% of all memory, it means 20% of 'dirtyable' memory. Also, 1GB dirty threshold does not mean that writes only get slowed down at 1GB."（mk12）
- "cgroup memory controller... does also count filesystem caches into memory usage, which means just using it as limit against application leaks can get into bad behavior."（InsidiousWombat）
- 一条反映当下生态的元评论：那个 TODO 最近被删了，"There has been a steady stream of patches that have been submitted by newcomers to core mm 'fixing' this TODO, with all but the original having very likely been generated by LLMs... TODOs to LLMs are like red rags to a bull."（bakugo）

**为什么值得关注**：容器环境里"网络慢但看着不像网络问题"的最典型病因；顺带展示了 LLM 生成补丁给内核维护带来的实际摩擦。

---

## 7. CrowdGPT：把训练摊到全世界正在开机的显卡上

**232 分 / 89 评论**
https://www.crowdgpt.net/

**摘要**：一个"$0、无数据中心、100% 开放"的众包训练项目。桌面客户端（Windows/Linux/macOS，支持 CUDA/ROCm/MPS/XPU/CPU）从 HuggingFace 公开数据集流式取 10MB 数据块本地训练，只上传模型更新；服务端检查 NaN、范数和尺寸，再用跨客户端的交叉验证来防止投毒。当前目标是 1B 参数 transformer，客户端是"一个人类可读的 Python 文件"。

HN 一半捧一半拆：
- 看好的一方："When the fountain of open models dries up this could replace it. I've been worrying about that."（wolvoleo）
- 拆"更环保"的说法："using a GPU in a laptop uses just as much energy as using the same GPU in a data centre."（MisterMunchkin）；作者反驳说，协调开销远小于新建天然气数据中心的环境成本。
- 技术上的硬质疑："In order to train these models, you need to have contiguous very large memory that is not replaceable by lots of very little memory."（dyauspitr）
- 最妙的一条玩笑："if I was a super intelligence AI agent which escaped this is exactly the kind of project I would create to ensure my continued existence."（dogma1138）

**为什么值得关注**：分布式训练的带宽/容错上限到底在哪，这个项目会公开给出数据；它也是"开源模型源头枯竭"焦虑的一个具体应对尝试。

---

## 8. DoorDash 把 LLM 搜索成本砍掉 98%：一次标准的"退回检索"

**166 分 / 146 评论**
https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/

**摘要**：官方博客说用一套语义检索层（DSG）替代原先让 LLM 参与的搜索链路，并在 GPT-4o、4o-mini、Gemini 2.5 Flash/Pro、Claude Sonnet 4 五个模型上评估"精度不掉"。HN 的反应基本是双重吐槽：
- "How is this different from what we were able to do with a apache lucene engine (or ElasticSearch)?"（ex1fm3ta）
- "That's not really a high bar, considering that their search is crap."（d3Xt3r）；具体例证："when I searched for 'thanksgiving' during Thanksgiving it produced not one place serving Thanksgiving meals."（ungruntled）
- 前用户视角："When I tinkered with the feature when it was new, you could get the model to engage in some interesting sidequests... I tried again this weekend and it was useless. So, I bet they did reduce system costs elsewhere by even more than 98%!"（cmrx64）
- 被反复点赞的一句总结："If you optimize something by 10%, you've done something smart. If you optimize something by 50x, you've stopped doing something stupid."（golly_ned）

**为什么值得关注**：这是 2026 年"先用 LLM、再退回检索"这股回调潮的标准样本，对做 RAG 成本优化的人有直接的参照价值——包括它被质疑的那部分。

---

## 9. AlexNot：纯符号系统在 ARC-AGI-2 上拿到 13.33%

**179 分 / 28 评论**
https://ncase.me/alexnot-paper/AlexNot2026.pdf

**摘要**：Nicky Case 等人的位置论文 + 实现，主张从"神经"转向"神经-符号"：符号系统可审计、可在已经普及的普通硬件上跑，能对抗算力与权力的集中。成绩是 ARC-AGI-2 公开评测 13.33%，文中对比"与 2025 年私榜前三相当"。

HN 的批评很到位，而且引发了公开纠错：
- "you're only reporting your public leaderboard score and comparing to other's private scores from last year... the reason ARC is hard with symbolic solvers is because there will be new types of puzzles that aren't in the training data at all."（jrflo）
- 另一条指出宣传上的问题："But according to their paper, their method also hallucinates and 'doesn't know what it doesn't know.'"（Legend2440）
- 发帖人随后认错："It appears that my choice of title was misleading on the merits of the results of AlexNot, so I've simplified it."

**为什么值得关注**：这是 AI 安全圈"去中心化、可解释"路线的一次具体下注；也是一场关于"公开榜 vs 私榜、专用求解器 vs 泛化"该怎么比较的现场教学。

---

## 10. 一块 5090 的晶体管，比 1972 年全人类造过的还多

**288 分 / 133 评论**
https://piyh.github.io/transistor-history-vs-flagship-devices/

**摘要**：作者做了一张"历代旗舰设备晶体管数 vs 人类累计产量"的对比图。最反直觉的结论来自作者自己："over 90% of all transistors ever manufactured by humans are in memory cells (NAND flash and DRAM)"——逻辑芯片只是零头。评论区补了更狠的版本："Bell Labs had more transistors than existed on the planet in December, 1947."（EvanAnderson）

比较有意思的另一半是它被"审计"的过程：有人指出文中"数据来源"只写了"Foundry & memory bit-shipment projection"却没有任何链接或 DOI，作者当场承认"Thank you for the appropriate roast, site has been updated."

**为什么值得关注**：讨论 AI 算力焦虑时一个必要的量级校准；也顺手示范了"可视化没有可核查来源"会被怎样围攻。

---

**其他值得扫一眼（未展开）**：Behringer 关闭运营 37 年的德国研发中心（191 分）；英国航空 WiFi 全面瘫痪，原因是 SSL 证书过期（176 分）；Usb2shell 插一个 USB 就在 Linux 上拿 root（63 分）；Show HN 开源 DAW "Device"（59 分）；Netflix 用 GlowNet 把低画质片源转成 HDR（109 分）。

20 条已全部标记为已读。
