# Selection 034 — Embodied 滚动选题（2026-12-10）

- 执行模型：glm-5.4[1m]（论文雷达日班单席 Subagent；无图像输入）。
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：10 篇 P3 / confirmed / to_l3（班首实点与简报一致：批文件 mtime 12-09 09:18–09:33（inc-l2-35 / 36，4 篇）、12-08（inc-l2-33 的 LoopVLN、inc-l2-34 的 e2RUA）、12-07（inc-l2-31 的 Genie / AgentHOI、inc-l2-24-rev2-40568）、12-04（inc-l2-30，05553），均在 7 天内；git 已跟踪的 reel/<pid>/ 均不存在；10 篇均无 .full.txt，节选缓存 mtime 12-01 09:16 – 12-09 08:44、自上期未变）。**本期以 12-09 新进 4 篇为主**（本席首读）；其余 6 篇重选须有新理由，逐篇重核后均无。
- 池外变化：2612.01893 KARD、2611.40563 CaAP、2611.39194 ATLAS / 2611.38435 ReflexMem / 39595 今日滑出 7 天窗口成为老积压（简报 57 篇；本席按“滚动 run 批文件 mtime ≥7 天、to_l3 / confirmed、未发布”实点 60 篇，含 4 个 QA-fail 遗留目录对应的 4 篇，差 3 篇、口径未逐篇对齐），默认不纳入。今天 Grok collect 的新候选仍在走 L1 / L2，不在本期池。
- 结果：**入选 3 / 发布 3 / fail 0 / corrections 0**。三张程序化实检 + pending_visual_qa：034-1、034-2 首检版面全 0，事实层复核各判 fail 一次（信息行标题缩写 / 页底一句因果写错），各重做一次后通过（**12911 重做 1 次、27182 重做 1 次**）；034-3 首检通过（**13239 重做 0 次**）。成品表行 93 → **96**；目录实点（不含 4 个 QA-fail 遗留目录）93 → **96**，两处一致；头部同步。

## 候选总账（10 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2612.12911 盲重规划 vs 硬选择（Embodied Veto） | judgment / fits / sample_verify_select（主）+ planner_composes_code_and_policies + external_verification_control（F2 / F1） | **入选（034-1）**：冻结 VLA 给子任务采的动作块里已经带着可行性信息，不必另训可行性模型。训练无关的运行时选择：让基策略采 K＝3–5 条候选，把每条换算成末端路径、对填充后的障碍盒算代价，超过阈值就否决；被否决的候选用同一噪声另采，执行代价最低的一条；没有否决时输出与基策略完全相同。LIBERO-90 / LIBERO-Goal / CALVIN 干净成功率 86.3% / 83.8% / 72.7% 对盲重规划 57.1% / 34.6% / 35.5%，配对差 +0.292 / +0.492 / +0.372；对四条基线共 12 个 98.3% 区间（2,000 次按初始状态整群 bootstrap）下界都在 0 之上，最小 +0.163。全部仿真、主结果读仿真器障碍盒（相机估计框下 CALVIN 降 0.225）、单障碍增益只有 +0.058、换成 72B 规划器六格里只有两格明显、每次决策墙钟是基策略的 1.65–2.31 倍，都写进边界。 |
| 2611.27182 TRIP（Tripwire） | capability / fits / external_verification_control（主）+ planner_composes_code_and_policies + observe_act_interface（F2 / F1） | **入选（034-2）**：回合制 harness 的 agent 只在工具调用之间被叫醒，策略调用那 1–16 秒里没人看人。TRIP 让 agent 给每次策略调用写一段有状态的小程序（绊线），每个控制步查、可问紧凑 VLM，触发后先 StopAndHold 再带原因叫醒 agent 改写。同 agent、工具、提示的回合制对照把差异隔离到“agent 何时被叫醒”：XR 干扰下安全 61.3% → 81.3%、成功 31.0% → 38.7%；一次检查 0.24 s 对一次 agent 回合 4.3 s；真机有人干扰 25/40 对策略单独 5/40。42% 的回合以 agent 放弃收尾、换 Opus 5.5 作 agent 后接触多于 GPT-6.1-sol 作 agent 的 TRIP（17 对 9，p＝0.021），且没有 Opus 的回合制基线、绊线的 VLM 查询是额外感知算力、真机每格 1 次，均入边界。 |
| 2612.13239 PhysGuide | capability / fits / observe_act_interface（F0 / F1） | **入选（034-3）**：对物理属性敏感的任务要定量信息，而视觉外观有歧义、触觉响应同时取决于物体属性、施加力与接触几何。PhysGuide 让 LLM agent 先做受控交互（滑、抬、倾、转、加载），由跨任务联合训练后冻结的估计器把视触觉流变成带单位的属性值，agent 再据此算动作参数。仿真八任务平均成功率 68.00% 对最强基线 N0-VTLA 20.38%（高 47.63 点、八项全领先）；去数值估计 23.50%、去公式提示 57.38%、去相机标定 24.88%；把同一估计写进 VLA / WAM 的提示只 +0.13–4.25 点（最高 23.88%）；估计器 Acc@2% 98.00%；真机四任务 51.25% 对 12.50%。仿真每任务试验数、种子与区间未入缓存；估计器只在开发验证划分、单种子；只用 GPT-6.1 Sol；真机接预录感知动作，均入边界。 |
| 2612.13474 CoEvoDAgger | capability / fits / learner_state_teacher_correction + external_verification_control + harness_self_optimization + offline_harness_distillation（F2 / F5） | 落选（首读，列为下期首选备选）：不完美的 agentic 教师要能回滚、分支后再纠正（Round-1 消融里去回滚与分支，纠正成功率 81.8% → 11.2%），修好后交还学生、获胜路径做端到端重放验证才入训练集，保持用 modality-specific WiSE-FT。八任务均值 36.5 / 34.5 → 41.5 / 45.3（ID / OOD），ASPIRE Full-Takeover 的 ID 保持 33.0 对 41.5。让位理由：(1) 与 033-3 Code as DAgger 同属 agentic DAgger 恢复数据、主卡同为 learner_state_teacher_correction（在库 5 张），会再给最厚的 external_verification_control 加一张；(2) 没有任何方差——单一训练种子、无区间，对最强基线的 +2.5 / +4.3 pp 在噪声量级；(3) 真机每策略每任务 10 次（开抽屉 20.0 对 0.0，叠碗 0.0 对 0.0）；(4) 最终配方 WiSE-FT 在 Round-1 配方对照里保持 37.00，略低于基线 37.25，“不遗忘”靠两轮之后的 Table II；(5) 依赖仿真快照与精确重放，真机任务要先建数字孪生；门控误报 / 漏报未计量；§III-E 截断。回池触发：v2 给 ≥3 训练种子与区间，或真机每格 ≥20 次。 |
| 2612.08956 LoopVLN | capability / fits / trained_vlm_vla_hierarchy + external_verification_control + planner_composes_code_and_policies（F1 / F2） | 落选（第 2 次让位；缓存 12-08 08:44 未变，上期理由本期重新定位仍成立）：Tab. 6 消融 "Each variant … is evaluated once on OpenNav-100"，去执行报告 −3.0 在噪声内；进目标区又停在外面 19 / 83 而 DONE 误报率未报；L2 自注未决——双环若只是操作 → 导航的移植，Q2 应改 vertical_port → P1，lead 尚未裁定，不得原样翻案。若日后入选须在 selection 写明这一未决边界。回池触发：lead 给出档位裁定且为 P3，或 v2 给多次运行消融与 DONE 误报率。 |
| 2612.10501 e2RUA | judgment / fits / harness_effect_evaluation + observe_act_interface + harness_self_optimization（F1 / F2） | 落选（第 2 次；缓存未变）：能力–执行缺口在基线 harness 上测得（"82 of 100 episodes end at control or step budgets"），H_5 之后没有重做同一套 2D / 3D 配对分析；每版单次、无方差；留出只有 5 任务 × 5 例；VLA / WAM 基线取自官方榜未重跑（"approaches the official GPT-6 Astra result"）。机制上与在库 harness_effect_evaluation（30 张）同轴。回池触发：v2 在 H_5 上重做配对分析并给方差。 |
| 2612.06958 物体指代条件化（Genie） | capability / fits / observe_act_interface + planner_composes_code_and_policies + harness_memory_skill_reuse + harness_self_optimization（F0 / F1） | 落选（第 3 次；缓存 12-07 未变，三句原文重新定位均在）：头条 78.67% 对 38.83% 是四种“完整工作流”的比较（"Each is trained separately for its input and execution configuration"），C1 → C5 累积配置 "does not isolate the contribution of each component"，LIBERO-Pro +49.6 是 "the joint effects of guidance-conditioned policy training and agent execution"；干净的一块仍是物体指代条件化（未见商品 23 / 25 对 5 / 25）。回池触发不变：App. B 每任务试验数、App. F / G 补缓存且给同策略下 agent 编排 vs 双系统对照。 |
| 2612.07435 AgentHOI | capability / fits / harness_memory_skill_reuse + harness_self_optimization + planner_composes_code_and_policies（F1 / F3） | 落选（第 3 次；缓存未变）：同冻结控制器三次运行留出 79.0 对分阶段奖励程序 69.9 对单一奖励 latent 65.9，四任务里只有 Shelf-50 超出 SD；获取依赖从当前状态初始化的仿真副本（"Acquisition runs in simulator copies initialized from the current state while the task is paused"）；真机为 200 Hz 动捕、演示无计数。回池触发不变：v2 给 ≥3 次运行且多数任务超出 SD，或部署可见的物体状态获取。 |
| 2611.40568 LabApprentice rev2 | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse（F2 / F1） | 落选（多期备选；rev2 批文件 12-07 仍在池，缓存 12-01 未变）：Limitations 原句仍在——"Each condition was run once, so each control ratio rests on a single pair of runs, and the controls ran after the runs with the store. The study used one bench, one operator and one model."；q4 仍 partial（每条件单次是论文固有设计）。回池触发不变：v2 给重复运行与对照在前的受控比较。 |
| 2612.05553 World as Interface | judgment / fits / observe_act_interface + harness_memory_skill_reuse（F0 / F1） | 落选（第 6 次；缓存 12-04 未变）：§4 仍写结果在 "Appendices C, D, and E"，缓存里 "Appendix" 只出现 1 次；Qwen3.8-27B 上 Full 仍反降（53.00 → 49.00，SPL 27.98 → 21.72）；各变体只报单组数字、无重复或方差。重选条件不变（Appendix C–E 补缓存且含 ≥3 次重复的区间，或弱 agent 上不降的证据）。 |

## 为什么是这 3 篇

- 三篇都是 12-09 新进、各占一张薄处或带来新角度：Embodied Veto 是“候选动作块里已经带着可行性信息”的新判断轴，训练无关、没有否决时输出不变，同 agent 同预算的配对差 12 个区间全部不含零；TRIP 把“agent 何时被叫醒”从固定节拍改成 agent 自己写的条件，同 agent / 工具 / 提示的回合制对照把增益隔离到绊线上；PhysGuide 是“稠密感知留在工具内、模型只收带单位的数值”的新瓶颈，去估计 68.00 → 23.50 对把同一估计写进 VLA / WAM 提示只 +0.13–4.25 点，把“数值得有人会用”这条轴分开了。
- 对同批新进的 CoEvoDAgger：机制完整、消融链（去回滚与分支 81.8% → 11.2%）比多数候选都干净，但它是昨天 033-3 的近邻（主卡同为 learner_state_teacher_correction，另带最厚的 external_verification_control），且全篇没有方差、真机每格 10 次——留作下期首选备选。三张的局限（全仿真 / 单种子 / 仿真试验数未入缓存 / 真机小样本）都写进边界栏。
- 老候选 6 篇：缓存自上期未变，上期落选理由所引原句本期全部重新定位到，无一篇具备“上期理由经原文核对不成立”的新理由，不翻案。LoopVLN 的档位问题 lead 仍未裁定。
- 版式：三张互不相同、且与近三期不同源（见“Reel 制作”）。

## 与现有 93 张 ready 的机制重复压力（入选 3 篇）

- 口径同 032 / 033：按各 ready 篇最新 L1 / L2 记录的 cards / families 实点（本席重新实点，93 篇与 033 期末数逐项一致）。入库前：external_verification_control 33、harness_effect_evaluation 30、observe_act_interface 29、code_policy_trial_revision 11、planner_composes_code_and_policies 10、harness_memory_skill_reuse 9、harness_self_optimization 9、privileged_teacher_supervision 8、offline_harness_distillation 6、learner_state_teacher_correction 5、harness_native_rl 5、trained_vlm_vla_hierarchy 4、multi_robot_llm_coordination 3、sample_verify_select 3；族 F2 46、F1 36、F0 31、F3 30、F4 22、F5 12。
- 入库后（96）：external_verification_control 35（＋12911 副卡、27182 主卡）、observe_act_interface 31（＋27182、13239）、planner_composes_code_and_policies 12（＋12911、27182）、sample_verify_select 4（＋12911）；族 F2 48、F1 39、F0 32，其余不变。
- 如实记：本期两张碰到最厚的 external_verification_control（33 → 35）。取舍理由是机制而非卡位——12911 的主卡是薄的 sample_verify_select（3 → 4），external_verification_control 只是副卡；27182 与在库 33 张“外部验证 / 控制”的差别在验证的时机与作者（agent 给每次调用写、在调用期间每个控制步查），有同 agent 的回合制对照。harness_effect_evaluation（30）本期不碰；CoEvoDAgger 若入选会同时加厚 external_verification_control 与 learner_state_teacher_correction，是它让位的理由之一。

## 原文核对（全部 10 篇）

本席用 python 整行读 research/fulltext/<pid>.txt（read 工具会截断长行），逐篇重读、逐数对 L2：

- 2612.12911：读完缓存（摘要、§I、§III-A–D、§IV-A–H 含 Table I–VI、§V、§VI）。L2 两条 facts、q3_loss、subcard_checks 与原文一致；Table I 每个基准的 Clean / Succ / Coll 三列逐格核对（Succ 是“完成任一候选”的任务成功率，L2 未引用，画报照录）；Table II 的 12 条配对差与区间、Table III 的 72B 格、§IV-E 的障碍数分解、§IV-F SafeLIBERO、§IV-H 相机框负结果、§V 的漏检与误触均对。SOURCE.md 数字表 28 行逐个检索命中。**无实质错误。**
- 2611.27182：读完缓存（摘要、§3.1–3.4 含 Algorithm 1、§4.1–4.5 含 Table 1–4、§5、§6、§7.1、§8 含 Table 6）。约 95 个字符串全部命中；L2 的五条“L3 需保留”原文都有落点。Table 2 的两个分母（成功按 168 场景、安全按 XR 的 150 个场景）分开写；XR 结局条的成功数与“其余”、真机合计、未提前结束回合的接触 32/97 对 66/118 是本席换算，画报上已标明。**无实质错误。**
- 2612.13239：读完缓存（摘要、§1、§3.1–3.3、§4 首段、§5.1–5.4 含 Table 1、2、5、§6）。L2 一致；Table 1 / 2 / 5 逐格核对；单属性 76.40% / 耦合 54.00%、五单三耦、去估计 23.50%、去公式提示 57.38%、去相机标定 24.88%（降 43.13 点）、条件化 +0.13–4.25 点与 23.88% 均对。**无实质错误。**
- 2612.13474：读完缓存（摘要、§III-A–D 含 Table I–III、§IV-A–D 含 Table IV–V、§V）。L2 一致，L2 的 L3 保留项（无方差、单种子、真机每格 10 次、基线保持配方未说明、门控未计量）原文都有落点。**无实质错误。**
- 2612.08956、2612.10501：读完缓存。L2 一致；上期落选理由所引原句本期重新定位到，理由仍成立。
- 2612.06958、2612.07435、2611.40568、2612.05553：四篇缓存 mtime 自上期未变，本期按上期理由逐句定位复核（原句见总账），理由仍成立；L2 记录转储核对无新错。
- 核对小注（不改记录、不计 correction）：(1) 13239 的 L2 问题陈述写“VLA/WAM 仅靠视觉与触觉输入”，原文 §5.2 的准确说法是“基线用各自支持的感知观测、本体感知与指令，不给属性估计”，属措辞粗细、不是事实错误，画报按原文写；(2) 老积压篇数简报 57、本席滚动 run 口径实点 60，差 3 篇未逐篇对齐；(3) reel/README.md 首句仍写“经 Opus 5.5 原文核对并完成实际视觉 QA”，与本期执行模型 glm-5.4[1m] 及 pending_visual_qa 不符，是既有文字、本席未改，提请 lead 裁定是否改写。

## correction 条目

- 无（0 条）。10 篇 L2 经原文核对无实质错误；核对小注 3 条见上，不改批文件。

## 池子评估（供总控决定 park 与回池触发条件）

| paper | 建议 | 回池触发条件 |
|---|---|---|
| 2612.13474 CoEvoDAgger | 留在当日池作下期首选备选（12-16 滑出） | v2 给 ≥3 训练种子与区间，或真机每格 ≥20 次 |
| 2612.08956 LoopVLN | 留在当日池作备选（12-15 滑出） | lead 对“双环是否只是操作 → 导航的移植（Q2 → vertical_port / P1）”给出裁定；或 v2 给多次运行消融与 DONE 误报率 |
| 2612.10501 e2RUA | 留在当日池作备选（12-15 滑出）；滑出后不自动 park，等 v2 | v2 在 H_5 上重做能力–执行配对分析并给方差 |
| 2612.06958 Genie · 2612.07435 AgentHOI · 2611.40568 LabApprentice | 12-14 滑出后建议 park（40568 每条件单次是论文固有设计） | 同 033（App. B / F / G 补缓存且同策略对照；v2 ≥3 次运行且多数任务超出 SD；v2 给重复运行与对照在前的受控比较） |
| 2612.05553 World as Interface | 12-11 班后滑出；滑出后不自动 park，等 v2 | Appendix C–E 缓存补齐且含 ≥3 次重复的区间，或弱 agent 上不降的证据 |

- 说明：“park / 回池”是 next_action 字段，应由 Sol 或总控改批文件，本席只给建议。**池子预警**：05553 12-11 班后滑出；Genie / AgentHOI / 40568 12-14 班后滑出；LoopVLN / e2RUA 12-15 班后滑出；本期四篇新进 12-16 班后滑出。明日池若无新进则只剩 CoEvoDAgger、LoopVLN、e2RUA、Genie、AgentHOI、40568、05553 七篇，加巡检新写入。

## Reel 制作（发布 3 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2612.12911 | 否决板（暖沙页底 #d9d4c9＋米白纸 #f8f5ed＋朱红 24% 与墨色双色顶条＋等宽信息行＋衬线两行标题带朱红高亮＋右栏“假设（§I 原文）”框与方章＋§1 五框流程 SVG 与俯视填充障碍盒示意＋§2 深色结果板（上板点图 7 行 × 3 列、下板 12 条配对差区间）＋§3 Table I 全表与两卡＋§4 障碍数条形图与“盒子从哪来”卡＋页底两栏） | 首检（渲 3，09:30）版面全 0。**判 fail 一次（事实层）**：三张排完后核对标题，信息行把论文标题缩写成“… for VLA Policies · …”。**重做 1 次**（渲 6，10:06）通过 |
| 2611.27182 | 刻度顶线＋时间带（浅蓝灰页底 #cfd6de＋暖白纸 #f7f6f2＋带刻度的细尺＋等宽信息行＋无衬线两行标题带钴蓝高亮＋右栏 0.24 s / 4.3 s 两块数字条＋§1 回合制与 TRIP 两条时间带共用时间轴＋§2 XR 结局堆叠条与 Table 1＋§3 Table 2 双条与两卡＋§4 真机点阵与设置卡＋页底两栏） | 首检（渲 3，09:44）版面全 0。**判 fail 一次（事实层）**：页底“边界”把“没做大规模真人试验”的原因错接到 API 成本上，原文理由是可能伤到受试者。**重做 1 次**（渲 4，09:45）通过 |
| 2612.13239 | 属性周期表（暖灰米页底 #e4ddd2＋米白纸 #faf6ef＋等宽信息行＋无衬线两行标题带梅色高亮＋右栏两块数字条＋§A 五格属性 tile → 估计器条 → l_phys 条 → agent 框 → 执行器框的机制图与虚线反馈回路＋§B 条形图＋§C Table 2、单属性 / 耦合小图、Table 1 与“harness 的规矩”＋§D Table 5 与设置＋页底两栏；卡片带右下硬阴影） | 首检（渲 7，10:07）全 0 通过。**重做 0 次**（首检前的 6 次生产期渲染记于该篇 QA.md；其中通读核对改了 3 处措辞、1 处数错——Fast-WAM “四格不超过 3%”实为两格——与 1 处标题） |

- 三张版式互不相同，且与近三期（031 读片灯箱，032 赛道计时卡 / 嫁接记录卡 / 路缘停车尺，033 测向图例栏 / 触觉读数带 / 打字机工票）不同源：衬线标题＋深色结果板、刻度顶线＋时间带、属性 tile 条＋硬阴影卡片，在库均未用。
- HTML 带 `@page{size:1200px 1700px}` 与 `print-color-adjust:exact`，PDF 单页、文字层可提取（5,243 / 4,312 / 3,686 字符，无 U+FFFD）；嵌入字体仅 NotoSansCJKsc-Bold / Regular、NotoSansMonoCJKsc-Bold / Regular（034-1 另有 NotoSerifCJKsc-Bold 作标题）。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图，全部为程序化实检（qa-geo / qa-extra / qa3 / qa4–qa8 / svgw / qa9＋qa9b 双缩放＋qa10 / px33 / qa-blank，另加本席新写的墨迹级词盒检查 pdfbbox2.py）。工具链复制自前席 /tmp/s033reel 到 /tmp/s034reel，开工前对已发布的 2612.10332 只读重跑一遍，读数与其 QA.md 逐项一致。

- 事实核对纪律：每张制图前把海报要用的数字写进 SOURCE.md 数字表并定位到原文小节 / 表号，核对口令是在缓存全文检索原文字符串；QA.md 首检项都有“数字表逐项对原文”一条。渲染前把海报全部文字（HTML 文本与 SVG 文字逐条）导出通读一遍再对原文核措辞。
- 工具修复（不涉及海报）：full.sh 的 DSF2 段 qa8 一行漏传参数（IndexError，继承自前席脚本），补参数并加重试；full.sh 里的 `| head -N` 改 `sed -n`，免得管道截断放大器信号。pdftotext -bbox-layout 的原始词盒按字体 FontBBox 外扩到 2.6 em 高，原始口径的“词盒相交”（本期三张 597 / 432 / 280）是行距小于 1.3 em 的相邻行，属提取器口径，不作判据；pdfbbox2.py 把词盒缩到墨迹级再数，三张都是 0。
- 重做计数口径与 021–033 一致：首检判 fail 前的产出调整记于 QA.md“生产期迭代”，不计重做；“一次重做”＝判 fail 后只允许一轮修改。本期两张的重做都只用了一轮、各一次渲染；没有第二轮修改。
- **本期教训**：(1) 信息行的标题必须对着 research/corpus.jsonl 与缓存首行抄——本席一张把标题缩写、一张把标题写错，都是在三张排完后交叉核对才抓到；(2) 通读导出文本要在首检之前做——034-3 靠这一步在首检前抓到一处数错（Fast-WAM “四格不超过 3%”实为两格）和一处措辞；(3) qa-blank 的阈值是 30 css px 的整幅纸色横带，页脚上方留白必须小于它（三张分别是 15 / 10 / 11 css px）；(4) 1.5px 边框会让打印布局与屏幕布局的块高差 1px，边框用整数像素。

## 账目（reel/README.md 与根 README.md）

- 上期表行 93（本期重新实点：`grep -c '✅ ready'` = 93；git 已跟踪 reel/<pid>/ 目录 = 93），目录与表行一致。
- 本期：表行 93＋3＝**96**；目录实点（不含 4 个 QA-fail 遗留目录）93＋3＝**96**，两处一致。reel/README.md 头部 “93” → “96”、“75 张来自增量 run” → “78 张”、034 期盘点句追加、“选择与制作”追加 034 条目、成品表新增 3 行。根 README.md 头部追加 “10 P3-confirmed (4 new 12-09 … ) → +3 posters (selection-034)”、“93 posters” → “96 posters”。
- 下期备选：**2612.13474 CoEvoDAgger**（首读落选；触发条件见上表）、**2612.08956 LoopVLN**（档位待 lead 裁定）、**2612.10501 e2RUA**；其余按上表。

## 交付与未动项

- 新增：`reel/2612.12911/`、`reel/2611.27182/`、`reel/2612.13239/`（各含 poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore 保留本地）、`selections/selection-034.md`、`reel/README.md`（头部、3 新行、034 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`AGENTS.md`；`inbox/` 相关未跟踪 / 删除 / 预删文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具（本期只读使用、未改）；批文件与共享账本未改（correction 0、核对小注只记于本文件）；巡检并发写入的 `batches/`、`materials/`、`corpus/`、`queue` 未改。
- 工具目录：本席 /tmp/s034reel（生成脚本 make1–3.py、调色板 pal1–3.json、全套 QA 脚本、日志 logs/、笔记 notes/、字宽表 emtab.json），均在仓库外。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；缓存缺图体、§2 与附录，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
