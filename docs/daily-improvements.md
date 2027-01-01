# Claude 每日自动改进日志

每天 4:21（太平洋时间）由定时任务「网站每日进步」运行：先做市场需求调研，再做一项改进并上线。只追加，不删旧段。

## 2026-11-01（起始，手动建档）
- 需求发现：11 月家长和老师大量搜「free printable Thanksgiving math worksheets」（Education.com 该主题就有 51 份资源，K–3 年级为主：20 以内加法、跳数、按数涂色）；1–2 月则转向 Chinese New Year 主题练习纸（生肖、数到 12、描字）。来源：https://www.education.com/worksheets/math/thanksgiving/ 、https://www.tes.com/teaching-resource/chinese-new-year-2024-worksheets-activities-lunar-new-year-the-year-of-dragon-12974174
- 改了什么：建立本日志；定时任务上线。本周已完成：Parking Jam 游戏（教程、撤销、音效、每日一题、关卡地图、×11 和一半加倍加分题）、漫画 1–3 手绘版、首页入口。
- 候选（留给以后，按优先级）：
  1. 感恩节主题免费练习页（×11 / 一半加倍 / 汉字「谢」描红各一页，PDF + 网页预览），首页节日横幅，11 月 26 日前上线
  2. 漫画 4–6 换手绘版（披萨吵架、一半加倍、好在一起），流程同前三条：ChatGPT 出无字分格，Claude 加字
  3. Parking Jam 社交分享图（canvas 生成「Level X · 3 星」卡片）与 OG 图
  4. 春节主题（生肖、数到 12、描字）练习页，1 月中旬前
  5. Bird Pal 页面的 Google Fonts 换系统字体（需老板点头）

## 2026-11-02
- 需求发现：11 月家长/老师在找「免费可打印的感恩节数学」——主流是 1–3 年级的加减、数数、按数涂色，一天一页用到感恩节前（Little Bins for Little Hands 的 7 页包）；华人家庭圈（Chalk Academy）的感恩节中文活动集中在 谢谢/感恩/感恩节快乐 这几个词的涂色和感恩树。Etsy 侧：2026 年儿童练习纸仍是热门类目，50 页以上的合集比单页卖得好，标题要写买家会搜的原话，节日品要提前 6–8 周上架。来源：https://littlebinsforlittlehands.com/thanksgiving-daily-math-worksheets/ 、https://chalkacademy.com/chinese-thanksgiving-activities-crafts/ 、https://www.insightagent.app/guides/popular-printables-on-etsy
- 改了什么：新增免费感恩节页 /thanksgiving.html（火鸡 ×11、南瓜派一半加倍各 6 题在线自测 + 换一组新题，谢/感/恩 描红格，"I am thankful for" 书写行）和 3 页 PDF downloads/Phoebie-Thanksgiving-Mini-Pack.pdf（含答案）；首页和 Printables 页各加一个「New for November」入口；sitemap 和质量测试已覆盖新页。PR #31。
- 候选（留给以后）：
  1. Etsy 上架一份「Thanksgiving Math & Chinese 10-page pack」$1.99，标题按买家搜索词写（需老板确认上架）；网页上的免费 3 页作为引流样张
  2. 感恩节页做一张专属 OG 分享图（现在复用 og-home.jpg）+ Parking Jam 分享卡片
  3. 漫画 4–6 换手绘版

## 2026-11-03
- 需求发现：家长搜「mental math tricks for kids」时，×5、×9、×11、×25 四个口诀最常被一起列出（Mathnasium 文章），而本站此前只有 ×11 和一半加倍；Etsy 上「math worksheets」月搜约 7.4 万次、中位价 $3.15，热销标题堆叠「年级 + 主题 + Printable/Instant download + 页数」，与本站 $1.99 定价和「free sample → Etsy」路径吻合。来源：https://www.mathnasium.com/math-centers/tuskawilla/news/mental-multiplication-shortcuts 、https://www.rankhero.com/keywords/math-worksheets 、https://helpingwithmath.com/multiplying-by-11/
- 改了什么：新增免费页 /nine-trick.html「Multiply by 9 with your fingers」——点 1–10 任一数字，SVG 双手自动弯下对应手指并标出十位/个位（支持 reduced-motion），下方 6 道两位数 ×9「乘 10 再减一次」自测题带提示和换题；首页新增 ×9 入口卡（home.css v20261103a）、Printables 页内链、sitemap 和质量测试覆盖。PR #32。
- 候选（留给以后）：
  1. ×9 页配一张可打印 PDF（手指图 + 12 题 + 答案），并和 ×11、一半加倍合成「Mental Math Tricks 3-page sampler」做 Etsy 引流样张
  2. 感恩节页与 ×9 页各做一张专属 OG 分享图（现在复用 og-home.jpg）
  3. 漫画 4–6 换手绘版（需 ChatGPT 出图，老板在 Chrome 里配合）

## 2026-11-04
- 需求发现：Etsy 上「multiplication chart」月搜约 55 万次（9 月反弹到 82 万，开学季+期中复习），「multiplication」约 45 万次、中位价 $3.75，热销标题模式是「Printable Multiplication Chart 1-12 + Instant Download/PDF + Homeschool/Classroom」；家长向文章建议口诀按「×2/×5/×10 → 翻倍类 → ×9 → 7×8 等难点」的顺序学，并配合混合练习；同类互动乘法表（Toy Theater、Memozor）只高亮行列，没有口诀提示和藏答案玩法。来源：https://www.rankhero.com/keywords/multiplication-chart 、https://www.rankhero.com/keywords/multiplication 、https://logicspark.pages.dev/blog/multiplication-tricks-struggling-kids/ 、https://toytheater.com/multiplication-chart/
- 改了什么：新增免费页 /times-table.html「Times Table Explorer」——12×12 可点乘法表：点格子高亮行列和「孪生」交换律格、显示该口诀的心算小窍门（×9/×11/翻倍各带内链到现有技巧页）、「Hide 12 squares」藏答案自测、方向键导航、一键打印成干净的一页表；首页新增入口卡（home.css v20261104a）、Printables 页内链、sitemap 和质量测试覆盖。PR #33。
- 候选（留给以后）：
  1. 乘法表页加一张可下载 PDF（彩色 + 空白填写版各一页），并在 Etsy 上架「Multiplication Chart 1-12 + Practice Pack」$1.99（上架需老板确认）
  2. 感恩节页、×9 页、乘法表页各做一张专属 OG 分享图（现在都复用 og-home.jpg）
  3. 漫画 4–6 换手绘版（需 ChatGPT 出图，老板在 Chrome 里配合）

## 2026-11-05
- 需求发现：家长搜「mental math tricks for kids」的头部文章（Mathnasium）把 ×5、×9、×11、×25 四个口诀并列讲，本站已有 ×9、×11，缺 ×5/×25；英国 Oak National Academy 的 KS1 课程和 TES 上的 5 倍表资源都用「5 倍表和 10 倍表的一半/翻倍关系」来教 ×5，说明这是课堂主流讲法；Etsy 侧「kids worksheets / math worksheets」仍是常青词，标题继续堆「年级 + 主题 + Printable」。（本轮搜索没找到同类网站近期新功能的可靠来源，未采用。）来源：https://www.mathnasium.com/math-centers/tuskawilla/news/mental-multiplication-shortcuts 、https://www.thenational.academy/teachers/programmes/maths-primary-ks1/units/doubling-halving-quotative-and-partitive-division/lessons/explain-patterns-and-relationships-between-the-5-and-10-times-tables 、https://www.tes.com/teaching-resource/five-times-tables-groups-arrays-wheels-tricks-and-tips-11635899 、https://www.rankhero.com/keywords/kids-worksheets
- 改了什么：新增免费页 /five-trick.html「Multiply by 5 in a flash」——点 1–12 任一数字，看「两个 5 拼成一个 10」的点阵条（奇数会剩一个 5，支持 reduced-motion），偶数/奇数两条规则卡，下方 6 道自测题（4 道两位数 ×5 + 2 道 ×25「取四分之一加两个 0」）带提示和换题；首页新增 ×5 入口卡（home.css v20261105a，乘法表卡与 ×5 卡并排）、乘法表页 ×5 提示加内链（times-table.js v20261105a）、Printables 页内链、sitemap 和质量测试覆盖。PR #34。
- 候选（留给以后）：
  1. 把 ×5、×9、×11、一半加倍四个口诀做成一个「Mental Math Tricks」合集入口页（首页一个大卡代替四个小卡），并配 4 页可打印 PDF 做 Etsy 引流样张
  2. 圣诞/寒假主题免费练习页（12 月初上线；Etsy 节日品需提前上架，上架要老板确认）
  3. 各技巧页专属 OG 分享图（现在都复用 og-home.jpg）

## 2026-11-05（加班，老板要求「现在立马」）
- 起因：老板问为什么没有一鸣惊人的感觉。自查结论：首页第一屏是鸟应用和泡泡，游戏和漫画埋在三屏以下；四个口诀各占一张卡，没有主角；没有任何可发 Pinterest 的竖图。
- 改了什么：首页重排——标题下面第一屏就是 Parking Jam 大卡（真实关卡截图 assets/jam-board.jpg + 「Play now」），紧接着漫画区，然后才是鸟应用/泡泡/冷笑话；下方卡片区去掉重复的 Parking Jam 卡，四个口诀页 + 乘法表合并成一张「Mental math tricks」卡（五个入口按钮）；home.css v20261105b。新增 5 张 1000×1500 原创 Pinterest 竖图（assets/pins/）和发布清单 docs/pinterest-pins.md（标题、描述、目标链接都写好）。
- 没做成：「不追踪也能知道哪页有人看」——网站端做不了；免费且不往网站加脚本的办法是 Google Search Console（需要老板用自己的 Google 账号验证域名，Claude 不能代开账号）。
- 候选：1. 老板开通 Search Console 后，Claude 加验证文件并每周看一次搜索词；2. 漫画 4–6 换手绘版；3. Parking Jam 通关分享卡片。

## 2026-11-05（大改版：砍）
- 起因：老板问为什么网站没有一鸣惊人的感觉、也不赚钱。结论：首页杂货铺、导航一半是联盟/AI 工具、没有邮箱入口、没有链到 Etsy/KDP/YouTube、页脚写着「法律信息待审核」。
- 改了什么：导航砍到 4 项（Practice / Printables / Books & Songs / About）；首页 H1 改为「Free math practice for kids」，加邮箱订阅区（未接服务商前按钮禁用，接法见 content-config.js 的 emailFormAction）和「All our work」入口行（Etsy、两本 KDP 小说、YouTube、Books & Songs）；新页 projects.html（Bird Pal、书、歌、游戏：Parking Jam / 找笑脸 / 泡泡 / 冷笑话）；工具、测评、优惠券、go/、newsletter 页下线（noindex + 移出 sitemap，文件保留）；logo「PPhoebie's」改成「学」；About/Privacy/Terms/Refunds 改为定稿文字，页脚改为联系 Etsy 店铺；所有页补齐 title / description / OG / canonical。
- 规则（给每日任务）：每天只做一件事——删掉没用的东西、修一个坏的地方、或提升首页转化（邮箱订阅、Etsy/KDP 入口）。不加新功能、不加新页面。
- 待老板接线：邮箱服务商（填 emailFormAction 并把其域名加入 index.html CSP 的 form-action）；KDP 两本书的直达链接（现为 Amazon 搜索链接）；抖音、Pinterest、晚风音乐 YouTube 频道的链接（未确认，暂未上线）。

## 2026-11-06
- 改了什么（修一个坏的地方）：手机上除首页和 Books & Songs 页以外的所有页面，右上角「Menu」按钮只有 38px 高、页脚链接只有 21px 高，低于 44px 的点击区标准，小手指容易点不中。把 44px 的规则从 home.css 的首页专用提到 styles.css 全站生效；所有页面的 styles.css 加 `?v=20261106a`。375px 下 20 个页面复查无横向溢出，44 个测试全过。PR 号见当天合并记录（claude/daily-2026-11-06）。
- 没做的候选：
  1. 页脚「Affiliate Disclosure」链接：联盟/工具页已下线，这个链接和 sitemap 里的 disclosure.html 可能已多余（涉及法律声明，需老板点头再删）。
  2. practice/ 页的标签按钮 40px、「听一听」36px，chinese/ 页的按钮 41px，也略低于 44px（这两页用自己的样式表，留给以后单独修）。

## 2026-11-09
- 改了什么（修一个坏的地方）：首页「每日中文」入口卡的文案还是旧版「A 30-day course … 8 printable pages」，而 chinese/ 页面本身（11-07、11-08 老板改版后）已是「1000 characters in 90 days、每天 10 页」，首页说的和点进去看到的对不上。只改这一句文案，与 chinese/ 页 H1 和内置 TOTAL=90 一致。无 CSS/JS 改动。PR #47。
- 顺手核查：45 个页面站内链接无死链（go/ 和 reviews/_TEMPLATE 的占位链接属于已下线页，未动）；21 个页面 375px 无横向溢出；44 个测试全过。
- 没做的候选：
  1. chinese/ 页自己的 meta description 仍写「30-day course、300 characters」，和页内「90 days、1000 characters」矛盾——这页由老板的同步脚本维护，建议老板在源头改。
  2. 首页 Bird Pal 段的「try it on the phone to the left」在手机上手机图其实在上方；且「Open it full screen」出现两次（文字链 + 按钮），可去掉一个。
- 后记（11-18 解决合并冲突时）：老板随后重做了首页（每日中文成为首屏主推，文案已是「1,000 characters in 90 days、10 pages」），这条首页改动已被覆盖、不再需要，PR #47 最终只保留本日志记录。

## 2026-11-13
- 改了什么（修一个坏的地方）：首页主推的 Parking Jam 页里，教程气泡的「Skip tutorial / 跳过教程」按钮只有 22px 高，「Progress code / Level map」折叠标题 36px、进度码输入框和「Restore」按钮 42px，都低于 44px 点击区标准，小朋友在手机上容易点不中。parking-jam.css 把这四处提到 ≥44px（版本 v=4 → v=5）。375px 复查无横向溢出、教程气泡布局正常，44 个测试全过。PR 号见 claude/daily-2026-11-13 合并记录。
- 没做的候选：
  1. 全站页头的品牌链接（logo + 站名）只有 39px 高，略低于 44px；在 styles.css 改一行即可，但影响所有页面，留到下一天单独做。
  2. vet-game.html 的语言切换（中文/EN/ES）和「选择病例」按钮只有 28–31px 高；该页最近由另一条线持续改版（Wild Case Files v0.3–v0.9），为避免冲突暂不动。

## 2026-11-14
- 改了什么（修一个坏的地方）：手机上页头的品牌链接（logo + 站名）在 About、课程页、Parking Jam 等所有非首页页面只有 39px 高，低于 44px 点击区标准（首页和 projects 页因 home.css 专用规则已是 44px）。把 `.brand{min-height:44px}` 从 home.css 提到 styles.css 全站生效，home.css 删除重复规则；styles.css、home.css 均 `?v=20261114a`。375px 复查 6 个代表页品牌链接均为 44px，44 个测试全过。PR #62 已合并。
- 没做的候选：
  1. reviews/descript-review.html 和 reviews/best-ai-video-tools-for-creators.html 在 375px 有横向溢出（504px / 456px）；这两页已 noindex 下线，暂不修，若老板决定彻底移除可一起处理。
  2. vet-game.html 的语言切换和「选择病例」按钮只有 28–31px 高；该页另一条线仍在改版，暂不动。

## 2026-11-15
- 改了什么（修一个坏的地方）：Daily Practice 页（/practice/）顶部的 9 个标签按钮只有 40px 高、所有「🔊 听一听 / Listen」朗读按钮只有 36px 高，低于 44px 点击区标准，是 11-06 留下的候选。该页样式写在页面内，把 `nav.tabs button` 和 `.icon-btn` 的 min-height 提到 44px（无需改 `?v=`）。375px 下 Today / 中文 / 题库 三个标签页复查无横向溢出、标签栏和卡片布局正常，44 个测试全过。PR 号见 claude/daily-2026-11-15 合并记录。
- 没做的候选：
  1. chinese/ 页的 1–6 数字按钮和「显示答案 / 保存」按钮 41px、「去写字」链接式按钮 19px，略低于 44px；该页也是页内样式，留到下一天单独修。
  2. reviews/ 下两篇已下线（noindex）的测评页在 375px 有横向溢出，暂不修。

## 2026-11-16
- 改了什么（修一个坏的地方）：每日中文页（/chinese/）在手机上的点击区偏小——所有 `.btn` 按钮（1–6 数字、显示答案、保存、Start、Listen 等）41px，闪卡角落的朗读小圆钮 34px，「认读/书写」切换 34px，语音下拉 32px，补做提示链接 38px，顶部返回首页链接 20px，均低于 44px 标准（11-15 留下的候选）。该页样式写在页面内，把这几处的 min-height / 尺寸提到 44px（无需改 `?v=`）。375px 下 学/练/写/复习/打印 五个标签页复查无横向溢出、布局与改前一致，45 个测试全过。PR 号见 claude/daily-2026-11-16 合并记录。
- 没做的候选：
  1. reviews/ 下两篇已下线（noindex）的测评页在 375px 有横向溢出，暂不修。
  2. vet-game.html 的语言切换和「选择病例」按钮 28–31px；该页另一条线仍在改版，暂不动。

## 2026-11-17
- 改了什么（修一个坏的地方）：Daily Practice 页（/practice/）11-15 做的 44px 点击区修复（PR #63）被 11-16 的「Tutor: clearer line-plot leaf problem wording」提交（1bb2096，从旧副本推上来）意外回退，标签按钮又变回 40px、「🔊 听一听 / Listen」又变回 36px。重新把 `nav.tabs button` 和 `.icon-btn` 的 min-height 提到 44px（页内样式，无需改 `?v=`）。375px 下 9 个标签页逐个点开复查，布局与改前一致，45 个测试全过。PR 号见 claude/daily-2026-11-17 合并记录。
- 没做的候选：
  1. /practice/ 的「Choir + STEM」标签页在 375px 有横向溢出（401px），改前就存在，与本次无关；留到下一天单独查。
  2. Tutor 线的本地副本似乎落后于 main（这次回退了 #63，也把 `<meta name="robots" content="index, follow">` 去掉了，影响不大）；建议下次推 Tutor 前先 `git pull`，否则每日修复会被反复覆盖。

## 2026-11-18
- 改了什么（修一个坏的地方）：Daily Practice 页（/practice/）「Choir + STEM」标签页在 375px 手机上横向溢出到 401px（11-17 留下的候选），原因是 STEM 实验的「Data table」（Mark 1–4 + Average，每格输入框 ≥44px）比卡片宽。给表格套一层 `.stemwrap{overflow-x:auto}` 滚动容器，表格在卡片内左右滑、整页不再溢出（页内样式，无需改 `?v=`）。375px 下 10 个标签页逐个复查均为 375px 无溢出，45 个测试全过。PR 号见 claude/daily-2026-11-18 合并记录。
- 没做的候选：
  1. reviews/ 下两篇已下线（noindex）的测评页在 375px 有横向溢出，暂不修。
  2. vet-game.html 的语言切换和「选择病例」按钮 28–31px；该页另一条线仍在改版，暂不动。

## 2026-11-19
- 改了什么（修一个坏的地方）：Daily Practice 页（/practice/）的 44px 点击区修复第三次被 Tutor 线覆盖——11-17 刚在 #69 恢复，当晚的「Tutor: Tuesday rest day on」提交（b1ce4fe）又把标签按钮改回 40px、「🔊 听一听 / Listen」改回 36px。再次恢复到 44px（页内样式，无需改 `?v=`），并在 tests/quality.test.js 加一条回归测试：practice/index.html 里 `nav.tabs button` 和 `.icon-btn` 的 min-height 必须 ≥44px，以后 Tutor 线本地跑 `node --test` 就会直接报错，不会再默默回退。375px 下 10 个标签页逐个点开均为 375px 无溢出，10 个按钮全部 44px，46 个测试全过。PR 号见 claude/daily-2026-11-19 合并记录。
- 没做的候选：
  1. Tutor 线推送前仍需 `git pull`（已核对：#70 的 `.stemwrap` 修复未受 b1ce4fe 影响）；建议老板提醒 Tutor 线每次先同步 main，否则每日修复会被反复覆盖。
  2. vet-game.html 的语言切换和「选择病例」按钮 28–31px；该页另一条线仍在改版，暂不动。

## 2026-11-20
- 改了什么（修一个坏的地方）：Daily Practice 页（/practice/）又被 Tutor 线覆盖了——11-19 的「Tutor: 11/19 math」提交（eccc95b）同时回退了 #70 的 STEM「Data table」滚动容器（`.stemwrap`，375px 又横向溢出到 401px）和 #71 的 44px 点击区（标签按钮 40px、「🔊 听一听 / Listen」36px），main 上 #71 加的回归测试因此是红的。保留 Tutor 的内容改动，只把这两处修复重新放回去（页内样式，无需改 `?v=`），并把回归测试扩到 `.stemwrap`，以后任一处被覆盖 `node --test` 都会报错。375px 下 10 个标签页逐个点开均为 375px 无溢出、标签 44px、朗读按钮 44px，46 个测试全过。PR 号见 claude/daily-2026-11-20 合并记录。
- 没做的候选：
  1. Tutor 线已连续四天从旧副本推送（每次都覆盖当天修复）；建议老板让 Tutor 线每次推送前先 `git pull` 并本地跑 `node --test tests/*.test.js`，否则这条回归测试会一直红。
  2. vet-game.html 的语言切换和「选择病例」按钮 28–31px；该页另一条线仍在改版，暂不动。

## 2026-11-21
- 改了什么（修一个坏的地方）：课程页、商品页、Times Table、5/9 速算、鸡兔同笼、感恩节、Parking Jam、找笑脸、Vet Game、隐私/条款/退款等 13 个页面顶部的面包屑链接（「Home / Printables」）只有 16px 高，低于 44px 点击区标准，手机上很难点中返回首页。在 styles.css 给 `.crumb a` 加上下 14px 的内边距并用负外边距抵消，点击区变为 47×50px，页面布局和视觉完全不变；20 个页面的 styles.css 升到 `?v=20261121a`。375px 下 13 个页面复查均无横向溢出，46 个测试全过。PR 号见 claude/daily-2026-11-21 合并记录。另：Tutor 线这次推送前已同步 main，/practice/ 的 44px 与 `.stemwrap` 修复均在，回归测试绿。
- 没做的候选：
  1. 全站页脚「Message us through our Etsy shop」等正文内链接只有 15–20px 高，属于段落内文字链接，按惯例不强求 44px，暂不动。
  2. vet-game.html 的语言切换和「选择病例」按钮 28–31px；该页另一条线仍在改版，暂不动。

## 2026-11-22
- 改了什么（修一个坏的地方）：Bird Pal 鸟语页（/birdpal/，首页和 Books & Songs 页都有「Open it full screen」入口）右上角的 EN / 中文 / ES 语言切换按钮只有 34px 高，低于 44px 点击区标准，小朋友在手机上容易点不中。该页样式写在页面内，把 `.langbtn` 的 min-height 提到 44px、左右内边距微调到 14px（无需改 `?v=`）。375px 下复查三个按钮为 51×44 / 60×44 / 50×44，页面无横向溢出、布局与改前一致，46 个测试全过。全站 23 个可索引页面扫描：无死链、无横向溢出（vetgame/ 除外，见下）。PR 号见 claude/daily-2026-11-22 合并记录。
- 没做的候选：
  1. apps/birdpal-ios/BirdPal/index.html 是 iOS 壳子里的同一页副本，语言按钮同样 34px；属于 App 发布线的文件，留给 Bird Pal 线下次发版时一起改。
  2. vetgame/index.html 在 375px 横向溢出到 378px，且语言切换 / 「选择病例」按钮只有 26–31px；该页另一条线仍在改版，暂不动。

## 2026-11-23
- 改了什么（修一个坏的地方）：Wild Case Files 兽医游戏（/vet-game.html 和 PWA 版 /vetgame/，两页共用 vet-game.css）的 中文 / EN / ES 语言切换、🔊 声音按钮只有 28px 高，「选择病例」按钮 31px，都低于 44px 点击区标准，是 11-13 起连续挂了十天的候选；该线自 11-15 起无新提交，现在修不会冲突。vet-game.css 把 `.lang-btn` 提到 min-height/min-width 44px、`.case-num` 提到 min-height 44px（版本 v=11 → v=12，两个页面同步更新）。375px 复查：五个按钮分别为 76×44 / 48×44 / 44×44 / 44×44 / 44×44，头部布局与改前一致，vet-game.html 无横向溢出，46 个测试全过。PR 号见 claude/daily-2026-11-23 合并记录。
- 没做的候选：
  1. vetgame/index.html 在 375px 横向溢出到 378px（改前已存在，与本次无关），另有「知道了 · OK」安装提示按钮 37px；留到下一天单独查。
  2. apps/birdpal-ios/BirdPal/index.html（iOS 壳子副本）的语言按钮仍是 34px，留给 Bird Pal 线发版时一起改。

## 2026-11-24
- 改了什么（修一个坏的地方）：Wild Case Files 的 PWA 版（/vetgame/）在 375px 手机上横向溢出到 378px（11-13 起挂着的候选），原因是 vetgame/app.css 给 `#vetapp` 设了左右 3px 边框但没设 `box-sizing:border-box`，`width:100%` 加边框就超出屏幕；同页「📱 装到手机主屏幕」安装提示的「知道了 · OK」按钮只有 37px 高。app.css 给 `#vetapp` 加 `box-sizing:border-box`，`.install-tip button` 提到 min-height 44px（v=1 → v=2）。顺手修正 vetgame/sw.js 的离线缓存清单：仍指向 `app.css?v=1` 和 `vet-game.css?v=11`（11-23 升到 v=12 时漏了），已更新到 v=2 / v=12 并把缓存名升到 vetgame-v6，否则已安装到主屏幕的用户拿不到新样式。375px 复查：页面 375px 无溢出，OK 按钮 106×44，头部与病例列表布局与改前一致，46 个测试全过。PR 号见 claude/daily-2026-11-24 合并记录。
- 没做的候选：
  1. apps/birdpal-ios/BirdPal/index.html（iOS 壳子副本）的语言按钮仍是 34px，留给 Bird Pal 线发版时一起改。
  2. 首页新加的 Etsy / Amazon 链接（#76）在 375px 显示正常，暂无需改；下次可核对 Books & Songs 页的亚马逊链接是否与首页一致。

## 2026-11-25
- 改了什么（提升转化：亚马逊书籍链接的清晰度）：导航里的「Books & Songs」页（projects.html）书籍区只列了 Sabrina 的两本小说，Phoebie 的漫画书《My Super Dad》——首页唯一有直达购买按钮（ASIN B0HPM4S3K6，#76 加的）的书——在这页反而找不到，从导航进来找书的人会漏掉它。把它作为第一张卡片加进同一个 `.work-row`（标题、价格 $14.99、链接全部照搬首页，不新增任何信息），小标题改为「Books on Amazon.」并说明是一本漫画加两本小说。纯 HTML 改动，无需改 `?v=`。375px 复查：页面 375px 无溢出，三张卡片各 351×172–193px，46 个测试全过。PR 号见 claude/daily-2026-11-25 合并记录。
- 没做的候选：
  1. apps/birdpal-ios/BirdPal/index.html（iOS 壳子副本）的语言按钮仍是 34px，留给 Bird Pal 线发版时一起改。
  2. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。

## 2026-11-26
- 改了什么（修一个坏的地方）：Parking Jam 停车游戏页（/parking-jam.html）在手机宽度（≤520px）下，parking-jam.css 的媒体查询把 Undo / Hint / Restart / Today's Jam 四个操作按钮的 min-height 从 44px 改回了 42px，实际只有 43.5px 高，低于 44px 点击区标准，是全站 18 个可索引页面扫描里唯一不达标的地方。把该媒体查询里的 min-height 改为 44px（桌面规则本来就是 44px，等于统一），parking-jam.css 版本 v=5 → v=6（只有这一页引用）。375px 复查：四个按钮为 69×44 / 60×44 / 83×44 / 123×44，页面无横向溢出，布局与改前一致，46 个测试全过。全站扫描：18 个可索引页面无死链、无横向溢出。PR 号见 claude/daily-2026-11-26 合并记录。
- 没做的候选：
  1. 首页邮件订阅区（#signup）仍是 hidden，未接后端，按「不收集数据」的铁律保持不动。
  2. apps/birdpal-ios/BirdPal/index.html（iOS 壳子副本）的语言按钮仍是 34px，留给 Bird Pal 线发版时一起改。

## 2026-11-27
- 改了什么（提升转化：Etsy 店铺与亚马逊书籍链接的清晰度）：首页「Books, songs and the shop」一排里的 Etsy 店铺、两本小说的亚马逊链接、YouTube 频道，以及页脚「Message us through our Etsy shop」这 5 个站外链接都是在当前标签页直接跳走，而同一页顶部的「Buy on Amazon」「Shop printables on Etsy」和页脚其他站外链接都是新标签页打开。统一加上 `target="_blank"`（已有 `rel="noopener"`），访客点去 Etsy / 亚马逊后网站仍留在原标签页，不会一去不回。纯 HTML 改动，无需改 `?v=`。375px 复查：页面 375px 无溢出、5 个链接点击区 172–214px 高（页脚文字链接按惯例不强求 44px），46 个测试全过。全站扫描：22 个可索引页面无死链、无横向溢出、无不达标按钮，sitemap 23 条全部有效。PR 号见 claude/daily-2026-11-27 合并记录。
- 没做的候选：
  1. printables.html 上的 6 个 `data-etsy` 链接同样在当前标签页打开，下次可用同样方式统一（common.js 只给 product.html 的按钮设了 `target`）。
  2. apps/birdpal-ios/BirdPal/index.html（iOS 壳子副本）的语言按钮仍是 34px，留给 Bird Pal 线发版时一起改。

## 2026-11-28
- 改了什么（提升转化：Etsy 店铺链接的清晰度）：导航里的 Printables 页（/printables.html）是全站卖 Etsy 打印包的主页面，上面 6 个 `data-etsy` 链接（顶部「Browse $1.99 packs on Etsy」、三张卡片的「See on Etsy」、「See the shop」、底部「Shop printables on Etsy」）都在当前标签页直接跳走，而同一页页脚的 Etsy 链接、首页（#80）和 product.html（common.js）的 Etsy 按钮都是新标签页打开，是 11-27 留下的候选 1。统一加上 `target="_blank"`（已有 `rel="noopener"`），访客逛完 Etsy 回来网站还在。纯 HTML 改动，无需改 `?v=`。375px 复查：页面 375px 无溢出，6 个链接点击区 46–57px 高，46 个测试全过。PR 号见 claude/daily-2026-11-28 合并记录。
- 没做的候选：
  1. apps/birdpal-ios/BirdPal/index.html（iOS 壳子副本）的语言按钮仍是 34px，留给 Bird Pal 线发版时一起改。
  2. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。

## 2026-11-29
- 改了什么（提升转化：亚马逊书籍链接的清晰度）：导航里的 Books & Songs 页（/projects.html）是全站唯一把三本书并排列出的页面，可三张书卡（My Super Dad、The Last Voicemail、The Parcel Nobody Wanted）、正文里的 YouTube 频道链接，以及页脚「Message us through our Etsy shop」这 5 个站外链接都在当前标签页直接跳走，而同一页页脚的「Buy on Amazon」「Shop printables on Etsy」、首页（#80）和 Printables 页（#81）的同类链接都是新标签页打开。统一加上 `target="_blank"`（已有 `rel="noopener"`），访客去亚马逊看完书回来网站还在。纯 HTML 改动，无需改 `?v=`。375px 复查：页面 375px 无横向溢出，三张书卡点击区 351×172–193px，46 个测试全过。PR 号见 claude/daily-2026-11-29 合并记录。
- 没做的候选：
  1. apps/birdpal-ios/BirdPal/index.html（iOS 壳子副本）的语言按钮仍是 34px，留给 Bird Pal 线发版时一起改。
  2. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。

## 2026-11-30
- 改了什么（提升转化：Etsy 店铺链接的清晰度）：导航里的 About 页（/about.html）是四个主导航页里最后一个还有 Etsy 链接在当前标签页跳走的：「What we make」里的「Etsy」、「Contact」里的「our Etsy shop」、页脚「Message us through our Etsy shop」这 3 个链接都没有 `target="_blank"`，而同页页脚的「Shop printables on Etsy」以及首页（#80）、Printables（#81）、Books & Songs（#82）的同类链接都是新标签页打开。统一加上 `target="_blank"`（已有 `rel="noopener"`），访客去 Etsy 看完回来网站还在。纯 HTML 改动，无需改 `?v=`。375px 复查：页面 375px 无横向溢出，4 个 Etsy 链接全部 `_blank`（段落内文字链接按惯例不强求 44px），46 个测试全过。全站扫描：27 个页面无死链、无横向溢出、无不达标按钮。PR 号见 claude/daily-2026-11-30 合并记录。
- 没做的候选：
  1. product.html 侧栏的「Speed-math pack on Etsy」「All packs in the shop」两个按钮仍在当前标签页打开；该页目前只在 sitemap 里、站内无入口，下次再统一。
  2. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。

## 2026-12-01
- 改了什么（提升转化：Etsy 店铺链接的清晰度）：商品页（/product.html）侧栏的两个按钮「Speed-math pack on Etsy」「All packs in the shop」和页脚「Message us through our Etsy shop」这 3 个 Etsy 链接还在当前标签页直接跳走，是 11-30 留下的候选 1；同页页脚「Shop printables on Etsy」、common.js 给该页主按钮设的 `target`，以及首页（#80）、Printables（#81）、Books & Songs（#82）、About（#83）的同类链接都是新标签页打开。统一加上 `target="_blank"`（已有 `rel="noopener"`），至此全站 Etsy 链接行为一致。纯 HTML 改动，无需改 `?v=`。375px 复查：页面无横向溢出，两个侧栏按钮 291×50px，页脚文字链接按惯例不强求 44px，46 个测试全过。PR 号见 claude/daily-2026-12-01 合并记录。
- 没做的候选：
  1. apps/birdpal-ios/BirdPal/index.html（iOS 壳子副本）的语言按钮仍是 34px，留给 Bird Pal 线发版时一起改。
  2. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。

## 2026-12-02
- 改了什么（删掉过季/多余的东西）：首页「Books, songs and the shop」区块底部还挂着一条 🦃「**November extra:** a free Thanksgiving math and 中文 mini-pack」横幅，Printables 页也写着「New for November」。今天已是 12 月 2 日，感恩节早过，首页继续挂 11 月横幅像没撤的节日装饰，分散访客对免费练习和 Etsy/亚马逊入口的注意力。首页横幅整条移除（thanksgiving.html 文件、PDF、nine-trick 和 Printables 页的入口都保留，免费练习包照常可用）；Printables 页那句改成不带月份的「Also free: the Thanksgiving math & 中文 mini-pack」。tests/quality.test.js 原本断言首页必须有该横幅，改为断言 Printables 页仍链到 thanksgiving.html。纯 HTML 改动，未动 CSS/JS，无需改 `?v=`（home.css 里的 .h-holiday 样式先留着，以后节日横幅可复用）。375px 复查：首页与 Printables 页无横向溢出、无 <44px 按钮，46 个测试全过。全站扫描：可索引页面无死链（只有 go/ 下 8 个 noindex 占位页含 `__AFFILIATE_URL__`，站内无入口，照旧不动）。PR 号见 claude/daily-2026-12-02 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。
  2. privacy/terms/refunds 三页「Last updated November 5, 2026」是真实日期，不是过季文案，不改。

## 2026-12-03
- 改了什么（提升转化：Etsy 店铺链接的清晰度）：首页「Practice」区块直接链到的四个免费练习页（five-trick、nine-trick、times-table、thanksgiving）底部「Full packs on Etsy」/「Full packs: $1.99 on Etsy」按钮，以及这四页加 lesson、chickens-rabbits 共 6 页页脚的「our Etsy shop」文字链接，共 10 个 Etsy 链接还在当前标签页直接跳走；而首页（#80）、Printables（#81）、Books & Songs（#82）、About（#83）、商品页（#84）早已统一为新标签页打开。这几页正是「免费练习 → 付费练习包」的转化路径，家长点去 Etsy 看完回来网站还在。统一加上 `target="_blank"`（已有 `rel="noopener"`），并在 tests/quality.test.js 加一条回归测试：11 个主要页面的所有 Etsy 链接必须带 `target="_blank"`。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。375px 复查：24 个页面无横向溢出、无死链、无 <44px 按钮、无 JS 报错，47 个测试全过。PR 号见 claude/daily-2026-12-03 合并记录。
- 没做的候选：
  1. printables.html 的 YouTube 按钮、disclosure.html 的 Etsy 文字链接仍在当前标签页打开，下次再统一。
  2. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。

## 2026-12-04
- 改了什么（提升转化：Etsy 店铺链接的清晰度）：12-03 留下的候选 1——Printables 页（/printables.html，卖 Etsy 打印包的主页面）底部「Watch on YouTube」按钮，以及 Affiliate Disclosure 页（/disclosure.html，页脚每页都链到它）「Message us through our Etsy shop」文字链接，这 2 个站外链接还在当前标签页直接跳走，是全站主要页面里最后两个没统一的。加上 `target="_blank"`（已有 `rel="noopener"`），至此首页 / Printables / Books & Songs / About / 商品页 / 6 个练习页 / Disclosure 的 Etsy 与 YouTube 链接行为全部一致，访客看完回来网站还在。tests/quality.test.js 的回归测试扩到 disclosure.html，并同时覆盖 youtube.com 链接。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。375px 复查：两页均 375px 无横向溢出，YouTube 按钮 195×57px，47 个测试全过。PR 号见 claude/daily-2026-12-04 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。
  2. apps/birdpal-ios/BirdPal/index.html（iOS 壳子副本）的语言按钮仍是 34px，留给 Bird Pal 线发版时一起改。

## 2026-12-05
- 改了什么（提升转化：Etsy 店铺链接的清晰度，收尾）：全站扫描发现还有 6 个页面的 10 个 Etsy 链接在当前标签页直接跳走：Privacy / Terms / Refunds 三页正文里的「our Etsy shop」（Refunds 的「Where we sell」也指向店铺）、以及这三页加 Parking Jam / Play / Vet Game 共 6 页页脚的「Message us through our Etsy shop」。它们是 11-30 以来逐页统一后剩下的最后一批，家长在退款政策页点去店铺看完回来网站还在。统一加上 `target="_blank"`（已有 `rel="noopener"`）。同时把 tests/quality.test.js 的回归测试从手写 12 页名单改成自动遍历根目录全部 HTML 页面（并要求至少找到 30 个 Etsy/YouTube 链接），以后任何页面新加的 Etsy/YouTube 链接漏掉 `_blank` 都会被测试拦下，这条线到此收口。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。375px 复查：30 个页面（sitemap 全部 + 404/旧跳转页）无横向溢出、无死链、无 <44px 按钮、无重复 id、无站内资源 404，47 个测试全过（抽掉一处 `_blank` 验证测试会红）。PR 号见 claude/daily-2026-12-05 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。
  2. vetgame/privacy.html 有两个 `<h1>`（英文标题 + 中文标题），属双语排版而非错误，暂不动；apps/birdpal-ios 壳子副本的 34px 语言按钮继续留给 Bird Pal 发版时一起改。

## 2026-12-06
- 改了什么（修坏掉的东西：手机点击区 <44px）：首页 hero 区主按钮「Start Daily Chinese」下面的次级入口「See kids' printables」是一条裸文字链接，375px 手机上点击区只有 156×20px，远低于 44px 的铁律；而它正是首页通往 Printables 页（再到 Etsy 打印包）的第二条转化路径。给 `home.css` 的 `.hero-secondary a` 加 `display:inline-block;min-height:44px;padding:12px 6px;margin:-12px -6px`，用负外边距抵消内边距，视觉和 hero 高度完全不变（375px 下 hero 仍 1022px、1280px 下仍 649px），但点击区变成 168×50px。`home.css?v=` 从 20261123b 升到 20261206a（index.html、projects.html 两处）。tests/quality.test.js 加一条回归测试锁定 min-height:44px 和负外边距。375px 复查：首页与 projects 页无横向溢出，48 个测试全过。PR 号见 claude/daily-2026-12-06 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。
  2. vetgame/index.html 没有 `<h1>`（只有两个 `<h2>`「野生诊所」），属游戏壳页面的排版选择，暂不动。

## 2026-12-07
- 改了什么（修坏掉的东西：手机点击区 <44px，同时是 Etsy 店铺联系入口）：全站 375px 扫描发现页脚「Questions or a broken page? Message us through our Etsy shop」里的「our Etsy shop」链接在 17 个页面（首页 / Printables 线练习页 / About / 商品页 / 政策页 / 游戏页 / tutor）上点击区只有 81×15px，是全站最后一处低于 44px 铁律的通用元素；页脚导航里的「Shop printables on Etsy」11 月已改到 44px，这条 0.78rem 的小字联系链接漏掉了。给 `styles.css` 加 `.legal-note a{display:inline-block;min-height:44px;padding:14px 6px;margin:-14px -6px;line-height:16px}`，沿用 12-06 的负外边距手法，页脚高度在 375px / 1280px 下完全不变（636/671px 与 188px），链接点击区变成 93×44px。`styles.css?v=` 从 20261121a 升到 20261207a（20 个引用页面）。tests/quality.test.js 加一条回归测试：锁定该规则、要求所有带页脚备注的页面都引用新版 styles.css 且联系链接指向 Etsy 店铺并新标签页打开（抽掉规则测试会红）。375px 复查：26 个页面无横向溢出、无 JS 报错、无站内资源 404，49 个测试全过。PR 号见 claude/daily-2026-12-07 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。
  2. 正文段落里的内联文字链接（如 about.html 的「Start Day 1」、five-trick.html 的「double and half lesson」）仍是行内 20px 高，属正文阅读链接而非按钮，暂不动。

## 2026-12-08
- 改了什么（修坏掉的东西：HTML 缺少语言声明）：全站 22 个 sitemap 页面扫描，发现主导航第一项 Practice 页（/practice/index.html）整份文件没有 `<html>` 标签，也就没有 `lang` 属性（其余页面都是 `<html lang="en">` 或 `lang="zh-CN"`）。没有 `lang`，读屏软件和浏览器翻译/自动断字会按默认语言猜，HTML 校验器也报错。补上 `<html lang="en">`（页面说明、标题、按钮主体是英文，中文为内容）和结尾 `</html>`，页面结构与渲染完全不变（375px 下 scrollWidth 仍 375，10 个 tab 按钮正常，无 JS 报错）。tests/quality.test.js 新增一条回归测试：遍历 sitemap 全部页面，要求以 `<!doctype html><html lang="…">` 开头并以 `</html>` 结尾（去掉修复测试会红）。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。50 个测试全过。PR 号见 claude/daily-2026-12-08 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）而非商品页；没有核实过的 ASIN，不编造，等老板给链接再换。
  2. go/*.html 这 8 个已退役的 AI 工具联盟跳转页仍指向占位符 `__AFFILIATE_URL__`（打开会 404），但已 noindex 且全站无任何链接指向它们，按「不删文件」规则不动。

## 2026-12-09
- 改了什么（修坏掉的东西：搜索结果摘要被截断）：全站 23 个 sitemap 页面扫描（375px 无横向溢出、无死链、无 <44px 按钮、无重复 id、无 JS 报错），唯一超标的是 Vet Game 页（/vet-game.html）的 `<meta name="description">` 长 203 字符，远超 Google 约 155–160 字符的摘要上限，也超过仓库测试对主要页面定的 165 上限，搜索结果里会在「diagnose and treat th…」处被截断，语言信息根本显示不出来。改写成 159 字符：「Wild Case Files: a free story vet game for kids. Examine a poorly hedgehog and a rabbit that stopped eating, find the clues, diagnose and treat them. 中文/EN/ES.」（与页面标题和 og:description 用词一致，没有新编内容）。tests/quality.test.js 新增一条回归测试：遍历 sitemap 全部页面，meta description 必须在 50–165 字符之间（改回旧文案测试会红）。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。375px 复查：页面无横向溢出、无 JS 报错，51 个测试全过。PR 号见 claude/daily-2026-12-09 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）；今天在 amazon.com 搜「The Last Voicemail」只找到其他作者的同名书，没找到 Sabrina Zhang 的商品页，这个搜索页链接实际会把访客带去竞品，等老板给 ASIN/链接再换。
  2. nine-trick.html（165）和 times-table.html（164）的 description 刚好压在 165 上限，Google 大概率也会截掉最后几个词，但在仓库标准之内，暂不动。

## 2026-12-10
- 改了什么（修坏掉的东西：改了 CSS 没更新 `?v=`，老访客看到的是旧样式）：老板昨天合并的 #94（TogetherBook 页 + 导航第 5 项「Make a book」）给 `styles.css` 新加了一条 901–1040px 的媒体查询，让这个宽度段改用 Menu 按钮折叠导航，因为 5 个导航项在这个宽度下挤不下。但 21 个页面引用的仍是 `styles.css?v=20261207a`，浏览器会继续用 12-07 缓存的旧 CSS。本地用旧 CSS 复现：901–940px（小笔记本/平板横屏）下导航文字逐字断行，「每日中/文」「关/于」「Make a/book」全部折成两行；1040px 内虽勉强一行但顶到边缘。把全站 21 个页面的 `styles.css?v=` 升到 20261210a，老访客刷新即可拿到新规则。tests/quality.test.js 新增一条回归测试：styles.css 必须含该 901–1040px 规则、所有页面的 `styles.css?v=` 必须完全一致且 ≥ 20261210a（把任一页面改回旧版本测试会红）；12-07 那条测试同步改用共享常量。未改 CSS/JS 内容本身。375px 复查：24 个 sitemap 页面无横向溢出、无死链、无 <44px 按钮、无重复 id、无 JS 报错，53 个测试全过。PR 号见 claude/daily-2026-12-10 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）；12-09 查过 amazon.com 搜「The Last Voicemail」只出其他作者同名书，等老板给 ASIN/链接再换。
  2. 导航第 5 项「Make a book」是唯一没有中文副标的导航项（其余四项都有），属老板昨天的新文案，暂不动，老板定了中文再补。

## 2026-12-11
- 改了什么（修坏掉的东西：手机点击区 <44px）：用 Playwright 把 24 个 sitemap 页面在 375px 下打开 Menu 实测，发现共用导航（styles.css）的 16 个非首页页面（About / Make a book / lesson / 练习页 / 商品页 / 政策页 / 游戏页等）展开菜单后 5 个导航链接只有 40px 高，桌面端 ≥1041px 时也是 40px；只有首页和 projects 页因 home.css 覆盖才是 48px / 44px。原因是 styles.css 的 `.site-nav a` 只给了 `padding:7px 0`，没有 `min-height`。改成 `display:inline-flex;align-items:center;min-height:44px;padding:0`，并在 ≤900px 媒体查询里加 `.site-nav a{min-height:48px}`，与首页完全一致；桌面头部有 `min-height:92px`，高度不变（实测 92px），手机展开菜单与首页同为 420px。`styles.css?v=` 从 20261210a 升到 20261211a（21 处引用）。tests/quality.test.js 新增回归测试：锁定该规则、48px 手机规则，并要求所有带共用导航的页面引用新版 styles.css（把 styles.css 改回去测试会红，已验证）。375px 复查：24 个页面无横向溢出、无死链、无 <44px 按钮、无重复 id、无 JS 报错，54 个测试全过。PR 号见 claude/daily-2026-12-11 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`）；12-09 查过 amazon.com 搜「The Last Voicemail」只出其他作者同名书，等老板给 ASIN/链接再换。
  2. 导航第 5 项「Make a book」仍是唯一没有中文副标的导航项，属老板的新文案，老板定了中文再补。

## 2026-12-12
- 改了什么（修坏掉的东西：5 个页面没有网站图标）：逐页核对 24 个 sitemap 页面的 `<head>`，发现 privacy.html、terms.html、refunds.html、printables.html（导航第 2 项）和 practice/index.html（导航第 1 项「Practice」）都没有 `<link rel="icon">`，而仓库根目录又没有 favicon.ico 兜底，所以这 5 个页面在浏览器标签页、书签和手机「添加到主屏幕」里显示的是空白默认图标，还会多请求一次 404 的 /favicon.ico。给 5 个页面在 `</title>` 后补上和其他页面一致的 `<link rel="icon" href="favicon.svg" type="image/svg+xml">`（practice/ 用 `../favicon.svg`），Playwright 实测 5 个页面的图标链接都解析到 /favicon.svg 并返回 200，375px 下无横向溢出。tests/quality.test.js 新增回归测试：遍历 sitemap 全部页面，必须有 `<link rel="icon">` 且文件真实存在（去掉任一页面的修复测试会红，已验证）。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。55 个测试全过。PR 号见 claude/daily-2026-12-12 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换；今天容器无法打开 amazon.com 核实 B0HPM4S3K6 商品页是否仍在售。
  2. 导航第 5 项「Make a book」仍是唯一没有中文副标的导航项，老板定了中文再补。

## 2026-12-14
- 改了什么（修坏掉的东西：4 个页面分享到 X/Twitter 没有卡片声明）：逐页核对 24 个 sitemap 页面的 `<head>`，发现导航第 1 项 Practice 页（/practice/）、首页「星标」直链的 Parking Jam 页（/parking-jam.html）、以及 /vetgame/ 和 /vetgame/privacy.html 这 4 个页面有 `og:image` 但没有 `<meta name="twitter:card">`，其余 20 页都有。X 的卡片必须有 `twitter:card` 才按大图渲染，这 4 页的链接分享到 X 上要么没有预览、要么只剩小缩略图。按图片形状补上：前两页用 1200×630 的 og-home.jpg → `summary_large_image`；vetgame 两页用正方形 icon-512.png → `summary`（和全站其他页面的写法一致，没有新编内容）。tests/quality.test.js 新增回归测试：遍历 sitemap 全部页面，必须有绝对路径且文件真实存在的 `og:image`，必须有 `twitter:card`，且值与图片形状匹配（抽掉任一页面的修复测试会红，已验证）。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。375px 复查：4 页无横向溢出；全站扫描 24 页无死链、无重复 id、无站内资源 404，56 个测试全过。PR 号见 claude/daily-2026-12-14 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com 核实）。
  2. vetgame/privacy.html 还缺 `og:url` 和 `og:type`，属分享元数据的小缺口，下次再补；12-13 的日常改动没有运行记录（仓库里无 claude/daily-2026-12-13 分支）。

## 2026-12-15
- 改了什么（修坏掉的东西：1 个页面分享元数据缺 `og:url` / `og:type`）：逐页核对 24 个 sitemap 页面的 `<head>`，只有 vetgame/privacy.html 既没有 `og:type` 也没有 `og:url`（其余 23 页都有），这是 12-14 留下的候选。没有 `og:url` 时，Facebook/微信/iMessage 等抓取器会退回到抓取时的实际地址，带查询参数或 http 版本分享出去会被当成不同页面，点赞/分享计数分散；没有 `og:type` 时部分抓取器直接回退到最小卡片。按 vetgame/index.html 的写法补上 `og:type=website` 和与 canonical 完全一致的 `og:url`（没有新编内容）。tests/quality.test.js 新增回归测试：遍历 sitemap 全部页面，必须有 `og:type`、必须有 `og:url`，且 `og:url` 同时等于该页 canonical 和 sitemap 里的 loc（抽掉修复测试会红，已验证；顺带确认全站 24 页 og:url/canonical/sitemap 三者完全一致）。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。Playwright 375px 实测该页宽 375 无横向溢出、无 JS 报错、无资源 404，57 个测试全过。PR 号见 claude/daily-2026-12-15 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com 核实）。
  2. vetgame/privacy.html 正文里两个 phoebiewang.com 行内文字链接高 20px（段落内链接，不是按钮，全站政策页同类写法一致），是否要加 padding 由老板定。

## 2026-12-16
- 改了什么（修坏掉的东西：Bird Pal 隐私页没有网站图标、也不在 sitemap 里）：用 html-validate + 自写脚本扫了仓库全部 HTML，发现 birdpal/privacy.html 是公开可索引页（无 noindex、canonical 指向自己、privacy.html 正文链接到它、App Store 隐私链接也指向它），但它既没有 `<link rel="icon">`（12-12 修的 5 个页面只覆盖了 sitemap 内的页面，这页因不在 sitemap 而漏掉；根目录无 favicon.ico 兜底，标签页/书签显示空白图标并多一次 404 请求），也没有列进 sitemap.xml（同类的 vetgame/privacy.html 是在的）。补上 `<link rel="icon" href="icon.svg">`（用 birdpal/ 目录已有的 Nori 图标，与 birdpal/index.html 一致）；sitemap 在 birdpal/ 后加一行 birdpal/privacy.html，这样之前 4 条「遍历 sitemap」的回归测试（favicon / og:image+twitter:card / og:type+og:url / favicon 存在）从此也覆盖它，本地实测全部通过。tests/quality.test.js 新增回归测试：遍历 apps/、go/、tools/ 之外所有 HTML，凡是无 noindex 且 canonical 指向自身的页面必须在 sitemap 里（撤掉修复测试会红，已验证）。纯 HTML/XML + 测试改动，未动 CSS/JS，无需改 `?v=`。Playwright 375px 实测该页宽 375 无横向溢出、图标返回 200、无资源 404，58 个测试全过。PR 号见 claude/daily-2026-12-16 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com 和 phoebiewang.com 核实）。
  2. trace.js（首页旧版描「学」字的脚本）现在没有任何页面引用，属死文件；按规则不删文件，老板点头后可删。

## 2026-12-17
- 改了什么（修坏掉的东西：一个页面有两个 `<h1>`）：全站 25 个 sitemap 页面扫描（375px 无横向溢出、无死链、无重复 id、无站内资源 404、无 JS 报错、无图片缺 alt），结构上唯一的问题是 vetgame/privacy.html 上下两段（英文 + 中文）各用了一个 `<h1>`，读屏软件按标题导航时会把中文段当成第二个页面标题，HTML 校验器也会提示。把中文标题改成 `<h2 class="zh-title" lang="zh-CN">`，并在 vetgame/privacy.css 加 `h2.zh-title{font-size:28px;line-height:1.25;margin:0 0 4px}`，让它视觉上与原来的 h1 完全一样（Playwright 实测 28px、0/4px 外边距不变）；`privacy.css?v=` 从 1 升到 2。tests/quality.test.js 新增回归测试：遍历 sitemap 全部页面，`<h1>` 不得多于 1 个，并锁定该页的 h2.zh-title 写法与 CSS 版本号（改回两个 h1 测试会红，已验证）。375px 复查：页面宽 375 无横向溢出、无资源 404，59 个测试全过。PR 号见 claude/daily-2026-12-17 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com 核实）。
  2. vetgame/index.html 没有 `<h1>`（两个 `<h2>` 的 id 被游戏脚本引用），改标签级别要连 JS 一起核对，暂不动；about.html 列表里的 Etsy 行内链接只有 31×20px 且链接文字只有「Etsy」一个词，是否改成按钮式入口由老板定。

## 2026-12-18
- 改了什么（修坏掉的东西：导航第 1 项 Practice 页没有 `<head>` / `<body>`）：全站 25 个 sitemap 页面静态 + Playwright 375px 扫描（无横向溢出、无死链、无站内资源 404、无重复 id、无 JS 报错、无 <44px 按钮、无 target=_blank 漏 noopener、无 http:// 链接），再用 html-validate 逐页校验，唯一的结构错误是 practice/index.html 整份文件没有 `<head>`、`</head>`、`<body>`、`</body>`（其余 24 页都有）：12-08 补了 `<html lang>`，但 meta/link/style 直接跟在 `<html>` 后面，`<div class="wrap">` 和脚本直接跟在 `</style>` 后面，全靠浏览器解析器隐式补 head/body。浏览器能渲染，但校验器报 6 条「element not permitted under <html>」，而且以后谁在 `</style>` 前后加一个 `<link>` 或 `<script>` 就可能被塞进错误的区块。补上 `<head>` / `</head><body>` / `</body>`，Playwright 对比改前改后：head 子元素 16 个、body 子元素序列 `div.wrap, script×3, div, button`、10 个 tab 44px、scrollWidth 375、无 JS 报错，完全一致；html-validate 的 6 条结构错误归零。tests/quality.test.js 新增回归测试：遍历 sitemap 全部页面，必须各有且只有一个 `<head>` / `<body>`，顺序为 head → /head → body → /body → /html，且 `<html>` 与 `<head>` 之间不能夹内容（把修复撤掉测试会红，已验证）。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。60 个测试全过。PR #102。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com 核实）。
  2. practice/index.html 的 10 个 tab `<button>` 没写 `type="button"`（不在 form 里，行为无差，仅校验器提示）；about.html 的 Etsy 行内链接只有「Etsy」一个词、31×20px，是否改成按钮式入口仍由老板定。

## 2026-12-19
- 改了什么（修坏掉的东西：7 个 `aria-label` 写在读屏软件会忽略的元素上）：全站 25 个 sitemap 页面 html-validate 复查，剩下的真实问题是 `aria-label-misuse`：aria-label 放在没有 role 的 `<div>` / `<strong>` 上时，读屏软件按规范直接忽略，等于这些标签从来没生效过。lesson.html 的进度点 `div#lessonProgress`（子元素本来就 aria-hidden，「Step x of n」文字另有播报）改成 `aria-hidden="true"`；play.html 的 `div.score-grid` 加 `role="group"`；parking-jam.html 的星星 `strong#jam-track` 加 `role="img"`（JS 每关更新的「n of 3 stars on track」从此会被读出，而不是读 ★☆ 符号），`div.jam-stop` 加 `role="group"`；birdpal/index.html 三个装单词按钮的 `div.chips` 加 `role="group"`。html-validate 对这 4 页的 aria-label-misuse 从 7 条归零。tests/quality.test.js 新增回归测试：遍历 sitemap 全部页面，div/span/strong/p 等通用元素带 aria-label 必须同时带 role，并锁定这 7 处写法（撤掉修复测试会红，已验证）。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。Playwright 375px 实测 4 页宽 375 无横向溢出、无 JS 报错、无站内 404，无障碍树里 score-grid 读作 group "Game score"、jam-track 读作 img "3 of 3 stars on track"。61 个测试全过。PR 号见 claude/daily-2026-12-19 合并记录。
- 没做的候选：
  1. parking-jam.js 运行时生成的 5 个停车位 `<div aria-label="Bay n: empty">` 同样没有 role（读屏忽略），要改 JS 并升 `parking-jam.js?v=`，留到下次。
  2. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com/etsy.com 核实外链）。

## 2026-12-20
- 改了什么（修坏掉的东西：接着 12-19 的候选 1）：parking-jam.js 每关运行时生成的 5 个停车位 `<div class="bay">` 带 `aria-label`（"Bay n: empty" / "Bay n: red car, 2 of 4 passengers"）但没有 role，读屏软件按规范忽略，等于这些标签从来没读出来过（12-19 只修了静态 HTML 里的 7 处，JS 生成的这 5 个漏了）。在 `bay.className` 之后加一行 `bay.setAttribute("role", "img")`，`parking-jam.js?v=` 从 5 升到 6。tests/quality.test.js 新增回归测试：锁定 bay 的 role=img 写法与 JS 版本号（撤掉修复测试会红，已验证）。Playwright 375px 实测：5 个停车位无障碍树读作 img "Bay 1: empty" … "Bay 5: empty"，页面宽 375 无横向溢出、无 JS 报错、无站内 404。62 个测试全过。PR 号见 claude/daily-2026-12-20 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com/etsy.com 核实外链）。
  2. about.html 的 Etsy 行内链接只有「Etsy」一个词、31×20px，是否改成按钮式入口由老板定。

## 2026-12-21
- 改了什么（修坏掉的东西：导航第 1 项 Daily Chinese 页把样式和字体链接放在 `<body>` 里）：全站 25 个 sitemap 页面 Playwright 375px 扫描（无横向溢出、无死链、无站内 404、无 JS 报错、无图片缺 alt、无 target=_blank 漏 noopener）+ html-validate 逐页校验，剩下的唯一结构错误是 chinese/index.html 把 Google Fonts 的 `<link rel="preconnect">`、`<link rel="stylesheet">` 和两个大 `<style>` 块（约 400 行）放在 `<body>` 开头而不是 `<head>` 里：校验器报 2 条「`<style>` not permitted under `<body>`」，而且 `preconnect` 写在 body 里几乎没用（浏览器解析到它时已经在请求字体了）。把这 409 行整体移到 `</head>` 之前（顺序不变，层叠顺序不变）。Playwright 改前改后对比：body/.wrap/header/h1/.seal/.toast/button 的字体、颜色、背景、内边距、高度完全一致，styleSheets 仍是 4 个，页面宽 375 无横向溢出，无 JS 报错，无 <44px 按钮；html-validate 对该页的结构错误归零。tests/quality.test.js 新增回归测试：遍历 sitemap 全部页面，`<body>` 内（排除 `<script>` 模板字符串）不得出现 `<style>` 或 stylesheet/preconnect `<link>`，并锁定 chinese/ 的 head 里有 preconnect、字体样式表和 3 个 style 块（撤掉修复测试会红，已验证）。纯 HTML + 测试改动，未动 CSS/JS 文件，无需改 `?v=`。63 个测试全过。PR 号见 claude/daily-2026-12-21 合并记录。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com/etsy.com 核实外链）。
  2. about.html 的 Etsy 行内链接只有「Etsy」一个词、31×20px，是否改成按钮式入口由老板定；首页邮件订阅区仍隐藏，要等 `SITE_CONFIG.emailFormAction` 配好表单服务（需开账号，按规则不做）。

## 2026-12-22
- 改了什么（提升首页转化：去掉过期的季节性文案）：全站 25 个 sitemap 页面 Playwright 375px 复扫（无横向溢出、无 JS 报错、无 <44px 的非行内按钮）无新问题；首页 My Super Dad 书带里 12 月初加的 `A Christmas gift for kids.` 今天（12-22）起已不成立——现在下单的纸书很难圣诞前送达，12-25 之后这句直接过期，首页会显得没人维护。改成常青的 `A gift for kids who love comics.`，价格、按钮、Amazon `dp/B0HPM4S3K6` 链接未动。tests/quality.test.js 新增回归测试：书带内不得出现 Christmas / holiday gift / stocking / Black Friday / Cyber Monday 等日历词，并锁定新文案与 Amazon 链接（撤掉修复测试会红，已验证）。纯 HTML + 测试改动，未动 CSS/JS，无需改 `?v=`。Playwright 375px：页面宽 375、无 JS 报错、Buy on Amazon 按钮 177×55。64 个测试全过。PR #106，已 squash 合并。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com/etsy.com 核实外链）。
  2. trace.js（首页旧版描「学」字脚本）仍无任何页面引用，属死文件；按规则不删文件，老板点头后可删。

## 2026-12-23
- 改了什么（修坏掉的东西：3 个按钮没有无障碍名称）：html-validate 复扫 25 个 sitemap 页面，vet-game.html 与 vetgame/index.html 各报 41 条 `<button> must have accessible text`，逐个核对：其余都是 JS 在 render() 里填文字的按钮（假阳性），唯独照护室的 3 个宠物切换按钮 `#vpetTab0–2` 内容只有 `<img alt="">`，JS 也从不给它们文字，读屏软件读到的是没有名字的「按钮」。在 render() 的 tab 循环里加 `setAttribute('aria-label', L(PETS[i].names)[care.name[i]] + (isCured(i) ? '' : ' 🔒'))`，名字随改名和中/EN/ES 切换同步，未解锁的带 🔒 与视觉一致。`vet-game.js?v=` 10→11（两页），vetgame/sw.js 缓存列表同步并 `vetgame-v6→v7` 让已安装的 PWA 重新拉取。tests/quality.test.js 新增回归测试：锁定该写法、3 个 icon-only tab、两页的 js 版本号与 sw 缓存名（撤掉修复测试会红，已验证）。Playwright 375px 两页实测（种入已治好 2 只的进度后）：无障碍树读作 button "栗子" / "团子" / "花生 🔒"，切 EN 为 Chestnut / Mochi / Peanut 🔒，改名后同步变 Bramble；无 JS 报错、无站内 404。65 个测试全过。PR #107，已 squash 合并。
- 没做的候选：
  1. vetgame/index.html 照护室切到 EN 后 375px 横向溢出到 388px（`.care-top` 内宠物 tab + 名牌挤不下；vet-game.html 同一屏不溢出），改前后都如此，属旧问题，要动 vet-game.css 并升 `?v=` 和 sw 缓存，留到下次；同屏 3 个宠物 tab 高只有 42px（<44px），之前扫描没抓到是因为未治好宠物时 tab 不显示。
  2. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换。

## 2026-12-24
- 改了什么（修坏掉的东西：照护室手机横向溢出 + 按钮不足 44px）：昨天候选 1 复现实测——Playwright 375px 种入 3 只已治好的进度后，vetgame/index.html 照护室切 EN 页面宽 388px、ES 381px（`.care-top` 里 3 个宠物 tab + 名牌 + 5 颗爱心挤不下，`.hearts` 又是 `white-space:nowrap`），vet-game.html 同屏虽然 scrollWidth 仍 375 但爱心右边缘到 416px 被卡片裁掉看不见；中文下名牌的「✎」被挤到第二行。改动只有 `vet-game.css` 两行：`.care-top` 加 `flex-wrap:wrap`（放不下时名牌/爱心换到第二行，爱心靠右），`.pet-tab` 高 42→44px（点击区达标）。`vet-game.css?v=12→13`（两页 + sw.js shell 列表），`vetgame-v7→v8` 让已安装的 PWA 重新拉取。tests/quality.test.js 新增回归测试：锁定 flex-wrap、tab 高度 ≥44、两页 css 版本号与 sw 缓存名（撤掉修复测试会红，已验证）。改后 Playwright 375px 两页 × zh/EN/ES：scrollWidth 全部 375，pet-tab 高 44，爱心完整可见，无 JS 报错。66 个测试全过。PR #108，已 squash 合并。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com/etsy.com 核实外链）。
  2. 首页邮件订阅区仍隐藏，要等 `SITE_CONFIG.emailFormAction` 配好表单服务（需开账号，按规则不做）。

## 2026-12-25
- 改了什么（修坏掉的东西：404 页在子目录路径下无样式、两个按钮都是死链）：全站 25 个 sitemap 页面 Playwright 375px 复扫（无横向溢出、无死链、无站内 404、无 JS 报错、无 <44px 的非行内按钮）无新问题，转去查 sitemap 之外的 404.html。GitHub Pages 把 404.html 的内容原样返回在任何不存在的地址上，而这个页用的是相对路径（`styles.css`、`index.html`、`lesson.html`），所以只要缺失的地址在子目录里（如 `/birdpal/x`、`/practice/old/page`、`/go/xyz`），3 个样式表都会 404（页面退成 Times New Roman、按钮只有 17px 高），「Go Home」指向 `/go/index.html` 这种又不存在的地址——两个按钮全是死链；根目录的 `/nope.html` 才正常。用 Playwright 模拟 Pages 的 404 行为复现后，把 404.html 里全部链接改成根绝对路径（`/styles.css?v=…`、`/`、`/lesson.html`），并补上该页一直缺的 `<link rel="icon" href="/favicon.svg">`（12-12/12-16 修图标时只覆盖了 sitemap 内页面）。没动 CSS/JS 文件，无需升 `?v=`。tests/quality.test.js 新增回归测试：404.html 的所有 href/src 必须是根绝对路径且指向真实文件、图标存在、styles.css 版本号与首页一致（改回相对路径测试会红，已验证）。改后 4 个路径实测：3 个样式表全部加载、按钮 50px 高、Go Home → `/`、Open the Lesson → `/lesson.html`、图标解析到 /favicon.svg。67 个测试全过。PR #109，已 squash 合并。
- 没做的候选：
  1. 404.html 的文案「The lesson and game are still here」+「Open the Lesson」仍是 11-05 改版前的旧定位（现在首页主推 Daily Chinese / Printables），按钮是否改成导航四项由老板定。
  2. chinese/ 课文里逐字点击显示拼音的按钮宽只有 26px（字宽），属阅读流设计，加宽会破坏句子排版，不动；两本小说的亚马逊链接仍是搜索页，等老板给 ASIN。

## 2026-12-26
- 改了什么（修坏掉的东西：接着 12-25 的候选 1，404 页文案仍是改版前的定位）：全站 25 个 sitemap 页面 67 个测试复跑全过，无新问题；404.html 的正文 `The lesson and game are still here.` 和第二个按钮 `Open the Lesson`（→ /lesson.html）仍是 11-05 改版前「一节数学课 + 游戏」的定位，和同页 meta description（Head home for Daily Chinese or the kids' printables）、首页主 CTA（Start Daily Chinese）自相矛盾——走错路的访客被引到一个首页/导航都不再主推的旧课页。改成 `Daily Chinese and the kids' printables are still here.`，第二个按钮改为 `Start Daily Chinese` → `/chinese/`（导航第 1 项，与首页主 CTA 一致；没有新编内容）。tests/quality.test.js 回归测试同步：锁定新文案与 /chinese/ 链接，禁止旧文案回流（撤掉修复测试会红，已验证）。纯 HTML + 测试改动，未动 CSS/JS，无需升 `?v=`。Playwright 模拟 Pages 在 /birdpal/nope 返回 404.html：375px 宽 375 无横向溢出，两按钮 351×50，/ 与 /chinese/ 均 200，无 JS 报错、无站内 404。67 个测试全过。PR #110，已 squash 合并。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com/etsy.com 核实外链）。
  2. lesson.html 现在只剩首页/404 之外的零散入口，是否继续保留在 sitemap 由老板定；首页邮件订阅区仍隐藏，要等 `SITE_CONFIG.emailFormAction` 配好表单服务（需开账号，按规则不做）。

## 2026-12-27
- 今天无需改动。全站 25 个 sitemap 页面复扫：`node --test` 67 个测试全过；静态扫描全部 .html 的内部 href/src 无死链（只有 go/ 下 8 个已下线、noindex、robots Disallow 的联盟跳转桩仍是 `__AFFILIATE_URL__` 占位，无任何页面引用，属已知待老板批准的事项）；sitemap 25 条全部有文件、无 noindex、canonical 与 sitemap 一致；og:image / canonical 的绝对 URL 全部对应真实文件；CSS/JS `?v=` 全站一致（styles 20261211a、motion 20261116a、anime 20261116b、vet-game 13/11、parking-jam 6）；Playwright 375px：无横向溢出、无 JS 报错（仅容器屏蔽 cdnjs/jsdelivr/fonts 的外链加载失败）、无站内 404、无 <44px 的非行内按钮、无图片缺 alt、`target=_blank` 全带 noopener、无重复 id、无指向不存在锚点的 `#` 链接、无无名按钮；首页数字核对：Parking Jam「60 levels」= parking-jam.js `MAX_LEVEL = 60`，每日中文「1,000 characters in 90 days」与 chinese/index.html 一致；首页/Printables 无过季文案（chinese/ 的圣诞页是按日期自动切换的数据，Jan 4 后自动结束）。没有一件值得单独改的小事，不为改而改。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com/etsy.com 核实外链与 $1.99 价格）。
  2. 首页邮件订阅区仍隐藏，要等 `SITE_CONFIG.emailFormAction` 配好表单服务（需开账号，按规则不做）；trace.js 仍是无引用的死文件，老板点头后可删。

## 2026-12-28
- 今天无需改动。`node --test` 67 个测试全过；在昨天全站复扫的基础上今天重点核对「转化链路」的事实一致性：首页 / Printables / product / about / projects / 页脚的 Etsy 店铺链接全部指向 `etsy.com/shop/PhoebieCreates`，3 个具体 listing 链接（tracing、×11、speed-math）与 Printables 页的 $1.99 标价、首页「Full packs are $1.99」、product.html 侧栏「$1.99 each」一致；免费样页文件实测存在且页数与文案一致（Phoebie-Free-Sample-Page.pdf 1 页 = 「one PDF page」，double-half-try-it-sheet.pdf 2 页 = 「2 pages, free」，Thanksgiving 迷你包 3 页 = 「3 pages」）；My Super Dad 的 Amazon `dp/B0HPM4S3K6` 链接四处一致；邮件订阅区在 `emailFormAction` 为空时正确隐藏（common.js），newsletter.html 已 noindex + 跳转首页。唯一考虑过的改动是 Printables 页价格说明里「Also free: the Thanksgiving math & 中文 mini-pack」在 12 月底略显过季，但它仍属实（免费、可玩可打印），且是该页面通往这个 sitemap 页的唯一站内入口（tests 也锁定了这条链接），删掉会让页面变孤儿，不值得为改而改。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换；Etsy 3 个 listing 链接容器无法打开核实是否仍在售（WebFetch 需老板授权）。
  2. product.html（Double & half，在 sitemap、可索引）目前没有任何站内页面链接到它，只能靠搜索引擎进入；要不要在 Printables 页加一个入口或把它移出 sitemap，由老板定。

## 2026-12-29
- 改了什么（修坏掉的东西 + 转化：接着 12-28 的候选 2）：product.html（Double & half，在 sitemap、可索引、带免费 2 页样页 + 两个 Etsy 按钮）全站没有任何页面链接到它，只能靠搜索引擎进入——一个带免费样页→Etsy 链路的页面被白白晾着。在 Printables 页价格说明的「Also free」那句里加上 `double & half multiplication sample`（→ product.html，「2 pages for grades 4 to 5」与该页侧栏「Sample 2 pages, free」及 PDF 实际页数一致），放在 Thanksgiving 迷你包前面。没有新页面、新文件、新编内容；纯 HTML + 测试改动，未动 CSS/JS，无需升 `?v=`。tests/quality.test.js 新增回归测试：Printables 必须链接 product.html 且文案写明 2 pages，样页 PDF 存在，product.html 链接该 PDF（撤掉改动测试会红，已验证）。Playwright 375px：Printables 无横向溢出（scrollWidth 375）、点击新链接到达 product.html（h1 Double & half multiplication）、样页 PDF 200、无 JS 报错；新链接是正文行内文字链接（和同句 Thanksgiving 链接一样），不适用 44px 按钮规则。68 个测试全过。PR #113。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换；Etsy 3 个 listing 链接容器无法打开核实是否仍在售。
  2. 首页邮件订阅区仍隐藏，要等 `SITE_CONFIG.emailFormAction` 配好表单服务（需开账号，按规则不做）；trace.js 仍是无引用的死文件，老板点头后可删。

## 2026-12-30
- 今天无需改动。`node --test` 68 个测试全过；主分支今天凌晨新增了 chinese/ 的「元旦中文」打印页（Days 33–38 = Dec 30 – Jan 4，commit d1b0f19，不是每日小改动的产出），重点核对了这份新内容：Playwright 在 chinese/ 打印页签渲染第 33 天，`.page.ny` 正常生成（第 33 天 · 元旦中文 · Lessons 1–22，A 元旦词语 4 词描红、B 元旦来源短文 + 判断题、C 2027 日历 + 「已认识 367 / 1000 字」进度条），日期号为红色 #c8102e，无 JS 报错，375px 页面宽 375 无横向溢出；短文事实核对：元旦 = 一月一日、"元"=开始、"旦"=早晨、农历正月初一 = 春节，均正确；答案行 1 × 2 √ 3 一、一 与题目一致。全站 25 个 sitemap 页面 375px 复扫：无横向溢出、无 JS 报错、无站内 404、无 <44px 的非行内按钮、无图片缺 alt、无指向不存在锚点的 `#` 链接；首页 Etsy 店铺 / 3 个 listing / Amazon `dp/B0HPM4S3K6` 链接与 12-28 核对结果一致未变。没有一件值得单独改的小事，不为改而改。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com/etsy.com 核实外链）。
  2. 首页邮件订阅区仍隐藏，要等 `SITE_CONFIG.emailFormAction` 配好表单服务（需开账号，按规则不做）；trace.js 仍是无引用的死文件，老板点头后可删。

## 2026-12-31
- 今天无需改动。`node --test` 68 个测试全过；全站 25 个 sitemap 页面 Playwright 375px 复扫：无横向溢出（scrollWidth 全部 375）、无 JS 报错（仅容器屏蔽 cdnjs/jsdelivr/fonts 的外链加载失败）、无站内 404、无 <44px 的非行内按钮、无图片缺 alt；25 个页面的 `<title>` / meta description 全部唯一、无空值；首页 / Printables / About / Projects 无过季文案（Printables 的 Thanksgiving 迷你包仍属实且是该页唯一站内入口，维持 12-28 的判断）；`common.js` 18 处引用一致，CSS/JS `?v=` 与 12-27 核对结果一致未变。唯一考虑过的改动是页脚 `© 2026 The Wang family`（11 个共用页脚的页面硬编码年份）——明天 1 月 1 日起就会变成过期年份，让访客以为站点没人维护；但今天仍是 2026 年，提前改成 2027 反而是错的，所以留给明天（1 月 1 日）的运行做：把 11 处 `© 2026` 改成 `© 2026–2027` 并加回归测试锁定，纯 HTML 改动无需升 `?v=`。不为改而改。
- 没做的候选：
  1. 页脚 `© 2026` 的年份翻新（明天 1 月 1 日做，见上）。
  2. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换；首页邮件订阅区仍隐藏，要等 `SITE_CONFIG.emailFormAction` 配好表单服务（需开账号，按规则不做）。

## 2027-01-01
- 改了什么（修坏掉的东西：按 12-31 的候选 1，页脚年份过期）：今天起共用页脚硬编码的 `© 2026 The Wang family` 成了过期年份，访客会以为站点没人维护。实际核对是 18 个页面有这个页脚（12-31 写的「11 个」不准确），全部改成 `© 2026–2027 The Wang family`，其余文字、链接未动；全站其他「2026」只有 practice/ 的历史复习日期数据和 birdpal/privacy 的「更新日期」，都属实不改。纯 HTML + 测试改动，未动 CSS/JS，无需升 `?v=`。tests/quality.test.js 新增回归测试：18 个带 `.legal-note` 的页面必须写 `© 2026–<当前年份>`、禁止单年份旧写法（把 index.html 改回去测试会红，已验证）。Playwright 375px 抽查 index / about / privacy：scrollWidth 375、页脚文字正确、无 JS 报错。69 个测试全过。PR #116。
- 没做的候选：
  1. 两本小说的亚马逊链接仍是搜索页（`/s?k=…`），等老板给 ASIN/链接再换（容器无法访问 amazon.com/etsy.com 核实外链）。
  2. 首页邮件订阅区仍隐藏，要等 `SITE_CONFIG.emailFormAction` 配好表单服务（需开账号，按规则不做）；trace.js 仍是无引用的死文件，老板点头后可删。
