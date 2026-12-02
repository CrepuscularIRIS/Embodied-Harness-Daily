# QA — 2611.41846 Harness²（套盒装配图 + 图签）

## 版式

- 版式：套盒装配图。亚麻纸底（#f6f2ea，22px 点阵）＋深褐题头（#3a2a20）带黄铜底边（#b8862b）与方形"H²"章，右侧为**工程图签**（四格：八任务均值 / 三个插入任务 / 真机零样本 / 定位器中位误差）；§1 **套盒图**（外层虚线框包内层实线框：左侧三个决定卡 ①–③ 与回环、中间 takeover probe 判定盒、右侧内层三格工具盒）；§2 Table 1 八行工具分配表＋三条事实卡（红左边）；§3 Table 2 八任务点线图（空心榜单最佳 → 实心 Harness²，右侧倍数）＋均值行；§4 Table 5 消融分组条（三任务 × 五变体）＋Table 6 定位器精度七列表；§5 Table 3 真机表与 Table 8 从零建表；§6 深褐虚线边界框（边界 / 对读两栏）；双线页脚。
- 与近三期（023 航点 / 三区分离 / 跨模型错位，024 维修工单，025 具身梯度线路图）及在库其余 71 张均不同源：在库"嵌套 / 分层"母题有 2602.15875 分层栈、2611.23070 双层描边，均非"外层建内层"的嵌套框 + 判定盒；图签（工程图纸标题栏）为在库首次；点阵纸底与本季前两张（横线格 / 竖线格）不同；配色深褐 / 黄铜 / 鼠尾草 / 板岩蓝 / 赭 与前两张均不同。版式按"建 harness = 装配"设计。

## 渲染

- google-chrome 156.0.8078.79 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（`@page{size:1200px 1700px;margin:0}`，单页 900×1275.12 pt；pdftotext 文字层 5,521 字符，可提取"写不出来的就得练""69.0""97.6 / 95.2 / 95.2""52/55 → 14/55""0.5"等）。
- 字体：本机 Noto Serif / Sans CJK SC（document.fonts.check 均 true），未加载外部字体；PDF 文字层无 U+FFFD。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套（reel/qa-geo.js＋reel/qa-extra.js 注入副本、`--dump-dom` 取回）＋ /tmp/s026/qa3.js（overflowAny / SVG getBBox vs viewBox / SVG 内 text 相交 / 最小字号；背景矩形标 data-qa-bg 跳过）；reel/qa-blank.py；/tmp/s026/qa4.js（Range 字形矩形 glyphOut / spill / glyphHit 逐矩形判）；像素抽检。

## 生产期迭代（判 fail 前的产出调整，不计重做）

1. 渲 1：overH=293；图签与题头嵌套被 overlaps 误报（去 data-qa）；套盒图外层背景矩形未标 data-qa-bg 致全部 text 命中、三个决定卡两行说明字形盒相交 3.2px（行距 13px）、probe 盒行距 13→14px、内层工具说明过长外溢（缩句、两行）；消融图列头越出 viewBox、"—"标签与邻格数值相交（改为空白格 + 脚注）、图例与脚注相交；点线图刻度与图例同高（图例移底）。
2. 渲 2：overH=1263 —— .two 行内右卡无 flex、按内容宽度挤占左卡，Table 3 列宽塌缩成每格十余行；修为 `.two > .card { flex:1; min-width:0 }`。
3. 渲 3：overH=117；消融图列头 y=13 越界、"—"相交 → 列头 y=16、top 38、去"—"；Table 6 首列加宽到 27% 使行不折行。
4. 渲 4–7：overH 52 → 40 → 23 → 13：题头 .de 缩句、图签 .s 缩到两行、消融 cap 缩句、Table 5 迷你表与 GPU 图（本篇无）—— 本篇为消融条 base 172→162、脚注上移、边界条目缩句、章头 margin 3。
5. 渲 8：overH=0，但图签 .k/.v/.s 字形盒上下相交 2px（行盒紧贴）→ .k margin-bottom 1.5px、.v line-height 1.3 + 上下 margin；发现 `.tblock div` 误作用于内层 div 的 padding（改 `.tblock > div`）、kicker 折成两行（缩句）→ 题头 197→170。

## 视觉检查（首检 = 渲 8 之后）

- qa-geo：overW=0、overH=0，wide=[]；13 个 [data-qa] 块边界在画布内（mast 0–170 / ch1 173–201 / nest 205–414 / ch2 417–445 / tools 449–664 / ch3 667–695 / res 699–953 / ch4 956–984 / abl 988–1237 / ch5 1240–1268 / real 1272–1496 / ch6 1499–1527 / bound 1534–1660 / foot 1674–1693）。
- qa-extra：clipped=[]、overlaps=[]、fonts 均加载；overflowAny=[]。
- SVG：三幅 SVG（套盒 / 点线 / 消融）全部元素 getBBox 在 viewBox 内；text–text / text–line / text–rect 相交均为 0。
- Range 字形矩形：glyphOut=0、spill=0、glyphHit=0。
- qa-blank：content_bottom=3384/3400（99.5%），无 ≥60px@2x 空带。
- 像素抽检：题头 (58,42,32)=#3a2a20、黄铜带 (184,134,43)=#b8862b、纸底 (246,242,234) 与 CSS 一致。
- 最小字号 9.0px（消融条数值），正文 ≥9.1px。
- PDF：单页，文字层可提取。

## 终版

- BAD=0：无溢出 / 无裁切 / 无重叠（含 SVG 内几何相交与字形盒）/ 无页面级空白带 / 字体加载 / 单页 PDF。
- 判定：程序化实检通过（零重做；渲 1–8 为生产期迭代）；**pending_visual_qa**（未实开渲染图目检套盒图外层 / 内层框与三卡对位、图签四格可读性、点线图空心 / 实心点与倍数列对齐、消融条五变体分组）。计入本期发布（026-3）。

## 提交注意

- 可编辑源 `poster.html` 按仓库 .gitignore:193 `reel/*/poster.html` 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。
