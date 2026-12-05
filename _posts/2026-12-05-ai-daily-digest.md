---
layout: post
title: "AI 每日精选 | 2026-12-05：有的今天就能按官方模板去迁、去部署，有的还只是预印本和实验室自己的曲线"
date: 2026-12-05 21:00:00 +0800
categories: [AI 新技术, AI 最佳实践]
excerpt: "今天常用官方栏里没有新的对话旗舰。Anthropic 的 Jared Kaplan 公开了预训练 loss 曲线，讨论怎么给前沿定速，但两家并没有达成共同上限。OpenAI 和加州签了面向州和地方政府机构的 ChatGPT Enterprise 折扣协议；Hugging Face 上线了 Container Repos；Salesforce 放出了开源权重的语音理解模型 SOV-Omni-1-Mini，不过仍是英语、非全双工、自己不直接出声。英伟达 NIM 为 37 个开源模型附带了自动调优配置，官方自报峰值可到约 2 倍吞吐，几何平均是 1.39 倍，有延迟门槛。Grok Build 上线了后量子迁移项目模板，符合条件的付费 Teams 和 Enterprise 可以拿一次性 1000 美元额度，条款写得很窄。OpenAI 数学仓库放了一篇预印本，按 README 的说法是反驳光滑四维庞加莱猜想，不要把它写成克莱研究所那个百万美元的三维猜想已经被领走。面壁的 MiniCPM5-15B-A2.5B 是 12 月 3 日的官方发布，今晚补记，不是今天才开源。观点是有的今天就能按官方模板去迁、去部署，有的还只是预印本和实验室自己的曲线。"
---
![AI 每日精选封面 2026-12-05](/assets/2026-12-05-ai-daily-digest-cover.jpg)

> 先说明一下：素材是我借助 AI 收集整理的，时间都按北京时间。写着「据 X 摘要」的，是 X 平台自动生成的新闻摘要，我暂时没找到一手来源，大家看的时候打个折。每条后面关于行业、公司、赚钱机会的判断都是我个人的看法，不是事实，更不是投资建议。教程视频都是网上公开的，标了「同类操作参考」的，讲的是同一类操作，不是针对这款新产品本身。

## 有的今天就能按官方模板去迁、去部署，有的还只是预印本和实验室自己的曲线

今天把常用的官方栏又过了一遍。OpenAI 新闻栏顶还是凌晨那篇和加州政府的协议，下面仍是 Sierra 用 Codex 的客户故事，没有新的对话旗舰。Anthropic 新闻室、Google 公司博、DeepMind、GitHub、苹果开发者新闻和 YC 博客，也没有今天新的旗舰主文。F26 Demo Day 的官方页今晚还能打开，正文却仍写 The F26 Demo Day will be held on Wednesday, December 2nd，面向约 1,500 名投资者与媒体的邀请制活动；页上没有已经开始、已经结束或路演结果的表述。现在已经是 12 月 5 日晚上，仍不要只因为日期过了，就判断官方已经公布结果。

隔夜到今早真正硬的材料，多半不是「又换了一个能聊天的大模型」。Anthropic 的 Jared Kaplan 写了一篇关于如何度量能力、如何给能力增长定速的研究评论，并公开了预训练 loss 曲线。OpenAI 和加州达成协议，让符合条件的州和地方政府机构按折扣使用 ChatGPT Enterprise。Hugging Face 把 Docker / OCI 镜像放到了和模型、数据集同一套权限里。Salesforce 放出了 SOV-Omni-1-Mini 的开源权重，不过限制写得很清楚。另外还补进了昨天笔记里漏掉的两件研究向发布：Black Forest Labs 的语言流模型 FLUNG，以及 Multiverse Computing 把 π0.5 压小后的 Ash。

上午场结束之后，又补上三件第一方材料。英伟达开发者技术博其实在北京时间今早 01:49 就已经挂出，讲的是 NIM 为 37 个开源模型附带自动调优配置；官方账号 [@NVIDIAAI](https://x.com/NVIDIAAI/status/2129009645079695859) 则是在上午采集结束后约 08:27 发帖。Grok Build 的后量子迁移项目模板，官方新闻页署 12 月 4 日，官帖 [@build](https://x.com/build/status/2129007832523792545) 大约在北京时间 08:19 发出，点赞和曝光到今晚采集时大约是 5984 和 199 万，数字还会变。OpenAI 的新闻 RSS 里没有数学这一条，但官方仓库 [openai/math](https://github.com/openai/math) 里有一份 12 月 4 日版预印本，Hacker News 今天下午已经在首页讨论。面壁智能的 MiniCPM5-15B-A2.5B，官方更新日志写的是 12 月 3 日发布，12-03、12-04 的稿子都没写上，今晚按补录处理，不当成「今天才开源」。

有的今天就能按官方模板去迁、去部署，有的还只是预印本和实验室自己的曲线。

个人观点，不构成投资、采购或技术选型建议。数字和能力边界以各条原文为准。

## 今天最值得看的几件事

1. **Anthropic 公开了预训练 loss 曲线，讨论怎么给前沿定速，但两家并没有达成共同上限。** 官方研究博是 [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)。这是对度量方法和定速利弊的评论，不是新的 Claude 模型，也不是已经生效的行业协议。

2. **OpenAI 和加州的协议面向州和地方政府机构，不是给加州居民每人发一个个人账号。** 官方博是 [Expanding AI access for California’s public servants](https://openai.com/index/expanding-ai-access-california-government)。符合条件的机构使用 ChatGPT Enterprise，可免每用户月度平台费，用量打五折，且没有最低席位或消费承诺。这些都是官网原句。

3. **英伟达 NIM 给 37 个开源模型带上了自动调优配置，2 倍是有延迟门的官方自报峰值，不是所有模型、所有卡都翻倍。** 官方博是 [How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models](https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/)。58 组模型–GPU 组合的几何平均增益，官网写的是 1.39 倍。

4. **Grok Build 的 1000 美元额度有资格窗口，只用于后量子迁移这个项目里的 Grok 模型用量。** 官方页是 [Migrate to Post-Quantum Cryptography with Grok Build](https://grok.com/news/post-quantum-migration-with-grok-build)。付费 Teams 和 Enterprise 还得是 12 月 2 日已在籍，并且要在 2027 年 1 月 31 日前用指定模板开工。

5. **OpenAI 数学仓库的预印本，按 README 的说法是反驳光滑四维庞加莱猜想，不要把它写成百万美元的三维猜想已经被领走。** 说明页是 [Exotic four-spheres detected by Khovanov homology](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/README.md)，PDF 在同一目录下的 [paper.pdf](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf)。这是预印本，不是已经完成同行评审的期刊定稿。

## 模型发布

### 面壁的 MiniCPM5-15B-A2.5B 是 12 月 3 日的官方发布，今晚补记

官方更新日志把发布日写在 [2026.12.03](https://github.com/OpenBMB/MiniCPM/blob/main/README.md)。中文说明在 [README-cn.md](https://github.com/OpenBMB/MiniCPM/blob/main/README-cn.md)。权重入口是 [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)，魔搭上也有 [同名仓库](https://www.modelscope.cn/models/OpenBMB/MiniCPM5-15B-A2.5B)，许可证是 Apache 2.0。Hugging Face 接口里，模型卡最近一次修改时间是 2026-12-03T14:02:41Z，约北京时间 12 月 3 日 22:02。12-03 和 12-04 的精选都没写进这条，所以今晚补上，但不把它说成「今天才开源」。

它是稀疏 MoE，官方写总参数 15B、每次激活 2.5B，面向手机和 PC 上的本地智能体，并写可接入 Codex、Claude Code、DeepSeek Harness、WorkBuddy 等 harness。速度是官方自报：在 iPhone 18 Pro Max 上，内存不设限时解码 52 tokens/s；加上原生预取路由训练后，官方称专家预取预测准确率平均约高 11%，在大约 3 GB 内存占用时为 30 tokens/s。能力侧的句子，比如综合能力超越 Qwen3.6-35B-A3B、AA-Index 得 11 分并在 20B 以下排第一，都是官方自己的表述。我今晚没有打开 Artificial Analysis 的页面去核对那 11 分，也就不把它写成已经核实的独立总榜第一。

奥数成绩要分开看。官方写模型正式参加了 2026 年 CMO 决赛，满分 126 分拿到 123 分，并获得官方金牌认证。IMO 2026 则是官方写的自测 32 分，超过文中所写 29 分金牌线，并称这是首个达到 IMO 金牌水平的端侧模型。后一句是作者口径；IMO 这条不要理解成已经由赛事组委会给模型发了奖牌。

手机厂商、电脑厂商和想做本地助手的应用团队会更关心这种小激活的 MoE。面壁把权重按 Apache 2.0 公开，托管和云推理如果走第三方平台，收费方是平台而不是「开源本身」。程序员今天就可以从 Hugging Face 或魔搭拉 GGUF、MLX 或 GPTQ 检查点，先在自己的电脑或手机上跑通，再决定要不要接到已有的 coding harness 上。老师如果拿它在课堂上演示解题，先把官方自己区分的「CMO 官方认证」和「IMO 自测」讲清楚，也别让学生把模型输出直接当作业答案。自媒体不要写成「15B 已经全面超过所有闭源旗舰」。

我没有找到专门讲 MiniCPM5-15B-A2.5B 这一档的上手视频。B 站这条 [MiniCPM Ollama官方部署教程](https://www.bilibili.com/video/BV14U411U7tV/) 讲的是更早的 MiniCPM 在 Ollama 里怎么跑，页面今晚可以打开，标成「同类操作参考」，不要当成 15B 这一版的官方教程。仓库里还有在线 Demo 入口，以官方 README 为准。

### Salesforce 的 SOV-Omni-1-Mini 能下权重，但还不是全双工语音助手

今天主要对上的是官方账号 [@salesforce](https://x.com/salesforce/status/2128945306309988731) 和模型卡 [salesforce-sovereign-intelligence/SOV-Omni-1-Mini](https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini)。官帖大约在北京时间今早 04:11 发出，互动不高，但仍是官方原发。我这边没有找到 salesforce.com 上对应的公司博主文，所以成稿以官帖和模型卡为第一方，也不转引媒体标题里「超过 OpenAI / Google」那种句子。

官帖写它是开源权重、Apache 2.0 的语音理解与推理模型，形态是语音编码器配上 Gemma 4 31B 骨干，同一模型做识别和推理。两种用法：Speech-to-action，比如用语音更新 CRM 并调工具；Speech-to-speech，模型先写出回复，再用「你选择的」TTS 念出来。榜分全部是官帖口径，并且保留 as of Dec 3, 2026：在 Scale AI 的 Audio MultiChallenge 上是 top open-weight，并在 24 个系统里排第 5；在 τ-Voice 2.0 和 VoiceBench 上是 open-weight 第 1；在 Big Bench Audio 上是第 2。模型卡把限制写得很死：目前只支持英语，多语言检查点是 coming soon；模型本身出的是文本，不直接生成音频；对话是轮次制，不是全双工，打断和重叠语音要靠外围 harness，全双工 live 模型也写着 coming soon。

做客服语音坐席、政务热线和受监管行业私有化部署的团队会更关心它。Salesforce 自己还提到 Missionforce Foundry 负责后训练、认证和持续运营，那是他们的商业服务，不是权重仓库里已经附赠的运维合同。程序员如果要试，先按模型卡用 16 kHz 单声道音频作为用户轮，系统提示和工具用文本，agent 场景用 greedy。设计师和自媒体不要把它演示成「已经能量产、能随时打断的语音机器人」。

### FLUNG 是非商用的语言流研究制品，不要和昨天的 FLUX 3.1 Image 混在一起

Black Forest Labs 的研究页 [Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung) 栏面写的是 December 3, 2026，12-04 的笔记里没写上，今早看到研究员和官方账号的帖，才补进来。论文是 [arXiv:2612.06003](https://arxiv.org/abs/2612.06003)，权重在 [black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)。它用 variational flow matching 的交叉熵目标，从零训练约 1T 开源 tokens 的 8B 语言流模型。研究页自己的比较句是 matches open-source discrete diffusion models of similar size，并写在 MT-Bench 上与部分模型持平、落后于 LLaDA 1.5 和 iLLaDA 8B。不要写成已经超过自回归旗舰。

模型卡写权重以 CC BY-NC 4.0 作为 research artifact 发布，It is not intended for commercial use or production deployment。这和昨天已经能在 Image Studio 与 BFL API 里商用调用的 FLUX 3.1 Image 不是同一件事。官方自报的零样本分数（3 个种子平均，MT-Bench 由 GPT-4.1 评判）可以按模型卡抄，不要改成第三方实测：默认 64 steps 加 early stop 时，GSM8K 87.9、MATH 50.5、HumanEval 70.7、IFEval 76.0、MT-Bench 5.68。做生成式研究的实验室可以拿它对照语言流和离散扩散；普通用户如果只是想画画或写文案，这条不是今天的生产工具。

### Ash 把 π0.5 压小了，对照目前还停在仿真基准上

Multiverse Computing 发在 Hugging Face 官方博上的 Team Article 是 [Ash: a leading Physical AI model built for the edge](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)，发布时间 2026-12-04T15:30:06Z，约北京时间昨天 23:30。标题里的「a leading」是作者用语，不是第三方排名第一。他们用 CompactifAI 压缩 Physical Intelligence 的开源机器人模型 π0.5，分成 Ash-Droid 和 Ash-Libero，均比原模型大约小 60%。权重在 [Ash-DROID](https://huggingface.co/MultiverseComputingCAI/Ash-DROID) 和 [Ash-LIBERO](https://huggingface.co/MultiverseComputingCAI/Ash-LIBERO)。表里的成功率、延迟和显存，都是作者自己对 Ash 和原版 π0.5 的复跑。文中 Scope of these results 写得很清楚：任务成功率来自公开仿真基准，实体机器人上的对照是下一步；除了树莓派那组用了 INT8，GPU / Jetson 的速度和显存测量未量化。

许可证也不是无条件商用：对年收入低于 2000 万美元的组织，包括商用在内可免费使用；超过该门槛则非商用免费，商用需另购许可，具体以各仓库 LICENSE 为准。做仓储、装配和巡检机器人的公司如果规模还在这个门槛以下，可以先在仿真里对比原版；已经超过门槛、又打算商用的，得先找 business@multiversecomputing.com 问清楚。不要写成已经在产线机器人上完成了对照实验。

## 工具与产品

### Hugging Face 把容器仓库放到了模型和数据集旁边

官方账号 [@huggingface](https://x.com/huggingface/status/2128879369602867696) 在北京时间昨天 23:49 写 Today we launch containers。第一方说明以 Hub 文档 [Container Repos](https://huggingface.co/docs/hub/en/containers) 为准。Container Repos 是 Hub 上的一种仓库类型，注册表是 `cr.hf.co`，存储后端是 Xet，和模型、数据集、Spaces 放在同一组织下。启用方式是在个人或组织的 Account settings 里打开开关。镜像占用的是组织的 Hub 存储额度，文档指向定价页，我今晚没有把价目表数字抄进来，也就不编每 GB 多少钱。

推荐客户端是 `hf containers`，也可以用 Docker 及其他 OCI 客户端，并写与 Kubernetes、GitHub Actions OIDC、cosign 等兼容。有一条限制必须留着：`hf containers` 默认把图层未压缩存在 Xet 上，推上去的镜像 digest 会与 `docker push` 不同，也更占存储；如果部署或签名必须保持 docker push 的 digest，要用 `hf containers push --preserve-digests`，这时改动的图层会整层上传，拉取也要解压，速度更慢。

云厂商和独立镜像仓库会感到位置被挤了一下；对于已经把模型和数据集放在 Hugging Face 上的团队，少开一个外部分发渠道是真方便。程序员可以先在设置里打开开关，用官方文档走一遍 push / pull，再决定要不要把推理镜像迁过去。不要还没看 digest 说明，就把它接进要验签的生产流水线。官方文档就是今天最稳的入口，我没有找到专门讲 Container Repos 这一项的实操视频，就不拿一门通用 Docker 入门课来充数。

### 英伟达 NIM 的调优配置今天可以当起点，2 倍不是保底承诺

开发者技术博 [How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models](https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/) 的 `date_gmt` 是 2026-12-04T17:49:23Z，约北京时间今早 01:49。上午场当时查的是公司博和新闻稿，没覆盖到这篇，所以今晚补上。[@NVIDIAAI](https://x.com/NVIDIAAI/status/2129009645079695859) 大约在 08:27 发帖，并指向产品目录 [certified-nim-llm-vlm](https://catalog.ngc.nvidia.com/orgs/nim/nvidia/collections/certified-nim-llm-vlm)。

官网把对照条件写得很窄：权重、检查点、精度、GPU 类型与数量、上下文长度不变，只改运行时配置；要在平均 ITL 不超过 20 毫秒、平均 TTFT 不超过 10 秒的前提下，尽量提高每块 GPU 的输出吞吐。NIM 2.1.6 的调优配置，官方写在生产风格流量上最高可到约 2 倍；37 个开源模型在 B200、H200 和 GB300 NVL72 上共 58 组组合，几何平均是 1.39 倍。点名的峰值例子也是官方自报，比如 Gemma 4 26B 在一块 H200 上约 2.01 倍，Llama 3.1 8B Instruct 在 GB300 上约 1.96 倍。同一页也写了几乎没抬起来的模型，和默认引擎相差大约 3% 以内。手段包括 FP8 KV cache、投机解码（MTP、EAGLE3 或内置 draft head）以及更大的 CUDA graph。文中点名 Elice Cloud 采用了这类优化过的 NIM 微服务。

云推理和模型托管公司会直接面对「同一张卡能多吐多少 token」这种账；英伟达卖的是 GPU 和 NIM 这套付费软件栈，付钱的是已经在用或准备用 NIM 的推理团队。有 NVIDIA GPU 的程序员，今天可以按 [NIM Quickstart](https://docs.nvidia.com/nim/large-language-models/get-started/quickstart) 先跑通一次请求，再按官方博的方法用自己的流量做对比，不要把 2.01 倍写进对客户的性能承诺。YouTube 上这条 [Set Up a Graphic Design AI Agent in 5 Minutes with NVIDIA NIM](https://www.youtube.com/watch?v=mg0kwpmUhPU) 今晚可以打开，讲的是用 NIM 搭一个设计向 agent，不是今天这套自动调优的基准复现，标成「同类操作参考」。

### Grok Build 给出了后量子迁移模板，1000 美元额度不是人人有份

官方页 [Migrate to Post-Quantum Cryptography with Grok Build](https://grok.com/news/post-quantum-migration-with-grok-build) 栏面写 4 Dec 2026，[@build](https://x.com/build/status/2129007832523792545) 在北京时间今早 08:19 发帖。显示名是 Grok Build。正文把 12 月 2 日 NSA 敦促加快迁移，和一套可落地的项目模板放在一起：协调 agent 审计代码库、排出迁移计划、打开可供人审的升级 PR；Security Review 会拦截削弱后量子保护的 PR，Vulnerability Remediation 则拿同样的检查扫全库；复杂或受监管环境可以找他们的 forward-deployed engineers 协助接入。

额度一定要按页末条款写。面向的是 2026 年 12 月 2 日已经在籍的付费 Teams 和 Enterprise 组织，并且要在 2027 年 1 月 31 日前用这个指定模板开工；每个客户组织一次性 1000 美元；只用于该项目里的 Grok 模型用量，到账后 30 天有效，没有现金价值、不可转让；用完之后按该项目的后续 token 计费。官方还写他们可以修改或结束这项优惠。不要写成所有 Grok 用户、所有个人免费账号都能领。也不要和前两天那些「Grok Build 重获 GPT-6」的传闻搅在一起，今天这篇官方页没有谈模型重新接入。

做支付、政务、电信和网安的团队会最先被这类迁移推着走；Grok Build 如果靠这次拉动付费席位和项目内的模型用量，付钱的是已经在用 Teams 或 Enterprise 的工程组织。程序员如果所在组织符合条件，打开官方模板，先让它列出 TLS、SSH、证书和依赖里的弱算法，再逐条人工审 PR，不要自动合并。不符合条件的，也可以先读官方页里转述的六步行动，自己做一份清单，不必为了领额度去新开一套工具。安全工程师则更该看 Security Review 会不会把后来又加回去的古典-only 加密抓住。官方页本身就是操作说明，我没有另找一条对不上版本的「Cursor 教程」来顶替。

### OpenAI 和加州的协议，对象是公务员机构，不是个人用户

官方博 [Expanding AI access for California’s public servants](https://openai.com/index/expanding-ai-access-california-government) 栏面是 December 4, 2026，RSS 时间是 16:00 GMT，约北京时间今天 00:00。页内 JSON-LD 里出现过 2026 年 9 月 10 日，和栏面、RSS 对不上，更像是站内旧文串数据，发布日仍以 December 4 为准。@OpenAI 本窗没有原发帖，所以以官网博为准。

协议适用对象是加州州和地方政府机构，用来减少行政事务、加快申请处理、方便查询公共项目信息。文中举的明尼苏达、北卡罗来纳例子，写的是其他州已经在做的事，不要写成加州今天已经实现了同样结果。报价条件是官网原句：符合条件的机构可使用 ChatGPT Enterprise，免每用户月度平台费，用量打五折，且没有最低席位或消费承诺。起步方式写了通过 California’s OpenAI listing 查看协议和采购说明，向 sites-contract@openai.com 要报价并提交 Form 20A，也可报名 12 月 10 日的说明会。页面没有写出已经接入的机构数、公务员人数或预计节省金额，这些数字我也不编。

政务软件和系统集成商会跟这类州级协议走得更近；OpenAI 收的是企业用量，付钱的是加州那些符合条件的公共机构，不是加州居民的个人订阅。在加州公共部门工作的人，可以按官网把协议和 Form 20A 找出来，先确认自己的机构是否在适用范围内，再决定要不要参加 12 月 10 日的说明会。在中国的公务员系统或普通个人，这条不能直接照搬。老师如果在课堂上讨论「政府如何买 AI」，把适用对象和折扣条件读原句就够了，不要讲成已经全省上线。

### Sierra 用 Codex 做内部平台，数字是客户故事里的自报

官方客户故事 [Sierra completes 3 months of work in 2 days with Codex](https://openai.com/business/customer-stories/sierra-internal-ai-codex) 栏面也是 December 4, 2026。页内 JSON-LD 同样出现过更早的日期，仍以栏面为准。Sierra 为 DIRECTV、Rocket Mortgage 等客户做 AI agent，内部则做了名为 Pinecone 的平台。故事写团队通过 Codex app server 把平台接到 Codex 的 agent harness；内部上线三个月后，超过 90% 的员工在用。标题里的「3 months / 2 days」来自角色访问控制改造：工程师 Allen Chen 估计没有 Codex 至少要一个季度，用了之后称两天完成，覆盖 80 项权限，并自报产出超过一百个 pull request 和 5 万行代码。这些都是当事方自报，不是第三方审计，也不要当成可复现的基准。

做客服 agent 和内部知识平台的公司会想对照这种接法；OpenAI 推销的是 Codex，付钱的是已经在用它的工程团队。程序员如果只是想学怎么把内部工具接到 agent harness，可以读这篇故事里的接法，再在自己的仓库里做一次小的权限改造实验，别把「两天代替三个月」写成自己团队的排期承诺。

## 论文研究

### Kaplan 把预训练 loss 曲线摊开来，同时把只靠 loss 定速的缺点也写明白了

官方研究博是 [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)，栏面 Dec 4, 2026，作者是 Anthropic 联合创始人兼首席科学家 Jared Kaplan。页内 `datePublished` 写成 2026-12-04T00:00:00.000Z，更像日期占位，不要写成 UTC 零点准时发布。官方账号 [@AnthropicAI](https://x.com/AnthropicAI/status/2128932614069444731) 大约在北京时间今早 03:21 发帖，今晚仍能打开；Hacker News 讨论帖是 [同一标题](https://news.ycombinator.com/item?id=50765700)。

文章是在回应 OpenAI 首席科学家 Jakub Pachocki 上个月公开 GPT-3.5 以来的预训练 loss 趋势，并建议各实验室用 loss 等指标设定共同上限。Kaplan 写 I’m responding in kind by sharing Anthropic’s pretraining loss curve。预训练 loss 度量的是未经强化学习的基座模型对文本的压缩能力，不取决于第二阶段 RL；RL 才会教模型解题、写代码，以及做 helpful / honest / harmless 的助手。他把只把 loss 当作上限的三个缺点写得很明确：大规模 RL 在 Epoch Capabilities Index（ECI）这类能力指标上带来很大提升，对 loss 几乎没有改变；实验室可以在不削弱模型的情况下把 loss 做得看起来更差；如果只限制预训练 loss，实验室会转而去加 RL，「That may be a more dangerous path」。与此同时，他也写 loss 仍远好于用总训练算力当能力指标，因为算法进步已经主导近几年的能力增长。

算力口径必须原样引用：most of the Claude models Anthropic released this year, including ones that have pushed the frontier of capabilities, were trained with less compute than 1e26 FLOPs，许多还明显更少。图 1 同时放出 Anthropic 与 OpenAI 的曲线，但文中明确数据集和单位不同，heights are not comparable。能力侧写两家最好的已发布模型在 AECI 上彼此大约不超过十个点；Claude 3.5 / 3.6 / 3.7 Sonnet 的预训练 loss 几乎相同，AECI 却分别是 130、133、140。后文提到的思维链可读性、Mythos 5.1、以及 GPT-6 Astra 的某些退化，都是文中的初步观察，作者自己也写 We do not have a solid science of alignment。他们的建议是在 loss 之外再跟踪训练后的总体能力、模型能否规避监测，以及 AI 在多大程度上加速 AI 研究、人是否还在环内。文中还主张让嵌入式评估人员以类似员工的权限去审计开发者的指标和承诺。

政策圈、安全评测机构和想跟进「要不要给前沿定速」的媒体会盯着这篇。它本身不是一个对开发者收费的产品。普通读者如果只看标题，很容易看成「Anthropic 今天发布了新模型」或「两家已经签了共同上限」，这两件事今天都没有发生。老师在课上用，可以把「loss 几乎不变、能力分数却在涨」这组官方口径当作讨论材料，但不要把它讲成已经证实的安全定律。

### OpenAI 的四维球面预印本，先分清它反驳的是哪一条猜想

仓库说明在 [Exotic four-spheres detected by Khovanov homology](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/README.md)，PDF 是同一目录的 [paper.pdf](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf)，栏面写 OpenAI · December 4, 2026 edition。官方原句是：The paper constructs smooth homotopy four-spheres that disprove the smooth four-dimensional Poincaré conjecture。它还写，借助同日另一篇关于 framed Khovanov homology 黏合理论的预印本，每个例子的任何柄分解都同时需要 1-handle 和 3-handle；挖掉一个开的坐标球后，得到不能光滑嵌入标准四维球面的奇异紧致四维球。Hacker News 今天下午有讨论，今晚首页大约 215 分，条目是 [OpenAI: Smooth four-dimensional Poincaré conjecture disproved](https://news.ycombinator.com/item?id=50769342)。

这条最容易写过头。它是 openai/math 仓库里的预印本，不是已经完成同行评审的期刊定稿。它针对的是光滑四维庞加莱猜想，不是克莱研究所有百万美元悬赏、后来由佩雷尔曼解决的三维拓扑庞加莱猜想，也没有官方材料显示研究所已经把奖金发给 OpenAI。仓库把作者写成 OpenAI，但原文并没有让我写出「某个聊天窗口里的模型自动证出了定理」这种过程。数学系、拓扑学和形式化验证社区会先审证明和 Lean 材料；对做题、写代码的日常工具来说，今天没有因此出现一个新的可调用模型。学生和老师如果要跟进，直接读 README 和 PDF，等社区把证明拆开看，比转发「AI 证伪了庞加莱猜想」这种标题更重要。

## 最佳实践

### 想看清团队到底用了多少 agent hours，AWS 给了一篇监测 howto

官方博是 [Monitor AWS Quick and Kiro usage and adoption across your organization](https://aws.amazon.com/blogs/machine-learning/monitor-aws-quick-and-kiro-usage-and-adoption-across-your-organization/)，栏面 04 DEC 2026，约北京时间昨天 23:47。这是 Technical How-to，不是新模型或新套餐首发。Quick 会把用量事件作为 vended logs 放出，开源引导脚本把聊天活动、agent hours、反馈、索引用量四类日志送到客户自己的 S3，再建成数据集和可选的起步仪表盘，并可与 Kiro 用量报告、组织数据拼接，用来做内部成本分摊。文中举例在某一报告期用 Athena 对上仪表盘：970 条消息、8 个用户——这只是文中的演示报告期，不是 AWS 全球或某家客户的总量。

已经在用 Quick 或 Kiro 的企业 IT 和 FinOps 会用得上。AWS 继续按云账户收费，这篇是在教客户自己看账单背后的行为。管理员可以按官方博把日志通路接起来，先看本账号里的 agent hours，再决定要不要做分摊。不要把文中的 970 和 8 当成行业基准。

### Gemini Decisions API 今天多了一份入门指南，不是新产品首发

[@GoogleAIStudio](https://x.com/GoogleAIStudio/status/2128941754313269431) 在北京时间今早 03:57 指向 [Getting started with the Gemini Decisions API](https://ai.studio/learn/getting-started-with-gemini-decisions-api)。公司博 [Gemini Decisions API: Fast, calibrated multimodal decisions](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) 署的是 2026 年 11 月 11 日。官帖把计算延迟写成约 50–100 ms，当时公司博写的是 150–250 ms，两个数字不要揉成一个「官方延迟」。价格在官帖里是每百万 input token 0.10 美元、output 为 0。做分类、审核和打分的团队可以按新指南把 yes/no、choice、rubric 跑通；只是不要在今天的标题里写成「谷歌发布了 Decisions API」。

## YC 动态

F26 Demo Day 的官方页 [ycombinator.com/demoday](https://www.ycombinator.com/demoday) 今晚仍是 200，正文仍写 The F26 Demo Day will be held on Wednesday, December 2nd。页上提供 FAQ、Startup Directory 和 Launch YC，没有已经开始、已经结束或路演结果的表述。第三方评论和「我们去了现场」的文章今晚也能搜到，但那不是 YC 官方成绩单，我也不用那些文章里的批次规模或投资数字来写今天的头条。

Launch YC 上倒是出现了一家新的 AI 公司。 [Velvet: Building a model that my grandparents can talk to](https://www.ycombinator.com/launches/Z2t-velvet-building-a-model-that-my-grandparents-can-talk-to) 在 2026-12-05T00:12:49.129Z 上线，约北京时间今早 08:12，launches 总数从上午的 3550 变成 3551。目录信息写它是 Fall 2025 批次，官网是 [velvetlab.ai](https://velvetlab.ai/)，产品是全双工语音模型 Ivy，强调带口音的英语。Launch 正文是创始人自述：训练数据 Mosaic 约 5000 小时、100 多个原籍国口音；评测是 1140 通模拟 Tau Voice 通话里的 6120 个主叫轮次，和 ElevenLabs、Cartesia 的流式转写对比，自述在干净音频上与 ElevenLabs 持平、经电话线路落后 0.4 分。他们提供自托管的企业部署。今晚票数只有 2，我按惯例不把它当成「今日最大新闻」，只作为本窗新出现的 YC AI Launch 记下来。文中对 Grok Voice、GPT-Live 在口音条件下掉点的数字，是 Velvet 对 Tau Voice 的转述，不是 xAI 或 OpenAI 今天的官方稿。

其余已出现过的 Launch，票数今晚变化不大：Adalat AI 仍是 5 票，Yogurt 仍是 14 票，OneCLI 仍是 2 票。默认仍不靠这几票上头条。上午记下的 RATLOG 预订额、heyyyy 创始人自述的年化 run rate，也还是当事方自己的数字，不是 Demo Day 官方成绩单。

做客服语音和出海呼叫中心的团队，如果正好被口音问题卡住，可以按 Launch 页找 Velvet 谈自托管；这是销售线索，不是已经验证的替换方案。普通开发者今天没有看到可公开下载的 Ivy 权重，也就谈不上本地安装。

## 今日机会总结

今天没有新的闭源对话旗舰，也没有 YC 官方公布的 Demo Day 成绩单。能马上动手的，多半是基础设施和迁移：Hugging Face 的容器仓库、NIM 的调优配置、Grok Build 的后量子项目模板，以及已经放出权重的 MiniCPM5 和 SOV-Omni-1-Mini。能看、但还不能当成既成事实的，是 Kaplan 的定速讨论，以及 OpenAI 数学仓库里那篇光滑四维庞加莱猜想预印本。FLUNG 和 Ash 也都带着非商用或收入门槛，不宜直接写进生产方案。

云推理、政务软件、语音客服、机器人仿真和端侧应用，各自会对上不同的一条。赚钱的人大多已经写在官方页上了：OpenAI 向加州公共机构收企业用量，Grok Build 向符合条件的付费组织收项目内的模型用量，英伟达继续卖 GPU 和 NIM，Hugging Face 按存储额度计费，面壁和 Salesforce 则是先把权重按 Apache 2.0 放出来。这些都不是投资建议，只是把「谁在向谁收费」对回原文。

## 普通人今天就能做的 3 件事

1. **已经在用付费 Grok Build Teams 或 Enterprise 的程序员，先打开官方的 [Post-Quantum Upgrade Project](https://grok.com/news/post-quantum-migration-with-grok-build) 看自己的组织是否符合额度条款。** 条款写的是 12 月 2 日已在籍、2027 年 1 月 31 日前用指定模板开工、每个组织一次性 1000 美元、只用于该项目里的 Grok 模型用量、到账后 30 天有效。不符合条件的，也可以先按官方页里的六步，把仓库里的 TLS、SSH 和依赖算法清点一遍，不必为了领额度新开工具。PR 仍然要人审，不要自动合并。

2. **有 NVIDIA GPU、已经或准备用 NIM 的推理开发者，按 [NIM Quickstart](https://docs.nvidia.com/nim/large-language-models/get-started/quickstart) 跑通一次请求，再对照[官方博](https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/)用自己的流量测。** 把 2.01 倍当成官网在特定模型和特定卡上的自报峰值，而不是写给客户的保底承诺。如果今天并不用 NIM，改去 Hugging Face 的 [Container Repos 文档](https://huggingface.co/docs/hub/en/containers) 打开开关，先推一个小镜像，看懂 digest 和 `--preserve-digests` 的取舍再考虑生产。

3. **想在自己的电脑或手机上跑本地助手的人，可以从 [MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) 或[魔搭上的同名仓库](https://www.modelscope.cn/models/OpenBMB/MiniCPM5-15B-A2.5B)下官方检查点，许可证是 Apache 2.0。** 先按官方 README 在本机跑通，再决定要不要接 coding harness。奥数相关的宣传，请把「CMO 官方认证」和「IMO 自测」分开说。B 站这条 [MiniCPM Ollama官方部署教程](https://www.bilibili.com/video/BV14U411U7tV/) 可以当同类操作参考，讲的不是 15B 这一档本身。
