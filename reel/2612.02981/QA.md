# QA — 2612.02981 ANCHOR（信号所放行台 · 决策回路 · OSR→SR 百格图 · 留一消融条图 · Table II / III / IV）

## 版式

- 版式：信号所放行台。暖象牙纸底（#f1ebdc）＋深靛题头（#2b2a63）带红 / 琥珀 / 绿三色灯牌排（四枚深底灯罩：48 → 63、72 = 72、28–39、26.6 → 67.3）与圆形"放"章；题头底部一条铁轨带（象牙双轨＋琥珀枕木）。章节头为"§ 号块＋三灯信号机小图标＋衬线标题＋点线引线＋右对齐出处"；卡片象牙底、深靛顶线。§1 两卡（现行做法 vs 四条不变量 R1–R4 与 Eq. 1–3）；§2 "一步决策在运行时里怎么走"回路 SVG（上排 ①②③ 向右、下排 ④⑤⑥⑦ 向左、左侧回环；③ 右侧三灯信号机，rej 红线回到 ①、corr 琥珀自环、exec 绿线进 ④；下方 Table I 十二个原语行）＋ Table V 留一消融六行条图（条右 SR｜SPL，右列作者归因）；§3 两幅 10×10 百格图（绿 / 琥珀 / 灰，图下计数，右侧图例与转化率）＋ Table II 六行节选与基线出处、代价注；§4 Table IV 换骨干两行表与读法 ＋ OmniGibson 五任务 RLC / ANCHOR 双条图（含均值行）；深靛虚线边界框（边界 / 对读两栏）；页脚深靛双线。
- 与近三期（027 航海图舵角限位 / 点字卡 / 逃生间平面图，028 取景框 / 裁决回执，029 逐项操作票 / 自举配方卡 / 助教错题本）及在库其余 77 张均不同源：在库导航接口类母题为 27499 地形图三区（沙黄＋深绿）、01567 航海图（淡暖海图＋深航海蓝）、03306 取景框（淡青灰＋深绿）、26414 深色天平（深蓝黑底）；在库同用信号 / 闸口意象的 24100 夜间口岸三闸口为深藏青底＋黄铜；本篇以"信号所：先核对再放行＝预执行门控、巡行与到访记忆＝联锁"为核心，深靛 / 琥珀 / 三色灯与铁轨带在库未用；主图为决策回路、百格结局图与消融条图，与在库均不同。版式按"verify-before-commit = 信号所放行"设计。

## 渲染

- google-chrome 156 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（`@page{size:1200px 1700px;margin:0}`，单页 900×1275.12 pt）；pdftotext 文字层 5,048 字符，可提取 "48" "63" "28–39" "66.7%" "87.5%" "43.1" "0.867" "未声明重跑" "schema error" "MOVE_BACK" 等；嵌入字体仅 NotoSansCJKsc-Bold / Regular 与 NotoSerifCJKsc-Bold，无回退字体。
- 字体：本机 Noto Serif / Sans CJK SC（document.fonts.check 均 true），未加载外部字体；PDF 文字层无 U+FFFD。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套：reel/qa-geo.js＋reel/qa-extra.js（注入 poster.html 副本、`--dump-dom` 取回）＋/tmp/s030reel/qa3.js（沿用 026–029）：overflowAny、SVG 元素 getBBox vs viewBox、SVG 内 text–text / text–线 / text–面相交、全文最小字号；reel/qa-blank.py 行标准差空白带。
- 定点几何 /tmp/s030reel/qa4.js：全部叶子文本的 Range 字形矩形 vs 自身元素盒（glyphOut）、vs 所在 [data-qa] 块（spill）、两两相交（glyphHit）。
- 多行行距 /tmp/s030reel/qa5.js：h1 / 说明 / 段落 / 列表 / 单元格逐行字形盒纵向相交。
- SVG 盒几何 /tmp/s030reel/qa6.js（盒–盒、连线穿盒、箭头 / 圆点压文字、文字与 polygon / circle）与 /tmp/s030reel/qa7.js（文字越出所在盒）。
- **qa8（本期新增）**：(a) marker 箭头按 8×8 userSpaceOnUse、refX=7 还原三角，对 data-qa-bg 盒与 SVG 文字求交（qa6 的 polyBox 只查 polygon 元素，marker 不在 DOM 里）；(b) SVG 文字对同幅内全部 rect / circle（含 data-qa-bg，qa3 / qa7 对这类盒不查边缘相交）；(c) 任意线宽的线段是否穿过文字盒内部（qa3 只查 stroke ≥ 2）。
- SVG 渲染比例 /tmp/s030reel/svgw.js；像素边距与调色板直方图（Python / PIL）。

## 生产期迭代（判首检前的产出调整，不计重做）

1. 渲 1：overH=228（内容 1928）；svgOutOfViewBox 1（rej 标签 bbox 顶 −2）；svgTextHit 14——盒内两行说明行距 12.5px 小于字形盒，以及 L 形回环 path 的 getBBox 罩住 schema 标签（qa3 对折线按整体 bbox 判线面相交，属误报）。
2. 渲 2：折线拆成单段 path、盒内行距 14.4 → overH=111；svgTextHit 0；svgOutOfViewBox 1 仍在。
3. 渲 3：回路图压成单行盒（viewBox 高 192）、半宽卡的 SVG viewBox 宽改按卡片内宽（551 / 630）、§1 四条压成单行、边界栏合并一条 → overH=0；svgTextHit 7（盒标题与说明行距 13px 重叠 1px）、svgOutOfViewBox 1。
4. 渲 4：标题 / 说明行距 14.5、回环线下移到 y=17、去掉 schema 支线（并入卡下注）→ 三件套 / qa4 / qa5 / qa6 / qa7 干净；qa8 抓到 Table III 双条图的行基线（y+20）穿过 ANCHOR 数值标签 6 处。
5. 渲 5：基线移到 y+23、加 Table I 原语行、刻度字号 9.3 → qa8：基线改穿下一行 RLC 数值标签 5 处。
6. 渲 6：去掉行基线 → qa8 全 0。
7. 渲 7（= 首检）：§3 卡头注明"示意，按 §IV-B 数字绘制"；版面读数不变。

## 首检（= 渲 7）

- qa-geo：overW=0、overH=0，wide=[]；[data-qa] 块边界在画布内（mast 0–249 / ch§1 256–280 / o1 284–431 / ch§2 438–462 / o2a 466–715 / o2b 722–916 / ch§3 923–947 / o3 951–1201 / ch§4 1208–1232 / o4 1236–1482 / bound 1489–1650 / foot 1671–1690）。
- qa-extra：clipped=[]、overlaps=[]；Noto Serif / Sans CJK 均加载；overflowAny=[]。
- SVG：四幅数据图（回路 / 百格 / 消融条 / 双条）＋五枚 12×20 信号机小图标＋铁轨带；svgOutOfViewBox=[]、svgTextHit=[]；qa6 boxBox=0、lineThroughBox=0、polyBox=0、textPoly=0；qa7 盒内文字 14 处、越盒 0；qa8 箭头–盒 0、箭头–文字 0、文字–面 0、线穿文字 0；渲染比 0.998 / 0.998 / 0.999 / 0.993（半宽卡 630 → 625.4）。
- qa-blank：content_bottom=3378/3400（99.4%），无 ≥60px@2x 空带；边界框与页脚间距 21px。
- qa4：glyphOut=0、spill=0、glyphHit=0；qa5：38 个多行元素 157 行，lineHit=0。
- 像素抽检：题头 (43,42,99)、灯罩 (30,29,77)、纸底 (241,235,220)、枕木 (224,162,27) 与 CSS 一致；题头以下左右页边与页底暗像素 0；直方图前 20 色均在调色板内（卡底 / 纸底 / 深靛 / 灯罩底 / 隔行带 / 绿 / 红 / 边线 / 琥珀 / 浅灰 / 白 / 正文 / 灰 / 题头琥珀字），无意外色；各 [data-qa] 块暗像素占比 2.9%–88.1%，无空块。
- 最小字号 9.3px（百格图注"每格一条回合，按结局排序"与条图刻度）；SVG 内最小 9.3px（实渲染 ≥ 9.2px）；PDF 单页、文字层可提取、无 U+FFFD。
- BAD=0：无溢出 / 无裁切 / 无重叠（含 SVG 内几何相交、箭头、字形盒、行距）/ 无页面级空白带 / 字体加载 / 单页 PDF。
- 判定：**首检通过，零重做**；程序化实检通过、**pending_visual_qa**（未目检：回路图信号机三灯与 exec 绿线的间距、百格图琥珀格与灰格的区分度、双条图数值标签与条端的间距）。计入本期发布（030-1）。

## 提交注意

- 可编辑源 `poster.html` 按仓库 .gitignore `reel/*/poster.html` 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。
