
**HackerNews 每日精选 · 2026-12-12（20 条新帖，取热度 top 10）**

---

**1. OpenAI 宣称证明 abc 猜想，数学圈炸锅**（434 分 / 430 评论）
OpenAI 在 GitHub 上线 `openai/math` 仓库，一次性放出 748 篇手稿、379 个"家族"，约 42% 有 Lean 形式化，署名是"一个未具名的内部模型"。abc 那篇给出 c/rad(abc)^(1+ε) 的显式上界，并用"包含例外三元组的二进区间计数"另证猜想本身。官方定位很谨慎："这些应被理解为原始研究数据，而非打磨过的论文；credit、优先权、并行工作完全交给数学界裁定。"
**为什么值得关注**：这不只是"AI 又解了一道题"，而是一家实验室把大批未经同行评审的数学结论直接倒进公共领域，把验证成本转嫁给了社区。
**原声**：`minimaxir`：Levent Alpöge 预告了证明却迟迟不发、被 OpenAI 抢先，"这背后的博弈论没有'这事反复发生'本身好笑"；`tobias2014`：前几个证明令人震惊，"现在已成常态，而且显然所有大厂都能做出来"；`bhouston`：他为什么要预告又不发？"这简直是在招呼别家加班抢发"。
https://news.ycombinator.com/item?id=50867875

---

**2. 同一批发布：OpenAI 称证明 Schanuel 猜想**（99 分 / 52 评论）
陈述：若 m 个复数在有理数上线性无关，则它们与各自指数生成的域，超越次数至少 m——推论是 e、π、log π、e^π、π^e 代数无关。技术路线是把复数看作沿路径的积分，套用"周期估计"。
**为什么值得关注**：这是超越数论里长期悬空的核心猜想，和 abc 同日放出，说明这批产出是体系化的而非孤例。
**原声**：`swatcoder` 给了最冷静的判断——"对生活有影响吗？没有。方法能复用吗？能。"他认为这些公告本质是产品演示，"在可验证命题空间里搜索的效率已是数量级的提升"；`rustyhancock` 则惊叹"几个月干完了几十年的活"，但追问：AI 能自己提出值得追的猜想吗？如果不能，这只是加速；如果能，后面无法预测。
https://news.ycombinator.com/item?id=50869920

---

**3. MediaTek 闭源 Wi-Fi 驱动：WPA2/WPA3 认证绕过、SAE 密钥恢复**（243 分 / 61 评论）
研究者在自己的 GL.iNet GL-MT6000（mt_wifi 7.6.7.1）上纯空中攻击，不知道密码即可完成：带 WPS vendor element 的关联请求跳过 RSN 校验（WPS 无需开启），被拒关联会把 AKM 残留在 station 表项里，第二次关联即接管认证；还有 SAE 密钥恢复与 pre-auth DoS。根因是 mt_wifi 把认证、四次握手、SAE、WPS 全塞进内核，不用 hostapd。未与厂商协调即公开，唯一实用缓解是换 OpenWrt 的开源 mt76。
**为什么值得关注**：影响面是"全世界的平价 AP"，而不是某款路由器。
**原声**：`r1ch` 实测点名——RouterOS 只有 mt76 不受影响，但 UniFi 的 U6 Lite/LR/Mesh/U6+/U7 LR 等一批型号跑的都是有漏洞的 mt_wifi；`mcwhy` 一句总结行业惯例："SoC 厂商干 SoC 厂商的事，想要更新就买我们新出的 SoC。"作者本人 `hyproxia` 在帖里回复：OpenWrt 不受影响。
https://news.ycombinator.com/item?id=50867581

---

**4. 有人在阿尔茨海默论文里批量发现重复图像**（157 分 / 67 评论）
Casey Handmer 把自己的"科研错误发现引擎"从天体物理转向阿尔茨海默领域，花了不到 100 美元 token，在被引最高的 200 个课题组里，17 个存在明显图像复用。他估算现有勘误/撤稿机制只覆盖了约 10% 的错误。
**为什么值得关注**：阿尔茨海默是资源最密集、进展最少的领域之一，淀粉样蛋白假说统治三十年；如果基础图像层就有系统性问题，整条研究链的可信度都要重估。
**原声**：`s0rce` 举了最致命的例子——2020 年 tau blot 里一条"82 岁女性"阳性对照泳道，2022 年原样出现在另一篇论文里，连灰尘斑点都一样，但标注成了"68 岁男性"，"这不叫忘记"；`fabian2k`：图像就是实验结果本身，重复做同一实验也不可能得到同一张图，"唯一半无辜的解释是写稿时搞乱了文件"；也有人（`SV_BubbleTime`）保留怀疑，认为可能只是疏忽。
https://news.ycombinator.com/item?id=50870018

---

**5. Home Assistant 紧急安全更新 2026.12.2**（127 分 / 117 评论）
Trail of Bits 12 月 10 日公开 orjson（HA 用来解析 JSON 的 Python 库）的严重漏洞：序列化不可信数据可任意代码执行，解析时可被篡改读取内容。HA 当天发版，改用 ToB 的修复分支 meteorjson，ESPHome、Music Assistant 同步跟进。Nabu Casa 直接把 2026.12.1 及更早版本的远程访问切断了。
**为什么值得关注**：智能家居中枢的 RCE，且厂商用"断远程访问"这种强硬手段逼升级，说明内部评估为最高等级。
**原声**：`persolb` 出门在外发现远程访问"坏了"，但认为"整体上这是更好的选择"；评论区同时炸出长期不满——`k0morebi`："一年 100+ 个 breaking change，我早就不想周末修灯了"；`roel_v` 则给出新范式："现在我让 agent 去搜网上别人报的兼容问题再自动修，两周一次"。
https://news.ycombinator.com/item?id=50867211

---

**6. QEMU 在浪费你的时间**（117 分 / 50 评论）
NixOS 测试的 1662 个测试文件里有 1424 个在"等"——等服务起来、等定时器触发、等缓存过期，而 QEMU 里 sleep 就是真等。作者用确定性 VM Rewind 解决：时钟是虚拟的，guest 空闲时直接跳到下一个定时器，一次 91 秒虚拟时间的测试只用 2.06 秒真实时间，且可复现回放。QEMU 自带 `-icount sleep=off` 但必须放弃 KVM 全指令模拟，反而更慢。
**为什么值得关注**：测试等待时间是 CI 成本里最隐形的部分，"可快进的时钟"这个思路可迁移到任何确定性回放系统。
**原声**：评论区大面积歪楼成 Nix 吐槽大会，`reactordev`："每次读 Nix 的东西都是整条链，我只是想让手上的东西正常工作，不想整体迁移"；`chuckadams` 反驳："不需要 NixOS，我的 Mac 就没装 nix-darwin，flakes 可以按项目用。"
https://news.ycombinator.com/item?id=50867684

---

**7. 传 OpenAI 收入增速大幅放缓**（50 分 / 21 评论，WSJ）
WSJ 报道 OpenAI 财务数据显示，公司对新模型发布的依赖程度极高，收入增长的放缓幅度超出外界预期。
**为什么值得关注**：一级市场估值与真实收入的落差，是所有 AI 基建投入的隐含前提。
**原声**：`notlegaladvice` 讲了估值反噬的机制——"今天谈下来的估值越高，下一轮融资越难；企业终归要长到估值那个位置"；`arend321` 怀疑频繁拒答也是收入下滑原因之一；`dmvaldman` 反讽："他们模型最好，我能想到的唯一解释是——他们成功让智能便宜到无法计量。"最有信息量的是用户侧反馈：`ValentineC`："Codex 最好用的时候是五个月前取消 5 小时限制那阵，限制恢复后我把大部分工作流搬回 Claude 了。"
https://news.ycombinator.com/item?id=50869544

---

**8. Zinc：把 OCaml 字节码做成 FPGA 上的 CPU**（50 分 / 0 评论）
作者用 Digilent Nexys A7-100T，写了一颗指令集就是 OCaml 字节码的 CPU（Hardcaml 描述），十二天后，未修改的 OCaml 5.5.2 toplevel 直接在上面跑起来。名字致敬 Xavier Leroy 1990 年的 ZINC 抽象机。附带一份 Vivado vs openXC7 的真实对比：安装 61GB+年度许可 vs 1.5GB，blinky 编译 2 分 7 秒 vs 12.7 秒。
**为什么值得关注**：难得的"全栈自造"记录，而且对 FPGA 工具链的吐槽（Vivado 2026.1 起连免费器件都要求年度 node-locked 许可）比项目本身更有用。
https://news.ycombinator.com/item?id=50869674

---

**9. 硬改宜家 ALPSTUGA：往传感器 I²C 总线写偏移量**（41 分 / 14 评论）
ALPSTUGA 温度读数偏高约 1.7°C 且无校准入口，但它用的 Sensirion SEN63C 支持 5 个温度偏移槽（命令 0x60B2，各槽相加）。作者在壳内塞了块 Seeed XIAO ESP32-C3 监听总线并写槽 2，偏移从 Home Assistant 下发，修正后的温度在 HA、机器自带屏、IKEA 的 Matter over Thread 三处同时生效；原厂固件、按键、显示全部不动。代价是 ESP32 自热又加 3.3°C，所以默认偏移是 -5°C。
**为什么值得关注**：典型的"监听式改装"——不破解固件、不替换主板，只在共享总线上加一个被动听众。
**原声**：评论区一半在聊项目，一半在吐槽 AI 文风。`imdsm` 引了 README 原句"'A Seeed XIAO ESP32-C3 inside the case.' 一个名词在一个名词里。没人这么写字，AI 到底从哪学的？"`kuschku` 答："从广告、YouTube 标题党、LinkedIn 帖子里学的，这就是为什么破折号和短句那么刺眼。"
https://news.ycombinator.com/item?id=50868134

---

**10. 2020 款 iPad Pro（A12Z）跑 Debian 13 + GNOME**（7 分 / 0 评论）
iPadOS 保留，Linux 作为 APFS 卷里的一个镜像文件存在，每次启动都要走 DFU + boot ROM 漏洞（从一块 RP2350 板子发起，因此是"栓绳启动"）。已可用：2388×1668 120Hz 内屏、Apple 触摸控制器、Mesa asahi 的 GLES/Vulkan、H.264/HEVC/VP9 硬解、Wi-Fi/BT（固件从你自己的 iPadOS 镜像里取）、USB-C 双角色、DP 外接、八路扬声器、s2idle 待机 0.77W。
**为什么值得关注**：A12Z 是苹果自家 GPU 的最后一代，asahi 生态把它啃下来，意味着"退役 iPad 变 ARM Linux 笔记本"在技术上已经成立，只剩启动链这一步还依赖外部硬件。
https://news.ycombinator.com/item?id=50869295

---
*另：`Ask HN` 两帖（老旧设备安全性、冷门书籍）以及 BMDS、Ptolemy（Mac OS 9 模拟器）、TableTop-Beamer 等未展开，20 条已全部标记已读。*
