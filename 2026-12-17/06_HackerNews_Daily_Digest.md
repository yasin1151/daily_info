
# HackerNews 今日精选 10 条（2026-12-17）

抓取 20 条新帖，按热度与方向（AI、开发工具、系统工程、编程语言、基础设施）筛出以下 10 条。

---

### 1. Gemini Titanium：谷歌的“前沿网络安全模型”，只给受邀伙伴
**摘要**：谷歌发布 Gemini Titanium，定位用于防御的网络安全模型，官方宣称发现 100+ 个零日漏洞、在 ExploitBench PLUS 上得分 63.5%。但它不公开，仅通过 Fairwind 计划的 Beacon 层级向经过额外审查的“受信任伙伴”开放。同一天谷歌还发布 Gemini Live 1 和 Duplex 1，评论区普遍质疑“预发布会 = 拿不到的宣传”。
**评论原声**：`zf00002`“Give me a homelab version.”；`liquidise`“我很想为谷歌模型兴奋但做不到，管理谷歌的审批流程本身就是一种地狱”；`unitedfirmware`“这正说明开放模型是必需的——我们要有自我防御的手段”；`dmurfet70` 担心零日被发现得比补丁铺开快得多。
**为什么值得关注**：攻防 AI 正被装进“合规 + 白名单”的盒子里，安全能力的获取开始分层，小团队和独立开发者被系统性排除在外。
https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/

### 2. Own Your Phone：推动欧盟立法，要求手机必须能解锁 bootloader
**摘要**：民间组织发起欧洲公民倡议（ECI），要求具有约束力的欧盟立法，三条诉求：所有硬件无条件下允许 bootloader 解锁并以自定义密钥重锁（不丢保修）；禁止 Play Integrity 这类封闭硬件认证封杀第三方系统；保证软件可独立于原厂维护更新。当前处于起草阶段，目标是走完注册、100 万签名、进议会。
**评论原声**：`jsieg` 指出真正的问题已不是锁 bootloader，而是 Play Integrity 认证逐渐成为银行、交通、政务数字身份的强制要求，就算刷了 GrapheneOS，银行 App 也直接拒绝运行；`charcircuit` 反对禁认证：“认证是太重要的安全特性，不能立法取消，新系统需要自己证明可信”；`gonzalohm`“监管不是答案，大公司照样无视法律，不如大家集资自己造开放环境”；`ktm5j` 冷静指出这是“他们限制你使用他们的服务”。
**为什么值得关注**：这是“数字所有权”议题第一次试图变成硬法律，而评论区立刻分裂成“安全 vs 自主”两派，这个分歧会长期存在。
https://www.ownyourphone.org/

### 3. fast.ai：当下 AI 的训练方式，违背了 50 年“问题发现”研究
**摘要**：fast.ai 的 Rachel Thomas 据 NeurIPS 教育 track 演讲撰文：解决多数问题最难的部分不是解题，而是“找出该解什么问题”。她引用 1960s Getzels 与 Csikszentmihalyi 的美院实验：肯花 50 分钟反复摆弄构图的学生（problem finder）作品被评为更有原创性，5 年后艺术生涯更成功，急着动笔者最可能彻底离开这行。当前 AI 只被训练成“给定明确问题与约束 → 输出答案”的自动化工具，整个行业几乎只押注 automation agent，而 collaboration agent（与人共同演化问题与假设）几乎无人做，训练、脚手架和评估都该分开。
**评论原声**：`kt01`“这更像是在控诉人怎么用 AI，而非 AI 能做什么”；`charcircuit` 反驳“我看 thinking trace 里模型自己就在提多个假设，莱曼猜想它都能找对子问题”；`iainmerrick`“如果你接受‘找对问题’仍要人来做，那 AI 是极好的工具”；`brushfoot` 做咨询的说 discovery/research 现在占工作比重暴涨，设计开发反而萎缩。
**为什么值得关注**：它把“AI 该是自动化还是协作”这个价值判断，从情绪争论拉回到有实验数据的心理学文献上。
https://www.fast.ai/posts/2026-12-09-problem-finding/

### 4. iOS 点“不允许”后 App 仍能拿到摄像头画面（CVE-2026-86990）
**摘要**：研究者发现一个权限绕过：PoC App 无任何特权、自身权限检查始终是 denied，但它借用 Apple Measure App 的 camera sourceToken，camera daemon 按 Measure 的权限放行，于是用户点了“Don't Allow”后仍收到实时摄像头帧，且绿色指示点也不亮。Apple 已于 10 月 26 日修复（iOS 27.2、26.7.2、18.7.11、macOS 27.2、visionOS 27.2）。
**评论原声**：`hnburnsy` 震惊“摄像头指示灯竟然不是硬件驱动，据说只有 iPhone 18 和 Duo 才用 secure enclave 强制”；`neuralkoi`（前 FaceTime 团队成员）说绿灯权限当年由 App 进程自己控制，“那个层级有权限的进程都能拿到摄像头”；`OkayPhysicist`“一个指示灯都做不实，硬件设计师到底难在哪”。
**为什么值得关注**：这类“权限检查描述写对、执行写错”的漏洞说明隐私控制可以完全静默失效（连指示灯都被绕过）。
https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/

### 5. Redis 确认被入侵：26 个客户数据库的 8.4MB 备份被带走
**摘要**：攻击链：12/13 先拿下 Redis 用于管理测试结果的服务 → 读走存储的凭据 → 12/14 用被窃 GitHub token 在公开和内部仓库注入恶意 workflow，借 GitHub Actions 在构建测试机上跑代码、把凭据打进 job 日志。确认窃取 26 个入门级第三方托管 Redis 库的 8.4MB 备份；目前未发现 Redis 包或 Docker 镜像被篡改，但已轮换 APT 签名密钥、新建 APT/RPM 独立密钥并改用 AWS KMS 签名，208 个仓库禁用 Actions。官方客户端库不受影响。
**评论原声**：`QGQBGdeZREunxLe`“KMS 不是答案，应该用 AWS CloudHSM”；`12_throw_away` 反问“供应链入侵里到底有多少比例来自 GitHub Actions”；`koolba` 从 8.4MiB 想到访问令牌应该增加“数据量配额”这个维度；`alpineman`“为什么不干脆自己托管 Redis”。
**为什么值得关注**：这是一次典型的“GitHub Actions 变成跳板”案例，也是官方对开源的信任链（签名密钥）的公开回溯修正。
https://redis.io/blog/security-incident-redis-development-systems-122026/

### 6. Gemini Live 1 与 Gemini Live Duplex 1：能同时看、听、说
**摘要**：Google DeepMind 发布两个实时音视频对话模型。Duplex 1 是首个全双工模型，可以边看摄像头、边听、边说，不用等对方说完，能自然打断；Live 1 是把生产引擎大规模升级，两者都进 AI Studio，Live 1 已在 Gemini App 手机端上线。
**评论原声**：`kolbe` 认为相对 OpenAI 的 GPT-Live 成本大幅下降；`dyauspitr`“太好了，我不用每次生成 20 分钟语音就给 ChatGPT 交 2 美元”；`inkysigma` 吐槽命名混乱“为什么同时有 Gemini 4 Live 和 Gemini Live 1”；`yanis_t` 看好智能眼镜场景。
**为什么值得关注**：实时全双工是语音助手到“在场代理”的关键一步，价格同时下探会推动机器人、眼镜、客服类应用。
https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/

### 7. 被“丢掉”的 41 条定理之外，还有 62 条
**摘要**：MIT 的 Andrew Sutherland 用 Claude Code 校验了 Alpöge–Anon–Claude 那份 Lean 源文件中未被作者当作成果公布的 62 条定理：其中 60 条被重写为只依赖 Mathlib 的独立陈述，编译通过、`#print axioms` 只用到 Lean 三条标准公理；另 2 条是 Artin L 函数定理的条件形式（无条件形式另行给出）。校验页面逐条提供 statement、未证明的 challenge 与 bridge。
**评论原声**：`VladVladikoff`“AI 数学有提出新猜想吗？还是只会解已有定理，之后没题可解的时候会怎样”；`djoldman` 惊叹证明里居然有 `T_4(64^300)·[K:ℚ]^1080` 这种量级（而 T_4(64^300)=2^2^2^2^2^1800）；`jbirnick` 反过来质疑“为什么这些验证页还值得被反复顶上来，现在还谁怀疑 Lean 证明有问题”。
**为什么值得关注**：AI 产出已多到需要“第三方自动验证层”来发现作者自己都没宣称的副产品，数学的评审流程正在被重写。
https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html

### 8. Xorg-Server 26.1.0：五年来第一个大版本
**摘要**：X.Org 发布 26.1.0，包含剩下的全部非 Xwayland 服务器：Xorg、Xephyr、Xnest、Xvfb、Xwin（Windows）和 Xquartz（macOS）。官方建议搭配 libpciaccess 0.19+ 编译。上一次大版本还是 2021 年的 21.1.0，评论区重点讨论它可能破坏老 NVIDIA 闭源驱动（470xx、390xx 系列）的二进制兼容。
**评论原声**：`OleksandrC`“新版本似乎破坏了旧闭源 NVIDIA 驱动的二进制兼容，Kepler 及以下硬件建议考虑 XLibre fork”；`shevy-java`“长期看 XLibre 会接管，但现在 Xorg 还能跑 startx 就够用”；`0x1ch`“这像个死不肯退休的固执祖辈”。
**为什么值得关注**：X11 仍在维护（说明其寿命判断值得修正），但继任者之争已从理论变成“老显卡用户被迫选边”。
https://lists.x.org/archives/xorg-announce/2026-December/003775.html

### 9. Muse Ember 1.1：Meta 的小模型，主打便宜和代码移植
**摘要**：Meta 更新小模型 Muse Ember 到 1.1，官网主推“Porting Code”能力（把老代码搬到新语言/框架），定价极低，但不开源权重。评论区实测：`jbellis` 说比 1.0 便宜约一半但“没有更聪明”，且这类小模型加大 effort 反而可能更差，整体比 Haiku 略强、便宜约 30 倍，跟 DeepSeek Flash 1017 同档但价格只有 1/4。另有说法称这是几天前上线、上周免费无限 token 的促销余波。
**评论原声**：`tosh`“open weights?”；`CamperBob2`“No weights, no interest”；`bigwheels`“Meta 完全可以当美国开放权重模型的领头羊，非要去做另一个 Anthropic，看不明白”；`CSMastermind` 提到 Alexandr Wang 在 X 上说它超过谷歌 Argon，被 Logan Kilpatrick 回“Argon 是我们四代前的模型”。
**为什么值得关注**：小模型价格战又降了一档，而 Meta “不发权重”的定位变化直接影响开源生态的预期。
https://dev.meta.ai/models/muse-ember

### 10. 一位 PL 教授给研究生的结课留言：学 PL 是一种“抵抗”
**摘要**：UCSC CSE210A（研究生编程语言）结课后，Lindsey Kuper 在 Zulip 写给学生的信：全课目标是让学生获得“PL mindset”——大部分时间在谈程序在形式意义上意味着什么，尤其是“操作程序的程序”（解释器、类型检查器、编译器、分析器、调试器等）。她引 Conor McBride“我厌倦了以纠错为目的的类型系统，对我而言类型是为了程序推断”。面对“LLM 都能写出够用的软件，为何还要学 PL”，她的回答是：学 PL 是“对抗一个更希望你无法理解软件行为的技术寡头”的有意义行动，“他们宁愿把这能力按月订阅租给你”。
**评论原声**：`colinhb` 直接引用了那段 resistance 原话；`waynecochran`“英语和数学现在就是我的 PL，形式化代码生成与验证已经交到 AI 手里”；`Eridrus` 则不满“学界能拿出的最强辩护只是‘这是一种抵抗’，挺掉价的”。
**为什么值得关注**：这是计算机教育一线对“AI 时代还学不学理论基础”最直白的回答，也暴露了学界辩护的薄弱处。
https://decomposition.al/blog/2026/12/15/some-final-thoughts-for-the-students-in-my-grad-pl-class/

---

已处理完毕：20 条 unread 全部标记已读（其中 Anna's Archive 关闭、Rtings 抓电视作弊、校园手机管理等与主题方向无关或偏社会议题的 10 条已按规则跳过）。
