# SOURCE — 2612.13239 PhysGuide：先做一次受控交互，把物理属性估成带单位的数再交给 agent（poster 034-3）

- 论文：PhysGuide: Steering Robotic Actions through Active Physical Perception；arXiv 2612.13239v1；2026-12-08。
- 全文：本地缓存 research/fulltext/2612.13239.txt（html 节选，24,955 字节 / 24,913 字符，mtime 2026-12-09 08:44；含摘要、§1、§3.1–3.3 含 Algorithm 1、§4 首段、§5.1–5.4 含 Table 1、2、5、§6；缺 §2、§4.1 其余与 §4.2 以后（数据规模、评测协议、每任务试验数）、Table 3 与 Table 4 表体（消融数值在 §5.3 正文）、图体与图注）。run/materials/2612.13239-l1.txt 只有摘要与引言节选。无 .full.txt。
- L2 记录：run/batches/inc-l2-36.jsonl（mtime 2026-12-09 09:18）；卡 observe_act_interface；族 F0/F1；q1 measured_own、q2 new_bottleneck、q3 capability、q4 fits；P3 / confirmed / to_l3。
- 核对：执行模型 glm-5.4[1m]，2026-12-10；逐段重读缓存全文，L2 的 facts、q3_loss 与 subcard_checks 逐项对原文一致，未发现实质错误（本期无 correction）。一点措辞差别：L2 的问题陈述写“VLA/WAM 仅靠视觉与触觉输入”，原文 §5.2 的准确说法是“基线用各自支持的感知观测、本体感知与指令，不给属性估计”，画报导语按后者写。
- 类型：A 类（作者在自建的 PhysVarBench 仿真基准上报告的结果；估计器对照只在开发验证划分上、单一训练种子）；另有真机四任务小样本（每策略每任务 20 次，感知动作为预录）。

## 数字表（制图前逐项定位；核对口令 = 在缓存全文中检索原文字符串，命中数 ≥ 1）

| # | 画报上的数字 | 原文位置 | 原文值与关键语 |
|---|---|---|---|
| 1 | 八任务平均成功率 68.00%，最强基线 N0-VTLA 20.38%，高 47.63 点，八项全部领先 | 摘要；§5.2；Table 2 | 'PhysGuide achieves 68.00% mean SR, exceeding the strongest baseline, N0-VTLA (20.38%), by 47.63 percentage points and leading on all eight tasks (Table 2)' |
| 2 | Table 2 全表（5 行 × 9 列） | Table 2 | π0.5 24 10 13 7 13 6 18 4 / 11.88；N0-VTLA 31 17 29 10 25 20 23 8 / 20.38；Fast-WAM 13 10 11 3 9 8 12 2 / 8.50；N0-TWAM 26 20 22 12 13 15 20 11 / 17.38；PhysGuide 100 85 98 43 56 59 63 40 / 68.00 |
| 3 | 单属性任务 76.40%、耦合任务 54.00%；五单三耦（质量＋摩擦、质量＋质心、摩擦＋质心） | §5.2；§4 | 'Its mean SR is 76.40% on single-property tasks and 54.00% on coupled-property tasks, showing that the latter remain more challenging'；'Five tasks involve a single unknown property, while three involve paired dependencies: mass and friction, mass and center of mass, or friction and center of mass' |
| 4 | 最低两格：惯性重定向 43、手内转动 40；最高两格：定向滑动 100、横梁平衡 98 | §5.2；Table 2 | 'Inertial Reorientation and In-Hand Pivoting have the lowest success rates'（原文点名）；43 / 40 / 100 / 98 是 Table 2 的读表值 |
| 5 | 基线单格最高 31（N0-VTLA 的定向滑动）；Fast-WAM 有两格不超过 3（惯性重定向 3、手内转动 2） | Table 2 | 本席读表：四条基线的 32 个单格最大值是 31；Fast-WAM 一行里不超过 3 的只有这两格 |
| 6 | 把同一估计写进提示：提升 0.13–4.25 点，N0-VTLA 最高到 23.88 | §5.3 | 'Property conditioning improves baseline SR by 0.13–4.25 percentage points, with N0-VTLA reaching the highest mean SR of 23.88%'；训练时加真值属性、评测时填估计值：'so the baselines receive the same estimated physical information as PhysGuide rather than ground-truth values' |
| 7 | 去数值估计 23.50%（68.00 → 23.50）；agent 仍做主动感知、拿到观测，只是没有数值估计 | §5.3 | 'Without the estimator, the agent still performs active perception and receives the resulting observations, but no numerical property estimates. SR drops from 68.00% to 23.50%' |
| 8 | 去公式提示 57.38%；去相机标定 24.88%（降 43.13 点） | §5.3 | 'SR remains at 57.38%'；'SR drops by 43.13 percentage points to 24.88%' |
| 9 | 三项去部件是分别只去掉一样，LLM 与评测协议固定 | §5.3 | 'We separately remove property estimates, supplied formula hints, and camera calibration while keeping the LLM and evaluation protocol fixed (Table 4)' |
| 10 | 估计器 98.00%（Acc@2%，容差取各属性设计域跨度的 2%）；开发验证划分、单一训练种子 | 摘要；§5.1；Table 1 | '98.00% validation accuracy within a tolerance of 2% of each property’s design-domain span'；'Acc@2% is the fraction of predictions with absolute error within 2% of that range'；'Results are reported on the same development validation split using a single training seed' |
| 11 | Table 1 全表（8 个架构 × NMAE / Acc@2%） | Table 1 | Hierarchical Transformer 0.63 / 94.75；Late-fusion Transformer 0.65 / 95.00；Frame-level BiGRU 0.72 / 93.08；Bottleneck Transformer 0.58 / 95.17；TCN 0.63 / 94.50；Bidirectional Mamba 0.53 / 96.75；LMF 0.67 / 94.08；Global Transformer（本文）0.52 / 98.00 |
| 12 | 真机 Table 5 全表；平均 51.25%，超最强基线 π0.5（12.50%）38.75 点，四任务全部领先 | 摘要；§5.4；Table 5 | π0.5 5 10 20 15 / 12.50；N0-VTLA 5 10 15 10 / 10.00；Fast-WAM 0 10 10 5 / 6.25；N0-TWAM 5 15 10 5 / 8.75；PhysGuide 15 65 70 55 / 51.25；'outperforming the strongest baseline, π0.5 (12.50%), by 38.75 percentage points and leading on all four tasks (Table 5)' |
| 13 | 列 (a) 是惯性重定向：PhysGuide 15%，基线至多 5%；(b)–(d) 与任务的对应正文未给 | §5.4 | 'Inertial Reorientation remains difficult, with only 15% success for PhysGuide and at most 5% for the baselines'；其余三列的对应只在 Fig. 4，图注未入缓存 |
| 14 | 每任务 100 条属性标注的主动感知序列训估计器、100 条专家示范训四条基线；每策略每任务 20 次 | §5.4 | 'we collect 100 property-labeled active-perception sequences per task to train the estimator and 100 expert manipulation demonstrations per task to train the four baseline policies. Each policy is evaluated over 20 trials per task' |
| 15 | 硬件：Franka Research 3、平行夹爪、腕部与第三人称 RealSense D435、双侧 Xense 触觉传感器 | §5.4 | 原文照录 |
| 16 | 真机 harness 接的是预录的感知动作；保留仿真里的感知、估计、操作三段 | §5.4 | 'The same harness connects prerecorded sensing motions, the trained estimator, and agent decisions with execution feedback. Thus, the real-world evaluation retains the perception, estimation, and manipulation stages used in simulation' |
| 17 | 物体便宜、可重组；四任务的变化量（转盘惯量、横梁质心偏移、瓶中水量、平台内块的质量与位置） | §5.4 | 'Figure 4 shows four tasks with inexpensive, reconfigurable objects. Inertial Reorientation varies turntable inertia through interchangeable weights. Beam Balancing varies center-of-mass offset by moving a fixed-mass insert. Counterweight Selection varies bottle mass through water volume. Platform Balancing varies both insert mass and position' |
| 18 | 估计器输入：每协议录头 / 腕 RGB、双侧触觉图像与 marker 轨迹，采 24 帧；五路流 = 视觉与触觉的 RGB 和光流 ＋ marker 运动；四个 ResNet-18；共享全局 Transformer；训练后冻结 | §3.2；§5.1 | 'Each protocol records synchronized head and wrist RGB images, bilateral tactile images, and marker trajectories. Stage-aware sampling selects T=24 frames'；'five streams: visual RGB, visual optical flow, tactile RGB, tactile optical flow, and marker motion. Four ResNet-18 encoders'；'A shared global Transformer jointly processes the five streams'；'We freeze this checkpoint for policy evaluation' |
| 19 | 五类受控交互各暴露一种属性 | §3.2 | 'Sliding reveals friction-dependent motion and contact deformation; lifting and vertical excitation reveal load-dependent responses; tilting reveals center-of-mass asymmetry; rotational excitation reveals inertial response; and loading–unloading provides deformation measurements for estimating Young’s modulus' |
| 20 | harness 的规矩：不给物体位姿与真值属性；estimate() 只在所需感知协议全部完成后允许；记录估计后才允许操纵；重复调用返回缓存；每步先校验参数与阶段约束；工具 observe / active_perception / estimate / act_chunk | §3.3；Algorithm 1 | 'Dynamic object poses and ground-truth physical properties are not provided. The harness permits estimate() only after all required sensing protocols have completed and enables manipulation after recording the estimates. Repeated sensing or estimation calls return cached results'；'Validate arguments and stage constraints' |
| 21 | 水平滑动按 v² ≈ 2 μ g s 反推释放速度（水平运动、库仑摩擦、末速为零）；载荷选择 = 估计的杨氏模量＋软块几何＋目标压缩量 → 所需载荷，再离散选压块 | §3.3 式 (5) | 'v_release² ≈ 2 μ̂ g s … assumes horizontal motion under Coulomb friction and zero terminal speed'；'combines the estimated Young’s modulus Ê with the soft block’s geometry and target compression to determine the required load' |
| 22 | 执行器回传观测与执行反馈；任务进度按观测到的结果判定，不只看指令 | §3.3 | 'A shared executor carries out the commands within robot limits and returns updated observations and execution feedback'；'Task progress is therefore evaluated from observed outcomes rather than commanded targets alone' |
| 23 | 基线用各自支持的感知观测、本体感知与指令，不给属性估计 | §5.2 | 'Baselines use their supported sensory observations, proprioception, and instructions without supplied property estimates' |
| 24 | PhysGuide 与消融只用 GPT-6.1 Sol（medium reasoning effort） | §5 | 'PhysGuide and its ablations use GPT-6.1 Sol with medium reasoning effort' |
| 25 | 真机的收益同时出现在单属性与耦合属性任务上 | §5.4 | 'The gains span single-property and coupled-property tasks' |

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 对物理属性敏感的任务需要定量信息；视觉外观有歧义，触觉响应同时取决于物体属性、施加力与接触几何 | §1 | 'choosing a release velocity to reach a target depends on surface friction … Visual appearance can leave these properties ambiguous, and tactile responses depend jointly on object properties, applied forces, and contact geometry' |
| 2 | 只给视觉与触觉输入，不保证拿到可靠动作选择所需的精确物理信息 | §1 | 'Providing visual and tactile inputs alone therefore does not ensure the precise physical information needed for reliable action selection' |
| 3 | 估计值连同单位与物理含义组成 l_phys；估计完成前这段提示为空 | §3.1；§3.3 | 'The prompt l_phys encodes estimated property values, units, and meanings and remains empty until estimation is …' |
| 4 | agent 把估计与任务目标、当前观测结合，给出连续动作参数或离散选择 | §3.3 | 'actively acquired physical information guides both continuous motion parameters and discrete object selection' |
| 5 | 条件化基线拿到的是估计值，不是真值；与各自未条件化的版本相比 | §5.3 | 'so the baselines receive the same estimated physical information as PhysGuide rather than ground-truth values. We compare these variants with their counterparts trained and evaluated without property conditioning (Table 4)' |
| 6 | 读法：收益来自“数值估计 ＋ LLM 据此算参数”的组合，不是感知工具单独 | §5.3 | 作者原句：'indicating that supplied equations aid the use of physical information but do not account for the full performance gain'；'does not enable the evaluated baselines to match PhysGuide’s use of estimates for physical reasoning and action selection' |
| 7 | 读法：与库内 observe_act_interface 同卡——稠密感知留在工具内，模型只收带单位的数值回执 | L2 subcard_checks（sub/K102） | L2 记录 verdict holds，证据指向 §3.2 与 §3.3 |

## 读法与未用项

- “读法”栏是本席阅读判断，不是作者主张：数字的用处取决于谁来用——LLM 能把估计翻成动作参数，VLA / WAM 接到同一估计几乎不动。
- 本席读表三处，画报上都写成读表口径：Table 2 的最高两格与最低两格；基线单格最高 31；Fast-WAM 两格不超过 3。
- 未用：PhysGuide 对条件化 N0-VTLA 的领先 44.13 点（68.00 − 23.88 = 44.12，原文写 44.13，画报没有用这个数）；Table 1 的行序（画报按 NMAE 重排，数值照录）；估计器的点编码器与各类嵌入。
- 未缓存、未用：§2、§4.1 其余与 §4.2 以后、Table 3 与 Table 4 表体、全部图与图注。
- 示意图声明：§A 机制图按 §3.1–3.3 的文字绘制，不是原文图；§B 条形图与“单属性 / 耦合”小图是正文与表格数值的重绘。本席未运行论文代码，未复现任何数字。
