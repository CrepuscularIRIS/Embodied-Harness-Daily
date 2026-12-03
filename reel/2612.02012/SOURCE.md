# SOURCE — 2612.02012 RoboEscape：卡死不是没预算，是走过了回不去的门（poster 027-3）

- 论文：RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents（arXiv 2612.02012v1，2026-12-01）
- 全文：research/fulltext/2612.02012.txt（html 节选缓存，35,913 字符：摘要、§1、§3.1–3.4、§4、§5.1–5.5 含 Table 1 / 2 / 3 表体、§6 与 Limitations；§2 相关工作、§7–§11（生成消融图、逐关结果、Pro 轨迹、清单）、Fig. 1–9 图体不在缓存）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-26.jsonl（main/harness_effect_evaluation；F0 / F2；judgment；q4 fits；P3 / confirmed / to_l3；supersedes inc-l1-22#2612.02012）。
- 核对：glm-5.4[1m]（2026-12-03）逐段重读缓存全文，L2 的两条 facts、q3_loss、subcard_checks 与原文一致，无实质错误；Table 2 五行、Table 3 十一行 × 八列、§5.1–5.3 的全部计数逐格核对。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 100 个物理准入关卡 × 五层；11 模型 560 次计分尝试、每模型每关一次；Basic 最佳 12/20=60%（Sol / Astra / Gemini 4 Neon），多房间最佳 Sol 15/80=18.8% [11.7, 28.7]、Astra 13/80=16.2% [9.7, 25.8]；Hard 5% / Pro 5%，Astra 两层 0 | Abstract、§4、§5.1、Table 3 | 'The evaluation in Section 4 assigns one scored attempt per model and level'；'A two-sided exact McNemar test finds no statistically significant difference … (p=0.791)' |
| 2 | 终点按优先级分类：escape → symbolic stranding（对可达符号状态穷举搜索确认无逃生计划）→ 剩余最短计划需地板物体 → 预算耗尽 / 模型终止；Astra 31/67、Sol 18/65 失败为搁浅；地板物按丢失计后 47 / 43；排除搁浅与地板物后预算耗尽 Sol 14 / Astra 2（排除前 34 / 2）；地板搁浅计 0 进度后 E–P 均值进度 38→25、27→23 | §5.3 'Terminal Outcomes' | 'Astra is symbolically stranded in 31/67 failures and Sol in 18/65. Treating floor objects as lost raises these counts to 47 and 43' |
| 3 | 进度 P=max{0,1−d_T/d_0}，d_0 参考计划长、d_T 终止符号状态的最短剩余计划；逃生 = 全底座到室外 + 按确认按钮 + 过渡合法 + 底座倾角 ≤20°；由模拟器记录 | §4 'Escape Success'、'Progress Score' | 'A failed attempt with a valid remaining plan … P = max{0, 1 − d_T/d_0}' |
| 4 | 调用预算 B=60+20m+100a，按 25 次成功的 GPT-6.2 Sol 试点校准（每次参考步最多 64.7 次）；Codex / Antigravity / Claude Code 同一提示与工具，Claude Code 200K 自动压缩；最多 30 次续接 | §4 'Robot Call Budget'、'Model and Harness Settings' | 'We calibrated this allowance on 25 successful GPT-6.2 Sol pilot attempts across the calibration ladder' |
| 5 | 原子 61 个（55 个有物理模板、21 个机关族）；BFS 最短计划；反向构造的开门物放置规则：无此规则 91 / 98 / 99.5 / 99.7% 草稿无解，加规则后 1 / 14 / 26 / 84%；trap 门由参考计划 + 30 次随机游走采样、穷举确认 | §3.1–3.2 | 'A door is classified as a trap if at least one sampled crossing leads to a state with no valid escape plan, as confirmed by exhaustive search over reachable symbolic states' |
| 6 | 容量检查去掉 36 / 66 / 88 / 96 个，审查去 16；98 个进 Isaac Sim，73 个逃出、63 个达标；10 个通过执行未过准入（7 抓取间隙 >2 mm、3 第二次未逃）；原始抽取 108 / 132 / 236 / 1,139；准入 39 / 15 / 7 / 2；物理准入 15–39 min / 关；生成 ≤10 s | §3.3 'Pipeline Yield' | 'Of the 98 drafts that reached Isaac Sim, the reference controller escaped in 73, and 63 also met the admission criteria' |
| 7 | 物理准入：完成逃生、最大穿透 <5 mm、抓取 / 静止接触视觉间隙 ≤2 mm、腕相机在实体外、可见面有碰撞体；GPT-6.2 Astra 做文本回放审查；49 项符号桥检查 + 17 项刚体部件检查；过渡 / 压板规则对代理与参考控制器相同 | §3.3 'Layout and Review'、'Physical Admission'、'Transition Checks' | 'Section 10 lists 49 passing checks on the symbolic bridge layer and 17 passing rigid-body part checks in Isaac Sim' |
| 8 | Table 2：Basic 1 房 0 诱饵 计划 3–5 / Easy 3 房 2 诱饵 10–18 / Medium 4 房 3 诱饵 分裂 单向 13–20 / Hard 4 房 4 诱饵 trap 16–18 / Pro 6–12 房 6 诱饵 trap 21–30，各 20 关；最长依赖链 6.3→9.4，≥2 前置原子 0.4→2.4；Pro 均值 13.2 机关 / 4.8 分裂 / 6.0 诱饵 / 4.3 单向门；层间因素同增、层内无一致关联 | Table 2、§3.2、§4 'Difficulty Tiers'、§5.1 'Level Features' | 'measured level features correlate negatively with progress across tiers, but increase together. Within tiers, no feature has a consistent association' |
| 9 | 示例关：起点房两个键盘，转盘与激光板给出第一码的两段，第二房的活页夹与翻板给出第二码，须回起点房输入再过单向门；门禁卡解锁第四房与室外门；色标连键盘与线索；键盘错 5 次永久锁定 | §3.1 'Example Level'、§3.2 'Reasoning Controls' | 'A keypad jams permanently after five incorrect codes and displays LOCKED in red' |
| 10 | 代理：六工具（observe / base / arm / gripper / wait / finish）+ 沙盒 shell；无真值位姿与预设抓取；接触穿透 >2 mm 中断运动并报告 | §4 'Motor Interface' | 'Agents control a mobile manipulator through six robot control tools and a sandboxed shell, without access to ground-truth object poses or predefined grasping routines' |
| 11 | Table 3 十一行：Sol 60 / 35 / 30 / 5 / 5 → E–P 19 (38)，1,086 调用 / 158K；Astra 60 / 45 / 20 / 0 / 0 → 16 (27)，288 / 41K；DeepSeek 全 0 (4)，1,100 / 2,225K；LongCat 全 0 (1)，123 / 76K；Opus Basic 15 (34) / Easy 0 (22)，341 / 117K；Neon 60 (66) 241 / 163K；Argon 30 (41) 114 / 356K；Hydrogen 25 (39) 142 / 63K；Kimi 5 (12) 379 / 46K；MiniMax 0 (5) 376 / 1,040K；Qwen3.8-27B 0 (2) 374 / 806K | Table 3 | 表体逐格一致 |
| 12 | Sol 15 = 7 Easy / 6 Medium / 1 Hard / 1 Pro；Astra 13 = 9 / 4 / 0 / 0；两者同逃 7、只 Sol 8、只 Astra 6；DeepSeek / LongCat 0/80（Wilson 上界 4.6%）；Opus 20 次 Easy 全以 finish 结束、中位 858 次调用 | §5.1 'Escape Rates'、§5.3 'Claude Opus 5.5 Failures' | 'It ended all 20 attempts with a finish call, after a median of 858 robot calls' |
| 13 | Astra 60% 逃生在 156 次调用内（Sol 359、Neon 344），输出 13K vs 37K / 163K；多房间成功回合中位 271（Sol 577）次；失败回合 Sol 中位 1,201 次 / 599 分钟 / 24% 进度、Astra 311 / 147 / 12%；DeepSeek 2.2M token / 4%；20 固定关成本 Sol $28 / Astra $46 / DeepSeek $3.7（$1.8 低峰）/ LongCat $4.4；缓存读 83% / 98%；Sol 65 失败中 44 用 ≥90% 预算、Astra 67 中 5；层内秩相关 −0.49～0.48 | §5.1 'Robot Calls and Output Tokens'、'Attempt Length' | 'Within-tier rank correlations between robot calls and progress among failures range from -0.49 to 0.48, so longer attempts do not consistently achieve more progress' |
| 14 | 机关完成率（前提已满足的实例，四模型 320 次）：键盘 199/221、视差线索 46/48、放槽 31/87、抽屉 6/16、钥匙 / 卡 61/134、转盘 38/75、曲柄 5/20、天平线索 2/12；Sol / Astra 占 221 键盘实例中 205 个 | §5.2 | 'Keypads and parallax clues are completed in 199/221 and 46/48 eligible instances … 5/20 for cranks, and 2/12 for scale clues' |
| 15 | Basic 八个失败中无符号搁浅，地板物按丢失计后各 3 个；Sol / Astra 完成计划机关 63% / 65%、线索 71% / 86%；Opus 线索覆盖 Basic 14% / Easy 42% vs Sol 71 / 88、Astra 86 / 88；Opus 自述 37 个失败：12 没找到的码 / 工具、11 地板上的物体、10 找到但抓 / 按 / 转不动、4 出门后按钮未触发 | §5.2 'Basic Tier'、§5.3 'Claude Opus 5.5 Failures' | 'In its final reply Opus attributes 12 of its 37 Basic and Easy failures to a code or tool it never found, 11 to a needed object on the floor, 10 to a mechanism it located but could not grip … and 4 to an exit button that did not register' |
| 16 | 物理事件（可重叠）：掉落地板 Sol 53/80、Astra 49/80、DeepSeek 8/80、LongCat 1/80；卡底座 DeepSeek 17、LongCat 20、GPT 两家 0；计划外操作机关 Sol 37 / Astra 20；绕门各 ≤4 | §5.3 'Physical Incidents' | 'Sol and Astra leave objects on the floor in 53/80 and 49/80 attempts, against 8/80 and 1/80 for DeepSeek and LongCat' |
| 17 | 压缩：E–P 全部 Sol / Astra / DeepSeek 回合触发，LongCat 64/80，Opus Easy 20/20；中位 Sol 30.5 / Astra 7.0 / DeepSeek 20.5；成功逃生也 16 / 6；Sol Pro 中位 52.5、最高 135；Sol / Astra 在 75 / 80 与 36 / 80 回合保存 Python 脚本（每文件 18.3 / 7.1 次运行）、不写文字笔记，DeepSeek 6,364 脚本 / 78 回合（0.7 次）、LongCat / DeepSeek 在 37 / 30 回合写笔记；长程检索 Sol 51%（1,411/2,769）、Astra 62%（843/1,353）vs DeepSeek 6% / LongCat 10% / Opus 7%；压缩后查询 68% / 72% 取最近一次压缩之前的观测；压缩后三步 shell 调用 ×1.49 / ×1.70 | §5.4 | 'Long-range retrieval accounts for 51% of Sol's observation queries (1,411/2,769) and 62% of Astra's (843/1,353)' |
| 18 | 11 模型各绑一个 harness（Codex / Claude Code / Antigravity）与推理档，"scores describe each model under its specific combination of harness and reasoning effort"；DeepSeek 前 15 次多房间用 medium | §4 'Model and Harness Settings'、§6 | 'Results use one scored attempt per model and level with model-specific harnesses, so they reflect model-and-harness performance without estimating variability' |
| 19 | Limitations：单臂移动机器人纯仿真；代理机关在物理触发后显示预设值；每房 6 个墙面锚点；参考控制器成功 ≠ 人能遥操作解出 | §6 'Limitations' | 'Reference-controller success establishes solvability in simulation without testing human teleoperation' |

## 自绘与示意

- §1 管线图与漏斗为示意（按 §3.2–3.3 的数字重绘；四盒布局与箭头不是原论文 Fig. 2）。
- §2 平面图为示意：按 §3.1 四房间示例关重绘并简化为三格（第三 / 四房合并），房间尺寸、物品位置、门的坐标均非原图；机器人圆点、单向门箭头、按钮为符号。
- §4 终点分类条只画正文给出的计数（逃生 / 符号搁浅 / 其余），"需地板物"与"模型终止"的细目在 Fig. 6 不在缓存正文，画报明示未分列；机关完成率条按原比例；§4b 自述归因四段按 12 / 11 / 10 / 4 等比，物理事件两条按 53 / 49 等比。

## 展示缩窄与核对小注

- 头条"卡死不是没预算"对应 §5.3：强模型失败里符号搁浅占 18/65 与 31/67（地板物按丢失计 43 / 47），而预算耗尽只占 14 / 2（排除搁浅与地板物后）；对 DeepSeek / LongCat 不成立（70 / 78 次以模型终止结束、搁浅 1 / 0），画报正文写明"它们根本没走进去"。
- "再多的调用也救不回"是对符号搁浅定义（无可达逃生计划）的直译，不是对预算的实验结论。
- 每模型每关一次、Wilson 区间宽、模型 × harness 未交叉、层间因素同增、预算校准与关卡审查的开发重叠——均在边界栏写明；K803 "Complete systems compared" 按 L2 记 fails。
- 收录：B 类评测（环境 + 符号验证协议），在环 RUA、纯仿真。未运行代码、未复现。
