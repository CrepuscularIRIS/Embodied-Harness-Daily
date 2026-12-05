# SOURCE — 2612.04896 PAT：VLA 只用自己"无工具的成功"自举，编排器照常留下（poster 029-2）

- 论文：PAT: A Local Physical Agent That Teaches Its Own VLA（arXiv 2612.04896v1，2026-12-03）
- 全文：research/fulltext/2612.04896.txt（html 节选缓存，33,213 字符：摘要、§1、§3.1–3.3 含 Table 1 表体、§4.1–4.4 含 Table 2 / 3 / 4 表体、§5、LLM Usage Statement；§2、附录 Sec. A–J（蒸馏细节、显著性检验、失败分析 Fig. 2 明细）、图体不在缓存）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-29.jsonl（main/trained_vlm_vla_hierarchy + main/planner_composes_code_and_policies + main/offline_harness_distillation；F1 / F3；capability；q4 fits；P3 / confirmed / to_l3）。
- 核对：glm-5.4[1m]（2026-12-05）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table 1 / 2 / 3 / 4 逐格核对。总控简报把本篇记作"VLA 与编排器共训"：原文是编排器先蒸馏一次、之后冻结，VLA 在其子目标下自举，不是联合共训，画报按原文。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 复现 VoLo Full：四个编排器（GPT-5.5 与三个开源模型）下 77% 的失败回合没有调用任何工具；其中一半发生在目标与目的地都正确的子目标下；每个编排器下最常见失败是目的地外释放 | §1 | 'No tool ran in 77% of the failed episodes across four orchestrators, the proprietary GPT-5.5 and three open models (Sec. C). Half of these failures occurred under a subgoal that names the right target and destination' |
| 2 | 23% 为余量（论文未单列） | — | 我们按 100 − 77 推算 |
| 3 | place 工具在 RoboVoLo 不足 3% 的回合运行 | §4.4 | 'the place tool runs in under 3% of the episodes, leaving placement almost always to π0.5' |
| 4 | 朴素微调常降低整局成功率（Hu 等：可操控性下降）；同任务、同子目标、同配方的脚本示范 46.5 < 冻结 51.9；只回放 DROID 42.4 | §1、Table 3 | 'Naively fine-tuning the VLA often degrades overall system success … a loss of steerability' |
| 5 | 两个挑战：编排器必须本地（VoLo 换零样本 8B 后成功率明显下降）；VLA 要适配子目标而不失可操控性 | §1 | 'VoLo's success clearly drops when a zero-shot open 8B model replaces its proprietary one' |
| 6 | 编排器蒸馏：GPT-5.5 跑 VoLo Full，33 个 Robolab-Vague 任务（含中途移走 / 移动物体的成功回合）的调用微调 Qwen3.8-27B；只蒸馏一次，跨仿真器 / 机器人 / VLA 复用 | §3.1 | 'We distill the orchestrator once, following Guava … GPT-5.5 runs VoLo Full on 33 Robolab-Vague tasks, and its calls in its successes … fine-tune Qwen3.8-27B' |
| 7 | 任务生成器：一目标物 + 一容器 + 一关系（in / on）+ 干扰物，拒绝与 RoboLab / RoboVoLo 重合的组合 | §3.2 | 原文同 |
| 8 | 记录 (o, 子目标 ℓ, 动作 a, 来源 c)；D_self 只留成功且全程无工具的回合里 c = π0.5 的 (o, ℓ, a)；丢工具回合的理由 | §3.2 Eq. 1 | 'We drop every episode in which a tool ran: the orchestrator calls a tool only once it judges that π0.5 has grasped the wrong object …' |
| 9 | 子目标即指令："Put the orange on the container" → "Place the yellow-orange fruit on the grey container" | §3.2 | 原文同 |
| 10 | 每批 ½ 自产帧 + ½ DROID 帧，openpi 损失全量微调；部署只换 VLA，编排器 / 提示 / 感知 / 工具不变；自举一轮 | §3.2 | 原文同 |
| 11 | 零样本 Qwen3.8-27B 判成功：判成功回合 96.4% 在仿真器成功、判 89.0% 的 PAT 保留回合为成功；用它训练 Gen-243 59.7 vs 冻结 51.9，无编排器 RoboLab-120 26.7 显著低于仿真器判定 31.9 | §4.3、Table 3 | 原文同 |
| 12 | Table 1 同协议行：π0.5 单独 / EXIMO-style / 零样本编排器 / PAT frozen / PAT 在七个基准的数值；Robolab-Vague All / Unseen；已发表参考 GPT-5.5 36.8、Claude Opus 4.6 41.8 | Table 1 | 表体逐格一致 |
| 13 | 显著性：PAT 对 π0.5 单独每基准显著更高（LIBERO-Plus 略高）；对 EXIMO-style 在 RoboVoLo / Robolab-Vague 显著更高 | §4.2 | 'by a slight margin on LIBERO-Plus' |
| 14 | Table 3 十行数值（Gen-243 成功 / 其中全程 π0.5 完成 / 无编排器 RoboLab-120 / VoLo Full 三列） | Table 3 | 表体逐格一致 |
| 15 | 共享起点再比 61.7 vs 46.5；可行资产池变体去掉 DROID 帧 20.6 vs 30.3；PAT 对结果 / 优势条件化变体在 Gen-243 与仿真三基准合计显著更高；编排器下采集对"无编排器采集 + 子目标标签"在 Gen-243 与 Gen-729 显著更高 | §4.3 | 原文同 |
| 16 | 恢复：卡住 / 抓错 / 目的地外释放回合里 PAT 30.1% vs π0.5 单独 20.6%；从这些状态出发 17.1% vs 冻结 14.0%；先抓子目标点名物体 76.8% vs 72.7% | §4.4、Sec. A / C | 原文同 |
| 17 | Table 4：Gen-729 冻结 59.1 / 52.4 → PAT 67.1 / 61.6；四分之一采集任务 62.6 vs 51.9；多目标任务 31.9 vs 27.5；RoboLab-120 每任务 10 次 26.3 → 32.9 | Table 4、§4.3 | 原文同 |
| 18 | 编排器迁移：LADDER SimplerEnv-Long 23.1 vs 零样本 Qwen 8.7；中位应答 6.08 s vs 7.25 s（49 vs 61 token） | Table 2、§4.4、Sec. D | 原文同 |

## 自绘与示意

- §1 失败回合去向条：77% 按原文，23% 为余量推算；"其中一半"括线按原文比例画在 77% 段的前半。
- §2 自举配方流程图为示意（按 §3.1–3.2 与 Eq. 1 的文字重绘），未见图体。
- Table 1 / 3 为照录节选（Table 1 取同协议自测行的 Overall / Default / RoboLab-Long / Average / All 列；Robolab-Vague 两列入注）。"份额"一段为我们的读法，数值取自两表。
- 页头四枚大数：77%（§1）、12.4 → 33.9（Table 1）、+8.0–13.1（摘要，Gen-729 / Gen-243）、46.5 < 51.9（Table 3）。

## 展示缩窄与核对小注

- 编排器的"域内"按 Table 1 表注（左侧四个基准含 Robolab-Vague）；画报节选去掉该列，故写"前三列（RoboLab 仿真器）"。
- "编排器下采集只在生成任务上显著"：RoboLab-120 上"无编排器采集 + 子目标标签" 32.8 / 35.3 对 PAT 31.9 / 33.3 并不占优，论文未声称该列显著，画报如实写出。
- VoLo / Atomic-WAM 行为论文所引已发表数字，是否同协议未说明；VoLo 用专有规划器 Claude Opus 4.6。
- 收录：A 类仿真执行器自举（Isaac Sim / MuJoCo / SAPIEN），无真机。未运行代码、未复现。
