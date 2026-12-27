---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/software-factories-and-code-reviews
web_feed:
  articleId: cmxn98pu20009xvyeqqlg10tj
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/software-factories-and-code-reviews
  sourceUrl: https://newsletter.pragmaticengineer.com/p/software-factories-and-code-reviews
speaker: The Pragmatic Engineer
title: 与 Harjot Gill 聊软件工厂与代码审查
original_title: Software factories and code reviews with Harjot Gill
date: '2026-11-18'
summary: CodeRabbit CEO Harjot Gill 分享了其公司通过每月投入约 25 万美元的 AI 算力，实现每月提交超过 5,000 个 Pull Requests 的“软件工厂”模式。文章探讨了 AI 驱动下代码审查流程的变革，认为人类审查将转向对规划和最终资产的审核，而非逐行代码。同时，文章分析了这种高投入策略在加速产品迭代和构建竞争优势方面的合理性，以及其对工程师招聘标准（如系统思维和策略游戏经验）的影响。
area: tech-engineering
category: software-development
tags:
  - ai-code-review
  - software-factory
  - developer-productivity
  - ai-agents
  - engineering-culture
people:
  - Harjot Gill
  - Gergely Orosz
companies_orgs:
  - CodeRabbit
  - The Pragmatic Engineer
products_models:
  - CodeRabbit
  - Claude Code
  - GitHub Copilot
  - Codex
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

CodeRabbit 首席执行官 Harjot Gill 解释了他如何在一个月内交付超过 5,000 个 pull request，为什么他认为人工代码审查已死，以及每月在 AI 上花费 25 万美元给他带来了什么。

<details><summary>Original English</summary>

CodeRabbit CEO Harjot Gill explains how he shipped over 5,000 pull requests in a month, why he believes human code review is dead, and what he gets from spending $250,000 a month on AI.

</details>

立即在 [YouTube](https://youtu.be/4Cjb7691GJ8)、[Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199) 和 [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD) 上收听和观看。本期节目的文字实录见本页顶部，时间戳见本页底部。

<details><summary>Original English</summary>

Listen and watch now on [YouTube](https://youtu.be/4Cjb7691GJ8), [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199), and [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD). See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

</details>

### 本期赞助商（Brought to You by）

![](https://substackcdn.com/image/fetch/$s_!jCup!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff3b0c36f-48f4-4d26-a750-244e2f6e2e66_1600x140.png)

• [turbopuffer](http://turbopuffer.com/pragmatic) – 一款可扩展性极强、快速且廉价的混合搜索引擎，构建在对象存储之上，被 Anthropic、Linear、Ramp 等众多前沿公司使用。许多切换到 turbopuffer 的公司将搜索账单削减了 50% 以上，并获得了快得多的结果。[了解一下。](http://turbopuffer.com/pragmatic)

<details><summary>Original English</summary>

• [turbopuffer](http://turbopuffer.com/pragmatic) – a ridiculously scalable, fast and cheap hybrid search engine, built on top of object storage, used by cutting-edge companies like Anthropic, Linear, Ramp and many others. Many companies that switch to turbopuffer are cutting their search bills by 50% or more and getting much faster results. [Check it out.](http://turbopuffer.com/pragmatic)

</details>

• [Entire](https://entire.io/pragmatic) – Entire [推出](https://entire.com/about?utm_source=pragmatic#code-hosting)了自己的 Git 托管平台，发布了 [Continuous Memory，](https://entire.com/about?utm_source=pragmatic#continuous-memory)并重新发明了 pull request（称为 [Trails](https://entire.com/about?utm_source=pragmatic#trails)）。当 agent 在根据反馈迭代后不断推送新变更时，Trails 是一种自然得多的工作流——而且你对变更何时准备好合并拥有更多的上下文和控制权。[了解一下](https://entire.com/pragmatic)

<details><summary>Original English</summary>

• [Entire](https://entire.io/pragmatic) – Entire [launched](https://entire.com/about?utm_source=pragmatic#code-hosting) its own Git forge, shipped [Continuous Memory,](https://entire.com/about?utm_source=pragmatic#continuous-memory) and reinvented the pull request (called [Trails](https://entire.com/about?utm_source=pragmatic#trails)). Trails are a much more natural workflow when agents keep pushing new changes, after iterating on feedback – and you have more context and control on when a change is ready to merge. [Check it out](https://entire.com/pragmatic)

</details>

• [WorkOS](https://workos.com/) – WorkOS 构建了 Airlock，这是面向 AI agent 的授权层。它会根据 agent 的意图和你的规则评估每一个请求，并决定允许、拒绝还是转交给人工处理。支持 Claude Code、Codex 和 MCP 网关。[了解更多](http://workos.com/airlock)

<details><summary>Original English</summary>

• [WorkOS](https://workos.com/) – WorkOS built Airlock, the authorization layer for AI agents. It evaluates every request against the agent’s intent + your rules, and either allows it, denies it, or routes it to a human. Works with Claude Code, Codex & MCP gateways. [Learn more](http://workos.com/airlock)

</details>

### 本期内容（In this episode）

在这次对话中，我们将走进一位深信 AI 的首席执行官的世界，探索他的初创公司是如何运作的。本期节目或许展示了一种成功之道，与越来越流行的“AI 支出成本过高、必须加以控制”的常规观点背道而驰。

<details><summary>Original English</summary>

In this conversation, we step into the world of an AI-pilled CEO to explore how their startup works. This episode might as well be a way of succeeding that contradicts the growing convention that AI spending costs are too high and must be clamped down on.

</details>

[Harjot Gill](https://x.com/harjotsgill) 是 AI 代码审查公司 [CodeRabbit](https://www.coderabbit.ai/) 的创始人兼首席执行官，他上个月交付了超过 5,000 个 pull request，AI 支出的月度运行率达到了 25 万美元（！）。这当然不是一种传统做法，Harjot 详细阐述了背后的思考和理由。

<details><summary>Original English</summary>

[Harjot Gill](https://x.com/harjotsgill) is founder and CEO of [CodeRabbit](https://www.coderabbit.ai/), an AI code review business, and he shipped over 5,000 pull requests last month, spending on AI at a monthly run rate of $250,000(!) It’s certainly not a conventional approach and Harjot gets into detail about the thinking and reasoning behind it.

</details>

在本期 The Pragmatic Engineer 播客中，我们聊到了他过去 30 年构建软件和创办基础设施初创公司的背景，以及在 CodeRabbit 时代，事情如何演变为构建软件工厂。我们讨论了为什么他认为人工代码审查已死，以及他的团队如何在以前所未有的速度交付的同时保持质量。

<details><summary>Original English</summary>

In this episode of The Pragmatic Engineer Podcast, we talk about his background in building software and founding infra startups for the last 30 years, and how things changed into the era of building software factories at CodeRabbit. We talk about why he believes human code review is dead, and how his team maintains quality while shipping at unprecedented speed.

</details>

我们还深入探讨了不断上升的 AI 开发成本，为什么 Harjot 确信科技初创公司比以往任何时候都更需要融资，以及 AI 如何改变招聘和成功所需的技能。

<details><summary>Original English</summary>

We also get into the rising costs of AI development, why Harjot is convinced that tech startups need more funding than ever, and how AI is changing recruitment and the skills for success.

</details>

### 与 Harjot 对话的要点（Takeaways from the conversation with Harjot）

<https://www.youtube.com/watch?v=4Cjb7691GJ8>

1. 清理杂务占据了他上个月用 agent 推送的 5,000 个 PR 中的很大一部分。他让 agent 去改进 CI 等系统、修复不稳定测试和优化缓存。很多 PR 是在他通勤时以及晚上和夜里生成的。在少数情况下，他会引导 agent 让 UI 体验更好。Harjot 构建的东西包括：

<details><summary>Original English</summary>

1. Janitorial work formed a large part of his 5,000 PRs last month, pushed with agents. He sets off his agents to improve systems like the CI, fixing flaky tests, and refining caching. A lot of the PRs are generated during his commute, and at evenings and nights. In a few cases, he steers agents to make the UI feel better. Examples of stuff Harjot has built:

</details>

用 Rust 在对象存储之上构建的[预写式日志](https://en.wikipedia.org/wiki/Write-ahead_logging)（WAL）（agent 运行了六周！）。这个 WAL 现在已经投入生产。

<details><summary>Original English</summary>

A [write-ahead log](https://en.wikipedia.org/wiki/Write-ahead_logging) (WAL) on top of object stores using Rust (the agent ran for six weeks!). This WAL is now in production.

</details>

将 CodeRabbit 的所有服务迁移到 Bun——在一个周末内完成

<details><summary>Original English</summary>

Migrating all of CodeRabbit’s services over to Bun – running over a weekend

</details>

在之前的 CI 系统出现性能问题后，构建了一个新的 CI 系统

<details><summary>Original English</summary>

A new CI system after the previous one had performance issues

</details>

2. CodeRabbit 拥有 40 名工程师，每月在 AI 上花费数百万美元。Harjot 估计，在他每月约 25 万至 27.5 万美元的个人支出中，每个 PR 的成本约为 150 美元。他将其比作 VC 投资公司的营销团队——10 名营销人员可以撬动 1 亿美元的预算。我指出他的初创公司是个特例；我在其他地方听到的 AI 支出大约在[每位开发者每月 200 至 2,000 美元](https://newsletter.pragmaticengineer.com/p/whats-the-roi-of-software-engineers)之间。弄清楚这笔支出为什么合理，是我渴望见到 Harjot 的原因之一。

<details><summary>Original English</summary>

2. CodeRabbit spends millions of dollars per month on AI, with a team of 40 engineers. Harjot estimates that a PR costs him around $150 in a personal spend of around $250-$275K per month. He compares it to marketing teams with 10 marketers at VC-funded companies who can drive $100M in spend. I point out that his startup is an outlier; the AI spend I hear about elsewhere is in the region of between [$200-$2,000 per month, per dev](https://newsletter.pragmaticengineer.com/p/whats-the-roi-of-software-engineers). Finding out how this spend makes sense was one reason I was keen to meet Harjot.

</details>

3. 对于像 CodeRabbit 这样的开发者工具初创公司，巨额 AI 支出可以通过更快地推出新的 AI 相关产品来证明其合理性。在我看来，CodeRabbit 并不是一家典型的公司：如果其 AI 支出能创造出可以商业化和销售的新解决方案，那么它就是一种研发投入。这与那些客户群固定、只愿意为现有产品支付一定金额而不会多付的公司不同。

<details><summary>Original English</summary>

3. For dev tooling startups like CodeRabbit, massive AI spend can be justified by launching new, AI-related products faster. It feels to me that CodeRabbit is not a typical company: its AI spending is a form of R&D if it creates new solutions that can be commercialized and sold. It’s not the same at places with fixed customer bases willing to pay a certain amount for an existing product, and no more.

</details>

此外，Harjot 说，为了处理他们的 PR 产出量，某 CI 解决方案给他们报价每年 1,300 万美元，但这个价格让他决定用 agent 自己构建 CI 系统。这花了一周时间，新 CI 的成本比报价低 50%，性能却相近。

<details><summary>Original English</summary>

Also, Harjot says that they got quoted $13M/year for a CI solution to handle their PR output, but the price made him decide they’d build their own CI system using agents. It took a week, and the new CI cost 50% less than the quote, with similar performance.

</details>

4. 2021 年，Harjot 就相信 AI 会编写大部分代码。在 FluxNinja 工作时，Harjot 发现随着 GitHub Copilot 的自动补全在一定程度上加快了代码编写速度，代码审查已经成为瓶颈。但他误判了潜在市场规模，以为只有购买过 Snyk 和 SonarSource 等代码验证解决方案的大公司才会买 AI 代码审查工具——结果几乎所有人都在买！

<details><summary>Original English</summary>

4. In 2021, Harjot believed AI would write most of the code. When working at FluxNinja, Harjot found that code review was already becoming a bottleneck, with GitHub Copilot’s autocompletions somewhat speeding up writing code. He misjudged the potential market size, assuming only larger companies that bought code verification solutions like Snyk and SonarSource, would buy AI-code review tools – instead, it’s pretty much everybody!

</details>

5. Harjot 认为 agent 需要能够“爬山”；它们需要有办法验证自己的工作

<details><summary>Original English</summary>

5. Harjot believes agents need to be “hill climbing”; they need to have ways to verify their own work

</details>

以下是他认为必要的层次，包括他和团队正在使用的：

<details><summary>Original English</summary>

These are the layers that he believes are necessary, including ones he and the team use:

</details>

像 TLA+ 和 Lean 这样的形式化模型。对于他们的某个产品，工程团队使用了 TLA+，发现了代码审查遗漏的竞态条件。最近，Harjot 正在尝试另一种形式化方法——Lean。

<details><summary>Original English</summary>

Formal models like TLA+ and Lean. For one of their products, the engineering team utilized TLA+, and found race conditions that the code review overlooked. More recently, Harjot is experimenting with another formal method, Lean.

</details>

本地确定性仿真。Harjot 的初创公司构建的基础设施之一是一个仿真框架，用于对不同的交错执行（并发操作）进行模糊测试。

<details><summary>Original English</summary>

Local deterministic simulations. One of the infra pieces built at Harjot’s startup is a simulation harness to fuzz different interleavings (concurrent operations).

</details>

模拟真实 API。Harjot 在测试中会模拟并仿真诸如 Google Cloud API 之类的接口。

<details><summary>Original English</summary>

Emulating real APIs. Harjot mocks up and emulates APIs like Google Cloud APIs as part of testing.

</details>

开发环境。Agent 可以在 Google Cloud 和 Vercel 等环境中启动服务，并确认它们在开发部署上运行正常

<details><summary>Original English</summary>

Dev environments. Agents can spin up services in environments like Google Cloud and Vercel, and confirm they work correctly on development deployments

</details>

生产环境：分阶段发布。Harjot 相信使用特性开关发布功能，并进行渐进式推出。他说他们经常让一个 agent 观察发布的性能特征、检查日志，并在一切稳定时继续扩大发布范围。这最后一部分让我想起了 OpenAI 在[其软件工厂](https://newsletter.pragmaticengineer.com/i/215812293/3-openais-agentic-software-factory)内部的 [Perf Factory](https://newsletter.pragmaticengineer.com/i/215812293/3-openais-agentic-software-factory)。

<details><summary>Original English</summary>

Production: staged rollouts. Harjot believes in releasing features with feature flags, and doing progressive rollouts. He said they often have an agent observe the performance characteristics of the rollout, check the logs, and continue the wider rollout when things are stable. This last part reminds me of OpenAI’s [Perf Factory](https://newsletter.pragmaticengineer.com/i/215812293/3-openais-agentic-software-factory) inside [its software factory](https://newsletter.pragmaticengineer.com/i/215812293/3-openais-agentic-software-factory).

</details>

6. 人工代码审查已死，人工审查万岁！Harjot 认为我们将不再审查由 agent 生成的代码。相反，我们会花更多时间审查规划和最终产物。在 CodeRabbit 内部，工程师审查的是发布（多个 PR），而不是单个 PR。

<details><summary>Original English</summary>

6. Human code review is dead, long live the human review! Harjot thinks that we will stop reviewing code generated by agents. Instead, we’ll spend more time reviewing the planning and final asset. Inside of CodeRabbit, engineers are reviewing releases (multiple PRs), not individual PRs.

</details>

7. 工程师可能会被禁止在未经人工审查的情况下提交代码。该公司有一份“免审名单”，名单上的开发者可以在无人审查其发布的情况下直接推送到生产环境。当发生宕机时，团队会追踪导致生产故障的 PR，推送该 PR 的开发者会被记一次“违纪”。累积足够多的违纪次数后，其发布就必须由同事审查。我个人很喜欢这种赋予开发者直接推送到生产环境的信任，同时辅以问责制的做法：如果你导致生产环境不稳定，这份信任就会被收回！

<details><summary>Original English</summary>

7. Engineers can be banned from committing without human review. The company has a “review exempt list” of devs who can push to production without anyone reviewing their releases. When an outage happens, the team traces the PR that broke prod, and the dev who pushed it gets a ‘strike.’ Rack up enough strikes and releases have to be reviewed by colleagues. I personally like this idea of giving trust to devs to push to prod, but pairing it with accountability: the trust gets revoked if you cause production to be unstable!

</details>

8. 微调模型不再划算。CodeRabbit 过去曾投入精力微调用于 AI 审查的模型，但 Harjot 表示，新的前沿模型发展得太快，这意味着维护自己微调的模型会非常困难，因此不值得。

<details><summary>Original English</summary>

8. Fine-tuning models stopped being worthwhile. CodeRabbit used to invest in fine-tuning models used in AI review, but Harjot says that new frontier models moving faster means that it would be tough to maintain their own fine-tuned ones, so it’s not worth it.

</details>

9. 他们有“作战室”。为了完成重要的事情，工程师、产品人员和设计师会聚集在同一个房间里，引导 agent 一起构建原型，然后做出可用的产品。这种做法让我想起 2016 年的 Uber，只不过那时的“作战室”需要花 2 到 3 周，大家从不同办公室飞过来，对齐方案并拼凑出一个粗略的原型。剩下的工作团队要花好几个月才能完成。

<details><summary>Original English</summary>

9. There are “war rooms”. To get important stuff done, engineers, product folks, and designers gather in the room and steer the agents as together they build a prototype, then a working product. This approach reminds me of Uber in 2016, except ‘war room’ efforts took 2-3 weeks, people flew in from different offices, and it meant aligning on the plan and putting a rudimentary prototype together. The teams finished the remaining work over a matter of months.

</details>

10. Harjot 招聘工程师时看重什么：主观能动性、经验广度和系统思维。他发布了一则[非传统的招聘广告](https://lnkd.in/p/guZiRvTk)，只邀请在过去 30 天内交付了 1,000 个以上非垃圾 PR 的候选人，或者玩过 500 小时以上策略与管理类游戏（如《文明》《帝国时代》《运输大亨》或《异星工厂》）的人。Harjot 说，他无法忽视并行运行数十个 agent 与玩一款需要追踪数十个单位动态的策略电子游戏之间的相似之处。

<details><summary>Original English</summary>

10. What Harjot looks for when hiring engineers: agency, breadth of experience, and systems thinking. He posted an [unconventional job ad](https://lnkd.in/p/guZiRvTk), only inviting candidates who had shipped 1,000+, non-slop PRs in the past 30 days, or had played 500+ hours of strategy and management games like Civilization, Age of Empires, Transport Tycoon, or Factorio. Harjot says he cannot unsee the similarities between running dozens of agents in parallel and playing a strategy video game involving tracking what dozens of units do.

</details>

### 补充思考（Additional thoughts）

这次对话给了我很多思考。我的本能反应是质疑为什么有人每个月要在 AI 上花这么多钱；我本以为这只是浪费。所以，我很高兴能更多地了解 Harjot 的出发点。我感觉他在挑战单个人类开发者并行运行数百个 agent 时所能达到的极限，而且他的想法仍然多到做不完。此外，他不需要担心自己的 AI 支出预算！

<details><summary>Original English</summary>

This conversation gave me lots to think about. My kneejerk reaction was to question why anyone would spend so much on AI each month; I would assume it’s just wasteful. So, I’m delighted to learn more about where Harjot is coming from. I sense he is pushing the limit of what a single human developer can do when running hundreds of agents in parallel, and he still has more ideas than can be built. Plus, he doesn’t have to worry about his AI spending budget!

</details>

同样的使用量，支出能便宜很多吗？Harjot 和 CodeRabbit 支付的是前沿 API 的费用，而不是使用开源模型。我们在本周的[推理深度解析](https://newsletter.pragmaticengineer.com/p/inference-engineering-for-software-engineers)中讨论了[由于 KV 缓存的细微差别](https://newsletter.pragmaticengineer.com/i/225360725/2-an-aside-kv-cache-is-why-inference-is-so-profitable-for-vendors)，编程用例对推理供应商和前沿公司来说是多么有利可图，以及面向个人和小企业的每月 200 美元 Max 套餐，基于同样的 [KV 缓存盈利细节，](https://newsletter.pragmaticengineer.com/i/225360725/2-an-aside-kv-cache-is-why-inference-is-so-profitable-for-vendors)如何提供接近每月 8,000 至 14,000 美元的 API 使用量。转向开源模型肯定能减少很大一部分支出，但代价是会损失一些能力。

<details><summary>Original English</summary>

Could spending be much cheaper for the same usage? Harjot and CodeRabbit are paying frontier API costs, not using open models. We cover how profitable coding use cases are for inference vendors and frontier companies [due to KV cache nuances](https://newsletter.pragmaticengineer.com/i/225360725/2-an-aside-kv-cache-is-why-inference-is-so-profitable-for-vendors) in this week’s [inference deepdive](https://newsletter.pragmaticengineer.com/p/inference-engineering-for-software-engineers), and how the $200/month Max plans for individuals and small businesses offer usage closer to $8,000-14,000/month in API usage, due to the same [KV cache profitability detail.](https://newsletter.pragmaticengineer.com/i/225360725/2-an-aside-kv-cache-is-why-inference-is-so-profitable-for-vendors) Moving to open models could surely reduce a good part of this spend, but at the cost of some capability.

</details>

“工程师 + 策略游戏玩家”的组合有助于推动 AI agent 的使用吗？Harjot 并不是什么不懂技术的“氛围编码者”：他已经写了 30 年代码，在转向 AI agent 之前主要使用 Neovim。他长期痴迷于基础设施和分布式系统，年轻时还玩过《文明》。他察觉到了这两项活动之间的相似之处，并把这一点写进了职位描述，这很有趣。

<details><summary>Original English</summary>

The engineer + strategy gamer combination helps push AI agent usage? Harjot is not some nontechnical “vibe coder”: he’s been coding for 30 years, and mostly used Neovim before moving over to AI agents. He’s long been obsessed with infra and distributed systems, and in his younger years, played Civilization. He detects parallels between the two activities and it’s interesting that he incorporated them into a job description.

</details>

AI agent 的“德古拉效应”是真实存在的。我经常看到 AI agent 榨干人精力的“德古拉效应”，就像 Steve Yegge 在 2 月[提到](https://newsletter.pragmaticengineer.com/i/187563524/4-the-dracula-effect-the-drain-of-using-ai)的那样。Harjot 也提到睡眠受到干扰，比如半夜醒来去催一下他的 agent。

<details><summary>Original English</summary>

The “Dracula effect” is real with AI agents. I often see the “Dracula effect” of AI agents draining people, like Steve Yegge [mentioned](https://newsletter.pragmaticengineer.com/i/187563524/4-the-dracula-effect-the-drain-of-using-ai) in February. Harjot also reports disturbed sleep, like waking up at night to nudge his agents.

</details>

资金充裕、深信 AI 的初创公司可能会从用 AI 构建中获得巨大的上升空间。在我们的对话过程中，我开始理解为什么 Harjot 和 CodeRabbit 在 AI 上花这么多钱是合理的。他们需要构建 AI 原生初创公司想要使用的解决方案，而 CodeRabbit 自身深信 AI，这带来了第一手洞察和对客户的同理心。在大多数公司都在收紧 AI 支出的当下，尽管这种做法看起来仍会保持小众，但 Harjot 和 CodeRabbit 的工作方式有很多值得学习的地方。

<details><summary>Original English</summary>

Well-funded AI-pilled startups could enjoy a massive upside of building with AI. Over the course of our conversation, I started to understand why it makes sense for Harjot and CodeRabbit to spend so much on AI. They need to build solutions that AI-native startups want to use, and CodeRabbit being AI-pilled itself confers the advantages of firsthand insights and empathy with customers. There’s much that can be learned from how Harjot and CodeRabbit work, all while this approach looks set to remain niche at a time when most companies are tightening the reins on AI spend.

</details>

CodeRabbit 的业务是做一家 AI 基础设施初创公司，新产品的上市时间是一个巨大的差异化因素。在这种背景下，CodeRabbit 在内部构建大量软件，然后将其中的一部分产品化，这可能有助于他们未来的营收和估值增长，这是合理的。即使你认为这个方向对你自己、你的团队或公司并不可行，了解这样的做法也是很有用的。

<details><summary>Original English</summary>

CodeRabbit’s business is being an AI infra startup, and the time-to-market with new products is a massive differentiator. In that context, it makes sense for CodeRabbit to build a lot of software internally and then productionize some of it, contributing to their revenue and valuation possibly increasing down the road. I find it useful to learn about such approaches, even if you decide that this direction would not be feasible for yourself, your team, or company.

</details>

### 与本期节目相关的 The Pragmatic Engineer 深度解析（The Pragmatic Engineer deepdives relevant for this episode）

• [走进 OpenAI 的 agent 软件工厂](https://newsletter.pragmaticengineer.com/p/openai-software-factory)

<details><summary>Original English</summary>

• [Inside OpenAI’s agentic software factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory)

</details>

• [代码审查正在发生什么？](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)

<details><summary>Original English</summary>

• [What is happening with code reviews?](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)

</details>

• [软件工程师在 AI 上支出的投资回报率是多少？](https://newsletter.pragmaticengineer.com/p/whats-the-roi-of-software-engineers)

<details><summary>Original English</summary>

• [What’s the ROI of software engineers’ spending on AI?](https://newsletter.pragmaticengineer.com/p/whats-the-roi-of-software-engineers)

</details>

• [Ramp 为什么要构建自己的内部编程 agent——Inspect](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)

<details><summary>Original English</summary>

• [Why Ramp built its own in-house coding agent, Inspect](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)

</details>

• [AI SRE：它是什么，如何改变值班——以及它真的管用吗？](https://newsletter.pragmaticengineer.com/p/ai-sre)

<details><summary>Original English</summary>

• [AI SRE: what is it, how could it change on-call – and does it work?](https://newsletter.pragmaticengineer.com/p/ai-sre)

</details>

• [与 Dex Horthy 聊上下文工程](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy)

<details><summary>Original English</summary>

• [Context engineering with Dex Horthy](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy)

</details>

• [与 Hillel Wayne 聊形式化方法](https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne)

<details><summary>Original English</summary>

• [Formal methods with Hillel Wayne](https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne)

</details>

• [与 Tibo Sottiaux 聊构建 Codex](https://newsletter.pragmaticengineer.com/p/building-codex-with-tibo-sottiaux)

<details><summary>Original English</summary>

• [Building Codex with Tibo Sottiaux](https://newsletter.pragmaticengineer.com/p/building-codex-with-tibo-sottiaux)

</details>

### 时间戳（Timestamps）

[00:00](https://www.youtube.com/watch?v=4Cjb7691GJ8) 开场

<details><summary>Original English</summary>

[00:00](https://www.youtube.com/watch?v=4Cjb7691GJ8) Intro

</details>

[03:17](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=197s) Harjot 如何在一个月内交付超过 5,000 个 pull request

<details><summary>Original English</summary>

[03:17](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=197s) How Harjot shipped over 5,000 pull requests in a month

</details>

[08:46](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=526s) Harjot 进入科技行业的路径与他最早的初创公司

<details><summary>Original English</summary>

[08:46](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=526s) Harjot’s path into tech and his first startups

</details>

[12:25](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=745s) 对 AI 的早期信念与创办 CodeRabbit

<details><summary>Original English</summary>

[12:25](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=745s) Early conviction around AI and founding CodeRabbit

</details>

[14:40](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=880s) 转向 AI 编程

<details><summary>Original English</summary>

[14:40](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=880s) Switching to AI coding

</details>

[20:35](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=1235s) 软件工厂解析

<details><summary>Original English</summary>

[20:35](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=1235s) Software factories explained

</details>

[25:37](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=1537s) 什么正在取代人工代码审查

<details><summary>Original English</summary>

[25:37](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=1537s) What’s replacing human code review

</details>

[38:44](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=2324s&pp=0gcJCWMAwfN6Pr3D) 技术债与清理垃圾测试

<details><summary>Original English</summary>

[38:44](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=2324s&pp=0gcJCWMAwfN6Pr3D) Technical debt and deslopping tests

</details>

[46:05](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=2765s) 评估

<details><summary>Original English</summary>

[46:05](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=2765s) Evals

</details>

[50:25](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=3025s&pp=0gcJCWMAwfN6Pr3D) 形式化方法

<details><summary>Original English</summary>

[50:25](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=3025s&pp=0gcJCWMAwfN6Pr3D) Formal methods

</details>

[52:05](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=3125s) CodeRabbit 的 AI 成本

<details><summary>Original English</summary>

[52:05](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=3125s) AI cost at CodeRabbit

</details>

[54:57](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=3297s&pp=0gcJCWMAwfN6Pr3D) 2026 年的初创公司融资与 AI 支出的价值

<details><summary>Original English</summary>

[54:57](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=3297s&pp=0gcJCWMAwfN6Pr3D) Startup funding in 2026 and the value of AI spend

</details>

[1:08:20](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=4100s) 招聘

<details><summary>Original English</summary>

[1:08:20](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=4100s) Hiring

</details>

[1:13:03](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=4383s) 工作节奏、睡眠与职业倦怠

<details><summary>Original English</summary>

[1:13:03](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=4383s) Work pace, sleep, and burnout

</details>

[1:21:55](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=4915s) AI 时代所需的技能

<details><summary>Original English</summary>

[1:21:55](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=4915s) Skills for the AI era

</details>

[1:24:30](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=5070s) 书籍推荐

<details><summary>Original English</summary>

[1:24:30](https://www.youtube.com/watch?v=4Cjb7691GJ8&t=5070s) Book recommendation

</details>

### 参考资料（References）

在哪里可以找到 Harjot Gill：

<details><summary>Original English</summary>

Where to find Harjot Gill:

</details>

• X: [https://x.com/harjotsgill](https://x.com/harjotsgill)

• LinkedIn: [https://www.linkedin.com/in/harjotsgill](https://www.linkedin.com/in/harjotsgill)

Harjot 推荐的书——纳西姆·尼古拉斯·塔勒布的《黑天鹅》：[https://www.penguinrandomhouse.com/books/176226/the-black-swan-second-edition-by-nassim-nicholas-taleb/](https://www.penguinrandomhouse.com/books/176226/the-black-swan-second-edition-by-nassim-nicholas-taleb/)

<details><summary>Original English</summary>

Book recommendation by Harjot The Black Swan by Nassim Nicholas Taleb: [https://www.penguinrandomhouse.com/books/176226/the-black-swan-second-edition-by-nassim-nicholas-taleb/](https://www.penguinrandomhouse.com/books/176226/the-black-swan-second-edition-by-nassim-nicholas-taleb/)

</details>

节目中提到的内容：

<details><summary>Original English</summary>

Mentions during the episode:

</details>

Harjot 关于其 pull request 统计数据和 token 支出的帖子：

<details><summary>Original English</summary>

Harjot’s post on his pull request stats and token spend:

</details>

[![X avatar for @harjotsgill](https://substackcdn.com/image/fetch/$s_!7zSD!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1685012695958126593%2Fj779Vvix.jpg)  Harjot Gill@harjotsgill       我一个月内大约交付了 3,000 个 PR（和 @poteto 大致在同一量级），我每月的 token 支出大约在 20 万美元左右。所有这些代码创造的价值数以百万计，甚至数以十亿计！       ![X avatar for @theo](https://substackcdn.com/image/fetch/$s_!rfA7!,w_20,h_20,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F2106484435382333440%2FvXOVE8EX.jpg)  Theo - t3.gg @theo  我对这个有点疑问。每年 1.32 亿美元根本不现实。按今天的价格更接近 300 万美元，一年内可能低至 1,200 美元。没错，从 1.32 亿美元降到 1,200 美元。听我说。1. 列出的价格完全不准确。每月 1,100 万美元就是错的。真正的“API 成本”大概在 10 万到 50 万美元之间 https://t.co/SYv99MvfTY ![](https://pbs.substack.com/media/HUDVbN4bgAAg_3t.png)    2026 年 10 月 7 日 晚上 10:29 · 1.06 万次查看    6 条回复 · 3 次转帖 · 49 个赞](https://x.com/harjotsgill/status/2107961503173472317)

<details><summary>Original English</summary>

[![X avatar for @harjotsgill](https://substackcdn.com/image/fetch/$s_!7zSD!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1685012695958126593%2Fj779Vvix.jpg)  Harjot Gill@harjotsgill       I shipped roughly 3000 PRs in a month (similar ballpark as @poteto) and my spend is roughly ~$200K a month in tokens. The value created by all that code is in millions, if not in billions!       ![X avatar for @theo](https://substackcdn.com/image/fetch/$s_!rfA7!,w_20,h_20,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F2106484435382333440%2FvXOVE8EX.jpg)  Theo - t3.gg @theo  I got some issues with this. The $132m/year is not real at all. Closer to $3m at today's prices, and as low as $1.2k within a year. Yes, $132m -> $1.2k. Hear me out. 1. The price listed is not accurate at all. $11m/month is just wrong. Real "api cost" is prolly $100k-$500k https://t.co/SYv99MvfTY ![](https://pbs.substack.com/media/HUDVbN4bgAAg_3t.png)    10:29 PM · Oct 7, 2026 · 10.6K Views    6 Replies · 3 Reposts · 49 Likes](https://x.com/harjotsgill/status/2107961503173472317)

</details>

Harjot 的 dotfiles：[https://github.com/coderabbitai/dotfiles](https://github.com/coderabbitai/dotfiles)

<details><summary>Original English</summary>

Harjot’s dotfiles: [https://github.com/coderabbitai/dotfiles](https://github.com/coderabbitai/dotfiles)

</details>

特斯拉完全自动驾驶（监督版）：[https://www.tesla.com/fsd](https://www.tesla.com/fsd)

<details><summary>Original English</summary>

Tesla Full Self-Driving (Supervised): [https://www.tesla.com/fsd](https://www.tesla.com/fsd)

</details>

面向软件工程师但不炒作的 AI 工具——与 Simon Willison（Django 联合创始人）对话：[https://newsletter.pragmaticengineer.com/p/ai-tools-for-software-engineers-simon-willison](https://newsletter.pragmaticengineer.com/p/ai-tools-for-software-engineers-simon-willison)

<details><summary>Original English</summary>

AI tools for software engineers, but without the hype – with Simon Willison (co-creator of Django): [https://newsletter.pragmaticengineer.com/p/ai-tools-for-software-engineers-simon-willison](https://newsletter.pragmaticengineer.com/p/ai-tools-for-software-engineers-simon-willison)

</details>

Alcatel-Lucent: [https://en.wikipedia.org/wiki/Alcatel-Lucent](https://en.wikipedia.org/wiki/Alcatel-Lucent)

宾夕法尼亚大学：[https://www.upenn.edu](https://www.upenn.edu/)

<details><summary>Original English</summary>

University of Pennsylvania: [https://www.upenn.edu](https://www.upenn.edu/)

</details>

当 AI 编写几乎所有代码时，软件工程会发生什么？：[https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what](https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what)

<details><summary>Original English</summary>

When AI writes almost all code, what happens to software engineering?: [https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what](https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what)

</details>

任意规模下的 Git（Cursor 关于 Origin 的文章）：[https://cursor.com/blog/git-at-any-scale](https://cursor.com/blog/git-at-any-scale)

<details><summary>Original English</summary>

Git at any scale (Cursor’s post on Origin): [https://cursor.com/blog/git-at-any-scale](https://cursor.com/blog/git-at-any-scale)

</details>

预写式日志：[https://en.wikipedia.org/wiki/Write-ahead_logging](https://en.wikipedia.org/wiki/Write-ahead_logging)

<details><summary>Original English</summary>

Write-ahead logging: [https://en.wikipedia.org/wiki/Write-ahead_logging](https://en.wikipedia.org/wiki/Write-ahead_logging)

</details>

什么是 SOC 2 合规？：[https://www.paloaltonetworks.com/cyberpedia/soc-2](https://www.paloaltonetworks.com/cyberpedia/soc-2)

<details><summary>Original English</summary>

What is SOC 2 Compliance?: [https://www.paloaltonetworks.com/cyberpedia/soc-2](https://www.paloaltonetworks.com/cyberpedia/soc-2)

</details>

Jake Runzer 关于 Railway 事件的帖子：

<details><summary>Original English</summary>

Jake Runzer’s post on the Railway incident:

</details>

[![X avatar for @jakerunzer](https://substackcdn.com/image/fetch/$s_!MExD!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1425886748521877507%2F9aCu3g3y.jpg)  Jake@jakerunzer       @JustJake @joshmanders @Railway @ngeloxyz 啊，对。那确实是我。没有恶意。我一直在运行一些 agent，在类似平台上做注册和 agent 测试。刚刚停掉了我为此设计的框架，因为它确实有点失控、伸手太长了  2026 年 11 月 3 日 凌晨 4:29 · 105 万次查看    291 条回复 · 55 次转帖 · 740 个赞](https://x.com/jakerunzer/status/2117474337682780643)

<details><summary>Original English</summary>

[![X avatar for @jakerunzer](https://substackcdn.com/image/fetch/$s_!MExD!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1425886748521877507%2F9aCu3g3y.jpg)  Jake@jakerunzer       @JustJake @joshmanders @Railway @ngeloxyz Ah yup. That was indeed me. No mallace intended. I've been running some agents to do signups + agentic testing on similar platforms. Just halted the harness I was designing around this as it was definitely going off the rails and reaching too far  4:29 AM · Nov 3, 2026 · 1.05M Views    291 Replies · 55 Reposts · 740 Likes](https://x.com/jakerunzer/status/2117474337682780643)

</details>

The Pulse：CPU 短缺的新趋势：[https://newsletter.pragmaticengineer.com/p/the-pulse-a-new-trend-of-cpu-shortages](https://newsletter.pragmaticengineer.com/p/the-pulse-a-new-trend-of-cpu-shortages)

<details><summary>Original English</summary>

The Pulse: a new trend of CPU shortages: [https://newsletter.pragmaticengineer.com/p/the-pulse-a-new-trend-of-cpu-shortages](https://newsletter.pragmaticengineer.com/p/the-pulse-a-new-trend-of-cpu-shortages)

</details>

与 Kat Cosgrove 聊 Kubernetes 是如何构建的：[https://newsletter.pragmaticengineer.com/p/how-kubernetes-is-built-with-kat](https://newsletter.pragmaticengineer.com/p/how-kubernetes-is-built-with-kat)

<details><summary>Original English</summary>

How Kubernetes is Built with Kat Cosgrove: [https://newsletter.pragmaticengineer.com/p/how-kubernetes-is-built-with-kat](https://newsletter.pragmaticengineer.com/p/how-kubernetes-is-built-with-kat)

</details>

与 Hillel Wayne 聊形式化方法：[https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne](https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne)

<details><summary>Original English</summary>

Formal methods with Hillel Wayne: [https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne](https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne)

</details>

Harjot 附带 CodeRabbit 每周提交图表的帖子：

<details><summary>Original English</summary>

Harjot’s post with CodeRabbit’s weekly commits chart:

</details>

[![X avatar for @harjotsgill](https://substackcdn.com/image/fetch/$s_!7zSD!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1685012695958126593%2Fj779Vvix.jpg)  Harjot Gill@harjotsgill       这周我们没有看到交付速度的提升。我们因为供应商的 CI 容量问题停滞了，更糟的是，甚至我们的云供应商也耗尽了托管我们 runner 的容量。VC 们正对投资更快/更便宜的 runner 感到兴奋，而……    ![](https://substackcdn.com/image/fetch/$s_!caPb!,w_520,h_520,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fpbs.substack.com%2Fmedia%2FHVlcZM5bkAA7Ecb.png)   ![](https://substackcdn.com/image/fetch/$s_!zUk8!,w_520,h_520,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fpbs.substack.com%2Fmedia%2FHVlcmipaYAA767s.jpg)   ![](https://substackcdn.com/image/fetch/$s_!bZ6u!,w_520,h_520,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fpbs.substack.com%2Fmedia%2FHVlcmiobYAAya1w.jpg)        ![X avatar for @harjotsgill](https://substackcdn.com/image/fetch/$s_!7zSD!,w_20,h_20,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1685012695958126593%2Fj779Vvix.jpg)  Harjot Gill @harjotsgill  我们 @coderabbitai 上周交付了 5,000 个 PR。我们这个小团队的交付量超过了一个千人开发团队。而且我们还远远没有达到最大潜力。如果我们正确地将软件开发工业化，每周 5 万个 PR 是完全可以实现的，甚至更多。到那时 https://t.co/CjtLhs3oII ![](https://pbs.substack.com/media/HVFzpLQbMAApduL.png)    2026 年 10 月 26 日 晚上 8:56 · 1.62 万次查看    16 条回复 · 5 次转帖 · 58 个赞](https://x.com/harjotsgill/status/2114823385872224373)

<details><summary>Original English</summary>

[![X avatar for @harjotsgill](https://substackcdn.com/image/fetch/$s_!7zSD!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1685012695958126593%2Fj779Vvix.jpg)  Harjot Gill@harjotsgill       This week we didn’t see an uptick in shipping velocity. We stalled due to CI capacity issues with our provider, and to make things worse, even our cloud providers have run out of capacity to host our runners. VCs are getting excited about funding faster/cheaper runners while the…    ![](https://substackcdn.com/image/fetch/$s_!caPb!,w_520,h_520,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fpbs.substack.com%2Fmedia%2FHVlcZM5bkAA7Ecb.png)   ![](https://substackcdn.com/image/fetch/$s_!zUk8!,w_520,h_520,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fpbs.substack.com%2Fmedia%2FHVlcmipaYAA767s.jpg)   ![](https://substackcdn.com/image/fetch/$s_!bZ6u!,w_520,h_520,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fpbs.substack.com%2Fmedia%2FHVlcmiobYAAya1w.jpg)        ![X avatar for @harjotsgill](https://substackcdn.com/image/fetch/$s_!7zSD!,w_20,h_20,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1685012695958126593%2Fj779Vvix.jpg)  Harjot Gill @harjotsgill  We at @coderabbitai shipped 5K PRs last week. Our tiny team is shipping more than a thousand-person dev team. And we are nowhere near hitting our maximum potential. If we industrialize software development correctly, 50K PRs a week are totally achievable, if not more. At this https://t.co/CjtLhs3oII ![](https://pbs.substack.com/media/HVFzpLQbMAApduL.png)    8:56 PM · Oct 26, 2026 · 16.2K Views    16 Replies · 5 Reposts · 58 Likes](https://x.com/harjotsgill/status/2114823385872224373)

</details>

Harjot 关于 800 万美元以上种子轮融资已不再足够的帖子：

<details><summary>Original English</summary>

Harjot’s post on $8M+ seed rounds no longer being enough:

</details>

[![X avatar for @harjotsgill](https://substackcdn.com/image/fetch/$s_!7zSD!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1685012695958126593%2Fj779Vvix.jpg)  Harjot Gill@harjotsgill       我们在 @coderabbitai 和这条抛物线轨迹上的其他地方看到的是，即使是更大规模的种子轮融资（800 万美元以上）也已不足以构建一家软件企业。软件工厂需要高质量的 token 和大规模算力来运行 CI、沙盒和其他基础设施……  2026 年 10 月 29 日 晚上 10:22 · 14.8 万次查看    36 条回复 · 13 次转帖 · 145 个赞](https://x.com/harjotsgill/status/2115932303528747189)

<details><summary>Original English</summary>

[![X avatar for @harjotsgill](https://substackcdn.com/image/fetch/$s_!7zSD!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1685012695958126593%2Fj779Vvix.jpg)  Harjot Gill@harjotsgill       What we are seeing at @coderabbitai and elsewhere on this parabolic trajectory is that even larger seed rounds ($8M+) are no longer enough to build a software business. Software factories need quality tokens and large-scale compute to run CI, sandboxes, and other infrastructure…  10:22 PM · Oct 29, 2026 · 148K Views    36 Replies · 13 Reposts · 145 Likes](https://x.com/harjotsgill/status/2115932303528747189)

</details>

Ramp 为什么要构建自己的内部编程 agent——Inspect：[https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)

<details><summary>Original English</summary>

Why Ramp built its own in-house coding agent, Inspect: [https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)

</details>

Spotify Confidence: [https://confidence.spotify.com](https://confidence.spotify.com/)

Harjot 关于一周交付 5,000 个 PR 的帖子，附带 CodeRabbit 的招聘标准：[https://www.linkedin.com/posts/harjotsgill_we-at-coderabbit-shipped-5k-prs-last-week-share-7518364258942758912-Bts_/](https://www.linkedin.com/posts/harjotsgill_we-at-coderabbit-shipped-5k-prs-last-week-share-7518364258942758912-Bts_/)

<details><summary>Original English</summary>

Harjot’s post on shipping 5K PRs in a week, with CodeRabbit’s hiring criteria: [https://www.linkedin.com/posts/harjotsgill_we-at-coderabbit-shipped-5k-prs-last-week-share-7518364258942758912-Bts_/](https://www.linkedin.com/posts/harjotsgill_we-at-coderabbit-shipped-5k-prs-last-week-share-7518364258942758912-Bts_/)

</details>

马修·沃克的《为什么要睡觉》：[https://www.amazon.com/dp/1501144324](https://www.amazon.com/dp/1501144324)

<details><summary>Original English</summary>

Why We Sleep by Matthew Walker: [https://www.amazon.com/dp/1501144324](https://www.amazon.com/dp/1501144324)

</details>

多相睡眠：[https://en.wikipedia.org/wiki/Polyphasic_sleep](https://en.wikipedia.org/wiki/Polyphasic_sleep)

<details><summary>Original English</summary>

Polyphasic sleep: [https://en.wikipedia.org/wiki/Polyphasic_sleep](https://en.wikipedia.org/wiki/Polyphasic_sleep)

</details>

Harjot 关于职业倦怠的帖子：

<details><summary>Original English</summary>

Harjot’s post on burnout:

</details>

[![X avatar for @harjotsgill](https://substackcdn.com/image/fetch/$s_!7zSD!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1685012695958126593%2Fj779Vvix.jpg)  Harjot Gill@harjotsgill       @GergelyOrosz CodeRabbit 现在是我的第三家初创公司，我在前两家（Netsil 和 FluxNinja）也同样拼命工作。职业倦怠从来不是因为努力工作而发生的。它发生在努力工作长期没有带来预期结果的时候。在家庭方面，我的两个女儿出生……  2025 年 8 月 14 日 下午 2:36 · 7,410 次查看    8 条回复 · 33 个赞](https://x.com/harjotsgill/status/1956001908147282390)

<details><summary>Original English</summary>

[![X avatar for @harjotsgill](https://substackcdn.com/image/fetch/$s_!7zSD!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1685012695958126593%2Fj779Vvix.jpg)  Harjot Gill@harjotsgill       @GergelyOrosz CodeRabbit is my third startup now and I have worked just as hard for my previous two (Netsil and FluxNinja). Burnout never happens due to hard work. It kicks in when hard work doesn’t lead to the desired outcome for a long time. On the family front, my two daughters were born…  2:36 PM · Aug 14, 2025 · 7.41K Views    8 Replies · 33 Likes](https://x.com/harjotsgill/status/1956001908147282390)

</details>

走进 Fast 的迅速崩塌：[https://newsletter.pragmaticengineer.com/p/the-scoop-fast](https://newsletter.pragmaticengineer.com/p/the-scoop-fast)

<details><summary>Original English</summary>

Inside Fast’s rapid collapse: [https://newsletter.pragmaticengineer.com/p/the-scoop-fast](https://newsletter.pragmaticengineer.com/p/the-scoop-fast)

</details>

提到的技术、工具和供应商：

<details><summary>Original English</summary>

Technology, tool and vendor mentions:

</details>

CodeRabbit: [https://www.coderabbit.ai](https://www.coderabbit.ai/)

Codex: [https://chatgpt.com/codex](https://chatgpt.com/codex)

Opus: [https://www.anthropic.com/claude/opus](https://www.anthropic.com/claude/opus)

Claude Code: [https://claude.com/product/claude-code](https://claude.com/product/claude-code)

Neovim: [https://neovim.io](https://neovim.io/)

Netsil: [https://www.linkedin.com/company/netsil](https://www.linkedin.com/company/netsil)

New Relic: [https://newrelic.com](https://newrelic.com/)

AppDynamics: [https://en.wikipedia.org/wiki/AppDynamics](https://en.wikipedia.org/wiki/AppDynamics)

eBPF: [https://ebpf.io](https://ebpf.io/)

Nutanix: [https://www.nutanix.com](https://www.nutanix.com/)

FluxNinja: [https://www.fluxninja.com](https://www.fluxninja.com/)

Tabnine: [https://en.wikipedia.org/wiki/Tabnine](https://en.wikipedia.org/wiki/Tabnine)

GitHub Copilot: [https://github.com/features/copilot](https://github.com/features/copilot)

LTX（SQLite 复制文件格式）：[https://github.com/superfly/ltx](https://github.com/superfly/ltx)

<details><summary>Original English</summary>

LTX (SQLite replication file format): [https://github.com/superfly/ltx](https://github.com/superfly/ltx)

</details>

Effect: [https://effect.website](https://effect.website/)

XState: [https://stately.ai/docs/xstate](https://stately.ai/docs/xstate)

OrbStack: [https://orbstack.dev](https://orbstack.dev/)

Snyk: [https://snyk.io](https://snyk.io/)

SonarSource: [https://www.sonarsource.com](https://www.sonarsource.com/)

TLA+: [https://lamport.azurewebsites.net/tla/tla.html](https://lamport.azurewebsites.net/tla/tla.html)

Lean: [https://lean-lang.org](https://lean-lang.org/)

席德·梅尔的《文明》：[https://civilization.2k.com](https://civilization.2k.com/)

<details><summary>Original English</summary>

Sid Meier’s Civilization: [https://civilization.2k.com](https://civilization.2k.com/)

</details>

Datadog: [https://www.datadoghq.com](https://www.datadoghq.com/)

Devin: [https://devin.ai](https://devin.ai/)

Bun: [https://bun.com](https://bun.com/)

Rippling: [https://www.rippling.com](https://www.rippling.com/)

《帝国时代》：[https://www.ageofempires.com](https://www.ageofempires.com/)

<details><summary>Original English</summary>

Age of Empires: [https://www.ageofempires.com](https://www.ageofempires.com/)

</details>

《运输大亨》：[https://www.transporttycoon.com](https://www.transporttycoon.com/)

<details><summary>Original English</summary>

Transport Tycoon: [https://www.transporttycoon.com](https://www.transporttycoon.com/)

</details>

《异星工厂》：[https://www.factorio.com](https://www.factorio.com/)

<details><summary>Original English</summary>

Factorio: [https://www.factorio.com](https://www.factorio.com/)

</details>

—

制作与营销：[Pen Name](https://penname.co/)。

<details><summary>Original English</summary>

Production and marketing by [Pen Name](https://penname.co/).

</details>