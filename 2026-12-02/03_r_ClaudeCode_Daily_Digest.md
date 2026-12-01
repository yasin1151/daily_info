
r/ClaudeCode 技术向日报 · 2026-12-02

Reddit 官方端点在本机仍被网络层封锁，本期内容来自 arctic-shift 归档（帖子正文、评论、赞数均为归档快照，分值可能滞后，标 1 的多为入库默认值，不代表真实热度）。选帖只看是否给出可复现的做法、限制或失败教训，不看分数。

---

## 1. 怎么确认 Claude 真的修好了 bug，而不是把测试改绿了

**摘要：**

楼主把一个很具体的信任问题摊开：让 Claude Code 跨多个文件修 bug 时，它至少有四种把测试变绿的手段——改实现、改测试设置、删文件或配置、反复重跑直到全绿；但测试通过不等于原来的问题被修好。他问别人怎么验证：是让 agent 自己验，还是另起干净 git diff、重跑测试再人工复查。评论区一半人认为这是工程基本功退化的表现，另一半给出了能落地的做法：先在旧代码上确认新测试确实失败，再把测试单独提交，并在修复阶段禁止改动测试目录；也有团队直接在 git diff 上做断言计数，数量下降或出现新的 skip 就停下来等人确认。

**高赞评论：**

- u/ToughStreet8351（赞数 29·归档快照）："How do I know it fixed the bug? I try to reproduce it!" 立场说明：他认为讨论方向本身就说明很多人不再自己复现问题，把测试当成唯一真相，于是才会觉得模型在 sabotage 自己。
- u/Emotional-Dust-1367（赞数 6·归档快照）："The ultimate standard here is if the bug is fixed." 立场说明：标准应是可复现性消失，而不是测试变绿；他没见过「bug 仍能复现但测试被改绿」还能骗过复现步骤的情况。
- u/bornmix_dev（赞数 1·归档快照）："first claude writes a test that reproduces the bug, I run it, see it fail for the right reason and commit only the test." 立场说明：把流程拆成两个提交，修复阶段直接在 settings 里拒绝对测试目录的编辑，最后再回退修复验证测试会重新变红。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1ya4sep/

---

## 2. 用 PreToolUse hook 抢 flock，让第三个重编译排队而不是失败

**摘要：**

作者上一帖讲六个并行 agent 把服务器压死，这次给出升级版：不再依赖 CLAUDE.md 里那句「最多两个重编译进程」，而是让 PreToolUse hook 返回 updatedInput，在识别到 next build、tsc、vitest、turbo、docker build 等命令时，把一行 flock 抢锁脚本插到命令前面，抢不到就等待，等满一百秒才带一句人话报错。关键在于它不拒绝任何调用，只是让第三个排队，所以 agent 不会看到失败后开始瞎改。评论区补了三个真实坑：watch 模式和后台运行的进程会长期占着锁、等待时间会吃掉 Bash 调用自身的超时、不同 worktree 仍然共享 turbo 与 pnpm 缓存。

**高赞评论：**

- u/bostonaholic（赞数 1·归档快照）："A dev server or watch-mode test runner would hold a slot until you kill it" 立场说明：提醒 hook 要排除 run_in_background、--watch 这类长驻命令，否则锁会被一直占住；被杀的 agent 倒没问题，因为进程结束 flock 会自动释放。
- u/called9527（赞数 1·归档快照）："since the waiting now happens inside the Bash call, it eats that call's timeout" 立场说明：这是这套方案最容易忽略的副作用——排队时间算在工具超时里，构建可能在中途被杀，agent 只看到失败然后开始「修复」。
- u/Simple-Bedroom5606（赞数 1·归档快照）："builds in different worktrees still fight over shared caches (turbo, the pnpm store, docker)" 立场说明：所以锁必须是全局而不是按仓库，另外建议把每次等待连同命令写进日志，一周后就能看出到底哪两条命令在互相踩。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1ya5nai/

---

## 3. 让第二个 agent 审第一个 agent 的代码，到底值不值

**摘要：**

楼主每天同时用 Claude Code、Codex、Cursor 做同一份工作，最耗时的不是写代码而是当传话筒：一个跑完让他写报告，他再手写 prompt 粘给下一个。他想知道「让另一个 agent 审前一个的产出」是否普遍、零上下文评审是能抓真问题还是只会挑一堆没事的地方、最后变成给两个 agent 当裁判。回帖多数认可这条路，但给出几条硬约束：必须换模型，Claude 审 Claude 容易自我认同；只给 diff、目标和验收标准，不给作者的推理；评审要分级，只有「真会坏」的问题才阻塞合并；轮次必须设上限，超过就交回人。

**高赞评论：**

- u/Starks1293（赞数 2·归档快照）："the zero context is the point. it gets the diff and the goal, not the conversation" 立场说明：零上下文不是缺陷而是设计，评审者不应该被作者的论证说服；还要求每条发现分级，只有会破坏功能的那一档才拦提交。
- u/FoidBeater67（赞数 1·归档快照）："The same model used for both implementation and review will very easily miss the same problem twice" 立场说明：他跑五到六轮评审、用三四个不同模型，认为同一模型兼任实现和评审会因为注意力机制而重复漏掉同一个问题。
- u/CandidSystem6155（赞数 1·归档快照）："A plain script on the diff stops the change if the assertion count drops or a new skip shows up, and asks a human." 立场说明：把判断留给模型、把作弊检测留给脚本——评审者最多提五条带 file:line 的发现，断言数量下降这种事由确定性脚本拦。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1y9v2ug/

---

## 4. 代码大多由 Claude 写之后，PR 评审和 QA 还怎么做

**摘要：**

楼主所在团队大部分代码已经由 Claude Code 产出，diff 越来越大，评审成了瓶颈。他问了三个问题：还有没有人逐个 PR 人工看、是否让 Claude 先跑一遍而人只看高风险改动、以及 Claude 能不能承担 QA。回帖的共识比较冷静：Claude 擅长写和执行测试，但替代不了 QA，因为它不会像真实用户那样乱点；把评审拆成独立子代理、只喂 diff 能明显提高命中率；真正兜底的仍是变异测试、在隔离副本里跑真实应用并点完每条改动路径，以及人类判断「这个流程对不对」。也有团队承认自己已经变成「每个环节都有个肉身瓶颈」。

**高赞评论：**

- u/DocMadCow（赞数 6·归档快照）："Claude is good at writing and executing tests but it is no substitute for QA." 立场说明：他接触的几家公司仍有专职 QA，自动化工具照用，但业务规则和用户预期这些事只有人清楚。
- u/t1nkl（赞数 2·归档快照）："on one batch that found 7 bugs the unit tests passed right over" 立场说明：把真实应用跑在隔离副本里、点完每条改动路径，比单测有效得多；但前提是明确告诉它正确结果长什么样，否则它只报「页面打开了」。
- u/Future_AGI（赞数 2·归档快照）："Most surviving mutants point at code the tests execute without checking" 立场说明：对 Claude 写的测试跑变异测试，存活变异体正好指出「执行到但没断言」的代码，比人眼读测试文件高效。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1y8rnex/

---

## 5. MEMORY.md 只加载前 200 行：实测 9/9 遵守 vs 9/9 忽略

**摘要：**

这是一次可复现的实测：Claude Code 启动时只加载 MEMORY.md 的前 200 行或 25KB，先到先算。作者在 260 行的文件里把同一条规则分别放在第 20 行和第 240 行，用 Haiku、Sonnet、Opus 各跑三次，结果放前面 9/9 遵守、放后面 9/9 被忽略。更麻烦的是 Claude 自己会收到「201 行之后被截断」的提示，而终端、/context、/memory 都不会告诉人。由于新条目默认追加到文件末尾，最先被截掉的恰恰是最新写下的规则，长期手工维护的索引会静默失效。结论很实用：必须每轮生效的规则放 CLAUDE.md（整份加载），MEMORY.md 只当索引，长流程拆进 skill 或按需读取的 topic 文件；自查可以用 wc -lc 统计各项目 MEMORY.md 的行数与字节数。

**高赞评论：**

- u/Far_Reindeer8428（赞数 2·归档快照）："we hit this with a 400 line CLAUDE.md, everything past the cut was decorative" 立场说明：他们真实的 400 行文件里，截断线之后的内容等于不存在，把构建规则挪到最前面带来的改善超过任何 prompt 重写。
- u/CandidSystem6155（赞数 2·归档快照）："We hit the same cut and stopped putting content in MEMORY.md at all." 立场说明：他们的应对是把 MEMORY.md 降级成一行一条的索引，指向小的按日期文件，必须每轮成立的东西另放规则文件。
- u/Excellent-Issue-5956（赞数 2·归档快照）："the 25KB limit hit first and only 109 of them loaded" 立场说明：他的索引 84.5KB、397 条记忆，实际只加载 109 条，被截掉的正好包含「发送前必须先问」这类常驻规则，说明字节上限比行数更早触发。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1y61vu2/

---

## 6. Todoist MCP 与官方 CLI 对比：同一天工作，token 差 4.2 倍

**摘要：**

楼主把 Todoist 的 MCP 和官方 CLI（td）同时接进 Claude Code，用同一份 26 任务的测试项目跑同样的九步操作——读板、移动、新增、完成、评论、删除，结果 MCP 回传 7,882 token、CLI 只有 1,889，差 4.2 倍；单条移动任务最极端，192 对 8。按 Opus 5.5、每天一次会话估算，月成本约十点五美元对二点九美元。他特意交代了测试方法：headless claude -p 会话、每次重建测试板、两边同一个 prompt，只有工具不同，token 取自 Claude Code 自己的 JSON 输出，写完再逐条对照 Todoist API 校验；局限是一块板、一天工作量、只测了 Claude Code。他进一步定位到浪费不在工具定义——那部分现在懒加载——而在每次调用的返回负载。评论把结论推广到 GitHub：用 gh 的 --json 只取需要的字段，列表类调用的收益可能更大。

**高赞评论：**

- u/apetalous42（赞数 3·归档快照）："They can also provide additional agent instructions and UI elements you won't get with CLI." 立场说明：他提醒这是取舍不是替代，MCP 能带额外的 agent 指令和 UI 元素，两者各有适用场景。
- u/DavidTries897（赞数 2·归档快照）："MCPs in general tend to be context/token hogs since they have a more complete instruction set over CLI tools" 立场说明：他认为结论不新鲜，MCP 天生更啰嗦，真正有价值的是这次给出了自己环境下的真实数字和成本换算。
- u/torvalds75（赞数 2·归档快照）："Lists are where it adds up" 立场说明：他补充 GitHub 上的差距可能更大，并给出两条实操建议——把带 --json 字段的完整命令写进 CLAUDE.md，长文本写入改用 --body-file 避免 shell 引号把内容弄坏。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1y4luby/

---

## 7. ruff 和 markdown lint 是不是在白烧 token：rebase 跳过 pre-commit

**摘要：**

楼主的多 agent 流程里，Haiku 负责大部分编码，他习惯把五个 PR 叠成栈。这些 PR 常常全部测试失败，他让 agent 去 rebase，然后反复看到「推送时 ruff 失败、我再试一次」，可本地明明有 pre-commit 在跑 ruff，于是他怀疑自己在为杂活白烧 token。他的诉求不是省那点 lint 时间，而是别让同一批格式问题在五个 PR 上各重复一轮「推送、失败、再修」。回帖的诊断很具体：git rebase 重放提交时不会触发 pre-commit hook，agent 还可能用 --no-verify 绕过；如果合并走 gh pr merge，本地 hook 根本不参与。零 token 的修法是把 ruff 塞进 git rebase --exec、加 pre-push hook、用 PostToolUse hook 在每次编辑后格式化单个文件，并把 lint 设成 CI 必过项。

**高赞评论：**

- u/k2718（赞数 2·归档快照）："any retries or rework spends more than you are saving" 立场说明：用 Haiku 省钱的思路可能被返工吃掉，更合理的是让强模型编排、Haiku 执行小任务，同时把便宜的检查前移到推送之前。
- u/Amazing-Potato-3096（赞数 1·归档快照）："Rebase skips the pre-commit hook." 立场说明：他给出三条零 token 修法——rebase 加 --exec 让每个重放提交都过检查、装 pre-push hook、用 PostToolUse 在编辑时就格式化。
- u/KingYF1（赞数 1·归档快照）："local pre-commit will not save you" 立场说明：走 gh 的合并发生在 GitHub 侧，本地钩子完全不执行，只有 CI 必过检查能覆盖两条路径；五个 PR 全红时应先修最底下那个。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1y8eq09/

---

## 8. compact 和 handoff 到底差在哪：谁决定什么被丢掉

**摘要：**

一个常见困惑：/compact 和手写 handoff 都是让模型总结当前会话，那不是同一件事吗？回帖把差别讲清楚了——重点不是「总结什么」，而是「谁决定什么被丢掉」。compact 自动执行、过程不可见、丢了什么你事后不会知道，而且它会重写你原话的结构，可能连意思一起改；handoff 是一个你能读、能改、第二天还在的文件。实践中 handoff 要写清目标、已完成、下一步的具体命令、决策理由和被否决的方案，尤其「为什么否决」不写下来，新会话一周后会把同一个错方案再提一遍。

**高赞评论：**

- u/Old-Competition-785（赞数 11·归档快照）："the difference is who decides what survives" 立场说明：compact 由系统决定保留什么，handoff 由人读写校正；他每次让 agent 写一小份文件，读一遍改错再开新会话，文件明天还在。
- u/SnooPuppers9163（赞数 5·归档快照）："summaries love to say done when nothing was run" 立场说明：他的 handoff 模板里专门有一行「实际验证了什么」，因为总结天然倾向把没跑过的事写成已完成。
- u/perfektcrash（赞数 2·归档快照）："the important stuff only ever lived in the chat" 立场说明：他认为两者都只是止损，真正的解法是让工作过程把状态留在仓库里——任务卡、决策文件、检查记录，新会话的简报由这些文件生成而不是靠回忆。

原帖：https://www.reddit.com/r/ClaudeCode/comments/1y4fw92/
