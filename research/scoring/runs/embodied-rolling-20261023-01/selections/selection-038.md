# Selection 038 — Embodied 滚动选题（2026-12-14）

- 执行模型：glm-5.4[1m]（论文雷达日班单席 Subagent；无图像输入）。
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：**9 篇，全部是再评估篇，没有一篇新进首读**（班首实点与简报一致）。最新一条 L2 记录均为 P3 / confirmed / to_l3；批文件 mtime：inc-l2-31（Genie、AgentHOI）12-07 09:28、inc-l2-24-rev2-40568 12-07 10:01、inc-l2-33（LoopVLN）/ 34（e2RUA）12-08 09:17 / 09:18、inc-l2-35（CoEvoDAgger）12-09 09:33、inc-l2-38（RoboExam）12-10 09:25、inc-l2-39（SafeHive）/ 40（PhysHow）12-11 13:06、**inc-l2-40-rev1-17324 12-13 09:20**（C-037-1 修订，PhysHow 的最新记录）；均在 7 天内。git 已跟踪的 reel/<pid>/ 班首均不存在。9 篇均无 .full.txt；节选缓存 mtime 与 037 期逐篇相同（17324 12-11 09:15、16165 12-11 09:14、15228 12-10 08:44、13474 12-09 08:43、10501 / 08956 12-08 08:44、06958 / 07435 12-07 08:44、40568 12-01 09:16）——**原文材料自上期起一个字节都没有变；池内唯一的新输入是 PhysHow 的 rev1 记录**。
- 窗口核对（按批文件 mtime＋7 天）：简报说“今天是这些篇的在池最后一天”，实点只有 12-07 批（Genie、AgentHOI、LabApprentice rev2）明天 09:28 后滑出；LoopVLN / e2RUA 12-15、CoEvoDAgger 12-16、RoboExam 12-17、SafeHive 12-18、PhysHow（按 rev1）12-20 滑出。本席按“全部再评估”处理，不因此改变任何一篇的判断。
- 池内无其他新输入：lead 对 LoopVLN“双环是否只是操作 → 导航的移植”仍未裁定（progress.md 无裁定记录）；未联网（红线），无法确认 arXiv 有无 v2。班内巡检 09:15–09:28 写入 inc-l2-41 / 42（19034、17848、18192、17223、18240 等）不在本期池内，列下期新进。
- 老积压：默认不纳入。简报记 58 篇；037 期同口径实点 61 篇；本席未重新实点，如实记两数、不纳入。
- 结果：**入选 2 / 发布 2 / fail 0 / correction 0**。ready **102 → 104**（成品表行 102＋2＝104；git 已跟踪 reel/<pid>/ 目录 102＋2＝104，两处一致）。

## 为什么是这两篇（而不是 0，也不是 3）

1. **PhysHow 出现了新读数。** 037 期落选理由是“验收检查与被验收物由同一 agent 编写、下游每条件 5 次”，并记 C-037-1 退回 Sol。12-13 的 rev1 记录（inc-l2-40-rev1-17324）把“独立审计”缓解项撤回、能力主张收窄为「可规模化合成通过自动验收的环境」，维持 P3 / confirmed / fits / to_l3，理由是同骨干（Opus 5.5）有无验证回路的对照隔离了回路对自动验收通过率的效应（58.3 → 91.7、30.0 → 91.7），并写明升降判触发条件。也就是说，上期的第一条理由现在已是记录本身写明的边界，而不是未解决的疑点；第二条（下游每条件 5 次）是样本量的如实呈现问题。本席按修订口径重评：机制（coding agent 写环境＋检查＋闭环专家，harness 用不动必败 / 专家必成两条泳道验收）在库内没有同题（成品表按“环境合成 / 任务生成 / GenSim / fail-to-pass”检索只有 1 张旁及），受控对照干净（同骨干、同 12 篇指南、同一套指标），限制清楚——入选，画报边界栏按 lead 要求写明三条：验收检查由同一 agent 编写、审计无人工检视、能力主张＝通过自动验收的环境合成。
2. **CoEvoDAgger 的“同主卡”理由经原文核对不成立为去重理由，其余理由都是边界而非排除条件。** 它连续四期是首选备选，落选理由一直是“与 033-3 同主卡、全篇无方差、真机每格 10 次”。本席逐段核对 §III-A–III-E、§IV-B–IV-D 与 Table II–V：033-3（2612.10332）的问题是“专家在学生状态上纠正太贵”，做法是 agent 一次写好恢复程序并冻结、并行采集、没有 learner 在环；本篇的问题是“agentic 教师会犯错、整段接管的数据伤保持”，做法是可逆探索树（回退 / 分支，纠正成功率 81.8% 对 11.2%）、交还测试（去 Handback 保持 41.00 → 36.50）、图书馆演化（79.2% 对 75.8%、成本 −12.6%），learner 在环两轮。两篇同卡不同题；成品表里「保持 / 遗忘」轴 0 张。全篇无方差（seed / std / CI / ± 检索只命中演示生成一句）、单一训练种子、真机每格 10 次（抽屉 2/10 对 0/10、叠碗 0/10 对 0/10）——按 SELECTION.md 这些不构成出池条件，按 OPUS_REEL_PROMPT 必须写进画报，本席照办（边界栏三条＋副题）。库内 033-3 成品本身也是单训练种子（成品表自注），口径一致。
3. **不做第三张。** 余下 7 篇本期逐句重新定位上期理由所引原句，没有一篇出现新读数（见总账）；SafeHive 的成果数字仍是图读约数、缓存里仍无结果表；LoopVLN 档位悬置不得自行翻案。不为凑数。

## 候选总账（9 篇，全部再评估）

| paper | L2 判断（q3 / q4 / 卡 / 族） | 与上次落选相比，原文核对是否出现新读数 / 新理由 | 决定 |
|---|---|---|---|
| 2612.17324 PhysHow（rev1） | capability / fits / external_verification_control + code_policy_trial_revision + harness_self_optimization + harness_memory_skill_reuse（F2 / F1） | **有：C-037-1 修订记录（12-13）**。本席对缓存复核：§4.1 Table 1 五行逐格核对（Claude Code Opus 5.5 58.3 / 75.0 / 30.0 / 22.9 / 29.2；Codex 25.0 / 83.3 / 31.7 / 29.2 / 35.4；PhysHow 91.7 / 91.7 / 91.7 / 97.9 / 85.4；GenSim2 0.0 / 0.0 / 42.7 / 4.5 / 34.1；PhysHow 6.1-Sol 90.9 / 100.0 / 91.8 / 95.5 / 65.9）、式 2、§4.2–4.5 全部数字与 rev1 一致；另读出：Solve 列的 30.0 / 31.7 / 91.7 与 42.7 / 91.8 不是 k/12、k/22 而与 k/60、k/110 吻合（分母原文未写，本席推算、已注在画报）；§4.2 写 Fable 5.1、§4.5 写 Fable 5.2，原文型号不一致。核对小注：manual 一词在全文只出现一次（maintenance manuals），与人工检视无关。 | **入选（038-1）** |
| 2612.13474 CoEvoDAgger | capability / fits / learner_state_teacher_correction + external_verification_control + harness_self_optimization + offline_harness_distillation（F2 / F5） | **有：对“与 033-3 同主卡”这条理由的原文核对**——问题、做法、证据都不同（见上节 2）；Table II / IIIa / IIIb / IV / V 逐格核对与 L2 一致；无方差检索结果不变（seed 1 次命中演示生成，std / CI / ± 0）。 | **入选（038-2）** |
| 2612.16165 SafeHive | capability / fits / harness_memory_skill_reuse + external_verification_control（F5 / F2） | 缓存 12-11 09:14 未变。原句重新定位：“reaching approximately 0.97 on both metrics while maintaining zero Vio”“lower final Vio of approximately 0.27”“approximately 0.69 … approximately 0.11, compared with approximately 0.55 and 0.22 for SaP”“There are 6 sequential tasks”“over ten runs with different random seeds, with error bars”“may contain false-positive predictions”（说的是图里的边，不是预测器误报率）；“false-positive rate / miss rate / false negative” 检索 0 命中；缓存仍有 3 处 “[...]” 截断（Table III 表体）。**新读数：无**；机制在库无同题（终身 / 风险预测 / 图记忆 0–1 张）是加分，但一张结果全是约数、无“有记忆无门控”对照、真机单条序列的画报撑不起“一个有完整对照条件的结果”。 | 落选（第 3 次） |
| 2612.15228 RoboExam | judgment / fits / harness_effect_evaluation + planner_composes_code_and_policies（F1 / F2） | 缓存 12-10 08:44 未变。原句重新定位：“We review 261 forecasting calls from 104 episodes, labeled by an AI assistant. Two human reviewers independently labeled the forecast visuals in a stratified sample of 85 calls ( κ=.39 ; Sec. E.5 )”“Blank and GT attain 2/58 and 7/58 among complete pairs ( exact McNemar p=.125 )”“paired TSR difference is +1.33 pp (… [−2.17, 5.00]; exact McNemar p=.488)”。**新读数：无**；与 e2RUA 同套件二选一的关系不变。 | 落选（第 4 次） |
| 2612.08956 LoopVLN | capability / fits / trained_vlm_vla_hierarchy + external_verification_control + planner_composes_code_and_policies（F1 / F2） | 缓存 12-08 08:44 未变。原句重新定位：“Each variant in Tabs. 6 and 6 is evaluated once on OpenNav-100.”“Removing execution checks drops SR by 8.0 points ( 70.0% SR, 55.1% SPL)”。**新读数：无**；lead 仍未裁定移植问题，档位悬置。 | 落选（第 6 次） |
| 2612.10501 e2RUA | judgment / fits / harness_effect_evaluation + observe_act_interface + harness_self_optimization（F1 / F2） | 缓存 12-08 08:44 未变。原句重新定位：“82 of 100 episodes end at control or step budgets”“on 25 cases per executor from five tasks excluded from refinement”、Table 6 的 27.1 对 35.9。**新读数：无**；能力–执行配对在 H_5 后未重做。 | 落选（第 6 次） |
| 2612.06958 Genie | capability / fits / observe_act_interface + planner_composes_code_and_policies + harness_memory_skill_reuse + harness_self_optimization（F0 / F1） | 缓存 12-07 08:44 未变。原句重新定位：“Each is trained separately for its input and execution configuration.”“Appendix B describes the task configurations…”“each result is averaged across groups of trials”“it does not isolate the contribution of each component”。**新读数：无**。 | 落选（第 7 次） |
| 2612.07435 AgentHOI | capability / fits / harness_memory_skill_reuse + harness_self_optimization + planner_composes_code_and_policies（F1 / F3） | 缓存 12-07 08:44 未变。原句重新定位：“Acquisition runs in simulator copies initialized from the current state while the task is paused.”“SR is the held-out success rate (%) of the returned program, as mean ± SD over three runs”。**新读数：无**；人形在库 0 张是覆盖面加分，但四任务只有一个超出 SD、获取靠仿真副本、真机无计数。 | 落选（第 7 次） |
| 2611.40568 LabApprentice rev2 | capability / partial / harness_self_optimization + external_verification_control + harness_memory_skill_reuse（F2 / F1） | 缓存 12-01 09:16 未变。原句重新定位：“Each condition was run once, so each control ratio rests on a single pair of runs, and the controls ran after the runs with the store. The study used one bench, one operator and one model.”**新读数：无**；q4 仍 partial。 | 落选（第 13 次） |

## 与现有 102 张 ready 的机制重复压力（按若入选会加到哪里记）

- 037 期口径的卡数（external_verification_control 36、observe_act_interface 34、harness_effect_evaluation 30、planner_composes_code_and_policies 15、code_policy_trial_revision 14、harness_memory_skill_reuse 11、harness_self_optimization 9、privileged_teacher_supervision 9、offline_harness_distillation 7、learner_state_teacher_correction 6、harness_native_rl 6、trained_vlm_vla_hierarchy 4；族 F2 49、F1 44、F3 33、F0 32、F4 24、F5 13）本席未能复现（按成品表 pid 取最新 L2 记录时有 18 篇 full-run 记录取不到，绝对值偏低），因此只记增量：PhysHow → external_verification_control +1、code_policy_trial_revision +1、harness_self_optimization +1、harness_memory_skill_reuse +1；CoEvoDAgger → learner_state_teacher_correction +1、external_verification_control +1、harness_self_optimization +1、offline_harness_distillation +1；族 F2 +2、F1 +1、F5 +1。
- 机制重复实点（成品表按主题词检索）：“环境合成 / 任务生成 / GenSim / fail-to-pass”1 张（2612.04896，用蒸馏出的子目标生成器造任务供策略训练，不是写环境＋验收）；“DAgger / 接管 / 交还”4 张（033-3、2612.03729 ActiveMoMa、2611.30550、2612.16912 CodeScaff）；“保持 / 遗忘”0 张。两张加厚的都是最厚的卡（external_verification_control），但主题各是在库未覆盖的轴。
- 本期入库 2 张，其余 7 篇的卡数与族数不变。

## 原文核对（全部 9 篇）

本席用 python 整行读 research/fulltext/<pid>.txt（read 工具会截断长行），不把整篇缓存读进上下文，只按上期理由所引句子定位、再读所在节：

- 2612.17324：读了摘要、§1、§3.1–3.3 全段、§4.1 全段（Setup、Metrics、Table 1、Results）、§4.2 Setup / Results、§4.3、§4.4、§4.5、§5。rev1 记录的数字与判断与原文一致；画报数字表 40 条原句逐条命中（reel/2612.17324/QA.md 首检 1）。
- 2612.13474：读了摘要、§III-A、§III-B 失败监控段、§III-C 树搜索与 Handback Timing 段、End-to-End Verification、§IV-A–IV-D 全段、Table II–V 表体、Limitations。L2 的数字与判断与原文一致；画报数字表 55 条原句按缓存原形 47 条直接命中、8 条为转录形式差异（QA.md 首检 1 逐条注明）。
- 其余 7 篇：上期理由所引原句本期逐句重新定位到（原句见总账）；L2 记录转储核对无新错。
- 核对小注（不改记录、不计 correction）：(1) 17324 §4.2 评测集写 Claude Fable 5.1 [Med]、§4.5 真机写 Fable 5.2，原文两处型号不一致，画报照抄不合并；(2) 17324 Table 1 的 Solve 列分母原文未写，与任务数 × 5 个采样场景吻合，记为本席推算；(3) 15228 的“人工复核 κ=.39”是两位人工标注者在 85 次调用分层样本上的一致性（037 期小注沿用）；(4) 16165 的 GPT-4o 是语义图建框用的 VLM，不是规划器骨干（037 期小注沿用）。

## correction 条目

- **0 条**。9 篇 L2 经原文核对无实质错误；PhysHow 的 C-037-1 已由 rev1 记录落实，本席核对 rev1 与原文一致。核对小注 4 条见上。

## 池子评估（供总控决定 park 与回池触发条件）

| paper | 建议 | 回池触发条件 |
|---|---|---|
| 2612.16165 SafeHive | 留当日池作备选（12-18 班后滑出）；滑出后不自动 park，等 v2 | v2 报风险预测器的误报 / 漏报率并加“有记忆、无风险门控”对照；真机给每任务试验次数与 ≥3 次运行；规划器骨干具名；结果给表而不只是图 |
| 2612.15228 RoboExam · 2612.10501 e2RUA | 同套件二选一，12-15 / 12-17 班后滑出 | RoboExam：v2 给 ≥3 次运行与区间、第二个 agent 的完整回放；e2RUA：v2 在 H_5 上重做能力–执行配对分析并给方差 |
| 2612.08956 LoopVLN | 12-15 班后滑出 | lead 对“双环是否只是操作 → 导航的移植”给出裁定；或 v2 给多次运行消融与 DONE 误报率 |
| 2612.06958 Genie · 2612.07435 AgentHOI · 2611.40568 LabApprentice | 明日滑出后建议 park（40568 每条件单次是论文固有设计） | 同 033–037（App. B / F / G 补缓存且同策略对照；v2 ≥3 次运行且多数任务超出 SD；v2 给重复运行与对照在前的受控比较） |
| 2612.17324 PhysHow · 2612.13474 CoEvoDAgger | 已发布；记录字段不动 | PhysHow 按 rev1 的升降判触发条件；CoEvoDAgger 若 v2 给 ≥3 训练种子与区间、真机每格 ≥20 次，可在成品表加注而不重做 |

- 说明：“park / 回池”是 next_action 字段，应由 Sol 或总控改批文件，本席只给建议。
- 下期备选：班内巡检新写入的 inc-l2-41 / 42 里的 P3-confirmed（19034、17848、18192、17223、18240 等）按简报走 L1/L2 后进入下期池；复用池里无一篇的回池触发条件被原文命中，下期若无新进仍不为凑数。

## 账目（reel/README.md 与根 README.md）

- 上期表行 102（本期班首实点：“✅ ready” 102 行、pid 无重复；git 已跟踪 reel/<pid>/ 目录 = 102），目录与表行一致。
- 本期：表行 102＋2＝**104**；目录实点（不含 4 个 QA-fail 遗留目录）102＋2＝**104**，两处一致。reel/README.md 头部“当前 104 张”“86 张来自增量 run”，037 期句后追加 038 期一句，“选择与制作”追加 038 条目，成品表顶部加 2 行（2612.17324 在前、2612.13474 在后，新者在前），成品列写“✅ ready（程序化实检通过、pending_visual_qa；glm-5.4[1m]）”——与两篇 QA.md 的结论一致；表内既有行的“QA passed”字样是既有文字，036 / 037 期已提请 lead 裁定，本席未改。根 README.md 漏斗行追加 “…; 9 P3-confirmed (re-evaluation only: …) → +2 posters (selection-038)”，“102 posters” → “104 posters”。

## 交付与未动项

- 新增：`selections/selection-038.md`（本文件）；`reel/2612.17324/`（poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 为可编辑源，被 .gitignore:193 忽略、仅本地）；`reel/2612.13474/`（同上四种）。
- 改动：`reel/README.md`（头部 038 句与总数、“选择与制作” 038 条目、成品表 2 行）与根 `README.md` 漏斗行一处。
- 视觉 QA：两张都是程序化实检（DOM 溢出 / 裁切 / nowrap 溢出、SVG 越界 / 文字出框 / 文字相交 / 线穿文字 / 线穿标签 / 文字压色块、页边距与纸内空带、实测对比度、PDF 文本层与字体、PDF–PNG 一致性），结论“程序化实检通过、pending_visual_qa”。038-1 渲染 10 次（r0 探路＋r1 首检未过＋r2–r9 一轮修改内 8 次），重做 1 次；038-2 渲染 8 次（r1 首检未过＋r2–r8 一轮修改内 7 次），重做 1 次；fail 0。每张的首检表读数都来自最终成品的实际复跑。
- **提交异常如实报告**：本席按规则只 `git add` 自己产出的路径；但巡检的 commit `2859676`（09:15:07，"scoring: 12-14 patrol — Emb ingest +12 …"）用的是不带路径的 `git commit`，把本席当时已暂存的 PhysHow 四个文件（r8 版：QA.md / SOURCE.md / poster.pdf / poster.png）一并带进了那个 commit。本席的 commit 因此只含 PhysHow 的 r9 复跑改动（QA.md 加 r9 一行；poster.pdf / poster.png 与 r8 同一 HTML 重渲染）与 CoEvoDAgger 四个文件、两份 README、本文件。成品内容不受影响（r8 与 r9 成品同一 HTML），但 PhysHow 的入库 commit 不是本席的那条。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`AGENTS.md`；`inbox/` 相关未跟踪 / 删除 / 预删文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具；批文件与共享账本未改；巡检并发写入的 `batches/`、`materials/`、`corpus/`、`queue`、`progress.md` 未改。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
- 收工自检：(a) 两张都没有生成脚本、没有预检副本修改，poster.html 是唯一源文件，每处修改都直接落在它上面并反映在最终成品里；(b) 两张 QA.md 首检表读数来自最终成品的复跑（038-1 r9、038-2 r8）；(c) 重做各 1 次、fail 0。
