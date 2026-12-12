# Selection 036 — Embodied 滚动选题（2026-12-12）

- 执行模型：glm-5.4[1m]（论文雷达日班单席 Subagent；无图像输入）。**前席上下文耗尽中断，本席接手收尾**：前席留下两张成品（036-1 有 SOURCE.md、036-2 没有，两张都没有 QA.md，均未 git add）与第三张的一份只在 /tmp 的草稿（渲染过、预检过三次、没做首检）；selection / README / commit 都没做。接手核对结论见下节。
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：12 篇 P3 / confirmed / to_l3（班首实点与简报一致：批文件 mtime 12-11 13:06（inc-l2-39 的 SafeHive，inc-l2-40 的 CodeScaff / OpenSauce / PyRUA-Coder 1.0 / PhysHow，5 篇）、12-10（inc-l2-38 的 RoboExam）、12-09（inc-l2-35 的 CoEvoDAgger）、12-08（inc-l2-33 的 LoopVLN、inc-l2-34 的 e2RUA）、12-07（inc-l2-31 的 Genie、inc-l2-32 的 AgentHOI、inc-l2-24-rev2-40568），均在 7 天内；git 已跟踪的 reel/<pid>/ 均不存在；12 篇均无 .full.txt，节选缓存 mtime 12-01 09:16 – 12-11 09:14；本班期间批文件无新写入）。**本期以 12-11 新进 5 篇为主**（本席首读）；其余 7 篇重选须有新理由，逐篇重核后均无。
- 池外变化：2612.05553 World as Interface 已于 12-11 班后滑出 7 天窗口成为老积压（滑出后不自动 park，等 v2）；老积压本席按“滚动 run 批文件 mtime ≥7 天、to_l3 / confirmed、未发布”实点 61 篇（含 4 个 QA-fail 遗留目录对应的 4 篇；035 记 60，05553 滑出后 61），默认不纳入。
- 结果：**入选 3 / 发布 3 / fail 0 / corrections 0**。三张程序化实检 + pending_visual_qa：036-1、036-2 前席留成品，本席核对数字无误、订正表述与配色后首检，实测对比度一项不过，各重做 1 次后通过；036-3 由本席接手草稿做完，首检通过、重做 0 次。成品表行 99 → **102**；目录实点（不含 4 个 QA-fail 遗留目录）99 → **102**，两处一致；头部同步。

## 接手核对（前席已完成部分）

- 前席留下：`reel/2612.17072/`（poster.html / pdf / png 09:11，SOURCE.md 09:14，无 QA.md）、`reel/2612.16912/`（成品 09:24，无 SOURCE.md、无 QA.md），均未 git add；/tmp/s036reel/ 下是前席工具链（make1–3.py、hlp36.py、全套 QA 脚本、pal1–3.json、facts 摘句与预检日志），另有第三张 2612.17172 的草稿（draft 目录，09:54–09:58，从未拷进仓库）。
- **独立复跑**：用前席的 make1.py / make2.py 重新生成两份 HTML，与仓库里的旧 poster.html 逐字节相同（生成脚本就是成品的来源）；前席预检日志（17072 r1a 09:11:34、16912 r2b 09:25:18）几何项全 0，块位与本席终检相同。
- **2612.17072（036-1）——该发，订正后重做一次**：SOURCE.md 数字表 80 行逐行回缓存定位全部命中；成品上的数字、谁对谁、哪一档、哪一列逐条对原文无误，标题照缓存首行未缩写。问题两处：(1) 两句措辞与原文有出入——右页“同一套能力，由目标平台的开发者写一次”（原文两侧列的是各自平台的能力与假设，§3.3 第 4 步、§3.4 第 2 步）、左页“位姿由程序现场感知”（§4.3 原句是 perceives the current scene）→ 改；(2) 前席套件只查调色板里声明的颜色对，成品上实际有三对“文字色×底色”低于 4.5（13 组去向图浅红格上的白色组号 2.67、源 / 目标环境 MCP 条第二行 4.28 / 4.25），前席预检没有报出；调色板声明也不全（非调色板色最高 1.906%）。按规则记首检未过 → 一轮修改（配色 3 处＋调色板补齐）→ r2 全 0。**重做 1 次（本席用掉）**。
- **2612.16912（036-2）——数字无错，缺 SOURCE.md 与 QA.md，补完并重做一次后该发**：本席补写 SOURCE.md（数字表 59 行，每行附原文摘句与位置，逐条检索命中）；成品上的数字（Table 1–6、三级台阶）逐格对原文无误。通读导出文本回查原文改正 7 处表述与 1 处版面（§01 A2 框第二行右端贴框，间隙 0 css px → 10 css px）；首检实测对比度一项不过（§01 A1–A3 框第三行 4.04）→ 一轮修改 → r2 全 0。**重做 1 次（本席用掉）**。
- **第三张**：前席草稿选的是 2612.17172 PyRUA-Coder 1.0（lead 交接简报只列了前两张）。本席逐数回原文核对后认同它值得做（不是凑数，理由见“为什么是这 3 篇”），接手做完；草稿里 3 处表述（“回合”与“轮”混用两处、一处笔误）在生产期改掉，记于该篇 QA.md；首检通过，重做 0 次。

## 候选总账（12 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2612.17072 OpenSauce | capability / fits / harness_memory_skill_reuse + code_policy_trial_revision + observe_act_interface（F3 / F1） | **入选（036-1）**：让一个操作任务在机器人上可靠跑起来要几天到几周的写代码、测试、调试；换一台机器人、相机或场景，学习型做法通常还要新的目标示范和 GPU 微调。OpenSauce 让 coding agent 在源平台开发完任务后把做法蒸馏成一份任务技能（策略、失败模式、适用条件、抽象参考代码），冻结后交给目标平台的 coding agent 经环境 MCP 适配成一个程序，不采示范、不训模型。同一 agent（gpt-6.1-sol）、同一目标环境 MCP、同一预算下比有无技能：sim-to-sim 9 组平均测试成功率 41.1% → 93.3%、适配时间 831 s → 553 s（−33.5%）、token 3.50M → 1.83M（−47.7%）、成本 $0.80 → $0.44；sim-to-real 4 组 30.0% → 89.4%；real-to-real 4 组 30.0% → 94.4%。首次成功之后：从零开发的程序 13 组里 8 组过半测试回合失败、12 组至多 60%，带技能 11 组达到 80% 以上；真机 Gen PnP 8 个物体 × 5 次成功 24 / 40 → 39 / 40。RoboDojo → RoboSuite 三任务上蒸馏技能 100%（API 成本 $0.88）对每任务 1,000 条示范训出的 π0.5 61.3%（$192），LIBERO → LIBERO-Plus 扰动下 83.3% 对 70.7%。边界：每任务 5 次测试（LIBERO 10 次）、每任务只适配一次、没有方差；真机成功由实验者现场判定、未写是否盲评；只评“同类任务换平台”，没有“无对应技能的新任务”一档；适配模型只有 gpt-6.1-sol（§4.4 低价模型结果不在缓存）；对 VLA / WAM 的比较在信息与预算上不匹配（对方每任务 1,000 条示范，己方每任务 5 次测试）；§4.5 蒸馏研究数值不在缓存。 |
| 2612.16912 CodeScaff | capability / fits / teacher_seeded_sparse_rl + learner_state_teacher_correction + privileged_teacher_supervision（F4 / F1） | **入选（036-2；lead 已裁定范围内：coding agent 只在仿真里写并修订脚手架程序，监督链起点是 agent 写出的程序）**：coding agent 写的操作程序靠精确物体位姿，抓取打滑或物体意外移动就难以恢复；从零做 RL 能学会恢复，但复杂任务要大量交互。CodeScaff 让 agent 只写“按计划走能成”的程序，在仿真里跑出成功轨迹，从中取重启状态与引导动作给 RL 当临时脚手架，训出会用特权位姿的 RL 教师，再用教师纠正教只看相机的学生。三级各有同条件对照（物理随机化）：同预算、同 1,024 个留出初始位形下，Tool Hook 上从零 RL >786M 步仍 0.0%，加脚手架 265M 步到 97.9%；Carry 上 >1,966M 步 0.0% 对 718M 步 91.6%。十个任务上拿到精确位姿的原程序 21.9% 对教师 95.9%。学生只模仿 60.7% 对加教师纠正 84.2%；同等标签数与更新次数的 Matched BC 在 Ring Hang 57.0% 对 85.2%、Tool Hook 49.2% 对 65.6%；教师把物体留在视野里的奖励使学生 5.5% → 33.6%（Tool Hook）、7.0% → 76.6%（Microwave）。边界：原文未报重复训练与种子方差；从零 RL 的对照只在 Tool Hook、Carry 两个任务上；Q-filter 的增益只在 Carry 上看得见（Tool Hook 上去掉它反而更快到阈值，97.5% 对 97.9%）；学生仍低于教师（84.2% 对 95.9%）；教师的纠正并入训练前没有验证或筛选；Fig. 9 真机逐任务数值与 §III-C 末段、§III-D 不在缓存。 |
| 2612.17172 PyRUA-Coder 1.0 | capability / fits / observe_act_interface + offline_harness_distillation + harness_native_rl + planner_composes_code_and_policies（F5 / F1） | **入选（036-3）**：PEAR 这类按末端目标动作的机器人代理每动一步前先写约 3,000 token 的文字推理，轮数多、上下文越滚越大；只写代码的策略换到没见过的机器人上会重复失败的代码格，或过早宣布成功。PyRUA-Coder 1.0 把推理缩成写在代码行里的语义注释（Residual Contextual Reasoning），27B 开源模型只在仿真里后训练（先蒸馏、再多仿真在线 RL），一个 12 函数 Robot API 走到底。同数据、同配方、只差训练前删不删注释的两版 SFT 检查点：未见基准 RoboTwin 2.0 42.0% → 48.6%、RoboLab-120 40.4% → 52.5%，域内只差约 1 个点；重复循环率 12.7% → 0.4% 与 35.8% → 3.3%；代价是每次回复长 52–85%、每回合生成 token 多 13–66%，省的是调用数（30–51% / 10–25%）。底座 → SFT → RL：RoboLab-120 20.0 → 52.5 → 61.2，RoboTwin 2.0 23.3 → 48.6 → 57.1。逐层拆感知栈（4 模型 × Full / −SAM3 / −Depth / −Calib）：27B 底座在 LIBERO-PRO 28.8% → 0.0%，GPT-6.2 Astra 81.8% → 77.6%——“弱模型需要更强的 harness，强模型用更少的感知层也能应付”。RoboTwin 2.0 零样本 57.1% 对 PEAR 12.2%，五个基准都更高、每回合生成 token 少 18–45 倍。边界：Table 4 只比 SFT 检查点，没有“不带注释＋RL”的结果；RL 之后两版差多少未报；真机实验一节与延迟测量不在缓存；Table 2 里 GPT 模型 high、底座 xhigh，不同配，未给回合数；对 PEAR 是完整系统对完整系统；训练只用 LIBERO 与 RoboDojo（1:1）。 |
| 2612.16165 SafeHive | capability / fits / harness_memory_skill_reuse + external_verification_control（F5 / F2） | 落选（首读）：开放世界的终身任务里，VLM 规划器把安全当作对当前观测的瞬时判断，先前遇到的危险在后续任务里被遗忘。SafeHive 用空间接地的分层图记忆（粗粒度地标建在 SLAM 语义图上、细粒度对象挂靠其上）与迭代检索在动作执行前预测风险并触发重规划。仿真（IS-Bench 改为自我中心 RGB-D、环境不复位、十次随机种子带标准差）：Vase-Filling 终值 SR_L≈SSR_L≈0.97、Vio=0，Rag-Reuse 终值 Vio≈0.27 对 ≈0.33；Laundry-Loading SR_L≈0.69、Vio≈0.11 对 SaP 的 ≈0.55、≈0.22，但 SSR_L≈0.57 对 ≈0.55；真机（Unitree B2 + Z1 + D455，厨房六个顺序任务）终值 Vio≈0.10 对 ≈0.50；记忆图边精确率 73.7%。让位理由：(1) 成果数字都是图读约数（原文 “reaching approximately 0.97 on both metrics while maintaining zero Vio”），最难的 Laundry-Loading 上安全成功只比 SaP 高约 0.02，优势集中在 Vase-Filling 与真机；(2) 风险预测器的误报 / 漏报率没有对真值或人工标注校验，也没有“有记忆、无风险门控”的变体，门控自身贡献未单独隔离；(3) 真机只有一条六个任务的序列，每任务试验次数与运行次数未写，安全目标在真机上如何判定未知；(4) 规划器骨干在缓存中未具名、单一骨干；(5) 图的节点受预定义物体类别约束（§VI：“current memory construction relies on predefined object categories and spatial relationships”），开放词汇未测；(6) 主卡 harness_memory_skill_reuse 在库 10 张、external_verification_control 36 张，族 F5 / F2 里 F2 是最厚的一族。回池触发：v2 报风险预测器的误报 / 漏报率并加“有记忆、无门控”对照；真机给每任务试验次数与 ≥3 次运行；规划器骨干具名。 |
| 2612.17324 PhysHow | capability / fits / external_verification_control + code_policy_trial_revision + harness_self_optimization + harness_memory_skill_reuse（F2 / F1） | 落选（首读；q2 = new_bottleneck；收录边界 lead 已裁 B 类，与 RoboDx / RoboSimReady 同口径保留）：在线操作指南只写做什么、不写背后的物理交互，物理任务没有软件那样可自动校验的 fail-to-pass 检查。PhysHow 让 coding agent 从指南编写场景配置、带安全约束的子目标谓词和状态相关的物理转换规则，按仿真诊断修订，直到环境通过检查——机器人不动则目标不达成、闭环专家在每个采样场景都达成。同骨干（Opus 5.5）有无验证回路：物理通过 58.3% → 91.7%、多场景可解 30.0% → 91.7%（12 篇指南）；22 个 GenSim2 任务上 90.9 / 100.0 / 91.8 对 0.0 / 0.0 / 42.7。六个前沿模型在 30 个环境各 3 场景上全任务成功率 12.2%–28.9%；经验库使 6-Astra 在 12 个未见任务上 33.3% → 41.7%、4-Hydrogen 16.7% → 33.3%；π0.5 在 200 个未见场景上 0.0% → 14.5%；真机插管每条件 5 次（“Across five trials per condition …”），带经验库的两个模型各 5 / 5、人工引导的 6-Astra 3 / 5、零样本 0 / 5。让位理由：(1) 目标谓词、检查与验收所用专家都由同一 agent 编写（§3.1），放宽检查即可通过；作者审计独立于合成回路，但只覆盖 Table 1 的 12＋22＝34 个环境，其余环境 “verified without per-environment human inspection”，审计中物理通过 / 拒判由谁执行在缓存中未说明；(2) harness 的只读锁、诊断、多场景验证只作整体对照，未逐项消融；(3) 两个骨干各跑一组任务、未交叉，每环境一次合成；(4) 下游证据样本很小——经验迁移的增益只有几个回合、无方差，真机每条件 5 次；(5) 主卡 external_verification_control 在库 36 张、是最厚的卡。回池触发：附录补缓存且审计由人工或独立脚本执行并覆盖全部环境；下游经验迁移与真机给 ≥20 次与区间。 |
| 2612.15228 RoboExam | judgment / fits / harness_effect_evaluation + planner_composes_code_and_policies（F1 / F2） | 落选（第 2 次；缓存 12-10 08:44 未变，上期六条理由本期逐句重新定位均成立）：24 任务 × 5 条件 × 5 例＝600 用例上，VLM 代理与策略总体 TSR 相近（13.7% 对 13.2%）而各擅一类，V-OOD 是三者最大的偏移；给混合 agent 加 ACWM 预测 +1.33 pp（CI [−2.17, 5.00]，p=.488）；decision replay 里原计划失败的 63 个点上 GT 视频只把局部目标达成从 5 提到 8，已知可执行修复的 21 个点上三次新运行 Blank 0 / 63、GT 1 / 63。(1) 与 e2RUA 共用同一 24 任务 × 5 条件套件，两篇最多选一——本期一篇都没选，两篇的证据都不如三篇入选稿直接；(2)“有 GT 也很少修正”主要来自一个混合 agent（DeepSeek-V4.1 Flash），第二个 VLM 只有 58 对完整回放，实现问题无法排除；(3) 每任务每条件 5 例、每用例单次评测；(4) 261 次预测调用由 AI 助手标注，人工复核 κ=.39；(5) T4 真机只评五个策略，没有 VLM agent 上真机；(6) 主卡 harness_effect_evaluation 在库 30 张，族 F1 / F2 是最厚的两族。回池触发：v2 给 ≥3 次运行与区间、第二个 agent 的完整回放；或与 e2RUA 二选一时另一篇先出。 |
| 2612.13474 CoEvoDAgger | capability / fits / learner_state_teacher_correction + external_verification_control + harness_self_optimization + offline_harness_distillation（F2 / F5） | 落选（第 3 次；缓存 12-09 08:43 未变，上期五条理由本期逐句重新定位均成立）：(1) 与 033-3 Code as DAgger 同属 agentic DAgger 恢复数据、主卡同为 learner_state_teacher_correction；(2) 没有任何方差——单一训练运行、无区间，对最强基线的 +2.5 / +4.3 pp（ID 41.5 对 39.0、OOD 45.3 对 41.0）在噪声量级；最终配方 WiSE-FT 在 Round-1 配方对照里保持 37.00，略低于基线 37.25；(3) 真机每策略每任务 10 次；(4) Limitations 原句仍在——“CoEvoDAgger relies on simulator snapshots and exact replay, so a real-world task must first be reconstructed as a digital twin before the teacher can correct it.”；(5) §III-E 截断、门控误报 / 漏报未计量。干净的消融链（“Correction success collapses from 81.8% to 11.2%”）仍在，仍列下期首选备选。回池触发不变：v2 给 ≥3 训练种子与区间，或真机每格 ≥20 次。 |
| 2612.08956 LoopVLN | capability / fits / trained_vlm_vla_hierarchy + external_verification_control + planner_composes_code_and_policies（F1 / F2） | 落选（第 4 次；缓存 12-08 08:44 未变）：“Each variant in Tabs. 6 and 6 is evaluated once on OpenNav-100”；去执行报告只少三次成功（“withholding only the report yields three fewer successes in this comparison ( 75.0% SR, 59.0% SPL, 7.1 calls)”，对照 78.0%），在噪声内；进目标区又停在外面 19 / 83 而 DONE 误报率未报。L2 自注未决——双环若只是操作 → 导航的移植，Q2 应改 vertical_port → P1，lead 尚未裁定，不得原样翻案。回池触发不变：lead 给出档位裁定且为 P3，或 v2 给多次运行消融与 DONE 误报率。 |
| 2612.10501 e2RUA | judgment / fits / harness_effect_evaluation + observe_act_interface + harness_self_optimization（F1 / F2） | 落选（第 4 次；缓存 12-08 08:44 未变）：能力–执行缺口在基线 harness 上测得（“82 of 100 episodes end at control or step budgets”），H_5 之后没有重做同一套 2D / 3D 配对分析；每版单次、无方差；留出只有 5 任务 × 5 例（“25 cases per executor from five tasks excluded from refinement”）；VLA / WAM 基线取自官方榜未重跑（“approaches the official GPT-6 Astra result, 27.1 vs . 35.9 in progress”）。本期与同套件的 RoboExam 一起落选，没有一篇是被另一篇按“最多选一”挤掉的。回池触发不变：v2 在 H_5 上重做配对分析并给方差。 |
| 2612.06958 物体指代条件化（Genie） | capability / fits / observe_act_interface + planner_composes_code_and_policies + harness_memory_skill_reuse + harness_self_optimization（F0 / F1） | 落选（第 5 次；缓存 12-07 08:44 未变，三句原文重新定位均在）：头条 78.67% 对 38.83% 是四种“完整工作流”的比较（“Each is trained separately for its input and execution configuration”），C1 → C5 累积配置 “does not isolate the contribution of each component”，LIBERO-Pro +49.6 是 “the joint effects of guidance-conditioned policy training and agent execution”；干净的一块仍是物体指代条件化（未见商品 92% 对 20%）。回池触发不变：App. B 每任务试验数、App. F / G 补缓存且给同策略下 agent 编排 vs 双系统对照。 |
| 2612.07435 AgentHOI | capability / fits / harness_memory_skill_reuse + harness_self_optimization + planner_composes_code_and_policies（F1 / F3） | 落选（第 5 次；缓存 12-07 08:44 未变）：同冻结控制器留出 79.0 对分阶段奖励程序 69.9 对单一奖励 latent 65.9，四个任务里只有 Shelf-50 明显高出（63.9 → 90.7）；获取依赖从当前状态初始化的仿真副本（“Acquisition runs in simulator copies initialized from the current state while the task is paused”）；真机为 “a 200 Hz motion-capture system”、演示无计数。回池触发不变：v2 给 ≥3 次运行且多数任务超出 SD，或部署可见的物体状态获取。 |
| 2611.40568 LabApprentice rev2 | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse（F2 / F1） | 落选（多期备选，自 026 期起连续在池、本期第 11 次；rev2 批文件 12-07 仍在池，缓存 12-01 09:16 未变）：Limitations 原句仍在——“Each condition was run once, so each control ratio rests on a single pair of runs, and the controls ran after the runs with the store. The study used one bench, one operator and one model.”；q4 仍 partial（每条件单次是论文固有设计）。回池触发不变：v2 给重复运行与对照在前的受控比较。 |

## 为什么是这 3 篇

- 三篇都是 12-11 新进、首读，都是 capability；族 F3 / F1、F4 / F1、F5 / F1 分开，主卡 harness_memory_skill_reuse / teacher_seeded_sparse_rl / observe_act_interface 各不同。
- **OpenSauce** 的归因干净：同一 coding agent（gpt-6.1-sol）、同一目标环境 MCP、同一预算，只差给不给这份冻结技能；仿真批次内开发种子与初始状态也相同。它把“第一次成功不算数”量成了数——13 组里从零开发的程序都成功过一次，之后 8 组过半测试回合失败；并且把“技能带得走、权重带不走”放在同一批源任务经验上对照（先训源任务再微调：−6.7 / +0.3 个百分点）。
- **CodeScaff** 的三级台阶各有一个同条件对照：同预算、同 1,024 个初始位形下的从零 RL；拿到精确位姿的原程序对会纠错的教师；同等标签数与更新次数的 Matched BC。按 L2 的结论口径写“名义计划程序足以当脚手架、RL 学会恢复、学生态纠正补上 BC 缺口”，不写成“critic 选择性模仿带来收益”（Tool Hook 上去掉 Q-filter 反而更快到阈值）。
- **PyRUA-Coder 1.0** 的主对照是同数据、同配方、只差训练前删不删注释的两版 SFT 检查点，未见基准上的 +6.6 / +12.1 点与循环率 35.8% → 3.3% 可以归给注释；逐层拆感知栈（4 模型 × 4 档）直接回答“harness 价值是否随骨干变”——主卡里 offline_harness_distillation（6 张）、harness_native_rl（5 张）是薄卡。
- **第三张的取舍**：池里值得做的第三篇是前席草稿选的 PyRUA-Coder 1.0，不是为凑数——它是首读的 P3 / capability，带来 F5 与两张薄卡，证据链（同数据同配方的消融＋跨骨干的感知栈消融）比其余候选都直接。同批的 SafeHive 数字为图读约数、风险门控未校准；PhysHow 的验收检查与被验收物同出一只手、审计只覆盖 34 个环境、下游每条件 5 次，主卡又是最厚的 external_verification_control。
- 老候选 7 篇：缓存自上期未变，上期落选理由所引原句本期全部重新定位到（原句见总账），无一篇具备“上期理由经原文核对不成立”的新理由，不翻案。LoopVLN 的档位问题 lead 仍未裁定。
- 版式：三张互不相同（双实验室对开页、脚手架立面图、批注页边本）。036-3 题头的“每轮 token 尺规”是两条横条的量级对比，与在库的数字条类题头同属一类，提请视觉 QA 一并看同质化（见“Reel 制作”）。

## 与现有 99 张 ready 的机制重复压力（入选 3 篇）

- 口径同 032–035：按各 ready 篇最新 L1 / L2 记录的 cards / families 实点（本席重新实点，99 篇与 035 期末数逐项一致）。入库前：external_verification_control 36、observe_act_interface 32、harness_effect_evaluation 30、planner_composes_code_and_policies 14、code_policy_trial_revision 13、harness_memory_skill_reuse 10、harness_self_optimization 9、privileged_teacher_supervision 8、offline_harness_distillation 6、learner_state_teacher_correction 5、harness_native_rl 5、trained_vlm_vla_hierarchy 4、sample_verify_select 4、multi_robot_llm_coordination 3、teacher_seeded_sparse_rl 2、on_policy_distillation_objectives 2、llm_symbolic_solver_planning 2；族 F2 49、F1 41、F0 32、F3 32、F4 23、F5 12。
- 入库后（102）：harness_memory_skill_reuse 11（＋17072 主卡）、code_policy_trial_revision 14（＋17072）、observe_act_interface 34（＋17072 副卡、17172 主卡）、teacher_seeded_sparse_rl 3（＋16912 主卡）、learner_state_teacher_correction 6（＋16912）、privileged_teacher_supervision 9（＋16912）、offline_harness_distillation 7（＋17172）、harness_native_rl 6（＋17172）、planner_composes_code_and_policies 15（＋17172）；external_verification_control 36、harness_effect_evaluation 30 本期不碰；族 F1 44（三篇都带，＋3）、F3 33（＋17072）、F4 24（＋16912）、F5 13（＋17172），F0 32、F2 49 不变。
- 如实记：三篇入选稿都带 F1，最厚的两族 F2 / F1 里 F1 又加了 3 张；但本期没有再加厚最厚的两张卡——external_verification_control（36）与 harness_effect_evaluation（30）。SafeHive、PhysHow、RoboExam、e2RUA 都会加厚前者或后者，是它们让位的理由之一。

## 原文核对（全部 12 篇）

本席用 python 整行读 research/fulltext/<pid>.txt（read 工具会截断长行），逐篇重读、逐数对 L2：

- 2612.17072：读完缓存（摘要、§1 末段、§3.1–3.4、§4.1–4.3、§4.4 开头）。L2 的数字与判断与原文一致；SOURCE.md 数字表 80 行的摘句逐个检索命中。成品数字逐条对原文：Table 2 三档六行、§4.2 的 8 / 12 / 11 与 Gen PnP 24 / 40 → 39 / 40、Table 3a 五行八列、Table 3b 三行四列均对。**无实质错误。**
- 2612.16912：读完缓存（摘要、§I、§III-A–III-C、§IV-A–IV-F、§V）。L2 与原文一致；本席写的 SOURCE.md 数字表 59 行逐条检索命中。Table 1–6 逐格核对；三级台阶（0.0 → 97.9、21.9 → 95.9、60.7 → 84.2）各是不同种类的对照，SOURCE.md 口径说明已分开。**无实质错误。**
- 2612.17172：读完缓存（摘要、§1–§4.3、§7）。L2 与原文一致；本席写的 SOURCE.md 数字表 65 行逐条检索命中。Table 1–5 逐格核对（Table 4 的差值一行为本席相减，海报表注写明）。**无实质错误。**
- 2612.16165：读完缓存（摘要、§I 末段、§III、§IV-A-1/2、§V-A–V-F、§VI）。L2 两条 facts 与原文一致（仿真终值 ≈0.97、Vio=0；Laundry-Loading SSR_L≈0.57 对 ≈0.55；真机 Vio≈0.10 对 ≈0.50；边精确率 73.7%）。**无实质错误。**
- 2612.17324：读完缓存（摘要、§3.1–3.3、§4.1–4.5）。L2 两条 facts 与原文一致（Table 1、Table 3、真机每条件 5 次）。**无实质错误。**
- 2612.15228、2612.13474、2612.08956、2612.10501：上期理由所引原句本期逐句重新定位到（原句见总账；LaTeX 的 \% 与“vs . ”是写法差异）；L2 记录转储核对无新错。
- 2612.06958、2612.07435、2611.40568：三篇缓存 mtime 自上期未变，本期按上期理由逐句定位复核，理由仍成立；L2 记录转储核对无新错。
- 核对小注（不改记录、不计 correction）：(1) 16912 的 L2 biggest_gap 写“Tool Hook 上 w/o Q-filter 更快且成功率相同”，原表为 97.5% 对 97.9%——应是“相近”；海报与 SOURCE 均按“相近”写，差 0.4 个百分点，不改变“Q-filter 的增益只在 Carry 上看得见”这一判断。(2) 17324 的 L2 写“审计只覆盖 34 个环境”，原文没有“34”这个数，是 Table 1 的 12 篇指南＋22 个 GenSim2 任务之和——L2 的加法无误，L3 引用时照“12＋22”写。(3) reel/README.md 首句仍写“经 Opus 5.5 原文核对并完成实际视觉 QA”、表内状态列写“QA passed”，与本期执行模型 glm-5.4[1m] 及 pending_visual_qa 不符，是既有文字、本席沿用未改，提请 lead 裁定是否改写。

## correction 条目

- 无（0 条）。12 篇 L2 经原文核对无实质错误；核对小注 3 条见上，不改批文件。

## 池子评估（供总控决定 park 与回池触发条件）

| paper | 建议 | 回池触发条件 |
|---|---|---|
| 2612.13474 CoEvoDAgger | 仍留当日池作下期首选备选（12-16 滑出） | v2 给 ≥3 训练种子与区间，或真机每格 ≥20 次 |
| 2612.16165 SafeHive | 留当日池作备选（12-18 滑出）；滑出后不自动 park，等 v2 | v2 报风险预测器的误报 / 漏报率并加“有记忆、无风险门控”对照；真机给每任务试验次数与 ≥3 次运行；规划器骨干具名 |
| 2612.17324 PhysHow | 留当日池作备选（12-18 滑出）；滑出后不自动 park，等 v2 | 附录补缓存且审计由人工或独立脚本执行并覆盖全部环境；下游经验迁移与真机给 ≥20 次与区间 |
| 2612.15228 RoboExam | 留当日池作备选（12-17 滑出），与 e2RUA 绑定二选一 | v2 给 ≥3 次运行与区间、第二个 agent 的完整回放 |
| 2612.08956 LoopVLN | 留当日池作备选（12-15 滑出） | lead 对“双环是否只是操作 → 导航的移植（Q2 → vertical_port / P1）”给出裁定；或 v2 给多次运行消融与 DONE 误报率 |
| 2612.10501 e2RUA | 留当日池作备选（12-15 滑出）；滑出后不自动 park，等 v2 | v2 在 H_5 上重做能力–执行配对分析并给方差 |
| 2612.06958 Genie · 2612.07435 AgentHOI · 2611.40568 LabApprentice | 12-14 滑出后建议 park（40568 每条件单次是论文固有设计） | 同 033–035（App. B / F / G 补缓存且同策略对照；v2 ≥3 次运行且多数任务超出 SD；v2 给重复运行与对照在前的受控比较） |

- 说明：“park / 回池”是 next_action 字段，应由 Sol 或总控改批文件，本席只给建议。**池子预警**：Genie / AgentHOI / 40568 12-14 班后滑出；LoopVLN / e2RUA 12-15 班后滑出；CoEvoDAgger 12-16 班后滑出；RoboExam 12-17 班后滑出；SafeHive / PhysHow 12-18 班后滑出；本期三篇已发布。明日池若无新进则只剩 CoEvoDAgger、RoboExam、LoopVLN、e2RUA、Genie、AgentHOI、40568、SafeHive、PhysHow 九篇，加巡检新写入。

## Reel 制作（发布 3 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2612.17072 | 双实验室对开页（淡紫灰页底 #dcd8e6＋暖白纸 #fbfaf7＋靛蓝 #34398f 与赭橙 #bd4a14 双强调色＋等宽信息行＋衬线两行标题带赭橙高亮＋通栏四块白底数字条＋§101 源 / 目标两间实验室的对开示意、下附源 / 目标环境 MCP 两条与“为什么要拆开”＋§202 Table 2 三档迁移表、三档成功率双条、13 组去向格图、Gen PnP 卡＋§303 Table 3a / 3b＋读法卡、边界栏＋页底两栏） | 前席成品（09:11）几何项全 0、数字无误；本席订正 2 处措辞后首检 r1（10:18）几何项全 0、**实测对比度一项不过**（白字于浅红格 2.67、两条 MCP 条第二行 4.25 / 4.28）并发现调色板声明不全（非调色板色最高 1.906%）；一轮修改（配色 3 处＋调色板补齐）后 r2（10:26）全 0，实测对比度最低 4.84。**重做 1 次（本席用掉）** |
| 2612.16912 | 脚手架立面图（灰绿页底 #bfcfca＋暖白纸 #f7f6f1＋顶部色条＋钢蓝 #2b4a63 深色通栏题头带右侧三级台阶图＋等宽信息行＋无衬线两行标题带黄字高亮＋导语＋§101 脚手架立面图：程序轨迹 → 重启状态与引导动作 → RL 教师 → 视觉学生＋§202 Table 2 五行十格与“读这张表”五条＋§303 十任务哑铃图、Table 6、Matched BC 与 Table 5 两卡＋读法卡、边界栏＋页底两栏） | 前席成品（09:24）几何项全 0；本席补 SOURCE.md、订正 7 处表述与 1 处版面（A2 框第二行贴框 0 → 10 css px）后首检 r1（10:19）几何项全 0、**实测对比度一项不过**（A1–A3 框第三行 4.04）；一轮修改后 r2（10:27）全 0，实测对比度最低 4.63。**重做 1 次（本席用掉）** |
| 2612.17172 | 批注页边本（暖灰褐页底 #d8ccbd＋暖白纸 #fbf8f2＋顶部色条＋深紫通栏题头 #3b2050 带右侧每轮 token 尺规＋等宽信息行＋无衬线两行标题带琥珀字高亮＋衬线导语＋§101 思维链 → 代码 → 代码加行级注释三栏示意＋§202 Table 4 消融表、底座 → SFT → RL 双阶梯、循环率与判对率双条、四条页边注＋§303 Table 2 逐层拆感知栈热表、Table 5 零样本横条＋读法卡、边界栏＋页底两栏） | 前席草稿三次预检（09:54–09:57）几何项全 0，但 09:58 末次改动后未再检；本席订正 3 处表述后首检 r1（10:19）全 0，实测对比度最低 4.68。**重做 0 次** |

- 三张版式互不相同，与 033–035 的六种不同源。036-3 题头的 token 尺规是两条横条的量级对比，与在库的数字条类题头同属一类，主体与读法不同，留给视觉 QA 比较。
- HTML 带 `@page{size:1200px 1700px}` 与 `print-color-adjust:exact`，PDF 单页、文字层可提取（4,785 / 4,324 / 4,625 字符，无 U+FFFD）；嵌入字体仅 NotoSansCJKsc-Bold / Regular、NotoSansMonoCJKsc-Bold / Regular、NotoSerifCJKsc-Bold / Regular 子集，未加载外部字体。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图，全部为程序化实检（qa-geo / qa-extra / qa3 / qa4–qa8 / svgw / qa9＋qa9b 双缩放＋qa10 / px33 / qa-blank / pdfbbox / pdfbbox2 / pdffonts）。工具链是前席的 /tmp/s036reel（make1–3.py、pal1–3.json、全套 QA 脚本，均在仓库外），本席沿用工具本身；开工前先核对前席预检日志与重生成 HTML，收尾前把三个成品目录复制到 /tmp 用 REEL_DIR 指向副本独立复跑一遍，读数与各自终检逐项一致，由同一份 HTML 重渲染出的 PNG 逐字节相同、PDF 去掉 CreationDate / ModDate / 文档 ID 后逐字节相同。

- **本席新增一项首检：实测“文字色×底色”对比度**（pairs.py，阈值 4.5）——对成品上实际出现的每一对文字色与底色计算对比度，SVG 文字取几何包含它的最小 rect 底色。前席套件只查调色板里声明的颜色对，未声明的组合会漏检：本期 17072 三对、16912 一对低于 4.5 而前席预检全绿。
- 事实核对纪律同 034 / 035：制图前把数字写进 SOURCE.md 数字表并检索定位原文字符串；渲染前把海报全部文字导出通读再对原文核措辞。
- 重做计数口径与 034 / 035 一致：首检判 fail 前的产出调整记于 QA.md“事实修正”，不计重做；“一次重做”＝判 fail 后只允许一轮修改。接手订正（前席成品的措辞与贴框问题）发生在本席首检之前，不计重做；对比度问题在首检判出，036-1、036-2 各重做 1 次。
- **本期教训**：(1) 对比度要按成品实际出现的组合实测，不能只查调色板声明——SVG 里“白字压浅色格”“浅灰小字压浅色条”是高发点；(2) 调色板声明要与生成脚本的常量同步（17072 六个底色 / 描边色未登记，非调色板色最高 1.906%）；(3) 文字贴框要量“文字右缘到框线”的间隙，qa 系列的 textOutOfBox 只报出框、不报贴框（16912 A2 框间隙 0 css px 而全项为 0）；(4) 前席预检之后若再改脚本，必须重跑预检（17172 草稿 09:58 的改动到本席首检才被覆盖）。

## 账目（reel/README.md 与根 README.md）

- 上期表行 99（本期重新实点：“✅ ready” 99 行、pid 无重复；git 已跟踪 reel/<pid>/ 目录 = 99），目录与表行一致。
- 本期：表行 99＋3＝**102**；目录实点（不含 4 个 QA-fail 遗留目录）99＋3＝**102**，两处一致。reel/README.md 头部 “99” → “102”、“81 张来自增量 run” → “84 张”、036 期盘点句追加、“选择与制作”追加 036 条目、成品表新增 3 行。根 README.md 头部追加 “12 P3-confirmed (5 new 12-11 … ) → +3 posters (selection-036)”、“99 posters” → “102 posters”。
- 下期备选：**2612.13474 CoEvoDAgger**（上期首选备选，本期第 3 次让位；触发条件见上表）、**2612.16165 SafeHive**、**2612.17324 PhysHow**（两篇首读落选，留当日池）、**2612.15228 RoboExam**（与 e2RUA 同套件二选一）、**2612.08956 LoopVLN**（档位待 lead 裁定）、**2612.10501 e2RUA**；其余按上表。

## 交付与未动项

- 新增：`reel/2612.17072/`、`reel/2612.16912/`、`reel/2612.17172/`（各含 poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore 保留本地）、`selections/selection-036.md`、`reel/README.md`（头部、3 新行、036 期选题条目）与根 `README.md` 头部数字。
- 接手改动：036-1 的成品重渲染两次（2 处措辞＋3 处配色）、SOURCE.md 追加“接手核对与订正”段、新写 QA.md；036-2 的成品重渲染两次（7 处表述＋1 处版面＋1 处配色）、新写 SOURCE.md 与 QA.md；036-3 由草稿接手做完（3 处表述），新写 SOURCE.md 与 QA.md。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`AGENTS.md`；`inbox/` 相关未跟踪 / 删除 / 预删文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具（本期只读使用、未改）；批文件与共享账本未改（correction 0、核对小注只记于本文件）；巡检并发写入的 `batches/`、`materials/`、`corpus/`、`queue` 未改。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；缓存缺图体与附录，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
