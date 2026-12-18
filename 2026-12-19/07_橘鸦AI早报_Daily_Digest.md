
**橘鸦AI早报 · 2026-12-18 期｜中文摘要**

本期主线：**Anthropic 把 Claude 推去做科研假设生成**、**编程 Agent 全面向桌面端和团队版集中**（Replit 收购 Cline、Perplexity 和 Raycast 入场）、以及**AI 公司融资开始遇阻**。

---

**1. Anthropic 公开 Claude 提出的数百项生物学猜想，并投入 1 亿美元供科学家验证** ⭐
Anthropic 上线开放目录 Claude Conjectures，首批公布分子生物学猜想。团队先用其内部模型 Model 4 研究了 7 周，换成 Model 7 后，**约 75% 最终入选的猜想是在随后 4 周内被找到的**；在相同输出 token 下，被评为最高两档的研究线索数量增至约 10 倍。其中一个例子是 Claude 在查找鲨鱼盐腺相关基因时，注意到一组此前被忽视、在鲨鱼鼻腔中高度活跃的基因，并据此提出对鲨鱼灵敏嗅觉的解释。Anthropic 称，已有 4 项猜想取得初步实验支持（其中一项涉及动物体内可能存在的自剪接蛋白）。资助总额最高 1 亿美元，个人项目首期资助 12 万美元，并另提供 10 万美元的 Claude 额度。
*影响：这是把「AI 做科研」从演示推进到「AI 出题、人类做实验」的产业级样本，也是在给下一代模型能力找可验证的产出指标。官方同时承认目录中可能有错、也可能已有重复结论。*
https://www.anthropic.com/conjectures

**2. Mistral 联合 NVIDIA 发布 Mistral 5 Flash、Nano 预览版，开放权重**
Nano 总参数 95.2B、激活 6.7B；Flash 总参数 422.1B、激活 24.1B。两款模型均支持百万上下文、图文输入和工具调用；Flash 主打编程和 agent。两家公司通过 Nemotron Coalition 联合预训练，再由 Mistral 做后训练，模型已上线 Hugging Face。
*影响：欧系阵营用「开放权重 + 超长上下文」抢占 agent 市场，Mistral 与 NVIDIA 的捆绑也进一步说明算力和模型的联盟正在固定下来。*
https://mistral.ai/news/mistral-5/

**3. 编程 Agent 出现分化和整合：Replit 收购 Cline，Perplexity、Raycast 发布编程 Agent，OpenCode 桌面版用原生重写**
- **Replit 收购 Cline**：Cline 全体团队加入 Replit，Cline 继续以 Apache 2.0 许可开源，但**账号停止新注册，ClinePass 只可用到 2027-01-15，订阅不再续费**。Replit 明确表示，收购目的是补上「本地部署」能力。
- **Perplexity for Engineering**：支持在本地、远程和云端执行任务，可在同一任务中切换模型，或让两个模型分别编写和审查代码；Teammates 在笔记本合盖后仍继续运行长任务。
- **Raycast Agents**：在同一应用内使用 Claude Code 和 Codex，每个任务使用独立 worktree，可逐项审查并直接合并 PR，还能把成果生成链接分享给同事。
- **OpenCode Desktop**：弃用 Electron，用原生代码重写，支持 macOS、Windows 和 Linux。
- **Claude Code 桌面版**：任务进行中可随时回复消息，不打断当前执行。
*影响：这一周的方向是编程 Agent 从 CLI 转向桌面端和团队协作，领先者的优势正在从模型能力转到工作流和团队管理能力上。*
https://cline.bot/announcement ｜ https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering ｜ https://www.raycast.com/agents

**4. 美国四州总检察长起诉 OpenAI、DeepSeek 等多家 AI 企业，要求暂停高风险模型开发**
4 个州在罗德岛联邦地方法院起诉多家美国和中国 AI 企业，请求法院在第三方监督机制确认安全前**暂停高风险模型的开发和发布**，理由是这些模型缺乏适当安全防护，可能让政府机构、基础设施和居民面临网络攻击风险。OpenAI 强调已加强模型测试环境和独立评估；Anthropic 表示赞同政府监管和独立评估，但不同意指控。
*影响：监管手段从「立法和行政令」转向「民事诉讼」，并且首次把中国模型列入被告；这是今年最值得跟踪的一条法律风险线。*
https://www.cbsnews.com/news/states-sue-ai-companies-high-risk-ai-openai-anthropic-google/

**5. 融资面开始分化：Anthropic 洽谈约 170 亿美元购买 NVIDIA 芯片，OpenAI 扩大授信却被部分银行抵制**
Anthropic 与 Blackstone、Apollo、高盛洽谈约 170 亿美元融资，用于购买 Nvidia 芯片，属于 NVIDIA 的 AI 基础设施融资计划；该计划目标是撬动 5000 亿美元以上，交易可能在新年敲定。与此同时，路透社称 OpenAI 在计划上市前想扩大循环授信额度，**部分银行因不愿再增加对 OpenAI 的信贷敞口而抵制**。
*影响：市场对两家头部 AI 公司的风险定价开始出现差异：一家能拿钱买算力，另一家想拿钱被银行犹豫，这比任何基准测试成绩都更能说明市场风向。*
https://www.bloomberg.com/news/videos/2026-12-17/anthropic-seeks-17-billion-for-nvidia-chips-sources-video

**6. Google 将 Antigravity CLI 升级到 1.6.0，新增 Agent View**，火山引擎也发布全托管 Agent 平台
Antigravity CLI 新增 Agent View，将会话列表与当前对话并排展示，支持搜索历史消息、预览更新和处理命令审批，也可查看云端 Remote Agents 会话；多个终端可以共享同一本地服务器上的实时会话状态，用户断开连接后任务仍在后台运行。火山引擎的 Managed Agents 支持把本地已跑通的 Agent Loop 不改写即迁移上云，并提供托管运行、跨会话长期记忆、运行看板，公测已服务超 1 万家客户、累计 1000 万 Session。
*影响：Agent 执行环境的竞争重点转到「并行会话管理 + 断线后继续运行」，也就是可靠性工程，而非更擅长写代码。*
https://antigravity.google/blog/agent-view-in-antigravity-cli/ ｜ https://mp.weixin.qq.com/s/MvQ2vfJhgR0aFXB6tz2-pg

**7. 腾讯混元 Hy Image3.5 正式版**
正式版提升了文生图的可控性和多轮编辑的一致性：新增视觉指代（框选、涂抹、箭头、草图或文字指定修改区域）、透明图与高精度抠图、组图生成；单次最多支持 5 张参考图、输出分辨率最高 2K；还可把成品拆解为深度图、法线图、实体遮罩和透明图，供智能体做可交互的电商或游戏分镜。腾讯内部盲测显示能力较预览版提升超 30%，但也承认在指令遵循和美感上仍落后于 GPT-Image 2.6-sunburst-max 级闭源模型。中国区 2K 输出每张 0.20 元。
*影响：国产图像模型这次的差异点在于把「图层拆解」做成能力，面向可交互资产的生成比单纯提高画面质量更具竞争意义。*
https://hy.tencent.com/research/hy-image35

**8. Arm 与 Anthropic 推进 Model Hardware Standard（MHS），让 agent 直接操作物理设备**
双方与 HHMI Janelia 研究校区合作推进 MHS，Arm 将 Device Connect 引入该标准，使 agent 能了解设备功能并协调网络设备；设备所有者可设置连接和操作权限，设备自身也会执行安全限制。目前处于研究预览阶段，合作方正准备开源。
*影响：这是把 MCP 的思路从软件工具延伸到硬件，标准归谁掌控，可能比谁家机器人更先进更关键。*
https://www.anthropic.com/news/model-hardware-standard-arm

**9. OpenAI 与 Google 在「AI 科研资助」上正面对齐：2 亿美元疾病计划 vs. Google.org 科研启动基金**
OpenAI Foundation 启动高负担疾病计划，初期承诺 2 亿美元，首批聚焦结核病（希望把疗程从 6–18 个月压缩到 4 个月内）和新生儿死亡监测；2027 年扩至其他疾病。Google.org 则设立科研启动基金，向 9 家机构提供资金、算力和工具，**明确理由是「模型提出假设已经足够快，实验资源成了瓶颈」**，项目包括癌症风险、难治性肿瘤、抗病香蕉、罕见儿童脑病、mRNA 疗法等。
*影响：纯资金资助还是算力加工具的资助，是在验证第 1 条那条逻辑：假设生成过剩之后，谁掌握实验验证能力，谁就掌握瓶颈。*
https://openaifoundation.org/news/high-burden-diseases ｜ https://blog.google/company-news/outreach-and-initiatives/google-org/research-activation-fund/

**10. 还有几项值得记录的信息（简短版）**
- **Thinking Machines Lab 的 Inkling Interaction 在美国开放免费试用**：能判断何时插话，并在对话期间并行处理多项任务；年满 18 岁并验证支付方式后，每天最多 15 次、每次最长 6 分钟，生成内容不可导出；Interaction API 仅向少数伙伴开放预览。实时交互模型从演示走向有限开放。
https://thinkingmachines.ai/news/inkling-interaction/
- **Meta 发布音乐分离模型 DeFormer，采用 CC BY-NC 4.0 许可**：把立体声歌曲拆成 12 条音轨，论文版有 1.558 亿参数，在 12 类目标上的平均 cSDR 为 6.59 dB，比最强基线高 1.06 dB。代码和权重已开放，但仅限非商业用途。
https://github.com/facebookresearch/DeFormer
- **Physical Intelligence 发布机器人基座模型 π1**：采用动作原生多模态预训练，能按食谱备菜、反复调整意式浓缩咖啡的研磨度、组装电子元件，并能在执行过程中处理失败。
https://pi.website/blog/pi1
- **GPT-6.3 Astra (Medium) 在 Arena 开放 72 小时 Direct Mode 限时测试**（Battle 和 Agent Mode 原本已可用）。
https://x.com/arena/status/2133653364080771423

*已跳过：Claude 多 Google 账号连接、Pillowfort 扩至 63 国、Muse Realtime Voice 开放 API 等常规产品更新。*
该期已标记为已读（文章 8177）。
