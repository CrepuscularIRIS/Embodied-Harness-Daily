# SOURCE.md — 2612.14378 DaP（poster 035-1）

- 论文：Dataset as Policy: Generalizing Dexterity through Agentic Composition（arXiv 2612.14378v1，2026-12-09）。
- 来源文件：research/fulltext/2612.14378.txt（节选缓存，22,830 字节，2026-12-10 08:44；无 .full.txt）。缓存含摘要、§1、§2.1–2.4、§3.1–3.3、§4、§5；Fig. 1–5 的图体、Fig. 3(D) 的逐格数字表与参考文献不在缓存内。
- 执行模型：glm-5.4[1m]（无图像输入）；制图日期 2026-12-11；未运行论文代码，未联系作者。
- 口径说明：五个测试例＝拧盖（三只瓶子各算一例）＋抓放（一例）＋八阶段盐任务（一例），每例 10 次，共 50 次；基线为 RAX（同一 Claude Opus 5.5、同一机器人接口、无接触片段）与 π0.5（在同一数据集全部 59 个任务上微调）。

## 数字表（逐项对原文）

| # | 海报上的数字 / 断言 | 原文位置 | 原文依据（摘句） |
|---|---|---|---|
| 1 | DaP 40 / 50（80%） | 摘要；§3.2 首段 | “DaP succeeds in 40 of 50 trials”；“it succeeds in 80% of trials” |
| 2 | RAX 9 / 50（18%） | 摘要；§3.2 Comparison | “compared with 9 for RAX”；“against 18% for a coding agent without contact snippets” |
| 3 | π0.5 0 / 50（0%） | 摘要；§3.2 Comparison | “and none for π0.5”；“0% for a VLA model fine-tuned on the same dataset”；“π0.5 completes no trial” |
| 4 | 拧盖 9、4、9 / 10（瓶 1–3） | §3.2 Unseen objects and scenes | “DaP succeeds in 9, 4, and 9 of 10 trials on the three bottles” |
| 5 | 瓶 2 最难，细颈玻璃瓶 | §3.2 | “Bottle 2, a glass bottle with a narrow neck, is the hardest case” |
| 6 | 拧盖成功判据：瓶盖完全拧下并握在右手 | §3.2 | “a trial succeeds when the cap is fully detached and held in the right hand” |
| 7 | 拧盖片段来源：Unscrew bottle cap，三只数据集没有的瓶子 | §3.2 | “DaP transfers snippets from Unscrew bottle cap to three bottles that the dataset does not contain” |
| 8 | 抓放 10 / 10；苹果从盒到盘、方块入盒 | §3.2 | “The robot moves an apple from a box to a plate, then places a block in the box … A trial succeeds if the apple ends on the plate and the block in the box. DaP succeeds in 10 of 10 trials.” |
| 9 | 抓放三个片段来源 | §3.2 | “with snippets from Place fruits in basket, Reposition and stack blocks, and Place ball in box” |
| 10 | 盐任务 8 / 10，八阶段 | §3.2 New long-horizon task | “The salt task is absent from the dataset and has eight stages … A trial succeeds only if the robot completes all eight stages. DaP succeeds in 8 of 10 trials.” |
| 11 | 盐任务阶段顺序（右手抓勺、舀盐、倒进水里、搅拌；左手抓毛巾擦勺、双手分开、右手放回勺） | §3.2 | “The right hand grasps a spoon, scoops salt from a dish, pours it into water, and stirs. The left hand then grasps a towel and wipes the spoon, the hands separate, and the right hand returns the spoon to its holder.” |
| 12 | 两段源任务；搅拌、手分离、放回勺的腕轨迹由任务程序写 | §3.2 | “Snippets from Transfer salt between cups with spoon supply the spoon handling, and snippets from Clean knife with cloth supply towel grasping and wiping, which the agent applies to the spoon. The task program writes the wrist trajectories for stirring, which neither source task contains, and for hand separation and spoon return.” |
| 13 | RAX 抓放 9 / 10，拧盖与盐任务 0 | §3.2 Comparison | “RAX succeeds in 9 of 10 trials of pick and place, where a grasp and a release suffice, and in no trial of cap unscrewing or the salt task, which require coordinated finger motion in contact.” |
| 14 | 差距归因于接触片段（作者主张，H3） | §3.2 | “Since RAX and DaP share the language model and the robot interface, we attribute this gap to the contact snippets (H3).” |
| 15 | 同用 Claude Opus 5.5、同一机器人接口 | §3.1 Baselines | “RAX and DaP use Claude Opus 5.5 and the same robot interface, and only DaP has contact snippets.” |
| 16 | RAX 写并精炼全部控制代码（含手指运动），真机探索、不用示范 | §3.1 Baselines | “RAX (Huang et al., 2026) writes and refines all control code, including the finger motion, through exploration on the real robot without demonstrations.” |
| 17 | π0.5 在全部 59 个 SharpaDex 任务上微调 | §3.1 Baselines | “We fine-tune π0.5 (Black et al., 2025a) on all 59 SharpaDex tasks.” |
| 18 | 测试物体、场景、盐任务都在 π0.5 的示范之外 | §3.2 Comparison | “the test objects, the scene, and the salt task lie outside these demonstrations” |
| 19 | 每只瓶 10 次、抓放与盐任务各 10 次；物体位姿逐次变化 | §3.1 Evaluation | “We then run these programs and π0.5 for 10 trials per bottle in cap unscrewing and 10 trials each in pick and place and the salt task. Object poses vary between trials” |
| 20 | 评测前 DaP 与 RAX 在真机上生成并精炼任务程序 | §3.1 Evaluation | “Before evaluation, DaP and RAX generate and refine their task programs on the robot.” |
| 21 | SharpaDex v1.0：28,993 条示范、59 任务、300 小时 | §3.1 Dataset | “a public dataset of 28,993 teleoperated demonstrations of 59 tasks (300 hours)” |
| 22 | 在另一台同型号机器人上录制，桌面、背景、光照、安装、相机位置不同 | §3.1 Dataset | “The demonstrations were recorded on another robot of the same model, with a different table, background, lighting, mounting, and camera placement.” |
| 23 | 切出 56,904 抓取 / 99,320 操作 / 55,423 释放片段 | §3.1 Dataset | “Segmentation yields 56,904 grasp, 99,320 manipulation, and 55,423 release snippets.” |
| 24 | 切分阈值 1 N；越过与跌破两个时刻锚定 | §2.2 | “The two instants at which ‖f(t)‖ rises above and falls below a threshold, set to 1 N, anchor the segmentation” |
| 25 | 三类片段覆盖抓握的形成、保持、解除；抓取片段从预整形到首个静止手指姿态；释放片段从首次张开到第二个时刻；中间按子任务标注切分 | §2.2 | “a grasp is formed, maintained, and dissolved, and the three snippet types cover these three phases. The grasp snippet extends from the preshaping of the hand before the first instant to the first stationary finger posture, the release snippet from the first opening of the fingers to the second instant, and the subtask annotations partition the phase in between into manipulation snippets.” |
| 26 | 接近段取决于物体原来在哪，不入片段、执行时重新规划 | §2.2 | “The approach before the grasp snippet depends on where the object stood, so it is excluded and planned anew at execution” |
| 27 | 片段 τ(t)＝腕位姿＋q(t)∈R^22＋f(t)∈R^5 | §2.2 Snippet representation | “τ(t)=(T(t), q(t), f(t)) … q(t)∈R^22 is the hand …, f(t)∈R^5” |
| 28 | 每条示范按手单独切 | §2.2 | “Each demonstration in D is segmented, separately for each hand, into three types of contact snippets” |
| 29 | 手状态兼容＝都空或握同类物体，指尖集合可不同；边＝同一只手且 h_out∼h_in | §2.1 | “Two hand states are compatible, h∼h′, if both are empty or both hold an object of the same class, whereas their fingertip sets need not match.” “An edge connects p_i to p_j when both belong to the same hand and their hand states are compatible” |
| 30 | 三指抓勺的例：h_in=∅，h_out=(spoon, {1,2,3}) | §2.1 | “a three-finger grasp of a spoon has h_in=∅ and h_out=(spoon,{1,2,3})” |
| 31 | 腕指令＝物体位姿 × 接触放置 × 片段腕轨迹；位姿与尺寸由立体视差点云拟合简单形状；agent 选接触放置（如瓶盖边沿） | §2.3 Vision-guided motion adaptation | “{}^b_w T^cmd(t) = {}^b_o T {}^o_c T {}^c_w T(t)”；“{}^b_o T is the pose of the object frame o, which stereo perception estimates together with the size s of the target part by fitting a simple shape. At execution, stereo disparity yields a point cloud of the object, and a simple shape is fitted to it.”；“with which the coding agent decides where on the object the contact is placed …, such as at a cap rim” |
| 32 | 触觉适配：每指闭合量放大 αk（αk=1 即照搬示范）；缺力的指逐步增大，直到每指至少有最小压力且力平衡；仍失败换放置重做 | §2.3 | “DaP then increases αk in bounded steps for the fingers that lack force, until every fingertip in K presses with at least a minimum force and the fingertip forces balance.” “If the contact still fails, DaP repeats both adaptations at a new placement.” |
| 33 | 恢复：暂停，agent 收到失败调用、原因、力与图像，换片段/改代码/加恢复动作，从失败处继续 | §2.4 Failure recovery | “The agent then observes the scene again, revises the program by selecting another snippet, rewriting its code, or adding recovery motions, and resumes from the failed call.” |
| 34 | 对象中心记忆；全接触核实的执行按数据集格式存回并加入图 | §2.4 Object-centric memory | “the memory is indexed by object and not by task, and the experience carries over to every later task that involves the object. An execution in which every contact is verified is also saved in the format of D, so the extraction of Sec. 2.2 adds its snippets to G” |
| 35 | 检索按手、动作、物体类别与兼容初状态；抓取片段按尺寸差排序 | §2.4 Snippet retrieval | “Retrieval fills each node of the planned path with a snippet that matches the hand, the action, and the object class and whose initial hand state is compatible with the verified one. Grasp snippets are ranked by |ŝ−s|” |
| 35a | 接触丰富的手指运动只来自片段；agent 代码补数据集缺的运动；每个运动执行前过运动学可行性检查 | §2.4 Task program | “connects consecutive nodes by collision-checked motion planning, and adds the motions that D lacks, such as stirring, whereas contact-rich finger motion comes only from snippets. Every motion passes a kinematic feasibility check before execution.” |
| 36 | 四条假设 H1–H4 | §1 末段 | “We hypothesize that DaP (H1) transfers the contact motions of a dataset zero-shot to unseen scenes and unseen objects, (H2) composes these motions into complex long-horizon tasks absent from the dataset, (H3) succeeds more often than a VLA model under varying environmental conditions and completes tasks more reliably than CaP … and (H4) serves as a data engine that replaces costly dexterous teleoperation …” |
| 37 | H1 的承担：拧盖 22 / 30（9+4+9）＋抓放 10 / 10 | §3.2 | 由第 4、8 行相加；原文“(H1)”标在 “In these tests, contact snippets transfer to unseen objects and to an unseen scene without policy training (H1)” |
| 38 | H2 的承担：盐任务 | §3.2 | “Snippets from different source tasks thus combine with agent code into a task that no demonstration covers (H2).” |
| 39 | 数据引擎：新任务＝把苹果与柠檬放进两个不同高度的碗（数据集没有），10 / 10 | §3.3 | “DaP places an apple and a lemon in two bowls at different heights, a task that the dataset does not contain, and succeeds in 10 of 10 trials” |
| 40 | 存 50 次核实执行；剪掉 agent 推理时机器人空转的区间 | §3.3 | “The robot idles whenever the agent reasons, so we cut these intervals from each execution before training.” “It saves 50 verified executions as demonstrations in the format of the dataset” |
| 41 | 只用这 50 条微调 π0.5：9 / 10，且比 DaP 快 | §3.3 | “We fine-tune π0.5 on these demonstrations, and the fine-tuned model succeeds in 9 of 10 trials and completes the task faster than DaP.” |
| 42 | 机器人 Sharpa North；两只 22-DoF SharpaWave 手；指尖视触传感器 30 Hz | §3.1 Robot platform | “a Sharpa North with two 7-DoF arms, a 7-DoF torso, and two 22-DoF SharpaWave hands. A vision-based tactile sensor on each fingertip measures a 6-axis contact wrench at 30 Hz.” |
| 43 | 22 DoF、指数级多指接触配置（引言的问题陈述） | 摘要；§1 | “a public 300-hour teleoperation dataset of two 22-DoF tactile hands”；§1 关于冗余动作空间的论述 |

## 卡片子卡引文（读法栏）

| 引文 | 出处 |
|---|---|
| “primitives absent from data need new demos” | patterns/sub/K106.md:17（仓库根 patterns/，非 research/patterns/；K106 “Train a compact policy to be invoked by a planner through a typed call”，source card K106-learned-policy-as-typed-tool，When it fails 条；patterns/anti-patterns.md:186 同句）。接手核对时改正：前席原写 research/patterns/sub/K106.md，该路径不存在 |
| “no member rewrites code on a real robot from real failures” | research/patterns/conditions.json → code_policy_trial_revision → F 失败条件 F4 |

## 标注为示意或重绘的元素（非原文图）

- §A 力曲线：按 §2.2 文字绘制的示意曲线（阈值 1 N、越过/跌破两个时刻、三类片段的相对长度），不是原文 Fig. 1(A) 的复制；纵轴刻度 0/1/2 N 为示意。
- §B 上排八帧：按 §3.2 文字排的八个阶段与“片段 A / 片段 B / 程序补写”归属，没有用论文截图；中排片段图的边是示意节点（原文的例是三指抓勺，见第 30 行）；下排五步按 §2.3–2.4 文字重排。
- §C 点阵：按 §3.2 正文逐例成功率重绘（Fig. 3(D) 图体不在缓存内）；“每格 10 次、■ 成功 □ 失败”为本席画法。
- §D 流程与假设条：按 §3.3 与 §1 文字重排。

## 未采用或需谨慎的口径

- 不写“并行采集”“agent 只做一次”：原文只说存下 50 次核实执行，未说明采集是否并行。
- “未见物体”按原文是数据集不含的瓶子实例；原文未称其为新类别，海报按“已知类别的新实例”表述属本席判断，写在边界栏。
- 开发期在真机上生成并精炼程序的试验数，原文未报。
- 最近邻 PyRUA-Dex（2611.33144）原文未比较（属本席的池内判断，非作者陈述）。
