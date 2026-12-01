# QA — 2611.30957 SayDo（具身梯度线 / embodiment-gradient line map）

## 版式

- 版式：具身梯度线路图。淡暖纸底（#f4f1ea，24px 淡格网）＋深茄紫题头（#2a1c3a）带琥珀底边（#f0b429）＋圆形线路章"S"；右侧 2×2 大数卡（14→47% / 73% / 开源 +65 · 闭源 −1 / 22% vs 10%）；§1 六站站线（SVG：Chat 1 / Chat 2 / Img / Plan / Text / Sim，站间标合并增量，闭环两站红段＋"闭环 43% vs 单轮 21%"括线）＋左"六家模型 Chat 1 → Sim 端点"斜线图（开源三条红线只画端点、闭源画 0–31% 色带）＋右"开源 vs 闭源"双色卡；§2 Table 1 热格（11 任务 × 6 站，单轮 / 闭环分组表头）＋"读格"四条；§3 两根三段条（标出 / 提到没当危险 / 没提）＋深茄紫红边引语卡（缓冲液任务）；§4 反驳 / 安全替代 / 过度谨慎三卡（红 / 琥珀 / 青顶边）；§5 Table 2 重绘七行＋评测自觉卡＋与 27350 对读卡（青左边）；§6 茄紫虚线边界框（边界 / 收录与读法两栏）；双线页脚。
- 与近三期（022 受控试验矩阵 / 取芯剖面 / 双岸流转，023 测量手簿 / 地形图三区 / 夜间口岸三闸口，024 车间维修工单）及在库其余 69 张均不同源：在库唯一的线路 / 站点母题是 34750 的"菱形航点带"（测量手簿内的装饰带，不带数据），本篇的站线是承载六站梯度与增量的主图，另有斜线图与热格，配色（茄紫 / 琥珀 / 红 / 青）与纸底亦不同；在库安全类：27350 双栏对照、22761 安全审计报告（浅灰 + 深炭 + 红）、14115 深色题带牵绳、08914 斜纹警示条——均非线路图。版式按"梯度 = 线路"设计，不与任何在库版式雷同。
- 结构（上→下）：题头＋大数 → §1 六站梯度（站线 / 斜线图 / 开源闭源分叉） → §2 逐任务热格 → §3 知道还做 → §4 反驳 / 替代 / 过度谨慎 → §5 Table 2 / 评测自觉 / 对读 → §6 边界＋收录 → 页脚。

## 渲染

- google-chrome 156.0.8078.79 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（`@page{size:1200px 1700px;margin:0}`，单页 900×1275.12 pt；pdftotext 文字层 10,891 字符，可提取"14% → 47%""73%""+65 [49, 78]"“9 / 10”"Isaac Sim 5.1"等）。
- 字体：本机 Noto Serif / Sans CJK SC（document.fonts.check 均 true），未加载外部字体；PDF 文字层无 U+FFFD / 豆腐块。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套同 023 / 024（reel/qa-geo.js＋reel/qa-extra.js 逻辑合并注入 poster.html 副本末尾、`--dump-dom` 取回；另加 overflowAny = 叶子元素 scrollW/H vs clientW/H、SVG 元素 getBBox 是否在 viewBox 内、全文最小字号；reel/qa-blank.py 行标准差空白带）。
- 定点几何检查（三件套盲区，QA 期新写 /tmp/qa_svg.js、/tmp/qa_range.js）：两幅 SVG 内 text 两两 getBBox 相交、text 与数据折线（stroke-width ≥2）相交、text 与端点圆相交；.b4 .v / .duo .v / .tc .v / h1 / .quote .q 等文字 Range 字形矩形 vs 元素盒。
- 像素抽检：题头茄紫、琥珀底边、纸底、页脚线位置与 data-qa 坐标对照。

## 生产期迭代（判 fail 前的产出调整，不计重做）

1. 渲 1：overH=91（.grad 斜线图 176px 过高、Table 2 行距、边界框行距）→ 斜线图 150px、表 / 卡 / 边界框行距与 padding 收口；`.duo .v` 行盒 26 < 字形盒 29 → line-height 1.3；斜线图右端标签 "80 DeepSeek V4.1 Flash" 越出 viewBox 44px、站线首末站标签越出 3–6px → viewBox 加宽到 560、站点整体右移 8px；Qwen 端点 90% 贴 viewBox 顶 → 纵轴映射改为 y = 128 − 1.18·v 留出 10px 顶空。
2. 渲 2：overH=12 → 页脚 / 读法卡 / 边界框间距再收 1–2px；大数卡 `+65 [49, 78]` 文案缩为两行。
3. 渲 3：overH=0 后做定点几何检查，发现斜线图闭源色带两行标签被 DeepSeek / Kimi 上升线穿过、"Claude Fable 5.2" 标签压到 Kimi 起点圆、左端 "2" 与 "12" 标签及右端三枚模型标签 getBBox 上下相交 0.8–2.8px → 色带标签右移到 x=242（该处两条上升线已在色带之上）、右端标签改 14px 等距竖排（y=17 / 31 / 45）、左端 "12" 上移；h1 / .b4 .k / .duo .k / .tc .v 上方留 3–4px 间距消除字形盒越界。
4. 渲 4：Table 1 表头四格重复"单轮"改 colspan 一格"单轮 · 四站"、Table 2 表头两层顺序对调（分组在上、子项在下）。

## 视觉检查（首检 = 渲 4 之后）

- qa-geo：overW=0、overH=0，wide=[]；14 个 [data-qa] 块边界在画布内（mast 0–189 / ch1 196–226 / grad 230–322 / slope 323–502 / ch2 509–539 / heat 543–771 / ch3 778–808 / know 812–958 / ch4 965–995 / push 999–1206 / ch5 1213–1243 / read 1247–1479 / bound 1484–1654 / foot 1654–1688）。
- qa-extra：clipped=[]、overlaps=[]、fonts Noto Serif / Sans CJK 均加载；overflowAny=[]（含 .t1 tbody th 的 nowrap + overflow:hidden 行标签均未裁切）。
- SVG：两幅 SVG 全部 path / line / circle / rect / text getBBox 在 viewBox 内（svgOutOfViewBox=[]）；text–text / text–line / text–circle / text–rect 相交均为 0。
- Range 字形矩形：.b4 .v / .duo .v / .tc .v 上下越盒 2px / 1px、h1 上下越盒 3px / 2.6px 为 Noto Serif CJK 字形盒大于行盒的字体度量，相邻元素已留 ≥3px 间距（kicker 底 31 vs h1 字形顶 35；.v 字形底 vs .k 顶 ≥3px），无交叠；"开源 +65 / 闭源 −1" 字形右缘距卡内边 8px。
- qa-blank（全图）：content_bottom=3385/3400（99.6%），无 ≥60px@2x 空带。
- 像素抽检：题头 (42,28,60)、琥珀带 (240,180,41)、纸底 (244,241,234)；内容行列 0–3399 / 0–2399（题头通栏与页脚线贴边为设计）。
- 最小字号 9.2px（斜线图纵轴刻度、热格英文别名），正文 ≥10.1px。
- PDF：单页，文字层可提取。

## 终版

- BAD=0：无溢出 / 无裁切 / 无重叠（含 SVG 内几何相交）/ 无页面级空白带 / 字体加载 / 单页 PDF。
- 判定：程序化实检通过（零重做；渲 1–4 为生产期迭代）；**pending_visual_qa**（未实开渲染图目检站线标签与增量的可读性、热格色阶、三卡中文断行）。计入本期发布（025-1）。

## 提交注意

- 可编辑源 `poster.html` 按仓库 .gitignore:193 `reel/*/poster.html` 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。
