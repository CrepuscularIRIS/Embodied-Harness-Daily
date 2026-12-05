# SOURCE — 2612.04415 InSync：把不一致罚到它所在的回合，验证器只在训练期读世界状态（poster 029-1）

- 论文：InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning（arXiv 2612.04415v1，2026-12-01）
- 全文：research/fulltext/2612.04415.txt（html 节选缓存，29,464 字符：摘要、§1、§2.1–2.3 含 Alg. 1、§3.1–3.2.4 含 Table 1 / 2 / 3 表体、§5、LLM Usage Statement；§4、附录（验证器细节）、Fig. 2–6 图体不在缓存）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-29.jsonl（main/harness_native_rl + main/trained_vlm_vla_hierarchy + main/external_verification_control；F2；capability；q4 fits；P3 / confirmed / to_l3；supersedes inc-l1-24）。
- 核对：glm-5.4[1m]（2026-12-05）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table 1 / 2 / 3 逐格核对。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | VLM 规划器常与世界状态脱节：手里已拿着东西还要再抓，抓取失败后仍按"已抓住"继续 | 摘要、§1 | 'a planner may attempt to pick up another object while already holding one, or proceed as if an object has been grasped despite receiving feedback that the grasp failed' |
| 2 | 回合级奖励找不到是哪一步错：成功由整条 rollout 均分，成功回合里的错误不受罚、失败回合不说错在哪 | §1、§2.2 | 'planning errors may go unpenalized in successful rollouts, while failed rollouts provide little guidance on which decisions went wrong' |
| 3 | GiGPO 按回合分配优势，但学习信号仍来自回合级结果 | §3.2.3 | 'Although GiGPO assigns advantages at the turn level, its learning signal still comes from episode-level task outcomes' |
| 4 | 验证器为规则式、不用学习模型或 LLM judge；只用于训练，推理不需特权状态；152 条人工核查 144 真 | §2.2 | 'The verifier is rule-based and does not use a learned model or an LLM judge. Among 152 manually inspected commands flagged with learned policies, 144 are true inconsistencies' |
| 5 | 两种 System 1 的核对规则：符号技能追踪物体状态并标记"开已开的冰箱 / 用占用的手抓取 / 状态没变却重发被拒命令"；VLA/WAM 下追踪物体位姿与夹爪状态，识别命令要求的目标与夹爪状态 | §2.2 | 'opening a fridge that is already open, picking up an object with an occupied hand, or repeating a rejected command when nothing has changed'；'drop the bottle into the pail requires a bottle in the gripper' |
| 6 | 执行前核对同一计划内后面的命令是否顾及前面命令的预期效果；执行后核对后续计划是否顺应实际结果 | 摘要、§1 | 'Before execution, the verifier checks whether proposed commands account for expected state changes; after execution, it checks whether subsequent plans adapt to actual execution outcomes' |
| 7 | 奖励 R = S − λ·Σv，成功时保底 R ← max(R, φ)；惩罚按 w = v/V 分摊到被标记回合（V=0 时均分）；三项优势；每回合优势作用于该回合全部 token | §2.3 Eq. 2–4 | 'This design enables InSync to leverage both the episode-level success signal and the turn-level inconsistency penalty' |
| 8 | 算例：两条都成功、各两回合，λ=0.5、φ=0.2；A 无不一致奖励 1 → (+0.25, +0.25)；B 第一回合一处不一致奖励 0.5 → (−0.75, +0.25) | §2.3 末段 | 'Their turn advantages are (+0.25,+0.25) and (-0.75,+0.25) respectively' |
| 9 | "整条 B 两回合各 −0.25"为我们按去掉分摊项推算，论文未给 | — | 画报星注 |
| 10 | 动态采样（同奖励组丢弃）、裁剪策略梯度、KL、熵项 | Alg. 1、§2.3 | 'add the group to B unless R1,…,RG are all equal' |
| 11 | EB-ALFRED 300 验证回合；回合预算 30 条命令或 10 条无效命令；不一致率 = 被验证器标记的已执行命令占比 | §3.1.1 | 'An episode is counted as a failure if the planner does not complete the task within a budget of 30 commands, or if it issues 10 invalid commands' |
| 12 | Qwen3.5-4B / Gemma-4-E4B：ALFRED 专家轨迹回放 4,005 回合 / 19,819 trace，LoRA SFT 1 epoch，RL 150 / 300 步，lr 1e-6，batch 8，组 8；GRPO、GiGPO 用同一 SFT 起点与训练配置 | §3.1.1 | 'All agentic RL baselines are trained with the exact same SFT initialization and training configurations as InSync training, with dynamic sampling applied' |
| 13 | Table 1：Qwen 零样本 13.3 / 19.81、SFT 63.3 / 12.57、GRPO 72.7 / 7.65、GiGPO 79.7 / 4.92、InSync 83.7 / 2.18；Gemma SFT 55.7 / 16.86、GRPO 74.3 / 14.24、GiGPO 69.7 / 12.19、InSync 80.7 / 2.83；GPT-6-Astra 89.0 / 0.16、GPT-5.6 78.3 / 0.54 | Table 1、Table 3 | 表体逐格一致 |
| 14 | Table 3 两步消融：仅加回合级不一致惩罚 75.7 / 7.85，加 turn 级信用 83.7 / 2.18；作者原话 | Table 3、§3.2.2 | 'Simply adding the inconsistency penalty … yields little gain in success rate (72.7% vs. 75.7%) and no gain in planning inconsistency (7.65% vs. 7.85%)' |
| 15 | RoboLab-120 模糊指令、全部 120 任务 × 3 次；23 训练 / 97 留出；重置抖动 ±5 cm；从底座直接 RL 50 步、无 SFT；每 150 控制步（10 s）查询；沿 VoLo 上下文规则 | §3.1.2 | 'we do not conduct any in-domain SFT … and start RL directly from the base Qwen model … conduct InSync RL training for 50 steps' |
| 16 | Table 2：π0.5 单独 17.8、VoLo 29.5（Claude Opus 4.6 规划器）、零样本 Qwen 规划器 13.9、GRPO 25.6、GiGPO 26.9、InSync 30.3；Cosmos3-Nano-Policy 单独 20.6、原生 reasoner 28.6、Atomic-WAM 31.6、GRPO 34.2、InSync 40.8 | Table 2、§3.1.2 | 表体逐格一致；VoLo 规划器见 §3.2.1 'which uses the proprietary Claude Opus 4.6 as its planner' |
| 17 | EB-ALFRED → EB-Habitat：Gemma 上 GRPO / GiGPO 的域内增益迁移后基本消失；InSync 相对 GiGPO 成功率 +35%（相对值）、不一致少 4× | §3.2.3 | 'their gains over SFT (Base) largely disappear after transfer … achieving a 35% relative improvement in success rate and a 4× reduction in inconsistency compared to GiGPO' |
| 18 | 97 留出任务与 LIBERO-PRO：GRPO 的不一致多于底座，InSync 比底座少 2×，各基线中成功率最高（数值在 Fig. 5，不在缓存） | §3.2.3 | 'GRPO even produces more planning inconsistencies than the base Qwen3.5-4B model, whereas InSync reduces them by 2×' |
| 19 | π0.5 → Cosmos3-Nano-Policy 零训练：20.6 → 35.8，GRPO 规划器 30.8、原生 reasoner 28.6；不一致 4.3% vs 12.2% | §3.2.4 | 原文同 |
| 20 | 算力：验证器不加前向 / 反向；150 步内少 11% FLOPs（rollout 更短）；30 步 73.0 已超 GRPO 150 步最佳 72.7（少 3.3× 步数）；不一致率 3.8× 少步数；达 GRPO 最佳 SR / 最低不一致率少 3.9× / 4.5× FLOPs | §3.2.2 | 'InSync uses 11% fewer training FLOPs than GRPO over the same 150 steps … 3.9× and 4.5× fewer training FLOPs' |
| 21 | 读法：相对 GiGPO 的增量 +4.0 / −2.74（Qwen）与 +11.0 / −9.36（Gemma）；Gemma 上 GiGPO 69.7 低于 GRPO 74.3 | Table 1 | 我们按表计算 |

## 自绘与示意

- §1 "一条两回合的 rollout"：命令内容（开冰箱 / 拿苹果 / 放入冰箱）为示意，按 Fig. 2(a) 的文字描述与 §2.3 算例构造；优势数值取自原文算例，"−0.25" 为我们的推算。
- §2 操作票：命令与核对过程为示意，规则按 §2.2 文字；"一步训练里发生了什么"按 Alg. 1 与 §2.3 重绘。
- §3 条形图：Table 3 与 Table 1 数值等比（0–100% → 0–260px）；GiGPO 行为参照。
- 页头四枚大数：75.7 / 83.7（Table 3）、144 / 152（§2.2）、20.6 → 35.8（§3.2.4）、3.9× / 4.5×（§3.2.2）。

## 展示缩窄与核对小注

- "35% 相对提升、4× 不一致"是 Gemma 骨干上相对 GiGPO 的数字；留出 RoboLab 与 LIBERO-PRO 的具体数值在 Fig. 5（不在缓存），画报只写方向。
- "3.3× 少步数"按原文引用（原文以 30 步对 GRPO 达到最佳的步数计），画报同时写明 30 步 vs 150 步两个原始数。
- VoLo 29.5 与 InSync 30.3 接近（360 回合），画报在边界栏写明；RoboGPT-R1 / WAP / RoboAgent 为官方数字。
- 收录：A 类仿真 RL 后训练（EB-ALFRED / RoboLab-120），无真机。未运行代码、未复现。
