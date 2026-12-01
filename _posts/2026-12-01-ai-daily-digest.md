---
layout: post
title: "AI 每日精选 | 2026-12-01：有的今天就能用，有的档期写到了明年"
date: 2026-12-01 21:00:00 +0800
categories: [AI 新技术]
excerpt: "昨天还停在传闻里的格密码话题，今天有了官方评估：Anthropic 公开了理论论文，CIRG 同日给出初步判断，Cloudflare 上午又写了一句 post-quantum cryptography is still safe。模型这边，档期并不一样。阶跃星辰的官方页写 today releasing Step 5，API 今天就能调；英伟达在华盛顿 GTC 的新闻稿里，把 Nemotron 4 Super 写成了 2027 年初。Amodei 的个人长文则把下一代模型的预训练主动推迟到 1 月。Cursor 桌面应用改名为 Grok Build。观点是有的今天就能用，有的档期写到了明年。"
---
![AI 每日精选封面 2026-12-01](/assets/2026-12-01-ai-daily-digest-cover.jpg)

> 先说明一下：素材是我借助 AI 收集整理的，时间都按北京时间。写着「据 X 摘要」的，是 X 平台自动生成的新闻摘要，我暂时没找到一手来源，大家看的时候打个折。每条后面关于行业、公司、赚钱机会的判断都是我个人的看法，不是事实，更不是投资建议。教程视频都是网上公开的，标了「同类操作参考」的，讲的是同一类操作，不是针对这款新产品本身。

## 有的今天就能用，有的档期写到了明年

今天把常用的官方栏又过了一遍。OpenAI 的新闻栏顶仍是昨天那篇原则文章，和一篇客户故事。Anthropic 新闻室里，仍然看不到格密码论文或 Amodei 长文的单独署文，栏面上还是更早的 Fable 5.2 和 Mythos 5.2。DeepMind、Hugging Face、GitHub、苹果开发者新闻和 YC 博客，也没有今天新的旗舰主文。YC 的 launches.json 没有新的 Launch，F26 Demo Day 还写着 12 月 2 日，周三。

真正要写的，是几件已经能对上官方页、但档期并不一样的事。昨天的精选里，加密话题还只能写成传闻和独立评审组成立，那篇稿不会改。今天能补上的是官方落地：Anthropic 在北京时间今天凌晨前后公开了格密码理论论文，CIRG 同一天发出初步评估，Cloudflare 今天上午又发了一篇官方博，标题就写 Post-quantum cryptography is still safe。模型这边，阶跃星辰的介绍页写 Today, we're releasing Step 5，并写已可通过 StepFun API 使用；英伟达在华盛顿 GTC 的新闻稿里，把 Nemotron 4 Super 的档期写成了 early 2027，把 Nemotron 3.5 Decision 写成了 mid-December。Dario Amodei 的个人长文里，下一代模型的预训练被主动推迟到 1 月。Cursor 的桌面应用则改名为 Grok Build。

有的今天就能用，有的档期写到了明年。

个人观点，不构成投资、采购或技术选型建议。数字和能力边界以各条原文为准。

## 今天最值得看的几件事

1. **格密码论文和 CIRG 评估落地了，官方和 Cloudflare 都没有把它写成实用破译。** [CIRG 的初步评估](https://cirg.org/statements/1/) 署的是 November 30, 2026。Cloudflare 今天上午的官方博是 [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/)，刊出时刻约北京 09:04。

2. **阶跃星辰发布了 Step 5，官方写今天就能通过 API 调用。** 介绍页是 [Introducing Step 5](https://www.stepfun.com/step-5/)，文档里的模型 ID 是 `step-5`。这是对 Step 5 Preview 的正式升级，不要当成一个完全没出现过的新名字，也不要把媒体标题里的「全球第一」写进自己的判断。

3. **英伟达在华盛顿 GTC 宣布了 Nemotron 4 系列，首款 Super 预期 2027 年初。** 官方新闻稿是 [NVIDIA Open Models Advance Frontier for Enterprises and Industries](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries)。同一篇里的 Nemotron 3.5 Decision，写的是 mid-December。不要把今天的宣布理解成今天就能下载 Super。

## 安全评估

### 论文和评估都出来了，加密并没有被解开

昨天那篇精选里，我把这件事写成了传闻，加上一个独立评审组的成立。那篇已经上线的稿不会改。今天要写的，是官方材料本身。

Anthropic 官方账号 [@AnthropicAI](https://x.com/AnthropicAI/status/2127538548119339339) 的发帖时间是 UTC 23:01 · 11-30，约北京时间今天 07:01。开头写的是：今天发布了一组关于格密码的理论论文。可核的仓库是 [anthropics/formal-math](https://github.com/anthropics/formal-math)。Anthropic 新闻室里仍然没有单独署文，所以不能把新闻页当成这次的发布页。WIRED 转述的公司口径是：The results do not have practical, real-world consequences for today’s security systems。

同期发出的，是 CIRG 的 [Initial Assessment of Anthropic’s Findings on Lattice Cryptography](https://cirg.org/statements/1/)，日期写 November 30, 2026。评估写：Anthropic 在 11 月 16 日向部分成员分享了结果；最突出的主张，是针对某些 module-lattice 问题的量子拟多项式时间算法，其中包括部分 Ring- / Module-LWE。它同时写：Anthropic 称，对主流格体制的经典攻击、以及对非结构化格的量子攻击，没有看到改进，部分结果反而加固了非结构化格的理论依据。把这套算法用到现行 NIST 结构化格标准 ML-KEM、ML-DSA 时，所需计算量仍远大于已知最佳攻击，而那些攻击本身已经远超实际可达；新攻击的规模是 galactic，而且还需要大规模量子计算。意义主要在渐近：若以某种方式放大这些标准，量子安全性的提升会比原先认为的慢。CIRG 的建议是继续向后量子密码过渡，不要因此推迟，并在应用允许时选用更高安全级别、考虑不同数学基础的混合方案、保持算法可替换。脚注里那个 2^1000 次量子操作仍远低于代价的例子，是为了说明量级，不是已经实测过的破译成本。

今天上午，Cloudflare 又发了官方博 [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/)，JSON-LD 的刊出时刻是 UTC 01:04 · 12-01，约北京 09:04。稿面直接写：这项研究是纯理论的，does not impact the security of deployed cryptosystems；Your encrypted data and Internet connections are still safe。文中同样用 galactic algorithm 来说明对现行参数的代价，并认为量子计算机更可能先危及椭圆曲线和 RSA，而不是格。稿里还有一句：截至发稿，73% of human traffic to Cloudflare is post-quantum encrypted。这是公司自己的流量口径，不是我核对过的统计。

晚间 HN 首页上，CIRG 这份评估大约 694 分。分数只能说明它被认真讨论了，不能拿来证明加密已经被解开。MIT Technology Review 今天也有[跟进报道](https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/)，我只把它当成对同一簇的媒体转述。

## 模型与产品

### 阶跃把 Step 5 交到了 API 上

在几家实验室还在写原则、写档期的时候，阶跃星辰把一款已经用过 Preview 的旗舰，写成了正式版。官方介绍页是 [Introducing Step 5: Bringing Frontier Intelligence into Everyday Work](https://www.stepfun.com/step-5/)，正文第一句就是 Today, we're releasing Step 5，并写这是对 Step 5 Preview 的升级，吸收了开发者和用户的反馈。文末写：Step 5 is available today through the StepFun API。页上没有单独的发布时间戳，我是晚间才核到这页的，不排除上午已经挂出来，所以只把它写成今天的官方发布，不写成「晚上才上线」。

我核过开放平台文档。[Step 5 文档](https://platform.stepfun.com/docs/zh/guides/models/step-5) 里，模型 ID 是 `step-5`，上下文窗口 1M tokens，输入支持文本、图片和视频，最大输出 64K tokens。[API 定价](https://platform.stepfun.com/docs/zh/guides/pricing/details) 以人民币计价，`step-5` 目前写的是：输入 7 元／百万 tokens，缓存命中 0.70 元／百万 tokens，输出 20 元／百万 tokens。同一张表里，`step-5-preview` 现在列出的单价也是这组数字。第三方平台上的限时折扣，不是阶跃自己的官方定价，我不会写进来。

介绍页上有不少对比 Preview 的数字，比如 Artificial Analysis Intelligence Index 从 29 到 40，以及若干编程、办公基准上的得分和「输出 tokens 更少」的百分比。这些都是官方自报，我没有做独立评测。量子位标题里的「1T 以下全球第一」，我没有在官方页上对上，不采用。

### 英伟达在会场把下一款开放模型写成了明年

华盛顿的 GTC 今天是大会与展览的首日，不是新宣布的一场会。英伟达晚上这批稿，集中挂在 [GTC DC 2026 新闻资料夹](https://nvidianews.nvidia.com/online-press-kit/gtc-dc-2026-news) 里，Newsroom 的 RSS 时间约北京 18:00。

最需要先看清档期的，是 [NVIDIA Open Models Advance Frontier for Enterprises and Industries](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries)。稿面写 Nemotron 4 Super 将是 Nemotron 4 开放模型系列里第一个登场的，coming in early 2027；Availability 一节又写 is expected to be available in early 2027。它还自称在编程、数学和多语言基准上可以实现高达 5 倍的吞吐量，并保持 frontier accuracy。这是尚未交付的模型的公司口径，不是今天就能复现的测试结果。同一篇里的 Nemotron 3.5 Decision，正文写 Available later this month，Availability 写 planned for release mid-December，规模是 80 亿参数，定位是在给定选项里做分类、选工具，以及判断要不要把复杂问题交给更大的模型或人。不要把 mid-December 提前成今天。

同一稿还列了几条已经分开写好的档期：CodonFM 5B 写 now available；Kumo Transaction 和最新 blueprint 写 this week；GR00T 2 的 early access 写 coming soon；Alpamayo 2 Edge 写 available now，机器人变体是 this week。Model Risk Bench 也在这篇新闻稿里宣布，配套说明见公司博 [NVIDIA Announces Model Risk Bench](https://blogs.nvidia.com/blog/open-model-risk-management-framework/)。这些可以记，但不要用 Super 的 2027 年把整张清单都说成「还没到」。

同一批里还有两条我只会点到为止的新闻稿。一篇是 [与 SpaceX 合作的 Vera Rubin NVL72 太空计算平台](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)，稿面写的是 NVIDIA Space Computing 和面向轨道数据中心的 Kyber Galaxy，引言是 will bring Vera Rubin accelerated computing into orbit。这是合作和参考架构的宣布，不是轨道数据中心今天已经开始运算。另一篇是 [Cerebras 与英伟达的多年合作](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference)，初始方案写的是 GB300 NVL72 做提示处理、CS-3 做生成，由 Dynamo 协调；并写解决方案将在今年内登陆 Cerebras Cloud，客户数据中心的部署也已经开始。这是新闻稿自己的表述，不要扩写成对所有客户已经开放。

## 入口与原则

### 改名已经写在官方页上了，原则也是长文，不是新模型

Cursor 桌面应用更名为 Grok Build，官方说明在 [Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build)，栏面日期是 30 Nov 2026，官方账号是 [@build](https://x.com/build/status/2127470300136964424)，发帖约北京 02:30。稿面回顾的是 8 月已经完成的收购，不是今天才宣布的并购。Agents Window 在官网正文里写的是 3x more responsive，X 帖写的是 3-10x faster，这是两个不同的表述，不要混成同一个已核数字。`@Cursor` 标签改成 `@Build` 的日期，文中写的是 December 7。2027 年的额外 10 GW 算力和 first Starmind satellite，是展望，不是已经上线的算力或卫星。

苹果昨天宣布与多家新闻机构达成商业合作，把新闻内容引入 Siri AI 的回答，官方稿是 [Apple partners with news organizations to expand access to news content in Siri AI responses](https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/)。Siri AI 目前仍是 beta，版本门槛和语言名单以 Newsroom 为准；在欧盟的 iOS、iPadOS 与 watchOS 上目前不可用，13 岁以下用户也不可用。不要写成已经在全球、含欧盟全量开放。

OpenAI 的 [People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future/) 和 Dario Amodei 的 [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)，都是政策或原则文章，不是新模型。Amodei 文中写：已将下一代模型的预训练推迟至少六周，从 November 到 January，主要是为了加强权重安保和对齐质量；若到 1 月仍不满意，还会继续延长。这是长文里的主动安排，不是已通过的法律，也不是因为某一场安全事故而被迫停训。OpenAI 文中写到的 September 暂停，是回顾，不是今天才发生的停训。

今早还记下两条新的 Launch YC：Agentcard 的 [opencommerce MCP](https://www.ycombinator.com/launches/YOw-opencommerce-mcp-faster-smarter-shopping-in-muse-across-millions-of-stores)，以及 Rhem Labs 的护理机器人 [Rhosie](https://www.ycombinator.com/launches/Xi2-meet-rhosie-the-fully-autonomous-care-robot)。今晚再抓时，前者 2 票，后者 1 票，都还谈不上被认真投票讨论，Launch 文案里的店铺规模、成本和免费 beta 窗口，我没有独立核对。F26 Demo Day 仍写在 [官方页](https://www.ycombinator.com/demoday) 上，是 12 月 2 日，周三。

我个人的看法是：今天真正能上手的，是已经写明「今天可用」的入口；会场上的开放模型和太空计算，眼下更适合先把档期抄进自己的计划，而不是当成已经交付的产品。加密评估值得读，但不值得据此改掉今天还在用的通讯和支付方式。这些都不是投资建议。

## 今日机会总结

今天能分清的，是三件事。第一，加密传闻已经落到官方论文和评估上了，CIRG 和 Cloudflare 都没有把它写成实用破译。第二，Step 5 的官方页写了今天可通过 API 使用，模型和价格以文档为准。第三，英伟达把 Nemotron 4 Super 写到了 2027 年初，把 3.5 Decision 写到了 12 月中旬，太空计算平台写的是「将把」算力带入轨道。Amodei 的预训练推迟、OpenAI 的原则文章，以及 Cursor 改名、Siri 的媒体合作，改的是节奏和入口，不是今天新出现的旗舰模型。

## 普通人今天就能做的 3 件事

1. **要在编程或办公代理里试新旗舰、而且能走阶跃 API 的程序员和团队：** 打开官方介绍页 [Introducing Step 5](https://www.stepfun.com/step-5/)，再对照文档 [Step 5](https://platform.stepfun.com/docs/zh/guides/models/step-5) 和 [API 定价](https://platform.stepfun.com/docs/zh/guides/pricing/details)。先确认模型 ID 是 `step-5`，再按文档里的调用方式跑一条自己的任务。定价以人民币官方表为准，输入 7 元／百万 tokens，缓存命中 0.70 元，输出 20 元。介绍页上的基准数字是官方自报，不要直接写进对外的效果承诺。我核过这几页文档，和今天这款正式版是对得上的；没有另外再找第三方教程视频。

2. **做安全、密码或基础设施的工程师，以及被昨天加密传闻问到的技术负责人：** 打开 [CIRG 的初步评估](https://cirg.org/statements/1/) 和 Cloudflare 的 [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/)，把「不是实用破译、但建议继续向后量子过渡」这一句看完。若要核对论文本身，仓库在 [anthropics/formal-math](https://github.com/anthropics/formal-math)。不要根据 HN 上的分数，或媒体标题里的「攻破」，去改今天的线上加密方案。

3. **已经在跟英伟达开放模型、或要给明年做技术规划的企业技术负责人：** 打开新闻稿 [NVIDIA Open Models Advance Frontier for Enterprises and Industries](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries)，先把 Availability 一节抄下来：Super 是 expected early 2027，Decision 是 mid-December，其余条目的 now / this week / coming soon 并不相同。不要把 5 倍吞吐量写成已经可以验收的指标，也不要今天就向业务方承诺「Nemotron 4 已经能用了」。同一批的太空计算新闻稿，适合当成合作宣布来读，不适合当成已经在轨的算力。
