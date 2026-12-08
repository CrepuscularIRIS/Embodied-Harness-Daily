# Selection 032 — Embodied 滚动选题（2026-12-08）

- 执行模型：glm-5.4[1m]（论文雷达日班单席；无图像输入）
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：12 篇 P3 / confirmed / to_l3（班首 08:45 实点：批文件 mtime 12-07 09:28–09:30（inc-l2-31 / 32，5 篇）、12-04（inc-l2-30，05553）、12-02（inc-l2-24-rev1，CaAP）、12-01（inc-l2-23 / 24，其余 4 篇），均在 7 天内；git 已跟踪的 reel/<pid>/ 均不存在；12 篇均无 .full.txt，节选缓存 mtime 12-01 09:16 – 12-07 08:45）。**本期以 12-07 新进 5 篇为主**（上期列为下期备选、本席首读）；多期备选 7 篇缓存自上期未变。
- **池外变化**：2611.40769 RoboVerify 的最新 L2（inc-l2-24-rev2-40769，12-07 10:03，C-031-2 修订）已改 evidence_status=pending_material / next_action=to_l2，不再满足候选池条件（简报亦未列入），本期不计入 12 篇。
- 结果：**入选 3 / 发布 3 / fail 0 / corrections 0（核对小注 3，不改记录）**。三张首检各判 fail 一次、各重做一次后通过（fail 原因见"Reel 制作"），程序化实检 + pending_visual_qa。成品表行 87 → **90**；目录实点（不含 4 个 QA-fail 遗留目录）87 → **90**，两处一致；头部同步。

## 候选总账（12 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2612.06920 Thinking Faster | judgment / fits / observe_act_interface + code_policy_trial_revision + harness_effect_evaluation（K101 / K802 / K803 / K804 / R05；F1 / F3） | **入选（032-1）**：LLM 为何不在电机指令层面控制机器，常给"速度"与"接地"两个理由，物理系统里难分。本篇在 MuJoCo 骑车上只换时钟：同一 G1、同一 40 m 三门绕桩、同一提示，逐步控制（每 50 ms 一步）在冻结 / 每步 3 秒 / 实时三种时钟下各跑 3 设置 × 3 趟——Opus 冻结下首次试骑完成 5 / 9（自由踩踏 0 / 3，三趟 4.5 s 内摔倒），每步 3 秒或实时 0 / 9（实时下车在首个动作到来前 2.2–2.55 s 自己倒下）；再让同一模型写控制器并练习（19–30 趟），与 PPO 在同一批 28 次留出试骑 × 3 会话 / 种子上比：练习范围内 122 对 95（PPO 自由电助力车三种子两个没学会），范围外 67 对 55，两者掉的试骑不同（300 N 推力下策略骑过 17 / 36、控制器 7；低 grip 下控制器 17 / 18、策略 2）；PPO 无一策略整圈踩踏、Claude 三个控制器都整圈踩；每控制器会话 41–75 分钟、$13–28，每策略 3–39 小时、$5–71，经验量不到千分之一。边界：PPO 基线偏弱（奖励未罚棘轮）、每格 3 趟无区间、仿真单任务、观测为全状态、无真机；"缺经历而非缺知识"是作者推断。 |
| 2612.07080 BennuFork | judgment / fits / harness_self_optimization + harness_effect_evaluation + code_policy_trial_revision（K401 / K803 / R05；F2 / F5） | **入选（032-2）**：先证"单次得分不是证据"——同码同布局同序同主机下，两段运行首帧前 36–94% 像素不同，同一插管程序四次重复批次均值 10 / 43 / 100 / 10，存的基线 3 / 4 对同窗 0 / 4，批内顺序也改变结局；再给协议 Sprout-and-Graft：主干会话持有任务线，卡住时从冻结代码分叉新 agent、任务书要它们把主干的结论当假设（硬币 88 次失败里 82 次被判为"亚毫米接触物理"，实为捏合点偏离 3–9 mm），候选只在轮前写盘的配对交错门上过线且逐布局不退化才嫁接（第 6 轮 insert key 总数 +6 却一布局 3 / 3 → 1 / 3 被拒）；12 轮 147 个 sprout 嫁接 31。成品推理期零 LLM / VLM 调用，seed-2 自测 86.4 / 81.0 对榜单最佳 74.2 / 68.9。边界：自测非官方评估且 seed-2 "not strictly held out"；无 trunk-only 对照，分数归于整体；4 次人工例外合并；真机 3 个个案演示。 |
| 2612.07064 Which Errors Change the Stop? | judgment / fits / external_verification_control + observe_act_interface + harness_effect_evaluation（K201 / K202 / K804；F2） | **入选（032-3，B 类审计）**：SR / SPL 把每个 VLN 回合归结为一次判断，但哪些输入误差（目标 / 位姿 / 尺度）改变首次 STOP、哪些被停止规则吸收，此前未分离。本篇在固定轨迹上逐个受控交换三类误差并逐回合记账：SR 恒等式与 SPL 后悔式在 154 / 155 / 149 / 60 / 59 / 40 条轨迹上零偏差；同 154 条上阈值尺度低估 13%（c＝0.87）使停止成功 129 → 20（早触发 130），排序指标不变；正确停止尺度集是区间的并、当且仅当估计 argmin 落在成功区外时为空；13 条闭环回放上六条可行带宽 2.8–6.6% 且互不相交——没有全局尺度；阈值救不回原生停对的任何一条、c ≥ 0.93 时十条全被弄坏；RxR 32 条诊断：终止从句不加信息（12.94 → 12.84 m，30 / 32 同一候选）、候选池只 59.4% 含 3 m 内终点、地标改写不救；可修复范围 0.29 m 对实测检索误差 12.9 m（44 倍）。作者定位："an audit, not a stopper"。边界：闭环证据薄（13 条、单场景、程序化 follower、SE(3) 用全轨迹对齐）；学习型估计以自训策略为条件。 |
| 2612.06958 Genie Master-Harness | capability / fits / observe_act_interface + planner_composes_code_and_policies + harness_memory_skill_reuse + harness_self_optimization（F0 / F1） | 落选（首读）：头条 78.67% 对 38.83% 是四种"完整工作流"比较——四种策略按各自输入配置分别训练、能力组合 C1→C5 为累积配置（作者自述不隔离各组件）、LIBERO-Pro +49.6 作者自述为引导条件化训练与 agent 执行的联合效应、记忆增益只在同一任务重复轮次上测得（L2 四项 subcard 判 fails：延迟未报、机制未隔离、记忆从评测任务挖掘、收益只在重复任务）。干净的一块是物体指代条件化（未见商品 23 / 25 对 5 / 25，n＝25，同示范 / 步数 / 批大小）——但不足以撑一张以"协议"为主题的画报；每任务试验数在未缓存的 App. B。机制上与在库 planner / 记忆 / 自改进卡高度重叠。回池触发：App. B 每任务试验数与 App. G 共享条件比较补缓存，且同策略下"agent 编排 vs 双系统"对照出现。 |
| 2612.07435 AgentHOI | capability / fits / harness_memory_skill_reuse + harness_self_optimization + planner_composes_code_and_policies（F1 / F3） | 落选（首读）：agent 在冻结的可提示 BFM 上组合状态反馈程序、按奖励发现新 latent、经固定验证器登记——同冻结控制器三次运行留出 79.0% 对分阶段奖励程序 69.9% 对单一奖励 latent 65.9%，Tab. IV 逐项消融（去发现 / 反馈 / 守护 / 验证器）；但四任务里只有 Shelf-50 的差距（90.7±8.4 对 73.5±2.4）超出 SD，其余在 SD 内；Tab. I 对四个交互控制器的优势来自新训练的 BFM（模型贡献）；获取依赖从当前状态初始化的仿真副本、守护与 actor 读物体位姿（真机为 200 Hz 动捕）、真机演示无计数。新在对象类型（BFM latent 技能库），证据薄。回池触发：v2 给出 ≥ 3 次运行且多数任务超出 SD、或部署可见的物体状态获取。 |
| 2612.05553 World as Interface | judgment / fits / observe_act_interface + harness_memory_skill_reuse（K103 / K102 / K301） | 落选（第 4 次）：缓存自 12-04 未变，§4 仍写 "Full ablation results, interaction examples, and runtime and cost analyses are provided in Appendices C, D, and E"，缓存无 Appendix C–E；Qwen3.8-27B 上 Full 仍反降（53.00 → 49.00）；各变体仍单次运行。重选条件不变（Appendix C–E 补缓存且含 ≥ 3 次重复的区间，或弱 agent 上不降的证据）。 |
| 2612.01893 KARD | capability / fits / harness_memory_skill_reuse + code_policy_trial_revision | 落选（第 6 次）：缓存自 12-02 未变；Table 1 基线仍为官方 leaderboard 数字未重跑，同模型对照只有 Qwen3.8-Flash-Next 31.4 → 36.8±2.7；真机仍只有定性演示。重选条件不变。 |
| 2611.40563 CaAP | capability / fits（rev1）/ planner_composes_code_and_policies + external_verification_control + harness_memory_skill_reuse | 落选（第 7 次）：缓存自 12-01 未变；Fig. 5(c) 消融干净但真机仍一任务一次冻结运行、LIBERO-PRO 零样本对照全部跨模型、适配后 73.1% 只报 ever-success（"ever-success unless noted otherwise" 原句仍在）。重选条件不变（真机试次数）。 |
| 2611.38435 ReflexMem | capability / fits / harness_memory_skill_reuse + external_verification_control | 落选（第 7 次）：缓存未变；"A rejected event stays pending" 的卡住率仍未量化，验证器无 FP / FN，头条 92.9%（743/800）仍混运动例程。重选条件不变。 |
| 2611.39194 ATLAS | capability / fits / observe_act_interface + external_verification_control | 落选（第 7 次）：缓存未变；Table 3 注仍是 "Sessions differ in contact and target calibration; our apple session also uses a camera correction … these runs compare deployed configurations"；每格 20 次无区间，单 agent 单机器人。重选条件不变。 |
| 2611.39595 六级量表 | judgment / fits / harness_self_optimization + harness_effect_evaluation | 落选（多期）：缓存自 12-01 未变，§6–8（L3 / L4 / L5 结果）仍未缓存、§9 尾句仍截断于 "…for whic[…]"；跨仓论文，RSI 侧已发布。 |
| 2611.40568 LabApprentice | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse | 落选（多期）：缓存未变，Limitations 原句 "Each condition was run once, so each control ratio rests on a single pair of runs, and the controls ran after the runs with the store … one bench, one operator and one model" 仍在；C-031-1 修订后 q4 仍 partial（单对运行、对照在后）。每条件单次是论文固有设计，补缓存无济。 |

- 2611.19952 CRAFT 已五次让位，按简报默认不选、未重读。老积压按简报 52 篇默认不纳入，本期未纳入、未重新实点。今天 Grok collect 的新候选不在 L2，不在本班池。

## 为什么是这 3 篇

- **三篇各占一个不同的机制位置**：032-1 是**受控研究**（只换一个变量：时钟），回答"前沿模型该不该待在电机环里"；032-2 是**开发协议**（噪声诊断＋事先封存的裁判），回答"agent 改控制器的回路怎样才算证据"；032-3 是**审计工具**（逐回合记账），回答"停止模块的评估缺哪本账"。问题族 F1 / F3、F2 / F5、F2 互补；对象分别是控制环时钟、RoboDojo 控制器开发、VLN 停止规则，互不重叠。
- **新进 5 篇里，机制被隔离的两篇（06920、07064）与噪声诊断受控的一篇（07080）入选；两篇"完整系统 / 新对象"（06958、07435）落选**——前者四种工作流各按输入配置训练、增益不隔离；后者差距多数在 SD 内、Tab. I 优势来自新模型。
- **不选 0 的自查**：三篇的边界都由作者自己写明（PPO 基线偏弱、seed-2 自测、13 条回放），画报不把任何一条写成"方法更强"；032-3 为 B 类审计，按 SELECTION.md"审计和诊断论文不因类型被排除"处理。
- **为什么不只选 1–2 篇**：三篇都不是为填数——06920 与 07080 同在 code_policy_trial_revision 卡上，但一个是"模型直接在环内 vs 写代码"的同台对比、一个是"写代码的回路怎样评估"；07064 与在库 ArbiterVLN 同在 VLN，但一个是修法、一个是审计。若总控认为本期评测 / 受控研究类偏多（三张里两张为 B 类审计 / 受控研究），回退代价最小的是 032-3（见下"评测卡"）。

## 与现有 87 张 ready 的机制重复压力（入选 3 篇）

- 计数口径：按各 ready 篇最新一条 L1 / L2 记录（跨全部 run）的 cards 实点（本期重新实点，与 031 期账一致）：external_verification_control 32、harness_effect_evaluation 27、observe_act_interface 25、harness_memory_skill_reuse 9、code_policy_trial_revision 9、planner_composes_code_and_policies 9、harness_self_optimization 8、privileged_teacher_supervision 7、offline_harness_distillation 6、harness_native_rl 5、trained_vlm_vla_hierarchy 4、learner_state_teacher_correction 4、multi_robot_llm_coordination 3、sample_verify_select 3；问题族 F2 43、F1 34、F0 30、F3 28、F4 21、F5 10。
- **032-1 Thinking Faster**：入库后 observe_act_interface 26、code_policy_trial_revision 10、harness_effect_evaluation 28；F1 35、F3 29。在库最近邻：X-Harness（2611.34778）量过在环与离线代码的回合耗时（31–35 s 对 43–327 s）但未隔离时钟；Harness²（2611.41846）、RoboAuto（2610.36533）、FORCA（2610.31841）是 coding agent 写 / 改程序，不与训练策略同台比。"只换时钟"与"模型写控制器 vs PPO 同批留出试骑"两条判断轴在库未用。
- **032-2 BennuFork**：入库后 harness_self_optimization 9、harness_effect_evaluation 29、code_policy_trial_revision 11；F2 44、F5 11。最近邻 Gated RSI（2611.36868：每轮在重抽的 200 个验证布局上配对比较父代与候选）——同为配对门，本篇新增逐布局不退化条款、同窗交错同批序、"存的基线会误导"与"视角匮乏 → 结论当假设"的分叉任务书；RALLY（2611.37676）两道检查后替换。
- **032-3 STOP 审计**：入库后 external_verification_control 33、observe_act_interface 27、harness_effect_evaluation 30；F2 45。最近邻 ArbiterVLN（2612.01567：VLN Stop Critic，修法）、SimAudit（2611.25179：审计判成功的尺子）、22295 / 18123（代理信号 ≠ 效用）。本篇审计"停"这一事件的输入误差，"排序保真 ≠ 可部署停止"是新实例而非新轴。
- **评测卡提示**：harness_effect_evaluation 一期 27 → 30（+3），031 期已提示该卡变厚（27）。若总控认为评测卡已饱和，032-3 是三张里让位损失最小的一张（B 类审计、闭环证据薄）。

## 原文核对（全部 12 篇）

- **5 篇新进逐段读完**（Python 整行读，无 .full.txt）：
  - **06920**：摘要 / §I / §III / §IV-A – §IV-E（至 "…was tighte[…]" 截断）/ §V-A – §V-G（Table 3 / 4 / 5 表体）/ §VI（至 "such as one […]"）。L2 两条 facts、q3_loss、subcard_checks 逐项一致。
  - **07064**：摘要 / §I / §III-A – §III-F / §IV / §V-A – §V-E（Table I–V 表体）/ §VI。L2 一致；Table III 的早 / 晚为触发事件计数（与停止成功可重叠，129＋18＋24 ＞ 154），画报按原样列出、不加总。
  - **06958**：摘要 / §1 / §3 / §4（Table 1–5，Table 5 表体截断）/ §5 / §6。L2 一致。
  - **07080**：摘要 / §1 / §3（Table 1、Alg. 1）/ §4 / §5（截断）/ §7.1–7.5（Table 3 / 4 / 5）/ §8 / §9。L2 一致（147 ＝ 31＋56＋35＋13＋8＋4）。
  - **07435**：摘要 / §I / §III-A – §III-C（§III-C-3 末尾截断）/ §IV-A – §IV-E（Table I–V）/ §V。L2 一致。
- **7 篇多期备选**：缓存 mtime 与上期记录相同（12-01 09:16–09:17、12-02 09:46、12-04 08:48），本期用 Python 复核落选依据的原文语句仍在（05553 Appendix C–E 句、Qwen 反降；KARD leaderboard 句；CaAP "ever-success unless noted otherwise"；ReflexMem "A rejected event stays pending"；ATLAS "Sessions differ in contact and target calibration"（原句首词大写，上期记录小写）；39595 "…for whic[…]"；40568 Limitations 原句）。批文件无新修订。

## correction 条目（0 条；核对小注 3 条，不改记录）

- 5 篇新进的 L2 两条 facts、q3_loss、subcard_checks 与原文一致，**无实质错误，correction 0**。
- 核对小注（材料清单未列、但 L2 未声称其在缓存，不构成错误，请 Sol 下次顺手补）：06958 的 L2 未列 §2 与 §4.6.2 Table 5 表体截断；07080 未列 §2、§5 后半（Table 2）与 §6 未缓存；07435 未列 §2 与 §III-C-3 末尾截断。
- 画报侧改写 3 处（不改任何数字）：06920 的 "π₀"、07080 的 "⁻⁷ / ₀ / ⌈⌉"、07064 的 "d̂ / ₀" 在本机 Noto Sans CJK 无字形，PDF 会回退到 NotoSans / NotoSansMath，分别写作 π0、5e-7 / c0 / "向上取整"、d′ / S0。

## 池子评估（供总控决定 park 与回池触发条件）

| paper | 建议 | 回池触发条件 |
|---|---|---|
| 2612.06958 Genie | 12-14 滑出后建议 park | App. B 每任务试验数、App. F / G 补缓存，且同策略下 agent 编排 vs 双系统的对照出现 |
| 2612.07435 AgentHOI | 12-14 滑出后建议 park | v2 给 ≥ 3 次运行且多数任务超出 SD，或部署可见的物体状态获取 |
| 2612.05553 World as Interface | 留在当日池作首选备选至 12-11 滑出；滑出后不自动 park，等 v2 | Appendix C–E 缓存补齐且含 ≥ 3 次重复的区间，或弱 agent 上不降的证据（v2） |
| 2612.01893 KARD | 滑出后建议 park（12-09 班后滑出） | 同模型 leaderboard 重跑，或真机试次数（v2） |
| 2611.38435 ReflexMem · 2611.39194 ATLAS | 滑出后建议 park（12-08 班后滑出） | 验证器 FP / FN 与待定卡住率；同标定会话受控对照或第二个 agent（v2） |
| 2611.40563 CaAP | 滑出后建议 park | v2 给真机试次数与适配后 final success |
| 2611.39595 六级量表 | 建议 park（跨仓，RSI 侧已发布） | Embodied 侧 §6–8 缓存补齐 |
| 2611.40568 LabApprentice | 建议 park（每条件单次是论文固有设计） | v2 给出重复运行与对照在前的受控比较 |
| 2611.40769 RoboVerify | 已由 rev2 改为 to_l2 / pending_material（不在池） | §6 Fig. 8 与 Appendix F 补缓存后由 Sol 重做 L2 |

- 说明："park / 回池"是 next_action 字段，应由 Sol 或总控改批文件，本席只给建议。**池子预警**：12-01 批 6 篇今天班后滑出当日池，12-02 的 KARD 12-09 班后滑出，12-04 的 05553 12-11 班后滑出，12-07 批的 06958 / 07435 12-14 班后滑出；本期发布 3 篇后，明日池若无新进则只剩 05553、KARD、Genie、AgentHOI 四篇。

## Reel 制作（发布 3 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2612.06920 | 赛道计时卡（赛道灰页底＋米白卡纸＋墨色顶条＋等宽页眉行与墨底黄分隔规格条＋全无衬线题头带红字半句与红块副题＋四枚白底数字块＋§1 两卡（问题 / 三种骑士设计）＋§2 三条仿真时间轴 SVG（斜纹＝思考、白条＝骑行、红条＝摔倒区间、绿块＝完成）与 3×3×3 ● ○ 格＋§3 全宽 Table 3 点阵（6px 圆点：墨＝控制器、红＝PPO、空＝未完成）＋§4 Table 5 账目表与读账卡＋红虚线边界框两栏） | 首检（渲 6）**fail**：SVG 写死宽 1140 溢出卡片 543px 压到右栏（既有脚本未覆盖，新增 elOutBlock 检查）；同轮见红字对比度 4.00、π₀ 回退字体。**重做 1 次**（渲 7：SVG 按卡片实宽 530 重绘、红压暗 #d43a16、π0）通过；渲 8 措辞订正复渲通过 |
| 2612.07080 | 嫁接记录卡（灰绿页底＋淡蒿卡纸＋叶绿顶条＋树皮褐规格条＋全无衬线题头带绿字半句与陶土块副题＋四枚数字块（绿 / 陶土 / 墨顶线）＋§1 噪声诊断卡与四根褐柱 / 三行方格＋§2 全宽主干–分叉–裁判–嫁接流程 SVG（三枚箭头、红虚线落到"代码丢弃"）与六阶段 / 门控两卡＋§3 六段分段条（31 / 56 / 35 / 13 / 8 / 4）与图例、被拒案子＋§4 Table 5 榜单（† 自测行高亮）与成品卡＋陶土虚线边界框两栏） | 首检（渲 3）**fail**：嵌入字体含回退 NotoSans / NotoSansMath（⁻⁷、₀、⌈、⌉）。**重做 1 次**（渲 4：改写四个字符；渲 5 措辞订正复渲）通过 |
| 2612.07064 | 路缘停车尺（沥青灰页底＋浅混凝土卡纸＋14px 沥青顶条＋交通黄规格条＋全无衬线题头带信号红半句与红块副题＋四枚数字块＋§1 两卡（停止规则与首次触发 / 恒等式与尺度集）＋§2 距离序列 SVG（黄带 G、τ 线、红虚线触发线、实线 d / 虚线 d′、三枚触发点与错行标签、图下图例）与 Table III 及三根红条＋§3 回放表与性质卡＋§4 Table I 与"3 m 半径 / 0.29 m 可修复"尺、位移与误差源卡＋红虚线边界框两栏） | 首检（渲 3）**fail**：SVG 图例三处越出 viewBox、图例与标签压曲线、d̂ / ₀ 回退字体。**重做 1 次**（渲 4–6：图例移到图下、触发帧改竖虚线＋错行标签、d′ / S0；qa3 的 path 包围盒误报改为由 qa8 精确段检测）通过；渲 7 措辞订正复渲通过 |

- 三张版式互不相同，且与近三期（029 逐项操作票 / 自举配方卡 / 助教错题本，030 信号所放行台——浅色纸底＋衬线题头＋圆形章；031 读片灯箱——深藏青片基）不同源：三张均为浅色纸底但全无衬线，母题分别为赛道计时卡（墨 / 信号红 / 完成绿 / 黄）、嫁接记录卡（叶绿 / 树皮褐 / 陶土）、路缘停车尺（沥青 / 交通黄 / 信号红 / 蓝）。
- HTML 加 `@page{size:1200px 1700px}` 与 `print-color-adjust:exact`，PDF 单页、文字层可提取（5,682 / 5,566 / 5,815 字符，无 U+FFFD）；嵌入字体仅 NotoSansCJKsc-Bold / Regular 与 NotoSansMonoCJKsc-Regular，逐字核对无回退字体。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图。视觉 QA 以程序化实跑渲染结果，QA.md 记"程序化实检通过、pending_visual_qa"：

- `reel/qa-geo.js`＋`reel/qa-extra.js`＋/tmp/s032reel/qa3.js：overW=0、overH=0、wide=[]、clipped=[]、overlaps=[]、overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；最小字号 10（三张）。
- qa4.js：glyphOut=0、spill=0、glyphHit=0；qa5.js：三张 77 / 44 / 54 个多行元素 277 / 189 / 230 行，lineHit=0；qa6 / qa7 / qa8：全 0；svgw：渲染比 1.000。
- **双缩放**：同一 HTML 在 DSF=1（打印布局）与 DSF=2（PNG 布局）下各块位置差 ≤ 4px，全套脚本两种缩放各跑一遍，均通过。
- **qa9.js / qa9b.py（本期改写）**：盒内文字不出盒（boxOut=0）；单行元素行数（h1 两行为设计；数字块值因同行两号字的行盒顶差被规则标出、实为单行）；nowrap 溢出 0；**elOutBlock（本期新增）**——svg / table / 点阵 / 两栏 / 章节头 / 边界框必须落在最近 [data-qa] 块内（补既有脚本查不出的"元素横向溢出压到邻栏"）；两栏自然高度；纸底内整行同色扫描（只剩页顶内边距与块间距，最大 31 css px 为 032-3 的边界框—页脚间距）；纸内四周留白带非纸色像素 0；PNG 前 40 色都在调色板或为抗锯齿混色；WCAG 对比度（文字最低 4.76 / 4.58 / 6.18）；PDF 栅格与 PNG 逐带最优竖向偏移 0–4 css px（打印布局的行盒取整比屏幕略紧，页底累积 ≤ 4px；PDF 单页、页底行为页底色、pdftotext -bbox 页外词 0）。
- `reel/qa-blank.py`：content_bottom 98.6% / 98.6% / 99.3%，无 ≥ 60px@2x 空带。
- 另试 pdftotext -bbox-layout 词框两两相交：Type 3 CJK 词框高于行距（相邻行重叠 2.4 pt），不作判据，只取"页外词 0、最大 yMax < 页高"。
- **qa3 的 path / polyline 检查本期改为只由 qa8 的逐段采样**：曲线的包围盒会把图内所有文字误报为相交（032-3 首检的 svgTextHit 多数由此而来）；qa8 segText 对三条曲线、三条竖虚线、两幅箭头图均为 0。
- 重做计数口径与 021–031 一致：首检判 fail 前的产出调整记于 QA.md"生产期迭代"，不计重做；"一次重做"＝判 fail 后只允许一轮修改，一轮内多次渲染如实列出。本期三张各一次重做、零 fail。**本期教训**：(1) 写死宽度的 SVG 会悄悄压到邻栏，qa-geo / qa-extra / qa3 都查不出，必须有"元素在块内"检查；(2) Noto Sans CJK 没有组合附加符、上下标与 ⌈⌉，这些字符会在 PDF 里回退到 NotoSans / NotoSansMath，写稿时就避开；(3) 红色 #e8431f 对白底只有 4.0，文字用红要压到 #d43a16 以下；(4) 曲线用 path 画、包围盒类检查对曲线天然误报，要用逐段采样；(5) 点阵行要用单一 grid 的自动换行，不要并排多个 grid。

## 账目（reel/README.md 与根 README.md）

- 上期表行 87（本期重新实点：`grep -c '✅ ready'` = 87；`git ls-files reel | grep -c poster.png$` = 87；目录实点不含 4 个 QA-fail = 87），目录与表行一致。
- 本期：表行 87＋3＝**90**；目录实点（不含 4 个 QA-fail 遗留目录）87＋3＝**90**，两处一致。reel/README.md 头部 "87" → "90"、"69 张来自增量 run" → "72 张"、032 期盘点句追加、"选择与制作"追加 032 条目、成品表新增 3 行。根 README.md 头部追加 "12 P3-confirmed (5 new + World as Interface/KARD/CaAP/ReflexMem/ATLAS/39595/40568; RoboVerify moved to to_l2 by C-031-2 rev2) → +3 posters (selection-032)"、"87 posters" → "90 posters"。
- 下期备选：**2612.06958 Genie、2612.07435 AgentHOI**（本期首读落选，触发条件见上表）；**2612.05553 World as Interface**（Appendix C–E）；其余按上表。

## 交付与未动项

- 新增：`reel/2612.06920/`、`reel/2612.07080/`、`reel/2612.07064/`（各含 poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore:193 保留本地）、`selections/selection-032.md`、`reel/README.md`（头部、3 新行、032 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`inbox/` 相关未跟踪 / 删除文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具（本期只读使用、未改）；批文件与 `l2-queue*` 共享账本未改（correction 0、核对小注只记于本文件）；巡检并发写入的 `batches/`、`materials/`、`progress.md` 未改。
- 工具目录：/tmp/s032reel（新建；自 /tmp/s031reel 复制 qa / qa3–qa8 / svgw / scale / widow 并改路径，改写 qa9.js / qa9b.py（调色板参数、顶条高度参数、elOutBlock）、gap.py、qa3.js（path 包围盒误报）、新增 pdfbbox.py、full.sh）；未写入 /tmp/s029reel、/tmp/s030reel、/tmp/s031reel。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；缓存缺图体、§II 与附录，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
