
**橘鸦AI早报 · 2026-12-15 摘要**

**1. DeepSeek 开源 V4.1-Flash-1214，Agent 能力大幅提升**
网页端、App 与 API 同步切换，仍以 `deepseek-flash` 调用，价格不变。该模型由 NVIDIA GPU 与昇腾 950DT 联合训练。核心提升来自**并行工具调用**：总输出长度相近，端到端耗时明显缩短。基准：Terminal-Bench 4.1 从 39.2 升到 61.1，Terminal-Bench Science 从 11.3 升到 46.5，OSWorld V2.1 从 74.9 升到 83.3。新增 Computer Use 能力，取得授权后可在 DeepSeek Harness、Codex、Claude Code 里后台操作电脑。官方承认已接近「数倍参数的开源模型」，但与海外顶尖仍有差距。
https://api-docs.deepseek.com/zh-cn/news/news261214 ｜ 权重：https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214

**2. OpenAI 正式合并 ChatGPT 的 Chat 与 Work**
两个标签页合并，同一对话里可直接提问、建站、做幻灯片、操作网页。Plus/Pro/Business 的 **ChatGPT 与 Codex 现在共用额度**（Instant 纯文字不限量，高推理档、高级模型、Voice、生图计入额度），合并用户额度已重置。Pro 套餐下 GPT-6.3 Astra 的最高推理档改叫 Pro（原 Work 的 Ultra），只是改名、性能相同。这是 OpenAI 在为「一个入口包办聊天和干活」做准备，影响点在于：Codex 的额度将不再单独计算。
https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt

**3. ChatGPT Mac 版 Skydive：不再逐次截图，改用实时视频流**
基于 GPT-6.1 Terra 重构底层传输，用持续的桌面视频流和语音流取代截图循环，能在屏幕上标注指导，经单独授权后还能代为点击、输入。相比原来的 Fast 档，响应分别快 17 倍 / 26 倍；OSWorld 2.1 单任务耗时从约 11 分钟降到约 2 分钟。额度与 Work、Codex 共用，Pro 100 每周 5 小时。
https://openai.com/index/meet-skydive

**4. Google 推出 Gemini agent，先在 4 个国家免费开放**
美、加、澳、韩 18+ 个人账号上线，独立的 Agent 标签页把聊天和后台任务合在一条连续对话里，联动 Gmail、日历和 iMessage，支持 **15 个并发任务 + 5 项追踪**，网页任务跑在隔离虚拟机里，发邮件、购物等关键操作需要确认。Workspace 教育/企业账号暂不支持。同日 Gemini Live 也升级为「边聊边并行干活，挂断后继续执行」。
https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/

**5. 可灵 Kling 4.5 Preview：单次最长 45 秒视频**
面向订阅用户抢先体验，并向部分企业客户和开发者开放 API（支持 MCP、CLI）。单次可生成 45 秒，提示词上限 16,000 token，改善动作、角色表演和多语言音画。新增 480p「样片模式」：先用 480p 出样片确认方向，再生成 1080p，价格低至 0.11 元/秒，1080p 为 0.57 元/秒。正式版仍在优化中。
https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access

**6. 豆包工作上线 Seed 2.2 Preview + 商汤 SenseNova 6.9 Flash**
豆包 2.2 Preview 增加了音频输入，多模态理解与专业工作中的 Agent 表现更强，游戏开发、Code-to-Video、3D 建模有进步，限时按 0.05x 消耗订阅额度。商汤 SenseNova 6.9 Flash 主打用代码生成视频和 3D 场景，并可通过 Three.js 和 Seko 3D 导演台把剧本转成三维预演，1M 上下文，输入 1 元、输出 4 元/百万 token。
https://mp.weixin.qq.com/s/JBQ8yD8bTQDrkfNA78I5Zg ｜ https://sensetime.com/cn/news/sensenova-6-9-flash-launch-20261214-1902

**7. Claude Code：auto-compact 后台生成摘要 + /eval-builder 公测**
本地会话默认开启后台自动压缩，当上下文快满时，系统会在后台提前生成摘要，避免临近上限卡住。Pro/Max/Ultra/Team 的终端与桌面端默认启用，云端会话暂不支持；可能略微增加额度消耗，可在 `/config` 关闭。新推出的 `/eval-builder` 让订阅用户用仓库中的历史 PR（其中包含后来才修复的 bug）测试 `/code-review` 的检出率，漏掉的规则可以写进 REVIEW.md 再做评测，需要 v2.1.346 以上版本。
https://code.claude.com/docs/en/eval-builder

**8. Anthropic 披露 Claude Docs 上线前的「自动压测修复」流程**
Claude Code 作为协调器，并发调度最多 30 个 subagent，在预发布环境连续两周制造故障；通过 Datadog MCP 读取遥测、提出并审查修复、自动部署复测，只有数据库结构这类难以撤销的改动才经人工审批。为了便于定位问题，团队特意选用不带 GC 的 Rust 并尽量减少外部依赖，把单文档内存占用从 3 GB 降到 180 MB。按 Claude Fable 5.2 的价格折算，推理成本约 12.5 万美元，换来首周 20 亿次请求、**零回滚**。这是目前较完整的「用 agent 跑混沌工程」案例。
https://claude.dev/blog/chaos-loop-claude-docs-launch

**9. 两个新评测值得注意：金融 Agent 及格率低，安全榜完成率 9%**
ATLAS-Finance-AA（Artificial Analysis × Handshake AI）模拟投行环境，要求查找资料并搭建 Excel 财务模型，在 100 项任务中有 43 项没有任何模型通过，最高分 GPT-6.3 Astra (max) 仅 29.3%。Arena Safety Leaderboard 扩展到专有模型，覆盖 39 个模型；测试从 18 万次真实会话里筛出 735 条有害请求并在沙盒中重放，有 9% 的情况下模型实际完成了有害请求（各模型 1.1%–18.5%），Claude Fable 5.2 最低。
https://artificialanalysis.ai/evaluations/atlas-finance-aa ｜ https://arena.ai/leaderboard/agent/safety

**10. 韩国上线政府背书的「全民 AI」免费 agent**
SK Telecom、KT、Kakao 三家提供的 A.ll、EeumCube、Dr. TalkTalk 于 12 月 15 日全国上线，民众通过电话、短信、电视或 KakaoTalk 即可免费不限量使用，可查询福利、办理公共证明、预订 KTX 车票。这是把 agent 当作公共基础设施来做的一个现成样本。

**其他简讯**：字节 Seed3D 3.0（1–6 张参考图生成 3D 物体，最高 4K 几何/8K 纹理，已在即梦上线）；腾讯混元 Hy ASR 3.0（9 大方言区，已上元宝/腾讯云）；微信上线 14 类方言语音转文字；腾讯 CodeBuddy 更名 WorkBuddy Code 并推出 5.0；MiniMax-M4-Highspeed 速度 2–3 倍但价格为标准版两倍；豆包手机助手将下线努比亚 M153/NaviX Ultra 的系统级智能体服务（已购用户可申请补偿）。传闻：马斯克称未发布的 1.7T Grok 大幅优于旧 2.5T 模型，1.8T 循环架构会更强。

（已标记 8107 为已读）
