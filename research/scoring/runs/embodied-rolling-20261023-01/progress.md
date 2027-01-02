# embodied-rolling-20261023-01 进度

## 2026-10-23 巡检班（首班）

- 新增：1 篇（2610.26659，inbox/2026-10-22-0600 → ingest.py → queue/2026-10-23-2252.txt；corpus 1376→1377）。
- L1：inc-l1-01 1/1 完成。assessed 1 / needs_material 0 / out_of_scope 0。档位 P3×1（pending_method，F0，q1=measured_own，q2=new_bottleneck）。
- L2：预算 1（=max(1, 20%×1)），inc-l2-01 1/1 完成。2610.26659 维持 P3，evidence_status → pending_material，q4_fit=partial，priority=high，next_action=to_l2（等附录材料，不转 park）。
- 漏检抽查：本轮预算 1×10% 取整为 0，无抽查名额；累计至后续班次补做。
- L2 结论要点：子卡适用 9 项——3 成立、3 部分、2 失败、1 未知（另 2 项 NA）；缓存正文缺 Appendix A/B，场景/目标数与一处结果均值存在内部冲突，缺目标可观测性核对 → 暂不能确认遗漏完全来自智能体能力。
- 待办：补 2610.26659 附录材料后重核（needs_material 排队，不隐性淘汰）。

## 2026-10-24 巡检班（第二班）

- 新增：9 篇（inbox/2026-10-23-0005 + 0600 → ingest.py → queue/2026-10-24-0452.txt；corpus 1377→1386）。
- L1：inc-l1-02 9/9 完成，全部 assessed（P3×6 / P2×3；high×6 / medium×3）。
- L2：预算 2（=max(1, 20%×累计 10 篇取整)），inc-l2-02 2/2 完成：**2610.25376 P3/confirmed/to_l3**（本 run 首个 L3 候选）；2610.30197 P3/pending_experiment/to_l2（oracle 绕过 F4 通道、无法隔离模型与接口，等实验对照材料）。
- 漏检抽查：2×10%=0.2→0，无名额，累计待后续班次。
- L2 缺口（已写入记录）：两篇缓存均裁剪（core）；25376 缺训练方差/完整成本；30197 缺共同序列化/故障暴露对照。
- 待办：补材料队列 +2610.30197（pending_experiment）；to_l2 未入本轮预算 7 篇（P3-high 4 + P2-medium 3），下班次预算按累计 L1=19 重算。

## 2026-10-24 08:43 每日 Opus 判断

- 新增 confirmed P3：1 篇（2610.25376）< 3 篇门槛 → 本轮跳过 Reel，候选留池。下轮累计或新确认达标后再选题。

## 2026-10-25 08:43 每日 Opus 判断

- 新增 confirmed P3 仍 1 篇（25376）<3 → 跳过（连续第二轮）。L2 积压 7 篇 to_l2 待预算。

## 2026-10-26 08:43 每日 Opus 判断

- 新增 confirmed P3 仍 1 篇（25376）<3 → 跳过（连续第三轮）。

## 2026-10-27 补跑班（fetch 盲区修复后）

- 盲区说明：10-24/25/26 巡检未先 git fetch，漏掉 Grok 直推远端收集；本班补齐（cron 已改 fetch-first）。
- 新增：8 篇（inbox/2026-10-26-0004 → queue/2026-10-26-1232，corpus 1386→1394）。
- L1：inc-l1-03 8/8 完成（P3×5 / P2×3，全 assessed）。
- 预算修订：run.md 2026-10-27 增量轮声明（每班 to_l2 全部 + 遗留 high ≤5）。
- L2：inc-l2-03 13/13 完成（本班 8 + 遗留 5）。**4 篇 P3/confirmed/to_l3**（31841/32348/32941/30587）；32208/32633 P3/pending_material（缺附录章节）；30478/31427/31613/32554/32776 pending_experiment（含 31613 Table IV 0.72 vs 0.78 数字冲突）；32559/30606 P2/park。子卡 69 项：holds 18 / partial 40 / fails 4 / unknown 4 / NA 3。
- 漏检抽查：欠账未清（13×10%=1.3→1，本批未含抽查名额，下班补抽）。
- 下一步：池内 confirmed P3 = 25376 + 本班 4 = 5 篇 ≥3 → 明早每日 Opus 班首次选题。

## 2026-10-27 08:43 每日 Opus 判断（第三期选题 + C003-1 落档）

- 新增 confirmed P3：5 篇 ≥3 → 首次选题。终选 3 篇（25376 TILDE / 31841 FORCA / 32941 Backtrack），3 张画报首轮渲染均不过、一轮修复后全过；30587 同题去重落选、32348 列下期第一备选。见 selections/selection-003.md。
- Correction C003-1（30587 云请求比例 50% vs Table I 24.4% 不相容）已退回 Sol 修订：inc-l2-03-rev1-30587.jsonl → P3/pending_material/to_l2（q4=partial）；接受并给出 §IV-A/Algorithm 1/§IV-D 定位。原记录保留。
- to_l3 池：32348（第一备选）。

## 2026-10-27 12:17 巡检班

- 新增：12 篇（inbox/2026-10-27-0000 → queue/2026-10-27-0517，corpus 1394→1406，材料 12/12 abstract_intro）。
- L1：inc-l1-04 12/12 完成（assessed 11 / oos 1；P3×9 / P2×2 / null×1）。
- L2：inc-l2-04 12/12（本班 to_l2 11 + 漏检抽查 33044，seed=46）。**8 篇 P3/confirmed/to_l3**（34370/34108/33487/33446/35817/34649/33718/34151）；35051/34527 P3/pending_experiment（34527 缺 §6 主要结果且 sim/real 预算不匹配）；35687 P2/park。抽查 33044 维持排除（无环境动作闭环，不属收录范围），改判 0/1。子卡 89 项：holds 37 / partial 42 / unknown 8 / fails 1 / NA 1。
- 漏检抽查：欠账 1 已补抽（0/1 无改判）；本班新增欠账 1.2 → 累计 ~1.2 待后续班次。
- to_l3 池：上期备选 32348 + 本班 8 = 9 篇 ≥3 → 明早 Opus 班选题（第四期）。

## 2026-10-28 08:43 每日 Opus 判断（第四期选题 + C004-1 落档）

- 新增 confirmed P3：9 篇 ≥3 → 第四期选题。终选 3 篇（35817 ZAP 仿真→真机单因子对照 / 34370 ThinkLocoManip 首张腿足移动操作 / 32348 LogLook 上期备选转正），3 张全过 QA（2 张经授权加修一轮，历史在 QA.md）；ReSight 列下期第一备选。见 selections/selection-004.md。累计 24 张。
- Correction C004-1（34151：Q2 应为 vertical_port——迁移 Xu[10] 日志攻击诊断）已退回 Sol 修订：inc-l2-04-rev1-34151.jsonl → **P1/confirmed/park**（q2=vertical_port；接受，§1/§5 定位）。原记录保留。
- to_l3 池：33487 ReSight（第一备选）。

## 2026-10-28 06:17 巡检班

- 新增：8 篇（inbox/2026-10-28-0600 → queue/2026-10-28-1051，corpus 1406→1414；收集 +12 中 4 篇已收录）。
- L1：inc-l1-05 8/8 完成（assessed 7 / oos 1；P3×6 / P2×1）。
- L2：inc-l2-05 8/8（本班 to_l2 7 + 欠账抽查 37547，seed=47）。**6 篇 P3/confirmed/to_l3**（36533/36143/37196/36852/37533/37378）；36013 P3/pending_material（缓存缺 §4.3–4.4 与附录）。抽查 37547 维持排除（冻结 ACT 人类引导后训练，无 LLM/VLM harness），改判 0/1。子卡 32 项：holds 9 / partial 15 / unknown 3 / fails 1 / NA 4。
- 漏检抽查：欠账 1 已补抽（0/1）；本班新增 0.8 → 累计 ~0.8。
- to_l3 池：33487（第一备选）+ 本班 6 = 7 篇 ≥3 → 今晨 Opus 班第五期选题。

## 2026-10-29 08:43 每日 Opus 判断（第五期选题 + C005-1 落档）

- 新增 confirmed P3：7 篇 ≥3 → 第五期选题。终选 3 篇（36533 RoboAuto / 37196 Best-of-N 上界=运气测量 / 37533 双手时序归因），3 张各重做一次后全过 QA；37378 列下期第一备选；ReSight 上期顾虑仍成立（真机段运动禁用）。见 selections/selection-005.md。累计 27 张。
- Correction C005-1（36852 收录范围）已退回 Sol 修订：inc-l2-05-rev1-36852.jsonl → **out_of_scope/exclude**（接受：冻结 URMA 步行策略 + Fourier/岭回归诊断，无 LLM/VLM，不满足 EVIDENCE.md B 类；与 37547 判定对齐）。原记录保留。
- to_l3 池：37378（第一备选）。待补材料：36013（§4.3–4.4 与附录 9–10）。

## 2026-10-29 08:43 每日 Opus 判断

- selection-005 后新增 confirmed P3：1 篇（37378 备选）<3 → 跳过。36013 待补材料（§4.3–4.4 与附录）。

## 2026-10-31 12:17 巡检班

- 新增：12 篇（inbox/2026-10-30-0815 13 ready 中 1 重复，ingest.py 入库→queue/2026-10-31-1054，材料 12/12）。
- L1：inc-l1-06 12/12（assessed 9 / needs_material 3：38388/39180/38405 缓存仅摘要；to_l2 12 = high 7 / medium 5）。
- L2：inc-l2-06 13/13（本班 to_l2 12 + 抽查 31013；遗留 high 0）。改判 2 篇 P2→P3（39446、39319）。**5 篇 P3/confirmed/to_l3**（39319/38744/40016/39775/38318）；6 篇 pending_material 留队 to_l2（38388/39180/38405 仅摘要，39446/40248 关键段截断，38266 待核被引原文）；38027、31013 pending_experiment。子卡 61 项。抽查 31013 维持 P2，漏检改判 0。
- 漏检抽查：seed=20261031，名额 1（预算 12×10%），池 2（31518/31013），抽中 31013；欠账 0.8+0.2→~1.0 继续滚存。
- to_l3 池：1（37378）+ 本班 5 = 6 篇 ≥3 → 明晨 Opus 班可做 selection。

## 2026-10-31 08:43 每日 Opus 判断（第六期选题）

- selection-005 后新增 confirmed P3：6 篇 ≥3 → 第六期选题。终选 3 篇（40016 LOGIV / 39775 Teaching a Tree to Recover / 37378 VLA-Stem 上期备选），各重做一次后过视觉 QA；39319、38744 与 LOGIV 同题去重，38318 主卡已饱和。无 correction。见 selections/selection-006.md。累计 30 张。

## 2026-11-01 08:43 每日 Opus 判断

- selection-006 后新增 confirmed P3：0 篇 <3 → 跳过（6 篇 pending_material 留队待补）。周末 arXiv 停更无新增。

## 2026-11-02 08:43 每日 Opus 判断

- selection-006 后新增 confirmed P3：0 篇 <3 → 跳过。隔夜收集 +12 待 12:17 巡检班入库评分；6 篇 pending_material 仍留队。

## 2026-11-02 12:17 巡检班

- 新增：12 篇（inbox/2026-11-02-0815，ingest.py 入库→queue/2026-11-02-1750，材料 12/12）。
- L1：inc-l1-07 12/12（assessed 11，out_of_scope 1：41275 纯 VLA；to_l2 11 = high 9 / medium 2）。
- L2：inc-l2-07 12/12（本班 to_l2 11 + 补抽 31518；遗留 high 0）。改判 2 篇 P2→P3（41868、31518）。**6 篇 P3/confirmed/to_l3**（40799/41216/41844/42053/41044/41857）；4 篇 pending_material 留队（41320/41383/41688/42141——BioAgent 缺 LLM/VLM 闭环证据、LEXP/RoboArchitect 缺经验流协议）；41868 P3/pending_experiment。**补抽 31518 改判 P2→P3/pending_experiment（漏检 1，待材料）**。
- 漏检抽查：seed=20261102，名额 1（预算 11×10%）+欠账 1.0 补抽，池 1 抽中 31518；改判 1。余欠账 ~0。
- to_l3 池：0 + 本班 6 = 6 篇 ≥3 → 明晨 Opus 班可做 selection。

## 2026-11-03 08:43 每日 Opus 判断（第七期选题，补跑）

- selection-006 后新增 confirmed P3：6 篇 ≥3 → 第七期选题。终选 3 篇（41857 SimuGuard / 41844 SketchMate / 41216 TinyAstral），各重做一次后过视觉 QA；40799（与 ZAP 同题）、42053（监控类已 5 张）去重落选，41044 列下期第一备选。无 correction（41857 无 LLM/VLM 在环，按 B 类评测方法收录，理由见其 SOURCE.md）。见 selections/selection-007.md。累计 33 张。

## 2026-11-04 08:43 每日 Opus 判断

- selection-007 后新增 confirmed P3：0 篇 <3 → 跳过（41044 为下期第一备选）。收集端自 11-02 晨无新产出；4 篇 pending_material 仍留队。

## 2026-11-06 08:17 巡检班（收集端恢复）

- 新增：12 篇（inbox/2026-11-04-0819，ingest.py 入库→queue/2026-11-04-1752，材料 12/12）。
- L1：inc-l1-08 12/12（全 assessed，to_l2 12 = high 10 / medium 2）。
- L2：inc-l2-08 12/12（to_l2 全部；遗留 high 0）。改判 1 篇 P2→P3（2611.05058），Q1 修正 2 篇。**7 篇 P3/confirmed/to_l3**（01560/04255/04226/04080/02391/05058/03850）；4 篇 pending_material 留队（01112/05320/00180/02497——缺 gateway 方法/准入验收/门控主实验/RQ3-5 统计）；01560 首版时间核实 2026-11-01。
- 漏检抽查：名额 1（预算 12×10%）但池 0 → 欠账 ~1.0+1.2→~2.2 滚存。seed=20261106。
- to_l3 池：0 + 7 = 7 篇 ≥3 → 今日 Opus 班达标。

## 2026-11-06 每日 Opus 判断（第八期选题 + C008-1/2 落档）

- selection-007 后新增 confirmed P3：7 篇 ≥3 → 第八期选题。终选 3 篇（04080 FEIJOA 指令后扫描发现 / 01560 uni-robot-agent harness 差异 / 41044 上期备选周界防御），各重做一次后过视觉 QA；05058/04226 与上期同题去重，04255 区间重叠，02391 列下期备选。见 selections/selection-008.md。累计 36 张。
- Correction C008-1（00344 SPARK critic precision 不可测、收益主要来自重看）落档：q4→partial、pending_experiment、to_l2 留队，P3/high 保留。
- Correction C008-2（04226 DiMuRe 801 例开发集挑选、恢复在偏移组有害）落档：**维持 P3/confirmed/to_l3**——全 891 例净增 15.71pp 成立，展示口径收窄为"整体净收益，不含无害性"；下期候选。
- 更正：上条巡检记录中第 7 篇 to_l3 应为 2611.00344（03850 实为 P2/park，笔误）。

## 2026-11-06 06:17 巡检班

- 新增：12 篇（inbox/2026-11-05-0919，ingest.py 入库→queue/2026-11-05-1751，材料 12/12）。
- L1：inc-l1-09 12/12（assessed 11，out_of_scope 1；to_l2 11）。
- L2：inc-l2-09 11/11（to_l2 全部）。改判 1 篇 P2→P3（06881）。**8 篇 P3/confirmed/to_l3**（06863/06768/06881/06475/06434/06653/05567/06453——逐篇以批次记录为准）；06654 pending_material（缺方法后半与 §5，LLM/VLM 链路未确认）；06184 pending_experiment；00405 P2/park。
- 漏检抽查：名额 1（预算 11×10%）但池 0 → 欠账 ~2.2+1.1→~3.3 滚存。seed=20261108。
- to_l3 池：0 + 8 = 8 篇 ≥3 → 今日 Opus 班达标。

## 2026-11-07 每日 Opus 判断（第九期选题）

- selection-008 后新增 confirmed P3：8 篇 ≥3 → 第九期选题。终选 3 篇（06863 重试反馈归因 / 06434 EviSeek 证据优先主动问答 / 06453 失败边界评测 B 类），各重做一次后过视觉 QA；无 correction（06863 附录补齐 L2 疑问：swap 测试无 fallback 例）。06768 与 RSI 仓独立得出一致落选判断；05567 列下期第一备选（04226/02391 亦为池外备选）。见 selections/selection-009.md。累计 39 张。

## 2026-11-08 每日 Opus 判断（第十期选题）

- selection-009 后无新增 confirmed，按前期备选池 3 篇执行。终选 2 篇（05567 MESA B 类评测基准，harness 仅侧栏对比 / 02391 Late Autumn 无 LLM planner 的 coding-agent 调优），各重做一次后过视觉 QA；04226 与 LOGIV 同卡且 LLM 归因不可分，维持落选（池清空）。无 correction（C008-2 修订记录核对无误）。隔夜收集 +13 待 12:17 巡检班。见 selections/selection-010.md。累计 41 张。

## 2026-11-08 12:17 巡检班

- 新增：13 篇（inbox/2026-11-06-0919，ingest.py 入库→queue/2026-11-06-1750，材料 13/13）。
- L1：inc-l1-10 13/13（全 assessed，to_l2 13）。
- L2：inc-l2-10 13/13（to_l2 全部；遗留 high 0）。Q1 改判 1 篇（07825 asserted→measured_own）。**11 篇 P3/confirmed/to_l3**；08462 P3/pending_material（缺 §III-C 后半及 III-D）；另 1 篇 park。2610.41970 首版核实 2026-10-30。
- 漏检抽查：名额 1（预算 13×10%）但池 0 → 欠账 ~3.3+1.3→~4.6 滚存。seed=20261109。
- to_l3 池：0 + 11 = 11 篇 ≥3 → 明晨 Opus 班达标。

## 2026-11-09 每日 Opus 判断（第十一期选题）

- selection-010 后新增 confirmed P3：11 篇 ≥3 → 第十一期选题。终选 2 篇（08209 RoboARCade 误报完成基准 / 08318 判据暴露——与 RSI 仓同篇独立核对制作，两仓版式与口径独立），各重做一次后过视觉 QA；第 3 席按证据标准空缺。41970/08039/02660 同卡去重，08425 列下期首选备选，其余范围/证据落选。无 correction（08318 的布局重叠疑点经附录 A.1 澄清：开发/测试为不同种子）。见 selections/selection-011.md。累计 43 张。

## 2026-11-10 08:43 每日 Opus 判断

- selection-011 后新增 confirmed P3：0 篇 <3 → 跳过（仅备选 08425 VLA-Tug 1 篇 <3；9 篇落选理由仍成立）。

## 2026-11-11 08:43 每日 Opus 判断

- selection-011 后新增 confirmed P3：0 篇 <3 → 跳过（备选 08425 仍 1 篇）。

## 2026-11-12 06:17 巡检班

- 新增：12 篇（inbox/2026-11-09-0921，ingest.py 入库→queue/2026-11-09-1750，材料 12/12）。
- L1：inc-l1-11 12/12（to_l2 10，out_of_scope 2）。
- L2：inc-l2-11 11/11（to_l2 10 + 补抽 1，欠账 4.6 清偿 4，余 ~0.6）。改判 1 篇 P2→P3（09355）。**5 篇 P3/confirmed/to_l3**（08698/08895/08914/09030/09355）；09892/09124/08946 pending_material 留队（缓存缺方法/消融段）。抽查 08917 维持排除，漏检 0。

## 2026-11-12 每日 Opus 判断（第十二期选题）

- selection-011 后新增 confirmed P3：5 篇 + 备选 08425 ≥3 → 第十二期选题。终选 3 篇（08914 HomeLoop 误干预基准 / 09030 对象系-世界系反馈受控研究——与 RSI 仓独立核对制作 / 08425 VLA-Tug 校准弃权边界，备选转正），各重做一次后过视觉 QA；08895/08698/09355 与既有画报重叠落选。无 correction（三处附录发现均在 Sol 已标缺口内，收窄记入 SOURCE.md）。见 selections/selection-012.md。累计 46 张。

## 2026-11-12 18:17 巡检班

- 新增：12 篇（inbox/2026-11-10-0914，ingest.py 入库→queue/2026-11-10-1750，材料 12/12）。
- L1：inc-l1-12 12/12（to_l2 10，out_of_scope 2）。L2：inc-l2-12 10/10。**7 篇 P3/confirmed/to_l3**；12885 pending_material（仅摘要）；10510 pending_experiment（TEST 参与模型选择）；1 篇 confirmed/park。
- 漏检抽查：名额 1（预算 10×10%）但池 0 → 欠账 ~0.6+1→~1.6 滚存。seed=20261115。
- to_l3 池：+7。

## 2026-11-13 每日 Opus 判断（第十三期选题）

- selection-012 后新增 confirmed P3：7 篇 ≥3 → 第十三期选题。终选 2 篇（12177 Embodied First Exam 特权状态差距 / 12409 可达性标注双手规划），各重做一次后过视觉 QA；第 3 席按证据标准空缺。11688 同族去重、11509 记忆槽饱和（RSI 已制）、10748 边界归 RSI 卡。无 correction（12177 同跑 28/30 计数差异、12409 Table III 校验器逐次正确率均记 SOURCE.md 收窄）。见 selections/selection-013.md。累计 48 张。

## 2026-11-13 12:17 巡检班

- 新增：7 篇（inbox/2026-11-11-0912，queue/2026-11-11-1751，材料 7/7）。
- L1：inc-l1-13 7/7（to_l2 6，out_of_scope 1）。L2：inc-l2-13 6/6。改判 1 篇 P2→P3（12983）。**3 篇 P3/confirmed/to_l3**；13161 pending_material（仅摘要）；13034、12958 pending_experiment（缺归因对照）。
- 漏检抽查：名额 1（预算 6×10%）但池 0 → 欠账 ~1.6+0.6→~2.2 滚存。seed=20261116。
- to_l3 池：+3。

## 2026-11-14 每日 Opus 判断（第十四期选题）

- selection-013 后新增 confirmed P3：3 篇 ≥3 → 第十四期选题。终选 2 篇（13039 Robo-MLT 步进指针 / 14115 LEASH 安全层），各重做一次后过视觉 QA；12983 证据不足以支撑画报（Sol 已标注大部分缺口，不改档）。无 correction（14115 的 3312/143 与表 3 计入 gate 变体后吻合；13039 恢复触发器置信区间重叠已记 SOURCE.md）。见 selections/selection-014.md。累计 50 张。

## 2026-11-15 08:43 每日 Opus 判断

- selection-014 后新增 confirmed P3：0 篇 <3 → 跳过（12983 已落选）。隔夜收集 +12 待 12:17 巡检班。

## 2026-11-15 12:17 巡检班

- 新增：12 篇（inbox/2026-11-13-0914，queue/2026-11-13-1753，材料 12/12）。
- L1：inc-l1-14 12/12（to_l2 10，out_of_scope 2）。L2：inc-l2-14 11/11（含补抽 14834，欠账 2.2 清偿 2）。改判 1 篇 null→P2（16487）。**8 篇 P3/confirmed/to_l3**（逐篇见批次）；16487、16632 pending_experiment/to_l2 留队。抽查 14834 维持排除，漏检改判 0。
- to_l3 池：+8。

## 2026-11-16 每日 Opus 判断（第十五期选题）

- selection-014 后新增 confirmed P3：8 篇 ≥3 → 第十五期选题。终选 2 篇，**1 张 ready**（16246 H2E：成功会话改写为 VLA 训练标签，3189 未见场景 35.0→44.9，严格对照取 Table 4）；**15651 内容核对通过但重做一次后视觉 QA 仍不过（页底溢出/标签压行），按规范不发布**，失败版仅存本地待用户决定是否追加修复。16009 与 01560 同判去重、16872 单次开发运行、15964 未具名基线、16671 仅符号重放、15317/15093 范围落选。无 correction（4 处收窄记 SOURCE.md）。见 selections/selection-015.md。累计 51 张。

## 2026-11-17 08:43 每日 Opus 判断

- selection-015 后新增 confirmed P3：0 篇 <3 → 跳过（15651 仍为 QA-fail 留存本地待用户决定）。

## 2026-11-18 08:43 每日 Opus 判断

- selection-015 后新增 confirmed P3：0 篇 <3 → 跳过（15651 仍 QA-fail 留存本地）。隔夜收集 +11 待 12:17 巡检班。

## 2026-11-18 12:17 巡检班

- 新增：11 篇（inbox/2026-11-16-0846，ingest.py 入库（arXiv 限流 4 分钟退避成功）→queue/2026-11-16-1758，材料 11/11）。
- L1：inc-l1-15 11/11（全 assessed，to_l2 11，needs_material 1：17598）。L2：inc-l2-15 11/11。改判 4 篇 P2→P3（17394/18026/18176/18298）。**6 篇 P3/confirmed/to_l3**（逐篇见批次）；17598 pending_material（X-Nav 高层 planner 未确认 LLM/VLM 在环）、18346 pending_material（SR>GR 与指标定义矛盾）、17549/18026/18359 pending_experiment。
- to_l3 池：+6。

## 2026-11-19 执行方式变更记录

- 用户指示：Opus 5.5 停用，日班 selection/Reel 改由 6.1 Sol 执行（2026-11-19 起）。Embodied selection-016 原派发因网关 ECONNREFUSED 失败（无部分输出），改派 model=sonnet 重跑。

## 2026-11-20 每日 Sol 判断（第十六期选题，Sol 执行）

- selection-015 后新增 confirmed P3：6 篇 ≥3 → 第十六期选题（6.1 Sol 执行，Opus 5.5 已停用）。终选 3 篇（17566/18298/18562），**三张均在唯一一次重做后视觉 QA 仍不过（图注/文字越界），按规范 0 发布**，ready 维持 51；失败稿仅存本地待用户决定。无 correction。见 selections/selection-016.md。

## 2026-11-20 00:17 巡检班

- 新增：7 篇（inbox/2026-11-17-0849，ingest.py 入库→queue/2026-11-17-1800，材料 7/7）。
- L1：inc-l1-16 7/7（全 assessed，to_l2 7）。L2：inc-l2-16 7/7。改判 2 篇 P2→P3（20676/19081）。**5 篇 P3/confirmed/to_l3**（逐篇见批次）；20676 pending_material（缺 §VI 恢复机制）、19274 pending_experiment（缺链接干预独立对照）留队。
- to_l3 池：+5。

## 2026-11-18 18:17 patrol (glm-5.3)
- Digest 74b83d0 (+8 candidates): ingest 8 → L1 inc-l1-17 (7 assessed, 0 OOS; 2611.23070 listed twice in raw but deduped by unique arxiv id)
- L1→L2: 7 to_l2 → L2 inc-l2-17 (7/7): 4 P3/confirmed/to_l3 (22138 RoboTeam 结构无差异感知瓶颈主导、22295 相似度≠效用、22761 配置层攻击、23070 PAIR 家务机器人 VLA 0% 任务成功)；22132 P2/pending_method/to_l2 材料补核；21958 P3/pending_material/to_l2 真机数据待补
- 抽查: seed 20261118 → 2611.22291 复核维持 P2/park
- 池 to_l3 +4 → 2+4 = 6（19081、19952、22138、22295、22761、23070）

## 2026-11-19 00:17 patrol (glm-5.3)
- 查新：refs/lists pins 三仓差分均 none；无新 inbox。
- 补做：2611.22584 InteractVLA L1+L2（18:17 班 prompt 传输损坏漏做）→ L1 inc-l1-18（assessed/high/to_l2，P3 pending_method）→ L2 inc-l2-18（P3/confirmed/to_l3；K107 卡 challenged_with_evidence，几何引导在语言编辑失效处生效；2 partial：骨干单一、RSI 分离协议未披露）。
- 池 to_l3 +1 → 7（19081、19952、22138、22295、22584、22761、23070）。

## 2026-11-20 12:17 patrol (glm-5.3)
- Digest f2a4319 (+12 candidates): ingest 12 → L1 inc-l1-19 (10 to_l2, 1 park ROAM P2/pending_material, 1 OOS JARVIS exclude)
- L2 inc-l2-19: 5 P3/confirmed/to_l3 (25179 SimAudit checker审计, 26196 EmbodyAgent 后训练栈, 26376 UniCraft 跨体契约, 26414 ZeroVLN 升档, 26613 AgentRoboCritic 动作级归因); 5 P2/confirmed/park
- 抽查 seed 20261120 → 2611.25005 复核维持 P2/park (audit_sample)
- 池 to_l3 (7d) = 10 - 3 已发布 + 5 = 12

## 2026-11-28 补班（会话 11-23～11-28 中断；执行模型 glm-5.4[1m]）

- 入库 29 篇（inbox/2026-11-19-0850 未入库部分 5 + 11-24-0904 13 + 11-26-0912 11；另有 3 条旧文更新 update_of 跳过），corpus 1560→1589，queue/2026-11-28-1416；L1 材料 27 abstract_intro + 2 abstract。
- refs/lists 查新：差分脚本 id 过滤正则自 11-19 起写错恒为空，本班修正后重算，无未入库 id。
- L1 inc-l1-20（29 篇：to_l2 27 / park 1 / exclude 1——2611.34914 无 LLM/VLM harness 在环）。
- L2 inc-l2-20（15）/ 21（13）：to_l3 14、park 10、to_l2 4。L2 推翻 L1：2611.31201、2611.33144、2611.34675 P2→P3。
- 补材料复核 inc-l2-22（2611.31201、2611.34778，读未截断全文 research/fulltext/<pid>.full.txt）：均转 P3/confirmed/to_l3。
- 本班 L2 终态（28 篇）：to_l3 16、park 10、to_l2 2（2611.29377、2611.30111 无 HTML 版仅摘要）。
- 漏检抽查：seed 20261128，名额 2，池 1，抽中 2611.34115（维持 P1/vertical_port，无漏检）；欠账 1 滚存。
- 当日池 to_l3（7 天窗口）= 16；老积压 44。

## 2026-12-01 patrol + day shift (glm-5.4[1m])
- Digest c59ca30 (+12 candidates): ingest 12 → corpus 1589→1601 (queue/2026-12-01-1417; arXiv 429/503 退避 6 次后成功); L1 inc-l1-21 12/12 (全 to_l2)
- L2 inc-l2-23 (6): 4 P3/confirmed/to_l3 (36868 门控 RSI, 37676 RALLY, 38435 ReflexMem, 39194 ATLAS); 35981 P2/park; 39306 P2/pending_experiment/to_l2
- L2 inc-l2-24 (6): 5 P3/confirmed/to_l3 (39595 harness-only RSI 六级量表, 40563 CaAP, 40568 LabApprentice, 40769 RoboVerify, 41846 Harness²); 39655 P2/park
- 抽查 seed 20261201：名额 1、池 0 → 欠账 1 滚存
- Day shift selection-025: 2611.30957 SayDo 发布 (对 27350 同题破例；ready 73→74)
- L2 inc-l2-25 (6): 2 P3/confirmed/to_l3 (01109 TouchMem-SkillOpt, 01893 KARD P2→P3 Q1 升 measured_own); 00846/01225/01281 P2 park; 02290 GigaEvo-Robotics P2/park (维持 open_failure 非 vertical_port；抽查篇, audit 维持)
- Day shift selection-026: 36868/37676/41846 发布 (ready 74→77); C-026-1 (40563 CaAP q4 partial→fits) 修订落档

## 2026-12-03 patrol + day shift (glm-5.4[1m])
- Digest c14464f (+12 candidates): ingest 12 → corpus 1613→1625 (queue/2026-12-03-1345); L1 inc-l1-23 12/12 (11 to_l2, 1 park 03411)
- L2 inc-l2-27 (6): 2 P3/confirmed/to_l3 (02981 ANCHOR 导航 harness, 03729 带验证的纠正重规划); 03077 P2→P1/vertical_port (LLM 域 OPD 逐字移植); 02952 P3/pending_experiment/to_l2; 03276/03777 P2 park
- L2 inc-l2-28 (6): 1 P3/confirmed/to_l3 (03306 冻结 VLM 自导探索); 02557 Neso / 02930 CaP-X 审计 P3/pending_experiment/to_l2; 03411 USDCraft v2 P2/park (B 类边界收录，抽查 P1→P2); 04008 Cog-WM P1/park; 04330 StageCraft P2/park
- 抽查 seed 20261203 → 2612.03411 改判 P1→P2（留出物体收益与模块消融成立），仍 park

## 2026-12-04 patrol + day shift (glm-5.4[1m])
- Digest f28f896 (+12 candidates): ingest 12 → corpus 1625→1637 (queue/2026-12-04-1349, arXiv 超时退避 1 次后成功); L1 inc-l1-24 12/12 (全 to_l2)
- L2 inc-l2-29 (6): 2 P3/confirmed/to_l3 (04415 InSync 回合级信用分配, 04896 PAT VLA×编排器共训); 05002 ManipISA / 05163 EviPilot P2→P3 (pending_experiment / pending_material, to_l2); 05107 HandoffSelect P2→P1/park (仅单任务); 05148 CARE-VLA P2/park
- L2 inc-l2-30 (6): 2 P3/confirmed/to_l3 (05553 3DWorld-Nav World-as-Interface, 06252 Agentic Data Curation 教师-学生差距); 05648 四阶段轨迹诊断 / 05833 ADLIB P3/pending_material/to_l2; 05579 Agentic TPO P2→P3/pending_experiment/to_l2; 05836 WET-OP Bench OOS exclude (被评对象仅 VLA/WAM, 无 harness 在环)
- 抽查 floor(10%×12)=1，池 0 → 欠账 1 滚存
- Day shift selection-028: 03306 冻结 VLM 自导探索 / 03729 ActiveMoMa 发布 (ready 80→82)

## 2026-12-07 patrol + day shift (glm-5.4[1m])
- Digest 21b9163 (+12 candidates): ingest 12 → corpus 1637→1649 (queue/2026-12-07-1345); L1 inc-l1-25 12/12 (11 to_l2, 1 OOS 07016 EleNav 动作分块模仿策略无 LLM 在环)
- L2 inc-l2-31 (6): 3 P3/confirmed/to_l3 (06958 物体指代条件化, 07080 噪声诊断+预注册嫁接门控, 07435 AgentHOI); 06597 / 06747 / 07934 Cléo P2 park
- L2 inc-l2-32 (5): 2 P3/confirmed/to_l3 (06920 时钟作为唯一切换量, 07064 STOP 审计 尺度误差 129→20); 06860 P3/pending_material/to_l2 (Table 4/5/§4.5 截断); 06775 RSI 调查 OOS exclude (survey); 07980 AOPSI OOS exclude (纯策略权重训练, 无 LLM/VLM 在环)
- 抽查 floor(10%×11)=1，池 0 → 欠账 1 滚存
- Day shift selection-031: 当日池 9（无新进 L2）→ 单席派发, 结果见 selections/selection-031.md

## 2026-12-08 patrol (glm-5.4[1m])
- Digest d10c2cf (+12 candidates): ingest 12 → corpus 1649→1661 (queue/2026-12-08-1345); L1 inc-l1-26 12/12 (11 to_l2, 1 park 09613 AeroPilot vertical_port P1)
- L2 inc-l2-33 (6): 2 P3/confirmed/to_l3 (08956 LoopVLN, 10332 Code as DAgger); 08756 SteeringRSI P3/pending_material/to_l2; 11024 R²SI P3→P2/incremental/park; 08766 Social Harness P2→P1/misfit/park (VLM judge 未经人工校验); 10357 CARIO P2/park
- L2 inc-l2-34 (6): 3 P3/confirmed/to_l3 (10501 e2RUA, 10533 ToaSt, 09771 WiLingo-Nav); 08595 Mira P3/pending_experiment/to_l2 (混策交接未隔离); 08837 RoboEden P2→P3/pending_experiment/to_l2 (98.6% 在练习所用重建场景上); 09613 AeroPilot 抽查维持 P1/park
- 抽查 seed 20261208 → 2612.09613 维持 vertical_port/P1/park，无漏检

## 2026-12-09 patrol + day shift (glm-5.4[1m])
- Digest e24e2a9 (+12 candidates): ingest 12 → corpus 1661→1673 (queue/2026-12-09-1344); L1 inc-l1-27 12/12 (全 to_l2)
- L2 inc-l2-35 (6): 2 P3/confirmed/to_l3 (27182 TRIP 同 agent turn-based 对照把差异隔离到 tripwire XR 31.0→38.7%, 真机干扰 25/40 对 5/40; 13474 CoEvoDAgger 不完美教师需搜索 81.8→11.2%, Full-Takeover 损害保持 33.0 对 41.5); 12448 Kinex P3/pending_material/to_l2 (缺 §4.2; 零样本对比整 harness 对整 harness, 稳定收益是成本 2.4–4.8×——RSI 仓同篇判 P1 vertical_port, 归属待对齐); 13193 Robota-RSI P3→P2/incremental/park (340 回合面板即开发面板, 无留出; 与 11024 对照非 vertical_port); 12633 HexaShell 扩展 P2/park; 13580 FlashRUA P2→P1/local/park (Clock-Only 5/10 且墙钟最短)
- L2 inc-l2-36 (6): 2 P3/confirmed/to_l3 (12911 盲重规划 vs 硬选择 配对差 12 区间不含零; 13239 PhysGuide 去数值估计 68.00→23.50); 11870 AeroLab P3/pending_material/to_l2 (结果章 §6–7 未缓存); 12095 P3/pending_experiment/to_l2 (整包比较无"只拒绝不搜索"臂); 13192 P3/pending_material/to_l2 (真机图如何构建未缓存); 12919 PreFlight P2/park (同检查点配对 +1/125 处于重跑噪声第 70 百分位)
- 抽查 floor(10%×12)=1 但 park/P1 池 0, 欠账 1 滚存; L2 席一次误写 .part 临时文件已即删

## 2026-12-10 patrol + day shift (glm-5.4[1m])
- Digest 2482378 (+11 candidates, 2 updates): ingest 11 → corpus 1673→1684 (queue/2026-12-10-1344); L1 inc-l1-28 11/11 (全 to_l2)
- L2 inc-l2-37 (6): 1 P3/confirmed/to_l3 (14378 DaP 同一 Claude Opus 5.5 同一接口下唯一差别是接触片段 40/50 对 9/50; 程序先在评测任务上真机精炼); 13848 APE P3/pending_experiment/to_l2 (+17.1pp 恢复用规则技能库, 诊断贡献未隔离); 14377 MobileRUA P2/park (非 vertical_port: 可达性/跨房间/双臂为新约束; 但跨系统增益与骨干差混在一起); 14682 PACE P3→P2/incremental (阶段索引 replay 与均匀 replay 持平 151 对 150); 14496/14929 P2 park
- L2 inc-l2-38 (5): 3 P3/confirmed/to_l3 (13899 CaP-Safe 安全分降 28/32% 远大于任务完成降 11/15%; 15093 RoboLive 目标接地单独切换 运动物体 32.3% vs agentic 基线 0; 15228 RoboExam 同预算有无预测 +1.33pp CI 含零——与池内 10501 e2RUA 共用同一套件, 供去重); 15352 Robot Daily Exam P3/pending_experiment/to_l2 (跨日自我改进未隔离, 每配置一次 10 天运行; 跨仓 RSI 侧 pending_material); 15479 RobotArena∞360 → out_of_scope/exclude (被评对象 6 个 VLA 策略无 harness 在环, 按 2612.05836 同口径)
- 抽查 floor(10%×11)=1 但池 0, 欠账累计 2
- Day shift selection-034: 当日池 10 篇, 进行中

## 2026-12-11 patrol + day shift (glm-5.4[1m])
- Digest 52b645a (+12 candidates, 2 updates): ingest 12 → corpus 1684→1696 (queue/2026-12-11-1415); L1 inc-l1-29 12/12 (11 to_l2, 1 park 15907 Prompt2Fly vertical_port/asserted); arXiv 429 并行入库失败 → 串行后一次通过
- L2 inc-l2-39 (6, 含抽查 15907): 1 P3/confirmed/to_l3 (16165 同规划器同预测器下去图记忆对照 + 十次种子重跑); 15907 Prompt2Fly 抽查改判 P1→P2/open_failure/park (L1"无成功率数字"不成立: Table II 38 提示×9 模型, Table III 真机 28 次 20 成功; 人在环监督与安全约束构成约束改变; 无对照故 incremental); 16041 P3→P2/pending_material/to_l2 ("GPC 21.4%"实为 SIMPLE 已发表数字); 16223 needs_material/to_l2 (缓存仅摘要); 16866 P3/pending_experiment/to_l2 (主比较未固定模型: 基线 Qwen3-VL-4B vs gpt-6-astra; K101 challenged_with_evidence); 16723 P2/park (有同栈 SF-NBV 同模型对照 34.00 对 50.50, 仍 incremental)
- L2 inc-l2-40 (5): 4 P3/confirmed/to_l3 (16912 CodeScaff 从零 RL 0.0% 对加脚手架 97.9%/91.6%、DAgger 84.2% 对 BC 60.7%; 17072 有无技能同 agent 同预算 sim-to-real 30.0→89.4%; 17172 RCR 同数据同配方对照 重复循环率 12.7/35.8→0.4/3.3; 17324 PhysHow 物理通过 58.3→91.7%); 16456 P2/park (头条效率来自不含 OVL 的快慢框架)
- **lead 范围裁定 (12-11)**: 16912 CodeScaff 收录范围内——coding agent 写的脚手架程序是监督链起点、学生从特权 RL 教师蒸馏, 对应 EVIDENCE"用教师轨迹训练学生"与 K503/K708, 区别于全链无 LLM/教师为脚本的 05836/15479/07980; 17324 PhysHow 按 B 类边界收录 (lead 12-07 先例), 保留项: G/C/Φ/场景采样/专家全由同一 agent 编写, 34 环境的审计=agent 所写检查的程序化复算 + GPT-6 Astra 换序视觉判定、论文自述无人工检视——C-037-1 修订后不再视为独立审计, 能力主张收窄为"可规模化合成通过自动验收的环境"
- 抽查 seed 20261211 抽中 15907 (park 池唯一篇): L1 漏检 1 处 (Q1 asserted 应为 measured_own; vertical_port 应为 open_failure), 改判 P1→P2 仍 park; 欠账累计 3
- 本班 6 个子任务 09:45–12:17 运行中断无回执 → L2 四批原样重派、日班两席半成品由接手席收尾
- Day shift selection-035 (9725be9): 14378 DaP / 15093 RoboLive / 13899 CaP-Safe 发布 (ready 96→99); 15093 前席三处"渲染前修正"未回填脚本→判 fail 重做 1 次后过; RoboExam/CoEvoDAgger/LoopVLN/e2RUA 落选

## 2026-12-12 patrol + day shift (glm-5.4[1m])
- 12-11 18:17 → 12-12 06:17 四班无 collect 提交、差分 0; inbox_unique=220, corpus 1696
- 当日池 12 篇 → Day shift selection-036 (54d88c3): 前席上下文耗尽中断 (留 17072 半成品、16912 仅渲染成品、/tmp 另有 17172 草稿)、接手席收尾; 发布 17072 OpenSauce / 16912 CodeScaff / 17172 PyRUA-Coder 1.0 (ready 99→102); 17072、16912 各重做 1 次 (对比度项首检不过), 17172 首检即过; SafeHive/PhysHow 首读落选; RoboExam 第 2 次、CoEvoDAgger 第 3 次、LoopVLN 第 4 次、e2RUA 第 4 次、Genie/AgentHOI 第 5 次、LabApprentice 第 11 次让位

## 2026-12-13 patrol + day shift (glm-5.4[1m])
- 12-12 12:17 → 12-13 06:17 四班无 collect 提交、差分 0; inbox_unique=220, corpus 1696
- 当日池 9 篇 (全部为再评估篇: 16165/17324 首读落选, 15228 第 2 次, 13474 第 3 次, 10501/08956 第 4 次, 06958/07435 第 5 次, 40568 第 11 次) → Day shift selection-037 (1101669): 入选 0 / 发布 0 (不凑数); 缓存与批文件自 036 未变、无 v2、无新 L2, 逐篇重读无一篇出现能解除上期让位理由的新读数; 记 C-037-1 (17324 PhysHow: §4.1 审计由 agent 所写检查的程序化复算 + GPT-6 Astra 换序视觉判定组成、论文自述无人工检视, L2 记成"独立于合成回路的作者审计"与原文不符, 待 Sol 单篇修订); ready 102 不变
- C-037-1 (17324 PhysHow): §4.1 审计实为 agent 所写检查的程序化复算 + GPT-6 Astra 换序判定、无人工检视; 旧 L2 缓解项"独立于合成回路的作者审计"撤回, 能力主张收窄; q4 fits / P3 / confirmed / to_l3 维持 (受控对照隔离了验证回路对自动验收通过率的效应 58.3→91.7); 升/降判触发条件写入 biggest_gap

## 2026-12-14 patrol + day shift (glm-5.4[1m])
- Digest 21e9c01 (+12 candidates): ingest 12 → corpus 1696→1708 (queue/2026-12-14-1346); L1 inc-l1-30 12/12 (全 to_l2)
- L2 inc-l2-42 (6): 1 P3/confirmed/to_l3 (18240 从检查点执行全部后续的审计, 公开最优=物理上限时三模型在 63 可达布局发出 22/16/19 个死首命令, 同预算配对 +13.0pp [6.0,19.9], 布局集 16/128/72 不相交); 17877 ViewFly P3→P1/vertical_port (MSGNav/SoraNav 已在地面建立"可见视点作目标", 空中只改执行器与尺度); 18174 ZETA-NAV P2→P1/vertical_port (作者自述不确定性触发查询已用于 LLM 任务规划, 六地图 150/150 饱和); 17522 P3→P2/asserted/incremental (作者自述与已发表参考的差距 not apples-to-apples); 18131 VENOM P2/pending_material/to_l2 (全文无实验数字); 18627 Lento 1.0 P3→P2/to_l2 (倒 U 形只测偏差臂, 实时 RUA 同条件先前工作 2612.17172 已交付且更高)
- L2 inc-l2-41 (6 + legacy 17223): 4 P3/confirmed/to_l3 (19034 冻结 VLA+直接控制备份 agent RoboCasa365 53.8→71.4、真机 12→94——L3 应写"监控仍弱、直接控制是主杠杆"; 17848 RCS×交还指令 把全程接管 83%→20%; 18192 CoGrow 判 A 类 assessed 但三分之二证据来自游戏, L3 按具身分量权衡; 17223 918 次运行仿真器终态读出: PASS 86 次中 84 次损坏/篡改、49 次推坏仅 1 次报告——作者自述 CI 过窄); 18043 RePract P3/pending_material/to_l2 (留出划分成立, 自适应生成器无固定/随机对照); 18284 P2/park (接口阶梯增益主要来自四视角观测); 18668 Thinker-RSI P2/park (Q1 升 measured_own 但 RSI 只在 2 任务×10 试验, 成本 2.5× token; Emb 侧不判 vertical_port)
- 抽查 floor(10%×12)=1 但池 0, 欠账累计 4; legacy high 17223 (12-13 起) 本班取用
- Day shift selection-038 (cd0c659): 发布 17324 PhysHow (新读数=C-037-1 rev1; 边界栏按修订口径写明验收检查由同一 agent 编写、审计无人工检视、能力主张=通过自动验收的环境合成) 与 13474 CoEvoDAgger (第 5 次评估入选: 问题与轴——不完美教师、整段接管伤保持、learner 在环、可逆树/交还——与 033-3 不同, 库内"保持/遗忘"轴 0 张); 各重做 1 次; ready 102→104。注: 巡检 commit 2859676 的不带路径 git commit 把日班席当时已暂存的 PhysHow 四文件 (r8 版) 带入, 日班 commit 只含其 r9 复跑改动; 成品内容不受影响。教训: 巡检提交必须 git add 显式路径后再 commit, 不能裸 git commit。

## 2026-12-15 → 12-17 outage + recovery (glm-5.4[1m])
- 12-15 06:17 ET 会话 native compaction 后 run_code 工具丢失; 12-15 06:17 → 12-17 06:17 共 12 班巡检 + 2 班日班无法执行; 期间未做任何写操作
- 12-17 08:45 经 REA capture_process_scenario 恢复: ff 拉齐, 差分 fresh 36
- 入库 +36 → corpus 1708→1744 (queue/2026-12-17-1356, rc=0); L1 材料已切 inc-l1-31 (36: abstract_intro 34 / abstract 2); **L1/L2 提取待子代理能力恢复**; 12-15/16/17 日班空过 (池 10: 19034/17848/18192/17223/18240 为 12-14 新进, 16165/15228/10501/08956/40568 为再评估篇; 12-14 批 12-21 滑出窗口)

## 2026-12-18 day shift (glm-5.4[1m])
- 当日池 6 篇 (19034/17848/18192/17223/18240 为 12-14 新进, 16165 为再评估篇) ≥3 但**无法执行**: run_code 自 12-15 仍缺失, 无法派制图 Subagent; 非选题判断。池内 5 篇 12-21 滑出 7 天窗口; 工具恢复后优先补做 (12-14 新进 5 篇为首读)
- Digest 560dade (+12 candidates, 2 updates): ingest 12 → corpus 1744→1756; L1 材料已切 inc-l1-32 (12); L1 提取待子代理能力恢复

## 2026-12-19 day shift (glm-5.4[1m])
- 当日池 5 篇 (19034/17848/18192/17223/18240, 均 12-14 新进首读, 12-21 滑出窗口) ≥3 但**无法执行**: run_code 自 12-15 仍缺失, 无法派制图 Subagent; 非选题判断, 连续第 3 天。L1 积压 48 篇待子代理

## 2026-12-20 day shift (glm-5.4[1m])
- 当日池 5 篇 (19034/17848/18192/17223/18240, 均 12-14 新进首读, **12-21 滑出窗口**) ≥3 但**无法执行**: run_code 自 12-15 仍缺失, 无法派制图 Subagent; 非选题判断, 连续第 4 天。若明日工具仍未恢复, 这 5 篇 P3/confirmed/to_l3 将滑入老积压 (不删除、可由编辑酌情纳入)。L1 积压 48 篇待子代理

## 2026-12-21 day shift (glm-5.4[1m])
- 当日池 5 篇 (19034/17848/18192/17223/18240, 12-14 批) 仍在 7 天窗口内 (今日最后一天) ≥3 但**无法执行**: run_code 已回但 subagent/bash 绑定缺失, 无法派制图 Subagent; 连续第 5 天, 非选题判断。明日滑入老积压。L1 积压 48 篇待子代理

## 2026-12-22 day shift (glm-5.4[1m])
- 当日池 0: 12-14 批 5 篇 (19034/17848/18192/17223/18240) 今日滑入老积压 (backlog 65→70), 仍为 P3/confirmed/to_l3、未发布; 因 subagent 绑定缺失连续 5 个日班未能制图, 非选题判断——工具恢复后建议由编辑酌情纳入补做。L1 积压 48 篇待子代理

## 2026-12-23 day shift + patrol (glm-5.4[1m])
- Digest bd6a86d (+12 candidates, 10 updates): ingest 12 → corpus 1756→1768; L1 材料已切 inc-l1-33 (12); 当日池 0 → 日班跳过; L1 积压 60 篇待子代理 (subagent/bash 绑定仍缺)

## 2026-12-24 day shift + patrol (glm-5.4[1m])
- Digest 8cc01fe (+12 candidates, 2 updates): ingest 12 → corpus 1768→1780; L1 材料已切 inc-l1-34 (12); 当日池 0 → 日班跳过; L1 积压 72 篇待子代理 (subagent/bash 绑定仍缺)

## 2026-12-25 day shift + patrol (glm-5.4[1m])
- Digest 346d69b (+12 candidates, 1 update): ingest 12 → corpus 1780→1792; L1 材料已切 inc-l1-35 (12); 当日池 0 → 日班跳过; L1 积压 84 篇待子代理 (subagent/bash 绑定仍缺)

## 2026-12-26 day shift (glm-5.4[1m])
- 无新 collect; 当日池 0 → 日班跳过; L1 积压 84 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 12 天)

## 2026-12-27 day shift (glm-5.4[1m])
- 无新; 当日池 0 → 日班跳过; L1 积压 84 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 13 天)

## 2026-12-28 day shift (glm-5.4[1m])
- 无新 collect; 当日池 0 → 日班跳过; L1 积压 84 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 14 天)

## 2026-12-29 day shift + patrol (glm-5.4[1m])
- Digest def0cd3 (+12 candidates, 5 updates): ingest 12 → corpus 1792→1804; L1 材料已切 inc-l1-36 (12); 当日池 0 → 日班跳过; L1 积压 96 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 15 天)

## 2026-12-30 day shift + patrol (glm-5.4[1m])
- Digest 7693956 (+12 candidates, 1 update): ingest 12 → corpus 1804→1816; L1 材料已切 inc-l1-37 (12); 当日池 0 → 日班跳过; L1 积压 108 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 16 天)

## 2026-12-31 day shift + patrol (glm-5.4[1m])
- Digest cf1f3cd (+12 candidates, 1 update): ingest 12 → corpus 1816→1828; L1 材料已切 inc-l1-38 (12); 当日池 0 → 日班跳过; L1 积压 120 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 17 天)

## 2027-01-01 day shift + patrol (glm-5.4[1m])
- Digest 1899cc7 (+12 candidates, 1 update): ingest 12 → corpus 1828→1840; L1 材料已切 inc-l1-39 (12); 当日池 0 → 日班跳过; L1 积压 132 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 18 天)

## 2027-01-02 day shift (glm-5.4[1m])
- 无新; 当日池 0 → 日班跳过; L1 积压 132 篇待子代理 (subagent/bash 绑定自 12-15 缺失, 第 19 天)
