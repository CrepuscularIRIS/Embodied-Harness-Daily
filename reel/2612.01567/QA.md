# QA — 2612.01567 ArbiterVLN（航海图 · 舵角限位 + 有界仲裁图 + 结局流转 2×2）

## 版式

- 版式：航海图 / 舵角限位。淡暖海图纸底（#f1ead6，56px 经纬格线）＋深航海蓝题头（#16324a）带砖红底边（#b5452f）与圆形"限"章；右侧 2×2 大数卡（+1.9–4.4 pp / −8.4～−25.4 / 256 ⁄ 176 / 0.84–4.17）；§1 路线示意（走错转角、过早 STOP、离路线 >3 m）＋"策略块为最优候选 24.6%"条＋三枚数据片（5.5% 动作 / 56.82→81.78 / 7,705 回合）与"三道难关"卡；§2 机制图：候选集盒 → 策略先验条（±α 阴影、Δ 括线、"Δ ≤ 2α 才可能翻转"）→ 两个 critic 盒 → 两阶段仲裁盒 → 边际分位校准盒（三根等比短条）；§3 Table 1 六行五列 + Table 2 五行五列；§4 α=∞ 三根负向条（零线、翻转率注记）+ 挽回 / 弄丢双色条三行；§5 2×2 结局流转矩阵（保留 / 弄丢 / 挽回 / 仍败）+ 决策层三条范围线；深蓝虚线边界框（边界 / 对读两栏）；双线页脚。
- 与近三期（024 维修工单，025 具身梯度线路图，026 预登记台账 / 对练记分卡 / 套盒装配图）及在库其余 74 张均不同源：在库导航类母题为 27499 地形图三区、26414 深色天平双轨、04080 信息双路线图，本篇以"限位"为核心——先验条 + 有界修正带 + 2×2 结局流转，海图经纬格与航海蓝 / 砖红 / 黄铜配色亦不同。版式按"仲裁 = 有界的舵角"设计。

## 渲染

- google-chrome 156.0.8078.79 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（`@page{size:1200px 1700px;margin:0}`，单页 900×1275.12 pt；pdftotext 文字层 5,339 字符，可提取"验证器不能说了算""61.17""256""−16.4""弄丢 501""仍败 538""10.1–11.9%""70.20""169→209"等）。
- 字体：本机 Noto Serif / Sans CJK SC（document.fonts.check 均 true），未加载外部字体；PDF 文字层无 U+FFFD。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套（reel/qa-geo.js＋reel/qa-extra.js 注入 poster.html 副本、`--dump-dom` 取回）＋/tmp/s027/qa3.js（沿用 026）：overflowAny、SVG 元素 getBBox vs viewBox、SVG 内 text–text / text–线 / text–面相交（跳过 data-qa-bg 背景矩形与文字容器）、全文最小字号；reel/qa-blank.py 行标准差空白带。
- 定点几何（/tmp/s027/qa4.js）：全部叶子文本的 Range 字形矩形 vs 自身元素盒（glyphOut）、vs 所在 [data-qa] 块（spill）、两两相交（glyphHit）。
- 像素抽检：题头深航海蓝 (22,50,74)、砖红底边 (181,69,47)、纸底 (241,234,214)、页脚区纸底。

## 生产期迭代（判 fail 前的产出调整，不计重做）

1. 渲 1：overH=0 但 bound 与页脚之间 160px 空带；§4 负向条用 transform 平移越出 viewBox（wide 两项）；svg1 "目标""过早 STOP" 越界、路线 path 的 bbox 与文字假阳性相交；§2 "Δ" 标签与候选盒文字相交、校准盒两行注记相交 → 路线改 line 段、负向条改零线在右、校准盒重排、加 §5 结局流转行补空。
2. 渲 2：overH=0、空带消失；svg1 "89.3%" 行过宽越界、svg6 范围条宽度算错越界、2×2 注记越出 viewBox → 底行拆两段、范围线改 min–max 线段 + 端点、viewBox 加高。
3. 渲 3：svg1 "起点" 与底部标签、"走错转角" 与路线竖段相交 → "起点" 上移、"走错转角" 改到虚线分支下方；svg6 两行说明文字穿过网格线 → 移入卡片正文。
4. 渲 4：全部读数干净（见下）。
5. 渲 5（措辞核对，几何不变）：边界第一条由"ρ*=0.8 在 StreamVLN 早期实验（含 val-unseen 扫描）选定"改为"早期实验选定后沿用（Fig. 4 的 ρ 扫描画在 val-unseen 上）——开发重叠未明说"，与原文 §4.1 一致。

## 视觉检查（首检 = 渲 4）

- qa-geo：overW=0、overH=0，wide=[]；13 个 [data-qa] 块边界在画布内（mast 0–190 / ch1 196–225 / o1 229–432 / ch2 438–467 / mech 471–783 / ch3 789–818 / two 822–1088 / ch4 1094–1123 / two2 1127–1316 / ch5 1322–1351 / two3 1355–1523 / bound 1528–1670 / foot 1671–1690）。
- qa-extra：clipped=[]、overlaps=[]、fonts Noto Serif / Sans CJK 均加载；overflowAny=[]。
- SVG：四幅 SVG（路线 / 机制 / 负向条 / 挽回弄丢条 / 范围线）全部元素 getBBox 在 viewBox 内（svgOutOfViewBox=[]）；text–text / text–line / text–rect 相交均为 0（svgTextHit=[]）。
- Range 字形矩形：glyphOut=0、spill=0、glyphHit=0。
- qa-blank：content_bottom=3379/3400（99.4%），无 ≥60px@2x 空带。
- 像素抽检：题头 (22,50,74)、砖红带 (181,69,47)、纸底 (241,234,214) 与 CSS 一致。
- 最小字号 9.3px（SVG 内注记），正文 ≥9.6px。
- PDF：单页，文字层可提取。

## 终版

- BAD=0：无溢出 / 无裁切 / 无重叠（含 SVG 内几何相交与字形盒）/ 无页面级空白带 / 字体加载 / 单页 PDF。
- 判定：程序化实检通过（零重做；渲 1–5 为生产期迭代）；**pending_visual_qa**（未实开渲染图目检 §2 机制图的先验条 / 阴影 / Δ 括线对位与 §5 矩阵可读性）。计入本期发布（027-1）。

## 提交注意

- 可编辑源 `poster.html` 按仓库 .gitignore:193 `reel/*/poster.html` 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。
