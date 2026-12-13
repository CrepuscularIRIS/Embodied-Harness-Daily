# Selection 037 — Embodied 滚动选题（2026-12-13）

- 执行模型：glm-5.4[1m]（论文雷达日班单席 Subagent；无图像输入）。
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：**9 篇，全部是再评估篇，没有一篇新进首读**（班首实点与简报一致）：最新一条 L2 记录均为 P3 / confirmed / to_l3；批文件 mtime 12-11 13:06（inc-l2-39 的 SafeHive、inc-l2-40 的 PhysHow）、12-10 09:25（inc-l2-38 的 RoboExam）、12-09 09:33（inc-l2-35 的 CoEvoDAgger）、12-08 09:17 / 09:18（inc-l2-33 的 LoopVLN、inc-l2-34 的 e2RUA）、12-07 09:28（inc-l2-31 的 Genie、AgentHOI）、12-07 10:01（inc-l2-24-rev2-40568 的 LabApprentice rev2），均在 7 天内；git 已跟踪的 reel/<pid>/ 均不存在；9 篇均无 .full.txt，节选缓存 mtime 与 036 期逐篇相同（16165 12-11 09:14、17324 12-11 09:15、15228 12-10 08:44、13474 12-09 08:43、10501 / 08956 12-08 08:44、06958 / 07435 12-07 08:44、40568 12-01 09:16）——**自上期起原文材料一个字节都没有变**。
- 池内无新输入：本班期间批文件无新写入；lead 对 LoopVLN“双环是否只是操作 → 导航的移植（Q2 → vertical_port / P1）”仍未裁定（progress.md 无裁定记录）；未联网（红线），无法确认 arXiv 有无 v2。
- 老积压：默认不纳入。简报记 58 篇；本席按 036 期同口径（最新 L2 为 P3 / confirmed / to_l3、未发布、批文件 mtime ≥ 7 天）实点 61 篇，其中 q4=fits 58、q4=partial 3——与简报的差是否即这 3 篇，本席未核对口径，如实记两数。
- 结果：**入选 0 / 发布 0 / fail 0 / correction 1**。ready 保持 **102**（成品表行 102、git 已跟踪 reel/<pid>/ 目录 102，两处一致）。本期没有制图，没有重做。

## 为什么终选 0

1. **没有一篇出现能解除上期让位理由的新读数。** 缓存未变，本期的“新读数”只能来自对同一份缓存更细的读。本席逐篇重读（方法与实验节整段读、上期理由所引原句逐句重新定位），9 篇里 7 篇的原句原样在、无新增内容；落选次数最少的 SafeHive 与 PhysHow 各读出若干上期没记的细节，方向都是让让位理由更硬，没有一条是反方向的。
2. **不得原样翻案。** 翻案须有新理由。无 v2、无新 L2 记录、无 lead 裁定、无补缓存的情形下把 SafeHive 或 PhysHow 选进来，就是上期落选理由一字不改地翻案。
3. **按“落选次数最少、理由最接近可解除”排序逐篇回答“解除没有”：**
   - SafeHive（1 次）：上期三条理由——成果数字都是图读约数；风险预测器误报 / 漏报未校准、无“有记忆、无风险门控”对照；真机只有一条序列——本期逐条对原文重核，三条都还在；新读出的是“缓存里根本没有结果表（Table III 表体被截）、真机上 Vio 优势不是每个任务点都成立”。
   - PhysHow（1 次）：上期理由——验收检查与被验收物由同一 agent 编写，审计只覆盖 34 个环境，下游每条件 5 次。本期在 §4.1 Metrics 读出审计的构成：物理 / 有效性两轴是把 agent 写的检查再跑一遍，视觉保真两列是 GPT-6 Astra 换序判定，论文自述无人工检视。L2 把它记作缓解项，与原文不符，记 correction C-037-1 退回 Sol。
   - CoEvoDAgger（3 次，连任下期首选备选）：全篇仍无方差（种子 / 标准差 / 置信区间 / 多次运行的检索只命中一句演示生成的 seeds），Limitations 原句仍在，与 033-3 同主卡。
   - 其余 6 篇（RoboExam 2 次、LoopVLN / e2RUA 4 次、Genie / AgentHOI 5 次、LabApprentice 11 次）：上期理由所引原句本期逐句定位到，无一松动；LoopVLN 的档位仍待 lead 裁定，本席不得自行翻案。
4. **不为凑数。** SELECTION.md 允许候选池为空、允许少于 9；本期没有一篇的“新理由”够得上翻案，终选 0 并把账记全。

## 候选总账（9 篇，全部再评估）

| paper | L2 判断（q3 / q4 / 卡 / 族） | 与上次落选相比，原文核对是否出现新读数 / 新理由 | 决定 |
|---|---|---|---|
| 2612.16165 SafeHive | capability / fits / harness_memory_skill_reuse + external_verification_control（F5 / F2） | **无解除理由的新读数；有 4 条加固的读数。** (a) 缓存里没有任何结果表：Table I 是记忆图可视化，Table II 是节点 / 边精确率召回率（100.0 / 91.9、73.7 / 93.3），Table III（token 与延迟）表体在缓存末尾被截成 “[...]”——仿真三个场景、真机序列、Fig. 7 消融的全部成果数字只以“约”值出现在正文里（“reaching approximately 0.97 on both metrics while maintaining zero Vio”；Rag-Reuse “lower final Vio of approximately 0.27”对 SaP / CoT / Base 的 ≈0.33；Laundry-Loading SR_L≈0.69、Vio≈0.11 对 SaP ≈0.55、≈0.22，SSR_L≈0.57 对 ≈0.55）。(b) 真机上 Vio 优势不是每个任务点都成立：原文 “its Vio is not uniformly lower at every task index: the variant without graph memory records no violations over the first four tasks, while also exhibiting the lowest SR_L and SSR_L”——去图记忆的变体前四个任务零违规（完成也最少），上期没记这条。(c) 变体清单重核：single-layer graph、image buffer、w/o state annotation（关掉预测器写的语义状态标注、保留分层图）＋基线里的 “Ours w/o graph”（去整张图、预测器只看当前自我中心观测）；仍然没有“有记忆、无风险门控”的一臂；预测器的误报 / 漏报率仍没有数（全文只在图质量一节提到记忆图的边 “may contain false-positive predictions”，那是图的质量，不是预测器的误报率）。(d) GPT-4o 只在 §IV-A-2 给 SLAM 语义图生成框处具名（“we utilize a VLM (GPT-4o) to generate bounding boxes”），规划器骨干仍未具名（§IV-B / §IV-C 不在缓存）。不变的：仿真十次随机种子带标准差；真机 “There are 6 sequential tasks”，无次数；节点受预定义物体类别约束；消融里唯一的精确数是去状态标注 Vio 0.11 → 0.20。 | 落选（第 2 次） |
| 2612.17324 PhysHow | capability / fits / external_verification_control + code_policy_trial_revision + harness_self_optimization + harness_memory_skill_reuse（F2 / F1） | **无解除理由的新读数；读出 1 条更硬的理由并记 correction。** §4.1 Metrics 原句：“Physics ( Pass ) checks nominal completion, initial stability, contact penetration, and physically driven motion; Task validity tests whether predicates reject verified invalid outcomes ( Reject ) and whether expert policies solve perturbed starts ( Solve ); Visual fidelity uses order-swapped GPT-6 Astra [High] judgments to score object ( Asset ) and scene ( Scene ) realism.”——Table 1 的物理通过 / 拒判 / 扰动可解三列是把 agent 写的验收检查再跑一遍，资产保真 / 场景保真两列（PhysHow 97.9 / 85.4）是模型判定；全文自述 “so environments are verified without human inspection”“without per-environment human inspection”。L2 把 §4.1 记作“独立于合成回路的作者审计”并列为缓解项，与原文不符（见 C-037-1）。不变的：同骨干有无验证回路 58.3 → 91.7、30.0 → 91.7；真机 “Across five trials per condition”；经验迁移 25.0% → 37.5%（两个模型、12 个未见任务）；缓存无 Limitations 与附录。 | 落选（第 2 次）＋ correction C-037-1 |
| 2612.15228 RoboExam | judgment / fits / harness_effect_evaluation + planner_composes_code_and_policies（F1 / F2） | 缓存 12-10 08:44 未变。上期理由所引原句重新定位：与 e2RUA 共用 24 任务 × 5 条件套件；“We review 261 forecasting calls from 104 episodes, labeled by an AI assistant.”“Two human reviewers independently labeled the forecast visuals in a stratified sample of 85 calls ( κ=.39 ; Sec. E.5 ).”；第二个 VLM “Blank and GT attain 2/58 and 7/58 among complete pairs ( exact McNemar p=.125 )”。**新读数：无。** 核对小注：L2 与 036 期写的“人工复核 κ=.39”偏简——κ=.39 是两位人工标注者在 85 次调用的分层样本上的一致性，不是 AI 标注对人工的一致性；方向相同（人工核对很薄）。 | 落选（第 3 次） |
| 2612.13474 CoEvoDAgger | capability / fits / learner_state_teacher_correction + external_verification_control + harness_self_optimization + offline_harness_distillation（F2 / F5） | 缓存 12-09 08:43 未变。以 seed / standard deviation / confidence interval / ± / three runs / repeated 检索全文，只命中演示生成一句（“writes programs that generate demonstrations for new seeds”）——训练与评测无方差。Limitations 原句仍在：“CoEvoDAgger relies on simulator snapshots and exact replay, so a real-world task must first be reconstructed as a digital twin before the teacher can correct it.”，另有 “Our experiments cover two DAgger rounds with a single student architecture”。**新读数：无。** 与 033-3（2612.10332 Code as DAgger）同主卡。 | 落选（第 4 次），仍列下期首选备选 |
| 2612.08956 LoopVLN | capability / fits / trained_vlm_vla_hierarchy + external_verification_control + planner_composes_code_and_policies（F1 / F2） | 缓存 12-08 08:44 未变。原句重新定位：“Each variant in Tabs. 6 and 6 is evaluated once on OpenNav-100.”；“Removing execution checks drops SR by 8.0 points ( 70.0% SR, 55.1% SPL), whereas withholding only the report yields three fewer successes in this comparison ( 75.0% SR, 59.0% SPL, 7.1 calls).”（单次）；进目标半径后停在外围 19 / 83。**新读数：无。** lead 仍未裁定双环是否为操作 → 导航的移植，档位悬置，不得翻案。 | 落选（第 5 次） |
| 2612.10501 e2RUA | judgment / fits / harness_effect_evaluation + observe_act_interface + harness_self_optimization（F1 / F2） | 缓存 12-08 08:44 未变。原句重新定位：“82 of 100 episodes end at control or step budgets”；留出 “on 25 cases per executor from five tasks excluded from refinement”；“approaches the official GPT-6 Astra result, 27.1 vs . 35.9 in progress”。**新读数：无。** 与同套件的 RoboExam 本期一起落选，没有一篇是被另一篇按“最多选一”挤掉的。 | 落选（第 5 次） |
| 2612.06958 物体指代条件化（Genie） | capability / fits / observe_act_interface + planner_composes_code_and_policies + harness_memory_skill_reuse + harness_self_optimization（F0 / F1） | 缓存 12-07 08:44 未变。原句重新定位：“Each is trained separately for its input and execution configuration.”；“Appendix B describes the task configurations, manipulation requirements, and evaluation procedures.”（附录不在缓存）；“each result is averaged across groups of trials”（每组几次未在正文）。**新读数：无。** | 落选（第 6 次） |
| 2612.07435 AgentHOI | capability / fits / harness_memory_skill_reuse + harness_self_optimization + planner_composes_code_and_policies（F1 / F3） | 缓存 12-07 08:44 未变。原句重新定位：“Acquisition runs in simulator copies initialized from the current state while the task is paused.”；成功率 “as mean ± SD over three runs”。**新读数：无。** 库内没有人形论文（机制上是加分），但四个任务里只有一个超出 SD、获取靠从当前状态初始化的仿真副本，理由不动。 | 落选（第 6 次） |
| 2611.40568 LabApprentice rev2 | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse（F2 / F1） | 缓存 12-01 09:16 未变（rev2 批文件 12-07 10:01）。Limitations 原句重新定位：“Each condition was run once, so each control ratio rests on a single pair of runs, and the controls ran after the runs with the store.”“The study used one bench, one operator and one model.” q4 仍 partial（每条件单次是论文固有设计）。**新读数：无。** | 落选（第 12 次） |
## 与现有 102 张 ready 的机制重复压力（按若入选会加到哪里记）

- 口径同 036 期：入库后卡数 external_verification_control 36、observe_act_interface 34、harness_effect_evaluation 30、planner_composes_code_and_policies 15、code_policy_trial_revision 14、harness_memory_skill_reuse 11、harness_self_optimization 9、privileged_teacher_supervision 9、offline_harness_distillation 7、learner_state_teacher_correction 6、harness_native_rl 6、trained_vlm_vla_hierarchy 4；族 F2 49、F1 44、F3 33、F0 32、F4 24、F5 13。
- 机制重复实点（在 102 行成品表里按主题词检索）：终身 / lifelong 0 张、风险预测 0 张、图记忆 1 张（2611.12409 场景图面可达性）、湿实验 0 张、双环 0 张、人形 0 张。也就是说 SafeHive、LabApprentice、LoopVLN、AgentHOI 的机制在库内没有同题——这是覆盖面上的加分，本期让它们的**不是**重复压力，而是证据链（见图读约数、每条件单次、档位悬置、获取靠仿真副本）。
- 若入选会加厚的卡：SafeHive → harness_memory_skill_reuse 11 → 12、最厚的 external_verification_control 36 → 37、最厚的族 F2 49 → 50、薄族 F5 13 → 14；PhysHow → external_verification_control 36 → 37、code_policy_trial_revision 14 → 15、harness_self_optimization 9 → 10、harness_memory_skill_reuse 11 → 12；CoEvoDAgger → learner_state_teacher_correction 6 → 7 等，且同题主卡已在库（033-3 2612.10332）；RoboExam / e2RUA → harness_effect_evaluation 30 → 31；LoopVLN → 薄卡 trained_vlm_vla_hierarchy 4 → 5；Genie → observe_act_interface 34 → 35 等四张卡各 +1；AgentHOI、LabApprentice → 各加厚三张卡。
- 本期入库 0 张，以上卡数与族数一律不变。

## 原文核对（全部 9 篇）

本席用 python 整行读 research/fulltext/<pid>.txt（read 工具会截断长行），不把整篇缓存读进上下文，只按上期理由所引句子定位、再读所在节：

- 2612.16165：读了摘要、§III、§IV 开头与 §IV-A-1 至 IV-A-3（只扫带数字与模型名的句子）、§V-A-1/2/3、§V-B（Vase-Filling、Rag-Reuse、Laundry-Loading 三段）、§V-C 全段、§V-D 中 Table I / II 相关句、§V-E、§V-F、§VI。L2 两条 facts 与 biggest_gap 与原文一致（仿真终值 ≈0.97、Vio=0；Laundry-Loading SSR_L≈0.57 对 ≈0.55；真机 Vio≈0.10 对 ≈0.50；边精确率 73.7%；三个消融变体与 Ours w/o graph）。**无实质错误**；4 条加固的读数与新读出的细节见总账。指标口径补记：SR_L、SSR_L、Vio 都是累计值、分母为 N（Eq. 2）；每任务规划上限 H=80，检索 k=2，IoU 0.25。
- 2612.17324：读了摘要、§3.1–3.3 带数字与检查条件的句子、§4.1 全段（Setup、Metrics、Table 1）、§4.2–4.5 关键句、§5。L2 的 Table 1 与真机数字与原文一致；**L2 对 §4.1 审计的表述与原文不符**，记 C-037-1。
- 2612.15228、2612.13474、2612.08956、2612.10501：上期理由所引原句本期逐句重新定位到（原句见总账）；L2 记录转储核对，除 15228 的 κ 一处表述偏简（核对小注，见总账）外无新错。
- 2612.06958、2612.07435、2611.40568：三篇缓存自上期未变，本期按上期理由逐句定位复核，理由仍成立；L2 记录转储核对无新错。
- 核对小注（不改记录、不计 correction）：(1) 15228 的“人工复核 κ=.39”应为“两位人工标注者在 85 次调用的分层样本上一致性 κ=.39”；(2) 16165 的 GPT-4o 是语义图建框用的 VLM，不是规划器骨干，L2 写“规划器骨干在缓存中未具名”无误，引用时别把两者混了；(3) reel/README.md 首句仍写“经 Opus 5.5 原文核对并完成实际视觉 QA”、表内状态列写“QA passed”，与 glm-5.4[1m] 及 pending_visual_qa 不符，是既有文字，036 期已提请 lead 裁定，本席沿用未改。

## correction 条目

- **C-037-1 · 2612.17324 PhysHow（inc-l2-40）**：L2 的 biggest_gap 把 F2 疑虑（验收检查与闭环专家由同一 agent 写）的缓解项记为“(3) §4.1 有独立于合成回路的作者审计，且同骨干下有无验证回路的差异被隔离（Opus 5.5：58.3→91.7 物理通过，30.0→91.7 多场景可解）”，并把“审计由 LLM 判定且无人工复核”留作附录才能回答的收窄条件。缓存 §4.1 Metrics 原文已回答：物理（Pass）与任务有效性（Reject / Solve）两轴是把 agent 写的验收检查再跑一遍，视觉保真（Asset / Scene，Table 1 的 97.9 / 85.4 两列）由 GPT-6 Astra 换序判定，论文自述 “so environments are verified without human inspection”“without per-environment human inspection”——§4.1 没有独立于 agent 所写检查的审计，也没有人工检视。**修订建议**（退回 Sol 单篇修订，本席不改批文件）：缓解项 (3) 改写为“§4.1 的评估＝agent 所写检查的程序化复算＋GPT-6 Astra 换序视觉保真判定，无人工检视”；同骨干有无验证回路的差（58.3 → 91.7、30.0 → 91.7）仍可作为“通过自动验收的比例”的实测差保留，但按 L2 自设条件把能力主张收窄为“可规模化合成通过自动验收的环境”，“500 个 verified 环境”的 verified 读作“通过自动验收”；problem_tier / evidence_status / next_action 是否维持 P3 / confirmed / to_l3 由 Sol 复核（本席意见：就“环境合成质量”这一主结论 P3 可维持，Q4=fits 的依据应改述）。
- 其余 8 篇 L2 经原文核对无实质错误，correction 0；核对小注 3 条见上。

## 池子评估（供总控决定 park 与回池触发条件）

| paper | 建议 | 回池触发条件（与 036 期相同，本期无一被原文命中） |
|---|---|---|---
| 2612.13474 CoEvoDAgger | 仍留当日池作下期首选备选（12-16 班后滑出） | v2 给 ≥3 训练种子与区间，或真机每格 ≥20 次 |
| 2612.16165 SafeHive | 留当日池作备选（12-18 班后滑出）；滑出后不自动 park，等 v2 | v2 报风险预测器的误报 / 漏报率并加“有记忆、无风险门控”对照；真机给每任务试验次数与 ≥3 次运行；规划器骨干具名；结果给表而不只是图 |
| 2612.17324 PhysHow | 留当日池作备选（12-18 班后滑出）；先由 Sol 按 C-037-1 单篇修订 | 附录补缓存，且审计由人工或独立于 agent 所写检查的脚本执行并覆盖全部环境；下游经验迁移与真机给 ≥20 次与区间 |
| 2612.15228 RoboExam | 留当日池作备选（12-17 班后滑出），与 e2RUA 绑定二选一 | v2 给 ≥3 次运行与区间、第二个 agent 的完整回放 |
| 2612.08956 LoopVLN | 留当日池作备选（12-15 班后滑出） | lead 对“双环是否只是操作 → 导航的移植（Q2 → vertical_port / P1）”给出裁定；或 v2 给多次运行消融与 DONE 误报率 |
| 2612.10501 e2RUA | 留当日池作备选（12-15 班后滑出）；滑出后不自动 park，等 v2 | v2 在 H_5 上重做能力–执行配对分析并给方差 |
| 2612.06958 Genie · 2612.07435 AgentHOI · 2611.40568 LabApprentice | 12-14 班后滑出后建议 park（40568 每条件单次是论文固有设计） | 同 033–036（App. B / F / G 补缓存且同策略对照；v2 ≥3 次运行且多数任务超出 SD；v2 给重复运行与对照在前的受控比较） |

- 说明：“park / 回池”是 next_action 字段，应由 Sol 或总控改批文件，本席只给建议。
- 池子预警：明日（12-14）班若无新进，池里还是这 9 篇，且是 Genie / AgentHOI / 40568 在池的最后一天；LoopVLN / e2RUA 12-15 班后滑出；CoEvoDAgger 12-16；RoboExam 12-17；SafeHive / PhysHow 12-18。
- 下期备选：**2612.13474 CoEvoDAgger**（上期首选备选，本期第 4 次让位）、**2612.16165 SafeHive**、**2612.17324 PhysHow**（待 C-037-1 修订）、**2612.15228 RoboExam**（与 e2RUA 同套件二选一）、**2612.08956 LoopVLN**（档位待 lead 裁定）、**2612.10501 e2RUA**。若明日仍无新进且无裁定，按本期同样的理由仍是 0，不为凑数。

## 账目（reel/README.md 与根 README.md）

- 上期表行 102（本期班首实点：“✅ ready” 102 行、pid 无重复；git 已跟踪 reel/<pid>/ 目录 = 102），目录与表行一致。
- 本期：表行 102＋0＝**102**；目录实点（不含 4 个 QA-fail 遗留目录）102＋0＝**102**，两处一致。reel/README.md 头部“当前 102 张”“84 张来自增量 run”不变，036 期盘点句后追加 037 期一句，“选择与制作”追加 037 条目，成品表不加行。根 README.md 漏斗行追加 “9 P3-confirmed (re-evaluation only …) → +0 posters (selection-037)”，“102 posters” 不变。

## 交付与未动项

- 新增：`selections/selection-037.md`（本文件）。
- 改动：`reel/README.md`（头部 037 期一句、“选择与制作” 037 条目）与根 `README.md` 头部漏斗行一处。成品目录未新增、未改动。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`AGENTS.md`；`inbox/` 相关未跟踪 / 删除 / 预删文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具；批文件与共享账本未改（correction 1 条只记于本文件，退回 Sol）；巡检并发写入的 `batches/`、`materials/`、`corpus/`、`queue` 未改。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（未查 arXiv 新版本、未补缓存）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
- 收工自检：本期无制图，(a) 渲染前修正回填、(b) QA 读数复跑两项不适用；(c) 重做次数与 fail 数均为 0。
