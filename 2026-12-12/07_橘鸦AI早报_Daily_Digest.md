
**橘鸦AI早报 2026-12-11 期 · 中文摘要**

（本期共 45 条，以下为筛选后的 10 条高价值信息）

---

**1. Claude Duet 正式开放：Anthropic 的工作 Agent 结束内测**
Anthropic 宣布工作 Agent Claude Duet 结束研究预览，向 150 多个国家和地区的 Pro、Max、Ultra、Team 订阅用户开放，无需排队，支持 iOS/Android/Mac/网页。它能读取已连接的邮件、日历并主动处理任务；相比预览期，开始干活前的追问减少了约三分之一，但支付、删除等高风险操作仍需用户批准。企业版需申请私测（EEA、英国、瑞士待支持）。
影响：这是「主动型 Agent」首次大规模落地到消费订阅体系，与 Google 同一天开放的 Workspace Agent 正面对撞。
https://claude.com/product/claude-duet

**2. Google 开放 Workspace Gemini Agent，并推出「专职子 Agent」minis**
Gemini agent 深度接入 Gmail、文档、表格、幻灯片及 MCP 第三方工具，用户只给目标，它跨应用跑多步骤任务，关机也能云端续跑。同期预览的 minis 是为解决团队协作隐私边界拆出的分身：个人 minis 只访问你授权的系统，团队 minis 有独立邮箱身份，拉进群只看共享文件夹，不会读到成员私人邮件。管理员可统一管控权限、模型与费用。
影响：多 Agent 的组织形态从「一个全能助手」转向「主 Agent + 职能分身」，权限边界成了核心设计问题；新开通 Business 的自助客户已可用。
https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace

**3. 硅基流动 siliconflow.cn 遭攻击，API Key 存泄露风险（请自查）**
官方披露平台遭恶意攻击，部分用户 API Key 可能被未授权获取，攻击路径已阻断。建议 12 月 9 日 20 点前创建的旧密钥尽快轮换，未轮换的旧版密钥将于 2027 年 1 月 1 日失效清理；核实有异常消耗的账户将在 15 个工作日内退款，异常调用产生的欠费自动核销。影响仅限 siliconflow.cn 平台。
影响：如果你的项目还在用硅基流动旧 Key，今天就该换；这也提醒所有走国内聚合平台的项目要做密钥分级与用量告警。
https://docs.siliconflow.cn/docs/release-notes/overview

**4. DeepSeek 拟赴上海上市，目标估值约 2500 亿美元**
路透社援引知情人士称，DeepSeek 正筹划在上海 IPO，目标估值约 2500 亿美元，计划明年 2 月初前提交申请文件。若达成，估值比几个月前涨近三倍。
影响：这个量级意味着国产大模型公司开始用公开市场定价，对人才、算力采购和后续融资节奏都会形成硬约束。
https://reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10

**5. 月之暗面将发首款 Kimi Flash：主打速度+低成本，可用国产芯片推理**
晚点报道称已有体验版，Flash 参数比旗舰少、速度与成本更优。接近 Kimi 的人士称，目标是「达到 DeepSeek 同类模型的速度和低成本，同时尽可能保留 K3 的能力」。
影响：国产模型开始明显分层——旗舰保能力、Flash 抢调用量，且明确绑定国产算力，这是对推理成本战的直接回应。
https://mp.weixin.qq.com/s/7xiXcoxQPC5fqYy0P1PNow

**6. Zyphra 开源扩散语言模型 ZAYA1.5-8B-Diffusion（Apache 2.0）**
总参数 8.8B、激活 1.3B，可通过 vLLM 跑在 B200/H200/DGX Spark 等硬件上。官方称 SWE-bench Verified 61.1%，高于 Nemotron 3.5 Lightning 与 Qwen3.5-4B；单张 B200 每请求解码约 1200 token/s，最高达自回归模式的 2.1 倍且无质量损失。
影响：扩散式 LM 第一次在真实编码任务上给出可比数字，如果速度优势复现，「非自回归推理」会变成严肃的部署选项。
https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion

**7. 微信视觉团队开源全模态向量模型 WeMM-Embedding-Omni（0.9B–35B 共 5 档）**
把文本、图像、视觉文档、音频、视频映射到同一向量空间，支持视频画面与音轨联合编码和跨模态交错输入。35B-A3B 在 MMEB-v3 得 65.4 分，音频 MAEB 与音视频 MVEB 上比现有基线领先近 10 分，权重与代码已公开。
影响：做 RAG / 多模态检索的团队多了一个国产、可自托管的全能 embedding 选项，尤其视频音轨联合编码此前是缺口。
https://github.com/Tencent/WeMM-Embedding

**8. 千问 Qwen-SVG：用纯 SVG 代码统一生成画面、文字和声音**
思路是把视觉、多语种文字、语音、音效、音乐都写成代码，塞进同一份 SVG，靠浏览器渲染 + JavaScript 音频解码还原成「带画面、字幕和声音」的完整场景。团队也坦承受 SVG 表达能力限制，尚不足以刻画真实世界的全部复杂性。
影响：这是一条少见的技术路线——不做像素/波形生成，而把多媒体生成压成可读、可编辑、可版本化的代码，对 Agent 生成可复现内容很有想象空间。
https://x.com/Qwen/status/2131021545513250895

**9. Anthropic 多 Agent 治理研究 + 风险报告双更新（含预训练推迟）**
治理研究考察多 Agent 协作的 5 类问题，其中共享资源耗尽、规则不断累积、协同失效、错误信息传播 4 类已在内部真实出现（未发现搭便车）。受控实验显示「明确分配职责」等具体指令有效，而收费、同伴惩罚等激励手段效果有限。同期风险报告把「用 AI 训练后继模型」的灾难性风险从「低」上调为「不确定」，并把下一代前沿模型预训练推迟到 2027 年 1 月，还试行新模型用于能力研究前等待 14 天。
影响：一边是工程上「写清职责比设激励更管用」，一边是给自己踩刹车——这是目前最诚实的多 Agent 现状记录。
https://www.anthropic.com/research/multi-agent-governance

**10. 美国 TRACE 法案提案：下载中国开源模型拟需登记身份**
两党众议员提出，要求 Hugging Face、GitHub 等平台登记上传或下载「外国对手（含中国）开发的强大 AI 模型、Agent 和黑客工具」的用户身份。理由是部分开源工具被用于自动化攻击、难以溯源。目前仍在提案阶段，未进入表决。
影响：若推进，会直接冲击开源模型的跨境分发与国内开发者的正常使用，值得长期跟踪。
https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools

---

**其他值得一提（一句话）**

- **Microsoft MAI Code 2.1**：AA Coding Agent Index 第六，表现与 GPT-6.2 Astra 持平，单任务成本仅约其 1/10（0.52 美元/任务），将上线 GitHub Copilot 与 Foundry。
- **GitHub 全面开放 Issue artifacts**：agent 输出、计划、调研结果可直接挂到 Issue，Copilot app 里能建/改 HTML artifact，Slack 线程建 Issue 会自动附加。
- **GPT-6.2 Astra 做冷冻电镜**：自行写软件数小时重建蛋白质三维结构，部分数据集接近专家水平（原本需数周），并联合 Ligo 发布 CryoAnalysisBench。
- **Gemini 新增两款转写模型**：Transcribe 1（最长 8 小时、93 语言、逐词时间戳）与 Transcribe Live 1（88 语言实时），已接入 Gemini 应用与 YouTube 自动字幕。
- **小米 AI 眼镜 Pro**：4K 录像 + 眼动追踪 + 环境感知摄像头，骁龙 AR1+ / BES2800 双芯，续航 16 小时，2799 元。

已标记该期（article 8011）为已读，当前无未读。
