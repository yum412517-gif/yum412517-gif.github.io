---
layout: post
title: "AI 每日精选 | 2026-12-04：有的开源权重今天就能下，有的还要等安全评估或预览资格"
date: 2026-12-04 21:00:00 +0800
categories: [AI 新技术]
excerpt: "阿里通义千问团队今天放出了 Qwen4-35B-A3B，这是 Qwen4 系列里第一款开源权重，Apache 2.0，Hugging Face 和 ModelScope 上都能下。模型卡写的是 35B 总参数、激活约 3B，另加 20B n-gram 嵌入和 2B MTP，原生 100 万 token 上下文，能吃文本、图像和视频。不要把它写成 Qwen4-Max 今天也开源了。同一天里，MiniMax M4 的官方博还是写着权重要等安全评估、希望几周内开源，Hacker News 上的 open-weight 标题不能直接当事实；谷歌的 MedGemma 2、Ai2 的 Molmo 3、欧洲的 Prelude 9B 倒是已经能下，只是各自的使用边界不一样。Gemini API 的对话中途改指令仍是 preview，Token Misuse 检测还在 Private Preview。观点是有的开源权重今天就能下，有的还要等安全评估或预览资格。"
---
![AI 每日精选封面 2026-12-04](/assets/2026-12-04-ai-daily-digest-cover.jpg)

> 先说明一下：素材是我借助 AI 收集整理的，时间都按北京时间。写着「据 X 摘要」的，是 X 平台自动生成的新闻摘要，我暂时没找到一手来源，大家看的时候打个折。每条后面关于行业、公司、赚钱机会的判断都是我个人的看法，不是事实，更不是投资建议。教程视频都是网上公开的，标了「同类操作参考」的，讲的是同一类操作，不是针对这款新产品本身。

## 有的开源权重今天就能下，有的还要等安全评估或预览资格

今天把常用的官方栏又过了一遍。OpenAI 新闻栏顶还是凌晨那篇讲如何测量 alignment 的方法稿，没有新的对话旗舰。Anthropic 新闻室、GitHub、苹果开发者新闻和 YC 博客，也没有今天新的旗舰主文。F26 Demo Day 的官方页上午还打不开，今晚 `/demoday` 可以打开了，但正文仍写 The F26 Demo Day will be held on Wednesday, December 2nd，面向约 1,500 名投资者与媒体的邀请制活动；页上没有已经开始、已经结束或路演结果的表述。现在已经是 12 月 4 日晚上，仍不要根据日期过了，就判断官方已经公布结果。

上午场其实已经记下了不少东西：谷歌在北京时间今天凌晨发布了面向健康 AI 开发者的开源模型 MedGemma 2；MiniMax 的 M4 官方博当时就已经能读到，API 和套餐也写了今天能用，但权重还要等安全评估；Black Forest Labs 放出了 FLUX 3.1 Image；Ai2 开源了 Molmo 3；欧洲的 OpenEuroLLM 放出了基座模型 Prelude 9B；Mistral 的 Crashtral 还只是预览。真正把今天主线钉住的，是上午采集结束之后才出现的通义千问 [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)。官方账号 [@Alibaba_Qwen](https://x.com/Alibaba_Qwen/status/2128672205282435077) 在北京时间今天 10:06 发帖，写它以 Apache 2.0 开放权重。Hugging Face 和 ModelScope 上都能下，通义万相云上也提供了托管接口。同一天里，MiniMax 官方博的口径没有改，权重要等内部和第三方安全评估完成后，「希望几周内」再开源；Hacker News 上把仓库写成 open-weight，跟官网对不上。Gemini API 今天补进笔记的「对话中途改系统指令」仍是 preview；企业侧的 Token Misuse 检测还在 Private Preview。

有的开源权重今天就能下，有的还要等安全评估或预览资格。

个人观点，不构成投资、采购或技术选型建议。数字和能力边界以各条原文为准。

## 今天最值得看的几件事

1. **通义千问放出了 Qwen4 系列第一款开源权重 Qwen4-35B-A3B，但不要把它写成 Qwen4-Max 今天也开源了。** 模型卡是 [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)，合作博是 [Welcome Qwen 4: Cutting-edge intelligence on-device](https://huggingface.co/blog/qwen4)。许可证是 Apache 2.0。官方比较句和云上定价都要按原文写，模型卡配图里的完整榜分今晚没有从正文里抄全，就不编。

2. **MiniMax M4 的官方博今晚仍写着权重要再等几周，API 倒是能用。** 官方博是 [MiniMax M4: The Intelligence Frontier Under Compute Constraints](https://www.minimax.io/blog/m4)。页内的发布时间写成 2026-12-04T12:00:00.000Z，约北京时间今天 20:00，但页面上午就已经能打开；文末仍写完成安全评估后会继续开源权重，希望在未来几周内完成。GitHub 仓库是技术报告入口，不是已经可下载的权重。

3. **谷歌的 MedGemma 2 是给健康 AI 开发者的开源模型，不是今天向医院或患者直接上线的诊疗产品。** 官方博是 [Introducing MedGemma 2](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)。26B MoE 和端侧的 E4B 是两档，页面写了明确的非直接临床免责声明。

4. **FLUX 3.1 Image 今天就能在 Image Studio 和 API 里用，速度和 Elo 都是官方表述。** 官方博是 [Introducing FLUX 3.1 Image](https://bfl.ai/blog/flux-3-1)。不要把「比 Nano Banana 2.1 更快更好」写成已经核对过的第三方结论。

5. **Gemini 4 Neon 开始进 Google 搜索的 AI Mode，但这不是 Neon 文本模型今天首发，而且目前只看到官方账号的帖。** [@Google](https://x.com/Google/status/2128672364518887798) 写的是向 Google AI Pro 和 Ultra 订阅者全球推送，在 AI Mode 的模型下拉菜单里选择。免费用户不要按「搜索已经默认换成 Neon」去理解。

## 模型发布

### 通义千问今天放出了 Qwen4-35B-A3B，这是这个系列里第一款开源权重

北京时间今天上午 10:06，官方账号 [@Alibaba_Qwen](https://x.com/Alibaba_Qwen/status/2128672205282435077) 发帖说，Qwen4-35B-A3B is open-weight under Apache 2.0。我这边用官方接口读到的正文，写到它是原生多模态 MoE（35B total, 3B activated）、1M-token native context，并写 Outperforms dense Qwen3.8-27B, and matches Qwen3.8-Flash-Next at ~1/3 the size；后面是一张配图，接口没有再给出更长的说明文字。点赞和曝光以今晚采集时为准，大约是 1.8 万和 163 万，数字会变。

第一方说明看模型卡 [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)。参数原文是 35B with 3B activated, plus 20B n-gram embedding and 2B MTP，上下文是 1,048,576 natively，专家数 256，每次激活 8 个 routed expert 加 1 个共享 expert，输入可以是文本、图像和视频，输出是文本。Hugging Face 合作博 [Welcome Qwen 4](https://huggingface.co/blog/qwen4) 栏面写 December 4, 2026，页内时间戳是 2026-12-04T00:00:00.782Z，约北京时间今天 08:00，看起来更像日期戳；和官方帖、Hacker News 帖出现的时间相比，还是以 10:06 前后为准更稳妥。合作博里把激活参数写成约 3.8B、PLE 约 20.5B、总计约 56B，和模型卡的写法不完全一样，我按模型卡和云文档来记，不把两套数字揉成一个「准确值」。

还要分清系列里的另一档。模型卡写他们已经把同一套架构推到了 [Qwen4-Max](https://qwen.ai/blog?id=qwen4-max)，并称它是该系列旗舰；同时又写 the Qwen4 open model series is now on its way。vLLM 官方博 [Qwen4-35B-A3B on vLLM: Day-0 Support](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) 署的是 December 4, 2026，明确写这是 the first open model of the Qwen4 series。所以今天能下的是 35B-A3B，不是 Max 的开源权重。

托管接口方面，模型卡指向 [Qwen Cloud 上的 qwen4-35b-a3b](https://www.qwencloud.com/models/qwen4-35b-a3b)。页上的标价是输入每百万 token 0.06 美元，输出 0.36 美元，隐式缓存读取 0.003 美元；另有 5 分钟和 1 小时显式缓存的创建价 0.075 / 0.12 美元，显式缓存读取也是 0.003 美元。这些都是该页原价，我没有换算成人民币，也没有核对任何折扣套餐。阿里云 Model Studio 的 [qwen4-35b-a3b 文档](https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b) 同样把它写成 2026 年 12 月发布的开源版本，页上的 Updated at 是 2026-12-04 02:06:53，没有标明时区。ModelScope 上也有同名仓库，今晚能打开。

怎么跑，官方已经写了不少。合作博给了 transformers 的示例，也写了 llama.cpp、MLX、vLLM、SGLang 的 day-0 支持，以及 reasoning_effort 的四档：xhigh、high、low、off。模型卡还点了 [Unsloth 的 Qwen4 文档](https://unsloth.ai/docs/models/qwen4)，今晚核过是 200。vLLM 博文里有一组他们自己的数字：在一张 B300 上，FP8 检查点对 SPEED-Bench 提示、按推荐采样设置，单请求生成 514 tokens/s；还写 1M 上下文时把 20B 的 n-gram 表放在主机内存里，从而让模型和满上下文能放进一张 GPU。这些是 vLLM 自己的实验，不是通义千问模型卡里的官方总榜。

榜分这件事我刻意写少一点。模型卡的成绩主要在一张图里，正文没有给出我能直接抄全的表格。页上能读到的条目里，DeepSWE 是 61.8、GPQA Diamond 是 86.9，都注明未验证；Terminal-Bench 4.1 的 21.2 则写明是 Artificial Analysis 打的，不是作者自己的分数。官方账号后来有一封 [感谢 Artificial Analysis 的帖](https://x.com/Alibaba_Qwen/status/2128689014370918506)，里面说 Glad to see Qwen4-35B-A3B is the most intelligent under 150B——这是他们对 AA 评论的转述，我没有去把 AA 的整张榜核对一遍，也不把它写成已经定论的「150B 以下第一」。Hacker News 首页这条今晚大约 788 分，讨论在 [这里](https://news.ycombinator.com/item?id=50755448)。

从行业上看，阿里云和通义万相云显然希望企业把推理跑在他们的接口上；做本地部署和推理框架的团队，比如 vLLM、SGLang、Unsloth、llama.cpp，则靠今天这种 day-0 适配把用户留在自己的栈里。和它直接比较的，是已经把 denser 或更大 MoE 卖给同一批开发者的自家 Qwen3.8 系列，以及海外同等体量的开源模型。谁在赚钱，要分开看：云上按 token 收费的是通义的托管服务；自己租 GPU 或买卡来跑开源权重的人，付的是云厂商或硬件商的钱，模型本身按 Apache 2.0 可以商用，但别忘了上下文特别长的时候，内存和缓存策略才是真正的成本。

程序员今天就可以按 [合作博](https://huggingface.co/blog/qwen4) 里的 pipeline 示例，把 `Qwen/Qwen4-35B-A3B` 拉下来做一次图文或视频问答；如果只是想先走通本地量化，看 [Unsloth 文档](https://unsloth.ai/docs/models/qwen4)，再决定用 GGUF 还是 MLX。电商和内容团队如果只是要写商品说明或看图说话，用云上的 `qwen4-35b-a3b` 会比自己伺候 1M 上下文更省事。老师和自媒体先读模型卡，不要把官方比较句或 AA 的评论当成已经验收过的课堂或出版结论。

上手可以看官方合作博里的代码；视频我核到一个对得上型号的操作说明，是 YouTube 上的 [Qwen 4 Just Went Open: Its 36GB File Runs in 22GB of Memory](https://www.youtube.com/watch?v=Tnq9WQXuPv8)，讲的是 Qwen4-35B-A3B 的本地文件和显存需求。片中的 22 GB、95 tokens/s 这类数字是视频作者的表述，不是模型卡原文。B 站也有今天的快讯 [阿里开源 Qwen4-35B-A3B，原生 1M 上下文！](https://www.bilibili.com/video/BV1UVkHzwEcU/)，标题对得上，但更像加急汇总，里面的「12 项全面超过」和最低内存数字，我都不按官方口径引用。

### MedGemma 2 是给开发者的开源医疗模型，不是今天上线的诊疗产品

谷歌公司博 [Introducing MedGemma 2: our most advanced open model for healthcare](https://blog.google/innovation-and-ai/technology/health/medgemma-2/) 栏面 Dec 03, 2026，JSON-LD 的发布时间是 2026-12-03T17:00:00+00:00，约北京时间今天 01:00。配套还有 [Google Research 的说明](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)。正文写的是面向健康 AI 开发者的开源模型，用来搭建「有临床人员把关」的工具。不要把它和昨天精选里的 Gemini 4 Live 混成同一件事，更不要写成谷歌今天向医院或患者直接交付了一款可以自动看病的产品。

规格是两档。26B MoE 推理时只激活 4B 参数，面向服务器和本地托管；E4B 面向手机、平板和笔记本，文中写低内存占用允许在护理点完全离线运行。官方自报的硬件表：26B MoE 的 16-bit 推理大约要 58 GB 内存，目标是单张 80 GB 以上的 GPU；E4B 16-bit 大约 18 GB；E4B 的 4/8-bit mixed precision（.litertlm）大约 4–5 GB，可在 Android / iOS / 桌面的 CPU、GPU 和 Pixel TPU 上跑，文中举例 Pixel 11 Pro、Samsung Galaxy S26。可用性写今天可在 Hugging Face、LiteRT-LM、llama.cpp、Ollama、Unsloth、MLX 等生态里拿到，Google Cloud 客户也可以通过 Gemini platform 部署。

研究博给出的，是相对 Gemma 4 的官方自报工具评测：MedAgentBench 上 26B MoE / E4B 相对准确率分别高 6% / 9%；AgentEHR 上 26B MoE 的 F1 相对高 31%，E4B 达到 Gemma 4 的 2.5 倍以上；MedCalc-Bench-Verified 上相对准确率分别高 10% / 56%。这些都要写成官网自己跑的数字。页上还写既有 MedGemma 生态已经下载超过 1,000 万次、被 2,000 多篇文献引用——那是既有系列的累计数字，不是 MedGemma 2 今天的下载量。免责声明必须留着：HAI-DEF 模型包括 MedGemma，不是准备在未经验证、未适配的情况下直接用于临床诊断、治疗建议或任何直接临床实践。

医院信息系统、电子病历和医学影像厂商会更关心这类模型；制药和保险一侧如果有自己的安全合规流程，也可以拿它做内部工具的原型。谷歌云按平台来收费，开源权重本身则让有 GPU 的医院 IT 或科研团队可以先在内网验证。普通开发者如果要试，先看官方博和 Hugging Face 上的检查点，把输出交给有执照的临床人员核对，而不是自己给周围的人「看看这个指标正不正常」。老师做演示也一样，先把免责声明读完。

我没有找到专门讲 MedGemma 2 的上手视频。B 站这条 [谷歌新一代 MedGemma 1.5](https://www.bilibili.com/video/BV1MqQ8BcEfY/) 讲的是上一档，标成「同类操作参考」，不要当成 2 的官方教程。

### MiniMax M4 的官方博已经能读，权重却还要等安全评估

官方博 [MiniMax M4: The Intelligence Frontier Under Compute Constraints](https://www.minimax.io/blog/m4) 今晚再抓仍是 200。页内 datePublished 是 2026-12-04T12:00:00.000Z，约北京时间今天 20:00；实际上页面上午就已经能打开，Hacker News 的讨论从昨天 23:52 就开始了。我按「官方博已经上线，但时间戳和实际可见时间不完全一致」来写，不把它说成「今晚 8 点才突然出现」，也不说成「早上就已经开源权重」。

正文自称 natively multimodal，2.74 万亿总参数，每 token 激活 660 亿，上下文 100 万 token，并写 it is the most intelligent model we have ever trained。stands at the intelligence frontier of both Chinese and open-source models 是官网自评，不是第三方实测第一。架构上，68 个 attention 层都用 MSA2，并配 MFlashKV。官网自报相对上一版 per-token KV cache 需求降 4 倍，prefilling / decoding 吞吐分别升 4.48 倍和 8 倍。文中还写它能在华为 950DT、平头哥镇武 M890 SuperNode 等芯片上跑，并给出一组跟 Kimi K3.1 在 NVIDIA GB300 上的对比——括号里写明 Kimi 的基准数据引自 SemiAnalysis，这是官网引用加自报。安全方面，公开的通用版已经减弱了部分网络安全能力，会另向合规的安全研究机构提供 Cyber edition。

定价是官方数字：API 每百万 input token 0.80 美元，output 3.10 美元，cached input 0.05 美元。入口是 [API 定价页](https://platform.minimax.io/docs/pricing/overview)、[M Plan](https://www.minimax.io/m-plan) 和 [MiniMax Code](https://code.minimax.io)。文中写个人开发者用 M Plan 可以在同样预算下获得多倍用量，MiniMax Code 还有限时 2 倍夜间加成，新模型和新档套餐没有 5 小时用量上限。文末仍然是那句：完成内部和第三方安全评估后，将继续开源权重，希望在未来几周内完成。[GitHub 仓库](https://github.com/MiniMax-AI/MiniMax-M4) 今晚能打开，是技术报告入口。Hacker News 今晚大约 520 分的条目把标题写成了 open-weight，和官网不一致，不要跟着标题写。

对国内做大模型 API 的公司来说，这是把旗舰能力先放到自己的计费接口里；做国产算力的华为、平头哥则被写进了官方部署叙述里。程序员和做设计、视频的人，如果只是想试用，走官方 API 或 MiniMax Code 就可以，不必等权重。自媒体不要把官网演示里的 3D 校园、从空目录写浏览器当成第三方复现。等权重真正放开，再谈本地部署不迟。

### Molmo 3 把 3D 和空间接地开源了，但不是所有子项都领先

Ai2 的 Hugging Face 博 [Molmo 3: Bringing 3D understanding and grounding to an open vision-language model](https://huggingface.co/blog/allenai/molmo3) 的发布时间是 2026-12-03T15:55:32.523Z，约北京时间昨天 23:55。它放出 4B 和 8B 的权重、训练数据和代码，把场景几何、3D 接地和空间推理收进同一模型。评测数字全是官方自报，而且他们写了 We tuned prompts and thinking settings for the competing models。Depth-Eval 上 8B 是 83.0，Gemini 4 Argon 是 62.0；3D MVP-Eval 上 8B 是 66.6，闭源最好的 GPT-6 Astra 是 12.3。同一页也写了落后的地方：CrossPoint 对应指向子任务上 8B 是 90.1%，Argon 是 92.2%；PixMoPoints-Eval2 指向和分割、以及 SACo/Gold 上，SAM 3 或 Argon 仍有更高的数字。不要改成全面领先。页面正文没有写出许可证名称，我也不自行补一个。

做机器人、仓储和制造质检的团队会更关心空间接地；地图和 AR 公司也可以拿 4B/8B 做原型。普通开发者今天就能从官方博进入模型和数据，先在自己的图上复现指向和深度，而不是直接拿去控制真机。

### Prelude 9B 是全链路开放的欧洲基座模型，不能直接当聊天机器人

官方博是 [Prelude 9B: the first open model from OpenEuroLLM](https://openeurollm.eu/blog/prelude-announcement)。这是一个只处理文本的 dense base model，Apache 2.0，连同中间检查点、训练数据、配置、代码和日志一起开放；指令微调版还写 will be releasing... in the next few weeks。页上写得很清楚：A base model, not an assistant，没有做过 instruction-tuning、alignment 或 safety-filter，不应在未再微调并补上安全措施的情况下当作聊天机器人部署。权重入口是 [openeurollm/prelude-base](https://huggingface.co/openeurollm/prelude-base)。Hacker News 上午首页大约 739 分。欧洲做主权模型和超算的机构会更关心这类项目；普通用户如果只是想聊天，先等指令版，或去用已经对齐过的模型。

### Crashtral 还是预览，权重要到 2027 年 1 月

Mistral 官方博 [Introducing Mistral Crash Dynamics](https://mistral.ai/news/mistral-crash-dynamics/) 把这款模型称为 Crashtral，是 Forged models 家族里第一个物理基础模型，预测车辆在正面碰撞中如何变形。页内的 datePublished 是占位符，不要给它编一个发布日期。规格写 1.5B 参数，预训练数据 4 万次整车仿真，现在是 early preview，Weights will be released in January 2027。汽车主机厂、仿真软件和保险定价会是它的潜在场景；今天还没有可下载的权重，也还不是已经在主机厂落地的量产系统。文中提到正与 NVIDIA 一起做开放基准，那是展望，不是今天已经交付的共同产品。

## 工具与产品

### FLUX 3.1 Image 今天就能在 Image Studio 和 API 里用

Black Forest Labs 官方博 [Introducing FLUX 3.1 Image](https://bfl.ai/blog/flux-3-1) 栏面 December 3, 2026。正文自称 the fastest frontier image model in the world，并写 Generate and edit images in 3 seconds，at a quality ahead of Nano Banana 2.1。这些是官方表述。文中另写在第三方 Elo 排名里比 FLUX 3 Image 上升 14 位、分数高于 Nano Banana 2.1，但页面没有写出这份榜的主办方和样本，不要写成已经核实的独立评测第一。分辨率写从 1 MP 的 3 秒到 16 MP 的 15 秒以内，最高到 4K / 16 MP。开发者可选 fast 和 quality，1 MP 时分别是每张 0.015 和 0.030 美元，输入图包含在价格里。新能力包括涂抹遮罩、十六进制色值和 bounding box、最多 10 张参考图，以及图内改字。可用性原文是：today in Image Studio and through the BFL API。公司可以许可权重做微调，这不等于今天已经全面开源。

电商卖家、设计师和独立站主，如果要做商品图或海报改字，可以直接去 Image Studio 或走 API，先用自己的产品图对比 fast / quality 两档，并看清每张图的价格。我没有找到专门讲 3.1 这一个版本的实操视频，就不编一个「FLUX 通用教程」的链接；官方博和文档是更稳的入口。

### Pillowfort 是 Google Labs 的实验画布，先只在七个国家、18 岁以上开放

官方博 [Try Pillowfort](https://blog.google/innovation-and-ai/models-and-research/google-labs/try-pillowfort/) 的发布时间约北京时间今天 02:00。它是用 Gemini 4 模型家族做的实验性游戏创作画布，可以从想法、手绘或 remix 别人的游戏开始，导出可玩的 2D/3D 项目。上传素材官方写 Your uploads are not used to train our models。直接发布到 Playground 还写着 coming soon。上线范围是美国、印度、日本、墨西哥、尼日利亚、巴基斯坦和菲律宾，且需要 18 岁以上；其他地区可以排队。产品说明在 [labs.google.com/pillowfort/about](https://labs.google.com/pillowfort/about)。独立游戏开发者和老师如果正好在这七个国家，可以先拿它做原型或课堂小游戏；在中国的开发者现在还进不去正式名额，只能先看官方博和演示，加入等候名单。同一时间 Googlebook 的十二月更新不是这条的主线。

### Gemini 4 Neon 开始进入搜索，但只对 Pro 和 Ultra，而且今晚只有官帖

[@Google](https://x.com/Google/status/2128672364518887798) 在北京时间今天 10:06 写：Gemini 4 Neon is now rolling out globally in Search for Google AI Pro and Ultra subscribers，在 AI Mode 的模型下拉菜单里选择，用来处理更细、更多步骤的问题。今晚没有对上单独的官方博。Neon 作为文本模型并不是今天才首次出现，这次只是搜索里的推送范围。如果你已经付了 Google AI Pro 或 Ultra，可以打开搜索的 AI Mode 看下拉菜单里有没有 Neon；免费用户不要按已经换成这档模型来预期。

### 对话中途改系统指令，是 Gemini API 的 preview，不是聊天应用里的新开关

这条其实在北京时间今天 02:00 就已经挂在 blog.google 上，上午采集时漏记了，现在补上。官方博是 [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)，作者是 Gemini API 和 Google Cloud 的产品经理。正文写这项能力通过 Interactions API 以 preview 提供，示例代码用的是 v1beta 和 gemini-4-neon。新规则以 `system_input` 的形式插在当前轮，和原来的系统指令一起生效，冲突时以最新的为准；顶层的 system_instruction 和 tools 列表保持不变，是为了继续用 prompt cache。工具的增删目前只支持 function tools，不支持 MCP server tools。

做客服、运维和审批类 agent 的团队最用得上：比如临时冻结发版、收回退款工具、加上升级工单。这是给开发者的 API 能力，不是 Gemini 应用里多了一个按钮。程序员可以直接按官方博里的 Python 示例跑通一轮，先确认自己的项目已经用上 Interactions API，再考虑把权限变化写成 `system_input`，而不是塞进用户消息里。

### Eclipse 里可以用上 Antigravity，Token Misuse 检测却还在 Private Preview

Google Developers 博 [Bringing Google Antigravity to Your Eclipse IDE!](https://developers.googleblog.com/bringing-google-antigravity-to-your-eclipse-ide/) 栏面是 2026 年 12 月 3 日。扩展已经上 Eclipse Marketplace，面向企业里仍在用 Eclipse 的 Java、C/C++ 和云后端工作区，并强调工作区信任控制和未提交改动的保护。适合还没整体迁到 VS Code 或 JetBrains 的团队先在现有 IDE 里试 agent。不要写成所有 Eclipse 用户默认已经打开。

同一天的 [Catch token misuse with Agent Anomaly Detection](https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/) 则仍写 now in Private Preview on the Gemini Enterprise Agent Platform，需要 ADK 2.1.0 或更新版本。它要抓的是把 agent 推去写没人读的超长输出、递归改写和无限循环，并且声称不增加 agent 延迟。评测是官方在模拟法律文件审阅流量上的自报：对 runaway-token 滥用的召回从 29% 升到 76%，精确率从 94% 升到 98%，在诚实的重度用户会话上写 zero false positives。文中自己也说，换到代码生成或数据管道，token 增长形态会不一样。只有已经进入这个 Private Preview 的团队才谈得上打开它。

### Rex 取消了等候名单，终端本身免费

Superlogical 的 [Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone) 署 3 December 2026。Rex 是带复用后端的终端，不是新的基础模型。今天打开给所有人，不需要邀请或账号，价格写 Nothing. Rex is free and always will be。macOS 15+ 的客户端可以用，iPhone 和 iPad 需要 iOS 18+ 并连到 Rex server；Windows 客户端仍是 alpha，Linux 原生客户端也放到明年。对经常并开多个 coding agent 的程序员，它的卖点是把进程分成 working / waiting on you / done，避免代理卡住没人理。小店主和老师如果只是想找一个「AI 应用」，这个并不是给他们的产品。

### 其他今晚只记一笔的官方动态

Intuit 和 OpenAI 的客户故事，加上 Intuit 自己的博 [Open-sourcing NightFalcon](https://www.intuit.com/blog/innovative-thinking/tech-innovation/nightfalcon-context-aware-security-review/)，讲的是跨服务工作流安全审查。Intuit 自报 87% 的发现被确认为漏洞并修复，仓库是 [intuit/NightFalcon](https://github.com/intuit/NightFalcon)，页面可见 Apache 2.0。这不是 ChatGPT 里今天新出现的按钮，安全工程师可以去看仓库，不要把 87% 写成所有人的通测结果。官方客户故事在 [Intuit and OpenAI build NightFalcon](https://openai.com/business/customer-stories/intuit/)。

Perplexity 官方账号昨天夜里发帖，说 Teammates 可以在 CarPlay 上呼叫，需要更新 iOS 应用并连接 CarPlay。今晚仍没有对上单独署文的产品页，套餐限制我也不编。原帖是 [@perplexity_ai](https://x.com/perplexity_ai/status/2128580620104475061)。

OpenAI 的 [How we measure alignment](https://openai.com/index/how-we-measure-alignment/) 是安全方法说明，把测量分成静态评测、训练与部署中的监测，以及对抗式审计，并讨论了各自的限度。它不是新产品，也不要写成 GPT-6.2 今天首发。

## 最佳实践

### Frontier for All 承诺 1 亿美元，但页上没有单笔上限

OpenAI Foundation 的 [Introducing Frontier for All](https://openaifoundation.org/news/introducing-frontier-for-all) 栏面 December 3, 2026，写 Foundation 承诺 1 亿美元，把资金、嵌入人才和上手支持合在一起，帮助使命型组织用 AI。三种支持是 Fellows、Technical Enablement Grants 和 Hands-on Expert Support。页面没有写出单笔 grant 的上限，媒体里如果出现「最高多少万美元」，我这边不引用。Fellows 今天开放第一期带薪两年项目申请，第一期邀请了 30 个东道组织；东道组织自己面试、录用并指导工作。文中举了 Digital Green 的 FarmerChat，对方口述早期测试有 30% 的互动提升，这不是已经覆盖全部 300 万用户的正式结果。非营利机构的负责人和想做两年驻场的工程师，可以直接走官方页申请或登记；这不是给个人开发者发消费券的项目，组织也可以 choose whichever AI tools best serve their work，不是强制只用 OpenAI。

## YC 动态

YC 博客今晚仍没有新的主文。Demo Day 官方页上午是 404，今晚 [ycombinator.com/demoday](https://www.ycombinator.com/demoday) 恢复了 200，但句子还是 The F26 Demo Day will be held on Wednesday, December 2nd，没有成绩单。`/demo-day` 仍是 404。

新 Launch 方面，中午出现了 [Adalat AI](https://www.ycombinator.com/launches/Yet-adalat-ai-timely-justice-for-all)，是一家司法科技非营利组织，定位是帮法院把文书、转写和流程做快。Launch 帖自报已覆盖印度 11 个邦、约四分之一的法庭，并提到部分邦对其部分功能作了强制使用；这些是创始人自己的叙述，并链到 LinkedIn 动态，我没有去对政府公报。今晚投票数是 2 票，和上午记下的 Yogurt（14 票）、OneCLI（2 票）一样，我不把它们写成「现居榜首」或今天的精选头条。

## 今日机会总结

1. **要在自己的机器或公司内网跑开源模型的人，以及已经在用阿里云、通义万相云的团队：** 先看 [Qwen4-35B-A3B 模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B) 和 [Hugging Face 合作博](https://huggingface.co/blog/qwen4)。今天能下的是 35B-A3B，不是 Qwen4-Max。云上的标价以 [Qwen Cloud 模型页](https://www.qwencloud.com/models/qwen4-35b-a3b) 为准；本地部署先看官方示例和 [Unsloth 文档](https://unsloth.ai/docs/models/qwen4)，再决定量化档。官方比较句和 Artificial Analysis 的评论，都只当作来源明确的表述。

2. **做医疗信息化、电子病历或端侧健康工具的开发者：** 看 [MedGemma 2 官方博](https://blog.google/innovation-and-ai/technology/health/medgemma-2/) 和研究博，分清 26B MoE 和 E4B 的内存需求，并把非直接临床的免责声明留在产品说明里。相对 Gemma 4 的那些百分比是官网自报。

3. **要出图的电商和设计团队，以及想先试用国产旗舰接口的开发者：** 出图走 [FLUX 3.1 Image 官方博](https://bfl.ai/blog/flux-3-1) 里的 Image Studio 或 API，速度、画质和 Elo 都按官方表述来理解，先看清 0.015 / 0.030 美元的档位。试用 MiniMax 则走 [官方博](https://www.minimax.io/blog/m4) 给出的 API、M Plan 或 MiniMax Code，不要按 Hacker News 的标题等待已经放出的开源权重。

## 普通人今天就能做的 3 件事

1. **若你是开发者，机器还撑得住一次本地或云上推理：** 打开 [Welcome Qwen 4](https://huggingface.co/blog/qwen4)，按里面的 transformers 示例跑一次最简单的问答，或者先读 [Unsloth 的 Qwen4 文档](https://unsloth.ai/docs/models/qwen4) 再决定量化。想看别人怎么选本地文件，可以看 [这支已能打开的 YouTube 说明](https://www.youtube.com/watch?v=Tnq9WQXuPv8)，其中的显存和速度数字以视频为准，不以模型卡为准。

2. **若你已经订阅了 Google AI Pro 或 Ultra：** 打开 Google 搜索里的 AI Mode，看模型下拉菜单有没有 Gemini 4 Neon。依据是 [@Google 今天的官方帖](https://x.com/Google/status/2128672364518887798)，不是一篇单独的产品博，也还没有写到免费用户。

3. **若你做商品图、海报或想改图里的字：** 打开 [FLUX 3.1 Image 官方博](https://bfl.ai/blog/flux-3-1)，用 Image Studio 或 API 拿自己的一张产品图试 fast 和 quality。不要把「3 秒」和「超过 Nano Banana 2.1」当成已经验收过的第三方结论；今晚也没有找到专门针对 3.1 的可靠教程视频，就以官方页为准。
