# SOURCE — 2612.06252 Agentic Data Curation：特权代码 99.1，其数据训出的策略 31.4，agent 当助教改数据与配方（poster 029-3）

- 论文：Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates（arXiv 2612.06252v1，2026-12-03）
- 全文：research/fulltext/2612.06252.txt（html 节选缓存，23,622 字符：摘要、§1、§3.1–3.4 含 Table 1 / 2 / 3 表体、§4.1–4.2 含 Table 4 表体、§5.1、§7；§2、§5.2 起、§6、Appendix A / B 与图体不在缓存）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-30.jsonl（main/privileged_teacher_supervision + main/learner_state_teacher_correction；F5 / F4；capability；q4 fits；P3 / confirmed / to_l3）。
- 核对：glm-5.4[1m]（2026-12-05）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table 2 / 3 / 4 逐格核对。核对小注（不改档位）：L2 biggest_gap 写"Section 5 在缓存外"，实际 §5.1 已在缓存（§5.2 起截断）；L2 fact 写"11 个单任务……基准已发布数据 + 官方配方 34.5%"，实际 11 个任务中两个真机孪生任务无基准数据（Table 2 为 N/A），34.5% 是按初始代码数据代入的混合口径（见下）。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 特权代码教师 11 个单任务 97–100%（500 留出场景）；其初始代码数据训出的学生策略 0–97%，均值 31.4% | 摘要、Table 2 | 'policies whose success rates are over 50 percentage points lower than the teacher's'；'Single-task mean 99.1 34.5 31.4 98.0 +63.5' |
| 2 | 11 个任务里 9 个差 50 点以上 | Table 2 | 我们按表计数 |
| 3 | 差距三因：可观测性、一致性、鲁棒性，都不拉低教师成功率 | §1 | 'None of these issues lowers the teacher's success, so they stay hidden until the student fails' |
| 4 | 传统修法：工程师多轮看 rollout、改数据、重训，一任务几天到几周 | §1 | 'a single task often takes many rounds over several days or weeks' |
| 5 | 每个改进运行一个 Claude Opus 5.5 agent，沙盒含任务说明、代码、策略、工具与预算账本；训练算法不动 | §3、§1 | 'Each improvement run uses one Claude Opus 5.5 agent in a sandboxed workspace'；'while the training algorithm stay fixed' |
| 6 | GaP 教师代码：感知与动作节点的图；200 个开发场景 ≥98%；可用相机图像与特权仿真状态 | §3.1 | 'revises the code until it solves the task on at least 98% of 200 development scenes' |
| 7 | 首轮标准示范数、只留成功回合；噪声注入（DART：代码意图动作记为纠正标签）；状态扰动；agent 定扰动类型 / 时机 / 幅度 / 数据混合 | §3.2 | 原文同 |
| 8 | 节点对齐失败分析：每个节点首次偏离的失败 rollout 数、如何结束、抓取 / 释放 / 接触时状态相对代码容差的分散；标记长停顿、节点内策略歧义、臂碰撞、大腕转；五份修补指南按三性质分组，各给症状、证据、修法 | §3.3 | 原文同 |
| 9 | 留出提交 ≤3 次（VLA 套件 5 次），只收到成功率；达 98%、预算耗尽或无可改即停；开发场景与留出场景不相交；工具计费（Table 1） | §3、Table 1、§4.1 | 'Because differences above 98% are mostly evaluation noise, the run ends when a submission reaches 98%' |
| 10 | 三道错题：Coffee 两种腕角（示范互相对照）；Pick Dual Bottles 夹爪尖抓瓶不留余量（失败 vs 成功）；Square 高处合爪错过把手（策略 vs 代码） | §5.1 | 'the agent found that the code grasped the pod at one of two wrist angles, and that policies failed more often at the rarer one' 等 |
| 11 | LIBERO-Long：初始代码数据 33.4；agent 先修最弱任务代码、多采数据、每 chunk 动作数 1 → 25；十任务全升、均值 93.6；Both Moka Pots on Stove 0 → 94、Mug on Plate, Pudding 28 → 98、Moka Pot on Stove 52 → 94 | §4.2 Q2、Table 3 | 原文同 |
| 12 | RoboTwin 2.0：初始代码数据 82.8；按弱项排序、给 Turn Switch 采最多数据 22.0 → 92.0；五任务均值 96.8；基准示范 47.6；Blocks Ranking by Size 96.0 → 92.0 | §4.2 Q2、Table 3 | 原文同 |
| 13 | 真机：数字孪生随机化外观 / 光照 / 位姿 / 几何；Insert Plate 仿真 95.0 → 真机 20/20；Tape in Drawer 97.5 → 19/20；唯一失败为胶带滑进夹爪更深 | §4.2 Q3、Table 4 | 'the tape slid deeper into the gripper than in simulation and took the policy out of distribution' |
| 14 | 34.5% 口径：98.0 − 63.5；两个真机任务无基准数据，Δ 按初始代码数据代入；9 任务基准示范均值 39.7%、初始 35.8%、最终 98.4%、特权代码 99.2% | 摘要、Table 2 | 我们按 Table 2 计算 |
| 15 | 最终值低于 98 的五个任务 | Table 2 | 我们按表计数 |
| 16 | "加数据、加训练消不掉差距"为引言陈述；归因未分离（数据量、训练长度、配方与修复一起变） | §1、§4.1 | 'It often persists with longer training or more demonstrations'（陈述）；'Each row compares three policies that differ only in their training data and recipe' |
| 17 | 作者 Limitations 四条 | §7 | 原文同 |

## 自绘与示意

- §2 四步闭环为示意（按 §3.1–3.4 与 Table 1 文字重绘），未见图体。
- §3 逐任务哑铃图按 Table 2 数值绘制（0–100% → 616px）：空心圈 = 初始代码数据、实心点 = 最终代码数据、蓝框 = 基准自带示范 + 官方配方（9 个任务有）、竖线 = 特权代码；右列为同值文字。
- 表为 Table 3 均值行与 Table 4 照录。
- 页头四枚大数：99.1 / 31.4、98.0（Table 2）、71.4 → 93.6（Table 3）、20/20 · 19/20（Table 4）。

## 展示缩窄与核对小注

- 头条 34.5% 按 L2 所记"作者复训"呈现，并写明是混合口径；有基准数据的 9 个任务上 agent 首轮代码数据（35.8）并不优于基准示范（39.7），增益来自迭代——这是我们的读法。
- 两套多任务套件 63.5% → 94.7% 为按任务数加权（10 + 5）的均值，与我们按 Table 3 计算（63.47 / 94.67）一致。
- 收录：A 类仿真数据 / 配方闭环（9 基准 25 任务）+ 真机零样本两任务（各 20 次）。未运行代码、未复现。
