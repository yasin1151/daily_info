
# AI Builders Digest — 2026-12-13

**今日主线：GPT-6.3 Astra 上线的第二天，建设者们的讨论已经从「跑分」转向「工作方式要改」。** 一边是 Levie 说 agent 产品管理从「约束模型」变成「放开模型」，另一边是 Factory CEO 在播客里把话说得更狠：未来 6–12 个月，每一份软件都要重写，而且每出一个新模型就要再重写一次。今天最值得读的是那期播客。

---

## X / TWITTER

### OpenAI Codex 团队 Thibault Sottiaux：Astra 会读「时间预算」

他给的一个具体用法：直接告诉模型这次任务的时间约束——「快，我 2 分钟内要」或者「这个不急，你可以花 20 分钟，我希望它非常精细」。他说 Astra 对这类基于时间的约束响应得相当好。这条 1423 赞，是今天 Codex 侧最实操的一条提示词技巧。

同一天他还发了 Astra 上线、额度重置的消息，并补了一句：3X 用量意味着重置也「3 倍地疼」。顺带提到 12 月 11 日是 OpenAI 11 周年，推文发在 11:11。

https://x.com/thsottiaux/status/2131634402371518654
https://x.com/thsottiaux/status/2131602423676641488
https://x.com/thsottiaux/status/2131494304573215049

### Box CEO Aaron Levie：agent 产品管理，从「裹泡沫」到「拆围墙」

这条是今天最值得抄下来的一段产品判断。他说每个季度你都会删掉更多「为了勉强让 agent 能用」而堆的东西，同时扩大 agent 能安全操作的外围系统。原话：「以前做最基础的任务，你都得把模型裹得严严实实，给它极其精确的工作流和规则；现在这些全都变成了妨碍——模型已经足够好，能自己保持在轨道上，还能想出比你能描述出来的更好的处理方式。」

他的结论：agent PM 的工作重心已经从「把 AI 约束在某个特定任务上」转向「安全地让 AI 做更大的事」——沙箱、更宽的工具权限、用 eval 爬坡。终局可能是「几乎全交给模型」，人类只管定义领域、UX 和安全边界。

另一条里他给 Astra 的影响定了调：最大的含义不是「写代码更快」，而是**任何与 coding 相邻的领域都会加速**——设计、网络安全、制造业、生命科学、建筑。理由很直接：agent 会用电脑、会用任意工具、会写代码解决问题，所以自动化能外溢到一大片任务上。

https://x.com/levie/status/2131605029044044078
https://x.com/levie/status/2131487204321202420

### Replit CEO Amjad Masad：卡了三代的 ML 项目，被 6.3 Astra 捅穿

很典型的一手反馈：「我有个 ML 项目卡在平台期，过去三代模型都没带来任何进展，但 6.3 Astra 终于突破了。」279 赞。另一条讲 Replit 的商业逻辑，原文只有一句「我们一直在给客户找最便宜的、最好的 token」，附了一张图。对做 Agent 工具链的人来说，这两条说明两件事：能力跃迁是跳跃式的，不是线性；而成本控制已经变成产品竞争力本身。

https://x.com/amasad/status/2131534965041205721
https://x.com/amasad/status/2131551171441827898

### Every CEO Dan Shipper：把各家模型的「写作形状」画出来了

他做了个可视化：每句话的长度等于它的词数，换句时线条右移，灰色是元评论。结论是 Astra 句子短、回答短，「简洁既是它的优势也是它的弱点」。另一条观察更细：Astra 6.3 比其他前沿模型更爱用「你」，更爱谈世界上具体的东西，语气更随意、更可共情。这种「风格指纹」层面的分析，比跑分更能解释为什么用户会对某个模型产生偏好。

https://x.com/danshipper/status/2131471022029160857
https://x.com/danshipper/status/2131471281119977977

### FPV Ventures 合伙人 Nikunj Kothari：模型选择器已经没人看得懂了

一条很短但很有共鸣的吐槽，19 个赞、「每天花 3 小时以上在模型上」的人都这么说：「OpenAI 这个模型选择器到底在发生什么？default、latest、6.3 Astra 分别是什么？连我都搞不清该用哪个干哪件事。」这是产品层的真问题——能力上来了，但选择界面变成了新的认知负担。

https://x.com/nikunj/status/2131605451796275568

### Peter Yang：让 Astra 用 threeJS + Blender 复刻 GTA 6 预告片

他直接喂预告片视频、开 extra high、给 5 次修订机会，结果「还行，但我期待更高」。更有价值的是他紧接着的判断：「奇怪的是，99% 这类生成物最后都不会变成真正可玩的游戏或能留下来的东西。如果『天啊我做了 GTA 7』是真的，那为什么没人继续投入把它做好、发到 App Store 或 Steam 上让人玩？还是说这已经超出 20 秒推特 demo 的努力上限了？」——这是对「demo 繁荣」最锋利的一刀。

https://x.com/petergyang/status/2131582821026369825
https://x.com/petergyang/status/2131563954426290339

### OpenAI Codex 团队 Nan Yu：单机软件的发布方式要变了

他认为模型已经好到，分发单机软件最有效的方式是「把一份相当完整的需求说明发给对方，让他的 codex 在本地机器上直接构建出来」。不满意就再 prompt 两次按需定制。他把这叫「真正的可塑软件」——不是一个你拼起来、但永远不太合身的零件桶。这条对自研引擎的分发/交付模型有直接启发。

https://x.com/thenanyu/status/2131499527731589212

### Peter Steinberger（OpenClaw + OpenAI）：持久推理比 /goal 好得多

一句话，1183 赞：「persistent reasoning is way better than /goal」。没展开，但在他这个位置说这句话，指向的是 agent harness 里「目标式一次性规划」和「持续推理循环」的路线之争——作为 harness 作者，他的偏好值得记一笔。

https://x.com/steipete/status/2131510053069087090

### Meta AI 高级总监 Madhu Guru：2026 年写文档的正确姿势（讽刺）

「正确姿势：把想法倒给 AI → 开一堆并行 agent → 给越来越挑剔的反馈 → 3 天 50 个版本之后放弃，自己写 → 然后告诉大家是一队 agent 干的活。」「丢人姿势：打开空文档，盯着它，一个字一个字自己写，卡住，硬扛，一天写完，然后被叫老古董。」121 赞的自嘲，但准确描述了当下多 agent 工作流的真实体感——并行不等于收敛。

https://x.com/realmadhuguru/status/2131527015643902347

### YC 总裁 Garry Tan：Capy Captains 是他见过 agentic coding 的 SOTA

「Capy Captains 改变了我对自己软件工厂能怎么运转的理解，在 agentic coding 这件事上几乎肯定是 SOTA。」他没细说是什么，只附了链接。另一条讲通用技术不该被垄断捕获，还有一句「ghardwarestack is coming」——YC 那边显然在往「硬件栈」延伸。

https://x.com/garrytan/status/2131598959835853265
https://x.com/garrytan/status/2131531131057213619

### Vercel CEO Guillermo Rauch：把 NVIDIA 的布料物理解算跑进了浏览器

他基于 NVIDIA 与大连理工的 Neural Deformable Optimizer（NeDO）做了个 Vercel 的 demo，评价很高——不只是「解决了」布料物理（原话玩了个 solve 的双关），而是在浏览器里跑得很漂亮。另一条讲 Vercel 内部的加速：「我们用 Vercel 造 Vercel 越多，我们变快得越快。还记得当年有人质疑 AI 写代码到底值不值吗？」

https://x.com/rauchg/status/2131560563985756662
https://x.com/rauchg/status/2131440812827525386

### Builder Zara Zhang：AI 正在把所有人变得一样

「AI is turning everyone into sameness。人需要一种更好的方式去表达自己的个性和品味。」165 赞。这条和前面 Dan Shipper 的「模型风格指纹」正好构成一对张力：模型越会写，人的差异化就越要往别处找。

https://x.com/zarazhangrui/status/2131493777907003718

### Sam Altman：GPT-5.2 是一年前的今天上线的

7776 赞。「GPT-5.2 launched a year ago today 🫡」。没有评论，但这条本身就是信息——一年三代，迭代节奏已经快到「纪念日」变成了度量单位。另一条他让大家看 Astra 的波浪模拟。

https://x.com/sama/status/2131569901655429287
https://x.com/sama/status/2131570395572842785

### Google Labs：Project Genie 任何人都能进，不用订阅

「不用订阅、不用邀请，登录就能进一个实时 session，和别人一起实时改变事件走向。」Google AI Ultra 订阅者可以自己开直播。这是「世界模型 + 多人实时共同操控」第一次降到零门槛，值得关注它会不会变成新的内容形态。

https://x.com/GoogleLabs/status/2131529602875174973

---

## PODCASTS

### The MAD Podcast with Matt Turck —「每一份软件都需要被重写」，嘉宾 Factory 联合创始人兼 CEO Matan Grinberg

**一句话结论：coding 从来不是软件开发里难的部分，难的是理解问题的约束并稳妥地解决它；而未来 6–12 个月，每一份软件都要重写——并且每出一个新前沿模型就要再重写一次。**

Matan 在伯克利做了十年理论物理，然后出来做写软件的 AI agent，三年把 Factory 做成 50 亿美元估值。他这番判断的引子是本周美国政府那份「AI 公司的发现影响了现有大部分加密算法、需要迁移到后量子标准」的声明——他 2024 年时认为这类突破在 2026 年发生的概率「拿枪指着我的头、把我钱全拿走，我也说不可能」。

他认为真正该被这份声明改变的，不是「赶紧改这一处」，而是**整个组织的变更周期时间**：「这次我们可能还有几个月。未来可能是几周甚至几天，那时候现在的周期时间根本不够用。」Factory 在声明后 24 小时内开源了一个 `migrate post quantum` skill：agent 扫代码库、定位 RSA/Diffie-Hellman 这类脆弱点、提 PR 修掉。为什么 agent 特别适合？因为这本质是「配方化」的工作——一个代码库里有一千处相同模式，人做要几周，且每一处细节都略有不同；agent 擅长把一个通用变换带着细微差异铺满整个代码库，然后跑测试验证迁移成功。

**软件工厂 vs AI 队友，这是他今天最锋利的论点。** 他把市场分成三块：IDE 内的补全（Cursor 那类）、harness（Claude Code 那类）、以及 Cognition 那类「AI 队友」。他说 IDE「没死，但不是未来」——开发者在 IDE 里的时间占比在严格下降。而「队友」范式的根本问题在于：队友继承你的权限，于是你只是造了一个影子组织（shadow organization），把人类那套金字塔结构和审批流原样复制给 bot。「短期有收益，长期是疼。」软件工厂则是从空厂房开始、从第一性原理重新设计信息流——什么任务需要谁批准、什么时候引入人类，都由任务类型决定，而不是被组织架构绑架。「我们发现，企业里 ROI 的真正瓶颈，与其说是模型能力，不如说是上下文和信息的架构。」

**关于 harness 的反直觉结论（这条最值得做工具链的人记）：** Droid 1.0 用同一个 Anthropic 模型跑出了比 Claude Code 更高的分数。他的解释是——**做模型无关（model-agnostic）的 harness 反而性能更好**，因为支持 OpenAI、Anthropic、Google、Grok 和各家开放模型的过程中，你被迫捕捉到了各家模型的细微倾向，而不是过拟合到某一家。「数据之于模型，就像模型之于 harness」——给 harness 看过的模型越多样，harness 越好。他称之为「harness 的 bitter lesson」。

**关于 context rot（长任务里 agent 半小时后开始糊涂）：** 他的答案不是「塞更多上下文」，而是「你的软件工厂越差，你越会暴露在这个问题里」。部落知识不该放在要进上下文窗口的文档里，而应该沉淀成**确定性校验器**：linter、pre-commit hook、测试、CI。「不是能塞进上下文就应该塞。任何你能卸载成确定性测试的东西，通常都更好——更高效，也更鲁棒。」关于 agent 互相审代码，他说这跟建实体工厂一样：有些工位让视觉模型做质检，有些必须人来，工程师的工作就是决定哪段代码归哪一类，并且持续压缩人需要花的那 10 分钟。

**三个数据点值得单独拎出来：**
- 开放模型占 token 的比例「已经远超两位数，在我们的很多客户里超过 50%」，但他强调 token 份额 ≠ 美元份额；他 7 月说「12 个月内 90% 的 token 会走开源」，现在说「还没到 90%，但方向没变」。
- 一个此前没被广泛讨论的用例：**被攻击时，用前沿模型防御，请求会被拒绝**——「想象有人要抢你家，而你以为是朋友的人把你手反绑在背后，还说『别还手』」。所以很多客户在紧急搭「即使前沿模型挂了或被拒，我们也能自卫」的能力，这直接把开放模型推成了刚需。
- Factory 自己的代码库有些部分已经 70% 完全由工厂生成。

最刺的一句留给工程师的自我认知：「关于工程师会消失的说法很多。我认为 2027 年确定成立的是——如果没有软件工程师了，那是因为这些软件工程师都变成了安全工程师。」

收听（该 feed 只提供频道页，无单集直链）：https://www.youtube.com/@DataDrivenNYC/videos

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
