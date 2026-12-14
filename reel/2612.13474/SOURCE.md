# SOURCE.md — 2612.13474 CoEvoDAgger（poster 038-2）

- 论文：CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation（arXiv 2612.13474v1，2026-12-08）。标题照缓存首行，未缩写。
- 来源文件：research/fulltext/2612.13474.txt（节选缓存，31,173 字节，mtime 2026-12-09 08:43；无 .full.txt）。缓存含摘要、§I、§III-A–III-E（End-to-End Verification）、§IV-A–IV-D、Table I–V 表体、§V 与 Limitations；**缺 §II 相关工作、§III-E 后半、附录与 Fig. 1–3 图体**。
- 初筛记录：inc-l1-27 → inc-l2-35 #2612.13474（P3 / confirmed / to_l3，q3=capability，q4=fits；族 F2、F5；卡 learner_state_teacher_correction + external_verification_control + harness_self_optimization + offline_harness_distillation）。本席原文核对：L2 的数字与判断与缓存一致，无 correction。
- 执行模型：glm-5.4[1m]（无图像输入）；制图日期 2026-12-14；未运行论文代码，未联系作者，未联网。
- 版式：可逆树＋账本（深褐页底 #3a2a1f＋暖米纸 #f7f0e3＋铜 #a64a1e 顶条＋题头三块数字条（铜 / 青 / 墨顶边）＋§01 左图右读：可逆探索树 SVG（铜＝教师修复段、青＝学生段、红叉＝失败分支、粗底＝胜出路径）＋四条“读这棵树”＋§02 三张账本卡（Table II 小表、Table IIIa 条形＋IIIb 小表、Table IV 小表）＋§03 Table V 真机表＋“与 033-3 的轴差异”卡＋页底深色边界栏三条）。与 038-1 PhysHow（泳道图）、035 / 036 各版式不同；本席自绘全部示意图。

## 口径说明（读数字之前）

- **Table II 的格**：8 个目标任务的平均成功率，ID（2,500 个预训练厨房）/ OOD（10 个留出厨房）各 50 次试验 / 任务 / 划分；「保持」＝4 个不参与任何训练的任务的平均。三种微调方法都用同样多的新轨迹（每目标任务 60 条，两轮各 30 条），并与同一批 πθ0 成功 rollout 协同训练。
- **Table IIIa / IIIb**：Round 1、3 个目标任务 × 30 条；Target SR 与 Ret. SR 是 ID 与 OOD 试验合在一起的平均（表注原文），不是 Table II 的 ID / OOD 分列。Corr. SR＝被触发的失败回合中产出重放验证恢复的比例；Cost 为每次验证过的纠正的平均 API 成本，含失败尝试。
- **Table IV**：4 个教师建库时未见的迁移任务 × 30 回合（分早 / 中 / 晚三批），每回合 token 上限匹配；Cost / Time / Rew.（快照回退次数）都按每次验证过的纠正平均。
- **Table V**：Full＝端到端成功（全部回合）；各阶段只计完成前一阶段的回合（表注原文），不是同一分母。仿真 100 次（抽屉）/ 300 次（叠碗），真机每策略每任务 10 次。
- **逐任务 OOD 列（Table II）**：表头顺序 Drawer to Ctr. / Turn On Micro. / Setup Mug / Turn Off Stove / Close Blender / Heat Mug / Snack Sorting / Adjust Heat；OOD 增量最大的三个：Setup Mug 40 → 58、Close Blender 10 → 26、Heat Mug 28 → 52。
- **全篇无方差**：检索 seed / standard deviation / confidence interval / ±，seed 只命中演示生成一句（"writes programs that generate demonstrations for new seeds"），其余 0。
- 图示：§01 的树是本席按 §III-A–III-E 的文字自绘的**示意**（分支数与节点数不是某次运行的统计）；§02 IIIa 的条形按 Table IIIa 数值绘制。

## 数字表（成品上出现的每个数字与断言 → 原文定位；原句在缓存逐条检索）

| # | 成品上的数字 / 断言 | 原文位置 | 原句摘录（缓存原文） |
|---|---|---|---|
| A1 | 不完美的教师修复常失败、静态知识反复犯错 | 摘要 | an imperfect teacher makes mistakes during recovery and struggles to adapt across failures with static knowledge |
| A2 | 整段接管的程序化轨迹偏离学生分布、微调损害已有技能 | 摘要 | its programmatic trajectories diverge from the student’s pretrained distribution, and fine-tuning on them degrades prior skills |
| A3 | 可逆探索树：教师试、败、回退 | 摘要 | CoEvoDAgger builds a reversible exploration tree where the teacher tries repairs, fails, and backtracks |
| A4 | 同一棵树交替接管与可逆交还，只在新失败处再介入 | 摘要 | the same tree alternates takeover with reversible handback, returning control to the student once a local failure is fixed and stepping in again only at new failures |
| A5 | 持续演化的教师在迁移任务上纠正成功率更高、成本更低 | 摘要 | continual teacher evolution achieves higher correction success on transfer tasks at lower API cost than a static teacher |
| M1 | 每轮先无教师 rollout 学生、收集失败回合 | §III-A | Each round … first rolls out … without the teacher and gathers the failed episodes |
| M2 | 教师是冻结的 LLM agent＋工具 harness＋演化中的图书馆 | §III-A | The teacher is a frozen LLM agent with a tool harness and an evolving library |
| M3 | 风险预测器读学生冻结的多视角视觉 token、本体感知、近期动作块 | §III-B | a learned risk predictor forecasts impending collapse from the student’s frozen multi-view visual tokens, proprioception, and recent action chunks |
| M4 | 节点存仿真快照，边记观测 / 动作 / 当前控制器 | §III-C | nodes store simulator snapshots for rollback and edges record observations, actions, and the active controller |
| M5 | 可提交末态或中途抢救出的干净快照 | §III-C | the teacher can commit either the final state or an earlier clean snapshot salvaged mid-attempt as a new child node |
| M6 | 失败 → 恢复当前节点改程序，或回溯到祖先换策略 | §III-C | the simulator restores the current node so the teacher can diagnose the visual outcome and revise its program, or backtracks to an earlier ancestor to explore an alternative strategy |
| M7 | 交还测试零 API 成本、可无损撤销 | §III-C | testing the student alone incurs zero teacher API cost and can be undone losslessly; we therefore test handback directly inside |
| M8 | 只在下一个瓶颈处再调用教师 | §III-C | invokes the teacher again only at the next bottleneck, turning long-horizon recoveries into interleaved native student segments and short local repairs |
| M9 | 整段接管抬高成本、偏离学生分布、伤学习 | §III-C | full-episode takeover inflates API cost, shifts trajectories away from student’s distribution, and thus hurts learning |
| M10 | 胜出路径从初始状态不做快照恢复地确定性重放 | End-to-End Verification | re-execute it deterministically from the initial state without snapshot restores |
| M11 | 每回合至多 1 条验证过的轨迹 | End-to-End Verification | yielding at most one verified trajectory per episode |
| S1 | 2,500 个预训练厨房＝ID，10 个留出厨房＝OOD | §IV-A | RoboCasa365 provides 2,500 pretraining kitchens, which we treat as in-distribution (ID), and 10 held-out kitchens, which we treat as out-of-distribution (OOD) |
| S2 | 16 个不相交任务＝8 目标（3 个也用于消融）＋4 保持＋4 迁移 | §IV-A | We use 16 disjoint tasks. Eight target tasks receive teacher corrections, and three of them are also used for the recovery ablations. Four retention tasks are excluded from all training and measure forgetting. |
| S3 | GPT-6.1 Sol 教师（Codex） | §IV-A | a GPT-6.1 Sol teacher running in Codex |
| S4 | 每轮每目标任务 30 条新轨迹；两轮共 60 条 | §IV-A；Table II 表注 | every fine-tuned student receives 30 new trajectories per target task … All fine-tuned methods use 60 new trajectories per target task. |
| S5 | 每划分每任务 50 次 | §IV-A Evaluation | Each student is evaluated without the teacher over 50 ID and 50 OOD trials per task. |
| S6 | Corr. SR 的定义 | §IV-A Evaluation | the fraction of invoked failure episodes that yield a replay-verified recovery |
| E1 | Table II Base π0.5：8 目标 36.5 / 34.5，保持 39.5 / 35.0 | Table II | Base VLA ( π0.5 ) 60 / 62 24 / 24 42 / 40 28 / 24 16 / 10 46 / 28 56 / 70 20 / 18 36.5 / 34.5 – 39.5 / 35.0 |
| E2 | Pure RFT 36.8 / 38.0（+0.3 / +3.5），保持 35.0 / 34.0 | Table II | Pure RFT 58 / 74 46 / 34 42 / 40 26 / 20 12 / 22 22 / 22 64 / 76 24 / 16 36.8 / 38.0 +0.3 / +3.5 35.0 / 34.0 |
| E3 | ASPIRE Full-Takeover 39.0 / 41.0（+2.5 / +6.5），保持 33.0 / 38.5 | Table II | ASPIRE Full-Takeover 78 / 70 30 / 32 40 / 42 18 / 26 20 / 16 52 / 44 52 / 72 22 / 26 39.0 / 41.0 +2.5 / +6.5 33.0 / 38.5 |
| E4 | CoEvoDAgger 41.5 / 45.3（+5.0 / +10.8），保持 41.5 / 43.5 | Table II | CoEvoDAgger (ours) 76 / 68 28 / 24 40 / 58 28 / 26 14 / 26 54 / 52 62 / 80 30 / 28 41.5 / 45.3 +5.0 / +10.8 41.5 / 43.5 |
| E5 | +5.0 pp ID（到 41.5%）、+10.8 pp OOD（到 45.3%）；保持 41.5% ID、43.5% OOD | §IV-B | It improves the target-task average by +5.0 pp in ID kitchens (to 41.5%) and by +10.8 pp in OOD kitchens (to 45.3%). It also raises retention-task success above the base π0.5 to 41.5% ID and 43.5% OOD |
| E6 | Full-Takeover 落后 2.5 / 4.3 pp，ID 保持掉 6.5 pp（33.0 对 39.5） | §IV-B | It trails CoEvoDAgger by 2.5 pp ID and 4.3 pp OOD, and its ID retention drops by 6.5 pp ( 33.0% vs. 39.5% ) |
| E7 | 去回退与分支：纠正成功率 81.8% → 11.2%，成本 2.3× | §IV-B | Correction success collapses from 81.8% to 11.2% , and the cost per correction rises by 2.3× |
| E8 | 去 Handback：成本 $1.13 → $1.65、保持下降 | §IV-B | Disabling handback forces long programmatic takeovers, which raise the API cost from $1.13 to $1.65 per correction and lower retention success. |
| E9 | 朴素均匀微调把目标与保持都降到基线以下 | §IV-B | Naive uniform fine-tuning reduces both target and retention success below the base |
| E10 | 模态特定 WiSE-FT 目标最高、保持接近基线，用作终版 | §IV-B | Modality-specific WiSE-FT achieves the highest target success while keeping retention close to the base policy, and we use it in the final recipe |
| E11 | Table IIIa：81.8 / $1.13 / 65.67 / 41.00；48.6 / 1.65 / 64.33 / 36.50；53.5 / 2.06 / 57.67 / 35.50；11.2 / 2.64 / 60.67 / 40.00（Base 53.67 / 37.25） | Table IIIa | CoEvoDAgger (Full) 81.8 1.13 65.67 41.00 w/o Handback 48.6 1.65 64.33 36.50 w/o Monitor & Handback 53.5 2.06 57.67 35.50 w/o Rollback / Branching 11.2 2.64 60.67 40.00 ；Base VLA ( π0.5 ) – – 53.67 37.25 |
| E12 | 3 个目标任务 × 30 条 | Table IIIa 表注 | (a) Recovery components on 3 target tasks with 30 trajectories per task. |
| E13 | Table IIIb：30.75 / 31.25；37.88 / 37.00；40.50 / 39.00；41.13 / 37.00（Base 35.50 / 37.25） | Table IIIb | Naive SFT 30.75 31.25 Handback-Weighted SFT 37.88 37.00 Null-Space Proj. (NSP) 40.50 39.00 WiSE-FT (Mod.-Spec.) 41.13 37.00 ；Base VLA 35.50 37.25 |
| E14 | Table IV：75.8 / 1.23 / 14.0；76.3 / 1.27 / 12.5；78.9 / 1.11 / 12.5；79.2 / 1.08 / 10.7（Time 1,766 / 1,776 / 1,490 / 1,598） | Table IV | Static (no library) 75.8 1.23 1,766 14.0 Warm-Start Frozen 76.3 1.27 1,776 12.5 Cold-Start Continual 78.9 1.11 1,490 12.5 Warm-Start Continual (ours) 79.2 1.08 1,598 10.7 |
| E15 | 每迁移任务 30 回合，分三批，token 上限匹配 | §IV-C | We run 30 episodes per transfer task, split into three 10-episode batches (Early, Mid, and Late), under a matched per-episode token cap. |
| E16 | 79.2%；对 Static 成本 −12.6%、回退 −23.4% | §IV-C | Warm-Start Continual reaches the highest correction success ( 79.2% ) and, relative to Static , reduces the API cost per correction by 12.6% and the number of rollbacks by 23.4% . |
| E17 | 4 任务 × 30 回合＝120 回合（成功率差 3.4 pp 的分母） | Table IV 表注 | Results over 4 transfer tasks × 30 episodes. |
| E18 | 真机每策略每任务 10 次 | §IV-D | each real-world policy is evaluated for 10 trials per task from matched initial placements |
| E19 | 仿真 100 次（抽屉）/ 300 次（叠碗） | §IV-D | Simulation results use 100 trials for Drawer and 300 for Bowl Stacking |
| E20 | 真机抽屉 20.0% 对 0%；Grasp 22.2% → 60.0%、Place 0.0% → 66.7% | §IV-D | On the physical robot, CoEvoDAgger completes 20.0% of Drawer episodes, while Co-train completes none. Co-train usually opens the drawer (90.0%) but rarely secures the block, reaching only 22.2% conditional Grasp and 0.0% Place . CoEvoDAgger raises these to 60.0% and 66.7% |
| E21 | 叠碗 Grasp 30.0% → 50.0%，都没叠成；真机开抽屉 50.0% 对 90.0% | §IV-D | On Bowl Stacking , CoEvoDAgger raises Grasp from 30.0% to 50.0%, but neither policy completes a stable stack. CoEvoDAgger opens the real drawer less reliably than Co-train (50.0% vs. 90.0%) |
| E22 | 树搜索要快照与精确重放 → Real2Worlds2Real 建数字孪生 | §IV-D | Tree search requires simulator snapshots and exact replay, which a physical robot cannot provide. We therefore build digital twins of both tasks with Real2Worlds2Real |
| E23 | Table V 真机行：Co-train 0.0 / 90.0 / 22.2 / 0.0 / 0.0；叠碗 0.0 / 30.0 / 0.0；CoEvoDAgger 20.0 / 50.0 / 60.0 / 66.7 / 100.0；叠碗 0.0 / 50.0 / 0.0 | Table V | Real: Co-train (w/o DAgger) 0.0 90.0 22.2 0.0 0.0 0.0 30.0 0.0 Real: CoEvoDAgger 20.0 50.0 60.0 66.7 100.0 0.0 50.0 0.0 |
| E24 | Table V 仿真行：抽屉 41.0 → 69.0；叠碗 7.3 → 22.0 | Table V | Sim: π0.5 +Sim BC 41.0 89.0 97.8 58.6 80.4 7.3 39.3 18.6 Sim: +CoEvoDAgger 69.0 100.0 91.0 81.3 93.2 22.0 71.0 31.0 |
| E25 | 阶段只计完成前一阶段的回合 | Table V 表注 | Each stage is scored over the trials that completed the preceding stage. |
| E26–E28 | 逐任务 OOD：Heat Mug 28 → 52、Setup Mug 40 → 58、Close Blender 10 → 26 | Table II（按列读） | 表头 … Setup Mug … Close Blender Heat Mug …；Base 行第 3 / 5 / 6 列 42 / 40、16 / 10、46 / 28；CoEvoDAgger 行第 3 / 5 / 6 列 40 / 58、14 / 26、54 / 52 |
| L1 | 真机任务须先重建成数字孪生 | Limitations | CoEvoDAgger relies on simulator snapshots and exact replay, so a real-world task must first be reconstructed as a digital twin before the teacher can correct it. |
| L2 | 两轮 DAgger、单一学生架构 | Limitations | Our experiments cover two DAgger rounds with a single student architecture |
| L3 | G2 双臂机器人、OP3 夹爪、只控右臂 | §IV-D | For both tasks we use the same G2 dual-arm robot with OP3 grippers and control only the right arm |

## 边界（画报边界栏三条的来源）

1. 无方差与置信区间、单一训练种子（检索见口径说明）；对 Full-Takeover 的 +2.5 / +4.3 pp 在噪声量级；§III-E 后半与附录不在缓存。
2. 树与监控只在仿真成立（Limitations L1；§III-B 任务无关监控读仿真器接触与关节状态；真机开抽屉 50.0% 对 90.0%）；门控误报 / 漏报未计量、没有与熵或随机门控比较（L2 sub/K603）。
3. 真机每格 10 次；教师演化成功率差 3.4 pp（120 回合）；没有学生 RL 对照；只做两轮、单一学生架构（L2）。

## 与 033-3（2612.10332 Code as DAgger）的轴差异（画报 §03 右卡的依据）

- 033-3 成品（reel/README.md 成品表）：agent 读十段失败回放、一次写好恢复程序并冻结（标称与恢复 ≥95%）、并行采集，“没有 learner 在环、不再请教 agent”；轴＝纠正数据的成本（$20 一条 → 约一分钟一条）。
- 本篇：learner 在环两轮、教师不完美、整段接管伤保持 → 可逆树＋交还＋图书馆演化（A1–A4、M4–M9、E5–E8）；轴＝纠正数据对旧技能的伤害与教师的不完美。
- 同主卡 learner_state_teacher_correction；成品表按主题词检索，库内「保持 / 遗忘」0 张，「DAgger / 接管 / 交还」4 张（033-3、2612.03729 ActiveMoMa、2611.30550、2612.16912 CodeScaff）。
