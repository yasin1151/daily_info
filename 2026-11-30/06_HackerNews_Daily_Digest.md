
HackerNews 今日精选（2026-11-29，20 条新帖筛出 10 条）

---

### 1. 为什么我卖不了 1 欧元的邮箱
**575 分 / 282 评论** · https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/ ｜讨论：https://news.ycombinator.com/item?id=50690685

**摘要**：Magic Pages 创始人 Jannis 为客户做了一个 €1/月的自有域名邮箱：基于开源 Stalwart，跑在 Hetzner，mail-tester 评分 10/10，本已准备上线。结果发现欧盟 NIS2 把"公开电子通信服务"（明确包含邮箱）列为"无论规模大小"都要遵守的重要实体，奥地利 NISG 2026 同步落地。单是写文档、做风险评估、24 小时事件上报，他说一天能搞完，也认了。真正卡死的是第 26 条：电信类服务按"提供服务所在国"管辖，他有 25 个欧盟国家的客户，意味着要在 25 个国家级门户分别注册、分别报事件、每新增一个 IP 段更新 25 次。卖第一个 €1 邮箱，整个公司（包括 Ghost 托管业务）就进入 NIS2 管辖。

**评论区**：andix 认为这个判断大体成立，"邮件基础设施本来就不该是副业，客户需要信任和监管"；9x39 点出监管的另一面——"你更愿意强制 3 家大公司还是 3000 家小公司配合监控？国家省事，大公司也少些创业竞争"；internet2000 只留一句"Just host in the US..."；afh1 吐槽"不用点开就知道是欧盟官僚主义"。

**为什么值得关注**：这是欧盟"数字主权"口号与小创业者现实之间最具体的一次碰撞。做欧洲 SaaS、托管、邮件类产品的人，可以直接拿它当可行性判断。

---

### 2. Google Antigravity：用自定义 agent 跑，配额按 4 倍扣
**570 分 / 291 评论** · https://github.com/google-antigravity/antigravity-cli/issues/1890 ｜讨论：https://news.ycombinator.com/item?id=50686688

**摘要**：Issue #1890 用最小复现证明，1.5.17 版起 `agy acp --agent <custom-agent>` 每 token 消耗正好 4.00 倍的 Gemini 周配额和 5 小时配额；默认 agent 完全不变；release notes 一个字没提。提交者甚至用 Cloud Monitoring 里的 agentic_wtu 计数器逐分钟对账，反推出实际单价。更关键的是 Google 维护者在 thread 里的回复：这不是回归，是有意为之——自定义 agent（含 plugin agent 及其子 agent）按 custom-agent 请求计费，费率高于默认 agent。

**评论区**：saagarjha 说受够了这套混乱矩阵，"有些请求是补贴价，稍微换个方式就不合格，还每两周静默改一次"；athrowaway3z 更直接："Google 好不容易有个能打的 agent，却选择从'恶化阶梯'的半山腰起步"；discobot2 则指出"那个 thread 里每条评论都像 Claude 写的，太诡异了"。

**为什么值得关注**：agent 工具开始按"谁在调用"而不是 token 数计费，成本模型会被彻底打乱。用 ACP 做自动化流水线的人，账单价差是 4 倍。

---

### 3. MIT 密码学 workshop 的 panel 标题从"理解 Anthropic 的结果"改成了"讨论"
**171 分 / 84 评论** · https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3 ｜讨论：https://news.ycombinator.com/item?id=50692564

**摘要**：有人翻出一条 commit：MIT 密码学 workshop 议程里 12:00–12:30 的 panel 原本叫 "Understanding the Anthropic results"，被改成中性的 "Discussion"。同一场还有 Dan Boneh 讲"格的量子算法"、Aayush Jain 讲"AI 用于编码密码分析"。背景是这几天 CIRG（cirg.org）突然上线、Scott Aaronson 博文和 Vinod Vaikuntanathan 推文引发"Anthropic 在理论密码分析上有重大突破"的传闻；Aaronson 随后澄清那是玩笑被断章取义，Vinod 的原意更接近"应该用 Claude 去压力测试密码学"。

**评论区**：fractorial 留下一句"20 分、0 评论，沉默震耳欲聋"；a_tartaruga 分析说会议聚焦格密码，说明担忧集中在格分析进展，比"所有公钥都被破"的猜测乐观得多；Rodmine 只有四个字："闻起来像 Theranos。"

**为什么值得关注**：这是"AI 能否做出数学突破"叙事最接近现场的一份证据，也提醒一件事——议程改名不等于有结果。

---

### 4. TrojanMaxxing：用权重空间编程一发打出 VLM 后门
**177 分 / 65 评论** · https://arxiv.org/abs/2611.27425 ｜讨论：https://news.ycombinator.com/item?id=50689903

**摘要**：论文让 Claude Opus 5.5 和 Mythos 5.2 agent 直接阅读、理解并编辑视觉语言模型的权重，不用梯度、不用训练，一次完成植入后门，并协同设计一个肉眼几乎不可见的视觉触发器。内容审核任务攻击成功率 93%–100%，OCR 78%–100%，同时干净样本准确率不下降。作者的原话是：无训练植入后门已经可行，"只要让 agent 去做"。

**评论区**：rvz 翻旧账："不久前 HN 还在庆祝某个直接改权重的项目是好主意，现在你得假设 HuggingFace 上的模型可能被权重空间后门污染了"；giancarlostoro 认为"只要文件能序列化/反序列化，LLM 早晚能逆向出整个结构"；Betelbuddy 的结论更狠："护栏永远不会够，你需要制药业那种端到端审计认证的生产线。"

**为什么值得关注**：开源权重供应链多了一个不需要数据投毒的攻击面，"模型可审计"这个假设被正面挑战。

---

### 5. 想让 failover 靠谱，就经常用它
**240 分 / 64 评论** · https://bencane.com/posts/2026-11-25-failover-often/ ｜讨论：https://news.ycombinator.com/item?id=50689816

**摘要**：备份只有恢复过才算备份，failover 同理。作者拆了两个幻觉：warm standby 闲置几个月后，数据库连接变陈旧、防火墙规则被改、凭据过期，health check 因为不走真实依赖根本看不出来；active-active 也不是银弹——平时流量分摊看着很稳，真挂一个环境，剩下的要扛全量，三环境降到二再降到一的场景经常没验证过。他的建议很具体：把 failover 塞进日常发布，切走流量、部署验证、再切回来，用久了团队自然会自动化，也顺带逼你想清楚数据一致性、在途请求和切换时长。唯一提醒：计划内切换不等于验证了自动故障检测。

**评论区**：stackskipton 说公司不测是因为不想测，"测试导致宕机会算在工程团队头上，而且多数公司实际并不需要它们宣称的可用性"；trollbridge 现在直接对集群做滚动重启，"信得过 HA 之后，下线、干活、再上线，顺便验证带外管理能不能把机器叫回来"；UltraSane 的标准是"至少每半年切一次，越频繁越好"。

**为什么值得关注**：低成本、可立刻落地的 SRE 实践，也是多活/容灾架构的现成检查清单。

---

### 6. 从二进制里重建 Borland DOS 编译器
**188 分 / 75 评论** · https://github.com/abedegno/borland-reborn ｜讨论：https://news.ycombinator.com/item?id=50687448

**摘要**：borland-reborn 把 Borland C++ 2.0（1991）的 22 个可执行文件——BCC.EXE、CPP、TLINK、TASM、TLIB、MAKE 以及保护模式工具——恢复成 C 和汇编源码，用原版 Borland 工具链编译后能逐字节重建原二进制。298 个源文件，每个函数逐字节比对，重定位和符号名全部校验；之后还做了可读性整理：真实函数名、具名结构体字段、逐文件注释。仓库不含原版程序，需自备。另有一个 modding build，用 1836 次编译对比验证"改了还能对"。

**评论区**：Waraqa 提醒标题里的"rebuilt"其实是 AI 辅助的逆向重构；humblefly 直接问"除了怀旧，用例是什么"；noahbp 说这对自己反编译用这些编译器产出的老二进制很有用，他正在做 MSVC 的类似工作。

**为什么值得关注**：AI 辅助逆向工程的一个标志性样本，同时是软件保存、编译器考古和教学素材。

---

### 7. 近 20 亿条凭据躺在一个可公开访问的数据库里
**165 分 / 77 评论** · https://www.expressvpn.com/research/2billion-credentials-exposed ｜讨论：https://news.ycombinator.com/item?id=50690043

**摘要**：ExpressVPN 研究团队称发现一个公开可访问的数据库，内含近 20 亿条凭据。原文站点在当前网络下不可达，以下判断来自 HN 讨论而非我读到的正文：有评论确认这不是彩虹表式的弱密码字典，而是信息窃取恶意软件抓到的明文密码；也有人泼冷水，说这类"XX 亿泄露"多半是旧泄露重新打包、加几千条来自冷门不安全论坛的新数据，由 VPN 厂商发布本身就带营销目的。有人问这批数据能否进 HIBP。

**评论区**：joshuat："几乎总是旧泄露重新包装，加上几千条新的，作为 ExpressVPN 的营销推手，我觉得又是同一套"；willmadden："我以为是 p4ssw0rd 那种表，结果是恶意软件偷来的明文，够脏"；mrweasel 自嘲"说不定里面有我那个找不回来的旧邮箱密码"。

**为什么值得关注**：信息窃取者生态仍在规模化，撞库素材越来越"真"；同时也是一堂来源甄别课——"XX 亿条泄露"先看是谁发的、数据从哪来。

---

### 8. 所以你想造一门主流的可形式化验证语言
**88 分 / 58 评论** · https://danilafe.com/blog/verifiable_language/ ｜讨论：https://news.ycombinator.com/item?id=50687017

**摘要**：Daniel Fedorin 写给"想造主流可验证语言"的人的路线图，不推销设计，只列开放问题。先选逻辑地基：时序逻辑（TLA/Alloy）、分离逻辑（Iris/Software Foundations）、高阶依值类型（Lean/Agda）。然后是无法回避的 specification gap——规格本身可能写错。再是 object language 与 meta language 的关系。最后是他认为最被低估的一点：软件永远在变，证明的维护成本才是形式化验证进不了主流的真正原因。

**评论区**：nylonstrung 认为根本不需要新语言，"Lean 已经是最强的 FP，元编程和 DSL 能力除 Racket 外无人能敌，引理库的网络效应无法逾越，缺的是库和框架"；blacksqr 反问："Eiffel 和 SPARK 几十年前就可证明、也好学，为什么没进主流？LLM 把现有代码全洗一遍都没能让人重新思考开发方式"；smj-edison 给出一个漂亮的区别：编程是逐步往上搭，数学要同时前后看，证程序等于对所有输入输出同时做正反向证明。

**为什么值得关注**：AI 把"形式化验证"重新推回主流讨论，这篇是目前最清醒的一张地图。

---

### 9. 机器人学习的终结与最后的研究议程
**17 分 / 9 评论** · https://vedder.io/misc/end_of_robot_learning.html ｜讨论：https://news.ycombinator.com/item?id=50692592

**摘要**：长文论证机器人学习会重走 LLM 的 Bitter Lesson：大规模模仿学习预训练 + 仿真中 RL 后训练。当下机器人领域是"science rich, data poor"——没有互联网这种"化石燃料"，各实验室在数据瓶颈下硬堆 IL 预训练加 DAgger 后训练，但作者判断这条路和当年 LLM 一样走不到通用可靠。最后一个研究议程是让 RL 真正进入训练栈：real → traditional sim → real。他预测几年内会出现商品化的高质量机器人模型，并带来制造业、养老护理、L4 驾驶的连锁变化。

**评论区**：AndrewKemendo 认同文章对现状的梳理，补充说 Unitree、Boston Dynamics 过去十年已全面转向 sim-to-real 策略；sashank_1509 以业内人士身份唱反调："自动驾驶有几十亿小时标注数据都还在挣扎，人形机器人连五指灵巧操作的演示数据都不知道怎么采"；lukeinator42 转述 Sutton 在 Robot Kindergarten 项目的观点：sim2real 是死路，机器人必须靠真实世界的持续学习。

**为什么值得关注**：具身智能最有分歧的路线之争，投融资和技术选型都绕不开。

---

### 10. 可移植的 SCTP 用户态协议栈 usrsctp
**33 分 / 25 评论** · https://github.com/sctplab/usrsctp ｜讨论：https://news.ycombinator.com/item?id=50689083

**摘要**：usrsctp 是 SCTP 的用户态实现，WebRTC data channel 的底层之一，也支持把 SCTP 跑在 UDP 上。HN 讨论比项目本身更有信息量：中间盒僵化（防火墙、NAT、负载均衡、DPI）基本判了 SCTP 在公网的死刑；这个库对新 spec 的跟进偏旧，评论更推荐 Pion 的 Go 实现或 Rust 的 dcsctp；有人提到 IPv6 加云上 Kubernetes CNI 依然不友好，但 LLM 相关传输或许有新机会。

**评论区**：throw0101d 一句"middlebox ossification 已经把它钉死了"；valorzard 说"这库有点过时，Go 用 pion/sctp，Rust 用 dcsctp"；Sean-Der 倒是很温情："我对 SCTP 有巨大好感，能跑在 UDP 上是个聪明到可爱的 hack。"

**为什么值得关注**：WebRTC 数据通道的底层选型参考，也是"协议再好也打不过中间盒"的经典案例。

---

已标记 20 篇为已读。
