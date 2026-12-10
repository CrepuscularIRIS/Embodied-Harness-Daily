# 2611.27182 Tripwire（刻度顶线 · 两条时间带 1 幅、结局堆叠条 1 幅、Table 1、Table 2 双条 1 幅、真机点阵 1 幅）

## 版式
- 题头：顶部是一把带刻度的细尺（SVG），下接等宽信息行；无衬线两行标题，钴蓝高亮“写一条绊线 / 先停住、再叫醒”；右栏两块数字条（0.24 s 对 4.3 s）。
- 正文四节，节头是等宽两位序号＋粗体标题＋钴蓝实线＋出处；卡片标题带浅蓝底条，卡片本体白底细边。
- §1 是上下两条时间带（回合制 / TRIP）共用一条时间轴；§2 左 XR 结局堆叠条、右 Table 1；§3 左 Table 2 双条、右“调用与算力 / 换 agent”两卡；§4 左真机点阵、右设置与延迟；页底两栏“读法 / 边界”。
- 与近三期不同源：033-3 是等宽标题＋工票条＋白卡顶线，033-1 是测向图例栏，033-2 是触觉读数带；本期 034-1 是衬线标题＋深色结果板，034-3 是属性周期表。时间带、刻度顶线、点阵在本库此前没有用过。

## 渲染
- chrome：google-chrome --headless=new --disable-gpu --no-sandbox --hide-scrollbars --window-size=1200,1700 --force-device-scale-factor=2 --screenshot 与 --print-to-pdf --no-pdf-header-footer；字体只用本机 Noto Sans / Sans Mono CJK SC，未加载外部字体。
- poster.png 2400×3400；poster.pdf 1 页、900×1275.12 pt；pdftotext 4,312 字符、U+FFFD 0、699 个词；嵌入字体 NotoSansCJKsc-Regular/Bold、NotoSansMonoCJKsc-Regular/Bold。
- PDF–PNG 竖向对齐：pdftoppm 144dpi 栅格逐 120px 带最佳竖向偏移 0 或 −1 css px，平均绝对差 2.98、p99 29.3、frac>40 0.002；192dpi 栅格细带最大偏移 1 设备像素，两者内容行都是 12..1687。

## 检查方法
模型无图像输入，全部为程序化实检：
- 数字表逐项对原文：SOURCE.md 数字表 19 行，制图前逐个在缓存全文检索原文字符串（命中数 ≥ 1）；Table 1 的行（策略 × 方法）与列（四类干扰 / 有人合计 / 无人）、Table 2 的两个分母（成功按 168、安全按 150）逐格核对；四处本席换算在画报上标明。
- DOM：qa-geo、qa-extra、qa3、qa4、qa5、qa6、qa7、qa8、svgw、qa9/qa9b/qa10，口径同 2612.12911 的 QA.md。
- 像素：qa-blank、纸色整行空带、左右页边与底部墨迹、页边四边像素标准差、调色板、对比度、PDF 栅格对 PNG。
- PDF 文本层：pdfinfo、pdftotext 字符数与 U+FFFD、pdftotext -bbox-layout 页外词、墨迹级词盒检查 pdfbbox2.py。

## 生产期迭代（首检之前，不计重做）
- 渲 1（09:40:39）：首版。qa-geo overW 160、overH 12（页脚 1691–1712）：Table 1 的单元格多了一个“>”字符（生成脚本把结束尖括号写进了字面量），表格宽到 683px 溢出卡片；qa4 spill 38 与 qa9 boxOut 38 同出此表；qa3 svgOutOfViewBox 两处（Table 2 末行标签越出底边、真机点阵的计数标签越出右边界）；qa9 elOutBlock 3（表、Table 2 图 550 宽、点阵 700 宽，都超过卡片内宽）；qa8 右页边墨迹 1005；PDF–PNG 平均绝对差 29.58（溢出所致）；pdfbbox2 报 2 处（点阵标题与右卡文字在文本层相交，同为溢出）。
- 渲 2（09:43:01）：修表格字面量；Table 2 图改 524 宽并加高到 190；点阵改 585 宽（列距 144、点距 11）；时间带压缩到 250 高；结局条行距 42→38；信息行上边距 +4；节头上边距 14→12；导语删到 3 行；§3 右栏拆成“调用与算力 / 换 agent”两卡。读数全部为 0；页脚与页底框间距 6。
- 渲 3（09:44:06）：卡片标题条上内边距 4→3（留出页脚余量）；“设置与延迟”卡与“换 agent”卡各补一条原文事实以平衡左右卡高。读数全部为 0；页脚间距 10；卡片自然高度 end 304 / t1 284、abl 265、real 247 / setup 200。

## 首检、重做与终检
- 首检（渲 3，09:44:06）：qa-geo overW 0 / overH 0，块表 ruler 28–38 / ovl 42–57 / head 65–247 / ch01 259–283 / tl 292–583 / ch02 595–619 / end 628–932 / t1 628–932 / ch03 944–968 / abl 977–1242 / cost 968–1079 / agent 1088–1202 / ch04 1254–1278 / real 1287–1534 / setup 1287–1534 / bound 1546–1647 / foot 1657–1678；qa-extra clipped [] overlaps []；qa3 overflowAny [] svgOutOfViewBox [] svgTextHit []；qa4 glyphOut 0 spill 0 glyphHit 0；qa5 lineHit 0（22 个多行元素 77 行）；qa6 5 幅 SVG 全 0；qa7 24 处盒内文字越盒 0；qa8 headBox 0 headText 0 textFace 0 segText 0；svgw 五幅均 1.000（1116、1088、585、524、585）；qa9 boxOut 0 nowraps 0 elOutBlock 0 gapBoundFoot 10；qa10 容器溢出 [] footGap 10；qa-blank 无 ≥60px 空带；左右页边与底部墨迹 0；调色板外只有抗锯齿混色（单色最高 0.089%）；对比度最低 4.71；PDF 1 页、U+FFFD 0、页外词 0；pdfbbox2 0（标点挤压对 10，不计）；页边四边 std 0。版面各项全部为 0。
  - 判 fail（事实层）：本席复读页底“边界”第二句时发现因果写错——原稿把“所以没做大规模真人试验”接在 API 成本之后，读起来像成本是原因；§5 原文给的理由是“意外机器人行为可能伤到受试者”，缓存里 §5 只留下这第一条。按“数字表逐项对原文”纪律记为本张的一处措辞错误，改 SOURCE.md 第 19 行并重做。
- 重做（一轮，渲 4，09:45:50）：只改这一句措辞（拆成两句：API 成本与墙钟；没做大规模真人试验及其理由），版面与数字不动。终检读数：qa-geo overW 0 / overH 0，块表与首检逐项相同（bound 1546–1647 / foot 1657–1678）；qa-extra clipped [] overlaps []；qa3 三项 []；qa4 三项 0；qa5 lineHit 0（22 个多行元素 77 行）；qa6 5 幅全 0；qa7 24 处越盒 0；qa8 四项 0；svgw 五幅 1.000；qa9 boxOut 0 nowraps 0 elOutBlock 0 gapBoundFoot 10；qa10 容器溢出 [] footGap 10；qa-blank 无 ≥60px 空带；左右页边与底部墨迹 0、非纸色像素四边 0；调色板外只有抗锯齿混色（单色最高 0.091%）；对比度最低 4.71；PDF 1 页、pdftotext 4,312 字符、U+FFFD 0、页外词 0；PDF–PNG 平均绝对差 2.99、p99 29.3、frac>40 0.002，192dpi 细带最大偏移 1 设备像素；pdfbbox2 0（标点挤压对 10，不计）。
- 判定：程序化实检通过、pending_visual_qa。未目检项：时间带里两段文字与竖虚线的实际观感、堆叠条内白字与墨字的对比观感、点阵的空心圆是否清晰、标题钴蓝高亮的视觉效果。

## 提交注意
- poster.html 被 .gitignore 忽略，只留本地；提交 poster.pdf、poster.png、SOURCE.md、QA.md。生成脚本在 /tmp/s034reel/make2.py（本地）。
