# SOURCE.md — 2612.16912 CodeScaff（poster 036-2）

- 论文：CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies（arXiv 2612.16912v1，2026-12-10）。
- 来源文件：research/fulltext/2612.16912.txt（节选缓存，30,437 字节，2026-12-11 09:14；无 .full.txt）。缓存含摘要、§I、§III（III-A 至 III-C，III-C 在 actor 更新处截断）、§IV（IV-A 至 IV-F）、§V；缺 §II、§III-C 末段（Q-filter 模仿损失）、§III-D（学生架构与纠正细节）、Fig. 1–9 与附录——Fig. 9 真机逐任务成功率不在缓存。
- 初筛记录：inc-l1-29 → inc-l2-40 #2612.16912（P3 / confirmed / to_l3，q3=capability，q4=fits；族 F4、F1）。收录口径：lead 已裁定在范围内（coding agent 只在仿真里写并修订脚手架程序；监督链起点是 coding agent 写出的程序，属“用 harness 或教师轨迹训练小型学生”条目）。本席原文核对：L2 的数字与判断与缓存一致，无 correction。
- 执行模型：glm-5.4[1m]（无图像输入）；制图日期 2026-12-12。前席上下文耗尽中断，只留下成品与生成脚本、没有 SOURCE.md 与 QA.md；本席接手逐项核对并补完。未运行论文代码，未联系作者。
- 口径说明：
  - 台阶第 1 级与第 2、3 级不是同一种对照：第 1 级是 Tool Hook 一个任务、同一训练预算下“从零 RL 对 CodeScaff”；第 2 级是十个任务的“原程序对教师”；第 3 级是十个任务的“只模仿 BC 对加纠正 DAgger”。三级都在物理随机化下。
  - Table 2 的格是“任务成功率 / 接触违例率（%）”，成功率分名义与随机化两列，不混写；步数是到 80% 训练成功的仿真步数，“>”表示训练预算内没到阈值。
  - Table 4 里的原程序（GaP）拿到仿真器的精确物体位姿；名义均值 53.6 → 97.8 只写在图题里。
  - Table 6 的表体是随机化口径；名义口径只给均值（63.9 → 86.9）。
  - 真机只有文字结论（每任务每方法 30 次），逐任务数值在未缓存的 Fig. 9，海报不写真机成功率。
  - 按 L2 的结论口径：名义计划程序足以当脚手架、RL 学会恢复、学生态纠正补上 BC 缺口；不写成“critic 选择性模仿带来收益”。
- 示意说明：§01 的“脚手架立面图”（程序侧三步、任务楼、重启状态黄块、逆—前课程箭头、Q-filter 与学生两卡）是按原文描述重绘的示意，不是论文原图（Fig. 2 不在缓存）。

## 数字表（逐项对原文；摘句为 research/fulltext/2612.16912.txt 中的原句，空白已归一）

| # | 海报上的数字 / 断言 | 原文位置 | 原文依据（摘句） |
|---|---|---|---|
| B1 | agent 写的操作程序靠精确物体位姿，抓取打滑或物体意外移动就难以恢复 | 摘要 | “Coding agents can write programs for robotic manipulation, but these programs often rely on precise object poses and struggle to recover when a grasp slips or an object moves unexpectedly.” |
| B7 | 它们也很难预见执行中的各种情况、写出对应的调整代码 | §I | “While coding agents can generate the sequence of actions needed to complete a task, they often struggle to anticipate the many situations that can arise during execution and write code that adjusts the actions accordingly.” |
| B8 | 从零做 RL 能学会恢复，但复杂任务要大量交互 | §I | “However, training such policies from scratch for complex manipulation tasks often requires extensive interaction with the environment” |
| B9 | 步数越多探索越难 | §I | “Exploration becomes more difficult as the number of steps grows” |
| B10 | CodeScaff 的观察：agent 很容易写出“执行按计划进行时能成功”的程序 | §I | “We observe that coding agents can generate such trajectories relatively easily in simulation” |
| B11 | 这些成功轨迹拿来当训练 RL 的临时脚手架：训练时引导探索，部署时不再需要 | §I | “as they only need to write programs that succeed when execution proceeds as planned. This observation motivates us to use agent-generated programs as temporary scaffolds for policy learning. They guide exploration during training and are unnecessary at deployment.” |
| B3 | 台阶第 2 级：原程序 → 教师，十任务均值 21.9% → 95.9%（物理随机化） | 摘要 | “Across ten simulated tasks under physical randomization, the learned teachers achieve a mean success rate of 95.9%, compared with 21.9% for the original programs. We deploy the students on a mobile bimanual robot without further training.” |
| B59 | 台阶第 3 级：学生只模仿 → 加教师纠正，60.7% → 84.2%（随机化均值；名义 63.9% → 86.9%） | §IV-E | “Across all ten tasks, teacher corrections raise randomized mean success from 60.7% to 84.2% and nominal mean from 63.9% to 86.9%” |
| B36 | 台阶第 1 级与 Table 2 全表：Tool Hook / Carry 上五种方法的步数与名义、随机化下的成功率 / 接触违例率；从零 RL 两任务 0.0%，CodeScaff 97.9% / 91.6%（随机化） | §IV-B Table 2 | “Tool Hook RL from Scratch > 786M 0.0 / 0.5 0.0 / 43.1 Restart Only 299M 99.4 / 0.2 97.5 / 1.7 Restart + RLPD 359M 96.7 / 2.5 90.4 / 5.6 CodeScaff w/o Q-filter 236M 99.5 / 0.3 97.5 / 1.9 CodeScaff 265M 98.9 / 0.3 97.9 / 1.2 Carry RL from Scratch > 1,966M 0.0 / 2.1 0.0 / 42.2 Restart Only > 1,966M 90.0 / 6.1 78.8 / 11.1 Restart + RLPD > 1,966M 52.1 / 46.3 27.1 / 67.1 CodeScaff w/o Q-filter 1,001M 94.0 / 5.6 89.1 / 9.8 CodeScaff 718M 93.1 / 5.9 91.6 / 6.9” |
| B37 | Carry 训练 15,000 次迭代，其余 6,000 | §IV-B | “We train for 6,000 iterations per task, except for Carry, where we train for 15,000.” |
| B38 | 80% 阈值按“从任务初始状态出发、不用程序引导”的成功率计 | §IV-B | “We measure learning speed by the number of simulation steps until the teacher first reaches 80% success from task initial states without program guidance.” |
| B39 | 同一批 1,024 个留出初始位形；格＝任务成功率（Win）/ 接触违例率（CV），分名义与随机化两档 | §IV-B | “For each task, we use the same 1,024 held-out initial configurations to evaluate all methods under calibrated physical parameters (Nominal) and physical randomization (Randomized). We report task success (Win) and contact violation (CV) rates.” |
| B40 | Restart + RLPD 的奖励算法与 CodeScaff 不同（原表注） | §IV-B Table 2 表注 | “Restart + RLPD uses a different reward calculation from CodeScaff.” |
| B41 | 从零 RL：两个任务在预算内都没到 80% 训练成功率，留出测试 0.0% | §IV-B | “Training from scratch yields no successful test trials on either task” |
| B85 | 只重启不够：Carry 上重启后仍要自己摸索每一段的动作 | §IV-B | “On Carry, restarting from intermediate demonstration states allows the teacher to explore different stages of the task, but it must still discover the actions needed to complete each stage.” |
| B30 | Q-filter 的作用：教师发现回报更高的替代动作后停止模仿程序动作 | §IV-B | “The Q-filter allows the teacher to stop imitating these actions once it discovers alternatives with higher expected returns.” |
| B42 | 原文“有 Q-filter，教师学得更快、物理随机化下接触违例更少”（“学得更快”按步数对 Tool Hook 不成立，见边界栏） | §IV-B | “With the Q-filter, the teacher learns faster and makes fewer contact violations under physical randomization.” |
| B44 | Table 3：FastTD3 无脚手架两任务都 0.0%；加脚手架后 Tool Hook 68.4%、Ring Hang 96.8%（随机化） | §IV-B Table 3 | “Tool Hook FlashSAC No > 786M 0.0 / 0.5 0.0 / 43.1 FlashSAC Yes 265M 98.9 / 0.3 97.9 / 1.2 FastTD3 No > 786M 0.0 / 0.0 0.0 / 41.5 FastTD3 Yes 611M 91.1 / 1.2 68.4 / 7.1 Ring Hang FlashSAC No > 786M 0.0 / 0.2 0.0 / 28.2 FlashSAC Yes 168M 99.6 / 0.1 98.6 / 1.0 FastTD3 No > 786M 0.0 / 0.0 0.0 / 23.3 FastTD3 Yes 351M 98.2 / 0.3 96.8 / 0.8” |
| B34 | Table 1：Tool Hook 单条示范 >786M 步仍 0.0%；175 条 265M 步到 97.9% | §IV-A Table 1 | “Ring Hang 459M 94.7 85 168M 98.6 Tool Hook > 786M 0.0 175 265M 97.9” |
| B35 | Table 1 口径：每变体 6,000 次迭代，同一批 1,024 个初始位形 | §IV-A | “We train each variant for 6,000 iterations per task, measure steps to 80% success as in Sec. IV-B , and test each teacher under physical randomization on the same 1,024 initial configurations per task.” |
| B15 | coding agent 可读特权信息：精确 6-DoF 物体位姿 | §III-B | “The agent can access privileged information, such as precise 6-DoF object poses.” |
| B16 | 采用 Graph-as-Policy（GaP）分解任务 | §III-B | “In this work, we adopt Graph-as-Policy (GaP)” |
| B84 | agent 在仿真里执行程序并按结果修订 | §III-B | “The agent executes the program in simulation and revises it based on the results.” |
| B18 | 按网格采样初始位形 | §III-B | “To cover a wide range of feasible initial states, we divide the space of initial object poses into grid cells.” |
| B19 | 优先补空白与远离已成功的格（式 1：同格内尚无成功轨迹，或到最近成功起点的距离超过阈值） | §III-B | “We prioritize initial states that satisfy either condition: n_{\mathcal{T}}(s)=0\lor d_{\mathcal{T}}(s)>\tau” |
| B17 | 程序只需“按计划走能成” | §III-B | “Since we use successful executions of the program to guide RL, the agent only needs to specify how to complete the task when execution proceeds as planned.” |
| B20 | 中间状态 → 重启状态，训练可以从任务的不同阶段开始 | §III-B | “We collect intermediate states s_{t} from successful trajectories \xi\in\mathcal{T} to form a set of restart states R , allowing training to begin at different stages of the task.” |
| B86 | 引导动作：保留同一轨迹里后面的 H 步动作 | §III-B | “To guide exploration from each restart state, we retain the next H actions from the same trajectory” |
| B24 | 逆—前课程：先练最后几步，再逐步增加要独立完成的步数 | §III-C | “Since the teacher receives a positive reward only upon task completion, we first train it to complete the final steps of a task and gradually increase the number of steps it must complete independently.” |
| B25 | 无引导成功率上来后逐步前移，最后从初始状态出发 | §III-C | “As the teacher’s success rate without program guidance improves, we gradually decrease t until the teacher starts from the initial state” |
| B21 | 例：物体已在手里，先执行脚本化的抬起动作，再由策略练搬运 | §III-B | “For example, training can start with an object already grasped. The robot can then execute the scripted lifting actions before the policy takes over to learn how to transport the object.” |
| B27 | 重启时复位机器人与物体状态、保持接触；物理参数可变，同一动作结果不同 | §III-C | “When restarting from a demonstration, we restore the robot and object states and preserve object dimensions to maintain existing contacts. Physical parameters such as mass and friction may vary during training, so the same actions can produce different outcomes.” |
| B26 | 引导动作：以概率 p 先执行程序的前 h 步（h 在 1 到 H 均匀采），再由教师接管 | §III-C | “To accelerate learning, we use program guidance with probability p on eligible reverse rollouts. We execute the first h actions of G(s_{t}) in Eq. ( 2 ), where h is sampled uniformly from the integers 1 to H . The teacher then takes over to complete the task.” |
| B90 | 教师用 FlashSAC（actor–critic）训练 | §III-C | “We therefore use FlashSAC [ 11 ] , an actor–critic algorithm, to train the teacher using transitions from the replay buffer” |
| B22 | 鼓励教师把头相机对准任务相关物体 | §III-C | “We also encourage the teacher to point the head camera toward task-relevant objects so that the student can use their positions in the images to imitate the teacher.” |
| B23 | 禁区接触即零奖励结束 | §III-C | “If forbidden contact occurs, we immediately end the episode with zero reward, even if the task is completed at the same step.” |
| B2 | Q-filter：只有 critic 预测程序动作的回报高于教师自己的动作时才模仿；教师从成功执行的中间状态起步；学生在自己访问的状态上接受教师的示范与纠正 | 摘要 | “We present CodeScaff, a framework that uses agent-written programs as temporary scaffolds for reinforcement learning. A teacher starts from intermediate states of successful program executions. It imitates a program action only when the critic predicts a higher return than for the teacher's own action. We then train a visuomotor student on teacher demonstrations and corrective actions at states the student visits.” |
| B28 | 程序与教师动作的真实转移都进回放缓冲，不论成败 | §III-C | “We therefore store the actual state transitions resulting from both program and teacher actions in a replay buffer, regardless of whether the episode succeeds or fails.” |
| B43 | Ring Hang、Pin Extract、Carry 上训练批次里程序动作的份额随训练下降（Fig. 6a） | §IV-B | “On Ring Hang, Pin Extract, and Carry, the share of program actions in training batches falls as training progresses, while the teachers achieve high success rates without guidance by the end of training.” |
| B12 | 教师用仿真器给的物体位姿；学生只看机载 RGB 与机器人状态；学生部署到真机 | §III | “The teacher policy learns to perform the task using object poses provided by the simulator. The student policy learns to imitate the teacher using only onboard RGB images and robot state. We deploy the student policy on the real robot.” |
| B56 | 先在教师示范上做 30,000 次更新的 BC，再做 1–5 轮 DAgger | §IV-E | “We first train each student on teacher demonstrations for 30,000 updates using behavior cloning (BC). We then run one to five rounds of DAgger, depending on the task” |
| B57 | 每轮学生跑 3,072 回合（Carry 2,048），教师在学生轨迹上纠正，并入数据后从原 BC 权重重训 | §IV-E | “In each round, the current student runs 3,072 simulation episodes (2,048 for Carry), and the teacher provides corrective actions along the student’s trajectories. We add these corrections to the accumulated training data and train a new student from the original BC weights.” |
| B61 | 真机：BC 与 DAgger 学生各每任务 30 次、初始位姿匹配 | §IV-F | “We deploy the BC and DAgger students trained in simulation on the real robot. For each task, we run 30 trials per method from matched initial poses. We use the same success criteria as in simulation and report success rates.” |
| B62 | 带纠正的学生在六个任务上都高于只模仿的学生（Fig. 9 逐任务数值不在缓存） | §IV-F | “On all six tasks, students trained with teacher corrections in simulation achieved higher success rates on the real robot than students trained with BC alone (Fig. 9 ).” |
| B13 | 教师读得到仿真器位姿；为帮助模仿，奖励教师把任务相关物体留在视野里 | §I | “The RL policy can use an object’s position even when the robot cannot see it, which makes its actions harder to imitate. To aid imitation, we reward the RL policy for keeping task-relevant objects in view.” |
| B67 | 位姿每步都给的教师，物体离开视野也能照着做；学生在图像里看不到，难以模仿 | §IV-D | “A teacher with continuous access to object poses can act on the target’s position even after it leaves the cameras’ fields of view. The student cannot see the target’s current position in the images, which makes the teacher’s actions harder to imitate.” |
| B45 | Table 4 口径：为排除位姿估计误差，给 GaP 仿真器的精确物体位姿 | §IV-C | “To rule out object pose estimation errors, we provide GaP with exact object poses from the simulator.” |
| B46 | Table 4 全表：十任务 × 名义 / 随机化的 GaP 对教师（均值名义 53.6 → 97.8，随机化 21.9 → 95.9） | §IV-C Table 4 | “Knob Turn 73.4 / 5.8 100.0 / 0.0 60.4 / 6.8 100.0 / 0.0 Pin Extract 67.5 / 10.1 98.7 / 0.3 44.4 / 19.6 97.6 / 1.3 Tool Hook 70.6 / 27.8 98.9 / 0.3 22.9 / 34.8 97.9 / 1.2 Insert 51.1 / 11.7 100.0 / 0.0 8.2 / 47.4 98.2 / 1.1 Carry 33.9 / 65.3 93.1 / 5.9 31.3 / 66.4 91.6 / 6.9 Microwave 33.5 / 23.4 99.7 / 0.0 14.8 / 24.7 98.1 / 1.6 Crate Flip 40.6 / 4.2 100.0 / 0.0 6.1 / 24.6 99.8 / 0.1 Ring Hang 39.0 / 0.5 99.6 / 0.1 9.9 / 6.2 98.6 / 1.0 Stow 86.2 / 0.9 100.0 / 0.0 12.1 / 6.2 99.4 / 0.5 Drawer 40.0 / 2.2 87.9 / 4.3 9.1 / 26.7 77.5 / 16.0 Mean 53.6 / 15.2 97.8 / 1.1 21.9 / 26.3 95.9 / 3.0” |
| B47 | 即使 GaP 拿到精确位姿，教师在每个任务上都更高，随机化下均值掉得更少 | §IV-C | “Even though GaP receives exact object poses, the teachers achieve higher success rates on every task, and their average success rate drops less under physical randomization” |
| B48 | 原程序在 coding agent 没预料到的偏离上会卡住；教师通过与仿真器交互学会恢复 | §IV-C | “The original programs can struggle when execution deviates from the plan in ways the coding agent did not anticipate. By interacting with the simulator, the teachers learn how to recover from such deviations, which helps explain their higher success rates.” |
| B54 | Table 6 全表：教师 / 只模仿 BC / 加纠正 DAgger（随机化 / 名义）、Δ 与 DAgger 轮数 | §IV-E Table 6 | “Pin Extract 97.6 76.6 / 75.0 92.2 / 93.8 +15.6 / +18.8 2 Ring Hang 98.6 55.5 / 65.6 85.2 / 85.9 +29.7 / +20.3 2 Tool Hook 97.9 33.6 / 15.6 65.6 / 71.9 +32.0 / +56.3 2 Insert 98.2 73.4 / 84.4 80.5 / 93.8 +7.1 / +9.4 1 Crate Flip 99.8 89.8 / 85.9 99.2 / 100.0 +9.4 / +14.1 1 Knob Turn 100.0 77.3 / 84.4 93.0 / 92.2 +15.7 / +7.8 1 Carry 91.6 24.2 / 15.6 81.2 / 79.7 +57.0 / +64.1 5 Drawer 77.5 24.2 / 29.7 50.0 / 54.7 +25.8 / +25.0 2 Microwave 98.1 76.6 / 96.9 95.3 / 96.9 +18.7 / 0.0 1 Stow 99.4 75.8 / 85.9 100.0 / 100.0 +24.2 / +14.1 2 Mean 95.9 60.7 / 63.9 84.2 / 86.9 +23.5 / +23.0” |
| B58 | Matched BC：只用教师自身轨迹、至少同等动作标签数与同样更新次数；每任务 128 个随机化 + 64 个名义试验 | §IV-E | “On Ring Hang and Tool Hook, we test whether additional data alone explain the gains from DAgger by training a separate student for each task using only demonstrations from the teacher’s own trajectories ( Matched BC ). For each task, we use at least as many action labels and the same number of training updates as DAgger. We evaluate all students for a given task on the same 128 randomized and 64 nominal trials.” |
| B55 | Matched BC 数值：Ring Hang 57.0 / 65.6，Tool Hook 49.2 / 39.1，对 DAgger 85.2 / 85.9、65.6 / 71.9 | §IV-E | “Task BC Matched BC DAgger Ring Hang 55.5 / 65.6 57.0 / 65.6 85.2 / 85.9 Tool Hook 33.6 / 15.6 49.2 / 39.1 65.6 / 71.9” |
| B49 | Table 5：学生成功率 5.5 / 7.0 → 33.6 / 76.6 | §IV-D Table 5 | “Update poses every step, no gaze reward 5.5 7.0 Update poses when visible, with gaze reward 33.6 76.6” |
| B50 | 两种教师设置：每步给位姿、无 gaze 奖励；只在物体可见时更新位姿、加 gaze 奖励 | §IV-D | “The first teacher receives exact object poses at every step, even when objects are hidden, and receives no reward for keeping them in view. The second teacher updates its pose estimates only when objects are visible and receives a reward for keeping them in view.” |
| B51 | 同一批 128 个留出试验、物理随机化 | §IV-D | “We measure both students’ success rates on the same 128 held-out trials per task under physical randomization.” |
| B52 | 教师训练时考虑相机可见性，提高了两个任务上的学生成功率 | §IV-D | “Accounting for camera visibility during teacher training improves student success on both tasks” |
| B4 | 真机六任务：拔销、挂环、插销、翻箱、双手搬杆入槽、用钩取方块；教师纠正在六任务上都高于只做 BC | 摘要 | “The robot extracts a pin, hangs a ring, inserts a peg, and flips a crate. It also carries a bar with both hands to fit it into a slot and uses a hook to pull a cube from a rack. Teacher corrections improve real-world success over behavior cloning alone on all six tasks.” |
| B66 | 教师在十任务上都超过程序；学生零样本迁到真机移动双臂机器人 | §I | “Our teachers outperform the programs on all ten tasks. The students transfer zero-shot to a real mobile bimanual robot.” |

## 本席接手订正（成品文字按原文改正；数字逐格复核未动）

前席成品（09:24 渲染）的数字与 Table 1–6 逐格一致；通读导出文本回查原文时改正 7 处表述与 1 处版面，程序化实检首检后再改 1 处配色，均已回填生成脚本并重渲染：

1. Table 2 表注“步数不计引导、从任务初始状态起算”→“80% 阈值按‘从任务初始状态出发、不用程序引导’的成功率计”。原文是“直到教师首次在不用程序引导、从任务初始状态出发的回合里达到 80% 成功的仿真步数”，阈值按无引导回合计，步数本身没有“不计引导”的说法。
2. “成功率相同（97.5% 对 97.9%）”→“成功率相近”（读法卡与边界栏两处）；97.5 与 97.9 不相等。
3. “每变体只训练一次，没有种子方差”→“原文未报重复训练与种子方差”；原文没有写训练次数，只是没有报告方差。
4. “训练批次里程序动作的份额随训练下降”补上原文限定的三个任务（Ring Hang、Pin Extract、Carry），图内与读法栏两处。
5. 导语“这些成功轨迹不必当示范”→“拿来当训练 RL 的临时脚手架：训练时引导探索，部署时不再需要”；原文没有“不必当示范”的说法，用的是“引导探索、部署时不需要”。
6. 页脚节号“§1”→“§I”（原文用罗马数字）。
7. §01 的 A2 框第二行“按网格采样初始位形，优先补空白与远离已成功的格”右端与框线重合（实测间隙 0 css px）→改为“网格采样初始位形，优先补空白与远离已成功的格”，现间隙 10 css px；意思不变（式 1 的两个条件）。
8. 配色（实检项，不改文字）：§01 的 A1–A3 三个框的第三行由浅灰蓝 #66707a 改为正文色——在橙底 #f9e2d0 上实测对比度 4.04，低于阈值 4.5，改后 8.43。

## 核对小注（不改记录）

- L2 的 biggest_gap 写“Tool Hook 上 w/o Q-filter 更快且成功率相同”，原表为 97.5% 对 97.9%——应是“相近”。海报与 SOURCE 均按“相近”写；差 0.4 个百分点，不改变“Q-filter 的增益只在 Carry 上看得见”这判断，不记 correction。
