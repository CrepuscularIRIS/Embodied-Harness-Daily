# QA — 2612.06920 Thinking Faster（赛道计时卡 · 三种时钟时间轴 · 3×3×3 首次试骑格 · Table 3 点阵 · Table 5 账目）

## 版式

- 版式：赛道计时卡（race bib / 计时卡）。赛道灰页底（#d8d5cc，四边各 12px）上是米白卡纸（#fbfaf6，1176×1676），卡纸顶部 10px 墨色（#17191d）横条；等宽字体的页眉信息行（左：Thinking Faster · Direct Control vs Code as Policy vs PPO in Fast Dynamics · 计时卡 032-1；右：arXiv 2612.06920v1 · 2026-12-04 · A 类仿真受控研究）；墨底黄分隔的规格条（Unitree G1 · MuJoCo | 三种设置 | 40 m 三门绕桩 · 20 决策 / 秒 | 三种骑士）；单行无衬线大标题（红字半句）＋左侧红块的副题；四枚白底数字块（黑色顶线、首枚红线 5 / 9 → 0 / 9）；章节头为"墨色 § 号块＋粗体标题＋灰点线引线＋右对齐出处"；卡片白底墨色左边线；§2 左卡为三条仿真时间轴 SVG（斜纹＝思考、白条＝骑行动作、红条＝摔倒区间、绿块＝完成）与 3 × 3 × 3 的 ● / ○ 格；§3 全宽 Table 3 点阵（6px 圆点：墨＝Claude 控制器、红＝PPO、空＝未完成）；§4 Table 5 账目表（末行高亮）；边界框红虚线两栏；页脚墨线。全文无衬线（Noto Sans CJK SC ＋ 页眉行的 Noto Sans Mono CJK SC），主色墨黑 / 信号红（#d43a16）/ 完成绿（#2e7d4f）/ 黄（#f6d55c）。
- 与近三期（029 逐项操作票 / 自举配方卡 / 助教错题本，030 信号所放行台——浅色纸底＋衬线题头＋圆形章；031 读片灯箱——深藏青片基）不同源；与在库浅色版式（028 取景框 / 裁决回执、026 预登记台账等）相比，本篇是"赛道灰边＋米白卡纸＋墨色顶条＋计时卡"母题、全无衬线，主图为时间轴与点阵，在库未用。母题只作版式，不主张体育隐喻。

## 渲染

- google-chrome 156 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（`@page{size:1200px 1700px;margin:0}`＋`print-color-adjust:exact`，单页 900×1275.12 pt）；pdftotext 文字层 5,682 字符、无 U+FFFD，可提取 "5 / 9 → 0 / 9" "122 vs 95" "67 vs 55" "10 / 43" 等关键串；嵌入字体仅 NotoSansCJKsc-Bold / Regular 与 NotoSansMonoCJKsc-Regular（pdffonts；pdftohtml 逐字核对无回退字体——初稿的 π₀ 回退到 NotoSans，已改写为 π0）。
- 字体：本机 Noto Sans CJK SC（document.fonts.check true；本期不用 Serif），未加载外部字体。
- 页高注：Chrome 把 1700 px 页高输出为 1275.12 pt（与 026–031 相同），pdftoppm 栅格最后一行（0.16 px）为白；其上一行起即页底色，记为已知。
- **PDF 与 PNG 的竖向漂移**：pdftoppm 144 dpi 栅格（重采样到 2400×3400）与 PNG 的逐 120px 带最优竖向偏移为 0 → 2 → 3 → 4 css px（页底累积 4 px，打印布局的行盒取整比屏幕略紧）；残差 2.6–8.8、下采样后平均绝对差 8.7（文字边缘）。PDF 单页、页底两行为页底色（未被裁切），pdftotext -bbox 文字最大 yMax 1261.5 pt < 1275.1 pt。记为已知差异，不影响 PDF 自身无溢出。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套：reel/qa-geo.js＋reel/qa-extra.js（注入 poster.html 副本、`--dump-dom` 取回）＋/tmp/s032reel/qa3.js（沿用 026–031；本期把 path / polyline 的"包围盒 vs 文字"检查改为只由 qa8 的逐段采样精确检查——曲线包围盒会把图内所有文字误报）：overW / overH、[data-qa] 块两两相交、overflow 裁切、SVG 元素 getBBox vs viewBox、SVG 内 text–text / text–线 / text–面相交、全文最小字号；reel/qa-blank.py 行标准差空白带。
- 双缩放：同一 HTML 在 DSF=1（打印布局）与 DSF=2（PNG 布局）下逐块高度差 ≤ 1px，全套脚本两种缩放各跑一遍。
- 定点几何 qa4.js（叶子文本 Range 字形矩形 vs 自身盒、vs 所在块、两两相交）、qa5.js（多行逐行相交）、qa6.js（SVG 盒–盒、连线穿盒、箭头 / 圆点压文字）、qa7.js（文字越出所在盒）、qa8.js（marker 箭头、文字对全部 rect / circle、任意线宽线段穿文字）。
- qa9.js / qa9b.py（本期改写）：(a) 叶子文本 em 盒 vs 最近容器（.num / .card / .bound li / .cap / .lab / .ovl / .sub / .ch / .foot / 表格单元）——盒内文字不出盒；(b) 单行元素行数必须为 1；(c) nowrap 元素溢出；(d) **elOutBlock（本期新增）**：svg / table / .dotg / .gcell / .two / .ch / .bound 的包围矩形必须落在最近 [data-qa] 块内——补既有脚本查不出的"元素横向溢出压到邻栏"；(e) 两栏卡片自然高度（查栏内大片空白）；(f) 纸底内"整行同色"扫描（≥ 20px@2x 的段）；(g) 纸内左 / 右 / 上留白带与"边界框—页脚""页脚以下"非纸色像素；(h) PNG 前 40 色是否在调色板内；(i) 文字 / 背景对比度（WCAG）；(j) PDF 栅格 vs PNG 逐带偏移与残差、页数、页底行颜色。
- 另试 pdftotext -bbox-layout 的词框两两相交：Type 3 CJK 字体的词框高于行距（相邻行 oy 2.4 pt），不能作判据，只取"页外词 0、最大 yMax < 页高"。

## 生产期迭代（首检前的产出调整，不计重做；每一次实际渲染都列出）

1. 渲 1（初稿 --s=1.0）：qa.py overH=18、PDF 2 页；qa3 svgTextHit 1（实时轴标签压在斜纹矩形上）；最小字号 9.5（SVG 轴标）；qa-extra 把嵌套 data-qa（mast ⊃ 数字块、two ⊃ card）报成 overlap——改为只标叶块。
2. 渲 2（SVG 轴标 10px、SVG 高 236→200、九处文字修剪）：overH 0、页脚前空隙 7px；minFont 9.6。
3. 渲 3（§3 改为全宽点阵表）：gap.py boxOut 12——grid() 把三行点阵并排成一行、数字标签溢出单元格。
4. 渲 4（grid() 改为单 grid 三行、点 6px、表格 padding 收紧）：boxOut 0；空隙 0。
5. 渲 5（小于 10px 的字号统一抬到 10px、--s=1.008）：空隙 17 → 13；qa4 glyphOut 1（.num .v 行盒 1.25em 小于 em 盒、溢出 3px）→ 行高 1.42。
6. 渲 6（**首次跑全套 full.sh＝首检**）：DSF1 / DSF2 几何全 0，但像素抽检发现 §2 左卡绿色像素为 0——SVG 写死 width=1140 而卡片内容宽只有 597px，溢出 543px 压在右栏上；既有脚本查不出（qa-geo 只查 >1200、overlaps 只查 data-qa 对、qa3 只查同一 SVG 内部）。**判 fail**。同轮另见：红色文字对白底对比度 4.00（< 4.5）、π₀ 回退到 NotoSans。
7. 渲 7（**一次重做**：SVG 按卡片实宽 530 重绘；新增 elOutBlock 检查；红色压暗为 #d43a16；π₀ → π0）：全 0；对比度 ≥ 4.76；字体仅 Noto Sans CJK / Mono CJK。
8. 渲 8（一处事实性措辞订正——"比较未计 PPO 的预训练先验"改为"比较没算模型的先验起点（它本来就知道 G1 的几何）"——后复渲＝终稿）：全 0。

## 首检（渲 6）、重做（渲 7）与终检（渲 8）

- 首检（渲 6）判 **fail**：SVG 横向溢出压栏（见上）。重做一次（渲 7）后通过；渲 8 为措辞订正后的复渲，无 fail 项。**重做 1 次**。
- 终检（渲 8）读数：
  - qa-geo（DSF1 / DSF2）：overW=0、overH=0、wide=[]；[data-qa] 块在画布内（DSF1：mast 34–306 / ch§1 314–338 / o1a·o1b 342–593 / ch§2 601–625 / o2a·o2b 629–918 / ch§3 926–950 / o3t 954–1116 / o3a·o3b 1116–1283 / ch§4 1291–1315 / o4a·o4b 1319–1476 / bound 1484–1646 / foot 1659–1678；DSF2 各块相差 ≤ 1px）。
  - qa-extra（两缩放）：clipped=[]、overlaps=[]；Noto Sans CJK SC 加载；qa3 overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；最小字号 10（SVG 轴标与页脚注），正文 10.4–10.7px，标题说明 12.1px。
  - qa4：glyphOut=0、spill=0、glyphHit=0；qa5：77 个多行元素 277 行，lineHit=0；qa6：1 幅 SVG boxBox=0、lineThroughBox=0、polyBox=0、textPoly=0；qa7：盒内文字无需查项、越盒 0；qa8：本稿无 marker，箭头–盒 0、箭头–文字 0、文字–面 0、线穿文字 0；svgw 渲染比 1.000（530/530）。
  - qa9：boxOut=0、nowraps=0、elOutBlock=0（两缩放）；单行元素中 h1 为 2 行（设计如此），三处数字块值因同行两号字的行盒顶差被规则标出，但 .v 为 nowrap 且溢出检查为 0，实为单行；两栏自然高度 220 / 251（o1a 余 31px）、281 / 288、164 / 167、157 / 154；边界框到页脚 13px（DSF1）/ 11px（DSF2）。
  - 纸底空白：整行纸底色 ≥ 20px@2x 的段只有页顶内边距 30px@2x（15 css px）与块间距 21–28px@2x；内容底 3399/3400（其下为页底色）。纸内左 / 右 / 上留白带与"边界框—页脚""页脚以下"非纸色像素均为 0；页底色均匀（标准差 0）。
  - 点阵：§3 卡内墨色与红色像素抽检与 189 / 150 个完成点的量级一致（含表内文字，非精确计数）。
  - 调色板：PNG 前 40 色中在调色板外者均为文字抗锯齿混色与 LCD 次像素描边（如 (82,85,89)、(202,202,204)、(255,255,248)），单色占比 ≤ 0.22%。
  - 对比度：文字对底色最低 4.76（红字对白底），其余 ≥ 4.9（正文 12.6、灰字 6.4、绿字 5.3、墨字对黄条 13.8）。
  - PDF：单页、900×1275.12 pt；文字层 5,682 字符、无 U+FFFD；pdftotext -bbox 页外词 0、最大 yMax 1261.5 pt。
- 判定：**程序化实检通过、pending_visual_qa**。未目检项：时间轴斜纹块与文字的实际观感、3 × 3 × 3 格 ● ○ 的对齐、点阵在 2× 下的清晰度、红色在纸底上的实际色感、黄底高亮的密度。计入本期发布（032-1）。

## 提交注意

- 可编辑源 `poster.html` 按仓库 .gitignore `reel/*/poster.html` 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。
- 工具目录 /tmp/s032reel（qa / qa3–qa9 / qa9b / svgw / gap / pdfbbox / full.sh，自 /tmp/s031reel 复制并改路径、新增 elOutBlock 与调色板参数）；未写入 /tmp/s029reel、/tmp/s030reel、/tmp/s031reel。
