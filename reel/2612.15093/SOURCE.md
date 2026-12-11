# SOURCE.md — 2612.15093 RoboLive（poster 035-2）

- 论文：RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding（arXiv 2612.15093v1，2026-12-09）。
- 来源文件：research/fulltext/2612.15093.txt（节选缓存，21,259 字节，2026-12-10 08:44；无 .full.txt）。缓存含摘要（重复两次）、§1、§3.1–3.3、§4.1–4.7、§5，以及 Table 2、Table 3、Table 6 的表体；缺 §2、Table 1、Table 4、Table 5 的表体与全部图。
- 执行模型：glm-5.4[1m]（无图像输入）；制图日期 2026-12-11；未运行论文代码，未联系作者。
- 口径说明：Table 2＝LIBERO-PRO 15 个套件 300 回合，仿真器 20 Hz 按墙钟、从不为模型暂停，每格三次运行均值；“预算内成功”＝目标状态在预算结束前首次成立；T_succ＝成功时间中位数，Idle＝每次成功的平均空闲秒。真机 Table 6＝每任务 5 次，墙钟秒按成功回合平均。

## 数字表（逐项对原文）

| # | 海报上的数字 / 断言 | 原文位置 | 原文依据（摘句） |
|---|---|---|---|
| 1 | 每次成功让机械臂空转 47–345 s；50 s 内无系统解出 LIBERO-PRO | §1 | “leave the arm idle for 47 to 345 s per success, and none solves a LIBERO-PRO task within 50 s” |
| 2 | 探针以 4–5 Hz 刷新；20 Hz 控制器把机器人导向最新目标；三环异步 | §1 | “The probe updates targets at 4 to 5 Hz.” “a 20 Hz controller that drives the robot toward the latest available target. The three loops run asynchronously” |
| 3 | 比四个 agentic 基线快 6–30 倍；每个时间预算下成功率最高 | §1、§4.2 | “RoboLive succeeds 6 to 30 times faster than four agentic baselines and achieves the highest success rate at every evaluated time budget.” |
| 4 | 动作块 grasp, place, push, shut, turn, close；至多 5 个块、一行 JSON、至多 80 tokens；约束解码 | §3.1 | “a set of essential motion blocks … including grasp, place, push, shut, turn, close … reply with at most five blocks in one line of JSON … Constrained decoding keeps every reply executable, and a reply has at most 80 tokens.” |
| 5 | 只在计划用完或某块检查失败时再问，并附一句哪里出错；最后一块快结束时发下一请求 | §3.1 | “The VLM is asked again only when a plan runs out or a block fails its check, in which case a short note says what went wrong. When the last block is about to end, the next request is sent” |
| 6 | 目标 p＝gθ(A(o, q(a,x)))：一次 prefill、不解码、不调外部模型 | §3.2 | “p=gθ(A(o,q(a,x))) … No tokens are decoded and no external model is called.” |
| 7 | 查询例子 “Move the gripper to the black bowl”；措辞随动作块变 | §3.2 | “an action description that ends on the action target’s name, such as ‘Move the gripper to the black bowl’. The wording follows the block. Places read ‘Put it into the plate’, and grasps with a reference read ‘Next to the plate is a black bowl’.” |
| 8 | 取最后 8 个提示位置在图像 token 上的注意力，12 个全注意力层的每个头 | §3.2 | “returns the attention of the last 8 prompt positions over the image tokens, from every head in the 12 full-attention layers” |
| 9 | 腕部视图占至少 35% 注意力时取腕部视图，否则场景视图；深度抬成 3-D 点 | §3.2 | “The pixel comes from the wrist view when that view holds at least 35% of the attention … and from the scene view otherwise. Depth lifts it to a 3-D point.” |
| 10 | 探针 0.22M 参数；1×1 卷积把 2,304 张图混成 64 通道；两个残差 3×3 卷积；16×16 格每格 logit 与偏移；运行时取最高格的格心加偏移 | §3.2 | “The probe is a convolutional network with 0.22M parameters … Its 1×1 convolution mixes the 2,304 maps of one view into 64 channels … two residual 3×3 convolutions give each cell of a 16×16 grid a logit ℓc and an offset δc from the cell centre. … At run time, the target pixel is the centre of the highest-scoring cell plus its offset.” |
| 11 | 训练目标像素由仿真器状态投影：抓取取物体中心、抽屉取把手杆、放置取目标区域 | §3.2 | “a target pixel p* projected from the simulator’s state, at the object’s centre for grasps, the handle bar for drawers, and the goal region, such as a basket’s interior, for places” |
| 12 | 256 格交叉熵（标签平滑 0.05）＋偏移 SmoothL1（λ=2）；reset seed 0、1 训练、未见 seed 评测 | §3.2 | “a cross-entropy over the 256 cells with label smoothing of 0.05, plus the offset error at the labelled cell, with λ=2. … We train on the reset seeds of 0 and 1 of LIBERO scenes, and evaluate on the unseen reset seeds and tasks suites.” |
| 13 | AdamW lr 5×10⁻⁴、batch 64、12 epochs、起步于 13.8k 次读数的探针 | §3.2 | “Training uses AdamW at a learning rate of 5×10⁻⁴ on a one-cycle schedule, batches of 64, and 12 epochs, starting from a probe fitted on 13.8k of these reads.”（海报未写超参，SOURCE 备查） |
| 14 | 机械臂每 50 ms 要一条指令；组合按事件、接地背靠背、控制 20 Hz；每 tick 把参考点移向最新目标并伺服工具；动作块是预先编好的控制器 | §3.3 | “the arm needs a command every 50 ms … Composition runs at events, grounding runs back to back, and the controller runs at 20 Hz. At every tick, the controller moves a reference point toward the latest target and servoes the tool to it … The blocks are programmed controllers” |
| 15 | “每 0.2–0.25 s 一个新目标” | 本席换算 | 由 4–5 Hz 换算（1/5–1/4 s），海报上写作“＝4–5 Hz” |
| 16 | 四个基线及其配置：CaPtain（4B policy, SAM 3, Molmo2）；AgenticRoboRL（9B planner, π0.5, SAM 3）；OpenRUA（Qwen3.8-Flash-Next / Gemini 4 Hydrogen，agent-written code）；MotorMind（Qwen3.8-Flash-Next，boxes, depth） | §4.1、Table 2 | “We compare against four representative baselines …” 与 Table 2 的 Models / Target from 两列 |
| 17 | 所有基线同样施加 20 Hz 控制节拍；空闲 tick＝末端移动 <1 mm 且夹爪指令不变 | §4.1 | “To ensure a fair comparison, we apply 20 Hz control pacing to every baseline. We define a control tick as idle when the end-effector moves less than 1 mm and the gripper command remains unchanged.” |
| 18 | Table 2 协议：300 回合、15 套件、20 Hz 按墙钟、从不暂停、三次运行均值、预算内成功的定义 | Table 2 题注 | “Success rate over 300 episodes of 15 suites, with the simulator running at 20 Hz against the wall clock and never paused for the model. Success within a budget means the goal first holds before the budget ends. Each cell is the mean of three runs.” |
| 19 | 预算内成功率全表（10/20/50/100/200/300/500 s） | Table 2 | OpenRUA (Qwen) 0.0×7；OpenRUA (Gemini) 0.0,0.0,0.0,0.0,0.3,10.3,59.0；MotorMind 0.0,0.0,0.0,0.7,35.7,49.3,58.0；AgenticRoboRL 0.0,0.0,0.0,5.3,25.7,40.3,52.3；CaPtain 0.0,0.0,0.0,46.3,75.7,76.0,78.0；RoboLive 11.1,69.0,80.2,82.3,83.0,83.6,84.1 |
| 20 | T_succ 与 Idle：RoboLive 11.7 / 5.5；基线 68.7–356.5 / 47.3–345.0 | Table 2；§4.2 | T_succ：–,356.5,181.1,202.6,68.7,11.7；Idle：–,345.0,207.3,206.0,47.3,5.5；“Its median time to success is 11.7 s, compared to 68.7 to 356.5 s for the baselines.” |
| 21 | 20 s 内 69.0%、50 s 内 80.2%，基线一回合未解 | §4.2 | “Within tight budgets of 20 s and 50 s, RoboLive solves 69.0% and 80.2% of episodes, respectively, whereas no baseline solves a single episode.” |
| 22 | 同一 VLM 的 MotorMind 中位 181.1 s；同一 Qwen3.8-Flash-Next 的 OpenRUA 一回合未解；每次成功约 1.4k tokens；500 s 内 84.1% 高于最强基线 CaPtain | §4.2 | “MotorMind, which uses the same frozen VLM to decode bounding boxes, requires a median of 181.1 s, while OpenRUA with the same Qwen3.8-Flash-Next backbone fails to solve any episode. Even under a generous 500 s budget, RoboLive achieves the highest overall success rate at 84.1% … decoding roughly 1.4k tokens per success.” |
| 23 | 运动物体：20 个任务，转盘或单程传送带；0.5×/1×/1.5×（1× 为 1.5–3.8 cm/s）或静止；运动回合 32.3%；CaPtain 静止回合 30.0%；agentic 基线运动回合 0；DynamicVLA 0% | §4.3 | “we evaluate on 20 moving-object tasks … Targets move at 0.5×, 1×, and 1.5× nominal speed (1.5 to 3.8 cm/s at 1×) or remain stationary. RoboLive achieves an average success rate of 32.3% on moving episodes. In contrast, while CaPtain solves 30.0% of the stationary episodes, no agentic baseline solves a single moving episode. DynamicVLA … also scores 0% on this benchmark.” |
| 24 | 100 s 内：60 个基础回合 86.1%、240 个扰动回合 81.4%，CaPtain 55.0% / 44.2%；Spatial 86.0% 对 32.0% | §4.5、Table 3 | “At a 100 s budget, RoboLive solves 86.1% of the 60 base episodes and 81.4% of the 240 perturbed episodes, against 55.0% and 44.2% for CaPtain … with the largest gain on the Spatial suites, 86.0% against 32.0%.” Table 3 题注：“Base has 60 episodes, the four perturbations 60 each, and Pert. pools the 240 perturbed episodes.” |
| 25 | 接地误差：原始注意力峰 92 mm；按标签选头 49 mm；学得的图权重 51 mm；线性探针 34 mm；Latent2Target 探针中位 18.7 mm（2,880 次留出读数），89.0% 在 4 cm 内；比解码框快 17 倍 | §4.4 | “Heads selected with labels as in (Kang et al., 2025) give 49 mm error, and raw attention peaks (Zhang et al., 2025) give 92 mm. Learned map weights reach 51 mm and a linear probe 34 mm. Across all 2,880 held-out reads, the probe has a median error of 18.7 mm, with 89.0% of predictions within 4 cm.” “17× faster than decoding bounding boxes” |
| 26 | 消融：接地封顶 1 Hz；去跟踪器 15.3%；换 VLM 辅助 SAM 3 为 11.4%；LIBERO-PRO 500 s 84.1% → 19.3%（单次运行）；SAM 3 对多数关系短语出不了掩码 | §4.4 | “Capping the grounding rate at 1 Hz reduces moving-object success below that of any full-system run, removing the tracker lowers it to 15.3%, and replacing the probe with VLM-assisted SAM 3 drops it to 11.4%. On LIBERO-PRO, the same swap lowers success at 500 s from 84.1% to 19.3% in a single run.” “VLM-assisted SAM 3 fails to produce a mask for most relational phrases” |
| 27 | RoboLab：八个连接词任务（and / or / then）；6 / 8（75.0%）；π0.5 43.8%、π0-FAST 27.5%、π0 12.5%、GR00T N1.6 10.0%、PaliGemma 3.8%；均为 DROID 微调、RoboLab 报告；成功判据用 RoboLab 自己的 | §4.6 | “RoboLive succeeds on 6 of the 8 tasks (75.0%), above π0.5 (43.8%), π0-FAST (27.5%), π0 (12.5%), GR00T N1.6 (10.0%), and PaliGemma (3.8%), all fine-tuned on DROID data and reported by RoboLab.” “success is RoboLab’s own success predicate, which our harness never reads.” |
| 28 | 真机 xArm6：五任务各 5 次共 25 次；零样本、无真机微调；24 / 25；每任务 13.4–38.2 s；比最快基线快 2.7–8.0 倍 | §4.7 | “we deploy the simulation-trained probe zero-shot on a physical xArm6 robot without any real-robot fine-tuning. We evaluate five tasks (five trials each, 25 trials in total) … RoboLive succeeds in 24 of 25 trials and completes each task in 13.4 to 38.2 s, 2.7× to 8.0× faster than the fastest baseline.” |
| 29 | MotorMind 25 / 25、每任务 101.0–348.0 s；ASPIRE 13 / 25、推的任务全败；CaP-X 1300 s 内无一任务成功 | §4.7；Table 6 题注 | “MotorMind succeeds in all 25 trials but requires 101.0 to 348.0 s per task. ASPIRE succeeds in 13 of 25 trials, failing every pushing trial, and CaP-X fails to complete any task within 1300 s.” “CaP-X (Fu et al., 2026) did not succeed on any task within 1300 s and is not listed.” |
| 30 | Table 6 逐格（成功数；墙钟秒） | Table 6 | Cube to bowl：MotorMind 5/5 337.3，ASPIRE 4/5 101.4，RoboLive 5/5 37.3；Battery into box：5/5 298.4，4/5 115.4，4/5 38.2；Pushing：5/5 101.0，0/5 –，5/5 15.2；Stacking：5/5 348.0，4/5 165.6，5/5 28.3；Rotation 180°：5/5 177.6，1/5 106.6，5/5 13.4。合计行 25/25、13/25、24/25 为本席相加 |
| 31 | cube-to-bowl 含中途挪走方块的人为扰动 | §4.7 | “the cube-to-bowl task includes a human disturbance in which the cube is relocated mid-trial” |

## 标注为示意或重绘的元素（非原文图）

- 显影盘（左上深色盘）：两幅视图、16×16 注意力热格、格心与偏移、目标像素、3-D 点均为示意；热格强度由一条确定性高斯函数生成，不是论文的注意力图。原文 Fig. 2、Fig. 3 不在缓存内。
- 三速时间带：三条线的节拍（事件 / 每 44 px 一刻 / 每 11 px 一刻）只表示相对快慢，不对应真实时间比例。
- 接地误差条：按 §4.4 文字重绘；50 mm 以下为线性探针与探针，92 mm 的原始注意力峰条长按同一比例。
- Table 2 热表、Table 6 表：按原文数字重排；底色分级（0、≤25、≤50、≤75、>75）为本席画法。

## 未采用或需谨慎的口径

- “tracker（跟踪器）”在缓存正文只出现一次、未定义；Table 5 表体不在缓存内，封顶 1 Hz 一项无数值。
- 四个对照读数（92 / 49 / 51 / 34 mm）原文未逐一注明是否为中位数；只有探针的 18.7 mm 明写为 median。
- “换模型须重训”是本席据“探针在 LIBERO 读数上训练、只报一个骨干”作出的判断，海报边界栏已标“本席判断”。
- 深度来源：缓存正文只写 “Depth lifts it to a 3-D point”。
- “快 6–30 倍”原文在 §1，海报未直接使用（只用中位成功时间与 2.7–8.0 倍的真机口径）。
