# Selection 028 — Embodied 滚动选题（2026-12-04）

- 执行模型：glm-5.4[1m]（单席，论文雷达日班；无图像输入）
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：19 篇 P3 / confirmed / to_l3（批文件 mtime 11-28 / 12-01 / 12-02 / 12-03，7 天内；git 已跟踪的 reel/<pid>/ 均不存在）。**新进 3 篇**（12-03 L2：inc-l2-27 的 2612.02981 ANCHOR / 2612.03729 ActiveMoMa，inc-l2-28 的 2612.03306 冻结 VLM 自导探索）；**上期备选 3 篇**（2611.38435 ReflexMem 首选、2612.01893 KARD、2611.39194 ATLAS）；**条件候选** 2612.00957 RoboSimReady（B 类边界，lead 未确认范围）；**CaAP 2611.40563**（rev1 后 q4=fits）；**其余 11 篇复用池**（39595 / 40568 / 40769 / 32245 / 33144 / 33739 / 34675 / 23855 / 30101 / 31115 / 31201，缓存自 11-28 / 12-01 未变）。老积压 44 篇（含已五次让位的 2611.19952）默认不纳入，本期未纳入。
- 结果：**入选 2 / 发布 2 / fail 0 / corrections 0**，不为凑数制作第三张。两张首检各一处不过、各重做一次后通过（03306：h1 两行 em 字形盒纵向重叠；03729：平面图 SVG 渲染比例使刻度 <9px），程序化实检 + pending_visual_qa。成品表行 80 → **82**；目录实点（不含 4 个 QA-fail 遗留目录）80 → **82**，两处一致；头部同步。

## 候选总账（19 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2612.03306 Rethinking Active Perception with Passive VLMs | judgment / fits / observe_act_interface（K101 / K108） | **入选（028-1）**：探索策略一向与识别模型分开训练，前提是"识别模型预判不了动作会揭示什么"；本文让一个冻结 VLM（Qwen3.8-27B / Muse Glimmer-30B）自选原始相机 / 交互命令并决定何时作答，Goals/review 只多要求"说出缺的证据、预测动作会露出什么、对照审查"。留出 758 题 / 14 场景（37 场景留作训练与调参）、五条基线共用同一 Qwen 起点与 30 轮预算：直接选择 69.9 → Goals/review 75.5 宏，最强基线是**均匀随机** 64.3（+11.2；动作 6.2 vs 9.0，模型时间 530 vs 342 s），规划器 59.7 / VG-AVS 式选择器 63.9 / Explore-EQA 60.2 都低于随机；只看 13 个纯相机任务仍 +6.2（70.7 vs 64.5）。Table 2（2,420 题 / 17 任务）：Qwen 66.9 → 72.8，GT 视图 73.5（Δ −0.7）；Muse 65.8 → 68.3，GT 70.8（−2.5）；Qwen 在长期导航（65.0 vs 46.7）、线性对齐（84.0 vs 74.5）等 5 个任务上不低于 GT。关键判断：记录只在模型对它推理时有效——Full-thinking 66.9 → 72.8（+5.9），Non-thinking 59.6 → 60.1（+0.5）；Muse Low 65.3 → 63.8；换成 ReAct 自由推理（其余全同）微 68.4 → 65.0；探索推理使微 63.3 → 68.4，而基准设置下同一开关 <1 点。失败分解：765 个错误里 319 证据已足仍答错、191 主动提前停止、20 耗尽预算、234 不确定；多给 20 个动作只 8% 证据变足、26% 答对——"错在找哪些视图，不只何时停"。真机 LeKiwi 160 题 66.9% vs 初始视图 24.4% vs 人工 oracle 71.9%。边界：Goals/review 同时改写输出 / 停止条款并为三个镜像任务加指引（作者自认比较的是全部新增项合在一起）；只测两个强模型；每条件单次运行；基线为作者适配实现；增益伴随额外推理；真机臂部请求由 Claude 执行未消融；§5.2 结果表不在缓存 |
| 2612.03729 ActiveMoMa | capability / fits / learner_state_teacher_correction + external_verification_control（K601 / K603 / K204） | **入选（028-2）**：现行蒸馏把教师对失败技能的回复当真值；保存学生失败时的仿真器状态、真正执行 ≤10 个候选重试（教师 / 学生采样 / 参数网格）后，第一轮 63% 的失败状态无一成功（第二轮 53%，第十次重试只再救回 1.4%）；教师提的重试有效（够不着的放置 61 / 66 通过）但不执行时只弱区分可否恢复（38% / 24%，J=14），模仿它的学生更固执（示范 16% → DAgger 10% → 教师首选提案 3%）；只保留验证过的纠正又对"该放弃"的失败没有标签。ActiveMoMa 用执行结果标注回复的三个部分：决策（u=0 取最好的通过重试，u=1 取可执行的重规划）、参数化（执行推翻教师某类参数后改写该类标签）、重规划目标（执行 + 4 次学生调用，任务进度最高者）。隔离：无验证对照同 428 状态、同基础数据、只在标签 y 上不同；决策测试在 154 个未用于标签的失败状态（82 个来自训练未见场景）上单独进行。结果：不可恢复 / 可恢复状态的重规划率与 J——教师 38 / 24 / 14，底座 16 / 17 / −1，SFT 16 / 0 / 16，DAgger 10 / 0 / 10，无验证 3 / 0 / 3，仅验证重试 13 / 4 / 8，验证决策 54 / 24 / 30，+参数化 49 / 24 / 25，ActiveMoMa 54 / 13 / 41（学生超过教师，显著）；六任务 120 个未见实例 72.4 vs 无验证 66.4（教师 73.4，差异不显著），三难任务 36.6 → 38.4 → 42.4 → 49.0，浪费调用 8.9 → 5.2（少约 40%），第二训练种子 +6.1；捕鼠器 57.1 vs 教师 40.8（显著）。逐设计：固定重试上限耗尽 3.3% 但恢复减半、三难仍低 13.7 点；蛋"就地放下"83% vs 9–19%（教师 505 个此类状态只提过 3 次）；输入消融去掉失败报告内容 30% 决策改变、灰图 J 38 → 22；教师最高推理努力也只到 J 20。1.65 s / 决策 vs 教师 15.3 s。边界：真机 Astribot S1 四任务各一次叙述、无成功率；可恢复性相对于试过的候选（上界）；单基准单任务族；验证算力未与无验证基线匹配；单状态 RL 未改善整局分 |
| 2612.02981 ANCHOR | capability / fits / observe_act_interface + external_verification_control + harness_effect_evaluation（K104 / K103 / K201 / K202 / K802 / K803） | 落选 → **下期首选备选**：零样本 VLN-CE / OmniGibson 移动操作的执行运行时 harness（类型化语义原语 + 几何适配器返回结构化拒绝 + 程序化状态转移 + 预执行门控 / 动作后审计）；同骨干 Qwen3.8-27B 换 harness R2R-CE 100 集 val-unseen SR 48 → 63、SPL 33.57 → 43.80，OSR 同为 72 而转化 66.7% → 87.5%（增益全在最后一米）；Table V 留一消融 28–39（traversal audit −35 最大）；换骨干 Gemma 63 → 24。可取之处：固定骨干同 100 集的逐项留一比 27499（只在 Luna / Sol 上消融）完整。不入选理由：(1) 三张卡均高载——observe_act_interface 23 / external_verification_control 29 / harness_effect_evaluation 25 张 ready；"同模型换 harness"与 27499（56.7 → 68.0）、01560（1.9 → 31.4）同轴，"模型是主变量"与 34778 同判断，"OSR 同、SR 差 → 停止转化"与上期 01567（89.3% 失败以自己的 STOP 结束在 3 m 外）相邻；(2) 证据边界——AgenticNav 基线数字是否在本文重跑缓存未说明（Table II 的 * 注在其余零样本基线上，不在 AgenticNav 行）、全部单次运行无方差、OmniGibson 五任务为作者适配 BDDL 且对手只有演示训练的 RLC（Claude Opus 5.5 vs π0.5 跨模型）、纯仿真（真机为未来工作）、门控是 VLM 语义过滤器 FP/FN 未报告。重选条件：某期无接口侧新进时以"OSR→SR 转化 + 留一消融"为主轴制作并如实写基线出处；或 v2 补同预算重跑 / 重复区间 |
| 2611.38435 ReflexMem | capability / fits / harness_memory_skill_reuse + external_verification_control | 落选（第 3 次）：缓存自 12-01 未变，026 / 027 的重选条件"验证器 FP/FN 与待定卡住率可核对"仍不可满足；头条 92.9% 仍混运动例程；027 的重选条件不变（FP/FN 缓存补齐，或某期无接口侧记忆新进时以同执行器对照为主轴、如实写 FP/FN 未知）。本期记忆槽无新进，但首选备选位让给新进且证据边界更少的 ANCHOR |
| 2612.01893 KARD | capability / fits / harness_memory_skill_reuse + code_policy_trial_revision | 落选（第 2 次）：缓存自 12-02 未变；头条对照为官方 leaderboard 数字未重跑、同模型对照只有 Qwen +5.4、消融 24 对 SE 大、真机定性。重选条件不变（同模型 leaderboard 重跑或真机试次数） |
| 2611.39194 ATLAS | capability / fits / observe_act_interface + external_verification_control | 落选（第 3 次）：缓存未变；真机 25% → 63% 仍为不同标定会话（Table 3 "these runs compare deployed configurations"）、每格 20 次无区间、单 agent 单机器人。重选条件不变（同标定会话受控对照或跨 agent / 机器人） |
| 2612.00957 RoboSimReady | judgment / fits / harness_effect_evaluation | 落选 → 条件候选（范围待 lead 确认）：缓存自 12-02 未变；被评对象是沙盒里写 MJCF / USD 的 coding agent，不在具身闭环（docs/EVIDENCE.md 边界）；本期不作范围裁定、不制作；若确认在范围内为评测槽首选 |
| 2611.40563 CaAP | capability / fits（rev1）/ planner_composes_code_and_policies + external_verification_control + harness_memory_skill_reuse | 落选：缓存未变；真机一任务一段演示一次冻结运行、零样本对照全部跨模型、适配后只报 ever-success；code_policy_trial_revision 在库 9 张。重选条件：真机试次数 |
| 2611.39595 六级量表 | judgment / fits / harness_self_optimization + harness_effect_evaluation | 落选：跨仓论文，Embodied 侧实证结果（§6–8）仍未缓存；RSI 已发布；分工与 026 / 027 相同 |
| 2611.40568 LabApprentice | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse | 落选：缓存未变；作者 Limitations 原文 "Each condition was run once … the controls ran after the runs with the store"，单台面单操作员单模型 |
| 2611.40769 RoboVerify | judgment / partial / sample_verify_select + harness_effect_evaluation | 落选：缓存未变；Fig. 8 闭环对照仍截断；真机次数未在正文。重选条件不变（Appendix F 可核对） |
| 2611.32245 Skill Envelope | capability / fits / planner_composes_code_and_policies + external_verification_control | 再让位（第 7 次）：缓存未变（11-28）、仍 v1；§IV 原文 "deterministic planning/repair … leaving LLM orchestration … for Stage 2"；无新证据，不翻案 |
| 2611.33144 PyRUA-Dex | capability / fits / code_policy_trial_revision + external_verification_control | 沿用簇去重 → 31894（第 7 次）：无新版本 |
| 2611.33739 RegHarness | capability / partial / external_verification_control + harness_self_optimization + planner_composes_code_and_policies | 沿用簇去重 → 31894（第 7 次）：无新版本 |
| 2611.34675 RoboEvo² | capability / fits / harness_self_optimization + offline_harness_distillation + learner_state_teacher_correction | 沿用簇去重 → 31894（第 7 次）：无新版本；§4.1 "separate unseen seeds" |
| 2611.23855 RoboBuilder | capability / partial / code_policy_trial_revision + external_verification_control | 不入选（第 6 次）：无新证据；作者自认 "we do not isolate the corrections' share" |
| 2611.30101 Agent on Guard | capability / partial / planner_composes_code_and_policies + harness_self_optimization | 不入选（第 6 次）：无新证据；planner-on-top 反例已由 30550 覆盖 |
| 2611.31115 RUIBench | judgment / fits / observe_act_interface + harness_effect_evaluation | 沿用簇去重 → 34778（第 7 次）：无新版本 |
| 2611.31201 Embo-Harness | judgment / partial / harness_effect_evaluation + observe_act_interface | 沿用簇去重 → 34778（第 7 次）：.full.txt 未变；全文无方差 / 区间 |

## 为什么是这 2 篇，不是 3 篇

- 两篇都在 12-03 新进、缓存含完整表体（03306 Table 1 / 2；03729 Table 1 与 §4.3–4.6、§8.1 全部计数），L2 的 facts 逐格可定位，无实质错误。
- 机制分属两个子族、互不替代：**03306** 是"模型自己导览探索"的接口问题（observe_act_interface / K101 "需要足够强以自导的模型"）——探索策略不必与识别模型分开，但外置结构只在模型对它推理时有效；**03729** 是训练信号来源问题（learner_state_teacher_correction / F2）——教师的未执行答案是弱信号，执行结果作标签使学生比教师更有选择性。两篇各改一条判断：单独开发的探索策略在此不如模型自选（最强基线是随机，且对象是作者适配版）；"更多教师数据缩小差距"被实测为反例（16 → 10 → 3%），而"教师在学生失败状态须胜任"这个子卡条件被证据替代。
- 不为凑数：ANCHOR 是扎实的系统论文，但其三条判断轴（同模型换 harness、模型是主变量、停止转化）在库分别已有 27499 / 01560、34778、01567，且证据边界不少（基线出处、单次运行、作者适配任务、跨模型对照、纯仿真）；KARD / RoboSimReady / ReflexMem / ATLAS / CaAP 条件未满足、缓存未变；11 篇复用池无新版本无新证据，不翻案。

## 与现有 80 张 ready 的机制重复压力（入选 2 篇）

- **03306**：observe_act_interface 按最新 L2 cards 实点 23 张（2411.04549 / 2602.15875 / 2501.11858 / 2409.01652 / 31841 / 34370 / 35817 / 41844 / 01560 / 04080 / 06434 / 08209 / 08914 / 12177 / 18123 / 19912 / 21099 / 19198 / 22138 / 23070 / 26376 / 26414 / 34750），无一以主动感知 / 自导探索为对象。相邻判断：34778（harness 要迁就 VLM 编码强度——结构价值取决于骨干）、26414（换接口不换权重）、01560（先排除接口再谈模型）、27499（同一 LLM 换 harness）；本篇的新增是"探索策略 ≠ 必须单独训练"与"结构 × 推理模式"的开关对照（+5.9 vs +0.5），以及失败分解把"停太早"从主导项降为 25%。K101 所述"强模型足以自导"在此得两个正例、无弱模型反例。
- **03729**：learner_state_teacher_correction 按最新 L2 cards 实点 2 张（25376 TILDE、19081），按 017–021 期记账口径 7 张（另 16246 / 25114 / 15572 / 2311.13373 / 08318）——该卡此前五次让位（17394 / 18176 两次、26196、26613、CRAFT）。本篇入选的新理由不是"同判断更强证据"，而是**换了判断轴**：在库七张都问"教师在学生状态给什么、什么时候给"，本篇问"给的答案算不算数"——提案有效（61 / 66）但判断失准（J=14），执行裁决替代教师判断后学生 J 41 反超；且"越多教师未执行答案越固执"直接实测卡片障碍"More teacher data closes the gap"。external_verification_control 29 张多为"验证器触发交还 / 重规划"，本篇的验证对象是训练标签本身。相邻：25179（判分器）、08318（判据忠实）同属 F2；26376 的 issued vs achieved 与本篇真机工具"只报告测得的结果"同形。隔离干净（同 428 状态只换 y；决策测试 154 个未用于标签的状态；第二种子保持）。

## 原文核对（全部 19 篇）

- 逐篇重读 L2 记录（inc-l2-20 / 21 / 22 / 24 / 24-rev1 / 25 / 26 / 27 / 28，以最新一条为准）。三篇新进逐段读完缓存全文：03306（§1 / §3 / §4.1–4.3 含 Table 1 / 2 表体 / §5.1 / §6 / LLM Usage Statement）、03729（§1 / §3.1–3.4 / §4.1–4.6 含 Table 1 表体 / §5 / §6.1 / §8.1–8.2）、02981（§I / §III-A–D / §IV-A–E 含 Table I–V 表体 / §V），L2 的 facts、q3_loss、subcard_checks 逐格核对一致。
- 落选 16 篇只作落选依据核对：缓存 mtime 11-28 / 12-01 / 12-02 未变 + 让位理由所依赖的原文语句（32245 §IV "deterministic planning/repair"、34675 §4.1 "separate unseen seeds"、40568 §5 "Each condition was run once"、40769 Fig. 8 段截断、39194 Table 3 "these runs compare deployed configurations"）。
- **correction 0 条**。核对小注（不记 correction，判断不变）：(a) 02981 的 K803 paper_evidence 写"AgenticNav 数字标为「Reproduced in [15] under matched backbones」"——Table II 的 * 注实际落在 SmartWay / Open-Nav / EvoNav 等其余零样本基线上，AgenticNav 两行无 *；"是否在本文重跑"缓存确实未说明，verdict partial 与 L2 的 E22 保留，只是出处描述需按原文改写；若制作画报须写"基线数字出自 [15] 的评测协议、本文是否重跑未说明"。(b) 03306 的 L2 q3_loss"超过五种探索基线中最强者 11.2 点且动作更少"分母为 758 题（Table 1），"距 oracle 视图 0.7 点"分母为 2,420 题（Table 2），画报分开标注。(c) 03729 的"快约 40%"按 8.9 → 5.2 计算；Eq. 3 损失为减去标签项，画报首稿误写为加号、渲 4 已改（见其 QA.md）。

## Reel 制作（发布 2 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2612.03306 | 取景框（淡青灰纸底＋深绿题头带柿子橙底边与方框"取"章＋2×2 大数卡＋白卡四角取景角标＋五节点记录环 SVG 与橙色虚线返回线＋"一回合长什么样"与"三组同模型对照"卡＋七行准确率条图带动作 / 模型时间列＋Table 2 节选、765 错误四段堆叠条与真机三条＋"5 个任务不低于 GT"与"两段推理各管什么"＋深绿虚线边界框） | 首检 fail（qa4 glyphHit=1：h1 两行 em 字形盒纵向重叠 3.2px）→ 重做一次（line-height 1.3 → 1.46；同一轮内另一处为分母措辞修正）→ 通过；渲 1–4 为生产期迭代（表头越出 viewBox、堆叠条越界、polyline bbox 假阳性、`<sub>` 字号、200px 空带；渲 2 为 read→write 回写导致文件损坏的工具事故，按原稿重建），记于 QA.md |
| 2612.03729 | 裁决回执（牛皮纸横向细线底＋深青题头带朱红底边与旋转双线"裁"章＋2×2 大数卡＋朱红竖条章节头与点线引线、白卡顶部双线＋失败状态三条＋快照执行流程 SVG（保存快照 → 候选 → 执行 → pass 三条件 → 裁决分叉）＋重规划率平面散点图（九个 agent，虚线对角线 J=0）与 Table 1 右半十行＋逐设计 / 输入消融与真机、"三种喂法"与"算力账"四卡＋深青虚线边界框） | 首检 fail（三件套与 qa4 通过，但补做的 SVG 渲染比例检查：平面图 viewBox 600 渲染宽 555，刻度实渲染 8.3px）→ 重做一次（viewBox 560、刻度 9.3；同轮两次高度收口与一处刻度 / 标签相交修正）→ 通过；渲 1–4 为生产期迭代（流程图盒越界、平面标签三层错开、523px 空带；渲 4 为 Eq. 3 符号事实修正），记于 QA.md |

两张版式与近三期（025 具身梯度线路图，026 预登记台账 / 对练记分卡 / 套盒装配图，027 航海图舵角限位 / 点字卡 / 逃生间平面图）及在库其余 78 张均不同源，彼此亦不同（无格青灰纸 + 角标 / 牛皮纸横线 + 双线回执口；深绿 / 深青题头；记录环 / 对角线平面为各自主图）。HTML 加 `@page{size:1200px 1700px}`，PDF 单页、文字层可提取。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图。视觉 QA 以程序化实跑渲染结果（非省略），QA.md 记"程序化实检通过、pending_visual_qa"：

- `reel/qa-geo.js`＋`reel/qa-extra.js`＋/tmp/s028/qa3.js（沿用 026 / 027：overflowAny、SVG 元素 getBBox vs viewBox、SVG 内 text–text / text–线 / text–面相交、最小字号）：两张终版均 overW=0、overH=0、wide=[]、clipped=[]、overlaps=[]、overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；Noto Serif / Sans CJK SC 加载；最小字号 9.3px（SVG 刻度 / 表头注记）。
- /tmp/s028/qa4.js：全部叶子文本的 Range 字形矩形 vs 自身元素盒 / 所在 [data-qa] 块 / 两两相交——两张终版均 glyphOut=0、spill=0、glyphHit=0。
- **/tmp/s028/svgw.js（本期新增）：每幅 SVG 的 viewBox 宽 vs 渲染宽**。qa3 的最小字号读 computed font-size，不反映 viewBox → 卡片宽的缩放；03729 首检即因此在平面图上失分（600 → 555，刻度 8.3px）。终版：03306 四幅 ×0.98 / 0.98 / 0.99 / 1.01，03729 三幅 ×1.07 / 1.00 / 0.99。
- `reel/qa-blank.py`：无 ≥60px@2x 空带（content_bottom 99.3% / 99.5%）。像素抽检题头 / 底边 / 纸底 / 页脚横线与 CSS 一致；PDF 单页、pdftotext 关键数字可提取、无 U+FFFD。
- 重做计数口径与 021–027 一致：首检判 fail 前的产出调整记于 QA.md"生产期迭代"，不计重做；判 fail 后只允许一轮修改，一轮内多次渲染如实逐条记录。本期两张首检各判 fail 一次、各重做一次后通过；事实措辞修正（分母标注、Eq. 3 符号）按 020 / 025 先例不计重做。**排版从第一版即留余量**：标题两行预算（line-height 1.46 ≥ Noto Serif CJK 1.448em 字形盒）、`.inner > * { flex-shrink:0 }`、flex 子项 `min-width:0`、面板内容不贴底；**本期教训**：read 工具读回 HTML 再 write 回写会损坏文件（标点被替换），制卡流程改为整份 write 或 python 原地补丁；SVG 内文字要按渲染比例核对实际字号。

## 账目（reel/README.md 与根 README.md）

- 上期表行 80（本期重新实点：`grep -c '✅ ready'` = 80；`git ls-files reel | grep -c poster.png$` = 80；目录实点不含 4 个 QA-fail = 80），目录与表行一致。
- 本期：表行 80＋2＝**82**；目录实点（不含 4 个 QA-fail）80＋2＝**82**，两处一致。头部 "80" → "82"，"62 张来自增量 run" → "64 张"；028 期盘点句追加；"选择与制作"追加 028 条目。根 README 头部追加 "19 P3-confirmed (3 new + 3 carried-over alternates + RoboSimReady/CaAP + 11 reused) → +2 posters (selection-028)"、"80 posters" → "82 posters"。
- 下期备选：**首选 2612.02981 ANCHOR**（某期无接口侧新进时以 OSR→SR 转化 + 留一消融为主轴制作、如实写基线出处；或 v2 补同预算重跑 / 重复区间）；**条件候选** 2612.00957 RoboSimReady（lead 确认 B 类范围后为评测槽首选）、2611.38435 ReflexMem（FP/FN 缓存补齐，或某期无接口侧记忆新进时以同执行器对照为主轴）、2612.01893 KARD（同模型 leaderboard 重跑或真机试次数）、2611.39194 ATLAS（同标定会话受控对照或跨 agent）、2611.40769 RoboVerify（Appendix F）、2611.39595（§6–8 缓存）、2611.40563 CaAP（真机试次数）；32245 需跨策略 / 真机证据；其余复用池沿用簇去重。

## 交付与未动项

- 新增：`reel/2612.03306/`、`reel/2612.03729/`（各含 poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore:193 保留本地）、`selections/selection-028.md`、`reel/README.md`（头部、2 新行、028 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`inbox/` 相关未跟踪 / 删除文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具；批文件与 `l2-queue*` 共享账本未改（本期无 correction）。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；三篇缓存均缺图体与附录，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
