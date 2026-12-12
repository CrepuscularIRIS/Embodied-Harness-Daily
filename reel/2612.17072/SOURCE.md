# SOURCE.md — 2612.17072 OpenSauce（poster 036-1）

- 论文：From My Robot to Yours: Turning Local Experience into Transferable Robot Skills（arXiv 2612.17072v1，2026-12-10）。
- 来源文件：research/fulltext/2612.17072.txt（节选缓存，39,184 字节，2026-12-11 09:14；无 .full.txt）。缓存含摘要、§1（末尾截断）、§3（3.1–3.4，3.4 第 2 步之后截断）、§4（4.1–4.4，4.4 开头截断）、§5（开头截断）；缺 §2、§4.4 结果、§4.5（蒸馏研究）、§6、附录 B–F、Fig. 1–2 与 Table 15（逐任务结果）。
- 初筛记录：inc-l1-29 → inc-l2-40 #2612.17072（P3 / confirmed / to_l3，q3=capability，q4=fits；族 F3、F1）。本席原文核对：L2 的数字与判断与缓存一致，无 correction。
- 执行模型：glm-5.4[1m]（无图像输入）；制图日期 2026-12-12；未运行论文代码，未联系作者。
- 口径说明：
  - “组”＝原文的 task group；Table 2 每档内各组等权，Gen PnP 先把 40 次合并成组级成功率再入平均。
  - 成功率只统计“第一次成功 → 冻结”之后的独立测试回合；每任务 5 次（LIBERO 10 次）。
  - 括号里的 −33.5% 等是相对无技能条件的下降，不是绝对差。适配时间、token、成本只覆盖适配期。
  - real-to-real 的无技能基线与 sim-to-real 是同一批 NERO 结果（原文说明）。
  - 海报上的“13 组去向”按原文给的组数绘制（8 / 4 / 1 与 11 / 2），不是逐组数据——逐组数据在未缓存的 Table 15。
- 示意说明：§01 的双实验室流程、技能卡、环境 MCP 条与“N×M / N+M”都是按原文描述重绘的示意，不是论文原图（Fig. 1–2 不在缓存）。

## 数字表（逐项对原文；摘句为 research/fulltext/2612.17072.txt 中的原句，空白已归一）

| # | 海报上的数字 / 断言 | 原文位置 | 原文依据（摘句） |
|---|---|---|---|
| A1 | 适配时间减少 33.5–46.5%、token 减少 29.8–47.7%（题头小字、Table 2 括号内） | 摘要 | “skills reduce adaptation time by 33.5-46.5% and token use by 29.8-47.7%” |
| A2 | sim-to-sim 41.1% → 93.3%；sim-to-real 30.0% → 89.4%；real-to-real 30.0% → 94.4%（平均测试成功率） | 摘要 | “raise mean test success from 41.1% to 93.3% in sim-to-sim, from 30.0% to 89.4% in sim-to-real, and from 30.0% to 94.4% in real-to-real transfer” |
| A3 | “摘要称覆盖 8 个仿真平台、2 台真机本体” | 摘要 | “across eight simulation platforms and two real robot embodiments” |
| A4 | 对 VLA/WAM：跨平台 100% 对至多 61.3%；扰动下 83.3% 对至多 70.7%；适配成本 $0.88 对 $192 | 摘要 | “Compared with representative vision-language-action and world action models, OpenSauce transfers better across platforms (100% vs. at most 61.3% mean success) and generalizes better under scene perturbations (83.3% vs. at most 70.7%), without demonstrations or GPU training and at over 100x lower adaptation cost ($0.88 vs. $192)” |
| A5 | 低价开源模型：成本低 73.9%、基本保持测试成功率（边界栏） | 摘要 | “a low-cost open-weight model can adapt a distilled skill at 73.9% lower cost while largely maintaining test success” |
| A6 | 蒸馏的选择（何时停、跨任务联合、样例顺序）影响成本与迁移（边界栏：§4.5 数值不在缓存） | 摘要 | “such as when to stop, joint learning across tasks, and example order, affect cost and transfer in distillation” |
| A7 | 让任务可靠跑起来要几天到几周（导语） | §1 | “Getting a manipulation task to work reliably on a robot can take a developer days to weeks of writing code, testing it, and debugging failures” |
| A8 | 换本体、相机或场景通常要新的目标示范与 GPU 微调（导语） | §1 | “Under a new embodiment, camera, or scene, however, they typically still require new target demonstrations and GPU fine-tuning, repeated for every setup” |
| A9 | 调试中学到的东西（为何失败、依赖什么假设）根本不在示范里 | §1 | “much of what a developer learns while debugging, such as why a strategy fails and which assumptions it relies on, is never recorded in demonstrations at all” |
| A10 | 任务技能描述怎么解、何时适用、出过哪些失败怎么修，并附参考代码（导语、技能卡） | §1 | “it describes how the task is solved, when this solution applies, and which failures occurred and how they were fixed, and it includes reference code” |
| A11 | 逐对共享程序要 N×M 份，知识缠在平台接口里 | §3.2 | “this requires up to N_{\text{task}}\times N_{\text{plat}} programs, and the knowledge in each program is entangled with the interfaces of its platform” |
| A12 | 拆成任务技能与环境 MCP 只要 N+M 份 | §3.2 | “This requires only N_{\text{task}}+N_{\text{plat}} artifacts: each task skill is written once and adapted to any platform, and each environment MCP is written once and reused for any task” |
| A13 | 技能卡四栏：策略（阶段与关键决策，如怎么选抓取）、适用条件（深度观测、平行夹爪）、已知失败（症状、原因、修法）、参考代码 | §3.2 | “It conveys the task strategy, including the stages of the solution and key decisions such as how to select a grasp. It also records the conditions under which the strategy applies, such as the need for depth observations or a parallel-jaw gripper, and the failure modes observed during development, along with their symptoms, diagnosed causes, and remedies. Reference code illustrates how the strategy uses the capabilities exposed by the environment MCP and gives the agent a starting point for adaptation.” |
| A14 | 环境 MCP 不必实现 MCP 规范，Python 模块也算 | §3.2 | “it need not implement the MCP specification: any interface through which the agent and the program can operate the platform, such as a Python module, qualifies” |
| A15 | 环境 MCP 的能力与约定：取 RGB-D、读关节与夹爪、移动末端、闭合夹爪；坐标系、单位、失败行为 | §3.2 | “such as obtaining an RGB-D observation, reading joint and gripper state, moving the end effector to a pose, or closing the gripper, and documents their conventions, such as coordinate frames, units, and failure behavior” |
| A16 | 环境 MCP 的边界：相机位置与标定、可达工作空间、速度与力限制 | §3.2 | “such as camera placement and calibration, the reachable workspace, and the speed and force limits of the controller” |
| A17 | 蒸馏点默认是源任务上的第一次成功 | §3.3 | “by default the first success on the source task” |
| A18 | 第 ⑥ 步：开发者可选审阅（左页注：原文没有对它做消融） | §3.3 | “6. Review. The developer optionally reviews the skill, for example highlighting important failure cases the agent missed or correcting inaccurate summaries.” |
| A19 | 开发回路：对着源环境 MCP 写代码 → 执行 → 看日志、图像、成功信号 → 改代码 | §3.3 | “it writes code against the environment MCP \mathcal{E}_{s} , executes it in simulation or on hardware, observes the outcome through logs, images, and success signals, and revises the code” |
| A20 | 适配第 ① 步：对照适用条件，列出满足 / 不满足 / 不确定 | §3.4 | “1. Check applicability. The agent compares the applicability conditions of the skill against the capabilities and configuration described in the environment MCP, and lists the conditions that are met, unmet, or uncertain.” |
| A21 | 每次目标适配都从全新上下文开始 | §4.1 | “Each target adaptation run starts in a fresh coding-agent context.” |
| A22 | 适配模型：Codex，gpt-6.1-sol，high 推理强度 | §4.1 | “Unless otherwise specified, we use Codex with gpt-6.1-sol at high reasoning effort.” |
| A23 | agent 不得翻看此前的任务、历史日志或现成代码；实验者发任务、答问、监督、在真机上判成败，适配期间不改代码 | §4.1 | “The agent is not allowed to consult earlier tasks, historical run logs, or existing task code on the target machine. The experimenter issues the task request, responds when the agent asks for input, supervises physical execution, and judges task outcomes on the real robot. During target adaptation, the experimenter does not edit the code.” |
| A24 | 无技能条件：同一个 coding agent 从零开发 | §4.1 | “In the without-skill condition, the same coding agent develops the target program from scratch, as a robot-use agent without transferred experience would” |
| A25 | 两条件同一目标环境 MCP、任务描述、适配预算；仿真批次内同一开发种子与初始状态 | §4.1 | “It receives the same target environment MCP, task description, and adaptation budget as in the with-skill condition. Within each simulation batch, the two conditions also use the same development seeds and initial states.” |
| A26 | 两条件都在第一次成功完成整个目标任务时停止 | §4.1 | “In both conditions, target adaptation stops the first time the program successfully completes the full target task.” |
| A27 | 第一次成功即冻结代码与配置；成功率只算之后的独立测试回合 | §4.1 | “At this first success, we freeze the target code and configuration. We then evaluate the frozen program on independent test trials. Only these test trials contribute to the reported success rate.” |
| A28 | 测试：RoboSuite、RLBench、NERO 每任务 5 次，LIBERO 10 次；Gen PnP 8 个物体 × 5 次 = 40 次；两条件同一测试种子与初始状态 | §4.1 | “we evaluate each task on five independent test trials in RoboSuite, RLBench, and NERO, and on ten in LIBERO. For general pick-and-place ( Gen PnP ) on NERO, we run five trials for each of eight objects, giving 40 trials per condition. Within each simulation batch, both conditions use the same test seeds and initial states.” |
| A29 | agent 至多在 rollout 前调用一次，之后由冻结程序跑完 | §4.1（附录 D 不在缓存） | “The coding agent may be called at most once before rollout to set episode-specific parameters from the initial observation, and the frozen program runs the entire rollout without agent intervention” |
| A30 | Table 2 全表：sim-to-sim（9 组）831 / 3.50 / 0.80 / 41.1% → 553（−33.5%）/ 1.83（−47.7%）/ 0.44 / 93.3%；sim-to-real（4 组）1217 / 6.34 / 1.25 / 30.0% → 651（−46.5%）/ 3.57（−44%）/ 0.73 / 89.4%；real-to-real（4 组）1217 / 6.34 / 1.25 / 30.0% → 672（−45%）/ 4.45（−30%）/ 0.94 / 94.4% | §4.2 Table 2 | “Sim-to-sim (9) w/o skill 831 3.50 0.80 41.1 OpenSauce 553 ( - 33.5%) 1.83 ( - 47.7%) 0.44 93.3 Sim-to-real (4) w/o skill 1217 6.34 1.25 30.0 OpenSauce 651 ( - 46.5%) 3.57 ( - 44%) 0.73 89.4 Real-to-real (4) w/o skill 1217 6.34 1.25 30.0 OpenSauce 672 ( - 45%) 4.45 ( - 30%) 0.94 94.4” |
| A31 | sim-to-sim：适配时间 −33.5%、token −47.7%、成本 −45.2% | §4.2 | “reduced mean adaptation time by 33.5%, token consumption by 47.7%, and monetary cost by 45.2%” |
| A32 | sim-to-real：适配时间 −46.5%、token −44%、成本 −42% | §4.2 | “Mean adaptation time fell by 46.5%, token consumption by 44%, and cost by 42%” |
| A33 | real-to-real：适配时间 −45%、token −30%、成本 −25% | §4.2 | “mean success on NERO rose from 30.0% to 94.4%, while adaptation time fell by 45%, token consumption by 30%, and cost by 25%” |
| A34 | 带技能每组平均 1 次用户交互；无技能 2–3.875 次 | §4.2 | “Each group averaged one user interaction with a skill. Without a skill, the group means ranged from 2 to 3.875 interactions.” |
| A35 | 13 组（sim-to-sim + sim-to-real）：无技能 8 组不到一半测试回合成功、12 组至多 60%；带技能 11 组达到 80% 以上 | §4.2 | “Across the 13 sim-to-sim and sim-to-real task groups, the no-skill baseline succeeded in fewer than half of the test trials in eight groups and in at most 60% of trials in 12 groups. With a skill, test success reached at least 80% in 11 of the 13 groups.” |
| A36 | PushButtons 1/5 对 5/5；load_mug_and_close_microwave 1/10 对 10/10；“第一次成功说明不了程序能不能一直用” | §4.2 | “On PushButtons, for example, both conditions reached a first success, but the program developed from scratch then succeeded in only one of five test trials, whereas the program adapted with a skill succeeded in all five. On load_mug_and_close_microwave , the corresponding test results were 1/10 and 10/10. A first success alone therefore says little about whether a program will keep working.” |
| A37 | 从零开发的程序都成功过一次，13 组里 8 组之后过半测试回合失败（题头第 4 枚标签） | §4.2 TAKEAWAY 1 | “Every program developed from scratch had completed its task once, yet in 8 of 13 task groups it then failed more than half of the test trials. With a skill, test success reached at least 80% in 11 of the 13 groups” |
| A38 | 带走的是任务逻辑，不是轨迹 | §4.2 TAKEAWAY 2 | “What transfers is task logic, not trajectories.” |
| A39 | Gen PnP 八个目标物体都没在源仿真里出现 | §4.2 | “In sim-to-real Gen PnP, none of the eight target objects appeared in the source simulation.” |
| A40 | Gen PnP 24/40 → 39/40（60% → 97.5%）；适配时间 −27%、token −53%；成功回合平均执行时间 130 s → 58 s | §4.2 | “Across the 40 trials per condition, success rose from 24/40 (60%) to 39/40 (97.5%). Mean adaptation time fell by 27% and token consumption by 53%. Mean execution time fell from 130 s to 58 s.” |
| A41 | 另三组 push-then-grasp、Pour water、Push T：无技能各 1/5；带技能 5/5、5/5、3/5 | §4.2 | “The other three sim-to-real groups were push-then-grasp (listed as Non-prehensile in Table 15 ), Pour water, and Push T. The baseline succeeded in one of five trials in each group. With a skill, the programs succeeded in 5/5, 5/5, and 3/5 trials, respectively.” |
| A42 | 只有 Push T 的成功回合执行时间更短（613 s → 76 s） | §4.2 | “Among them, only Push T also showed shorter execution time on successful trials, from 613 s to 76 s.” |
| A43 | 两个真机设定都以 NERO 为目标，共用同一批 4 组无技能基线 | §4.2 | “Both real-robot settings used NERO as the target and report identical no-skill baseline results for each of the four task groups” |
| A44 | Table 3a 全表（RoboDojo → RoboSuite 三任务）：π0.5 3,000 / 336.2 / 191.61 / 32.0 / 98.0 / 54.0 / 61.3；+RoboDojo 3,000 / 336.4 / 191.77 / 38.0 / 96.0 / 30.0 / 54.7；FastWAM 3,000 / 405.7 / 229.91 / 27.0 / 90.0 / 43.0 / 53.3；+RoboDojo 3,000 / 400.1 / 226.72 / 29.0 / 92.0 / 40.0 / 53.7；OpenSauce 0 / 0 / 0.88 / 100.0 / 100.0 / 100.0 / 100.0 | §4.3 Table 3a | “\pi_{0.5} 3,000 336.2 191.61 32.0 98.0 54.0 61.3 + RoboDojo 3,000 336.4 191.77 38.0 96.0 30.0 54.7 FastWAM 3,000 405.7 229.91 27.0 90.0 43.0 53.3 + RoboDojo 3,000 400.1 226.72 29.0 92.0 40.0 53.7 OpenSauce 0 0 0.88 100.0 100.0 100.0 100.0” |
| A45 | π0.5：3,000 条示范、336 GPU 时（$192）、均值 61.3% | §4.3 | “The strongest learning-based baseline, \pi_{0.5} trained from its base checkpoint, reaches 61.3% mean success after 3,000 demonstrations and 336 GPU-hours ($192).” |
| A46 | 先在 RoboDojo 源任务上训练再微调：π0.5 −6.7 个百分点、FastWAM +0.3 | §4.3 | “It changes mean success by -6.7 percentage points for \pi_{0.5} and +0.3 for FastWAM, while target fine-tuning uses about as much compute as training from the base checkpoint.” |
| A47 | 同一批源任务蒸馏的技能 100%、无示范、API 成本 $0.88，对最优学习型策略 61.3% / $192 | §4.3 TAKEAWAY 3 | “Skills distilled from the same tasks reached 100% without demonstrations, at an API cost of $0.88 compared with $192 of compute for the best learned policy (61.3%).” |
| A48 | Table 3b（LIBERO → LIBERO-Plus）：π0.5 58.8 / 74.8 / 78.4 / 70.7；FastWAM 46.6 / 70.0 / 64.8 / 60.5；OpenSauce 85.0 / 80.0 / 85.0 / 83.3 | §4.3 Table 3b | “\pi_{0.5} 58.8 74.8 78.4 70.7 FastWAM 46.6 70.0 64.8 60.5 OpenSauce 85.0 80.0 85.0 83.3” |
| A49 | 扰动下均值 83.3%，对 π0.5 70.7%、FastWAM 60.5%，三个任务都最好 | §4.3 | “OpenSauce reaches 83.3% mean success, compared with 70.7% for \pi_{0.5} and 60.5% for FastWAM, and does best on all three tasks.” |
| A50 | 学习型策略每任务约 30 条 LIBERO 示范；OpenSauce 在同样的 LIBERO 任务上蒸馏；都直接拿到 LIBERO-Plus 上测 | §4.3 | “The learning-based policies are trained on about 30 LIBERO demonstrations per task, and OpenSauce distills its skills on the same LIBERO tasks. All methods are then tested directly on LIBERO-Plus” |
| A51 | LIBERO-Plus 扰动：相机视角、机器人初始状态、语言指令、光照、背景纹理、传感器噪声、物体布局 | §4.3 | “LIBERO-Plus perturbs the camera viewpoint, robot initial state, language instruction, lighting, background texture, sensor noise, and object layout.” |
| A52 | RoboSuite 上每个学习型策略每任务 1,000 条官方示范、训到收敛 | §4.3 | “Each learning-based policy is trained with 1,000 official demonstrations per target task.” |
| A53 | 主迁移实验用 5 个仿真基准环境（RoboDojo、RoboSuite、RLBench、RoboCasa、LIBERO） | §4.1 | “The main transfer experiments use five simulation benchmark environments: RoboDojo” |
| A54 | sim-to-real：RoboDojo 蒸馏 → AgileX NERO；real-to-real：ARX LIFT3 蒸馏 → 同一 NERO | §4.1 | “For sim-to-real transfer, we adapt skills distilled in RoboDojo to an AgileX NERO setup. For real-to-real transfer, we adapt skills distilled on an ARX LIFT3 mobile dual-arm platform to the same NERO setup.” |
| A55 | §4.4：DeepSeek V4.1 Flash 适配同一批冻结技能，11 个任务（缓存到此截断，结果不在） | §4.4 | “We test whether DeepSeek V4.1 Flash, a lower-cost open-weight model, can adapt the same frozen skills as GPT-6.1-sol. We compare the two models at high reasoning effort on 11 tasks across RoboSuite, RLBench, LIBER” |
| A56 | 真机上由实验者判断是否达成任务目标（原文未写是否盲评） | §4.1 | “On real hardware, the experimenter judges whether the program has achieved the task goal.” |
| A57 | 作者不主张每个组成部分都必要、也不主张这个格式最优 | §3.2 | “we do not claim that each component is necessary or that this format is optimal, and how best to organize robot skills is left open” |
| A59 | 成功的迭代说明哪些策略管用；失败的暴露策略依赖的假设；修订记录怎么诊断与修复 | §3.3 | “Successful iterations show which strategies worked in the observed attempts; failed iterations can reveal the assumptions these strategies depend on and the ways in which they break; and the revisions between them record how failures are diagnosed and addressed.” |
| A60 | 技能用任务层面的量表达（物体相对的抓取位姿、接近方向），不写关节配置或像素坐标；接口调用交给环境 MCP | §3.3 | “express the strategy in terms of task-level quantities, such as object-relative grasp poses and grasp approach directions, rather than platform-specific ones, such as joint configurations or pixel coordinates, and to refer interface calls to the environment MCP rather than hard-coding them” |
| A61 | 接收方 agent 经目标平台的环境 MCP 适配技能，产出一个程序，不采示范、不训模型 | §1 | “it adapts the skill to its own platform through that platform’s environment MCP, producing a program that runs there without collecting demonstrations or training a model.” |
| A62 | 解决任务的人最清楚怎么解，拥有平台的人最清楚接口与配置 | §3.2 | “the developer who solved a task is best placed to describe how it was solved, while the developer who owns a platform is best placed to describe its interfaces and configuration” |
| A63 | 技能可用文字、代码或两者混写 | §3.2 | “This information can be expressed in prose, in code, or across both” |
| A64 | 有技能条件拿到：冻结的技能、目标环境 MCP、任务描述 | §4.1 | “In the with-skill condition, the agent receives the frozen skill, the target environment MCP, and the task description.” |
| A65 | 每个目标平台上，两条件可用的资源相同 | §4.1 | “On each target platform, the with-skill and without-skill conditions have access to the same resources.” |
| A66 | 这些知识多数不出现在最终代码里 | §3.3 | “Much of this knowledge never appears in the final code, which records only the solution and not the path that led to it.” |
| A67 | 每次用这份技能的目标运行都从同一冻结包出发 | §4.1 | “Each target run that uses this skill starts from the same frozen package.” |
| A68 | 蒸馏 ① 收集开发会话（代码版本、日志、成功信号、开发者笔记） | §3.3 | “1. Collect experience. The agent gathers its development session, including the code versions it produced, the execution logs and success signals of each attempt, and any notes from the developer.” |
| A69 | 蒸馏 ④ 写出适用条件（含只靠失败才发现的假设） | §3.3 | “4. Derive applicability conditions. The agent lists the capabilities, observations, and assumptions the strategy depends on, including those it only discovered through failures.” |
| A70 | 蒸馏 ⑤ 抽象参考代码（去掉源平台特有的常量与调用） | §3.3 | “5. Abstract the reference code. The agent rewrites the final code against environment MCP capabilities, removing constants and calls specific to the source platform.” |
| A71 | 蒸馏 ③ 提取失败模式（失败、可能原因、修法结果） | §3.3 | “3. Extract failure modes. From failed attempts and the revisions that followed them, the agent identifies observed failures, their likely causes, and the outcomes of attempted fixes.” |
| A72 | 蒸馏 ② 提取策略（阶段与关键决策，独立于源平台接口） | §3.3 | “2. Extract the strategy. From the final working solution, the agent identifies the stages of the task and the key decisions, and describes them independently of the source platform’s interfaces.” |
| A74 | 适配出的程序由 agent 在目标平台上按执行反馈迭代得到（右页第 ③ 步的依据；§3.4 第 3 步正文在缓存中截断） | §3.1 | “by iterating with execution feedback on \mathcal{P}_{t}” |
| A76 | 多数任务执行时不需要再问 coding agent | §1 | “For most tasks, this program does not need to query the coding agent during execution, so it runs much faster than robot-use agents that consult the model at every step” |
| A78 | 适配 ② 规划适配：逐阶段决定直接复用还是改写 | §3.4 | “2. Plan the adaptation. For each stage of the strategy, the agent decides whether to reuse it directly, adapt it to the capabilities and observatio” |
| A79 | 默认：源侧开发在第一个满足成功判据的回合停下 | §4.1 | “By default, source-side development stops at the first episode that satisfies the source task’s success criterion.” |
| A80 | 适配时间＝从发出任务请求到第一次成功完成整个目标任务 | §4.1 | “Adaptation time (s) is the wall-clock time from dispatch of the task request to the first successful completion of the full target task.” |
| A81 | 适配时间、token、成本都只算目标侧适配期 | §4.1 | “Adaptation time, token consumption, and monetary cost cover the target adaptation period.” |
| A82 | 真机上两条件用同一套底层硬件接口、感知服务、配置与标定 | §4.1 | “On real hardware, both conditions use the same low-level hardware interfaces, perception services, configuration, and calibration.” |
| A84 | 布局变化下 π0.5 在 Moka Pots 掉到 12.0%；视角变化下 FastWAM 每个任务低于 6% | §4.3 | “falls to 12.0% on Moka Pots under layout changes, and FastWAM falls below 6% on every task under viewpoint changes” |
| A85 | 作者的解释（未单独检验）：学到的权重把任务与训练时的观测、动力学缠在一起 | §4.3 | “One possible explanation is that learned weights entangle the task with the observations and dynamics seen during training, so a new platform or a perturbed scene requires much of the policy to be relearned. An explicit skill instead keeps task rules that remain valid across simulators and scene changes, while the adapted program perceives the current scene at run time.” |

## 读法栏里的跨篇引用

- “与在库 2612.07080 的‘单次得分不是证据’同一方向”：引自本仓库 reel/README.md 成品表对 2612.07080 的描述（“先证‘单次得分不是证据’”），不是本篇原文的内容。

## 本席收窄或加注的地方

- 题头“摘要称覆盖 8 个仿真平台、2 台真机本体”：按摘要原话并标“摘要称”；§4.1 写的是主迁移实验用 5 个仿真基准环境，其余平台在未缓存的 §4.5。
- “真机成功由实验者现场判定，原文未写是否盲评”：原文只写 experimenter judges task outcomes；L2 记录的“非盲”是 L2 的读法，海报不采用。

- 对 VLA / WAM 的 100% 对 61.3%：海报在边界栏注明信息与预算不匹配（对方每任务 1,000 条示范，己方每任务 5 次测试）。

## 接手核对与订正（接手席；上文“本席”指前席）

前席上下文耗尽中断，留下成品（09:11 渲染）与本文件，没有 QA.md。接手席（执行模型 glm-5.4[1m]，无图像输入）把数字表 80 行的摘句逐条回缓存检索全部命中，成品上的数字与 Table 2、Table 3a/3b、§4.1–§4.3 逐格复核未动；通读导出文本回查原文时改正 2 处措辞，程序化实检首检后再改 3 处配色，均已回填生成脚本并重渲染：

1. 右页“同一套能力，由目标平台的开发者写一次、所有任务复用”→“同样列出这台平台的能力与边界，由目标平台的开发者写一次、所有任务复用”。原文两侧列的是各自平台的能力与假设（A69 列策略依赖的能力、观测与假设；A78 按目标平台的能力与观测改写），不是“同一套”；做法由解决任务的人写、接口与配置由平台拥有者写（A62）。
2. 左页“位姿由程序现场感知”→“场景由程序现场感知”。原文（A85）是 the adapted program perceives the current scene at run time，没有“位姿”一词。
3. 配色（实检项，不改文字）：13 组去向图里 4 个浅红格（#d98a7a）上的数字由白色改为墨色——白字在浅红上实测对比度 2.67，改后 6.37；右页源、目标环境 MCP 两条的第二行由浅灰紫 #6d6880 改为正文色——在靛底 #e6e5f4 上 4.28、在橙底 #f9e1d4 上 4.25，改后 8.46 与 8.40（阈值 4.5）。

接手时成品没有低对比度以外的几何问题；重渲染后的全套读数见 QA.md。
