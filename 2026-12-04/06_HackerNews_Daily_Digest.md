
# Hacker News 每日精选 · 2026-12-04

今日扫描 20 条新帖，按热度与信息价值筛出 10 条。分数与评论数为抓取时快照。

---

## 1. Prelude 9B：欧洲第一个「全开源」模型，连训练日志都给了（712 分 / 176 评论）

**摘要**：OpenEuroLLM 联盟发布 Prelude 9B，这是他们第一个正式模型。架构基本沿用 Qwen3（36 层 dense、RoPE、WSD、untied embedding），在意大利 CINECA 的 Leonardo 超算上用 1024 张 GPU 训练约 10 万亿 token，自研 256k SentencePiece 分词器覆盖 35 种语言——但训练数据 80% 仍是英文、数学和代码。发布内容包括 base 模型、anneal 前后 checkpoint、训练数据、训练配置与代码、W&B 日志、评测结果，全部采用 Apache 2.0 许可证。官方自己强调：这是 base 模型，未做指令微调、未对齐、未做安全过滤，不能直接当聊天机器人。

**评论区原声**：
- `coder543`：「将近两年半之后，拿自己和 Llama 3.1 8B 比，确实是个大胆的选择。」
- `simonw`：「这个发布很让人兴奋，但在 instruct 模型出来之前，人们很难真正评估它。」
- `armcat`：「值得注意的这是真正的开源模型，训练和数据准备代码全部 Apache 2.0，训练过程完全公开可观测。」
- 反方 `kypro`：「欧盟真想竞争，路子就是搞个泛欧官僚项目，把纳税人的钱投进自己的二流项目。」

**为什么值得关注**：2026 年「全开源」（数据、代码、训练日志）依然稀缺，这是研究小模型微调的好素材；同时它是「欧盟 AI 主权」叙事的第一次实际检测，评论区对 80% 英文数据、1024 GPU 够不够、跟 Llama 3.1 8B 比是不是自降身价吵得很凶。

链接：https://openeurollm.eu/blog/prelude-announcement ｜ 讨论：https://news.ycombinator.com/item?id=50749376

---

## 2. 开源权重到底落后闭源多久？有人把两年半画成了一张图（454 分 / 376 评论）

**摘要**：Sebastian Raschka 用 Artificial Analysis Progress Index v1，把 2024-05 到 2026-12 每次开源权重发布，逐一对齐到「闭源模型首次达到同等分数的日期」。结论：2026-12-03 闭源最强 Claude Fable 5.2 得 368 分，开源最强 Kimi K3.1 Pro 337 分，等于 93 天前（约 3 个月）的闭源水平；美国开源最强 Amazon Ergo 323 分，落后 177 天（约 6 个月）。发布当天的滞后分别是：Llama 3.1 405B 71 天、DeepSeek-R1 130 天、Kimi K3 95 天、Ergo 175 天。中美开源领头羊之间大约差 3 个月。

**评论区原声**：
- `gpt5`：「Claude Mythos 是 4 月 7 日预览的，Fable 5 是它的护栏版，中国最强模型已经几乎追上 Fable 5，所以更准确的说法是落后 6-7 个月。」
- `jtrn`：「以我实际能交付的东西衡量，目前没有一个开源模型能做我六个月前用 Fable 5.0 做的事。网上总有人说开源能拿到 SOTA 的 98%，真让它干活就全崩了。」
- `mlmonkey`：「关键问题是差距在缩小还是扩大。我的直觉是前沿实验室上反蒸馏后差距会扩大；但中国开源会拿到更好的昇腾硬件。」
- `xvector`：提醒反蒸馏已经在起作用，OpenAI 那边的攻击成功率从 54% 降到 0.2%。

**为什么值得关注**：这是目前最清楚的一张「开源落后多久」量化图，比任何「感觉差不多」的争论都可靠；也解释了本地部署派为什么一直盯着「Opus 4.6 级别什么时候能跑在自己机器上」。

链接：https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html ｜ 讨论：https://news.ycombinator.com/item?id=50748168

---

## 3. MiniMax-M4：原生多模态 MoE，开源权重，性价比很突出（371 分 / 136 评论）

**摘要**：MiniMax 开源 M4，原生多模态 MoE。评论区算的账：M4 比上代大 3.6 倍，每 token 激活算力多 4.1-8.3 倍，价格却只贵 2.6 倍；体量约等于 Kimi K3.1，价格只有四分之一，比 GLM 5.3 便宜且分数更高。另有用户指出技术报告第 60 页 6.6.2 节声称「攻破了多个同行评审过的现代密码方案，且此前无公开攻击」，但没有可复现细节，被质疑是吹牛。

**评论区原声**：
- `0xbadcafebee`：「M4 参数量大约和 Kimi K3.1 一样大，价格只有四分之一，比 GLM 5.3 还便宜、比它好用。」
- `zarmin`：贴出 OpenRouter 的邮件——「你发给 MiniMax 模型的请求可能被人读过」，安全研究者在 7-10 月的 prompt 里埋了测试 URL，40-130 小时后被第三方访问。
- `ecshafer`：「现在一堆公司能做出 GLM 5.3 或 DeepSeek 4.1 这一档的模型，但再往上一档还是只有 Google、OpenAI、Anthropic。」

**为什么值得关注**：中国开源模型的竞争焦点已经从「能不能追上」变成「同样能力便宜多少」；而 OpenRouter 那封泄露邮件是个提醒——便宜的第三方托管推理有隐私代价。

链接：https://github.com/MiniMax-AI/MiniMax-M4 ｜ 讨论：https://news.ycombinator.com/item?id=50747624

---

## 4. Laravel for COBOL：把 PHP 框架搬进 COBOL 的恶搞项目（348 分 / 113 评论）

**摘要**：GitHub 项目 pihedy/laravel-cobol，把 Laravel 的目录结构、Artisan 式 CLI（名字叫 `cobtisan`）和 ORM 搬上 COBOL，README 自己写明「非官方恶搞，功能、CLI 和跑分均为虚构」。HN 上大家积极配合：有人说 CLI 该叫 cobbler 并用 JCL 写，有人说在等 Laravel for Fortran 和汇编版，还有人翻出 2000 年代的 Cobol on Cogs。

**评论区原声**：
- `jszymborski`：「"你专注想法，你的 agent 专注实现，维护交给别人"——我喜欢这个。」
- `Surac`：「终于有个真正内存安全的语言了，不是 Rust 那种追赶潮流的人用的东西。」
- `chuckadams`：「CLI 叫 cobtisan……本来应该叫 cobbler，然后用 JCL 写。」

**为什么值得关注**：技术圈围绕「AI 让老语言复活」这个玩笑进行了集体创作；底下埋着一个真问题——LLM 把维护 COBOL 遗留系统的边际成本压下来了，银行保险那批老系统正在被重新审视。

链接：https://github.com/pihedy/laravel-cobol ｜ 讨论：https://news.ycombinator.com/item?id=50748433

---

## 5. NixOS 26.11「Zokor」发布，评论区变成「AI 时代该用什么系统」的辩论（295 分 / 121 评论）

**摘要**：3348 名贡献者、73910 个 commit。Nixpkgs 新增 8486 个包、更新 23965 个、移除 3098 个；NixOS 新增 135 个模块和 2276 个配置项；GNOME 51、GCC 16、LLVM 21。支持到 2027-06-30，旧版 26.05 在 2026-12-31 停止安全更新。

**评论区原声**：
- `eblanshey`：「NixOS 是我心中最适合 AI 使用的操作系统。回滚是内置的，不怕 AI 把系统搞崩，配上 borg 备份就完美了。」
- `cdmckay`：「我是有了好的编码模型之后才切过来的，再没回头。多台笔记本同步 AGENTS.md 和所有脚本，太爽了。」
- 反方 `grep_name`：「用了两年 NixOS 又迁走了。它不实现 FHS 带来的问题越积越多，最后回到 Slackware，能直接往 /usr/local 丢东西的感觉真好。」
- `aliasxneo`：「重度用了四五年，包括生产环境。后来社区变得有点不可预测就停了……日常麻烦程度我没感觉到任何区别。」

**为什么值得关注**：发布公告的评论区成了「LLM 抹平 Nix 学习曲线」的实际案例，这是 2026 年才成立的新论据——以前劝退所有人的 Nix 语言，现在可以让模型代写。

链接：https://nixos.org/blog/announcements/2026/nixos-2611/ ｜ 讨论：https://news.ycombinator.com/item?id=50751083

---

## 6. Tailscale v1.106 上线抗量子密钥交换（243 分 / 39 评论）

**摘要**：Tailscale 在 v1.106 给 WireGuard 隧道加了后量子密钥交换（混合方案），客户端升级后自动生效。安全研究员 tptacek 在评论区划出边界：获得的是量子抗性的临时密钥交换，认证仍然依赖曲线（X25519），理论上仍可被中间人攻击——但 MITM 不在「先存后解」（HNDL）威胁模型里，所以这个取舍是合理的。

**评论区原声**：
- `tptacek`：「你并没有在 WireGuard Noise 握手的所有安全属性上都获得量子抗性，你获得的是量子抗性的临时密钥交换。」
- `thadt`：「该升级了。但认证不用曲线这件事大家还没搞定吧？Signal 的 PQXDH 认证也还靠 X25519。」
- `pants2`：「这感觉太像 Y2K 了。」

**为什么值得关注**：PQC 迁移从「论文和标准」变成「你今晚就能升级的 VPN」；HN 的技术讨论清楚划出了哪些属性抗量子、哪些还没有，比厂商博客信息量大得多。

链接：https://tailscale.com/blog/pqc-key-exchange ｜ 讨论：https://news.ycombinator.com/item?id=50750276

---

## 7. 单张 RTX 4090 跑未修改的 748B DeepSeek-v4.1-Flash（113 分 / 25 评论）

**摘要**：Axel Labs 做了个极限实验：一张 4090 + Epyc 9534 + 512GB DDR5，跑完整、未剪枝的 748B DeepSeek-v4.1-Flash。评论区一致指出标题隐藏了成本：光内存就约 2 万美元，整机 2.5-3 万美元，速度是「每秒几个 token」的体验。创始人 Joel 在评论里承认：那 24GB 显存并不是唯一在工作的部件，这个实验是为了验证他们「本地优先 agent」的推理引擎。

**评论区原声**：
- `bz_bz_bz`：「一张 4090，外加约 2 万美元的内存*。」
- `zeroq`：「我试过这类项目。技术上确实能用，但体验是每 token 好几秒。」
- `127`：「如果 4090 加只要 128GB 内存就能跑出满血 DeepSeek v4.1 Flash 的质量，那才叫革命。」

**为什么值得关注**：MoE + 大内存 offload 正在把「前沿模型本地跑」从幻想变成工程问题；但也能看出瓶颈已经从算力变成内存带宽和容量，「一张消费级卡」基本是营销话术。

链接：https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 ｜ 讨论：https://news.ycombinator.com/item?id=50751970

---

## 8. macOS 27.3 的「辅助功能」权限弹窗，作者批评过度被评论区反驳（100 分 / 55 评论）

**摘要**：开发者 Wojciech Kulik 写文吐槽 macOS 27.3 新的 Accessibility 授权弹窗措辞夸张、误导用户——声称应用能「读取所有文件、在你已登录的网站上操作」等。HN 大部分人反过来支持 Apple：弹窗说的其实是对的，拿到这个权限的应用确实什么都能干，作者是在用「这不是权限的意图」淡化真实风险。

**评论区原声**：
- `sunaookami`：「不，它就是按设计工作的，也不是"虚假信息"。所有文件都能访问，程序什么都能做。开发者口头保证不改，不代表权限不存在。」
- `coldtea`：「我不关心"权限的意图"，重要的是这个权限允许什么。这本来就是防恶意开发者的。」
- 反方 `lapcat`：「说"可能吓跑用户"就等于"只在乎丢客户不在乎安全"是假二分。有些 Mac 开发者在这平台上二十年了，被 Apple 挤出局是真实威胁。」

**为什么值得关注**：AI agent 时代权限模型的第一场公开冲突——Apple 在收紧，开发者喊「正当用例没有细粒度权限可用」，两边都对，而这类弹窗以后只会更多。评论区还提到 Apple 新的 Linux 容器默认把整个 home 目录 rw 挂进 VM，等于一键把一切交给 coding agent。

链接：https://wojciechkulik.pl/blog/macos-27-3-new-accessibility-permission-warning-is-beyond-ridiculous/ ｜ 讨论：https://news.ycombinator.com/item?id=50752861

---

## 9. 存在 21 年的 Linux 漏洞可绕过防火墙（CVE-2026-139281，72 分 / 25 评论）

**摘要**：一个存在了 21 年的 Linux 内核漏洞被公开，攻击者可绕过防火墙规则。从 HN 讨论看，问题特定于 IPv6 路径，缓解办法是关掉 IPv6 或在防火墙上丢弃全部 IPv6 流量。这条热度不高，但评论区迅速转向 IPv4 与 IPv6 的老争论。

**评论区原声**：
- `irodis`：「CVE-2026-139281 是 IPv6 特有的，如果可选，关掉服务器 IPv6 或丢掉所有 IPv6 流量就能缓解。」
- `kstrauser`：「来了，准备好迎接一波非网络专业的专家科普为什么 IPv6 不如 IPv4。顺便，IPv4 最近也出过问题，但没人兴高采烈说关掉 IPv4 是可行方案。」
- `teravor`：「现在我更觉得一直加 `ipv6.disable=1` 是对的。」

**为什么值得关注**：又一个「古老代码 + 默认配置」型漏洞；实操结论很直接——不用 IPv6 的机器直接关掉，用的人只能等发行版补丁。

链接：https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/ ｜ 讨论：https://news.ycombinator.com/item?id=50751730

---

## 10. 只用「走棋用了多久」就能认出国际象棋选手（60 分 / 19 评论）

**摘要**：healeycodes 用一个小模型做实验：给定 1490 名 Chess.com 上有头衔的选手（GM/IM 等）各 20 盘 3 分钟超快棋，只用时钟数据（每步的 5 个数字：思考时长、占 3 分钟的比例、剩余时间、步数、是否预走），就能以 34.1% 的概率认出是哪位选手——而这些人本来是最难被指纹识别的群体。另外发现两个新现象：选手输棋后的 tilt 能从时钟看出来（哪怕棋步质量没明显变化），且走棋时间的顺序本身携带信息。

**评论区原声**：
- `Feathercrown`：「这可以用来抓 bot。它们行为完全一致，而且很难靠简单随机化规避，因为模型处理方差没问题。」
- `pavel_lishin`：「让我想起二战时通过报务员的"发报手法"识别电报员。」
- `lnxsxu`：「让我意外的是对手长考之后选手自己也变慢。我本来以为会更快回棋，毕竟在对手的时间里你也在想。」

**为什么值得关注**：这是「行为指纹」最干净的案例——不需要内容，只要时序。同一套方法平移到键盘节奏、API 调用间隔、agent 的思考时长上都成立，对隐私研究和 bot 检测都是新变量。

链接：https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings ｜ 讨论：https://news.ycombinator.com/item?id=50747426

---

已标记全部 20 条为已读，明日扫描从零开始。
