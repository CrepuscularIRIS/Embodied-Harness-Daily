# Selection 031 — Embodied 滚动选题（2026-12-07）

- 执行模型：glm-5.4[1m]（单席，论文雷达日班；无图像输入）
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：9 篇 P3 / confirmed / to_l3（班首 08:44 实点：批文件 mtime 12-01 / 12-02 / 12-04，3.0–6.0 天内；git 已跟踪的 reel/<pid>/ 均不存在；九篇均无 .full.txt，节选缓存 mtime 12-01 09:16 – 12-04 08:48 未变）。**本期无新进**（班首）：**上期首选备选 1 篇**（2612.05553 World as Interface，两次落选后）；**多期落选 3 篇**（2612.01893 KARD、2611.38435 ReflexMem、2611.39194 ATLAS）；**条件候选 1 篇**（2612.00957 RoboSimReady，B 类边界）；**CaAP** 2611.40563（rev1 后 q4=fits）；**复用池 3 篇**（39595 / 40568 / 40769）。老积压实点 51 篇（简报记 52，差 1 与 030 同、未定位；不含 4 个 QA-fail 遗留目录），默认不纳入，本期未纳入。
- **班内并发**：09:28–09:30 巡检写入 `batches/inc-l2-31.jsonl`、`inc-l2-32.jsonl`，新增 5 篇 P3 / confirmed / to_l3（2612.06920、2612.06958、2612.07064、2612.07080、2612.07435）。按简报"尚未进 L2，不在本班池内"处理：**未读原文、未参与本期选择与去重**，列下期新进；简报的"今天没有新进 L2"在班末已不成立，请总控知悉。
- 结果：**入选 1 / 发布 1 / fail 0 / corrections 2（不改档位）**。一张首检即过、零重做，程序化实检 + pending_visual_qa。成品表行 86 → **87**；目录实点（不含 4 个 QA-fail 遗留目录）86 → **87**，两处一致；头部同步。

## ⚠ 收录边界（B 类评测；请总控复核，可一笔回退）

- 入选篇 2612.00957 RoboSimReady 是**边界收录**：被评对象是在沙盒里写 MJCF / USD 的 coding agent，**不在具身闭环**；机器人测试由验收员的脚本控制器在仿真里执行。
- 收录依据：docs/EVIDENCE.md 收录范围含"评测：benchmark、环境、评测方法学与安全研究"，B 类含"benchmark / 环境 / gym"；不收录清单的"没有具身对象的 coding agent RL"不适用——本篇有具身对象（移动 Franka Panda 与 Unitree G1 在房间里的任务、Panda 抓取、机器人示范回放），就绪判据就是机器人交互测试。在库先例：2611.23816 RoboDx（024 期已发布）同为"被评 coding agent 不在具身闭环、由验证器在仿真里驱动判定"的 B 类评测方法学，其 L2 也写"收录贴合度请 lead 确认"，024 期单席按 EVIDENCE.md 核实后收录并在 SOURCE.md / 画报写"收录理由"。
- 程序：028 / 029 / 030 三期均以"lead 未确认范围"让位而未做上述核对。本期按 lead 简报"lead 尚未确认范围，若入选须在 selection 文件显著注明该边界"执行，本节即显著注明；画报题头（"B 类评测"）、边界栏首条、SOURCE.md"收录理由"三处同注。
- 若总控判范围外：回退本条 commit 中 `reel/2612.00957/`、`reel/README.md`、`README.md`、`selections/selection-031.md` 四处即可（单条 commit、未 push）；批文件无需动。

## 候选总账（9 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2612.00957 RoboSimReady | judgment / fits / harness_effect_evaluation（K804 / K801 / K803；F0 / F2） | **入选（031-1）**：coding agent 能从真实观测写出上千行 MJCF / USD，但"场景可以看起来对却没用"（柜门是没有铰链的刚体、水壶陷进台面几毫米、底座塞不进岛台旁，§1）。RoboSimReady 把"仿真就绪"写成五条可执行要求（可加载 / 静置 3 s：穿透 ≤ 5 mm 持续 > 20 ms / 抬放稳定 / 物理合理 / manifest 一致，§3.3），过了才进机器人测试（房间 Panda ＋ G1、物体抓取、示范开环回放，§4.2），保真度另算；验收员先受试——每赛道、每引擎备已知好件与故意弄坏的孪生件：房间对照 Panda 25/25、G1 7/7（MuJoCo）、19/19、5/5（Isaac），刚体 10/10 与 12/13（一件半尺寸过硬方块过物理测试、抓不起来，§4.3）；每赛道 30 件由人类专家用同样观测、不接触真值、45 min 内修好，全过就绪门与机器人任务（§6）。**结果**：六个 coding agent（45 min 会话）最高综合分 43 / 100（Opus 5.5 · MuJoCo，CI 40–47；Sol 40.6 区间重叠，Table 2）；级联——房间会话只有 27% 过就绪门、其中 12% 过多数机器人任务，可抓 YCB 物体 76% 就绪、其中 56% 过抓取，DROID 41% 从未回放、2% 通过（§6.1，缓存在此截断）；房间交互分最高 13.3（MuJoCo）/ 29.2（Isaac）；更多时间先救弱者（DeepSeek 24 → 33、11 → 34；每项取三次最好最多 +9，Table 3）。边界：榜单是"模型＋默认 CLI"（K803 fails，"Results therefore describe each model together with its CLI"）；inconclusive 记 0 分、底座由验收员运动学摆位；逐项判决 1/4 翻转、聚合分多数变化 < 5（§6）；公私分割不隔离训练数据熟悉度；纯仿真无真机；补充材料与 §6.1 后半不在缓存。 |
| 2612.05553 World as Interface | judgment / fits / observe_act_interface + harness_memory_skill_reuse（K103 / K102 / K301） | **落选（第 3 次）**：缓存自 12-04 未变、仍 v1，两条重选条件均未触发——§4 开头仍写 "Full ablation results, interaction examples, and runtime and cost analyses are provided in Appendices C, D, and E"，缓存无 Appendix C–E；各变体仍单次运行；Qwen3.8-27B 上 Full 仍反降（SR 53.00 → 49.00，"the results do not identify the relevant capabilities"）。逐项消融 +2.40 / +1.60（n=1000）接近二项噪声的判断不变。重选条件不变。 |
| 2612.01893 KARD | capability / fits / harness_memory_skill_reuse + code_policy_trial_revision（K302 / K303 / R05） | 落选（第 5 次）：缓存自 12-02 未变。Table 1 表注仍写基线 "taken from the official leaderboard (Q0-Preview uses Claude Opus 5.5; others use GPT-6 Astra)"；同模型重跑对照只有 Qwen3.8-Flash-Next 31.4 → 36.8±2.7（Table 3）；Table 4 消融 6 任务 × 4 布局 = 24 对、Full 95.0±3.7；真机仍只有摘要一句、无次数。重选条件不变（同模型 leaderboard 重跑或真机试次数）。 |
| 2611.40563 CaAP | capability / fits（rev1）/ planner_composes_code_and_policies + external_verification_control + harness_memory_skill_reuse（K105 / K202 / K303 / K804） | 落选（第 6 次）：缓存自 12-01 未变。Fig. 5(c) 消融干净（多轮 Base 29.3 → +Handoff 47.7 → +SAPM 49.7 → 两者 55.0，同模型同预算），同模型预算匹配的 ASPIRE 复现 45.2 vs 73.1（Table 2）；但真机仍只有一任务一段演示一次冻结运行（§5.6）、LIBERO-PRO 零样本对照全部跨模型（Table 1）、适配后 73.1% 只报 ever-success（§5.1 原句仍在）。重选条件不变（真机试次数）。 |
| 2611.38435 ReflexMem | capability / fits / harness_memory_skill_reuse + external_verification_control（K301 / K202） | 落选（第 6 次）：缓存自 12-01 未变。验证器仍只给下游成功率、无 FP / FN；"A rejected event stays pending while the policy keeps acting" 的卡住率未量化；头条 92.9%（743/800）仍混 agent 写的运动例程（同发布策略执行全部 16 任务 80.9 vs SimpleARM 67.2；11 个策略执行任务 93.3 vs SimpleMemVLA 90.2）；RMBench 88.0 仍低于 SimpleMemVLA 91.6。重选条件不变。 |
| 2611.39194 ATLAS | capability / fits / observe_act_interface + external_verification_control（K103 / K202） | 落选（第 6 次）：缓存自 12-01 未变。Table 3 注仍写 "Sessions differ in contact and target calibration; our apple run also uses a camera correction, so these runs compare deployed configurations"；每格 20 次无区间；单一 agent（Claude Opus 5.5）单机器人（G1）。重选条件不变（同标定会话受控对照或跨 agent）。 |
| 2611.39595 六级量表 | judgment / fits / harness_self_optimization + harness_effect_evaluation（K401 / K803 / K804） | 落选（多期）：缓存自 12-01 未变，仍从 §5.5 直接跳到 §9，§6–8（L3 / L4 / L5 结果）未缓存、§9 尾句仍在 "…for whic[…]" 截断；跨仓论文，RSI 侧已发布。 |
| 2611.40568 LabApprentice | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse（K401 / K201 / K303） | 落选（多期）：缓存自 12-01 未变。作者 Limitations 原句仍在："Each condition was run once, so each control ratio rests on a single pair of runs, and the controls ran after the runs with the store. The study used one bench, one operator and one model."；q4=partial 的三个 K401 失败条件均成立。另见 correction C-031-1（材料清单表述）。 |
| 2611.40769 RoboVerify | judgment / partial / sample_verify_select + harness_effect_evaluation（R06 / K805 / K803） | 落选（多期）：缓存自 12-01 未变。§6 "Verification finds the right action" 仍在 "we compare RoboVerify end to end with two variants on the 120 episodes … The model, nu[…]" 处截断——q4=partial 的唯一依据（验证 vs 随机选 / 多数票的闭环对照）仍不可核对；真机三任务只给百分比（20.8% → 75.0%，Astra 79.2%），试验次数全文未写。另见 correction C-031-2。 |

## 为什么是这 1 篇（不凑数）

- **新理由（范围核对）**：RoboSimReady 此前三期让位的唯一理由是"lead 未确认范围"，三期都没有对 docs/EVIDENCE.md 与在库先例做核对。本期核对：EVIDENCE.md 明文把"环境"基准与评测方法学列为 B 类收录，排除项只针对"没有具身对象的 coding agent"；在库 2611.23816 RoboDx 是同一类边界（被评 coding agent、验证器在仿真里驱动判定），024 期单席核实范围后已发布。加上简报明示"若入选须显著注明该边界"，程序条件由"等确认"变为"注明即可"。这不是对上期理由的原样翻案：上期理由（"不在具身闭环 ⇒ 待确认"）经 EVIDENCE.md 原文核对不构成范围外。
- **机制**：三段证据链——(1) 把"仿真就绪"写成数值门（五条，§3.3）并与机器人测试分离，"a stable asset may still have the wrong geometry, a jammed joint or an unusable collider"；(2) 验收员先受试：已知好件 / 坏孪生件逐赛道逐引擎校验，并如实报出一处漏判（12 / 13）——对应 EVIDENCE.md 证据等级判定规则 3"学习型验证器要单独审计"的基准侧做法；(3) 可满足性对照：人类专家用同样观测 45 min 内修好 30 件 × 3 赛道全部通过，排除"要求本身做不到"；再加级联分解（27% → 12%）。对本领域读者的直接用途：用 coding agent 建训练 / 评测用仿真之前，先过数值门再做机器人测试，外观分单列。
- **为什么不选 0**：池内 9 篇里只有本篇从未因论文内容让过位，其余 8 篇的让位理由今天逐篇重读后都仍成立（见"原文核对"）；本篇 12-09 后滑出当日池。按"不为凑数"自查：若当期有 2–3 篇强新进，本篇多半排不进前三；但在本期池内它是一篇机制在库未覆盖、证据边界清楚的 B 类评测，不是为填数而做。
- **成本侧如实写**：榜单是"模型＋CLI"组合、前两名区间重叠；inconclusive 记 0 分与验收员摆底座使交互分偏严；逐项判决 1/4 翻转；画报不把 43 / 100 写成模型能力分，也不把 27% → 12% 写成某个 agent 的成功率。

## 与现有 86 张 ready 的机制重复压力（入选 1 篇）

- 计数口径：按各 ready 篇最新一条 L1 / L2 记录（跨全部 run）的 cards 实点——external_verification_control 32、harness_effect_evaluation 26、observe_act_interface 25、harness_memory_skill_reuse 9、code_policy_trial_revision 9、planner_composes_code_and_policies 9、harness_self_optimization 8、privileged_teacher_supervision 7、offline_harness_distillation 6、harness_native_rl 5、trained_vlm_vla_hierarchy 4、learner_state_teacher_correction 4、multi_robot_llm_coordination 3、sample_verify_select 3；问题族 F2 42、F1 34、F0 29、F3 28、F4 21、F5 10。RoboSimReady 入库后评测 27（在库第二多）、F2 43、F0 30。
- **harness_effect_evaluation（26 张）**：在库 B 类评测 / 审计的最近邻有四张。25179 SimAudit（审计三基准的 success checker：61 缺陷，Verified checker 重评）——对象是"判成功的尺子"；本篇对象是"被建出来的世界"，尺子（验收员）用坏孪生件自校。02012 RoboEscape（程序生成的逃生间：符号草稿 → BFS 计划 → 文本审查 → Isaac Sim 参考控制器物理准入，穿透 < 5 mm）——准入是基准生成器内部的筛选；本篇的就绪门是对第三方 agent 产出做测量，且门后有机器人任务级联。31894 RESET（一次演示重建可接触世界，练习前用示范回放＋轮廓 IoU 检查世界）——回放检查与本篇示范赛道同向，但 RESET 是方法篇、单一世界；本篇跨三赛道两引擎并校准验收员。23816 RoboDx（隐藏验证器经 592/592 参考修复、1480/1480 错误修复校验）——"验证器先用已知好 / 坏件校准"同一做法，对象是修复完整性而非资产可用性。
- **判断轴**：F2"看起来对 ≠ 能用"与 22295（嵌入相似 ≠ 闭环效用）、18123（LLM 会写坐标但坐标似然不是空间）同属"代理信号不等于效用"，本篇新增的是"渲染保真度不等于机器人可用"，并在库首次给出 Real2Sim 资产侧的级联分解。
- **覆盖面**：在库 86 张没有一张评 coding agent 的 Real2Sim 资产产出；本篇补的是"环境构建评测"一格，代价是评测卡继续变厚（27）。若总控认为评测卡已饱和，本篇让位的损失小于 A 类新进，可回退。

## 原文核对（全部 9 篇）

- 九篇缓存 mtime 均未变（05553 12-04 08:48；01893 / 00957 12-02 09:46–09:47；其余六篇 12-01 09:16–09:17），无 .full.txt，无新版本。本期逐篇用 Python 整行读缓存全文后核对：
  - **RoboSimReady** 逐段读完：摘要 / §1 / §3.1–3.3 / §4–4.3 / §5–5.3（Table 2 / 3 表体）/ §6（Table 4 表体）/ §6.1 至截断处。L2 的两条 facts、q3_loss、subcard_checks 逐格一致（Table 2 各格、级联 27% / 12% / 76% / 56% / 41% / 2%、校验 25/25、7/7、19/19、5/5、10/10、12/13、9 项、16 项 / 引擎）。
  - **05553** 读完：Table 2–5 表体、§4.3 消融（+2.40 / +1.60、Semantic Map SPL 48.14）、跨模型段（Qwen3.8-27B 反降）与 L2 一致；Appendix C–E 仍缺。
  - **KARD** 读完：Table 1–5 表体与 L2 两条 facts 一致。
  - **CaAP** 读完：§4.1–4.4、§5.1–5.6、Table 1 / 2 与 rev1 记录一致（Fig. 5(c) 四个数、3,000 次 rollout 的 1,617 / 1,487 / 480 / 350）。
  - **ReflexMem / ATLAS** 读完：Table 1–3 表体与 §4.4–4.6 数字与 L2 一致。
  - **39595** 读完：§2–§5.5、§9（至截断）与 L2 一致；§6–8 仍缺。
  - **40568 / 40769** 读完：落选依据的原文语句均仍在（40568 §5 Limitations 原句；40769 §6 Fig. 8 对照段截断）；两篇 L2 的材料清单表述与缓存不符，见 correction。

## correction 条目（2 条；不改档位，批文件未改）

- 030 已把这两处记为"核对小注 (b)(c)"并写"是否发 correction 请 lead 定"，lead 未裁定；本期按简报"发现 L2 有实质错误只在 selection 文件记 correction 条目"正式记账。两处都是**记录事实与缓存不符的材料清单错误**（会让后续班次等待并不存在的"缓存补齐"触发条件），不涉及 q1–q4、档位、证据状态与下一步。
- **C-031-1 · 2611.40568 LabApprentice（inc-l2-24）**：L2 的 K201 paper_evidence 与 biggest_gap 记"§4.5 检验'仪器读数是否引导执行'正文被截断；§3 'Instruments as step-level verifiers' 在'99% 每步成功…'处截断，误判率未缓存""§4.3 逐任务时间表…被截断，22–59% 仅有摘要区间"。12-01 缓存（33,253 字节，mtime 09:16，早于该 L2 记录 09:37）实含 §3–§5 全文与 Supplementary S1–S3、S4.1 前半：§4.3 给出逐任务降幅（Pour 21:22 → 8:40 = 59%、Heat 25:07 → 19:37 = 22%、Split 48:23 → 26:44 与 48:12 → 22:17、Calibrate 20:14 → 15:27）与空存储对照（Pour-C 23:12、Heat-C 25:22、Split-C 78:46）；§4.5 "Instrument verification" 写明天平流＋提前停止余量决定停、旋钮间读显示、Hydrogel 显示分类器（7,388 帧、自标参考裁剪）。仍核对不到的是验证器逐报告误判率与假阳 / 假阴统计——全文未报，不是截断。**应改**：paper_evidence / biggest_gap 的"截断"改为"全文未报"；K201 verdict（unknown）、q4=partial、P3 / confirmed / to_l3 不变。
- **C-031-2 · 2611.40769 RoboVerify（inc-l2-24）**：L2 的 biggest_gap 记"§5.1 主表…、§5.2 真机设置与试验次数…均被截断"，R06"真机与消融是否小样本"的 paper_evidence 记"20.8% → 75.0% 的试验次数与任务范围在截断部分"。12-01 缓存（27,094 字节）实含 §5.1（520 集 19.8% → 46.0% vs Astra 51.4%；RoboDojo 25.0 → 50.5 / 55.0、RoboCasa 9.4 → 33.3 / 38.3、PolaRiS 25.8 → 56.7 / 64.2；每集成本 $1.09 vs $11.18、$1.69 vs $13.76、$0.87 vs $6.45）与 §5.2（Build roof / Fold cloth / Tidy into basket，20.8% → 75.0%、Astra 79.2%，叠布 12.5% → 87.5%）；真机每任务次数全文未写（百分比与每任务 8 次相容，不作事实），方差未报。真正截断的是 §6 "Verification finds the right action" 与 Appendix D / E / F / G。**应改**：材料清单改写；R06 verdict（unknown）与 q4=partial 的依据（验证 vs 随机选 / 多数票的闭环对照不可核对）不变；档位不变。
- 其余 7 篇 correction 0。核对小注（不改记录）：RoboSimReady L2 的"交互对照 9 项"未注引擎——原文 "the 9 interaction controls, the point-cloud controls and the 16 public replay controls per engine" 中 "per engine" 只明确修饰回放对照；画报按"未分列 / 未给项数"处理。

## 池子评估（供总控决定 park 与回池触发条件；本期已发布 1 篇，仍附）

| paper | 建议 | 回池触发条件 |
|---|---|---|
| 2612.05553 World as Interface | 留在当日池作首选备选至 12-11 滑出；滑出后不自动 park，等 v2 | Appendix C–E 缓存补齐且含 ≥ 3 次重复的区间，或弱 agent 上不降的证据（v2） |
| 2612.01893 KARD | 滑出后建议 park | 同模型 leaderboard 重跑，或真机试次数（v2） |
| 2611.38435 ReflexMem | 滑出后建议 park | 验证器 FP / FN 与待定卡住率（Appendix A.2 / C / E / G 补缓存或 v2） |
| 2611.39194 ATLAS | 滑出后建议 park | 同标定会话受控对照，或第二个 agent（v2） |
| 2611.39595 六级量表 | 建议 park（跨仓，RSI 侧已发布） | Embodied 侧 §6–8 缓存补齐 |
| 2611.40568 LabApprentice | 建议 park（每条件单次是论文固有设计，补缓存无济） | v2 给出重复运行与对照在前的受控比较 |
| 2611.40769 RoboVerify | 滑出后建议 park | Appendix F 补缓存（验证 vs 随机选 / 多数票的闭环对照） |
| 2611.40563 CaAP | 滑出后建议 park | v2 给真机试次数与适配后 final success |

- 说明："park / 回池"是 next_action 字段，应由 Sol 或总控改批文件，本席只给建议。九篇都只有节选缓存、无 .full.txt；上表多数触发条件依赖补抓或 v2，而补抓不在日班权限内（不联网）。
- **池子预警**：无新进时，12-01 批 6 篇（ReflexMem / ATLAS / 39595 / 40568 / 40769 / CaAP）12-08 班后滑出，12-02 批的 KARD 12-09 班后滑出，12-04 的 05553 12-11 班后滑出。班内已新进 5 篇（未读），下期应以它们为主；RoboSimReady 已发布。

## Reel 制作（发布 1 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2612.00957 | 读片灯箱（浅灰灯箱边框＋深藏青片基＋等宽读片信息行与米白纸质标签条＋全无衬线题头带青色高亮与琥珀副题＋四枚琥珀左边线数字块＋§1 问题 / 原则两卡＋§2 验收线（五阶段盒＋四枚青色箭头＋五道门条＋三类机器人测试、红色虚线"不过门 → 记 0"）与三只说明盒＋§3 评估器校验表与坏孪生件八枚标签＋§4 三条级联比例条（嵌套条）与 Table 2 六行表＋琥珀虚线边界框两栏（边界 / 读法）） | 首检即过（渲 4 首次全量检查通过；渲 1–3 为填页与溢出调整，渲 5–9 为条高、两栏对调、对比度配色与三处事实性措辞订正，均记于 QA.md），零重做 |

版式与近三期（028 取景框 / 裁决回执，029 逐项操作票 / 自举配方卡 / 助教错题本，030 信号所放行台）及在库深色版式（24100 / 26196 / 26414 / 22295 / 19912）均不同源；全无衬线，嵌入字体仅 Noto Sans CJK SC 与 Noto Sans Mono CJK SC。HTML 加 `@page{size:1200px 1700px}` 与 `print-color-adjust:exact`，PDF 单页、文字层可提取（5,771 字符、无 U+FFFD）。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图。视觉 QA 以程序化实跑渲染结果，QA.md 记"程序化实检通过、pending_visual_qa"：

- `reel/qa-geo.js`＋`reel/qa-extra.js`＋/tmp/s031reel/qa3.js：overW=0、overH=0、wide=[]、clipped=[]、overlaps=[]、overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；最小字号 10.127px。
- qa4.js：glyphOut=0、spill=0、glyphHit=0；qa5.js：55 个多行元素 231 行，lineHit=0；qa6.js / qa7.js / qa8.js / svgw.js：全 0、渲染比 1.000。
- **双缩放（本期新口径）**：同一 HTML 在 DSF=1（打印，PDF 与之一致）与 DSF=2（PNG）下逐行高度有 1–3px 亚像素差，全套脚本在两种缩放下各跑一遍，均通过。
- **qa9.js / qa9.py（本期新增）**：盒内文字不出盒（boxOut=0）；单行元素行数；比例条标签不裁切、条外缘 1.5px 无墨迹；两栏自然高度（149 / 147、201 / 202、343 / 367）；片基内整行同色扫描（只剩 12–13px 块间距与 21.5px 页脚间距）；四边边框色均匀（标准差 0）、片基留白带无内容像素；PNG 前 40 色都在调色板或为抗锯齿混色；WCAG 对比度（文字最低 4.84，条色对底 ≥ 3.0）；PDF 栅格与 PNG 逐带最优偏移 0–1px、残差 1.1–3.8。
- `reel/qa-blank.py`：content_bottom 3379/3400（99.4%）、无 ≥60px@2x 空带——但本版页边是浅色边框，行标准差判不出片基内的空带，故另做 qa9 的片基内扫描。
- 重做计数口径与 021–030 一致：首检判 fail 前的产出调整记于 QA.md"生产期迭代"，不计重做。本期一张首检即过、零重做。**本期教训**：(1) dump-dom 与截图的设备缩放不同会让 DOM 坐标与像素差 5–6px，像素级检查必须用同一缩放取坐标，几何检查要两种缩放都跑；(2) qa-blank 对带浅色页边的深色版式失效，要用"片基内整行同色"扫描；(3) 行盒（em 盒）比字高大 1.448em，12px 的条放不下 10px 字，条高 ≥ 1.5em 才留得住墨迹边距；(4) 白字对赭褐 / 绿条的对比度会掉到 3 以下，条色要压暗到相对亮度 ≤ 0.17。

## 账目（reel/README.md 与根 README.md）

- 上期表行 86（本期重新实点：`grep -c '✅ ready'` = 86；`git ls-files reel | grep -c poster.png$` = 86；目录实点不含 4 个 QA-fail = 86），目录与表行一致。
- 本期：表行 86＋1＝**87**；目录实点（不含 4 个 QA-fail 遗留目录）86＋1＝**87**，两处一致。头部 "86" → "87"，"68 张来自增量 run" → "69 张"；031 期盘点句追加；"选择与制作"追加 031 条目。根 README 头部追加 "; 9 P3-confirmed (no new entries at brief time: World as Interface + KARD/ReflexMem/ATLAS + RoboSimReady/CaAP + 3 reused; 5 new P3-confirmed landed mid-shift, left for next) → +1 poster (selection-031)"、"86 posters" → "87 posters"。
- 下期备选：**5 篇班内新进**（2612.06920、2612.06958、2612.07064、2612.07080、2612.07435；本席未读原文，仅见 L2 判断）；**2612.05553 World as Interface**（Appendix C–E 缓存补齐且含 ≥ 3 次重复的区间，或弱 agent 上不降的证据）；其余按上表触发条件。**池子预警**：12-01 批 6 篇 12-08 班后滑出、12-02 批 KARD 12-09 班后滑出、12-04 的 05553 12-11 班后滑出。

## 交付与未动项

- 新增：`reel/2612.00957/`（poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore:193 保留本地）、`selections/selection-031.md`、`reel/README.md`（头部、1 新行、031 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`inbox/` 相关未跟踪 / 删除文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具；批文件与 `l2-queue*` 共享账本未改（correction 只记于本文件）；巡检班内并发写入的 `batches/inc-l2-31.jsonl`、`inc-l2-32.jsonl`、`materials/`、`progress.md` 未读未改未提交。
- 工具目录：/tmp/s031reel（新建；从 /tmp/s030reel 复制 qa / qa3–qa8 / svgw 十二个脚本并改路径、加 DSF 开关，新增 qa9.js / qa9.py、scale.py、gap.py、widow.*、full.sh）；未写入 /tmp/s030reel。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；缓存缺图体、§6.1 后半与补充材料，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
