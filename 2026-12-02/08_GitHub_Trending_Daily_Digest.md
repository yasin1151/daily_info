
**GitHub Trending 日报 · 2026-12-02（周三）**

今天榜单几乎被「Agent Skills」这类项目占据：16 个热门项目里有 11 个直接服务于编码 agent、LLM 或 AI 基础设施。榜单来自今天抓取的 GitHub Trending 页面，其中 Star 总量已与 GitHub API 核对一致。

---

**1. obra/superpowers** — 给编码 agent 装一套「软件工程方法论」
星标 330,550（今日新增 1,020）｜Shell ｜https://github.com/obra/superpowers
它是目前最成熟的一套 agent 技能框架，不教模型写代码，而是逼它先问清需求、再分块给你确认设计、最后产出连「没品味、不爱测试的初级工程师」都能照着做的计划，核心强调真正的 red/green TDD 和 YAGNI。安装方式覆盖 17 种 agent（包括 Claude Code、Codex、Cursor、Gemini CLI，Hermes Agent 也在列表里）。之所以值得关注，原因在于技能包已经跨工具通用了：写一次，各家 agent 都能复用，这也是今年 agent 生态最主要的一条变化线索。

**2. firecrawl/firecrawl** — 从抓网页升级成「给 agent 接数据源」
星标 214,495（今日新增 814）｜TypeScript ｜https://github.com/firecrawl/firecrawl
原本是网页转 Markdown 的爬虫，现在已改称为「知识基础设施」：除了搜索和读取任意页面，还上线了 Alexandria 库，可以直接调用数据供应商查询公司文件、法院记录、研究论文等结构化来源，统一用一个 key 接入各类 agent 工具。关注它的理由是，agent 的瓶颈早已从推理能力变成「数据从哪来、是否可信」，把可审计的权威数据源接入 agent 是一项实际价值很高的能力。

**3. cathrynlavery/diagram-design** — 让 agent 画出设计师不嫌弃的架构图
星标 77,140（今日新增 893）｜HTML ｜https://github.com/cathrynlavery/diagram-design
这是一个 agent 技能，输出单文件 HTML + SVG，共 54 种图表类型，可以按你的品牌色板排字排色，适用于 Claude Code、Codex、Copilot、Cursor 等客户端。项目名就叫着「不要 Mermaid 那种效果」：同样都是自动生成图表，它把版式、留白、层级当作设计问题来处理，而不是当作渲染问题。适合常写技术文档、又受不了 AI 默认生成那套配色和虚线框的人。

**4. mvanhorn/last30days-skill** — 搜「人」而不是搜「编辑」的调研技能
星标 78,909（今日新增 754）｜Python ｜https://github.com/mvanhorn/last30days-skill
一条命令让 agent 横跨 Reddit、X、YouTube、HN、Polymarket 和全网，收集某个话题最近 30 天的真实讨论，再按点赞、转发甚至预测市场的真金白银来排序，输出有出处的摘要。它和传统搜索的区别在于权重：不看你 SEO 做得好不好，只看有没有人真的在讨论、愿不愿意下注。做尽调、选题、竞品调研都能直接用。

**5. jingyaogong/minimind** — 3 块钱、2 小时，从零训出一个 64M 大模型
星标 74,270（今日新增 696）｜Python ｜https://github.com/jingyaogong/minimind
中文项目，主线最小版本体积只有 GPT-3 的 1/2700，普通个人 GPU 就能跑完整个预训练 + SFT + LoRA 流程，代码和结构都做了极简处理，配套 HuggingFace 模型集合。它连续多天上榜，说明现在大家真正想弄懂的是「训练到底怎么跑起来」，而不只是「怎么调 API」。想亲手拆一遍 LLM 全流程，这是目前门槛最低的入口。

**6. HKUDS/CLI-Anything** — 把世界上所有软件改成「agent 可用」
星标 69,406（今日新增 617）｜Python ｜https://github.com/HKUDS/CLI-Anything
主张很直白：「今天的软件给人用，明天的用户是 agent」。项目为各类软件生成标准化 CLI 封装，再通过 CLI-Hub（`pip install cli-anything-hub` 后 `cli-hub install <name>`）分发、安装和管理，社区可以提 PR 贡献新 CLIs。这是在用 Unix 那套老接口，解决 MCP 生态碎片化的问题：CLI 天然可组合、可脚本化、可审计，比一家一个 MCP server 更好维护。

**7. elementalsouls/Claude-BugHunter** — 今日涨幅第一，把红队经验打包成 85 个技能
星标 31,693（今日新增 1,590，全榜最高）｜Python ｜https://github.com/elementalsouls/Claude-BugHunter
面向漏洞挖掘和外部红队工作的 Claude Code 技能包：85 个技能、16 个 slash 命令、681 条公开披露报告模式（608 条逐条标注来源、可审计），覆盖 24 类核心漏洞，另外还有企业身份与基础设施攻击矩阵、项目文件夹脚手架，并集成 Burp MCP。作者称已在授权红队项目以及 DVWA、OWASP Juice Shop、Hacker101 等靶场验证过。单日涨 1,590 颗星，说明「垂直领域技能包」的商业化路径已经跑通。

**8. zhouxiaoka/autoclip** — 开源的 OpusClip 替代品，长视频自动切片
星标 20,174（今日新增 796）｜Python ｜https://github.com/zhouxiaoka/autoclip
本地优先的 AI 剪辑桌面工具，把播客、访谈、课程、直播录像自动切成短视频，生成字幕、封面、标题和发布文案，适配抖音、小红书、TikTok、Reels、YouTube Shorts，内置 MCP 供 agent 调用，零订阅零付费墙。关注它的理由是，它属于「AI 吃掉的第一个成熟 SaaS 品类」：OpusClip 那套按分钟计费的生意，被一个本地应用直接抹平了。

**9. Tracer-Cloud/opensre** — 会读 CI 失败日志、并直接提 PR 的 SRE agent
星标 17,312（今日新增 316）｜Python ｜https://github.com/Tracer-Cloud/opensre
命令行 agent：读取失败的 pipeline run，顺着日志和依赖追踪根因，然后生成修复补丁交给你 review。支持自托管、可接自己的模型，Apache 2.0，目前 public alpha。CI 报错「只告诉你坏了、不告诉你为什么」是每个团队的老痛点，这类能把根因分析和修复写成 patch 的工具，比单纯聊天式的运维助手实用得多。

**10. google-labs-code/stitch-skills** — Google 官方下场做 Agent Skills
星标 15,264（今日新增 468）｜TypeScript ｜https://github.com/google-labs-code/stitch-skills
围绕 Google Stitch（AI 生成 UI 设计）的一套 agent 技能与插件，遵循 Agent Skills 开放标准和 agentskills.io 规范，通过 Stitch MCP server 接入，兼容 Antigravity、Gemini CLI、Claude Code、Codex、Cursor、Copilot。Google Labs 用第三方标准而不是自家私有格式发技能包，这件事本身就是信号：技能层正在形成事实标准。

**11. cursor/plugins** — Cursor 开放插件规范和官方插件集
星标 20,843（今日新增 231）｜TypeScript ｜https://github.com/cursor/plugins
每个插件是仓库根目录下一个独立子目录，自带 `.cursor-plugin/plugin.json` 清单，官方先放出了教学、持续学习（把对话沉淀进 AGENTS.md）、团队工作流等示例。关注它的理由是，Cursor 从「编辑器 + 私有功能」转向「插件市场」，和 VS Code 当年的路线一致，第三方工具会开始往这里迁。

**12. openvinotoolkit/openvino** — Intel 的推理部署工具箱仍在稳定上榜
星标 13,467（今日新增 165）｜C++ ｜https://github.com/openvinotoolkit/openvino
把训练好的模型转换、量化、优化后部署到 Intel CPU/iGPU/NPU 上的开源工具链。相比榜单上热闹的技能包，它属于安静但不可替代的那一类东西：想让模型跑在自己的笔记本、边缘盒子上而不是云 API，绕不开它。

---

**其他上榜（非 AI 主线，供参考）**
- XiaoYouChR/Ghost-Downloader-3 星标 22,686（+826）— 全能下载器，今日涨幅第二，纯工具型刚需
- toeverything/AFFiNE 星标 81,284（+489）— Notion + Miro 的开源合体，隐私优先知识库
- mjmirza/app-store-compliance 星标 10,181（+569）— 128 条 App Store/Google Play 拒审模式与修复方案，另含 117 个合规截止日（EU AI Act、DSA），上架前自查用
- nginx/nginx 星标 34,141（+145）— 官方仓库

---

**今日趋势判断**

三条主线很清楚。第一，**技能包正在商品化**：superpowers、Claude-BugHunter、diagram-design、last30days、stitch-skills 五个都是「给 agent 的技能」，而且开始有人用 85 个技能 + 681 条可审计模式这种重度垂直的方式做壁垒，单日涨 1,590 星。第二，**agent 基建往数据和接口两端下沉**：firecrawl 去做权威数据源，CLI-Anything 去做软件接口标准化，两者解决的是同一件事，也就是让 agent 能可靠地接触真实世界。第三，**本地化与低成本**始终有市场：autoclip 抹平订阅制 SaaS，minimind 把训练门槛压到 3 块钱 2 小时。

值得注意的还有一点：榜单上多个项目明确列出了对 Hermes Agent 的支持，说明「一套技能、多家 agent 通用」已经从口号变成了各家 README 里的默认选项。

（blogwatcher 侧今日无未读条目，本次内容由直接抓取 GitHub Trending 页面获得，16 个项目全部解析完成。）
