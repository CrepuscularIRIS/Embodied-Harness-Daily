# QA.md — 2612.14378 DaP（poster 035-1）

- 执行模型：glm-5.4[1m]（无图像输入）。视觉 QA 方式＝程序化实检（DOM／像素／PDF 文本层／图内几何），未做人眼或视觉模型看图。
- 结论：**程序化实检通过、pending_visual_qa**。
- 成品：poster.png 2400×3400（1,249,143 B）、poster.pdf 900×1275.12 pt 单页（723,325 B）、poster.html（40,962 B，仅本地，不入库）。渲染：google-chrome 156.0.8078.79 无头打印（PDF）与 2 倍缩放截图（PNG），本机 Noto Sans CJK SC 与 Noto Sans Mono CJK SC，未加载外部字体。

## 首检项（终检 r1c，2026-12-11 09:17 渲染）

| # | 检查 | 方法 | 读数 | 结果 |
|---|---|---|---|---|
| 1 | 数字表逐项对原文 | SOURCE.md 数字表 44 行（1–43，含 35a）逐行在 research/fulltext/2612.14378.txt 定位原句；两条子卡引文对 research/patterns/sub/K106.md:17 与 research/patterns/conditions.json（code_policy_trial_revision F4） | 全部定位到；首检前改正 3 处表述（见下“事实修正”） | 通过 |
| 2 | 标题与信息行 | 对照缓存首行 | “Dataset as Policy: Generalizing Dexterity through Agentic Composition”，arXiv 2612.14378v1，2026-12-09 | 通过 |
| 3 | DOM 溢出与裁切 | reel/qa-geo.js、reel/qa-extra.js（DSF1 与 DSF2） | overW 0、overH 0、clipped []、overlaps [] | 通过 |
| 4 | SVG 越界与文字出框 | qa3、qa4、qa7、svgw（DSF1/DSF2） | overflowAny []、svgOutOfViewBox []、svgTextHit []、glyphOut 0、spill 0、glyphHit 0；texts-in-box 55 处 textOutOfBox 0；viewBox/渲染宽 (1088,1088,1.000)×3 | 通过 |
| 5 | 文字行相交 | qa5（DSF1/DSF2） | lineHit 0（多行元素 12、行 50） | 通过 |
| 6 | 图内几何相交 | qa6：框–框、线穿框、多边形压框、文字压多边形 | boxBox 0、lineThroughBox 0、polyBox 0、textPoly 0（3 张 SVG） | 通过 |
| 7 | 题头与容器 | qa8、qa9、qa10（DSF1/DSF2） | headBox 0、headText 0、textFace 0、segText 0；boxOut 0、nowraps 0、elOutBlock 0；单行检查仅 h1 两行（预算内）；容器溢出 [] | 通过 |
| 8 | 像素边距与空白带 | qa9b、px33、reel/qa-blank.py | 页边距上下左右各 12 css px、std 0；纸内内容左 30 / 右 29 / 上 13 / 下 11 css px；纸色整行空带 ≥20px@2x 共 13 段，最长 36px@2x（＝18 css px，阈值 30）；qa-blank：无 ≥60px 空带，内容底 3353/3400；bound 底 1639 → foot 顶 1657，gapBoundFoot 18 | 通过 |
| 9 | 调色板与对比度 | qa9b | 前 40 色中非调色板色最高 0.094%（全为抗锯齿混色，阈值 0.22%）；文字最低对比度 5.05 | 通过 |
| 10 | PDF 文本层 | pdfinfo、pdftotext、pdffonts、pdfbbox、pdfbbox2 | 1 页 900×1275.12 pt；文本 3,618 字符、FFFD 0；页外词 0（484→558 词，min xMin 31.5、max xMax 868.5、max yMax 1261.5/1275.1）；墨迹级词盒交叠 0；字体仅 NotoSansCJKsc-Regular/Bold 与 NotoSansMonoCJKsc-Bold（内嵌子集） | 通过 |
| 11 | PDF 与 PNG 一致性 | qa9b 逐 120px 带、px33 细带 | 每 120 css px 带最佳竖向偏移 0–1 css px；40 css px 细带最大偏移 2 设备像素（＝1 css px）；pdf-vs-png 平均绝对差 3.69 | 通过 |

## 事实修正（首检前，通读导出文本并回查原文时发现）

1. 导语“评测前 DaP 与基线各自在真机上生成并精炼任务程序”→“评测前 DaP 与 RAX 各自…”（§3.1 Evaluation 只说 DaP 与 RAX；π0.5 是微调）。
2. 图 D 卡头“agent 只做一次，之后机器人并行采集”原文无据→“DaP 自己的核实执行存成示范，教 π0.5 一个数据集没有的新任务”（§3.3）。
3. 读法栏原引“没有成功源轨迹的任务只能得 0”在卡片文件中查无原句→删；改为 K106 的 “primitives absent from data need new demos” 与 F4 的 “no member rewrites code on a real robot from real failures”。
4. 图 A 数据集框“评测场景与数据集不重叠”→“测试物体、场景与任务都不在数据集里”（§3.2 Comparison 原句口径）。
5. 图 A 卡头补全切分口径：两个时刻锚定切分、抓取片段含越线前的预整形、释放片段止于跌线（§2.2）。

## 迭代记录（三次渲染；首检 1 项未过 → 一轮修改 → 通过；本张已用掉 1 次重做额度）

- **r1a（09:08，首版）**：几何项全 0；**未过 1 项**——页脚上方纸色整幅空带 css 1496–1656（161 css px；@2x 322 px，阈值 30 css px）。另记：调色板缺 #b9b2a6（空格描边与章节引导虚线，占 0.244%，超 0.22%）；调色板里声明的颜色对 acc/accl 对比度 4.44（海报上并无该组合的文字，属声明多余）。
- **修改（一轮）**：图 A/B/C 高度 196→212、268→286、160→174 css px；图 D 卡内加“四条假设各由哪个测试例承担”条（§1、§3）；事实修正 1–5；调色板补 #b9b2a6、#faf8f2，删无实的 acc/accl 对。
- **r1b（09:15）**：gapBoundFoot 18、非调色板色最高 0.094%、对比度最低 5.05，其余全 0；qa-extra overlaps 报 1 条 ['figD','hyp']——新增条上的嵌套 data-qa 标记造成父子包含误报（非真实交叠）。
- **修改（同一轮内）**：去掉嵌套标记 data-qa="hyp"，版式与内容不变。
- **r1c（09:17，终检）**：全 0，读数见上表。未再改动。

## 程序化实检查不到、留给视觉 QA 的项

- 图 A 的示意力曲线（阈值 1 N、越过/跌破两个时刻）是否一眼可读；胶片条齿孔与四帧文字的观感。
- 橙（agent 补写／触觉适配／DaP）与青（片段／视觉对齐）两套强调色在不同读者屏幕上是否分得清。
- 图 C 点阵与右侧总数列、图 B 下排五步框内的断行是否自然。

## 接手核对（前席运行中断无回执，本席收尾；2026-12-11 12:20 起）

- 本席未改成品、未重渲染：poster.html / png / pdf 的 mtime 仍是 09:17，重做额度（前席已用 1 次）未动。结论维持 **程序化实检通过、pending_visual_qa**。
- **独立复跑**：把成品目录复制到 /tmp（REEL_DIR 指向副本，仓库文件不动），用同一套工具（run.sh / full.sh，google-chrome 156.0.8078.79）整套重跑一遍：overW 0、overH 0、clipped []、overlaps []、overflowAny []、svgOutOfViewBox []、svgTextHit []、glyphOut 0、spill 0、glyphHit 0、lineHit 0、boxBox / lineThroughBox / polyBox / textPoly 全 0、texts-in-box 55 处 textOutOfBox 0、headBox 0、headText 0、textFace 0、segText 0、boxOut 0、nowraps 0、gapBoundFoot 18、非调色板色最高 0.094%、对比度最低 5.05、PDF 1 页 900×1275.12 pt、文本 3,618 字符、FFFD 0、墨迹级词盒交叠 0、pdf-vs-png 平均绝对差 3.69——与上文 r1c 读数逐项一致。由同一份 HTML 重渲染出的 PNG 与 PDF 和仓库里的成品逐字节相同。
- **数字复核**：SOURCE.md 数字表 44 行逐行回缓存定位（π、集合记号、56{,}904 这类在缓存里是 LaTeX 写法，属写法差异，不算错）；40 / 50、9 / 50、0 / 50，逐例 9、4、9 / 10 与 10 / 10、8 / 10，22 / 30 为本席相加，56,904 / 99,320 / 55,423、28,993、59、300 小时、1 N、R^22 与 R^5（指尖法向力）、αk＝1 照搬示范、“flashing colored light” 均对；标题对缓存首行与 research/corpus.jsonl，未缩写。
- **改正 1 处（只在 SOURCE.md，不在成品）**：子卡引文 K106 的出处前席写作 research/patterns/sub/K106.md，该路径不存在；原句实际在仓库根 patterns/sub/K106.md:17，已改。
- **核对小注（不改成品）**：图 D 末格“π0.5：9 / 10，而且比 DaP 快（没有推理的停顿）”——“比 DaP 快”是原文 §3.3 的话，“没有推理的停顿”是本席对原因的解释（原文只说 DaP 的执行里 agent 推理时机器人空转、训练前剪掉了这些区间，没有明说这是变快的原因）；属措辞粗细，不是事实错误，留给视觉 QA 一并看。
- 迭代记录自洽：上文 r1a → 修改 → r1b → r1c 三次渲染的时间、读数与 /tmp/s035reel/scratch/ 下的 r1a / r1b / r1c 日志一致，重做计数 1 次属实。
