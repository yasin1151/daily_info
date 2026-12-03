
**橘鸦AI早报 · 2026-12-03（第 30 条）**

**1. Google 发布 Gemini 4 Live 与 Live Translate**
对话模型的首次出声延迟从上一代的 1 秒以上降到 **0.39 秒**，即使后台还在处理复杂任务也能持续对话；语音翻译模型支持 70 多种语言，开始翻译的等待时间从 3 秒以上降到 2 秒以内。两款模型已接入 Gemini Live API，单价与上一代持平，并同时提供给 Gemini Live、Search Live、Google Translate、Google Meet 使用。实时语音交互的延迟大幅降低后，日常对话和同声传译才真正具备可用性。
https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/

**2. 智谱上线 GLM-5.4 API**
这是智谱首款采用 Loop Transformer 架构的旗舰模型，已上线智谱开放平台、Vercel AI Gateway 和 OpenRouter。定价为每百万 tokens 输入 8 元、输出 28 元，与 GLM-5.3 持平；GLM Coding Plan 的周限额额度提升到 5.3 的 1.5 倍。也就是说，**架构升级但价格没有上涨，编码场景的额度反而增加**，这是针对 Claude Code 和 Codex 用户的一次定向吸引。
https://docs.bigmodel.cn/cn/guide/start/pricing

**3. Subquadratic 发布 400 万 token 上下文的 SubQ Savant**
基于自研稀疏注意力算法 SSA，可以直接对整个代码库、海量文档和 agent 完整历史进行推理。官方数据显示：在 400 万 token 上下文下，RULER 得分 92.6%，首 token 等待时间 45 秒，DeepSWE 得分 66.4%。定价较低，每百万输入 0.10 美元、缓存输入 0.01 美元、输出 0.50 美元。**上下文长度不再是主要问题，超长上下文下检索精度不下降才是关键**；45 秒首 token 意味着它适合批处理，不适合聊天。
https://subq.ai/introducing-subq-savant

**4. Claude Code 把 1M 模型的自动压缩阈值默认下调到约 400K**
覆盖 CLI、`-p` 和 SDK 运行。此前长对话要到约 967K 才触发压缩，导致用量过高；现在默认在 400K 就压缩。用户可用 `/autocompact 1m` 保留完整 1M 窗口。团队成员 Lydia Hallie 解释：压缩会把整段对话替换为摘要并让缓存失效，但缓存写入费只针对摘要本身。**对经常使用 1M 上下文的用户来说，这是一个不太容易察觉的限制**，长文档或大仓库任务可能需要手动改回。
https://code.claude.com/docs/en/changelog

**5. 阿里 Qoder 发布 QBot：7×24 云端 AI 团队**
用户在对话中说明目标和交付要求，QBot 会拆解工作、调用云电脑执行；需要澄清或授权时回到对话确认；同一账号可以创建多个 QBot 按职责分工。**电脑关机后云端任务继续运行**，需要本地环境时可委派给已授权且在线的设备。订阅用户可在 12 月 17 日前领取 1000 Credits。从“IDE 里的助手”转向“云端常驻的同事”，这是 Agent 产品形态的关键一步。
https://forum.qoder.com/t/introducing-qbot-a-24-7-ai-team-that-completes-tasks-on-its-own/14445

**6. AWS 两条合作线：Claude 首次支持本地部署 + Managed Agents 公开预览**
企业可通过 AWS AI Factories 在自有数据中心运行 Claude，推理和输入输出数据全部留在本地，基础设施由 AWS 部署运营，可用 Opus、Sonnet、Haiku。同时 Claude Managed Agents for Amazon Bedrock 开放预览，agent 的 bash、文件编辑等工具运行在用户自己的 AWS 账户内，预览期不加价，覆盖 14 个区域。**Anthropic 同时解决两个关键限制：数据合规（本地化）和 agent 托管（托管化）**，对企业客户至关重要。
https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories

**7. Jeff Dean 的 Discovery Loop 完成 12 亿美元种子轮**
公司 8 月才创办，现 43 人，已运行超 5000 次自动化改进循环。由 Radical Ventures、Khosla Ventures 领投，Lightspeed、Kleiner Perkins、Doerr Capital 和 Alphabet 参投，另有 200 多名个人投资者。方向是“帮助研究人员和工程师解决复杂问题的 AI 系统”。**种子轮 12 亿美元在 AI 史上属于罕见量级**，值得关注的是 Alphabet 也参与投资，说明 Google 在押注自己体系内的下一步方向。
https://www.discoveryloop.com/blog/our-seed-round/

**8. OpenAI 将 Dots 推向全球 Plus 用户并首次进入欧洲**
覆盖欧洲经济区、英国、瑞士，Pro 与全部 Business 套餐已覆盖，Enterprise 默认启用，Plus 版由 GPT-6.2 Sol 驱动。新版手机端新增可查看后台任务的活动视图；获得授权后，Dots 可以使用密码管理器登录网站，美国 Plus 和 Pro 用户还能用 ChatGPT Wallet 确认结账；Enterprise 免费试用至 2027 年 1 月 13 日。**主动式助手开始具备实际操作权限**，从“回答问题”转向“替你执行操作”，隐私和授权边界会成为接下来的争议点。
https://openai.com/index/bringing-dots-to-more-people-in-chatgpt

**9. 蚂蚁百灵以 MIT 协议开源 6B 图像分层模型 Ming-Image-0.2-Design-Layer**
能把平面图片转成可编辑的 RGBA 透明图层，还能按语义和遮挡顺序把角色插画拆成身体与服饰部件，直接用于 2D 绑定和动画；另有边界框引导分解，按坐标框提取指定物体而无需重写提示词。权重已在 Hugging Face 和 ModelScope 上。**对 2D 动画和游戏美术流程的实用性很强**，以 MIT 协议开源比多数“仅研究可用”的图像模型更宽松。
https://huggingface.co/inclusionAI/Ming-Image-0.2-Design-Layer

**10. 传闻：Claude Opus 5.6 与 Sonnet 5.6 灰度测试结束，临近发布**
爆料者 Token Gremlin 称两款模型经过多轮反馈和多个 checkpoint，似乎已准备好发布，日期可能比以往更近，据传获得访问权限的合作伙伴已在录制评测。**尚未官方确认，仅作前瞻参考**。同期 Google DeepMind 成员表示，外界预期的 Gemini 新动作不会在 12 月 2 日推出，“但很快就会来”。
https://x.com/TokenGremlin/status/2128084881066340855

---
其他：Google 将 Gemini Tasks 免费开放扩大至 190 个国家和地区；腾讯混元单日调用量达 100 万亿 token，Hy4 flash 在 WorkBuddy 免费一个月；字节 PICO Space Pro 发布，配 Seedance Space 沉浸视频生成模型（15999 元起）；韩国 12 月 15 日推出免费“全民 AI”。已标记该期已读。
