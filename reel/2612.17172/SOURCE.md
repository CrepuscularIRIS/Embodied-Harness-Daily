# SOURCE.md — 2612.17172 PyRUA-Coder 1.0（poster 036-3）

- 论文：PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent（arXiv 2612.17172v1，2026-12-10）。
- 来源文件：research/fulltext/2612.17172.txt（节选缓存，28,330 字节，2026-12-11 09:14；无 .full.txt）。缓存含摘要、§1（末段截断）、§2、§3（§3.2 起截断）、§4.1–§4.3、§7（截断）；缺 §3.2–§3.3 训练细节、§4.3 之后各节（含延迟测量）、§5 真机实验、§6、附录与全部图。
- 初筛记录：inc-l1-29 → inc-l2-40 #2612.17172（P3 / confirmed / to_l3，q3=capability，q4=fits；族 F5、F1）。本席原文核对：L2 的数字与判断与缓存一致，无 correction。
- 执行模型：glm-5.4[1m]（无图像输入）；制图日期 2026-12-12。前席上下文耗尽中断时只留下一份渲染过、没做首检的草稿（/tmp 下的生成脚本与预检日志），没有 SOURCE.md 与 QA.md；本席接手逐项核对、订正并补完。未运行论文代码，未联系作者。
- 口径说明：
  - “轮”＝一次模型调用（turn）；“回合”＝一个 episode。题头尺规比的是每轮生成 token（PEAR 每个末端目标前约 3,000，PyRUA-Coder 每轮平均不到 200）；§03 的“少 18–45 倍”是每个回合生成的 token。
  - Table 4 的成功率为 %；循环率只给两个未见基准；差值一行为本席相减（带注释减不带注释）。
  - Table 2 的成功率为 %，Δ＝Full → −Calib 的下降（百分点）；四个模型里 GPT 三家跑 high 推理强度、底座 Qwen3.8-27B 跑 xhigh，不是同一档。
  - 对 PEAR 的比较是完整系统比较：模型、训练数据、感知栈、动作表示都不同（L2 已注明）。
  - Table 5 的 VLA / WAM 数字取自他人论文（Open-HumanWAM，每任务 50 回合），PEAR 与 PyRUA-Coder 按本文协议。
  - 真机只有 §1 与 §7 的陈述，§5 不在缓存：海报只写“≈1 s / 轮、零真机示范”，不写真机成功率。
- 示意说明：§01 的 (a)(b)(c) 三个面板与灰色推理条是按原文 Fig. 2 的描述重绘的示意；(c) 面板的代码，函数名取自 §2.1–§2.2 的 Robot API，参数与注释文字是本席所写，不是论文原码（图内已标）。

## 数字表（逐项对原文；摘句为 research/fulltext/2612.17172.txt 中的原句，空白已归一）

| # | 海报上的数字 / 断言 | 原文位置 | 原文依据（摘句） |
|---|---|---|---|
| C1 | robot-use agent 要兼顾实时执行与开放世界泛化 | 摘要 | “Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization.” |
| C2 | 对显式推理的需求与动作表示绑在一起 | 摘要 | “We observe that the need for explicit reasoning is intrinsically tied to text-based action representation.” |
| C3 | 可执行代码本身就表达空间关系、时序依赖与组合逻辑，思维链大半变得多余 | 摘要 | “While conventional end-effector (EEF) actions encode isolated motions, executable code inherently captures spatial relationships, temporal dependencies, and compositional logic, making much of the explicit chain-of-thought redundant.” |
| C16 | 只写代码的策略换到没见过的机器人上会陷入重复循环 | §1 | “a policy that writes code alone falls into repetition loops on unseen robots” |
| C44 | 只写代码不够：同数据去掉 RCR 训练，域内持平，未见基准上重复失败的代码格、过早宣布成功 | §3.1 | “Code alone is not enough for open-world generalization: trained on the same data without RCR, the policy matches in-domain accuracy but on unseen benchmarks repeats failing cells and declares success too early” |
| C4 | RCR：用行级语义注释替代独立推理，保留可执行代码没表达的任务上下文 | 摘要 | “This motivates Residual Contextual Reasoning (RCR), which replaces standalone reasoning with line-level semantic annotations that preserve task-relevant context beyond what executable code expresses.” |
| C5 | 27B 开源 robot-use agent，只在仿真里经残差上下文蒸馏与 RL 训练 | 摘要 | “we introduce PyRUA-Coder 1.0, an open 27B robot-use agent trained exclusively in simulation through Residual Context Distillation and reinforcement learning.” |
| C21 | Stage 1：在两个仿真器里 GPT-6 Astra 的成功轨迹上做 SFT，学生自己写 RCR、关闭扩展思考 | §1 | “In Stage 1, Residual Context Distillation , we perform supervised fine-tuning (SFT) on balanced successful trajectories from GPT-6 Astra in both simulators, distilling RCR from the teacher’s context into a student that then writes it on its own with extended thinking disabled.” |
| C22 | Stage 2：在线 RL（GRPO + Score Centering），稀疏二值任务成功奖励 | §1 | “In Stage 2, we run online reinforcement learning (RL) with Group Relative Policy Optimization (GRPO) [ 48 ] and Score Centering [ 36 ] under a sparse binary task-success reward that mirrors real-world deployment where no dense simulator oracle exists.” |
| C18 | 一个系统提示、一个 12 函数 Robot API 跨四个仿真套件与一台真机双臂 Franka Research 3 共用，换机器人只换本体卡 | §1 | “It operates in a unified robot-use harness spanning four simulation suites and an unseen physical dual-arm Franka Research 3, sharing one system prompt and one twelve-function Robot API across all platforms while swapping only a short Embodiment Card per robot.” |
| C19 | 下层没有冻结 VLA 或脚本技能，高层抽象只来自程序 | §1 | “The Robot API pairs Cartesian end-effector pose and gripper commands, at the same level as an EEF-as-Action interface, with high-level function calls for perception, and has no frozen VLAs or scripted skills underneath, so the higher-level abstraction comes from the program alone.” |
| C11 | PEAR 这类 EEF-as-Action 代理每个末端目标之前先写约三千 token 的思维链 | §1 | “EEF-as-Action agents such as PEAR [ 54 ] emit one end-effector target per turn, each preceded by a chain of thought of about three thousand tokens, so routine manipulation becomes many slow turns.” |
| C13 | 空间关系＝由感知算出的坐标，时序依赖＝行的顺序，组合逻辑＝分支与循环 | §1 | “Executable code inherently captures these relations: spatial relationships as coordinates computed from perception, temporal dependencies as the order of its lines, and compositional logic as branches and loops over measured results.” |
| C39 | PEAR 在发出每个末端目标之前写约三千 token 的文字推理（题头尺规与 (a) 面板） | §3.1 | “PEAR [ 54 ] writes about three thousand tokens of prose that work out where to move, in what order and how to verify each step, and only then emits that target” |
| C42 | PyRUA-Coder 一轮平均生成不到 200 个 token，EEF-as-Action 一轮要几千 | §3.1 | “A turn of PyRUA-Coder 1.0 takes fewer than 200 generated tokens on average, against several thousand for an EEF-as-Action turn.” |
| C70 | ≈1 s / 轮：未见过的真机双臂 Franka Research 3，单张 48 GB RTX 4090，零真机示范 | §7 | “It also runs directly on an unseen physical dual-arm Franka Research 3 at \sim 1 s per turn, locally on a single 48 GB RTX 4090 GPU, with zero real-robot demonstrations.” |
| C9 | 同一策略在真机上零样本实时运行 | 摘要 | “The same policy operates zero-shot and in real time on an unseen physical dual-arm robot.” |
| C91 | 建立在推理模型上的 Code-as-Action agent 仍先写一段思维链，再写含 N 个动作的动作块 | §3.1 | “still writes a chain of thought before each cell, now followed by N actions in one action chunk” |
| C95 | 思维链想过一遍，代码再写一遍——推理大半被代码重复表达 | §3.1 | “A Code-as-Action agent built on a reasoning model still writes a chain of thought before each cell, now followed by N actions in one action chunk (Figure 2 (b) ), so much of what it thinks is then expressed again by its code.” |
| C90 | 整个格子一次模型调用写成，是一个动作块；推理＝代码加注释 | §3.1 | “The whole cell, written in a single model call, is one action chunk, and the policy’s reasoning becomes the code together with its annotations” |
| C41 | RCR 只保留代码没表达的东西：写在代码里的行级语义注释 | §3.1 | “RCR keeps only what the code leaves out. In place of the chain of thought, the policy writes line-level semantic annotations within its code that preserve the task-relevant context the executable statements do not express” |
| C26 | Robot API 十二个函数：观测、感知、执行与终止（示意代码的函数名出处） | §2.1 | “The Robot API’s twelve functions fall into observation ( robo.task , robo.state , robo.image , robo.show , robo.camera_meta ), perception ( robo.locate , robo.segment , robo.back_project ), and actuation or termination ( robo.move_to , robo.set_gripper , robo.home , finish ).” |
| C27 | 执行调用返回下一行可检验的结果（m.reached、g.holding） | §2.1 | “Actuation calls return results that the next line can test, such as m.reached after a move or g.holding after a grasp.” |
| C76 | 每回合以 finish("success" \| "failure") 显式结束 | §2.1 | “the policy ends each episode explicitly with finish("success" \| "failure")” |
| C28 | 持久 Python 会话：量到的位置、辅助函数跨轮可用——代码同时是动作、推理和记忆 | §2.2 | “Because every cell runs in one persistent Python session and earlier cells stay in the model’s context, variables such as measured positions, along with helper functions and imports, stay available across turns, making code a shared representation for action, reasoning, and memory.” |
| C43 | 代码也当记忆：后面的格子复用前面量到的位置与变量，注释把此前动作的上下文留在眼前 | §3.1 | “Because the cells run in one persistent Python session and remain in the policy’s context, code also serves as memory: later cells reuse earlier measurements and variables, and the annotations keep the context of earlier actions in view.” |
| C80 | 例：一个格子把方块搬到罐口上方、下放、松爪、退回（四个末端目标，一次调用） | §2.2 | “one cell carries a cube over a bin, lowers it, opens the gripper and withdraws, four EEF-as-Action steps in a single call” |
| C79 | RoboDojo 上一些格子用循环让时间过去，等对手下棋 | §2.2 | “largely from loops that repeat a gripper or pose command to let time pass while an opponent plays tic-tac-toe, a demonstrator sorts objects, or a conveyor carries them, all within a single cell” |
| C25 | EEF-as-Action 每次调用恰好执行一条运动指令 | §2.2 Table 1 | “An EEF-as-Action agent executes exactly one in every call.” |
| C23 | Table 1 末行：五个基准平均 0 条 20.4、1 条 49.3、多条 30.3，平均 1.43 | §2.2 Table 1 | “Average 20.4 49.3 30.3 1.43” |
| C29 | 49.3% 的格子只执行一条运动指令 | §2.2 | “Averaged over the five benchmarks, 49.3% of its code cells execute exactly one motion command” |
| C30 | 30.3% 链两条以上；20.4% 只看或验证 | §2.2 | “30.3% chain two or more; and 20.4% only look or verify” |
| C54 | 两版 SFT 检查点同数据、同配方（2,048 条教师轨迹），一版在训练前删掉注释 | §4.2 | “We train two SFT checkpoints with the same recipe on the same 2,048 teacher trajectories: one keeps the RCR annotations, and the other sees the same Python statements with the annotations removed before training, so it learns the code alone” |
| C61 | Table 4 全表：五基准成功率与两个未见基准的循环率 | §4.2 Table 4 | “w/o RCR 76.5% 65.1% 18.9% 42.0% 40.4% 12.7% 35.8% w/ RCR 75.5% 66.1% 19.6% 48.6% 52.5% 0.4% 3.3%” |
| C96 | 循环率＝卡在重复相同代码格的回合比例（两个未见基准） | §4.2 Table 4 表注 | “the fraction of episodes on the two unseen benchmarks that get stuck repeating identical cells” |
| C55 | 域内只差约 1 个点；未见基准上 RCR 加 +6.6（RoboTwin 2.0）与 +12.1（RoboLab-120）个百分点 | §4.2 | “On in-domain benchmarks, removing RCR changes the success rate by about one point. On the two unseen benchmarks, however, RCR adds +6.6 pt on RoboTwin 2.0 and +12.1 pt on RoboLab-120.” |
| C56 | 循环是怎么发生的：一次移动没到位或卡住，策略原样重写同一格直到步数耗尽，或过早宣布成功 | §4.2 | “Without RCR, once a motion misses or stalls on an unfamiliar gripper or geometry, the policy often repeats identical code cells until its step budget runs out, or declares success too early.” |
| C57 | 循环率 35.8% / 12.7% 对 3.3% / 0.4% | §4.2 | “These repetition loops occur in 35.8% of RoboLab-120 episodes and 12.7% of RoboTwin 2.0 episodes, against 3.3% and 0.4% with RCR.” |
| C58 | finish("success") 判对率：RoboLab-120 69.9% 对 54.6%，RoboTwin 2.0 56.1% 对 43.0% | §4.2 | “The model with RCR also claims success less often when the task is not done: 69.9% of its finish("success") calls are correct on RoboLab-120 and 56.1% on RoboTwin 2.0, against 54.6% and 43.0% without it.” |
| C59 | RCR 既当推理也当记忆（读法栏“机制证据”的依据） | §4.2 | “Here RCR serves as memory as well as reasoning: by keeping task-relevant context in view across turns, it helps the policy avoid repeating ineffective cells on grippers and objects it has never seen and adapt its next cell when a motion or a perception result fails.” |
| C60 | 代价与节省：每次回复长 52–85%、每回合生成 token 多 13–66%；调用少 30–51% 与 10–25% | §4.2 | “On the unseen episodes that only the model with RCR solves, it uses 30–51% fewer calls than the plain model spends on them; on episodes both solve it needs 10–25% fewer calls, although its annotations make each reply 52–85% longer, so it generates 13–66% more tokens per episode.” |
| C62 | 底座 → SFT → 多仿真 RL：RoboLab-120 20.0 → 52.5 → 61.2；RoboTwin 2.0 23.3 → 48.6 → 57.1 | §4.3 | “On RoboLab-120, which brings 120 unseen tasks, a new Robotiq 2F-85 gripper, and an angled shoulder viewpoint, success rises from 20.0% for the base model to 52.5% after SFT and 61.2% after multi-simulation RL. On RoboTwin 2.0, where both the SAPIEN 3 simulator and the Aloha-AgileX robot are unseen, success rises from 23.3% to 48.6% after SFT and 57.1% after RL.” |
| C46 | Table 3：RoboTwin 2.0 与 RoboLab-120 在 SFT 与 RL 里都没用过；各基准回合数 200 / 800 / 270 / 245 / 240 | §4 Table 3 | “LIBERO MuJoCo Single-arm Franka Panda 40 In-domain 5 held-out initial states 200 LIBERO-PRO MuJoCo Single-arm Franka Panda 160 In-domain 5 trials 800 RoboDojo Isaac Sim Dual-arm ARX-X5 54 In-domain 5 unseen layouts 270 RoboTwin 2.0 SAPIEN 3 Dual-arm Aloha-AgileX 50 Unseen robot and engine 5 seeds 245 RoboLab-120 Isaac Sim Single-arm Franka Panda, Robotiq 2F-85 120 Unseen benchmark 2 seeds 240” |
| C31 | 逐层拆感知栈：Full → −SAM3 → −Depth → −Calib | §2.3 | “Starting from the full harness ( Full ), we disable open-vocabulary segmentation ( - SAM3 ), then remove metric depth back-projection but keep the camera matrices ( - Depth ), and finally remove camera calibration so that only raw RGB remains ( - Calib ).” |
| C34 | Table 2：Qwen3.8-27B（xhigh）与 GPT-6 Astra（high）两行 | §2.3 Table 2 | “Qwen3.8-27B ( xhigh ) 28.8% 22.5% 12.5% 0.0% - 28.8 8.5% 6.3% 2.2% 0.4% - 8.1 GPT-6 Astra ( high ) 69.3% 66.0% 67.1% 36.9% - 32.4 46.7% 44.1% 38.9% 22.6% - 24.1” |
| C87 | Table 2：GPT-6.1 Sol（high）一行 | §2.3 Table 2 | “GPT-6.1 Sol ( high ) 70.0% 69.9% 65.4% 22.4% - 47.6” |
| C35 | Table 2：GPT-6.2 Astra（high）一行及上一行余下部分 | §2.3 Table 2 | “69.9% 65.4% 22.4% - 47.6 44.1% 37.0% 38.1% 22.6% - 21.5 GPT-6.2 Astra ( high ) 81.8% 85.8% 81.4% 77.6% - 4.2 60.7% 57.8% 52.6% 44.8% - 15.9” |
| C81 | max 强度下 GPT-6 Astra 在 Full 上 LIBERO-PRO 79.1%、RoboDojo 53.0% | §2.3 Table 2 表注 | “at max effort in the full harness, GPT-6 Astra reaches 79.1% on LIBERO-PRO and 53.0% on RoboDojo” |
| C32 | “弱模型需要更强的 harness，强模型用更少的感知层也能应付”（§2.3，本席译文） | §2.3 | “Weaker models need stronger harnesses, while stronger models cope better with fewer perception layers.” |
| C33 | 本文自己的策略：27B 要本地实时跑，分割、米制深度、相机标定全保留 | §2.3 | “PyRUA-Coder 1.0 builds on a compact 27B open model that must run locally in real time, so we keep SAM 3 segmentation, metric depth, and camera calibration, which together provide the spatial grounding it needs.” |
| C92 | 中档模型（GPT-6 Astra、GPT-6.1 Sol）单臂任务上去掉分割和深度还撑得住，去掉相机几何就陡降 | §2.3 | “Second, the mid-frontier models (GPT-6 Astra and GPT-6.1 Sol) cope fairly well without segmentation and depth on single-arm tasks, but fall steeply once camera geometry is removed” |
| C82 | 双臂三维对齐上两者都去掉已丢 6–8 个点 | §2.3 | “on dual-arm 3D alignment they already lose 6–8 points once segmentation and depth are both gone” |
| C93 | 最强的模型：只用未标定的 RGB 在 LIBERO-PRO 仍 77.6%；精确的双臂放置上分割与深度仍有帮助 | §2.3 | “With uncalibrated RGB alone it reaches 77.6% on LIBERO-PRO … segmentation and depth still help on precise bimanual placement” |
| C94 | 九个 VLA / WAM 里四个一个回合都没成功，最佳 VLA 4.0%，最佳 WAM Dream-1 15.0% | §4.3 | “Four of the nine VLAs and WAMs succeed in no episode, the best VLA reaches 4.0%, and the best WAM, Dream-1 [ 12 ] , reaches 15.0%.” |
| C84 | Table 5：PEAR 12.2%、PyRUA-Coder 1.0 57.1%（RoboTwin 2.0 随机化设定） | §4.3 Table 5 | “Robot-use agent 12.2 PyRUA-Coder 1.0 (ours) Robot-use agent 57.1” |
| C83 | Table 5：HumanWAM-Goal 仅机器人数据 11.6%、人加机器人数据 14.2% | §4.3 Table 5 | “HumanWAM-Goal, robot data only [ 35 ] WAM 11.6 HumanWAM-Goal, human and robot data [ 35 ] WAM 14.2” |
| C85 | VLA / WAM 数字取自 Open-HumanWAM（每任务 50 回合） | §4.3 Table 5 表注 | “VLA and WAM results are taken from Open-HumanWAM [ 35 ] (50 episodes per task)” |
| C89 | 换到这台机器人只换本体卡：末端目标由分割、深度、相机标定在代码里算出；VLA / WAM 把图像映射成在训练机器人上学到的指令 | §4.3 | “Moving our policy to this robot takes only its Embodiment Card, because it computes end-effector targets in code from segmentation, depth and camera calibration, whereas VLAs and WAMs map images to motor commands learned on their training robots” |
| C49 | 对 PEAR：五个基准都更高，每回合生成的 token 少 18–45 倍 | §4.1 | “PyRUA-Coder 1.0 outperforms PEAR on every benchmark while cutting generated tokens per episode by 18–45 \times .” |
| C50 | LIBERO 88.5%、LIBERO-PRO 80.6% | §4.1 | “compact Python action chunking brings LIBERO to 88.5% and counterfactual LIBERO-PRO to 80.6%, with about 30 \times fewer tokens than PEAR.” |
| C52 | PEAR 的数字是本文协议下重跑的，其原文回合集更大 | §4.1 | “PEAR’s own paper reports 74.4% on LIBERO, 3.9% on RoboDojo and 37.3% on RoboLab-120, on larger episode sets than ours” |
| C53 | PEAR 不覆盖 RoboTwin 2.0，本文把协议移植过去 | §4.1 | “PEAR does not cover RoboTwin 2.0, so we ported the protocol there” |
| C72 | 作者自述复杂多阶段任务的可靠性强烈依赖提示写法 | §7 | “its reliability on complex multi-stage tasks, including several of our real-world demonstrations, can depend strongly on how clearly the prompt spells out task semantics and physical constraints.” |
| C73 | 训练只用 LIBERO 与 RoboDojo（1:1） | §7 | “training uses a simple 1:1 split between LIBERO and RoboDojo, and we have not systematically studied multi-simulator data mixtures across morphologies, physics engines, or task difficulty.” |
| C74 | 感知模块在重度遮挡、反光玻璃、标定漂移下的失效边界未压测 | §7 | “whose failure boundaries under heavy occlusion, reflective glassware, or calibration drift we have not yet fully stress-tested.” |

## 本席接手订正（成品文字按原文改正；数字逐格复核未动）

前席草稿（09:58）的数字与 Table 1–5、§4.2–§4.3 逐格一致；通读导出文本回查原文时改正 3 处表述，已回填生成脚本并重渲染：

1. 题头尺规标题“每一回合生成多少 token”→“每一轮生成多少 token”。原文是 per turn：PEAR 每个末端目标前约三千 token、PyRUA-Coder 每轮平均不到 200；海报里“回合”专指 episode，原题会把两个口径混在一起。
2. §01 (a) 面板“一个回合 = 一个末端目标 / 回合多，图像上下文越滚越大”→“一轮 = 一个末端目标 / 轮数多，…”；导语同步。原文：“each preceded by a chain of thought of about three thousand tokens, so routine manipulation becomes many slow turns”。
3. §03 小卡“每回合合生成 token 少 18–45 倍”→“每回合生成的 token 少 18–45 倍”（原文 per episode；“合”为笔误）。

## 核对小注（不改记录）

- L2 的 K108 一项写“每格单次运行，该消融的回合数未在缓存中给出”；§2.3 原文同样没有给 Table 2 的回合数，海报在边界栏写“不同配”，不写次数。
