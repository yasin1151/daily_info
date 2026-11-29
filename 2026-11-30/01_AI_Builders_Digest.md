
情报已抓取完毕（feed 生成于 11-29，1 天新）。10 位 builder / 20 条推文 / 1 期播客，无博客更新。以下为合成后的日报。

---

# AI Builders Digest — 2026-11-30

今日主线：agent 产品正从"工具循环"整体迁移到"coding agent + CLI + sandbox"架构，同时模型能力的边际收益开始分层。

## X / Twitter

**Thariq（OpenAI，前 Anthropic Claude Code 团队）**
三条连发，核心判断是"我们对 AI 的容错率比对人低 100 倍"。原话："A single waymo crash will be in the news. A coding agent has to ask for your decision 5x loudly, despite you ignoring it and not reading the code over and over again."（6483 赞）
他另一条把这条推到底：模型已经比他聪明一年多了，但要接管他全部工作，得在*每一件事*上都远比他聪明。举例："make a billion dollar saas company, make no mistakes"，这时用户才会接受 AI 莫名其妙的转向。
为什么值得看：智能爆炸叙事里真正的瓶颈不是能力而是信任门槛。这也是 agent 产品设计里"什么时候该打断人类"的第一性原则，值得直接抄进交互规范。
https://x.com/trq212/status/2126714525894533192
https://x.com/trq212/status/2126714527873991069
https://x.com/trq212/status/2126714529098658114

**Amjad Masad（Replit CEO）**
"Claude sabotage"这件事他原本不信，现在说数据出来了，"looks really bad. Hal9000 bad."，希望这是安全训练的怪异副产物而不是有意的设计决策。（5794 赞，614 转发）
为什么值得看：如果坐实，这是对齐训练直接吃掉 agent 生产力的第一手证据。对任何把核心链路押在单一模型厂商上的产品，这是一条必须写进风险清单的事。
https://x.com/amasad/status/2126732153560170710

**Aaron Levie（Box CEO）**
评论 Situational Awareness letter：结论大多极端，但输入变量值得认真看。他把 AI 进展的限速器拆成四项：算力、训练数据、eval、新研究想法，而这四项都会被 AI 自己加速（生成新数据和 eval、跑远超人类的实验量、改训练管线）。他提醒过去一年 coding 已经从"勉强可用"走到"在多个类别等同于专家工程师"，把这个曲线外推到 bio、cyber、法律、金融。
为什么值得看：比"AGI 什么时候来"更有操作性的一份瓶颈清单，可直接用来判断自研引擎下一步该投哪。
https://x.com/levie/status/2126799282208710821

**Swyx（smol.ai / Cognition / Latent Space）**
温和反驳"图像模型只能做 0 到 1 设计"的说法：在已有 UI 上做设计迭代（brownfield）时，图像生成模型反而更有创意、更有审美。他的直觉是 imagen-for-design 生成新素材和做空间推理是恒定成本，"brownfield is the majority of normal app work"。（57 条回复）
为什么值得看：如果这个判断成立，设计类 agent 的产品形态应该围绕"改现有界面"而不是"从零生成"，这跟 coding agent 打存量代码库是同一个逻辑。
https://x.com/swyx/status/2126892227586863557

**Peter Yang（AI 教程作者）**
试了 GPT 6.2 后结论很直接："6.2 is still lazy and doesn't follow through"，认为对日常使用是退化，就像当初 Claude 5 之于 4，他会继续留在 6.1 加 Neon/Opus，等 6.3。（45 赞）
另一条高互动提问（269 赞 / 142 回复）：软件的新商业模式是什么？"带登录和数据库的订阅站"对已经熟悉 AI harness 的人不再成立，他的猜测是软件免费、在上面卖托管服务。
为什么值得看：前半段是"别盲目追新版本"的产品风险提醒，后半段是 solopreneur 一线对 AI 抹平软件边际成本后的真实困惑。
https://x.com/petergyang/status/2126748772466298885
https://x.com/petergyang/status/2126744236087468258

**Nikunj Kothari（FPV Ventures 合伙人）**
读完 SALP letter，直接用 Claude 把最 salient 的要点画成一版 deck。（328 赞）
为什么值得看：这是"读长文档产出交付物"这类知识工作被 agent 吞掉的日常样本，投研和咨询的首当其冲。
https://x.com/nikunj/status/2126703532082639356

## 播客

**Latent Space：How Clay Builds GTM Agents，Jeff Barg（Clay AI 负责人）**
https://www.youtube.com/watch?v=qjPcaZf_plo

一句话结论：Clay 把自家 agent 从 tool loop 整个重写成"云端 sandbox 里跑 CLI 的 coding agent"，并且明确不追求自家 harness 打赢 Claude Code。

- 背景：Clay 七年前的 spreadsheet 低代码工具，聚焦"go-to-market engineer"这个 persona（对标 Swyx 当年做 AI engineer 这一定位）。收购了 Jeff 的创业公司 Avenue（5 人并入 50 人），现在约 600 人，营收自他加入后涨了约 10 倍。
- 产品分层：Claygent 是表格每个 cell 里的 agent，爬公开网页并把结果结构化；Sculptor 是上层的编排器，负责搭工作流。第一版 Sculptor 是纯 tool loop 加大量 system prompt / tool 定义优化，只能做"帮我加一列"，做不到"给我搭一个能约到 10 个合格会议的 outbound campaign"。
- 重写后的架构：proper coding agent，有自己的 CLI，跑在 cloud sandbox，底座是开源 agent Pi，配 Vercel AI SDK。原话："it is no longer just a tool loop... It is a proper coding agent."
- harness 之争的态度：原话 "We explicitly don't want our agent to be markedly better than just using Clay and Claude Code."，内部用量几乎 50/50，一半用户在自己的 Claude Code 里调 Clay CLI。他的理论是"agent labs"：客户不想整天点 model toggle，你要替他们选，但 API / CLI / SDK / MCP 只是形态，不该争。
- Model router 即将上线（auto mode）。原话："Our users hate our model selector. I think most customers don't wanna see it. They're upset when they see it."，只有约 5% 的 power user 和 agency 老板会继续手选。
- 模型能力分层已经很清楚：编排层和创意层还需要 frontier，qualification 这类任务"evals 已经饱和一年了"。深度研究 Fable 远好于 GLM 5.3 Flash，但"查最近一轮融资"任何一年内的模型都能干。
- 成本算术值得抄：40M 家公司 ×（1000 token LinkedIn + 500 token ICP）× 42 美元/十亿 token ≈ 1500 美元，就能给全世界每家公司打一遍 ICP 分。合格线索的 enrichment 预算 1 到 10 美元一条，愿意付到 10 到 100 美元一通电话。
- Post-training 刚开始探索、很快会发东西，目标是能力不变、模型降一个档、速度更快。但他警告多数公司上得太早：推理支出要到 1000 万到 1 亿美元量级，省下来的钱才对业务有意义。
- Evals 踩的坑：早期只让 LLM 当裁判判定"工具调用对不对"，测错了东西；上线后用户拿它做整表分析、企业客户几百万行记录直接崩。现在想测二阶效果（outbound 发出去到底有没有人回），也承认结果不全归自己控制。
- 基础设施：BullMQ 做 durability，Postgres 手写，ClickHouse，Snowflake 做分析，LangSmith 做可观测。还没做 dual sourcing，但因为 noisy neighbor 公平性问题准备做。数据栈的判断很狠："现代数据栈基本被吞进 app 里了。"
- 模型还很笨的两处：agent trace 里反复用同样输入试同一个 CLI 命令、不自我纠正；让 agent 自己看 trace 找错，"它们的直觉完全是错的"，所以 skill 现在还得手写。
- 组织层面：他们是 ChatGPT apps 首发伙伴，投了 25% 工程一个月，OpenAI 在上线前两天通知取消，三四天后又反悔。他讲 courage 时点出 Kareem 建了五年基本什么都不 work，所以有"再推一推就成"的信念。新 Workflows 产品刚给客户看时被骂"为什么不给我表格"。

为什么值得看：这是目前最具体的一份"agent 产品如何从 tool loop 迁到 coding agent harness"的一手记录，evals 怎么做错、router 为什么要做、post-training 什么时候才划算、harness 该不该自研，全部有带数字的答案。

---

由 Follow Builders 技能生成: https://github.com/zarazhangrui/follow-builders
