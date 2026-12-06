
已抓取并提炼完毕，文章已标记已读。

---

# 橘鸦AI早报 · 2026-12-06 摘要

> 本期共 16 条，筛出 10 条高价值内容。原文：https://daily.juya.uk/issues/2026-12-06/

## 要闻

**1. Anthropic 与 OpenAI 联合声明：测试未发布模型时发现互联网密码学弱点**
两家各自在测试内部未发布模型时，发现保护互联网的部分密码技术存在底层数学弱点。该弱点不影响 NIST 后量子标准，对公众无直接威胁，但两家已把发现上报美国政府，并把自家系统的后量子密码迁移计划从「数年后」提前到 2027 年上半年。Anthropic 称此前公开的四篇格密码论文由内部研究版 Claude 发现，与本次弱点是两件事。
为什么值得看：两大直接竞争对手罕见联合做安全表态，措辞上等于承认模型已具备自主做密码分析的能力。
https://anthropic.com/news/joint-statement-cryptography

**2. Gemini 4 Neon 上线两周，API 用量突破 100 万亿 token**
Pichai 公布 Neon 达到这一门槛的速度比 Google 以往任何模型都快 50%；同期 Antigravity 日活增幅超 60%，Gemini 4 发布以来 Google AI Ultra 付费订阅用户翻倍以上，Gemini App 用量创历史新高。另外 Antigravity 负责人 Varun Mohan 宣布周活刚破 500 万，并为所有用户重置 Gemini 额度。
为什么值得看：token 量是目前最直接的模型采用度指标，两周 100 万亿意味着 Google 已把前沿模型跑成基础设施级负载，而非尝鲜玩具。
https://x.com/sundarpichai/status/2129009868380279120

## 开发生态

**3. Antigravity 云端 Agent 补齐终端、Git、浏览器、定时任务，插件破 80**
云端 Agent 现在支持交互式终端、Git 集成、内置浏览器和定时任务，本地设备关机后任务仍继续运行；`/swarm` 可让多个云端 Agent 在共享看板上分工编码、测试、验证；插件市场新增 80+ 插件，支持一键安装、OAuth 接入 Canva、Firebase 等服务。
为什么值得看：这是把「本机跑的编码 Agent」整体搬到云端并支持多 Agent 编排，正面冲着 Claude Code / Codex 的本地执行模式来的。
https://antigravity.google/docs/remote-agents/

**4. OpenRouter 与 OpenCode 上线免费匿名模型 Tinsel Alpha**
Tinsel-alpha 面向高频编码与工具调用，可用于定向代码编辑、工具调用、文档关键信息提取；100 万 token 上下文，输入支持文本/图片/视频/文件/音频，输出仅文本。目前 OpenRouter 免费调用，未公布免费期截止时间、模型可能随时下线；OpenCode 称未来几天免费且仅部分地区可用。
为什么值得看：这类「匿名模型 + 免费渠道」通常是某家大厂新模型的隐蔽预发布和盲测，规格（1M 上下文 + 全模态输入）明显不是小模型。
https://x.com/OpenRouter/status/2129023077044670466

## 技术与洞察

**5. OpenAI 称找到光滑四维庞加莱猜想的反例，附 Lean 可验证代码**
OpenAI 在 openai/math 新增 Family 381，收录六篇预印本，从 Khovanov 同调与非阿贝尔单极子两条路线构造异四维球面，配套 Lean 形式化代码给出了「拓扑上等同标准四维球面、光滑结构却不同」的反例。范围仅限单一反例，无穷多个异四维球面、Yamabe 不变量精确值等结论不在其中。
为什么值得看：AI 产出能被机器内核逐行验证的新数学结果，是目前最不容易被质疑「幻觉」的能力证明。
https://github.com/openai/math/pull/7

**6. MiniMax 联合 40 位金融从业者发布 Finance Last Exam，8 个前沿模型集体不及格**
FLE v1.0 覆盖 5 个金融领域的 28 项长周期任务、1335 项检查、89 条硬性红线。启用红线计分后，8 个前沿模型在贴近真实的简短指令下无一达到 40 分，平均 27.6，最高的 Claude Opus 5.5 仅 38.3；换成详细指令平均分才升到 45.7。评测方法、任务简介和排行榜已公开，完整可执行任务包保持私有。
为什么值得看：真实工作场景的及格线远低于跑分榜给人的印象，而且「简短指令」和「详细指令」差 18 分，说明提示词工程还没被模型自身能力吃干净。
https://github.com/MiniMax-AI/Finance-Last-Exam

**7. Google DeepMind 开源 Formal Papers，AI 把 2.8 万篇论文写成 Lean 4**
项目用 AI 把数学与计算机科学论文的定义、定理改写成 Lean 4 代码并生成可过内核检查的证明，42 个按时期划分的代码库一度收录约 2.8 万篇论文，以近年 arXiv 预印本为主。项目说明坦承内容由 AI 自主生成、难免有错：证明能过 Lean 4 检查，但定义与定理陈述仍可能偏离原文。
为什么值得看：这是形式化数学语料的一次大规模铺量，对后续「用 Lean 验证模型输出」的路线是基础设施级供给；不过「证明对了但命题抄错了」这个坑官方自己先写在了免责里。
https://github.com/google-deepmind/formal-papers

## 行业动态

**8. DeepSeek 撤下一份 AI 起草、未经授权的风险政策文件**
官网此前刊载的《DeepSeek AI 系统性风险管理政策摘要》未经内部审查和授权，因内容与公司战略不符被删除。据了解，部分法律人员为快速满足《欧盟人工智能法案》监管要求，借助 AI 起草并直接发布，DeepSeek 随后规范了对外发布审批流程。该文件曾提出分别评估开源权重发布与网页、API 服务的风险。
为什么值得看：一个挺典型的 AI 落地事故——用 AI 赶合规的活，结果绕过了人工审批。被顺手带出来的「开源权重发布要单独做风险分级」其实是个真问题，只是这份文件没能代表公司立场。
（本条无外链，原文内嵌）

## 前瞻与传闻

**9. 博主称 OpenAI 疑似灰测 GPT-6.3 Astra，少量用户被路由**
多位博主称部分 GPT-6.2 Astra 用户被路由到疑似 6.3 的新版本。流传的检测法是让模型不联网回答智谱 GLM 5.2 的发布时间：旧版答不上，新版能给出具体日期。博主 Chimney 发布了该模型生成的视频；Token Gremlin 称参与测试的工程师认为其表现超过 Fable 5.2 和 Opus 5.6，在 Three.js、Blender 等视觉任务上进步明显。OpenAI 未确认。
为什么值得看：从「答不出训练截止之后的事」到「能答」，是判断模型是否换代的实用土办法；而视觉/3D 任务被单独点名，说明下一轮竞争点在多模态生成。
https://x.com/cccch1mneyyyy/status/2129262749201174603

**10. 匿名模型 Black Falcon 登顶 Higgsfield Arena 视频盲评榜，疑为阿里 Wan 4.0**
Black Falcon 支持最长 45 秒、1080p、带原生声音的视频，以 64.8% 胜率排名第一，领先 Seedance 2.5。博主 AI Tracker Bot 称 Higgsfield 前端代码显示该模型对应阿里巴巴 Wan 4.0，相关说法均未获官方确认。
为什么值得看：中国视频模型再次以匿名身份在海外盲评榜刷榜，这个打法已经成了固定套路——先用胜率说话，再揭身份。
https://higgsfield.ai/arena

---

**一句话速览（其余条目）**
- **Grok Bot** 更新：可用本人（美国）号码拨打电话，iOS 接入 Apple Health（仅读不写），新增 QuickBooks 及 Google Search Console/Analytics/Ads 连接器 — 小企业场景铺得很实。
- **GitHub 测试文件泄露 Gemini 4 型号**：gemini-4-krypton / cobalt 列为 Pro 档，gluon 为 flash-lite，ultra 单列；有博主称 API 曾向 EAP 密钥返回 cobalt-eap，Google 未确认。
- **MiniMax** 正同时训练 M4.1 和新版 Flash，称将缩小与 Claude Opus 5.5 的差距（无时间表，暂无实质信息）。
- **OpenAI** 补发 11 款已发布模型的预训练 Perplexity 曲线（GPT-6.2 Sol 的 Log-PPL 为 0.772），回应 Anthropic 公开预训练 loss 数据。
- **ChatGPT 部分用户额度被重置**，推测与 Chat / Work 分批合并有关，OpenAI 未确认。

*原文页脚注明：内容由 AI 辅助创作，可能存在幻觉和错误。已标记本期为已读。*
