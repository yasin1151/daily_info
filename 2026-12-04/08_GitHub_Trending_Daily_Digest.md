
**GitHub Trending 日报 · 2026-12-04（今日新增 stars 排序，已筛选 AI、Agent、LLM、开发工具方向）**

**1. Claude-BugHunter — 给 Claude Code 装一整套漏洞挖掘技能包**
+1,418 stars today｜★34,410｜Python｜https://github.com/elementalsouls/Claude-BugHunter
把外部红队和漏洞赏金的工作流拆成 85 个 skill、16 个 slash command，内置 681 个已披露报告的模式，覆盖 24 类核心漏洞，外加企业身份与基础设施攻击矩阵。值得关注的原因是：这是「Agent 技能包」从写代码扩散到安全攻防的典型样本，也说明从 5 月建仓到 3.4 万星的速度有多快。副作用要留意：这类技能包把攻击面模板化了，防守方压力同步上升。

**2. superpowers — Agentic skills 框架与开发方法论**
+906｜★332,234｜Shell｜https://github.com/obra/superpowers
主张用一套可复用的 skills 和 subagent 驱动的流程来组织软件开发生命周期，而不只是让模型补全代码。它是当前「技能库」生态里星数最高的项目（33 万），几乎成了 Claude Code 和 Codex 类工具的事实参考实现。想理解 Agent 工程化该长什么样，看这一个就够。

**3. firecrawl/firecrawl — 给 Agent 用的网页数据基础设施**
+969｜★216,223｜TypeScript｜https://github.com/firecrawl/firecrawl
抓取、渲染、转 Markdown 一条龙，最近把定位改成「knowledge infrastructure」，并推出 Alexandria 索引库，让 Agent 不用每次现抓网页。Agent 落地的瓶颈正从模型转向数据供给，这类基建是最近增长最稳的一层。竞品多，但它已是默认选项之一。

**4. CLI-Anything — 把任何软件都变成 Agent 原生的 CLI**
+588｜★70,517｜Python｜https://github.com/HKUDS/CLI-Anything
港大数据智能实验室出品，思路是给现有软件批量生成 Agent 可直接调用的命令行接口，配套 CLI-Hub（clianything.cc）做分发。值得看的是路线分歧：一派给软件加 MCP server，这一派认为 CLI 才是 Agent 的通用接口，更轻、更易组合。哪个赢，会决定未来两年工具生态的形状。

**5. minimind — 两小时从零训出 64M 小模型**
+512｜★75,271｜Python｜https://github.com/jingyaogong/minimind
把预训练、SFT、LoRA、DPO 全流程压缩到单卡可跑的教学项目，中文文档非常完整。大模型越来越贵，反而是这种「一个人能跑完整条链路」的小模型教程在持续吸星，是入门 LLM 内部机制性价比最高的路径。

**6. autoclip — 本地优先的开源 OpusClip 替代品**
+702｜★21,552｜Python｜https://github.com/zhouxiaoka/autoclip
一个链接丢进去，长视频自动切成短视频，附字幕、封面、发布文案，适配抖音、小红书、TikTok、Reels、Shorts，同时提供 MCP server，零订阅、全本地。值得关注的是「AI 视频剪辑」这个赛道开始被开源和本地化吃掉，且默认按中国平台的分发规则做适配，而不是先做 YouTube。

**7. last30days-skill — 跨平台社媒研究 Agent 技能**
+687｜★80,204｜Python｜https://github.com/mvanhorn/last30days-skill
自称「#1 agentic social search」，一个 skill 就能跨 Reddit、X、YouTube、TikTok、HN、Polymarket 等 15 个以上来源做主题调研，并汇总近 30 天舆情。对做信息流和舆情监控的人来说，这就是把手工抓取流程产品化，值得直接拿来对照自己的脚本。

**8. diagram-design — 让 coding agent 画出「编辑级」图表**
+761｜★78,554｜HTML｜https://github.com/cathrynlavery/diagram-design
支持 Claude Code、Codex、Copilot、Cursor 等，54 种图表类型，输出自包含 HTML + SVG，README 里明确写着「不要 Mermaid 那种敷衍图」。这说明一个真实痛点：Agent 生成的架构图长期丑且难改，用 SVG 直出替代 Mermaid 是个聪明的切入点。

**9. stitch-skills — Google 官方的 Agent Skills 库（配 Stitch MCP）**
+493｜★16,102｜TypeScript｜https://github.com/google-labs-code/stitch-skills
按 Agent Skills 开放标准写的一组技能，用于配合 Stitch MCP server 做 UI 生成，兼容 Antigravity、Gemini CLI、Claude Code、Cursor。值得看的是信号：Google 在推自己的 skills 规范并主动兼容别人家的 coding agent，标准之争已经开始。

**10. opensre — 面向 CI/CD 可靠性的开源 Agent**
+366｜★18,010｜Python｜https://github.com/Tracer-Cloud/opensre
定位是「CI/CD 的 on-call 同事」，接 Datadog、Grafana、GitLab CI，做告警关联、故障定位、事故管理，12 月 3 日仍在提交。SRE 与运维是 Agent 落地最容易被低估的场景，因为结果可验证、闭环清晰。

**11. cursor/plugins — Cursor 官方插件规范与示例**
+287｜★21,359｜TypeScript｜https://github.com/cursor/plugins
公开插件规范和官方插件集，等于把 IDE 的扩展面开放给第三方与 Agent。对做开发工具的人来说，这是判断 Cursor 生态走向的一手材料；748 个 open issue 也说明社区胃口很大、规范还在快速变形。

**12. openvino — Intel 的 AI 推理优化与部署工具链**
+128｜★13,736｜C++｜https://github.com/openvinotoolkit/openvino
老牌推理部署工具包，覆盖 CV、扩散模型、生成式 AI 的量化与端侧加速。星数增长不快，但它是 MLOps 里最实用的一类基础设施——模型训完之后真正落地到 Intel CPU、核显、NPU 上，绕不开它。

**其他上榜但不属于 AI 方向：** AFFiNE（知识库，+448）、Ghost-Downloader-3（下载器，+834）、app-store-compliance（应用商店合规 playbook + agent skill，+399）、nginx（+119）。

**一句话观察：** 今天榜单前十里七个是「给 Agent 用的东西」——技能包、数据供给、CLI 接口、出图工具，而不是模型本身。热度已经整体从「训模型」迁移到「让模型能干活的外围层」，其中安全（BugHunter）和剪辑（autoclip）两个垂直方向跑得最猛。
