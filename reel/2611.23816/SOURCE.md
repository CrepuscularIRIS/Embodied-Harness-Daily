# SOURCE — 2611.23816 RoboDx：行为验证通过 ≠ 修复完整（poster 024-1）

- 论文：RoboDx: Repair and Diagnosis of Faults in Robot Software（arXiv 2611.23816v1，2026-11-18）
- 全文：research/fulltext/2611.23816.txt（html 节选缓存，24 行：L6 摘要、L9 §1、L12 §2 运行例全貌、L15 §3 基准、L18 §4 结果含 Table 3 / 4 / 5 表体、L21 §6 限制、L24 §7 结论；§5 与 Appendix A–I 不在缓存内，运行例探测记录取自 §2 Table 2 正文）。定位以节 / 表号为准。
- L2 记录：batches/inc-l2-20.jsonl（main/external_verification_control + main/code_policy_trial_revision；F2 / F0；judgment；q4 fits；P3 / confirmed / to_l3）。
- 核对：glm-5.4[1m]（2026-11-30）逐段重读缓存全文，L2 的事实、q3_loss、subcard_checks 与原文一致，无实质错误；Table 3 / 4 / 5 全部数值逐数核对。

## 画报断言 → 原文位置

| # | 画报断言 | 原文位置 | 原文关键语 |
|---|---|---|---|
| 1 | 给机器人导航软件打补丁可以通过全部单元测试却把车开出路；检查修好后的机器人怎么开能抓到这种补丁，但不能说明 agent 找到了所有问题 | L6 | 'A patch to a robot\'s navigation software can pass every unit test and still drive the robot off its path. Checking how the repaired robot drives catches such patches. It does not show that the agent found everything that was wrong.' |
| 2 | RoboDx 是仿真机器人导航软件修复任务生成器，故障已知注入；隐藏验证器只在机器人在 agent 从未见的隐藏场景里开对时判"已验证"；第二轨隐藏代码、从假设表里选原因；quiet fault = 除非另一故障也在、否则不让任何隐藏场景失败的故障 | L6、L15 | 'A quiet fault is an injected fault that fails no hidden scenario unless the task\'s other fault is also present.' |
| 3 | 143 种算子（对一个模块的小编辑、仍可编译），破坏坐标变换、时间戳、消息路由、控制律 / 配置值四类机制；生成器只保留"正确软件过全部隐藏场景、故障软件至少挂一项隐藏检查"的候选；Hard-100 = 44 单 + 56 对，主运行分析 94 题（44 + 50），另 6 对来自单独生成轮 | L15 §3 | 'The 143 operators break four kinds of mechanism, which are coordinate transforms, timestamps, message routes, and control laws or configuration values'；'RoboDx-Hard-100 is our set of 100 generated tasks, 44 singles and 56 pairs' |
| 4 | 运行例：heading gain 2.0 → 0.2 为响故障，单独失败 6/21；删掉速度上限为静默故障（后一行仍限最终速度），增益正确时 0/21 失败；两者同在失败 16 个场景；Opus 恢复增益、没补限速 → 已验证、非修全；运行例取自同一生成器的早期任务集，Hard-100 含同两故障的任务对（§G.1） | L12 §2 | 'Alone it fails six of the 21 hidden scenarios'；'With the correct gain the robot turns quickly, and the missing cap makes no hidden scenario fail'；'The two faults together fail 16 scenarios'；'The task is a pair from an earlier set built by the same generator, and RoboDx-Hard-100 contains pairs with the same two faults (Section G.1)' |
| 5 | 三道隐藏检查：单元测试（部分公开）、21 个隐藏场景、世界整体平移旋转后路径不变；已验证 = 全过；修全 = 已验证对修复中移除每处注入编辑（注入文本不再出现，含把常量改成非参考值） | L12、L15 | 'A repair is verified only if it passes every one of them'；'An edit counts as removed when its injected text no longer appears in the repaired code. This includes a constant that the repair sets to a value other than the reference.' |
| 6 | 限速、超时、安全停在别的东西坏掉前什么都不做，行为检查会漏掉 | L9 §1 | 'Speed caps, timeouts and safety stops do nothing until something else fails, so a check of the robot\'s behaviour can miss them.' |
| 7 | Table 3（标准工具、每任务一次）：Haiku 42/44、27/50、0.73 [0.54, 0.90]、9/27、71/100；Sonnet 44/44、48/50、0.98 [0.93, 1.00]、26/48、98/100；GPT-5.5 42/44、43/50、0.90 [0.82, 0.98]、23/43、91/100；GPT 6.1 42/44、49/50、0.97 [0.92, 1.00]、25/49、97/100；Opus 44/44、49/50、0.99 [0.96, 1.00]、17/49、98/100；95% bootstrap 按同故障任务组重采样 | L18 Table 3 | 表体逐格一致 |
| 8 | Opus 已验证双故障修复遗留 32 处注入编辑，全为 quiet fault；18 处为 README 未给正确值的配置常量；README 写明每个静默故障正确形式的任务上 Opus 14/19 两处都移除；只数原样放回参考代码：Opus 14/49、GPT 6.1 11/49、Sonnet 10/48 | L18 §4.1 | 'Opus\'s verified pair repairs leave 32 injected edits in place, and every one is a quiet fault. Of these, 18 are configuration constants whose correct values the README does not state.'；'On pairs whose README states the correct form of every quiet fault, Opus removes both edits in 14 of 19 verified repairs.' |
| 9 | 修复提示要求"最小、根因修复"；去掉后 24/50 vs 17/49；多出的 6 个全把陀螺权重设成非参考值，原样放回数不升 | L18 §4.1、L21 §6 | 'In the run of Opus on the 50 pairs without that request, 24 of 50 verified repairs remove both edits, against 17 of 49 with it. Each of the 6 gained full repairs sets a gyro weight to a value other than the reference' |
| 10 | 自建 agent loop（函数调用工具、无 shell）；换 shell agent 在 20 个双故障任务上验证 20/20、两处都移除 8/20；自建 loop 同任务 6/19；多出 2 个同样改陀螺权重 | L18 §4、L21 §6 | 'In a check with a shell agent on 20 of the 50 pairs, Opus\'s repair is verified on all 20 and removes both faults on 8. In our loop on the same pairs, 6 of 19 verified repairs remove both.' |
| 11 | 验证器自检：参考修复 592/592 通过（296 任务 × 2）；五类错误修复 1480/1480 被拒；在参考修复上叠错误编辑接受 132，除 2 处外均"机器人用不到 / 仍满足全部既定要求"；2 处破坏 README 要求——到点后原地打转，因停车检查只读前进速度；更早一套隐藏场景起始朝向覆盖有限 | L15 §3 "Checking the verifier" | 'the verifier verified the reference repair in 592 of 592 checks, two per task. We also applied five kinds of wrong repair to the faulty code of each task, 1480 in all, and the verifier rejected all of them.'；'In both, the robot keeps turning in place at the goal, because the check that it stops reads only its forward speed.' |
| 12 | 生成器文件泄露：只读生成器配置的规则主运行对 0.79（随机破平局均值），无自选探测 agent 高过它；撤销可识别算子编辑的程序修 0.84；模型若见过配置与算子须在新组合 / 留出算子上测 | L21 §6 | 'A rule that only reads the generator configuration is right on 0.79 of the main run, averaged over its random tie-breaks. No agent that chooses its own probes scores as high. A program that undoes the edits it recognises from the operator library repairs 0.84 of the main run.' |
| 13 | 诊断轨设置：不看代码；README + 初始观测 + 12 个候选原因（真对、各自单故障、其他软件故障、错误双故障组合、机器人自身故障如轮子小 10%、无故障）；探测有价、预算 12；答对须恰好点名真假设，双故障两个都点；提示从未说原因可能为两个 | L12 §2、L15 §3、L21 §6 | 'It also receives a catalogue of twelve candidate causes'；'the agent may spend at most a budget of 12'；'A correct answer must name both faults, including one that is harmless alone'；'the prompt never says that a cause may have two faults' |
| 14 | 两个参考程序（拿到全部假设签名）：EIG oracle 44/44、50/50、94/94；随机探测 + 精确推断 22/44、47/50、69/94；随机探测通常信息足够，单故障上初始观测常不能唯一确定 | L15 §3、L18 Table 4 | 'Probes picked at random usually hold enough information to name both faults. Random probing is right on fewer singles, 22/44.' |
| 15 | RQ2（自选探测）：Opus 32/44、10/50、42/94；GPT-5.5 34/44、2/50、36/94；Haiku 10/44、0/50、10/94；Opus 双故障错答：只点其一 16、两个都点外加多余 7、两个都没点 14；GPT-5.5 只点其一 27；Haiku 两个都没点 26 | L18 Table 4 / §4.2 | 表体与正文一致 |
| 16 | RQ3（去掉自选探测、同样观测）：只给观测 Opus 38/94（双 3/50）、GPT 6.1 36（5/50）、Sonnet 30（2/50）、Haiku 27（0/50）；加签名表 94 / 93 / 93 / 89（双 50 / 50 / 50 / 48）；模型自写签名预测 Opus 40 vs 38 无可测增益；全观测表对照 0.45 → 0.54；按需查询签名工具每题都对 | L18 Table 4 / §4.3 | 'From the observations alone, the four models are right on 27 to 38 of 94 tasks'；'Given the table, the four models are right on 89 to 94 of 94 tasks'；'Opus is right on 40 tasks with its own predictions and on 38 without them' |
| 17 | Opus RQ2 的 52 个错答中 46 个：已买探测本就足够（精确推断可从签名唯一确定）——失败在需要签名的那一步 | L18 §4.3 | 'In 46 of Opus\'s 52 wrong answers in RQ2, the probes Opus had bought were already enough to single out the true hypothesis, as exact inference from the signatures shows' |
| 18 | 真集 RQ4：97 个已合并 bug-fix PR（ArduPilot、Nav2、tf2），按该 PR 的测试改动判分；严格读法 Opus 88/97 0.91 [0.83, 0.95]、GPT 6.1 85/97 0.88 [0.80, 0.93]、Sonnet 85/97 0.88、Haiku 74/97 0.76 [0.67, 0.84]；宽松读法 91 / 93 / 92 / 81；Holm 配对检验：宽松读法下 Haiku 与三强模型分开、严格读法下只与 Opus 分开；三强模型相差 ≤3 题；真集在判分 / 可改文件 / 任务构成上不同，低分不说明能力流失；PR 公开、无法排除训练见过修复 | L18 Table 5 / §4.4 | 'The three stronger models lie within three tasks of each other under either reading, so the real set does not order them' |
| 19 | 限制：仿真机器人 + 生成故障，真集不验证生成器；最小修复提示；自建 loop；每任务一次、组合少、区间宽、两家厂商；诊断闭集且提示不说两故障；生成器文件泄露 | L21 §6 | 'With one attempt per task and few fault combinations, several intervals are wide. The models come from two vendors.' |
| 20 | 作者结论：机器人修复基准除已验证修复率外，应同时报告"已验证修复是否移除每处注入故障"与"不看代码能否点名原因"；给诊断 agent 一个能查询假设的仿真器 | L24 §7 | 'A benchmark for robot repair should report, beside the verified repair rate, whether a verified repair removes every injected fault and whether the agent can name the cause without the code.' |

## 自绘与示意

- §1 三道路线图为示意（按 §2 文字重绘）：灰虚线为航点路线，红实线 / 红虚线为低增益 / 两故障同在时的行驶轨迹，绿线为增益正确时的轨迹；"单独失败 6/21、0/21、一起失败 16/21"为原文数字。
- Table 3 右列"双故障 50 题去向"堆叠条按 Table 3 的"双故障已验证"与"两处都移除"两列计算（已验证 − 两处都移除 = 验证通过但遗留；50 − 已验证 = 未通过验证），非原图。
- §4 梯形条、§5 双条按 Table 4 / Table 5 数值重绘，非原图；§4 中 GPT-5.5 未跑 RQ3、GPT 6.1 / Sonnet 未跑 RQ2，画报标"未跑"。
- 两枚"已验证 ✓ / 未修全 ✗"印章为版式元素，对应 §2 对运行例修复的判定。

## 展示缩窄与核对小注

- 画报标题"修好了，不等于修全了"是对 §1 "A verified repair can leave a fault in the code"的压缩转述。
- "18 处为 README 未给值的常量"与"README 写明时 14/19"同时上画，避免把"遗留"读成"没找到原因"（作者原话：leaving one in place need not mean a missed cause）。
- 运行例任务本身来自早期任务集，不在主运行 50 对之内（§2 首段）；画报措辞为"主运行里这类遗留共 32 处"而非"32 处之一"（首稿曾误写，渲 4 改正，见 QA.md）。
- Table 3 "GPT-5.5（旧）"为原文 the older GPT-5.5；Table 4 RQ2 只跑了 Opus / GPT-5.5 / Haiku（原文：a choice of models that was not fixed in advance）。
- §5 与附录 A–I 不在缓存内；画报未使用其中内容。

## 收录理由（B 类 · 评测方法学）

- 对象是机器人导航软件（仿真 + ArduPilot / Nav2 / tf2 真实 PR）的修复与诊断；coding agent 在环（读 / 搜 / 改文件、跑测试、跑仿真器），部署物为修好的软件——与在库 09030（编码代理改机器人程序）、31841（FORCA）同属代码改写族；按 docs/EVIDENCE.md "评测：benchmark、评测方法学"收录，非"没有具身对象的 coding agent"。
- 与在库 external_verification_control 各张不同轴：25179 量的是 success checker 自身判错（phantom / silent success），08318 量的是学习者读判分代码后的增益归属；本文的尺子经 592/592、1480/1480 校验，量的是"门控通过"与"修复完整"之间的缝，并因注入故障已知而使遗留可数——直接挑战该卡"A gate makes stopping safe"障碍（L2 subcard 记 challenged_with_evidence）。诊断轨"缺的是假设的仿真签名"为额外发现。
- 023 期作为首选备选让位的理由（B 类名额给了覆盖面更缺的 TARS、"与 08318 / 25179 同卡"）本期不再成立：本期无同类 B 类竞争，且同卡不同轴如上。详见 selection-024.md。
