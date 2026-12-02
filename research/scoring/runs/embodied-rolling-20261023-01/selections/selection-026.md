# Selection 026 — Embodied 滚动选题（2026-12-02）

- 执行模型：glm-5.4[1m]（单席，论文雷达日班；无图像输入）
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：17 篇 P3 / confirmed / to_l3（批文件 mtime 11-28 / 12-01，7 天内；git 已跟踪的 reel/<pid>/ 均不存在）。**新进 9 篇**（12-01 L2：inc-l2-23 的 2611.36868 / 37676 / 38435 / 39194，inc-l2-24 的 2611.39595 / 40563 / 40568 / 40769 / 41846）；**已连续落选 8 篇**（inc-l2-20 / 21 / 22 复用池：2611.23855 / 30101 / 31115 / 32245 / 33144 / 33739 / 34675 / 31201，31201 取 inc-l2-22 的 confirmed 版）。老积压 44 篇（含已五次让位的 2611.19952）默认不纳入，本期未纳入。
- 结果：**入选 3 / 发布 3 / fail 0 / corrections 1**。三张均为新进、首检即过（零重做）、程序化实检 + pending_visual_qa。成品表行 74 → **77**；目录实点（不含 4 个 QA-fail 遗留目录）74 → **77**，两处一致；头部同步。

## 候选总账（17 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2611.36868 Gated RSI | judgment / fits / harness_self_optimization + harness_native_rl | **入选（026-1）**：训练程序即 harness 的预登记对照——每轮重抽 200 个验证布局配对门控、三组件（递归 / 门 / 元层）分离、种子配对 bootstrap CI。两条改动判断：(a) 门只守不修——BC 坏程序下有门比无门保住 8.4–15.5 分（Table 5：60.20→58.00 vs 59.33→45.53），但 GRPO 下严格 / 宽松门差在零附近（+0.89 [−1.11, 2.89]），作者原话"the gate primarily protects existing performance rather than repairing"；(b) 评测协议决定结论——已发布 SimpleVLA-RL 检查点在训练过的测试状态上 87.4 vs 新布局 76.0，测试状态进训练贡献 +16.8 [9.8, 23.4]（约报告分 1/5）；Spatial 程序改编 Official −1.51 → Fresh +3.23。数据递归 +7.3～+8.7（四格 CI 全在零上，非递归四格全退）；RSI 118.1 GPU 小时 vs 调参 RL-18 229.9（Fresh +2.20 [0.86, 3.53]），延续比 RL-18 +7.6 [5.6, 9.6]。边界：CI 以观测种子为条件；元层效应含每轮两倍候选搜索（Seed 2 门放行 68.0 vs 62.5 后测试反低 4.8）；单策略两套件；数值搜索 / 打乱标签对照在补充材料 |
| 2611.37676 RALLY | capability / fits / code_policy_trial_revision + harness_self_optimization | **入选（026-2）**：给冻结代码策略的 harness 加一个读代码的教练——对抗时提议会让策略失败的变体、协作时提议共享子目标的新任务，两道检查才替换。干净归因：同周期数、同场景函数下随机场景 −0.3、只看轨迹 +2.5、读代码 +14.8（12 任务），直接拆开"看出招"与"读代码"，对照卡片障碍"Seeing the rollout is what fixes the code"；四套 harness 原样接入均 +13.7～+19.9（未见 Pro / Plus / MAX 扰动，基线全部由作者重跑、只在原始场景细化）；一条策略覆盖套件其余 9 任务 11.7 → 62.8；Sonnet 5.5 + Alice 82.6（$7.62）反超 Fable 5.2 单独 71.1（$22.82）；仿真细化策略真机零样本（原任务 8→20/20，四新任务 0→92.5%）。边界：Alice 的通用扰动指引 D.2 未缓存（提议可能与测试扰动类别在设计上对齐）；替换规则为 15 场景点估计；单提议者；真机 1 任务 × 7 条件 |
| 2611.41846 Harness² | capability / fits / planner_composes_code_and_policies + privileged_teacher_supervision | **入选（026-3）**：从"写工具"到"训工具"——未改动的 coding agent 在仿真里建出 VLM 部署用 harness；takeover probe（学生替换教师跑成功链一个阶段：链仍成功→VLA 技能；教师成功学生失败→视觉定位器）把"该训什么"变成可测量，只修第一个低于门 γ 的阶段。八道 RoboDojo 细粒度任务官方协议 69.0% vs 榜单最佳 38.5%，同 VLM 直控 0.0；Table 5 三类工具逐项去除各掉到 9.1 / 20.0 / 0.0；定位器差距在"关键点 vs 掩码"（0.5 mm vs 2.1–6.2 mm，Auriga 给真值深度仍偏；换成 Auriga 定位器 52/55→14/55）；真机零样本 9/10、9/10、5/10 vs π0.5（100 真机示范）2/10、0/10、5/10（Fisher p=0.005 / <0.001）；从空库 7.1 h 建到 94.5%。边界：榜单基线为他人运行（150 回合）；需仿真器与物体 CAD；单 embodiment / 单 VLM；真机 10 次/任务；"超过 100 示范的 VLA"只在两个插入任务成立 |
| 2611.38435 ReflexMem | capability / fits / harness_memory_skill_reuse + external_verification_control | 落选 → **下期首选备选**：机制干净（去除任务状态 RMBench 88.0→26.0；按定时器提交 80.9→47.0 vs 像素验证器 647/800；每 chunk 写一次 448→381/480；写速率 29% @0.5 s、8.6% @1 Hz），"更多历史不更好"（F5）与"记下被命令而非发生的"两条在库未覆盖；但标题 92.9% 混合记忆与九个任务的运动例程效应（作者自认例程"removes that limit from the measurement of memory"），干净对照是同执行器 80.9 vs SimpleARM 67.2 vs 真值 84.1，RMBench 上低于 SimpleMemVLA（88.0 vs 91.6），验证器误报 / 漏报率未报告；记忆槽在库已 8 张。重选条件：验证器 FP/FN 与待定卡住率可核对，或以 F5 挑战为主轴重读 |
| 2611.39194 ATLAS | capability / fits / observe_act_interface + external_verification_control | 落选 → **下期备选**：人形全身 + 一条人体视频 + 在线 MBRL 校正跟踪误差为在库未覆盖轴（SIMPLE 29/28/30 vs 100 机器人示范策略）；干净隔离在仿真（第 25 次起中位 1.5 vs 2.2 / 2.7 cm，p=5×10⁻⁴；同预算 model-free 3.5 cm），真机 25%→63% 三物体为不同标定会话、苹果运行加相机校正（作者："these runs compare deployed configurations"），每格 20 次无区间；单 agent（Claude Opus 5.5）单机器人（G1），复用高度带 0–30 cm 外为 0；慢系统修订假漏判 29→45%。重选条件：真机同标定会话的受控对照，或跨 agent / 机器人 |
| 2611.39595 六级量表 | judgment / fits / harness_self_optimization + harness_effect_evaluation | 落选（Embodied 侧让位 RSI 席）：跨仓论文，RSI 席今天同评。Embodied 侧的"机器人 harness 实证结果"在 §6–8（逐代留出曲线、远距 6 家族增益、L4 每方法 3 次运行数字、L5 预登记安全判据、第二执行器运行数），**全部不在缓存**；可核对的只有 §2 定义、§3–4 协议、§5 噪声 / 晋级规则（无真实效应的候选约 28% 通过晋级门；可检测效应 14 pp@3 次）与 §9 讨论（请求经济而非本体、元层向本体漂移、工具看不见的安全事实 7 次触桌 12 mm）。按 L3"需在原文核对 §6–8"的要求，Embodied 侧本期不制作；若 RSI 席入选，分工按任务书：RSI 侧 = harness-only RSI 的级别判定方法，Embodied 侧 = 机器人 harness 的实证结果（待 §6–8 缓存补齐后可作下期候选） |
| 2611.40563 CaAP | capability / partial / planner_composes_code_and_policies + external_verification_control + harness_memory_skill_reuse | 落选：机制可取（代码自选观测窗口 SAPM + 带状态主动交还 Heritable Handoff + 跨试 Lore / Craft），本期缓存已含 Table 1 / 2 与 §5.5 消融：Base 29.3 → +Handoff 47.7 → +SAPM 49.7 → 两者 55.0（+25.7）；一次性生成 11.0 → Lore 35.0 / Craft 31.3 / 两者 44.0；多轮 + 记忆 61.3——SAPM 与 Handoff **各自单独消融成立**（见 C-026-1）；同模型同 34 rollout 预算 ASPIRE 45.2 vs CaAP 73.1。不入选理由：真机只有一次演示视频、一次冻结运行、无试次数；零样本对照全是已发表数字（跨模型）；code_policy_trial_revision 在库已 8 张，SAPM 的"选择性反馈"轴与 09030（反馈粒度）相邻；与本期 RALLY 同属"细化什么 / 怎么看反馈"的代码策略家族，取归因更干净的 RALLY |
| 2611.40568 LabApprentice | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse | 落选：湿实验 harness 级递归改进（仪器作步骤级验证器、claim-before-check），但作者 Limitations 原文"Each condition was run once … the controls ran after the runs with the store"——每条件单对运行、对照在后，22–59% 无法与运行顺序 / 台面漂移分开；单台面单操作员单模型；一次性运行中代理为自己的显示分类器标注参考裁剪（验证器部分由被验证者标注）；K401 三个失败条件同时出现。本期缓存已含 Table 2 与 §4.2–4.5（Pour 21:22→8:40、对照 23:12 vs 10:15；Calibrate 对照裂模中止），数字可核对但判断不变 |
| 2611.40769 RoboVerify | judgment / partial / sample_verify_select + harness_effect_evaluation | 落选："可靠性而非能力"（五候选 44.2% 轮次实质不同、12.8% 完全不一致）与"同模型 grounded 自验证"可取，§5.1 主表本期已可核对（520 回合 19.8% → 46.0% vs Astra 51.4%，闭合 83%；$1.09 vs $11.18 等 7.4–10.3×）；但 Fig. 8 的闭环对照（RoboVerify vs 随机选 / 多数票）仍在截断处——卡片反例"一个验证提示比投票只多 2 点"未排除，σ>σ₀ 只有 oracle 覆盖（8.0→5.5 cm）间接支撑；真机 20.8%→75.0% 的次数 / 任务范围未在正文（按 20.8 / 75.0 / 79.2 推为 24 次但不当事实）；sample_verify_select 在库已有 RoboMonkey 与 37196（留出神谕）。重选条件：Appendix F 对照可核对 |
| 2611.32245 Skill Envelope | capability / fits / planner_composes_code_and_policies + external_verification_control | 再让位（第 5 次）：缓存未变（11-28）、仍 v1；§V 原文"Stage 1 uses one frozen policy in a fixed kitchen, two drawer primitives, offline depth checks, and deterministic planning"，跨策略 / 杂乱 / 真机为 Stage 2；无新证据，不翻案。重选条件不变：跨策略或真机证据 |
| 2611.33144 PyRUA-Dex | capability / fits / code_policy_trial_revision + external_verification_control | 沿用簇去重 → 31894（第 5 次）：无新版本；Bench2Dex 60.6% vs 58.6% 边际、单 agent、检查点 / 共享记忆 / 蒸馏未消融、真机只执行冻结程序 |
| 2611.33739 RegHarness | capability / partial / external_verification_control + harness_self_optimization + planner_composes_code_and_policies | 沿用簇去重 → 31894（第 5 次）：无新版本；预算 / 规则混杂、技能精炼在初始状态 0 调试、between-run 作者门控、真机 28/45 vs 21/45 不显著 |
| 2611.34675 RoboEvo² | capability / fits / harness_self_optimization + offline_harness_distillation + learner_state_teacher_correction | 沿用簇去重 → 31894（第 5 次）：无新版本；评测任务 = 演化任务仅 seed 不相交（§4.1 "separate unseen seeds"）、每条件单次训练 |
| 2611.23855 RoboBuilder | capability / partial / code_policy_trial_revision + external_verification_control | 不入选（第 4 次）：对象为硬件 + 开环电机程序协同设计；作者自认"we do not isolate the corrections' share"；本期无新证据 |
| 2611.30101 Agent on Guard | capability / partial / planner_composes_code_and_policies + harness_self_optimization | 不入选（第 4 次）：planner-on-top 反例（24.50 < 32.26）已由 30550 配对分解更直接覆盖；时间约束未隔离；本期无新证据 |
| 2611.31115 RUIBench | judgment / fits / observe_act_interface + harness_effect_evaluation | 沿用簇去重 → 34778（第 5 次）：无新版本；接口轴与 34778 重叠、主文无区间、真机 5 任务单臂 |
| 2611.31201 Embo-Harness | judgment / partial / harness_effect_evaluation + observe_act_interface | 沿用簇去重 → 34778（第 5 次）：.full.txt 未变；全文无方差 / 区间，Table 5 +5.0 与 Table 6 在噪声量级 |

## 为什么是这 3 篇

- 三篇都在 12-01 新进、缓存含完整表体（36868 Table 1 / 3 / 4 / 5；37676 Table 1 / 3 / 4 / 5；41846 Table 1–8），L2 的 facts 逐格可定位，无实质错误。
- 机制分属三个子族、互不替代：**36868** 训练程序（策略权重的自训练 harness）——门与数据来源；**37676** 细化分布（冻结代码策略练什么）——读代码的对抗 / 协作教练；**41846** 工具构建（harness 里写不出来的部分由代理训练）——takeover probe 决定训什么。三篇各改一条判断或各开一条轴：门只守不修 + 测试状态进训练 +16.8；读代码 +14.8 vs 看轨迹 +2.5 vs 随机 −0.3；从写工具到训工具。
- 不为凑数：ReflexMem / ATLAS 为下期首选备选，CaAP / LabApprentice / RoboVerify 的证据边界为作者自述或缓存缺口，不做成海报；39595 按 Embodied 侧重（实证结果）缺材料让位 RSI 席。
- 8 篇复用池缓存未变（11-28）、全部 v1、无新记录，让位 / 簇去重理由原样成立，不翻案。

## 与现有 74 张 ready 的机制重复压力（入选 3 篇）

- **36868**：harness_self_optimization 在库 6 张（41216 先改 harness 再换小模型、02391、08318、19081、26376、27499）均为代码 / 技能 harness 演化，本篇对象是策略权重、harness 是训练程序；harness_native_rl 在库 3 张（35817 ZAP、26196、26414）——26196 看奖励漏洞（traceback 获正组优势），本篇看门与数据来源，轴不同；25114"自我改进收益拆解"同是拆解、对象不同；08318（换判据）与 37196（Best-of-N 上界 = 续跑运气）为 F2 / 算力混杂的相邻判断，本篇的 +16.8 是训练 / 测试状态重叠、LLM 臂 2 候选 vs 1 候选是算力混杂的同类提醒。库内无"门只守不修"与"测试状态进训练虚高 RL 增益"两张判断。
- **37676**：code_policy_trial_revision 在库 8 张（FORCA、RoboAuto、RESET、06863、09030、23816、25114、02002）均为"编码代理按执行反馈改程序"，本篇 Alice 不改 harness、只改练什么（场景 / 任务分布），四套 harness 原样接入；harness_self_optimization 6 张中 27499 NavRSI 是设计者读日志重写 harness，与本篇轴正交；06863（改码重试收益不一定来自读懂失败）与 09030（反馈粒度）是相邻归因，本篇把"看轨迹 / 读代码 / 多试"拆成三档。库内无"对抗 / 协作构造细化分布"的机制。
- **41846**：planner_composes 在库 7 张、privileged_teacher_supervision 5 张（35318、15572、37378、37533、08318）、offline_harness_distillation 5 张（25376 TILDE、39775、41216、16246、26196）——师生蒸馏在库多张，但本篇把师生之差当作**诊断量**（学生替换教师后链是否仍成功）决定何处需要定位器，并由代理训练工具而非人工模板（21099 ForceHarness 为人工模板力原语；41844 为人工几何接口）。库内无"代理自己训练工具 + probe 分配"的机制。

## 原文核对（全部 17 篇）

- 逐篇重读 L2 记录（inc-l2-20 / 21 / 22 / 23 / 24，以最新一条为准），并对 `research/fulltext/<pid>.txt`（31201 读 .full.txt）按 L2 facts 定位核对：17 篇关键数值均可定位。
- 精读 3 篇（入选）：36868 缓存全文（§3–§8 含 Table 1 / 3 / 4 / 5 表体；§1 行截断、补充材料不在缓存）——Table 1 十八格、Table 4 十二格、Table 5 四格、Table 3 两行逐格；§6.4 GPU 小时与延续数字、§6.5 SimpleVLA-RL 87.4 / 76.0 / 14.6 / 20.0 / +16.8 逐一定位。37676 缓存全文（§3–§5 含 Table 1 / 3 / 4 / 5 表体；附录 A / C / D / E 不在缓存）——Table 1 左半 40 格、右半 32 格，Table 3 两块各 24 格，Table 4 15 格，Table 5 七行逐格；§4.2–4.5 文字数字（+19.9 / 15.0 / 13.7 / 17.7、14.7–24.4、+51.9 / 58.5 / 60.7、57.0 / 47.4 / 17.8 / 60.0、+42 / 37 / 39 / 33、40%→100%、0→85%、0→92.5%）逐一定位。41846 缓存全文（§3.1–3.3 与 §4.1–4.5 含 Table 1–8 表体；§3.4 训练细节、§4.5 末尾、§6–§12 不在缓存）——Table 2 六行十格、Table 3 / 4 / 5 / 6 / 7 / 8 逐格；§4.3–4.5 文字数字（0/28 vs 20/28、3/32 vs 26/28、2/28 vs 3/28、52/55→14/55、p≥0.36、145→148→153→157、83→96/165、252 s、2.6× / 1.9×）逐一定位。三篇 L2 与原文一致，无实质错误。
- 落选 14 篇只作落选依据核对（L2 facts 数值可定位 + 让位理由所依赖的原文语句：32245 §V "deterministic planning"、23855 §3 "open-loop, timed sequence" 与 "we do not isolate"、34675 §4.1 "separate unseen seeds"、33739 §4.1 预算 / 规则数字与 Fisher p=0.20、33144 §6 "calibrated simulation"、31201 Table 1–7 无方差；38435 §4.1 "the routine removes that limit from the measurement of memory"、39194 Table 3 "these runs compare deployed configurations"、39595 缓存止于 §5 与 §9、40563 §5.5 消融 M1–M7、40568 §5 Limitations "Each condition was run once"、40769 §6 Fig. 8 段截断）。
- **correction 1 条（C-026-1）**：2611.40563 CaAP（inc-l2-24）——L2 的 biggest_gap 记"Table 1 表体、§5.3 以后的适配曲线与消融表、§4.2 / §4.3 细节均未缓存，SAPM 与 Handoff 是否各自消融无法核对"，q4 据此记 partial；12-01 缓存（26,411 字节）已含 Table 1 / 2 表体与 §5.2–5.6 全文：§5.5 五任务 × 六 split 消融中 Base（M1）29.3% → 加 Heritable Handoff（M2）47.7% → 加 SAPM（M3）49.7% → 两者（M4）55.0%（+25.7），一次性生成 M1–M4 同为 11.0%，M5 / M6 / M7（Lore / Craft / 两者）35.0 / 31.3 / 44.0%，多轮 M4 + 两者 61.3%——**两机制各自单独消融成立、同模型同预算**；另 §5.2 可补：3,000 次零样本 rollout 中 1,617 次曾成功、1,487 次最终成功，480 次中途破坏已达目标态、350 次恢复（72.9%），恢复占全部最终成功 23.5%。建议 Sol 单篇修订：q4 partial → fits，evidence_status confirmed 维持，biggest_gap 改写；本篇本期仍不入选（真机单次、零样本对照跨模型、与 RALLY 同族取归因更干净者）。退回 Sol，不自行改批文件。
- 核对小注（不记 correction，判断不变）：2611.40568 的 L2 gap 所记"§4.3 时间表 / §4.5 检验截断"在缓存中已可核对（Table 2 全部 15 行、§4.2–4.5 全文），q4 partial 的依据改为作者 Limitations 原文（每条件单次、对照在后）；2611.40769 的 L2 gap 所记"§5.1 主表截断"已可核对（19.8→46.0 vs 51.4，闭合 83%；$1.09 / 11.18 等），但 §6 "Verification finds the right action" 的闭环对照（Fig. 8）仍截断，q4 partial 依据随之缩窄为"验证 vs 随机 / 投票对照未见"；2611.41846 的 L2 gap 所记"§3.2–§3.4、§4.2–§4.4 截断"已可核对（Table 2–8 全部表体、§4.3 逐项消融、§4.4 从零建），q4 = fits 维持，仅 §3.4 训练细节与 GPU 小时仍截断；2611.39595 的 L2 gap 所记"§6–§8 未在缓存"本期仍成立。

## Reel 制作（发布 3 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2611.36868 | 预登记台账（淡暖横线格纸底＋深青题头带黄铜底边与方形"预"章＋2×2 大数卡＋五步回路与五臂表、"🔒 封存测试"琥珀虚线卡＋Table 1 九行 × Official 实心 / Fresh 空心区间森林图（零线、预登记 +3 门槛虚线、右列 CI）与 Table 4 迷你表读法卡＋R0→R6 两根横条与深青引语卡含 Table 3＋GPU 小时堆叠条与 SimpleVLA-RL Official / Fresh 双柱＋深青虚线边界框） | 首检即过（零重做；渲 1–5 为生产期迭代：空带 405px → 补 Table 4、森林图 CI 列越界、GPU / SimpleVLA 图标签相交，记于 QA.md） |
| 2611.37676 | 对练记分卡（暖米竖线格纸底＋深橄榄题头带赭黄底边与圆形"对"章＋2×2 大数卡＋球场周期图：左珊瑚红 Alice 教练席、右橄榄 Bob 球员席、中段五格周期①–⑤与回环、两种得分＋三根消融条与环境设计基线卡＋Table 3 十二行表＋四 harness × 五基准哑铃图＋六行 × 四套件热格与换模型 vs 加教练双色卡＋真机 7 条件 × 20 格双色试次条与读法卡＋橄榄虚线边界框） | 首检即过（零重做；渲 1–4 为生产期迭代：消融注记越界、试次格计数与点阵相交、热格脚注过宽、行距字形盒相交，记于 QA.md） |
| 2611.41846 | 套盒装配图（亚麻点阵纸底＋深褐题头带黄铜底边与"H²"章＋工程图签四格＋套盒图：外层虚线框包内层实线框、三张决定卡与回环、takeover probe 判定盒、内层三格工具盒＋Table 1 八行工具分配表与三条事实卡＋Table 2 八任务点线图与均值行＋Table 5 五变体分组消融条与 Table 6 定位器精度七列表＋Table 3 真机表与 Table 8 从空库建表＋深褐虚线边界框） | 首检即过（零重做；渲 1–8 为生产期迭代：.two 行内右卡挤占左卡致表格塌缩、套盒图背景矩形未标 data-qa-bg、图签选择器误作用内层 padding，记于 QA.md） |

三张版式与近三期（023 航点 / 三区分离导航 / 跨模型错位，024 维修工单，025 具身梯度线路图）及在库其余 71 张均不同源，彼此亦不同（横线格 / 竖线格 / 点阵纸底；深青 / 深橄榄 / 深褐题头；森林图 / 球场周期图 / 套盒图为各自主图）。HTML 加 `@page{size:1200px 1700px}`，PDF 单页、文字层可提取。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图。视觉 QA 以程序化实跑渲染结果（非省略），终版读数干净，QA.md 记"程序化实检通过、pending_visual_qa"：

- `reel/qa-geo.js`＋`reel/qa-extra.js`＋本期新写 /tmp/s026/qa3.js（overflowAny、SVG 元素 getBBox vs viewBox、SVG 内 text–text / text–线 / text–面相交、最小字号）：三张均 overW=0、overH=0、wide=[]、clipped=[]、overlaps=[]、overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；Noto Serif / Sans CJK SC 加载；最小字号 9.0px。
- /tmp/s026/qa4.js：全部叶子文本的 Range 字形矩形（逐矩形判）vs 自身元素盒 / 所在 [data-qa] 块 / 两两相交——三张均 glyphOut=0、spill=0、glyphHit=0。
- `reel/qa-blank.py`：无 ≥60px@2x 空带（content_bottom 100.0% / 100.0% / 99.5%）。
- 像素抽检题头 / 底边 / 纸底位置与 CSS 一致；PDF 单页、pdftotext 关键数字可提取、无 U+FFFD。
- 重做计数口径与 021–025 一致：首检判 fail 前的产出调整记于 QA.md"生产期迭代"，不计重做；本期三张首检即过，零重做。**排版从第一版即留余量**：标题两行预算、`.inner > * { flex-shrink:0 }`、flex 子项 `min-width:0`、面板内容不贴底（本期 41846 渲 2 的教训：右卡无 flex 时按内容宽度挤占左卡、表格塌成十余行——已在 QA.md 记录）。

## 账目（reel/README.md 与根 README.md）

- 上期表行 74（本期重新实点：`grep -c '✅ ready'` = 74；`git ls-files reel | grep -c poster.png$` = 74；目录实点不含 4 个 QA-fail = 74），目录与表行一致。
- 本期：表行 74＋3＝**77**；目录实点（不含 4 个 QA-fail）74＋3＝**77**，两处一致。头部 "74" → "77"，"56 张来自增量 run" → "59 张"；026 期盘点句追加；"选择与制作"追加 026 条目。根 README 头部追加 "17 P3-confirmed (9 new + 8 reused; cross-repo 39595 deferred to the RSI seat) → +3 posters (selection-026)"、"74 posters" → "77 posters"。
- 下期备选：**首选 2611.38435 ReflexMem**（F5 + 验证后提交的记忆写路径；需验证器 FP/FN 或以"更多历史不更好"为主轴重读，并如实写 92.9% 含例程、干净对照 80.9 vs 67.2 vs 84.1）；**次选 2611.39194 ATLAS**（人形全身轴；需同标定会话受控对照或跨 agent）；**条件候选** 2611.40769 RoboVerify（Appendix F 验证 vs 投票对照可核对时）、2611.39595（§6–8 缓存补齐后，与 RSI 席分工）、2611.40563 CaAP（真机试次数补齐时）；32245 需跨策略 / 真机证据；8 篇复用池其余沿用簇去重。

## 交付与未动项

- 新增：`reel/2611.36868/`、`reel/2611.37676/`、`reel/2611.41846/`（各含 poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore:193 保留本地）、`selections/selection-026.md`、`reel/README.md`（头部、3 新行、026 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`inbox/` 相关未跟踪 / 删除文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具；批文件与 `l2-queue*` 共享账本未改（C-026-1 只记于本文件）。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；三篇缓存均缺附录与部分截断段，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
