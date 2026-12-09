# Selection 033 — Embodied 滚动选题（2026-12-09）

- 执行模型：glm-5.4[1m]（论文雷达日班单席；无图像输入）。**前席因上下文耗尽中断，本席接手收尾**：前席已完成三张画报的制作、首检与重做（渲 1–6）并留下 QA.md / SOURCE.md；本席先核实三目录文件与迭代记录，再逐数核对三张、重核 11 篇候选的 L2，对 033-3 做事实订正复渲（渲 7–8，见"对前席三张的核对结论"），写本文件与账目并提交。
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：11 篇 P3 / confirmed / to_l3（班首实点：批文件 mtime 12-08 09:17–09:18（inc-l2-33 / 34，5 篇）、12-07（inc-l2-31 的 Genie / AgentHOI、inc-l2-24-rev2-40568，3 篇）、12-04（inc-l2-30，05553）、12-02（inc-l2-25 KARD、inc-l2-24-rev1 CaAP，2 篇），均在 7 天内；git 已跟踪的 reel/<pid>/ 均不存在；11 篇均无 .full.txt，节选缓存 mtime 12-01 09:16 – 12-08 08:45、自上期未变）。**本期以 12-08 新进 5 篇为主**（本席首读）；12-07 新进 3 篇中 Genie / AgentHOI 上期首读落选、40568 为 rev2 批文件仍在池。
- 池外变化：12-01 批（ReflexMem 2611.38435、ATLAS 2611.39194、39595 六级量表）滑出 7 天窗口成为老积压（按最新 L2 记录实点 54 篇，默认不纳入）；班内巡检 12-09 新写入 inc-l2-35 / 36 的 4 篇 P3-confirmed（2611.27182 TRIP、2612.13474 CoEvoDAgger、2612.12911 盲重规划 vs 硬选择、2612.13239 PhysGuide）按简报不在本班池，列下期新进。
- 结果：**入选 3 / 发布 3 / fail 0 / corrections 0（核对小注 3，不改记录）**。三张程序化实检 + pending_visual_qa：033-1、033-3 首检各判 fail 一次、各重做一次后通过（**09771 重做 1 次、10332 重做 1 次**），033-2 首检几何项全 0、行高取整修正后通过（**10533 重做 0 次**）；033-3 另由接手席做一次事实订正复渲（不计重做，依据 OPUS_REEL_PROMPT 第 29 行与 032 先例、经 lead 裁决）。成品表行 90 → **93**；目录实点（不含 4 个 QA-fail 遗留目录）90 → **93**，两处一致；头部同步。

## 候选总账（11 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2612.09771 WiLingo-Nav | capability / fits / observe_act_interface（锚 R07、K108；F0 / F3） | **入选（033-1）**：目标设备本来就在发 Wi-Fi、信号穿墙；训练型无线策略有 sim-to-real 差距、只停在信号源附近不指认目标，VLM 零样本认得物体却没学过无线信号。本篇不训练、不在特征空间对齐，把 Wi-Fi 接地到 VLM 本来就会的三样东西——俯视图、文字、工具调用。同一 VLM（Qwen3.8-27B）、同一 1,009 个任务、42 个 HSSD 住宅：全系统 SR 55.7 / Reach 64.2 / SPL 32.4，无 Wi-Fi 16.4 / 17.4 / 9.8，只给当前角度谱 16.0 / 16.7；去定义 51.0、去示例 49.1、去 Wi-Fi 工具 49.1（SR −4.7 / −6.6 / −6.6，Reach −5.7 / −7.6 / −8.5）；规则策略 44.0、训练型 Wi-Fi 策略 Reach 50.2、VLFM 16.3。量化结果全在仿真，真机只有同一办公室 4 次演示（作者自述只证明 "runs with real Wi-Fi signals"），画报如实写进边界。 |
| 2612.10533 ToaSt | capability / fits / observe_act_interface + planner_composes_code_and_policies（K109 / K105；F1 / F5） | **入选（033-2）**：VLM 能"看"触觉图，但每问一次都要重读、它写的程序读不到"接触了没有"。ToaSt 不换骨干：触觉图经冻结编码器与六个小头变成结构化状态（接触、压入、剪切、滑移、旋转、刚度、粗糙度），以 robo.touch() 交给代码，动作原语带 until 条件、每个控制步查一次。同一骨干同一批任务：代码 agent 加状态 +11.4 / +11.8（UniVTAC 79.3 → 90.7、OpenViTac 70.0 → 81.8，合计 73.6 → 85.3），直接出动作的 agent 只 +1.4；成本降 15–31%、VLM 时间降 14–33%；未见物体 23.3 → 81.7。全仿真、无真实传感器、无真机、单次评测，如实入边界。 |
| 2612.10332 Code as DAgger | capability / fits / learner_state_teacher_correction + privileged_teacher_supervision（K601 / K503；F2 / F4） | **入选（033-3）**：模仿学习的小误差把策略带进没见过的状态，DAgger 要专家在策略走到的地方纠正、太贵。本篇让 agent 只做一次——读十段失败回放、写一个同时会执行、会施加扰动、会恢复的程序，标称与恢复成功都 ≥95% 才冻结，然后并行采集、把恢复轨迹当训练数据（没有 learner 在环、不再请教 agent；作者仍称 DAgger，我们按"低成本扩大恢复数据"读）。六个 RoboDojo 桌面任务 × Clean / Random：π0.5 平均 SR 25.7 → 51.3（等更新次数 +25.6）→ 59.3（60k，再 +8.0），等总时长对照 Ours_dur +8.3，π0.5 自己延到 60k 无变化；RSR 23.3 → 52.0；构建每任务 $1,000–3,000、5–15 小时，之后每条约 1 分钟对 agent 直接回放约 $20、20 分钟；真机两任务各 25 次同布局配对 44 → 64、60 → 76。单训练种子、恢复评估取自同一扰动族、59.3% 依赖 10 倍恢复数据与 3 倍更新，均入边界。 |
| 2612.08956 LoopVLN | capability / fits / trained_vlm_vla_hierarchy + external_verification_control + planner_composes_code_and_policies（F1 / F2） | 落选（首读，列为下期首选备选）：外环冻结 VLM 推理、内环导航 VLA 闭环执行子目标，harness 监控逐步执行并回执行报告。数字干净：OpenNav-100 三次运行 77.7±0.6 SR / 6.9 次 VLM 调用 / 66.8 s 对 HarnessVLN 71.7±1.2 / 22.4 / 596.2 s、MIP 61.3±3.2 / 30.6；全 R2R-CE val-unseen 74.3%（S1 单独 44.8 → 74.3，OSR 48.6 → 81.7）；RxR-CE English-1,000 零样本 35.2 → 72.1；真机 Unitree G1 30 / 30（MIP 29 / 30、LightNav-0 26 / 30）。让位理由：(1) Tab. 6 消融"Each variant … is evaluated once on OpenNav-100"，去执行报告 −3.0（3 个成功）在噪声内；(2) 失败模式里"进目标区又停在外面"19 / 83，而 DONE 误报率未报告；(3) L2 自注未决——若双环核心只是 K106＋K202 从操作到导航的移植，Q2 应改 vertical_port → P1，这是档位问题，须 lead 先裁定再谈制作；(4) Tab. A6 / A10 / A11 与附录 H 未缓存。回池触发：lead 对移植问题给出裁定且为 P3，或 v2 给多次运行消融与 DONE 误报率。 |
| 2612.10501 e2RUA | judgment / fits / harness_effect_evaluation + observe_act_interface + harness_self_optimization（F1 / F2） | 落选（首读）：RoboDojo-Sim 上给通用 VLM 一套带工具的身体。先测能力–执行缺口：600 个状态里 56 个全对而任务未完成，2D 指点 85.1–91.9% 而 3D 2 cm 内 38.7–52.4%，视觉偏移进度 ≤1.5 对单项能力 16.5；再按诊断改 harness H_1 → H_5（每轮一处诊断瓶颈，累计单次评测）：GPT-6.1 Sol 进度 8.2 → 27.1（SR 0 → 19）、DeepSeek 2.3 → 16.1、MiniMax 1.8 → 15.7，H_4（指部投影＋抓起宏）回退到 7.5 被弃；留出五任务 34.4 → 46.4（SR 32 → 44）、19.2 → 32.0、18.6 → 24.0。让位理由：缺口在基线 H_0 上测得（100 回合里 82 个耗尽预算），H_5 之后没有重做同一套 2D / 3D 配对分析，"缺口被修订堵上"是推断；每版单次、无方差（H_4 的回退说明单次读数可抖）；留出只有 5 任务 × 5 例；Table 6 的 VLA / WAM 基线取自官方榜未重跑（†）。机制上与在库 harness_effect_evaluation（30 张）同轴，再加一张只是变厚。回池触发：v2 在 H_5 上重做能力–执行配对分析并给方差。 |
| 2612.06958 Genie Master-Harness | capability / fits / observe_act_interface + planner_composes_code_and_policies + harness_memory_skill_reuse + harness_self_optimization（F0 / F1） | 落选（第 2 次；缓存自 12-07 未变，上期理由经原文复核仍成立）：头条 78.67% 对 38.83% 是四种"完整工作流"比较——"Each is trained separately for its input and execution configuration"，C1 → C5 累积配置作者自述 "does not isolate the contribution of each component"，LIBERO-Pro +49.6 作者自述为引导条件化训练与 agent 执行的联合效应，记忆增益只在同一任务重复轮次上测得（4% → 54% 对 2–10%）。干净的一块仍是物体指代条件化（未见商品 23 / 25 对 5 / 25，n＝25）。回池触发不变：App. B 每任务试验数、App. F / G 补缓存且同策略下 agent 编排 vs 双系统对照。 |
| 2612.07435 AgentHOI | capability / fits / harness_memory_skill_reuse + harness_self_optimization + planner_composes_code_and_policies（F1 / F3） | 落选（第 2 次；缓存未变，上期理由仍成立）：同冻结控制器三次运行留出 79.0 对分阶段奖励程序 69.9 对单一奖励 latent 65.9（Table II 逐格复核：90.0 / 77.0 / 90.7 / 58.3 对 82.0 / 72.9 / 73.5 / 51.3 对 86.0 / 76.3 / 63.9 / 37.3），四任务里只有 Shelf-50（90.7±8.4 对 73.5±2.4）超出 SD；Tab. I 对四个交互控制器的优势来自新训练的 BFM；获取依赖从当前状态初始化的仿真副本，真机为 200 Hz 动捕、演示无计数。回池触发不变：v2 给 ≥ 3 次运行且多数任务超出 SD，或部署可见的物体状态获取。 |
| 2611.40568 LabApprentice rev2 | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse（F2 / F1） | 落选（多期备选，031 起让位；rev2 批文件 12-07 仍在池）：Limitations 原句仍在——"Each condition was run once, so each control ratio rests on a single pair of runs, and the controls ran after the runs with the store. The study used one bench, one operator and one model."；22–59% 仍是摘要区间、§4.3 逐任务时间表未缓存；q4 仍 partial（每条件单次是论文固有设计）。回池触发不变：v2 给重复运行与对照在前的受控比较。 |
| 2612.05553 World as Interface | judgment / fits / observe_act_interface + harness_memory_skill_reuse（K103 / K102 / K301） | 落选（第 5 次；缓存自 12-04 未变）：§4 仍写 "Full ablation results, interaction examples, and runtime and cost analyses are provided in Appendices C, D, and E"，缓存里 "Appendix" 只此一处、无 Appendix C–E；Qwen3.8-27B 上 Full 仍反降（53.00 → 49.00，SPL 27.98 → 21.72）；各变体只报单组数字（GPT 模型 1,000 回合、Kimi 100 回合），无重复或方差。重选条件不变（Appendix C–E 补缓存且含 ≥ 3 次重复的区间，或弱 agent 上不降的证据）。 |
| 2612.01893 KARD | capability / fits / harness_memory_skill_reuse + code_policy_trial_revision（F3 / F1） | 落选（第 7 次；缓存自 12-02 未变，本期班后滑出当日池）："comparison baselines … are taken from the official leaderboard" 未重跑；同模型对照只有 Qwen3.8-Flash-Next 31.4 → 36.8±2.7（252 回合）；真机只有 "Physical trials demonstrate online correction under grasp slip, transparent-object depth failure, and occlusion" 的定性演示、无次数。重选条件不变。 |
| 2611.40563 CaAP | capability / partial（rev1）/ planner_composes_code_and_policies + external_verification_control + harness_memory_skill_reuse（F1 / F2） | 落选（第 8 次；缓存自 12-01 未变，本期班后滑出当日池）："Ever-success is used as the trial outcome label. Adaptation and interaction-cost comparisons report ever-success unless noted otherwise." 原句仍在，适配后 73.1% 只报 ever-success；真机仍只有一个多阶段倒水任务、"the frozen program transfers to a rearranged scene without further model calls" 的单次冻结运行；同模型对照只覆盖适配后（ASPIRE 同模型同预算 27.9 点），零样本对照仍跨模型。重选条件不变（真机试次数与适配后 final success）。 |

## 为什么是这 3 篇

- 三篇都是 12-08 新进、证据面干净、各自只占一张薄卡：WiLingo-Nav 是"VLM 没学过的信号怎么接地"的新能力，逐项消融同 agent 同任务同预算；ToaSt 是"同一份触觉放进 VLM 上下文还是放进代码"的新判断轴，同骨干同任务 +11.4 / +11.8 对 +1.4 把轴分开了；Code as DAgger 是"恢复数据怎么变便宜"，三步增量（等总时长 +8.3、等更新 +25.6、再训 3× +8.0）各有对照，把"恢复数据本身的价值"与"更多更新"分开。三张的局限（仿真 / 单次 / 单种子）都写进边界栏，不靠主张撑版面。
- 对同批两篇新进的取舍：LoopVLN 的 SOTA 与效率数字比三篇都亮，但 (a) 档位有未决问题（L2 自注的移植 → P1），(b) 消融单次、DONE 误报率未报，(c) 它会把在库最厚的 external_verification_control（33）再加一张——留作下期首选备选、先请 lead 裁定档位。e2RUA 的诊断思路好，但缺口在基线上测、修订后未复测，证据链有一处断口；harness_effect_evaluation 已 30 张。
- 版式：三张互不相同、且与近三期不同源（见"Reel 制作"）。

## 与现有 90 张 ready 的机制重复压力（入选 3 篇）

- 口径同 032：按各 ready 篇最新 L1 / L2 记录的 cards / families 实点（本席重新实点，90 篇与 032 期末数逐项一致）。入库前：external_verification_control 33、harness_effect_evaluation 30、observe_act_interface 27、code_policy_trial_revision 11、harness_memory_skill_reuse 9、planner_composes_code_and_policies 9、harness_self_optimization 9、privileged_teacher_supervision 7、offline_harness_distillation 6、harness_native_rl 5、trained_vlm_vla_hierarchy 4、learner_state_teacher_correction 4、multi_robot_llm_coordination 3、sample_verify_select 3；族 F2 45、F1 35、F0 30、F3 29、F4 21、F5 11。
- 入库后（93）：observe_act_interface 29（＋2：09771、10533）、planner_composes_code_and_policies 10（＋1）、privileged_teacher_supervision 8（＋1）、learner_state_teacher_correction 5（＋1），其余不变；族 F2 46、F1 36、F0 31、F3 30、F4 22、F5 12。三篇都不碰最厚的两张卡（external_verification_control 33、harness_effect_evaluation 30）；observe_act_interface 从 27 到 29，是本期唯一的增厚点。

## 原文核对（全部 11 篇）

本席用 python 整行读 research/fulltext/<pid>.txt（read 工具会截断长行），逐篇重读、逐数对 L2：

- 2612.09771：读完缓存（摘要、§I、§III、§IV-A–C、§V 含 Table I、§VI）。L2 两条 facts、q3_loss、subcard（2 成立 / 3 部分 / 1 失败）与原文一致；Table I 逐格（见总账）、消融差分、真机 4 次（0.6–0.9 m、5–11 次决策）均对。画报 pdftotext 全文逐数核对无误；S-meter"4 / 4 真机"旁已注明不能写成成功率。SOURCE.md 16 行定位无误。**无实质错误。**
- 2612.10533：读完缓存（摘要、§1、§3、§4 含 Table 1–3、§5.1–5.3 含 Table 4–5、§6）。L2 一致；§4.1 原句 "improves the success rate over raw tactile images by 11.4 points on UniVTAC and 11.8 points on OpenViTac, raising the overall success rate from 73.6% to 85.3%"，Fable 86.7 → 100 / 73.6 → 94.6，TacTalent +1.4，成本 −15–31%、VLM 时间 −14–33%，未见物体 23.3 → 81.7，反应式任务表均对；TouchMem 引句在 reel/2612.01109/SOURCE.md:27。画报全文无误。**无实质错误。**
- 2612.10332：读完缓存（摘要、§1、§3.1–3.4、Table 1、§4.1–4.6、Table 2–3、§5）。**L2 本身无误**（L2 写的就是 Ours+ 60k 的 59.3%）；Table 1–3 逐格核对后其余数字（RSR 23.3 → 52.0、成本 $1,000–3,000 / 5–15 h / 约 $20 / 20 min / 约 1 min / 50–150 次、真机 44 → 64 / 60 → 76 / 52 → 70、未见组合任务 10 / 10、10 / 10、8 / 10）均对，但**前席初版画报有 7 处事实层错误**，见下一节。
- 2612.08956：读完缓存（摘要、§1、§3、§4 含 Table 2–4、§5）。L2 的数字全部对上；Q2 档位问题 L2 已自注，本席不擅改，提请 lead 裁定。
- 2612.10501：读完缓存（摘要、§1、§3、§4、§5 含 Table 3–6、§6、S1、S2 截断处）。L2 一致。
- 2612.06958、2612.07435：读完缓存。L2 一致；上期落选理由所引原句均在。
- 2611.40568、2612.05553、2612.01893、2611.40563：四篇缓存 mtime 自上期未变，本期按上期理由逐句定位复核（原句见总账），理由仍成立；L2 记录转储核对无新错。
- 核对小注（不改记录、不计 correction）：(1) 10332 的 SOURCE.md 第 4 行引文笔误（"placement magnitude" 应为 "Displacement magnitude"）、第 2 行第二段引文实出自摘要而位置标 §3.2——不在本次订正范围，留待下期顺手改；(2) 三份 SOURCE.md 头部的"字节"数（31,890 / 23,707 / 28,864）实为字符数（磁盘字节 31,966 / 23,737 / 28,911），口径笔误；(3) 08956 L2 的 Q2 档位自注未决，属 lead 裁定项而非 L2 错误。

## 对前席三张的核对结论（请 lead 复核）

- **迭代记录自洽**：三份 QA.md 都是"生产期迭代（渲 1–4）→ 首检（渲 4）→ 至多一轮重做"，逐张核对无第二次重做。2612.09771（033-1）首检 fail（qa7 盒内文字越盒 2、qa8 文字–面 5 / 分段文字 4、左脊橙字对米黄对比度 4.16、调色板缺 3 色）→ **重做 1 次**（渲 5–6）通过；2612.10533（033-2）首检几何项全 0、未判 fail（PDF 对 PNG 竖向偏移累积记为一致性瑕疵，行高取整当场修正，渲 5–6 为终稿）→ **重做 0 次**；2612.10332（033-3）首检 fail（qa4 字形盒越出 1、相触 5、调色板缺表格边框色 #d5dbd1）→ **重做 1 次**（渲 5–6）通过。
- **033-1、033-2 数字无实质错误**（见"原文核对"），照常发布。
- **033-3 前席初版有事实错误（7 处）**，由接手席订正：
  1. 表头"逐任务成功率（π0.5 20k → Ours 20k）"下写的 32 → 96、8 → 68、0 → 44 其实是 Ours+ 60k 的值（Ours 20k 为 80 / 80、60 / 16）；
  2. Make Toast 行"16 → 16 / 8 → 8"，π0.5 的 Make Toast 是 0 / 0；
  3. 图注"20k 时 12 个任务条件的成功率全部上升"，原句 "SR improves across all 12 task–condition combinations" 说的是 Ours+（60k），20k 时 Stack Bowls Random 持平 88 → 88；
  4. "转 0°–360°"四处误译：§3.3 原句 "Displacement magnitude and direction are sampled uniformly from 3–10 cm and 0°–360°"，0°–360° 是平移方向；
  5. "Ours_dur 只让 Stack Blocks / Stack Bowls 上涨"：Clean 下 Pour Liquid 28 → 32、Make Toast 0 → 4 也涨，原文是 "The clearest gains occur in stacking"；
  6. 边界栏"全为仿真训练数据"与同页 t2"两法各 100 条真机示范"矛盾；"评测与训练同一族、同种子布局"无据（原文只说 "Evaluation uses the predefined layouts associated with seed 2"）；
  7. pert 俯视图里一段虚线弧（`<path d="M266 44 A 34 34 0 0 1 266 84" …>`）画在扰动后碗的右半缘，是第 4 处误译的图形化（"旋转弧"）。
- **处理口径（lead 裁决，A）**：OPUS_REEL_PROMPT 第 29 行"事实错误先修事实，再修图"，032 已有"措辞订正复渲不计重做"先例；033-3 的排版重做 1 次已用，这次是事实订正复渲、不计重做。订正只动事实层：表头改三值口径（π0.5 → Ours 20k → Ours+ 60k）、Make Toast 改 0 → 16 → 16 / 0 → 8 → 8、图注按 Ours+ 口径改写并如实写 Stack Bowls Random 持平、四处改"平移方向 0°–360° 均匀采样（幅值 3–10 cm）"、Ours_dur 句改原文口径并列 Clean 下另两处上涨、边界栏两行改写、删弧；CSS、画布尺寸与其余内容未动；SOURCE.md 第 9 行同步。为不增行高只在被订正的两句里压缩了措辞（图注去"把碗"、p1 第 2 条"抓取或放置下降前"缩成"下降前"，完整时机留在同排图注）。
- **复渲与复检**：订正稿先在 /tmp 隔离副本用同一套脚本试排（渲 7），全 0 后落盘复渲一次（渲 8，前席原工具 /tmp/s033reel/full.sh），两次读数逐项相同：qa-geo overW / overH 0、qa-extra clipped / overlaps 0、qa3 overflowAny / svgOutOfViewBox / svgTextHit 0、qa4 glyphOut / spill / glyphHit 0、qa5 lineHit 0、qa6 / qa7 / qa8（DSF1、DSF2）全 0、qa9 boxOut / nowraps / elOutBlock 0、svgw 1.000、qa10 overflow 0、pdftotext -bbox 页外词 0；[data-qa] 块只有 t1 卡因段末句 2 → 3 行增高 16px，其余块位置不变；边界框到页脚 31 → 15 css px；PDF 单页、文字层 3,921 字符（原 3,727）、无 U+FFFD、嵌入字体同前四种。**订正后终检（渲 8）：程序化实检通过、pending_visual_qa。** 全部订正前后文字、原文定位与两次读数记在 reel/2612.10332/QA.md"接手席事实订正"一节。
- 033-3 计入本期发布。未目检项在原有之外新增一条：删弧后扰动碗右缘的观感（弧与碗的实线圆同圆心同半径、删后圆完整，未补别的图形），留视觉 QA。

## correction 条目

- 无（0 条）。11 篇 L2 经原文核对无实质错误；核对小注 3 条见上，不改批文件。

## 池子评估（供总控决定 park 与回池触发条件）

| paper | 建议 | 回池触发条件 |
|---|---|---|
| 2612.08956 LoopVLN | 留在当日池作下期首选备选（12-15 滑出） | lead 对"双环是否只是操作 → 导航的移植（Q2 → vertical_port / P1）"给出裁定；或 v2 给多次运行消融与 DONE 误报率 |
| 2612.10501 e2RUA | 留在当日池作备选（12-15 滑出）；滑出后不自动 park，等 v2 | v2 在 H_5 上重做能力–执行配对分析并给方差 |
| 2612.06958 Genie · 2612.07435 AgentHOI | 12-14 滑出后建议 park | 同 032（App. B / F / G 补缓存且同策略对照；v2 ≥ 3 次运行且多数任务超出 SD） |
| 2612.05553 World as Interface | 留在当日池至 12-11 滑出；滑出后不自动 park，等 v2 | Appendix C–E 缓存补齐且含 ≥ 3 次重复的区间，或弱 agent 上不降的证据 |
| 2612.01893 KARD · 2611.40563 CaAP | 本期班后滑出，建议 park | 同 032（同模型 leaderboard 重跑或真机试次数；真机试次数与适配后 final success） |
| 2611.40568 LabApprentice | 建议 park（每条件单次是论文固有设计） | v2 给出重复运行与对照在前的受控比较 |
| 2611.27182 TRIP · 2612.13474 CoEvoDAgger · 2612.12911 · 2612.13239 PhysGuide | 下期新进（班内巡检 12-09 写入，不在本班池） | — |

- 说明："park / 回池"是 next_action 字段，应由 Sol 或总控改批文件，本席只给建议。**池子预警**：KARD、CaAP 今天班后滑出；05553 12-11 班后滑出；Genie / AgentHOI / 40568 12-14 班后滑出；LoopVLN / e2RUA 12-15 班后滑出。本期发布 3 篇后，明日池若无新进则只剩 LoopVLN、e2RUA、Genie、AgentHOI、05553、40568 六篇，加巡检新写入的四篇。

## Reel 制作（发布 3 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2612.09771 | 测向图例栏（灰蓝页底＋米黄纸＋左侧 318px 通高图例栏脊：墨青频段条、两行大标题、五枚竖排 S-meter 读数与角度谱小图、图例框、真机框；右列三节：问题两卡 / 俯视图大图＋三卡 / Table I 条形图＋两卡；墨青实线边界框两栏） | 首检（渲 4）**fail**：qa7 盒内文字越盒 2、qa8 文字–面 5 / 分段文字 4、左脊橙字对米黄对比度 4.16、调色板缺 3 色。**重做 1 次**（渲 5–6）通过 |
| 2612.10533 | 触觉读数带（淡灰紫页底＋暖白纸＋全无衬线题头带橙字半句＋右栏深梅读数面板＋整宽分段读数带（等宽字 robo.touch() 返回值，示意）＋§1 流程图卡与代码条、双时间轴 / 反应式任务表卡＋§2 Table 1 六行三点连线图与两卡＋§3 两张小表＋深梅实线边界框两栏） | 首检（渲 4）未判 fail：几何项全 0，PDF 对 PNG 竖向偏移累积记为一致性瑕疵、行高取整修正（渲 5–6＝终稿）。**重做 0 次** |
| 2612.10332 | 打字机工票（灰绿页底＋冷白纸＋等宽粗体单行标题带砖红半句与浅黄高亮下划＋墨绿双线方章＋整宽五格齿孔工票头＋§1 五框流程图与砖红扇形 SVG、扰动俯视图 SVG＋两张叠放卡＋§2 四根阶梯柱 SVG 与两张小表卡＋§3 成本账小表卡与边界卡＋墨线边界框两栏） | 首检（渲 4）**fail**：qa4 字形盒越出 1、相触 5、调色板缺表格边框色。**重做 1 次**（渲 5–6）通过。**接手席事实订正复渲**（渲 7 隔离试排、渲 8 落盘；不计重做）通过 |

- 三张版式互不相同，且与近三期（030 信号所放行台、031 读片灯箱、032 赛道计时卡 / 嫁接记录卡 / 路缘停车尺——彩色顶条＋四数字块＋红虚线边界框）不同源：左脊图例栏满贴纸左缘、读数带承载示意读数、工票头是五格带齿孔的内容条，在库均未用。
- HTML 带 `@page{size:1200px 1700px}` 与 `print-color-adjust:exact`，PDF 单页、文字层可提取（5,315 / 4,096 / 3,921 字符，无 U+FFFD）；嵌入字体仅 NotoSansCJKsc-Bold / Regular 与 NotoSansMonoCJKsc-Bold / Regular。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图。三张的渲 1–6 与首检、重做由前席完成并记于各篇 QA.md（方法同 032：qa-geo / qa-extra / qa3 / qa4–qa8 / svgw / qa9＋qa9b 双缩放＋qa10 / px33 / qa-blank）。接手席做了三件事：

- 开工前在 /tmp 隔离副本上用前席同一套脚本对 033-3 的前席终稿（渲 6）重跑一遍，读数与其 QA.md 逐项一致（确认工具在本席手里可复现）。
- 订正稿先在隔离副本试排（渲 7），再落盘复渲（渲 8），两次全套读数相同、全 0；像素差分核对订正只改了被订正的文字行与弧所在区域，其余几何不变。
- 复检判据同 032（任何非 0 项即不再修改、按 fail 处理）；本期 033-3 复检全 0，未触发。

重做计数口径与 021–032 一致：首检判 fail 前的产出调整记于 QA.md"生产期迭代"，不计重做；"一次重做"＝判 fail 后只允许一轮修改；事实订正复渲单列、不计重做，但须在 QA.md 显著注明订正者与前席初版的错误。**本期教训**：(1) 多值对照表（基线 → 处理 → 加强）的表头必须写全三段，否则制作时极易把加强组的值记到处理组——033-3 的 7 处错误里 3 处由此而来；(2) 接手他人半成品时，"QA.md 写着通过"只说明版面过了，数字仍须从原文重新对一遍；(3) 把论文里的参数写成图示前先核对量纲（方向角 ≠ 旋转角），图形会把文字误译放大。

## 账目（reel/README.md 与根 README.md）

- 上期表行 90（本期重新实点：`grep -c '✅ ready'` = 90；`git ls-files reel | grep -c poster.png$` = 90；git 已跟踪 reel/<pid>/ 目录 = 90；目录实点不含 4 个 QA-fail = 90），目录与表行一致。
- 本期：表行 90＋3＝**93**；目录实点（不含 4 个 QA-fail 遗留目录）90＋3＝**93**，两处一致。reel/README.md 头部 "90" → "93"、"72 张来自增量 run" → "75 张"、033 期盘点句追加、"选择与制作"追加 033 条目、成品表新增 3 行。根 README.md 头部追加 "11 P3-confirmed (5 new 12-08 … + 3 new 12-07 … + World as Interface / KARD / CaAP) → +3 posters (selection-033)"、"90 posters" → "93 posters"。
- 下期备选：**2612.08956 LoopVLN**（档位待 lead 裁定）、**2612.10501 e2RUA**（触发条件见上表）；巡检新写入四篇为下期新进；其余按上表。

## 交付与未动项

- 新增：`reel/2612.09771/`、`reel/2612.10533/`、`reel/2612.10332/`（各含 poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore:193 保留本地；033-3 的四个成品与两份记录为订正后版本）、`selections/selection-033.md`、`reel/README.md`（头部、3 新行、033 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`inbox/` 相关未跟踪 / 删除 / 预删文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具（本期只读使用、未改）；批文件与 `l2-queue*` 共享账本未改（correction 0、核对小注只记于本文件）；巡检并发写入的 `batches/`、`materials/`、`progress.md` 未改。
- 工具目录：前席 /tmp/s033reel（本席只读使用、未改）；本席 /tmp/s033handoff（隔离副本 /tmp/s033handoff/scratch 与 baseline、三目录备份 /tmp/s033handoff/backup、文本测量 measure.py、订正脚本 fix10332.py、运行脚本 run10332.sh / run_real.sh）。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；缓存缺图体、§2 与附录，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
