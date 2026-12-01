
Reddit 三个端点（www / old / redlib）在本机仍是 TCP 层超时（http=000），以下内容经 arctic-shift 归档通道读取。赞数均为抓取时的归档快照，多数新帖评论分数仍是默认的 1，**不代表真实热度**，选帖依据是评论里的信息量而不是分数。

---

## 1. 5.9 分支转向 Python 3.13，ue6-main 改掉 Zen 包布局

**摘要：** 本周没有新的 5.9 Preview，但 5.9 分支又进了 378 个提交，ue6-main 进了 1338 个。对项目有实际成本的三件事：Python 从 3.11 升到 3.13.17 且旧 3.11 二进制已删除，依赖旧解释器路径的脚本和工具链要改；DXC 升到 v1.10.2605.37 并改了 shader version GUID，跟到这个分支头意味着一轮完整 shader 重编；ue6-main 把 Zen header offset table 默认打开，cooked 包布局随之变化，之前 cook 的数据必须整体 recook。另外 UnrealBuildTool 对开启 IWYU 的 target 把首个 include 位置错误从警告升为构建错误，primitive 更新改走 primitive state stream，FSceneInterface 的 UpdatePrimitiveTransform 等虚函数被移除，用到的插件要迁移。5.8 侧只有少量值得 cherry-pick 的修复，头一条是 Enhanced Input 在 chorded action 共享按键时 Triggers 数组含 None 条目会崩，修法是 HasTriggerWith 跳过 null。值得关注的点在于：跨分支升级的真实代价是 recook 加插件 API 迁移，而不是编译报错本身；评论区对这份周报的选题口径也有公开质疑。

**高赞评论：**

- u/jayd16（赞数 1·归档快照）：「it really doesn't seem to detail any of the interesting 5.9 feature and changes that dropped」「Unreal Canvas and the Anim Gen stuff seems really interesting」立场说明：认为周报只顾罗列提交机械项，漏掉 Canvas、Anim Gen 这类真正改变工作流的功能，要求按 roadmap 覆盖而不是按文件改动量挑。

- u/Vastiny（赞数 1·归档快照）：「these are just summarized by an AI each time this guy posts them」立场说明：解释漏项的原因——每期由 AI 摘要生成，选题自然跟着改动文件数走，功能重要性反而不在排序里。

- u/msew（赞数 1·归档快照）：「The LLM choosing to post the format changes and ddc changes and such due to the most files changed is stupid」「Show actual functional changes.」立场说明：直指按改动文件数排序会放大 DDC、包格式这类对使用者没有决策价值的信息，读者要的是功能变化。（楼主 olivefarm 随后承认自己的过滤规则把 toolsets/MCP/Python 当噪音剔掉了，说下周改。）

- 原帖：https://www.reddit.com/r/UnrealEngine/comments/1y941ce/

---

## 2. 一个材质 + 20 个开关做灰盒纹理，评论区要求补 2 的幂刻度

**摘要：** 作者发布了一个灰盒（greyboxing）专用材质：材质内部堆了 20 个纹理元素，在 Material Instance 里逐项勾选就能组合出上百种灰盒表面变化，并附了 Fab 购买链接。讨论集中在参数是否够用：有人按关卡制作的刻度习惯要 4x 网格档，并希望把示例图上的 100cm 标注改成 64 或 128；作者回复网格档位实际是 2-12、checker 是 2-8，都可以从下拉框选，而 100cm 只是他 30 秒在 mspaint 里画的 PNG 贴图槽，不是一个可改参数——等于承认这个需求合理。更尖锐的一条质疑是：这套东西用 Python 五分钟就能写出来，而且不需要贴图，纯 shader 逻辑和数学就够。为什么值得关注：灰盒阶段最容易堆出一大堆一次性材质，用「单材质 + 开关」能压住灰盒资产数量；同时评论也说明，自建 shader/脚本方案的门槛已经低到让付费资产的卖点只剩「省时间」。

**高赞评论：**

- u/namrog84（赞数 1·归档快照）：「I tend to use a power of 2, and would love to see a 4x in there」「Can i change that easily to 64 or 128」立场说明：从灰盒实际刻度（2 的幂）出发提需求，指出缺 4x 档、尺寸标注不可改，是这条帖里最有建设性的反馈。

- u/CountDracula404（赞数 1·归档快照）：「Grids - they are 2-12, if you meant Checker - it is 2-8」「100cm is just text on a simple png image I made in mspaint in 30 seconds」立场说明：作者澄清档位范围并承认尺寸文字只是贴图装饰，实际上确认了对方的需求成立，而不是反驳。

- u/AlleyKatPr0（赞数 1·归档快照）：「this is basic stuff that anyone can do with python in five minutes - with no need for textures」立场说明：典型的「这不值得买」式社区质疑——用脚本加纯 shader 数学即可生成同类材质，价值只在省下写脚本的时间。

- 原帖：https://www.reddit.com/r/UnrealEngine/comments/1y82xl0/

---

## 3. City Sample 打开像 3D 扫描？是 World Partition 只加载了 HLOD

**摘要：** 用户下载 Matrix City Sample 做动画，打开 Big_City_LVL 后只看到一片像 3D 扫描的低模，于是发帖怀疑资源损坏。回复直接给出根因：这是 World Partition 关卡，默认只加载需要的那部分，屏幕上看到的是 HLOD 代理网格，右下角的提示就是在说这件事，并让他去加载目标区域。楼主随后确认按此操作恢复正常；追问能否多加载一些时，回复说加载范围可大可小，选中想加载的区域即可。为什么值得关注：任何 WP 大世界项目（City Sample、Lyra、自建开放世界）首次打开都会被 HLOD 代理误导成「资源丢了」，这是 WP 工作流最常见的入门误判。判断依据是右下角 WP 加载提示和 HLOD 那种糊掉的外观，而不是重新下载几个 G 的资源；反过来，如果是打包后仍只看到 HLOD，才是 cook/加载范围配置出了问题。

**高赞评论：**

- u/fabiolives（赞数 1·归档快照）：「The map is world partition, you’ll need to load part of the map」「What you’re seeing are HLODs」立场说明：一句话把「资源坏了」纠正为 WP 加载范围加 HLOD 代理，是这条帖的决定性诊断。

- u/Debasis_121（赞数 1·归档快照）：「Thanks got it working now」立场说明：楼主确认按提示操作后恢复正常，为上面的诊断提供了闭环验证，而不是只停留在猜测。

- u/fabiolives（赞数 1·归档快照）：「just select the area you want loaded and you’ll be good to go」立场说明：补充 WP 下按需加载区域是常规工作流步骤，说明加载范围可调，不是一次性工程设置。

- 原帖：https://www.reddit.com/r/UnrealEngine/comments/1y6sytf/

---

## 4. 镜像一个模型：改 Scale 不是改 Rotation，批量对称用 Place Pivot + Mirror

**摘要：** 新手想让雕像镜像成朝向自己，在 Transform 里给 Rotation 加负号却毫无反应，于是发帖求助（自称刚学 UE，觉得问题很蠢）。回复纠正了概念：镜像要改 Scale 的符号，X/Y 设成 -1，旋转只改朝向、不会翻转几何体；并提醒要确认改的是整个 Actor 的 Scale 还是目标 Static Mesh 组件的 Scale，改错层级就什么都看不到，这也解释了为什么有人改了没效果。另一条给了批量做法：多选物体后在顶视图右键 Place Pivot Here（带吸附）指定镜像轴的位置，再右键选 Mirror X 或 Y，做对称关卡比逐个改 scale 省事，Landscape 也有类似功能。为什么值得关注：Rotation 与 Scale 的混淆在入门期极其常见，而且这类错误不会报错、只会「看起来没反应」；而 Place Pivot + Mirror 是引擎自带的对称布局工具，长期比手改每个 Actor 的负缩放更可靠（负缩放还会带来法线与光照方向问题）。

**高赞评论：**

- u/ColorClick（赞数 1·归档快照）：「Scale -1 in the dimension you want to mirror maybe?」立场说明：第一反应就指出要改 Scale 而不是 Rotation，方向正确并且是整条帖的解法起点。

- u/RoamingTurtle1（赞数 1·归档快照）：「Make sure you are changing the scale either of the whole actor, or the actual mesh you are wanting to flip」立场说明：补充「改在哪一层级」这个排查点，正好解释了楼主为什么改了没反应，比单纯给答案更有用。

- u/JoystickMonkey（赞数 1·归档快照）：「in top view right click and choose Place Pivot Here (snapped)」「This was a common way of making symmetrical maps」立场说明：给出多物体对称布局的编辑器原生做法（Place Pivot Here + Mirror X/Y），比逐个改负缩放更适合关卡制作。

- 原帖：https://www.reddit.com/r/UnrealEngine/comments/1y9u8c0/
