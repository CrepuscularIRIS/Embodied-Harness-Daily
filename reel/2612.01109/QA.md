# QA — 2612.01109 TouchMem（点字卡 · 触觉特征示意 + 十配置热格 + 分区 / 比对图）

## 版式

- 版式：点字卡。米白点阵纸底（#f7f5f0，18px 圆点）＋石墨题头（#2f3a45）带珊瑚底边（#e0795f）与"触"章；右侧 2×2 大数卡（86.3 vs 10.8 / 0 → 80–93 / 68.3→45.4 / +9.2）；§1 指尖标记点阵示意 + 七通道三组说明（法向接触 / 标记运动 / 表面纹理）与"三种基线各败在哪"卡；§2 三栏点边卡（① 接触记录 → ② 技能库 → ③ 检索先比对）；§3 八任务 × 十配置热格（上四行记忆冻结、下六行同一物理特征）+ "怎么读这张格"卡；§4 Table 4 七行消融表 + Table 3 外部基准表；§5 situation key 分区示意（区间、实时读数落点、历史记录落点）+ "✓ 一致复用 / ✗ 不一致改代码"两盒 + "累积与真机"卡；石墨虚线边界框（边界 / 对读两栏）；双线页脚。
- 与近三期（024 维修工单，025 具身梯度线路图，026 预登记台账 / 对练记分卡 / 套盒装配图）及在库其余 74 张均不同源：在库触觉类只有 21099 实验室记录纸风（力外骨骼三层卡），热格母题见 23070 / 35817 / 34778 但均为单表热格、无"表示 / 记忆两段叠放"；本篇以"点字卡 = 触觉点阵"为核心，石墨 / 青瓷 / 珊瑚配色与圆点纸底亦不同。

## 渲染

- google-chrome 156.0.8078.79 headless：`--window-size=1200,1700 --force-device-scale-factor=2` → poster.png 2400×3400；`--print-to-pdf --no-pdf-header-footer` → poster.pdf（单页 900×1275.12 pt；pdftotext 文字层 5,932 字符，可提取"触觉要变成代码能查的数""86.3""45.4""77.5""68.3""57.9""20.5 mm""81×"等）。
- 字体：本机 Noto Serif / Sans CJK SC（document.fonts.check 均 true），未加载外部字体；PDF 文字层无 U+FFFD。

## 检查方法（程序化实检；本期执行模型 glm-5.4[1m] 无图像输入，未目检）

- 三件套（reel/qa-geo.js＋reel/qa-extra.js 注入 poster.html 副本、`--dump-dom` 取回）＋/tmp/s027/qa3.js：overflowAny、SVG getBBox vs viewBox、SVG 内 text–text / text–线 / text–面相交、最小字号；reel/qa-blank.py 行标准差空白带——**注意本篇圆点纸底使行标准差 >6，qa-blank 对页内空带失明**，改以 [data-qa] 块边界实点核对内容底与页脚间距。
- 定点几何（/tmp/s027/qa4.js）：glyphOut / spill / glyphHit。
- 像素抽检：题头石墨 (47,58,69)、珊瑚底边 (224,121,95)、纸底 (247,245,240)。

## 生产期迭代（判 fail 前的产出调整，不计重做）

1. 渲 1：overH=0 但 r4 与页脚之间 259px 空档（data-qa 实点；qa-blank 因点阵底未报）；§1 指尖说明行过宽越出 viewBox 左侧并与右栏文字相交 → 说明拆三行、右栏右移。
2. 渲 2：加 §5 分区 / 比对图与"累积与真机"卡补空、热格字号放大；overH=38 → 分区图标题与记录标注重叠、两盒内两行文字相距过近、指尖说明三行相距过近 → 标题移出 SVG、行距 ≥12px。
3. 渲 3：overH=23 → 指尖图缩 12px、热格行距收口；overH=2 → 边界框 padding 收 1px → **overH=0**；指尖说明末行越出 viewBox 2px、三行说明两两相交 → 行距 13px。
4. 渲 4：全部读数干净（见下）。

## 视觉检查（首检 = 渲 4）

- qa-geo：overW=0、overH=0，wide=[]；13 个 [data-qa] 块边界在画布内（mast 0–203 / ch1 208–237 / r1 241–415 / ch2 420–449 / r2 453–581 / ch3 586–615 / r3 619–931 / ch4 936–965 / r4 969–1261 / ch5 1266–1295 / r5 1299–1525 / bound 1529–1679 / foot 1679–1699）；内容底 1679 与页脚 1679 相接，无页内空档。
- qa-extra：clipped=[]、overlaps=[]、fonts Noto Serif / Sans CJK 均加载；overflowAny=[]。
- SVG：两幅 SVG（指尖 / 分区比对）全部元素 getBBox 在 viewBox 内（svgOutOfViewBox=[]）；text–text / text–line / text–rect 相交均为 0（svgTextHit=[]）。
- Range 字形矩形：glyphOut=0、spill=0、glyphHit=0。
- qa-blank：content_bottom=3391/3400（99.7%），无 ≥60px@2x 空带（点阵底下该检查不敏感，已用块实点替代）。
- 像素抽检：题头 (47,58,69)、珊瑚带 (224,121,95)、纸底 (247,245,240) 与 CSS 一致。
- 最小字号 9.3px（SVG 内注记），热格 10.2px，正文 ≥9.6px。
- PDF：单页，文字层可提取。

## 终版

- BAD=0：无溢出 / 无裁切 / 无重叠（含 SVG 内几何相交与字形盒）/ 无页面级空白带（块实点）/ 字体加载 / 单页 PDF。
- 判定：程序化实检通过（零重做；渲 1–4 为生产期迭代）；**pending_visual_qa**（未实开渲染图目检热格十行色深可辨性与 §5 分区示意落点可读性）。计入本期发布（027-2）。

## 提交注意

- 可编辑源 `poster.html` 按仓库 .gitignore:193 `reel/*/poster.html` 保留本地；poster.pdf / poster.png / SOURCE.md / QA.md 入库。
