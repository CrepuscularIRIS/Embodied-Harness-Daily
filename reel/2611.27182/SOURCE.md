# SOURCE — 2611.27182 Tripwire（TRIP）：让 agent 给每次调用写一条绊线，人一进来先停住、再叫醒 agent（poster 034-2）

- 论文：Tripwire: Robot Agents that Program Their Own Interrupts under Human Disturbance；arXiv 2611.27182v4；v1 发布 2026-11-20，v4 更新 2026-12-07。
- 全文：本地缓存 research/fulltext/2611.27182.txt（html 节选，33,489 字节，mtime 2026-12-09 08:44；含摘要、§1 截断、§3.1–3.4 含 Algorithm 1、§4.1–4.5 含 Table 1–4、§5、§6、§7.1 含 Table 5 截断、§8 含 Table 6；缺 §2 与附录）。run/materials/2611.27182-l1.txt 只有摘要与引言节选。无 .full.txt。
- L2 记录：run/batches/inc-l2-35.jsonl（mtime 2026-12-09 09:33）；卡 external_verification_control（主）+ planner_composes_code_and_policies + observe_act_interface；族 F2/F1；q1 measured_own、q2 open_failure、q3 capability、q4 fits；P3 / confirmed / to_l3。
- 核对：执行模型 glm-5.4[1m]，2026-12-10；逐段重读缓存全文，L2 的两条 facts、q3_loss 与 subcard_checks 逐项对原文一致，未发现实质错误（本期无 correction）。L2 的五条“L3 需保留”原文都有落点，画报把其中三条（放弃率、agent 骨干、额外感知算力）放进了正文与页底。
- 类型：A 类（作者在自建的 RoboHD 仿真基准上报告的结果；回合制基线与 TRIP 共用 agent、相机、工具与提示）；另有真机小样本（2 任务 × 10 布局 × 3 条件，每格 1 次）。

## 数字表（制图前逐项定位；核对口令 = 在缓存全文中检索原文字符串，命中数 ≥ 1）

| # | 画报上的数字 | 原文位置 | 原文值与关键语 |
|---|---|---|---|
| 1 | XR 安全 61.3% → 81.3%，成功 31.0% → 38.7% | 摘要；Table 1；§4.4 Table 2 | 'raising safety from 61.3% to 81.3%, without sacrificing task success (38.7% vs. 31.0%)'；回合制 31.0 / TRIP 38.7 |
| 2 | 0.24 s 一次绊线检查；中位 0.22 s；4.3 s 一次 agent 回合 | §1；§4.5 Latency | 'a tripwire check takes 0.24 s on average (median 0.22 s)'；'not an agent turn (4.3 s)' |
| 3 | 时间带：策略调用时长 1–16 s、只在成功时提前停；20 Hz；每秒约 4 张图 | §4.2；§4.1；§4.5 | 策略调用时长由 agent 在 1–16 s 内选；20 Hz 控制；'about 4 images per second' |
| 4 | 168 个场景；每类 42 个 | §3.4；Table 1 | 42 个 RoboCasa365 任务 × 4 类干扰 = 168 |
| 5 | XR 结局：成功 35 / 52 / 65，接触 86 / 66 / 32，其余 47 / 50 / 71 | Table 1（成功率 20.8 / 31.0 / 38.7）；§8（'86 … 66 … 32'） | 成功数为 Table 1 成功率 × 168 的换算（35 / 52 / 65）；其余 = 168 − 成功 − 接触。本席换算，原文只给成功率与 XR 的接触回合数 |
| 6 | TRIP 71 回合（42%）既未成功也未接触：64 次 finish（41 stuck、23 failure）、7 次到支出上限；回合制 50 回合（44 次 finish） | §8 | 原文照录 |
| 7 | Table 1 全表（四策略 × 三方法 × 六列） | Table 1 | GR00T 4.8 2.4 0.0 4.8 3.0 / 10.1；7.1 7.1 2.4 7.1 6.0 / 18.5；7.1 4.8 7.1 7.1 6.5 / 16.7。REKI-2B 9.5 11.9 14.3 19.0 13.7 / 37.5；21.4 9.5 11.9 19.0 15.5 / 51.2；31.0 23.8 14.3 21.4 22.6 / 53.6。PatchWAM 16.7 11.9 21.4 23.8 18.5 / 39.9；21.4 16.7 16.7 19.0 18.5 / 53.0；31.0 16.7 26.2 23.8 24.4 / 56.5。XR 33.3 7.1 19.0 23.8 20.8 / 61.9；33.3 23.8 28.6 38.1 31.0 / 73.8；50.0 26.2 40.5 38.1 38.7 / 73.2 |
| 8 | 安全按 XR 的 150 个场景 | §4.3；Table 2 说明 | 'safety (%) is over the 150 scenes of XR'；只计至少一种方法无人时能解的场景 |
| 9 | Table 2：38.7 / 81.3；38.1 / 73.8；33.3 / 61.3；16.1 / 86.0 | §4.4 Table 2 | 'Original TRIP 38.7 81.3；GPT-6 Astra as the agent 38.1 73.8；Fixed Agent-designed 33.3 61.3；Pre-defined 16.1 86.0' |
| 10 | 预定义绊线：人 0.6 m 内停住、离开 0.7 m 外持续 1 s 再叫醒；成功扛住人的比例 39% → 53% | §4.4；§4.3 | 'holding the robot still while the person is within 0.6 m … beyond 0.7 m for 1 s'；'from 39% with GR00T to 53% with XR' |
| 11 | Table 3：每分钟工具调用 19.4 对 30.3；每回合看 10.1 对 28.7；每分钟触发 10.3 次；每秒问 VLM 2.2 次；每回合写 4.2 条绊线（物体状态类 4.8） | §4.4 Table 3 | 原文照录 |
| 12 | Opus 5.5：40 场景成功 13 对 15（p=0.75）、接触 17 对 9（p=0.021）；2.2 条对 4.1 条绊线；3 次接触在回合第一秒内 | §8 Table 6 及正文 | 原文照录；对照都是 TRIP、agent 为 GPT-6.1-sol（Table 6：XR alone 6 / 24、Agentic GPT-6.1-sol 13 / 13、TRIP GPT-6.1-sol 15 / 9、TRIP Opus 5.5 13 / 17），没有 Opus 的回合制基线 |
| 13 | Table 4：Mug 5 0 0 / 6 0 2 / 6 6 5；Towel 7 0 1 / 6 0 3 / 7 7 7 | §4.5 Table 4 | 原文照录（10 个桌面布局上的成功数） |
| 14 | 合计：无人 12/20 · 12/20 · 13/20；有人干扰 1/40 · 5/40 · 25/40 | Table 4 相加 | 本席换算；与原文 'the policy alone and the agentic harness baseline succeed in at most 3 setups, while TRIP succeeds in 5–7' 一致 |
| 15 | xArm 7、两台 D455、两个单任务 π0.5 各 100 条示范、30 Hz、两块 RTX 4090、Qwen3.5-9B | §4.5 Hardware / Policies | 原文照录 |
| 16 | 每次检查 1.4 次 VLM 查询、每次 0.17 s；人都由作者担任 | §4.5 Latency / Setup | 原文照录 |
| 17 | 每次检查最多 2 次 VLM 查询、答案 ≤64 token、4 s 内返回；60 s / 10 s；支出上限 $0.40 | §4.1；§7.1 | 原文照录 |
| 18 | 未提前结束回合的接触 32/97 对 66/118 | 本席换算 | 168 − 71 = 97、168 − 50 = 118；原文未给这一口径 |
| 19 | API 约 $0.2–0.3 一回合；1.5 min 机器人时间约 12 min 墙钟；大规模真人试验没做，作者理由是机器人的意外行为可能伤到受试者 | §5 | 原文照录：'Large-scale real-world tests with human subjects are infeasible because unexpected robot behavior is potentially harmful to the subjects' |

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 绊线是 agent 为每次工具调用写的一段有状态小程序，可查紧凑 VLM，决定继续或交还控制权 | 摘要；§3.1–§3.2 | 'a lightweight, stateful Python program that runs alongside the policy, can query a compact VLM … and decides whether the call continues or control returns to the agent' |
| 2 | 触发时先 StopAndHold，再带原因、记忆与相机图像叫醒 agent；agent 可改写绊线（如改盯“人离开”） | §3.1 | 'harness 先 StopAndHold 再叫醒 agent（不等 agent 推理）；agent 收到原因、tripwire 记忆与当前相机图像后发下一个调用，可保留或改写 tripwire' |
| 3 | 回合制基线只在工具调用之间被调用；策略调用时长 1–16 s、只在成功时提前停；两者只差 agent 何时被调用 | §4.2；§4.3 | 'its agent acts only through tool calls, is invoked again after each one'；'Since the two agentic methods differ only in when the agent is invoked, we attribute the gain over the baseline to the tripwires' |
| 4 | 策略是黑盒、不做微调 | §1 | 'Because the policy remains a black box, TRIP wraps pretrained VLAs and WAMs without fine-tuning.' |
| 5 | 安全里有一部分来自放弃 | §8 | 'TRIP has 71 episodes (42%) that neither succeed nor contact' |
| 6 | 人是仿真头像（动捕片段＋脚本控制器、无碰撞体）；计算时物理暂停 | §3.4；§4.1；§5 | 原文照述 |
| 7 | 接触任何一次即整回合失败 | §3.4 | 'Any contact fails the episode.' |

## 读法与未用项

- 读法（海报“读法”栏）是本席阅读判断，不是作者主张：把“何时叫 agent”从固定节拍改成由 agent 自己写的条件；读安全数字要连着放弃率一起读。
- 本席换算共四处，画报上都已标明：XR 结局条的成功数（成功率 × 168）与“其余”一格；真机合计（Table 4 相加）；未提前结束回合的接触 32/97 对 66/118。
- 未缓存、未用：§2、附录、Table 5 表体（截断）。
- 示意图声明：§1 的两条时间带按原文给出的时长近似等比例绘制，人进入的时刻是示意；§4 的点阵是 Table 4 的重绘。本席未运行论文代码，未复现任何数字。
