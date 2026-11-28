
**橘鸦AI早报 · 2026-11-28 期摘要**

---

**1. 开源编程 Agent pi 拟接入 Google AI Ultra 订阅，Gemini 走“包月额度”而非按 token 计费**
pi 仓库成员提交 PR #12614，计划让 AI Ultra 订阅用户通过 Google Interactions API 的按用户额度端点调用模型，走独立每日配额。固定支持 Gemini 4 Hydrogen（默认）、Neon、Carbon 和 3.5 Flash-Lite 四款。代码注释称该 OAuth 客户端获 Google 专属批准仅供 pi 使用，fork 需自行申请。目前仍是草稿未合并，Google 无公开声明。
影响：若成真，编程 Agent 的商业模式会从“烧 token”转向“绑订阅”，对 Cursor/Claude Code 这类按量计费产品是直接压力。
https://github.com/earendil-works/pi/pull/12614/files

**2. 豆包工作独家接入剪映插件：一句话剪视频**
用户把素材丢给豆包工作，一句自然语言描述即可调用剪映完成剪辑，之后可边看边提修改意见，也可打开多轨草稿手工微调；还能通过剪映 Hub 把文稿、商品图转成科普动画、知识短视频、短漫剧、营销短片。需豆包工作电脑端本地模式 + 剪映 11.9.1 以上。
影响：这是“AI 助手直接操作专业生产力软件”的第一个大规模消费级落地，Agent 从聊天框走进了时间线。
https://mp.weixin.qq.com/s/gwpuHRMWvJyYcYf_EfBqzQ

**3. 知乎与 DeepSeek 达成内容合作，问答数据接入检索**
知乎通过数据开放平台为 DeepSeek 网页端和移动端提供社区问答、文章、热榜、话题讨论的检索能力，覆盖科技、科学、职场、教育、财经等。引用时展示知乎来源标识、标题、摘要、创作者信息并可一键跳原文。此前知乎公告其参投基金间接持有 DeepSeek 低个位数股权。
影响：中文高质量语料正在被“股权+数据”双重绑定，Reddit-Google 那套模式在中国复刻；对做中文 RAG 的团队意味着又少了一块可自由抓取的优质语料。
https://mp.weixin.qq.com/s/eMnIqTFFM3ml9WNlyCpQNw

**4. 腾讯混元发布 3D 大模型 Hy3D 3.6，主打高模与 PBR 材质**
面向专业 3D 创作，重点优化高模几何与 PBR 材质贴图生成，官方称表面整洁、结构清晰。已上线腾讯云 Token Hub 提供 API，内部 Miora、腾讯游戏 LAP、影视平台 WorkRally 已接入。腾讯称数百位专业美术/建模师盲测中几何与纹理质量显著优于同类。创作引擎每天免费 5 次。
影响：3D 生成从“能出模型”卷到“能直接进生产管线”，游戏和影视外包环节首当其冲。
https://3d.hunyuan.tencent.com/

**5. 硅基流动限免上线中国电信开源模型 Xing4.1-Preview**
MoE 架构，总参数 285B、每 token 激活 17B，原生 1M 上下文，基于 8192 颗昇腾 910C + MindSpore 训练，主打 Agent 与 Coding。SuperCLUE 智能体评测 96.2 分排名第三，代码场景 73.3 分同样第三。即日起至 12/15 免费，12/16–20 打两折。
影响：国产芯片全栈训练的大模型开始以“免费”抢开发者，价格战从 API 蔓延到算力底座；值得实测其在 Agent 长任务上的表现。
https://mp.weixin.qq.com/s/r-OZvIbVp59CrVzvJXlH-Q

**6. OpenCode 开放下一代桌面应用 OpenCode Rune 早期试用**
基于自研原生框架 Rune，用 Rust 从头重写，不用 Electron、启动不加载 Chromium，官方称快 10–100 倍、更轻量。GitHub 已提供 macOS/Windows/Linux dev 构建，mac/win 支持后台自动更新，还能通过 WebGPU 跑在浏览器里。
影响：AI 编程工具开始甩掉 Electron 包袱，本地资源占用和启动速度成为新一轮竞争点。
https://github.com/anomalyco/opencode-rune

**7. Antigravity 更新：Auto 模式审批再减 15%，新增原生 GitHub 集成**
负责人 Varun Mohan 宣布新版发布，Auto 模式下不必要的审批进一步减少 15%，并加入原生 GitHub 集成。他同时透露应用内原生 browser use 已上线数周，computer use 即将推出。
影响：Agent 产品的迭代重心明显从“能力”转向“减少打断”——审批摩擦是当前 Agent 掉留存的主因。
https://x.com/_mohansolo/status/2126383370091556884

**8. Qwen 团队辟谣“后训练负责人离职”，将起诉自媒体**
自媒体“Top华人科创社”发文称 Qwen 后训练负责人周浩离职，Qwen 团队回应纯属造谣，“连当事人名字都是错的”，真实姓名为周昊，并表示将起诉追责，同时追究近期一系列不实信息发布者的法律责任。
影响：大模型团队的人事传闻已成流量生意，官方从“不回应”转为“直接起诉”，是舆论环境收紧的信号。
https://mp.weixin.qq.com/s/H0FrNzf4ac-R6xVoRW3ZbA

**9. OpenAI 反诉苹果窃取商业秘密、施压共同供应商**
在加州北区联邦法院反诉，指控一名前苹果员工在 OpenAI 任职半年间多次将未公开硬件机密转存个人账户，回苹果后向高管汇报未发布产品路线图；并指责苹果鼓励员工用个人 iCloud 办公、却在跳槽对手时要求当天离职，从而设下窃密诉讼陷阱。苹果今年 7 月曾起诉 OpenAI 及两名前员工。
影响：双方硬件竞赛已进入法律战阶段，也侧面确认 OpenAI 硬件项目仍在推进。
https://storage.courtlistener.com/recap/gov.uscourts.cand.474095/gov.uscourts.cand.474095.217.0.pdf

**10. 一周内四家同时“送额度”：科研与开源补贴战开打**
Qoder 推出 Developer Pass（开源维护者免费 1 个月 Ultra，含 2 万 Credits/200 美元）；Qoder 科研计划通过即发 2 万顶级模型积分（12/20 截止）；月之暗面 Kimi for Science 最高 2 万美元 API 额度、约 70 亿 token（首轮 12/8 截止）；阶跃星辰 Frontier AI4S 免费 3 个月 Step Plan Pro。
影响：模型能力差距收窄后，厂商开始用“定向补贴”抢高质量用户和数据回流——科研与开源作者是当下最被争抢的两类人。
https://qoder.com/zh/open-source-activity ｜ https://www.kimi.com/news/kimi-for-science-program

---
已标记该期（2026-11-28）为已读。本期没有广告或明显重复内容被过滤；第 14、15 条（Antigravity 多语言体验、元宝“小元”招募）价值偏低，仅作背景未单列。
