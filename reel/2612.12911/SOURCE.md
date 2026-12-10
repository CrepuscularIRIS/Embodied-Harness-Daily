# SOURCE — 2612.12911 Embodied Veto：不让规划器盲选子任务，先预览动作块、撞了就否决（poster 034-1）

- 论文：Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews；arXiv 2612.12911v1；2026-12-08。
- 全文：本地缓存 research/fulltext/2612.12911.txt（html 节选，30,689 字节 / 30,647 字符，mtime 2026-12-09 08:44；含摘要、§I、§III-A–D、§IV-A–H 含 Table I–VI、§V、§VI；缺 §II 与 Appendix A–G，Table VII 截断）。run/materials/2612.12911-l1.txt 只有摘要与引言节选。无 .full.txt。
- L2 记录：run/batches/inc-l2-36.jsonl（mtime 2026-12-09 09:18）；卡 sample_verify_select（主）+ planner_composes_code_and_policies + external_verification_control；族 F2/F1；q1 measured_own、q2 challenges_barrier、q3 judgment、q4 fits；P3 / confirmed / to_l3。
- 核对：执行模型 glm-5.4[1m]，2026-12-10；逐段重读缓存全文，L2 的两条 facts、q3_loss 与 subcard_checks 逐项对原文一致，未发现实质错误（本期无 correction）。补充一点 L2 未引用的事实：Table I 每个基准有三列（Clean / Succ / Coll），Succ 是“完成任一候选”的任务成功率，画报照录。画报信息行的标题初版把“Vision-Language-Action Policies”缩成“VLA Policies”，首检后核对标题时改回原文全称（本张的一次重做，见 QA.md）。
- 类型：A 类（作者在自建仿真基准上报告的结果；阈值预先固定，超参数在不相交校准状态上选）。边界：全部仿真、无真机；主结果读仿真器障碍盒，相机估计框只在 LIBERO-90 与 CALVIN 上评。

## 数字表（制图前逐项定位；核对口令 = 在缓存全文中检索原文字符串，命中数 ≥ 1）

| # | 画报上的数字 | 原文位置 | 原文值与关键语 |
|---|---|---|---|
| 1 | 86.3% / 83.8% / 72.7%（Hard Selection 干净成功率） | §IV-C Table I，Clean 列 | 0.863 / 0.838 / 0.727（LIBERO-90 / LIBERO-Goal / CALVIN） |
| 2 | 57.1% / 34.6% / 35.5%（Blind Replan） | Table I，Clean 列 | 0.571 / 0.346 / 0.355 |
| 3 | 上板 7 行 × 3 列的全部点值 | Table I，Clean 列 | Stratified Particles 0.833/0.838/0.744；Doob Jump 0.688/0.938/0.517；SayCan-style (7B) 0.638/0.529/0.380；Hi Robot-style (7B) 0.700/0.388/0.303；BayesFP 0.313/0.000/0.026 |
| 4 | 下板 12 条配对差与区间 | Table II（Hard Selection 行） | 对 Blind Replan +0.292 [0.196, 0.389]、+0.492 [0.365, 0.621]、+0.372 [0.188, 0.543]；对 SayCan-style 7B +0.225 [0.129, 0.317]、+0.308 [0.178, 0.458]、+0.346 [0.150, 0.539]；对 Hi Robot-style 7B +0.163 [0.075, 0.254]、+0.450 [0.328, 0.564]、+0.423 [0.235, 0.607]；对 BayesFP +0.550 [0.417, 0.667]、+0.838 [0.728, 0.929]、+0.701 [0.543, 0.839] |
| 5 | “12 个区间的下界都在 0 之上；最小 +0.163 [0.075, 0.254]” | §IV-C | 'for both variants all 12 intervals exclude zero'；'at least +0.163 over the Hi Robot-style planner on LIBERO-90' |
| 6 | 240 / 240 / 234 个配对单元 | §IV-A | '40 new initial states × two obstacle counts × 3 seeds … 240 paired units'；Goal 40 × 6 seeds = 240；CALVIN 39 × 6 = 234 |
| 7 | 2,000 次、按初始状态整群 bootstrap、98.3% | §IV-A | 2,000 次整群 bootstrap 的双侧 98.3% 区间，三个变体 Bonferroni |
| 8 | K = 3–5 条候选 | §III-A | 'with K from 3 to 5 in our benchmarks' |
| 9 | τ = 1.0、m = 0.02 m、σ = 0.01 m | §III-B 式 (1)、§III-C | 'with margin m=0.02 m and scale σ=0.01 m'；'does not exceed the threshold τ=1.0' |
| 10 | p 从 {0.05, 0.07, 0.09} m 里选；至少标出 80% 碰撞；三个基准都是 0.05 m | §III-D | 'We choose p from {0.05,0.07,0.09} m'；'the smallest p that flags at least 80% of the collisions' |
| 11 | 其余超参数在不相交的 LIBERO-10 任务上选 | §III-C | λ、r0、η 在与评测不相交的 LIBERO-10 任务上选，三个基准共用 |
| 12 | J = Σ max(0, d+m)² / σ² | §III-B 式 (1) | 原式照录 |
| 13 | Table I 全表 9 行 × 9 值（干净 / 成功 / 碰撞） | Table I | Hard Selection 0.863 0.954 0.133 / 0.838 0.846 0.121 / 0.727 0.816 0.179；Stratified 0.833 0.933 0.154 / 0.838 0.892 0.121 / 0.744 0.855 0.192；Doob Jump 0.688 0.908 0.263 / 0.938 0.954 0.021 / 0.517 0.624 0.222；Blind Replan 0.571 0.742 0.425 / 0.346 0.475 0.625 / 0.355 0.504 0.513；SayCan-style (7B) 0.638 0.796 0.342 / 0.529 0.713 0.450 / 0.380 0.444 0.410；Hi Robot-style (7B) 0.700 0.871 0.296 / 0.388 0.513 0.554 / 0.303 0.410 0.509；BayesFP 0.313 0.504 0.283 / 0.000 0.058 0.958 / 0.026 0.397 0.974；Geometric Scoring (ref.) 0.779 0.904 0.221 / – ；English et al. (ref.) 0.242 0.288 0.171 / 0.000 0.000 0.904 / 0.124 0.671 0.876 |
| 14 | 72B：0.713 / 0.471 / 0.380 与 0.713 / 0.525 / 0.299 | Table III | 'LIBERO-90 0.713 0.713 … LIBERO-Goal 0.471 0.525 … CALVIN 0.380 0.299'（列序 SayCan 72B、Hi Robot 72B） |
| 15 | Hard Selection 减两条 72B 规划器 +0.150 到 +0.427；两格（+0.075、+0.138） | Table III、§IV-D | +0.150 [0.075, 0.233]、+0.367 [0.239, 0.500]、+0.346 [0.157, 0.531]；+0.150 [0.050, 0.250]、+0.313 [0.192, 0.451]、+0.427 [0.235, 0.615]；'helps clearly in two of six settings, namely the SayCan-style planner on LIBERO-90 (+0.075) and the Hi Robot-style planner on LIBERO-Goal (+0.138)' |
| 16 | 单障碍增益 +0.058 [0.013, 0.118]；另一场景 +0.104 [0.033, 0.176]；p = 0.03 m | §IV-E | 原文照录；'These single-obstacle runs used p=0.03 m, so the comparison across obstacle counts is not controlled' |
| 17 | 两个障碍 0.925 对 0.658；三个障碍 0.800 对 0.483 | §IV-E | 'clean success of Hard Selection and Blind Replan is 0.925 and 0.658 with two obstacles and 0.800 and 0.483 with three' |
| 18 | 240 个单元；64 个伪影单元；52 个未否决；124 个有否决里 115 对 101 | §IV-E | 'In 64 of these units a settling artifact … we leave them aside … identical outcomes in the 52 remaining units without a veto. In the 124 units with a veto, Hard Selection is clean in 115 and Blind Replan in 101.' |
| 19 | 0.621（66 回合）、0.385（174 回合）、+0.408 [0.254, 0.546] | §IV-E | 原文照录 |
| 20 | 相机框 0.742 / 0.492；仿真框参考 0.792 / 0.717；16 个区间；降 0.225 | Table V、§IV-H | 'all 16 interval lower bounds above zero'；'-0.225 [ -0.350 , -0.108 ] on CALVIN' |
| 21 | 感知每回合开头一次、中位 7.1 s | §IV-H | 'taking a median of 7.1 s on LIBERO-90' |
| 22 | 漏 54 次中的 9 次；26 个无碰撞回合误触 16 个；CALVIN 19 个全误触 | §V | 'misses 9 of 54 calibration collisions on LIBERO-90 … fires on 16 of 26 collision-free base-policy episodes there and on all 19 on CALVIN' |
| 23 | SafeLIBERO 安全成功 0.329 对 0.119，1,279 配对单元 | §IV-F | 'On 1,279 paired units … 0.329 safe success, against 0.119 for the base policy' |
| 24 | 每次决策墙钟是基策略的 1.65–2.31 倍 | §IV-G / Table IV | 相对未改动基策略的墙钟比 |
| 25 | Doob Jump 在 LIBERO-Goal 0.938；对 Blind Replan +0.117 [−0.014, 0.251] | Table I、Table II | LIBERO-90 行 'Doob Jump +0.117 [ -0.014 , 0.251]' |
| 26 | 服从 79/80、57/60、35/40；3–5 条分布内指令 | §V | 'followed in 79 of 80, 57 of 60 and 35 of 40 episodes'；'a fixed set of 3 to 5 in-distribution instructions' |
| 27 | 要求两个物体都放的任务干净成功 0.375 | §V | 原文照录 |
| 28 | 盲换“不预览”、VLM 规划器拿到编号标签与红色阴影、BayesFP 5 粒子、English et al. 未复现 | §IV-B | 原文照述 |

核对记录：以上数字在缓存全文逐个检索，全部命中（"0.05, 0.07, 0.09" 原文写作 {0.05,0.07,0.09}；"79/80" 原文写作 79 of 80；“成功”列为 Table I 的 Succ）。本席改写只有一处格式：原文 0.xxx 在标题、副题与柱端改写成百分数（0.863 → 86.3%），比值不变。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 冻结 VLA 为子任务采的动作块已带着可行性信息，无需另训模型（右上“假设”框） | §I | 'the action chunk a frozen VLA policy samples for a subtask already carries enough information to decide whether that subtask is feasible under the obstacles observed at execution time, so that no separate feasibility model is needed' |
| 2 | 五步流程：采一块 → 换算末端路径 → 对填充障碍盒算代价 → τ 判定 → 否决后同噪声另采 | §III-A – §III-C | 'the previewed chunk is executed'（不超过 τ）；其余候选'从与被否决预览相同的初始噪声'各生成一块，执行代价最低者 |
| 3 | 没有触发否决时输出与基策略完全相同 | §III-C、摘要 | 'When no veto is triggered, it outputs the same actions as the base policy.' |
| 4 | 俯视示意：每侧填充 p；点落入填充盒计代价；离盒 ≥ m 时代价为 0 | §III-B | 'The cost is zero when every predicted point stays at least m outside B_p' |
| 5 | 增益在否决之后的选择；候选大多空着时盲换本来就够安全 | §IV-E、§I | 'With a single obstacle and four free candidates, blind switching is usually safe.'；'The gain is larger when more alternatives are blocked.' |
| 6 | 主结果读仿真器障碍盒；换成相机框仍领先但 CALVIN 降 0.225 | §III-B、§IV-H | 'obstacles are axis-aligned boxes read from the simulator'；'-0.225 [ -0.350 , -0.108 ] on CALVIN' |
| 7 | 代价只查末端一点，偏保守 | §III-D、§V | 'The cost tracks one end-effector point, while collisions also involve the fingers and the wrist' |
| 8 | 全部仿真、无真机 | §V | 'All experiments are in simulation, with no physical robot trials.' |

## 读法与未用项

- 读法（海报“读法”栏）是本席阅读判断，不是作者主张：把它读成“先验证再选”的运行时开关，验证器是策略自己的动作块；与库内 sample_verify_select、external_verification_control 两张卡同题。
- 未缓存、未用：§II、Appendix A–G（基线实现细节、单障碍完整数字、SafeLIBERO 采样对照、秒级运行时间、感知流水线修订记录）；Table VII 截断未用。
- 示意图声明：§1 的流程图与俯视图按 §III 文字绘制，非原文图；本席未运行论文代码，未复现任何数字。
- 未上画报但已核对的数：§IV-F 对 BayesFP +0.076 [0.052, 0.101]、任务成功 +0.063、采四块取最便宜 0.119；§IV-H 检出 585/600（97.5%）、462/480（96.3%），CALVIN 每版漏 18/480。
