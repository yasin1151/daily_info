
**橘鸦 AI 早报 · 2026-12-14**（本期 10 条，已全部提炼）

---

### 🔴 要闻

**1. Google Antigravity 被指大量反复写盘，可能损坏 SSD** [原文](https://discuss.ai.google.dev/t/antigravity-is-about-to-kill-my-ssd/208954)
多名开发者指出，Google 的 AI 开发工具 Antigravity 2.40.0 及命令行工具 agy CLI 存在写入量过大的问题，Windows、macOS、Linux 三个平台都有报告。原因是 LogProgress 模块在后台任务每次产生新输出时，都会把整个日志文件从头重写一遍，而不是在末尾追加内容；正常使用时，工具每天会写入约 **30 GB**。该问题从 2.36、2.37 版本就已经存在：有 Mac 用户进行大型递归搜索时，累计被写入 **210 TB**，硬盘寿命因此损耗两成；GitHub 上还有 Linux 端约 3.5 小时写入 287 GB 的案例。Google 开发者关系工程师 Rody Davis 已在帖子下回复，并抄送团队跟进。影响：在笔记本上长时间无人值守运行这一类 Agent 工具，确实可能损坏硬盘；建议先检查任务日志目录。

---

### 🛠 开发生态

**2. OpenAI 员工确认 GPT-6.3 Astra 的三倍用量政策将长期生效** [原文](https://x.com/thsottiaux/status/2131981965352116608)
OpenAI 在推出 GPT-6.3 Astra 时，把付费套餐的用量上限提高到了前代模型的 3 倍。用户担心这只是限时优惠，OpenAI 员工 Tibo 在 X 上明确回应称：**三倍用量长期有效，并非促销活动**。影响：付费用户的成本预期可以稳定下来。

**3. Google 员工称 Gemini 4 Neon 很快也会提供「持久模式」** [原文](https://x.com/OfficialLoganK/status/2131969954228633668)
用户 David Marcus 称赞 Astra 6.3 的持久模式表现非常出色。Google DeepMind 的 Logan Kilpatrick 回复称，Gemini 4 Neon 很快也会支持这种模式。影响：两家公司正在跨对话长期保持上下文、记忆的产品形态上正面竞争。

**4. MiniMax 为 M Plan 全档位上线自部署的 DeepSeek-V4.1-Flash** [原文](https://www.minimax.cn/m-plan)
用户反馈 M4 的用量消耗过快，MiniMax 因此上线了自部署的 DeepSeek-V4.1-Flash，理由是它“是目前国产最好的 Flash 模型”。API 价格与 DeepSeek 官方峰谷价保持一致，但**同样费用下可用 Token 数要比直连 DeepSeek API 多数倍**；与 M4 搭配处理常见基础研发任务时，效果接近 M4 单独运行，**Token 成本降低 72%，任务量扩大约 3 倍**。官方还通过 DeepInfer 优化了投机解码与算子，并自研 Dynamic Verify 算法，使 Prefill 吞吐提升 5%、Decode 吞吐提升 15%。该模型可以在 MiniMax Code 中免配置 API Key 使用，也可以通过兼容 API 接入 Claude Code、Cursor 等工具共享额度。影响：可以算一笔性价比很高的模型组合账。

---

### 🏢 行业动态

**5. Anthropic 新版隐私政策明确「跨对话审查」，Claude 安卓版增加 49 项权限** [原文](https://www.anthropic.com/legal/privacy)
Anthropic 在 12 月 10 日生效的新版消费级隐私政策中明确：可以使用包含 AI 模型在内的自动化系统，对多个对话和账户进行审查。**即使用户关闭模型训练，被安全审查标记或主动反馈的内容仍可用于改进模型。** 另有第三方把 APK 与上一版做基线对比后发现，Claude 安卓版 v1.261210.19 新增的 49 项系统 API 与权限引用包括 Proxy 与路由、硬件与安全芯片型号、IMEI 前 8 位、SIM 卡槽、安装来源以及 10 项蓝牙接口。这些新增接口是否全部用于地区风控，官方并未证实。影响：企业和个人对隐私的预期需要相应调整。

**6. Dario Amodei 参加《60 Minutes》专访：AI 已参与下一代模型设计，比例升至 20–30%** [原文](https://cbsnews.com/news/anthropic-ceo-dario-amodei-on-promises-and-perils-of-ai-60-minutes-transcript)
Amodei 表示，AI 自组织学习的过程更像“种植物”，而不是“设计桥梁”，人类并不清楚其内部如何运作。他披露，由 AI 加速下一代模型研发的比例已经从两年前的约 5% 上升到一年前的约 10%，再到半年前的 **20% 至 30%**；如果参与设计下一代模型的系统本身还无法被理解，那么经过多代迭代后，系统可能变得更难理解。对于“未来十年 AI 毁灭人类概率超过 10%”的说法，他认为真实概率要低得多，但目标应是把每一步的灾难风险压到接近零。在生物医疗方面，他透露团队在基因组研究中发现了**基因编辑与修复的潜在新机制**，正在研究“vault 蛋白”胶囊和罕见遗传病治疗，并称 Claude 已经帮助药企把临床试验研究报告的整理周期从数月缩短到几天。

**7. 75+ 密码学研究者联名呼吁 Anthropic、OpenAI 向防御研究开放前沿模型** [原文](https://cryptography-letter.ai/)
联署声明指出，这两家公司在发现 AI 能揭示部分加密技术的弱点后，宣布限制相关安全研究用途，而现有禁令直接妨碍了防御方。研究者认为，攻击者可以用其他模型寻找同样的漏洞，**限制防御者只会让攻击者占据优势**。影响：AI 安全管制中“防滥用与防研究”之间的核心矛盾首次由学界集体提出。

---

### 🔮 前瞻与传闻

**8. Axios：美国家安全官员与 AI 公司私下讨论前沿 AI 管控，或把研究列为机密** [原文](https://www.axios.com/2026/12/11/ai-soft-nationalization-security-clearance)
讨论中的选项包括：把前沿研究列为机密，向企业派驻国家安全人员，要求企业在部署最先进模型前获得联邦批准，以及加强联邦监管。报道还指出，许多顶尖 AI 研究人员因为国籍、海外联系或个人生活等因素，很难拿到高等级安全许可；相关审查可能耗时数月乃至数年，这已经给政府审查顶尖模型带来困难。业界称之为“软国有化”路径。

**9. Anthropic 收购尽调会询问目标公司员工「对 AI 安全的看法」** [原文](https://www.testingcatalog.com/anthropic-prepares-to-merge-chat-and-code-in-claude/)
据 The Information 报道，Anthropic 在考虑收购时，会询问目标公司员工对 AI 安全的看法，以及相比 Anthropic 的使命，金钱是否更能激励他们。影响：团队理念匹配度已成为 Anthropic 投资决策中的硬性考量。

**10. 据报道，Claude 桌面应用出现「Merge Chat and Code」测试选项** [原文](https://www.testingcatalog.com/anthropic-prepares-to-merge-chat-and-code-in-claude/)
Claude 的 macOS 桌面应用新版测试界面提供了统一的输入框，模式菜单列出 Chat、Local、Cloud、SSH，并且可以切回旧界面。这说明聊天与 Claude Code 的边界正在被抹平。

---

**一句话总结**：本期主线是**监管与信任**。美方正在考虑把前沿模型研究纳入安全许可体系，Anthropic 的隐私政策转向跨对话审查，密码学界则反击安全限制正在伤害防御；产品侧除了用量政策落地和 M Plan 用上 DeepSeek Flash 之外，还有 Antigravity 大量反复写盘这样一条需要立刻留意的问题。
