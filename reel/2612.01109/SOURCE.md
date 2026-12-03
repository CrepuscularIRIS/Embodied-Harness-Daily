# SOURCE — 2612.01109 TouchMem：触觉要变成代码能查的数，技能入库要有测量证据（poster 027-2）

- 论文：TouchMem: Improving Embodied Coding Agents with Tactile Memory（arXiv 2612.01109v1，2026-12-01）
- 全文：research/fulltext/2612.01109.txt（html 节选缓存，31,207 字符：摘要、§1、§3.1–3.4、§4.1–4.3、§5.1–5.4 含 Table 1 / 2 / 3 / 4 表体、§6、LLM Usage Statement；§2 相关工作、Fig. 1–7 图体、附录不在缓存）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-25.jsonl（main/harness_memory_skill_reuse；F5 / F3；capability；q4 fits；P3 / confirmed / to_l3；supersedes inc-l1-22#2612.01109）。
- 核对：glm-5.4[1m]（2026-12-03）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table 1 四行 × 九列、Table 2 六行 × 九列、Table 3 四行、Table 4 七行逐格核对。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 表示评估冻结记忆：Vision-Only 10.8%、Raw Sensor Maps 12.5%、Text Descriptions（Octopi-1.5）20.0%、Physical Features 86.3%；四个接触引导任务（Bulb / Piano / Blind / Strap）三种基线全 0，物理特征 80.0 / 93.3 / 90.0 / 90.0 | Table 1、§4.2 'Representation baselines' | 'To isolate tactile representation quality from online memory updates, we freeze the memory bank across episodes' |
| 2 | +66.3% over 最强基线；Raw Sensor Maps 仅 +1.7%；Text Descriptions 在 Comp. +36.6 | §5.1 | 'Physical Features improves average success by +66.3% over the strongest baseline and unlocks all four contact-guided manipulation tasks, where all baselines fail' |
| 3 | 原始图 → 脆弱的数组处理代码、把接触面积当粗糙度、抓取位姿一变就失效；文字描述缺数值与方向，循环没有阈值控压力 / 张力 / 滑移 | §5.1 | 'the VLM writes fragile array-processing code instead of control logic, easily confusing contact area with surface roughness' |
| 4 | 每指尖七通道（八标量）：法向接触 (c, z)、标记运动 (d, κ, u)、表面纹理 (a, r)；按压 κ→0、侧滑 κ→1；原语返回更新后的 τ_t；VLM / 原语 API / 控制器不变 | §3.2 Eq. 3 | 'Throughout this loop, the VLM backbone, primitive APIs, and low-level controller remain unchanged, isolating the effect of tactile representation and memory' |
| 5 | 接触记录 e_i = (p_i, b_i, k_i, Δτ_i, ρ_i)：任一指进入到全部释放为一个事件，记特征变化 Δτ_i 而非原值；ρ_i 为结局 | §3.3 Eq. 4 | 'Recording feature changes Δτ_i rather than raw readings makes records comparable across episodes' |
| 6 | 技能库三族 Sense / Act / Place，附边界例；只从成功交互中在有具体触觉测量支撑时提取，持续成立者保留、新位姿 / 参数下失败者修订或删除 | §3.3 'Tactile skill library'、'Skill extraction and update' | 'it extracts new skills only when supported by concrete tactile measurements (e.g., observed Δτ_i changes) rather than chance success' |
| 7 | 检索：按传感器重复性分区离散化的 situation key（Eq. 5）取同键 task-scoped 记录；技能按任务类型标注、回合开始路由（开桌面 c=1 规则在 Blind Retrieval 排除）；检索结果附带历史测量、与实时 τ_t 比对后复用或改代码 | §3.4 | 'each retrieved record or skill in M_t is provided alongside its supporting historical measurements. At each turn, the VLM compares these retrieved expectations against live tactile state τ_t' |
| 8 | 记忆评估（全部配物理特征、从共享初始记忆库顺序跑）：Raw Log K=1 39.2%、Log Summary K=1 47.1%、K=3 57.9%、Vanilla Skill Library 68.3%、SkillOpt 45.4%、TouchMem 77.5%；token 10.98 / 8.89 / 9.39 / 8.47 / 10.32 / 8.78K；TouchMem +19.6 over 最强 log 基线、+9.2 over Vanilla | Table 2、§5.2 | 'TouchMem ranks first or tied first on every task, improving average success by +19.6% over the strongest log-based baseline … and by +9.2% over Vanilla Skill Library at similar token cost' |
| 9 | Raw Log → Log Summary (K=3) +18.7 但 Bulb 仍 0；Vanilla 解锁 Blind +26.7 / Bulb +13.3；SkillOpt 比 Vanilla 低 22.9（Bulb / Strap / Comp. 崩），因文本反思在噪声失败后覆写有效阈值 | §5.2 | 'SkillOpt drops by 22.9% below Vanilla Skill Library … because text-only reflection without measurement evidence overwrites valid thresholds after noisy failures' |
| 10 | TouchMem 增量集中在接触引导任务：Bulb 33.3 vs 13.3、Blind 66.7 vs 56.7、Strap 46.7 vs 26.7；属性任务与 Piano 持平 | Table 2 | 表体逐格一致 |
| 11 | Table 4（Comp. / Bulb / Blind / Strap / 均值）：Full 83.3；w/o Normal Contact 36.7；w/o Marker Motion 32.5；w/o Surface Texture 22.5；w/o Act 2.5；w/o Place 45.9；w/o Sense 10.0；三组特征互补；去 Place 只伤搬运 / 释放 | Table 4、§5.4 | 表体逐格一致；'removing Place skills selectively degrades tasks that require carrying and stably releasing objects, while leaving in-place manipulation … largely intact' |
| 12 | 外部基准：Can Select / Lift Can / 均值——π0.5 48.0 / 59.0 / 53.5，FTP-1 50.0 / 65.0 / 57.5，GPT-6-Astra Direct 50.0 / 100 / 75.0（983K token），TouchMem 83.3 / 90.0 / 86.7（12.1K）；基线为已发表数字 [35]；少 81× token | Table 3、§5.3 | 'alongside published baseline results [35]'；'while using 81× fewer tokens' |
| 13 | 真机 Weight Sorting +15%、Bulb Tightening +55%（各 20 次，Franka + Robotiq + Xense + RealSense）；绝对成功率只在 Fig. 4，缓存无图体 | §4.1、§5.1 | 'Physical Features improve success by +15% on Weight Sorting and +55% on Bulb Tightening at comparable runtime' |
| 14 | 全部方法跑在 CaP-X + 统一 Claude Code harness，GPT-6-Astra（extra-high）生成代码、同一控制原语；每任务 30 随机种子；Piano 用 Shadow Hand、其余七任务 Franka 双指传感器 | §4.1–4.2 | 'all methods run on CaP-X within a unified Claude Code harness, using GPT-6-Astra (with extra-high reasoning effort) for code generation' |
| 15 | Fig. 6：从共享初始记忆库出发，早期因未知阈值 / 遮挡几何失败，之后累积成功率稳步上升、"没有剧烈回退"；Fig. 7(b) K=1 摘要压碎灯泡 20.5 mm vs 验证过的 27.2 mm | §5.2、§5.4 | 'TouchMem steadily raises cumulative success without sharp regressions'；'a K=1 log summary loses prior safe-grip bounds and crushes the bulb with a 20.5 mm closure, whereas TouchMem retains a verified 27.2 mm grip skill' |
| 16 | 局限：触觉只在离散原语边界查询，不在连续伺服环；Blind Retrieval 为唯一部分可观测任务（箱内、仅第三人称视角、无腕相机） | §6、§4.1 | 'Currently, TouchMem queries tactile feedback at discrete primitive boundaries rather than continuous servo loops' |

## 自绘与示意

- §1 指尖图为示意（按 §3.2 对三组特征的描述重绘：标记点阵、侧移红点、κ 的方向一致性），不是原论文 Fig. 2。
- §5 分区示意：区间宽度、实时读数与历史记录的落点均为示意（Eq. 5 只给分区规则，不给数值）；"✓ 一致 → 复用 / ✗ 不一致 → 改代码"两盒按 §3.4 'Verifying memory with live touch' 重绘。
- §3 热格颜色按成功率线性着色（白 → 青瓷，0 为浅珊瑚），数值为原表值。

## 展示缩窄与核对小注

- 头条"从 0 解锁"只对四个按设计"看不见只能摸"的接触引导任务成立（§4.1 任务定义），画报在边界栏写明；属性任务上文字描述已能到 63.3（Hard.）。
- 记忆层 +9.2 为单次顺序运行（无方差）；"与实时触觉比对"未被单独消融（Table 4 只拆特征组与技能族），画报正文与边界栏均写明。
- 技能库从评估任务自身的回合挖掘、向不相交新任务迁移未消融；外部基准基线为已发表数字、未同 harness 重跑。
- 收录：A 类仿真（Isaac Lab / TacEx）+ 真机两任务；coding agent 在环。未运行代码、未复现。
