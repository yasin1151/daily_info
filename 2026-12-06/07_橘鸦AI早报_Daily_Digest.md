
**橘鸦AI早报 · 2026-12-05 期摘要**

本期共 19 条，以下按重要性筛出 10 条。

---

**1. Anthropic 公开 pretraining loss 曲线，图中含两款未发布模型**
Jared Kaplan 公开自家预训练 loss 曲线，回应 OpenAI 提出"按 loss 给模型能力设上限"的监管思路。图表里出现三款未发布内部模型，其中两款 loss（约 0.232 / 0.225）低于已发布的 Claude Fable 5.2，最低者是目前最强的内部部署模型。Kaplan 的核心反驳是：今年多数已发布 Claude 的训练算力都低于 1e26 FLOPs，loss 无法反映 RL 带来的提升，只卡预训练反而会逼实验室转向更难对齐的重度 RL。他主张改用"训练后整体能力 + 规避监控能力 + AI 加速研发程度"的组合指标。
影响：这是两大实验室第一次把"能力衡量标准之争"摆到台面上，也等于半公开了未发布模型的存在与相对位置。
https://www.anthropic.com/research/measuring-capabilities-pacing-frontier

**2. 阿里开源 Qwen4-35B-A3B：总参 350 亿、激活仅 30 亿**
Apache 2.0 协议，权重已上 HF 和 ModelScope。原生多模态 MoE，支持 104 万 token 上下文，可吃文本/图像/视频。官方称性能超过 Qwen3.8-27B，用约三分之一规模达到 Qwen3.8-Flash-Next 水平，量化后单卡可跑。Artificial Analysis 上 Intelligence Index 得 25 分，高于 Qwen3.8-27B 的 20 分。
影响：小激活参数 + 超长上下文 + 单卡可部署，是目前本地/边缘部署最有性价比的开源档位之一。
https://huggingface.co/Qwen/Qwen4-35B-A3B

**3. Amazon 开源时间序列模型 Chronos-3，可用自然语言引导预测**
Apache 2.0 开放权重，Tiny 到 Large 五种尺寸。新增两项能力：用自然语言描述节假日、部署计划等背景来引导预测；可直接预测指定区间的总和/最大值/最小值。Large 版在 fev-bench、GIFT-Eval、TIME 三项基准排第一，Base 版在 90% 任务上超过 Chronos-2。暂不支持微调。
影响：时序预测从"喂历史数据"变成"喂业务背景"，对运维容量规划、零售补货这类场景直接可用。
https://huggingface.co/amazon/chronos-3-base

**4. Google 搜索全球推送 Gemini 4 Neon**
面向 AI Pro / Ultra 订阅用户，在 AI Mode 的模型下拉菜单里切换。截图显示菜单分三档：4 Neon = Deeper analysis，4 Hydrogen = Everyday help，4 Carbon = Most complex work。
影响：Google 把模型分档做成了明面上的产品选择，模型能力差异第一次直接暴露给普通搜索用户。
https://x.com/Google/status/2128672364518887798

**5. Claude Code 桌面版更新：可代写 CLAUDE.md、可给运行中 subagent 发消息**
付费订阅下，Claude 能为本地文件夹起草并编辑 CLAUDE.md；本地会话设 /goal 后会出现卡片解释未达成原因；运行中的 subagent 可接收新指令（此前只能等它跑完）。另有图片前后对比、快捷键自定义、浏览器/终端/侧边聊天缩成角落小窗，Windows 建 worktree 快约 35%，无文件夹也能开会话并预览生成的页面/图片/PDF。
影响：subagent 从"一次性任务"变成"可中途干预的进程"，这是 agent 工作流里很实质的一步。
https://x.com/ClaudeDevs/status/2128934718662172914

**6. Gemini API 配额等级升级改为立即生效，缓存命中率提升超 10%**
Logan Kilpatrick 宣布配额 tier 升级不再需要等待；缓存改进让多数场景命中率提升 10% 以上；下周还将为符合条件客户推出 10 分钟内完成的速率限额提升。
影响：对做生产环境的团队，扩容审批延迟和 rate limit 是两个最常被吐槽的点，这次一起动了。
https://x.com/OfficialLoganK/status/2128985771411673205

**7. 腾讯公开 Hy4 的 416 次数学推理轨迹，并开源证明 Agent HyProver**
52 道数学开放问题、416 次运行，含失败尝试（公开版有删改）。HyProver 接入 Hy4 后额外解决 13 道问题。其中一个几何断层学悬置 65 年的问题被给出否定答案，HyProver 进一步解决了其一般维数和加权弦函数版本。HYM140 评测集上 Hy4 单次通过率 26.4%，平均每题成本 4.81 美元。
影响：把"失败轨迹"一起开源是罕见的做法，对研究 RL 与 proof agent 的团队价值高于只看成功案例。
https://github.com/Tencent-Hunyuan/Hyra-results/releases/tag/hym140-hy4-trajectories

**8. OpenAI 三条财务/组织信号：营收掉队、IPO 转向、广告收入翻三倍**
WSJ 称 OpenAI 截至 11 月底年化营收约 500 亿美元，与两个月前基本持平，Q4 落后内部目标，主因 GPT-6.2 市场反响平平。总裁 Greg Brockman 内部备忘录称，为筹备明年 IPO，将用"未来营收现值"取代周活作为最重要指标，同等条件下优先做能更快变现的项目，同时明确免费/低价档不会取消。广告业务年化收入已达 30 亿美元（三个月前 10 亿），年底前将继续扩大 ChatGPT 广告投放。
影响：增长引擎从"用户规模"切到"变现速度"，广告会成为 ChatGPT 体验里越来越重的部分；GPT-6.2 反响平淡这一点值得单独留意。
https://www.cnbc.com/2026/12/04/openai-tells-employees-it-must-lean-into-the-pressures-of-being-public-company.html

**9. 火山引擎整治 Seedance API 转售：有群众被骗 700 余万元**
收到警方协查通知，有人因购买非官方渠道的 Seedance API 被骗 700 余万元。已对北京溪竹畔、绵阳星算纪等五家公司采取限流、封号、违规索赔及诉讼（声明这五家与涉诈案无关），过去半年追责 100 余起 API 转售行为。
影响：中转 API 站点的资金与数据风险已经从"可能"变成有具体金额的案例，接第三方中转的需要重新评估。
https://mp.weixin.qq.com/s/Old1QPZrzRpDMqKMdN1uow

**10. 扣子 12 月 11 日升级为 TRAE 轻量版**
网页、客户端、App 同步换名换标识，并入 TRAE 产品体系。原有功能、权益、工作区数据不变，已部署服务和 API 地址不受影响。coze.cn → lite.trae.cn，扣子编程 → code-lite.trae.cn，旧域名过渡到 2027-01-07。个人版新套餐为会员 Lite/Pro/Pro+/Ultra，绑定 TRAE 账号后两端积分合并通用。
影响：字节把低代码 agent 平台收进 TRAE 品牌，跟 Cursor/Claude Code 那套"IDE 为中心"的叙事正面对齐。
https://docs.coze.cn/coze-brand-upgrade-for-personal

---

**一句话判断**：本期真正的技术增量在 Qwen4-35B-A3B（单卡可跑的长上下文多模态 MoE）和 Claude Code 的 subagent 中途干预；叙事层面则被 Anthropic/OpenAI 的"能力衡量之争"和 OpenAI 的 IPO 财务压力占据——后者意味着接下来一年 ChatGPT 的产品决策会更偏向变现而非体验。

（已标记 7860 为已读）
