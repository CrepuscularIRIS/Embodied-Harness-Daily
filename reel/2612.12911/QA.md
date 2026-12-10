# 2612.12911 Embodied Veto（否决板 · 流程与俯视示意 1 幅、结果板 1 幅、Table I 全表、72B 小表、障碍数条形图 1 幅）

## 版式
- 题头：双色顶条（朱红 24% + 墨色）＋等宽信息行；衬线两行标题，朱红高亮“自己采的动作块 / 否决”；右栏是带边框的“假设（§I 原文）”框和一个“✓ 034-1”方章。
- 正文四节，节头是衬线序号方块＋衬线标题＋点线＋出处；卡片白底、左侧 4px 朱红竖线（不是顶线）。
- §2 是深色结果板（#1f2b3b），上板点图、下板配对差区间图共用三列刻度；§3 左 Table I、右两卡；§4 两卡（左卡内嵌条形图）；页底两栏“读法 / 边界”。
- 与近三期不同源：033-3 是等宽标题＋工票条＋白卡顶线，033-1 是测向图例栏，033-2 是触觉读数带；本期 034-2 是时间带＋刻度顶线，034-3 是属性周期表。本张的衬线标题、双色顶条、左竖线卡片与深色板在三期及本期另两张里都没有出现。

## 渲染
- chrome：google-chrome --headless=new --disable-gpu --no-sandbox --hide-scrollbars --window-size=1200,1700 --force-device-scale-factor=2 --screenshot 与 --print-to-pdf --no-pdf-header-footer；字体只用本机 Noto Sans / Sans Mono / Serif CJK SC，未加载外部字体。
- poster.png 2400×3400；poster.pdf 1 页、900×1275.12 pt；pdftotext 5,243 字符、U+FFFD 0、724 个词；嵌入字体 NotoSansCJKsc-Regular/Bold、NotoSansMonoCJKsc-Regular/Bold、NotoSerifCJKsc-Bold。
- PDF–PNG 竖向对齐：pdftoppm 144dpi 栅格逐 120px 带最佳竖向偏移 0 或 −1 css px，平均绝对差 3.7、p99 36.0、frac>40 0.007；192dpi 栅格（1 css px = 2 设备像素）细带最大偏移 4 设备像素 = 2 css px：y≈1280 以下整段比 PNG 高 2 css px、段内不再漂移（推测是 1.5px 边框在打印布局里取整后块高差 1px 累积所致；页脚仍锚在纸底，PDF 里页底框到页脚 17px），两者内容行都是 12..1687。

## 检查方法
模型无图像输入，全部为程序化实检：
- 数字表逐项对原文：SOURCE.md 数字表 28 行，制图前逐个在缓存全文检索原文字符串（命中数 ≥ 1），Table I–III 的行、列、分组口径（哪个基准、Clean/Succ/Coll 哪一列）逐格核对；见 SOURCE.md“核对记录”。
- DOM：qa-geo（视口溢出、[data-qa] 块位置）、qa-extra（裁切、块互压）、qa3（overflow、SVG 子元素越出 viewBox、SVG 文字互压）、qa4（字形盒越出元素/越出所属块/不同元素字形互压）、qa5（多行元素相邻行框重叠）、qa6（data-qa-bg 盒互压、线穿盒、多边形压盒、文字压多边形）、qa7（盒内文字须整只在盒内）、qa8（箭头头压盒压字、文字压任何 rect/circle、M/H/V/L 线穿文字）、svgw（SVG 渲染宽 = viewBox 宽）、qa9/qa9b/qa10（叶文字越出容器、nowrap 溢出、块内 svg 越出、.bound 到 .foot 间距、卡片自然高度、容器 scrollHeight）。
- 像素：qa-blank（行标准差 <6 的空带 ≥60px）、纸色整行空带、左右页边与底部墨迹、页边四边像素标准差、调色板、对比度、PDF 栅格对 PNG。
- PDF 文本层：pdfinfo 页数与尺寸、pdftotext 字符数与 U+FFFD、pdftotext -bbox-layout 页外词；另加本席新写的墨迹级词盒检查 pdfbbox2.py（见下）。

## 生产期迭代（首检之前，不计重做）
- 渲 1（09:24:38）：首版。qa-geo overH 24（页脚 1703–1724，PDF 出成 2 页）；qa4 spill 4 与 qa9 boxOut 4（四处 .ch .t 衬线章节标题的字形盒高出所属块顶部 2px）；qa8 textFace 1（图例“Doob Jump”文字盒 449–503 压到 x=505 的空心圆）；qa9 elOutBlock 1（g1 卡里的条形图 SVG 误用 1088 宽，卡宽只有 552）；对比度 ver/verl 3.95（Table I 高亮行用朱红字压在浅朱红底上）；qa8 像素底部墨迹 210（溢出所致）。
- 渲 2（09:27:35）：.ch .t 与 .ch .no 行高 22→26px（节头上边距 15→14）；图例空心圆与文字右移 15px；条形图 SVG 改 524 宽；高亮行改墨色字；§2 行距 18→17px、§1 俯视图整体上移 4px；§3 右栏加“换成 72B 规划器”小表卡；§VI 的负结果从页底移入 §4 右卡。读数：overW/overH 0；spill 0；textFace 0；boxOut 0；elOutBlock 0；对比度最低 5.09；PDF 1 页；页脚 1657–1678、与页底框间距 15；底部墨迹 0。

## 首检、重做与终检
- 首检（渲 3，09:30:13，海报 HTML 与渲 2 相同）：qa-geo overW 0 / overH 0，块表 bar 28–33 / ovl 40–55 / head 61–225 / ch1 239–266 / flow 275–535 / ch2 549–576 / board 585–930 / ch3 944–971 / t1 980–1245 / t2 971–1115 / t3 1124–1245 / ch4 1259–1286 / g1 1295–1528 / g2 1295–1528 / bound 1542–1642 / foot 1657–1678；qa-extra clipped [] overlaps []；qa3 overflowAny [] svgOutOfViewBox [] svgTextHit []；qa4 glyphOut 0 spill 0 glyphHit 0；qa5 lineHit 0（22 个多行元素 79 行）；qa6 3 幅 SVG 全 0；qa7 15 处盒内文字越盒 0；qa8 headBox 0 headText 0 textFace 0 segText 0；svgw 1.000 / 1.000 / 1.000（1088、1088、524）；qa9 boxOut 0 nowraps 0 elOutBlock 0 gapBoundFoot 15；qa10 容器溢出 [] footGap 15；qa-blank 无 ≥60px 空带；左右页边与底部墨迹 0；调色板外只有抗锯齿混色（单色最高 0.121%）；对比度最低 5.09；PDF 1 页、U+FFFD 0、页外词 0。
  - 版面判定：首检即通过。首检时有两项工具侧备注，均不涉及海报改动：(a) full.sh 的 DSF2 段 qa8 一行漏传参数（IndexError，继承自前席脚本），补上参数后读数 headBox 0 headText 0 textFace 0 segText 0；(b) 本席新写的 pdfbbox2.py 初版报 10 处“词盒相交”，逐条看全部是同一行内相邻的全角标点（如 ”，、）。；）被浏览器做标点挤压后，pdftotext 按字体前进宽给词盒、外扩约半字宽所致，不是跨行或文字重叠；检查器把这类（词边为标点且重叠 ≤0.6 em）单列后为 0，同一检查对已发布的 2612.10332 也报 6 处同类。pdftotext -bbox-layout 的原始词盒按字体 FontBBox 外扩到 2.6 em 高，原始口径的 598 处“相交”是行距小于 1.3 em 的相邻行，属提取器口径，不作判据。
  - 判 fail（事实层，10:05 复核）：三张都排完后，把各张信息行的标题逐一对 research/corpus.jsonl 与缓存全文首行，发现本张信息行把论文标题缩写成“Embodied Veto for VLA Policies · Training-Free …”，原文是“Embodied Veto for Vision-Language-Action Policies: Training-Free …”（SOURCE.md 第 3 行一直是全称，只有画报信息行写错）。标题不是原文全称，按“数字表逐项对原文”的同一纪律记为一处事实层错误，重做一轮。渲 4（09:32:56）与渲 5（09:34:04）是修工具过程中的同版重跑，海报读数与首检相同。
- 重做（一轮，渲 6，10:06:41）：只改信息行这一个 span；新旧 HTML 拆成逐标签行做 diff，只有这一行不同，版式与数字不动。终检读数：qa-geo overW 0 / overH 0，块表与首检逐项相同；qa-extra clipped [] overlaps []；qa3 三项 []；qa4 三项 0；qa5 lineHit 0（22 个多行元素 79 行）；qa6 3 幅全 0；qa7 15 处越盒 0；qa8 四项 0；svgw 三幅 1.000；qa9 boxOut 0 nowraps 0 elOutBlock 0 gapBoundFoot 15；qa10 容器溢出 [] footGap 15；qa-blank 无 ≥60px 空带；左右页边与底部墨迹 0、非纸色像素四边 0；调色板外只有抗锯齿混色（单色最高 0.121%）；对比度最低 5.09；PDF 1 页、pdftotext 5,243 字符、U+FFFD 0、页外词 0（最大 yMax 1261.5 pt）；PDF–PNG 平均绝对差 3.7、p99 36.0、frac>40 0.007，逐 120px 带偏移 0 或 −1 css px；pdfbbox2 0（标点挤压对 10，不计）；页边四边 std 0。
- 判定：程序化实检通过、pending_visual_qa。未目检项：整体观感与层次、朱红高亮在标题里的视觉效果、深色板上点与区间图的实际可读性、俯视示意的几何是否一眼能懂、衬线标题的字重观感。

## 提交注意
- poster.html 被 .gitignore 忽略，只留本地；提交 poster.pdf、poster.png、SOURCE.md、QA.md。生成脚本在 /tmp/s034reel/make1.py（本地）。
