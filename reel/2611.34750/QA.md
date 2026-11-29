# QA — 2611.34750（测量手簿＋航点带 / surveyor's field-book）

## 版式

- 版式：测量手簿。暖米纸底（#f4efe4）＋40px 淡格网；题头为"记录 / 问题 / 接口 / 接地 / 编号"五栏记录头＋墨蓝双线；右侧三枚竖排大数卡（74.5% / 75/85 / 12×）；§1 为"96 个动作刻度压成 6 个菱形航点"的横向航点带＋三格事实；§2 三张接口卡＋一张墨蓝执行器卡；§3 左"度量查询收据"（流程三框＋深底伪代码收据）、右接地误差条形；§4 左 RoboDojo 六条条形、右四柱累积消融梯＋两格 keypose 上限；§5 左真机 Table 4 七行＋合计、右笔记四条；赭橙虚线边界；双线页脚。与 020–022 期 9 张（复式账簿 / 契约文书 / 深色天平 / 对局复盘谱 / 工序流转卡 / 复古家电手册 / 受控试验矩阵 / 取芯剖面 / 配对流转双岸）及在库其余 65 张均不同源（在库无"测量 / 航点"母题）。
- 结构（上→下）：题头＋大数 → §1 为什么稀疏就够 → §2 接口三件事与执行器 → §3 度量查询收据 → §4 结果与消融 → §5 真机零样本与自演化笔记 → 边界 → 页脚。

## 渲染

- google-chrome 156.0.8078.79 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（HTML 加 `@page{size:1200px 1700px;margin:0}`，单页 900×1275 pt；pdftotext 可取出文字层，中文可检索）。
- 字体：本机 Noto Serif CJK SC / Noto Sans CJK SC（document.fonts.check 均 true；不联网加载）。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 注入方式：合并 reel/qa-geo.js 与 reel/qa-extra.js 逻辑为一段脚本追加到 poster.html 副本末尾（/tmp），结果写入 DOM 后 `--dump-dom` 取回；另加 overflowAny（叶子元素 scrollW/H vs clientW/H，不限 overflow 值）。qa-blank.py 直接扫 poster.png。

## 生产期迭代（判 fail 前的产出调整，不计重做）

1. 渲 1：内容超页 48px（overH=48，bodySH=1748）——题头上距 22→16、h1 36→34、章头间距 14→11、航点带与消融梯高度回落、表格行距 2.6→1.8、大数卡内距与边界字号微收。

## 视觉检查（首检 = 渲 2）

- qa-geo：bodySW/SH=1200/1700，docSW/SH=1200/1700，overW=0、overH=0，wide=[]；13 个 [data-qa] 块边界在画布内（mast 0–245 / ch1 256–283 / strip 289–454 / ch2 465–492 / ifc 498–613 / ch3 624–651 / query 657–876 / ch4 887–914 / res 920–1199 / ch5 1210–1237 / real 1243–1538 / bound 1548–1645 / foot 1645–1687）。
- qa-extra：clipped=[]、overlaps=[]、overflowAny=[]、fonts Noto Serif / Sans CJK 均加载。
- qa-blank（全图）：content_bottom=3380/3400（99.4%，页脚下 10px@1x 内边距），无 ≥60px@2x 空带。
- PDF：单页，文字层可提取（pdftotext 首行可见 74.5% 与记录头字段）。

## 终版

- BAD=0：无溢出 / 无裁切 / 无重叠 / 无页面级空白带 / 字体加载 / 单页 PDF。
- 判定：程序化实检通过（零重做）；**pending_visual_qa**（未实开渲染图目检字体、中文断行与图例）。计入本期发布（023-1）。
