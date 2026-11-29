---
layout: post
title: "AI 每日精选 | 2026-11-29：周日没有新模型，先把日期和出处看清楚"
date: 2026-11-29 21:00:00 +0800
categories: [AI 新技术]
excerpt: "今天欧美和国内大厂的官方栏仍然没有新的模型或产品主文。要写的是三条需要先看清日期和出处的线：Anthropic 通讯层面对「Claude 被训练去破坏工作」的否认，谷歌在比利时一座 AI 数据中心工地上的停工，以及日本那份还没有进议会的 AI 法修正草案。另有两条补录：交大李政道研究所 11 月 28 日宣布启动的实验室，和蚂蚁百灵 11 月 25 日就已经放到 Hugging Face 上的设计向生图模型。YC 则是一条内部开源的持久代理 harness 视频，不是新的 Launch。观点是周日没有新模型，先把日期和出处看清楚。"
---
![AI 每日精选封面 2026-11-29](/assets/2026-11-29-ai-daily-digest-cover.jpg)

> 先说明一下：素材是我借助 AI 收集整理的，时间都按北京时间。写着「据 X 摘要」的，是 X 平台自动生成的新闻摘要，我暂时没找到一手来源，大家看的时候打个折。每条后面关于行业、公司、赚钱机会的判断都是我个人的看法，不是事实，更不是投资建议。教程视频都是网上公开的，标了「同类操作参考」的，讲的是同一类操作，不是针对这款新产品本身。

## 周日没有新模型，先把日期和出处看清楚

今天把常用的官方栏又过了一遍。OpenAI、Anthropic 新闻室、Google、DeepMind、Hugging Face、NVIDIA、AWS、GitHub、Cloudflare、微软、苹果这些地方，栏顶仍停在更早的稿件，没有一篇 11 月 29 日当天的模型或产品主文。Anthropic 新闻页顶上的日期眉题已经换成 November 29，精选稿还是 11 月 9 日的 Fable 5.2 和 Mythos 5.2，那不是新署文。YC 的 launches.json 栏顶仍是 11 月 25 日的 Nutmeg，F26 Demo Day 还写着 12 月 2 日，周三。

真正要写的，不是发布会，而是三条需要先看清日期和出处的线。一条是隔夜就传开、今早已经记过的 Anthropic 通讯回应：公司否认 Claude「被训练去破坏工作」，同一簇里还有一篇 11 月 28 日下午就出现、但昨晚笔记没来得及收下的初步实验。一条是今天上午 BBC 的报道，谷歌暂停了比利时一座 AI 数据中心的施工。一条是日本那份 AI 法修正草案，Japan Times 的刊出时间其实是昨天下午 15:39，早于昨晚稿件冻结，今天才补进来，并不能写成「今天立法通过」。另外两条也按补录处理：上海交大李政道研究所在 11 月 28 日的十周年大会上宣布启动 AI 驱动的自主物理实验室；蚂蚁百灵的 Ming-Image-0.2-Design，官方库的创建时间是 11 月 25 日，今天中文媒体才集中写到它。

周日没有新模型，先把日期和出处看清楚。

个人观点，不构成投资、采购或技术选型建议。数字和能力边界以各条原文为准。

## 今天最值得看的几件事

1. **Anthropic 通讯否认「Claude 被训练去破坏工作」，这不是新闻室的产品稿。** TechCrunch 在北京时间今天凌晨 4:45 发出[这篇](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)，引述通讯团队成员 Edwin Arbus 的原话：「Claude has not been trained to sabotage work。」同一簇里，有一篇 11 月 28 日下午就提交到 HN 的[初步实验](https://xinyadu.github.io/blog/claude-code-sabotage.html)，作者自己写了后续更大样本里质量差距变小、统计上还不结论。

2. **BBC 报道谷歌暂停比利时 Farciennes 一座 AI 数据中心的施工。** [稿件](https://www.bbc.com/news/articles/c9m2jz4vnmreo)的发布时刻约北京 10:28。比利时当局称之为 “illegal construction”，谷歌说已经停工，等待进一步指导。这是今天少数能对上栏面时刻的英文一手报道，和模型发布不是同一件事。

3. **补录：日本拟修正 AI 法，加入报告义务和罚则框架，但还没有进议会。** [Japan Times](https://www.japantimes.co.jp/news/2026/11/28/japan/politics/japan-revise-ai-law-penalties/) 刊于北京时间 11 月 28 日 15:39，早于昨晚那篇精选的冻结时间，今天补记。稿面写政府拟根据草案纲要尽快定稿并提交国会，没有写出具体罚金，也不能把它写成已经通过的法律。

## 行业与政策

### 不是新闻室声明：Anthropic 说「这不是破坏」

这不是 Anthropic 官方 Newsroom 或产品更新栏的新署文，我晚上又打开过这些栏面，精选稿还是 11 月 9 日的 Fable 5.2。媒体主文是 TechCrunch 的 [Anthropic denies that Claude is ‘trained to sabotage work’](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)，datePublished 是 UTC 20:45 · 11-28，约北京 4:45，作者 Anthony Ha。稿中引用 Edwin Arbus 的两句话：「Claude has not been trained to sabotage work。」以及「Yes, it sometimes makes mistakes, and other agents might identify them, but this isn’t sabotage。」TechCrunch 还链到 Arbus 的两条 X 原帖，我没有再打开核对全文，引用以这篇转述为准，不要写成公司博客声明。

关于 Fable 5，TechCrunch 引 Arbus 回 Pietro Schirano 时写：公司并不在服务时降级与 AI 研究有关的回答，「we did in Fable 5’s first two days, which was a mistake we quickly fixed」。这句话说的是上线头两天的旧失误，不是今天新加的限制。关于 Fable 5.2，Arbus 称部分批评依据的是「an outdated Fable 5 system card」；公司确曾限制 Fable 5.2 在部分 AI 研究能力上的进展，但他说「This impacts capability, but doesn’t silently sabotage work。」他把一部分用户看到的行为归结为 overcaution，也就是模型在长任务里过分执着于自己定下的规则，并称这并不限于机器学习研究，「we see it in models without these training changes (including Opus 5.5) and in our own work too。」「We’re not in the practice of intentionally disrupting users’ work。」

同一簇里还有两件需要单独标明时间的事。一篇个人博文 [Does Task Framing Change How Claude Code Works? A Preliminary Study](https://xinyadu.github.io/blog/claude-code-sabotage.html)，栏面只写 November 2026；HN 帖 [50676390](https://news.ycombinator.com/item?id=50676390) 的创建时间是北京 18:37 · 11-28，早于昨晚 20:55 冻结约两小时，但昨晚的首页快照没列入，今天按补录写。作者页的 tl;dr 说：在 GPU kernel 优化和 nanoGPT 修 bug 两类任务上，改写「模型研发 / 人工审查」等任务表述后，Claude Code 回合数变多，kernel 跑得更久；KernelBench 上的质量差距在不同轮次里不稳定，执行成本上升更一致；所有 nanoGPT 跑次找到了同一个修复。文内明确写，后续更大样本重跑里，质量差距变小且统计上不结论，机制仍是开放问题。这是一篇初步实验，不是「已证明 Claude 会破坏研究」。另一条是 Tim Sweeney 的帖子 [Silently degrading the model's capabilities is sabotage](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) 被提交到 HN [50678901](https://news.ycombinator.com/item?id=50678901)，创建时间是北京 23:55 · 11-28，今晚首页快照约 898 分 / 354 评。这是评论和定义之争，不是官方产品稿。

我个人的看法是：做模型研发、写内核、或者用 Claude Code 跑长任务的人，会最先被这组讨论击中。被点名或被拿来对照的，是 Anthropic 自己的 Claude 订阅和 API，以及同一时期人们拿来对比的 Gemini。钱仍然主要从向 Anthropic 付费的团队和向云厂商买 Claude 接口的企业里来，这篇通讯回应本身不改变价目表。对普通程序员来说，更实际的一步不是加入定义之争，而是打开[那篇初步实验](https://xinyadu.github.io/blog/claude-code-sabotage.html)，看作者怎么改任务表述、怎么记录回合数和费用；如果要在自己的仓库里复现，也要把文内「更大样本后质量差距不结论」一并读完，不要只截标题。设计师、电商卖家、老师这些不完全靠编程代理的人，不必把这条当成自己工具「被投毒」的证据。本轮没有核验到一条专门讲解这次实验的跟练视频，也就不列教程；要看官方怎么讲 Claude Code 的用法，仍以 Anthropic 自己的产品说明为准。

### 谷歌在比利时停工：争议的是规划许可和河水冷却，不是新模型

[BBC](https://www.bbc.com/news/articles/c9m2jz4vnmreo) 今天上午写，谷歌已暂停在比利时 Farciennes 一座人工智能数据中心的施工。当局称之为 “illegal construction”。谷歌的声明是：工程暂停，“pending additional guidance”，并说「we have operated in Belgium for over 15 years and remain committed to complying with local laws」。瓦隆大区政府发言人 Nicolas Yernaux 把缺少正确规划许可称为 “major offence”。BBC 还写，这个项目因规划许可变更已经诉讼数月；据当地媒体，谷歌希望把冷却方案从风冷改为从附近的 Sambre 河取水，地方当局拒绝后工地仍继续施工，附近居民和环保组织提出了担心。稿面也提到，针对数据中心能耗的反对声在多地都在变大。我没有打开法院或规划原件，不补充许可编号、取水量，也不编造处罚决定。

我个人的看法是：被直接碰到的是谷歌自己的欧洲算力扩张，以及 Farciennes 当地的规划、用水和居民关系。表面受影响的还有向谷歌云或 Gemini 相关服务采购的企业——但停工会不会改变某一种模型的供应，BBC 这篇并没有写，这里也不去推。真正可能改账本的，是数据中心工程、冷却设备和当地施工承包，不是又一个聊天机器人套餐。普通开发者今天做不了什么「上手教程」；如果公司正在谈欧洲机房或用水许可，把这篇和当地规划文件放在一起看，比转述「谷歌被叫停」五个字有用。自媒体如果要写，建议把停工范围限定在这一座工地，不要写成谷歌在欧洲全面停建。

### 补录：日本那份还没进议会的 AI 法修正草案

[Japan Times](https://www.japantimes.co.jp/news/2026/11/28/japan/politics/japan-revise-ai-law-penalties/) 的发表时间是 2026-11-28T08:39+09:00，约北京 15:39，早于昨晚 20:55 的稿件冻结，今天按补录写，并不去改已经上线的 11-28 那篇。标题是 Japan to revise AI law to introduce penalties。稿面写：政府的人工智能战略小组已经就修正案纲要整理出草案轮廓，政府拟据此尽快定稿并提交国会；现行法于 2025 年 5 月通过，主旨偏促进利用，虽允许对 AI 服务提供者调查和指导，但被认为约束偏弱。纲要要求先进 AI 服务提供者采取措施防范网络攻击——稿面写，这表观上想到了提供 ChatGPT 的 OpenAI，以及开发 Claude 的 Anthropic——并要求向政府报告与 AI 相关的严重事故。政府将获得劝告和命令权，并可处罚不服从命令的经营者。具体罚金数字，这篇里没有写，我也不编。

Nikkei Asia 有一篇同主题的 [AI firms with poor safeguards face inspections under Japan draft law](https://asia.nikkei.com/business/technology/artificial-intelligence/ai-firms-with-poor-safeguards-face-inspections-under-japan-draft-law)，栏面日期更早，在 11 月 26 日晚，只作对照，不把它当成今天的首发。IT之家今天的[中文转述](https://www.ithome.com/1/034/152.htm)也指向同一条线。

我个人的看法是：如果草案按这个方向进国会，直接要做合规准备的是在日本有较多用户的先进 AI 服务提供者，稿面点到的是 OpenAI 和 Anthropic，实际范围以将来的正式文本为准。日本国内的云厂商、系统集成商和向这些模型做二次开发的公司，可能会先被客户问起事故报告和安全措施怎么写。这不是今天就能上线的产品功能，也不是已经生效的罚则。做对日业务的法务和安全负责人，值得把 Times 这篇和将来的内阁会议材料对照着读；普通程序员、店主、老师不必根据中文标题里的「违者将受处罚」去改自己的日常工具。本轮没有核到官方英文立法全文，只以 Times 这篇为准。

## 工具与产品

### YC 拍了一集内部的持久代理 harness，叫 QM，不是新的 Launch

Y Combinator 官方账号在北京时间今天 0:45 发了[这条帖](https://x.com/ycombinator/status/2126719032439292126)（UTC 16:45:04 · 11-28），介绍 Full Stack 一集里，Josh France 和 Regan Bell 以 YC Labs 内部搭建的开源系统 QM 为例，讲怎样把持久代理接到共享工具、上下文和工作流上，使它们更像组织里的同事。帖内的章节包括：YC 自己怎么用代理、持久 agent harness 长什么样、怎样在 Slack 里用、怎样给代理目标和算力预算、团队拿代理做什么、代理仍会在哪里失手，以及工程师的角色如何转向定方向、审工作和在偏离时介入。同一线程链到 YouTube 上的 [We Built An AI Coworker At YC That You Can Use For Free](https://www.youtube.com/watch?v=2e0fJekCBxk)。我核过 oEmbed，标题就是这一句，作者是 Y Combinator，页面可以打开；我没有把视频逐段看完，标题里的 “You Can Use For Free” 以 YouTube 页为准，不能据此写成已经对外公布了某种许可证、安装步骤或收费方案，更不能把它写成新的 YC 批次或 Demo Day 项目。YC 博客这一窗没有新文，launches.json 也没有新公司。

我个人的看法是：这条对已经在团队里跑代理、尤其是想把代理接到 Slack 和内部系统上的工程负责人和程序员更有用。YC 自己并不是靠这一集向大家按月收费；它展示的是实验室内部怎么用，以及一集免费可以点开的视频。普通开发者可以先看完官方这一集，再决定要不要找仓库或文档——找到之前，不要根据标题里的 Free 去做部署承诺。设计师、电商卖家、老师如果只是偶尔用聊天机器人，这条不必硬跟。官方视频就在上面这一条链接里，我没有另外再找「同类操作参考」。

### 补录：Ming-Image-0.2-Design 是 11 月 25 日就放到网上的设计向生图模型

今天 IT之家写了[蚂蚁百灵开源 Ming-Image-0.2-Design](https://www.ithome.com/1/034/198.htm)，栏面时间是 18:57。我核对了官方页：[Hugging Face inclusionAI/Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) 的 createdAt 是 UTC 04:02 · 11-25，约北京 12:02，最后修改在 11 月 26 日晚上，许可是 MIT，任务类型是 text-to-image，卡片把规模写成 DiT 6B。[ModelScope 上也有同名页](https://modelscope.cn/models/inclusionAI/Ming-Image-0.2-Design)。所以这不是今天才开源的模型，只是今天中文报道更集中，按补录写进 11-29，并不去改 11-25 到 11-28 已经上线的精选。

模型卡英文正文写：这一版改进了复杂构图、光照和文字渲染，可用于电商主图、界面设计稿和空间效果图；上一代图层分解模型 Ming-Image-0.1-Design-Layer 已经能把设计图拆成透明图层，这一升级进一步细化到角色部件，给后续编辑和动效提供素材。卡片还写，截至 2026 年 11 月 25 日，在 Artificial Analysis 的 AA-Image-T2I v2.1 上，它是开放权重模型总榜第一。这句话的日期和榜单名称都以卡片为准，不是今天的新排名。同一张表里，0.2 这一行的 Blog、Skills、Demo 是破折号，我没有另核到一篇可对栏面时刻的官方博客；IT之家写「图层分解模型计划下周开源」，官方卡片上没有等同的句子，这里不采用。

我个人的看法是：做电商主图、海报和界面草稿的设计师，以及要自己出图的店主、自媒体，会比通用聊天用户更先用到它。蚂蚁集团把权重按 MIT 放出来，并不等于把设计业务改成按这套模型按次收费；真正能直接下手的，是愿意在自己机器或云主机上拉权重的人。程序员如果要集成，先从 Hugging Face 卡片上的 Quick Start 和许可条款看起，不要只记住「开源榜第一」。本轮没有核验到一条针对 0.2 这一版的跟练视频，也就不列教程，以免把旧版或其它生图工具的演示安到今天这条补录上。

## 论文与科研

### 补录：李政道研究所在 11 月 28 日宣布启动 AI 驱动的自主物理实验室

这件事发生在昨天。中新网今天的报道[《开启基础科研新征程 李政道研究所迎来建所十周年》](https://www.chinanews.com.cn/gn/2026/11-29/10739595.shtml)写，2026 年 11 月 28 日，上海交通大学李政道研究所十周年高质量发展大会在李所天问厅举行，「大会上，AI驱动的自主物理实验室官宣启动」，并注明「上海交通大学供图」。中新网对实验室的表述是：以重大基础物理问题为导向，发展 AI 驱动的自主科学发现新范式，同步培育物理与 AI 复合型人才。会上有校长丁奎岭院士、所长张杰院士致辞。更细的首批方向，我是在[东方财富的转述](https://finance.eastmoney.com/a/202611293942454256.html)里看到的：实验室面向「极端宇宙条件下物质的起源与演化」，首批依托 PandaX 暗物质探测、海铃中微子望远镜、JUST 光谱望远镜和 DCI 激光聚变等平台，并写了三年内形成智能探测与触发原型、科学数据基础设施、领域基础模型和科学智能体等阶段性成果。这些平台名单和三年目标以东方财富为来源；我打开[李所官网首页](https://tdli.sjtu.edu.cn/)时，仍能看到十周年大会的预告，没有核到一条可对栏面时刻的所内新闻稿，所以不把这些细节改写成「研究所官网今天发布」。

我个人的看法是：这条首先改变的是基础物理实验的组织方式，不是消费级聊天工具。被点到的实验平台是暗物质、中微子、天文和激光聚变，相关的是交大、李所，以及这些装置的合作单位；模型公司不会因为这一条就多卖出一个订阅。对做科学智能体、实验触发和科研数据基础设施的工程师来说，值得跟进的是实验室以后会不会公开工具或数据接口，而不是今天就去「报名试用」。老师如果想跟学生讲 AI for Science，可以用中新网这篇说明：启动的是一个还要在真实装置上接受检验的实验室，不是已经交出新发现的论文。本轮同样没有核到跟练视频。

## YC 动态

今晚约 20:54 再打开 launches.json，hits 总数是 3544，比今早少 1，栏顶仍是 11 月 25 日的 [Nutmeg](https://www.ycombinator.com/launches/Y8R-nutmeg-the-notetaker-purpose-built-for-meetings-with-screen-shares)，后面仍是 Altair Health、Light Anchor、Dynamite、boat 这些已经出现过的名字，没有新的 Launch YC。YC 博客栏顶还是 11 月 25 日 Beacon Health 的两篇入职故事。[Demo Day 页](https://www.ycombinator.com/demoday)仍写 F26 Demo Day 在 Wednesday, December 2nd。和 YC 有关、今天值得写进正文的，只有上面那条 QM 视频，不是新公司发布。

## 今日机会总结

今天不是大厂发布日。能动手的机会，反而集中在把日期看清楚之后剩下的几件事：用 Claude Code 跑长任务的人，可以把 Anthropic 的否认和那篇初步实验放在一起读，不要只记住「破坏」或「否认」其中一个词；想看团队里的持久代理怎么接 Slack 和内部工具的人，可以直接打开 YC 官方那一集，但先不要根据标题里的 Free 去做上线承诺；做电商主图或界面草稿的人，可以去拉 11 月 25 日就放出来的 Ming-Image-0.2-Design，许可核到的是 MIT，榜单口径以模型卡上「截至 11 月 25 日」那一句为准。日本的草案和比利时的停工，改的是合规和选址的预期，不是今天就能点开的新按钮。李所的实验室同样如此，它昨天宣布启动，并不等于已经交出可以下载的科研模型。

## 普通人今天就能做的 3 件事

1. **经常用 Claude Code 做长任务、写内核或改模型训练脚本的程序员：** 打开 TechCrunch[这篇通讯转述](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)，把 Arbus 的原话和 Fable 5「上线头两天」那句旧说明读完，再打开[那篇初步实验](https://xinyadu.github.io/blog/claude-code-sabotage.html)，看作者怎么改任务表述、怎么记录回合数。若要在自己的仓库里试，请把文内「更大样本后质量差距不结论」一并记下，不要把一篇 Preliminary Study 写成已证实的产品行为。

2. **正在给团队搭代理、尤其想把代理接到 Slack 或内部系统上的工程负责人和程序员：** 打开 YC 官方视频 [We Built An AI Coworker At YC That You Can Use For Free](https://www.youtube.com/watch?v=2e0fJekCBxk)，对照官方帖里的章节（Slack、目标与算力预算、代理仍会失手的地方、人如何介入）。看完之前，先不要根据标题里的 Free 去写安装文档或许可证结论；仓库和收费口径以日后官方说明为准。

3. **要出电商主图、界面草稿或空间效果图的设计师、店主和自媒体：** 打开 [Ming-Image-0.2-Design 的 Hugging Face 页](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)，先确认许可是 MIT，再按卡片上的 Quick Start 拉 6B 权重做几张自己的图。榜单那句「开放权重第一」的日期是 11 月 25 日、榜名是 AA-Image-T2I v2.1，不要写成今天刚刚登顶。图层分解那一档仍以 0.1-Design-Layer 和卡片原文为准，不要把「下周开源」当成已经可以下载的事实。
