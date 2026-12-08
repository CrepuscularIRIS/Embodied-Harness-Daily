# QA — 2612.07080 BennuFork（嫁接记录卡 · 噪声四柱与方格 · 主干–分叉–嫁接流程 SVG · 147 个 sprout 分段条 · Table 5 榜单）

## 版式

- 版式：嫁接记录卡（苗圃台账）。灰绿页底（#c9d3bf，四边各 12px）上是淡蒿色卡纸（#f3f5ee，1176×1676），卡纸顶部 10px 叶绿（#3a7d44）横条；等宽字体的页眉信息行（左：BennuFork · Sprout-and-Graft · scaling agent forks at development time · 嫁接记录 032-2；右：arXiv 2612.07080v1 · 2026-12-04 · A 类仿真 + 真机个案）；树皮褐底、淡黄分隔的规格条（RoboDojo · ARX-X5 双臂 | 12 轮 · 147 个 sprout | 16,942 批次 · 18 天 · ≤32 GPU | 推理期零 LLM / VLM 调用）；单行无衬线大标题（绿字半句）＋左侧陶土色块的副题；四枚白底数字块（黑 / 绿 / 陶土顶线）；章节头为"叶绿 § 号块＋粗体标题＋灰点线引线＋右对齐出处"；卡片白底，左边线按卡分色（叶绿＝协议、树皮褐＝噪声、陶土＝门控与拒绝）；§1 右卡四根树皮褐柱与三行方格；§2 全宽流程 SVG（主干 → 两枝 → 裁判 → 嫁接，红色虚线落到"代码丢弃"）；§3 六段分段条（绿 / 陶土 / 褐 / 蓝灰 / 灰 / 赭）与图例；§4 Table 5 榜单（首行高亮、† 自测）；边界框陶土色虚线两栏；页脚墨线。全文无衬线（Noto Sans CJK SC ＋ 页眉行的 Noto Sans Mono CJK SC）。
- 与近三期（029、030 浅色纸底＋衬线题头＋圆形章；031 深藏青片基）及本期另两张（032-1 赛道灰＋米白＋信号红的计时卡、032-3 沥青灰＋黄标线的停车尺）不同源：母题"嫁接记录卡"为绿 / 褐 / 陶土三色、分段条与流程图，在库未用。母题只作版式，不主张园艺隐喻。

## 渲染

- google-chrome 156 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（单页 900×1275.12 pt）；pdftotext 文字层 5,566 字符、无 U+FFFD，可提取 "31 / 147" "10 / 43 / 100 / 10" "86.4 / 81.0" "not strictly held out" 等；嵌入字体仅 NotoSansCJKsc-Bold / Regular 与 NotoSansMonoCJKsc-Regular（pdftohtml 逐字核对：初稿的 ⁻⁷、₀、⌈⌉ 回退到 NotoSans / NotoSansMath，已改写为 5e-7、c0、"向上取整"）。
- 字体：本机 Noto Sans CJK SC，未加载外部字体。页高注同 032-1（1275.12 pt、最后一行 0.16 px 为白）。
- PDF 与 PNG 的竖向漂移：逐 120px 带最优竖向偏移 0 → 1 → 2 → 3 css px（页底累积 3 px），残差 1.1–8.4，平均绝对差 6.6。PDF 单页、页底两行为页底色；pdftotext -bbox 页外词 0、最大 yMax 1261.5 pt。

## 检查方法

- 同 032-1（qa-geo / qa-extra / qa3 / qa4–qa8 / svgw / qa9+qa9b 双缩放；qa9b 调色板按本篇传入）。本期 1 幅 SVG（1100×190，含 3 枚 marker 箭头与 4 个 data-qa-bg 盒）：qa6 盒–盒 0、连线穿盒 0、文字–面 0；qa7 盒内文字 11 处越盒 0；qa8 箭头–盒 0、箭头–文字 0、线穿文字 0。

## 生产期迭代（首检前，不计重做）

1. 渲 1（初稿 --s=1.0）：页脚前溢出约 49px（foot 1718）；§4 两栏自然高度 142 对 250。
2. 渲 2（§4"代码复用""最弱是泛化组"两枚要点移到左栏；de 与"别的错诊"修剪）：空隙 0；qa-extra 把嵌套标记（bars ⊂ o1b）报成 overlap——去除嵌套标记。

## 首检、重做与终检

- 首检（渲 3，full.sh）：DSF1 / DSF2 几何全 0、boxOut 0、elOutBlock 0、对比度 ≥ 4.58；但 pdffonts 见 NotoSans-Regular 与 NotoSansMath-Regular 回退字体（⁻⁷、₀、⌈、⌉ 四个字符）——**判 fail**（嵌入字体须仅 Noto Sans CJK / Mono CJK）。
- 重做（一轮内两次渲染）：渲 4（四个字符改写；边界栏一句修剪 → 空隙 9）：全 0，字体仅 CJK ＋ Mono CJK；渲 5（一处事实性措辞——"其余十个只在仿真评过"改为"其余重建任务只在仿真评过"，原文未给其余任务数）：全 0。**重做 1 次**，通过。
- 终检（渲 5）读数：
  - qa-geo（DSF1 / DSF2）：overW=0、overH=0、wide=[]；[data-qa] 块（DSF1：mast 34–339 / ch§1 347–371 / o1a·o1b 375–575 / ch§2 583–607 / o2a 611–836 / o2b·o2c 836–1020 / ch§3 1028–1052 / o3a 1056–1233 / ch§4 1241–1265 / o4a·o4b 1269–1481 / bound 1489–1650 / foot 1659–1678；DSF2 相差 ≤ 1px）。
  - qa-extra：clipped=[]、overlaps=[]；qa3 overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；最小字号 10（页眉行与注），正文 10.4–10.7px。
  - qa4：glyphOut=0、spill=0、glyphHit=0；qa5：44 个多行元素 189 行，lineHit=0；qa6 / qa7 / qa8 全 0；svgw 1.000。
  - qa9：boxOut=0、nowraps=0、elOutBlock=0；h1 2 行（设计），两处数字块值为同行两号字误标、实为单行；两栏自然高度 200 / 198（§1）、181 / 184（§2）、212 / 181（§4 右栏余 31px，为本篇最大不平衡）；边界框到页脚 9px（DSF1）/ 8px（DSF2）。
  - 纸底空白：整行纸底色 ≥ 20px@2x 只有页顶内边距 30px@2x 与块间距 21–28px@2x；纸内四周留白带与页脚以下非纸色像素 0；页底色均匀。
  - 分段条：六个 .seg 均为 nowrap 且 scrollWidth 未超（qa9 seg 裁切检查 0）；"8""4"两段只放数字。
  - 调色板：前 40 色中在调色板外者为抗锯齿混色与次像素描边，单色占比 ≤ 0.24%。
  - 对比度：文字对底色最低 4.58（白字对灰段 #6e7870），其余 ≥ 5.0（绿字 5.0、陶土字 5.1、褐底黄字 6.3）。
  - PDF：单页；文字层 5,566 字符、无 U+FFFD；页外词 0。
- 判定：**程序化实检通过、pending_visual_qa**。未目检项：四根柱与方格行在 2× 下的对齐、流程 SVG 三枚箭头与盒边的距离、分段条窄段的数字是否居中、† 自测行的可读性、淡蒿卡纸与白卡的实际层次。计入本期发布（032-2）。

## 提交注意

- 可编辑源 `poster.html` 按 .gitignore 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。工具目录 /tmp/s032reel。