
**V2EX 今日精选 · 2026-12-10**（共抓取 22 帖，采用 6 条；点赞数据以页面实际显示为准，多数楼层为 0）

---

**1. MiniMax 开源 MFlashKV：真能“用 SSD 代替 HBM”吗**
https://www.v2ex.com/t/1263243
MiniMax 在 M4 发布会上提到 MFlashKV，把 KV Cache 放到 SSD 上，以降低对 HBM 的依赖。楼主因此问：这是不是对 HBM 厂家的重大利空、能不能让本地跑更大模型。评论区纠正了这一点：它延续的是让 GPU 直接读取 SSD 做 KV 缓存、并为超大 MoE 预取专家权重的思路，并非“SSD 替代显存”；DeepSeek 早就在做同类 offload。真正限制它的是硬件门槛，以及“模型权重本身仍占显存”这一点，所以它对消费级本地部署意义有限。
- **4 楼 iOCZS ❤3**：“让我想起了磁盘做内存的交换区”——只是老思路换了新硬件。
- **7 楼 thevita ❤2**：“DeepSeek 已经是这么做的了……kvcache 小 → 可 offload 到 ssd 上 → 存储成本下来后缓存时间就可以长 → 命中率自然就高了。”前提是 KV Cache 必须足够小。
- **13 楼 2018yuli**：“必须 H100 以上配特定智能网卡才能 GPU 直读 SSD，普通机器跑不起来；几千路并发天天写缓存，消费级盘几个月写报废。”（14 楼 GooogIe 反驳“是疯狂读不是疯狂写”，两人在 SSD 寿命模型上存在分歧。）

**2. Gemini Pro 实测额度账本：5 小时消耗 80%**
https://www.v2ex.com/t/1263296
楼主贴出真实用量：“neo high” 32m + “hydrogen high” 41m，5h 额度用掉 80%、周额度 20%；对比 GPT Plus 同 5h 约 40m 的 sol 6.2 high。他的流程是 Gemini 讨论方案，GPT 负责实现和 review。结论：Antigravity 比 Codex 难用，但 Gemini 速度快，下月打算停掉 GPT，只留 Gemini + DeepSeek。
- **1 楼 darksword21**：“别人 gpt 执行或者 review，会变成技术债。”
- **2 楼 kerwin1874**（实操）：`open -a Antigravity --env HTTP_PROXY=http://127.0.0.1:7890 --env HTTPS_PROXY=http://127.0.0.1:7890`，macOS 实测不开 TUN 可用。
- **5 楼 exonuclease**：“neon 拴不住大肥鱼，感觉 gpt 系列可以 neon 配 sol 比较好；另外注意 neon 的缓存命中率好像很低。”

**3. 用 Gemini 做开发，怎么让 IDE 走代理又不影响国内工具**
https://www.v2ex.com/t/1263292
典型痛点：Antigravity + Gemini 开发微信小程序，开 TUN 后小程序登录不上、无法联调。结论很集中：2.39.0 已修代理，不用 TUN；旧版按进程挂代理。
- **1 楼 oyx ❤1**：“antigravity 最新版 2.39.0 已经修复了代理的问题，不用开 tun 模式就可以使用了。”
- **5 楼 yxisenx ❤1**（最实用）：Proxifier 需单独指定 `antigravity.exe; openconsole.exe; fd.exe; winpty-agent.exe; inno_updater.exe; language_server_windows_x64.exe`，漏一个就连不上。
- **4 楼 FawkesV ❤1**：“用 antify 指定应用的代理就可以了，antify 也是论坛的大佬做的项目。”

**4. 程序员的丐版家庭网络：一台 N150 全包，评论区集体劝退**
https://www.v2ex.com/t/1263282
楼主把网关和家庭服务器合并到一台 N150（Ubuntu + Docker，AdGuard、Gitea、Memos、NPM、pgvector 等十来个容器），无线交给独立 OpenWrt AP。58 条回复几乎一边倒：这台机器一重启全家断网，和家人同住尤其难受。楼主 53 楼已表态听劝，准备拆分。
- **48 楼 luoshengdu**：“我用了这么多年 allinbom 后，吐血建议，真心不要把网关集成到小主机里面。重启小主机断网；现在有 NPU/NSS 硬转发的 ARM 路由，小主机虚拟化路由的延迟没法比。”
- **40 楼 hahiru**：“家庭网络最适合各司其职。千万不要 All in one，越集成，越容易炸。”（58 楼 Victorious：“万一 aio 炸了家人受影响，不利于家庭和谐。”）
- **22 楼 geekbear**（折中）：家人设备走 DHCP，自己的设备静态 IP 指向 N1 旁路网关（mihomo + AdGuard），“瞎搞崩了也不会影响家人联网”。

**5. 用 Gemini 搓了个 Linux 版 Proxifier（Rust + eBPF）**
https://www.v2ex.com/t/1263242
作者用 Gemini 4 Neon + Hydrogen 生成开源版 Proxifier：Rust + GPUI 界面、底层 eBPF，只在 Ubuntu 26.04 测过。动机是“Linux 桌面 UI 太劝退新人”。评论区多是质疑重复造轮子。
- **2 楼 kneo ❤1**：“都上 AI 了，想用 GUI 就 GUI。别管别人。”
- **1 楼 vk42**：“都用上 AI 了，cli 还是 gui 有啥区别，让 agent 给你配置就行了，这时候 GUI 反而是缺点。”
- **5 楼 quxiaojuncuiyue**：“proxychains-ng 这玩意很完善了，搓他干嘛。”（3 楼 lizhenda 指出包体积偏大，作者 4 楼回应会研究缩小。）

**6. AI 写完的代码，你还会自己加注释吗**
https://www.v2ex.com/t/1263453
楼主发现读懂 AI 代码还得手动补注释，于是问：加了注释会不会反过来影响 AI 后续生成（把自己的误解写进注释，AI 顺着错下去）。回复基本是“不加，让 AI 加”，并带出一个值得警惕的点：AI 读代码会偷懒只看注释。
- **2 楼 shintendo**：“你想理解，你让 AI 给你写注释呀，为什么要自己写。”
- **5 楼 MajestySolor**：“AI 写完后只要能实现需求能跑起来，具体代码我连看都懒得看。”
- **6 楼 MajestySolor**（引推上讨论）：“不要写注释，因为 AI 在读的时候会偷懒直接看注释判断代码，而不是去仔细读代码。”

---
已跳过：招聘/内推（1263459、1263446）、返佣推广与成品号（1263476、1263452、1263415）、生活消费分享（1263275）。107 条新帖已写入 `v2ex_rss_seen.json`（累计 11675），成品归档 `state/2026-12-10-v2ex-精选.md`。
