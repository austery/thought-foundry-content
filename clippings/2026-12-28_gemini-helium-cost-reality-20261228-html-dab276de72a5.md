---
layout: post.njk
source: https://yage.ai/share/gemini-helium-cost-reality-20261228.html
web_feed:
  articleId: cmya9d0l20006qwedgiutaulo
  feedSourceId: webfeed_yage_ai
  guid: https://yage.ai/share/gemini-helium-cost-reality-20261228.html
  sourceUrl: https://yage.ai/share/gemini-helium-cost-reality-20261228.html
speaker: yage.ai
title: 追平 Opus 5.5 只花三分之一价？把项目切到 Gemini Helium 前先看清这几件事
date: '2026-12-28'
summary: Google 发布 Gemini Helium 模型，在第三方评测中以三分之一成本追平 Claude Opus 5.5，但能力高度偏科，在复杂代码修改和深度推理上仍落后。文章指出，直接平替旧模型未必省钱，需警惕调低思考档位导致的幻觉率飙升，以及即将实施的长上下文缓存写入加价政策。建议根据任务类型、上下文长度和抗幻觉需求分流使用不同模型，并在切换前进行实测核算。
area: tech-engineering
category: ai-application
tags:
  - gemini-helium
  - claude-opus
  - gpt-6-2-sol
  - ai-cost-analysis
  - model-evaluation
people: []
companies_orgs:
  - Google
  - OpenAI
  - Anthropic
  - Artificial Analysis
  - DeepMind
  - Zapier
  - VentureBeat
products_models:
  - Gemini Helium
  - Gemini 4 Hydrogen
  - Claude Opus 5.5
  - GPT-6.2 Sol
  - DeepSeek V4.1 Flash 1214
  - Mistral 5 Flash
  - Gemini Neon
  - Antigravity
media_books: []
draft: true
status: evergreen
prompt_versions:
  web_feed_classifier: f077a6a1b8fd
---

2026 年 12 月 18 日，Google 发布了 [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)，在 Gemini 应用里直接顶替上线仅 5 周的平价模型 Gemini 4 Hydrogen。新模型支持 100 万上下文窗口，API 定价不变，每百万 token 输入 1.50 美元、输出 7.50 美元。

更吸引眼球的是榜单成绩：独立评测里它拿到 55 分，追平了旗舰模型 Claude Opus 5.5，跑完单个任务只花对方三分之一的钱，Google 官方还宣称同等智力下能省下四成以上输出量。但翻开第三方实测和定价页规则就会发现，直接把线上配置换成 Helium 未必能省钱。它的 55 分靠偏科拉平，老项目从 Hydrogen 直接平替甚至可能更贵。想通过减少思考步骤来省钱，模型编造事实的比例又会大幅抬头；再加上下个月起 Google 要对自动存下来的长上下文多收一笔费用，真实账单比标价复杂得多。

## 55 分追平 Opus 5.5，到底赢在哪、输在哪？

这里的 55 分来自第三方评测机构 Artificial Analysis 的[综合智能指数 v5.1](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1)，以下简称 AA。它包括知识工作、编程、科学和通用问答四大类共九个测试，每类占四分之一权重。

现在流行的推理模型大都支持调节思考深度，思考得越久分数往往越高，但费用也越高。在将思考深度设为最高档 xhigh 后，[Gemini Helium](https://artificialanalysis.ai/models/gemini-helium) 拿到了 55 分，和最高档 max 的 [Claude Opus 5.5](https://artificialanalysis.ai/models/claude-opus-5-5) 一样。AA 这套评测包含大量复杂编程、终端操作和多步骤工作流，每调一次工具都要把前面的对话历史重发一遍，所以一道任务跑下来累计输入动辄上千万 token，和普通单轮聊天差别很大。完成这样一个综合任务，Helium 平均花费 3.80 美元，耗时 11.6 分钟；Opus 5.5 则需要花费 12.22 美元，等待 28.1 分钟。Helium 的花费确实是 Opus 的三分之一左右。

如果看九个子项，就会发现这个平手相当偏科。Helium 能追平总分主要靠两个强项。一个是按步骤调用多软件的自动化能力：在 AutomationBench-AA 上它拿到 85.2%，比 Opus 5.5 高 20 多个百分点。另一家机构 [Zapier 的企业自动化榜单](https://zapier.com/benchmarks)也印证了这点，那套评测要求每道题连跑五次全过才算通过，Helium 拿到 52%，远高于 Opus 5.5 的 27%。另一个强项是少编造事实：在同时考察知识准确率和防幻觉的 AA-Omniscience 评测里，模型不会时可以拒答，胡编乱造会拉低得分。Opus 5.5 的幻觉率高达 50.3%，Helium 只有 18.1%，这一项的克制直接把总分抬了上来。

但在更复杂的代码修改和深度推理方面，Helium 仍然不及 Opus 5.5。例如，在专门测试修改开源仓库代码的 FrontierCode-AA 2.0 上，Helium 得分仅为 40.2%，比上一代 Hydrogen 的 39.0% 略有提升，但仍低于 Opus 5.5 的 46.9%，相差近 7 个百分点。同样，在前沿物理 FrontierPhysics 和综合难题 HLE-Diamond 上，Helium 也都落后于 Opus 5.5。说白了，Helium 靠按规矩调工具和少说胡话追平了总分，真要碰复杂代码库的修改和调试，它还顶不上旗舰。

就算拿它和自家上一代 Hydrogen 比，换个评测环境领先幅度也会缩水。测终端编程时，模型没法自己敲键盘，必须套上一层外部编程工具来跑命令、读报错。同样跑终端命令测试 Terminal-Bench 4.1，在 AA 统一环境里，Helium 拿到 61.6%，比 Hydrogen 高出 6.5 个百分点。可按 [DeepMind 官方评测方法页](https://deepmind.google/models/evals-methodology/gemini-helium/)的数据，换用 Google 自家的编程工具重跑，并把裁判判定取巧绕过测试的轮次记零分后，Helium 拿 60.0%、Hydrogen 拿 59.7%，两代的差距缩到了 0.3 个百分点。单一榜单只能参考，切到自家工具链上表现可能会变。

Gemini Helium 与 Claude Opus 5.5 同拿 55 分却高度偏科：Helium 靠多应用工作流和事实克制拉平总分，复杂仓库写码仍落后近 7 个百分点

## 标价不高、号称省四成输出，为什么真跑起来未必最省钱？

单看标价，Helium 确实便宜，但真跑起复杂任务来，账单首先要看思考深度怎么计费。[Gemini API 迁移文档](https://aistudio.google.com/docs/whats-new-gemini-helium)提到 Helium 有五个思考深度档位：minimal、low、medium、high（默认）和 xhigh。正式回答前的内部思考过程都按更贵的输出单价每百万 token 7.50 美元收费。

Google 博客里说的省下四成以上输出，其实是一笔跨档对比账。原文拿默认 high 档的 Helium，去比以前必须开满 xhigh 档的 Hydrogen。对照 [AA 的两代全档位实测](https://artificialanalysis.ai/models/comparisons/gemini-helium-vs-gemini-4-hydrogen)，这两组确实都拿到 50 分。Helium high 每任务输出 97k token，比 Hydrogen xhigh 的 169k 少了 42.6%；对应的单任务花费从 3.61 美元降到 2.28 美元，耗时也从 14 分钟缩到 6.4 分钟。

可如果你本来在用 Hydrogen，只把模型名字换成 Helium，不去动思考档位，故事就反过来了。在同样档位下，两代模型的输出量几乎相等，xhigh 都在 166k 到 169k 之间，high 都在 97k 左右。但一趟任务的总花费不仅看输出，还看多轮重发的累计输入，所以输出持平不代表账单持平。按 AA 的综合测算，同开 high 或 xhigh 档时，Helium 的单任务总价反而比 Hydrogen 略贵 5% 左右。

日本开发者 Lima 在 12 月 19 日也做了类似的实验。他写了脚本跑了[周报核错、修代码和排查工具报错](https://note.com/iam_lima/n/nc277a7d2d9c8)三类任务，每组都连跑了三轮。同开 high 档，Helium 最多快 23%，但单次任务花费反而比 Hydrogen 贵了 3% 到 26%。修代码时，Hydrogen 常在一轮里同时调两个工具、三四轮收工；Helium 却倾向一个个轮流调用，多出来两轮对话，把累计输入推到了 Hydrogen 的 1.7 倍。只有把 Helium 主动降到 medium 档，费用才比 Hydrogen high 便宜 23% 到 32%，不过周报核错在三次里有两次漏改或隐去了星期错误。

如果放眼 Google 之外，还有一个更大的反差来自 OpenAI 的中档模型 [GPT-6.2 Sol](https://artificialanalysis.ai/models/gpt-6-2-sol)。下表展示了几个同框对比的模型。

| 模型与档位 | API 标价（入/出） | AA 综合分 | 单任务成本 | 单任务输出 | 输出速度 |
| --- | --- | --- | --- | --- | --- |
| Gemini Helium (xhigh) | $1.50 / $7.50 | 55 | $3.80 | 166k | 239 tok/s |
| Gemini Helium (high) | $1.50 / $7.50 | 50 | $2.28 | 97k | 253 tok/s |
| Gemini 4 Hydrogen (xhigh) | $1.50 / $7.50 | 50 | $3.61 | 169k | 200 tok/s |
| GPT-6.2 Sol (max) | $2.00 / $10.00 | 54 | $1.14 | 45.4k | 63 tok/s |
| Claude Opus 5.5 (max) | $4.00 / $20.00 | 55 | $12.22 | 202k | 120 tok/s |

看表就能明白一半原因：GPT-6.2 Sol 标价比 Helium 高三分之一，每任务输出却只有 45.4k token，不到 Helium 最高档的三分之一。同时按 AA 的统计，多轮调用时 Sol 的累计输入也只有 360 万 token，不到 Helium 1640 万的四分之一。输入和输出两头都省，让 Sol 只花 1.14 美元就拿到了 54 分，比 Helium 最高档便宜三分之二以上，甚至只有 Helium 默认 high 档的一半。

当然，Helium 也有三块 Sol 占不到便宜的地方。第一是超长上下文定价：按 [VentureBeat 的价格对比](https://venturebeat.com/technology/google-launches-new-faster-more-capable-low-end-ai-model-gemini-helium-at-1-50-7-50-and-251-tokens-per-second)，输入超过 27.2 万 token 后，Sol 输入单价翻倍涨到 4 美元、输出涨到 15 美元，而 Helium 在整个 100 万窗口内都不涨价。第二是速度，Helium 出字速度接近 Sol 的四倍，实时交互等待短得多。第三是编造率低很多，Sol 幻觉率高达 55.4%，Helium 最高档只有 18.1%。

至于市面上更便宜的开源快模型，DeepSeek V4.1 Flash 1214 和 [Mistral 5 Flash](https://artificialanalysis.ai/models/mistral-5-0-flash) 在各自最高档里单任务只要不到 1 美元，但综合分只到 37 到 38 分。它们和 55 分档位隔着一整截能力差距，更适合预算极紧的简单任务，没办法和 Helium 或 Sol 直接平替。

Artificial Analysis 综合智能指数与单任务成本分布显示，Helium 靠从 xhigh 降到 high 才相对 Hydrogen 省出 37%，而短上下文区间内输出极省的 GPT-6.2 Sol 以 1.14 美元拿到 54 分

## 低价和提速背后，藏着哪两笔容易漏算的代价？

第一节提到，和 Opus 5.5 相比 Helium 算得上克制编造。但如果和前代 Hydrogen 对比，情况恰恰相反。第一笔容易漏算的代价，就是幻觉率明显上升。在第一节提到的 AA-Omniscience 评测里，Hydrogen 答对 50.5%，遇到不会的题大多老实拒答，幻觉率只有 8.5%。到了 Helium，答对率升到了 55.9%，代价是最高档幻觉率也翻倍升到了 18.1%。

当然，在横向竞品里，这个 18.1% 依然比 Opus 5.5 的 50.3% 和 GPT-6.2 Sol 的 55.4% 好很多。真正要警惕的是调低思考档位，尤其是上一代 Hydrogen 取消过、这次重新加入的 minimal 档。据 [AA 评测分析](https://artificialanalysis.ai/articles/gemini-helium)披露，把 Helium 的思考预算往下调后，幻觉率会急剧上升：low 档升到 30%，minimal 档直接飙到 59%。如果打算用 minimal 档跑知识库问答或客服检索，链路里又没有严格校验兜底，这个档位会把很多幻觉悄悄塞进生产系统。

第二个容易漏算的坑，是下个月起长输入的计费规则要变，消息藏在 [Gemini API 官方定价页](https://ai.google.dev/gemini-api/docs/pricing)的变更预告里。写代码或分析长文档时，每次对话都要重发一大段历史内容。为了帮开发者省钱，Google 默认开了隐式缓存：不需要写额外代码，只要单次输入达到 4096 token，系统就会先把这段内容存进缓存备着。后面几轮如果重复用到相同前缀，读取时只按原价的 5% 计费；目前首次存入缓存只按正常输入价算，没有额外费用。

但 Google 已经公布了[新的缓存计费策略](https://aistudio.google.com/docs/caching#gemini-4-caching-pricing-changes)：从 2027 年 1 月 12 日开始，包括 Helium、Hydrogen 和旗舰模型 Gemini Neon 在内的全部 Gemini 4 系列模型，只要触发隐式缓存写入，首次存入都要按基础输入价的 1.25 倍收费，也就是多收 25%。算下来 Helium 的缓存写入价会从每百万 token 1.50 美元涨到 1.875 美元，作为交换，Google 保证缓存至少保留 5 分钟，并允许手动关闭缓存写入。因为不同模型没法共享缓存，中途换到新模型时，只要对方手里没有可复用的缓存，就得按新价格把上下文重新存一遍。Google 自家编程工具 [Antigravity](https://antigravity.google/docs/models/#orchestrator) 就是让 Neon 做规划、再切给 Helium 干活；自己调 Gemini API 搭这类双模型流水线，切到没有现成缓存的模型就会多交一笔写入费。未来在只聊几轮的长任务里频繁切模型，或者只发一次长文档却忘了关闭缓存，这多出来的 25% 费用很快就会吃掉一部分差价。

## 手头的工作流现在该怎么切、怎么避坑？

如果你的线上服务已经在用 Hydrogen，最保险的做法别按同一思考档位直接替换，趁着能力涨了，顺势把思考档位降一档更划算。原来用 xhigh 档的，换 Helium 的 high 档依旧能拿到 50 分，单任务省下三分之一费用，耗时砍掉一半以上。原来用 high 档还想省钱的，可以先挑一批带自动测试的旧任务跑一遍 Helium medium 档，确认没漏掉关键细节再全面切过去。至于 minimal 和 low 这两档，只留给文本分类、提取固定字段这类有程序自动检查对错的活，别放进开放知识问答。

如果能在不同供应商之间自由选择，按上下文长度、任务类型和抗幻觉要求来分流就好。如果是常规推理，单次输入不超过 27 万 token，不追求出字快，结果又有外部校验兜底，可以先试 GPT-6.2 Sol。它通过精简输入和输出把每单压到了 1.14 美元，只是要留意它 55.4% 的高幻觉率。

反过来，如果你的任务经常超过 27 万 token、需要传整份长文档，或者主打多软件自动化流程和快速响应，Helium 全 100 万窗口不涨价、每秒 239 token 的速度和更低的编造率就很趁手。至于跨文件架构重构和复杂仓库排错，继续留给 Opus 5.5 这类旗舰模型更合适。

动手前再顺手核对两件事。第一，[API 模型页](https://aistudio.google.com/docs/models/gemini-helium)明确写着，Google API 提供了免费档，但免费档的请求数据会用于改进 Google 产品，碰公司仓库或客户资料的脚本一律走付费接口。第二，在 1 月 12 日涨价前检查一下缓存成本：自己调 API 搭双模型频繁切换、或者经常只传一次长文档的服务，记得核对缓存写入开关，免得白交 25% 溢价。

最后留个观察期。Helium 12 月 18 日才刚发布，目前公开的社区实测还集中在小规模 API 脚本和[前端与 3D 对比视频](https://www.youtube.com/watch?v=uh90dlMwsCk)上。它在真实复杂代码库和长周期办公流程里的稳定性，要看未来几周的生产样本。在这之前，拿自己仓库里的十几道带测试的旧题目做实测、算笔真账，比看任何宣传海报都实在。