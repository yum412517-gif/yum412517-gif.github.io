---
layout: post
title: "AI 每日精选 | 2026-12-06：不是今天就被破解，但迁移要提前"
date: 2026-12-06 21:00:00 +0800
categories: [AI 新技术, AI 最佳实践, AI 实用干货]
excerpt: "今天常用官方栏里仍然没有新的对话旗舰，YC 的 F26 Demo Day 官方页也还是那句 will be held on Wednesday, December 2nd。隔夜最硬的材料，是 OpenAI 和 Anthropic 的联合声明：两边在测试未发布模型时，各自发现了部分保护互联网的密码学里的弱点，但原文写得很清楚，这不是对公众的即时威胁，也不影响 NIST 的后量子标准。OpenSSH portable 在 12 月 5 日的一次提交里加入了复合算法 ssh-mldsa87-p384，说明里写着尚未默认启用。今晚还补记了几件前两天就挂在官网上、但更早精选没写过的事：YouTube 开始把完全由 AI 生成的曲目排除出订阅分成，Amazon Bedrock 上架了智谱 GLM 5.4，微软发布了 MAI Transcribe 2.5，MiniMax 写了 M4 背后的 Forge V2.0，Vals AI 公开了评测基础设施 Valkyrie。观点是不是今天就被破解，但迁移要提前。"
---
![AI 每日精选封面 2026-12-06](/assets/2026-12-06-ai-daily-digest-cover.jpg)

> 先说明一下：素材是我借助 AI 收集整理的，时间都按北京时间。写着「据 X 摘要」的，是 X 平台自动生成的新闻摘要，我暂时没找到一手来源，大家看的时候打个折。每条后面关于行业、公司、赚钱机会的判断都是我个人的看法，不是事实，更不是投资建议。教程视频都是网上公开的，标了「同类操作参考」的，讲的是同一类操作，不是针对这款新产品本身。

## 不是今天就被破解，但迁移要提前

今天是周日。我把常用的官方栏又过了一遍：OpenAI 新闻栏顶还是隔夜那篇和 Anthropic 的联合声明，下面仍是已经写过的加州协议和客户故事。Google 公司博、DeepMind、Hugging Face、GitHub、AWS 新闻博、苹果开发者新闻和 YC 博客，都没有今天新的旗舰主文。官方 X 上，OpenAI、Anthropic、Google、xAI、Meta、英伟达主账号、微软、Hugging Face、YC 这些号，从今天凌晨到晚上几乎没有原发非回复帖。英伟达的 AI 账号只转了一条戴尔的视频，不算新产品。

F26 Demo Day 的官方页今晚仍是 200，正文却还写着 The F26 Demo Day will be held on Wednesday, December 2nd。现在已经是 12 月 6 日晚上，仍不要只因为日期过了，就判断官方已经公布成绩单。Launch YC 页顶也还是前两天已出现过的 Velvet，没有本窗新的 Launch。

隔夜真正硬的材料，不是又换了一个能聊天的大模型。OpenAI 和 Anthropic 在北京时间今天凌晨先后发出几乎逐字相同的联合声明：两边在测试未发布模型时，分别发现了部分保护互联网的密码学中的弱点；他们同时写，这些发现不是对公众的即时威胁，也不影响 NIST 的后量子标准。Hacker News 上这篇声明从早到晚都在首页前面。跟这件事能对上、但又容易写过头的，是 OpenSSH portable 在 12 月 5 日的一次提交：仓库里加入了复合算法 `ssh-mldsa87-p384`，提交说明却写着 Not yet enabled by default。

今晚还补进几件署在 12 月 3 日到 5 日、但更早笔记里没写下的官方稿。YouTube 官方博在讲艺人保护和订阅分成；Amazon Bedrock 宣布智谱的 GLM 5.4 一般可用；微软 AI 发布了转写模型 MAI Transcribe 2.5；MiniMax 把 M4 背后的强化学习系统 Forge V2.0 写成了研究博；Vals AI 把内部用的评测基础设施 Valkyrie 公开了。这些都留在今天的 12-06 稿里，不会追补进已经上线的 12-05 精选。

不是今天就被破解，但迁移要提前。有的产品前两天就挂在官网上了，今晚只是补记。

个人观点，不构成投资、采购或技术选型建议。数字和能力边界以各条原文为准。

## 今天最值得看的几件事

1. **OpenAI 和 Anthropic 的联合声明，核心不是「加密已经被解开」，而是发现了弱点、决定把自身系统的迁移提前到 2027 年上半年。** 官方页是 [Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography)，Anthropic 侧是 [同题声明](https://www.anthropic.com/news/joint-statement-cryptography)。两家都写这些弱点不影响 NIST 后量子标准，也不是对公众的即时威胁。

2. **YouTube 正在把完全由 AI 生成的曲目排除出订阅分成，歌声检测也只是开始向参与艺人推出。** 官方博是 [How we're protecting and rewarding artists as AI changes music](https://blog.youtube/news-and-events/youtube-ai-music-artist-protections/)。栏面是 12 月 4 日，不是今天才首发。

3. **智谱 GLM 5.4 出现在 Amazon Bedrock 上，这是云上架，不是今天发布了全新旗舰。** 官方公告是 [GLM 5.4 by Z.ai is now generally available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/)。适用对象写的是符合条件的企业客户。

4. **OpenSSH portable 加了复合签名算法，但提交说明写着尚未默认启用。** 提交是 [openssh/openssh-portable@fc6f265](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94)，时间在 12 月 5 日，不要理解成今晚发了正式版。

5. **微软的 MAI Transcribe 2.5 是 12 月 3 日的官方发布，今晚补记；定价页写的是每小时音频 0.10 美元。** 官方博是 [MAI Transcribe 2.5: The new frontier of speech recognition](https://microsoft.ai/news/mai-transcribe-2-5/)。Hacker News 今天在讨论它，并不等于今天才首发。

## 模型发布

### 智谱 GLM 5.4 上了 Bedrock，公告里的 750B 和对标 2T–3T 是厂商口径

AWS What’s New 的条目是 [GLM 5.4 by Z.ai is now generally available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/)，RSS 时间 Fri, 04 Dec 2026 21:43:00 GMT，约北京时间 12 月 5 日 05:43。文档入口在 [Amazon Bedrock 的 Z.ai model cards](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html)。12-05 的笔记没有写下这条，今晚补上，但不把它说成「今天才首发」。它也不是智谱今天发布了全新旗舰，更早的云上架已经在别的窗口出现过。

公告原句把架构写得很具体：GLM 5.4 is Z.ai's first model built on a Loop Transformer architecture. It runs 28 layers of the GLM-5 base model across two iterations, so it reasons more deeply at a 750B-parameter scale without adding parameters。后面那句 Z.ai reports intelligence comparable to models with 2T to 3T parameters，是官方转述的厂商口径，我没有把它写成已经核实的第三方总榜对等。上下文官方写 1-million-token context window，输出最多 128K tokens；推理档位是 Low、High 和 Highest，用来在延迟、token 消耗和任务难度之间取舍。可用性必须保留限定：available to eligible enterprise customers，and is accessible through the US and Global cross-Region inference profiles。我今晚没有抄到完整价目或区域名单，也就不编每 token 多少钱，更不写成中国区已经上架。

做游戏、视频和 3D 设计工具的团队，会比较关心公告里提到的「编码能力延伸到传统软件开发之外」。AWS 收的是 Bedrock 调用费，智谱是模型提供方，付钱的是已经有 AWS 企业资格、并走跨区域推理配置的客户。在这些前提里的程序员，今天可以先打开 model cards，确认账号是否在适用范围内，再在自己的环境里跑一道编码或长上下文任务，对比已有模型的延迟和费用。设计师如果只是想试用，先问清楚所在公司有没有这笔预算和权限，不要把「750B 规模」理解成必须自己准备一张能塞下 750B 参数的卡——公告写的是循环使用 28 层、不增加参数。自媒体不要写成「国产 750B 已经在全世界的 Bedrock 上对标 3T」。

我没有找到专门讲 GLM 5.4 这一档在 Bedrock 上架的上手视频。YouTube 上这条 [02.Amazon Bedrock 中文入门使用教学 - 启用模型(模型访问权限)](https://www.youtube.com/watch?v=P6yWLaOkejY) 今晚可以打开，讲的是怎么在控制台打开模型访问，不是 5.4 的评测复现，标成「同类操作参考」。

### 微软的 MAI Transcribe 2.5 是 12 月 3 日发布的，榜分要按官网引用看

官方博 [MAI Transcribe 2.5: The new frontier of speech recognition](https://microsoft.ai/news/mai-transcribe-2-5/) 栏面是 Dec 3, 2026，页内 `datePublished` 为 2026-12-03T17:02:08+00:00，约北京时间 12 月 4 日 01:02。12-03 到 12-05 的精选都没写进这条，所以今晚补上。Hacker News 今天下午有讨论，条目是 [同题](https://news.ycombinator.com/item?id=50780836)，不要据此说成今天才发布。

官网写 Today we’re releasing MAI Transcribe 2.5，并称它在转写、说话人分离、最多 10,000 个关键词、65 种语言上都超过上一版 MAI Transcribe 2，定价是每小时音频 0.10 美元；还写一小时音频能在 6 秒内处理完。相对改进都是官网口径：在此前已支持的 60 种语言上，词错误率相对上一版降 23%；复杂会议里的 Word Diarization Error Rate 降 66%。FLEURS 上官网写它在 64 种语言里排第一、平均词错误率 4.5%，并在脚注说明塞尔维亚语因文字系统不同被排除。David AI 的独立语音识别榜、以及 Artificial Analysis 的精度-延迟 Pareto 前沿，都是官网引用；和 Scribe v3、GPT-Transcribe、Gemini 3.5 Transcribe 的倍数对比，脚注写速度因子来自 Artificial Analysis，吞吐和延迟则是内部测量。我今晚没有去把这些榜单重新跑一遍，也不把「第一」写成我自己核实的结果。

入口写的是 Microsoft Foundry、OpenRouter、Microsoft Labs 和 Vercel。[Foundry 模型目录里的 MAI-Transcribe-2.5](https://ai.azure.com/catalog/models/MAI-Transcribe-2.5) 今晚可以打开。微软自己的模型试玩页我这边打开是 403，所以不以那一页为准。

呼叫中心、医院会议记录、播客字幕和销售跟进，都会用上「谁在什么时候说了哪句、专有名词还不能写错」这种能力。微软和转售平台按音频时长或 API 调用收费，付钱的是已经能接入 Foundry 或 OpenRouter 的团队。程序员可以先准备一份带产品名、人名和药品名的词表，按官网的 10,000 词上限做一次关键词约束转写，再抽查说话人标签对不对。老师如果拿它转课堂录音，先确认数据是否允许离开本地，也别把自动稿直接发给学生当正式笔记。小店主和自媒体用来出字幕可以，但嘈杂环境和口音条件下，仍要抽听一段原文。我没有找到专门讲 2.5 这一档的上手视频，就不拿一门更早的 Azure 语音入门课来充数。官方博和 Foundry 目录是今晚能核实的入口。

## 工具与产品

### YouTube 的三项更新都还在推出过程中，官网没写广告分成怎么算

官方博是 [How we're protecting and rewarding artists as AI changes music](https://blog.youtube/news-and-events/youtube-ai-music-artist-protections/)，栏面 Dec 04, 2026，作者栏 Waleed Diab。页内 `datePublished` 为 2026-12-04T21:40:00+00:00，约北京时间 12 月 5 日 05:40，当时的笔记没有写入，今晚按补录处理。TechCrunch 隔夜有转述，成稿仍以官网博为准。

官网写 today 分享三项更新，限定词要留下来。第一，许多艺人已经在用形象检测工具找冒用自己面孔的 AI 视频；今天开始向艺人及其代表推出一套检测歌声的新工具。原文是 automatically scans YouTube for AI-generated content that simulates a participating artist's voice，找到匹配后由艺人选择是申请删除还是保留。不要写成已经对所有艺人、全部存量视频自动下架。第二，they're currently rolling out changes to exclude tracks that are fully AI from subscription payouts，理由是用户为音乐订阅付的钱，应当惠及创作这些音乐的人。官网没有写广告分成是否仍保留，也没有定义「fully AI」的具体规则，更没有给出被排除曲目的数量，这些我也不补。第三，推荐侧写要减少低质量 AI 曲目的扩散，并写 they now label songs on YouTube and YouTube Music when AI plays a significant part in making them。文中引用的环球音乐集团、Daddy Yankee、Create Music Group 的表态，是引语，不是 YouTube 自己的效果数据。

唱片公司和已经在 YouTube 上发行的艺人，会直接碰到分成和标记规则；做 AI 配乐工具的公司，以及靠大量生成曲目铺订阅歌单的团队，面对的是平台规则收紧。YouTube 继续向订阅用户收费，再按自己的规则给权利人分成。自媒体和音乐区作者今天就能做的，是打开官网博，看自己的曲目有没有被标成 AI 显著参与，并确认发行渠道是不是「完全由 AI 生成」的轨道。设计师如果只是给视频配一段生成音乐，先分清订阅分成和广告分成是两件事，别拿媒体标题里的推测当规则。普通听众没有因此获得一个新的创作工具，只是以后在 YouTube Music 里可能会看到更多标记。

我这边今晚没能核实到一条既打得开、又专门讲这次政策的教程视频，就不拿旧的 Content ID 入门课来充数。操作说明以这份官方博为准。

### Vals AI 把 Valkyrie 公开了，12 小时变不到 1 小时是他们自己的对照

官方博 [Valkyrie: A distributed system for running evaluations at scale](https://www.vals.ai/blogs/valkyrie) 栏面是 Engineering 12/04/2026，开篇写 today we're making it public。对应说明还在 [文档](https://docs.valkyrie.vals.ai/introduction/what-is-valkyrie) 和仓库 [vals-ai/Valkyrie](https://github.com/vals-ai/Valkyrie)。12-05 的采集窗其实已经覆盖到这篇，当时笔记漏了，今晚补上，不当成今天才开源。

它被写成一套用来大规模跑 agent 评测的基础设施：托管平台负责数据集、agent 和沙箱，组织里的人用同一套环境跑不同的模型–基准组合。官方同时写代码以 AGPL-3.0 在 GitHub 开源，也可以在自己的机器上跑；对大多数人来说，托管实例是更省事的起点。安装原句是 `uv tool install valkyrie-cli`，然后 `valk login`，并写目前必须自带模型密钥。另有 TUI 和给 CI 用的 Python SDK。数据集格式走 Harbor，可以从 Harbor 注册表安装后直接跑。官网把 Web 平台写成正在做、稍后会用同一套内部基础设施来支撑，不要理解成今晚已经有一个完整的网页控制台。

耗时那组数字必须搁回原文。他们写，以前 SWE-bench Verified 能让一台 EC2 每天忙上 12 小时，其中还包括基础设施出错后的重跑；换到 Valkyrie 之后，同一项基准不到一小时就能跑完。这是 Vals AI 自己的旧基础设施对照，不是随便一台笔记本上的保证。文中还写他们站点上有 40 多项基准、每月跑数十万个任务，这些是官方自述，我没有外部审计可以引用。

做模型评测、coding agent 和安全红队的公司会用得上这种统一沙箱和排队。Vals AI 如果靠托管实例和后续可能的透传计价挣钱，付钱的是要频繁跑 SWE-bench、Terminal-Bench 这类基准的研究或产品团队；自己拉代码跑，则主要消耗的是你自己的模型密钥和云沙箱账单。程序员今天可以按官方博把 CLI 装上，先用自带密钥跑一个小数据集，看日志和花费限额怎么显示，再决定要不要接到 CI。不要把「12 小时变 1 小时」写进对客户的交付承诺。我没有找到专门讲 Valkyrie 的实操视频，官方博里的安装和 quickstart 就是今晚能对上的入口。

### Together 写了 Step 5 的调用价，模型本身不是今天才发布

阶跃星辰的 Step 5，官方发布已经写进 12-01 的精选。Together AI 后来作为上架伙伴提供了 Serverless 调用。今晚补的是他们 12 月 5 日的说明博 [StepFun Step 5 API: pricing, context window and code](https://www.together.ai/blog/step-5-api)，作者栏 Sonny Khan。这是定价和调用指南，不是今天又发布了一个新旗舰。

官网上的模型字符串是 `stepfun-ai/Step-5`，上下文 1,048,576 tokens，输入支持文本和图像，输出是文本，并写支持 function calling。Serverless 价目是原文：每百万 input token 1.00 美元，cached input 0.10 美元，output 2.70 美元。缓存是自动的、尽力而为，文中写缓存条目通常大约保持一小时。他们按价目算了两个例子：1 万 input 加 2 千 output 的一次请求是 0.0154 美元；第一次读取 20 万 token 的文档是 0.2054 美元。这是示例计算，不是客户账单的中位数。他们还报告了自己的缓存测试：九组共 60 次跟进请求里，52 次从缓存读到了约 95% 的 input tokens；8 次读到 0，都出现在各组的第一或第二次跟进。这些是 Together 自己的测量。

已经在用 Together、又想把长文档或多轮 agent 放到 Step 5 上的团队，会直接对上这笔账。收钱的是 Together，模型来自阶跃，付钱的是持有 API 密钥的开发者。程序员可以把参考材料放在提示词前部、把问题放在后面，先按官方示例跑一次带缓存的跟进请求，看 usage 里有没有 cached tokens，再决定要不要把生产流量迁过去。不要把「1M 上下文」理解成每次都应该把整库塞进去，第一次完整读取仍按 1.00 美元/百万 token 计。这篇官方博本身就是操作说明，我没有另找一条对不上版本的「Step 入门课」。

## 论文研究

### MiniMax 的 Forge V2.0 是 M4 怎么训练出来的说明，不是今天新发布 M4

MiniMax 官方研究博 [Forge V2.0: Cluster-Scale Agentic RL Systems and Algorithms Behind MiniMax M4](https://www.minimax.io/blog/forge-v2) 栏面日期是 2026-12-04，Hugging Face 上的 [同题文章](https://huggingface.co/blog/MiniMaxAI/forge-v2) 写 Published December 4, 2026。M4 本身已经出现在 12-04 的精选里，今晚补的是它背后的强化学习系统，不要把 M4 再写成今天的新旗舰。

开篇写他们在发布 M2.5 时介绍过第一代 Forge，那一代先解决了能否对黑盒和白盒 agent 做端到端强化学习。V2.0 则把规模推到文中所写的 3T parameters、1M 上下文，以及 1 万加速器集群。他们写，M4 开发期间，每天有数十个 Domain-Expert RL 和 Multi-Teacher On-Policy Distillation（MOPD）任务在这个集群上并行。要解决的是训练稳定性、强化学习在配方和系统两边的正确性，以及集群效率。文中还提到预测式调度、Encode–Prefill–Decode 分离、把 agent 接入层拆成独立框架 AFlow，以及统一的 Checkpoint Service。这些都是官方对自己系统的描述。我今晚没有把文中未摘录的吞吐或稳定性百分比抄进来，也就不编一个「训练快了多少倍」。

真正会用上这篇的，是已经在做大规模强化学习、或者要自建 agent 训练集群的实验室和模型公司。MiniMax 靠的是 M4 及相关 API、产品向客户收费，这篇博文本身不是一个对普通开发者开放的训练平台。普通程序员如果只是想调用 M4，仍应走已经公布的 API 或产品入口，而不是把 Forge 当成可以在自己电脑上复现的一键框架。老师如果在课上讨论「旗舰模型的强化学习是怎么撑到集群规模的」，用官网自己的三句话——稳定性、正确性、集群效率——就够了，不必把预测调度讲成已经可采购的商品。社区里还有 M4.1 的传闻，官方账号在本窗没有对应的原发帖，我也不把它写进正文。

## 最佳实践

### OpenAI 和 Anthropic 把话说清楚了：弱点一直在数学里，不是今天突然被解开

OpenAI 的官方页是 [Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography)，Anthropic 的是 [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography)。栏面都写 December 5, 2026。OpenAI News RSS 的 pubDate 是 Sat, 05 Dec 2026 09:00:00 GMT，但 12-05 晚间采集时这篇还没出现在已查源里，当时笔记只按传闻处理。官方账号 [@AnthropicAI](https://x.com/AnthropicAI/status/2129264898932899987) 和 [@OpenAI](https://x.com/OpenAI/status/2129265016436334731) 大约在北京时间今天 01:21 发帖。Hacker News 讨论是 [同题](https://news.ycombinator.com/item?id=50775641)，今晚首页大约 1141 分。两家正文几乎逐字相同，必须按原文分层，不要写成已经公开了攻击方法，也不要写成 RSA、椭圆曲线或比特币已被破解。

他们写，近几个月在测试未发布模型时，两边分别发现了部分保护互联网的密码学中的弱点；这些弱点在底层数学里一直存在。These findings do not affect NIST’s post-quantum standards and they aren’t an immediate threat to the public。他们已迅速向美国政府报告，并就披露内容和时机密切协商。政府在 December 2 的公告中提到了这些发现。OpenAI 页把政府公告链到 [NSA 新闻稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 和 [CISA 联合声明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)。CISA 这篇我今晚打开了，发布日期是 December 02, 2026，署名是国家网络主任办公室、NSA 和 CISA；其中写 current assessment ... is that recent SI advances do not present an immediate and widespread threat to that cryptography，同时呼吁加快升级。NSA 那一页我这边直接抓取是 403，所以只保留 OpenAI 给出的链接，不假装已经核对过 NSA 正文里的每一句。

两家写，他们强烈支持政府加快转向后量子密码的呼吁，因为新标准依赖不同的数学原理，不共享这些弱点。文中明确 these weaknesses are also unrelated to Anthropic’s recent papers on lattice cryptography，并链到 [anthropics/formal-math 的 lattices 目录](https://github.com/anthropics/formal-math/tree/main/lattices)。不要把这篇联合声明和前几天的格密码论文写成同一件事。自身系统迁移的口径也要原样引用：OpenAI and Anthropic are aggressively bringing forward the migration of our own systems from several years out to the first half of 2027 with critical systems finishing migration earlier。他们还写，会在发布前测试模型的密码学能力，以便防守方有时间行动；并写 We have restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines。商业和内部模型的防护也会加强，以防止被用来开发针对广泛使用密码学的新攻击。

支付、政务、电信、浏览器和云厂商会最先被这套迁移推着走。真正能从加速迁移里接到订单的，是已经在卖后量子证书、VPN、硬件安全模块和迁移咨询的公司；OpenAI 和 Anthropic 在这篇声明里没有推销某一款新的付费安全产品。普通程序员今天能做的，不是去「复现」未公布的方法，而是先清点自己服务里的 TLS、SSH、证书和依赖，看哪些还停在只能用于经典算法的组合上。安全工程师更该对照 NIST 已公布的后量子标准，以及自己能不能在 2027 年上半年之前完成关键系统切换。老师如果在课上讨论，把「不是即时威胁」和「迁移提前」两句话一起读，比转发「加密已被破解」更负责。个人博和论坛上对某一条曲线是否「已经熟了」的推测，我不会写进官方发现清单。

YouTube 上这条 [Short course on Kyber (ML-KEM) and Dilithium (ML-DSA) by Alfred Menezes](https://www.youtube.com/watch?v=9NKm84vKALc) 今晚可以打开，讲的是 NIST 后量子标准里的密钥封装和签名，不是这两家实验室未公布的发现，标成「同类操作参考」。

### OpenSSH 的复合算法已经进了 portable 仓库，默认却还没打开

提交页是 [openssh/openssh-portable@fc6f265](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94)，标题 upstream: Add support for composite ML-DSA 87 / ECDSA p384。作者是 Damien Miller。`authoredDate` 为 2026-12-05T00:42:45Z，约北京时间 12 月 5 日 08:42；`committedDate` 为 2026-12-05T20:43:34+11:00，约北京时间当天 17:43。12-05 的笔记没有写下这条。Hacker News 今天下午开始讨论，条目是 [OpenSSH adds support for composite ML-DSA 87 / ECDSA p384](https://news.ycombinator.com/item?id=50781297)，不要把讨论日写成发布日。

提交说明写得很短：按 draft-ietf-sshm-composite-sigs-01，加入名为 `ssh-mldsa87-p384` 的复合签名，以及对应的 `ssh-mldsa87-p384-cert` 证书类型。后面还有一句关键的 Not yet enabled by default。这是 portable 仓库对 OpenBSD 上游提交的同步，并注明了 OpenBSD-Commit-ID。它不是一篇官方发行说明，也没有让我看到一个已经编号的新版本默认打开了后量子登录。复合算法的意思，是把后量子的 ML-DSA 87 和经典的 ECDSA P-384 绑在一起用，而不是「从此只剩后量子、经典算法已经作废」。

SSH 仍然是服务器、网关和运维工具里最常见的登录通道之一。OpenSSH 本身是开源软件，这次提交不会单独变成一项对用户收费的产品；云厂商和设备商如果跟进发行版，收费仍在他们自己的支持合同里。运维和安全工程师可以先读提交说明和那份 IETF 草案，在测试环境里观察算法名，而不是在生产上打开一份尚未默认启用的实现。普通个人用户没有因此需要今晚重装系统。把它和上面的联合声明放在一起看是有意义的：实验室在谈迁移时间表，SSH 这种基础软件也开始出现具体算法名，但中间还隔着「默认启用」和「正式发版」两步。

同一条 Menezes 的 [ML-KEM / ML-DSA 短课](https://www.youtube.com/watch?v=9NKm84vKALc) 也可以当作理解 Dilithium（ML-DSA）的同类参考，它讲的不是这次 OpenSSH 提交本身。

## YC 动态

F26 Demo Day 的官方页 [ycombinator.com/demoday](https://www.ycombinator.com/demoday) 今晚仍是 200，正文仍写 The F26 Demo Day will be held on Wednesday, December 2nd。页上提供 FAQ、Startup Directory 和 Launch YC，没有已经开始、已经结束或路演结果的表述。第三方「我们去了现场」的文章不是 YC 官方成绩单，我也不用那些文章里的批次规模或投资数字来写今天的头条。

Launch YC 晚间的总数是 3549，上午场记下的是 3551，可能是计数波动，页顶名单没有出现新公司。最前面仍是 12 月 5 日已经出现过的 [Velvet](https://www.ycombinator.com/launches/Z2t-velvet-building-a-model-that-my-grandparents-can-talk-to)。晚间票数：Velvet 5 票，Adalat AI 8 票，Yogurt 仍是 14 票，OneCLI 仍是 2 票。默认还是不靠这几票上头条。YC 官方博客本窗也没有新主文。

做客服语音或法院技术的团队，如果前两天已经在看 Velvet 或 Adalat AI，可以继续按 Launch 页联系，但这仍是销售线索，不是 Demo Day 官方结果。普通开发者今天同样没有看到可公开下载的新权重。

## 今日机会总结

今天没有新的闭源对话旗舰，也没有 YC 官方公布的 Demo Day 成绩单。能马上动手的，多半是迁移和补记下来的可用入口：把密钥和协议清点一遍，看 Bedrock 上的 GLM 5.4 自己有没有资格调用，或把会议录音送到已经上线的 MAI Transcribe 2.5。Vals AI 的 Valkyrie 给评测团队多了一个可自托管的选项，Together 则把 Step 5 的价目和缓存行为写清楚了。OpenSSH 的新算法名值得跟，但还不能当成已经默认开启的生产特性。

支付、政务、电信和云基础设施会最先碰到后量子迁移；语音转写、企业模型和音乐分成，则分别对上客服、AWS 企业客户和在 YouTube 上发行的艺人。赚钱的人大多已经写在官方页上了：AWS 和 Together 收调用费，微软和转售平台按转写时长或 API 收费，YouTube 继续向订阅用户收费后再按新规则分成，Vals AI 若走托管实例也会向评测团队收费。这些都不是投资建议，只是把「谁在向谁收费」对回原文。

## 普通人今天就能做的 3 件事

1. **做线上服务或公司仓库安全的程序员，先读 [OpenAI / Anthropic 的联合声明](https://openai.com/index/joint-statement-recent-advances-cryptography) 和 [CISA 12 月 2 日的联合声明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)，再把 TLS、SSH、证书和依赖里仍只支持经典算法的地方列出来。** 声明写的是不是对公众的即时威胁，同时也把他们自己的迁移提前到了 2027 年上半年。不要去追未公布的攻击方法。OpenSSH 那次 [复合算法提交](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94) 可以列入观察清单，但原文写着尚未默认启用，不要今晚就在生产上打开。昨天精选里写过的 Grok Build 后量子模板，如果所在组织符合条款，也可以继续当辅助，PR 仍然要人审。

2. **经常转写会议、客服电话或课程录音的人，可以打开 [MAI Transcribe 2.5 官方博](https://microsoft.ai/news/mai-transcribe-2-5/) 和 [Foundry 模型目录](https://ai.azure.com/catalog/models/MAI-Transcribe-2.5)，先用一份带专有名词的音频做试转。** 官网写的是每小时音频 0.10 美元，并支持最多 10,000 个关键词。先抽查说话人标签和术语是否写对，再决定要不要换掉现在的转写工具。已经有 AWS 企业资格的开发者，则可以按 [Bedrock 的 GLM 5.4 公告](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/) 和 [model cards](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html) 确认自己是否在适用的跨区域配置里，再跑一道编码任务看延迟和费用。

3. **在 YouTube 或 YouTube Music 上发行音乐的创作者，读一遍官方博 [How we're protecting and rewarding artists as AI changes music](https://blog.youtube/news-and-events/youtube-ai-music-artist-protections/)，看自己的曲目是否被标成 AI 显著参与，以及发行通道是不是「完全由 AI 生成」的轨道。** 订阅分成的新规则还在推出，官网没有写广告分成是否保留，也就不要按传闻去做发行决策。如果只是给视频配一段生成音乐，先分清订阅分成和广告分成是两回事。
