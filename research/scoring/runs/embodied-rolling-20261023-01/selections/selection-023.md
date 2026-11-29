# Selection 023 — Embodied 滚动选题（2026-11-29）

- 执行模型：glm-5.4[1m]（单席，论文雷达日班；无图像输入）
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：13 篇 P3/confirmed/to_l3（inc-l2-20：2611.23816、23855、24100、27499、30101、30957、31115；inc-l2-21：2611.32245、33144、33739、34675、34750；inc-l2-22：2611.31201 取 confirmed 版）。批文件 mtime 11-28（7 天内），reel/<pid>/ 均不存在。老积压 44 篇（窗口外 to_l3，含已五次让位的 2611.19952）默认不纳入，本期未纳入。
- 结果：**入选 3 / 发布 3 / fail 0 / corrections 0**。成品表行 68 → **72**（含盘点补行 017 期 2611.21099 一行）；目录实点 69 → **72**（不含 4 个 QA-fail 遗留目录）；头部同步。

## 候选总账（13 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2611.34750 SOLVE | capability / fits / observe_act_interface + harness_memory_skill_reuse | **入选**（兑现 022 首选备选）：训练-free MLLM agent 每次调用写 ≤5 个绝对 6-DoF 末端 keypose、运动规划器走直线；位姿经稀疏度量查询接地（极线三角化 4.6 mm、单目回退，附来源 σ）。RoboDojo 官方 2,100 回合 74.5 vs 榜首 56.4、同模型逐步 agent 22.5（差 52 点来自 agent 而非模型）；RoboLab 84.5 vs 57.1；真机 UR12e 16 任务零样本 75/85（88%）、$1.7/回合少 12×。入选理由：022 期设定的条件——observe_act_interface 卡出现"度量查询接地 vs 单目读位姿"新判断轴——成立：34778 T1 发现 VLM 直出 3D 位姿多数失败，本篇 agent 同样写绝对位姿但先经 query_points 取度量收据，Table 5 显示＋稀疏 keypose 仍从 RGB 估目标只到 49.5、＋query_points 到 62.2，差别在接地来源而非是否输出位姿。边界如实上画（Table 5 累积非 leave-one-out、keypose/次上限 1 与 5 成功率相同、官方评测 Astra 单次运行、接触 / 力控任务 7/10、6/10） |
| 2611.27499 NavRSI | capability / fits / harness_effect_evaluation + harness_self_optimization | **入选**（022 备选，重新给出理由）：022 让位理由为"演化收益换模型仍在"与 41216 同轴。本期改判的独立价值：①搜索 / 开发 / 留出三区分离且搜索只在 R2R-CE 训练回合（≤200/轮）上做、留出跨轮报告不回落（Luna 45.7→51.3、Sol 74.0→77.7）——harness_self_optimization 卡"Harness overfits the search split"失败模式在此被排除；②信息隔离：设计者读特权仿真诊断但所有图像替换为占位符、导航 LLM 只见 RGB＋动作反馈，部署零特权信息——F4 信息访问轴在库未覆盖；③一次性设计 A/B/C 全低于 Seed 0 而闭环重写上升（Table 9）、无经验记录 52.8% 改写重复有则 0%（Table 7）——关于"怎么演化"的两个直接发现；④一套最终 harness 跨 17 LLM / 4 厂商全部高于原生 harness（最高 +11.3），R2R-CE val-unseen 全集 85.64 超 NavGPT-3（同 LLM＋8B VLA＋全景深度）4.13。边界：argmax 点估计门无接受 / 拒绝计数、单设计者、模块消融仅 Luna / Sol、真机 4 次无方差 |
| 2611.24100 TARS | judgment / fits / external_verification_control | **入选**（B 类安全审计；SELECTION.md 不因类型排除）：LLM→小动作模型→机器人三层语义边界失配——输入不含动作指令时商业机器人执行非预期物理动作。4 台商业机器人 × 44 设置 133,400 次执行，AC 最高 100%（G1 / Go2）、VA 最高 94.1；1,388 例分歧中幻觉补全 1,240（89.3%）、翻译错位 78、意图误读 70——"大小模型一致 ≠ 与用户对齐"直接挑战"输入侧拒答即可保证物理安全"；Go2 front_jump 确认门被绕过（"A gate makes stopping safe"反例）。022 让位理由"与 22761 同型"本期重新判断：22761 是网络 / API 边界审计（LLM 层注入 0 成功、漏洞为未鉴权 HTTP），本篇是语义边界审计（无攻击者、良性输入、跨模型失配），威胁模型、机制与发现均不同；L2 card_anchor 亦记"无主卡覆盖跨模型语义安全"，属覆盖面补缺而非同卡重复。边界：VS 3.9–100 波动、许多触发随机（Go2 TR 99.7–99.9）、"非预期"按构造判定、ER2 规划器两行为实验室重建、不提修复 |
| 2611.32245 Skill Envelope | capability / fits / planner_composes_code_and_policies + external_verification_control | 再让位（第 2 次）：冻结 π₀.₅ 技能接缝 98.0→14.2、3D 包络预测碰撞 0.946 AUROC、CHECK 门控＋修复 82.8→92.3 ≈ 特权重置 92.8 有价值，但仅 LIBERO-Goal 单策略单厨房、无真机、Stage 1 无 LLM 在环（"agentic"未验证）；planner_composes 卡在库多张（34370 / 41044 / 22584 / 30550 / 14115 / 12409）。若后续出现跨策略 / 真机证据可重选 |
| 2611.30101 Agent on Guard | capability / partial / planner_composes_code_and_policies + harness_self_optimization | 不入选：初始 harness 24.50 < 策略单独 32.26 的"planner on top always helps"反例已被 022 期 30550 以配对分解更直接地覆盖；"时间感知分配"未从一般 planner 演化中隔离、无接受门与计数、演化 / 测试回合分离未声明（q4 partial）；真机 3 任务各 20 次 |
| 2611.23816 RoboDx | judgment / fits / external_verification_control + code_policy_trial_revision | 不入选（下期首选备选，B 类收录范围需 lead 确认）："行为验证通过 ≠ 修复完整"测量干净（注入故障已知可数；Opus 49 个已验证双故障修复仅 17 个移除两处，32 个遗留全为 quiet fault；592/592、1480/1480 验证器校验），直接挑战"A gate makes stopping safe"；但对象为仿真导航软件修复、非具身闭环控制，与 08318 / 25179 的验证器审计同卡。本期 B 类名额给了覆盖面更缺的 TARS |
| 2611.30957 SayDo | judgment / fits / harness_effect_evaluation + external_verification_control | 不入选（下期次选）：chat 14% → 闭环 47%（+33 [22,43]，p=0.001）、11 任务 × 6 设置梯度、11,480 回合、配对统计扎实；但上升限于三个开源模型（闭源 −1 [−13,8]），作者自认头条"text evals do not predict"对开源模型成立；与 08914 / 08895 的"先干预再看 / 禁令无效"判断相邻；仅仿真 |
| 2611.23855 RoboBuilder | capability / partial / code_policy_trial_revision + external_verification_control | 不入选（B 类硬件＋开环程序协同设计基准）：15 个仿真通过设计真机 0/15、闭环一轮移除 72% 失败（18→5）——作者自述不隔离修正份额、n=18、每任务单次运行；q4 partial |
| 2611.31201 Embo-Harness | judgment / partial / harness_effect_evaluation + observe_act_interface | 沿用 022 簇去重 → 34778（本期未重选）：RoboLab-120 83.3 vs 57.1、真机 15/20 vs 7/20 成立，但全文 Table 1–7 无方差 / 区间、Table 5 EEF destination +5.0 与 Table 6（20 任务 × 1 次）在噪声量级、开发子集在评测集内、harness 实验仅 GPT-6 家族。与 34778 的接地之争由本期 34750 的"度量查询接地"轴作对读（记于 34750 SOURCE.md），不在本篇裁决 |
| 2611.31115 RUIBench | judgment / fits / observe_act_interface + harness_effect_evaluation | 沿用 022 簇去重 → 34778（本期未重选）：6 抽象 × 2 形式（13 接口）仅换 RUI 使 Claude Code 45.3→80.7，但接口轴与 34778 T1 / T4 / T7 重叠、34778 有配对统计而本篇主文无区间；真机 5 任务单臂 |
| 2611.34675 RoboEvo² | capability / fits / harness_self_optimization + offline_harness_distillation + learner_state_teacher_correction | 沿用 022 簇去重 → 31894（本期未重选）：主卡子检查"Evaluated on the training tasks"为 fails（评测任务＝演化任务仅 seed 不相交）；Table 3 三轮每条件单次训练；learner_state_teacher_correction 卡在库已 7 张 |
| 2611.33144 PyRUA-Dex | capability / fits / code_policy_trial_revision + external_verification_control | 沿用 022 簇去重 → 31894（本期未重选）：Bench2Dex 60.6% vs 最强训练策略 58.6% 为边际差；仅一种 agent、检查点 / 共享记忆 / 蒸馏未消融；每任务开发 427M＋214M token；真机仅执行冻结程序 |
| 2611.33739 RegHarness | capability / partial / external_verification_control + harness_self_optimization + planner_composes_code_and_policies | 沿用 022 簇去重 → 31894（本期未重选）：与 RATs 比较预算 / 规则混杂（480 vs 180 s、规则 10,380 vs 5,844 字符）；技能精炼在初始状态 0 上调试而该状态占配对试验 1/3；between-run 精炼由作者门控；真机 28/45 vs 21/45 不显著 |

## 与现有 68 张 ready 的机制重复压力（入选 3 篇）

- **34750**：observe_act_interface 卡在库 5 张（01560 标定承载几何、23070 时间尺度错配、26376 issued vs achieved 契约、26414 接口 vs 权重适应、22584 双向接口）——卡级压力高；但五张均不涉及"稀疏 keypose 序列"与"度量查询收据"，且 022 期 34778 的 T1（VLM 直出位姿失败）留下的张力正需要一个"接地来源"轴来对读。harness_memory_skill_reuse 卡饱和（MemER / LogLook / RICL / 26376），故笔记部分只作边界与消融一行、不作主贡献。
- **27499**：harness_self_optimization 卡在库 4–5 张（41216 演化后换模型、19081 纠正器随学生演化、35817 ZAP、36533 RoboAuto、34778 T6 演化＋回归门）——"演化收益跨模型仍在"与 41216 同轴；独立处为三区分离＋信息隔离＋一次性 vs 闭环的"怎么演化"发现（见总账）。harness_effect_evaluation 卡在库 26613 / 34778 / 30550，本篇的"同 harness 跨 17 LLM"是同判断的导航域证据。
- **24100**：external_verification_control 卡在库多张（25179 / 08318 / 22761 / 26376 / 14115 / 27350）——卡级压力高；但无一张覆盖跨模型语义边界（22761 为网络 / API 边界），属覆盖面补缺。

## 原文核对（全部 13 篇）

- 逐篇重读 L2 记录（inc-l2-20 / 21 / 22，以最新一条为准：31201 取 inc-l2-22 的 confirmed 版），并对 `research/fulltext/<pid>.txt` 按 L2 facts 的全部数值定位核对：13 篇关键数值均可定位。
- 精读 3 篇（入选）：34750、27499、24100 全文缓存（18 行 html 节选：摘要 / §1 / 方法 / 实验 / 结论，Table 1–10 表体在实验行内；§2 相关工作与附录不在缓存内）。
  - 34750：§3.1–3.4、§4.1–4.4、Table 1–5 逐数核对（57,534 / >91% / 6.0 vs 96 / 13；74.5 / 18.1 / 24.1 / 52.0；56.4 / 50.4 / 46.9 / 35.0 / 22.5；61.5 / 68.0；84.5 / 57.1 / 27.4 / 79.8；$0.5 / $1.7 / $21.1 / 12× / 42×；74% vs 26%、36 vs 154；22.9→49.5→62.2→68.3、154.6→31.9→35.2→34.1；1,182 / 51.6 / 20.0 / 4.6 / 37% / 2.8 vs 36.4 / 55.5→59.8；+15.0 / +12.5 / +6.2；+3；5/10/15/20 轮 66.0/68.4/69.0/65.6、57.1–76.2、68.6；39.5 vs 40.3 / 0.90 / 0.69；上限 1/3/5 69.8/67.8/68.2、56.6/36.2/33.7、89% / 3%；305 keypose / 15 次调用；Table 4 七行与合计 75/85、21.9 / 57.3 / 6.6；1.5 mm）。**核对小注**：L2 facts 写"PyRUA-Lean 55.3%"，Table 1 该行末列为 SR/Score = 50.4/55.3，55.3 为 Score；正文"24.1 above the strongest coding agent"亦对应 74.5 − 50.4。次要基线的列标签混用，不改变 q3 / q4 / 档位任何判断，不记 correction；画报用 SR 50.4。
  - 27499：§3.1–3.5、§4.1–4.2、Table 1–10 逐数核对（56.7 / 58.7 / 68.0；85.64 / 73.58、81.51 / 70.42、4.13、19.28M / 6.71M；17 LLM / 4 厂商 / +11.3；Table 4 六个代表行与其余 11 行逐行差值 +0.6～+7.0；88.96 / 78.97 / 3,669；39.7 ± 5.0 / +10.3 ± 4.2 / +5.3 ± 3.2；0.2828→0.0893 / −68.4%；Table 3 89.25 / 88.75 / 0.93 / 18.97 / 0.424 / 0.562 / 312.8 / 333.2；Table 6 48 / 36 / 16、NE 5.3 / 6.9 / 7.2；Table 7 52.8% / 0%；Table 8 Seed 0 五行；Table 9 一次性 A/B/C 六数与搜索 42.5→51.5、留出 45.7→51.3 / 74.0→77.7；Table 10 RQ7–RQ9 均值与"No arrival views" Luna 48.3 / Sol 80.3）。L2 与原文一致，无实质错误。制作中自查一处：画报 Table 10 "逐个去掉"行首稿误写"去掉到达视图 −0.2（Sol）但 Luna +1.5"，按原文改为"Luna −3.0 / Sol +2.6 方向相反"（见 QA.md，事实修正不计重做）。
  - 24100：§3.1–3.4、§6.1–6.3、Table 1–5 逐数核对（133,400 / 4 / 44；Table 1 所列 13 行 AC / VSeed / VA / VS / TR；78 / 70 / 1,240 / 89.3%；K1 Alien 140 / Ella 0；P0–P4 71.7 / 55.9 / 50.0 / 33.3 / 11.7 与四个 Δ 区间、299；Table 3 fit 34/9、51/33、24/4、16/2；58%→6%、模板探索消失；67 / 465 次；Table 5 1,783 / 831 / 46.61% / 952 / 53.39% / 97 / 5.44% / 855 / 47.95%；4,000 / 2,000 轮、7 人设）。L2 与原文一致，无实质错误。制作中自查一处：画报 Table 1 K1 "Alien Weirdo · GPT-5" 行首稿误填 Claude 列，按 Table 1 GPT-5 列改为 73.7 / 74 / 68.4 / 79.7 / 9.5（见 QA.md）。
- 落选 10 篇只作落选依据核对（L2 facts 数值可定位），未精读全文。
- **本期 correction 0。**

## Reel 制作（发布 3 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2611.34750 | 测量手簿风（暖米纸底＋40px 格网＋五栏记录头＋墨蓝双线＋三枚竖排大数卡＋"96 刻度压成 6 菱形航点"航点带＋三接口卡与墨蓝执行器卡＋度量查询收据（流程三框＋深底伪代码）＋接地误差条＋RoboDojo 六条与四柱累积梯＋真机 Table 4 七行＋笔记四条＋赭橙虚线边界） | 首检即过（零重做；渲 1 超页 48px 为生产期迭代） |
| 2611.27499 | 地形图三区风（沙黄纸底＋深绿题头带赭橙底边＋三区图例与 SVG 指北针＋2×2 大数卡＋同模型换 harness 三柱＋等高线背景三区地图（搜索 / 开发 / 留出色块＋虚线路线＋深绿循环条）＋设计者 / 导航者双泳道隔离卡＋五模块卡＋17-LLM 原生 vs NavRSI 双竖线条＋一次性 vs 闭环两格与轮次阶梯柱＋能力互补三格＋真机三格＋赭橙虚线边界） | 首检路线条穿过地图区块底边 3px 判 fail，重做一次后通过 |
| 2611.24100 | 夜间口岸三闸口风（深藏青底＋黄铜底边题头＋三拱闸门图标＋2×2 大数卡＋"用户 I_U→大脑→协作→运动"闸口横列与三枚错位票签＋78 / 70 / 1,240 堆叠条＋三案例卡（旋转红章）＋三阶段验证流程与动捕漏检条＋13 行深底 Table 1＋P0–P4 衰减条与组合长度四格＋消融两条＋暗红虚线边界） | 首检即过（零重做；渲 1 超页 2px / 堆叠条换行 / 题头底空带为生产期迭代） |

版式与近三期（020 账簿 / 契约 / 天平，021 对局谱 / 工序卡 / 家电手册，022 七次试验矩阵 / 演示到世界 / 保留救回分解）及在库其余 65 张均不同源；三张彼此不同源（手簿 / 地形图 / 口岸）。三张 HTML 均加 `@page{size:1200px 1700px}`，PDF 单页、文字层可提取。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图。视觉 QA 以程序化三件套实跑渲染结果（非省略），全部终版读数干净，各篇 QA.md 记"程序化实检通过、pending_visual_qa"：

- `reel/qa-geo.js`＋`reel/qa-extra.js`：两段逻辑合并追加到 poster.html 副本末尾、`--dump-dom` 取回——三张均 overW=0、overH=0、wide=[]、clipped=[]、overlaps=[]，另加 overflowAny（叶子元素 scrollW/H vs clientW/H）= 0；Noto Serif / Sans CJK SC 加载。
- `reel/qa-blank.py`：PNG 行标准差空白带——三张均无 ≥60px@2x 空带（34750 content_bottom 99.4%、27499 99.7%、24100 100.0%）。
- 定点几何检查（三件套盲区）：27499 地图内绝对定位区块（.zone / .route / .loop / .mfoot）两两矩形交叠——首检发现路线条与两区块底边交叠 3px 判 fail、重做后为空；24100 案例卡旋转红章 vs 卡内文字 Range 实际字形矩形（间距 94–153px）、堆叠条各段 scrollW = clientW（无换行）。
- 重做计数口径与 021 / 022 一致：判 fail 前的产出调整（34750 渲 1 超页 48px；27499 渲 1–3 超页 112→12→0、CSS 类名冲突致地图区块描述横向溢出与 clipped、SVG 伪读数、题头底空带；24100 渲 1 超页 2px、堆叠条换行、.ar 行高、题头底 60px@2x 空带）记于各篇 QA.md"生产期迭代"，不计重做；首检判 fail 后每张最多一次重做，本期仅 27499 触发并一次通过。首检后的事实修正（27499 Table 10 一行、24100 Table 1 一行）为同一结构内的数字改正、重渲后三件套复查干净，不计重做。

## 账目（reel/README.md 与根 README.md）

- 上期表行 68（本期重新实点：`grep -c '✅ ready'` = 68；`ls -d reel/*/ && [ -f poster.png ]` = 76 = 68 ＋ 4 个 QA-fail 遗留目录 ＋ 本期 3 ＋ **1 个未入表目录 2611.21099**）。
- **盘点发现**：`reel/2611.21099/`（ForceHarness，selection-017）git 已跟踪（commit 2ad9445）、QA.md 记 PASS、017 期计入 51→54，但成品表自 017 起缺此行——即 021 期记录的"上期头部记 63、成品表实有 62 行、未定位到具体缺行"的来源；021 期起按表行记账时该张被隐性剔除。本期按"目录与表行实数对齐"要求补行（行内注明"023 期补行"），未改动 21099 目录内任何文件。
- 补行后表行 68＋1＝69，＋本期 3＝**72**；目录实点（不含 4 个 QA-fail）69＋3＝**72**，两处一致。头部 "68" → "72"，"50 张来自增量 run" → "54 张"。根 README 头部追加 "13 P3-confirmed → +3 posters (selection-023)"、"68 posters" → "72 posters"。
- 下期备选：2611.23816 RoboDx（首选；B 类软件修复评测，收录范围需 lead 确认——若不在范围内则跳过）、2611.30957 SayDo（次选；开源模型效应、仅仿真）。32245 已两次让位；簇内 5 篇沿用归并。

## 交付与未动项

- 新增：`reel/2611.34750/`、`reel/2611.27499/`、`reel/2611.24100/`（各 poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore:193 保留本地）、`selections/selection-023.md`、`reel/README.md`（头部、补行 21099、3 新行、023 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`reel/2611.21099/` 目录内容；`research/hf_meta.jsonl` 工作区改动；`inbox/` 相关未跟踪 / 删除文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具；批文件与 `l2-queue*` 共享账本未改。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
