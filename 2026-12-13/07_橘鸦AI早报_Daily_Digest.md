
**橘鸦AI早报 · 2026-12-12 期 摘要**

---

**1. OpenAI 发布 GPT-6.3 Astra，首次原生支持音视频理解**
新旗舰相比上代重点提升编程、视觉设计和专业领域工作，在代码迁移、命令行编程、科研、法律金融分析等官方基准上领先，单任务平均成本显著低于竞品（通用能力和部分前沿编程测试略逊，但成本优势明显）。首次把声音作为 token 直接处理，可识别语气与背景声；视频通过 video_read 工具按需对关键片段提高采样帧率。Codex 与 Responses API 同步上线 persistent mode，单轮任务最长跑 24 小时，复杂数学与内核测试提升明显，但 token 花费会涨。API 定价：输入 8 美元/百万 token、缓存 0.4 美元、输出 40 美元，速度提升 25% 不变价，但不开放 Pro/Ultrafast 模式。订阅额度提至 3 倍。
值得注意：模型能力评估的重心正从单个 prompt 的问答质量转向能否长时间连续干活，而成本下降和 24 小时连续运行让 Agent 类产品的经济模型开始成立。
https://daily.juya.uk/issues/2026-12-12/ ｜ https://openai.com/index/introducing-gpt-6-3-astra/

**2. Codex 为订阅用户重置一次额度**
Codex 负责人 Tibo 借 OpenAI 成立 11 周年和 Astra 额度提升之机，在太平洋时间 12 月 11 日 20 时前给所有订阅用户重置一回用量。对重度用户是即时利好，也说明官方在用额度缓冲新旧模型切换期的抱怨。
https://x.com/thsottiaux/status/2131494304573215049

**3. Thinking Machines 开源 Inkling 2 Mini Base**
26.4B 总参 / 5.4B 激活的多模态基础模型，文本+图像输入、文本输出，训练上下文最高 512K，Apache 2.0 权重可下载，Tinker 支持 LoRA 微调。明确说这是给研究者做性格、对齐、后训练实验用的底座，未经安全后训练、不建议直接当聊天产品上线。对做过 alignment / persona 实验的团队来说，这是少见的"可合法改造"的公开权重。
https://thinkingmachines.ai/news/inkling-2-mini-base/

**4. MiniMax 内部模型 MIM 小范围内测，承认公开版被"阉割"**
MiniMax 向受信任的机构、企业和研究者开放 MiniMax Internal Model，并直言公开的 M4 正式版出于防滥用考虑限制了部分前沿能力，MIM 则保留这些能力。需审核 + 身份核验，国内企业/机构/个人研究者分开申请。
这是国内厂商第一次公开把"能力分级发布"讲得这么直白，等于承认存在两套能力水位；对做敏感场景或安全研究的团队是渠道，对普通开发者意味着公开 API 会长期弱于内部版。
https://platform.minimax.cn/activity/MIM_Companies_Institutions

**5. 商汤开源 SenseNova-Realita：单图生成可实时控的连续数字人**
单张参考图生成连续音视频，能用语音或文本实时指挥角色动作，24fps 下动作指令最快每 17 帧刷新一次；官方称一次初始化可连续生成 24 小时以上且无视觉漂移。LightX2V 加速下 8 张 RTX 5090 跑 768p 达 25.34fps。权重+代码开源，另有 API。
"长时间不漂移"是数字人落地直播/客服的真正门槛，这条比参数更有信息量；但 8 卡 5090 的硬件门槛决定了它短期内是工作室方案，不是个人玩具。
https://github.com/OpenSenseNova/SenseNova-Realita

**6. DeepSeek 开放平台支持按项目设月度预算**
新增"项目"入口，同一项目下所有 API Key 共用一笔月度额度，用量页可按项目看开销。对多应用团队是刚需补齐——此前只能按 Key 粗粒度管钱，Agent 类应用容易半夜烧穿账单。
https://platform.deepseek.com

**7. DeepSeek Harness v0.3.0-alpha.1 新增聊天模式**
可登录 DeepSeek 账号导入官网历史对话（或上传导出 ZIP），默认最多导入最近 1000 条，之后不会自动同步。聊天模式支持思考与联网搜索、可查思考过程和搜索记录，但明确不读写工作区文件、不执行命令；要动文件得切标准模式，且导入的会话发出第一条消息后就锁死模式。
取舍很清楚：把"聊天"和"能动手的 Agent"分开，降低误操作风险，代价是切换不灵活。
https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-alpha.1

**8. Pi 的配套商业服务 Radius 转正，开始收会员费**
Earendil 为开源编程 Agent 工具 Pi 做的 Radius 结束内测。首款产品 Radius Inference 是 Pi 原生推理引擎，经 OpenRouter 提供语言/图像/决策模型，支持在 Pi 内建虚拟模型、配路由规则和预算管控。月费 15–195 美元分档，每消费 5 美元额度送 1 美元，也支持按量。
开源 Agent 工具"免费本体 + 托管推理加价"的商业模式又添一例，和 Cursor/Copilot 的路径不同，赌的是用户愿意为路由和预算控制付费。
https://radius.earendil.com/pricing

**9. Meta 推出长周期 Agent 评测基准 PSIVal**
模拟数周到数月日常生活，37 个场景，考察 agent 能否记住并跟进用户交代的事、适应变化、并在评分中计入隐私与权限处理是否得当。测试中 5 款 Muse 模型中最好的一款平均通过率仅 27.6%。场景、评分器和测试记录对训练团队隔离，防污染。
27.6% 这个数字本身就是结论：目前所谓"长期记忆型助手"在真实生活节奏下还远没及格，而业界此前常用的短对话 benchmark 完全测不出这个问题。
https://research.meta.ai/blog/psival

**10. OpenAI 在中国设立首家全资子公司**
据《财经》，注册主体为奥链（上海）供应链管理有限公司，落在上海自贸区，认缴资本 50 万元，由 OAI International, Inc. 100% 持股，经营范围含供应链管理、软件开发、货物进出口、电子产品销售。ChatGPT 服务本身仍未对大陆开放。
经营范围和"供应链"这个名字暗示的是硬件/合规通路而不是模型服务落地，象征意义大于业务意义。
https://zhidx.com/p/619606.html

---
**速览**：ACE-Music-V1-Flash 开源，本地生成最长 10 分钟歌曲、30 种语言演唱，8GB 显存笔记本可跑，RTX 5090 约 4.4 秒出第一段声音（权重为社区许可，部分商用需授权）；OpenCode 上线订阅赠礼功能；Anthropic 联创 Tom Brown 宣布把个人股份赠给约 2000 万名 2022–2026 年出生的美国儿童。

*本期偏重模型发布与开发生态，产品侧只有收费模式变化，无重大新应用。*
