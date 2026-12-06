# SOURCE — 2612.02981 ANCHOR：先核对、再放行——状态、接地与派发移进运行时（poster 030-1）

- 论文：ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation（arXiv 2612.02981v1，2026-12-02）
- 全文：research/fulltext/2612.02981.txt（html 节选缓存，29,113 字符：摘要、§I（贡献列表末尾截断）、§III-A/B/C 与 §III-D 前半、§IV-A–E 含 Table I–V 表体、§V；§II、§III-D 后半与 §III-E（全身 IK、门控与巡行核对的实现细节）、Fig. 1–4 图体、附录不在缓存）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-27.jsonl（main/observe_act_interface + main/external_verification_control + main/harness_effect_evaluation；F1 / F2；capability；q4 fits；P3 / confirmed / to_l3；supersedes inc-l1-23#2612.02981）。
- 核对：glm-5.4[1m]（2026-12-06）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table II / III / IV / V 逐格核对。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 多数 agent 框架让基础模型直接控制执行环：文本 transcript 当任务记忆、自评视觉接地、工具调用直接派给执行器 | §I 第 2 段 | 'its growing text transcript serves as task memory, its internal self-assessment validates visual grounding, and its parsed tool calls dispatch directly to actuators' |
| 2 | 后果：长程执行里的状态漂移、空间打转、未筛选的视觉接地；动作难撤回，未筛选的目标预测可能造成碰撞或任务提前走错 | §I 第 2 段 | 'leaving long-horizon execution vulnerable to state drift, spatial looping, and unscreened visual groundings'；'Robot actions can be hard to reverse … unscreened target predictions risk collision or task-ending misrouting' |
| 3 | 匹配骨干基线 AgenticNav + Qwen3.8-27B 缺预执行视觉门控与程序化空间记忆 | §IV-A | 'AgenticNav paired with Qwen3.8-27B provides a controlled, matched-backbone tool-calling baseline that lacks pre-execution visual gating and programmatic spatial memory' |
| 4 | R1 有界语义权限：规划器只发离散符号，坐标、路径、抓姿全交给适配器 | §III-A | 'The planner π outputs only discrete symbols in A parameterized by natural-language phrases or memory identifiers, delegating all metric coordinates, path planning, and 6-DoF grasp poses to K' |
| 5 | R2 状态外置：清单、到访地点、已看视角弧、3D 物体状态放在 harness，只随核实过的报告更新 | §III-A | 'Subgoal checklists, execution logs, visited places, inspected viewing arcs, and 3D object states reside in s_t∈S and update solely via δ from verified sensor and controller reports' |
| 6 | R3 风险不对称预执行门控：不可逆的底盘 / 臂运动须先放行或修正，门口过冲类错误阈值更严 | §III-A | 'Irreversible base or arm motions execute only after V approves or refines their grounded geometry, applying stricter veto thresholds to high-penalty errors such as doorway overshoots' |
| 7 | R4 回退与可替换：VLM 输出格式错时门控放行；定位退化时暂停记忆更新；VLM 与适配器可互换 | §III-A | 'Verification gates fail open upon malformed VLM outputs, spatial memories suspend updates if localization degrades, and any VLM π or adapter κ_a can be interchanged without modifying A' |
| 8 | 每步：c_t = ρ(o_t, s_t, f_t)，a_t = π(c_t)；v_t = V(a_t) ∈ {exec, corr, rej}；y_t = κ(a_t)；s_{t+1} = δ(s_t, a_t, y_t, o_t) | §III-A Eq. 1–3 | 'y_t denotes a structured adapter outcome (arrived, failed, or refused), δ is a deterministic state-transition rule' |
| 9 | 回路图：a_t ∉ A 记 schema error 重来；rej 把理由 f_{t+1} = r_t 回给规划器；corr 把 a_t 换成 â_t；执行后 f_{t+1} = y_t ∪ Audit | §III-A Algorithm 1 | 'if a_t∉A: f_{t+1}←schema error; continue'；'if v_t=rej(r_t) then f_{t+1}←r_t'；'if v_t=corr(â_t): a_t←â_t'；'f_{t+1}←y_t∪Audit(a_t) {post-motion analyzers}' |
| 10 | 十二个原语：MOLMO_POINT、MAP、MOVE_NEAR、TURN_L/R、MOVE_BACK、CLIMB_STAIRS、PICK、PLACE、GOTO_VIEW、AI_SEARCH、GOAL_SOLVER、CODE | §III-B Table I | 表体逐行一致；MOVE_NEAR 0.45 m standoff、MOVE_BACK d ≤ 1.0 m |
| 11 | 适配器：像素 → 深度 → 地图坐标 → 最近自由格；SAM 3 → GraspGen-X + 全身 IK | §III-B Eq. 4–5、Table I | 'returning a structured refusal if D_p(u,v) is empty'；'after snapping them to the nearest free costmap cell (refusing the goal if none exists)'；PICK 'SAM 3 mask → depth → GraspGen-X mask, WB-IK feasibility' |
| 12 | 目标谓词只在确认的放置之后标记完成、被后续抓取扰动时重开，不读仿真器真值 | §III-C | 'Goal predicates are marked complete only after confirmed PLACE execution and automatically reopen if a subsequent PICK disturbs the placed object, avoiding any access to simulator ground truth' |
| 13 | 巡行核对：只查 Nav2 到达会漏掉进错门 | §IV-D | 'confirming that Nav2 arrival checks alone fail to catch entries into adjacent wrong doorways' |
| 14 | R2R-CE val-unseen 100 集（Open-Nav [32] 与 AgenticNav [15] 设定的划分）；SR = 停在目标 3.0 m 内 | §IV-A / §IV-B | 'the standard 100-episode val-unseen split established by Open-Nav [32] and AgenticNav [15]'；'Success Rate (SR, stopping within 3.0 m of the goal)' |
| 15 | Table II 节选：LightNav-0 * 67 / 62.71 / 72 / 66.80 / 4.03；AwareVLN * 63 / 56.34 / 79 / 65.11 / 4.37；AgenticNav（GPT-5.5）55 / 48.41 / 65 / 63.41 / 5.19；（Gemini-2.5-Pro）58 / 42.91 / 76 / 63.49 / 5.00；（Qwen3.8-27B）48 / 33.57 / 72 / 61.58 / 5.65；ANCHOR †（Qwen3.8-27B）63 / 43.80 / 72 / 56.40 / 4.33 | Table II | 表体逐格一致；注：'*: Reproduced in [15] under matched backbones. ‡: Uses cross-episode experience retrieval. †: Uses MolmoPoint-8B [31] for 2D pointing.' |
| 16 | OSR 同为 72：ANCHOR 72 条里 63 条停进目标区（87.5%），AgenticNav 只有 48 条（66.7%）——未筛选的门口过冲与过早停止 | §IV-B | 'ANCHOR successfully terminates inside the goal zone on 63 of those 72 passages (87.5%), whereas AgenticNav converts only 48 of 72 (66.7%) due to unscreened doorway overshoots and premature stops' |
| 17 | 代价：nDTW 56.40 低于 61.58；含点否决的 30 条回合均值 43.1，其余 70 条 62.1；触发空间循环警告的 8 条 25.5；两者都不涉及的 68 条 63.3 | §IV-B | 'the 30 episodes involving at least one pre-motion point veto average 43.1 nDTW compared with 62.1 across the remaining 70 episodes, while the 8 episodes triggering spatial loop warnings average 25.5 nDTW. Across the 68 episodes requiring neither intervention, ANCHOR achieves a mean nDTW of 63.3' |
| 18 | Table V：全量 63 / 43.80；去点核对 39 / 29.96；去到访记忆 32 / 24.10；去巡行核对 28 / 20.40；去 MOVE_BACK 39 / 29.60；去地图分析 38 / 29.80；每格都保留 MolmoPoint | Table V、§IV-B / §IV-D | 'Every ablated configuration in Table V retains MolmoPoint, yet disabling any single harness verification or memory mechanism reduces SR to between 28.0% and 39.0%' |
| 19 | 归因：到访记忆 → 重复的走廊来回与冗余扫描；点核对、MOVE_BACK、地图分析三项合并报告为 38–39，作者未单独归因 | §IV-D | 'Disabling spatial visit memory lowers SR to 32.0% due to repetitive hallway oscillation and redundant scans, whereas removing pre-motion point verification, the MOVE_BACK recovery primitive, or zoomed map analysis reduces SR to 38.0%–39.0%' |
| 20 | Table IV：换 Gemma 4-26B-A4B 零改动，OSR 72 → 40、SR 63 → 24；可达性仍受无状态规划器的指令遵循能力限制 | Table IV、§IV-D | 'requires zero changes to harness code or prompts, yet lowers OSR from 72.0% to 40.0% and SR from 63.0% to 24.0%. Thus … overall task reachability remains bounded by the instruction-following capacity of the stateless planner' |
| 21 | OmniGibson：五项 R1Pro 适配任务，每任务 5 个随机初始配置、未见住宅；q-score = 回合结束时满足的 BDDL 目标谓词比例；ANCHOR 用 Claude Opus 5.5 | §IV-A / §IV-C | 'Each task is evaluated across five randomized initial robot and object configurations in unseen homes'；'Claude Opus 5.5 in OmniGibson'；'the fraction of BDDL goal predicates satisfied upon episode termination' |
| 22 | Table III：RLC → ANCHOR：捡垃圾 0.600 → 0.867、搬木板 0.200 → 0.533、拾玩具 0.250 → 0.850、整理卧室 0.132 → 0.465、装礼篮 0.150 → 0.650；均值 26.6 → 67.3；RLC 为 2025 BEHAVIOR Challenge 冠军（π0.5 底座、演示训练），在同一批实例上评测；* 为作者适配的自定义 BDDL | Table III、§IV-A / §IV-C | 'the official checkpoint of RLC, the demonstration-trained 2025 BEHAVIOR Challenge winning policy built upon π0.5, across the exact same embodiment-adapted BDDL specifications, house instances, and random seeds executed by ANCHOR'；'RLC is evaluated on identical instances'；'Custom R1Pro-compatible BDDL tasks with modified placements in task 15 and taller objects, smaller bed, and reduced clutter in tasks 53–55' |
| 23 | 多房间搬运最弱：整理卧室 0.465、搬木板 0.533（打滑与过门间隙） | §IV-C | 'remain the most challenging regimes for both systems, as repeated pick-carry-place cycles compound slip and doorway clearance errors' |
| 24 | 边界：依赖预先建好的米制占据地图与一次性房间标注；VLM 推理多秒；门控是经验语义过滤器而非控制论安全证书、规划器与验证器同族时有相关盲区；门控对导航是语义的、对操作主要是几何的；有界搜索打不开关着的柜门 / 抽屉 | §IV-E | 'VLM-based verification gates act as empirical semantic filters rather than formal control-theoretic safety certificates, leaving room for correlated blind spots when planner and verifier share model families'；'pre-execution gating is currently semantic for navigation but primarily geometric for manipulation as bounded search cannot yet open closed articulated cabinets or drawers' |
| 25 | 无真机（真机部署列为后续工作）；全部单次运行无方差或区间 | §V；§IV 全节 | 'Future work will … deploy ANCHOR on physical bimanual mobile hardware'；§IV 未报告任何重复运行或区间 |
| 26 | 读法（我们）：按两组独立二项粗算（p≈0.55、n=100）单组 SE≈5 点、差值 SE≈7 点 | — | 我们按 √(p(1−p)/n) 计算，论文未做此检验；同集配对会更紧，但无逐集结果 |

## 自绘与示意

- §2 "一步决策在运行时里怎么走"：按 Algorithm 1 与 §III-A Eq. 1–3 重绘的示意；信号机三灯对应 v_t 的三种取值；盒内文字为原文的中文转述。原语行取自 Table I 的动作名。
- §3 百格图：示意，每格一条回合、按结局排序；绿 = SR、琥珀 = OSR − SR（AgenticNav 72 − 48 = 24，ANCHOR 72 − 63 = 9，我们按定义相减）、灰 = 未到达。两图各 100 格对应 val-unseen 100 集。
- §2 Table V 条图：SR 等比（0–70 → 0–380px）；SPL 为条右文字。
- §4 Table III 双条图：q-score 等比（0–1 → 0–340px）。
- 页头四枚灯牌：48 → 63（Table II）、72 = 72 与 66.7% → 87.5%（§IV-B）、28–39（Table V）、26.6 → 67.3（Table III）。

## 展示缩窄与核对小注

- **基线出处**：Table II 的 AgenticNav 各行无 * 号（* 在其余零样本基线上，表示由 [15] 在匹配骨干下复现），表注未标"本文复现"；正文只说在 [15] 的统一协议下比较。画报写"该行引 [15]、无「本文复现」标记；本文未声明重跑，交互预算是否一致未说明"。L2 的 K803 paper_evidence 写"AgenticNav 数字标为「Reproduced in [15] under matched backbones」"，星号归属与表体不符（028、029 已记小注）；实质（非本文重跑）不变，不改记录。
- +15 点 SR 是对 [15] 报告的 AgenticNav + Qwen3.8-27B 数字而言；本文的监督学习对照 AwareVLN * 也是复现数字。
- OmniGibson 对照是演示训练的策略（RLC）对零样本 VLM agent（ANCHOR，Claude Opus 5.5）的跨类对照，且五项任务为作者适配（任务 15、53–55 改放置 / 尺寸 / 床高 / 杂乱度）；画报边界栏写明，不写成"超过 BEHAVIOR 榜单"。
- 巡行核对的实现（由什么信号判定）在未缓存的 §III-E，画报只写 §IV-D 的结论（Nav2 到达检查不够）。
- 收录：A 类仿真（Habitat-sim R2R-CE、OmniGibson）零样本 harness，无真机。未运行代码、未复现。
