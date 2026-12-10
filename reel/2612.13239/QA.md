# 2612.13239 PhysGuide（属性周期表 · 机制图 1 幅、条形图 1 幅、单属性/耦合小图 1 幅、Table 2、Table 1、Table 5）

## 版式
- 题头：等宽信息行；无衬线两行标题（26px），梅色高亮“受控交互 / 估成带单位的数”；左色线副题；导语；右栏两块数字条（98.00% 与 68.00 → 23.50）。
- 正文四节（字母序号 A–D），节头是梅色描边方块序号＋粗体标题＋点线＋出处；卡片白底细边、右下 5px 杏粉硬阴影（不是顶线，也不是左竖线）。
- §A 机制图：五格属性 tile → 梅色估计器条 → l_phys 条 → agent 框 → 执行器框，虚线反馈回路；§B 条形图（基线原样 / 同一估计写进提示 / 去部件 / 完整）；§C 左 Table 2 ＋ 单属性与耦合小图 ＋ 三条要点、右 Table 1 ＋“harness 的规矩”；§D 左 Table 5、右设置；页底两栏“读法 / 边界”。
- 与近三期不同源：033-3 是等宽标题＋工票条＋白卡顶线，033-1 是测向图例栏，033-2 是触觉读数带；本期 034-1 是衬线标题＋深色结果板，034-2 是刻度顶线＋时间带。属性 tile 条、硬阴影卡片与“单属性 / 耦合”小图在本库此前没有用过。

## 渲染
- chrome：google-chrome --headless=new --disable-gpu --no-sandbox --hide-scrollbars --window-size=1200,1700 --force-device-scale-factor=2 --screenshot 与 --print-to-pdf --no-pdf-header-footer；字体只用本机 Noto Sans / Sans Mono CJK SC，未加载外部字体。
- poster.png 2400×3400；poster.pdf 1 页、900×1275.12 pt；pdftotext 3,686 字符、U+FFFD 0、486 个词；嵌入字体 NotoSansCJKsc-Regular/Bold、NotoSansMonoCJKsc-Regular/Bold。
- PDF–PNG 竖向对齐：pdftoppm 144dpi 栅格逐 120px 带最佳竖向偏移 0 或 1 css px，平均绝对差 3.15、p99 35.7、frac>40 0.0066；192dpi 栅格（1 css px = 2 设备像素）细带最大偏移 1 设备像素，两者内容行都是 12..1687。

## 检查方法
模型无图像输入，全部为程序化实检：
- 数字表逐项对原文：SOURCE.md 数字表 25 行，制图前逐个在缓存全文检索原文字符串（命中数 ≥ 1）；本席落盘的 42 条核对串里 41 条命中，1 条（“without supplied formula hints”）是凭记忆写的措辞、原文是“We separately remove property estimates, supplied formula hints, and camera calibration”，已按原文改写后入表。Table 1、2、5 逐格核对；Table 2 的“单属性 / 耦合”分组、Table 5 的列 (a)–(d) 与任务的对应（只有 (a) 能由正文确认）分别标明；三处读表值在画报上写成读表口径。
- 通读复核：渲染前把海报的全部文字（HTML 文本与 SVG 文字逐条）导出通读一遍，对原文核措辞；三张排完后再把信息行的标题逐一对 research/corpus.jsonl 与缓存全文首行。
- DOM：qa-geo、qa-extra、qa3、qa4、qa5、qa6、qa7、qa8、svgw、qa9/qa9b/qa10，口径同 2612.12911 的 QA.md。
- 像素：qa-blank、纸色整行空带、左右页边与底部墨迹、页边四边像素标准差、调色板、对比度、PDF 栅格对 PNG。
- PDF 文本层：pdfinfo、pdftotext 字符数与 U+FFFD、pdftotext -bbox-layout 页外词、墨迹级词盒检查 pdfbbox2.py（原始词盒口径的“相交”是提取器按 FontBBox 外扩所致，不作判据，见 2612.12911 的 QA.md）。

## 生产期迭代（首检之前，不计重做）
- 渲 1（09:49:13）：首版。qa3 svgTextHit 与 qa8 textFace 各有命中（条形图刻度“60”压到右上角图例块）；qa-blank 两条空带（顶部 css 0–30：页边 12＋纸内边距 16；底部 css 1621–1656：页底框到页脚 39px）；PDF 字体多出 NotoSans-Regular（估计器条里的组合符“μ̂”回退到非 CJK 字体）；PDF–PNG 逐段竖向漂移到 3 css px（.ch .no 与页底框用 1.5px 边框，打印布局取整后块高差 1px）；§C 左卡自然高度 170、被拉到 310。
- 渲 2（09:50:39）：图例移到条形图底部一行；纸的上内边距 16→12；表格单元上下内边距 1→2px；左卡加两条读表要点；“设置”卡加两条；“μ̂”改“μ”。读数：svgTextHit []、textFace 0、空带消失、字体只剩 Noto Sans / Sans Mono CJK；但内容净多 21px，页脚被挤到 1672–1693（超出纸的内边距）。
- 渲 3（09:52:41）：条形图行距 24→22、图例上移一行；.ch .no 与页底框改 2px 整数边框；页底框上边距 16→14。读数全 0；DSF1 与 DSF2 块表逐项相同；但页底框到页脚只剩 1px。
- 渲 4（09:56:29）：机制图 SVG 高 282→274、页底框上边距 14→12。读数全 0；页脚间距 11。
- 渲 5（10:00:49）：§C 右栏首卡比左卡高出 10px、顶部不齐，左卡被拉长 105px。改：.two 下的 .stack 加 10px 上边距、左卡定宽 632px；左卡加“单属性 / 耦合”小图（SVG 606×76）与第三条要点；节头上边距 14→12。读数全 0；左卡自然高度 324（行高 338）、real 卡 177（行高 182）；页脚间距 11。
- 渲 6（10:02:33）：通读全文做事实核对，改四处措辞——导语“对照的 VLA / WAM 只靠视觉与触觉输入”改为原文 §5.2 的说法（各自支持的感知观测、本体感知与指令，不给属性估计）；“Fast-WAM 有四格不超过 3%”数错，改为两格（惯性重定向 3、手内转动 2）；Table 5 的说明改成面向读者的写法（Fig. 4 图注未入缓存，只有 (a) 能由正文确认）；机制图估计器条的文字改成与原文一致（每协议录头 / 腕 RGB、双侧触觉图像与 marker 轨迹，采 24 帧；五路流 = 视觉与触觉的 RGB 和光流 ＋ marker 运动）。读数全 0。
- 渲 7（10:07:48）：三张排完后统一核对信息行标题，发现本张信息行的英文标题写错（误写成“Active Visuotactile Perception for Physical Property Estimation”；原文是 PhysGuide: Steering Robotic Actions through Active Physical Perception，见缓存首行与 research/corpus.jsonl），改正后重建。读数全 0，作为首检。

## 首检（渲 7，10:07:48）
- qa-geo overW 0 / overH 0，块表 ovl 24–39 / head 46–214 / chA 226–253 / hero 263–577 / chB 589–616 / bars 626–913 / chC 925–952 / t2 962–1300 / t1 962–1164 / rules 1174–1300 / chD 1312–1339 / t5 1349–1531 / real 1349–1531 / bound 1543–1646 / foot 1657–1678；DSF1 与 DSF2 块表逐项相同。
- qa-extra clipped [] overlaps []；qa3 overflowAny [] svgOutOfViewBox [] svgTextHit []，最小字号 9；qa4 glyphOut 0 spill 0 glyphHit 0；qa5 lineHit 0（18 个多行元素 56 行）；qa6 3 幅 SVG 全 0（盒互压、线穿盒、多边形压盒、文字压多边形）；qa7 21 处盒内文字越盒 0；qa8 headBox 0 headText 0 textFace 0 segText 0。
- svgw 三幅 1.000（1088、1088、606）；qa9 boxOut 0 nowraps 0 elOutBlock 0 gapBoundFoot 11；单行检查只有 h1 是两行（按两行预算排的）；qa10 容器溢出 [] footGap 11，卡片自然高度 t2 324（行高 338）、t5 182 / real 177（行高 182）。
- 纸底与留白：qa-blank 无 ≥60px 空带；纸色整行空带最长 31 行 @2x（css 211–226，题头到 §A 之间）；左右页边与底部墨迹 0、非纸色像素四边 0；页边四边 std 0；内容行 12..1687。
- 调色板：前 40 色里不在调色板上的只有抗锯齿混色（单色最高 0.081%）；对比度最低 5.51，低于 4.5 的无。
- PDF：1 页、900×1275.12 pt、pdftotext 3,686 字符、U+FFFD 0、页外词 0（最大 yMax 1261.5 pt）；PDF–PNG 平均绝对差 3.15、p99 35.7、frac>40 0.0066；pdfbbox2 0（标点挤压对 10，不计）。
- 判定：程序化实检通过、pending_visual_qa，重做 0 轮。未目检项：整体观感与层次、梅色高亮在两行标题里的视觉效果、硬阴影卡片的观感、机制图里五格 tile 与箭头是否一眼能读懂、条形图末行 68.00 的数值标签离右边是否过近（标签右端在 x≈1052，SVG 宽 1088）。

## 提交注意
- poster.html 被 .gitignore 忽略，只留本地；提交 poster.pdf、poster.png、SOURCE.md、QA.md。生成脚本在 /tmp/s034reel/make3.py（本地）。
