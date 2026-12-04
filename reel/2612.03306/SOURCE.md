# SOURCE — 2612.03306 冻结 VLM 自导探索：会看的模型也会找（poster 028-1）

- 论文：Rethinking Active Perception with Passive VLMs（arXiv 2612.03306v1，2026-12-02）
- 全文：research/fulltext/2612.03306.txt（html 节选缓存，26,729 字符：摘要、§1、§3、§4.1–4.3 含 Table 1 / Table 2 表体、§5.1、§6、LLM Usage Statement；§2 相关工作、Fig. 1–6 图体、§5.2 结果表、Appendix B–H 不在缓存）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-28.jsonl（main/observe_act_interface；F1；judgment；q4 fits；P3 / confirmed / to_l3；supersedes inc-l1-23#2612.03306）。
- 核对：glm-5.4[1m]（2026-12-04）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table 1 七行 × 四列、Table 2 宏 / 微行与 §4.3 全部计数逐格核对。核对小注：L2 的"留出 758 题 +11.2 点"与"距 oracle 0.7 点"分属 Table 1（758 题）与 Table 2（2,420 题）两个分母，画报分开标注，不合并。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 探索策略一向与识别模型分开开发，三条线路：规划器（观测模型、代价 vs 期望决策误差）、策略学习（任务目标 / 重建与好奇心奖励）、语义引导搜索；ESI-Bench 把冻结 VLM 的多数失败归为 action blindness | §1 ¶1–2 | 'prior studies have traditionally built action selection as a separate module along three main lines'；'it attributes most of their failures to action blindness' |
| 2 | 本文前提不成立：解释场景的知识也告诉模型一个动作会揭示什么；一个冻结 VLM 选原始相机 / 交互命令并决定何时作答，无主动感知训练、无外部探索策略 | §1 ¶3、摘要 | 'the same model can interpret the current observation and decide what to observe next' |
| 3 | 每步输入 = 问题、当前视图、保留历史、执行反馈；Goals/review 加动作描述，要求说出观察目标、选动作、预测可见结果、审查所得视图；以预算内显式提交取代置信度终止 | §3 'Observation procedure' | 'Our configuration with explicit goals and outcome review (denoted as Goals/review) adds descriptions of the available actions and asks the model to state its observation goal, select an action, predict the visible outcome, and review the resulting view' |
| 4 | 两种模型全程冻结：Qwen3.8-27B、Muse Glimmer-30B；17 任务 2,420 题，排除 12 个有偏 / 物理不稳 / 缺 GT 的任务类型 | §3 'Models'、§4.1 | 'both frozen with their pretrained weights throughout exploration and answering' |
| 5 | 留出分割：758 题 / 14 场景测试，其余 37 场景留作策略训练与调参；所有策略共用同一 Qwen 起点、冻结 xhigh 最终读者、原生动作、28 图窗口、30 轮预算 | §4.1 'Evaluation conditions and budget' | 'all methods are evaluated on a held-out split of 758 questions from 14 scenes, with the remaining 37 scenes reserved for policy training and hyperparameter tuning' |
| 6 | 五条基线各取一条线路的代表方法，学习 / 语义部件用同一 Qwen 实现：均匀随机、固定扫描、Atanasov 式一步规划器（仿真预览 + 贝叶斯风险停止）、VG-AVS 式 SFT/RL 选择器（不相交训练场景）、Explore-EQA | §4.1 'Observation strategies' | 'implement its learned or semantic components with the same Qwen model used for direct selection' |
| 7 | Table 1（758 题）：均匀随机 64.3 / 59.9、9.0 动作、342.1 s；固定扫描 58.0 / 59.0、11.8、582.2；规划器 59.7 / 52.5、2.9、96.9；VG-AVS 63.9 / 60.7、11.1、379.7；Explore-EQA 60.2 / 58.6、13.7、904.7；基准设置 69.9 / 63.1、4.5、266.6；Goals/review 75.5 / 67.8、6.2、530.2 | Table 1 | 表体逐格一致 |
| 8 | 基准设置已超最强基线 5.6 点（宏，均匀随机）/ 2.4 点（微，VG-AVS），动作更少、模型时间更短；Goals/review 把差距拉到 11.2 / 7.1 点；均匀随机领先基线是因为随机动作偶尔执行了四个物理任务所需的操作；其余 13 个纯相机任务 +6.2（70.7 vs 64.5） | §4.2 | 'Uniform random leads the baselines in macro accuracy because its random actions occasionally execute the manipulations required by the four tasks with physical commands' |
| 9 | 每条基线按设计运行：规划器 85% 动作后降低信念熵、VG-AVS 45.3% 选中标注动作（随机 10%）、Explore-EQA 77% 动作朝向所选前沿；作者解释：它们为自己的目标采图，方法也在动作覆盖、停止、场景适配上不同（Appendix F.2） | §4.2 | 'Each baseline nonetheless operates as designed'；'although the methods also differ in action coverage, stopping, and adaptation to these scenes' |
| 10 | Goals/review 6.2 动作少于除规划器外所有基线；模型时间 530.2 s 高于均匀随机与 VG-AVS、低于固定扫描与 Explore-EQA；"our configuration trades additional inference for further gains" | §4.2 | 原文同 |
| 11 | Table 2（2,420 题，Full-thinking）：Qwen 基准设置 66.9 / 63.1 → Goals/review 72.8 / 68.4，GT 73.5 / 69.5，Δ_GT −0.7；Muse 65.8 / 60.2 → 68.3 / 61.7，GT 70.8 / 63.6，Δ_GT −2.5 | Table 2、§4.2 | 表体逐格一致 |
| 12 | 初始视图缺证据的题：57.2%（仅初始视图）→ 68.6%，GT 72.0%；全部 2,420 题仅初始输入 58.7%（基准提示 59.7%）→ 68.4%，+9.7 来自模型自己采的记录 | §4.2 | 'a gain of 9.7 points that comes from the record the model chose to collect' |
| 13 | 任务级：Qwen 长期导航 53.3 → 65.0 vs GT 46.7（+18.3）、线性对齐 79.8 → 84.0 vs 74.5（+9.5）、未观察变化 93.8 vs 91.7、几何配置 50.9 vs 49.1、刚性容纳 82.3 = 82.3；差距最大：视图幻觉 71.9 vs 78.7、斜面 91.5 vs 97.9、空间关系 51.8 vs 55.4；Muse 材质透明 84.2 vs 74.7、长期导航 66.7 vs 50.0 | Table 2 | 表体逐格一致；"不低于 GT 的 5 个任务"为我们按 Δ_GT ≥ 0 读表 |
| 14 | 推理开关：Full-thinking 宏 66.9 → 72.8，Non-thinking 59.6 → 60.1；Muse 65.8 → 68.3（Full）但 65.3 → 63.8（Low）；"the added context yields little benefit unless the model reasons over it" | §4.3、Fig. 2b / Table 7 | 原文同 |
| 15 | 探索推理：Goals/review 下微 63.3 → 68.4（答案推理开），基准设置下 <1 点；作答推理在固定轨迹上 +10（基准）、+6.9 / +14.8（本文轨迹 Non-thinking / Full-thinking），不新增动作 | §4.3、Fig. 3a | 'reasoning during exploration benefits from the explicit record, while reasoning during answering improves judgments on the collected trajectory' |
| 16 | Fig. 4 例：向上转相机丢失目标 → 修订目标向下转 → 露出内部隔层，识别为午餐盒 | §4.3 | 'when an upward camera move loses the target object, the model revises its goal and turns downward, revealing the inner compartments that identify the object as a lunchbox' |
| 17 | 换成 ReAct 式自由推理（同模型、动作、记忆、推理预算）：微 68.4 → 65.0、宏 72.8 → 67.9；证据由不足变足的回合 322 vs 356，这些回合答对率 82% vs 88% | §4.3、Appendix E.3 | 原文同 |
| 18 | 765 个错误答案：319 证据已足、191 主动提前停止、20 耗尽预算、234 不确定、1 丢失已获证据；证据已足：只从已采图重答回收 39%；提前停止：重答 6%、给 GT 视图 50%；多给 20 个动作只 8% 证据变足、26% 答对，与原预算新回合相同——"these errors reflect which views the model seeks, not only when it stops" | §4.3 'Remaining failures' | 原文同；42% / 25% / 3% 为我们按 765 计算的占比 |
| 19 | Muse 偏低部分是解释而非采集：线性对齐上同一 Qwen 读两者采的帧都到 79.8%，高于 Muse 自己的 70.2%；"The next challenge is reliable use of this capability" | §4.3、§6 | 原文同 |
| 20 | 真机 LeKiwi（全向底盘、SO-101 臂、前 / 腕双相机），8 任务 × 20 实例 = 160 题，medium 推理、每阶段 30 轮（T8 两阶段）；对照初始视图 / 基本动作指令 / Goals/review；oracle 由操作员驾驭同一机器人拍到满足证据准则；执行失败留在回合内计为物理失败；Qwen 66.9% vs 初始视图 24.4% vs oracle 71.9% | §5.1、摘要 | 'On a physical mobile manipulator, Qwen answers 66.9% of 160 questions across eight tasks, against 24.4% from the initial view and 71.9% from oracle views captured by a human operator' |
| 21 | 单独的执行器只执行 Qwen 发出的臂部请求、不选目标与视点、只回腕部图像；LLM Usage Statement：真机实验中 Claude 执行被评 VLM 发出的臂部请求 | §5.1、LLM Usage Statement | 'In the physical-robot experiments, Claude also executes the arm requests issued by the evaluated VLM' |
| 22 | Goals/review 改写了输出与停止条款，并为三个镜像任务加了原指令未定义的"区分反射与真实场景"指引；作者自述该比较评估的是第 3 节全部新增项合在一起 | §4.1 'Evaluation conditions and budget' | 'so this comparison evaluates the additions of Section 3 together' |
| 23 | 证据限于有界问答回合、指定观察上下文 / 动作接口 / 推理预算；"the gains come with added computation" | §6 | 原文同 |

## 自绘与示意

- §2 记录环为示意（按 §3 Observation procedure 重绘），不是原论文 Fig.；节点顺序与文案取自原文，返回线"结果不明确 → 回到 ①"按 §3 "revise its next decision whenever an action fails to reveal the intended evidence"。
- §2 "一回合长什么样"按 §4.3 对 Fig. 4 的文字描述重绘，未见图体。
- §3 条长 = 宏准确率等比（0–80%，10 px / 点）；动作与模型时间为 Table 1 原值。
- §4 错误分解条长 = 765 例占比等比（含"1 例丢失"并入末段，正文另注）；真机三条 = 百分比等比（0–80%）。Table 2 未画成图，只节选宏 / 微行。
- 页头四枚大数：75.5 vs 64.3（Table 1，758 题）、−0.7 / −2.5（Table 2，2,420 题）、+5.9 / +0.5（Fig. 2b / Table 7）、24.4 → 66.9（摘要 / §5.1）——分母不同，各卡注明。

## 展示缩窄与核对小注

- "超最强探索基线 11.2 点"的对象是**均匀随机**；作者自己解释随机领先并承认各方法在动作覆盖、停止、场景适配上不同。画报头条不用"超过五种探索策略"，正文明确"最强基线是随机"并限定为作者的适配实现。
- "+5.9"含指令改写（输出 / 停止条款、镜像任务指引）这一未分离因素，作者自认；画报在 §2 与边界各写一次。
- 真机 66.9 / 24.4 / 71.9 取自摘要，§5.2 结果表不在缓存；臂部请求由 Claude 执行是 LLM Usage Statement 的披露，画报记为边界。
- 收录：A 类仿真（ESI-Bench）+ 真机（LeKiwi 160 题）主动感知；模型权重全程冻结、无主动感知训练。未运行代码、未复现。
