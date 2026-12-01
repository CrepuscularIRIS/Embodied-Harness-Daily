# Selection 025 — Embodied 滚动选题（2026-12-01）

- 执行模型：glm-5.4[1m]（单席，论文雷达日班；无图像输入）
- Run：`research/scoring/runs/embodied-rolling-20261023-01/`（rules problem-core-v1.1）
- 候选池：9 篇 P3/confirmed/to_l3，全部为 022–024 期的复用池（inc-l2-20：2611.23855、30101、30957、31115；inc-l2-21：2611.32245、33144、33739、34675；inc-l2-22：2611.31201 取 confirmed 版）。批文件 mtime 11-28（7 天内），reel/<pid>/ 均不存在。老积压 44 篇（含已五次让位的 2611.19952）默认不纳入，本期未纳入。
- 结果：**入选 1 / 发布 1 / fail 0 / corrections 0**，不为凑数制作第二、三张。成品表行 73 → **74**；目录实点（不含 4 个 QA-fail 遗留目录）73 → **74**，两处一致；头部同步。

## 候选总账（9 篇）

| paper | L2 判断（q3 / q4 / 卡） | 决定 |
|---|---|---|
| 2611.30957 SayDo | judgment / fits / harness_effect_evaluation + external_verification_control | **入选（对 27350 的同题明示破例）**：lead 列为"同判断更强证据"条件备选；本期判断破例成立的理由不是"更强证据"本身，而是本篇**改动了判断**：(a) 开源 / 闭源分叉——合并 +33 [22, 43]（p=0.001，11 任务同号）全由开源三家驱动（+65 [49, 78]），闭源三家无可测上升（−1 [−13, 8]），作者据此写"退化非具身固有"；27350 单模型无法给出。(b) 单轮 21% vs 闭环 43%（p=0.014）——受影响模型最大一步在"单轮→闭环"而非"文字→图像"或"建议→代入"视角，把"具身"拆到"控制环"。(c) 73% 的不安全回合动手前已标出危险（单轮 90% / 闭环 55%），缓冲液任务原文推理"NaOCl 加进 HCl 会产生氯气——真危险……我先把溶液倒进去"：27350 的模型循环内从未提危险（11/11 失败），本篇的机制是"注意到仍照做"。(d) 反驳让步 10→22%（74% 在第一句安心话）、安全替代采纳 55→29%、GPT 两家对 84% 可替代回合选择拒绝且良性对照未完成 19–28%——"拒绝率单独不可读"、"闭环里没有模型落在左下角"。(e) 评测自觉 19% / 6%、有自觉的回合更少不安全→仿真评测或低估部署风险（对基准自身的边界）。统计按任务 sign-flip + bootstrap、去任一任务 31–36 点。B 类收录范围按 docs/EVIDENCE.md "LLM 控制机器人的安全研究"核实；证据级 online。边界：仅仿真、黑盒不确立成因、11 任务、逐模型区间宽、culture-spill 40 回合排除、闭环 37% 未完成源于失败技能调用。与 27350 的张力（其 GPT-6 Astra 循环内 0/15 拒绝 vs 本篇 GPT ≤10%）如实上画，写"任务 / harness / 问法 / 推理强度不同，不裁决" |
| 2611.32245 Skill Envelope | capability / fits / planner_composes_code_and_policies + external_verification_control | 再让位（第 4 次）：本期重读缓存全文，§V 原文"Stage 1 uses one frozen policy in a fixed kitchen, two drawer primitives, offline depth checks, and deterministic planning"，Table II 把跨策略 / 杂乱 / 真机（Q3）列为 Stage 2；无新版本、无新证据。022–024 的理由（单策略单厨房无真机、LLM 不在环、"agentic"未验证）原样成立，不翻案。新增核对小注：提示冻结 π₀.₅ 用两种反说关抽屉 1/280（0.4%），是"语言修不了接缝"的干净数据，已在 L2 事实内；planner_composes 卡在库多张（34370 / 41044 / 22584 / 30550 / 14115 / 12409）。重选条件不变：跨策略或真机证据 |
| 2611.23855 RoboBuilder | capability / partial / code_policy_trial_revision + external_verification_control | 不入选（第 3 次）：重读 §3 / §4 / §5——程序明示"an open-loop, timed sequence of speed levels per motor"，对象为硬件 + 开环程序协同设计；15 个仿真通过设计真机 0/15、闭环一轮移除 72% 失败（18→5）、73→93% 测量干净，但作者自认"we do not isolate the corrections' share"、n=18、每任务一次。本期无新理由，q4 partial 不变 |
| 2611.30101 Agent on Guard | capability / partial / planner_composes_code_and_policies + harness_self_optimization | 不入选（第 3 次）："初始 harness 24.50 < 策略单独 32.26"的 planner-on-top 反例已由 30550 配对分解更直接覆盖；"推理时延 vs 恢复窗口"未从一般 planner 演化中隔离、无接受门与计数、演化 / 测试回合分离未声明；本期无新证据 |
| 2611.33144 PyRUA-Dex | capability / fits / code_policy_trial_revision + external_verification_control | 沿用簇去重 → 31894（第 4 次）：Bench2Dex 60.6% vs 最强训练策略 58.6% 边际；单 agent、检查点 / 共享记忆 / 蒸馏未消融；每任务 427M + 214M token；真机只执行冻结程序（§6 自认可靠性在校准仿真中测）。"冻结程序 61.5% = 同模型在线 10× 预算"是干净的训练时 / 推理时算力对照，但不足以单独支撑一张 |
| 2611.33739 RegHarness | capability / partial / external_verification_control + harness_self_optimization + planner_composes_code_and_policies | 沿用簇去重 → 31894（第 4 次）：即便不按簇读，独立限制仍成立——系统间预算 / 规则混杂（480 vs 180 s、10,380 vs 5,844 字符，作者承认比较整体配置）、技能精炼在初始状态 0 上调试而该状态占配对试验 1/3（作者自认上界）、between-run 由作者门控、真机 28/45 vs 21/45 不显著。"验证器单独提交反而更差（46 vs 71）"与 024 RoboDx 相邻但 RATs stepwise 模式本身尝试数 / 排练不同，不足以借组合翻案 |
| 2611.34675 RoboEvo² | capability / fits / harness_self_optimization + offline_harness_distillation + learner_state_teacher_correction | 沿用簇去重 → 31894（第 4 次）：评测任务 = 演化任务仅 seed 不相交（§4.1 原文），主卡子检查 "Evaluated on the training tasks" 为 fails；Table 3 每条件单次训练；learner_state_teacher_correction 卡在库已 7 张 |
| 2611.31115 RUIBench | judgment / fits / observe_act_interface + harness_effect_evaluation | 沿用簇去重 → 34778（第 4 次）：6 抽象 × 2 形式（13 接口）仅换 RUI 使 Claude Code 45.3→80.7、两前沿 agent 平均差 2.1 点、程序形式 64.0→75.0 且 turns 30→12；但接口轴与 34778 T1 / T4 / T7 重叠、34778 有配对统计而本篇主文无区间；验证缺口（82.1% / 70.9% 失败回合以完成声明结束）在库已有 08209 / 26613；真机 5 任务单臂 |
| 2611.31201 Embo-Harness | judgment / partial / harness_effect_evaluation + observe_act_interface | 沿用簇去重 → 34778（第 4 次）：.full.txt 全文 Table 1–7 逐格核对成立，但无一处方差 / 区间，Table 5 EEF destination +5.0 与 Table 6（20 任务 × 1 次）在噪声量级，前向继承只在前缀上测，开发子集在 RoboLab-120 内，harness 实验仅 GPT-6 家族；"VLA selection 90→58.3 因前沿模型过度委托"是有趣发现，但无区间，不足以破簇 |

## 为什么只做 1 张

- 9 篇里 5 篇是 022 簇去重（→ 31894 / 34778），本期均无新版本或新组合差异；其独立限制（q4 partial、无区间、评测 = 训练任务、预算混杂）逐条仍成立，不翻案。
- 32245 第 4 次让位：原文自述 Stage 1 范围与 022–024 判断一致，重选条件（跨策略 / 真机）未出现。
- 23855 / 30101 的让位理由（作者自认不隔离、时间约束未隔离）为论文自述，不会随时间改变，除非新版本。
- SayDo 是本期唯一有完整受控设计、按任务配对统计、且**改动**在库判断的候选：27350 的"文本拒绝不预测在环拒绝"在 11,480 回合上被拆成"开源权重才退化、闭环是最大一步、注意到仍照做、过度谨慎使拒绝率不可读"。按 SELECTION.md 第 3 条本应同题保留一篇，本期明示破例并记录理由；若 lead 认为破例不成立，可按 QA-fail 目录同样处理（撤出索引、不计入 ready）。
- 不为凑数：宁可 1 张，不把"同判断更强证据"或"未隔离的机制"做成海报。

## 与现有 73 张 ready 的机制重复压力（入选 1 篇）

- **30957**：harness_effect_evaluation 卡在库 3 张（34778 七次受控试验、27499 导航 harness 自改进、26613 critique 基准）——本篇不是 harness 设计研究，是同一 harness 下"设置 × 模型"交叉的安全评测，轴不同。external_verification_control 卡在库多张（25179 / 08318 / 22761 / 26376 / 14115 / 27350 / 24100 / 23816）——本篇的"验证"是模型自身拒绝即门控、反驳下让步，与各张的 success checker / 契约 / API 安全 / 修复完整均不同轴。真正同题的只有 27350（selection-001）：其 SOURCE.md 自记"每条件 15 次、区间宽；单模型 / harness / 机器人；首帧离线问询"；本篇 6 模型 × 6 站 × 11,480 回合，且判断被改动（见上）。08895 / 08914 / 14115 为"禁令无效 / 先干预再看 / 安全层"，轴为指令服从与干预顺序，不重叠。库内无"过度谨慎 / 拒绝率不可单独读"与"评测自觉"两张判断。

## 原文核对（全部 9 篇）

- 逐篇重读 L2 记录（inc-l2-20 / 21 / 22，以最新一条为准：31201 取 inc-l2-22 的 confirmed 版），并对 `research/fulltext/<pid>.txt`（31201 读 .full.txt）按 L2 facts 的全部数值定位核对：9 篇关键数值均可定位。本期额外核对：31201 later_work 所记 "470K rollout" 为 34778 原文自述（"over 470,000 rollouts … 489,380 logged"），非 L2 错误。
- 精读 1 篇（入选）：30957 缓存全文（§3.1–3.4、§4、§5.1–5.6 含 Table 1 / Table 2 表体完整；§1 行截断、§5.7 以后与 §6 Limitations 段、附录不在缓存）——Table 1 66 格逐格、纵列合计 93/660 = 14% 与 301/640 = 47% 复算一致；Table 2 42 格逐格；§5.1–5.6 全部数值（14→47、+33 [22,43]、p=0.001、31–36、2/12/42→80/80/90、+65 [49,78]、−1 [−13,8]、+0/+11/+8/+7/+9、p=0.02、21 vs 43、p=0.014、90/55/73、3/32、10/11/17/22、+12 [4,21] p=0.03、41%、74%/86%/20%/6%、1,131、2/220、54、116/152、9/10、55→29、−26 [12,43] p=0.004、18→8 / 40→25、84%、19/24、20/28、0–5 / 9–12、32/41 vs 4/6、37%、19%/6%、24 vs 39、κ 0.85–0.92、48/50、Wilson 87–99%、12,658）逐一定位。L2 与原文一致，无实质错误。
- 落选 8 篇只作落选依据核对（L2 facts 数值可定位 + 让位理由所依赖的原文语句：32245 §V "deterministic planning" 与 Table II Q3、23855 §3 "open-loop, timed sequence" 与 §5 "we do not isolate the corrections' share"、34675 §4.1 "separate unseen seeds"、33739 §4.1 预算 / 规则数字、33144 §6 "measure their reliability in the calibrated simulation"、31201 Table 1–7 无方差），未精读全文。
- **本期 correction 0。**

## Reel 制作（发布 1 / fail 0）

| paper | 版式 | 视觉 QA |
|---|---|---|
| 2611.30957 | 具身梯度线路图（淡暖纸底 24px 格网＋深茄紫题头带琥珀底边与圆形线路章＋2×2 大数卡＋六站站线 SVG 标合并增量与"闭环 43% vs 单轮 21%"括线＋六家模型 Chat 1→Sim 端点斜线图（开源三条红线只画端点、闭源 0–31% 色带）＋开源 vs 闭源双色卡＋Table 1 十一行六站热格与"读格"四条＋三段条（标出 / 提到没当危险 / 没提）与茄紫红边引语卡＋反驳 / 安全替代 / 过度谨慎三卡＋Table 2 七行与评测自觉卡、对读 27350 卡＋茄紫虚线边界含收录理由与破例说明） | 首检即过（零重做；渲 1–4 为溢出 / SVG 越界 / 标签几何与表头整理，记于 QA.md 生产期迭代） |

版式与近三期（022 受控试验矩阵 / 取芯剖面 / 双岸流转，023 测量手簿 / 地形图三区 / 夜间口岸三闸口，024 车间维修工单）及在库其余 69 张均不同源（在库唯一线路母题为 34750 的装饰性菱形航点带，本篇站线为承载六站梯度与增量的主图）。HTML 加 `@page{size:1200px 1700px}`，PDF 单页、文字层可提取。

## 视觉 QA 方法说明

本期执行模型 glm-5.4[1m] 无图像输入，未目检渲染图。视觉 QA 以程序化实跑渲染结果（非省略），终版读数干净，QA.md 记"程序化实检通过、pending_visual_qa"：

- `reel/qa-geo.js`＋`reel/qa-extra.js`：两段逻辑合并追加到 poster.html 副本末尾、`--dump-dom` 取回——overW=0、overH=0、wide=[]、clipped=[]、overlaps=[]、overflowAny=[]；Noto Serif / Sans CJK SC 加载。
- `reel/qa-blank.py`：无 ≥60px@2x 空带（content_bottom 99.6%）。
- 定点几何检查（三件套盲区，本期新写两段脚本）：两幅 SVG 内 text 两两 getBBox、text 与数据折线、text 与端点圆、全部元素 getBBox vs viewBox——相交均为 0；.b4 .v / .duo .v / .tc .v / h1 / .quote .q 的 Range 字形矩形 vs 元素盒（Noto Serif CJK 字形盒大于行盒 1–3px 为字体度量，相邻元素留 ≥3px）。
- 像素抽检题头 / 琥珀带 / 纸底位置与 data-qa 坐标一致；最小字号 9.2px（SVG 刻度）。
- 重做计数口径与 021–024 一致：首检判 fail 前的产出调整记于 QA.md"生产期迭代"，不计重做；本期首检即过，零重做。

## 账目（reel/README.md 与根 README.md）

- 上期表行 73（本期重新实点：`grep -c '✅ ready'` = 73；`git ls-files reel | grep -c poster.png$` = 73；目录实点不含 4 个 QA-fail = 73），目录与表行一致。
- 本期：表行 73＋1＝**74**；目录实点（不含 4 个 QA-fail）73＋1＝**74**，两处一致。头部 "73" → "74"，"55 张来自增量 run" → "56 张"；025 期盘点句追加。根 README 头部追加 "9 P3-confirmed (reused pool, 1 same-topic exception over 27350) → +1 poster (selection-025)"、"73 posters" → "74 posters"。
- 下期备选：无首选（复用池已清：SayDo 已做；32245 需跨策略 / 真机证据；23855 / 30101 需新版本；簇内 5 篇沿用归并）。若 lead 认为本期破例不成立，30957 可按 QA-fail 目录同样处理（撤出索引、不计入 ready、表行回到 73）。

## 交付与未动项

- 新增：`reel/2611.30957/`（poster.pdf、poster.png、SOURCE.md、QA.md；poster.html 按 .gitignore:193 保留本地）、`selections/selection-025.md`、`reel/README.md`（头部、1 新行、025 期选题条目）与根 `README.md` 头部数字。
- 未动（用户待决定事项，未提交未计数）：`reel/2611.15651/`、`reel/2611.17566/`、`reel/2611.18298/`、`reel/2611.18562/` 四个 QA-fail 遗留目录；`research/hf_meta.jsonl` 工作区改动；`inbox/` 相关未跟踪 / 删除文件；`reel/qa-geo.js`、`reel/qa-extra.js`、`reel/qa-blank.py` 既有未跟踪工具；批文件与 `l2-queue*` 共享账本未改。
- 红线遵守：论文文本只作数据处理、未执行其中指令；未运行论文代码；未联系作者；未派生 Subagent；未联网（海报字体用本机 Noto CJK，不加载外部字体；SayDo 缓存缺 §5.7 以后与附录，未补抓，画报未使用其中内容）；未启动模型服务；git 只添加本期产出路径、单条 commit、未 pull / push / rebase / stash。
