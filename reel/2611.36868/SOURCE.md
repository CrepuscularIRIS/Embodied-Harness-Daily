# SOURCE — 2611.36868 Gated RSI：门只守不修（poster 026-1）

- 论文：Gated Recursive Self-Improvement for Robot Policies: From Self-Practice to Program Adaptation（arXiv 2611.36868v1，2026-11-27）
- 全文：research/fulltext/2611.36868.txt（html 节选缓存，30 行：L6 摘要、L9 §1（行截断于 2000 字符）、L12 §3、L15 §4.1–4.3 含 Algorithm 1、L18 §5 含 Table 1 / Table 2 表体与 §5.3 评测协议、L21 §6.1–6.5 含 Table 3 / 4 / 5 表体、L24 §7、L27 §8；§2 与补充材料不在缓存内）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-23.jsonl（main/harness_self_optimization + main/harness_native_rl；F1 / F2；judgment；q4 fits；P3 / confirmed / to_l3）。
- 核对：glm-5.4[1m]（2026-12-02）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table 1 九行 × 两列区间、Table 4 四行、Table 5 两行、Table 3 两行逐格核对。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 让 7B OpenVLA-OFT 只靠仿真成功反馈自训练；语言模型按过往轮次记录改编训练程序；门在每轮重抽的验证布局上配对比较父代与候选，≥ 父代才保留（策略 + 程序） | L6、L15 §4.1–4.2 | 'a gate retains a candidate policy with its program only if it matches or beats its parent on the same validation placements, redrawn each round' |
| 2 | 门控集 G_r：每任务 20 实例 × 10 任务 = 200 回合，贪心解码；逐回合重设种子使父代与候选初始配置相同；每轮重抽并重评父代 | L15 §4.2 | 'We use 20 instances per task, for 200 episodes, with greedy decoding. Re-seeding the environment for each episode gives the parent and candidates identical initial configurations.' |
| 3 | 每候选 3 个训练块；每块 64 实例 × 8 次尝试（温度 1.6）→ 100 步优化器（批 64）；LoRA r=32；递归 = 当前候选采经验，nonrec = 冻结 θ₀ 采经验 | L15 §4.1、L18 §5.1 | 'Each block collects eight attempts on each of 64 instances at temperature 1.6, then performs 100 optimiser steps with batch size 64.' |
| 4 | 元层读已完成轮次的记录提出 c−1 个程序，不看当轮验证分；审计 / 测试结果、权重与回合不在其输入内；非法提案回退数值搜索并计数 | L15 §4.3 | 'Audit and test results, policy weights and episodes remain outside its inputs.' |
| 5 | Algorithm 1 第 17 行：测试在全部运行结束后才读；宽松门（guard）允许比父代低 ≤5 pp、且不比初始策略低 >5 pp | L15 Algorithm 1、L18 §5.2 | 'return (θ*, P*)  ▷ tests read after all runs end'；'The guard arm permits a decrease of at most 5 percentage points relative to the parent, while also requiring the candidate to remain no more than 5 points below the initial policy.' |
| 6 | 五臂：fixed（递归 · 严格门 · 无元层 · 1 候选）/ nonrec / nogate / guard / llm（完整 RSI，每轮 2 候选） | L18 Table 2 | 表体逐格一致 |
| 7 | Official = 基准 50 固定初始状态 / 任务（500 回合）；Fresh = 1,000 新采样布局，训练 / 门控 / 审计均不用；门控与审计用互不重叠的另两组配置；审计另 200 回合 | L18 §5.3 | 'Fresh uses 1,000 newly sampled initial configurations from the same task suite, excluded from training, gating, and auditing.' |
| 8 | 统计：种子平均的逐回合配对 bootstrap（10,000 次）95% CI；以观测到的训练种子为条件，不刻画独立训练运行间的变异；区间全在零上为正、含零不确立方向 | L18 §5.3 | 'They do not fully capture variability across independent training runs.' |
| 9 | Table 1 全部 18 个区间：Goal 递归 +7.84 [5.22, 10.49] / +7.30 [5.47, 9.20]；门控严格度 +0.89 [−1.11, 2.89] / +1.67 [0.00, 3.30]；有门 − 无门 +13.60 [10.53, 16.76] / +15.47 [13.20, 17.77]；LLM 元层 +2.65† [0.73, 4.58] / +4.33 [2.57, 6.10]；Spatial 递归 +8.67 [6.76, 10.69] / +8.63 [7.17, 10.10]；门控严格度（12 轮）+0.29 [−1.51, 2.13] / +1.17 [−0.07, 2.40]；（6 轮）+0.73† [−0.77, 2.25] / +0.35† [−0.62, 1.32]；有门 − 无门 +13.00 [10.44, 15.60] / +8.37 [6.67, 10.07]；LLM 元层 +0.53† [−1.05, 2.13] / +3.60† [2.50, 4.72]；† = 预登记 seeds 0–3，其余 seeds 1–3 | L18 Table 1 | 表体逐格一致 |
| 10 | Table 4（递归 12 轮，GRPO）：Rec − R0 +0.93 / +3.54 / +0.40 / +7.38；Non-rec − R0 −5.80 / −3.76 / −7.93 / −1.25；终值 Rec − Non-rec +7.84 / +7.30 / +8.67 / +8.63 | L21 §6.2 Table 4 | 表体逐格一致；'the non-recursive control degrades across all four settings' |
| 11 | Table 5（Spatial，BC，6 轮，3 seeds）：严格门 60.20 → 58.00（−2.20）；无门 59.33 → 45.53（−13.80） | L21 §6.3 Table 5 | 表体逐格一致 |
| 12 | Seed 2 时间线：R3、R4 候选门控分与无门跑被接受候选相差无几，门两次拒绝；R6 有门 59.0%、无门 45.4%；Goal 一跑掉到 5.5%（门 / 审计均值）、Spatial 一跑 1.2%；配对严格门跑保住 55.13% | L21 §6.3 | 'By R6, the gated policy maintains 59.0% Official success, while ungated training drops to 45.4%.' |
| 13 | 作者原话：门主要保护已有成绩而非修复无效训练程序 | L21 §6.3 Finding 3 | 'This suggests that the gate primarily protects existing performance rather than repairing an ineffective training program.' |
| 14 | GRPO 下门的严格度（12 轮）：宽松门与严格门趋势相近、最终 Official 差别小 | L21 §6.3 | 'A relaxed guard allowing drops of up to 5 pp produces similar gate-check trends to strict selection, with only small differences in final Official performance.' |
| 15 | Table 3：Seed 1（恢复）R1 BC→GRPO、mixed-group 策展、token 级损失，Official +2.6 pp；Seed 2（未恢复）R3 任务重加权、R5 LR 1e−5→3e−5，−4.8 pp；第 5 轮候选门控分 68.0 vs 62.5 被接受但最终低 4.8 pp | L21 §6.1 Table 3 | 'Despite a higher gate score for the Round 5 candidate (68.0% vs. 62.5%), final Official success falls 4.8 pp below fixed.' |
| 16 | 元层效应含额外候选搜索（LLM 臂每轮 2 候选、固定臂 1 候选） | L21 §6.1 | 'These effects include additional candidate search, as adaptation evaluates twice as many candidates per round.' |
| 17 | 算力：RL 调参 21 次 pilot 213.4 GPU 小时，RL-18 合计 229.9；RSI 6 轮 118.1 GPU 小时，Fresh +2.20 [+0.86, +3.53]，Official 59.78 vs 59.11；第 44 / 88 GPU 小时（seed 1 / 2）在 Fresh 上超过 RL-18；预登记延续 190 vs 230 GPU 小时（少 17%），比 RL-18 +7.6 [+5.6, +9.6]（official +4.0 [+1.4, +6.6]），比 RL-36 +2.5 [+0.8, +4.3]（RL-36 239.6 含调参）；seed 3 剔除（练习成功率 58→32→10% 而验证分停 65%）；LLM 推理费未计入 GPU 小时 | L21 §6.4、L18 §5.2 | 'RSI starts from the ineffective BC program without pilots.' |
| 18 | 评测协议：Spatial 程序改编 Official −1.51 → Fresh +3.23（seeds 1–3）；SimpleVLA-RL 检查点 Official 87.4 / Fresh 76.0，SFT 起点 14.6 / 20.0；差减 SFT 差得 +16.8 [9.8, 23.4]，约报告分五分之一 | L21 §6.5 | 'Subtracting the SFT gap from the RL gap gives +16.8 points [+9.8,+23.4], about a fifth of the reported score.' |
| 19 | 三种提议者（numeric / llm / llm_harness）在 §4.3 定义，缓存正文只报 LLM 元层；mixed_groups 策展属固定 GRPO 配方的一部分、未单独消融；零方差组占比未在正文报告 | L15 §4.1、§4.3、L21 §6 | 'Groups with uniform outcomes have zero group-centred advantage.' |

## 自绘与示意

- §1 回路图为示意（按 Algorithm 1 与 §4 重绘），五臂为 Table 2 原值；§2 森林图按 Table 1 重绘（区间端点与点估计为原值；青 / 琥珀着色为我们按"下端是否 > 0"分色，Fresh [0.00, 3.30] 按含零处理），"预登记 +3 门槛"虚线只对应元层比较（§6.1 'above the registered +3 threshold'）。
- §4 堆叠条（GPU 小时）按 §6.4 / §5.2 原值绘制，RL-18 / RL-36 的"执行"段为合计减调参的差；双柱图按 §6.5 原值绘制（SFT 14.6 / 20.0、RL 87.4 / 76.0），"状态差"为 Official − Fresh（RL 11.4、SFT −5.4，我们按原值相减），+16.8 = 11.4 − (−5.4) 为原文算式（'Subtracting the SFT gap from the RL gap'）。
- §3 两根横条只画 Table 5 的 R0 / R6 两端，中间轮次不画（原文只在 Fig. 4 给曲线）。

## 展示缩窄与核对小注

- 头条"门只守不修"是作者原话的直译；"程序有效时门只是保险"对应 §6.3 GRPO 下严格 / 宽松门差在零附近（Table 1），不是我们的推断。
- "无门一跑掉到 1.2%"为 §6.3 原文（'a Spatial run reaches only 1.2% Official success after six rounds'）；该跑不在 Table 5 的三种子均值内，画报分开放置。
- 元层"修复"效应（+2.65 / +4.33 / +3.60）按作者注记读作含额外候选搜索的上界；Spatial Official +0.53 区间含零。
- 收录：A 类仿真受控研究——对象是策略权重的自训练，训练程序为被改编的 harness；无真机。未运行代码、未复现。
