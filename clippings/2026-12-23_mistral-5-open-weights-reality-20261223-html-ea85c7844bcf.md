---
layout: post.njk
source: https://yage.ai/share/mistral-5-open-weights-reality-20261223.html
web_feed:
  articleId: cmy0m9mxx0002fted68u0l67e
  feedSourceId: webfeed_yage_ai
  guid: https://yage.ai/share/mistral-5-open-weights-reality-20261223.html
  sourceUrl: https://yage.ai/share/mistral-5-open-weights-reality-20261223.html
speaker: yage.ai
title: Mistral 5 喊话不再需要中国模型，拆开代码和协议后，它到底能不能平替？
date: '2026-12-23'
summary: 法国公司 Mistral 发布第五代开放权重模型 Mistral 5，其副总裁宣称不再需要中国模型，但文章分析指出其核心架构（如线性注意力、混合专家、Muon 优化器）大量借鉴了中国开源实验室（DeepSeek、Qwen、月之暗面）已验证的方案。尽管 Mistral 5 在合规性上规避了美国 TRACE Act 等监管风险，但在实际应用中，其编程能力弱于 DeepSeek V4.1 Flash，且因缓存计费策略导致真实成本优势不明显。此外，Mistral 5 的许可协议从内网免费收紧至对年营收超 10 亿美元的企业收费，且自部署对硬件要求极高。结论是：技术架构全球趋同，选型应基于合规需求、具体场景（如编程或长对话）及成本约束，而非单纯的品牌产地。
area: tech-engineering
category: ai-application
tags:
  - mistral-5
  - open-weight-models
  - ai-comparison
  - model-architecture
  - ai-compliance
people:
  - Pierre Stock
  - Sebastian Raschka
companies_orgs:
  - Mistral
  - DeepSeek
  - NVIDIA
  - OpenRouter
  - Artificial Analysis
  - 月之暗面
  - 阿里
  - 智谱
products_models:
  - Mistral 5 Flash
  - Mistral 5 Nano
  - Mistral Large 4
  - DeepSeek V4.1 Flash 1214
  - Qwen4-35B-A3B
  - Kimi K3.1 Pro
  - GLM-5.4
  - TRACE Act
media_books: []
draft: true
status: evergreen
prompt_versions:
  web_feed_classifier: f077a6a1b8fd
---

12 月 17 日，法国公司 Mistral 发布了第五代开放权重模型预览版，包括一大一小两款：Mistral 5 Flash 和 Mistral 5 Nano（[官方博客](https://mistral.ai/news/mistral-5/)）。所谓开放权重，是指企业可以把模型参数下载到自己的服务器上运行。同一天，[WIRED 发布了](https://www.wired.com/story/mistral-nano-flash-5-ai-models-china/) 一篇报道，Mistral 科学运营副总裁 Pierre Stock 在其中表示，现在已经没什么理由继续使用中国模型了（“There is no good reason to use the Chinese models anymore.”）。

这句话是针对谁的？从一组市场数据可以看出来。OpenRouter 是一个聚合多家大模型接口的平台，它的 [2026 年度报告](https://openrouter.ai/state-of-ai/2026) 显示，开放权重模型占平台 78% 的使用量，其中 83% 来自中国实验室。对许多面向海外市场、受外企合规审计或美国监管动向影响的团队来说，DeepSeek 和 Qwen 虽便宜好用，却始终绕不开合规和断供顾虑。就在几天前的 12 月 9 日，美国国会刚刚提交了 [TRACE Act 草案](https://d12t4t5x3vyizu.cloudfront.net/gottheimer.house.gov/uploads/2026/12/TRACE_Act_xml.pdf)，试图要求托管平台设立登记门槛，专门管住来自受关注外国实体的开源模型及其衍生品。

Mistral 5 恰好抓住了这个需求。两款模型都采用混合专家架构：总参数量决定装下模型要多大显存，每次推理只激活一部分参数，决定算得有多快。大号 Flash 总参数约 4,220 亿，每次激活 240 亿，综合跑分和 DeepSeek V4.1 Flash 1214 接近。小号 Nano 总参数约 950 亿，每次激活 70 亿，一张专业显卡 H100 就能装下。两款都支持 100 万词元上下文，大约相当于 1,500 页 A4 文档，而且官方接口的挂牌价看起来很有吸引力。

如果你正打算把线上服务从 DeepSeek 或本地 Qwen 切过来，动手前先看三样东西：它的开源推理代码、发布次日更新的第三方成本实测，以及新旧两个版本的许可协议。翻完之后，你会发现三处和宣传海报不一样的事实。

## 上代旗舰刚发十周，体量压到四成，它靠什么追上来的？

两个月前的 10 月，Mistral 发布了上一代旗舰 Mistral Large 4，拥有 1.05 万亿的总参数，模型巨大，部署昂贵。仅仅十周之后，Mistral 5 Flash 把总参数压到了上代的四成左右，却在综合测试中大幅超过上代。

他们没有拿旧模型删减，而是通过 2026 年 3 月发起的 [Nemotron 开源模型联盟](https://nvidianews.nvidia.com/news/nvidia-launches-nemotron-coalition-of-leading-global-ai-labs-to-advance-open-frontier-models)，和 NVIDIA 一起在对方的平台上从零联合训练了一套全新架构，再由 Mistral 独立负责后续微调。微调时，团队让庞大的老旗舰自己出高难度题、反复试验，再把验证通过的解题过程教给轻量的 Mistral 5，也就是所谓的蒸馏（[VentureBeat 报道](https://venturebeat.com/technology/mistral-5-surprises-with-nano-and-flash-models-that-outperform-its-prior-flagship-at-1-11-to-2-5-the-size-and-nano-runs-on-a-single-gpu)）。

把 100 万词元的长文塞进上下文、还要让模型算得快，工程上有两道坎。文章一长，传统做法每写一个新词都要回头翻前面所有内容，显存很快就会爆；单次推理要动用的计算量太大，等待时间也压不下来。翻看 Hugging Face 上的 [模型配置文件](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/params.json) 和 [官方开源推理仓库](https://github.com/mistral/Mistral5-NemoChonk-Preview)，会发现 Mistral 5 过这两道坎的核心设计，大半沿用了近年来中国开源实验室率先跑通的方案。

先看长文本怎么省显存。Mistral 5 把大约八成网络层换成了线性注意力，不再把前文全部堆在显存里，而是边读边压成一块固定大小的记忆状态。这种以高比例线性注意力为主的做法，之前已经在阿里的 [Qwen4-35B-A3B](https://sebastianraschka.com/blog/2026/good-morning-qwen4.html) 和月之暗面的 Kimi K3.1 Pro 里跑通。剩下约两成网络层用了 DeepSeek-V3.2 提出的动态稀疏注意力，简称 DSA。模型每写一个新词，都会先从前文挑出最多 2,048 个最相关的词元位置再细算，哪怕塞满 100 万上下文也只看约千分之二。这套挑词模块在配置文件里干脆就叫 dsa，官方开源的 [索引器源码](https://github.com/mistral/Mistral5-NemoChonk-Preview/blob/main/vllm/models/mistral/mistral_large5/nvidia/indexer.py) 也直接引入了 DeepSeek-V3.2 和 Kimi K3 的索引后端，还用上了 DeepSeek 的加速库。

再看怎么提速和压体量。Mistral 5 沿用了 DeepSeek-V2 和 V3 定下的混合专家拆法，在混合专家层里放 512 个按需唤醒的小专家，每次只挑 10 个干活，外加 1 个所有词都经过的共享专家。在这套底子上，它还把这些按需唤醒的小专家权重直接打包成 4 比特格式，体积比常见的 16 比特小一大截（[技术作者 Sebastian Raschka 的架构分析](https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html)）。

连从零开始教模型打底子的预训练环节，也能看到中国开源的影子。Mistral 5 预训练主力用的是 Muon 优化器，负责在训练时调节参数。这套算法最初来自开源社区，而率先把它推上超大规模预训练并验证效果的，正是月之暗面。当然，Mistral 5 也刻意跳过了一些更复杂的中国路线。它没像 DeepSeek V4.1 Flash 和 Qwen4 那样外挂查知识的记忆表，也没像智谱的 [GLM-5.4](https://z.ai/blog/glm-5.4) 那样把中间层重复算两遍，而是尽量保持结构简洁。嘴上喊着不再需要中国模型，实际上正是这套中国开源配方，加上与 NVIDIA 联合预训练和老旗舰蒸馏，让大号 Flash 用四成体量反超了上代。

Mistral 5 的架构融合了中国开源已验证配方、4 比特权重打包与 NVIDIA 低比特加速，同时舍弃了外挂记忆表和中间层重复计算

## 挂牌价更便宜，为什么切过去后代码和账单都对不上？

先说 Mistral 5 的亮点。在独立机构 Artificial Analysis 的分项测试里，大号模型 Flash 在物理题、金融文档和法律分析上多项领先 DeepSeek V4.1 Flash 1214（数据见 [Flash 官方模型说明页](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)）。它也更少胡说八道：在不编造事实的比例上，Flash 拿到 54.9%，明显高于 DeepSeek 1214 的 35.8%。社区还用专门查逐字背题的 [ReverseBench](https://www.reddit.com/r/MistralAI/comments/1yok9ep/mistral_5_flash_and_mistral_5_nano_both_scored_0/) 测了 Mistral 5 的大小两款模型，分数越低越好，两款都是 0 分，目前看不出直接背诵公开原题的痕迹。

可真写到代码、算出真实月账单，结果就翻盘了。单看每百万词元的挂牌价，Mistral 5 Flash 输入 0.21 美元、输出 0.60 美元，比 DeepSeek 1214 高峰期的 0.30 和 1.20 美元便宜不少，Nano 更是直接对半砍。DeepSeek 虽然在错峰时段会再打对折，但单看高峰期挂牌价，Flash 确实显得更有吸引力，可实际跑完复杂任务未必省钱。发布次日（12 月 18 日），Artificial Analysis 升级了最新版综合榜 v5.1，三款模型都在允许充分思考的最高推理档下跑多步专业任务。把这份综合分、真实单任务账单和同一机构发布的独立编程榜摆在一起，反差马上就出来了：

| 评测项目（v5.1 各项均为最高推理档） | Mistral 5 Flash | Mistral 5 Nano | DeepSeek V4.1 Flash 1214 |
| --- | --- | --- | --- |
| Artificial Analysis 综合智能指数 v5.1 | 37 | 33 | 38 |
| Artificial Analysis 编程代理榜 v2.1 | 43.1 | 31.1 | 49.0 |
| 平均单任务成本（v5.1） | 0.99 美元 | 0.56 美元 | 0.97 美元 |
| 平均单任务耗时（v5.1） | 12.5 分钟 | 6.9 分钟 | 16.5 分钟 |

注：数据来自 12 月 20 日 Artificial Analysis 实时页面（[Flash](https://artificialanalysis.ai/models/mistral-5-0-flash)、[Nano](https://artificialanalysis.ai/models/mistral-5-0-nano)、[DeepSeek](https://artificialanalysis.ai/models/deepseek-v4-1-flash)）及模型说明页。

综合分上，Flash 拿到 37 分，几乎追平 DeepSeek 1214 的 38 分，但拆开看有两个明显落差。第一个落差是代码能力。Mistral 官方博客主要强调了一个未公开的 200 题内部代码修改测试集，并委托评测机构 Surge AI 做了付费盲测，声称 Flash 优于 DeepSeek 和 Kimi。但在独立机构的编程代理测试中，每款模型配各自对应的编程工具独立干活。结果 Flash 只拿到 43.1 分，比 DeepSeek 1214 的 49.0 分低了近 6 分，比上一代 Large 4 的 41 分也只高了 2 分。小号 Nano 更低，只有 31.1 分，比上一代 Large 4 还低了 10 分。

第二个落差在真实账单。为什么高峰挂牌价更高的 DeepSeek，跑完一个任务反而比 Flash 便宜 2 美分？秘密藏在重复上下文缓存里。很多复杂任务都要跑多轮对话，每轮都会把前面很长的历史记录再发一遍。DeepSeek 高峰时段对命中缓存的旧内容减免 98% 费用，每百万词元只收 0.006 美元；Mistral 只减免 88%，Flash 要收 0.025 美元，缓存单价是 DeepSeek 的四倍多。跑完一整轮长对话任务，多出来的缓存费直接抹平了挂牌价优势，如果走 DeepSeek 错峰时段再打对折，账单差距还会更大。Flash 真正赢在速度，平均 12.5 分钟比 DeepSeek 快了 4 分钟。

同样的单价陷阱也出现在 Mistral 5 家族内部。第三方平台 AIML API 在 Hugging Face 公开了 [50 道 Python 编程题的实测结果](https://huggingface.co/blog/aimlapi/mistral-5-flash-vs-nano)，两款模型全部通过。单价折半的 Nano 总账单省了三成多，但有 8 道题反而是更贵的 Flash 更省钱，其中一道 SQLite 导入题 Flash 直接省了一半。两款模型写出的最终代码长度一样，差别全在思考词元上：模型在吐出最终答案前会先在内部推演，这部分字数同样计费。在这 8 道题上，Nano 的思考词元暴涨到 Flash 的 2.3 到 4.4 倍，把半价优势全花光了。在 Artificial Analysis 实时评测里，Nano 也因为话多，平均完成一个任务耗时 6.9 分钟，比同体量开源模型 5.9 分钟的中位数还慢了 1 分钟。

## 协议收紧加硬件门槛，把谁拦在了自部署门外？

就算接受 Mistral 5 在编程代理上的差距和较高的缓存费用，很多团队依然想把权重下载回自家服务器跑。可 DeepSeek V4.1 Flash 1214 用的是允许免费商用的 MIT 协议，Mistral 5 却在两个月内悄悄收紧了自己的许可协议。

把 10 月 Mistral Large 4 的 [旧许可协议](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/raw/main/LICENSE) 和 12 月 Mistral 5 的 [新许可协议](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/LICENSE.md) 并排对照，一眼就能看出差别。10 月发布 Large 4 时，协议仅限制对外提供模型托管服务的公司，第 3 条明文规定所有内部使用一律免费。哪怕是年营收上千亿美元的银行或车企，把模型装进内网跑生产也不用掏授权费。

到了 12 月的 Mistral 5，新许可协议第 2 条划出两条清晰红线：一是企业集团在任意连续 12 个月里的合并营收超过 10 亿美元，二是打算对外提供模型托管服务。同时，原第 3 条里免费内部使用的豁免大幅收窄，只剩临时性内部测试、评估和跑分。只要跨过这两条红线之一，除这三项临时内部测试外，自己下载权重做任何其他用途都必须先签商业合同。不过直接调用 Mistral 官方接口，仍不受这条营收红线限制。短短两个月，大企业内网免费部署的大门悄然关上了。开放权重不再是给大企业的免费午餐，变成了试用策略：先让你免费体验验证，真要在生产环境使用，再向 Mistral 付费。

营收在 10 亿美元红线以下的中小团队可以合法免费自部署，但算显卡账未必划算。大号 Flash 权重超过 250GB，需要多张数据中心显卡才能跑；哪怕选约 63GB、一张 80GB H100 就能装下的 Nano，自己租卡也不容易回本。科技媒体 [CTOL Digital 算过一笔租卡账](https://www.ctol.digital/news/mistral-5-nano-flash-open-weights-pricing-benchmarks-licence/)：按市价租一张 H100 跑 Nano，不算运维开销，单卡每秒也得持续吐出近 1,900 个输出词元，单价才打得平官方接口。可 Artificial Analysis 实测单次请求每秒只生成约 323 个词元，等于显卡得一直同时扛着近 6 个请求不停跑才不亏。没有持续的高访问量，自己租卡反而更贵。

如果换成桌面级工作站，门槛同样不低。Mistral 官方放出的推理代码，目前只直接支持 NVIDIA 的 Hopper 和 Blackwell 两代数据中心显卡，H100 就属于 Hopper 这一代（[NVIDIA 开发者论坛](https://forums.developer.nvidia.com/t/mistral-5-nano-and-flash-released/392680)）。想在普通电脑或个人工作站上跑，目前主要靠开源社区自己适配的版本。桌面本地模型软件 [LM Studio](https://lmstudio.ai/models/mistralai/mistral-5-nano-preview) 上线经过社区压缩的版本时，标明 Nano 最低仍需要 55GB 内存。技术作者 Sebastian Raschka 在个人 AI 工作站 NVIDIA DGX Spark 上实测发现，Nano 即使用短上下文，峰值内存也超过 55GB，每秒仅能输出大约 22 个词元。同机上他测试了阿里开源的轻量模型 Qwen4-35B-A3B，生成速度可以达到它的约 2.5 倍。

Mistral 5 在真实账单与编码榜上的反差，以及两个月内从内网免费收紧到十亿美元营收门槛的协议变化

## 架构已经全球趋同，团队现在该怎么选？

把代码、账单和协议拼到一起，2026 年底开放权重的格局就很清楚了。从技术角度看，中国与欧美阵营的头部开放权重模型在核心架构上越来越趋同：线性注意力或动态稀疏注意力、按需唤醒的多小专家，以及 Muon 优化器。上一代旗舰推出仅十周，欧美厂商就能发布体量小得多的新品，很大程度上是因为中国实验室把最核心的架构创新开源了，Mistral 与 NVIDIA 再把它们和 4 比特权重打包以及硬件加速拼在一起。

把市场一分为二的，是合规产地、芯片生态和商业规则。纯欧美出身的 Mistral 5 天然绕开了 TRACE Act 这类来源管制，但它没有采用 DeepSeek V4.1 Flash 1214 那样的 MIT 自由商用协议，而是在官方原生推理上绑定了 NVIDIA Hopper 与 Blackwell 数据中心显卡，并对大企业设下营收收费墙。

从实际选型看，可以直接按手头约束去挑。如果业务受欧美数据主权或外企合规审计影响，主要做金融文档、法律审阅和知识分析，看中的是少胡说和单任务更快，不妨先把 Mistral 5 Flash 的官方接口拉进来跑一轮。营收在 10 亿美元红线以下、同时有闲置 H100 需要内网隔离部署的团队，也可以顺手试一下 Nano 的单卡方案。不过这两款模型目前都还在预览期，通过模拟攻击开展的外部红队安全评估，计划到 2027 年 1 月初才公布结果。真要切主流量，建议等报告出来、正式版落地再决定。

如果你的主要场景是复杂多步编程代理，或者工作流特别吃长对话缓存来压账单，DeepSeek V4.1 Flash 1214 的编程上限和缓存成本仍然占优。想在个人 AI 工作站这类大内存本地设备上流畅跑本地助手，Qwen4-35B-A3B 目前的速度和内存体验也明显领先。至于营收跨过 10 亿美元红线的大型企业，把权重下到内网生产之前，务必先让法务把新协议第 2 条看清楚，免费的只有临时测试期，上生产得先谈商业合同。