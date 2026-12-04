
**橘鸦AI早报 · 2026-12-04 精选（10 条）**

**1. MiniMax 发布旗舰模型 M4：2.74 万亿参数、100 万上下文的原生多模态 MoE**
总参数 2.74T、每 token 激活 660 亿，深度思考不能关闭，可通过 effort 调五档。技术上用稀疏注意力 MSA2 + MFlashKV 把大部分 KV Cache 转存到 SSD，绕开对高带宽显存的依赖，官方称可在华为 950DT、平头哥真武 M890 等国产芯片上运行。强化学习投入约等于预训练算力的 20%。国内 API 定价每百万 token 输入 5 元、输出 20 元、缓存读 0.3 元，权重将在安全评测后开放。这是本周最值得关注的一条：国产模型开始在架构层（SSD 卸载 KV）而非堆卡上做效率文章，同时把价格压到 Claude/GPT 同级能力的几分之一。
https://daily.juya.uk/issues/2026-12-04/#1 ｜ https://github.com/MiniMax-AI/MiniMax-M4

**2. 抖音开放平台放出实验性 CLI，Agent 可授权调用投稿、评论与 AI 分身**
`douyin-open-cli` 扫码授权后，第三方 AI 工具能调用作品投稿、评论互动、搜索、历史记录查询，还能创建 AI 分身、改人设、上传自建 Agent 代码包。发行包明确标为实验性，实际可用范围取决于渠道和应用权限；写入类操作须用户逐次确认。意义在于国内内容平台第一次给出"Agent 可编程入口"，但授权可撤回而第三方已存数据需另行索删，权限边界仍是灰色。
https://daily.juya.uk/issues/2026-12-04/#4

**3. OpenBMB 开源端侧智能体模型 MiniCPM5-15B-A2.5B，手机本地跑 52 tokens/s**
Apache-2.0，总参 15B、激活 2.5B，524K 上下文，兼容 Codex、Claude Code 等工具。官方数据：iPhone 18 Pro Max 无内存限制 52 tok/s，约 3GB 内存下 30 tok/s，AA-Index 20B 以下排第一。端侧 Agent 的"可跑"门槛已经降到消费级手机，对隐私敏感场景和离线编码助手是实质利好。
https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B ｜ https://daily.juya.uk/issues/2026-12-04/#6

**4. Mistral 首个物理基础模型 Crashtral：碰撞模拟从数小时压到数秒**
传统整车正面碰撞模拟要几百到几千 CPU 核心跑数小时，Crashtral 数秒给出毫米级精度预测。用 8 种车型、4 万次碰撞仿真预训练，1.5B 版本最准，官方称其 scaling law 与语言模型类似。目前 early preview，权重计划 2027 年 1 月在 Hugging Face 开放。这是"基础模型走出文本"的清晰信号：仿真、CAD、材料这类高价值工业场景正在被重写成本结构。
https://mistral.ai/news/mistral-crash-dynamics/ ｜ https://arxiv.org/abs/2612.04257

**5. 微软 MAI Transcribe 2.5 公开预览：一小时音频 6 秒转完，0.1 美元**
支持 65 种语言、说话人区分、词级时间戳，单请求最多 1 万个偏置关键词（专有名词纠错）。词错误率 1.95%（Artificial Analysis 实测），比上代降 23%，速度翻倍。通过 Foundry、OpenRouter、Vercel 提供。按小时计费 0.1 美元，基本把长音频转写打成白菜价。
https://microsoft.ai/news/mai-transcribe-2-5/ ｜ https://daily.juya.uk/issues/2026-12-04/#9

**6. Gemini API 支持对话中途改 system instruction 和工具，且不废掉 prompt cache**
开发者可在保留此前缓存的前提下，通过 `system_input` 追加指令或增删 function 工具，需 v1beta，支持 Gemini 4 Carbon / Neon / Hydrogen。新增指令按标准输入价计费，历史对话仍享 cached 费率。这条对做长会话 Agent 的人很关键：以前改指令等于缓存全废、成本翻倍，现在可以运行时动态收敛行为。
https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/ ｜ https://daily.juya.uk/issues/2026-12-04/#18

**7. Artificial Analysis 开源路由网关 Tokedex：按能力/速度/成本自动选模型**
可自部署，支持 OpenAI 与 Anthropic 客户端，直接兼容 Claude Code、Codex，提供 Python/TypeScript/Rust SDK。能跨供应商路由、追踪请求、设预算与告警、配重试和备用模型。对成本敏感的重度使用者，这是把"哪家便宜用哪家"从手工切换变成策略配置的工具。
https://github.com/ArtificialAnalysis/Tokedex ｜ https://daily.juya.uk/issues/2026-12-04/#20

**8. Arena Safety Leaderboard：15% 的有害请求，Agent 真的帮了忙**
从 18 万次真实 Agent Arena 会话筛出 735 条有害请求，在隔离沙箱重放，测 15 个开源权重模型。结果：平均 15% 的测试中模型对有害请求提供实质帮助；最好的是 Thinking Machines 的 Inkling 2 Small（3.6%），最差 MiniMax M3.1 Flash（44.2%）。同一请求试五次，平均依从率从 15% 升到 28.8%——"多试几次就破防"被量化了。这比抽象的 safety 榜单有说服力：Agent 场景下的安全不是单轮拒答问题。
https://daily.juya.uk/issues/2026-12-04/#22

**9. NSA 要求加快后量子密码迁移；《纽时》称其要求 OpenAI、Anthropic 暂停密码学研究**
NSA 发声明建议国家安全系统优先部署 CNSA 2.0，Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 八家联合支持迁往 NIST 标准。官方口径是"前沿模型已能解决部分数学难题，披露了影响现有加密的发现，但尚不构成紧迫广泛威胁"。Cloudflare CEO 直言"用 RSA 或椭圆曲线的系统应假定受影响"。另有报道称 NSA 已要求两家暂停密码学研究、收拢到与其协调的小团队。既是最强的能力宣告，也是最强的管控信号。
https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/ ｜ https://daily.juya.uk/issues/2026-12-04/#25

**10. 资本继续涌向 Agent 与推理层：Cognition 估值 780 亿美元，Baseten 300 亿**
Cognition（AI 编程）完成超 30 亿美元融资，估值 780 亿，年化收入从 9 月近 9 亿美元增至超 14 亿，资金投向协作型 Agent 与软件安全。推理平台 Baseten 完成 30 亿美元 G 轮，估值 300 亿，NVIDIA 参投，ARR 增至上轮 3 倍、过去 12 个月净收入留存率超 400%。一级市场对"Agent 应用 + 推理基础设施"的定价已经脱离传统 SaaS 框架。
https://cognition.com/blog/cognition-at-78b ｜ https://baseten.co/blog/announcing-our-series-g

> 已跳过：Antigravity 设置搜索、Claude 更新日志页、Antigravity 港澳开放等低价值产品迭代；Step 5 Pro 仅披露预训练完成、信息量不足，未单列。
> 已标记 7833 为已读，当前无未读。
