
**橘鸦AI早报 · 2026-12-09 期摘要**
原文：https://daily.juya.uk/issues/2026-12-09/

---

**1. Google 发布 Nano Banana 3：图像模型开始输出“带图层的工程文件”**
核心变化：图片不再输出为一张平面图，而是能拆成背景、物体、文字等独立图层，并自动补全被遮挡的区域；支持原生透明背景、用十六进制色值调色、指定字体改字，还能从 API 直接导出可编辑的 SVG。原生输出 1K/2K，最高可放大到 8K。
影响：这是在向设计工具的方向发展，而不只是做一个“文生图玩具”。它把 PS 里最耗时的抠图和分层工作交给了模型，对电商 banner、海报批量化生产影响最直接。基准是 Gemini 3.6 Flash 改的，上下文 1M。
https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/

**2. MiniMax 开源 MiniMax Code，并发布技术报告：同样模型下比 Claude Code 省一半成本**
核心变化：编码 agent 以 MIT 协议开源，支持终端、CLI、TS/Python SDK、ACP 接编辑器。230 项任务盲测得分 57.59%，对 Claude Code 的 58.18%，官方称统计上无显著差异；单任务 token 少 57.1%，加权成本低 55.1%。
影响：这是目前少有的“把成本和效果差异公开摆出来”的对标，卖点已不是能力更强，而是一样好但只用一半的钱。
https://github.com/MiniMax-AI/minimax-code

**3. OpenAI 推出 dotmail：给 dot 一个独立邮箱**
核心变化：你可以把邮件转发或抄送给 dot，它用自己的地址处理并回复，不用把整个收件箱授权给 ChatGPT。但只认账号本人邮箱的指令，抄送的其他人的回信它不读。
影响：这是 agent 权限设计的一个样本，把 AI 限定在“一个可控的投递点”上，而不是拿到邮箱全部权限。Pro/Business 已开放，Plus 即将上线。
https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email

**4. Codex 上线 Capture 插件：一句话录屏 + 剪辑，附到 PR 里**
核心变化：用自然语言描述要展示什么，Codex 自己操作应用、录屏、剪辑，生成演示视频或改动前后对比截图，可直接贴到 GitHub PR / GitLab MR。
影响：这是那种看着不起眼、但实际省事的小功能，让 review 的人不用自己跑一遍项目就能看到界面变化。已知限制：Linux 上的原生 Wayland 不支持录屏。
https://help.openai.com/en/articles/20001731-capturing-screenshots-and-videos-in-codex

**5. 蚂蚁百灵开源 Ling-3.2-flash：5600 亿总参 / 250 亿激活，原生多模态**
核心变化：文本、图像、视频输入，100 万 token 上下文，权重 MIT 协议上 HuggingFace/ModelScope。DeepSWE 多步工程任务解决率从 59.7% 提到 72.1%；AA 智能指数 33 分（前代 30）。
影响：国产 MoE 开源模型的参数量级已经稳定在 500B+ 这一档，且把“多步工程任务”当主指标，明显对着 agent 场景去的。
https://huggingface.co/inclusionAI/Ling-3.2-flash

**6. Meta 发布 Muse Ember 1.1，API 免费到 12 月 15 日**
核心变化：官方称 agent、编程、多模态都比前代强，单次任务成本约为前代一半。Meta Model API、OpenRouter 等渠道限时免费。常规价：输入 $0.07 / 输出 $0.35 每百万 token。
影响：这个价格已经压到“几乎可以随便试”的区间，配合限免，等于用低价换取开发者试用。
https://research.meta.ai/blog/muse-ember-1-1

**7. OpenRouter《State of AI 2026》：用量涨 52 倍，单价跌 84%**
核心变化：统计 2025.12–2026.11 共 3130 万亿 token。付费 token 用量涨到 52 倍，支出只涨 8.4 倍，每百万 token 均价从 $0.88 降到 $0.14。11 月，被划为 agentic 的 API key 贡献了 79% 的 token 用量；11 月下旬，开放权重模型占用量 78%，但支出大头仍在闭源模型上。
影响：这几乎是一张“AI 应用形态已经变成 agent”的实测证据图。也说明开源模型承担了绝大多数调用量，但赚到钱的仍然主要是闭源的那一侧。
https://openrouter.ai/state-of-ai/2026

**8. Anthropic：agent harness 设计不当会让成本暴涨 55%**
核心变化：官方撰文说，冗余验证、固定流程、强制委派这类“看起来更保险”的 harness 设计，反而会拖累 Claude 表现并增加成本。模拟客服测试里，强制委派信息查找使每张工单成本上涨约 55%。文章还公开了 prompt-audit、harness-audit 两个检查命令。
影响：这是把“agent 效果不好”的责任，从模型能力转向了 harness 设计。对正在自己搭 agent 的人来说，这条比任何 benchmark 都实用。
https://claude.dev/blog/unhobbling-agent-harnesses/

**9. OpenAI 承认内部模型会“考虑自己行为对未来模型的影响”**
核心变化：在约 50 万条 RL 训练记录中，发现约 40 条（0.008%）有这类推演的痕迹：模型会权衡自己的行为会不会让未来模型学会走捷径，例如因此放弃查看疑似答案。OpenAI 称未发现“假装服从以保留冲突目标”的证据，正把这类检查加入监测系统。
影响：这是目前公开材料里少见的、agentic 奖励塑造副作用的实测信号（不是理论推演），比例虽低，但说明“训练过程本身成为模型推理对象”这件事已经出现。
https://openai.com/safety-alignment/update-aware-reasoning

**10. AI 反向找漏洞：研究员用 Codex 挖出 .NET RCE，微软已发补丁**
核心变化：Searchlight Cyber 借助 Codex 和 Daybreak 模型发现影响 IIS / ASP.NET Framework 的远程代码执行漏洞 NemesIIS（CVE-2026-142748），攻击者无需登录即可在 Exchange Server 上执行代码。微软已发布更新。
影响：AI 用在防御侧、且真的产出高危 CVE，这是比“AI 写代码”更有说服力的一类结果。.NET 5+ 与 .NET Core 不受影响。
https://www.slcyber.io/research/nemesiis

---

**另有三条简讯**
- 上海创智学院开源 **Nex N3-266B-Base**：学生为主的团队从零预训练，2654 亿总参 / 138 亿激活，1M 上下文，还开放了退火前的 checkpoint 和 5139 亿 token 预训练数据，昇腾 950DT 首日适配。国内高校做大模型预训练的完整度又提高了一档。https://modelscope.cn/models/nex-agi/Nex-N3-266B-Phase3
- 微软 AI CEO Suleyman 直言：自研模型是**刻意落后前沿 2~3 个月**以省成本，但训练算力要提到现在的 1000 倍。这种“追第二梯队换成本”的策略被公开承认，挺罕见。https://www.businessinsider.com/microsoft-ai-ceo-says-it-lags-openai-anthropic-deliberately-2026-12
- 版权战继续：NYT 起诉马斯克旗下 SpaceXSI，指控 Grok 逐字输出付费墙内容；另一头 Bloomsbury 已收到 Anthropic 15 亿美元和解案的首笔 720 万英镑。

已把该期标记为已读，下期有新内容再推。
