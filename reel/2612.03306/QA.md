# QA — 2612.03306 冻结 VLM 自导探索（取景框 · 记录环 · 五基线条图 · 错误分解条）

## 版式

- 版式：取景框。淡青灰纸底（#edefe4，无格）＋深绿题头（#1d3a2d）带柿子橙底边（#d9622b）与方框"取"章；右侧 2×2 大数卡（75.5 vs 64.3 / −0.7 与 −2.5 / +5.9 与 +0.5 / 24.4 → 66.9）；白卡四角以橙色取景角标（伪元素）收口，为全篇统一母题；§1 两卡（前提 vs 检验）；§2 记录环 SVG（① 说出缺的证据 → ② 选动作并预测 → ③ 执行 → ④ 对照预测审查 → ⑤ 下一步或提交，橙色虚线返回 ①）＋"一回合长什么样"卡＋"三组同模型对照"卡；§3 七行条图（五基线灰、基准设置青、Goals/review 橙，右侧动作与模型时间列）；§4 Table 2 节选＋765 错误四段堆叠条＋真机三条，再一行"任务级：5 个任务不低于 GT"与"两段推理各管什么"；深绿虚线边界框（边界 / 对读两栏）；双线页脚。
- 与近三期（024 维修工单，025 具身梯度线路图，026 预登记台账 / 对练记分卡 / 套盒装配图）及在库其余 77 张均不同源：在库接口类母题为 01567 航海图经纬格、27499 地形图三区、26414 深色天平双轨，本篇以"取景框 + 角标"为核心、无底纹格，配色深绿 / 柿子橙 / 琥珀亦不同。版式按"探索 = 模型自己取景"设计。

## 渲染

- google-chrome 156.0.8078.79 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（`@page{size:1200px 1700px;margin:0}`，单页 900×1275.12 pt；pdftotext 文字层 5,505 字符，可提取"75.5""64.3""72.8""−0.7""+5.9""24.4""66.9""71.9""319 证据已足""758""2,420 题上"等）。
- 字体：本机 Noto Serif / Sans CJK SC（document.fonts.check 均 true），未加载外部字体；PDF 文字层无 U+FFFD。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套（reel/qa-geo.js＋reel/qa-extra.js 注入 poster.html 副本、`--dump-dom` 取回）＋/tmp/s028/qa3.js（沿用 026 / 027）：overflowAny、SVG 元素 getBBox vs viewBox、SVG 内 text–text / text–线 / text–面相交（跳过 data-qa-bg 容器）、全文最小字号；reel/qa-blank.py 行标准差空白带。
- 定点几何（/tmp/s028/qa4.js）：全部叶子文本的 Range 字形矩形 vs 自身元素盒（glyphOut）、vs 所在 [data-qa] 块（spill）、两两相交（glyphHit）。
- 像素抽检：题头深绿 (29,58,45)、柿子橙底边 (217,98,43)、纸底 (237,239,228)、页脚横线 (29,58,45)。
- 另：SVG 文本实际渲染字号 = viewBox 与卡片内容宽之比 × font-size，本篇实测 viewBox 宽 / 渲染宽：记录环 1120 / 1096（×0.98）、条图 1120 / 1096（×0.98）、错误分解 390 / 386（×0.99）、真机 282 / 285（×1.01）；最小 9.3px 实渲染 9.1px。

## 生产期迭代（判 fail 前的产出调整，不计重做）

1. 渲 1：overH=0，但条图表头文字 bbox 顶 −1 越出 viewBox、错误分解末段矩形 381–540 越出 520、返回线用 polyline 整体 bbox 与文字假阳性相交、Table 2 表头 `<sub>` 使最小字号 7.75、页底 2914–3313（400px@2x）空带。
2. 渲 2：**工具事故**——用 read 工具读回 HTML 再 write 回写后文件损坏（标点被替换、样式失效），渲染布局崩坏（bodySH 3650、PDF 5 页 Letter）；按原稿字符串整份重写恢复，不计为设计迭代。
3. 渲 3：重建后补 §4 第二行与字号，但补丁少一个闭合 div、错误分解三行注记相交、wide 12 项（均为同一结构错误所致）。
4. 渲 4：结构修正后三件套只剩错误分解末行 bbox 底 127 > 126；"一回合"行嵌在机制卡内（overlaps mech/ex）。
5. 渲 5：两处修正，三件套全部干净（见下）。

## 视觉检查（首检 = 渲 5）

- qa-geo：overW=0、overH=0，wide=[]；[data-qa] 块边界在画布内（mast 0–216 / ch1 223–252 / o1 256–354 / ch2 361–390 / mech 394–621 / ex 627–724 / ch3 731–760 / bars 764–1071 / ch4 1078–1107 / o4 1111–1345 / o4b 1351–1449 / bound 1455–1629 / foot 1657–1690）。
- qa-extra：clipped=[]、overlaps=[]；fonts Noto Serif / Sans CJK 均加载；overflowAny=[]。
- SVG：四幅 SVG（记录环 / 条图 / 错误分解 / 真机）svgOutOfViewBox=[]、svgTextHit=[]；返回线已改 line 段。
- qa-blank：content_bottom=3377/3400（99.3%），无 ≥60px@2x 空带；PDF 单页。
- qa4：glyphOut=0、spill=0，**glyphHit=1**——h1 两行内的两处 `<em>`（"自己决定往哪看" / "只在它推理时"）字形盒纵向重叠 3.2px（Noto Serif CJK 的 ascent+descent 盒 1.448em > line-height 1.3）。
- **首检判定：fail**（glyphHit 须为 0）。重做一次。

## 重做（一轮；一轮内两次渲染）

- 渲 6：h1 line-height 1.3 → 1.46；三件套不变（块边界同上），qa4 glyphOut=0 / spill=0 / glyphHit=0。
- 渲 7（事实措辞，几何不变）：头条 de 行"Qwen3.8-27B 72.8 vs oracle 视图 73.5"改为"Qwen3.8-27B **在 2,420 题上** 72.8 vs oracle 视图 73.5"，把 Table 1（758 题）与 Table 2（2,420 题）两个分母分开标注；三件套与 qa4 读数同渲 6。

## 终版（渲 7）

- BAD=0：无溢出 / 无裁切 / 无重叠（含 SVG 内几何相交与字形盒）/ 无页面级空白带 / 字体加载 / 单页 PDF；最小字号 9.3px（SVG 表头注记），正文 ≥9.6px。
- 判定：**重做一次后通过**；程序化实检通过、**pending_visual_qa**（未实开渲染图目检 §2 记录环的节点 / 箭头对位、§3 条图右列数字与条端的间距、§4 四段堆叠条的段内白字可读性）。计入本期发布（028-1）。重做计数 1。

## 提交注意

- 可编辑源 `poster.html` 按仓库 .gitignore:193 `reel/*/poster.html` 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。
