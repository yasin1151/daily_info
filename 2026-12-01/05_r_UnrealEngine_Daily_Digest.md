
# r/UnrealEngine 今日热帖 · 2026-12-01

Reddit 三端点（www / old / redlib）本轮全部不可达，以下内容经 arctic-shift 归档通道抓取。**赞数均为归档快照值**，新帖评论常停在 1 分，不代表没有价值，也不作高赞排序依据。

---

## 1. Verse 的事务内存到底是什么：UE6 为什么敢押 STM，而不是 Actor 或 ECS

链接：https://www.reddit.com/r/UnrealEngine/comments/1y8ixr6/

**摘要：**

帖子梳理了 Verse 的招牌特性「普遍事务内存」：Verse 代码默认跑在事务里，中途失败（if 条件不成立、运行时报错）就自动回滚本次所有状态改动。因为 UE 底层是庞大 C++ 代码库，Epic 另做了 AutoRTFM 给 C++ 插桩、记录内存写入，才能在事务中止时安全回滚 C++ 状态。眼下 Verse 还是单线程，收益只是更干净的失败恢复；真正的赌注是将来推测性并行执行事务、冲突就中止重试，以及跨服务器的分布式事务，撑起「元宇宙」式全局状态。文章也点出 STM 历史上栽过的两个坑：逐次记录读写开销巨大，以及发包、播音效、打日志这类不可撤销动作没法回滚。为什么值得关注：UE6 转向 Verse 已是明确路线，事务边界和不可撤销副作用怎么划，直接决定以后并行 gameplay 代码怎么写。

**高赞评论：**

- u/ananbd（赞数 1·归档快照）："Nice AI-generated spam, there." 立场说明：最高位的反应不是技术讨论而是质疑成文方式，映射出社区对 AI 生成长文的默认敌意——内容再对，先被打上 slop 标签。
- u/CainGodTier（赞数 1·归档快照）："It's actually a good read if the information is correct. Even if it's not I learned what to research. Not everything AI is bad man." 立场说明：反方观点，认为可核查的科普仍有价值、提供了检索线索，代表愿意「先读后判」的那部分读者。
- u/Matthew94（赞数 1·归档快照）：关于并发代价说得很直接——"If your game is set up where threads are contending for the same data regularly, it will obliterate your performance."，并反驳 ECS 不直观的说法："At its core, it's for loops and contiguous memory. This is as simple as it gets." 立场说明：最实质的技术反对，指出事务内存只解决数据损坏不解决竞争本身，真正省性能的路子仍是把数据做成大数组分区并行。

---

## 2. Substance 里半透明的材质，进 UE 就变实心：材质域的误解

链接：https://www.reddit.com/r/UnrealEngine/comments/1y9ce5y/

**摘要：**

作者在 Substance Painter 里调出带透明度的材质，导进 UE 5.8.3 却变成完全不透明的实体，Blend Mode 各种组合都试过、阴影也关了，仍然不对，忍不住吐槽「为什么在 Unreal 做材质这么费劲」。回复指出这不是 bug 而是概念差异：Substance 视口用的是内部透明着色器给你看预览，UE 不会自动继承，必须自己在材质里搭——blend mode 选 Translucent、把贴图 alpha 接到 Opacity，或者走 Masked 加标量参数。另一条更实用的提醒是：从 Substance 导出的 AO/Roughness/Metallic 遮罩必须取消 sRGB 勾选，否则数值被当颜色做伽马处理、质感全歪。为什么值得关注：这是从 DCC 转引擎时最常踩的一类坑，本质是「预览 shader」不等于「运行时 shader」，把材质域、混合模式、贴图色彩空间三件事分清，能省掉几天瞎试。

**高赞评论：**

- u/Sufficient-Parsnip35（赞数 1·归档快照）："Substance Painter uses internal transparent shader to show you the results. In Unreal or Unity or any other 3d app you have to create it on your own."，并提醒 "make sure you have sRGB unchecked in the masks brought from Substance Painter (AO/Roughness/Metallness)"。立场说明：把问题定性为跨软件语义差异而非引擎缺陷，sRGB 那条是最容易漏又最常见的隐性错误。
- u/DemonicArthas（赞数 1·归档快照）："The object looks completely solid... Try setting blend mode to translucent and connect your texture's alpha intro"，后面那句是让你把它接到 Opacity 节点。立场说明：最直接的第一步排查路径，先确认透明到底有没有生效，而不是一上来换着色模型。
- u/Gojira_Wins（赞数 1·归档快照）："you should try switching it to Translucent Color or Masked with a scalar parameter plugged into the Opacity node." 立场说明：给出 Masked 这条路，对硬边镂空（植被、铁丝网）比 Translucent 更省、也不吃排序问题，属于按用途选材质域的实践建议。

---

## 3. 600 个单位 34.7 fps：单位上限到底该怎么谈

链接：https://www.reddit.com/r/UnrealEngine/comments/1y9filb/

**摘要：**

独立开发者的积木 RTS 做了第一次压力测试：600 个单位同屏、1080p Epic 画质、单张 RX 6800，只有 34.7 fps；simulation tick 只占 1ms，剩下的都被渲染和初次加载吃掉，做了一轮性能优化后陆地场景能稳 59 fps。他抛出的问题很朴素——你的项目能撑多少单位？评论没有停在数字比拼上，最有价值的两条把话题掰回了正确的坐标系：一条给出量级参考，开放世界里二十万单位只做视觉和寻路、三万级才算进战斗；另一条直接指出「单位数」不是自变量，真正决定开销的是你挂了哪些系统（动画、寻路、AI tick、碰撞、复制的频率）。为什么值得关注：这类对比很容易被当成炫技，但对做大规模场景的团队，正确做法是把性能预算按系统拆开算，而不是拿一个笼统的「单位上限」互相比较。

**高赞评论：**

- u/wahoozerman（赞数 1·归档快照）："200,000 in our populated open world game at 30fps, just visuals and pathing, not combat. About 100,000 for 30fps in combat." 立场说明：少见的真实量级数据，且主动区分了「只做视觉与寻路」和「进战斗」两种口径，说明二十万和十万的分界不在引擎而在挂了多少逻辑。
- u/ivancea（赞数 1·归档快照）："Performance doesn't depend on units, but on systems"，前半句是在要求 OP 先把 units 定义清楚。立场说明：一句话点破比较口径问题，是所有此类 benchmark 帖最该先问的问题——不写清单位上挂了什么，数字没有可比性。
- u/ChrisTamalpaisGames（赞数 1·归档快照）："59 fps is not great for nothing else happening in a scene. You aren't providing screenshots as well, so really hard to tell how impressed I'm supposed to be." 立场说明：刺耳但有效的质疑，指出 59 fps 是贴着底线而非宽裕，同时点出缺截图缺场景信息，提醒性能汇报要带可复现的上下文。

---

## 4. 做 PS2 风格的小型关卡：为什么 Landscape 工具跟你对着干

链接：https://www.reddit.com/r/UnrealEngine/comments/1y7ni0c/

**摘要：**

作者想做出 PS2/GameCube 时代那种小而精的关卡，用 PCG、Water 插件和 Landscape 反复试，始终「不对味」，怀疑是地形工具精度不够，问要不要换外部工具。两条回复把原因说透了：那个年代的地面基本不是高度图地形，而是手搓模型，所以边缘利落、路径明确；Landscape 是为大范围开阔地设计的，你越想在小尺度上雕形状，它越用软噪声跟你捣乱。可行的替代路径是把地面当 static mesh 做——Blender 或 UE 的 Modeling Mode（Shift+5）用 Cube Grid 加 PolyExtrude 挤出平台、坡道、崖边；三角形保持大块、形状可读；细节画进贴图和顶点色而不是雕几何；远处用天空盒加低模卡片伪造景深。另外 Landscape 默认顶点密度约每米一格，对两米高的角色太粗，把 scale 调小才平滑。为什么值得关注：它把「风格不像」从美术问题还原成了工具选型问题，也给出小体量项目省性能的具体做法。

**高赞评论：**

- u/Dinobot4（赞数 1·归档快照）："Standart Vertex density for Landscape is 1 per Meter. Thats too Low for ca 200 cm scale Characters."（原文拼写如此），建议把 scale 降到 0.4 甚至 0.2 换取视觉平滑；另一条主干是必须打断视线（山谷、建筑、植被、雾），否则等于被迫设计整个开放世界。立场说明：同时给了数值层面的调参依据和关卡设计层面的原则，是这条帖最实用的技术底。
- u/SmokeyTheAgent（赞数 1·归档快照）："most PS2/GameCube levels weren't heightmap terrain at all. They were hand-modeled meshes, which is why they feel precise." 立场说明：解释了「为什么不像」的根因，把怀旧观感和建模方式挂钩，比单纯调参数有效得多。
- u/SmokeyTheAgent（赞数 1·归档快照）：追问后补充了落地细节——"River and Lake water bodies don't need a Landscape"，但要把 affect landscape 那个开关关掉，因为没有地形可切；同时坦率提醒 "for a PS2 look a flat plane with a scrolling, slightly transparent water texture is closer to the real thing and way cheaper." 立场说明：同一作者的第二条实操回复，说明小体量项目该用便宜方案而不是硬上现代水体插件，属于少见的「反向推荐」。

---

## 5. 独立开发者买素材：署名到底要不要写，Fab 和 CC 协议的差别

链接：https://www.reddit.com/r/UnrealEngine/comments/1y8wiu9/

**摘要：**

一位自己做恐怖游戏的独立开发者，主要从 Fab、Sketchfab 拿免费和付费素材（音效、特效、模型、后处理），纠结两件事：该去哪找素材，以及怎么合规署名——是每个免费素材都要署名，还是只有作者明确要求时才需要；如果需要，credits 里该写作者名、原链接、素材名，还是全都要。帖子里还预先挡掉「让 AI 生成素材」这类回答。回复把许可拆得很清楚：Fab 标准授权不强制署名，CC BY 这类才要，且要写清作者、链接、协议版本和是否修改过；NC 变体还不能商用；最稳的习惯是下载当天就把每个素材的协议和 URL 记进表里。也有不少人主张干脆自己学建模，理由不只是省钱，而是素材拼盘加 AI 生成的观感在同质化市场里很难被记住。为什么值得关注：这是独立项目最容易埋合规雷的地方，署名与协议记录是发布前必须清账的一项工程，而不是美术偏好问题。

**高赞评论：**

- u/PocketStudio（赞数 1·归档快照）："The Fab EULA says you don't have to credit the publisher for assets under the Standard License. CC BY items, whether from Fab or Sketchfab, do need it: name the creator, link the asset and the licence, and note any changes."，并补一句 "Log each asset's licence and URL the day you download it." 立场说明：全帖最可执行的合规结论，把「要不要署名」拆成按协议类型判断，并给出可落地的台账习惯。
- u/isaidillbeback（赞数 1·归档快照）："Used to get from Humble Bundle but the idiots AI-slopped the site so hard that my entire purchase history is gone"，还卡在 "Some of your older order history is still on its way." 一个月。立场说明：真实踩坑案例，说明素材平台的授权凭证本身会丢，反证了「自己存好协议截图与订单记录」不是多此一举。
- u/Intak3_CS（赞数 1·归档快照）："For anything I couldn't use from free packs I've made myself. From modeling, to textures, animation, music, sfx."，并说 "being able to take a break from coding and moving over into Art, almost therapeutic and helped with not getting too burnt out." 立场说明：从许可问题转向产能与心态问题，指出自建素材既解授权风险也调节节奏，是独立开发者视角的另一种解法。

---

抓取说明：Reddit 直连与 redlib 本轮全部 000，内容取自 arctic-shift 归档（帖子正文 + 评论树）。评论赞数为归档快照，多停在新帖入库默认值 1，因此上文按内容信号而非分数取评。
