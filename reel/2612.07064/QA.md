# QA — 2612.07064 Which Errors Change the Stop?（停车尺 · 距离序列 SVG · Table III 尺度扫描 · Table V 回放 · Table I 诊断 · 0.29 m 尺）

## 版式

- 版式：路缘停车尺（道路标线 / 路缘尺）。沥青灰页底（#b9bcb7，四边各 12px）上是浅混凝土色卡纸（#e8e9e4，1176×1676），卡纸顶部 14px 沥青色（#3a3f45）横条；等宽字体的页眉信息行（左：Which Errors Change the Stop? · Exact Stopping Diagnostics for VLN · 停车尺 032-3；右：arXiv 2612.07064v1 · 2026-12-04 · B 类审计）；交通黄底墨字的规格条（R2R val-unseen 1,839 回合 | RxR 诊断 32 条 | 13 条闭环回放 | 成功半径 τ＝3 m | 三种停止规则）；单行无衬线大标题（信号红半句）＋左侧红块的副题；四枚白底数字块（黑 / 红顶线）；章节头为"黄底 § 号块＋粗体标题＋灰点线引线＋右对齐出处"；卡片白底，左边线按卡分色（墨＝账本、红＝停止规则与阈值、蓝＝目标 / 几何）；§2 左卡距离序列 SVG（黄带 G、τ 线、红虚线触发线、实线 d / 虚线 d′、三枚触发点与错行标签、图下图例）；§2 右卡 Table III 与三根红条；§3 回放表；§4 Table I 与"3 m 半径 / 0.29 m 可修复"尺；边界框红虚线两栏；页脚墨线。全文无衬线（Noto Sans CJK SC ＋ 页眉行的 Noto Sans Mono CJK SC）。
- 与近三期（029、030 浅色纸底＋衬线题头＋圆形章；031 深藏青片基）及本期另两张（032-1 赛道计时卡、032-2 嫁接记录卡）不同源：母题"停车尺"为沥青灰＋交通黄＋信号红、以距离序列图为主图，在库未用（22584 的"工程蓝图网格"是青图底 40px 网格，本篇无网格）。母题只作版式，不主张道路交通隐喻。

## 渲染

- google-chrome 156 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（单页 900×1275.12 pt）；pdftotext 文字层 5,815 字符、无 U+FFFD，可提取 "129 → 20" "2.8–6.6%" "0.29 m vs 12.9 m" "4 / 2 / 1 / 0" "not a deployment" 等；嵌入字体仅 NotoSansCJKsc-Bold / Regular 与 NotoSansMonoCJKsc-Regular（pdftohtml 逐字核对：初稿的 d̂、S₀ 回退到 NotoSans，已改写为 d′、S0）。
- 字体：本机 Noto Sans CJK SC，未加载外部字体。页高注同 032-1。
- PDF 与 PNG 的竖向漂移：逐 120px 带最优竖向偏移 0 → 1 → −1 → −2 → −3 css px（页底累积 −3 px），残差 1.3–8.0，平均绝对差 8.3。PDF 单页、页底两行为页底色；pdftotext -bbox 页外词 0、最大 yMax 1261.6 pt。

## 检查方法

- 同 032-1（qa-geo / qa-extra / qa3 / qa4–qa8 / svgw / qa9+qa9b 双缩放）。本期 1 幅 SVG（530×252）：两条曲线与三条竖虚线用 path 画，qa3 对 path / polyline 的包围盒文字检查已改为只由 qa8 逐段采样（曲线包围盒会误报图内全部文字）；qa6 盒–盒 0、连线穿盒 0、文字–面 0；qa7 盒内文字 2 处越盒 0；qa8 线穿文字 0。

## 生产期迭代（首检前，不计重做）

1. 渲 1（初稿 --s=1.0）：页脚前空隙 53px；§2 / §3 两栏自然高度 244 对 179、298 对 220。
2. 渲 2（"尺度带"要点由 §3 移到 §2；--s=1.05）：空隙 19。

## 首检、重做与终检

- 首检（渲 3，full.sh）：qa3 svgOutOfViewBox 3（右上三条图例文字越出 viewBox：569 / 532 / 550 > 530）、svgTextHit 多处（图例压曲线包围盒、"真距离 d"标签压曲线、A / B / C 字母压曲线）、qa8 segText 3（标签与 C 压曲线）、pdffonts 见 NotoSans 回退（d̂、₀）——**判 fail**。
- 重做（一轮内三次渲染）：渲 4（SVG 重绘：图例移到图下两行，三个触发帧用竖虚线＋图下错行标签，去掉压曲线的曲线标签；d̂ → d′、S₀ → S0、m_{t−1} → m(t−1)；qa3 的 path / polyline 包围盒误报改为由 qa8 精确段检测）→ svgTextHit 残留 3 处 1px 行距相触、空隙 0；渲 5（行距 +4、viewBox 252、--s=1.03）→ 全 0、空隙 6；渲 6（--s=1.02）→ 空隙 28。**重做 1 次**，通过。
- 渲 7（一处事实性措辞——"Habitat/ICP 六档"改为分列三档位（Habitat/ICP 三档、PyBullet/ICP 两档、PyBullet/ORB 一档）——后复渲＝终稿）：全 0。
- 终检（渲 7）读数：
  - qa-geo（DSF1 / DSF2）：overW=0、overH=0、wide=[]；[data-qa] 块（DSF1：mast 38–311 / ch§1 319–344 / o1a·o1b 348–518 / ch§2 526–551 / o2a·o2b 555–843 / ch§3 851–876 / o3a·o3b 880–1146 / ch§4 1154–1179 / o4a·o4b 1183–1459 / bound 1467–1631 / foot 1659–1678；DSF2 相差 ≤ 4px，均在画布内）。
  - qa-extra：clipped=[]、overlaps=[]；qa3 overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；最小字号 10（SVG 内 9 处文字与注），正文 10.6–11px（--s 1.02）。
  - qa4：glyphOut=0、spill=0、glyphHit=0；qa5：54 个多行元素 230 行，lineHit=0；qa6 / qa7 / qa8 全 0；svgw 1.000。
  - qa9：boxOut=0、nowraps=0、elOutBlock=0；h1 2 行（设计），三处数字块值为同行两号字误标、实为单行；两栏自然高度 169 / 169、283 / 249、267 / 223（§3 右栏余 44px，为本篇最大不平衡）、275 / 238；边界框到页脚 28px（DSF1）/ 32px（DSF2）。
  - 纸底空白：整行纸底色 ≥ 20px@2x 只有页顶内边距 30px@2x、块间距 21–22px@2x 与边界框—页脚 63px@2x（31 css px，含页脚上边距）；纸内四周留白带（按 14px 顶条修正区域）与页脚以下非纸色像素 0；页底色均匀。
  - 调色板：前 40 色中在调色板外者为抗锯齿混色与次像素描边，单色占比 ≤ 0.21%。
  - 对比度：文字对底色最低 6.18，其余 ≥ 6.8（红字 12.6、蓝字 6.8、黄底墨字 13.9、黄带墨字 15.9）。
  - PDF：单页；文字层 5,815 字符、无 U+FFFD；页外词 0。
- 判定：**程序化实检通过、pending_visual_qa**。未目检项：距离序列图两条曲线的区分度（实线 2px 对虚线 1.5px）、三枚触发点与竖虚线的对位、黄带与黄底标签的层次、§4"尺"上三段文字的间距、§3 右栏底部 44px 余白的观感。计入本期发布（032-3）。

## 提交注意

- 可编辑源 `poster.html` 按 .gitignore 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。工具目录 /tmp/s032reel。