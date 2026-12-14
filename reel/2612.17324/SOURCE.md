# SOURCE.md — 2612.17324 PhysHow（poster 038-1）

- 论文：PhysHow: Grounding Procedural Knowledge into Physical Experience（arXiv 2612.17324v1，2026-12-10）。标题照缓存首行，未缩写。
- 来源文件：research/fulltext/2612.17324.txt（节选缓存，24,691 字节，mtime 2026-12-11 09:15；无 .full.txt）。缓存含摘要、§1、§3.1–3.3、§4.1–4.5、§5；**缺 §2、§4.2 的 Figure 5、Table 2 以外的结果图体、附录与 Limitations**（全文无 Limitation / Appendix / ablation / variance 字样）。
- 初筛记录：inc-l1-29 → inc-l2-40 #2612.17324 → **inc-l2-40-rev1-17324 #2612.17324**（C-037-1 修订；P3 / confirmed / to_l3，q3=capability，q4=fits；族 F2、F1；卡 external_verification_control + code_policy_trial_revision + harness_self_optimization + harness_memory_skill_reuse）。本席原文核对：rev1 记录的数字与判断与缓存一致，无新 correction。核对小注（不改记录）：§4.2 评测集写 Claude Fable 5.1 [Med]，§4.5 真机写 Fable 5.2，原文两处型号不一致，画报照抄不合并。
- 执行模型：glm-5.4[1m]（无图像输入）；制图日期 2026-12-14；未运行论文代码，未联系作者，未联网。
- 版式：fail-to-pass 验收泳道图（冷灰蓝页底 #cfd9dc＋白纸 #fbfbf8＋青 #0f6e78 顶条＋题头三块数字条＋§01 场景剖面示意与 agent 写下的六样东西、§02 两条验收泳道、§03 同骨干对比条＋Table 1 全表＋下游初步证据、页底深色「验收须知」三条边界）。与 035（DaP 胶片条 / CaP-Safe 警示黄领结图 / RoboLive）、036（OpenSauce 对开页 / CodeScaff 立面图 / PyRUA-Coder 批注页边本）、033-3（打字机工票）版式均不同；本席自绘全部示意图。

## 口径说明（读数字之前）

- **表头与列义（§4.1 Metrics）**：Pass＝名义完成、初始稳定、接触穿透、物理驱动运动四项的物理通过；Reject＝谓词是否拒判「已核实的无效结果」；Solve＝被评方法自己的专家策略是否解出扰动起点；Asset / Scene＝GPT-6 Astra [High] 换序判定的物体 / 场景真实感。后两列是模型判定，不判任务有效性。
- **「同骨干」**＝Claude Code（Opus 5.5 [High]）与 PhysHow（Opus 5.5 [High]），前者是无验证回路的 vanilla harness（§4.1 Setup）。对照隔离的是「有无整个验证回路」（锁物理接口＋仿真反馈＋多场景验证三件事打包），原文没有逐项消融。
- **分母**：Pass / Reject 的 91.7 / 75.0 / 58.3 / 25.0 / 83.3 与 12 篇指南的 k/12 吻合（11 / 9 / 7 / 3 / 10）；90.9 / 100.0 与 22 任务的 k/22 吻合（20 / 22）。**Solve 列的 30.0 / 31.7 / 91.7（12 指南）与 42.7 / 91.8（22 任务）不是 k/12、k/22，而与「任务数 × 5 个采样场景」（60、110）的 k/N 吻合（18 / 19 / 55；47 / 101）——这是本席推算，原文未写分母，画报边界栏已注明。Asset / Scene 两列的算法原文未写。
- **「over 90% physical validity」「500 verified」**：按 C-037-1 修订后的口径读作**通过自动验收**；90%+ 只在 34 个环境（12 指南＋22 GenSim2 任务）上测，500 个环境只经自动验收（§3.3）。
- **下游数字**都是初步证据：经验迁移 12 个未见任务 × 3 场景、无方差；真机每条件 5 次；π0.5 微调只在 4 个多阶段家庭环境上评（200 个未见场景＝4 × 50）。
- 图注：§01 场景剖面、§02 泳道格、§03 条形图都是本席按原文描述自绘的**示意**，不是原文图（原文 Figure 2–7 不在缓存）。泳道格里的「未达成 ✓ / 达成 ✓」写的是检查要求，不是某次运行的读数。

## 数字表（成品上出现的每个数字与断言 → 原文定位；原句在缓存逐条检索，40 / 40 命中）

| # | 成品上的数字 / 断言 | 原文位置 | 原句摘录（缓存原文） |
|---|---|---|---|
| A1 | 二十多万条在线指南只写「冲洗试管」 | 摘要 | Over 200,000 online guides tell a person to "rinse the test tube," |
| A2 | over 90% physical validity；500 个环境 | 摘要 | PhysHow achieves over 90% physical validity and produces PhysHow-Studio, a collection of 500 environments. |
| A3 | 目标不动不达成、专家在每个采样场景达成、无人工检视 | 摘要 | The goal must stay unmet when the robot stays still, and a closed-loop expert must reach it in every sampled scene, so environments are verified without human inspection. |
| A4 | 前沿策略至多 28.9% | 摘要 | Frontier agentic policies achieve at most 28.9% success on the evaluation set |
| A5 | 两模型未见任务 25.0% → 37.5%；π0.5 0% → 14.5% | 摘要 | Practice in PhysHow-Studio raises average success across two models on unseen tasks from 25.0% to 37.5%, while expert demonstrations improve a … policy from 0% to 14.5% |
| A6 | 插管两模型各 5/5，人工引导 3/5，时长减半以上 | 摘要 | on tube insertion, two agentic models each succeed in all five trials, compared with three of five for a human-guided baseline, while more than halving mean trial duration |
| M1 | 检查与被检查物由同一 agent 编写 | §3.1 | here the synthesis agent writes both the physical world ( O,S,Φ ) and its checks ( G,C ) |
| M2 | s_T 满足的谓词数＝子目标进度 | §3.1 式 1 | Satisfied predicates in G(s_{T}) measure subgoal progress |
| M3 | 环境有效 ⇔ 每个采样场景从无碰撞静态平衡出发且 J(s0,0)=0 ∧ J(s0,σ)=1 | §3.1 式 2 | An environment is valid if every sampled scene … starts in collision-free static equilibrium and satisfies J(s_{0},0)=0 and J(s_{0},σ)=1 |
| M4 | harness 锁死求解器、控制器、评测器 | §3.2 | PhysHow locks the MuJoCo solver, robot controller, and evaluator behind a read-only state interface |
| M5 | 状态变化只能来自物理接触与动力学 | §3.2 | Every state change must therefore arise from physical contact and dynamics. |
| M6 | 诊断＝运动与接触轨迹、谓词读数与测量值、失败帧视图 | §3.2 | the harness returns grounded diagnostics from the rollout: motion and contact traces locating joint saturation or lost contact, predicate readings reporting failed conditions with their measured physical values, and failure-frame views rendered at initialization or stall. |
| M7–M8 | 名义场景通过后再独立采 5 个场景，全过才接受 | §3.2 | After the nominal scene passes, the harness tests five scenes sampled independently from … Accepting an environment only when all five scenes pass |
| M9 | 500 个环境、八个日常领域 | §3.3 | a suite of 500 manipulation environments across eight everyday domains |
| M10–M11 | 特权访问（规则与专家读真值状态）vs 受限访问（指令、RGB、本体感知） | §3.1 | Under privileged access , environment rules and a closed-loop expert policy … Under restricted access , an evaluated agentic or vla ( vla ) policy |
| E1 | 12 篇指南；PhysHow 与 Claude Code 同为 Opus 5.5 [High]，Codex 为 6.1-Sol；vanilla harness 无验证回路 | §4.1 Setup | On 12 written how-to guides, we compare PhysHow ( Claude Opus 5.5 [High]) with vanilla harnesses—Claude Code ( Claude Opus 5.5 [High]) and Codex ( GPT-6.1 Sol [High])—prompted to build runnable Franka Panda environments without our verification harness |
| E2 | 三轴审计的构成（Pass 四分量 / Reject / Solve / Asset、Scene 为 GPT-6 Astra 换序判定） | §4.1 Metrics | Physics ( Pass ) checks nominal completion, initial stability, contact penetration, and physically driven motion; Task validity tests whether predicates reject verified invalid outcomes ( Reject ) and whether expert policies solve perturbed starts ( Solve ); Visual fidelity uses order-swapped GPT-6 Astra [High] judgments |
| E3 | Table 1 上半：Claude Code 58.3 / 75.0 / 30.0 / 22.9 / 29.2；Codex 25.0 / 83.3 / 31.7 / 29.2 / 35.4；PhysHow 91.7 / 91.7 / 91.7 / 97.9 / 85.4 | §4.1 Table 1 | Claude Code Opus 5.5 58.3 75.0 30.0 22.9 29.2 Codex 6.1-Sol 25.0 83.3 31.7 29.2 35.4 PhysHow Opus 5.5 91.7 91.7 91.7 97.9 85.4 |
| E4 | Table 1 下半：GenSim2 0.0 / 0.0 / 42.7 / 4.5 / 34.1；PhysHow 90.9 / 100.0 / 91.8 / 95.5 / 65.9 | §4.1 Table 1 | GenSim2 kPAM 0.0 0.0 42.7 4.5 34.1 PhysHow 6.1-Sol 90.9 100.0 91.8 95.5 65.9 |
| E5 | 物理通过 58.3% → 91.7%，多场景可解 30.0% → 91.7%（翻三倍） | §4.1 Results | adding closed-loop verification raises Opus 5.5 from 58.3% to 91.7% physics pass and triples multi-scene solvability from 30.0% to 91.7% |
| E6 | 22 个 GenSim2 长时程任务；Franka 装在固定桌面以对齐形体；PhysHow 用 6.1-Sol | §4.1 Setup | across all 22 of its long-horizon tasks (PartNet-Mobility/YCB assets with kPAM planning), mounting the Franka arm on a stationary tabletop so PhysHow (6.1-Sol [High]) matches GenSim2's embodiment |
| D1 | 六个前沿模型 × 30 环境 × 3 场景（每模型 90 回合） | §4.2 Setup | we evaluate six frontier multimodal models as agentic policies across 30 PhysHow-Studio environments with three randomized scenes each ( 90 episodes per model) |
| D2 | 全任务成功率 12.2%–28.9%，子目标进度 32.4%–48.8% | §4.2 Results | subgoal progress ( 32.4% – 48.8% ) substantially exceeds full-task success ( 12.2% – 28.9% |
| D3 | 成功回合比 σ 慢 2.8–4.7 倍 | §4.2 Results | successful runs still take 2.8 – 4.7× the duration of σ |
| D4–D5 | 两模型各在 12 个环境练习；在 12 个未见任务上评 | §4.3 Setup | each practice independently on 12 diverse environments … We then evaluate each model on 12 unseen tasks with and without its library. |
| D6 | 6-Astra 33.3 → 41.7，4-Hydrogen 16.7 → 33.3 | §4.3 Results | Adding learned experience raises unseen-task success from 33.3% to 41.7% for 6-Astra and doubles it from 16.7% to 33.3% for 4-Hydrogen |
| D7 | （Table 3：进度 48.1 → 61.9、29.7 → 59.0；成品未列，备查） | §4.3 Table 3 | 6-Astra 33.3 41.7 48.1 61.9 4-Hydrogen 16.7 33.3 29.7 59.0 |
| D8 | 2,000 条 σ 轨迹（每任务 500）、四个多阶段家庭环境 | §4.4 Setup | We collect 2,000 trajectories ( 500 per task) across four multi-stage household environments |
| D10–D11 | 200 个未见场景（每任务 50）上 0.0% → 14.5% | §4.4 Results | Pretrained … scores 0.0% zero-shot … Across 200 unseen scenes ( 50 per task), fine-tuning on automatically generated σ rollouts lifts the single π0.5 policy to 14.5% mean success |
| D12 | 真机每条件 5 次；四条件（零样本 6-Astra、人工引导 6-Astra、带库 6-Astra、带库 Fable 5.2） | §4.5 | Across five trials per condition, we compare zero-shot 6-Astra, 6-Astra guided live by an operator, and both 6-Astra and Fable 5.2 equipped with the experience library distilled by 6-Astra in PhysHow. |
| D13 | 人工引导插管 3/5，从未放对滑块 | §4.5 | guided 6-Astra inserts the tube in three of five trials and never places the slide correctly |
| D14 | 带库两模型插管 5/5，快 2.0× / 2.9×，滑块每次都抓住，零样本从未抓住 | §4.5 | both agentic policies insert the tube in all five trials, 2.0 × (6-Astra) and 2.9 × (Fable 5.2) faster than under guidance, and grasp the slide in every trial, whereas zero-shot 6-Astra never succeeds at grasping |
| D15 | 插管 100% / 60% / 0%；滑块抓取 100%；完整安装各 20% | §1 | both experience-equipped policies achieve 100% tube-insertion success, compared with 60% for human-guided 6-Astra and 0% for zero-shot 6-Astra. Both policies also achieve 100% slide-grasping success, although full slide mounting remains challenging at 20% success each. |
| D16 | 评测集模型名 Fable 5.1（与 §4.5 的 Fable 5.2 不一致） | §4.2 Setup | Claude Fable 5.1 [Med] |
| C1–C2 | 无人工检视的三处自述 | §1；§5 | without per-environment human inspection；without human inspection（摘要见 A3） |

- 检索核对：缓存里「audit」只出现 1 次（§4.1 Metrics），annotat 0、ablation 0、variance 0、Limitation 0、Appendix 0；manual 1 次是引言的 maintenance manuals，与人工检视无关。

## 边界与展示缩窄（画报「验收须知」三条的来源）

1. **验收检查由同一 agent 编写**：§3.1「the synthesis agent writes both the physical world (O,S,Φ) and its checks (G,C)」，专家 σ 也由同一 agent 编写；§4.1 的 Pass 名义完成 / Reject / Solve 三项是把被评方法自己写的谓词与专家再跑一遍；Pass 的另三个分量（初始稳定、接触穿透、物理驱动运动）是仿真器层面测量，实现者未说明、无分量拆分；三项机制无逐项消融（缓存无 ablation）。
2. **审计无人工检视**：Asset / Scene 是 GPT-6 Astra 换序判定；Φ 对真实物理的忠实度无任何检查；摘要 / §1 / §5 三处自述 without (per-environment) human inspection。
3. **能力主张＝通过自动验收的环境合成**：「over 90% physical validity」「500 verified」读作通过自动验收；90%+ 只在 34 个环境上测；检查是不是成功的可靠代理是 K201 未排除的失败模式（rev1 记 partial）。
4. 下游：经验迁移 12 任务 × 3 场景无方差；真机每条件 5 次；完整滑块安装各 20%；Solve 分母为本席推算。

- L2 rev1 的升判 / 降判触发条件（附录或 v2 给出 Pass 三分量的固定脚本与拆分、人工抽检 → 恢复「物理有效」读法；分量拆分显示通过主要来自名义完成 → q4 降 partial / park）本期无新原文可核，不改动记录。
