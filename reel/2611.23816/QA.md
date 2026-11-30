# QA — 2611.23816（车间维修工单 / workshop repair job card）

## 版式

- 版式：车间维修工单。浅工业灰纸底（#eceff1）＋深板岩题头（#22303c）带安全橙票头条（#e0741c，"工单号 / 对象 / 故障 / arXiv"四字段）与橙色底边；题头右侧 2×2 工单大数卡（0.99 / 17/49 / 32 / 89–94，左侧橙边）；§1 两张穿孔挂单式故障标签（响故障红边、静默故障黄边，各微旋 −1.5° / +1.2°）＋三道路线图（示意）＋右侧"agent 拿到什么 · 三道检查"与两枚旋转印章"已验证 ✓ / 未修全 ✗"；§2 验证器自检三卡（592/592 · 1480/1480 · 132 漏放 / 0.79 · 0.84 泄露 / 94/94 · 69/94 参考程序）；§3 五行 Table 3 工单记录表＋右列"双故障 50 题去向"堆叠条＋三条备注卡；§4 深板岩设置卡＋三列梯形条（自选探测 / 同样观测 / 加签名表）＋三条参考卡；§5 真集严格 / 宽松双条四行；§6 红色虚线"边界"框含收录理由；深板岩双线页脚。与 021–023 期 9 张（对局谱 / 工序卡 / 家电手册 / 试验矩阵 / 取芯剖面 / 双岸流转 / 测量手簿 / 地形图 / 夜间口岸）及在库其余 63 张均不同源：在库单据类有 25179 复式账簿（米色账本纸 + 绿 / 红双色）、26376 契约文书（米白 + 靛蓝条款卡 + 圆章）、19198 货运交接单（白底 navy 左粗边）、13039 化验单（字段栏 + 斜印章）——本篇为灰纸 + 板岩 + 安全橙的维修工单，母题（穿孔挂单 / 印章 / 工单去向条）与配色均不同。
- 结构（上→下）：票头条＋题头＋大数 → §1 一张工单（响 / 静故障与"已验证"） → §2 验证器自检 → §3 修复轨 Table 3 → §4 诊断轨 Table 4 梯形 → §5 真集 Table 5 → §6 边界＋收录理由 → 页脚。

## 渲染

- google-chrome 156.0.8078.79 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（`@page{size:1200px 1700px;margin:0}`，单页 900×1275 pt；pdftotext 文字层可提取，含 17/49、修全等）。
- 字体：本机 Noto Serif / Sans CJK SC（document.fonts.check 均 true），未加载外部字体。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套同 023（reel/qa-geo.js＋reel/qa-extra.js 合并注入 poster.html 副本末尾、`--dump-dom` 取回；另加 overflowAny = 叶子元素 scrollW/H vs clientW/H；reel/qa-blank.py 行标准差空白带）。
- 定点几何检查（三件套盲区）：旋转挂单 / 印章的 getBoundingClientRect（含 transform）vs 相邻文字 Range 实际字形矩形；堆叠条各段 scrollWidth / clientWidth；§4 梯形条标签是否在条内；SVG path getBBox 是否在 viewBox 内；全文最小字号。

## 生产期迭代（判 fail 前的产出调整，不计重做）

1. 渲 1：GPT-5.5 行末多一个 `</div>`，后四块（ch5 / real / bound / foot）逃出 .inner、梯形网格只剩两行——overH=417、.lad 宽 293；修正标签后 overH=0。
2. 渲 2：.big4 第 4 卡"27–38 → 89–94"横溢 26px（sw 344 > cw 318）、题头大数行盒 27 < 字形盒 31；改为"89–94/94"并把 27–38 移入说明、行高 1.25；题头底 24px 空带（73px@2x）→ padding-bottom 14→5 后消失；kicker 标签字形盒超行盒 → line-height 1.6 + padding。
3. 渲 3：bound 与页脚间 34px 空带（67px@2x，foot margin-top:auto 的余量）→ bound padding 8→10、行高 1.46→1.56 后 content_bottom 98.7%、无空带；印章旋转 −6°/+4° → −4°/+3°，.stamps 上下 padding 8/5。
4. 渲 4：三道路线图两条轨迹越出 viewBox（y −6 / 74）被裁 → 改为 viewBox 内；两处措辞修正（"32 处这样的遗留之一"→"主运行里这类遗留共 32 处"，运行例不在主运行内；图注"修全数差一倍"→"17–26 个"）。

## 视觉检查（首检 = 渲 4）

- qa-geo：overW=0、overH=0，wide=[]；13 个 [data-qa] 块边界在画布内（mast 0–214 / ch1 223–253 / job 258–509 / ch2 518–548 / self 553–695 / ch3 704–734 / t3 739–878 / notes 903–975 / ch4 984–1014 / diag 1019–1229 / ch5 1238–1268 / real 1273–1443 / bound 1452–1630 / foot 1656–1678）。
- qa-extra：clipped=[]、overlaps=[]、fonts Noto Serif / Sans CJK 均加载。
- overflowAny：仅 .tagrow（旋转挂单 sh 89 vs ch 85，transform 使视觉盒四角外伸 4px，overflow visible、下方 .routes margin-top 9px）——设计所致，非裁切。
- qa-blank（全图）：content_bottom=3355/3400（98.7%），无 ≥60px@2x 空带。
- 定点检查：两张挂单视觉盒 vs 上方标题 / 下方路线图 oy = −5.6 / −6.3（不交叠）、两挂单间 ox = −8.1（8px 间隙），挂单内文字 Range 矩形均在盒内；两枚印章 vs 上下 .vnote 字形矩形 oy = −14.9 / −5.6 与 −14.1 / −4.9（不交叠）、两印章间 ox = −7.9，印章文字在盒内；堆叠条 12 个带字分段 scrollWidth = clientWidth；§4 梯形 15 格 .sub 与条内标签均在格 / 条内；三幅 SVG 的 polyline / path getBBox 均在 viewBox 内；全文最小字号 9.5px（kicker 标签），正文 ≥10.2px。
- 像素抽检：题头 (34,48,60)、橙带 (224,116,28)、Table 3 表头与页脚线同板岩色、纸底 (236,239,241)，位置与 data-qa 坐标一致。
- PDF：单页，文字层可提取（11,158 字符；旋转印章文字在 pdftotext 中与相邻行交错，为提取伪影）。

## 终版

- BAD=0：无溢出 / 无裁切 / 无重叠 / 无页面级空白带 / 字体加载 / 单页 PDF。
- 判定：程序化实检通过（零重做；渲 1–4 为生产期迭代）；**pending_visual_qa**（未实开渲染图目检挂单 / 印章位置、表格可读性与中文断行）。计入本期发布（024-1）。
