---
layout: post
title: "AI 每日精选 | 2026-12-02：有的今天就能下，有的还要申请，有的地区还进不去"
date: 2026-12-02 21:00:00 +0800
categories: [AI 新技术]
excerpt: "亚马逊在北京时间今天凌晨前后发布了开源权重模型 Ergo，也上了 Amazon Bedrock，同一条官方稿写明 Amazon Ergo is not available in China。OpenAI 把 Daybreak 的 GPT-6 Cyber、Sol、Luna 向符合条件的客户在 Bedrock 开放，但要先申请，GPT-6.2 Cyber 只写了 coming soon。Claude Managed Agents 是 preview。英伟达 Vera Rubin 驱动的 EC2 实例则是 GA。研究这边，DeepMind 开源了 CellGemma，Ai2 开源了 DR Tulu 2；小米机器人的官方页把 Xiaomi-Robotics-U1 写在 12 月 2 日，公开仓库的初始提交其实是昨天下午。观点是有的今天就能下，有的还要申请，有的地区还进不去。"
---
![AI 每日精选封面 2026-12-02](/assets/2026-12-02-ai-daily-digest-cover.jpg)

> 先说明一下：素材是我借助 AI 收集整理的，时间都按北京时间。写着「据 X 摘要」的，是 X 平台自动生成的新闻摘要，我暂时没找到一手来源，大家看的时候打个折。每条后面关于行业、公司、赚钱机会的判断都是我个人的看法，不是事实，更不是投资建议。教程视频都是网上公开的，标了「同类操作参考」的，讲的是同一类操作，不是针对这款新产品本身。

## 有的今天就能下，有的还要申请，有的地区还进不去

今天把常用的官方栏又过了一遍。OpenAI 的新闻栏顶，仍是北京时间今天凌晨那篇和 AWS 扩大合作的稿，没有新的对话旗舰首发。Anthropic 新闻室里，还是更早的 Fable 5.2 和 Mythos 5.2，看不到单独的 Apple Watch 新闻稿。GitHub、苹果开发者新闻和 YC 博客，也没有今天新的旗舰主文。F26 Demo Day 的官方页到今晚采集结束，仍写 The F26 Demo Day will be held on Wednesday, December 2nd，是面向约 1,500 名投资者与媒体的邀请制活动；页上没有正在直播、已经开始或已经结束的表述。现在是北京时间晚上，对应美国西岸还是 12 月 2 日凌晨，不能写成 Demo Day 已经开场。

真正要写的，是几件已经能对上官方页、但开放程度并不一样的事。亚马逊在北京时间今天凌晨前后发布了开源权重模型 Ergo，也上了 Amazon Bedrock；同一条 What’s New 里写明 Amazon Ergo is not available in China。OpenAI 把 Daybreak 的 GPT-6 Cyber、Sol 和 Luna 向符合条件的客户在 Bedrock 开放，但要先申请，GPT-6.2 Cyber 只写了 coming soon。Claude Managed Agents 的标题就标明了 preview。英伟达 Vera Rubin 驱动的 Amazon EC2 P7 UltraServers 和实例，官方博写的是 now generally available，这件事不要和昨天已经写过的太空计算平台混成同一件「已经在轨」的事。研究这边，DeepMind 开源了用于预测细胞反应的 CellGemma，Ai2 开源了 4B 的深研代理 DR Tulu 2；小米机器人的官方页把 Xiaomi-Robotics-U1 写在 12 月 2 日，公开仓库的初始提交其实是昨天下午。

有的今天就能下，有的还要申请，有的地区还进不去。

个人观点，不构成投资、采购或技术选型建议。数字和能力边界以各条原文为准。

## 今天最值得看的几件事

1. **亚马逊发布了 Ergo，开源权重和 Bedrock 一起宣布，但中国区不可用。** 官方介绍页是 [Introducing Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo)，栏面 Published: December 01, 2026。配套 [What’s New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) 写明 Amazon Ergo is not available in China。Turbo 模式仍是限量预览，定价还没宣布。

2. **OpenAI 与 AWS 扩大合作，Daybreak 三款模型要申请才能在 Bedrock 上用。** 官方稿是 [OpenAI and AWS expand partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026)。GPT-6 Cyber、GPT-6 Sol 和 GPT-6 Luna 现在向符合条件的客户开放，GPT-6.2 Cyber 只写了 coming soon。不要把这篇写成 GPT-6 或 Astra 今天首发。

3. **小米官方页把 Xiaomi-Robotics-U1 写在今天，仓库初始提交其实是昨天下午。** 官方列表在 [Robotics @ XIAOMI](https://robotics.xiaomi.com/)，项目页是 [Xiaomi-Robotics-U1](https://robotics.xiaomi.com/xiaomi-robotics-u1.html)。不要写成「今天仓库才第一次出现」，也不要把「具身领域首个」当成已经独立鉴定过的结论。

## 开放模型，和真正能调用的入口

### Ergo 可以下载，但不等于你常用的云今天就能用上

亚马逊官方介绍页写 Today we are introducing Amazon Ergo，并写 designed Ergo to excel at enterprise agent and software development work，同时 releasing Ergo as a fully open-weights model。作者栏是 Amazon Frontier Model Research (FMR)，页内时间戳是 `2026-12-01T17:45:05.191Z`，约北京时间今天 01:45。

架构是官网自己的说明：Ergo is a mixture-of-experts transformer，总共 1.1T 参数，每个 token 只用 55B，上下文窗口 1M，最大输出 128K。Bedrock 上的速度和价格也是官方自报：在 AWS Trainium3 上 over 400 output tokens per second，每百万 token 为 1 美元输入、0.03 美元 cached input、3 美元输出。Turbo mode 写可在 Trainium3SR 上达到 2,200 output tokens per second，available in limited preview, and its pricing will be announced later。不要把 2,200 写成默认速度，也不要写成已经对所有客户开放。

开源运行写：可从 [Hugging Face 的 Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) 下载，Run Ergo on your own hardware with SGLang or vLLM, supported from day one；并写 works with Claude Code, Codex, OpenCode, and Kiro，也可在 SageMaker AI 上微调与托管。许可证全名是 Amazon Ergo Open-Weights License，The license is free of charge，可以 run, fine-tune, modify, and redistribute，也可 build it into commercial products, as long as you follow the acceptable use policy。

基准必须标明来源。官网写 It ranks first among U.S. open-weights models on all seven coding benchmarks we report, and first or second among all the open-weights models we compare against。同一页的表里，DeepSWE 上 Ergo 是 74.2，Kimi K3.1 Pro 是 77.9；AutomationBench-AA 上 Ergo 是 70.0，Kimi 是 73.3，这两项标了 independently run public leaderboard。内部 held-out 的 FMR-Bench AI SWE 上，Ergo 是 65.4，同表里 Opus 5.5 是 85.3、GPT-6 Astra 是 80.8；官网还写 AI SWE 上 averages 14.3 minutes and $1.41 per task，对比 Kimi K3.1 Pro 的 21.7 minutes / $1.58。这些是公司评测和内部任务集，不是我这边的实测。Terminal-Bench Science 0.1 上，官网表格里 Ergo 是 21.3，低于 GPT-6 Astra 的 67.9，不要只摘对自己有利的那几行。

配套 What’s New 署 Dec 1, 2026。推理写享有 zero data retention and zero operator access, subject to automated abuse detection，并对 generally available Amazon models（including Ergo）的输出提供 IP indemnity。可用性写 US and Global cross-Region inference，并明确 **Amazon Ergo is not available in China**。另一条 [AgentCore harness now supports Amazon Ergo](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/) 写模型 ID 为 `amazon.ergo-1.0`，推理配置文件为 `us.amazon.ergo-1.0` 和 `global.amazon.ergo-1.0`。

对在中国、或主要使用国内云的开发者和企业技术负责人来说，更实际的读法是：权重今天可以看官方页和 Hugging Face，但不要对业务方承诺「已经能在 Amazon Bedrock 上直接调用」。对已经在用 Bedrock、且不在限制地区的团队，先看清默认速度、定价和 Turbo 仍是限量预览这几条，再决定是先试用托管，还是自己用 SGLang / vLLM 部署。

### Daybreak 已经上架，但先要申请；有的模型还只写了 coming soon

OpenAI 官方稿栏面是 December 1, 2026，RSS 约北京时间今天 00:30。正文写 Today, we’re expanding our work with AWS：把 Cyber models 放到 Amazon Bedrock、向符合条件的客户提供积分，以及 joint engineering support。文中「In less than 6 months running on Bedrock, OpenAI models have grown faster than any other provider」是公司口径，不是独立的市场份额。稿里还写：上个月已可经 AWS Marketplace 购买 ChatGPT Enterprise；开发者可在 Bedrock 上使用 Astra 等前沿模型与 Codex；Amazon Bedrock Managed Agents for OpenAI 处于 public preview。

符合条件的 AWS 客户现在可通过 Daybreak Red 使用 GPT-6 Cyber，通过 Daybreak Blue 使用 GPT-6 Sol 与 GPT-6 Luna，用于发现可利用漏洞并测试防御。**GPT-6.2 Cyber is coming soon to Bedrock**，不要写成今天已经上架。举例写 JPMorgan Chase 正在 Bedrock 上用 OpenAI Cyber models 做 red teaming 和 penetration testing，并由银行安全团队决定改哪些地方。这是官方举例，不是我核实过的实施细节。

信贷规则写在原文里：向 essential services industries 的符合条件 AWS 客户提供 up to $25 million in OpenAI-funded AWS credits，each eligible customer can receive $50,000，credits expire March 31, 2027。这是活动上限和单户额度，不是已经发放的总额实测。文中还将把 AWS Continuum for code vulnerabilities 与 Daybreak 连接，帮助判断哪些漏洞需优先处理；不要把 Continuum 写成已经替代人工拍板。

配套 AWS What’s New [Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol & GPT-6 Luna from OpenAI are now available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/) 署 Dec 1, 2026。稿面写 GPT-6 Cyber is a specialized variant of GPT-6 Astra；公司自报 ExploitGym 48.5%，相对 GPT-5.6 Cyber 的 32.1% 为 51% relative improvement，这不是第三方实测。这些模型在 Bedrock 推理引擎上运行，zero-operator access (ZOA) enforced at the chip during inference；GPT-6 Cyber 还支持 Private Safety Processing (PSP), now in preview，把自动安全审查保留的输入输出放在客户自己的 S3、用客户自己的 KMS 密钥加密。访问需 enrollment in Daybreak access from OpenAI，申请入口在 OpenAI 的 [enterprise-trusted-access-for-cyber](https://openai.com/form/enterprise-trusted-access-for-cyber/) 表格，不是 Bedrock 上对所有人默认开放。

同一批里，还有一条 [Claude Managed Agents for Amazon Bedrock is now available in preview](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)。这是 AWS 运营的 fully managed service，写 Anthropic built Claude Managed Agents and tunes it for Claude。用途举例包括 modernizing legacy systems、managing security incidents、running research experiments、gathering audit evidence。数据在 AWS 内加密保存，agents 的 tools and code run in your own AWS account，用 IAM 控制访问，并用 CloudTrail 与 CloudWatch 审计。可用性写 available in 14 AWS Regions across North America, South America, Europe, and Asia Pacific。计费写 There’s no additional charge for Claude Managed Agents: you pay only for the Claude models and AWS resources your agents use。标题已经标明 preview，这不是免费无限代理，也不是全面 GA。本轮 Anthropic 新闻室没有对应的单独署文，事实以这条 What’s New 为准。

对已经在 AWS 上做安全测试、或处在银行、能源这类 essential services 的技术负责人来说，更该先看申请条件和积分规则：单户 5 万美元，2027 年 3 月 31 日到期，而且 GPT-6.2 Cyber 还没上。已经在 Bedrock 上跑 Claude 代理的团队，可以把 Managed Agents 当成预览服务来评估，不要按「没有额外费用」理解成用量不受限。

### Vera Rubin 上 EC2 已经 GA，但这不是太空计算已经在轨

英伟达官方博 [NVIDIA and AWS Bring Vera Rubin to General Availability on Amazon EC2, Advancing Agentic and Physical AI](https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/) 栏面 December 1, 2026，作者 Ian Buck。稿面写 Amazon EC2 P7 UltraServers and instances powered by the NVIDIA Vera Rubin platform, including Vera Rubin NVL72 systems, are now generally available。同一篇里还写 P7-VeraRubin UltraServers 的 GPU compute 是上一代 P6e-GB300 UltraServers 的 2.3 倍，P7-Rubin 实例是上一代 P6-B300 的 2.6 倍，这些是公司口径。

这是云上实例和 UltraServers 的 GA，不要与 12 月 1 日精选里已经写过的 Vera Rubin NVL72 Space Computing Platform 混成同一件「已经在轨运算」的事。文中仍在推进的软件集成，也不等于已经与 P7 同时对所有客户交付。

## 研究模型，和一款写在今天的具身模型

### CellGemma 是开放的细胞反应预测模型，不是新药上市

谷歌官方博 [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) 栏面 Dec 01, 2026，JSON-LD 的 datePublished 是 2026-12-01T17:00:00+00:00，约北京时间今天 01:00。正文写 Today, we are introducing CellGemma, Google DeepMind's next-generation open foundation model for predicting cellular responses to candidate treatments。它建立在 Gemma 4 E4B 架构上，并写 biological scientists 可在 a single modern workstation GPU 上做大规模虚拟筛选。与学术合作方的实验室验证写：identified candidate drugs that sensitize previously resistant tumor cells to human CAR T immunotherapy。这是「候选化合物 + 合作方验证」，不是已经上市的抗癌药。

开源口径是 releasing CellGemma under an open Apache 2.0 license，并写 Available on Hugging Face, Google Colab, and Google AI Studio。官方还写 CellGemma 为近 20,000 个人类基因设置了 dedicated tokens，并称在其研究的 32 项基准上是唯一全程超过 population average 的模型。这是公司自己的评测表述，不成独立复现。做药物筛选或细胞实验的研究团队，可以直接从官方博提供的 [Hugging Face 模型页](https://huggingface.co/google/cellgemma-e4b) 或 [AI Studio](https://aistudio.google.com/apps/bundled/cellgemma-studio) 看怎么跑，但不要把实验室验证写成临床结论。

### DR Tulu 2 是 4B 的开放深研代理

Ai2 官方 [Introducing DR Tulu 2](https://allenai.org/blog/dr-tulu2) 栏面 December 1, 2026。正文写 Today we’re releasing DR Tulu 2, a state-of-the-art truly open deep research (DR) agent, and DR-Anything。DR-Tulu2-4B 为 4B parameters without any distillation，并自称在 10 个基准里的 9 个上对 open DR agents 刷新 SOTA。对比写：outperforms the strongest open DR baseline, Tongyi DeepResearch with a page summarizer, by 9.7 points on average；也 outperforms a DR agent built with the much larger Nemotron 3 Super 120B-A12B by more than 8 points on average。这些都是官方实验口径。

DR-Anything 把检索环境改到本地模拟，以免训练时依赖商业搜索 API。文中举例 original DR Tulu 单次训练的 search API fees 约 5,000 美元，而实验中 simulation 为 17.52 美元、live web 为 4,548 美元，rollouts 平均等待 0.8 秒对 186 秒。这些是论文和博文里的实验数字，不要写成现在所有人训练深研代理的市场价。权重在 [allenai/DR-Tulu2-4B](https://huggingface.co/allenai/DR-Tulu2-4B)，方法和训练代码在 [allenai/dr-tulu2](https://github.com/allenai/dr-tulu2)。

### InfiX-V1 的官方页只有日期，数字都是自报

官方 [From Tens of Millions to One Million: InfiX-V1 Redefines Frontier Model Training](https://infix.io/news/infix-v1-launch) 栏面写 Dec 01 ,2026，页上仍没有更细的时分，所以不要写成「今天某个整点才发布」。正文写 InfiX officially announces the release of InfiX-V1, its first open-source large language model；This MoE model has 209B total parameters and 14B activated parameters；training compute cost of only around US$1 million。训练方法称 PACE（Progressive Adaptive Cognitive Expansion）。评测写 pretraining 阶段 overall performance surpasses DeepSeek-V4-Flash-Base and MiMo-V2.5-Base；post-training 阶段 surpasses DeepSeek-V4-Flash 0731，并在某些领域 comparable to DeepSeek-V4.1-Flash 1017；Intelligence per Compute (IPC) reaches 8× the best level among the compared models。创始人介绍写 Yang Hongxia 曾在阿里达摩院带 M6 团队。模型数字和履历一样，均是官方自述。

### 小米把 U1 写在今天，但仓库昨天就出现了

小米机器人官网把 [Xiaomi-Robotics-U1](https://robotics.xiaomi.com/xiaomi-robotics-u1.html) 列在 Dec 2, 2026，并写 The first general multi-view generation and editing model for embodied intelligence。这是官网自己的表述，我没有把它当成已经独立鉴定过的「全球首个」。项目页提供技术报告、Hugging Face、ModelScope 和代码入口。仓库是 [XiaomiRobotics/Xiaomi-Robotics-U1](https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1)，README 的 News 现在写 [2026-12-02] Technical report, model weights, and inference, training, and serving code released。

日期要分开看。公开仓库的初始提交 Author Date 是 2026-12-01T08:42:29Z，约北京时间昨天下午 16:42，当时 README 里的 News 还是 `[2026-xx-xx]` 占位；这一条落在昨晚精选冻结之前，但昨天的笔记没有写入，今天的稿不会倒回去改已经上线的 12 月 1 日精选。技术报告 PDF 是今天大约 12:43 加上的，arXiv 链接 [2612.01730](https://arxiv.org/abs/2612.01730) 大约 14:34 才写进 README。所以不要写成「今天仓库才第一次出现」，比较准确的说法是：官方页把发布写在 12 月 2 日，技术报告今天才挂上，而公开代码昨天下午就已经能在 GitHub 看到。

模型自称 34B 的纯自回归模型，是 Xiaomi-Robotics-U0 的后续，用来生成和编辑机器人头部相机与左右腕部相机的多视角观测。许可证写 Apache-2.0。评测是官方自己的：336 例三视角编辑基准由 Gemini 4 Argon 按 1 到 10 分打分，U1 的平均分 6.56、指令跟随 6.75、多视角一致性 6.54 在该表最高，Nano Banana 2.1 的原图保持更高；README 写明 All scores come from this single judge, so small differences should be read with care。真机实验写，用编辑后的示范对 XR-1 做 post-training，五件双手任务的平均 OOD 成功率从 11.1% 升到 82.2%，并注明每项情景 3 次试验。这是小样本官方实验，不是第三方复现。ScanAR 写每张 512×512 图像快 13.1 倍，同样是官方自报。

做机器人数据增强或具身模型的团队，可以从官方项目页和仓库看权重与推理代码。它不是新的通用对话模型，也不是已经上市的消费级机器人。

## 家庭入口，和一笔公司自己宣布的融资

谷歌官方博 [Ask Family Link makes managing parental controls easier](https://blog.google/innovation-and-ai/technology/families/ask-family-link-parental-controls/) 的 datePublished 是 2026-12-01T17:00:00+00:00，约北京时间今天 01:00。正文写 Ask Family Link, a new Gemini-powered assistant in the Family Link app，可了解孩子数字习惯，并在对话里改设备设置。隐私写：your child’s screen time data and parental controls settings are not used to train generative AI models。发布范围写 starting this launch in the U.S. in English, and we plan to bring it to more markets and languages soon。不要写成全球已经可用。

KERNEL 官方博 [we’ve raised $60M to give every ai agent a browser](https://www.kernel.sh/blog/series-b-announcement) 栏面 dec 1, 2026。正文写 KERNEL has raised a $60 million series b led by lightspeed venture partners at a $600 million valuation，该轮后累计融资 8,200 万美元。公司自称 internet runtime for ai agents，并写 created more than 200 million browsers for more than 4,000 companies，arr has grown 50% month over month since january。这些规模、估值和增长率都是公司博数字，不成独立财报。

## 今日机会总结

1. **在中国、或主要使用国内云的开发者和企业技术负责人：** 打开 [Amazon Ergo 官方介绍页](https://www.aboutamazon.com/amazon-ergo) 和这条 [What’s New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)，先看清 Amazon Ergo is not available in China，以及 Turbo 仍是限量预览。权重可以按官网指向的 Hugging Face 仓库去看，但不要今天就向业务方承诺「已经能在 Bedrock 上直接调用」。

2. **已经在 AWS 上做安全测试，或处在银行、能源等 essential services 的安全负责人和工程师：** 打开 OpenAI 的 [合作稿](https://openai.com/index/openai-aws-reinvent-2026) 和 [申请表](https://openai.com/form/enterprise-trusted-access-for-cyber/)，确认 Daybreak 要先 enrollment，GPT-6.2 Cyber 还只是 coming soon，积分是单户 5 万美元、2027 年 3 月 31 日到期。不要把 ExploitGym 上的公司数字，或「最多 2,500 万美元积分」，理解成已经到账或已经普遍开放。

3. **做药物筛选、细胞实验的研究团队，以及做机器人数据增强的工程团队：** 前者看 [CellGemma 官方博](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) 和 [模型页](https://huggingface.co/google/cellgemma-e4b)；后者看 [Xiaomi-Robotics-U1 项目页](https://robotics.xiaomi.com/xiaomi-robotics-u1.html) 和 [仓库](https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1)。都按研究模型来用，不要把实验室验证写成新药上市，也不要把官网写的「首个」或真机成功率当成已经验收过的产品指标。

## 普通人今天就能做的 3 件事

1. **若你在美国、已经在用 Family Link 管孩子的电子设备：** 打开谷歌这篇 [Ask Family Link makes managing parental controls easier](https://blog.google/innovation-and-ai/technology/families/ask-family-link-parental-controls/)，看清它先从美国英语开始，以及孩子的屏幕时间和家长控制设置不会被用来训练生成式 AI。不在这个范围内，就不要按「已经全都能用」去设期望。

2. **若你是开发者，想先看开源权重、而不是先申请云上名额：** 打开 [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) 和官方写的许可证说明，先读 Amazon Ergo Open-Weights License 和 acceptable use policy。这不是「随便商用、没有限制」，也不是 Bedrock 对中国区同步开放。

3. **若你在跟进 YC F26 Demo Day：** 以 [官方 Demo Day 页](https://www.ycombinator.com/demoday) 现在的句子为准，它仍写 will be held on Wednesday, December 2nd。今晚这篇写成的时候，页上还没有开始或结束的表述，不要根据北京时间已经是 12 月 2 日晚上，就判断路演已经开始或已经出结果。

