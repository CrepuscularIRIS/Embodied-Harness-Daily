# QA.md — 2612.17172 PyRUA-Coder 1.0（poster 036-3）

- 执行模型：glm-5.4[1m]（无图像输入）。视觉 QA 方式＝程序化实检（DOM／像素／PDF 文本层／图内几何／实测对比度），未做人眼或视觉模型看图。
- 结论：**程序化实检通过、pending_visual_qa**。
- 成品：poster.png 2400×3400（1,452,397 B）、poster.pdf 900×1275.12 pt 单页（1,118,253 B）、poster.html（29,344 B，仅本地，不入库）。渲染：google-chrome 156.0.8078.79 无头打印（PDF）与 2 倍缩放截图（PNG），本机 Noto Sans CJK SC、Noto Sans Mono CJK SC 与 Noto Serif CJK SC，未加载外部字体。
- 重做：0 次（首检即过）。前席上下文耗尽中断，只留一份渲染过、没做首检的草稿，本席接手核对、订正并补 SOURCE.md 与本文件（见文末“接手核对”）。

## 首检项（终检 r1，2026-12-12 10:19 渲染）

| # | 检查 | 方法 | 读数 | 结果 |
|---|---|---|---|---|
| 1 | 数字表逐项对原文 | SOURCE.md 数字表 65 行逐行在 research/fulltext/2612.17172.txt 定位原句；成品上的数字回 Table 2、4、5、§2.3、§4.1–§4.3 逐格复核 | 65/65 定位到；成品数字逐格无误；接手后改正 3 处表述（见下） | 通过 |
| 2 | 标题与信息行 | 对照缓存首行 | “PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent”，arXiv 2612.17172v1，2026-12-10 | 通过 |
| 3 | DOM 溢出与裁切 | reel/qa-geo.js、reel/qa-extra.js（DSF1 与 DSF2） | overW 0、overH 0、clipped []、overlaps [] | 通过 |
| 4 | SVG 越界与文字出框 | qa3、qa4、qa7、svgw（DSF1/DSF2） | overflowAny []、svgOutOfViewBox []、svgTextHit []、glyphOut 0、spill 0、glyphHit 0；texts-in-box 39 处 textOutOfBox 0；viewBox/渲染宽 (1176,1176,1.000)、(404,404,1.000)、(1108,1108,1.000)、(646,646,1.000)、(406,406,1.000)、(332,332,1.000)；最小字号 9 css px（SVG 内 9–10.2） | 通过 |
| 5 | 文字行相交 | qa5（DSF1/DSF2） | lineHit 0（多行元素 13、行 38） | 通过 |
| 6 | 图内几何相交 | qa6：框–框、线穿框、多边形压框、文字压多边形 | boxBox 0、lineThroughBox 0、polyBox 0、textPoly 0（6 张 SVG） | 通过 |
| 7 | 题头与容器 | qa8、qa9、qa10（DSF1/DSF2） | headBox 0、headText 0、textFace 0、segText 0；boxOut 0、nowraps 0、elOutBlock 0；单行检查仅 h1 两行；容器溢出 [] | 通过 |
| 8 | 像素边距与空白带 | qa9b、px33、reel/qa-blank.py | 页边距上下左右各 12 css px、std 0；纸内内容左 0 / 右 0 / 上 0（题头通栏到纸边）/ 下 12 css px；纸色整行空带 ≥20px@2x 共 8 段，最长 40px@2x（＝20 css px，阈值 30）；qa-blank：无 ≥60px 空带，内容底 3351/3400；bound 底 1640 → foot 顶 1655，gapBoundFoot 15 | 通过 |
| 9 | 调色板与对比度 | qa9b＋实测“文字色×底色”（pairs.py） | 前 40 色中非调色板色最高 0.083%（阈值 0.22%）；调色板声明的颜色对最低对比度 5.35；成品上实际出现的 23 对“文字色×底色”最低 4.68（阈值 4.5） | 通过 |
| 10 | PDF 文本层 | pdfinfo、pdftotext、pdffonts、pdfbbox、pdfbbox2 | 1 页 900×1275.12 pt；文本 4,625 字符、FFFD 0；页外词 0（534 词，min xMin 34.5、max xMax 861.8、max yMax 1259.8/1275.1）；墨迹级词盒交叠 0（标点–标点相邻 13 对，不计）；字体仅 NotoSansCJKsc-Regular/Bold、NotoSansMonoCJKsc-Regular/Bold、NotoSerifCJKsc-Regular/Bold（内嵌子集） | 通过 |
| 11 | PDF 与 PNG 一致性 | qa9b 逐 120px 带、px33 细带 | 每 120 css px 带最佳竖向偏移 0–1 css px；细带最大偏移 2 设备像素（＝1 css px）；pdf-vs-png 平均绝对差 4.01 | 通过 |

## 事实修正（接手订正；通读导出文本并回查原文时发现，首检前）

1. 题头尺规标题“每一回合生成多少 token”→“每一轮生成多少 token”。原文是 per turn：PEAR 每个末端目标前约 3,000 token、PyRUA-Coder 每轮平均不到 200；海报里“回合”专指 episode，原题会把两个口径混在一起。
2. §01 (a) 面板“一个回合 = 一个末端目标 / 回合多，图像上下文越滚越大”→“一轮 = 一个末端目标 / 轮数多，…”；导语同步（§1：many slow turns）。
3. §03 小卡“每回合合生成 token 少 18–45 倍”→“每回合生成的 token 少 18–45 倍”（原文 per episode；“合”为笔误）。

## 迭代记录（本席一次渲染：r1 首检即过；本张重做 0 次）

- **接手时（前席草稿，只在 /tmp 的 draft 目录，未拷进仓库）**：09:54–09:57 做过三次预检（d3a / d3b / d3c），几何项全 0；但 09:58 的末次改动之后没有再跑预检（d3c 时 bound 高 145、页脚 1651–1673；终检 bound 高 149、页脚 1655–1677），也没有 SOURCE.md 与 QA.md。
- **r1（10:19:57，终检，含事实修正 1–3）**：全 0；实测对比度最低 4.68、非调色板色最高 0.083%，读数见上表。未再改动。

## 程序化实检查不到、留给视觉 QA 的项

- “批注页边本”版式里，边注是否靠近它所注解的那一段正文；§01 三栏示意中灰色推理条与代码行的深浅对比是否清楚。
- Table 2 逐层拆感知栈的四档热色格（越浅越低）在屏幕上是否分得清；负号与 Δ 列是否易读。
- 题头 token 尺规：≈3,000 与 <200 两条长度相差 15 倍，短条（按 1 px = 10 token 计不足 20 css px）是否仍看得见。

## 接手核对（前席上下文耗尽中断，本席接手收尾；2026-12-12）

- 前席留下：/tmp 下的第三张草稿（生成脚本、draft 目录里的成品、三次预检日志），仓库里没有这个目录。lead 的交接简报只列了前两张；本席通读草稿导出文本并回查原文后，认同所选的 2612.17172（同数据、同配方、只差注释的 SFT 对照，加 4 模型 × 4 档感知栈消融，主卡里 offline_harness_distillation 与 harness_native_rl 是薄卡），接手为 036-3，补写 SOURCE.md（数字表 65 行），做上文 3 处表述订正后渲染进仓库并首检。
- **数字复核**：成品上的数字（Table 4 两行九列；底座 → SFT → RL 的 20.0 / 52.5 / 61.2 与 23.3 / 48.6 / 57.1；循环率与判对率 43.0% → 56.1%、54.6% → 69.9%；Table 2 四行二十格与 Δ；Table 5 五行；88.5% / 80.6%；对 PEAR 五个基准都更高、每回合 token 少 18–45 倍；52–85%、13–66%、30–51%、10–25%）都是原文给出的数，逐格一致；Table 4 的“差值”一行是本席相减，海报表注已写明。标题对缓存首行，未缩写。
- **口径**：“轮”＝一次模型调用（turn），“回合”＝一个 episode；对 PEAR 的比较是完整系统对完整系统，不归因给注释。L2 的 K108 写 Table 2 回合数未给，原文同样未给——海报只写“不同配”，不写次数。
- **独立复跑**：把成品目录复制到 /tmp（REEL_DIR 指向副本，仓库文件不动），用同一套工具重跑——overW 0、overH 0、clipped []、overlaps []，与上文 r1 读数一致；由同一份 HTML 重渲染出的 PNG 与仓库里的成品逐字节相同，PDF 去掉 CreationDate / ModDate / 文档 ID 后逐字节相同（pdftotext 文本 16,782 字符相同）。
- 迭代记录自洽：r1（10:19:57）的渲染时间与读数和 /tmp/s036/qa/r1_2612.17172.txt 一致；前席 d3c（09:56:48）日志的块位见上，重做计数 0 次属实。
