
**GitHub Trending 今日 AI 热门（2026-12-07）**

今天榜单上，本地推理和 Agent 基础设施两类项目最突出，占据了大部分席位。

---

**1. icm-architect：用文件夹结构当 Agent 架构**
把任意流程或想法设计成一个 ICM 工作区：编号文件夹承载执行顺序，层级承载上下文范围，纯 Markdown 文件承载状态。不需要编写编排代码，一个 Agent 读对文件，就能完成多 Agent 框架的工作量，人也能直接打开文件夹，查看当前状态。
为什么值得关注：今日涨幅榜第一（+2,810），而且明确支持 Hermes Agent、Claude Code、Codex、Gemini CLI 等所有能读 SKILL.md 的 Agent。这是对「多 Agent 编排」的另一种思路：用结构替代代码，符合当前过度工程化的反思。
Stars 7,239（+2,810）· https://github.com/RinDig/icm-architect

**2. Strata：一键在消费级硬件上跑大模型**
C++ 写的本地推理引擎，Windows、Linux、Mac 都只需一个安装包，支持 Intel、AMD、Nvidia、Apple 全系硬件。首次启动时会自动下载匹配显卡的引擎，不需要账号。
为什么值得关注：共 53.7k stars 却今日仍得到 +1,171 的增长，说明「本地跑大模型」仍是最大的刚需。推荐模型列表里已经出现 Qwen4-35B-A3B、Tencent Hy4-Flash 等新一代 MoE，生态跟进很快。
Stars 53,738（+1,171）· https://github.com/Niko1221/Strata

**3. OpenWorker：吴恩达的桌面 AI 同事**
Andrew Ng 团队出的桌面应用加 Harness SDK。桌面端用来做研究、写作、review 代码、整理文件夹；SDK 让你基于同一套 harness 构建自己的 Agent 应用。可以自带模型 key，也可以本地通过 Ollama 运行，权限和需要人工确认的动作都能单独设置。
为什么值得关注：看点是「Harness SDK」这个定位——它不只发布一个产品，还发布了构建 Agent 桌面应用的一组基础组件。而且它不绑定云厂商，本地和云端模型可以自由选择。
Stars 21,327（+498）· https://github.com/andrewyng/openworker

**4. OpenUI：生成式 UI 的开放标准**
全栈、框架无关的 Generative UI 框架，核心是 OpenUI Lang，一种紧凑、面向流式输出的、用来描述模型生成界面的语言。官方运行时覆盖 React、Vue、Svelte、Angular，React 还自带组件库和现成聊天界面。官方宣称比 JSON 少用最多 67% token。
为什么值得关注：模型输出不再只是文字，直接给出结构化界面；而且用流式语言省 token，正好切中「Agent 输出成本」这个痛点。这条赛道还早，值得先占位。
Stars 19,243（+1,055）· https://github.com/thesysdev/openui

**5. Chrome DevTools MCP：让编码 Agent 直接操控浏览器调试**
把 Chrome DevTools 的能力暴露成 MCP 工具，编码 Agent 可读取 DOM、网络请求、控制台、性能面板。
为什么值得关注：61k stars 说明它已经是不用特别说明的默认配置。它解决了 Agent 写前端时的核心问题：Agent 看不到页面，只能靠猜。
Stars 61,324（+405）· https://github.com/ChromeDevTools/chrome-devtools-mcp

**6. VoiceStudio：完全本地的 ElevenLabs 替代**
语音克隆、音色设计、视频配音、听写、转写、有声书制作，覆盖 646 种语言，全流程本地运行。
为什么值得关注：+736 是今日第二高涨幅。本地、多语言、从克隆到配音一条龙，对内容和出海团队有实际替换价值；但也值得警惕——124k stars 的体量与项目知名度不太匹配，可以留意它的开源许可和实际可用性。
Stars 124,488（+736）· https://github.com/debpalash/VoiceStudio

**7. Unsloth：本地运行和训练 LLM、扩散模型的图形界面**
新增了本地 UI，支持 GGUF、MLX，以及 Qwen4、DeepSeek-V4.1、MiniMax-H3、Gemma 4、FLUX 等。
为什么值得关注：Unsloth 原来靠训练加速出名，现在补充了本地 UI，等于把「跑模型」和「训练模型」整合到了同一个入口，对只有单卡的用户更友好。
Stars 81,646（+476）· https://github.com/unslothai/unsloth

**8. Infisical：密钥、证书、访问权限和 AI Agent 的统一管控**
开源秘密管理平台，新版把 AI Agent 也纳入了凭证和权限体系。
为什么值得关注：+702 的高增长指向一个真实痛点：Agent 一旦拿生产环境的 key，失控风险比人更大。给 Agent 发放限制作用范围的凭证、审计它的调用，正在变成企业上 Agent 的前置条件。
Stars 32,558（+702）· https://github.com/Infisical/infisical

**9. omlx：Apple Silicon 上的 LLM 推理服务**
带连续批处理和 SSD 缓存，从 macOS 菜单栏管理，专门针对 Apple Silicon 内存统一架构做优化。
为什么值得关注：Apple 芯片跑本地模型一直缺少「生产级」服务端。SSD 缓存支持超过内存容量的模型，是对 Mac 用户最实用的一项改进。
Stars 24,745（+307）· https://github.com/jundot/omlx

**10. basalt：专为 NVIDIA Blackwell 优化的本地推理引擎**
支持 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Gemma 4、GLM-5.3-Flash；MoE 模型的专家权重放不进显存时溢出到系统 RAM，可多卡；对外提供 OpenAI 和 Anthropic 兼容 API。
为什么值得关注：新架构刚上市时推理引擎适配往往会滞后，这类项目补的就是这段空白（sm_120 / DGX Spark GB10）。项目方还在公开征集 Blackwell 算力做测试，说明确实缺硬件验证。
Stars 3,388（+304）· https://github.com/jesdga95/basalt

**11. Decepticon：自主红队渗透 Agent**
自主执行红队测试的 Agent，README 自己先吐槽「又一个 AI 黑客？让我们猜——它跑个 nmap 写份报告」。项目正在整体移植到 Rust，并做桌面版。
为什么值得关注：安全 Agent 已经从「生成报告」转向「真正执行攻击链」。项目方主动撇清和那类只生成报告的工具，值得观察它能否做到真正的多步利用。
Stars 7,772（+73）· https://github.com/BitterSecurity/Decepticon

---

**一句话趋势：** 今日榜单的主题是「本地化」和「Agent 的基础设施化」——本地推理引擎（Strata、omlx、basalt、Unsloth）占了四席，同时面向 Agent 的凭证管控（Infisical）、浏览器调试（DevTools MCP）、界面输出标准（OpenUI）、架构方法论（icm-architect）形成了一整套配套基础。资本和注意力正在从「更大的模型」转向「让 Agent 真正跑在生产环境里的那些中间件」。
