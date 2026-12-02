# SOURCE — 2611.41846 Harness²：写不出来的就得练（poster 026-3）

- 论文：Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation（arXiv 2611.41846v1，2026-11-30）
- 全文：research/fulltext/2611.41846.txt（html 节选缓存，18 行：L6 摘要、L9 §1、L12 §3.1–3.3 全文含 Table 1 与 Eq.1–3（§3.4 在"Privileged teachers"处截断）、L15 §4.1–4.5 全文含 Table 2 / 3 / 4 / 5 / 6 / 7 / 8 表体（§4.5 末尾截断）、L18 §5 结论含 Limitations；§2、§3.4 后半、§6–§12 与附录不在缓存内）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-24.jsonl（main/planner_composes_code_and_policies + main/privileged_teacher_supervision；F0 / F1；capability；q4 fits；P3 / confirmed / to_l3）。L2 的 gap 所记"§3.2–§3.4、§4.2–§4.4 被截断、三类工具逐项消融无法核对"在 12-01 的缓存中已可核对（见 selection-026 核对小注），q4 = fits 维持。
- 核对：glm-5.4[1m]（2026-12-02）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table 2（6 行 × 10 格）、Table 3（3 行 × 5 格）、Table 4、Table 5（5 行 × 3 格）、Table 6 / 7（各 5 行 × 7 格）、Table 8（4 行）逐格核对。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 榜首 harness 全 42 任务 68.9% vs 最佳 VLA 35.0%；五个最低分任务的最佳条目均值 22.8%、无一过半；insert_key 最佳 32.0%；π0.5 在各任务仿真示范上微调八任务均值 0.8% | L9 §1、L15 Table 2 | 'the best entry per task averages 22.8%, and none reaches 50%' |
| 2 | VLM 一次调用约 25 s，接触段开环；同一 VLM 同场景重复运行做法不同（Astra 在 18 RoboDojo 任务里 10 个三次重复得分不同） | L9 §1、L12 §3.1 | 'Astra, for instance, scores differently in three repeats of the same layout on 10 of 18 RoboDojo tasks.' |
| 3 | 两种 harness：外层 (A, E, B) = 未改动 coding agent（Claude）+ 经验库 E + 构建工具 B（仿真器、训练器、GPU 调度器），只在训练时、仿真里存在；内层 (M, R, K) = 冻结 VLM（Astra）+ 路由 R + 工具 K（VLA 技能 / 视觉定位器 / 脚本）；基线 (M, K₀) 同 VLM 只配基础运动工具（每 5 控制步一段末端指令） | L12 §3.1 | 'Harness 2 is a harness that builds a harness.' |
| 4 | 三个决定：分解（读任务配置与评分代码得布局分布与容差；失败聚集处切阶段；P(成功)=∏ pᵢ）；分配（takeover probe）；修订（估 p̂ᵢ，定位第一个 < γ 的阶段；四类原因 coverage / program / interface / allocation；配对比较上升才接受） | L12 §3.3、Eq.3 | 'the outer agent estimates the success p̂ᵢ of every stage and localizes the first stage below the gate γ' |
| 5 | takeover probe：每阶段先训读真值的特权教师再蒸馏只看图像的 VLA 学生；学生替换教师跑成功链上一个阶段——链仍成功 → 可从图像学会 → VLA 技能；教师成功而学生失败 → 感知受限 → 视觉定位器；plug_in_charger 对齐 / 插入 0/28、抓取 / 搬运 / 交接 20/28（教师 28/28）；insert_key 插入段学生 3/32 vs 教师 26/28 | L12 §3.3、L15 §4.3 Table 4 | 'If the chain still succeeds, the stage is learnable from images and is assigned to the VLA; if it fails although the teacher succeeds, ... assigned a visual localizer.' |
| 6 | 内层工具：VLA 技能 = π0.5 学生按阶段指令条件化，H=50、执行 h=5，一段阶段闭环无 VLM 调用；视觉定位器返回被控量 + 有效标志、不动机器人（KPNet+PnP / SegNet / 分类器）；脚本 = VLM 每回合同样处理的规则编译后以控制频率运行（guarded 视觉伺服 Eq.1–2 用于 insert_key / insert_tubes）；工具返回观测而非成功判断 | L12 §3.2 | 'Tools return observations rather than judgments of success, so the VLM stays the judge of progress.' |
| 7 | Table 1 八套内层工具分配（Plug：抓取/搬运/交接 + KPNet+PnP 腕 + 关键点抓取–提升/交接模板/漏斗插入；Key；Tubes；Egg；Toolbox；Pack；Mugs；Organize） | L12 Table 1 | 表体逐格一致 |
| 8 | 训练布局从任务配置全域均匀采样，官方布局不训练、不选择；冻结版本在官方布局只测一次、结果不回传代理；官方协议 55 布局 × seed 0/1/2 = 165 回合 / 任务（fill_egg_holder 188）；seed 1 与 seed 0/2 无显著差（Fisher p≥0.36） | L15 §4.1 | 'The outer agent develops and accepts every change on layouts that it samples from the task configuration; official layouts are used only to test frozen versions' |
| 9 | Table 2：Harness² 48.9 / 79.4 / 47.4 / 41.1 / 47.3 / 97.6 / 95.2 / 95.2，均值 69.0；榜单最佳 6.0 / 10.0 / 30.0 / 32.0 / 36.0 / 70.0 / 32.0 / 92.0，均值 38.5；Astra 直控 0.0；Auriga 13.2；PyRUA-Lean 14.8；π0.5 0.8；最难五任务 52.8 vs 22.8；插入 96.0 vs 64.7；装箱 base 58.2 / random 36.7、挂杯 54.4 / 27.8；最大倍数 8.2× 在蛋入架；榜单基线为 150 回合 / 任务他人运行 | L15 Table 2、§4.2 | 表体逐格一致 |
| 10 | Table 3 真机（ARX X5，10 次 / 任务，零样本）：Harness² 9/10、9/10、5/10 vs π0.5（每任务 100 次遥操作示范）2/10、0/10、5/10；Wilson 59.6–98.2 / 23.7–76.3 / 5.7–51.0 / 0–27.8；Fisher p=0.005（Plug）、p<0.001（Key）；用时 100 / 137 / 219 s，直控估计 1475 / 1110 / 3225 s，加速 14.8× / 8.1× / 14.7× | L15 §4.2、Table 3 | 表体逐格一致 |
| 11 | 真机设置：3D 打印件 CAD 几何不变；右腕相机标定中位重投影误差 0.84 px；Plug 上 VLM 调用少 2.6×、时间少 1.9×，抓取 / 对齐 / 插入仅 252 s；直控估计按成功仿真回合控制步数 295 / 222 / 645、每 5 步一次 25 s 调用 | L15 §4.2、§4.5 | 'Harness 2 needs 2.6× fewer VLM calls and 1.9× less time' |
| 12 | Table 5 消融（seed 0 的 55 布局）：完整 96.4 / 95.2 / 95.2；去 VLA 技能 9.1 / 0.0 / –；去定位器 20.0 / 3.6 / 0.0；去脚本 – / 0.0 / 85.5（Tubes p=0.29）；去可靠性统计 96.4 / – / –；去 VLA / 去定位器在 Plug 上 McNemar p<10⁻⁹ | L15 §4.3 Table 5 | 表体逐格一致 |
| 13 | Table 6 定位器精度（plug_in_charger，1,174 帧，近帧 963）：PyRUA-Lean 头 74.3 / 2.1 / 9.6 / 47.6 / 51.1 / 3.3；腕 84.7 / 7.0 / 41.4 / 25.5 / 30.7 / 2.0；Auriga† 头 71.0 / 6.2 / 8.8 / 0.2 / 0.2 / 0.3；腕 78.4 / 5.7 / 38.8 / 21.3 / 25.8 / 0.4；KPNet+PnP 腕 78.7 / 0.5 / 5.6 / 67.2 / 78.7 / 0.13；Auriga 真值掩码头相机仍偏 4.9 mm；KPNet 换成 Auriga 定位器 seed 0 成功 52/55 → 14/55（p<10⁻¹⁰）；解冻视觉编码器 2/28 vs 3/28 | L15 §4.3 Table 6 / 7 | 'when KPNet is replaced by Auriga’s localizer in the deployed harness, success on seed 0 drops from 52/55 to 14/55' |
| 14 | Table 8 从零建（官方 seed 1）：Plug 7.1 h 94.5（1 次人工介入）、Key 4.5 h 90.9、Mugs 12.8 h 52.0 / 32.0、Egg 3.0 h 46.0；更久迭代 Plug 12.2 h 96.4、Key 8.0 h 94.5（首版 50.9）、Egg 12.1 h 47.6；已评测 harness 同 seed 1：96.4（53/55）、92.7（51/55）、54.0（34/63） | L15 §4.4 Table 8 | 表体逐格一致 |
| 15 | 修订环实例：Plug coverage 修订（DAgger + 全域布局）交接学生 22/25 → 28/28（未见布局 197/200）；Key 三轮 145 → 148 → 153 → 157/165，每步先在训练布局做配对符号检验；Pack 两个模块把 base 布局 83/165 → 96/165 | L15 §4.4 | 'each change is accepted on a paired sign test over training layouts before the official layouts are evaluated' |
| 16 | Limitations：需要任务仿真器与物体 CAD 训练物体专属定位器，部署限于已知几何；异步推理未解；未跨 embodiment 验证 | L18 §5 | 'Harness 2 needs a task simulator and object CAD models to train the object-specific localizers, which limits deployment to tasks with known geometry.' |

## 自绘与示意

- §1 套盒图为示意（按 §3.1 / §3.3 重绘）：外层虚线框 / 内层实线框、三个决定、takeover probe 分支为原文要点；"plug_in_charger 0/28、20/28" 与 "insert_key 3/32 vs 26/28" 为 Table 4 与 §4.3 原值。
- §3 点线图按 Table 2 重绘（空心 = 榜单最佳、实心 = Harness²，右侧倍数为我们按表计算）；§4 消融条按 Table 5 重绘（空白格 = 该任务没有此类工具）；Table 6 / 3 / 8 为原文表重排。
- 真机"直控用时"为原文的估计值（按成功仿真回合控制步数与每 5 步一次 25 s 调用），画报标"估计"。

## 展示缩窄与核对小注

- 头条"写不出来的就得练"是作者原话的重述（§1 'What fine-grained tasks lack is not reasoning but two capabilities that text and code cannot supply'）；"八道细粒度任务 69.0%" 对比的是他人运行的榜单条目（150 回合 / 任务），画报在 §3 与边界栏两处写明不是同预算对照。
- 真机"超过 100 示范的 VLA"只在两个插入任务成立（Fisher p=0.005 / <0.001），蛋入架 5/10 持平；画报表内如实并列。
- L2 记录的"§4.4 逐项消融 / 真机 23/30 的任务范围无法核对"与"GPU 小时无法核对"：前者在缓存 Table 5 已可核对（三类工具逐项去除），后者与 §3.4 训练细节仍在截断处，画报边界栏写明。
- 收录：A 类仿真 + 真机；未运行代码、未复现。
