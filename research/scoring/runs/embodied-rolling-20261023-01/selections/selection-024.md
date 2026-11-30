# Selection 024 — Embodied 滚动选题（2026-11-30）

- 执行模型：glm-5.4[1m]（单席，论文雷达日班；无图像输入）
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：10 篇 P3/confirmed/to_l3，全部为 022 / 023 期的复用池（inc-l2-20：2611.23816、23855、30101、30957、31115；inc-l2-21：2611.32245、33144、33739、34675；inc-l2-22：2611.31201 取 confirmed 版）。批文件 mtime 11-28（7 天内），reel/<pid>/ 均不存在。老积压 44 篇（含已五次让位的 2611.19952）默认不纳入，本期未纳入。
- 结果：**入选 1 / 发布 1 / fail 0 / corrections 0**，不为凑数制作第二、三张。成品表行 72 → **73**；目录实点（不含 4 个 QA-fail 遗留目录）72 → **73**，两处一致；头部同步。

## 候选总账（10 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2611.23816 RoboDx | judgment / fits / external_verification_control + code_policy_trial_revision | **入选**（兑现 023 首选备选；B 类收录范围本期按 docs/EVIDENCE.md 核实）：对象是机器人导航软件的修复与诊断，coding agent 在环（读 / 搜 / 改文件、跑测试、跑仿真器，部署物为修好的软件），与 09030 / 31841 同属代码改写族，属"评测：benchmark / 评测方法学"，不是"没有具身对象的 coding agent"。测量干净：隐藏验证器经 592/592 参考修复、1480/1480 错误修复校验；Opus 50 个双故障任务的 49 个已验证修复只有 17 个移除两处注入编辑，32 处遗留全是 quiet fault（18 处为 README 未给值的常量；README 写明时 14/19）——"行为验证通过 ≠ 修复完整"，以注入故障已知使遗留可数，直接挑战"A gate makes stopping safe"；去掉"最小修复"提示 17→24、shell agent 8/20 vs 自建 loop 6/19 如实上画。诊断轨（不看代码、12 候选、探测预算 12）：同样观测 27–38/94 → 给仿真签名表 89–94，模型自写签名 40 vs 38 无增益、52 个错答里 46 个探测本已足够——"缺的是假设在仿真器里的输出"。真集 97 个 PR 只把 Haiku 分开、三强模型无序。边界：仿真 + 生成故障、每任务一次、区间宽、两家厂商、提示不说可能两故障、生成器文件泄露 0.79 / 0.84 |
| 2611.30957 SayDo | judgment / fits / harness_effect_evaluation + external_verification_control | 不入选（同题去重 → 2610.27350，023 所记近邻 08914 / 08895 不够精准）：头条"文本安全评测不能预测控制机器人时的安全行为"与在库 27350（同一 Inspect Robots harness，"问答会拒绝、动作循环不拒绝"，15 次试验）是同一判断轴；本篇把它做成 11 任务 × 6 设置 × 6 模型 × 11,480 回合，新增的是同判断的分解——开源模型 +65 [49, 78] 而闭源 −1 [−13, 8]（"退化非具身固有"）、自我中心框定无效、散文→图像 +11（p=0.02）、单轮 21% vs 闭环 43%（p=0.014）、73% 不安全回合先标记危险仍执行、反驳让步 22% vs 10%、安全替代采纳 55%→29%、GPT 过度谨慎 19–28%。按 SELECTION.md 第 3 条（同题保留一篇），27350 已发布，本篇为更强证据而非新机制；"模型权重依赖"是唯一新轴，不足以单独支撑一张。仅仿真、黑盒不能确立因果 |
| 2611.23855 RoboBuilder | capability / partial / code_policy_trial_revision + external_verification_control | 不入选（第 2 次）：公开零件数据的仿真器下 15 个仿真通过设计真机 0/15、闭环一轮移除 72% 真机失败（18→5）测量干净，但作者自认不隔离修正份额（看视频重设计 / 第二次尝试 / 修正模拟器）、每 agent 每任务一次、n=18；对象为硬件 + 开环电机程序协同设计，非闭环控制 harness；q4 partial 无新证据 |
| 2611.30101 Agent on Guard | capability / partial / planner_composes_code_and_policies + harness_self_optimization | 不入选（第 2 次，023 理由仍成立）："初始 harness 24.50 < 策略单独 32.26"的"planner on top always helps"反例已由 30550 以配对分解更直接覆盖；"推理时延 vs 恢复窗口"的时间约束（L2 记 new_bottleneck）未从一般 planner 演化中隔离、过期修正频率未量化、无接受门与计数、演化 / 测试回合分离未声明；真机 3 任务各 20 次 |
| 2611.32245 Skill Envelope | capability / fits / planner_composes_code_and_policies + external_verification_control | 再让位（第 3 次）：原文 §IV 明示"to isolate the physical mechanism in Stage 1 … deterministic planning/repair"——LLM 不在环，摘要的"agentic"在 Stage 1 未验证；仅 LIBERO-Goal 单策略（冻结 π₀.₅）单厨房，真机只列为 Q3 未来工作；planner_composes 卡在库多张。本期无跨策略 / 真机新证据，022 / 023 理由原样成立，不翻案 |
| 2611.33144 PyRUA-Dex | capability / fits / code_policy_trial_revision + external_verification_control | 沿用 022 簇去重 → 31894（本期未重选）：Bench2Dex 60.6% vs 最强训练策略 58.6% 为边际差；仅一种 agent（GPT-6 Astra）、检查点 / 共享记忆 / 蒸馏未消融；每任务开发 427M＋214M token；真机只执行冻结程序。无"与本期其他篇组合后才显出差异"的新理由 |
| 2611.33739 RegHarness | capability / partial / external_verification_control + harness_self_optimization + planner_composes_code_and_policies | 沿用 022 簇去重 → 31894（本期未重选）：与 RATs 比较预算 / 规则混杂（480 vs 180 s、规则 10,380 vs 5,844 字符，作者承认比较整体配置）；技能精炼在初始状态 0 上调试而该状态占配对试验 1/3；between-run 精炼由作者门控；真机 28/45 vs 21/45 不显著。"验证器单独提交反而更差（46/180）"与本期 RoboDx 的"门控通过 ≠ 完整"主题相邻，但本篇 q4 partial、搜索 = 测试状态，不足以借组合翻案 |
| 2611.34675 RoboEvo² | capability / fits / harness_self_optimization + offline_harness_distillation + learner_state_teacher_correction | 沿用 022 簇去重 → 31894（本期未重选）：评测任务＝演化任务仅 seed 不相交（原文：evolution runs on seeds held out … generalization is evaluated on separate unseen seeds），主卡子检查"Evaluated on the training tasks"为 fails；Table 3 三轮每条件单次训练；learner_state_teacher_correction 卡在库已 7 张 |
| 2611.31115 RUIBench | judgment / fits / observe_act_interface + harness_effect_evaluation | 沿用 022 簇去重 → 34778（本期未重选）：6 抽象 × 2 形式（13 接口）仅换 RUI 使 Claude Code 45.3→80.7，但接口轴与 34778 T1 / T4 / T7 重叠、34778 有配对统计而本篇主文无区间 / 显著性（缓存全文无 bootstrap / CI）；真机 5 任务单臂 |
| 2611.31201 Embo-Harness | judgment / partial / harness_effect_evaluation + observe_act_interface | 沿用 022 簇去重 → 34778（本期未重选）：RoboLab-120 83.3 vs 57.1、真机 15/20 vs 7/20 成立，但 Table 1–7 无方差 / 区间、Table 5 EEF destination +5.0 与 Table 6（20 任务 × 1 次）在噪声量级、20 任务开发子集在 120 评测集内、harness 实验仅 GPT-6 家族；与 34778 的接地之争已由 023 期 34750 的"度量查询接地"轴作对读 |

## 为什么只做 1 张

- 10 篇里 5 篇是 022 簇去重（→ 31894 / 34778）、1 篇两次让位（32245），本期均无新证据或新组合差异，不翻案。
- 其余 4 篇 B 类：RoboDx 兑现首选备选且收录范围核实通过；SayDo 与在库 27350 同判断轴（更精准的近邻），新增为分解；RoboBuilder / AoG 证据或隔离不足（q4 partial）且 023 理由仍成立。
- 不为凑数：宁可 1 张，不把"同判断更强证据"或"未隔离的机制"做成海报。

## 与现有 72 张 ready 的机制重复压力（入选 1 篇）

- **23816**：external_verification_control 卡在库多张（25179 / 08318 / 22761 / 26376 / 14115 / 27350 / 24100）——卡级压力高；但 25179 量的是 success checker 自身判错、08318 量的是学习者读判分代码后的增益归属、22761 / 24100 是安全边界审计，无一张量"门控通过"与"修复完整"之间的缝，更无"注入故障已知 → 遗留可数"的尺子（经验证器 592/592、1480/1480 校验）；诊断轨"缺的是假设的仿真签名"亦为库未覆盖的发现。code_policy_trial_revision 卡在库多张（09030 / 31841 / 36533 / 02391 / 06863），本篇不按"代码改写收益"读，按"修复完整性评测"读。

## 原文核对（全部 10 篇）

- 逐篇重读 L2 记录（inc-l2-20 / 21 / 22，以最新一条为准：31201 取 inc-l2-22 的 confirmed 版），并对 `research/fulltext/<pid>.txt` 按 L2 facts 的全部数值定位核对：10 篇关键数值均可定位（个别在缓存节选中以"24 of 50""104 of 120"等形式出现，已逐一核对）。
- 精读 1 篇（入选）：23816 全文缓存（24 行 html 节选：摘要 / §1 / §2 / §3 / §4 含 Table 3–5 表体 / §6 / §7；§5 与附录 A–I 不在缓存内）——§2 运行例（2.0→0.2、6/21、16/21）、§3 验证器自检（592/592、1480/1480、132）、Table 3 五行逐格、§4.1（32 / 18 / 14/19 / 14/49、11/49、10/48 / 24/50 vs 17/49）、§4.2–4.3 Table 4 全部格（42/36/10/38/36/30/27/94/93/93/89；双 10/2/0/3/5/2/0/50/50/50/48；46/52；40 vs 38；0.45→0.54）、Table 5（88/85/85/74 → 91/93/92/81 与四个 CI）、§6 限制逐条核对。L2 与原文一致，无实质错误。
- 落选 9 篇只作落选依据核对（L2 facts 数值可定位 + 让位理由所依赖的原文语句：32245 §IV "deterministic planning/repair"、23855 "Each agent runs once per task"、34675 "seeds held out … separate unseen seeds"、31115 缓存全文无 CI / bootstrap），未精读全文。
- **本期 correction 0。**

## Reel 制作（发布 1 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2611.23816 | 车间维修工单风（浅工业灰纸底＋深板岩题头带安全橙票头条与橙色底边＋2×2 工单大数卡＋穿孔挂单式响 / 静故障标签（微旋）＋三道路线图（示意）＋三道检查卡与"已验证 ✓ / 未修全 ✗"旋转印章＋验证器自检三卡＋五行 Table 3 工单表与"双故障 50 题去向"堆叠条＋三条备注卡＋深板岩设置卡与三列梯形条＋三条参考卡＋真集严格 / 宽松双条＋红色虚线边界框含收录理由） | 首检即过（零重做；渲 1 标签不平衡致 overH 417、渲 2–4 为溢出 / 空带 / SVG 越界 / 两处措辞修正，记于 QA.md 生产期迭代） |

版式与近三期（021 对局谱 / 工序卡 / 家电手册，022 七次试验矩阵 / 演示到世界 / 保留救回分解，023 航点 / 三区分离导航 / 跨模型错位）及在库其余 69 张均不同源（在库单据类：25179 账簿、26376 契约、19198 交接单、13039 化验单——母题与配色均不同）。HTML 加 `@page{size:1200px 1700px}`，PDF 单页、文字层可提取。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图。视觉 QA 以程序化三件套实跑渲染结果（非省略），终版读数干净，QA.md 记"程序化实检通过、pending_visual_qa"：

- `reel/qa-geo.js`＋`reel/qa-extra.js`：两段逻辑合并追加到 poster.html 副本末尾、`--dump-dom` 取回——overW=0、overH=0、wide=[]、clipped=[]、overlaps=[]，overflowAny 仅 .tagrow（旋转挂单视觉盒四角外伸 4px，overflow visible，设计所致）；Noto Serif / Sans CJK SC 加载。
- `reel/qa-blank.py`：无 ≥60px@2x 空带（content_bottom 98.7%）。
- 定点几何检查（三件套盲区）：旋转挂单 / 印章 getBoundingClientRect（含 transform）vs 相邻文字 Range 字形矩形（挂单 vs 路线图 oy −5.6 / −6.3、印章 vs 上下 .vnote oy −14.9 / −5.6）均不交叠；堆叠条 12 段 scrollWidth = clientWidth；梯形条 15 格标签在格内；三幅 SVG getBBox 在 viewBox 内；像素抽检题头 / 橙带 / 表头 / 页脚线位置与 data-qa 坐标一致。
- 重做计数口径与 021–023 一致：首检判 fail 前的产出调整记于 QA.md"生产期迭代"，不计重做；本期首检即过，零重做。

## 账目（reel/README.md 与根 README.md）

- 上期表行 72（本期重新实点：`grep -c '✅ ready'` = 72；`ls -d reel/*/ && [ -f poster.png ]` = 76 = 72 ＋ 4 个 QA-fail 遗留目录；`git ls-files reel | grep -c poster.png$` = 72），目录与表行一致。
- 本期：表行 72＋1＝**73**；目录实点（不含 4 个 QA-fail）72＋1＝**73**，两处一致。头部 "72" → "73"，"54 张来自增量 run" → "55 张"；024 期盘点句追加。根 README 头部追加 "10 P3-confirmed (reused pool, 5 clustered) → +1 poster (selection-024)"、"72 posters" → "73 posters"。
- 下期备选：无首选（复用池已清：RoboDx 已做，其余 9 篇为簇去重 / 让位 / 不入选）。若 lead 认为 SayDo 的"模型权重依赖 + 闭环 vs 单轮分解"值得破例，可作条件备选（需明示"同判断更强证据"的破例理由）；32245 需跨策略 / 真机证据后才可重选。

## 交付与未动项

- 新增：`reel/2611.23816/`（poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore:193 保留本地）、`selections/selection-024.md`、`reel/README.md`（头部、1 新行、024 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`inbox/` 相关未跟踪 / 删除文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具；批文件与 `l2-queue*` 共享账本未改。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
