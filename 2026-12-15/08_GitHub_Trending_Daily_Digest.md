
今日 GitHub Trending 共抓取 13 个热门仓库，其中 AI、Agent、MLOps 相关项目有 8 个值得关注。按今日新增 star 数排序如下：

---

## 1. HyperFrames — 用 HTML 写视频的开源 AI 视频编辑器
- **简介**：HeyGen 官方开源，可剪辑自己的素材，也可用 Claude Code、Codex 或免费 Studio 应用生成和重制任意视频。核心思路是写 HTML + GSAP 动画，再由 Puppeteer 逐帧渲染成 MP4，并内置 ffmpeg 处理。**今日 +1,923 stars**
- **为什么值得关注**：它把视频生产变成“写代码 + 渲染”，定位是 Remotion 替代品；同时官方做了 agent-skills 和 MCP 接入，在 Claude Code 或 Codex 里能直接产出视频；Apache-2.0，有商业公司提供支持，是今天信号最强的项目。
- **Stars**：104,053（+1,923 today）｜TypeScript｜Apache-2.0
- **链接**：https://github.com/heygen-com/hyperframes

## 2. context-mode — 把工具输出挡在 agent 上下文窗口之外的本地插件
- **简介**：免费、在本地运行的插件，会把 bash、搜索等工具调用产生的大段输出放进沙盒，并用 SQLite FTS5 做检索，只把少量命中结果返回给模型。官方宣称可让上下文中的字节数减少 99%。它支持 Claude Code、Codex、OpenCode、Gemini CLI、Copilot CLI、Pi、OpenClaw 等十来个 harness，零遥测。**今日 +1,524 stars**
- **为什么值得关注**：长会话最大的成本来源是大段日志和搜索结果不断占用上下文。它不改模型，也不换 harness，只把上下文管理做成中间层，属于“上下文工程”这一类里最容易直接使用的一个；多 harness 兼容也说明它是针对整个 agent 生态设计的。
- **Stars**：40,285（+1,524 today）｜JavaScript
- **链接**：https://github.com/mksglu/context-mode

## 3. llmfit — 一条命令确认哪些模型能在你的机器上运行
- **简介**：内置数百个模型与推理后端（GGUF、MLX、llama.cpp、Ollama 等），根据本机的显存和内存直接筛出能运行哪些模型、以什么量化程度运行。**今日 +553 stars**
- **为什么值得关注**：本地部署的痛点是反复试参数、反复下载模型。它把“我的显卡能跑什么”变成一次查询，说明本地推理生态正在从面向部署工程师转向面向普通开发者。项目用 MIT 协议，在 Rust 项目中比较少见。
- **Stars**：40,730（+553 today）｜Rust｜MIT
- **链接**：https://github.com/AlexsJones/llmfit

## 4. Shannon — 会实际发起攻击来验证漏洞的 AI 渗透测试器
- **简介**：面向 Web 应用和 API 的 AI pentester。读源码、找攻击面、**执行真实 exploit** 证明漏洞可利用，输出 SARIF 格式结果，可接 CI/CD。**今日 +672 stars**
- **为什么值得关注**：多数 AI 安全工具停在“扫描 + 建议”这一步，它强调可复现的 PoC，所以结果更可信。它可接入流水线、覆盖 OWASP 类目，属于把红队能力产品化的方向；争议点也在这里：AGPL-3.0，且自动执行攻击需要严格的隔离环境。
- **Stars**：54,042（+672 today）｜TypeScript｜AGPL-3.0
- **链接**：https://github.com/KeygraphHQ/shannon

## 5. hermes-agent — Nous Research 的“会成长的 agent”
- **简介**：Nous Research 开源的通用 agent 框架，主打技能（skills）和记忆可以持续累积，不依赖固定工作流。**今日 +676 stars**
- **为什么值得关注**：skills 和记忆持久化正成为各家 agent 产品的分水岭。它把可扩展的 skill 系统作为核心设计，很适合拿来对比 Claude Code、Codex 这类产品的思路差异。
- **Stars**：272,272（+676 today）｜Python
- **链接**：https://github.com/NousResearch/hermes-agent

## 6. free-claude-code — 多 harness 白嫖 Claude Code/Codex 的“免费 token”方案
- **简介**：主打“1.3B+ 免费 token”，可在终端、IDE、手机、浏览器里用 Claude Code、Codex、Antigravity、OpenCode 等十余种 harness，支持多模型、语音，自称 ToS friendly。**今日 +500 stars**
- **为什么值得关注**：这类项目热度高，也最能反映市场情绪：大家想用最强的 agent 工具，但不愿付全价。需要注意的是，其供应链和合规风险不低；它依赖第三方免费通道，随时可能失效或泄露数据，**建议只做观察，别在关键环境用**。
- **Stars**：79,989（+500 today）｜Python
- **链接**：https://github.com/Alishahryar1/free-claude-code

## 7. openai/skills — Codex 的官方 Skills 目录
- **简介**：OpenAI 官方维护的 Codex skill 集合，可安装并直接复用的能力包。**今日 +185 stars**
- **为什么值得关注**：OpenAI 开始用 skill 目录的方式标准化 agent 能力，这和 Anthropic 的 skills 生态思路类似。如果你的 Codex 配置还停在自定义 prompt 阶段，可以先从这个目录看官方推荐的玩法。
- **Stars**：29,837（+185 today）｜Python｜无 license
- **链接**：https://github.com/openai/skills

## 8. openai-cookbook — OpenAI API 官方示例与指南
- **简介**：官方维护的 OpenAI API 用法示例库（Notebook 形式）。**今日 +70 stars**
- **为什么值得关注**：属于常青项目，热度通常随新模型、新 API 发布而来；今天上榜可能和近期 API 更新有关，适合用来查最新功能的写法。
- **Stars**：78,102（+70 today）｜Jupyter Notebook
- **链接**：https://github.com/openai/openai-cookbook

---

**今日观察**：榜单明显分成两条主线——一是 **“agent 周边中间层”**（context-mode 管上下文、hyperframes 管视频产出、openai/skills 管能力封装），二是 **“本地、可落地”**（llmfit 查硬件、shannon 做安全验证）。另外，榜单里还有 Minecraft 用 Rust 重写、qBittorrent、scrcpy、libredesk 等非 AI 项目；有一个成人内容聚合客户端今天 +3,388 stars，但它在榜单里是新条目，值得留意的只是说明流量型内容仍最容易冲榜。

已标记 4 条未读为已读。
