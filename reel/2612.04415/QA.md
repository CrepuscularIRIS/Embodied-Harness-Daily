# QA — 2612.04415 InSync（逐项操作票 · 信用分算例 · 两步消融条图 · Table 1 / 2）

## 版式

- 版式：逐项操作票。米色票面纸底（#f3efe4）＋墨蓝题头（#17284c）带芥黄底边（#d9a21b）与圆形"逐"章；右侧 2×2 大数卡（75.7 / 83.7、144/152、20.6 → 35.8、3.9× / 4.5×）；章节头为墨蓝 § 号块＋衬线标题＋点线引线＋右对齐出处；白卡墨蓝顶线。§1 两卡（回合级奖励 vs 实测）＋"一条两回合、两条都成功的 rollout"算例图（两行四格，朱红框标出被罚回合；右侧灰 / 灰 / 墨蓝三格对比回合级、只加惩罚、逐回合三种记法）；§2 操作票表（回合 / 命令 / 执行前与执行后核对 / System 1 执行与反馈）＋"一步训练里发生了什么"七盒流程 SVG（芥黄描边为两道核对，带下一回合回环）＋验证器 / 奖励与优势 / 训练设置三卡；§3 Table 3 两步消融五条条图（柱右 成功率｜不一致率）＋Table 1 四行两骨干表＋Table 2 七行两种 System 1 表与三处迁移卡＋算力账 / 作者原话 / 读法三卡；墨蓝虚线边界框（边界 / 对读两栏）；页脚墨蓝双线。
- 与近三期（026 预登记台账 / 对练记分卡 / 套盒装配图，027 航海图舵角限位 / 点字卡 / 逃生间平面图，028 取景框 / 裁决回执）及在库其余 79 张均不同源：在库 RL / 后训练类母题为 26196 工序流转卡（深炭底＋琥珀斜纹）、36868 预登记台账（淡暖横线格＋深青）、26414 深色天平双轨对照；本篇以"操作票 + 逐项核对 + 回合优势账"为核心，配色墨蓝 / 芥黄 / 朱红亦不同。版式按"逐回合记功 = 操作票逐项勾票"设计。

## 渲染

- google-chrome 156 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（`@page{size:1200px 1700px;margin:0}`，单页 900×1275.12 pt）；pdftotext 文字层 6,052 字符，可提取 "75.7" "83.7" "−0.75" "优势 +0.25" "16.86 降到 14.24" "λ·Σv" 等；嵌入字体仅 NotoSansCJKsc-Bold / Regular 与 NotoSerifCJKsc-Bold，无回退字体。
- 字体：本机 Noto Serif / Sans CJK SC（document.fonts.check 均 true），未加载外部字体；PDF 文字层无 U+FFFD。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套：reel/qa-geo.js＋reel/qa-extra.js（注入 poster.html 副本、`--dump-dom` 取回）＋/tmp/s029reel/qa3.js（沿用 026–028）：overflowAny、SVG 元素 getBBox vs viewBox、SVG 内 text–text / text–线 / text–面相交、全文最小字号；reel/qa-blank.py 行标准差空白带。
- 定点几何 /tmp/s029reel/qa4.js：全部叶子文本的 Range 字形矩形 vs 自身元素盒（glyphOut）、vs 所在 [data-qa] 块（spill）、两两相交（glyphHit）。
- SVG 渲染比例 /tmp/s029reel/svgw.js：每幅 SVG 的 viewBox 宽 vs 渲染宽。
- **qa5（本期新增）**：多行文本（h1 / .de / .k / .n / p / li / 单元格）逐行的 Range 字形盒纵向相交——028 的 03306 首检失分项（h1 两行 em 字形盒重叠）在此变为常规检查。
- **qa6（本期新增）**：SVG 内 data-qa-bg 盒两两相交、连线（line / polyline）是否穿过盒内部、箭头 / 圆点是否压到文字、文字是否与 polygon / circle 相交。
- **qa7（本期新增）**：SVG 内文字是否越出所在盒（qa3 对带 data-qa-bg 的盒不查文字–面相交，越盒会漏检）。
- 像素边距：题头 / 底边 / 纸底 / 页脚线取色；题头以下左右页边与页底的暗像素计数。

## 生产期迭代（判首检前的产出调整，不计重做）

1. 渲 1：overW=0、overH=0；svgTextHit 1（条图横轴 "100%" 刻度与右下注记相交）；左侧装订带使 qa-blank 失明（每行都有暗带）——bound 止于 1438、页脚 1671，233px 空带未被报出；mast 241（大数卡说明 5 行）。
2. 渲 2：去掉装订带与注记、大数卡说明压到 3 行、§2 加流程 SVG、§3 加第三行三卡 → overH=17（内容 1717）。
3. 渲 3：条图行距 24 → 22（viewBox 150 → 140）、注记压到 2 行、§3 第三行三卡压缩 → overH=0；qa5 lineHit 1（操作票表首列 th 两行、行距 12.1px 小于字形盒）。
4. 渲 4：操作票表列宽 190 → 252（该格回到一行）、单元格 line-height 1.24 → 1.3 → 三件套 / qa4 / qa5 / qa6 / qa7 / svgw 全部干净（mech 590–674）。
5. 渲 5（事实措辞修正，按 020 / 025 先例不计重做）：Table 1 注记原写"Gemma 上 GRPO 的不一致率 14.24 反高于 SFT"——核对 Table 1 发现 16.86 → 14.24 是下降，改为"Gemma 上 GRPO 只把不一致率从 16.86 降到 14.24，GiGPO 的成功率（69.7）还低于 GRPO（74.3）"；版面读数不变。

## 首检（= 渲 5）

- qa-geo：overW=0、overH=0，wide=[]；[data-qa] 块边界在画布内（mast 0–215 / ch1 221–245 / o1 249–333 / o1b 341–556 / ch2 562–586 / mech 590–674 / flow 682–827 / o2 835–950 / ch3 956–980 / o3 984–1195 / o3b 1203–1405 / o3c 1413–1512 / bound 1518–1666 / foot 1671–1690）。
- qa-extra：clipped=[]、overlaps=[]；Noto Serif / Sans CJK 均加载；overflowAny=[]。
- SVG：三幅（算例图 / 流程图 / 条图）svgOutOfViewBox=[]、svgTextHit=[]；qa6 boxBox=0、lineThroughBox=0、polyBox=0、textPoly=0；qa7 盒内文字 51 处、越盒 0；渲染比 1.00 / 1.00 / 1.004（528 → 530）。
- qa-blank：content_bottom=3378/3400（99.4%），无 ≥60px@2x 空带；bound 与页脚间距 5px。
- qa4：glyphOut=0、spill=0、glyphHit=0；qa5：46 个多行元素 222 行，lineHit=0。
- 像素抽检：题头 (23,40,76)、芥黄底边 (217,162,27)、纸底 (243,239,228)、页脚线 (23,40,76) 与 CSS 一致；题头以下左右页边与页底暗像素 0。
- 最小字号 9.3px（表头"回合"，非 SVG）；SVG 内最小 9.6px（实渲染 9.6px）；PDF 单页、文字层可提取、无 U+FFFD。
- BAD=0：无溢出 / 无裁切 / 无重叠（含 SVG 内几何相交、字形盒、行距）/ 无页面级空白带 / 字体加载 / 单页 PDF。
- 判定：**首检通过，零重做**；程序化实检通过、**pending_visual_qa**（未目检：算例图右侧三格与四格的对位、流程图回环与底注的间距、条图柱右数字的可读性）。计入本期发布（029-1）。

## 提交注意

- 可编辑源 `poster.html` 按仓库 .gitignore `reel/*/poster.html` 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。
