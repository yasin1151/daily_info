
**橘鸦AI早报 · 2026-12-17**（本期 34 条，已筛选出 10 条）
https://daily.juya.uk/issues/2026-12-17/

---

**1. Google 推出网络安全模型 Gemini Titanium**

核心变化：Google 发布了一个专门用于网络安全的模型 Gemini Titanium，支持漏洞发现、修复、渗透测试以及恶意软件逆向分析。Google 称，早期测试的研究团队在 48 小时内借助它发现并报告了 100 多个零日漏洞。该模型目前仅通过 Fairwind Program 的 Beacon 级别向通过额外审核的安全合作伙伴和关键基础设施客户开放。定价为输入 $6，输出 $30，均按每百万 token 计费；未来几周将接入 CodeMender。

影响：漏洞挖掘正从人工加扫描器转向模型驱动，攻防两侧会同步加速；审核制开放而非公开 API，说明 Google 将其视为敏感能力管控，而非普通商业化产品。

https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/

---

**2. Google 发布 Gemini Live 1 与 Live Duplex 1 实时对话模型**

核心变化：Live 1 面向语音 agent，支持 70 多种语言；Duplex 1 是能同时看、听、说的全双工模型，可在对话中主动回应或打断用户，主要针对英语优化。两者可在 Google AI Studio 试用，并通过 Live Interactions API 接入，缓存输入 token 的价格减免 95%。搭载 Live 1 的 Gemini Live 已开始在 Gemini App 移动端推送。

影响：能够打断是语音 agent 从一问一答转向实时对话的关键差别；95% 的缓存折扣明显是在降低实时语音 agent 的高 token 消耗成本。

https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/

---

**3. 字节发布 Seedance 2.6，双版本并行，预告 3.0 在 2027 年春节前后**

核心变化：火山引擎发布视频生成模型 Seedance 2.6，同时提供旗舰版（支持 720P、1080P 和原生 4K）和面向高频创作的 Flash 版（720P、1080P），API 近期上线。官方称，以 2.5 为基准的 6 项内部 Elo 评测全部进步，并强化了多模态参考、编辑与延长、高动态动作、画面美感和指令遵循。用户数已突破 4000 万，与 Adobe、Canva 合作。两项披露值得注意：梁汝波称该模型可复用五年前搜索推荐淘汰芯片运行，单颗成本约 30 美元，高性能算力优先留给文字大模型；谭待预告 Seedance 3.0 将在 2027 年春节前后推出。

影响：用旧推理芯片运行视频生成，说明视频模型的单位成本还有下降空间；先发布 2.6，把 3.0 排到春节，属于分段释放能力的节奏，竞品能利用的时间窗口只有几个月。

https://mp.weixin.qq.com/s/-zMuO5BAnWieU9AL2IoIJg

---

**4. 字节 Seed-2.2-turbo 与 Coze-2.2-turbo 上线，TRAE 匿名模型 Kuka-T 的身份公开**

核心变化：Seed-2.2-turbo 新增音频输入，支持并行工具调用、可调思考深度和异常回退，并提供上下文缓存与批量推理，用于降低调研、数据分析、长文档场景的成本。Coze-2.2-turbo 基于 Seed 打造，面向企业编程与 Agent 场景，token 效率更高，已在芯片、游戏、Java 全栈和办公营销场景验证，也就是 TRAE 此前限免两周的匿名模型 Kuka-T。TRAE 中国版已开放体验，12 月 30 日前全员 5 折、会员 2.5 折，高峰期可能排队。

影响：先以匿名模型投入真实流量测试，再回到正式品牌发布，是字节惯用的验证路径；折扣力度也表明，国内编程 Agent 已进入价格战。

https://mp.weixin.qq.com/s/iwnGOob4vncrN0Br-kOWsQ

---

**5. Meta 推出 Muse Image 2 与 Muse Video 2，开放 API**

核心变化：两款模型已通过 Meta Model API（muse-image-2.0 / muse-video-2.0）和 Muse Code 开放，Adobe、fal 也将提供支持。Image 2 提升了真实感、信息图表等事实准确性和跨帧角色一致性，支持多参考图匹配主体或风格、局部自然语言编辑和多轮迭代。Video 2 支持文本、图像、视频和音频多模态参考，能生成 4 到 30 秒 720p 有声视频（含环境音与对白），提供 21:9 到 9:16 六种画幅，支持从末帧续写、编辑风格和动作，以及把 3D 灰模转为成片。官方 Skills 可先出角色与分镜，再串成完整视频。定价：图像 $0.01/张，视频输入和输出各 $0.08/秒。

影响：Meta 把分镜到成片的流水线做成官方 Skills，并按秒定价公开出售；按 $0.08/秒计，30 秒约 $2.4，价格直接用于对标视频生成市场价格；对话式反复改图、续帧才是产品竞争点。

https://research.meta.ai/blog/muse-video2-and-image2

---

**6. Perplexity 开源 Hydra 1 Flash，321B 多智能体研究模型**

核心变化：Perplexity 开放了 Hydra 1 Flash 的模型权重，并开源配套运行框架和命令行工具。该模型有 321B 参数，基座为智谱 GLM-5.3-Flash，通过异步强化学习训练；多个智能体借助共享消息板分工，搜索网页并互相核查资料。Vals AI 独立评测中，未经额外训练的单智能体 Hydra 全项通过率为 55.77%，在开放权重模型中排第一（基座为 47.60%）；单题模型成本 $0.09，基座为 $0.23。

影响：美国公司用中国开源模型作基座、训练完成后再开源，是当前开源格局的一条现实路径；共享消息板式多 agent 分工是具体架构层面的解法，并非只在提示词上层层叠加。

https://huggingface.co/perplexity-ai/hydra-1-flash

---

**7. Codex 桌面版：默认审批改为 Approve for me，新增模型供应商图形界面**

核心变化：OpenAI 将 Codex 桌面应用的默认审批设置改为 Approve for me，用户此前自选及 Business/Enterprise 管理员已选的设置保留；用 ChatGPT 账号登录时，自动审查不计入使用额度。同时有用户发现 Codex 应用新增模型供应商设置界面，可接入 Amazon Bedrock Runtime、Bedrock Mantle、Google Cloud 以及兼容 OpenAI 接口的自定义端点；有人反馈切换供应商后仍需重启。

影响：默认从逐条批准改为自动批准，是 agent 权限模型的实质性放松，企业侧须靠管理员设置限制；供应商图形界面配置化说明 Codex 正从 OpenAI 专属客户端转为多模型外壳，对自建网关或自部署模型的团队影响更直接。

https://x.com/OpenAIDevs/status/2133268232807358505

---

**8. Anthropic 的 Claude Platform OpenTelemetry 追踪正式可用**

核心变化：OTel 追踪正式可用，覆盖 AWS 上的 Claude Platform 以及 Google Cloud 上由 Anthropic 管理的 Claude Models。可追踪 Messages API 请求、批量请求和 Claude Managed Agents 会话，查看 MCP 工具调用，并按终端用户查看 token 用量与错误。默认只包含元数据，也可配置为纳入模型提示和回复。

影响：可观测性是 agent 从演示走向生产的主要阻塞点之一；功能转为正式可用后，可直接接入现有 OTel 监控组件，无须自己实现埋点；默认不采集内容且可开关，也回应了合规要求。

https://claude.com/changelog/opentelemetry-for-claude-platform-is-generally-available

---

**9. Nous Research 的 Hermes Agent 应用上架 Google Play**

核心变化：Hermes Mobile 上架 Google Play，用户可用手机向开源 agent 发送任务，使其搜索网页、编写代码、编辑文件。登录并选择订阅方案后，可使用 Hermes Cloud，也可连接自部署在电脑或服务器上的 Hermes Agent。支持设置定时任务、创建多个 agent、语音对话，并与 Hermes Desktop 同步聊天记录。

影响：开源 agent 开始具备移动端原生入口，形成“本地实例与云端兜底”双模式；对自托管用户而言，在手机上触达本机或服务器上的 agent 是实际新增的功能面。

https://play.google.com/store/apps/details?id=ai.nousresearch.hermes.mobile

---

**10. 行业三条**

- **百度文心智能体平台将于 2026-12-31 0 点停运**：用户已创建的智能体、插件、工作流和知识库届时全部不可用；官方要求提前备份迁移，有收益的用户尽快去百度交易平台提现。国内智能体平台进入关闭平台阶段，存量 agent 资产需另寻迁移目的地。https://agents.baidu.com/community/list.html?categoryId=3
- **Claude 封号误伤正常账号**：Anthropic 的 Lydia Hallie 承认近期封禁中误伤了一些正常账号，增多的原因关联账号农场倒卖访问权限、大规模蒸馏和网络攻击；在不受支持地区使用服务、为绕过封禁新注册的账号被封数量也在上升。她建议登录原账号在受限页面申诉，不要重新注册。重度依赖 Claude 的团队应把账号风险和迁移预案写入流程。https://x.com/lydiahallie/status/2133283399297298466
- **OpenAI 部分高管据称讨论春季上市**：The Information 报道，部分高管讨论最早 2 月公开 IPO 申请文件，为春季上市铺路；若成行，将是不到一年内第三宗估值超过 1 万亿美元的 IPO，其亏损问题也会被放大审视。https://x.com/theinformation/status/2133244707798941904

---

*本期已读（8174 篇文章中的最新一期 2026-12-17），未读队列已清空。未入选：Qoder 限时折扣、Antigravity 首 token 延迟降低 8.5%、Arena API 聚合、DeepSeek App 语音通话扩大开放、Gemini Notebook 音频概览、剪映 MCP 插件、豆包座舱助手、AA-3D v2、WBench-Long、TypeSafe Jev 1.16、Comfy Tatami、ElevenLabs Dubbing v2.5、微软视频模型扩至 7 款、Gemini Chat 与 Tasks 合并计划、Skydive 假期免费试用。*
