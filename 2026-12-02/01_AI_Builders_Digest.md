
AI Builders Digest — 2026年12月2日

今天的主线只有一条：coding agent 的竞争格局在动。Cursor 改名 Grok Build 引发大规模吐槽，OpenAI 那边在推 codex cloud，Anthropic 把 Claude 的大任务拆成并行线程。另外 Sam Altman 在 ChatGPT 四周年这天抛出了一个相当反直觉的立场：要给人对超级智能设"上限"。

## X / TWITTER

**OpenAI Codex 负责人 Thibault Sottiaux**
三条连发。最热的一条只有一句 "Should we rebrand Codex to Cursor"（4939 赞），明显在调侃 Cursor 改名的事。更实质的是他的判断："2027 will be the year of codex cloud"，愿意花 5 分钟配置云端的团队，产出明显高于在本地开发的团队。第三条提到太平洋时间下午 4 点左右会做一次全局额度重置。

为什么值得看：这是 OpenAI 内部对 coding agent 形态最直接的表态，云端跑 agent 被视为下一代默认，而不是本地 IDE 里的插件。
https://x.com/thsottiaux/status/2127630384460668973
https://x.com/thsottiaux/status/2127632122823549130

**Peter Steinberger（OpenClaw / OpenAI）**
他对 Cursor 改名 Grok Build 的评价是本轮传播最广的一条（5631 赞）："Grok 这个品牌给我的印象是低护栏、放飞自我的 NSFW 动漫 Annie，不是一个严肃的企业级产品。"另一条他反思自己做了 18 个月的项目："最后意识到几乎每个人都在做同一件事，而现在难且慢的东西，在 n+1 的时候就变得又简单又快。"还有一条感叹某个案例全部是用 GPT Instant 完成的。

为什么值得看：改名本身是产品决策，但社区第一反应是品牌信任。企业客户买的是"稳"，Grok 这块牌子目前在开发者心里不是这个含义。
https://x.com/steipete/status/2127518604203864384
https://x.com/steipete/status/2127601591977164996

**Anthropic / Claude 官方**
Projects 在 Team 和 Enterprise 套餐进入 beta。官方描述：给 Claude 一个大活儿，比如回答 RFP 或者做代码迁移，它会自己把工作拆成多个 thread 并行跑。另一条补充说明，是否开启由组织管理员决定。

为什么值得看：这是把"agent 编排"直接做进企业产品，而不是让用户自己在外部搭 workflow。对做自研 Agent 工具链的人来说，Anthropic 给出的交互范式是"单一任务入口 + 内部分片并行"，值得对照自己的调度层设计。
https://x.com/claudeai/status/2127510153205608636

**Sam Altman（OpenAI CEO）**
ChatGPT 四周年。他写："AI 从那个笨拙的预览版走到了今天，社会确实得到了很好的东西。接下来四年我也很期待，但保留更多疑虑。"更值得注意的另一条（2830 条回复）：我们需要给"超级智能相对人类能聪明到什么程度"设上限，这个上限可以随安全措施信心和人类能力增长逐步放开，理由是必须保证人仍然在控制未来。"这不是我一个自然而然会兴奋的立场，但我确实兴奋。我爱技术，也爱加速，但我更爱人类。"

为什么值得看：OpenAI CEO 公开支持"能力封顶"这个监管方向，是立场上的明显移动，也能解释最近发布节奏和 safety 措辞的变化。评论区吵得很凶。
https://x.com/sama/status/2127475421830852976
https://x.com/sama/status/2127481816756216165

**Every CEO Dan Shipper**
他有一个自建 benchmark：让模型把一整本长篇小说变成 3D 世界加剧情，相当于 sparknotes 但是做成 3D 游戏，然后可视化对比 Claude 和 GPT 各自把时间花在哪里。他说这个对比 "SO telling"。另一条判断是，前沿模型的写作输出最近过了一个临界点，已经能当职业写手的生产工具用。

为什么值得看：长叙事转可交互 3D 世界比写代码更难，它要求长程规划和空间一致性。这个 benchmark 的设计思路比分数本身有价值。
https://x.com/danshipper/status/2127563872374796323
https://x.com/danshipper/status/2127477880775164332

**Peter Yang（AI 教程作者）**
他提了一个结构性变化：讨论 newsletter "要死了"时的标准建议都是"写得更好"，但真正的变化是 agent 很快会消费比人更多的内容。"让内容对 agent 友好和对人友好是完全不同的两件事。"他举的例子很锋利：人本质上是懒的，只想要 tl:dr；agent 正好相反，它会乐意读完 100 多页并解析全部内容，而且不在乎情绪。

为什么值得看：如果一个产品/文档要同时服务人和 agent，这两套优化目标会互相打架。这也是 llms.txt、结构化文档这类东西突然变重要的原因。
https://x.com/petergyang/status/2127542229313196080

**YC 总裁 Garry Tan**
GBrain 已开源，可以自托管。他说最快上手的方式是直接用托管版。
https://x.com/garrytan/status/2127642910153900324

**Box CEO Aaron Levie**
转了一段关于量子计算破解现有加密的评估："在真实世界的密钥长度下，这个方法仍然比现有方法慢得多。我们测试了它能否对广泛部署的安全方案构成实际威胁，结论是不能。"他补了一句 "The Internet survives another day"。
https://x.com/levie/status/2127539948891050155

**FirstMark VC Matt Turck**
引用 Dario 的说法：前方网络安全问题的深度难以想象。他认为 AI 或许能修掉它自己发现的问题，但这段路会颠簸一阵。
https://x.com/mattturck/status/2127493223421460805

**Latent Space 联创 Swyx**
ChatGPT 四周年，他写"我记得我当时在哪、穿什么"，然后吐槽当年的 "low key research preview" 说法。
https://x.com/swyx/status/2127626224759714115

## PODCASTS

**Latent Space — Your Brain Is Not RAM: Your Personality Is In The Wetware（嘉宾 Viren Jain，Google Research）**
这期看着像神经科学，实际上是对当下 AI 方法泼冷水的一期。Viren Jain 做的是把果蝇、斑马鱼、人类皮层切片变成"连接组"（connectome），他的核心论点是人的人格和记忆编码在神经连接的物理结构里，而不是像 RAM 那样存在电活动状态中，所以人冻僵后脑电停止几分钟再救回来，还是同一个人。节目用大量工程细节说明这张图有多难做、多贵，同时拆掉了"把果蝇连接组丢给 agents 就等于脑上传"的流行叙事。

- 雄性果蝇中枢神经系统那条帖子约 1700 万浏览，原因很朴素：数据集太好下载，人们直接丢给 coding agents 去玩 Minecraft、Beat Saber、甚至炒比特币。他的评价是这些"大多不是科学意义上的脑模拟"。
- 真正的成果更像神经科学：果蝇中央复合体用环形吸引子编码头部朝向，再用相位表示做向量减法，Larry Abbott 组算清了这套代数，而且这类计算靠静态布线实现，不需要突触可塑性。
- 雌雄果蝇只有 4% 神经元不同，但同一条视觉通路走到某个节点就分叉：雄性进入求偶程序，雌性进入逃跑程序，差异可以直接从连线图读出来。
- 斑马鱼项目才是为"模拟"设计的：同一条透明幼鱼，8 种行为、4 小时全脑钙成像，之后做完整连接组，是首个完整脊椎动物脑连接组。2018 年启动，花了四年、数百条鱼。
- 他们公开了一个预测基准：只看过去 10 秒神经活动来预测未来几秒。他的意思是连接组模型不必更准，只要一样准，就能在硅内做消融和改写布线的实验。
- 成本账很具体：Wellcome Trust 估算全鼠脑连接组光人工校对要 80 亿美元，Pathfinder 把错误降了约两个数量级，压到约 8000 万美元；人类全脑规模还要再大 100 万倍。
- 光学路线 LiCon 用光子替电子，借膨胀显微镜把组织放大 10 倍，用现成共聚焦就能做；而电镜路线要 500 到 600 万美元的多束设备。2025 年发在 Nature。
- 对 AI 的判断：生物学习的数据效率仍是最大谜团，"孩子不用读完整个互联网"；但连接组是静态快照，恰好研究不了可塑性。他还说 AI 正在"以自己的、相当非生物学的方式"快速前进。
- 被问到最想移除哪个瓶颈，他答：更多 GPU，加上"无损切分脑组织"，因为扩到全鼠脑只能靠几十台电镜并行拍。

为什么值得看：如果你在等"从大脑抄架构"这条路径，这期是把预期拉回地面的。他明确说近期价值在皮层下结构而不是皮层，而且现有连接组连受体和神经调质都看不到，GLP-1 这类药恰恰是靠下丘脑和脑干的特定受体起效。对做 agents 的人，最有用的其实是他对"把生物数据当玩具跑 agent"这种热闹的冷静切割。

https://www.youtube.com/watch?v=wxGF8K5Yk-0

---

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
