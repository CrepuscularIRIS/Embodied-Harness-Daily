# Selection 030 — Embodied 滚动选题（2026-12-06）

- 执行模型：glm-5.4[1m]（单席，论文雷达日班；无图像输入）
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：10 篇 P3 / confirmed / to_l3（批文件 mtime 12-01 / 12-02 / 12-03 / 12-04，7 天内；git 已跟踪的 reel/<pid>/ 均不存在）。**本期无新进**（仓库今天没有 Grok collect 新候选，也没有新的 L2 批）：**上期首选备选 1 篇**（2612.02981 ANCHOR）；**上期落选 1 篇**（2612.05553 World as Interface）；**多期备选 3 篇**（2612.01893 KARD、2611.38435 ReflexMem、2611.39194 ATLAS）；**条件候选** 2612.00957 RoboSimReady（B 类边界，lead 未确认范围）；**CaAP** 2611.40563（rev1 后 q4=fits）；**其余 3 篇复用池**（39595 / 40568 / 40769，缓存自 12-01 未变）。11-28 批的 7 篇（32245 / 33144 / 33739 / 34675 / 23855 / 30101 / 31115）今日滑出 7 日当日池（批文件 mtime 7.93 天）成老积压。老积压按各篇最新 L2 记录实点 51 篇（P3 / confirmed / to_l3、无 tracked reel 目录、无本地 reel 目录；总控简报记 52，差 1 未逐一定位；另 4 个 QA-fail 遗留目录不计），默认不纳入，本期未纳入。
- 结果：**入选 1 / 发布 1 / fail 0 / corrections 0**。一张首检即过、零重做，程序化实检 + pending_visual_qa。成品表行 85 → **86**；目录实点（不含 4 个 QA-fail 遗留目录）85 → **86**，两处一致；头部同步。

## 候选总账（10 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2612.02981 ANCHOR | capability / fits / observe_act_interface + external_verification_control + harness_effect_evaluation（K104 / K103 / K201 / K202 / K802 / K803） | **入选（030-1）**：模块化工具调用 agent 仍让基础模型在环内用文本 transcript 记状态、自评视觉接地、直接派发不可逆运动（§I）。ANCHOR 把 harness 形式化为 H = ⟨A, K, S, V, ρ⟩，四条不变量 R1–R4：规划器只发类型化原语（Table I 十二个）、状态外置且只随核实结果更新、风险不对称的预执行门控 v_t ∈ {exec, corr, rej}、门控对格式错 fail open 且规划器可替换（§III-A，Algorithm 1）。**Table II（R2R-CE val-unseen 100 集，固定 Qwen3.8-27B）**：AgenticNav 48 SR / 33.57 SPL / 72 OSR / 61.58 nDTW / 5.65 NE → ANCHOR 63 / 43.80 / 72 / 56.40 / 4.33；监督学习 AwareVLN * 63、LightNav-0 * 67；零样本更大骨干 AgenticNav（GPT-5.5）55、（Gemini-2.5-Pro）58。**OSR→SR 转化**：两者都有 72 条到过目标 3 m 内，ANCHOR 63/72（87.5%）、AgenticNav 48/72（66.7%），差在未筛选的门口过冲与过早停止（§IV-B）。**Table V 留一消融**（全量 63 / 43.80，每格都保留 MolmoPoint）：去预执行点核对 39 / 29.96、去到访记忆 32 / 24.10、去执行后巡行核对 28 / 20.40、去 MOVE_BACK 39 / 29.60、去地图分析 38 / 29.80；作者归因：巡行核对降幅最大（只查 Nav2 到达会漏掉进相邻的错误房门）、到访记忆（重复的走廊来回与冗余扫描），其余三项合并报告为 38–39、未单独归因。代价：nDTW 56.40 < 61.58；含点否决的 30 集均值 43.1、其余 70 集 62.1，触发空间循环警告的 8 集 25.5，两者皆无的 68 集 63.3。**Table IV**：换 Gemma 4-26B-A4B 零代码 / 提示改动，SR 63 → 24、OSR 72 → 40（可达性仍受无状态规划器限制）。**Table III（OmniGibson 五项 R1Pro 适配任务 × 5 个随机初始配置，未见住宅）**：部分完成 q-score，RLC（演示训练的 2025 BEHAVIOR Challenge 冠军，同实例评测）→ ANCHOR（Claude Opus 5.5）：0.600 → 0.867、0.200 → 0.533、0.250 → 0.850、0.132 → 0.465、0.150 → 0.650，均值 26.6 → 67.3。边界：纯仿真无真机、全部单次运行无方差、AgenticNav 基线为 [15] 报告的数字（本文未声明重跑）、OmniGibson 为作者适配任务且策略对 VLM agent 的跨类对照、门控 FP / FN 未报告、缓存缺 §II 与 §III-D 后半 / §III-E。 |
| 2612.05553 World as Interface（3DWorld-Nav） | judgment / fits / observe_act_interface + harness_memory_skill_reuse（K103 / K102 / K301） | **落选（第 2 次）**：缓存自 12-04 未变、仍 v1，两条重选条件均未触发——§4 开头仍写 "Full ablation results, interaction examples, and runtime and cost analyses are provided in Appendices C, D, and E"，缓存无 Appendix C–E、Table 6 / Fig. 4 图体；各变体仍单次运行；Qwen3.8-27B 上 Full 仍反降（SR 53.00 → 49.00、SPL 27.98 → 21.72，"the results do not identify the relevant capabilities"）。逐项消融 +2.40 / +1.60 在 n=1000 下接近二项噪声的判断不变。与 ANCHOR 同为导航接口篇但不同轴：05553 问"agent 如何检查已积累的空间证据"（可渲染重建 + 视角控制），ANCHOR 问"执行职责归谁"（类型化原语 + 运行时状态 + 门控）；不构成同题去重。重选条件不变。 |
| 2612.01893 KARD | capability / fits / harness_memory_skill_reuse + code_policy_trial_revision（K302 / K303 / R05） | 落选（第 4 次）：缓存自 12-02 未变。Table 1 表注仍写基线 "taken from the official leaderboard (Q0-Preview uses Claude Opus 5.5; others use GPT-6 Astra)"——同模型但未重跑、预算不匹配；同模型重跑对照只有 Qwen3.8-Flash-Next 的 31.4 → 36.8±2.7（252 回合）；Table 4 消融 6 任务 × 4 布局 = 24 对、Full 95.0±3.7；真机仍只有摘要一句 "Physical trials demonstrate online correction under grasp slip, transparent-object depth failure, and occlusion"，无次数。重选条件不变（同模型 leaderboard 重跑或真机试次数）。 |
| 2611.38435 ReflexMem | capability / fits / harness_memory_skill_reuse + external_verification_control（K301 / K202） | 落选（第 5 次）：缓存自 12-01 未变。验证器仍只给下游成功率、无 FP / FN；"A rejected event stays pending while the policy keeps acting" 的卡住率未量化；头条 92.9% 仍混 agent 写的运动例程（同发布策略执行全部 16 任务 80.9 vs SimpleARM 67.2；11 个策略执行任务 93.3 vs SimpleMemVLA 90.2）；RMBench 88.0 仍低于 SimpleMemVLA 91.6。重选条件不变。 |
| 2611.39194 ATLAS | capability / fits / observe_act_interface + external_verification_control（K103 / K202） | 落选（第 5 次）：缓存自 12-01 未变。Table 3 注仍写 "Sessions differ in contact and target calibration; our apple run also uses a camera correction, so these runs compare deployed configurations"；每格 20 次无区间；单一 agent（Claude Opus 5.5）单机器人（G1）。重选条件不变（同标定会话受控对照或跨 agent）。 |
| 2612.00957 RoboSimReady | judgment / fits / harness_effect_evaluation（K804 / K801 / K803） | 条件候选 → 仍不制作：缓存自 12-02 未变，§6.1 仍在 "Only 27% of room sessions […]" 处截断；K803 仍 fails（每模型绑定默认 CLI，"Results therefore describe each model together with its CLI"）。**范围仍待 lead 确认**（被评 coding agent 在沙盒里写 MJCF / USD，不在具身闭环）；本期不作范围裁定。提示：其批文件 mtime 为 12-02，12-09 后滑出 7 日当日池，若要纳入需在此之前确认。 |
| 2611.40563 CaAP | capability / fits（rev1）/ planner_composes_code_and_policies + external_verification_control + harness_memory_skill_reuse（K105 / K202 / K303 / K804） | 落选：缓存自 12-01 未变。Fig. 5(c) 消融干净（多轮 Base 29.3 → +Handoff 47.7 → +SAPM 49.7 → 两者 55.0，同模型同预算），但真机仍只有一任务一段演示一次冻结运行（§5.6）、LIBERO-PRO 零样本对照全部跨模型、适配后 73.1% 只报 ever-success。重选条件不变（真机试次数）。 |
| 2611.39595 六级量表 | judgment / fits / harness_self_optimization + harness_effect_evaluation（K401 / K803 / K804） | 落选：缓存自 12-01 未变，仍从 §5.5 直接跳到 §9，§6–8（L3 / L4 / L5 结果）未缓存、尾句仍在 "…that wou[…]" 截断；跨仓论文，RSI 侧已发布。 |
| 2611.40568 LabApprentice | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse（K401 / K201 / K303） | 落选：缓存自 12-01 未变。作者 Limitations 原句仍在："Each condition was run once, so each control ratio rests on a single pair of runs, and the controls ran after the runs with the store. The study used one bench, one operator and one model."；q4=partial 的三个 K401 失败条件（同任务重复测收益、每条件单次、单提议者）均成立。 |
| 2611.40769 RoboVerify | judgment / partial / sample_verify_select + harness_effect_evaluation（R06 / K805 / K803） | 落选：缓存自 12-01 未变。§6 "Verification finds the right action" 仍在 "we compare RoboVerify end to end with two variants on the 120 episodes … The model, nu[…]" 处截断（Fig. 8 闭环对照：验证 vs 随机选 / 多数票）——q4=partial 的唯一依据仍在；真机三任务只给百分比（20.8% → 75.0%，Astra 79.2%），试验次数未在正文。重选条件不变（Appendix F 可核对）。 |

## 为什么是这 1 篇（不凑数）

- 本期无新进，池内全是备选 / 多期落选篇。028 给 ANCHOR 的让位条件是"本期接口侧有新进（05553）"，并写明"某期无接口侧新进时以 OSR→SR 转化 + 留一消融为主轴制作、如实写基线出处"；029 重申。本期接口侧无新进、缓存未变无 v2，条件满足，兑现。
- **机制**：ANCHOR 的证据链是三段——(1) 同骨干同 100 集、OSR 同为 72 而 SR 48 → 63：增益不在"找路"而在"收尾"（停进目标区、走错门能纠），把 harness 的贡献定位到停止与恢复；(2) Table V 五个留一消融每格都保留 MolmoPoint（作者明写），SR 降到 28–39，排除"增益来自指点模型"；(3) 换骨干 Gemma 零改动 OSR 72 → 40：可达性由规划器决定，harness 管的是规划器够得着的部分。三段分别对应 F1 归因的三个混淆（部件 / 指点模型 / 骨干），是本卡在库少见的完整拆分。
- **不选其余 9 篇的理由**都在上表：05553 / KARD / ReflexMem / ATLAS / CaAP / 40568 / 40769 / 39595 的重选条件本期均未触发，缓存逐篇重读后上期让位理由所依赖的原文语句都仍在（见"原文核对"），没有可成立的新理由，不原样翻案；RoboSimReady 的范围裁定权在 lead，不越权。
- **成本侧如实写**：nDTW 56.40 低于 AgenticNav 61.58，作者自己拆到回合（点否决 30 集 43.1、循环警告 8 集 25.5）；画报不把 +15 写成无代价。

## 与现有 85 张 ready 的机制重复压力（入选 1 篇）

- 计数口径：按各 ready 篇最新一条 L1 / L2 记录（跨全部 run）的 cards 实点——external_verification_control 31、harness_effect_evaluation 25、observe_act_interface 24、harness_memory_skill_reuse 9、code_policy_trial_revision 9、planner_composes_code_and_policies 9、harness_self_optimization 8、privileged_teacher_supervision 7、offline_harness_distillation 6、harness_native_rl 5、trained_vlm_vla_hierarchy 4、learner_state_teacher_correction 4。ANCHOR 入库后接口 25 / 验证 32 / 评测 26。
- **observe_act_interface（24 张）**：导航接口在库为 04080（预建地图 vs 原始扫描）、06434（先写下要看到什么）、01567（冻结策略动作块上的 critic 仲裁）、03306（冻结 VLM 自导探索）、26414（接口适应 vs 权重量适应）、27499（设计者 agent 重写 harness）。ANCHOR 与 27499 同为"同骨干换 harness"的头条，但 27499 的 harness 由 agent 逐轮重写（17 个 LLM 一致、留出 537），ANCHOR 是人写定的运行时并给出留一消融与转化分解——前者回答"harness 能否自动设计"，后者回答"harness 的哪一部分在起作用"。与 01567 相邻在"停止错误"：01567 在学习型策略的候选动作块上用 critic 重打分，ANCHOR 没有学习策略，停与走由无状态规划器在外置状态（清单 / 到访记忆 / 巡行核对）下决定。卡片障碍 "The frontier model can look after itself" 的反例方向：01560（RoboDojo，同模型换 harness 1.9 → 31.4）是操作侧，ANCHOR 是导航 + 移动操作侧且多了 OSR 分解。
- **external_verification_control（31 张）**：在库验证器多为部署期门控 / 交还（01567、01560、30550、25179、23816）。ANCHOR 的门控是预执行的语义过滤器（放行 / 纠正 / 否决）加执行后核对，贡献被 Table V 隔离（去点核对 −24、去巡行核对 −35），K201"验证器贡献被单独消融"成立；与 23816（注入故障校验过的隐藏验证器）不同——ANCHOR 的门控未经已知好 / 故意坏样本校验，作者自认不是安全证书，FP / FN 未报告，这条边界画报写在明处。
- **harness_effect_evaluation（25 张）**：K802 留一消融成立但只在 R2R-CE 100 集、单次运行、无跨骨干重复（K802 When-it-fails 判 fails）；K803 基线出处写清（AgenticNav 行引 [15]、未声明重跑）。与 34778（489,380 次 rollout 的受控研究）相比规模小得多，入选靠的是转化分解而非体量。

## 原文核对（全部 10 篇）

- 十篇缓存 mtime 均未变（05553 12-04；ANCHOR 12-03；KARD / RoboSimReady 12-02；其余六篇 12-01），无 .full.txt，无新版本。本期逐篇把缓存全文（含超长行，用 Python 整行读）读完后核对：
  - **ANCHOR** 逐段读完：摘要 / §I / §III-A（Eq. 1–3、R1–R4、Algorithm 1、Table I）/ §III-B（Eq. 4–6）/ §III-C / §III-D 前半 / §IV-A–E（Table II–V 表体）/ §V。L2 的两条 facts、q3_loss、subcard_checks 逐格一致。
  - **05553** 读完：Table 2–5 表体、§4.3 消融（Fixed 3D Views +2.40、Full 再 +1.60、Semantic Map SPL 48.14）、跨模型段（Qwen3.8-27B 100 回合反降）均与 L2 一致。
  - **KARD** 读完：Table 1–5 表体与 L2 两条 facts 一致（Table 4 Full 95.0±3.7 / 91.7%；Table 3 Qwen 31.4 → 36.8±2.7）。
  - **ReflexMem / ATLAS** 读完：Table 1–3 表体与 §4.4–4.6 数字与 L2 一致（ReflexMem 743/800、80.9 vs 67.2；ATLAS 38/60 vs 15/60、Table 3 注）。
  - **RoboSimReady / CaAP / 39595 / 40568 / 40769** 读完：就落选依据核对的原文语句均仍在（RoboSimReady §6.1 截断与 §5.1 "Results therefore describe each model together with its CLI"；CaAP §5.6 与 "Adaptation and interaction-cost comparisons report ever-success unless noted otherwise"；39595 §5.5 → §9 跳节与尾句截断；40568 §5 Limitations 原句；40769 §6 Fig. 8 段截断）。
- **correction 0 条**。核对小注（不改档位，判断不变）：
  - (a) ANCHOR 的 K803 paper_evidence 写"AgenticNav 数字标为「Reproduced in [15] under matched backbones」"——Table II 的 * 在其余零样本基线上，AgenticNav 各行无 *；实质（该行为 [15] 的数字、本文未声明重跑、交互预算未说明）成立，028 / 029 小注沿用，无 v2 不改记录。
  - (b) **2611.40568 的 biggest_gap 写"§4.3 逐任务时间表、§4.5 仪器读数引导执行的检验、§3 'Instruments as step-level verifiers' 后半均被截断，22–59% 仅有摘要区间"**——12-01 缓存实际含 Table 2 逐运行时间（Pour-1 21:22 → Pour-3 8:40 = 59%、Heat 25:07 → 19:37 = 22%、Split 48:23 → 26:44 / 48:12 → 22:17、Calibrate 20:14 → 15:27；空存储对照 Pour-C 23:12、Split-C 78:46、Heat-C 25:22）与 §4.5 "Instrument verification"（读数引导执行：天平流 + 提前停止余量、旋钮间读显示、Hydrogel 模板分类器自标参考裁剪）；仍核对不到的是验证器误判率与"读数是否引导执行"的对照统计。q4=partial 的依据是作者 Limitations（每条件单次、对照在后、单台面单操作员单模型），不受影响。
  - (c) **2611.40769 的 biggest_gap 写"§5.1 主表、§5.2 真机设置与试验次数…均被截断"**——缓存实际含 §5.1（520 集恢复率 19.8% → 46.0% vs Astra 51.4%、"closing 83% of the gap"；逐套件 RoboDojo 25.0 → 50.5 vs 55.0、RoboCasa 9.4 → 33.3 vs 38.3、PolaRiS 25.8 → 56.7 vs 64.2；每集成本 $1.09 vs $11.18、$1.69 vs $13.76、$0.87 vs $6.45）与 §5.2 设置（三任务 Build roof / Fold cloth / Tidy into basket，20.8% → 75.0%、Astra 79.2%，叠布 12.5% → 87.5%）；真机每任务次数未写（百分比与每任务 8 次相容，但不作事实）；仍截断的是 §6 Fig. 8 闭环对照（验证 vs 两变体）与 Appendix F，q4=partial 的依据不变。
  - 两条小注都是 Sol 按节 9000 字符上限读缓存造成的材料清单偏宽，退回 Sol 修订时只需改 biggest_gap 的文字；是否发 correction 请 lead 定，本期未改批文件。

## Reel 制作（发布 1 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2612.02981 | 信号所放行台（暖象牙纸底＋深靛题头带红 / 琥珀 / 绿三色灯牌排与圆形"放"章＋铁轨带（象牙双轨＋琥珀枕木）＋§1 现行做法 vs 四条不变量 R1–R4 与 Eq. 1–3 两卡＋§2 决策回路 SVG（上排 ①上下文渲染 → ②无状态规划器 → ③预执行门，下排 ④几何适配器 ← ⑤执行结果 ← ⑥执行后核对 ← ⑦状态转移，左侧回环；③ 右侧三灯信号机，rej 红线回 ①、corr 琥珀自环、exec 绿线进 ④；下方 Table I 十二原语行）与 Table V 留一消融六行条图（条右 SR｜SPL，右列作者归因）＋§3 两幅 10×10 百格图（绿 = 停进目标区、琥珀 = 到过没停、灰 = 没到，图下计数与转化率）与 Table II 六行节选、基线出处注、nDTW 代价注＋§4 Table IV 换骨干两行表与 OmniGibson 五任务 RLC / ANCHOR 双条图＋深靛虚线边界框（边界 / 对读）） | 首检即过（渲 1–6 为生产期迭代：超页 228 → 111 → 0、SVG 两行文字行距小于字形盒、L 形折线 bbox 误报、回环标签越出 viewBox、qa8 抓到双条图行基线穿过数值标签两轮；渲 7 首检），零重做，记于 QA.md |

版式与近三期（027 航海图舵角限位 / 点字卡 / 逃生间平面图，028 取景框 / 裁决回执，029 逐项操作票 / 自举配方卡 / 助教错题本）及在库其余 77 张均不同源。HTML 加 `@page{size:1200px 1700px}`，PDF 单页、文字层可提取（5,048 字符、无 U+FFFD），嵌入字体仅 Noto Sans / Serif CJK SC。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图。视觉 QA 以程序化实跑渲染结果（非省略），QA.md 记"程序化实检通过、pending_visual_qa"：

- `reel/qa-geo.js`＋`reel/qa-extra.js`＋/tmp/s030reel/qa3.js（沿用 026–029）：overW=0、overH=0、wide=[]、clipped=[]、overlaps=[]、overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；Noto Serif / Sans CJK SC 加载；最小字号 9.3px，SVG 内最小 9.3px（实渲染 ≥ 9.2px）。
- /tmp/s030reel/qa4.js：叶子文本 Range 字形矩形 vs 自身元素盒 / 所在 [data-qa] 块 / 两两相交——glyphOut=0、spill=0、glyphHit=0。
- /tmp/s030reel/qa5.js：多行文本逐行字形盒纵向相交——38 个多行元素 157 行，lineHit=0。
- /tmp/s030reel/qa6.js＋qa7.js：SVG 盒–盒、连线穿盒、箭头 / 圆点压文字、文字与 polygon / circle、文字越盒——全部为 0，盒内文字 14 处无越盒。
- **/tmp/s030reel/qa8.js（本期新增）**：(a) marker 箭头按 markerWidth / refX 还原三角后对盒与文字求交（qa6 的 polyBox 只查 polygon 元素，marker 不在 DOM 里，此前漏检）；(b) SVG 文字对同幅全部 rect / circle（含 data-qa-bg，qa3 / qa7 对这类盒不查边缘相交）；(c) 任意线宽线段是否穿文字盒（qa3 只查 stroke ≥ 2）——首检全 0。生产期它抓到双条图行基线穿过数值标签两轮（y+20 穿 ANCHOR 标签 6 处、y+23 穿下一行 RLC 标签 5 处），改为不画行基线。
- /tmp/s030reel/svgw.js：四幅数据图 viewBox 宽 vs 渲染宽——0.998 / 0.998 / 0.999 / 0.993。
- `reel/qa-blank.py`：无 ≥60px@2x 空带（content_bottom 3378/3400，99.4%）。像素边距：题头以下左右页边与页底暗像素 0；调色板直方图前 20 色均在 CSS 调色板内；各 [data-qa] 块暗像素占比 2.9%–88.1%，无空块。
- 重做计数口径与 021–029 一致：首检判 fail 前的产出调整记于 QA.md"生产期迭代"，不计重做。本期一张首检即过、零重做。**本期教训**：(1) qa3 对折线 path 按整体 getBBox 判线面相交，L 形回环会罩住大片空白区造成误报——多段连线拆成单段 path 再查；(2) qa6 的 polyBox 查不到 marker 箭头，qa8 补上；(3) 条图里的行基线会穿过相邻行的数值标签，且 qa3 对 stroke < 2 的线不查——qa8 的任意线宽线穿文字检查补上；(4) 半宽卡里的 SVG 要按卡片实际内宽设 viewBox 宽，否则文字随卡片宽度缩放（本期 551 / 630）。

## 账目（reel/README.md 与根 README.md）

- 上期表行 85（本期重新实点：`grep -c '✅ ready'` = 85；`git ls-files reel | grep -c poster.png$` = 85；目录实点不含 4 个 QA-fail = 85），目录与表行一致。
- 本期：表行 85＋1＝**86**；目录实点（不含 4 个 QA-fail）85＋1＝**86**，两处一致。头部 "85" → "86"，"67 张来自增量 run" → "68 张"；030 期盘点句追加；"选择与制作"追加 030 条目。根 README 头部追加 "; 10 P3-confirmed (no new entries: ANCHOR + World as Interface + KARD/ReflexMem/ATLAS + RoboSimReady/CaAP + 3 reused) → +1 poster (selection-030)"、"85 posters" → "86 posters"。
- 下期备选：**2612.05553 World as Interface**（Appendix C–E 缓存补齐且含 ≥3 次重复的区间，或弱 agent 上不降的证据）；**条件候选** 2612.00957 RoboSimReady（lead 确认 B 类范围后为评测槽首选；12-09 后滑出当日池）；2611.38435 ReflexMem（FP/FN 缓存补齐）、2612.01893 KARD（同模型 leaderboard 重跑或真机试次数）、2611.39194 ATLAS（同标定会话受控对照或跨 agent）、2611.40769 RoboVerify（Appendix F / Fig. 8 闭环对照）、2611.39595（§6–8 缓存）、2611.40563 CaAP（真机试次数）。**池子预警**：无新 L2 时，12-01 批的 6 篇（ReflexMem / ATLAS / 39595 / 40568 / 40769 / CaAP）12-08 后滑出当日池，12-02 批 2 篇 12-09 后滑出，12-04 的 05553 12-11 后滑出——届时若仍无新进与新理由，下期应为 0，不为凑数。

## 交付与未动项

- 新增：`reel/2612.02981/`（poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore:193 保留本地）、`selections/selection-030.md`、`reel/README.md`（头部、1 新行、030 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`inbox/` 相关未跟踪 / 删除文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具；批文件与 `l2-queue*` 共享账本未改（本期无 correction）。
- 工具目录：/tmp/s030reel（新建；从 /tmp/s029reel 复制 qa / qa3–qa7 / svgw 十二个脚本并改路径，新增 qa8.js / qa8.py、build.py）；未写入 /tmp/s029 与 /tmp/s029reel。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；缓存缺图体与附录，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
