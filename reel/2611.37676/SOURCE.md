# SOURCE — 2611.37676 RALLY：教练读代码（poster 026-2）

- 论文：Structuring Robotic Harnesses Through Adversarial and Collaborative Play（arXiv 2611.37676v1，2026-11-27）
- 全文：research/fulltext/2611.37676.txt（html 节选缓存，18 行：L6 摘要、L9 §1、L12 §3.1–3.3 全文含 Algorithm 1、L15 §4.1–4.5 全文含 Table 1 / Table 4 / Table 5 表体与 §4.4 消融文字、L18 §5；§2 与附录 A / C / D / E（含 D.2 通用扰动指引、Table 7 场景函数表）不在缓存内）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-23.jsonl（main/code_policy_trial_revision + main/harness_self_optimization；F3 / F1；capability；q4 fits；P3 / confirmed / to_l3）。
- 核对：glm-5.4[1m]（2026-12-02）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table 1（左半 4 harness × 10 格、右半 4 harness × 4 格）、Table 3（两块各 6 行 × 4 格）、Table 4（3 行）、Table 5（7 行）逐格核对。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 冻结代码策略只在给定任务与场景上细化，会在新场景变体（物体、位置、相机视角、背景）或相关任务上失败，失败要到部署才暴露，修复又需再调模型与试验 | L9 §1 | 'failures in new scenes or tasks may remain undetected until deployment, when the policy is already frozen' |
| 2 | Alice–Bob 周期：跑 π 于 E ∪ E′ 得轨迹 → Alice 构造候选 → 选一个 p_t=(l,e,G) → Bob 细化出 π′ → 两道检查（(i) 在 p_t 上更高；(ii) 在任何原始 / Alice 场景上不更低）→ 才替换；p_t 加入 E′；N 周期后冻结、不再细化 | L12 §3.1、Algorithm 1 | 'the candidate policy π′ replaces π only if it satisfies two conditions' |
| 3 | Alice 读策略代码与执行轨迹找弱点：失败时看出错调用与可能解释的代码行，全成功时找"换个场景会坏"的代码；感知复核工具只跑感知调用复现误判；用通用场景函数构造候选、先跑当前 π 筛会失败的候选 | L12 §3.2 | 'This access to Bob’s policy is a key advantage over adversarial training and curriculum learning, where the policy is usually a neural network whose weaknesses are often inferred from its actions.' |
| 4 | 对抗 Alice 保成功条件 G、只改场景 e（静态 / 动态）；协作 Alice 用场景函数在空场景上建新任务 (l⁺, e⁺, G⁺)，挑失败且估计改动最小的候选 | L12 §3.2 | 'Alice therefore prefers the failing task with the smallest estimated code change' |
| 5 | Alice 得分 U=(1−s₀)·max(0, s_end−s₀)，两类同类变体几乎不得分则不再提；协作共同得分 U⁺=Σ max(0, s_k−s₀,k)，每周期重测 | L12 §3.2 Eq.1–2 | 表式一致 |
| 6 | RALLY-Bob 把每个决策写成显式 if-else，供 Alice 逐条瞄准、Bob 单独修；ASPIRE / RHO 写自由代码、GaP 建感知-动作图；三套现有 harness 原样接入 | L12 §3.3、L15 §4.1 | 'RALLY therefore applies to different harnesses without modifying them.' |
| 7 | 协议：Bob 先在 15 个开发场景 ≤8 次迭代细化（Bob only）；再与 Alice 玩 8 周期（协作 Goal / LIBERO-10 为 16），每提议 ≤2 次尝试；测试每任务 15 场景；Alice 与 Bob 默认均 Sonnet 5.5 | L15 §4.1–4.3 | 'Bob then plays eight cycles with Alice and refines on each proposed scene in at most two attempts.' |
| 8 | ASPIRE 原报告是在扰动任务上细化后测 Pro（不测未见扰动），无 harness 报过 Plus / MAX；作者重跑全部基线只在原始 LIBERO 场景细化，故每个变体都未见 | L15 §4.2 | 'We therefore run every baseline ourselves with refinement on the original LIBERO scenes only, so every variation is unseen.' |
| 9 | Table 1 对抗（Bob only → +Alice）：ASPIRE 52.0/72.9/66.2/48.2/60.7 → 72.6/90.5/84.6/72.6/80.6；RHO 39.7/57.7/53.4/37.5/47.6 → 55.7/71.5/68.4/52.8/62.6；GaP 40.1/56.1/50.0/39.6/47.0 → 52.6/69.8/64.7/54.3/60.7；RALLY-Bob 55.3/77.2/71.1/57.1/65.5 → 76.9/90.5/86.9/77.8/83.2；总体增量 +19.9 / +15.0 / +13.7 / +17.7；MAX Dynamic 增量 14.7–24.4 | L15 Table 1、§4.2 | 表体逐格一致 |
| 10 | Table 3 对抗消融（12 任务 = 四套件各 task 0–2）：Bob only 55.0/78.0/77.2/59.3；+ 均匀随机 55.7/77.8/72.5/61.2；+ SFL 53.7/77.2/74.8/58.0；+ Eurekaverse 55.8/74.7/77.9/61.0；+ 只看轨迹 Alice 56.7/78.9/79.3/66.8；+ 完整 Alice 72.8/91.1/86.6/76.4；总体 +14.8 / +2.5 / −0.3；比 SFL 高 16.1、比 Eurekaverse 高 15.2 | L15 §4.4、Table 3 | 表体逐格一致；'Overall success with Alice is 16.1 percentage points higher than with SFL and 15.2 higher than with Eurekaverse.' |
| 11 | Table 1 协作（其余 9 任务）：ASPIRE 40.0/10.4/0/0 → 91.9/68.9/60.7/57.0；RHO 23.0/0/0/0 → 80.0/62.2/54.8/47.4；GaP 50.4/11.9/0/0 → 80.0/67.4/10.4/17.8；RALLY-Bob 40.7/11.1/0/0 → 91.1/84.4/71.1/60.0；四 harness × 四套件均值 11.7 → 62.8（RALLY-Bob 76.7）；LIBERO-10 0 → 57.0 / 47.4 / 17.8 / 60.0 | L15 Table 1、§4.3 | 表体逐格一致；'success on these tasks rises from 11.7% to 62.8%, and reaches 76.7% with RALLY-Bob' |
| 12 | Table 3 协作消融：None 40.0/10.4/0/0；Random 53.3/37.8/14.1/5.9；TSCL 65.9/48.9/8.1/0；OMNI-EPIC 60.0/37.8/27.4/22.2；只看轨迹 56.3/41.5/24.4/8.1；协作 Alice 91.9/68.9/60.7/57.0；Alice 比随机 +42、比只看轨迹 +37、比 TSCL +39、比 OMNI-EPIC +33（百分点） | L15 §4.4 | 表体逐格一致 |
| 13 | Table 4（ASPIRE 为 Bob，30 任务）：Fable 5.2 Bob only 62.5/78.5/76.9/67.9/71.1，$22.82/任务，提示加了给 Alice 的通用扰动指引并明确要求鲁棒；Sonnet 5.5 Bob only 55.0/73.1/67.6/50.1/62.3 → +Alice 74.7/92.3/85.6/76.2/82.6，$7.62/任务（+20.3，每个基准都反超） | L15 Table 4、§4.2 | 表体逐格一致 |
| 14 | Table 5 真机（Franka，场景 + 腕部相机，每条件 20 次，只在仿真从 LIBERO-Object task 0 细化、真机只跑冻结策略）：对抗 原任务 8/20 → 20/20、遮挡 0/20 → 14/20、移动目标 0/20 → 20/20；协作 草莓入盒 0/20 → 19/20、罐入碗 0/20 → 20/20、杯入碗 0/20 → 20/20、杯入另一杯 0/20 → 15/20；扰动合并 0 → 85%，四新任务 0 → 92.5% | L15 §4.5、Table 5 | 表体逐格一致 |
| 15 | 边界：Alice 需要通用扰动指引（Appendix D.2）与场景函数表（Table 7）；替换规则为 15 场景上的成功率点估计；真机 1 任务 × 7 条件 | L12 §3.1、L15 §4.1 / §4.5 | 'Each scene is evaluated with its associated instruction and success condition.' |

## 自绘与示意

- §1 周期图为示意（按 §3.1 Algorithm 1 与 §3.2 重绘），两侧 Alice / Bob 面板文字为原文要点摘录，中段五格为 Algorithm 1 第 6–13 行的步骤顺序；"两类同类变体几乎不得分 → 不再提"对应 §3.2 Appendix A.4 的转述。
- §2 消融三根条（随机 −0.3 / 只看轨迹 +2.5 / 完整 +14.8）按 §4.4 原值绘制；SFL / Eurekaverse 原文只给"比 Alice 低 16.1 / 15.2"，画报不画绝对值、只标差值。Δ 均值列（协作侧相对 None 12.6：Random +15.2 / TSCL +18.1 / OMNI-EPIC +24.3 / 只看轨迹 +20.0 / 协作 +57.0，四套件均值 27.8 / 30.7 / 36.9 / 32.6 / 69.6）为我们按 Table 3 四格算术平均，与原文 §4.4 "Alice improves average success by 42 percent over random tasks, 37 over trajectory-only Alice, 39 over TSCL, and 33 over OMNI-EPIC"（百分点）一致；Table 3 的 Bob 为 ASPIRE（数值与 Table 1 的 ASPIRE 行一致，Table 3 说明文字不在缓存）。
- §3 哑铃图按 Table 1 左半重绘；§4 热格按 Table 1 右半重绘（色阶为我们按 0–100 线性着色）；§5 试次格按 Table 5 每格 20 次重绘。
- 原文 Table 1 说明文字里"transfer zero-shot … (Sec. 2)"为原文笔误（应为 §4.5），画报按 §4.5 标注。

## 展示缩窄与核对小注

- 头条"教练要读代码"：原文消融只证明"读代码 + 轨迹"比"只看轨迹"多 +12.3（+14.8 vs +2.5），Alice 的感知复核与候选筛选也在完整版里；画报写"读代码才找得到会坏的决策"，不写成"仅靠读代码"。
- Alice 的通用扰动指引（Appendix D.2）不在缓存：若其按相机 / 位置 / 光照 / 背景 / 遮挡 / 动态分类，则提议与 Pro / Plus / MAX 的扰动类别在设计上对齐——画报边界栏如实写明，+19.9 中"读代码"与"知道该扰动什么"各占多少待 D.2。
- Table 4 的 $7.62 为 Sonnet Bob + Alice 合计，Sonnet Bob-only 费用原文未列；Fable 5.2 的提示已加入同一扰动指引。
- 收录：A 类仿真 + 真机（LIBERO 四套件 + Franka）；未运行代码、未复现。
