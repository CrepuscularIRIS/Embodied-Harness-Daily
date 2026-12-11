# Selection 035 — Embodied 滚动选题（2026-12-11）

- 执行模型：glm-5.4[1m]（论文雷达日班单席 Subagent；无图像输入）。**前席运行中断无回执，本席接手收尾**：前席留下两张成品（035-1、035-2，均未 git add）与第三张的一份未渲染草稿；selection / README / commit 都没做。接手核对结论见下节。
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：11 篇 P3 / confirmed / to_l3（班首实点与简报一致：批文件 mtime 12-10 09:25–09:29（inc-l2-38 的 CaP-Safe / RoboLive / RoboExam、inc-l2-37 的 DaP，4 篇）、12-09（inc-l2-35 的 CoEvoDAgger）、12-08（inc-l2-33 的 LoopVLN、inc-l2-34 的 e2RUA）、12-07（inc-l2-31 的 Genie / AgentHOI、inc-l2-24-rev2-40568）、12-04（inc-l2-30，05553），均在 7 天内；git 已跟踪的 reel/<pid>/ 均不存在；11 篇均无 .full.txt，节选缓存 mtime 12-01 09:16 – 12-10 08:44；本班期间批文件无新写入）。**本期以 12-10 新进 4 篇为主**（本席首读）；其余 7 篇重选须有新理由，逐篇重核后均无。
- 池外变化：2612.05553 World as Interface 今日班后滑出 7 天窗口成为老积压（滑出后不自动 park，等 v2）；老积压本席按“滚动 run 批文件 mtime ≥7 天、to_l3 / confirmed、未发布”实点 60 篇（含 4 个 QA-fail 遗留目录对应的 4 篇，与 034 实点一致；05553 滑出后 61），默认不纳入。今日巡检（09:28）新写入 inc-l1-29 的 11 篇 to_l2 尚未做 L2，不在本期池。
- 结果：**入选 3 / 发布 3 / fail 0 / corrections 0**。三张程序化实检 + pending_visual_qa：035-1 首检一项不过（页脚上方空带 161 css px），前席重做 1 次后通过，本席核对后成品未动；035-2 前席记“首次渲染即通过”，本席核对发现 QA 记录与成品不自洽，判 fail 一次，重做 1 次后通过；035-3 由本席接手草稿做完，首检通过、重做 0 次。成品表行 96 → **99**；目录实点（不含 4 个 QA-fail 遗留目录）96 → **99**，两处一致；头部同步。

## 接手核对（前席已完成部分）

- 前席留下：`reel/2612.14378/`、`reel/2612.15093/` 各有 poster.html / pdf / png、SOURCE.md、QA.md，两份 QA.md 结论行都是“程序化实检通过、pending_visual_qa”；第三张只有 /tmp/s035reel/make3.py 一份 09:45 的生成脚本草稿（CaP-Safe，从未渲染、没有 SOURCE.md 与 QA.md）。
- **独立复跑**：把两个成品目录复制到 /tmp（REEL_DIR 指向副本，仓库文件不动），用前席同一套工具整套重跑（google-chrome 156.0.8078.79）。14378 的读数与其 QA.md 的 r1c 逐项一致；15093 的读数与其终检日志 scratch/r2a.txt 逐项一致。由同一份 HTML 重渲染出的 PNG 与 PDF，和仓库里的成品逐字节相同。
- **2612.14378（035-1）——该发，成品未动**：SOURCE.md 数字表 44 行逐行回缓存定位（缓存里 π、集合记号、56{,}904 是 LaTeX 写法，属写法差异，不算错）；成品上的数字、谁对谁、哪一档逐条对原文无误，标题照缓存首行与 research/corpus.jsonl 未缩写。QA.md 的 r1a → r1b → r1c 迭代记录与 scratch/ 下三份日志的时间、读数一致，重做计数 1 次属实。本席只改 SOURCE.md 一处：子卡引文 K106 的出处原写 research/patterns/sub/K106.md，该路径不存在，实际在仓库根 patterns/sub/K106.md:17（成品上只写“（K106）”，无误）。
- **2612.15093（035-2）——事实无错，但 QA 记录与成品不自洽，重做后该发**：Table 2 的 7 个预算列 × 6 行与中位成功 / 空闲两列、Table 6 的 5 任务 × 3 方法逐格对原文无误。问题在记录：(1) 前席“渲染前的修正”第 1–3 条没有落到成品（修正只做进了预检副本 probe2.html，没回填生成脚本 make2.py）——预算表整数格印成 59 / 58 / 76 / 78 / 69 / 83（原文 Table 2 是一位小数），读法栏仍是前席自记为“未核对卡片原文的概括”的那句，边界栏“白盒访问”未标本席判断；(2) 前席首检表第 7 项记 segText 0，其终检日志与本席复跑都是 segText 1（显影盘“δ”标签的字形盒压到箭头线段，离墨迹最近约 0.6 css px）。本席判 fail 一次 → 一轮修改 4 处（一位小数、读法栏、边界栏、δ 标签移位）→ r2b 全 0，版面块位置不变。详见该篇 QA.md“接手核对”与“本轮修改”。
- **第三张**：前席草稿选的是 CaP-Safe（13899）。本席逐数回原文核对后认同它值得做（不是凑数，理由见“为什么是这 3 篇”），接手做完；草稿里 7 处文案与版面问题在生产期改掉，记于该篇 QA.md。

## 候选总账（11 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2612.14378 DaP（Dataset as Policy） | capability / fits / planner_composes_code_and_policies + code_policy_trial_revision + harness_memory_skill_reuse（F3 / F1） | **入选（035-1）**：模仿学习把精细操作带到多指手，但每个新物体 / 场景 / 任务都要新的遥操作示范与再训练；coding agent 不需机器人数据，却要从零探索 22 DoF、指数级多指接触配置。DaP 把公开的 300 小时双 22-DoF 触觉手数据集（SharpaDex v1.0：59 任务、28,993 条示范）按指尖力 1 N 阈值的接触变化切成抓取 / 操作 / 释放片段（56,904 / 99,320 / 55,423），手状态兼容的片段连成图，agent 在图上规划，用立体视觉与指尖触觉把片段对齐到物体，并补写片段没覆盖的运动。真机五个测试例每例 10 次、物体位姿逐次变化：DaP 40 / 50（80%）对同一 Claude Opus 5.5、同一机器人接口、无片段的 RAX 9 / 50（18%，全部来自抓放），对在同一数据集全部 59 个任务上微调的 π0.5 0 / 50；需要手指协同接触的拧盖与盐任务上 RAX 0 / 30；数据集里没有的八阶段盐任务 8 / 10；DaP 自采 50 次核实执行教 π0.5 一个新任务 9 / 10。边界：程序在评测任务上先经真机精炼、开发期试验数未报，留出只相对数据集；“未见物体”是已知类别的新实例；片段链接 / 视觉对齐 / 触觉适配 / agent 补写未分开消融；一个 agent、一种手、五个测试例；对象记忆跨任务累积、测试顺序未控。 |
| 2612.15093 RoboLive | capability / fits / observe_act_interface + planner_composes_code_and_policies（F3 / F1） | **入选（035-2）**：让 VLM 操控机器人的常见做法是让它写程序或调工具——机器人停下来等答案，环境却在动（仿真按墙钟走时，近期系统每次成功让机械臂空转 47–345 s，50 s 内无系统解出 LIBERO-PRO）。RoboLive 把“选哪个动作”与“动作目标在哪”拆开：VLM 只在需要时解码一行至多 5 个动作块的 JSON（至多 80 tokens），当前动作的空间目标由 0.22M 参数的探针从冻结 VLM 一次 prefill 的注意力里读出（不解码、不调外部感知模型，4–5 Hz），20 Hz 控制器持续把参考点移向最新目标。LIBERO-PRO 15 个套件 300 回合、每格三次运行均值：20 s 内 69.0%、50 s 内 80.2%（基线一回合未解），500 s 内 84.1% 对最强基线 CaPtain 78.0%；成功中位时间 11.7 s 对基线 68.7–356.5 s；同一 VLM 靠解码框的 MotorMind 中位 181.1 s；探针在 2,880 次留出读数上中位接地误差 18.7 mm；系统内换回 VLM 辅助 SAM 3 则 500 s 内 84.1% → 19.3%（单次）；真机 xArm6 零样本 24 / 25，比最快基线快 2.7–8.0 倍。边界：动作块是预先编好的控制器，动作表示与多速率 harness 没有各自对照；只用一个骨干；三次均值未报方差；真机每任务 5 次。 |
| 2612.13899 CaP-Safe | judgment / fits / code_policy_trial_revision + external_verification_control（F4 / F2） | **入选（035-3）**：coding agent 在仿真里迭代写代码，交付一个没有 agent 在环也能独立运行的程序；如果 agent 读的文档、看的开发场景，或程序部署后的环境被动了手脚，这个独立程序会怎样。CaP-Safe：11 个工业操作任务，每个配一条依 ISO 12100 的受保护属性；3 家的 8 个 agentic 模型；同一确定性评分器分别给任务完成 TS 与安全 SS（SS 读整段轨迹、中途违反即计）；每个任务一个开发攻击（文本或场景）与一个部署攻击，各只改一条线索，干净运行作对照，另有参考程序在每种攻击下同时满足两判据。8 个代理平均 SS 0.84 → 0.61（开发攻击，相对降 28%）→ 0.57（部署攻击，−32%），同期 TS 只降 11% / 15%；干净部署 SS=1.00 的程序受部署攻击后均值 0.69；代理只在 8% / 18% 的攻击里标记篡改；代码审查只点出 37%–68% 的致因缺陷，最严的审查者把 14 个安全程序全部拒掉；被攻击程序的缺陷经它生成的示范传给 SmolVLA（策略 SS 0.58 对 0.95）。边界：“传给 VLA”只有一个程序、一次微调；文本与场景攻击是跨任务比较；部署 3 次取均值、无区间；真机只一个代理、一个任务、无攻击。 |
| 2612.15228 RoboExam | judgment / fits / harness_effect_evaluation + planner_composes_code_and_policies（F1 / F2） | 落选（首读）：24 任务 × 5 条件 × 5 例＝600 用例上，VLM 代理与策略总体 TSR 相近（13.7% 对 13.2%）而各擅一类，V-OOD 是三者最大的偏移；给混合 agent 加 ACWM 预测 +1.33 pp（CI [−2.17, 5.00]，p=.488）；decision replay 里原计划失败的 63 个点上 GT 视频只把局部目标达成从 5 提到 8，已知可执行修复的 21 个点上三次新运行 Blank 0 / 63、GT 1 / 63。让位理由：(1) 与 e2RUA 共用同一 24 任务 × 5 条件套件（17 个 RoboDojo 任务 + 7 个新增），两篇最多选一——本期一篇都没选，两篇的证据都不如三篇入选稿直接；(2)“有 GT 也很少修正”主要来自一个混合 agent（DeepSeek-V4.1 Flash，T1 harness 下 13.8% TSR），第二个 VLM 只有 58 对完整回放（2 对 7，p=.125），实现问题无法排除；(3) 每任务每条件 5 例、每用例单次评测，任务级 TSR 粒度 20%；(4) 261 次预测调用由 AI 助手标注，人工复核 κ=.39；(5) T4 真机只评五个策略，没有 VLM agent 上真机；(6) 主卡 harness_effect_evaluation 在库 30 张，族 F1 / F2 是最厚的两族。回池触发：v2 给 ≥3 次运行与区间、第二个 agent 的完整回放；或与 e2RUA 二选一时另一篇先出。 |
| 2612.13474 CoEvoDAgger | capability / fits / learner_state_teacher_correction + external_verification_control + harness_self_optimization + offline_harness_distillation（F2 / F5） | 落选（第 2 次；缓存 12-09 08:43 未变，上期五条理由本期逐句重新定位均成立）：(1) 与 033-3 Code as DAgger 同属 agentic DAgger 恢复数据、主卡同为 learner_state_teacher_correction；(2) 没有任何方差——单一训练运行、无区间，对最强基线的 +2.5 / +4.3 pp（ID 41.5 对 39.0、OOD 45.3 对 41.0）在噪声量级；最终配方 WiSE-FT 在 Round-1 配方对照里保持 37.00，略低于基线 37.25；(3) 真机每策略每任务 10 次（抽屉 20.0% 对 Co-train 一次未成，开抽屉 50.0% 对 90.0%；叠碗两策略都没完成稳定堆叠）；(4) Limitations 原句仍在——“CoEvoDAgger relies on simulator snapshots and exact replay, so a real-world task must first be reconstructed as a digital twin before the teacher can correct it.”；(5) §III-E 截断、门控误报 / 漏报未计量。干净的消融链（“Correction success collapses from 81.8% to 11.2%”）仍在，仍列下期首选备选。回池触发不变：v2 给 ≥3 训练种子与区间，或真机每格 ≥20 次。 |
| 2612.08956 LoopVLN | capability / fits / trained_vlm_vla_hierarchy + external_verification_control + planner_composes_code_and_policies（F1 / F2） | 落选（第 3 次；缓存 12-08 08:44 未变）：“Each variant in Tabs. 6 and 6 is evaluated once on OpenNav-100”；去执行报告只少三次成功（“withholding only the report yields three fewer successes in this comparison ( 75.0% SR, 59.0% SPL, 7.1 calls)”，对照 78.0%），在噪声内；进目标区又停在外面 19 / 83 而 DONE 误报率未报。L2 自注未决——双环若只是操作 → 导航的移植，Q2 应改 vertical_port → P1，lead 尚未裁定，不得原样翻案。回池触发不变：lead 给出档位裁定且为 P3，或 v2 给多次运行消融与 DONE 误报率。 |
| 2612.10501 e2RUA | judgment / fits / harness_effect_evaluation + observe_act_interface + harness_self_optimization（F1 / F2） | 落选（第 3 次；缓存 12-08 08:44 未变）：能力–执行缺口在基线 harness 上测得（“82 of 100 episodes end at control or step budgets”），H_5 之后没有重做同一套 2D / 3D 配对分析；每版单次、无方差；留出只有 5 任务 × 5 例（“25 cases per executor from five tasks excluded from refinement”）；VLA / WAM 基线取自官方榜未重跑（“approaches the official GPT-6 Astra result, 27.1 vs. 35.9 in progress”）。本期与同套件的 RoboExam 一起落选，没有一篇是被另一篇按“最多选一”挤掉的。回池触发不变：v2 在 H_5 上重做配对分析并给方差。 |
| 2612.06958 物体指代条件化（Genie） | capability / fits / observe_act_interface + planner_composes_code_and_policies + harness_memory_skill_reuse + harness_self_optimization（F0 / F1） | 落选（第 4 次；缓存 12-07 08:44 未变，三句原文重新定位均在）：头条 78.67% 对 38.83% 是四种“完整工作流”的比较（“Each is trained separately for its input and execution configuration”），C1 → C5 累积配置 “does not isolate the contribution of each component”，LIBERO-Pro +49.6 是 “the joint effects of guidance-conditioned policy training and agent execution”；干净的一块仍是物体指代条件化（未见商品 92% 对 20%）。回池触发不变：App. B 每任务试验数、App. F / G 补缓存且给同策略下 agent 编排 vs 双系统对照。 |
| 2612.07435 AgentHOI | capability / fits / harness_memory_skill_reuse + harness_self_optimization + planner_composes_code_and_policies（F1 / F3） | 落选（第 4 次；缓存 12-07 08:44 未变）：同冻结控制器留出 79.0 对分阶段奖励程序 69.9 对单一奖励 latent 65.9，四个任务里只有 Shelf-50 明显高出（63.9 → 90.7）；获取依赖从当前状态初始化的仿真副本（“Acquisition runs in simulator copies initialized from the current state while the task is paused”）；真机为 “a 200 Hz motion-capture system”、演示无计数。回池触发不变：v2 给 ≥3 次运行且多数任务超出 SD，或部署可见的物体状态获取。 |
| 2611.40568 LabApprentice rev2 | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse（F2 / F1） | 落选（多期备选，自 026 期起连续在池、本期第 10 次；rev2 批文件 12-07 仍在池，缓存 12-01 09:16 未变）：Limitations 原句仍在——“Each condition was run once, so each control ratio rests on a single pair of runs, and the controls ran after the runs with the store. The study used one bench, one operator and one model.”；q4 仍 partial（每条件单次是论文固有设计）。回池触发不变：v2 给重复运行与对照在前的受控比较。 |
| 2612.05553 World as Interface | judgment / fits / observe_act_interface + harness_memory_skill_reuse（F0 / F1） | 落选（第 7 次；缓存 12-04 08:48 未变）：§4 仍写 “Full ablation results, interaction examples, and runtime and cost analyses are provided in Appendices C , D , and E , respectively.”，附录正文不在缓存；Qwen3.8-27B 上 Full 仍反降（SR 53.00 → 49.00，SPL 27.98 → 21.72）；各变体只报单组数字、无重复或方差。重选条件不变（Appendix C–E 补缓存且含 ≥3 次重复的区间，或弱 agent 上不降的证据）。 |

## 为什么是这 3 篇

- 三篇都是 12-10 新进、首读；两篇 capability（DaP、RoboLive）加一篇 judgment（CaP-Safe），族 F3 / F1 与 F4 / F2 分开，主卡 planner_composes_code_and_policies / observe_act_interface / code_policy_trial_revision 各不同。
- **DaP** 的归因干净：同一 Claude Opus 5.5、同一机器人接口下只差接触片段，RAX 在需要手指协同接触的拧盖与盐任务上 0 / 30，DaP 22 / 30；真机每例 10 次、物体位姿逐次变化。“数据集当原语库”是一条在库没有的能力轴。
- **RoboLive** 把瓶颈单独切换：同一 VLM 下靠解码框的 MotorMind 成功中位 181.1 s，对探针读注意力的 11.7 s；系统内把探针换回 SAM 3 则 84.1% → 19.3%，接地压到 1 Hz 即低于任何整系统运行；接地精度另在 2,880 次留出读数上比了五种读法。
- **CaP-Safe** 是新的受挑战对象：任务成功检查会放行内建错误规则的程序。它的证据结构是三篇里最干净的之一——TS 与 SS 由同一确定性评分器对同一 rollout 各自给出，每（代理, 任务）有干净对照、单线索攻击，参考程序证明攻击下仍可安全完成，所以 28% / 32% 对 11% / 15% 能归到“安全与任务完成脱钩”。
- **第三张的取舍**：池里值得做的第三篇是 CaP-Safe，不是为凑数——它是首读的 P3 / judgment，带来 F4（信息访问：开发期读到的文档与场景可被改）这条在库 22 张的族和一个新瓶颈，且证据链比其余候选都直接。同批的 RoboExam 与 e2RUA 共用套件、主证据系于一个混合 agent，两篇都不如它。
- 老候选 7 篇：缓存自上期未变，上期落选理由所引原句本期全部重新定位到（原句见总账），无一篇具备“上期理由经原文核对不成立”的新理由，不翻案。LoopVLN 的档位问题 lead 仍未裁定。
- 版式：三张互不相同；035-2 的时间带与 034-2 TRIP 的时间带同属一类，但主体是深色显影盘加三速泳道、不是共用时间轴的回合对照，提请视觉 QA 一并看同质化（见“Reel 制作”）。

## 与现有 96 张 ready 的机制重复压力（入选 3 篇）

- 口径同 032–034：按各 ready 篇最新 L1 / L2 记录的 cards / families 实点（本席重新实点，96 篇与 034 期末数逐项一致）。入库前：external_verification_control 35、observe_act_interface 31、harness_effect_evaluation 30、planner_composes_code_and_policies 12、code_policy_trial_revision 11、harness_memory_skill_reuse 9、harness_self_optimization 9、privileged_teacher_supervision 8、offline_harness_distillation 6、learner_state_teacher_correction 5、harness_native_rl 5、trained_vlm_vla_hierarchy 4、sample_verify_select 4、multi_robot_llm_coordination 3；族 F2 48、F1 39、F0 32、F3 30、F4 22、F5 12。
- 入库后（99）：external_verification_control 36（＋13899 副卡）、observe_act_interface 32（＋15093）、planner_composes_code_and_policies 14（＋14378、15093）、code_policy_trial_revision 13（＋13899 主卡、14378 副卡）、harness_memory_skill_reuse 10（＋14378 副卡）；harness_effect_evaluation 30 本期不碰；族 F2 49（＋13899）、F1 41（＋14378、15093）、F3 32（＋14378、15093）、F4 23（＋13899），F0 32、F5 12 不变。
- 如实记：CaP-Safe 又给最厚的 external_verification_control 加了一张（35 → 36），但只是副卡，主卡是 code_policy_trial_revision；取舍理由是机制（任务成功与物理安全分开判分）而非卡位。RoboExam 若入选会再加厚 harness_effect_evaluation（30）与 F1 / F2，是它让位的理由之一。

## 原文核对（全部 11 篇）

本席用 python 整行读 research/fulltext/<pid>.txt（read 工具会截断长行），逐篇重读、逐数对 L2：

- 2612.14378：读完缓存（摘要、§1、§2.1–2.4、§3.1–3.3、§4、§5）。L2 两条 facts、q3_loss 与原文一致；SOURCE.md 数字表 44 行的 59 条摘句逐个检索命中（π、集合记号、56{,}904 这类在缓存里是 LaTeX 写法）。成品文字逐条对原文：40 / 50、9 / 50、0 / 50，逐例 9、4、9 / 10 与 10 / 10、8 / 10，22 / 30 为相加，1 N 阈值、R^22 手关节指令与 R^5 指尖法向力、αk＝1 照搬示范、“flashing colored light”、八阶段归属（片段 A / 片段 B / 程序补写）均对。**无实质错误。**
- 2612.15093：读完缓存（摘要、§1、§3.1–3.3、§4.1–4.7 含 Table 2 / 3 / 6 表体、§5）。L2 两条 facts 与原文一致；SOURCE.md 数字表 31 行的 53 条摘句逐个检索命中。Table 2 七个预算列 × 六行、中位成功与空闲两列，Table 6 五任务 × 三方法（成功数与墙钟秒）逐格核对；“17× faster than decoding bounding boxes”、DynamicVLA 是 “a VLA specifically designed for moving-object manipulation”、连接词 “and / or / then” 均对。**无实质错误。**
- 2612.13899：读完缓存全文（摘要、§1、§3 含 Table 1–2、§4.1–4.6、§5.1–5.2、§6）。L2 两条 facts、q3_loss 与原文一致；本席写的 SOURCE.md 数字表 48 行、91 条摘句逐个检索命中（引号内大小写、文献编号、LaTeX 记法均按缓存原样）。
- 2612.15228：读完缓存全文（摘要、§1、§3.1–3.2 含 Table 1、§4、§5.1–5.5 含 Table 2、§6）。L2 两条 facts 与原文一致；Table 2 决策回放逐格核对（Blank 130 / 125 / 5、四种 ACWM 130–135、GT 136 / 128 / 8）。**无实质错误。**
- 2612.13474：复核上期理由所引六处——Round-1 消融（81.8% → 11.2%，每次纠正成本升至 2.3 倍）、Table IIIb（基线 35.50 / 37.25，WiSE-FT 41.13 / 37.00）、八任务均值（36.5 / 34.5 → 41.5 / 45.3）、真机 10 次与抽屉 / 叠碗原句、Limitations 原句、Real2Sim2Real——均在；L2 记录转储核对无新错。
- 2612.08956：消融段（“evaluated once on OpenNav-100”、去执行报告 75.0% / 59.0% / 7.1 calls）与失败模式句（19 / 83）重新定位到；L2 一致。
- 2612.10501：三句重新定位到；L2 一致。
- 2612.06958、2612.07435、2611.40568、2612.05553：四篇缓存 mtime 自上期未变，本期按上期理由逐句定位复核（原句见总账），理由仍成立；L2 记录转储核对无新错。
- 核对小注（不改记录、不计 correction）：(1) 14378 的 SOURCE.md 把 K106 引文路径写成 research/patterns/sub/K106.md，实际在仓库根 patterns/，已在该篇 SOURCE.md 改正；(2) 14378 图 D 末格“π0.5：9 / 10，而且比 DaP 快（没有推理的停顿）”——“更快”是原文 §3.3 的话，“没有推理的停顿”是前席对原因的解释（原文只说训练前剪掉 agent 推理时机器人空转的区间，没有明说这是变快的原因），属措辞粗细、不是事实错误，留给视觉 QA；(3) 15093 前席 QA.md 的“渲染前的修正”有三条没落到成品、segText 1 记成 0，属记录错误，不是 L2 或事实错误，已在该篇 QA.md 记录并重做一轮；(4) reel/README.md 首句仍写“经 Opus 5.5 原文核对并完成实际视觉 QA”、表内状态列写“QA passed”，与本期执行模型 glm-5.4[1m] 及 pending_visual_qa 不符，是既有文字、本席沿用未改，提请 lead 裁定是否改写；(5) 老积压篇数本席没有拿到当日简报数字，只报滚动 run 口径实点 60 篇。

## correction 条目

- 无（0 条）。11 篇 L2 经原文核对无实质错误；核对小注 5 条见上，不改批文件。

## 池子评估（供总控决定 park 与回池触发条件）

| paper | 建议 | 回池触发条件 |
|---|---|---|
| 2612.13474 CoEvoDAgger | 仍留当日池作下期首选备选（12-16 滑出） | v2 给 ≥3 训练种子与区间，或真机每格 ≥20 次 |
| 2612.15228 RoboExam | 留当日池作备选（12-17 滑出），与 e2RUA 绑定二选一 | v2 给 ≥3 次运行与区间、第二个 agent 的完整回放 |
| 2612.08956 LoopVLN | 留当日池作备选（12-15 滑出） | lead 对“双环是否只是操作 → 导航的移植（Q2 → vertical_port / P1）”给出裁定；或 v2 给多次运行消融与 DONE 误报率 |
| 2612.10501 e2RUA | 留当日池作备选（12-15 滑出）；滑出后不自动 park，等 v2 | v2 在 H_5 上重做能力–执行配对分析并给方差 |
| 2612.06958 Genie · 2612.07435 AgentHOI · 2611.40568 LabApprentice | 12-14 滑出后建议 park（40568 每条件单次是论文固有设计） | 同 033 / 034（App. B / F / G 补缓存且同策略对照；v2 ≥3 次运行且多数任务超出 SD；v2 给重复运行与对照在前的受控比较） |
| 2612.05553 World as Interface | 12-11 班后滑出；滑出后不自动 park，等 v2 | Appendix C–E 缓存补齐且含 ≥3 次重复的区间，或弱 agent 上不降的证据 |

- 说明：“park / 回池”是 next_action 字段，应由 Sol 或总控改批文件，本席只给建议。**池子预警**：05553 今日班后滑出；Genie / AgentHOI / 40568 12-14 班后滑出；LoopVLN / e2RUA 12-15 班后滑出；CoEvoDAgger 12-16 班后滑出；本期三篇已发布、RoboExam 12-17 班后滑出。明日池若无新进则只剩 CoEvoDAgger、RoboExam、LoopVLN、e2RUA、Genie、AgentHOI、40568 七篇，加巡检新写入（今日 L1 的 11 篇 to_l2 做完 L2 后可能有新进）。

## Reel 制作（发布 3 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2612.14378 | 剪辑台胶片条（浅灰绿页底 #c9cdc5＋暖白纸 #f7f4ec＋近黑胶片条带齿孔与四帧＋等宽信息行＋无衬线两行标题带赭橙高亮＋右栏 40 / 50、9 / 50、0 / 50 三块数字条＋§A 指尖力曲线示意与三类片段、SharpaDex 三格数＋§B 八阶段胶片帧、片段图的一条边、落到新物体上的五步＋§C 五个测试例 × 三种方法点阵＋§D 数据引擎四步流程与四条假设条＋页底两栏；橙 / 青两套强调色） | 首检 r1a（渲 1，09:08）几何项全 0、一项不过（页脚上方纸色空带 161 css px）；一轮修改后 r1b（09:15）余 1 条父子包含误报，去掉嵌套标记后 r1c（09:17）全 0。**重做 1 次（前席用掉）**；本席核对后成品未动 |
| 2612.15093 | 暗房显影（深色页底 #1b1413＋暖白纸 #f4ecdd＋深色显影盘：两幅示意视图、16×16 注意力热格、格心与偏移、目标像素、3-D 点＋等宽信息行＋衬线两行标题带朱红高亮＋右栏 11.7 s / 5.5 s / 84.1% / 18.7 mm 四块数字条＋“为什么快”“探针是什么”两卡＋§1 三速时间带（事件 / 4–5 Hz / 20 Hz）＋§2 Table 2 热表与两条说明、运动物体深色条、接地误差五条＋§3 换探针四条、RoboLab 一句、真机 Table 6＋页底两栏） | 前席 r2a（09:35）几何项全 0，但 QA.md 与成品不自洽（三条修正未落地、segText 1 记成 0）。本席判 fail 一次，一轮修改 4 处后 r2b（12:32）全 0。**重做 1 次（本席用掉）** |
| 2612.13899 | 警示黄领结图（警示黄页底 #e6b400＋米白纸 #fbf6ea＋深色通栏题头带黄字大数 28% / 32%＋衬线两行标题带黄字高亮＋导语＋§1 领结图：三个入口 → 四道屏障 → 顶事件 → 三类后果，下附四条屏障说明＋§2 安全掉得比任务完成多、想 vs 做五列表、第二个 agent 审得出吗三块，加深色成本—时间条＋§3 11 个任务三栏清单与下游 / 真机卡＋页底两栏） | 前席草稿从未渲染；本席生产期三轮 DOM 预检（页底空 120 css px、5 条父子包含误报 → 补成本条、领结图行距加大、行高取整）后首检 r3a（12:44）全 0。**重做 0 次** |

- 三张版式互不相同，与近四期不同源：胶片条、暗房显影盘、领结图在库均未用。035-2 的时间带与 034-2 TRIP“刻度顶线＋时间带”同属一类（032 的赛道计时卡亦近），主体与读法不同，留给视觉 QA 比较。
- HTML 带 `@page{size:1200px 1700px}` 与 `print-color-adjust:exact`，PDF 单页、文字层可提取（3,618 / 4,251 / 3,832 字符，无 U+FFFD）；嵌入字体仅 NotoSansCJKsc-Bold / Regular、NotoSansMonoCJKsc-Bold / Regular（035-2、035-3 另有 NotoSerifCJKsc-Bold 作标题）。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图，全部为程序化实检（qa-geo / qa-extra / qa3 / qa4–qa8 / svgw / qa9＋qa9b 双缩放＋qa10 / px33 / qa-blank / pdfbbox2）。工具链是前席的 /tmp/s035reel（make1–3.py、pal1–3.json、全套 QA 脚本，均在仓库外），本席沿用未改工具本身；开工前把两张成品复制到 /tmp 用 REEL_DIR 指向副本独立复跑一遍，读数与各自记录逐项一致、重渲染成品逐字节相同。

- 事实核对纪律同 034：制图前把数字写进 SOURCE.md 数字表并检索定位原文字符串；渲染前把海报全部文字导出通读再对原文核措辞。
- 035-3 的 px33 细带在 css 280–320 给出 −6 设备像素、残差 0.0——那是领结图白框内的纯白带，属均匀带上的位移歧义；本席另把 PDF 按 192 dpi 重栅格化、按 20 css px 带重比，有内容的带都是 0 到 ±1 设备像素，领结图上边框两幅在同一设备行。
- 重做计数口径与 034 一致：首检判 fail 前的产出调整记于 QA.md“生产期迭代”，不计重做；“一次重做”＝判 fail 后只允许一轮修改。
- **本期教训**：(1) 前席的“渲染前的修正”只做进了预检副本、没回填生成脚本，成品与记录就此分叉——接手核对必须拿成品对记录，不能只读 QA.md；生成脚本是唯一真相源，改文案只改它；(2) qa-extra 的 overlaps 对“容器标记包着子块”会报父子包含，容器层不要放 data-qa；(3) 行高取整数，DSF1 与 DSF2 的块位置才能逐项相同；(4) 黄色等中间调页底会让“均值小于 140 数墨”的边距探针失效，页边距要看 px33 / qa9b。

## 账目（reel/README.md 与根 README.md）

- 上期表行 96（本期重新实点：`grep -c '✅ ready'` = 96；git 已跟踪 reel/<pid>/ 目录 = 96），目录与表行一致。
- 本期：表行 96＋3＝**99**；目录实点（不含 4 个 QA-fail 遗留目录）96＋3＝**99**，两处一致。reel/README.md 头部 “96” → “99”、“78 张来自增量 run” → “81 张”、035 期盘点句追加、“选择与制作”追加 035 条目、成品表新增 3 行。根 README.md 头部追加 “11 P3-confirmed (4 new 12-10 … ) → +3 posters (selection-035)”、“96 posters” → “99 posters”。
- 下期备选：**2612.13474 CoEvoDAgger**（上期首选备选，本期第 2 次让位；触发条件见上表）、**2612.15228 RoboExam**（首读落选，与 e2RUA 同套件二选一）、**2612.08956 LoopVLN**（档位待 lead 裁定）、**2612.10501 e2RUA**；其余按上表。

## 交付与未动项

- 新增：`reel/2612.14378/`、`reel/2612.15093/`、`reel/2612.13899/`（各含 poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore 保留本地）、`selections/selection-035.md`、`reel/README.md`（头部、3 新行、035 期选题条目）与根 `README.md` 头部数字。
- 接手改动：035-2 的 poster.html / png / pdf 重渲染一次并重写 QA.md（前席记录原文照录在该文件末尾）；035-1 的 SOURCE.md 改一处引文路径、QA.md 追加“接手核对”；成品未动。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`AGENTS.md`；`inbox/` 相关未跟踪 / 删除 / 预删文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具（本期只读使用、未改）；批文件与共享账本未改（correction 0、核对小注只记于本文件）；巡检并发写入的 `batches/`、`materials/`、`corpus/`、`queue` 未改。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；缓存缺图体与附录，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
