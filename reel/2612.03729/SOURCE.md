# SOURCE — 2612.03729 ActiveMoMa：教师的答案是没跑过的答案，执行出来再当标签（poster 028-2）

- 论文：ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation（arXiv 2612.03729v1，2026-12-02）
- 全文：research/fulltext/2612.03729.txt（html 节选缓存，36,919 字符：摘要、§1、§3.1–3.4、§4.1–4.6 含 Table 1 表体、§5、§6.1、§8.1–8.2 含 Table 3–7 标题；§2 相关工作、§7、§9–10、Fig. 2–6 图体与 Table 2–7 表体不在缓存）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-27.jsonl（main/learner_state_teacher_correction + main/external_verification_control；F2 / F4；capability；q4 fits；P3 / confirmed / to_l3；supersedes inc-l1-23#2612.03729）。
- 核对：glm-5.4[1m]（2026-12-04）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table 1 决策测试 9 行（unrec / rec / J）与整局分数列（六任务 / 三难 / 浪费调用 / 耗尽）逐格核对，§4.3–4.6、§8.1 全部计数核对。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 现行蒸馏把教师对失败技能的回复当真值而非未检验的答案；只保留验证过的纠正的方法对"该放弃的失败"没有标签 | 摘要、§1 | 'prevailing training treats the teacher's reply to a failed skill as ground truth rather than as an untested answer'；'consequently, they provide no label for the failures at which nothing succeeds, which are precisely those the agent should leave' |
| 2 | 保存学生失败时的仿真器状态并执行候选重试：第一轮 63% 的状态无一成功、第二轮 53%，第十次重试只再救回 1.4%；原因多为移动操作特有 | §1、§4.2 | 'In the first round 63% of the states with a verdict are unrecoverable, and 53% in the second … the tenth recovers 1.4% of the states still failing' |
| 3 | 教师提的重试有效但判断失准：臂够不着的放置上参数改动 61 / 66 通过；不执行时在不可恢复状态只重规划 38%、可恢复 24%，J=14 | §4.2 'Teacher decisions' | 'The teacher proposes effective retries but judges recoverability poorly … it replans at 38% of unrecoverable and at 24% of recoverable states' |
| 4 | 模仿教师的学生更固执：示范 16%、DAgger 10%、教师在其失败处的提案 3%，显著少于示范；整局里教师几乎不把剩余回合耗在失败目标上，模仿学生 13–21% | §4.2 'Imitation of the teacher' | 'a student thus replans far less than the teacher itself' |
| 5 | 三个挑战：能否重试是物理状态性质、只有执行揭示；离开只在转向能完成的目标且参数可行时有用；真机不能重放，报告多说的内容会误导 | §1 | 'a report that states more than was measured, such as a guessed distance, misleads it' |
| 6 | 失败状态 = approach / pick / place 报物理错误；候选来自教师、学生采样、参数网格，每状态至多 10 个，从恢复状态执行并接续交接技能；pass 要求失败技能随后成功、交接不以同一错误失败、放置时任务分上升；u(s)=1 − max pass，可恢复性相对于试过的候选、不可恢复份额是上界；约 1,420 状态 | §3.3 'Verification from simulator snapshots' Eq. 1 | 'It is relative to the retries tried, a median of ten … so measured unrecoverable shares are upper bounds' |
| 7 | 决策标签 y_V：u=0 取 κ 排序最高的通过重试，u=1 取可执行的重规划；损失 L = L_D − w Σ log π(y | c)；无验证对照取教师 top-ranked 提案不执行，两者只在 y 上不同 | §3.3.1 Eq. 2–3 | 'the variant without verification takes the teacher's top-ranked proposal y_F as the label without executing it, so the two differ only in y' |
| 8 | 参数化：执行推翻教师某类参数时，教师看结果后改写该类全部标签（捕鼠器：地面 / 柜台上方释放失败，柜台高度越过前缘 10 / 11 通过）；重规划目标：每个候选从快照执行 + 4 次学生调用，任务进度最高者成标签（蛋：就地放下平均 0.7 个目标条件，教师在 505 个此类状态只提出 3 次） | §3.3.2–3.3.3 | 'yet the teacher proposed it at 3 of 505 such states' |
| 9 | 真机工具契约不变：只报告测得的结果（无深度报告方位、从不猜距离），每问一个来源，工具执行 / 报告 / 拒绝不安全运动，学生做下一步决定 | §3.4 | 'A tool states only what it measured' |
| 10 | 训练设置：教师 GPT-6 Astra（medium）冻结；学生 Qwen3-VL-8B + LoRA 贪婪解码；八技能；SAM 3 / Contact-GraspNet / cuRobo；无特权物体状态进入模型或技能；8×H100、单张 RTX 5090 | §3.2、§4.1 | 原文同 |
| 11 | 六任务：两个短任务（soda can、radio，预算 20 调用）与四个长家务（three cans、Easter eggs、shoes、mousetraps，50）；79 开发回合选模，120 未见实例（20 / 任务，学生两遍），428 个带标签状态（228 重试 / 200 重规划）；基线为同底座训练配方 SFT / DAgger | §4.1 | 'No earlier agent shares our benchmark and skill interface, so the baselines are training recipes on our base model' |
| 12 | 决策测试：154 个未用于标签的失败状态（42 场景；82 个来自 24 个所有训练数据都没有的场景），94 不可恢复 / 46 可恢复；Table 1 重规划率 unrec / rec 与 J：教师 38 / 24 / 14；底座 16 / 17 / −1；SFT 16 / 0 / 16；DAgger 10 / 0 / 10；无验证 3 / 0 / 3；仅验证重试 13 / 4 / 8；验证决策 54 / 24 / 30；+参数化 49 / 24 / 25；ActiveMoMa 54 / 13 / 41；固定重试上限不给决策测试 | §4.3、Table 1 | 表体逐格一致 |
| 13 | 验证决策比无验证 J 高 27 点、82 个训练未见场景状态上高 30 点，均显著；仅验证重试只到 8 点；对 DAgger 21 点显著；验证决策在可恢复状态也多重规划，验证目标把它从 24% 压到 13%、J 升到 41；三个验证学生的选择性都高于教师 14，ActiveMoMa 显著 | §4.3 | 'All three verified students reach a higher selectivity than the teacher they were distilled from' |
| 14 | 未见实例：ActiveMoMa 比无验证高 6 点（三难 +12.4）、浪费调用少约 40%，三项显著、第二种子 +6.1；对 DAgger / SFT +7.9 / +11.1 显著；六任务 72.4 vs 教师 73.4 不显著，三难 49.0 vs 49.1，浪费 5.2 vs 6.4；捕鼠器 57.1 vs 40.8 显著 | §4.4、Table 1 | 原文同 |
| 15 | 逐设计：耗尽 16% → 12%，三罐 88.3 → 95.8、鞋 39.0 → 44.5；固定重试上限耗尽 3.3% 但恢复减半、三难仍低 13.7 点；捕鼠器教师参数约四分之一提分 → 验证参数化 91–98%（+23.3）；蛋放下 83% vs 9–19%、5 次调用 vs 十五次（+14.7）；三难 36.6 → 38.4 → 42.4 → 49.0，浪费 8.9 → 7.8 → 7.1 → 5.2，耗尽 5.0；仅验证重试 36% 恢复但 13% 耗尽 | §4.4、Fig. 5b–d | 原文同 |
| 16 | 输入消融：去掉失败报告内容后 30% 状态决策改变（两次不变运行 4%），可恢复状态重规划 33% 而非 15%；灰图 J 38 → 22 | §4.5 | 'Without the evidence, the student leaves targets it could have recovered' |
| 17 | 教师最高推理努力 J 20（46 / 26），每答 34 s vs 13 s | §8.1 'Reasoning effort of the teacher' | 'A higher reasoning effort does not close this gap' |
| 18 | 1.65 s / 调用 vs 教师 15.3 s（200 次记录请求中位），快 8 倍以上 | §4.4、摘要 | 原文同 |
| 19 | 真机 Astribot S1：底座对够不着的角落方块再调 20 次 approach 直到 50 次用完；ActiveMoMa 一次失败后再搜索、从柜台取来方块、16 次调用自己结束；另完成三任务；决策 1.5 s、推理占运行 6–9%；GPT-6 最高努力同任务 26 次调用、18.9 s / 决策、17.4 min vs 10.4 min | §4.6 | 原文同 |
| 20 | DAgger 的 1,367 个标签里 208 个紧跟失败之后、46 个重规划（22%）；无验证变体 J 3 vs DAgger 10；只有更少 DAgger 标签的第一轮变体 J 2；不可恢复状态上三个验证学生比 DAgger / SFT 多重规划 33–45 点 | §8.1 'The plain question' | 'the more of the teacher's untested answers a student receives at failures, the less it replans' |
| 21 | 决策测试每回合至多 5 个状态、要求早期学生采样回复结果不同；在单个失败状态上做 RL 未改善整局分数；整局 RL 与更大规模真机研究留作未来工作；验证的环境 rollout 与教师前向算力未与无验证基线匹配 | §4.3、§5、§3.3 | 'Reinforcement learning at single failure states did not improve whole-episode scores' |

## 自绘与示意

- §1 失败状态条：63% / 53% / 1.4% 按原文数值等比（0–100%）；§2 流程图为示意（按 §3.3 Eq. 1–3 与 Fig. 3 / 4 的文字描述重绘），未见图体。
- §3 重规划率平面为按 Table 1 数值绘制的散点图（横轴 = 不可恢复状态重规划率，纵轴 = 可恢复状态重规划率，各 8 px / 点），对角线为 J=0；各点 J 取自 Table 1 原值，未自行计算。固定重试上限一行 Table 1 不给决策测试值，故不在平面上。
- Table 1 右半照录（六任务均分 / 三难任务 / 浪费调用 / 耗尽 %），"学生两遍平均、教师与底座一遍"为 Table 5 口径说明。
- 页头四枚大数：63%（§4.2）、J 41 vs 14（Table 1）、54% / 3%（94 个不可恢复状态，Table 1）、72.4 vs 66.4（Table 1）。

## 展示缩窄与核对小注

- "学生比教师更会判断"限定在重试 / 重规划的**选择性**（J）上：整局分数 72.4 vs 73.4 与教师差异不显著，画报同卡写明。
- "执行出来再当标签"包括三个部分（决策、参数化、重规划目标）；决策测试只隔离决策，参数化与目标的增益只在整局分数上逐设计给出（Fig. 5c–d），画报按原文分列。
- 真机四任务各一次叙述、无重复次数 / 成功率，画报记为边界，不写成已验证的真机迁移。
- 收录：A 类仿真蒸馏（BEHAVIOR-1K）+ 真机定性迁移（Astribot S1）；L2 的 subcard K601 / K603 两项 challenged_with_evidence 在对读栏引用。未运行代码、未复现。
