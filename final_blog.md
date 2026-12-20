# 轻舟未晚：我的软工补课记

> 2026 秋软件工程与软件工程实践 · 个人总结（含前四次作业补交作品集）  
> 姓名：越长智　学号：102402143　专业：数据科学与大数据技术（2024级）  
> 课程：[H202601 软件工程与软件工程实践](https://edu.cnblogs.com/campus/fzu/2026-01SoftwareEngineeringandSoftwareEngineeringPractice)  
> 个人总结作业：[软件工程2026秋——个人总结作业](https://edu.cnblogs.com/campus/fzu/2026-01SoftwareEngineeringandSoftwareEngineeringPractice/homework/16805)  
> 团队：福大智联（第七组）· 研英智学 · 考研英语领域 Agent

![封面](https://cdn.jsdelivr.net/gh/YCZ99/sw-engineering-makeup@main/cover.png)

## 先如实说明

前四次作业，我没有在各自的截止时间前完成。这是我的责任，不是课程的问题，也不能简单归咎于时间不够。学期末，老师提醒只有交到系统里的作业才算分，而那时前四次作业的提交口已经关闭。我不想让这门课的记录停在这里，所以在准备个人总结的同时，把前四次作业重新补做了一遍，并把它们放在本文末尾的“补交作品集”里。

如果要说当时的具体情况：新学期我**延迟返校了一个月**。回校时，课程和作业已经向前推进，我没有及时把落下的内容补起来。这是我当时没有按时完成的一个现实原因，但它不能抵消“没有按时交”这个事实，责任仍然在我。

**是否计入成绩，我尊重老师和助教的判定。** 我能做的是把补做的过程写真实：哪些代码真的跑过、哪些测试真的通过、哪些图是真实的运行截图、哪些地方仍然不足。下面先按要求完成个人总结，再附上四次作业的补交材料。

完整代码、测试、截图和提交记录索引：https://github.com/YCZ99/sw-engineering-makeup

---

## 写在前面：我的学习背景

我来自内蒙古，从小就读于蒙古族民族学校。我的语文课学的是蒙古语文，其他科目的教材、课堂和高考也都使用蒙古语。2023 年，我参加内蒙古自治区普通高校招生全国统一考试（蒙授理科）；按当时的录取安排，我进入福州大学民族预科班读了一年。2024 年预科结业后，我通过选专业进入本科一年级，所以现在的身份是 **2024 级数据科学与大数据技术专业本科生（大三）**，而高考是 2023 年参加的。这个时间差不是留级或复读，而是民族预科班的一年。

![2023 年内蒙古高考准考证（原图）](https://cdn.jsdelivr.net/gh/YCZ99/sw-engineering-makeup@main/screenshots/gaokao_ticket.png)

上大学之后，我面对的是从未接触过的普通话教材，起初在教材阅读、专业术语、课堂表达和作业书写上都很吃力。这种落差是真实存在的，我不想把它说成“很快就适应了”。它是我前四次作业没有跟上的背景之一，但不是理由：作业没交，责任在我；我应该更早向老师、助教和同学求助，而不是拖到学期末。

特别想感谢 **刘敏榕老师**。她是福州大学马克思主义学院教授、研究馆员，福建省民族学生教育管理服务研究基地执行主任，刘敏榕工作室负责人；早年在福州大学图书馆任职，是情报学硕士生导师。刘老师为我们这些民族地区的孩子争取到了很多课外专职老师补习和学业关怀的机会。对我们来说，这些不是“额外照顾”，而是能跟上课堂、敢去问问题、敢在专业里继续走下去的具体支持。

---

## 一、学期回顾

### 1.1 回顾你对于软件工程课程的想象

开学时，我以为软件工程就是“把代码写出来”。第一个月我甚至觉得，自己以前做过一些课程项目，应该不会太吃力。一个学期下来，我最大的变化是：我不再把“代码能跑”当成“事情做完”。

这门课真正要求的是另一套东西：先把需求和范围说清楚，再画原型、定流程；写代码时把规则和界面分开；做完功能要有测试，改完代码要能回归；提交要有记录，文档要让别人能照着跑。**这些事情单独看都不难，难的是每次都做，而且要在截止日期前做完。**

达到的部分：通过这次补做，我第一次完整地走了一遍“提示词/接口 → 小游戏 → 需求与原型 → Web 实现与单元测试”的流程，五关游戏和失物招领应用都是真实可运行的，测试和截图也是真实的。

没有达到的部分：我没有跟上课程节奏，前四次作业没有按时完成，团队项目的投入也没有达到自己的预期。原因主要是前期拖延、时间估计过于乐观；再加上我从蒙古语授课转入普通话教材，教材阅读、专业术语和课堂表达都需要时间适应，遇到困难时也没有及时向老师和助教求助。这些都不是不交作业的理由，但确实是我这学期真实遇到的困难；责任在我，它是我这门课最需要记住的教训。

### 1.2 回顾你在这门课程中的投入与产出

**代码量：** 本次补做部分约 **7000 行**（含 Python、HTML/CSS/JavaScript、单元测试；不含 QUnit 等第三方库和截图文件）。此前的课程项目代码量我没有精确统计，加上团队项目本人负责的模块后，估计在本学期可达到一万行左右。（团队项目本人负责模块的代码量以团队记录为准；补做部分的统计不含第三方库和截图文件。）

**团队项目：** 我参与了 **研英智学 · 考研英语领域 Agent** 的设计与开发，承担 **Agent 组：领域知识库、提示词、工具开发与流程编排**。团队最终可运行版本的部署地址：**http://114.116.227.112:8000/**（2026-12-16 实测 HTTP 200）；代码仓库：https://github.com/H3HN/kaoyan-english-agent。

**各次作业花费的时间：**

| 作业 | 花费时间 |
| --- | --- |
| 第一次个人作业（补做） | 约 6.0 小时 |
| 第二次个人作业（补做） | 约 6.6 小时 |
| 第一次结对作业（补做） | 约 4.0 小时 |
| 第二次结对作业（补做） | 约 6.0 小时 |
| 第一次团队作业 | 约 5 小时 |
| 第二次团队作业 | 约 4 小时 |
| 现场编程作业 | 约 4 小时 |
| 第三次团队作业（alpha 冲刺） | 约 12 小时 |
| 第四次团队作业（beta 冲刺） | 约 14 小时 |

| 累计时间 | 实际周均时间 | 预计周均时间 |
| --- | --- | --- |
| 约 62 小时 | 约 3.9 小时 | 约 6 小时 |

> （按 16 周计；补做四门为本次补做期间的实际记录，团队作业时间为个人回估，可能与实际有出入。）

补做四次的 22.6 小时里，游戏和失物招领 Web 应用的测试、截图和文档占了很大一部分。原以为“写完代码就结束了”，实际发现测试、截图、写 README 和把结果核对清楚，往往和写代码本身一样花时间。这次补做让我看到，测试、截图和文档不是“附加项”，而是交付的一部分；以后做计划会把它们单独算时间。

### 1.3 令你印象最深刻的是哪一次作业或哪一场答辩？

如果只能选一次，我选这次“补做四课”的经历。

最具体的时刻有三个：

1. **箭头游戏的测试初跑 18/21 通过、3 项失败。** 三项失败里，有两项是我的测试棋盘构造写错了方向关系，一项是 T06 点错了箭头。逐条对照规则修正后，21/21 通过。那一刻我意识到：测试失败不一定是代码错，也可能是我对规则的理解不够精确；但无论哪一种，都必须回到规则本身去核对。
2. **失物招领的“撤回—恢复”在真实 Chrome 里跑通。** 发布一条信息后，标记已找到、撤回、恢复发布，首页和“我的发布”的状态都跟着变；详情页里发布者操作和普通浏览者看到的内容也不一样。这个流程比“页面能打开”更接近一个真正能用的产品。
3. **Flux 提示词从 V1 到 V3 的修改。** 一开始只写“学生在图书馆读书”，结果很容易泛化；后来补上窗户、下午的自然光、木桌、书架、35mm 镜头、浅景深、抓拍感和“no text, no watermark”，才逐渐接近“像真的照片”。最终图像和调用记录见附一；如果指定 LoRA 不可用，日志中会如实记录实际使用的备用模型。

如果按原课程安排，我本应在九月的课堂上和同学一起做这些事。补做让我把它们补上了，但也让我更清楚：**错过的不只是提交时间，还有和老师、助教、同学当面讨论、被指出问题的机会。** 这是补做无法完全替代的。

当然，团队项目在 beta 冲刺完成 233 项测试、Docker 部署和云服务器上线，也是这学期很难忘的经历；但“最深刻”我还是选补做四课，因为它让我直面自己落下的部分。

---

## 二、总结收获

### 2.1 展开说说你的软工实践故事

**第一次补做：从“调一个 API”到“把一条链路走通”。**  
第一次个人作业要求用 Hugging Face 的 Flux 模型生成真实感图像，并结合前端实现交互生成。真正做起来，难点不只在写一个输入框：Token 不能写进代码，要放在服务端环境变量；接口可能因为模型、网络或代理不可用而失败；前端要显示加载、成功和错误状态；每次调用要记录模型、端点、HTTP 状态、耗时和尝试过程。提示词也不是“越写越长”就越好，而是要把主体、环境、光线、镜头和排除项说清楚。最终的调用记录和生成图像见附一；这一步的具体模型和端点以日志为准。

**第二次补做：规则、界面和测试要分开。**  
第二次个人作业的箭头游戏看起来简单，真正写起来要处理方向、边界、阻挡、动画、失误、撤销、提示和自动通关。我把“能不能飞出”的判断放进 `core.py`，把 Tkinter 界面放在 `ui.py`，这样路径检测和关卡可解性可以直接用测试验证。AI 编码助手能很快生成界面和测试骨架，但关卡是否真的可解、测试棋盘是否写对、动画参数是否自然，仍然要我自己运行和判断。

**第三次补做：先做减法，再谈功能。**  
第一次结对作业的题目是“校园失物招领”。一开始很容易想加聊天、地图、实名认证、消息通知，但题目明确说这些不是本次重点。把范围收回到“发布、浏览、搜索、详情、联系和状态更新”后，流程反而清楚了：失主和拾获者需要的是被看见、被搜到、被联系上，而不是一个功能很多的“大平台”。本次补做先用 HTML/CSS/JS 做出可点击原型，之后又把六屏移动端页面导入墨刀，得到一个可分享的墨刀原型工程；HTML 原型与最终 Web 实现共用一套设计。墨刀的 HTML 导入把整页作为组件，页面跳转主要由 HTML 原型承载，这一点我在附三中如实说明。

**第四次补做：把状态流转和测试写扎实。**  
第二次结对作业要把原型变成能跑的 Web 应用。我把数据读写、搜索筛选、表单校验、状态流转做成纯函数，再用 QUnit 测试；把页面交互放在 `app.js`，用 `localStorage` 保存信息。最容易出错的地方不是“发布成功”，而是“发布之后”：联系方式在列表里要脱敏，详情页才完整展示；复制在 `file://` 下要能降级；发布者能标记已找到/已归还、撤回、恢复；撤回的信息不能出现在公开搜索里，但“我的发布”里还要能恢复。这些流程都在真实 Chrome 里一条条走通过。

**团队项目：** 我参与了福大智联（第七组）的“研英智学 · 考研英语领域 Agent”项目，在 Agent 组负责领域知识库、提示词、工具开发与流程编排：把词汇核验、真题检索、单词本写入、答题记录等动作组织成可复用工作流；设计输入输出字段、异常分支和模型调用失败时的降级策略；配合后端保存工具执行轨迹，便于复核 Agent 每一步引用了什么资料。团队在 beta 冲刺补齐了五步任务执行器、任务级测试、233 项测试、Docker 部署与云服务器上线，最终版本部署在 http://114.116.227.112:8000/，代码仓库为 https://github.com/H3HN/kaoyan-english-agent。这段经历让我第一次看到十几个人围绕同一个系统协作、从“能回答”走到“能完成一个任务、能回放、能上线”的过程，也让我更理解自己在 Agent 工具与流程编排上的兴趣。

**关于“补做”本身。**  
这四次作业原本有个人、有结对，本次我以个人补做完成，没有伪造搭档、PR 或别人的反馈；这是事实，也是遗憾。补做让我把技术上的债还了一部分，但团队协作、按时交付和及时沟通上的债，只能靠之后的学习去补。

**关于我的语言和学习节奏。**  
我从小接受蒙古语授课教育，大学才转到普通话教材。前半个学期，我读教材、记专业术语、在课堂上表达都比同学慢，也常常不好意思问。刘敏榕老师为我们争取的课外辅导和学业关怀，帮我把最难的适应期撑了过去。我写这段不是为了给没交作业找理由，而是希望老师理解：我的确有过一个比别人更长的适应期；同时我也清楚，遇到困难应该更早说、更早求助，而不是拖到最后。

### 2.2 介绍学习到的新技术或生产力工具以及它们给你带来了哪方面的帮助？

- **DeepSeek Harness / AIGC 编码助手**：能把界面骨架、测试用例和重复代码很快搭出来，也能帮助定位报错；但它生成的代码必须自己运行、读懂的，不能用“AI 说的”代替验证。
- **Hugging Face Inference Providers / Flux**：第一次实际调用文生图模型，理解了 token、provider 路由、模型可用性、额度限制、超时和失败重试；也认识到“模型效果”很大程度上取决于提示词和输入约束。
- **Tkinter 与 Canvas**：用标准库就能做出完整的桌面小游戏，理解了事件循环、Canvas 绘制、`after` 动画和状态机。
- **Chrome / Selenium**：用真实浏览器驱动页面、填写表单、点击状态按钮和截图，比只看代码更能发现真实的交互问题。
- **QUnit**：不需要 Node.js 和构建工具，直接在浏览器里跑纯函数测试；27 个测试、102 个断言让我第一次体会到“改完还能快速确认没坏”的安全感。
- **Flask 与 `localStorage`**：Flask 负责把 token 留在服务端，前端只通过本地接口生成；`localStorage` 让纯静态的失物招领应用可以保存信息，也让我理解了它的边界（换设备不同步、清除数据会丢失）。
- **Git / GitHub**：补做过程中按功能分多次提交，README、截图和代码一起管理；也让我看到“提交记录”本身就是工程过程的一部分。
- **Docker / 云服务器（团队项目）**：在团队项目里看到最终版本从本机跑通变成一台可访问的服务；也理解了部署、发布、验收和回滚是工程的一部分。
- **Markdown 与 PSP**：Markdown 用来写清楚结构和链接；PSP 让我看到自己对时间的估计经常偏乐观，尤其是测试、联调和文档。

### 2.3 技术之外，这门课程还给你带来了哪些方面的提升？

- **责任感**：前四次作业没交，责任在我。补做不是把时间倒回去，而是把该做的事补上；结果如何要接受老师和助教的判定。
- **时间管理**：以前我习惯把任务留到截止前，这次补做让我看见，测试、截图、文档和核对同样需要时间；以后会把它们单独估时。
- **诚实**：补交说明、AIGC 使用记录、测试失败和修正过程都如实写出来。与其把结果写得漂亮，不如让每一个结论都能被核对。
- **拆问题的习惯**：把“做一个游戏”拆成规则、关卡、界面、动画、测试；把“做一个失物招领”拆成数据、搜索、发布、详情、状态和测试；大问题变小之后，才知道下一步做什么。
- **沟通与求助**：我应该在更早的时候向老师、助教和同学求助，而不是等到截止后再补救。这门课让我看到，及时说清楚问题，比一个人硬扛更有效。
- **接受返工**：测试失败、页面交互不对、提示词不理想，都需要改。返工不可怕，可怕的是不知道为什么改。
- **面对语言环境的变化**：从蒙古语授课到普通话教材，阅读速度、专业术语和课堂表达都需要补。刘敏榕老师争取的课外辅导和学业关怀让我能撑过最难的部分；我也应该更早、更主动地求助。

### 2.4 如果还有什么想记录的或者想说的，就写在这儿吧！

这门课留给我最具体的一句话是：**不要把“补交”当成计划的一部分。** 我也曾觉得“还有时间”，但截止日期不会因为我的进度而推后。如果给下一届学弟学妹留一句话，我会说：把每个截止日期当成一次真实交付，早一点开始，遇到问题早一点问；不要等到学期末才发现，自己能用来补救的时间其实很少。

另外，补做也让我确认了一件事：我对 Agent 应用、数据与 AI 应用、后端开发和软件测试仍然有兴趣。我目前的规划是就业：先找一份与 Agent 或数据方向相关的实习，再根据实习岗位决定长期方向。具体以后要走数据开发、数据科学还是 Agent 应用，我还没有想得很深，但愿意从实习和真实项目里校准。我希望把这次补做当成一个起点，而不是一个终点。

---

## 三、致谢

感谢黄兆武老师和助教李怡涵、焦圣蒙。老师在课上反复强调“只有交到系统里才算分”“要留下可核对的记录”，当时听起来只是规则，等自己错过截止时间后才明白，这些规则背后是课程对“工程过程”的要求。谢谢老师愿意在学期末仍然给我们布置个人总结、让我有机会把这学期重新梳理一遍；也谢谢助教在课程中整理作业要求、提供材料。

感谢各位大学老师，特别是刘敏榕老师。您为我们民族地区的孩子争取课外辅导和学业关怀，让我在适应普通话教材的过程中不至于掉队；这些帮助我记在心里。也感谢我的父母，一直支持我读书、适应新的语言环境，也包容我在学习上的慢和焦虑。

感谢福大智联的队友，特别是组长黄俊翔和 Agent 组的同学。团队项目从需求、原型到 beta 上线，让我看到十几个人围绕同一个系统协作是什么样子；也谢谢大家在我补做个人作业期间的理解。

感谢在班级博客里公开分享作业的同学。补做时我参考了大家公开的作业格式和写作结构，这让我知道“一份合格的说明”应该包含哪些部分。也谢谢在群里回答问题、分享链接的同学；这些公开的材料让我少走了很多弯路。

感谢 DeepSeek 等 AI 工具。它们帮我节省了查语法、搭界面、写测试骨架的时间，也在我卡住时给出过思路；但我更感谢的是，它们让我意识到：**生成得越快，越需要自己检查。** 这次补做里，测试失败、关卡验证、状态流转和提示词调整，最后都是靠真实运行来确认的。

感谢在补做期间给过我建议和帮助的朋友与同学。谢谢你们在我补做期间给予我理解、建议和帮助。

最后，感谢这门课本身。它没有因为我的拖延而变得更容易，但它给了我一个机会，让我在学期末用四个真实的小项目，重新理解“软件工程”到底在要求什么。

这篇总结写到这里，补做的项目也告一段落。遗憾会留下，但我也把能补的补上了；接下来，我会把按时交付、及时沟通和认真测试变成习惯。

---

# 附：前四次作业补交作品集

> 以下四节是前四次作业的补交内容。每节保留原作业的课程/作业信息表、核心交付物、实现思路、AIGC 使用记录、测试结果和 PSP 等必要项目；完整代码、测试、截图和运行说明在对应 GitHub 仓库中。  
> **补交说明：** 四次作业均因个人原因未能在原截止时间前提交，现于 2026 年 12 月中旬补做，并作为个人总结的附录一并提交。所有运行截图均来自真实运行；所有 AIGC 使用记录来自本次补做过程；没有伪造搭档、PR、用户反馈或测试结果。

## 附一：第一次个人作业——Hugging Face Flux 图像生成、GitHub 个人主页与技能树

| 项目 | 内容 |
| --- | --- |
| 这个作业属于哪个课程 | [H202601 软件工程与软件工程实践](https://edu.cnblogs.com/campus/fzu/2026-01SoftwareEngineeringandSoftwareEngineeringPractice) |
| 这个作业要求在哪里 | [第一次个人作业](https://edu.cnblogs.com/campus/fzu/2026-01SoftwareEngineeringandSoftwareEngineeringPractice/homework/16716) |
| 这个作业的目标 | 通过搭建个人博客与 GitHub 主页、调用 Hugging Face API 生成图像，初步体验软件工程实践中的工具链使用与大模型能力 |
| 学号 | 102402143 |
| GitHub 个人主页 | https://github.com/YCZ99 |
| Flux 项目仓库 | https://github.com/YCZ99/flux-realism-studio |

### 1. 准备工作与环境

- 博客园：使用个人博客园账号，编辑器为 Markdown；班级与实名信息以课程后台为准；
- GitHub：使用个人 GitHub 账号；个人主页采用“与 GitHub ID 同名的仓库 + README”方案，见下方链接；
- Hugging Face：注册账号并创建 Read Token；Token 只放在服务端环境变量中，不写进代码、日志或仓库；该 Token 需要具备 Inference Providers 权限。我的账号没有 Inference Providers credits，所以实际成图走了同一个 Hugging Face 平台上的公开 Space 免费回退路径（详见下文）；
- 本地环境：Python 3.12 + Flask；Flask 负责调用 Hugging Face Inference Providers（fal-ai 路由），402 时回退到 Hugging Face 上公开的 DamarJati/FLUX.1-RealismLora Space（同一 XLabs LoRA）；前端负责提示词输入、生成状态展示、结果图和调用记录；
- 网络：本机访问 Hugging Face 需要代理；启动 Flask 前设置 `HF_PROXY=http://127.0.0.1:7890`，Token 只放在服务端环境变量 `HF_TOKEN` 中。Inference Providers 需要 pre-paid credits 或 PRO；账号没有 credits 时，后端自动回退到 HF Space（ZeroGPU 免费额度）。

**博客园 Markdown 编辑器后台截图：**

![博客园 Markdown 编辑器后台截图](https://cdn.jsdelivr.net/gh/YCZ99/sw-engineering-makeup@main/screenshots/editor.png)

### 2. Hugging Face API 调用与前端交互

**模型与端点：** 作业指定模型为 `XLabs-AI/flux-RealismLora`。2026-12 时，该模型在 `hf-inference` 已不再支持，但在 Hugging Face Inference Providers 的 `fal-ai` 路由仍然可用；后端优先通过 `fal-ai` 路由调用：

```text
POST https://router.huggingface.co/fal-ai/fal-ai/flux-lora
Authorization: Bearer $HF_TOKEN
Content-Type: application/json

{"prompt": "<prompt>", "loras": [{"path": "https://huggingface.co/XLabs-AI/flux-RealismLora/resolve/main/lora.safetensors", "scale": 1}]}
```

- provider 映射来自 Hugging Face Hub 的 `inferenceProviderMapping`：XLabs LoRA 对应 fal-ai 的 `fal-ai/flux-lora`，备用 `black-forest-labs/FLUX.1-dev` 对应 `fal-ai/flux/dev`；
- 如果指定模型返回非额度类错误，会尝试备用 FLUX.1-dev；
- 如果返回 401/403，会提示 Token/权限问题；如果返回 402（Inference Providers 没有 credits），后端进入免费回退：调用 Hugging Face 上公开的 `DamarJati/FLUX.1-RealismLora` Space（ZeroGPU 免费额度）。该 Space 源码加载 `black-forest-labs/FLUX.1-dev` + `XLabs-AI/flux-RealismLora`，是同一个 XLabs LoRA；它通过 Gradio queue API（`/gradio_api/queue/join` + `/gradio_api/queue/data`）调用；
- 页面和日志会明确显示 `provider: fal-ai`（402）和 `provider: hf-space`（200）两条尝试记录；
- **调用失败时的尝试记录也会保留**，不会把失败写成成功。

**前端：** 页面包含提示词输入、V1/V2/V3 三个提示词版本、模型选择、生成按钮、结果大图、下载、本次会话缩略图、调用记录和历史成功调用。Token 只在 Flask 服务端读取，前端只能看到“是否已配置”的布尔值。

**API 调用成功记录（含 402 → HF Space 回退）：**

![Flux Realism Studio 调用记录](https://cdn.jsdelivr.net/gh/YCZ99/flux-realism-studio@main/docs/screenshots/02_api_log.png)

真实返回日志节选（来自 `outputs/final_call.txt`）：

```text
状态: HTTP 200 · 图片已返回
请求 ID: req_ff77605be436
时间: 2026/12/20 13:36:23
模型（请求）: XLabs-AI/flux-RealismLora
模型（实际）: XLabs-AI/flux-RealismLora（Inference Providers 402 → 同一 XLabs LoRA 的 HF Space（DamarJati/FLUX.1-RealismLora））
提供方: HF Space · DamarJati/FLUX.1-RealismLora
端点: https://damarjati-flux-1-realismlora.hf.space/gradio_api/queue/join
耗时: 28.77 s
图片大小: 793.3 KB

尝试记录:
  1. XLabs-AI/flux-RealismLora
     https://router.huggingface.co/fal-ai/fal-ai/flux-lora
     HTTP 402 · 0.99 s
     provider: fal-ai
     {"error":"Purchase pre-paid credits to continue using Inference Providers. Alternatively, subscribe to PRO to get monthly included credits."}
  2. XLabs-AI/flux-RealismLora
     https://damarjati-flux-1-realismlora.hf.space/gradio_api/queue/join
     HTTP 200 · 27.79 s · 812372 bytes
     provider: hf-space
```

**最终生成图像：**

![最终生成图像](https://cdn.jsdelivr.net/gh/YCZ99/flux-realism-studio@main/outputs/final.png)

![Flux Realism Studio 成功界面](https://cdn.jsdelivr.net/gh/YCZ99/flux-realism-studio@main/docs/screenshots/01_studio.png)

**提示词设计思路与修改过程：**

| 版本 | 提示词 | 修改目的 |
| --- | --- | --- |
| V1 | `a Chinese college student reading a book in a library` | 先确认模型对“学生在图书馆读书”的默认理解 |
| V2 | `a candid photograph of a Chinese university student sitting by a window in a campus library, reading a paperback book, soft late-afternoon daylight, wooden table, blurred bookshelves in the background, natural colors, realistic skin texture` | 加入地点、窗户、自然光、桌面和背景，减少随机性 |
| V3 | `a candid photograph of a Chinese university student sitting by a window in a campus library, reading a paperback book, soft late-afternoon daylight coming through the window, slight dust in the air, natural skin texture, simple beige sweater, wooden table, blurred bookshelves in the background, 35mm lens, f/2.0, shallow depth of field, realistic colors, documentary photography style, no text, no watermark, no logo` | 把“真实”落到镜头、景深、抓拍感和排除项上 |

**操作步骤：**

1. 在 Hugging Face 的 Billing / Inference Providers 页面确认账号有 pre-paid credits 或 PRO 订阅（没有 credits 时后端会自动回退到同一 LoRA 的 HF Space 免费路径，详见上文）；
2. 在 Flask 启动前设置 `HF_TOKEN`（以及必要的 `HF_PROXY`）；
3. 打开 `http://127.0.0.1:5001`；
4. 选择或修改提示词版本，选择模型；
5. 点击“生成图像”，页面显示加载状态；
6. 模型返回图片后，页面显示结果图、模型、端点、HTTP 状态、耗时和尝试记录；
7. 在 `outputs/` 中保存最终图片和 `calls.jsonl`，用于博客和仓库展示。

**体验与心得：**

- 模型调用不是“一行代码”那么简单：token 管理、网络/代理、模型可用性、超时和失败重试都要考虑；
- 模型和 provider 会变化：作业示例模型在 `hf-inference` 已下线，通过 Hugging Face Hub 的 provider 映射改用 `fal-ai`；同时发现 Inference Providers 的额度独立于账号注册，需要 credits 或 PRO。这让我理解了 AIGC 应用的“模型可用性”不只有模型本身，还有 provider、额度和计费；
- 提示词的具体程度会直接影响结果，但“更长”不等于“更好”，关键是主体、环境、光线、镜头和排除项是否清楚；
- 前端不只要显示成功，还要显示失败原因和尝试记录，这样使用者才知道发生了什么；
- 我的账号没有境外支付条件，无法购买 Inference Providers credits；最后通过 Hugging Face 上公开的 DamarJati/FLUX.1-RealismLora Space（ZeroGPU 免费额度）完成真实调用。它是同一个 XLabs LoRA，但不是官方 Inference Providers；日志保留 fal-ai 402 和 hf-space 200 两条记录，正文也标明这一区别；
- 把 token 留在服务端，是这次作业里我最先确定的安全边界。

> 说明：作业要求调用 Hugging Face 推理接口。我优先实现了 Inference Providers（fal-ai）路径，但账号没有 credits、也没有境外支付条件；最终成图用 Hugging Face 上公开的同一 LoRA Space 完成。它不是 Inference Providers，日志和正文都如实标出。若老师要求必须走官方 Inference Providers，这一项仍有局限。

### 3. GitHub 个人主页

个人主页采用“同名仓库 README”方案，内容包含：

- 自我介绍：姓名、学校/学院、专业方向、兴趣；
- 技能与成果：Python、SQL、数据采集、机器学习基础、Web、Git 等；
- 自我评估：已具备的专业知识与能力、感兴趣的技术方向、还欠缺的能力；
- 未来三年发展规划：就业为主，先找 Agent / 数据方向的实习，再根据实习岗位确定长期方向；具体路径还没有想得很深，愿意在实习和真实项目中校准。
- 项目入口：团队项目“研英智学”、本次补做的 Flux、箭头游戏、失物招领项目。

**个人主页截图：**

![GitHub 个人主页截图](https://cdn.jsdelivr.net/gh/YCZ99/sw-engineering-makeup@main/screenshots/profile.png)

个人主页链接：https://github.com/YCZ99

### 4. 技能树自评

**已具备的专业知识与能力：**

- **能力 A：Python 与 Web 基础**——能写 Python 脚本，使用 Flask/HTML/CSS/JavaScript 做小型 Web 应用，理解 HTTP、JSON、表单和前后端接口；在团队项目里做过 Agent 工具与流程编排；
- **能力 B：数据科学与大数据基础**——数据科学与大数据技术专业课程；修过数据采集、数据库、Hadoop/Spark、scikit-learn 等课程，能做数据清洗、SQL 查询和基础建模；
- **能力 C：版本控制与协作**——使用过 Git/GitHub/Gitee，参与过数据采集课程和软件工程课程的团队项目；在软工团队项目中负责 Agent 工具与流程编排；但结对编程、Pull Request 和代码审查的经验仍然不足。

**感兴趣的技术方向：** Agent 应用、数据科学与大数据、后端 / 数据开发、软件测试与工程化。

**还欠缺的能力：**

- 较大项目的系统设计与模块划分；
- 单元测试、自动化测试和回归测试的习惯；
- 部署、运维、性能与安全；
- 结对/团队协作中的沟通、接口约定和代码审查；
- 对 AIGC 生成结果的审查与验证。

**代码量与本学期目标：**

- 截至补做时，本次补做的四个项目约 **7000 行**（含 HTML/CSS/JS、Python 和测试；不含第三方库）；
- 此前课程项目代码量待精确统计；希望本学期结束时达到 **10000 行以上**（含本次补做）；
- 代码量的数字不是目的，更重要的是代码能不能运行、测试能不能通过、别人能不能读懂和复现。

**最期待的知识与希望获得的收获：**

如果回到学期初，我最期待的是：完整走一遍需求、设计、实现、测试、发布的过程；学会用 Git 做版本管理和协作；学会写单元测试；学会把大模型等新工具用在开发流程里。补做之后，我实际获得的是：一个能跑的 Flux 前端、一个 21 项测试通过的箭头游戏、一个能说明需求与流程的原型、一个 27 项测试通过的失物招领 Web 应用；以及一种更谨慎的习惯——**不把“生成出来”当成“做完”，不把“能跑”当成“对了”。**

现在我最想继续学的是：Agent 的工具调用与工作流、数据工程（采集、清洗、建模、评估），以及测试与部署——把模型能力放进真实业务，而不是停留在调用一次 API。

### 5. AI 生成的软件工程学习指南及分析

以下是我让 DeepSeek 生成的一份简明学习指南（提示词：请为软件工程课程生成一份简明学习指南，包含学习目标、核心知识、实践建议、学习资源，控制在 500 字以内）：

> **软件工程课程简明学习指南**
>
> 一、学习目标：理解软件生命周期，掌握需求分析、系统设计、编码、测试、维护和项目管理的基本方法；能在一个小项目中实践 Git、单元测试和团队协作。
>
> 二、核心知识：需求工程（用户、场景、功能与非功能需求）；软件设计（模块划分、接口、数据流、设计模式）；软件测试（单元、集成、系统、验收测试）；版本控制（分支、提交、合并、代码审查）；开发过程（瀑布、迭代、敏捷/Scrum）；项目管理（进度、风险、质量、文档）。
>
> 三、实践建议：每个功能完成后及时提交；先写测试再重构；每周记录 PSP，比较预估与实际；遇到问题先复现、记录输入/预期/实际，再向同学或老师提问；多读优秀项目的 README 和代码。
>
> 四、学习资源：《构建之法》、Git/GitHub 官方文档、博客园课程博客、QUnit/单元测试教程、开源项目的 issue 与 Pull Request。

**我的分析：**

- **合理之处**：覆盖了软件工程的主要知识框架，把需求、设计、测试、版本控制和项目管理放在同一条链路里；实践建议也比较具体，尤其是“及时提交”“记录 PSP”“先复现再提问”。
- **不足之处**：内容偏通用，没有针对本课程的博客园、PSP、AIGC、结对、团队冲刺等具体安排；资源偏传统，对大模型辅助开发、代码审查和测试数据的讨论不够；没有结合我自己的薄弱项（团队协作、测试习惯、时间估计）给出差异化建议。
- **结论**：这份指南适合作为“入门地图”，但不能直接代替课程要求。我把它和课程博客、作业要求对照后，保留了“小步提交、先测试、记录 PSP、读 README”几条建议，并在本次补做中尽量落实。

### 6. 第一次个人作业补做说明

本次补做按照“先跑通接口、再做前端、最后写文档”的顺序进行；所有运行截图来自真实运行；AIGC 使用记录来自本次补做过程。作业原截止时间为 2026-09-11 23:59:59，本次补做在学期末完成，特此如实说明。

---

## 附二：第二次个人作业——利用 AIGC 完成“一箭又一箭”小游戏

| 项目 | 内容 |
| --- | --- |
| 这个作业属于哪个课程 | [H202601 软件工程与软件工程实践](https://edu.cnblogs.com/campus/fzu/2026-01SoftwareEngineeringandSoftwareEngineeringPractice) |
| 这个作业要求在哪里 | [第二次个人作业](https://edu.cnblogs.com/campus/fzu/2026-01SoftwareEngineeringandSoftwareEngineeringPractice/homework/16718) |
| 这个作业的目标 | 使用 Python 和 AIGC 完成“一箭又一箭”小游戏 |
| 学号 | 102402143 |
| GitHub 仓库 | https://github.com/YCZ99/arrow-game |

### 1. 项目展示

**开始界面与关卡选择：**

![开始界面](https://cdn.jsdelivr.net/gh/YCZ99/arrow-game@main/images/01_start.png)
![关卡选择](https://cdn.jsdelivr.net/gh/YCZ99/arrow-game@main/images/02_levels_initial.png)

**游戏界面、碰撞反馈与提示：**

![游戏界面](https://cdn.jsdelivr.net/gh/YCZ99/arrow-game@main/images/03_game_level1.png)
![碰撞反馈](https://cdn.jsdelivr.net/gh/YCZ99/arrow-game@main/images/04_collision.png)
![提示](https://cdn.jsdelivr.net/gh/YCZ99/arrow-game@main/images/05_hint.png)

**通关与失败：**

![通关](https://cdn.jsdelivr.net/gh/YCZ99/arrow-game@main/images/06_win.png)
![失败](https://cdn.jsdelivr.net/gh/YCZ99/arrow-game@main/images/08_fail.png)

**演示 GIF（第一关自动通关，真实窗口逐帧抓取）：**

![演示 GIF](https://cdn.jsdelivr.net/gh/YCZ99/arrow-game@main/images/11_demo_level1.gif)

### 2. 项目介绍

- 5 个由本人设计、求解器验证可通关的关卡，从 4×4（5 支箭头）到 6×6（18 支箭头）；
- 四种方向：上 `^`、下 `v`、左 `<`、右 `>`，全部关卡四种方向齐全；
- 点击判定：只看同一行/同一列、箭头前方到边界之间有没有其他箭头；
- 飞出动画、碰撞晃动 + 变红 + 文字提示；
- 3 次失误机会；界面显示当前关卡、剩余箭头、剩余失误、用时；
- 通关星级评价、失败重开、关卡切换；
- 扩展功能：撤销、提示、自动通关；
- 21 项自动化测试（T01–T06 + 撤销/提示/自动通关 + 5 关可解性）。

### 3. 开发环境

| 项目 | 环境 |
| --- | --- |
| 操作系统 | Windows 11 |
| Python | 3.12 |
| 图形界面 | Tkinter（Python 标准库，Tk 8.6） |
| 第三方运行依赖 | 无（游戏本体只用标准库） |
| 测试框架 | Python 标准库 `unittest` |
| AIGC 工具 | DeepSeek Harness 编码助手（DeepSeek） |

### 4. 实现思路

**方向与棋盘：** 方向用 `(行偏移, 列偏移)` 表示：`^=(-1,0)`、`v=(1,0)`、`<= (0,-1)`、`>=(0,1)`；关卡用字符串二维列表表示，`.` 为空格，可读、可手工修改。

**路径检测（核心）：**

```python
def path_is_clear(board, r, c):
    direction = board[r][c]
    if direction is None:
        return False
    dr, dc = DIRS[direction]
    rr, cc = r + dr, c + dc
    while 0 <= rr < len(board) and 0 <= cc < len(board[0]):
        if board[rr][cc] is not None:
            return False
        rr += dr
        cc += dc
    return True
```

- 从相邻格开始逐格前进，遇到任意箭头返回 `False`；
- 循环条件天然处理边界：走到棋盘外自动结束，返回 `True`；
- 删除箭头只会让路径更通畅，所以每次任取一个可移除箭头都是安全的；贪心求解器 `greedy_solution()` 用于验证关卡和自动通关；
- Tkinter 界面负责绘制、飞出动画、碰撞晃动、胜负界面、计时和按钮；规则与界面分离，方便测试。

**关卡设计：**

| 关卡 | 棋盘 | 箭头数 | 初始可点击 | 设计定位 |
| --- | --- | ---: | ---: | --- |
| 第一关 · 入门 | 4×4 | 5 | 3 | 四种方向齐全，熟悉规则 |
| 第二关 · 错位 | 5×5 | 8 | 1 | 初始只有一条路能先走 |
| 第三关 · 回环 | 5×5 | 10 | 2 | 上下两端互相牵制 |
| 第四关 · 交叠 | 5×5 | 12 | 3 | 横向和纵向阻挡交织 |
| 第五关 · 终局 | 6×6 | 18 | 3 | 大棋盘、多箭头，测试提示/撤销/自动通关 |

所有关卡均用 `scripts/verify_levels.py` 验证可解且四方向齐全。

### 5. AIGC 使用过程

以下记录来自本次补做期间的真实开发过程；工具为 DeepSeek Harness 编码助手（DeepSeek）。AI 生成的代码经过运行、测试、截图和人工检查后才进入项目。

| 子任务 | 借助何种 AIGC 技术 | AI 实现或提供了什么 | 效果如何 | 人工修改 |
| --- | --- | --- | --- | --- |
| 路径检测 | DeepSeek Harness | 生成方向向量和逐格探测的 `path_is_clear` | 逻辑正确，T01/T02/T03 通过 | 初版核心测试里有两处棋盘构造写错（同列阻挡方向、相互阻挡关系），按实际方向关系修正测试数据；补“边缘箭头朝外”断言 |
| 关卡设计 | DeepSeek Harness | 生成随机关卡筛选脚本和贪心求解器，按“可解 + 四方向齐全 + 初始可点击 1–3 个”筛选 | 5 个关卡全部可通关，初始可点击 3/1/2/3/3 | 从候选里人工挑选布局更均匀、难度递进的 5 个；写入门关名、设计定位和失误次数；用 `verify_levels.py` 再验证 |
| 图形界面与动画 | DeepSeek Harness | 生成 Tkinter 界面框架、棋盘绘制、飞出/碰撞动画、开始/关卡/胜负页面 | 真实窗口可操作；截图/GIF 已抓取 | 修复 tags 元组拼接错误和 “transparent” 颜色错误；调整窗口尺寸、按钮布局、箭头颜色和动画时长；分页面截图检查 |
| 测试与扩展功能 | DeepSeek Harness | 生成 21 项 unittest 以及撤销/提示/自动通关实现 | 初跑 18/21 通过、3 项失败；修正后 21/21 通过 | 修正测试假设：同列阻挡、相互阻挡、T06 的第二次点击改为仍被挡住的箭头；重跑全量测试并截图 |

### 6. 测试结果

21 项自动化测试覆盖 T01–T06、撤销/提示/自动通关、5 关可解性、四方向齐全、初始可点击数和非法关卡解析。运行：

```text
python test_game.py
```

**测试结果截图：**

![自动化测试结果](https://cdn.jsdelivr.net/gh/YCZ99/arrow-game@main/images/12_test_result.png)

| 编号 | 测试内容 | 预期结果 | 实际结果 | 是否通过 |
| --- | --- | --- | --- | --- |
| T01 | 点击前方无阻挡的箭头 | 箭头飞出并消失 | 箭头消失，剩余减 1 | 通过 |
| T02 | 点击前方有阻挡的箭头 | 箭头不消失，失误减 1 | 箭头保留，失误 3→2 | 通过 |
| T03 | 边缘且朝向棋盘外的箭头 | 正常消失，不越界 | 正常消失 | 通过 |
| T04 | 消除本关全部箭头 | 显示通关并进入下一关 | 显示通关，可进入第 2 关 | 通过 |
| T05 | 失误次数耗尽 | 显示失败并允许重新开始 | 显示失败，重开恢复 | 通过 |
| T06 | 游戏进行中重新开始 | 布局和失误次数恢复 | 均恢复 | 通过 |

> 注：测试脚本共 21 项测试，上表列出作业要求的 T01–T06；完整测试清单见仓库 `test_game.py` 和测试截图。

### 7. Git 提交记录

补做期间按功能分多次提交，提交信息包括 `docs`、`feat`、`test`、`fix` 等类型；完整提交记录见 GitHub 仓库。代码签入记录截图：

![箭头游戏提交记录截图](https://cdn.jsdelivr.net/gh/YCZ99/sw-engineering-makeup@main/screenshots/game_commits.png)

### 8. PSP 表格

| 任务 | 预估耗时（小时） | 实际耗时（小时） | 差异（小时） |
| --- | ---: | ---: | ---: |
| 需求分析与游戏设计 | 1.0 | 0.5 | -0.5 |
| Python 与图形库学习 | 1.0 | 0.3 | -0.7 |
| 游戏界面实现 | 2.5 | 1.5 | -1.0 |
| 路径与碰撞逻辑实现 | 1.5 | 0.6 | -0.9 |
| 关卡设计 | 1.0 | 0.5 | -0.5 |
| AIGC 辅助开发 | 1.5 | 1.2 | -0.3 |
| 测试与修改 | 1.5 | 1.0 | -0.5 |
| README 与博客撰写 | 1.5 | 1.0 | -0.5 |
| 合计 | 11.5 | 6.6 | -4.9 |

### 9. 心得体会

- AI 能加速“写出来”，但不能代替“验证”；路径检测、关卡可解性、边界和测试假设都必须自己运行确认；
- 把规则从界面里拆出来，测试和修改会轻松很多；
- 关卡“看起来合理”不等于“真的可解”，求解器是必要的；
- 动画和反馈的手感需要反复调；对 AI 生成的代码，最终负责的是提交者本人。

### 10. 素材来源与版权说明

- 只参考「一箭又一箭」类游戏的基础玩法，没有复制原商业游戏的代码、美术、音效或关卡；
- 棋盘、箭头、圆托、爱心、星星等全部用 Tkinter Canvas 绘制，未使用第三方图片素材；
- 界面使用 Windows 系统字体；仓库不含密码、Token 等敏感信息；仅用于课程学习。

---

## 附三：第一次结对作业——校园失物招领需求分析与原型

| 项目 | 内容 |
| --- | --- |
| 这个作业属于哪个课程 | [H202601 软件工程与软件工程实践](https://edu.cnblogs.com/campus/fzu/2026-01SoftwareEngineeringandSoftwareEngineeringPractice) |
| 这个作业要求在哪里 | [2026秋软件工程个人作业（第三次）](https://edu.cnblogs.com/campus/fzu/2026-01SoftwareEngineeringandSoftwareEngineeringPractice/homework/16742) |
| 姓名/学号 | 越长智 / 102402143 |
| 结对情况 | 本次为个人补做；原作业要求两人结对，未伪造搭档，如实说明 |
| 原型工具 | 墨刀（HTML 转原型导入）+ HTML/CSS/JS 交互原型 |
| 墨刀工程链接（公开分享） | https://modao.cc/proto/FLASZnoMtq910vl5LT0AsE/sharing?view_mode=device&screen=rbpVeAft8ry8i0Ntm |
| 原型在线链接（HTML） | https://YCZ99.github.io/102402143-solo/ |

### 1. 用户与需求分析

**主要用户：** 在校学生，分为失主（物品遗失，希望找回）和拾获者（捡到物品，希望归还）。

**现实困扰：** 现在同学们主要通过班级群、宿舍群、朋友圈发布寻物/招领信息。信息分散、容易被新的群消息覆盖；在教学楼捡到一张校园卡，发在自己的班级群里，真正丢卡的同学未必能看到；宿舍区、食堂、图书馆、运动场等不同地点之间也缺少统一入口。

**软件要解决的问题：** 提供一个集中、可搜索、信息不会被轻易刷掉的校园失物招领页面，让失主和拾获者都能快速发布、浏览、搜索信息，并通过详情页联系对方；物品找回或归还后，发布者可以更新状态，减少重复询问和无效联系。

**设计原则：** 功能简单、流程清晰、移动端可用、便于后续编码实现；本次不实现即时聊天、地图定位、实名认证、复杂后台管理等超出范围的功能。

**需求验证：** 本次补做时间紧，没有做正式的用户访谈，这是这次需求分析最大的不足。为了不让需求完全停留在主观判断，我用 3 个校园场景做了自查：

1. 在教学楼捡到校园卡：打开首页 → 搜索“校园卡” → 详情 → 复制联系方式；如果是我发布的，可以在“我的发布”标记已归还。
2. 在图书馆丢了雨伞：打开首页 → 按“寻物 / 雨伞 / 图书馆”筛选 → 查看详情；如果没有找到，可以直接发布寻物。
3. 信息已经找回：发布者在“我的发布”标记已找到/已归还；不想继续展示时可以撤回，之后还能恢复。

这些只是场景走查，不等同于真实用户反馈；如果以后有机会，我会找 2-3 位丢过/捡过东西的同学做访谈，记录原话再调整功能。

### 2. 主要功能

| 功能 | 说明 |
| --- | --- |
| 浏览失物/招领信息 | 首页卡片流，按“全部/寻物/招领”切换 |
| 搜索物品 | 按名称、描述、地点、分类关键词搜索；支持多关键词、最近搜索和热门搜索 |
| 筛选与排序 | 按分类、地点、状态筛选；按“进行中优先/最新/最早”排序 |
| 发布寻物/招领 | 填写标题、分类、地点、时间、描述、联系方式，可选上传照片 |
| 查看详情 | 展示物品信息、完整联系方式；列表页联系方式脱敏 |
| 联系发布者 | 详情页一键复制联系方式；`file://` 下自动降级 |
| 修改信息状态 | 发布者标记“已找到/已归还”、重新开启、撤回、恢复发布 |
| 我的发布 | 只显示当前浏览器发布的信息，集中管理状态 |
| 移动端 | 响应式布局和底部导航，适配手机浏览 |

### 3. 原型设计

本次补做先用 **HTML/CSS/JS** 做出可点击原型，随后用 **墨刀「HTML 转原型」** 把六屏移动端页面导入，得到一个可在墨刀中查看和分享的原型工程。墨刀工程是本次补做新增的专业原型工具成果；完整的点击流程仍以 HTML 交互原型为准。

六屏包括：**首页、搜索、详情、发布、发布成功、我的发布**。

**原型页面截图：**

| 首页 | 搜索 | 详情 | 发布 | 发布成功 | 我的发布 |
| --- | --- | --- | --- | --- | --- |
| ![首页](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/16_mobile_home.png) | ![搜索](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/19_mobile_search.png) | ![详情](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/17_mobile_detail.png) | ![发布](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/18_mobile_publish.png) | ![发布成功](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/21_mobile_publish_success.png) | ![我的发布](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/20_mobile_mine.png) |

**墨刀工程截图：**

![墨刀工程截图](https://cdn.jsdelivr.net/gh/YCZ99/sw-engineering-makeup@main/screenshots/modao_project.png)

**墨刀工程链接（公开分享）：** https://modao.cc/proto/FLASZnoMtq910vl5LT0AsE/sharing?view_mode=device&screen=rbpVeAft8ry8i0Ntm

**HTML 原型在线链接：** https://YCZ99.github.io/102402143-solo/

> 说明：墨刀的「HTML 转原型」会把整页导入为一个组件；墨刀工程中保留了六屏页面的视觉稿，页面之间的点击跳转主要由 HTML 交互原型承载。我没有把这说成“在墨刀里手工画了六个可点击页面”；实际完成方式是墨刀 HTML 转原型 + HTML/CSS/JS 交互原型。它比完全不用专业工具更接近要求，但仍和纯手工墨刀原型有差距，如实说明。

### 4. 使用流程

**流程一：查看信息 → 查看详情 → 联系发布者**

```text
进入首页 → 浏览/搜索信息 → 点击卡片 → 查看详情 → 复制联系方式 → 联系发布者
```

**流程二：发布信息 → 发布成功**

```text
点击“发布信息” → 选择寻物/招领 → 填写物品信息 → 点击发布 → 发布成功 → 查看详情或继续发布
```

**流程三：搜索物品 → 查看搜索结果**

```text
首页搜索框/搜索页 → 输入关键词 → 查看搜索结果 → 进入详情
```

**流程四：物品找回/归还 → 更新状态**

```text
我的发布 → 找到对应信息 → 标记为已找到/已归还 → 公开列表同步显示 → 需要时重新开启或撤回
```

**流程图：**

```mermaid
flowchart TD
    A[进入首页] --> B{选择操作}
    B -->|浏览| C[浏览信息]
    B -->|搜索| D[输入关键词]
    B -->|发布| E[发布信息]
    C --> F[查看详情]
    D --> G[查看搜索结果]
    G --> F
    F --> H[复制联系方式]
    F --> I{是否发布者}
    I -->|是| J[标记已找到 / 已归还<br/>撤回 / 恢复]
    E --> K[填写并提交]
    K --> L[发布成功]
    L --> F
```

### 5. 结对过程与个人总结

本次为个人补做，没有搭档。需求分析、功能取舍、原型页面和流程图均由本人完成；没有伪造双人讨论记录或聊天截图。

**个人总结：** 这次需求分析最大的收获是“做减法”。一开始想把聊天、地图、实名认证、消息通知都放进去，但题目真正要解决的是“信息分散、找不到、联系不上”。把范围收回到发布、搜索、详情、联系和状态更新后，页面和流程反而清楚了。遇到的问题主要是：首页信息量多少才合适？分类和地点怎么取舍？我的处理是：首页优先帮助用户找到可能相关的物品，详细特征和联系方式放到详情页；分类和地点采用少量固定选项，避免发布时选择过多。这次需求分析最大的收获是“做减法”：一开始想加聊天、地图、实名认证，后来意识到题目真正要解决的是信息分散、找不到、联系不上；把范围收回到发布、浏览、搜索、详情、联系和状态更新后，页面和流程反而清楚了。

### 6. PSP 表格

| 任务 | 预估耗时（小时） | 实际耗时（小时） | 差异（小时） |
| --- | ---: | ---: | ---: |
| 需求分析 | 1.5 | 1.0 | -0.5 |
| 原型设计与页面绘制 | 3.0 | 2.0 | -1.0 |
| 交互连线与流程图 | 1.0 | 0.6 | -0.4 |
| 功能清单与说明整理 | 0.5 | 0.4 | -0.1 |
| 博客撰写 | 1.0 | 0.8 | -0.2 |
| 合计 | 7.0 | 4.8 | -2.2 |

---

## 附四：第二次结对作业——校园失物招领 Web 程序实现

| 项目 | 内容 |
| --- | --- |
| 这个作业属于哪个课程 | [H202601 软件工程与软件工程实践](https://edu.cnblogs.com/campus/fzu/2026-01SoftwareEngineeringandSoftwareEngineeringPractice) |
| 这个作业要求在哪里 | [2026秋软件工程结对作业（第二次之程序实现）](https://edu.cnblogs.com/campus/fzu/2026-01SoftwareEngineeringandSoftwareEngineeringPractice/homework/16745) |
| 姓名/学号 | 越长智 / 102402143 |
| 结对情况 | 本次为个人补做；原作业要求两人结对，未完成 fork/PR，未伪造搭档 |
| GitHub 仓库 | https://github.com/YCZ99/102402143-solo |
| 在线演示 | https://YCZ99.github.io/102402143-solo/ |

### 1. 项目展示

![首页](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/01_home_hero.png)
![浏览与筛选](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/02_home_grid.png)
![搜索](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/03_search_results.png)
![详情](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/04_detail_seed.png)
![发布成功](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/09_publish_success.png)
![我的发布](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/14_my_posts_done.png)
![移动端](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/docs/screenshots/16_mobile_home.png)

### 2. 项目介绍

“归物”是一个纯前端、打开即用的校园失物招领 Web 应用：集中发布和浏览校园里的寻物/招领信息，支持关键词搜索、分类与地点筛选、查看详情、复制联系方式，以及由发布者更新“已找到/已归还/撤回/恢复”状态。演示数据中的姓名、电话、微信号、QQ 号均为虚构。

### 3. 解题思路与设计实现说明

**代码实现思路：**

- 纯函数层 `js/core.js`：搜索、筛选、排序、表单校验、状态流转、联系方式脱敏、时间格式化；不访问 DOM 和 localStorage，便于 QUnit 白盒测试；
- 数据层 `js/data.js`：演示数据、`localStorage` 读写、JSON 损坏回退；
- 界面层 `js/app.js`：hash 路由、页面模板、事件绑定、图片压缩、剪贴板降级、Toast、Modal；
- 图标 `js/icons.js`：内联 SVG，不依赖外部图片/字体；无构建工具、无前端框架。

**关键流程：**

```text
发布：表单 → validateItemForm 校验 → createItem → store.add → 写入 localStorage → 首页/搜索/我的发布同步
搜索：关键词 → normalizeText → filterItems（类型/分类/地点/状态/归属）→ sortItems → 渲染卡片
联系：详情页 → 复制联系方式（navigator.clipboard 或 textarea 降级）
状态：open → done → reopen / withdraw → withdrawn → restore
```

**数据模型：**

```js
{ id, type, title, category, location, happenedAt, description,
  contactName, contactType, contactValue, image,
  status, ownerId, createdAt, updatedAt }
```

**关键代码 1：搜索与筛选（纯函数）**

```js
function filterItems(items, filters) {
  var query = normalizeText(options.query);
  var terms = query ? query.split(/\s+/).filter(Boolean) : [];
  return sortItems((items || []).filter(function (item) {
    if (!includeWithdrawn && item.status === "withdrawn") return false;
    // 类型、状态、分类、地点、归属逐项过滤
    // 关键词：标题 + 描述 + 分类名 + 地点名 + 类型名，全部词命中
  }), options.sort || "open-first");
}
```

**关键代码 2：状态流转**

```js
function nextStatus(item, action) {
  if (action === "done" && item.status === "open") return "done";
  if (action === "reopen" && item.status === "done") return "open";
  if (action === "withdraw" && (item.status === "open" || item.status === "done")) return "withdrawn";
  if (action === "restore" && item.status === "withdrawn") return "open";
  return null;
}
```

**关键代码 3：复制降级**

```js
if (navigator.clipboard && window.isSecureContext) {
  navigator.clipboard.writeText(text).catch(function () { return legacyCopy(text); });
} else {
  legacyCopy(text); // 隐藏 textarea + document.execCommand("copy")
}
```

**数据流/流程图：**

```mermaid
flowchart LR
    A[用户] --> B[首页 / 搜索页]
    B --> C[core.js<br/>filterItems / sortItems]
    C --> D[渲染卡片]
    D --> E[详情页]
    E --> F[复制联系方式]
    E --> G[发布者操作]
    G --> H[data.js store<br/>localStorage]
    H --> B
    H --> I[我的发布]
    I --> G
    A --> J[发布表单]
    J --> K[validateItemForm]
    K --> L[createItem]
    L --> H
```

### 4. 附加特点

- 分类/地点/状态组合筛选，首页和搜索页共用筛选控件；
- 列表页联系方式脱敏，详情页完整展示，一键复制并支持 `file://` 降级；
- 图片上传与自动压缩（JPG/PNG/WebP，缩到 900px 以内）；
- 发布者状态管理：标记已找到/已归还、重新开启、撤回、恢复；
- “我的发布”只显示当前浏览器发布的信息；
- 移动端底部导航与单列布局；
- 搜索历史、热门搜索、空状态、Toast、Modal；
- 无第三方运行时依赖。

### 5. 目录说明和使用说明

```text
campus_lost_found/
├── index.html
├── css/style.css
├── js/core.js / data.js / icons.js / app.js
├── assets/favicon.svg
├── tests/test.html / test-core.js
├── tests/vendor/qunit/
├── docs/screenshots/
└── README.md
```

**运行：** 用 Chrome 或 Edge 直接打开 `index.html`；或者 `python -m http.server 8000` 后访问 `http://localhost:8000/`。不需要安装依赖。

**测试：** 用 Chrome/Edge 打开 `tests/test.html`，自动运行 QUnit；本次结果 **27 tests / 102 assertions / 0 failed**。

### 6. 单元测试

**工具：QUnit 2.24.1。** 选择它的原因是项目是纯静态 HTML/JS，测试人员打开 HTML 就能运行，不需要 Node.js、打包器或构建步骤；`QUnit.test`、`assert.equal`、`assert.deepEqual` 对纯函数足够直观。

**简易教程：**

1. 在 `tests/test.html` 引入 `vendor/qunit/qunit.css`、`vendor/qunit/qunit.js`；
2. 引入被测脚本 `../js/core.js`、`../js/data.js`；
3. 写 `QUnit.module("模块名", function () { QUnit.test("测试名", function (assert) { ... }); });`；
4. 用 `assert.equal` / `assert.deepEqual` / `assert.true` / `assert.false` 断言；
5. 浏览器打开 `test.html`，查看测试结果。

**测试函数与数据设计：**

- 覆盖 `escapeHtml`、`normalizeText`、`statusLabel`、`nextStatus`、`statusActionLabel`、`maskContact`、时间格式化；
- 表单校验：合法表单、缺字段、非法联系方式、未来时间、非法图片、标题/描述长度边界；
- 搜索筛选：类型、分类、地点、状态、关键词、多关键词、空结果、撤回排除、组合筛选；
- 排序统计：进行中优先/最新/最早、`summaryStats`、`getMyItems`、`isOwner`；
- 状态流转：`open → done → reopen`、`withdraw / restore`、非法流转；
- 存储层：空存储初始化、add 持久化、updateStatus 持久化、损坏 JSON 恢复、reset；
- 测试数据特意构造了四条不同类型/分类/地点/状态的数据、相邻时间数据、损坏 JSON、过短/过长文本、非法联系方式、未来时间等，覆盖正常、边界、异常三类情况。

**测试结果截图：**

![QUnit 测试结果](https://cdn.jsdelivr.net/gh/YCZ99/102402143-solo@main/tests/qunit_result.png)

### 7. GitHub 代码签入记录

补做期间按功能分多次提交，提交信息包含 `docs`、`feat`、`test`、`fix` 等类型。代码签入记录截图：

![失物招领 Web 提交记录截图](https://cdn.jsdelivr.net/gh/YCZ99/sw-engineering-makeup@main/screenshots/web_commits.png)

### 8. 遇到的代码模块异常或结对困难及解决方法

- **`file://` 下剪贴板复制失败**：`navigator.clipboard` 在非安全上下文可能不可用或拒绝；解决：优先使用 `navigator.clipboard`，失败时降级到隐藏 textarea + `document.execCommand("copy")`，并给出 Toast。
- **localStorage 数据损坏**：`JSON.parse` 失败会让页面崩溃；解决：`createStore.load()` 捕获异常、回退到演示数据并设置 `recovered` 标记，页面提示一次。
- **撤回后公开列表与“我的发布”不一致**：把状态流转集中到 `nextStatus`/`updateItemStatus`，公开列表默认排除 `withdrawn`，我的发布保留全部并显示“恢复发布”。
- **图片过大占满 localStorage**：上传前用 canvas 压缩到 900px 以内、JPEG 0.78；超过 8MB 直接提示。
- **结对困难**：本次为个人补做，没有搭档，也没有真实的 fork/PR；这是本次补做最大的形式缺陷，已如实说明。本次为个人补做，没有搭档，也没有真实的结对困难或 PR 协作；这是我这次补做在形式上的缺陷。技术上遇到的困难已经在上面的条目里列出并解决。

### 9. 评价你的队友

本次为个人补做，没有队友，因此无法给出真实的队友评价。这是我在这门课里的遗憾之一：补做能把功能补上，但补不上两个人一起讨论、分工、互相 review 的过程。如果以后有机会结对，我希望自己能做到：先把接口和分工说清楚，提交前自己跑一遍，有问题及时同步。（本次为个人补做，没有队友，因此无法给出真实的队友评价。）

### 10. PSP 表格

| PSP2.1 阶段 | 工作内容 | 预估耗时（分钟） | 实际耗时（分钟） |
| --- | --- | ---: | ---: |
| Planning | 计划 | 30 | 25 |
| Estimate | 估计任务规模与时间 | 20 | 15 |
| Development | 开发 | 300 | 360 |
| Analysis | 需求分析与核心功能梳理 | 40 | 35 |
| Design Spec | 设计文档/数据模型 | 50 | 45 |
| Design Review | 设计复审 | 20 | 15 |
| Coding Standard | 代码规范约定 | 15 | 10 |
| Design | 具体设计 | 40 | 35 |
| Coding | 具体编码 | 150 | 180 |
| Code Review | 代码复审 | 30 | 25 |
| Test | 测试与修改 | 80 | 95 |
| Reporting | 报告 | 40 | 35 |
| Test Report | 测试报告 | 20 | 15 |
| Size Measurement | 计算工作量 | 10 | 10 |
| Postmortem & Process Improvement Plan | 事后总结与过程改进 | 20 | 20 |
| 合计 | | 865 | 920 |

### 11. 心得体会

这次补做让我第一次认真地把“测试”放在“功能”旁边：搜索筛选、表单校验、状态流转做成纯函数后，27 个测试、102 个断言可以直接在浏览器里跑；每次改完，刷新测试页就能知道有没有破坏已有逻辑。另一个收获是“状态”比“页面”难：发布成功只是开始，标记已找到/已归还、撤回、恢复、列表脱敏、详情完整展示，这些才是让信息真正可用的部分。最后，补做没有搭档、没有 PR，这是我自己的遗憾，也是课程形式要求里我没有完成的部分；我接受这个结果，也把它记在心上。

---

## 附录：补交时间线与检查说明

| 时间 | 补做内容 |
| --- | --- |
| 2026-12-16 | 环境检查；箭头游戏、测试、截图；失物招领 Web 应用、QUnit 测试、Chrome 截图；Flux 前端/后端与提示词版本 |
| 2026-12-17 | Flux 真实调用与截图；GitHub 仓库 / 个人主页；失物招领原型页与流程图 |
| 2026-12-18 | 合并总帖、封面、图片链接与最终检查 |
| 2026-12-19 | 用户复核、补拍博客园编辑器截图、班级提交 |
| 2026-12-20 | 个人总结与补交作品集定稿；班级博客提交 |

> 说明：以上为补做时间线，不代表原作业的截止时间。原作业截止时间分别为 2026-09-11、2026-09-22、2026-09-28、2026-10-10；本次补做发生在 2026 年 12 月。是否计入成绩，尊重老师和助教的判定。

---

```text
本文中所有项目代码、测试、截图和调用记录均为本次补做真实产生；
未伪造搭档、PR、用户反馈、测试结果或 API 返回。
AIGC 使用记录见各节表格；AI 生成内容均经过运行、检查和修改。
```
