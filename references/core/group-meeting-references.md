# 组会PPT调研与样例

## 网上的具体问题

下面是用户反馈、教程作者的实例和单次实测，用来识别可修正的页面问题。

| 读者看到的问题 | 调研来源 |
| --- | --- |
| 已有参考稿，GPT仍给内容加侧色条、圆角卡片和描边框。不同主题反复用标题、三条要点和底部青色条。 | [GPT用户原帖](https://www.reddit.com/r/ChatGPT/comments/1v0ywuy/56_best_pptslide_guidance/) · [ChatGPT成品截图与实测](https://www.pageon.ai/blog/chatgpt-presentation) |
| 模型把材料填到一个看似合适的模板里，具体内容应怎样展示没有得到处理。WPS社区的实测还指出，死套模板会导致默认配图与正文脱节，自拟大纲会出现过度文艺的目录标题和拗口的行文。 | [V2EX使用者讨论](https://v2ex.com/t/1211441) · [WPS社区同题实测](https://bbs.wps.cn/topic/88816) |
| 页面三等分、框套框、标题只是「概述」，溢出后靠自动缩字体。把不同任务做成大小相同的卡片，会让配角和证据争夺注意力。 | [GitCode场景设计文章](https://blog.gitcode.com/98c068a9c3a55c814086e4531fe4cd8c.html) · [dislop公开规则中的幻灯片案例](https://dislop.com/zh/) · [Academic PPT Design项目原文](https://github.com/hanekawaichi37/academic-ppt-design-skill) |
| 内容有了，导出后的文字仍会叠在一起。CSDN的操作示例强调核对字号和溢出，也提醒核对计划、试点、结果的措辞。 | [技术栈的ChatGPT等工具对照](https://jishuzhan.net/article/2104769179513270274) · [CSDN可编辑初稿示例](https://blog.csdn.net/cookies404/article/details/171254778) |
| 一再用「近年来，随着……」起头，再接一个模块图和三条要点。学术论坛的听众也提到同几种句式在一套稿里反复出现、配图不反映真实材料。 | [中文学术PPT实操博文第4.2节](https://codechina.net/article/weixin_29071809/405369) · [学术听众原帖](https://www.reddit.com/r/academia/comments/1yczi3j/ai_has_made_presentations_insufferable/) |
| 自动配图容易风格不统一。B站也有独立的制作教学，讲组图、重做坐标轴和局部放大，对应原始证据在汇报中的呈现。 | [B站配图实验视频简介](https://www.bilibili.com/video/BV1kguN6VExa/) · [B站PPT绘图技巧分集](https://www.bilibili.com/video/BV1m34y1S7yZ/) · [B站组会多图排版](https://www.bilibili.com/video/BV1Ma5ez8EeR/) |

「诡绿」是本用户指出的ACAD_humanlikePPT配色问题。公开案例还涉及青色条、蓝紫渐变和荧光，具体到成品先检查色彩有没有稳定的用途。现有蓝灰默认见[制作规范](group-meeting-style.md#配色沿用原模板的灰蓝基调)。

## 可对照的学术原稿和模板

| 参考 | 值得借鉴的页面细节 |
| --- | --- |
| [Stanford REFORM《Edge of Stability》原稿第18至20页](https://anaymehrotra.com/REFORM-reading-group/assets/EOS.pdf#page=18) | 保持左边的条件、右边的函数与下方公式不动，连续推进轨迹，从初始点讲到收敛与发散。可用来检查同一机制跨页时有没有无谓重排。 |
| [Michelle Kehs的Penn State研究报告第7至12页](https://writing.engr.psu.edu/slide_handouts/michelle_kehs.pdf#page=7) | 控制流程和结果使用不同构图。第10页把两个结果值贴到对应曲线旁，第11页就地圈出失稳段，第12页在图旁交代真实风速和初始估计。可用来检查图注是否真的指向证据。 |
| [Kathryn Kirsch的Penn State研究报告第5至8页](https://writing.engr.psu.edu/slide_handouts/kathryn_kirsch.pdf#page=5) | 方法页根据证据有两图、三栏和错位双图。第7页的三栏实际比较三种测量手段，图下说明各自能提供什么信息。同行对照有充分理由采用平行布局。 |
| [科大TeX用户组的USTC Beamer样稿](https://cn.overleaf.com/latex/templates/ustc-presentation-slash-beamer-template/rvpmgprgfhmr.pdf) | 第4至6页可借鉴固定页眉和当前章节、子节的强调，第10页可看条件文字与公式的间距。样稿的图文内容较少，适合参考母版和导航。 |
| [广西大学ACIP日常汇报模板](https://acip.gxu.edu.cn/info/1232/1235.htm) | 可下载的PPTX设有封面、目录、内容、结论和结束页。源文件正文含通用占位和价格示例，参考价值主要在外层结构。 |
| [国科大及微电子所风格的社区模板](https://github.com/RoxyXu151/slidev-theme-ucas/blob/main/README.md#九种风格) · [中科大S4Plus阅读组会原稿目录](https://s4plus.ustc.edu.cn/2023/0209/c15378a641937/page.htm) | 前者有作者提供的可查看版式和第27页起的微电子所样式，后者列出真实论文分享及配套精读报告，可按主题找参考。 |
| [ACN 2026《Onix》第4页与第15页](https://acn-2026.github.io/slides/4_Onix.pdf#page=4) | 第4页用蓝色小标题组织控制平面与数据平面，文字和机制图对应。第15页用深蓝表头整理密集字段。 |
| [ACN 2026《Dionysus》第15页](https://acn-2026.github.io/slides/6_Dionysus.pdf#page=15) | 导航的当前项与内容分组有独立的视觉作用。不同实验或讨论沿清楚的边界组织。 |
| [ACN 2026《QUIC》第15页](https://acn-2026.github.io/slides/9_QUIC.pdf#page=15) | 暖色页标题、蓝色次标题和正文形成清楚的读序，同一机制的图和说明置于同组。 |

## 用于决定如何改一页的指导材料

- MIT的前后对照包含原图改标、提取相关子图和用已知数据重画。具体版式先考虑听众要读哪组数据，再决定需要哪些标签。 [MIT《From Paper to Presentation》](https://mitcommlab.mit.edu/cee/2024/01/15/redesigning-existing-figures-for-slides/)
- 组会既可讲论文，也可讲工作进展。论文分享可从问题和方法讲到实验和讨论。进展汇报用真实工作、结果和卡点组织讲解。 [Harvard DMAI读书会](https://zitniklab.hms.harvard.edu/DMAI/) · [西北工业大学组会安排](https://bionics.nwpu.edu.cn/info/1001/1121.htm)
- 核查每张内容页是否让听众先看到关键陈述和足够的证据，以及图、字、轴标签能否从远处读清。需要更长的推导时安排连续页面。 [MIT演示指南](https://mitcommlab.mit.edu/eecs/commkit/policy-presentation/) · [Garner和Alley原始研究](https://writing.engr.psu.edu/ae_comprehension.pdf) · [PLOS幻灯片制作实例](https://doi.org/10.1371/journal.pcbi.1009554)
