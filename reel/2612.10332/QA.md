# QA — 2612.10332 Code as DAgger（打字机工票 · 五格工票头 · 流程图＋扇形 SVG · 扰动俯视图 SVG · 阶梯图 SVG · 三张小表）

## 版式

- 版式：打字机工票。灰绿页底（#cfd6cc，四边各 12px）上是冷白纸（#f6f7f2，1176×1676，纵向 flex，内边距上 16 / 左右 22 / 下 10）；页眉左栏：等宽字信息行、等宽粗体单行标题（砖红半句带浅黄高亮下划）、单行副题（墨绿左线）、三行导语；右端一枚墨绿双线方章（033-3 / RECOVERY DATA TICKET）；其下整宽五格工票头（白底墨线框，格间虚线齿孔：01 读 / 02 写一个程序 / 03 冻结 / 04 并行采集 / 05 训练 π0.5）；章节头为“等宽 § 号块＋粗体标题＋灰点线引线＋右对齐出处”；白卡墨绿顶线；§1 流程图卡（五框横排＋框下砖红扇形与六个圆点）＋“扰动俯视图卡 | 两张叠放卡”；§2 阶梯图卡（四根阶梯柱：灰 / 芥黄 / 墨绿 / 深墨绿，柱上三段增量标注）＋两卡；§3 成本账小表卡＋边界卡；边界框墨线两栏；页脚墨线。全无衬线（Noto Sans CJK SC ＋ Noto Sans Mono CJK SC）。
- 与近三期不同源：030 信号所放行台、031 读片灯箱、032 赛道计时卡 / 嫁接记录卡 / 路缘停车尺（彩色顶条＋四数字块＋红虚线边界框）；也不同于本期 033-1（左脊图例栏）、033-2（触觉读数带）。工票头是五格带齿孔的内容条、不是数字块；在库未用。母题只作版式。

## 渲染

- google-chrome 156 headless：--window-size=1200,1700 --force-device-scale-factor=2 → poster.png 2400×3400；--print-to-pdf --no-pdf-header-footer → poster.pdf（单页 900×1275.12 pt）；pdftotext 文字层 3,727 字符、无 U+FFFD，可提取 "25.7%" "51.3%" "59.3%" "$1,000–3,000" "23.3 → 52.0" 等；嵌入字体仅 NotoSansCJKsc-Bold / Regular 与 NotoSansMonoCJKsc-Bold / Regular。
- 字体：本机 Noto Sans / Sans Mono CJK SC，未加载外部字体。--s=1.0；行高全部取整（36 / 18 / 16 / 15 / 14 / 13 px，章内编号 38px 以容等宽 CJK 的行内盒）。
- PDF 与 PNG 的竖向对齐（192 dpi 栅格＝2x）：四条卡顶墨绿线 307–310 / 802–804 / 1126–1128 / 1341–1344 对 307–309 / 802–804 / 1126–1128 / 1342–1344，墨线 182 / 260 / 359 / 423 / 1047 / 1508 / 1626 / 1658 对 182 / 260 / 358–359 / 422–423 / 1047–1048 / 1509 / 1626 / 1658（差 ≤ 1 设备像素＝0.5 css px）；逐 120px 带最优竖向偏移 −1 → +1 css px（一条纸底空带报 −3、残差 0，属无信号的匹配歧义），平均绝对差 3.31、p99 39.3、差 >40 的像素占 0.68%。PDF 单页。

## 检查方法

- 同 033-1 / 033-2（qa-geo / qa-extra / qa3 / qa4–qa8 / svgw / qa9＋qa9b 双缩放 ＋ qa10 / px33）。本期 3 幅 SVG：阶梯柱与扇形用 path 画，框用 rect[data-qa-bg] 承载文字并整只在框内；qa6 盒–盒 0、连线穿盒 0、文字–面 0；qa7 盒内文字 15 处越盒 0；qa8 线穿文字 0、箭头头 0（无 marker）。

## 生产期迭代（首检前，不计重做）

1. 渲 1（初稿）：页脚前空隙 210px。
2. 渲 2（加扰动俯视图并把两张文字卡叠放到同一行）：生成脚本漏写一个 </div>，其后各块全部嵌进该行、块高 3300px（脚本错误，非排版问题）。
3. 渲 3（补闭合）：空隙 93px。
4. 渲 4（阶梯图 236 → 258、工票格加大、节距 14、边界补一条）：空隙 35px。进入首检。

## 首检、重做与终检

- 首检（渲 4，full.sh）：qa4 glyphOut 1（倾斜 2° 的方章内编号，字形盒越出元素盒 2.8 / 1.8px）、glyphHit 5（工票格编号与标签字形盒相触 1px；章内两行相触）、调色板缺表格边框色 #d5dbd1（占 0.34%）——**判 fail**。
- 重做（一轮内两次渲染）：渲 5（去掉方章的旋转、工票编号行高 26 → 30、章内行距 15px、调色板补边框色与描边抗锯齿色）→ glyphHit 0、glyphOut 1（章内编号字形盒仍越 4 / 3px：等宽 CJK 的行内盒 1.448em 高于 30px 行高）；渲 6（章编号行高 38px）→ 全 0。**重做 1 次**，通过。
- 终检（渲 6）读数：
  - qa-geo（DSF1 / DSF2）：overW=0、overH=0；[data-qa] 块 DSF2：head 28–171 / ticket 182–262 / ch1 276–299 / figD 308–541 / pert 550–757 · p1 541–637 · p2 645–757 / ch2 771–794 / figE 802–1117 / t1·t2 1126–1296 / ch3 1310–1333 / c1·c2 1342–1496 / bound 1509–1628 / foot 1658–1678。
  - qa-extra：clipped=[]、overlaps=[]；qa3 overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；最小字号 10，正文 10.6–11.6px。
  - qa4：glyphOut=0、spill=0、glyphHit=0；qa6 / qa7 / qa8 全 0（DSF2 同为 0）；svgw 三幅均 1.000。
  - qa9：boxOut=0、nowraps=0、elOutBlock=0；单行检查全为 1 行；两栏 pert 图 150px 对 p1 3 行＋p2 4 行叠放；t1 表 6 行＋3 行对 t2 5 行；c1 表 4 行＋3 行对 c2 4 行；边界框到页脚 31px（DSF1 / DSF2 同）。
  - 纸底空白：整行纸底色 ≥ 20px@2x 只有页顶内边距 19px、块间距 12–17.5px 与边界框—页脚 30.5px；页底色四边各 12px、std 0；纸内左 22 / 右 22 / 上 19 / 下 11 css px。
  - 调色板：前 40 色中在调色板外者为抗锯齿混色与次像素描边，单色占比 ≤ 0.09%。
  - 对比度：文字对底色最低 5.15（墨绿对纸），其余 ≥ 5.5（砖红对白 6.1、芥黄柱上墨字 9 以上）。
  - PDF：单页；文字层 3,727 字符、无 U+FFFD；页外词 0。
- 判定：**程序化实检通过、pending_visual_qa**。未目检项：方章去掉旋转后是否仍像章；工票头五格在 1132px 内的文字疏密；流程图五个框与扇形的对位；阶梯柱上“等总时长 +8.3”等三段标注与数值的间距；扰动俯视图里虚线原位碗与实线扰动碗、旋转弧的层次。计入本期发布（033-3）。

## 接手席事实订正（2026-12-09，glm-5.4[1m]；事实订正复渲，不计重做）

- 缘由与口径：前席因上下文耗尽中断；接手席把 poster 033-3 对 research/fulltext/2612.10332.txt 逐数重核，发现 7 处事实层错误（6 处文字、1 处图形）——**前席初版（渲 6）有事实错误，订正由接手席完成**。依据 OPUS_REEL_PROMPT 第 29 行“事实错误先修事实，再修图”与 032 期“措辞订正复渲不计重做”的先例，经 lead 裁决按 A 口径处理：**排版重做 1 次已用、本次为事实订正复渲、不计重做**。订正范围只限事实层：CSS、画布尺寸（1104×176 / 520×150 / 1104×258）、各块坐标与其余文字一律未动；上方“渲染”“终检读数”仍是渲 6 的数值，订正后的读数见本节末。
- 订正所据（原文缓存逐格、逐句）：Table 1 SR（%，Clean / Random）——π0.5 20k：Pour 28/40、Stack Blocks 32/12、Push T 12/4、Stack Bowls 84/88、Sort Nesting Dolls 8/0、Make Toast 0/0（均值 25.7）；Ours_dur 20k：32/40、76/56、12/0、92/96、0/0、4/0（34.0）；Ours 20k：64/64、80/80、24/28、88/88、60/16、16/8（51.3）；Ours+ 60k：68/80、96/80、48/20、92/92、68/44、16/8（59.3）。§4.2：“Ours + increases average SR from 25.7% to 59.3% … SR improves across all 12 task–condition combinations”（指 Ours+ 60k）、“extending baseline training to 60,000 updates leads to no change in performance”、“The clearest gains occur in stacking: Stack Blocks improves from 32.0% to 76.0% under Clean and from 12.0% to 56.0% under Random, while Stack Bowls gains 8.0 percentage points under both conditions. Push T and Sort Nesting Dolls by Size show no consistent benefit under this replacement budget.”；§3.3：“Before a selected grasp or placement descent, the program horizontally translates the target bowl or the supporting bowl or stack, respectively, once per episode. Displacement magnitude and direction are sampled uniformly from 3–10 cm and 0°–360°. Candidates are filtered for table boundaries, visibility, and collisions using a 1 cm clearance.”；§4.1：“Evaluation uses the predefined layouts associated with seed 2”；§4.6：“Both methods use the same 100 real-world expert demonstrations per task. The baseline is trained exclusively on these demonstrations, whereas Ours additionally uses 1,000 code-generated recovery trajectories per task from simulation.”

| # | 位置 | 订正前（渲 6） | 订正后（渲 8） | 错在哪 |
|---|---|---|---|---|
| ① | t1 卡标题与前两行 | 逐任务成功率（π0.5 20k → Ours 20k）；Stack Blocks 32 → 96 / 12 → 80；Sort Nesting Dolls by Size 8 → 68 / 0 → 44 | 逐任务成功率（π0.5 → Ours 20k → Ours+ 60k）；Stack Blocks 32 → 80 → 96 / 12 → 80 → 80；Sort Nesting Dolls by Size 8 → 60 → 68 / 0 → 16 → 44 | 96、68、44 是 Ours+ 60k 的值，Ours 20k 是 80 / 80、60 / 16 |
| ② | Make Toast 行 | 16 → 16 / 8 → 8 | 0 → 16 → 16 / 0 → 8 → 8 | π0.5 的 Make Toast 是 0 / 0 |
| ③ | figE 图注 | 20k 时 12 个任务条件的成功率全部上升；Push T 在 60k 时 Clean 24 → 48、Random 反降 28 → 20，Make Toast 仍 16 / 8。 | Ours+（60k）时 12 个任务条件的成功率全部上升，Ours（20k）时 Stack Bowls Random 持平 88 → 88；Push T 从 20k 到 60k：Clean 24 → 48、Random 反降 28 → 20，Make Toast 仍 16 / 8。 | “全部上升”是 Ours+ 对 π0.5；20k 时 Stack Bowls Random 持平 |
| ④a | figD 流程图底注 | （Stack Bowls：放下前把碗平移 3–10 cm、转 0°–360°） | （Stack Bowls：放下前把碗水平平移 3–10 cm、方向 0°–360° 均匀采样） | 0°–360° 是平移方向，不是旋转 |
| ④b | pert 俯视图标签 | 平移 3–10 cm、转 0°–360° | 平移幅值 3–10 cm、方向在 0°–360° 内均匀采样 | 同上（x=176、y=146 未动） |
| ④c | pert 图注 | 抓取或放置下降前把碗水平平移 3–10 cm、转 0°–360°；1 cm 间隙过滤… | 抓取或放置下降前水平平移 3–10 cm、方向 0°–360° 均匀采样；1 cm 间隙过滤… | 同上 |
| ④d | p1 第 2 条 | Stack Bowls：抓取或放置下降前把碗水平平移 3–10 cm、转 0°–360°，1 cm 间隙过滤… | Stack Bowls：下降前把碗水平平移 3–10 cm、方向 0°–360° 均匀采样，1 cm 间隙过滤… | 同上 |
| ⑤ | t1 段末句 | 等总时长的 Ours_dur 只让 Stack Blocks / Stack Bowls 上涨（+8），Push T 与套娃无一致收益。 | 等总时长的 Ours_dur 最清楚的增益在堆叠（Stack Bowls 两条件各 +8）；Clean 下 Pour Liquid 28 → 32、Make Toast 0 → 4 也上涨，Push T 与套娃无一致收益。 | “只让…上涨”不成立：Clean 下 Pour Liquid、Make Toast 也涨 |
| ⑥a | 边界栏“扰动族即上限” | …评测与训练同一族、同种子布局 | …评测与训练同一族扰动，评测用 seed 2 预定义布局 | 原文只说评测用 seed 2 布局，没有“训练同种子” |
| ⑥b | 边界栏“证据面” | 全为仿真训练数据；真机只有两任务各 25 次的配对对照；单种子 | 仿真训练数据全为仿真；真机策略用真机示范＋仿真恢复轨迹，真机只有两任务各 25 次配对；单种子 | 真机策略用了各 100 条真机示范，与同页 t2 矛盾 |
| ⑦ | pert 俯视图旋转弧 | `<path d="M266 44 A 34 34 0 0 1 266 84" fill="none" stroke="#b3361f" stroke-width="1.2" stroke-dasharray="3 2"/>` | 删除 | 该虚线弧画在扰动后碗的右半缘，图示的是“旋转”，是④误译的图形化；§3.3 实际只有平移幅值 3–10 cm 与方向 0°–360°。画布 520×150、其余元素坐标未动；弧与碗的实线圆同圆心同半径（cx 232、cy 64、r 34），删后碗缘实线圆完整。像素核对：订正前稿对订正稿的差异除文字行外只落在 css x 312–320、y 625–665（弧所在），其余几何位置不变；未补别的图形 |

- 为不增行高所做的措辞压缩（只在被订正的两句内）：④c 图注去“把碗”、④d 把“抓取或放置下降前”缩成“下降前”；完整时机“抓取或放置下降前”保留在同排左侧图注，三处都保留原文的“水平”（horizontally）。
- SOURCE.md 第 9 行同步订正（三值口径＋Stack Bowls Random 持平＋Ours_dur 口径）。SOURCE.md 另有两处不在本次范围内、未改：第 4 行引文笔误（“placement magnitude”应为“Displacement magnitude”）、第 2 行第二段引文实出自摘要而位置标 §3.2。
- 订正稿先在隔离副本试排、全 0 后落盘复渲一次，两次读数如下（同一套脚本：qa-geo / qa-extra / qa3 / qa4–qa8 / svgw / qa9＋qa9b / qa10 / px33 / pdfbbox）：
  1. 渲 7（隔离副本 /tmp/s033handoff/scratch，10:37）：qa-geo overW=0、overH=0；qa-extra clipped=[]、overlaps=[]；qa3 overflowAny=[]、svgOutOfViewBox=[]、svgTextHit=[]；qa4 glyphOut=0、spill=0、glyphHit=0；qa5 lineHit=0；qa6 / qa7 / qa8（DSF1、DSF2）全 0；qa9 boxOut=0、nowraps=0、elOutBlock=0，单行检查全为 1 行；svgw 三幅 1.000；qa10 overflow=[]。
  2. 渲 8（落盘复渲，前席原工具 /tmp/s033reel/full.sh，10:39）：读数与渲 7 逐项相同。[data-qa] 块 DSF2：head 28–171 / ticket 182–262 / ch1 276–299 / figD 308–541 / pert 550–757 · p1 541–637 · p2 645–757 / ch2 771–794 / figE 802–1117 / t1·t2 1126–1312（＋16：段末句 2 → 3 行）/ ch3 1326–1349 / c1·c2 1358–1512 / bound 1525–1644 / foot 1658–1678；边界框到页脚 31 → 15 css px（订正只增加了这一处行数，其余块高度不变）；页外词 0；纸底整行空带 ≥ 20px@2x 只有页顶内边距 19px、块间距 12–17.5px 与边界框—页脚 14.5px；页底色四边各 12px、std 0；调色板外单色占比 ≤ 0.092%；对比度最低 5.15；PDF 单页 900×1275.12 pt、文字层 3,921 字符（原 3,727）、无 U+FFFD、嵌入字体同前四种；px33 地标行 PNG 对 PDF：墨绿卡顶 307–310 / 802–804 / 1126–1128 / 1357–1360 对 307–309 / 802–804 / 1126–1128 / 1358–1360，墨线 182 / 260 / 359 / 423 / 1047–1048 / 1524–1525 / 1642–1643 / 1658 对 182 / 260 / 358–359 / 422–423 / 1047–1048 / 1525 / 1642 / 1658（差 ≤ 1 设备像素）；PDF 对 PNG 平均绝对差 3.41、p99 39.3、差 >40 的像素占 0.69%。
- 判定（订正后终检，渲 8）：**程序化实检通过、pending_visual_qa**。未目检项在原有五条之外新增一条：删弧后扰动碗右缘是否显得少一层示意（弧本叠画在碗的实线圆上，删后圆完整；未补别的图形），留视觉 QA 确认。

## 提交注意

- poster.html 被 .gitignore 忽略，只留本地；提交 poster.pdf、poster.png、SOURCE.md、QA.md。
