
**橘鸦AI早报 · 2026-12-08 期摘要**
> 本期共 21 条，精选 10 条。整体主线：开源模型继续把开源做到极致（视频、ASR、多模态 embedding），Agent 生态开始推“上下文互通”标准，推理成本则从 HBM 转向 SSD。

---

**1. 阿里发布 HappyWan 视频模型：单次 45 秒、70 个参考输入**
单次生成时长从 30 秒提到 45 秒，参考输入最多 70 个（50 图、10 视频、10 音频都会计入），草图和白模可控制运镜，支持按时间戳改指定片段的人物、动作和数十种语言的台词，还能生成首尾帧并双向延长。此前该模型以 "Black Falcon" 代号在 Higgsfield Arena 盲测排名第一。**影响**：可控性和长时长同时提升，短视频和广告制作的实际使用门槛进一步降低；API 需申请，说明算力仍紧张。
https://daily.juya.uk/issues/2026-12-08/#1

**2. OpenAI、Notion、Microsoft、NVIDIA 发起 Interoperable Context 工作组**
四家联合推动跨 AI 工具、跨 agent 共享知识库、文档、指令和 Skills，承诺沿用并扩展 MCP、AGENTS.md、Agent Skills、Agent Plugins 等现有标准；对话历史、记忆等内部状态则保留在各自平台内。**影响**：这是把 "Agent 的上下文" 当公共基础设施来定标准，MCP 之后的第二层协议竞争开始；对开发者意味着工具迁移成本下降，对平台意味着锁定效应减弱。
https://interoperable-context.org/letter

**3. MiniMax 开源 MFlashKV：KV Cache 放 SSD，延迟与 HBM 持平**
加速器可直接读写 NVMe SSD 上的 KV Cache，降低每请求 HBM 占用。768 会话、MiniMax-M4 负载测试中，SSD 方案每 token 中位耗时 14.2ms，与全 HBM 持平；按官方估算国产 SSD 每 GB 单价比 HBM 低约 99.4%。已适配华为昇腾 950DT，也支持 Hopper 及更新架构。**影响**：长上下文推理的成本结构可能被改写，且明确向国产算力生态靠拢，是本期产业意义最大的一条。
https://github.com/MiniMax-AI/MFlashKV

**4. Mistral 开源多模态 embedding "Clipstral"（Mistral Multimodal Embed）**
12.4 亿参数，把图像、视频、多语言文本映射到同一 embedding 空间，支持跨模态检索、分类、去重；按原始分辨率处理图与视频，文本无长度上限。官方称在 40 亿参数以内的开放权重模型中图像与视频检索表现最佳，Apache 2.0，可在 Mistral Forge 上微调。**影响**：RAG 从纯文本走向图文视频混合检索的门槛被拉低，对做多模态知识库的团队直接可用。
https://huggingface.co/mistralai/Mistral-Multimodal-Embed

**5. Cohere 开源语音识别 Transcribe 2（20 亿 / 4.5 亿参数）**
两款均 Apache 2.0、可本地跑，支持 14 种语言含普通话，自动语种检测、词级时间戳、verbatim 与 clean 两种转录模式。官方称在 Open ASR Leaderboard 开放模型中排第一，7 组英文测试平均词错误率 4.39%（前代 6.26%）。**影响**：本地化中文 ASR 多了一个高质量开源选项，词级时间戳对字幕和对齐流水线很实用。
https://huggingface.co/collections/CohereLabs/cohere-transcribe-20

**6. Vidu S3 开源：数字人实时互动 + 视频实时编辑**
S3-Avatar 支持数字人实时聆听与回应，保持角色形象一致、动作流畅；S3-Editing 可实时换服装、换角色、换背景或加特效。官方称在消费级 GPU 上即可实时输出 1080p，已支持 vLLM-Omni 与 SGLang，权重在 GitHub、Hugging Face、ModelScope。**影响**：实时数字人从"演示 demo"走向可部署，直播和客服场景值得试。
https://github.com/shengshu-ai/Vidu-S3

**7. Gemini API 双利好：SSD 持久化缓存上线，速率限制拟提 3 倍**
缓存前缀移出内存后可加密存到 SSD 最多 12 小时、不另收存储费，命中 SSD 的输入 token 仍享比普通输入低 95% 的费率；DeepMind 工程师称全局缓存未命中次数已减少约一半。同时 Logan Kilpatrick 表示已要求团队把所有 Gemini API 速率限制提到 3 倍（仅限 API，不含订阅套餐额度）。**影响**：长系统提示、多轮 Agent 场景的账单会明显下降，Tier 1 用户被限流的抱怨有望缓解。
https://x.com/patloeber/status/2129906548365287800 ｜ https://x.com/OfficialLoganK/status/2129753628911308925

**8. Kimi Code 桌面端支持 Remote SSH**
文件读写与 Agent 执行全部在远程开发机上完成，本机离线、只要远端进程还在跑，已启动的任务就会继续；重连后可查看进度和结果。可自动识别本机 SSH 配置，一键导入已有模型配置；远端需装 Kimi Code CLI，插件和 MCP 只对本地项目生效。**影响**：coding agent 从"守着笔记本"变成"扔给服务器跑"，长任务场景的体验明显改善，也和 Claude Code、Codex 的远程化方向对齐。
https://mp.weixin.qq.com/s/S8GEbFD0q377eAZ1NaSvqA

**9. Anthropic 的 Claude Code 随机对照实验：项目多了，论文没多**
400 名社会科学研究者获赠 2 个月 Claude Code，560 人作对照。6 个月内获赠组启动的实证项目多 14%，更常用 AI 做数据清洗、分析和稳健性检验；但提交或公开的论文数量、以及 LLM 评分的质量均无显著差异。**影响**：这是少见的 coding agent 生产力硬数据：它加速"开始"，但没加速"完成"。对评估 AI 编程工具 ROI 的团队是一条关键参考。
https://anthropic.com/research/social-science-rct

**10. 两条值得留意的动向：DeepMind 曾做出自我改进 AI 后主动叫停；GPT 6.2 曾被美国政府推迟发布**
Ben Horowitz 转述 Hassabis 的话：团队一度做出能自我改进的 AI，随后暂停，理由是"有人类把关已能创造很大价值，眼下没必要推无人监督的全闭环"。另一侧，The Information 报道美国政府审查办公室曾令 GPT 6.2 Astra / Sol 推迟约一周发布，原因涉及安全防护及回答网络安全问题的意愿。**影响**：一条是技术路线的自我约束，一条是监管已实质介入发布节奏，两者共同说明前沿模型的"能不能发"正越来越多由非技术因素决定。两条均属转述或报道，未经官方确认。
https://www.youtube.com/watch?v=oXqDqllZfe5g ｜ https://x.com/leomschwartz/status/2130044583853674718

---
*已标记为已读。本期另含：Qoder 限时免费开放 MiniMax M4（12/8–12/12）、OpenCode Go 送 60 美元 Step5 额度、Google×Kaggle 免费 5 天 Agent 评估课（2027/1/25 开课）、Arena 安全榜预览（约 15% 运行给出实质有害帮助）、Nano Banana 3 传闻。*
