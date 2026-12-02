# QA — 2611.36868 Gated RSI（预登记台账 + 区间森林图）

## 版式

- 版式：预登记台账。淡暖纸底（#f6f3ec，22px 横线格）＋深青题头（#0f3b3a）带黄铜底边（#c9962b）与方形"预"章；右侧 2×2 大数卡（+7.3–8.7 / 8.4–15.5 / 严格−宽松 +0.9 / +16.8）；§1 五步回路（重抽 → 提议 → 训练 → 门 → 下一轮）＋五臂小表＋"🔒 封存测试"琥珀虚线卡；§2 **Table 1 区间森林图**（9 行 × Official 实心 / Fresh 空心，零线、预登记 +3 门槛虚线，右列 CI 数值）＋ Table 4 迷你表与"读法"卡；§3 两根 R0→R6 横条（严格门 −2.20 vs 无门 −13.80）＋深青引语卡含 Table 3 两行；§4 GPU 小时堆叠条（调参 / 执行）＋ SimpleVLA-RL 双柱（Official / Fresh）；§5 深青虚线边界框（边界 / 对读两栏）；双线页脚。
- 与近三期（023 航点 / 三区分离 / 跨模型错位，024 维修工单，025 具身梯度线路图）及在库其余 71 张均不同源：在库区间类母题只有 13039"七配置点区间图"与 41857"区间数轴"（单变量点区间），本篇以 18 个配对 bootstrap 区间的森林图为主图、双系列（Official / Fresh）同行叠放；配色深青 / 黄铜 / 青玉 / 琥珀与纸底横格亦不同。版式按"预登记 = 台账 + 区间"设计。

## 渲染

- google-chrome 156.0.8078.79 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（`@page{size:1200px 1700px;margin:0}`，单页 900×1275.12 pt；pdftotext 文字层 5,635 字符，可提取"门只守不修""+7.84 [5.22, 10.49]""60.20""87.4""+16.8 [9.8, 23.4]""118.1"等）。
- 字体：本机 Noto Serif / Sans CJK SC（document.fonts.check 均 true），未加载外部字体；PDF 文字层无 U+FFFD。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套（reel/qa-geo.js＋reel/qa-extra.js 注入 poster.html 副本、`--dump-dom` 取回）＋本期新写 /tmp/s026/qa3.js：overflowAny（overflow≠visible 元素 scroll vs client）、SVG 元素 getBBox vs viewBox、SVG 内 text–text / text–线 / text–面相交（跳过 data-qa-bg 背景矩形）、全文最小字号；reel/qa-blank.py 行标准差空白带。
- 定点几何（/tmp/s026/qa4.js）：全部叶子文本的 Range 字形矩形 vs 自身元素盒（glyphOut）、vs 所在 [data-qa] 块（spill）、两两相交（glyphHit，按逐矩形而非并集判）。
- 像素抽检：题头深青 (15,59,58)、黄铜底边 (201,150,43)、纸底 (246,243,236)、左边距与页脚区纸底。

## 生产期迭代（判 fail 前的产出调整，不计重做）

1. 渲 1：overH=0 但 bound 与页脚之间 405px 空带（内容 1,440 / 页脚 1,652）；森林图右列 CI 文本越出 viewBox 46px；GPU 图 "239.6" 标签越界、图例与第 4 行注记相交、刻度与条相交；SimpleVLA 两行"RL 增量"相交 3.7px；森林图行内名 / 设置两行字形盒相交 2.2px → 森林图 PX1 1000 / CI 列右移、行高 29→32、两行基线 12 / 28；加 Table 4 迷你表 + 读法卡补空；GPU 图刻度移顶部、行距 30、图例下移；SimpleVLA 图例移底部、标签改位。
2. 渲 2：overH=119 → 行距 / 字号 / padding 收口（Table 行 1.2px、边界框 9.8px、卡片 9.8px）。
3. 渲 3：overH=53 → Table 4 说明一行、引语卡 cv 与边界条目缩句、题头 padding 9px、.grow 6px。
4. 渲 4：overH=30 → 章头 margin 5 / 边界 margin-top 4 / 内边距 10 / 大数卡 min-height 60。
5. 渲 5：overH=6 → 章头 margin 5、边界 4、内边距 10、题头 padding 9、.grow 6 → **overH=0**；森林图 "+0" 刻度与加粗 "0" 相交 → 去掉 +0 刻度；GPU 图例文字越界 → 图例 y=GH−3；minFont 8.8→9.0。
6. 渲 6（数字复核，几何不变）：SimpleVLA-RL 双柱旁的差值标注由"RL 增量 72.8 / 56.0"（RL − SFT）改为原文算式所需的"RL 状态差 11.4 / SFT 状态差 −5.4"（Official − Fresh），右侧注记改为 "+16.8 [9.8, 23.4] = 11.4 − (−5.4)"；卡片正文同步。overH=0、各项读数不变。

## 视觉检查（首检 = 渲 5 之后）

- qa-geo：overW=0、overH=0，wide=[]；13 个 [data-qa] 块边界在画布内（mast 0–183 / ch1 188–217 / loop 221–423 / ch2 428–457 / forest 461–844 / t4 848–998 / ch3 1003–1032 / gate2 1036–1241 / ch4 1246–1275 / two 1279–1511 / ch5 1516–1545 / bound 1553–1665 / foot 1665–1698）。
- qa-extra：clipped=[]、overlaps=[]、fonts Noto Serif / Sans CJK 均加载；overflowAny=[]。
- SVG：三幅 SVG（森林 / GPU / SimpleVLA）全部元素 getBBox 在 viewBox 内（svgOutOfViewBox=[]）；text–text / text–line / text–rect 相交均为 0（svgTextHit=[]）。
- Range 字形矩形：glyphOut=0、spill=0、glyphHit=0。
- qa-blank：content_bottom=3399/3400（100.0%），无 ≥60px@2x 空带。
- 像素抽检：题头 (15,59,58)、黄铜带 (201,150,43)、纸底 (246,243,236) 与 CSS 一致。
- 最小字号 9.0px（GPU 图注记），正文 ≥9.3px。
- PDF：单页，文字层可提取。

## 终版

- BAD=0：无溢出 / 无裁切 / 无重叠（含 SVG 内几何相交与字形盒）/ 无页面级空白带 / 字体加载 / 单页 PDF。
- 判定：程序化实检通过（零重做；渲 1–6 为生产期迭代）；**pending_visual_qa**（未实开渲染图目检森林图 18 个区间与右列 CI 的对位可读性、GPU 堆叠条注记、Table 4 迷你表断行）。计入本期发布（026-1）。

## 提交注意

- 可编辑源 `poster.html` 按仓库 .gitignore:193 `reel/*/poster.html` 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。
