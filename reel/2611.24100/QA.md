# QA — 2611.24100（口岸三道闸口 / night checkpoint with three gates）

## 版式

- 版式：夜间口岸。深藏青底（#16243a）＋稍浅藏青题头带（#1b2a41）＋黄铜色底边（#d4a853）；题头右侧三座拱形闸门图标＋2×2 大数卡（133,400 / 100% / 89.3% / 46.6%）；§1 三道闸口横列（虚线框"用户 I_U"→ 闸口①大脑 → 闸口②协作 → 闸口③运动），边界处嵌两枚"错位"票签（意图误读 70 / 幻觉补全 1,240 / 翻译错位 78），下方 78 / 70 / 1,240 三段堆叠条；§2 三张案例卡（右上旋转红章 BYPASS / SEQ / CODE→PUNCH）；§3 左三阶段＋验证四框流程、右动捕 oracle 漏检条；§4 左 13 行 Table 1 深底表（黄铜表头、高亮 / 红色标注）、右 P0–P4 扰动衰减条＋组合长度四格；§5 消融两条＋根因卡；暗红虚线边界；黄铜双线页脚。与 020–022 期 9 张及在库其余 65 张均不同源（在库 22761 为浅灰底白卡左色条审计报告，本篇为深底闸口＋票签，结构 / 配色 / 母题均不同；深色系在库 26196 为炭底琥珀工序卡、26414 为蓝黑天平，母题不同）。
- 结构（上→下）：题头＋大数 → §1 三种错位两个边界 → §2 三个案例 → §3 TARS 怎么找怎么验 → §4 覆盖 / 复现 / 鲁棒性 → §5 消融与边界 → 页脚。

## 渲染

- google-chrome 156.0.8078.79 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（`@page{size:1200px 1700px;margin:0}`，单页 900×1275 pt；pdftotext 文字层可提取）。
- 字体：本机 Noto Serif / Sans CJK SC（document.fonts.check 均 true）。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套同 023-1（qa-geo＋qa-extra 合并注入、overflowAny、qa-blank.py）。另因 §2 案例卡红章为绝对定位、§1 堆叠条标签在窄段内可能换行，加一次定点检查（红章矩形 vs 卡内 cn / ct / cd 文字 Range 实际字形矩形；堆叠条各段 scrollWidth / clientWidth）。

## 生产期迭代（判 fail 前的产出调整，不计重做）

1. 渲 1：overH=2；.stack clipped（scrollHeight 25 vs clientHeight 20："意图误读 70"在 54px 宽段内换成两行）；overAny 4（.ar "⇄" / "→" 行高 1 字形盒 20 > 16；.b 同上换行）；题头底 60px@2x 空带（222–251@1x：题头底距 12＋边框 4＋章头上距 10，深底与深题头同色连成均匀带）。
2. 渲 2：堆叠条三段 5.6 / 5 / 89.4 → 6.4 / 6.9 / 86.7、高 22→24；.ar 行高 1.3；题头底距 12→5、章头上距 10→8 → 三件套全部干净。

## 视觉检查（首检 = 渲 2）

- qa-geo：overW=0、overH=0，wide=[]；13 个 [data-qa] 块边界在画布内（mast 0–229 / ch1 237–264 / pipe 269–502 / ch2 510–537 / cases 542–665 / ch3 673–700 / method 705–892 / ch4 900–927 / res 932–1367 / ch5 1375–1402 / ablate 1407–1547 / bound 1557–1648 / foot 1648–1689）。
- qa-extra：clipped=[]、overlaps=[]、overflowAny=[]、fonts Noto Serif / Sans CJK 均加载。
- qa-blank（全图）：content_bottom=3399/3400（100.0%），无 ≥60px@2x 空带（深底下页内空带敏感）。
- 定点检查：红章左缘与 cn / ct 文字右缘间距 94–153px@1x（无交叠）；cd 文字框虽满宽但与红章纵向不交叠（oy ≤ −7）；堆叠条三段 scrollWidth = clientWidth（无换行）。
- PDF：单页，文字层可提取。

## 事实修正（首检后、同一结构，不计重做）

- Table 1 K1 "Alien Weirdo · GPT-5" 行首稿误填 Claude 列（68.4 / 50 / 42.1 / 68.0 / 7.4），按 Table 1 GPT-5 列与 §6.2 正文改为 73.7 / 74 / 68.4 / 79.7 / 9.5；重渲后三件套读数不变（overW/H=0、clipped=[]、overAny=[]、overlaps=[]、无空带、单页）。

## 终版

- BAD=0：无溢出 / 无裁切 / 无重叠 / 无页面级空白带 / 字体加载 / 单页 PDF。
- 判定：程序化实检通过（零重做）；**pending_visual_qa**（未实开渲染图目检字体、中文断行、深底表格可读性与红章位置）。计入本期发布（023-3）。
