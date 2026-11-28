---
layout: post
title: "AI 每日精选 | 2026-11-28：英文栏没写到的开源，先回俄文署文看许可、体积怎么算、和产品里是不是同一版"
date: 2026-11-28 21:00:00 +0800
categories: [AI 新技术]
excerpt: "今天欧美大厂的官方栏没有新的模型或产品主文。要写的是昨天精选漏收的一批 Sber 俄文署文：栏面都是 11-27，当时英文栏只看得到 GigaEdge Enhance，GigaAM-v4、Multilingual-v2 和端侧 GigaEdge LLM 还没有英译。这几档许可核到的都是 MIT，但体积不能只看开头那句 73 MB，开源权重和音箱产品里能做的事也不是同一份清单。中段补记栏面写 Nov 27、RSS 今早才出现的 CloudWatch 与 Timestream，和 AI 主线关系不强。观点是英文栏没写到的开源，先回俄文署文看许可、体积怎么算、和产品里是不是同一版。"
---
![AI 每日精选封面 2026-11-28](/assets/2026-11-28-ai-daily-digest-cover.jpg)

> 先说明一下：素材是我借助 AI 收集整理的，时间都按北京时间。写着「据 X 摘要」的，是 X 平台自动生成的新闻摘要，我暂时没找到一手来源，大家看的时候打个折。每条后面关于行业、公司、赚钱机会的判断都是我个人的看法，不是事实，更不是投资建议。教程视频都是网上公开的，标了「同类操作参考」的，讲的是同一类操作，不是针对这款新产品本身。

## 英文栏没写到的开源，先回俄文署文看许可、体积怎么算、和产品里是不是同一版

今天把常用的官方栏又过了一遍。OpenAI、Anthropic、Google、GitHub、NVIDIA、Microsoft 这些地方，栏顶仍停在更早的稿件，没有一篇 11-28 当天的模型或产品主文。Anthropic 新闻页顶上写着 November 28，那只是当天的日期眉题，精选稿还是 11 月 9 日的 Fable 5.2；有快讯把 Haiku 5.5 写成今天发布，官方那条的日期其实是 10 月 7 日，不能拿来充今天的头条。

真正要补的，是昨天那篇精选漏掉的几篇 Sber 署文。昨天写了 [GigaChat 4](https://giga.chat/blog/posts/gigachat-4) 和 [GigaEdge Enhance](https://giga.chat/blog/en/posts/giga-edge-enhance-sdk)，当时主要看的是[英文博客](https://giga.chat/blog/en)。同一天俄文栏里还有 GigaAM-v4、Multilingual-v2 和端侧的 GigaEdge LLM，栏面日期都是 11-27，更新时间在昨天下午到晚上，早于昨天稿件冻结，只是当时没有英译，英文同地址是 404。今天把它们按补录写进来，并不去改已经上线的 11-27 那篇。英文栏没写到的开源，先回俄文署文看许可、体积怎么算、和产品里是不是同一版。

个人观点，不构成投资、采购或技术选型建议。数字和能力边界以各条原文为准。

## 今天最值得看的几件事

1. **补录：Sber 放出 GigaAM-v4 和 Multilingual-v2，流式识别，21 种语言。** 官方[俄文署文](https://giga.chat/blog/posts/giga-am-v4)栏面是 11-27，没有更精确的钟点；页面记录的更新时间是 UTC 11-27 08:43，约北京 16:43。没有英译。官方把 v4 写成不超过 3 亿参数这一档里、俄语和英语识别质量的 SOTA，把 Multilingual-v2 写成在独联体语言上大幅领先的开放模型，并在欧洲语言上超过领先的开放模型。这些都是他们自己的测量，完整对照在[v4 模型卡](https://huggingface.co/ai-sage/GigaAM-v4)和 [Multilingual-v2 模型卡](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2)的 WER 表里，表上并不是每一格都由他们领先。两张卡和 [GitHub 仓库](https://github.com/salute-developers/GigaAM)的许可都是 MIT，和昨天 GigaChat 4 那档 37B 的个人非商用许可不是一回事。

2. **补录：同日开源的 GigaEdge LLM，是跑在设备 CPU 上的智能家居模型。** [署文](https://giga.chat/blog/posts/giga-edge-llm)同样是 11-27、无英译，更新时间约北京 19:52。开头写约 1.29 亿参数、量化后 73 MB；后文把口径说完整了：full-Q4_0 下主干是 73 MB，带四个 MTP 头是 91 MB。[模型卡](https://huggingface.co/ai-sage/GigaEdge-LLM)把这份带 MTP 头的 GGUF 写成 90.6 MB，和 91 MB 是同一档。[SDK 说明](https://github.com/salute-developers/giga-edge-sdk)还写了，若要搭完整的离线语音助手，另外还要下一份 542 MB 的 [GigaEdge-Models](https://huggingface.co/ai-sage/GigaEdge-Models)。开源权重只会管家，音乐和定时器不在这份模型里；许可是 MIT。

3. **中段：栏面写 Nov 27、RSS 今早才进订阅源的两条 AWS What’s New。** [CloudWatch 的基础 OpenTelemetry 富化](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-opentelemetry-enrichment/)不另收费，RSS 落到北京 11-28 05:03；[Timestream for InfluxDB 3 异构集群](https://aws.amazon.com/about-aws/whats-new/2026/11/influxdb-heterogeneous-cluster/)让 writer、reader、compactor 可以各选规格，RSS 落到 06:30。它们和模型主线关系不强，昨天就留到今天，只作中段，不把「不另收费」理解成所有富化都免费。

## 模型发布

### GigaAM-v4 和 Multilingual-v2：俄语和 21 语种的开源识别，先看他们自己的表

[署文](https://giga.chat/blog/posts/giga-am-v4)把这次写成新一代声学编码器，架构改到 Zapformer，并加上实时识别。v4 有 CTC 和 RNN-T 两种解码；Multilingual-v2 用 RNN-T，官方写能识别 21 种语言，可以指定一种、几种，或交给 `auto`。模型卡补了训练体量：v4 是 700 万小时无标注预训练、5.8 万小时有监督，RNN-T 238M、CTC 234M，支持全上下文和 160 / 320 / 640 毫秒的流式切分；Multilingual-v2 是 1000 万小时无标注、15.5 万小时有监督，表头写成 776M，语言名单里有俄语、英语、若干独联体语言和德法西意等欧洲语言，完整列表以[模型卡](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2)为准。

许可这件事，昨天刚在 GigaChat 4 上吃过亏，今天这几张卡反而整齐：两张模型卡、仓库根目录的 LICENSE，写的都是 MIT，版权行是 Copyright (c) 2026 Giga。不要用昨天 37B 那份个人非商用许可来套这两档。仓库 README 的试用路径也比较清楚：Python 3.10 以上，系统里要有 ffmpeg，克隆 [GigaAM](https://github.com/salute-developers/GigaAM) 后执行 `pip install -e .[torch]`，再用 `gigaam.load_model("v4_rnnt")` 或 `"multilingual_v2_rnnt"` 做转写，仓库里还有 [Colab 示例](https://colab.research.google.com/github/salute-developers/GigaAM/blob/main/colab_example.ipynb)。集合页在 [ai-sage/gigaam](https://huggingface.co/collections/ai-sage/gigaam)。署文没有写这些权重已经进了 GigaChat 的消费级聊天产品，这里也不那样写。

分数必须当官方自评来看。署文和仓库 README 都写了 SOTA、在英语上超过 Whisper-large-v3、在独联体语言和欧洲语言上压过其他开放模型；但 v4 模型卡的俄语 WER 表里，开源数据的 Golos Crowd 这一格，最低的是 Parakeet Ultra 的 2.86，不是 v4。谁在哪一项上更好，以表格为准，不要只记住标题里的「最好」。

我个人的看法是：做俄语或哈萨克语、乌兹别克语、白俄罗斯语这类转写的团队，以及客服质检、教育录音、呼叫中心这类经常要面对远场和口音的人，会最先去对这张表。被放到对照栏里的，是 Whisper large-v3、NVIDIA 的 Nemotron ASR、Qwen3-ASR、Parakeet Ultra 这些已经有现成产品或云接口的方案——如果他们自己的录音上也出现类似差距，采购可能会重新算一遍「继续用大模型通用识别，还是在本地跑一档 2 亿到 7 亿参数、MIT 许可的专用模型」。Sber 自己赚钱的地方，我看仍是音箱和家里那套语音服务，而不是把 MIT 权重按次收费；真正能直接用上的，是愿意自托管的开发者和系统集成商。仓库把流式切分写到了 160 毫秒这一档，做会议字幕或在线配字幕的人可以拿自己的延迟预算去试，但延迟数字要以你自己机器上的实测为准，署文没有把它写成某一种芯片上的通例。

### GigaEdge LLM：开源的是管家这一档，不是音箱里那一整位助理

[署文](https://giga.chat/blog/posts/giga-edge-llm)开头很好记：约 1.29 亿参数，量化后 73 MB，在设备 CPU 上管智能家居，不需要互联网和云。模型卡写得更细：自回归主干是 129.3M，加上四个 MTP 头是 160.1M。把后文和模型卡对一下，体积就不是一个数了。full-Q4_0 量化后，主干是 73 MB；加上四个用于推测解码的 MTP 头，署文写成 91 MB，模型卡写成 90.6 MB。SDK 把「控制房屋的函数调用模型」也标成 91 MB。若是要按官方例子搭一套离线语音助手，还要另下一份 [GigaEdge-Models](https://huggingface.co/ai-sage/GigaEdge-Models)，里面是唤醒词「Гига Ёж」、GigaAM v4 的 int8 识别、句末检测和语音合成，一共 542 MB。只记住 73 MB，会把整套助手想得太轻。

能力边界同样不能只看开头。开源这份模型「只会管理智能家居」，音乐播放、定时器这些域故意没放进去；署文用来解释「为什么要把模型放到音箱上」的例子里，产品里的 SberBoom Trek 在没网时仍可以管定时器和已经下载的音乐——那是产品能力，不是这套开源权重的范围。模型也不检查设备是不是已经打开：你让它把关掉的电视调大声，它会调音量，但不会先开机，后面怎么办要靠你自己的集成。训练时家里最多 19 个设备，署文写场景超过大约 20 个设备之后，当前模型会明显更常出错；在 HomeBench 上他们也写了不如 iFlytek 的 Domux，并解释了评测集里有些设备类型自己并不支持。质量对照——超过通用 2B、和不用推理模式的 Gemma 4 E4B 接近，以及模型卡上 6 个内部基准未加权均分都是 4.24——都是官方自测，评委还是另一个模型。音箱 CPU 上一轮大约 0.3 到 0.4 秒，测的是他们自己的设备、三线程且一核留给音频处理，不能直接当成笔记本或树莓派上的通例。

许可这边干净：模型卡 `LICENSE.txt` 和 SDK 的 LICENSE 都是 MIT。试用按署文和 SDK，从 [GigaEdge-LLM](https://huggingface.co/ai-sage/GigaEdge-LLM) 和 [giga-edge-sdk](https://github.com/salute-developers/giga-edge-sdk) 走，SDK 是 C++17，用 YAML 把唤醒、识别、对话和工具调用串成一张图，推理后端写了 llama.cpp、ONNX Runtime 和 TensorFlow Lite。

我个人的看法是：做智能家居网关、本地 Home Assistant 集成，以及要在无网或弱网环境里交货的设备商，会关心这一档——它把「在设备上跑一个会调用工具的小模型」从实验做成了可下载的权重和 SDK。对通用端侧助手、会聊天也会放音乐的消费级产品，这份开源权重帮不上那个忙，因为它自己把范围划在了家居控制。对照栏里出现的是更通用的 Qwen、Gemma 小模型，以及已经做了家居微调的 Home-Llama、Domux；谁会丢单，要看你的场景是否落在他们支持的设备清单里，以及你能不能接受 20 个设备以上就开始掉点。Sber 在这边仍然是靠音箱和智能家居服务赚钱，开源更像是把端侧方案摊开给开发者。不要默认下载了权重，就等于家里那台 SberBoom 已经换了同一颗引擎。

同日俄文栏还有两篇工程署文，文里没有给出可下载的仓库，这里只记一笔。[GigaEdge KWS](https://giga.chat/blog/posts/giga-edge-kws) 讲的是为 SberBoom 2.0 和 Trek 做的自定义唤醒名，帮助页在[这里](https://sberdevices.ru/help/sberboom-2/assistants/spotter/#best-name)，不要把它和 SDK 里那个固定唤醒词「Гига Ёж」当成同一个开源交付。[GigaEdge VQE](https://giga.chat/blog/posts/giga-edge-vqe) 讲的是六麦克风阵列上的声源方位算法。两篇同样是 11-27、没有英译。

## 工具与产品

AWS What’s New 里还有两条，栏面都写 **Nov 27, 2026**，RSS 分别在今天北京时间 05:03 和 06:30 才进订阅源。昨天已经看到，但和代理、模型主线关系弱，留到了今天。

[CloudWatch 的基础 OpenTelemetry 富化](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-opentelemetry-enrichment/)把 AWS 服务打到 CloudWatch 的指标，转成可以用 PromQL 查询的 OpenTelemetry 数据点，官方写 basic enrichment 不另收费。若要把资源标签也查成 PromQL 的 label，需要改用 resource tag enrichment，这一档按 OTel Vended Metric Enrichment 计费。开通 CloudWatch Omni 时，基础富化默认打开；也可以在控制台、CLI 或 SDK 里打开。可用区域是所有已经支持 CloudWatch OpenTelemetry metrics 的 AWS 区域，细节和价格以[文档](https://docs.aws.amazon.com/)和[定价页](https://aws.amazon.com/cloudwatch/pricing/)为准，这里不抄一个可能只在页面脚本里出现的美元数字。

[Timestream for InfluxDB 3 的异构集群](https://aws.amazon.com/about-aws/whats-new/2026/11/influxdb-heterogeneous-cluster/)让 writer、reader、compactor 可以各自选实例规格，不必再为了加大某一端而把整个集群一起升级。官方写不另收费，按每个节点所选规格的标准价计费，可用区域是所有已经提供该服务的 AWS 区域。做时序采集、工控或可观测性的人会更直接用到它，和今天的模型补录不是同一条线。

## YC 核验

今天晚上约 20:50 再打开 `launches.json`，按时间倒序栏顶仍是 Nutmeg，现为 4 票；后面 Altair Health 5 票、Light Anchor 13 票、Boat 9 票、Vestris 18 票，都不达到需要单列的程度，也不写「现居顶」。River、Morphy、FlashDrive、Avout 还在栏里，票数变化不大，不再展开。Winter 2027 仍接受迟交，11 月 2 日晚上 8 点（太平洋时间）的准时截止已经过了；准时交的会在 12 月 11 日前收到决定，迟交仍会审，但不承诺时间。F26 Demo Day 仍是 12 月 2 日，周三。

## 今日机会总结

今天不是大厂发布日。能动手的机会，集中在昨天漏看的俄文开源栏：做俄语和独联体语言转写的人，可以按 MIT 把 GigaAM 跑起来，对着官方表格、用自己的录音复测，而不是记住「SOTA」三个字；做本地智能家居或无网交付的人，可以把 GigaEdge LLM 当作一个会调用工具的小模型来集成，但先分清 73 MB、91 MB 和另外 542 MB 的模型包，也分清开源权重和音箱产品不是同一份说明书。已经在用 CloudWatch 或 Timestream 的人，这两条 What’s New 是计费和规格上的小变化，不是新的模型能力。Sber 自己仍靠设备和家居服务赚钱，开源把许可和体积摊开了，并不等于把消费级助手里的完整能力也一并放开。

## 普通人今天就能做的 3 件事

1. **做俄语或独联体语言转写的开发者，以及客服质检、教育录音、呼叫中心的技术负责人：** 打开 [GigaAM 集合页](https://huggingface.co/collections/ai-sage/gigaam)和[仓库](https://github.com/salute-developers/GigaAM)，先确认许可是 MIT。按 README 安装（Python 3.10 以上、ffmpeg，`pip install -e .[torch]`），用 `v4_rnnt` 或 `multilingual_v2_rnnt` 在自己的录音上跑一遍，对照[v4](https://huggingface.co/ai-sage/GigaAM-v4)和 [Multilingual-v2](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2) 模型卡上的 WER 表，不要只看署文里的 SOTA 表述。若要做流式字幕，仓库示例里有 160 / 320 / 640 毫秒的切分，延迟以你自己的机器为准。

2. **想在无网或弱网环境里做智能家居控制的嵌入式工程师，以及评估本地 Home Assistant 集成的人：** 先读[俄文署文](https://giga.chat/blog/posts/giga-edge-llm)后半段和[模型卡](https://huggingface.co/ai-sage/GigaEdge-LLM)里的范围说明——开源权重只管家，不管音乐和定时器。体积按三条记：主干量化约 73 MB，带 MTP 头约 91 MB（卡上是 90.6 MB），若按 SDK 搭完整离线语音助手，还要加上 542 MB 的 [GigaEdge-Models](https://huggingface.co/ai-sage/GigaEdge-Models)。场景里设备超过大约 20 个，官方自己说会明显更常出错。质量分数是内部基准，落地前用自己的房间和设备清单复测。

3. **已经在 AWS 上用 CloudWatch 查服务指标，或在跑 Timestream for InfluxDB 3 的运维和数据工程师：** 对照[CloudWatch 这条 What’s New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-opentelemetry-enrichment/)和[定价页](https://aws.amazon.com/cloudwatch/pricing/)，分清 basic enrichment 不另收费、资源标签富化要另计费。Timestream 异构集群的说明在[这里](https://aws.amazon.com/about-aws/whats-new/2026/11/influxdb-heterogeneous-cluster/)，看自己能不能把 reader 和 writer 拆到不同规格。两条的栏面日期都是 11-27，只是 RSS 今天早上才到。家里如果已经有 SberBoom 2.0 或 Trek、只想换一个唤醒名，那是产品里的功能，帮助页在[这里](https://sberdevices.ru/help/sberboom-2/assistants/spotter/#best-name)，和今天开源的 GigaEdge LLM 不是同一件事。本轮没有核验过新的跟练视频，也就不列教程。
