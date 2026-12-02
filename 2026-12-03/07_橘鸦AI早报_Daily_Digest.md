
# 橘鸦AI早报 · 2026-12-02 摘要

**今日主线：开放权重模型的竞争全面升级。Amazon 首次自研万亿级开放权重模型，百度、DeepMind、AgentScope 同一天开源多个模型；算力侧则出现 DeepSeek 为昇腾做推理优化、NVIDIA 与 Cerebras 联合的两项重要动向。**

---

## 一、要闻

**1. Amazon 发布首个自研开放权重模型 Ergo，主攻软件工程和长程 Agent**
采用混合专家架构，总参 1.1 万亿、激活 550 亿，支持 100 万上下文、128K 输出。它与自研 Trainium3 芯片协同设计，Bedrock 上输出超过 400 token/s，Turbo 模式可达到 2200 token/s。定价为每百万输入 1 美元、输出 3 美元（缓存输入 0.03 美元）。官方称 7 项编码基准居美国开放权重第一，DeepSWE 74.2%、FrontierSWE v2 31.5%；单个 SWE 任务 14.3 分钟、1.41 美元，比 Kimi K3.1 Pro 快 50%、便宜约 10%。
**影响：** 这是 AWS 从“模型分销商”转向“自研模型供应商”的关键一步，而且从第一天起就提供 vLLM/SGLang 支持、MXFP4/8 与 BF16 权重，直接针对企业私有部署。需注意两个限制条件：连续 12 个月营收超过 2000 万美元的托管业务必须另签约，且目前只支持文本模态。
https://www.aboutamazon.com/amazon-ergo ｜ https://huggingface.co/Amazon-FMR/Ergo

**2. Antigravity 重置 Gemini 配额，同时收紧第三方调用边界**
Varun Mohan 宣布为所有用户重置 Antigravity 的 Gemini 配额，且已完成；同时 Gemini 3.8 Flash、Argon 等模型退出该平台，算力集中到 Neon 系列。配套更新的服务条款第 6 条明确：允许通过 ACP 包装、作为其他 harness 的 subagent/tool、headless 运行 CLI 或是使用受支持扩展机制来调用**未修改**的 harness；禁止在官方运行环境外使用 OAuth token、绕过运行环境充当原始模型代理、共享个人额度。违规只暂停该服务权限且可申诉，不影响 Google 账户。团队成员 Rody Davis 补充四条要求：不得修改二进制、只用 ACP 或 `-p`、不得调内部 API（查用量改用 `agy -p "/usage"`）、不得合用账户。
**影响：** 这相当于正式承认”把 Antigravity 当 Claude Code 的替代外壳来用”的用法合法，但同时禁止出售或滥用额度的做法。对搭建第三方 Agent 框架的人来说，ACP 是唯一合规接入方式。
https://antigravity.google/terms/

---

## 二、模型发布

**3. OpenAI 推出网络安全专用模型 GPT-6.2 Cyber，并扩大与 AWS 合作**
符合条件的客户可通过 OpenAI API、Codex 和 Amazon Bedrock 抢先使用，关键服务行业的网络安全用途可申请最高 2500 万美元 AWS 额度。在 Bedrock 上，GPT-6 Cyber 通过 Daybreak Red 提供，GPT-6 Sol、GPT-6 Luna 通过 Daybreak Blue 提供。
**影响：** 安全领域是模型厂商最容易做出“能力差异化和高溢价”的垂直场景，OpenAI 显然在效仿 Anthropic 走专用模型、走企业采购、并与云厂商捆绑的路子。
https://openai.com/business/partners/aws

**4. 火山引擎发布豆包语音合成 Seed TTS 3.0：在文本中写标签来控制情绪**
原生支持 80 多个控制标签，在文本里写方括号标签就能控制每句话的情绪强度、气息状态、停顿节奏和发声方式。提供极速复刻和精品复刻两套方案，1000 多个官方音色，支持超过 100 种语言和 17 种中文方言，同一音色可跨语言使用，不必重录。定价每百万字符 20 美元，已上线即梦、剪映、LibTV、TapNow。
**影响：** TTS 的竞争点从“像不像人”转向“能不能精细控制”。标签化控制让配音工作流可以写成脚本自动生成，对短视频和有声书生产环节来说，是直接提效。
https://mp.weixin.qq.com/s/WRy4-LvJyKC5DBqgYq0LdQ

**5. 百度开源 ERNIE Unlimited SVG：把图片、PDF、CAD 图重建成可编辑分层矢量**
先识别对象、轮廓、颜色和元素关系，再逐笔重建为带精确坐标和独立图层的 SVG，每个元素保持可编辑。基于 DeepSeek-OCR，每 token 激活约 0.5B，可本地部署，官方称生成超过 1 万 token 仍保持实时速度。明确不限于徽标图标，可处理复杂版式 PDF、CAD 图纸、建筑蓝图、平面图。
**影响：** 这是被低估的一个方向：设计稿和工程图“可编辑化”的市场比生成图更大、更刚需。以 0.5B 激活量做到本地实时，意味着普通工作站就能运行。
https://github.com/baidu/Unlimited-SVG

**6. Google DeepMind 开源 CellGemma：预测细胞对药物和基因干预的反应**
基于 Gemma 4 E4B，以 Apache 2.0 开放权重，预测人体细胞对小分子药物、CRISPR 干预、细胞因子和临床治疗的反应，单张工作站 GPU 即可做虚拟筛选。32 项留出评测中恢复了 49% 的可实现生物信号（均值基线 33%）。与宾大等合作虚拟筛选近 2 万个基因、1.5 万个化合物，实验发现部分化合物能提高甲状腺癌细胞表面 GPNMB 表达、增强 CAR-T 杀伤效果，且效果因细胞系而异。官方限定研究用途。
**影响：** 开放权重模型第一次真正进入生物实验闭环，并能产出湿实验可验证的假设。科研机构也能使用，这是它相对闭源生物模型的关键差异。
https://huggingface.co/google/cellgemma-e4b

**7. AgentScope 开源决策模型 Piccolo，27B-VL 登顶视觉决策榜**
覆盖 0.8B 至 27B 的多模态模型。给定当前状态、问题和候选项，返回程序可直接消费的结构化判断和候选概率，面向工具审核、上下文筛选、数据工作流和交互游戏。通过 Agentic Data Engineering 和递归自我改进协同优化模型与数据；27B-VL 以 75.59 分登顶 Decision Index Vision Full。研究称针对性数据策划能让 4B–9B 模型在特定工作流媲美 27B 基线。Apache-2.0，已集成 QwenPaw。
**影响：** “小模型在特定工作流中媲美大模型”这句话如果成立，Agent 里那些高频、低复杂度的判断（是否调用工具、选哪个上下文）都可以用 1B 级模型跑，成本会低一个量级。这是 Agent 成本结构里最值得关注的一块。
https://github.com/agentscope-ai/Piccolo

---

## 三、开发生态与产业动态

**8. 深度求索开源 DeepInfer 昇腾生产级推理代码**
对核心算子、通信与内存管理、推理流程与任务调度做了系统性优化，官方称在昇腾平台达到全球第一梯队的低延迟和经济性，已在生产环境承接 DeepSeek V4.1 Flash 的大规模流量。数据：平均 98K token 输入下，P50 首字时延 277ms，单流输出 138 token/s，按闲时价格折合每卡每小时收入 118 元。
**影响：** 这是国产算力生态目前最缺的一环：不是“能跑”，而是“生产级、且性能数据公开可对照”。开源推理栈加上公开的 QPS 和时延数字，比任何适配声明都更有说服力。准备上昇腾的团队可以直接拿这套代码作为基线。
https://github.com/deepseek-ai/DeepInfer

**9. NVIDIA 与 Cerebras 达成多年战略合作：分离式推理加速 Agent**
首个方案由 GB300 NVL72 负责处理提示词、Cerebras CS-3 生成 token，NVIDIA Dynamo 通过缓存感知路由、缓存分层和请求调度协调两个阶段。2027 年路线图扩展至 Vera Rubin NVL72 与 CS-4/CS-5，双方还在探索 NVLink Fusion、MGX 机架架构与 attention–FFN 分离。
**影响：** Prefill 和 decode 拆到不同硬件上，说明“一台机器跑完整个推理”的假设正在被放弃。Agent 场景的长上下文、高频工具调用正好放大了 prefill 成本，这种拼接方案在 2027 年可能成为主流架构。
https://investors.cerebras.ai/news-releases/news-release-details/cerebras-and-nvidia-collaborate-accelerate-agentic-inference

**10. Artificial Analysis 推出独立 AI 安全指数，Claude Fable 5.2 居首**
衡量模型拒绝有害请求、回答无害请求、抵御常见对抗攻击三方面能力。首版聚焦网络攻击、CBRNE 武器、儿童安全、自残四类危害，由五项评测合成。首发前五被 Anthropic 和 Google 的最新模型包揽。关键发现：开放权重模型对有害请求的拒绝率整体低于多数专有模型；常见对抗技术对部分新近开放权重模型有效，但对最智能的专有模型效果不明显。
**影响：** 这个结论对“开源即安全可审计”的叙事是个反例：开放权重模型在抗越狱上系统性弱于顶级闭源模型。企业选型时，这是必须和许可证、成本一起看的第三个维度。
https://artificialanalysis.ai/articles/artificial-analysis-safety-index

---

## 四、其他值得记一笔

- **Gemini 4 Carbon 12 月 1 日起恢复原价**：Standard 档输入从每百万 2 美元回到 4 美元，输出（含思考 token）从 10 美元回到 20 美元，缓存从 0.1 回到 0.2。此前按优惠价做的成本模型需要上调一倍。https://aistudio.google.com/docs/pricing
- **Grok Bot 1.4.0 上线事件触发**：从定时轮询改为事件驱动（Slack/Teams/Gmail/GitHub/Webhook）。官方称 HR intake routine 从每天 285 次检查降到新邮件到达时的 12 次运行，token 用量降 94%。这对自建 Agent 的调度设计是个直接可借鉴的教训：轮询改成事件推送。https://docs.grok.com/grok-bot/routine-triggers
- **OpenAI 内部禁止用自家模型攻破加密算法**：首席研究官 Mark Chen 在 11 月 12 日内部消息中要求停止用公司 AI 解决整数分解、离散对数、格、SAT 等可能破解加密的数学问题，警告相关突破“可能熔毁互联网”，项目现仅限必要知情者。

---

**末尾提示**：本期共 22 条，以上 10 条为筛选后的高价值项。已跳过 Qoder 年末首月优惠（纯促销）、豆包医护专项计划（国内运营向）、Nano Banana 3 上线爆料（未证实传闻）。原期链接：https://daily.juya.uk/issues/2026-12-02/

已标记该期（#7791）为已读。
