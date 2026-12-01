
**橘鸦AI早报 · 2026-12-01 期摘要**

今天这期内容非常密集：Anthropic 和 OpenAI 在同一天先后提出“管住前沿 AI”的路线，前者宣布推迟下一代模型预训练，后者提出给超级智能设置动态上限；国内则是模型发布最活跃的一年，阶跃 Step 5、千问语音、小米开源视觉模型在同一天推出。

---

**1. Anthropic 推迟下一代模型预训练至少 6 周，提出 5 项 AI 立法原则**
Dario Amodei 发文呼吁为前沿 AI 降速，提出风险评估、强制审计、嵌入式评估员、限制递归自我改进、调控节奏五条立法原则，建议设 60–90 天等待期，并限制能力大幅跃升的模型立即用于训练下一代。自愿实践层面，下一代模型预训练从 11 月推到明年 1 月，若安全与对齐不达标将继续顺延；同时暂停部分前沿模型的公开发布，试行 14 天等待期，增调 100 多名技术人员做安全项目。
影响：这是首次有头部实验室主动把“产能”往后压，等于承认 scaling 速度已经不是唯一 KPI。他也明确表示这些是试验性举措，并非永久承诺，后续要看是否写入监管。
https://darioamodei.com/post/we-must-pace-the-frontier-part-2

**2. 数小时后 OpenAI 也发文：给超级智能设“动态上限”**
Altman 与 Brockman 主张对超级智能相对人类的智能水平设置可调整的上限，随业界对安全和对齐的信心提升而放宽；企业跨越能力阈值前必须证明安全措施充分。文章没有给出任何执行机制。OpenAI 此前还提出用“困惑度”作为能力阈值基础，但其首席科学家 Pachocki 自己承认该指标难以跨实验室比较，也体现不了思维链带来的提升。
影响：两家在同一天争夺“安全叙事”的定义权，但都停留在原则层面——没有门槛、没有验证方、没有违规后果。
https://openai.com/index/people-must-remain-in-control-of-the-future

**3. Google 正式回应封号风波：自动安全系统误判，与 Gemini/Antigravity 无关**
Google 承认自动安全系统出现误判，导致用户账号被临时锁定，并明确否认与 Gemini、Antigravity 的使用有关。12 月 1 日起扩大短信验证适用范围，让更多用户自行解锁；违规用户通常先警告再限制单项服务，账号被锁期间邮件、照片、文件不会被删除。被锁用户 Noah 称账号已恢复，他推测诱因是账号长期未使用加上激活了赠送试用期。
影响：这是近期开发者社区最焦虑的问题——账号是单人所有，一旦被锁，影响的是整套工作流，而不仅是一个产品。
https://x.com/NewsFromGoogle/status/2127222026578563134

**4. 阶跃星辰旗舰 Step 5 上线：100 万 token 上下文、支持视频输入**
面向 agentic work，支持 100 万 token 上下文与文本、图片、视频输入，最大输出 64K。定价输入 7 元/百万 token、输出 20 元/百万 token，与预览版持平；Plus/Pro/Max 订阅可直接用。Qoder 首发接入，此前匿名测试的 HungerG 就是它的早期版本，现已从模型列表退役，上线期 0.18x Credits 限时折扣。
影响：国产模型开始用“任务总成本”而不是单价做卖点，视频输入和 1M 上下文成为新的基线配置。
https://platform.stepfun.ai/docs/en/guides/models/step-5

**5. Cursor 更名为 Grok Build，标志保留，Agents Window 重写**
SpaceXSI 把 Cursor 与旗下 AI 编程产品统一为 Grok Build，桌面端同步更名但保留 Cursor 图标，IDE、agent 会话和第三方模型照常可用。重写后的 Agents Window 进入公测，官方称响应速度提升 3 倍、可即时切换长对话，界面按“并行管理数十到数百个 agent”设计。TUI 支持第三方模型，新增 code mode、动态记忆、远程控制、可自动拆分大任务并行执行的 workflows；Projects 支持多人共享空间协作。
影响：一个以“单 agent 编码”成名的产品转向“agent 舰队指挥台”，方向与 Claude Projects 的多线程编排撞车。
https://grok.com/news/cursor-is-now-grok-build

**6. 千问双发：全双工语音模型 + Qwen4-Max 提速到 100+ tok/s**
Qwen-Audio-3.1-Live 可以边听边说，用户中途补充信息时能即时调整回答；配套 Harness 让模型在后台并行处理任务时继续对话，用户可查进度、改需求或取消。API 已开放预览。另一边 Qwen4-Max 输出速度提升到每秒 100+ token，价格不变，缓存命中输入低至 0.5 元/百万 token。
影响：语音这条线的竞争点从“识别准确率”转到了“打断与并行任务中的可对话性”，这才是真 agent 场景需要的。
https://www.qianwenai.com/models/qwen-audio-3.1-live

**7. 开源多模态同日双发：小米 Lens-0 与 Mistral Clipstral**
小米开源 4B 参数 Xiaomi-Lens-0（基于 Qwen3.5-4B），支持文字指代定位、像素级分割和视觉推理，权重、训练推理代码、评测工具全开，HF Spaces 有 Demo；其指代定位能力已落地小米灵感球，在小米 18 Fold、REDMI K100 上线。Mistral 发布 1.24B 开放权重 Clipstral，把图像、短视频、多语言文本映射到同一 1024 维向量空间，做跨模态检索和 zero-shot 分类，在 40 亿参数以下开放权重模型中图像/视频检索成绩领先。
影响：细分模态的小模型正在填补“通用大模型效果不佳”这一段空白，端侧视觉定位和检索是最近落地最快的方向。
https://huggingface.co/xiaomi-research/xiaomi-lens-0 ｜ https://mistral.ai/news/mistral-multimodal-embed/

**8. Claude Security 插件可作为 GitHub Action 直接拦 PR**
Claude Code 的 Claude Security 插件现在能作为 GitHub Action 扫描 PR 漏洞，输出审查结果和可提交的修复建议；仓库把该检查设为必需时，插件可以阻止合并。还能分诊其他扫描器结果、分析攻击面、在终端实时显示扫描过程。目前 beta，仅面向付费订阅、Claude API 和云厂商开放，但 GitHub Action 不支持订阅账号登录，必须有 API 或第三方 provider 权限，且扫描消耗大量 token。
影响：安全审查从“人点一下”变成“流水线卡口”，但 token 成本会是团队真正要算的账。
https://code.claude.com/docs/en/claude-security

**9. Codex Cloud 免配置开箱：默认环境 + 云端桌面，App Server 内存大降**
用户不必先配环境或连仓库，直接进默认环境开任务；Codex 可在云端用独立桌面和浏览器操作应用、打开网页、测试功能，跑完给私密预览链接或 SSH 接入。Plus/Pro/Business 网页端和桌面端可选默认环境，初始连接中位数从 2.54s 降到 1.52s。另据 OpenAI 的 Charlie Marsh，App Server 优化后活跃时进程树常驻内存 P50 降 25%、P95 降 40%，对多线程与 subagent 高负载场景帮助最大；实现上让无状态 MCP server 共享 stdio 连接、跨线程缓存工具列表、首次调用工具时才启动 server。
影响：这两条合起来说明一件事——coding agent 的瓶颈正在从“模型能力”转向“环境启动摩擦和本地资源占用”。
https://developers.openai.com/codex/environments/cloud-environments

**10. Anthropic 公开 4 篇格密码论文，承认由尚未发布的 Claude 辅助发现**
其中一篇提出新量子算法，理论上能在远超现实的极大密钥下更快求解 NIST 后量子标准 ML-KEM/ML-DSA 背后的部分数学难题，但现实密钥下比现有方法慢得多，无实际威胁。公开前已交外部密码学家和美国政府审阅。Anthropic 称该结果降低了对结构化格的长期信心，另 3 篇则增强了非结构化格的信心。密码学事件审查小组（CIRG）评估认为远未危及 NIST 标准，建议继续迁移并采用混合、可快速切换算法的方案。
影响：真正值得注意的是流程——AI 参与科研发现后，论文要先过政府与外部专家审阅再发布，这个“AI 产出的安全闸门”可能会成为标准做法。
https://cirg.org/statements/1/

---

**其他短讯**

- **Gemini Notebook 开放首版 API 和 MCP**：公开预览，仅支持个人 Google 账号，预览期免费；可通过 MCP 连接 Claude Code 等工具，但上传文件必须走 REST API。https://developers.google.com/notebook/docs
- **Google 模型支出在 OpenRouter 首次超过 Anthropic**（11 月 29 日），Google 同时是当天总支出最高的厂商，Neon 发布后占比升到刚过半。https://x.com/OpenRouter/status/2127441848339988867
- **Antigravity 回退“自定义 agent 消耗 4 倍配额”的改动**，无需更新客户端即恢复；团队称原意是遏制滥用，收到反馈后撤销。https://github.com/google-antigravity/antigravity-cli/issues/1890
- **Qwen4-35B-A3B 疑似泄露**：AMD 的 SGLang 仓库出现相关 PR，不到两小时被撤回，同作者在 ROCm aiter 的调优 PR 仍开放。残留提交显示 40 层、256 路由专家、1,048,576 上下文，阿里未证实。https://orcarouter.ai/blog/qwen4-35b-a3b-leak
- **腾讯发布语音助手 Chatterfly**（Win/macOS/Android/iOS 四端）：不做流式上屏，等用户说完再统一整理成文稿，支持用语音指令联网搜索、改文、翻译。https://chatterfly.tencent.com/

已标记该期（article 7770）为已读。
