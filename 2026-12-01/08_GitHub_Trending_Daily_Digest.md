
今日 GitHub Trending 已抓取完成，AI/Agent 相关项目如下。

---

# GitHub Trending 日报 · 2026-12-01

今日榜单 16 个项目中 13 个与 AI/Agent/开发工具有关，呈现一个明显趋势：**技能包（skills）和方法论层正在成为主角，模型本身不再是焦点**。

## 头条三条

**1. Claude-BugHunter — 把 Claude 训练成渗透测试员**
一个自包含的 Claude Code 技能包：85 个技能、16 个斜杠命令、681 条已披露漏洞报告模式（其中 608 条单独引用、可审计），覆盖 24 类核心漏洞，带企业身份与基础设施攻击矩阵、Burp MCP 集成。已在授权红队项目和 DVWA、Juice Shop 等靶场验证。
为什么值得关注：Agent 技能正在从"帮我写代码"走向"替代一个专业工种"，安全测试是目前跑得最实的落地场景；而且它把"披露报告可溯源"当成质量门槛——这条标准迟早会蔓延到所有技能包。
Stars 30,123 · 今日 +1,514 · https://github.com/elementalsouls/Claude-BugHunter

**2. superpowers — 给编码 Agent 的整套开发方法论**
不是提示词集合，而是一套可组合的技能 + 强制调用机制的完整 SDLC 流程。支持 20+ 客户端：Claude Code、Codex、Cursor、Gemini CLI、Copilot CLI、Kimi Code、Qwen Code，以及 Hermes Agent 本身。
为什么值得关注：33 万星说明大家真正的痛点在"流程约束"而不是"模型能力"——Agent 会写代码但不会按工程规范推进，这是当前最普遍的问题。
Stars 330,768 · 今日 +910 · https://github.com/obra/superpowers

**3. firecrawl — Agent 的知识供给层**
把任意网页抓取、搜索、转成干净 Markdown，喂给 Agent 做上下文。定位已经从"爬虫"变成"知识基础设施"。
为什么值得关注：Agent 的瓶颈早就从推理转移到"喂什么料"。抓取层的稳定性直接决定了下游所有 Agent 应用的天花板。
Stars 213,741 · 今日 +796 · https://github.com/firecrawl/firecrawl

## 值得一看

**last30days-skill — 搜索人，而不是搜索编辑**
Agent 技能，跨 Reddit、X、YouTube、HN、Polymarket 和网页调研任意主题。README 有 12 种语言版本（含简体中文）。
值得关注：它的口号点破了一个转向——信息源从媒体二手解读回归真人原话，和你现在这套舆情流程是同一个方向。
Stars 78,200 · 今日 +768 · https://github.com/mvanhorn/last30days-skill

**AutoClip — 开源自托管的 OpusClip 替代**
本地优先的 AI 视频切片：智能重构、字幕、封面、标题，内置 MCP 供 Agent 调用，零订阅。
值得关注：视频二次创作正在从 SaaS 月费转向"本地跑 + MCP 暴露能力"，对成本敏感的使用者直接可用。
Stars 19,408 · 今日 +737 · https://github.com/zhouxiaoka/autoclip

**CLI-Anything — 让所有软件变成 Agent 原生**
HKUDS 出品，把任意软件包装成 Agent 可调用的 CLI 接口。
值得关注：这是 Agent 工具化最关键的一层中间件——生态里没有 API 的软件，都靠这类项目接入。
Stars 68,801 · 今日 +724 · https://github.com/HKUDS/CLI-Anything

**diagram-design — Agent 出图，而且出得能见人**
给 Claude Code、Codex、Copilot、Cursor、Factory Droid 生成"编辑级"图表的技能包，输出 drawio / mermaid / SVG。
值得关注：Agent 的产出物正在从代码文本扩展到图形资产,这是设计工作被 Agent 侵入的第一个信号。
Stars 76,185 · 今日 +685 · https://github.com/cathrynlavery/diagram-design

**minimind — 两小时从零训出 64M 大模型**
中文项目，完整走一遍预训练到 SFT 全流程。
值得关注：实用价值有限，但"消费级硬件两小时跑通全链路"仍然是理解 LLM 内部机理最快的路径，适合作为教学基座。
Stars 73,660 · 今日 +683 · https://github.com/jingyaogong/minimind

**stitch-skills — Google Labs 官方下场做 Agent 技能**
配合 Stitch MCP server 使用的 Agent Skills 库，遵循官方技能规范。
值得关注：大厂开始给"技能"定标准了,这通常意味着格式竞争要开始了。
Stars 14,843 · 今日 +571 · https://github.com/google-labs-code/stitch-skills

**OpenSRE — CI/CD 故障的自愈 Agent**
读失败的流水线日志、追踪根因、直接提 PR 让你 review，自托管、自带模型。目前 public alpha。
值得关注：DevOps 是 Agent 落地性价比最高的场景之一——问题边界清晰、有客观成功标准（流水线绿了没）。
Stars 17,009 · 今日 +319 · https://github.com/Tracer-Cloud/opensre

## 其他一行带过

- **cursor/plugins**：Cursor 插件规范与官方插件，生态入口。20,616 stars，今日 +249 · https://github.com/cursor/plugins
- **app-store-compliance**：上架审核避坑手册 + 预提交检查（128 条规则），9,762 stars，今日 +539 · https://github.com/mjmirza/app-store-compliance
- **openvino**：Intel 推理优化与部署工具包，13,300 stars，今日 +144 · https://github.com/openvinotoolkit/openvino

（nginx、AFFiNE、Ghost-Downloader-3 与 AI 无关，已排除）

---

备注：blogwatcher 的 GitHub Trending 源报告 0 条新增，与线上页面不符——该源的 HTML 解析疑似失效，本期数据改为直连 GitHub Trending 页面 + API 补全准确星数。已执行标记已读。
