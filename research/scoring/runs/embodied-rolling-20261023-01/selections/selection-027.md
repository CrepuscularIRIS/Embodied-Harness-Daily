# Selection 027 — Embodied 滚动选题（2026-12-03）

- 执行模型：glm-5.4[1m]（单席，论文雷达日班；无图像输入）
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：19 篇 P3 / confirmed / to_l3（批文件 mtime 11-28 / 12-01 / 12-02，7 天内；git 已跟踪的 reel/<pid>/ 均不存在）。**新进 5 篇**（12-02 L2：inc-l2-25 的 2612.01109 TouchMem / 2612.01893 KARD，inc-l2-26 的 2612.00957 RoboSimReady / 2612.01567 ArbiterVLN / 2612.02012 RoboEscape）；**上期首选 / 次选备选 2 篇**（2611.38435 ReflexMem、2611.39194 ATLAS）；**CaAP 2611.40563**（inc-l2-24-rev1，C-026-1 修订后 q4=fits）；**其余 11 篇复用池**（39595 / 40568 / 40769 / 32245 / 33144 / 33739 / 34675 / 23855 / 30101 / 31115 / 31201，缓存自 11-28 / 12-01 未变）。老积压 44 篇（含已五次让位的 2611.19952）默认不纳入，本期未纳入。
- 结果：**入选 3 / 发布 3 / fail 0 / corrections 0**。三张均为新进、首检即过（零重做）、程序化实检 + pending_visual_qa。成品表行 77 → **80**；目录实点（不含 4 个 QA-fail 遗留目录）77 → **80**，两处一致；头部同步。

## 候选总账（19 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2612.01567 ArbiterVLN | capability / fits / sample_verify_select + external_verification_control | **入选（027-1）**：给冻结 VLN 策略加测试时有界仲裁——策略似然为先验，Move Critic（到成功还剩几步）/ Stop Critic（停下能否成功）只能在 ±α 内抬压分数，先判 STOP 再在移动块上重归一化，α=½·Q_ρ(Δ) 由策略自身训练轨迹的边际分位定出、三策略共用 ρ*=0.8。先量上限：策略块只在 24.6% 决策里最优，oracle 改 5.5% 动作即 56.82→81.78（挽回 794 失败中的 509），89.3% 失败以自己的 STOP 结束在 3 m 外。主结果：三冻结策略 × R2R-CE / RxR-CE val-unseen SR +1.9–4.4 pp、SPL 六项全升（StreamVLN 56.82→61.17）；Table 2 拆 critic：Move 单独 +1.53、Stop 单独 +0.77、合用 +4.35（到达半径 65.91→70.20%、成功停止 169→209）。关键判断：去掉上界（α=∞）翻转 65–67% 决策、SR 低于原策略 16.4 / 8.4 / 25.4 点——"任何验证器都有用"被直接复现为反例；同一批 1,839 回合挽回 256 / 弄丢 176（净 +80），ρ=0.95 多翻转几乎抵消（267 / 188），无界 200 / 501、CorrectNav 弄丢 102→308；阈值落在 68–85% 决策之下却只翻转 10.1–11.9%。边界：ρ*=0.8 在 StreamVLN 早期实验选定（Fig. 4 扫描画在 val-unseen 上，开发重叠未明说）；无重复区间；真机只有时延 0.59 vs 0.38 s；上界也拦不住先验高出 2α 的过早 STOP；新策略需能取隐状态与候选对数似然 |
| 2612.01109 TouchMem | capability / fits / harness_memory_skill_reuse | **入选（027-2）**：coding agent 的触觉记忆。表示层（记忆冻结、同一 CaP-X + Claude Code harness、GPT-6-Astra、同一原语、30 种子）：Vision-Only 10.8% / Raw Sensor Maps 12.5% / Text Descriptions 20.0% / 八个物理特征 86.3%，四个"看不见只能摸"的接触引导任务基线全 0 → 80–93。记忆层（同一物理特征、共享初始记忆库顺序跑）：Raw Log 39.2 → Log Summary K=3 57.9 → Vanilla Skill Library 68.3；SkillOpt 纯文本反思 45.4（低 22.9，噪声失败后覆写有效阈值）；TouchMem 77.5（接触记录记 Δτ、技能只在有测量支撑时入库、按 situation key 取记录并与实时触觉比对）；Table 4 去任一特征组 83.3 → 22.5–36.7、去 Act / Sense 技能 2.5 / 10.0；外部 OpenViTac / UniVTAC 86.7 vs GPT-6-Astra Direct 75.0（已发表数字，少 81× token）；真机 +15% / +55%。边界：全部单次顺序运行、无方差；技能库从评估任务挖掘；"与实时触觉比对"未单独消融；接触引导任务按设计视觉不可解；真机绝对成功率只在 Fig. 4 |
| 2612.02012 RoboEscape | judgment / fits / harness_effect_evaluation | **入选（027-3）**：可验证逃生间——符号草稿（61 原子）→ BFS 最短参考计划 → 容量 / Astra 文本审查 → Isaac Sim 参考控制器物理准入（逃出、穿透 <5 mm、接触间隙 ≤2 mm），每 100 保留草稿准入 39 / 15 / 7 / 2；终点按优先级分类，符号搁浅由对可达状态的穷举搜索确认。11 模型 560 次：单房间最好 60%，多房间最好 Sol 18.8% [11.7, 28.7] vs Astra 16.2%（McNemar p=0.791），Hard / Pro 近零；强模型失败里 18/65、31/67 为符号搁浅（地板物按丢失计 43 / 47），预算耗尽只 14 / 2，DeepSeek / LongCat 70 / 78 次以模型终止结束；机关完成率键盘 199/221、视差 46/48 vs 曲柄 5/20、天平 2/12、放槽 31/87；失败回合调用数与进度无一致关联（−0.49～0.48）；压缩中位 30.5 / 7.0 次后 Sol / Astra 靠保存脚本而非笔记找回早期观测。边界：每模型每关一次、模型 × harness 未交叉（K803 fails）、层间因素同增、预算校准用 25 次 Sol 试点、Astra 既审关也被评、单臂纯仿真 |
| 2612.00957 RoboSimReady | judgment / fits / harness_effect_evaluation | 落选 → **条件候选（范围待 lead 确认）**：Simulation-Ready Real2Sim 基准与就绪协议（loadable / at rest / drop-stable / physically plausible / consistent manifest），评估器经 known-good / broken twins 校验（房间对照 Panda 25/25、G1 7/7，19/19、5/5；刚体 10/10 与 12/13），私有分割、检索审计、2,092 组合重复性研究（逐项 1/4 判决翻转）、人类修复对照 30 项全过；六 coding agent 最高 43/100，仅 27% 房间会话通过就绪、12% 通过多数机器人任务。**B 类边界**：被评对象是沙盒里写 MJCF / USD 的 coding agent，不在具身闭环（docs/EVIDENCE.md "评测 / 工具"可收录，但"没有具身对象的 coding agent"归 HarnessRSI）；L2 已提请 lead 确认，本期不作范围裁定、不制作；若确认在范围内，为评测槽首选（协议验证最严格）。另：模型 × CLI 未交叉（K803 fails）、§6.1 截断 |
| 2612.01893 KARD | capability / fits / harness_memory_skill_reuse + code_policy_trial_revision | 落选 → 下期备选：双臂 RoboDojo harness（87.60 / 82.8% SR，11/12 随机变体复用未改技能；RoboTwin 2.0 95.0%；Qwen 31.4→36.8）；cross-run review 删场景特定值（w/o 行 SR 70.8 vs 91.7，"raw notes keep stale scene values"）是可取的 F2 / F5 实测，但头条对照为官方 leaderboard 数字未重跑（Q0-Preview 用 Opus 5.5）、同模型对照只有 Qwen +5.4；消融只在 6 任务 × 4 布局 = 24 对、SE 大（80.8±6.8 vs 95.0±3.7）；真机只有定性演示；每任务仍需中位 2 个带 reset 与实时分数的练习回合；code_policy 槽 9 张、记忆槽 8 张，"陈旧场景值误导"与 19081 / 06863 相邻。重选条件：同模型 leaderboard 重跑或真机试次数 |
| 2611.38435 ReflexMem | capability / fits / harness_memory_skill_reuse + external_verification_control | 落选（第 2 次）→ **下期首选备选**：缓存自 12-01 未变，026 的重选条件"验证器 FP/FN 与待定卡住率可核对"仍不可满足；"以 F5 为主轴重读"可成立（定时提交 376 / 验证 647 / 模拟器信号 651 of 800；每 chunk 写 290 vs 状态触发 365 of 400——更多写入 / 更多推理不更好），同执行器隔离仍是记忆槽里最干净的一组。但头条 92.9% 仍混九个任务的运动例程（五任务 77–93% chunk 由例程执行），RMBench 88.0 低于 SimpleMemVLA 91.6；按 SELECTION.md 同卡取"问题最清楚、证据最直接"一篇，本期的 harness_memory_skill_reuse 槽给主结果按设计隔离（记忆冻结、同模型同 harness、30 种子、0 → 80–93）且反例（SkillOpt）被实测的 TouchMem。重选条件：FP/FN 缓存补齐，或某期无接口侧记忆新进时以同执行器对照（80.9 vs 67.2 vs 84.1；647 / 376 / 94；365 / 290）为主轴制作并如实写 FP/FN 未知 |
| 2611.39194 ATLAS | capability / fits / observe_act_interface + external_verification_control | 落选（第 2 次）：缓存未变；人形全身 + 一条人体视频 + 在线 MBRL 校正跟踪误差为在库未覆盖轴，干净隔离在仿真（第 25 次起中位 1.5 vs 2.2 / 2.7 cm，p=5×10⁻⁴），真机 25%→63% 仍为不同标定会话（Table 3 "these runs compare deployed configurations"）、每格 20 次无区间、单 agent（Claude Opus 5.5）单机器人（G1）。重选条件不变：真机同标定会话受控对照，或跨 agent / 机器人 |
| 2611.40563 CaAP | capability / fits（rev1）/ planner_composes_code_and_policies + external_verification_control + harness_memory_skill_reuse | 落选：rev1（12-02）后 q4=fits，§5.5 消融 SAPM / Handoff 各自成立（Base 29.3 → +Handoff 47.7 → +SAPM 49.7 → 两者 55.0）、同模型同预算 73.1 vs ASPIRE 复现 45.2 均可核对；不入选理由未变：真机一任务一段演示一次冻结运行、零样本对照全部跨模型、适配后只报 ever-success、code_policy_trial_revision 在库 9 张；本期无 code-policy 入选，槽位并非原因，原因是证据边界。重选条件：真机试次数 |
| 2611.39595 六级量表 | judgment / fits / harness_self_optimization + harness_effect_evaluation | 落选：跨仓论文，Embodied 侧实证结果（§6–8）仍未缓存；RSI 已发布；分工与 026 相同 |
| 2611.40568 LabApprentice | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse | 落选：缓存未变；作者 Limitations 原文 "Each condition was run once … the controls ran after the runs with the store"，单台面单操作员单模型，验证器部分由被验证者标注 |
| 2611.40769 RoboVerify | judgment / partial / sample_verify_select + harness_effect_evaluation | 落选：缓存未变；Fig. 8 的闭环对照（验证 vs 随机选 / 多数票）仍截断；真机 20.8%→75.0% 次数未在正文。与本期 ArbiterVLN 同卡（sample_verify_select），后者把"验证器有界 / 无界"的对照做干净了；RoboVerify 的重选条件不变（Appendix F 可核对） |
| 2611.32245 Skill Envelope | capability / fits / planner_composes_code_and_policies + external_verification_control | 再让位（第 6 次）：缓存未变（11-28）、仍 v1；§IV 原文 "deterministic planning/repair … leaving LLM orchestration … for Stage 2"；无新证据，不翻案 |
| 2611.33144 PyRUA-Dex | capability / fits / code_policy_trial_revision + external_verification_control | 沿用簇去重 → 31894（第 6 次）：无新版本 |
| 2611.33739 RegHarness | capability / partial / external_verification_control + harness_self_optimization + planner_composes_code_and_policies | 沿用簇去重 → 31894（第 6 次）：无新版本 |
| 2611.34675 RoboEvo² | capability / fits / harness_self_optimization + offline_harness_distillation + learner_state_teacher_correction | 沿用簇去重 → 31894（第 6 次）：无新版本；§4.1 "separate unseen seeds" |
| 2611.23855 RoboBuilder | capability / partial / code_policy_trial_revision + external_verification_control | 不入选（第 5 次）：无新证据；作者自认 "we do not isolate the corrections' share" |
| 2611.30101 Agent on Guard | capability / partial / planner_composes_code_and_policies + harness_self_optimization | 不入选（第 5 次）：无新证据；planner-on-top 反例已由 30550 覆盖 |
| 2611.31115 RUIBench | judgment / fits / observe_act_interface + harness_effect_evaluation | 沿用簇去重 → 34778（第 6 次）：无新版本 |
| 2611.31201 Embo-Harness | judgment / partial / harness_effect_evaluation + observe_act_interface | 沿用簇去重 → 34778（第 6 次）：.full.txt 未变；全文无方差 / 区间 |

## 为什么是这 3 篇

- 三篇都在 12-02 新进、缓存含完整表体（01567 Table 1 / 2；01109 Table 1–4；02012 Table 2 / 3），L2 的 facts 逐格可定位，无实质错误。
- 机制分属三个子族、互不替代：**01567** 测试时对冻结策略的有界仲裁（sample_verify_select）——验证器只能改多少；**01109** coding agent 的触觉表示与经验证的触觉技能库（harness_memory_skill_reuse + 接口）——什么形态的信号代码能用、什么能入库；**02012** 可验证长程环境与符号搁浅（harness_effect_evaluation）——失败里有多少是不可逆的。三篇各改一条判断：无界验证器低于不验证、净收益 = 挽回 − 弄丢；原始触觉图不是代码可查的接口，无测量证据的技能改写会把库改坏；长程失败的主因之一是走过了回不去的门而非预算。
- 不为凑数：KARD（对照未重跑、消融 24 对）、RoboSimReady（范围边界待 lead 裁定）、ReflexMem / ATLAS（026 条件未满足、缓存未变）、CaAP（真机单次）不做成海报；11 篇复用池无新版本、无新证据，让位 / 簇去重理由原样成立，不翻案。

## 与现有 77 张 ready 的机制重复压力（入选 3 篇）

- **01567**：sample_verify_select 在库 2 张（2506.17811 RoboMonkey 采样-验证-选择流水线；2610.37196 Best-of-N "上界" = 续跑运气，留出神谕与门控选择器）＋41970 两次让位；external_verification_control 在库 28 张（25179 / 08425 / 08914 / 19081 / 31894 / 26376 / 12409 / 13039 / 22584 / 23816 / 27350 / 30957 / 30550 / 40016 / 21099 等；按 77 张 ready 的最新 L2 记录 cards 字段实点），多为"验证器 / 监控器触发交还或重规划"。相邻判断：08425（冻结 VLA 探针的弃权与可承诺保证——"先说清能保证什么"）、37196（门控选择 vs 神谕上界）、30550（两次已核实失败才有界接管）。库内无"修正幅度由策略自身边际分位校准的上界"与"无界验证器 < 不验证、净收益 = 挽回 − 弄丢的 2×2 账"两张判断；2×2 结局流转与 30550 的配对流转同形但对象不同（决策级仲裁 vs 监督 harness）。
- **01109**：harness_memory_skill_reuse 在库 8 张（MemER 2510.20328 该记什么、LogLook 32348 谁来看、RICL 22295 效用≠相似、06434、SOLVE 34750、26376 冻结技能库跨体等），均为视觉 / 文本记忆；触觉类在库只有 21099 ForceHarness（力标定 + 自终止力原语给冻结模型）。表示层一半与 34750（稀疏度量查询）、41844（VLM 决定量什么、几何量准）、01560（标定而非深度承载几何）、21099 同形——"把信号变成代码 / 模型能用的形态"，本篇的新增是触觉模态与"原始数组进不了代码"的干净对照（+1.7 vs +66.3）；记忆层一半与 09030（反馈粒度）、06863（改码重试）相邻，新增是 SkillOpt 反例（纯文本反思覆写有效阈值）与"测量证据准入"。与同期 ReflexMem 同卡：取主结果按设计隔离的 TouchMem（见总账）。
- **02012**：harness_effect_evaluation 在库 24 张（34778 / 25179 / 08209 / 26613 / 23070 / 05567 / 12177 / 41857 / 06453 / 31894 / 27499 / 02391 / 08318 / 41216 / 09030 / 06863 等；实点），RUA 基准母题已有 08209（"做完了"三到六成没做完）、26613（一半成功是自救）、22138（卡在毫米级几何）、34750 / 41846（接触精度）。相邻判断：19912（远程授权的新鲜度——过期授权的不可逆后果）、40016（只修失效前提）。库内无"符号搁浅 = 对可达状态穷举确认无解"的不可逆失败类，也无"读线索 199/221 vs 转曲柄 5/20"的机关级拆分；与 RoboSimReady 同为 harness_effect_evaluation 新进，取在环、范围无争议的一篇，另一篇待范围裁定。

## 原文核对（全部 19 篇）

- 逐篇重读 L2 记录（inc-l2-20 / 21 / 22 / 23 / 24 / 24-rev1 / 25 / 26，以最新一条为准），并对 `research/fulltext/<pid>.txt` 按 L2 facts 定位核对：19 篇关键数值均可定位。
- 精读 7 篇：五篇新进逐段读完缓存全文（01567 §1 / §3.1–3.4 / §4.1–4.3 含 Table 1 / 2；01109 §1 / §3.1–3.4 / §4 / §5 含 Table 1–4；02012 §1 / §3 / §4 / §5.1–5.5 含 Table 2 / 3；00957 §1 / §3 / §4 / §5 / §6 含 Table 2 / 3 / 4；01893 全文含 Table 1–5）；ReflexMem 缓存全文重读（Table 1 / 2 / 3、§4.4 消融逐格：376 / 94 / 647 / 651 / 743 / 745、290 vs 365、448→381→264、29% / 8.6%）；ATLAS / CaAP 缓存自 026 未变，只复核让位理由所依赖的原文语句（39194 Table 3 "these runs compare deployed configurations"、38/60 vs 15/60；40563 §5.2 1,617 / 1,487 / 480 / 350 与 "Adaptation and interaction-cost comparisons report ever-success unless noted otherwise"、73.1）。入选三篇 L2 与原文一致，无实质错误。
- 落选 11 篇复用池只作落选依据核对（缓存 mtime 11-28 / 12-01 未变 + 让位理由所依赖的原文语句：32245 §IV "deterministic planning/repair"、34675 §4.1 "separate unseen seeds"、40568 §5 Limitations "Each condition was run once"、40769 §6 Fig. 8 段截断）。
- **correction 0 条**。核对小注（不记 correction，判断不变）：(a) 01567 的 L2 记 "ρ*=0.8 'in early experiments with StreamVLN' 选定 … Fig.4 的 ρ 扫描在 R2R-CE val-unseen 上"——原文未明说选定是否用了 val-unseen，画报按"开发重叠未明说"写、不作推断；(b) 02012 的 Fig. 6 四分类细目（"需地板物"与"模型终止"各多少）不在缓存正文，画报只画正文给出的计数（逃生 / 符号搁浅 / 其余，预算耗尽 14 / 2），我们首稿推得的"需地板物 19 / 21"已删（见其 QA.md 事实核对小注）；(c) 00957 的 L2 范围判定（B 类边界、建议 lead 确认）本期维持，不作裁定。

## Reel 制作（发布 3 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2612.01567 | 航海图·舵角限位（淡暖海图纸底 56px 经纬格＋深航海蓝题头带砖红底边与圆形"限"章＋2×2 大数卡＋路线示意与三枚数据片、三道难关卡＋机制图：候选集盒 → 策略先验条（±α 阴影、Δ 括线、"Δ ≤ 2α 才可能翻转"）→ 两个 critic 盒 → 两阶段仲裁盒 → 边际分位校准盒＋Table 1 / Table 2＋α=∞ 三根负向条与挽回 / 弄丢双色条＋2×2 结局流转矩阵与决策层范围线＋深蓝虚线边界框） | 首检即过（零重做；渲 1–5 为生产期迭代：页底 160px 空带、负向条 transform 越界、路线 path bbox 假阳性、范围条宽度算错、标签与网格线相交，记于 QA.md） |
| 2612.01109 | 点字卡（米白圆点纸底＋石墨题头带珊瑚底边与"触"章＋2×2 大数卡＋指尖标记点阵示意与七通道三组说明、三种基线败因卡＋三栏点边卡（① 接触记录 → ② 技能库 → ③ 检索先比对）＋八任务 × 十配置热格与读格卡＋Table 4 / Table 3＋situation key 分区示意与"✓ 一致复用 / ✗ 不一致改代码"两盒、累积与真机卡＋石墨虚线边界框） | 首检即过（零重做；渲 1–4 为生产期迭代：页底 259px 空档（圆点底使 qa-blank 失明，改用块实点）、指尖说明行过宽、分区图行距、overH 38 → 23 → 2 → 0 收口，记于 QA.md） |
| 2612.02012 | 逃生间平面图（冷灰蓝细格纸底＋深酒红题头带芥末金底边与旋转"逃"章＋2×2 大数卡＋四盒准入管线与准入漏斗、五层难度表＋示例关平面示意与"符号搁浅"红框、判成功与进度卡＋Table 3 十一行与成本时间卡＋终点分类三段条、机关完成率八条、压缩与脚本复用卡＋自述归因四段条与物理事件两条＋酒红虚线边界框） | 首检即过（零重做；渲 1–4 为生产期迭代：页底 90px 空带、管线四盒文字越界、门标签相交、终点条比例错且含正文未给的推算数字 → 改画正文计数、合并补丁脚本抛错后拆段应用，记于 QA.md） |

三张版式与近三期（024 维修工单，025 具身梯度线路图，026 预登记台账 / 对练记分卡 / 套盒装配图）及在库其余 74 张均不同源，彼此亦不同（经纬海图 / 圆点纸底 / 细格图纸；航海蓝 / 石墨 / 深酒红题头；限位机制图 / 热格 / 平面图与终点条为各自主图）。HTML 加 `@page{size:1200px 1700px}`，PDF 单页、文字层可提取。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图。视觉 QA 以程序化实跑渲染结果（非省略），终版读数干净，QA.md 记"程序化实检通过、pending_visual_qa"：

- `reel/qa-geo.js`＋`reel/qa-extra.js`＋/tmp/s027/qa3.js（沿用 026：overflowAny、SVG 元素 getBBox vs viewBox、SVG 内 text–text / text–线 / text–面相交、最小字号）：三张均 overW=0、overH=0、wide=[]、clipped=[]、overlaps=[]、overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；Noto Serif / Sans CJK SC 加载；最小字号 9.3px。
- /tmp/s027/qa4.js：全部叶子文本的 Range 字形矩形 vs 自身元素盒 / 所在 [data-qa] 块 / 两两相交——三张均 glyphOut=0、spill=0、glyphHit=0。
- `reel/qa-blank.py`：无 ≥60px@2x 空带（content_bottom 99.4% / 99.7% / 99.5%）；**注意 TouchMem 的圆点纸底使行标准差 >6、qa-blank 对页内空带失明**，该张改以 [data-qa] 块边界实点核对内容底与页脚相接（1679 / 1679）。
- 像素抽检题头 / 底边 / 纸底位置与 CSS 一致；PDF 单页、pdftotext 关键数字可提取、无 U+FFFD。
- 重做计数口径与 021–026 一致：首检判 fail 前的产出调整记于 QA.md"生产期迭代"，不计重做；本期三张首检即过，零重做。**排版从第一版即留余量**：标题两行预算、`.inner > * { flex-shrink:0 }`、flex 子项 `min-width:0`、面板内容不贴底；SVG 内路线改 line 段避免 path bbox 假阳性、文字容器矩形加 data-qa-bg。

## 账目（reel/README.md 与根 README.md）

- 上期表行 77（本期重新实点：`grep -c '✅ ready'` = 77；`git ls-files reel | grep -c poster.png$` = 77；目录实点不含 4 个 QA-fail = 77），目录与表行一致。
- 本期：表行 77＋3＝**80**；目录实点（不含 4 个 QA-fail）77＋3＝**80**，两处一致。头部 "77" → "80"，"59 张来自增量 run" → "62 张"；027 期盘点句追加；"选择与制作"追加 027 条目。根 README 头部追加 "19 P3-confirmed (5 new + 2 carried-over alternates + 12 reused) → +3 posters (selection-027)"、"77 posters" → "80 posters"。
- 下期备选：**首选 2611.38435 ReflexMem**（FP/FN 缓存补齐，或某期无接口侧记忆新进时以同执行器对照为主轴、如实写 FP/FN 未知）；**条件候选** 2612.00957 RoboSimReady（lead 确认 B 类范围后为评测槽首选）、2612.01893 KARD（同模型 leaderboard 重跑或真机试次数）、2611.39194 ATLAS（同标定会话受控对照或跨 agent）、2611.40769 RoboVerify（Appendix F）、2611.39595（§6–8 缓存）、2611.40563 CaAP（真机试次数）；32245 需跨策略 / 真机证据；其余复用池沿用簇去重。

## 交付与未动项

- 新增：`reel/2612.01567/`、`reel/2612.01109/`、`reel/2612.02012/`（各含 poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore:193 保留本地）、`selections/selection-027.md`、`reel/README.md`（头部、3 新行、027 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`inbox/` 相关未跟踪 / 删除文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具；批文件与 `l2-queue*` 共享账本未改（本期无 correction）。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；五篇缓存均缺图体与附录，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
