---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation
web_feed:
  articleId: cmxn976o00005xvyedm2nctn8
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation
  sourceUrl: https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation
speaker: The Pragmatic Engineer
title: 深入剖析 Ramp 的 AI 转型
original_title: Inside Ramp's AI Transformation
date: '2026-12-01'
summary: 本文深入分析了金融科技公司 Ramp 如何在两年内通过七项关键决策实现“AI 原生”转型。核心策略包括：坚持自建 AI 基础设施（如模型路由器 Ramp Router 和代理运行环境 Laminar）以避免供应商锁定并优化成本；在引入 AI 代理前建立严格的质量门禁（包括静态分析、单元测试及 3500 个端到端测试）；适应软件构建的新特征（如代码重写成本降低、工程师对代码细节掌握减少）；不强制使用特定工具以鼓励创新；以及利用 AI 自动化修复错误和实现多人协作开发。尽管 AI 使用量大幅增加，但产品发布频率保持平稳，且部分尝试（如本地代理）并未奏效。
area: tech-engineering
category: architecture
tags:
  - ai-infrastructure
  - software-architecture
  - ai-agents
  - ramp
  - engineering-culture
people:
  - Gergely Orosz
  - Jessica Salmon
  - Ivan Klaric
  - Rahul Sengottuvelu
  - Veeral Patel
  - Dylan Garcia
  - Brian Schroeder
  - Pranjal Vachaspati
  - Satya Nadella
companies_orgs:
  - Ramp
  - Cohere.io
  - OpenAI
  - Anthropic
  - Microsoft
products_models:
  - Ramp Router
  - Inspect
  - Glass
  - Laminar
  - Testo
  - Review Buddy
  - Stamp Buddy
  - Ramplify
  - Dojos
  - Claude
  - GPT-3
  - Codex
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

回顾七项关键决策，看一家金融公司如何在两年内转型为“AI 原生”企业。这能否成为 AI 时代的成功蓝图？深度解析

<details><summary>Original English</summary>

Overview of seven key decisions that turned a finance company “AI-native” within two years. Could it be a blueprint for success in the AI era? Deepdive

</details>

为什么一家诞生于 AI 时代之前的金融科技公司，会在 LLM 之上自研 coding harness、模型路由器、agentic 运行时以及更多 AI 基础设施软件？金融平台 Ramp 不仅把这些都做了出来，现在还开始将部分 AI 基础设施作为独立产品对外销售，比如 Ramp Router（位于 router.com，负责模型路由）、Inspect（编程 agent）和 Glass（AI 工作区）。

<details><summary>Original English</summary>

Why would a fintech business from before this age of AI build its own coding harness, model router, agentic runtime, and more AI infrastructure software, in-house, on top of LLMs? Not only has the finance platform Ramp done all this, but it’s now starting to sell some of its AI infra as standalone products, such as Ramp Router (at router.com, model routing), Inspect (coding agent), and Glass (AI workspace).

</details>

为了弄清 Ramp 是如何以及为何这么做的，我专程前往纽约，造访了它的总部，与工程团队和管理层见了面。在本期文章中，我们将深入探讨七项关键决策——正是它们让 Ramp 得以在相对较短的时间内成功全面押注 AI。

<details><summary>Original English</summary>

To find out how – and why – Ramp did it, I traveled to New York and stopped by its headquarters to meet the engineering team and leadership. In today’s issue, we dig into seven decisions that were key to Ramp going all-in on AI successfully in a relatively short period of time.

</details>

[![](https://substackcdn.com/image/fetch/$s_!YfEH!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F92848974-0629-4b89-b54d-76fb5a9bc866_1394x986.png)](https://substackcdn.com/image/fetch/$s_!YfEH!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F92848974-0629-4b89-b54d-76fb5a9bc866_1394x986.png)

Ramp 纽约总部内部，背景中是《办公室》（The Office）里 Brian Baumgartner 的纸板人形立牌。Brian 曾客串担任 Ramp [一天的 CFO](https://x.com/tryramp/status/1978487901148356679)。

<details><summary>Original English</summary>

Inside Ramp’s HQ in New York, with a cardboard cutout of Brian Baumgartner from The Office in the background. Brian played Ramp’s CFO [for a day](https://x.com/tryramp/status/1978487901148356679)

</details>

读者或许还记得，早在八月份我们就报道过 Ramp——一家约 2,000 人、工程团队约 300 人的公司——[自研了编程 agent Inspect](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)，以及它能给其他团队带来哪些启发。如今这一案例尤其值得关注，因为 Inspect 在工程团队中的采用率已从八月文章发布时的 75% 攀升至 99%，而且自六月以来，通过 Inspect 启动的编程会话数量增长了六倍：

<details><summary>Original English</summary>

Readers may recall that back in August we also covered Ramp – a company of ~2,000 people with an engineering team of around 300 – [building its own coding agent, Inspect](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect), and what other teams could take away as inspiration. This especially applies after adoption of Inspect across engineering hit 99% (up from 75%, since the August article), and the number of coding sessions started with Inspect increased sixfold since June:

</details>

[![](https://substackcdn.com/image/fetch/$s_!pkPA!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc58eda10-fcf6-4831-b962-024934a09a03_1908x1004.png)](https://substackcdn.com/image/fetch/$s_!pkPA!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc58eda10-fcf6-4831-b962-024934a09a03_1908x1004.png)

Ramp 99% 的开发者都在使用 Inspect，编程会话数量增长了六倍——这主要归功于自动触发 Inspect 的各种自动化流程。

<details><summary>Original English</summary>

Inspect is used by 99% of devs at Ramp, and the number of coding sessions has increased sixfold – mostly thanks to automations triggering Inspect

</details>

为了写这篇新文章，我很好奇想进一步了解这个 AI 基础设施项目，尤其是考虑到 Ramp 身处金融这样一个受严格监管的行业。

<details><summary>Original English</summary>

For this new article, I was intrigued to understand more about the AI infrastructure project, particularly as we’re talking about a company operating in a regulated sector like finance.

</details>

促成这场转型的七项决策如下：

<details><summary>Original English</summary>

Those seven decisions for the transformation:

</details>

决策一：自研 AI 基础设施。面对“自研还是采购”的问题，Ramp 选择自研全部 AI 基础设施，并且毫不后悔。得益于早先收购了一家 AI 初创公司，团队在这方面确实拥有一年半的先发优势。

<details><summary>Original English</summary>

Decision #1: Build AI infra in-house. For the “build vs. buy” question, Ramp chose to build all its AI infra, and has no regrets. The team did enjoy a year-and-a-half head start on this, thanks to the earlier acquisition of an AI startup.

</details>

决策二：在全面押注 agent 之前，先投资质量门禁。Ramp 的“软件工厂”里有好几个 AI agent，但它们都运行在一套构建于 AI 时代之前的验证系统之上，包括静态分析、单元测试以及一套庞大的端到端测试套件。

<details><summary>Original English</summary>

Decision #2: Invest in quality gates before going all-in on agents. Ramp has several AI agents in its “software factory”, but they all run on top of a validation system built pre-AI that includes static analysis, unit tests, and a massive end-to-end test suite.

</details>

决策三：理解并拥抱软件构建的“新”特征。过去一年里，软件的构建方式发生了变化。例如，工程师如今负责着自己甚至没读过代码的系统，而重写的成本也变得前所未有地低。

<details><summary>Original English</summary>

Decision #3: Understand & embrace the “new” characteristics of building software. How software is built has changed in the last year. For example, engineers own systems of which they have not read the code, while rewrites are cheaper than ever.

</details>

决策四：不要强制规定工具使用。有悖直觉的是，Ramp 起初并没有设立“中央” AI 团队，也没有强制规定工程师必须使用哪款 AI 工具。不过最近它已经开始整合一些重复建设的工作。

<details><summary>Original English</summary>

Decision #4: Do NOT mandate tool usage. Counterintuitively, Ramp didn’t set up a “central” AI team at first, and does not mandate which AI tools its engineers use. It has recently started to consolidate some duplicate efforts, though.

</details>

决策五：自动化修复故障。Ramp 大量使用 AI 来自动化修复 bug：CI 问题当场解决，生产环境报错会自动触发 PR，甚至连 oncall agent 也会在事故期间生成代码修复方案。

<details><summary>Original English</summary>

Decision #5: Automate fixing of broken stuff. Ramp is using AI heavily to automate bugfixing: CI issues are resolved on the spot, production errors trigger PRs, and even the oncall agent produces code fixes during incidents.

</details>

决策六：默认让开发变成“多人协作”。Ramp 内部的每一个 Inspect 编程会话都是公开的，这意味着任何同事都可以加入别人的工作并“接管”它。这与没有 AI 时的工作方式截然不同——过去每个工程师都在自己的机器上、自己的分支里干活，协作只发生在代码审查阶段，而且仅限于工程师之间。

<details><summary>Original English</summary>

Decision #6: Make development “multiplayer” by default. Every Inspect coding session inside Ramp is public, as in that any colleague can join in someone’s work and “take it over.” This is a different way of working than without AI, where every engineer works on their own machine, in their own branch, and collaboration only happens during code review, and only between engineers.

</details>

决策七：把非工程师变成构建者。Ramp 构建了 Ramplify（内部应用平台）、Glass（内部 AI 工作区）和 Dojos（技能仓库）。对于非工程师而言，使用 Ramplify 是入职流程的一部分，公司也期望他们能以系统和自动化的思维方式去思考。

<details><summary>Original English</summary>

Decision #7: Turn non-engineers into builders. Ramp built Ramplify (its internal apps platform) Glass (an internal AI workspace) and Dojos (a skill repository). Using Ramplify as a non-engineer is part of the onboarding process, and there’s an expectation to think in systems and automations.

</details>

行不通的做法。本地 agent、每个团队各自搭建一套 harness，以及将 AI 支出与业务成果强行挂钩。此外，尽管 Ramp 在 AI 上的投入不断增加，工程师提交的代码量也是以前的 6 倍，但产品发布数量却持平。

<details><summary>Original English</summary>

Things that did not work. Local agents, every team building their own harness, and tying AI spend to business outcomes. Also, the number of product releases stayed flat while Ramp spent more on AI, even as engineers commit 6x as much code versus before.

</details>

在开始之前，我知道很多公司可能正在考虑做类似 Ramp 的事情。我的建议是：从这个团队的成果中汲取灵感，但要克制盲目照搬做法的冲动！你自己的项目或团队所面临的约束条件，很可能与这里讨论的情况不同。

<details><summary>Original English</summary>

Before we begin, I know companies may be considering something similar to what Ramp has done. My advice would be to get inspired by what the team has achieved, but resist the urge to blindly copy practices! The constraints on your own project or team are likely different from those covered here.

</details>

我还要感谢 Ramp 的几位同事为这篇深度解析提供的支持：CTO Rahul Sengottuvelu、Veeral Patel（应用 AI 负责人）、Olivier Beaulieu（工程总监）、Dylan Garcia（Inspect 高级资深工程师）、Brian Schroeder 和 Pranjal Vachaspati（平台工程师）、Ben Levick（产品与客户运营负责人）、Jennifer John（AI 运营负责人）以及 Matt Shalhoub（幕僚长）。

<details><summary>Original English</summary>

I’d also like to thank a few folks at Ramp for contributing to this deepdive: CTO Rahul Sengottuvelu, Veeral Patel (Head of Applied AI), Olivier Beaulieu (Director of Engineering), Dylan Garcia (Senior Staff engineer on Inspect), Brian Schroeder and Pranjal Vachaspati (platform engineers), Ben Levick (Head of Product and Customer Operations), Jennifer John (AI Operations Lead) and Matt Shalhoub (Chief of Staff).

</details>

好了，让我们进入正题。

<details><summary>Original English</summary>

With that, let’s get into it.

</details>

## 决策一：自研 AI 基础设施（Decision #1: Build AI infra in-house）

我们从那个熟悉的问题开始：对于支撑业务的系统，你应该“自研”还是“采购”？传统观点认为，最好的做法是直接采购任何不属于你“核心”业务的系统。而对于非基础设施公司来说，基础设施通常不被视为核心。然而，这家金融科技公司却决定自研其全部 AI 基础设施。

<details><summary>Original English</summary>

We start with the familiar question: should you “build” or “buy” the systems powering the business? Conventional wisdom says the best move is to just buy any systems that are not in your “core” business. And infrastructure typically isn’t considered core for businesses which aren’t infra companies. And yet, this fintech has decided to build all its AI infra.

</details>

考虑到微软 CEO Satya Nadella 最近[在 Pragmatic Engineer 播客上所说的话](https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes)，Ramp 的这一大胆举动或许走在了正确的轨道上。这位科技领袖表示，公司应该拥有自己的“智能层”，包括 harness、私有评估集，以及不绑定于单一供应商的 AI 基础设施。

<details><summary>Original English</summary>

Ramp may be on the right track with this bold move, considering what Microsoft CEO Satya Nadella [said on the Pragmatic Engineer podcast](https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes) very recently. The tech leader said companies should own their own “intelligence layer”, which includes the harness, private evals, and AI infra that is not tied to a single provider.

</details>

### 两年的先发优势（Two-year headstart）

Ramp 很早就开始构建内部 AI 基础设施。早在 2021 年 ChatGPT 发布前一年，它就已经开始尝试 AI 了。当时，团队基于 GPT-3 为销售邮件打造了相对简单的 AI 自动化功能。“ChatGPT 时刻”发生在 2022 年 11 月，当时 OpenAI 发布了构建在 GPT-3 LLM 之上的对话式“Chat”模型。

<details><summary>Original English</summary>

Ramp was early to building internal AI infra, after starting to experiment with AI a year before ChatGPT was released in 2021. Back then, their team built relatively simple AI automation for sales emails on top of GPT-3. The “ChatGPT moment” came in November 2022, when OpenAI released its conversational “Chat” model that was built on top of the GPT-3 LLM.

</details>

一次早期的 AI 初创公司收购为 Ramp 的应用 AI 团队播下了种子。2023 年，Ramp 以人才收购的方式拿下了初创公司 [Cohere.io](http://cohere.io/)，该公司基于 GPT-3 构建客服自动化工具。Ramp 的 CTO Rahul Sengottuvelu 正是 Cohere.io 的联合创始人，而 Ramp 的应用 AI 团队就是从这笔交易中孵化出来的。

<details><summary>Original English</summary>

An early AI startup acquisition seeded Ramp’s Applied AI team. In 2023, Ramp acqui-hired startup [Cohere.io](http://cohere.io/), which built customer support automation on top of GPT-3. Ramp’s CTO Rahul Sengottuvelu, was cofounder of Cohere.io, and Ramp’s Applied AI team was spun out of the deal.

</details>

收购 Cohere.io 为 Ramp 注入了一批深谙 AI 之道的工程师。他们已经花了一年半时间从零开始构建和集成模型，比其他公司的工程师提前了 18 个月——那时别人甚至才刚开始学习 LLM 的工作原理。有了应用 AI 团队坐镇，Ramp 对自研基础设施、不依赖第三方供应商充满了信心。

<details><summary>Original English</summary>

The Cohere.io acquisition injected “AI-pilled” engineers into Ramp, who had spent a year and a half building and integrating models from the ground up, 18 months before other companies, where engineers were just starting to learn how LLMs worked. With its Applied AI team in place, Ramp was far more confident about building its own infra and not relying on third-party vendors.

</details>

### Ramp Router

Ramp 应用 AI 团队最早着手开发的项目之一，是一个面向 LLM 的“瀑布式回退路由器”。2023 年，AI 供应商还相当不可靠，因此在发生故障时将请求路由到另一家供应商，是保证系统持续运行的明智之举。最初的路由器很简单：当某个模型供应商失败时，路由器以瀑布式的方式将请求转发给另一家供应商。

<details><summary>Original English</summary>

One of the first things Ramp’s Applied AI team worked on was a “waterfall fallback router” for LLMs. In 2023, AI providers were pretty unreliable, so routing to another one during an outage was a sensible way to keep things running. The initial router was simple: when a model provider failed, the router routed a request to a different provider, waterfall-style.

</details>

可观测性成了这一做法带来的一个绝佳副产品。Ramp 的编程 agent Inspect 的所有调用都经过内部路由器，因此跟踪每次请求的用量变得轻而易举。用量跟踪随后为 Ramp 提供了关于 LLM 调用的可观测性，涵盖模型、供应商、成本以及发起调用的团队。这反过来又让 Ramp 能够在路由层进行成本优化，比如对某些任务切换到更便宜的模型。

<details><summary>Original English</summary>

Observability was a nice side effect of this. Ramp’s coding agent, Inspect, made all calls through the internal router, so that per-request usage tracking was trivial. Usage tracking then gave Ramp observability of LLM calls on model, provider, cost, and which teams are making calls. This in turn allows Ramp to make cost optimizations at the router layer, like switching to cheaper models for some tasks.

</details>

有了可观测性和跟踪机制后，几件很棒的事情成为可能：

<details><summary>Original English</summary>

With observability and tracking in place, a few neat things became possible:

</details>

成本控制：将请求发送到符合任务要求的最低价模型。

<details><summary>Original English</summary>

Cost control: send requests to the lowest-priced model that fits the job

</details>

智能路由：根据近期的路由级性能统计数据为请求挑选最佳模型。在实践中，Ramp 将其配置为优先选择预计能在请求截止时间内完成的、最便宜的供应商、模型与档位组合。

<details><summary>Original English</summary>

Smart routing: pick the best model for a request depending on recent route-level performance stats. In practice, Ramp configured it to prefer the cheapest combination of provider, model, and the tier expected to hit a request’s deadline.

</details>

持续基准测试：路由器会用最新一次调用的结果更新每条路由的性能统计数据，并为每条路由维护其近期失败率以及延迟的统计模型。

<details><summary>Original English</summary>

Ongoing benchmarking: the router updates per-route performance stats with the latest call, and maintains for each route its recent failure rate, and a statistical model of its latency.

</details>

借助这个路由器、智能路由以及成本控制机制，Ramp 将自身的 AI 账单削减了 30%。此外，Rahul 告诉我们，路由器让内部对 AI 支出的可见性发生了巨大变化。现在要回答“我们的 AI 钱都花哪儿去了？”变得轻而易举，而且可以轻松地按几乎任意粒度下钻查看团队级和项目级的用量。

<details><summary>Original English</summary>

Ramp cut its own AI bill by 30% thanks to this router, smart routing, and cost controls. Plus, the router made a massive difference to internal visibility on AI spend, Rahul told us. It’s now trivial to answer the question: “what is our AI spending going towards?” It’s also easy enough to drill into team-level and project-level usage to pretty much any granularity.

</details>

Rahul 表示，他们之所以将 Ramp Router 作为公开可用的服务推出，是因为他们本身就是帮企业管成本的，而在一些 AI 已成为主要企业支出项的公司里，AI 的价格是一个热门话题。因此，推出一款提升 AI 支出透明度的工具顺理成章。

<details><summary>Original English</summary>

According to Rahul, the reason they launched Ramp Router as a publicly available service is that they’re in the business of helping companies manage costs, and the price of AI is a hot topic at some places where AI has become a leading source of corporate spend. So, a tool to bring transparency to AI spend is not far-fetched.

</details>

### Laminar：定制化的托管 agent harness（Laminar: a custom-built managed agent harness）

在 2025 年至 2026 年间，Ramp 不断构建新的 agent：Inspect（编程）、Stack（为会计师事务所自动化月末结账）、面向客户的 SMS agent 等等。但团队对市面上的 agent harness 并不满意。具体来说，Ramp 希望解决以下几个问题：

<details><summary>Original English</summary>

Between 2025 and 2026, Ramp kept building new agents: Inspect (coding), Stack (to automate month-end closing for accounting firms), an SMS agent for customers, and more. But the team were dissatisfied with the agent harnesses available on the market. Specifically, Ramp sought solutions for several problems:

</details>

持久化执行：当运行 agent 的节点宕机时，会话应该能够继续。顺便提一句，持久化执行也是 Anthropic 在构建 Claude Managed Agents 时面临的挑战之一。

<details><summary>Original English</summary>

Durable execution: when the node running the agent dies, the session should continue. Incidentally, durable execution was one challenge Anthropic faced when building Claude Managed Agents

</details>

代码执行：以安全的方式支持沙盒隔离并访问本地文件系统。

<details><summary>Original English</summary>

Code execution: done in a way that allows sandboxing and accessing of local filesystems, all securely

</details>

子 agent：启动并编排新的 agent 来处理更复杂的任务。

<details><summary>Original English</summary>

Subagents: launching and orchestrating new agents to deal with more complex tasks

</details>

多人协作：允许多人同时与同一个 agent 交互，比如在同一个 Slack 频道里。

<details><summary>Original English</summary>

Multiplayer: allow several people to interact with the same agent; for example, in the same Slack channel

</details>

生命周期钩子：能够向 Ramp 的其他系统发送通知，告知 agent 会话状态的变化，例如会话正在等待人工输入、已完成或已失败。

<details><summary>Original English</summary>

Lifecycle hooks: to be able to ping other Ramp systems about changes to the agent’s session state, such as when the session awaits human input, is complete, or has failed

</details>

内部集成：访问内部服务，能够使用内部工具（MCP 和 API）等。

<details><summary>Original English</summary>

Internal integrations: accessing internal services, being able to use internal tools (MCPs and APIs), etc

</details>

可观测性：能够查看并可视化每个会话的成本与延迟、首 token 时间指标，以及缓存命中率等（我们在[推理深度解析](https://newsletter.pragmaticengineer.com/i/225360725/caching-issues-cost-and-latency)中更详细地讨论了缓存命中的重要性）。

<details><summary>Original English</summary>

Observability: be able to view and visualize cost and latency of each session, time-to-first-token metrics, and things like cache hit ratios (we cover more on the importance of cache hits in [our inference deepdive](https://newsletter.pragmaticengineer.com/i/225360725/caching-issues-cost-and-latency))

</details>

其他 harness “基础能力”：让人能够高效引导对话、控制会话何时以及如何压缩上下文、提供 MCP 接口以及与其他 LLM API 的互操作性。

<details><summary>Original English</summary>

Other harness “basics”: ways for humans to efficiently steer conversations, control when and how sessions compact, offer MCP interfaces and interoperability with other LLM APIs

</details>

今年五月，Ramp 决定构建自己的托管 agent harness，名为 Laminar。没有选择采购的主要原因有三个：

<details><summary>Original English</summary>

In May this year, Ramp decided to build its own managed agent harness called Laminar. There were three main reasons for not buying one:

</details>

推进更快。采购解决方案意味着要等供应商按照 Ramp 的需求去修改他们的 harness。因此，Ramp 团队自己动手构建想要的东西要快得多——尤其是有了像 Inspect 这样的 agent 之后！

<details><summary>Original English</summary>

Move faster. Purchasing a solution would mean waiting on a vendor to modify their harness to how Ramp wanted it. So, it was much faster for Ramp’s team to build what they wanted – especially with agents like Inspect!

</details>

避免 AI 供应商锁定。前沿供应商越来越多地提供托管 agent harness，但这伴随着供应商锁定的隐患。鉴于各家供应商发布新模型的频率如此之高，被锁定在单一平台上毫无意义。

<details><summary>Original English</summary>

Avoid AI-provider lock-in. Frontier providers increasingly offer managed agent harnesses, which come with the caveat of vendor lock-in. With models being released so frequently by providers, it made no sense to be locked into one platform.

</details>

掌控整个可观测性技术栈。现成的 agent harness 不会暴露 trace 数据，但 Ramp 团队希望拥有所有 trace 以便优化 harness。

<details><summary>Original English</summary>

Own the whole observability stack. Off-the-shelf agent harnesses do not expose traces, but Ramp’s team wanted to have all traces in order to optimize the harness.

</details>

归根结底，Ramp 希望通过掌控这一关键基础模块来把命运掌握在自己手里。况且，编程 agent 让构建速度变得出奇地快！于是，仅由三名工程师组成的团队便打造出了 Laminar。

<details><summary>Original English</summary>

Ultimately, Ramp sought to control its destiny by owning this key building block. Plus, coding agents make it surprisingly fast to build! And so Laminar was created with a team of three engineers.

</details>

[![](https://substackcdn.com/image/fetch/$s_!Q0CU!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F67c26359-e18e-49b3-99cc-e2aa3291ddb9_2048x1188.png)](https://substackcdn.com/image/fetch/$s_!Q0CU!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F67c26359-e18e-49b3-99cc-e2aa3291ddb9_2048x1188.png)

一个 Inspect 编程会话的示例。Inspect 现在也运行在 Laminar 之上。

<details><summary>Original English</summary>

An example of an Inspect coding session. Inspect now also runs on top of Laminar

</details>

要自研基础设施，拥有一支强大的工程团队是先决条件。开发一个简单的 harness 并不算什么难事：fork 一个类似 [Pi](https://github.com/earendil-works/pi) 的项目就能起步。但是，构建一个可靠的托管 agent 平台需要投入大量工作。对于软件工程功底扎实的公司来说，这应该不是什么大问题，但并非所有地方都如此。此外，正如前文提到的，在 LLM 之上进行构建对 Ramp 的应用 AI 团队来说并非“头一遭”：要把 AI 工程做好，需要不断实践！

<details><summary>Original English</summary>

For building in-house, a strong engineering team is a prerequisite. Developing a simple harness isn’t that big of a deal: fork something [like Pi](https://github.com/earendil-works/pi) and off you go. However, building a reliable managed agent platform takes a lot of work. For companies with solid software engineering chops, this should not be much of a problem, but not all places are the same. Also, as mentioned, this wasn’t the “first rodeo” for Ramp’s Applied AI team at building on top of LLMs: it takes practice to get good at AI engineering!

</details>

## 决策二：在全面押注 agent 之前，先投资质量门禁（Decision #2: Invest in quality gates before going all-in on agents）

### “AI 时代前”的测试套件发挥了作用（“Pre-AI” test suites pay off）

在 Ramp 的早期岁月里，自动化测试并不存在；当时紧迫感与高度主人翁意识并存，团队行动迅速，出现生产问题也能快速修复。这种做法帮助产品迅速起步，但随着工程团队规模扩大和产品范围拓展，它开始显得吃力。

<details><summary>Original English</summary>

Automated tests weren’t a thing at Ramp during its early years, when urgency and high ownership went hand in hand, and the team moved fast and fixed production issues quickly. This approach helped get the product off the ground quickly, but started to creak when the engineering team and product scope grew.

</details>

Ramp 大约在 2022 年开始大力投资自动化测试，并构建了一套包含约 3,500 个用例的端到端测试套件。时至今日，这套测试套件仍然是验证产品质量的关键。

<details><summary>Original English</summary>

Ramp began investing heavily in automated tests in around 2022 and built an end-to-end testing suite with about 3,500 tests. Today, this test suite is still key for validating product quality.

</details>

但端到端测试有一个问题：它们以速度慢和不稳定而臭名昭著！这是因为测试通过浏览器模拟用户行为——启动和运行都很慢——而且细微的 UI 改动就可能导致测试失败，从而产生噪音。

<details><summary>Original English</summary>

But there’s a problem with end-to-end tests: they are notoriously slow and flaky! This is because the tests simulate user behavior via a browser – which is slow to start up and run – and minor UI changes can cause the test to fail, which causes noise.

</details>

Ramp 的端到端测试套件性能出色且回归率低。全部 3,500 个测试大约在五分钟内就能跑完（！！），不稳定率仅为约 0.1%——这非常不容易做到！Ramp 采用了几个巧妙的做法才达到这一水平：

<details><summary>Original English</summary>

Ramp’s end-to-end test suite is performant and has a low regression rate. All 3,500 tests run in around five minutes (!!) with a circa 0.1% flakiness rate – which was hard to achieve! Ramp did a few clever things to get here:

</details>

录制 HTTP 请求：先在真实环境中运行测试并录制下来，以确定要使用哪些测试。

<details><summary>Original English</summary>

Recording HTTP requests: tests are first run against a real environment and recorded to identify which tests to use

</details>

回放 HTTP 请求：测试套件根据需要回放录制的 HTTP 请求。

<details><summary>Original English</summary>

Replaying HTTP requests: the suite replays the recorded HTTP requests as needed

</details>

这两种方法都受到了 [Ruby 的 VCR 库](https://github.com/vcr/vcr) 的启发。

<details><summary>Original English</summary>

Both approaches were inspired by [Ruby’s VCR library](https://github.com/vcr/vcr).

</details>

### 用完即弃的 AI 生成测试（Throwaway AI-generated tests）

和许多公司一样，Ramp 使用瑞士奶酪模型来保证质量，将不同的测试层叠加在一起。没有哪一层是完美的，但每一层都能捕获不同的问题。Ramp 的测试层包括：

<details><summary>Original English</summary>

Like many companies, Ramp uses the Swiss cheese model for ensuring quality, and stacks different testing layers on top of each other. No layer is perfect, but each catches different issues. These are the layers at Ramp:

</details>

静态分析：静态代码分析、linting 和代码审查等基础检查，用于捕获明显的代码级 bug。

<details><summary>Original English</summary>

Static analysis: basic checks like static code analysis, linting, and code review catch obvious code-level bugs

</details>

单元测试：确保各个组件按设计运行。

<details><summary>Original English</summary>

Unit tests: these ensure components behave as designed

</details>

端到端测试套件：3,500 个测试确保整体体验符合预期。

<details><summary>Original English</summary>

End-to-end test suite: 3,500 tests ensure the whole experience works as expected

</details>

AI 生成测试（Testo）：覆盖特定功能中各种边缘情况的长尾。

<details><summary>Original English</summary>

AI-generated tests (Testo): these cover the long tail of feature-specific corner cases.

</details>

[![](https://substackcdn.com/image/fetch/$s_!1oHM!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe8e07d13-5943-479a-b34b-46ece53990c4_1729x2048.png)](https://substackcdn.com/image/fetch/$s_!1oHM!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe8e07d13-5943-479a-b34b-46ece53990c4_1729x2048.png)

“瑞士奶酪”测试模型。层数越多、各层之间的差异越大，效果就越好。

<details><summary>Original English</summary>

The “Swiss cheese” testing model. The more layers, and the more different the layers, the better

</details>

Testo 是 Ramp 的自主测试 agent。它的工作流程如下：

<details><summary>Original English</summary>

Testo is Ramp’s autonomous testing agent. Here’s how it works:

</details>

创建 PR：PR 中已经包含了描述、源代码改动以及一些测试（单元测试，可能还有端到端测试）。

<details><summary>Original English</summary>

A PR is created: this already contains a description, source code changes, and some tests (unit tests and maybe end-to-end ones)

</details>

制定测试计划：AI agent Testo 读取代码 diff 和 PR 描述，然后制定自己的测试计划。

<details><summary>Original English</summary>

Build a test plan: The AI agent Testo reads the code diff and PR description, then builds its own test plan.

</details>

执行对抗性测试：Testo 在预发布环境中执行该计划。它的系统提示词刻意设计为具有对抗性，不会轻信开发者关于“什么应该能正常工作”的说法，而是亲自测试所有声称的行为。在实践中，Testo 使用 Inspect，在 Laminar 之上运行这些测试。

<details><summary>Original English</summary>

Execute adversarial tests: Testo executes the plan against a staging environment. Its system prompt is deliberately adversarial and does not take the developer’s word about what should work. It tests all the declared behavior itself. In practice, Testo runs these tests on top of Laminar, using Inspect.

</details>

通过截图和视频报告问题。完成后，Testo 会返回发现的问题以及任何已揭露问题的截图和视频。

<details><summary>Original English</summary>

Report issues via screenshots and videos. Once done, Testo returns findings, screenshots, and videos of any issues uncovered.

</details>

测试用完即弃！Testo 生成的测试是一次性的，不会被添加到测试套件中。这是因为它们很可能会与其他测试重叠，或者针对特定场景过拟合，从而增加误报或触发[变更检测测试](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html)的风险。

<details><summary>Original English</summary>

Tests are thrown away! Testo’s tests are throwaway and not added to the test suite. This is because they would likely overlap with other tests or overfit to specific scenarios, which would raise the chance of false positives or [change detection tests](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html).

</details>

Testo 是非确定性的，也是继静态分析、单元测试和端到端测试这三层确定性测试之后的第一个非确定性测试层。这为 Ramp 的测试策略增添了额外的稳健性。

<details><summary>Original English</summary>

Testo is nondeterministic and the first such layer after three deterministic testing layers of static analysis, unit testing, and end-to-end testing. This adds additional robustness to Ramp’s testing strategy.

</details>

### 功能开关与自动部署（Feature flags and automatic deploys）

在 Ramp，向生产环境发布时默认使用功能开关：任何新功能或修复都会受功能开关保护。这种保守的做法可以追溯到早期——当时 Ramp 行动迅速，深知问题难免会出现，但也总能快速修复。

<details><summary>Original English</summary>

At Ramp, feature flags are the default when shipping to production: any new feature or fix is guarded by one. This kind of conservative approach dates back to the early years when Ramp moved fast in the knowledge that problems would occur and be fixed fast.

</details>

功能开关让分阶段发布变得容易：先对一小部分用户开启功能，然后再更大范围地推广。任何功能（甚至 bug 修复！）也可以通过切换功能开关来直接关闭。

<details><summary>Original English</summary>

Feature flags make it easy to do staged rollouts: turning on the feature for a smaller cohort at first, then rolling it out more widely. A feature (or even a bugfix!) can also be disabled by toggling the feature flag.

</details>

### 质量门禁就位后，将 agent 引入开发流程（With quality gates in place, add agents to the development flow）

在建立好质量门禁之后，Ramp 开始在发布流程中加入更多 agentic 工作流：

<details><summary>Original English</summary>

After setting up quality gates, Ramp started to add more agentic workflows to the release process:

</details>

[![](https://substackcdn.com/image/fetch/$s_!8F-y!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3c27db7e-1683-4c1f-a36e-26b606606993_1122x1542.png)](https://substackcdn.com/image/fetch/$s_!8F-y!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3c27db7e-1683-4c1f-a36e-26b606606993_1122x1542.png)

Ramp “软件工厂”中的 agent

<details><summary>Original English</summary>

Agents in Ramp’s “software factory”

</details>

编写代码的 agent（Inspect）：工程师向 agent 发送提示词，由它生成 pull request。

<details><summary>Original English</summary>

Agent authoring the code (Inspect): an engineer prompts the agent and it generates the pull request.

</details>

Review Buddy：这是 Ramp 的 AI 代码审查 agent。它会做几件事：

<details><summary>Original English</summary>

Review Buddy: This is Ramp’s AI code review agent. It does a few things:

</details>

运行所有确定性检查：等待静态检查、单元测试和端到端测试的结果。

<details><summary>Original English</summary>

Runs all deterministic checks: await results of static checks, unit tests, and end-to-end tests.

</details>

AI 审查：运行一个经过定制微调的 Codex 实例作为审查 agent。该 agent 会获得所有 PR 上下文，比如描述和相关产物，以及与改动相关的历史应用上下文，然后生成建议。

<details><summary>Original English</summary>

AI review: a custom-tuned Codex instance is run as a review agent. This agent is given all the PR context like descriptions & related artifacts, and any historical app context relevant to a change. Then it generates suggestions.

</details>

[![](https://substackcdn.com/image/fetch/$s_!Wq9T!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F73cdd9db-beea-4d81-ab14-f65b823fafeb_2048x1220.png)](https://substackcdn.com/image/fetch/$s_!Wq9T!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F73cdd9db-beea-4d81-ab14-f65b823fafeb_2048x1220.png)

Review Buddy 在 PR 上发表评论（右侧）

<details><summary>Original English</summary>

Review Buddy commenting on a PR (on the right)

</details>

原始 agent（Inspect）：编写原始会话的 agent 会回应 Review Buddy 提出的任何审查意见。这两个 agent 就像在“共舞”，Inspect 的每一次新更新都可能触发 Review Buddy 的更多评论。

<details><summary>Original English</summary>

Original agent (Inspect): the agent authoring the original session responds to any reviews raised by Review Buddy. These two agents are in a “dance” where every new update by Inspect can kick off more comments from Review Buddy.

</details>

Stamp Buddy：一个决定 PR 是否可以在未经人工批准的情况下合并的 agent。对于低风险改动，可能不需要人工介入；否则，Stamp Buddy 会根据领域知识、历史贡献和当前空闲情况，找出最合适的人类审查者。

<details><summary>Original English</summary>

Stamp Buddy: an agent that decides whether a PR can be merged without human approval. For low-risk changes, a human might not be needed. Otherwise, Stamp Buddy finds the most appropriate sentient reviewer based on domain knowledge, historical contributions, and availability.

</details>

责任依然在工程师身上。即使 Stamp Buddy 决定不需要人工审查，最终点击部署按钮的仍然是一名人类工程师。如果随后真的发生了事故，事后复盘会调查是否缺失了防护栏，以及流程中的哪个环节需要改进以避免重演。

<details><summary>Original English</summary>

Accountability stays with engineers. If Stamp Buddy decides that no human review is needed, it’s still a human engineer who clicks the button that deploys a change. If an incident does then happen, a postmortem investigation looks into whether guardrails were missing, and what part of the process needs to be improved to avoid a repeat.

</details>

部署后的 agentic 监控：改动部署后，另一个 agent 会观察日志和遥测数据，如果发现异常，就会在 Slack 上给工程师发消息。

<details><summary>Original English</summary>

Post-deploy agentic monitoring: after a change is deployed, another agent observes logs and telemetry, and sends a Slack message to an engineer if something seems off.

</details>

用户信号监控 agent：还有一批 agent 会读取客服工单和应用内聊天消息。当这些 agent 发现用户在报告 bug 时，会尝试复现这些问题。如果能够证实问题确实存在，agent 就会生成修复方案，附上修复前后的截图和视频，然后提交给人工审查。

<details><summary>Original English</summary>

User-signal monitoring agents: additional agents read customer support tickets and in-app chat messages. When these agents detect that users are reporting bugs, they attempt to reproduce the bugs. If they’re able to prove a problem exists, then an agent generates a fix with before-and-after screenshots and video, and sends it for human review.

</details>

## 决策三：理解并拥抱软件构建的“新”特征（Decision #3: Understand and embrace the “new” characteristics of building software）

在 Ramp 总部期间，我花了一个小时与三位长期负责公司平台的工程师交谈：Dylan Garcia、Brian Schroeder 和 Pranjal Vachaspati。我们讨论了过去短短几年里软件工程师的日常工作发生了多么大的变化，以及软件构建的新特征——其中有些在一年前甚至还不存在。

<details><summary>Original English</summary>

While at Ramp’s HQ, I spent an hour talking with three longtime engineers working on the company’s platforms: Dylan Garcia, Brian Schroeder, and Pranjal Vachaspati. We discussed how much the day-to-day work of software engineers has changed in just the last few years, and the new characteristics of building software – some of which didn’t even exist a year ago.

</details>

工程师负责着自己甚至没读过代码的系统。Pranjal 回忆说，过去一位负责某个系统的 senior+ 工程师，脑海里会有一张清晰的架构图，随便打开代码库里的一个文件就能解释它与其他部分的关系。但如今，工程师对代码细节的了解少了很多。相反，工程师需要更关心系统的输出是什么，以及如何验证它运行正确。

<details><summary>Original English</summary>

Engineers own systems of which they have not read the code. Pranjal recalled that in the past, a senior+ engineer who owned a system had a good map of its architecture in their head, and could open a random file on the codebase and explain how it related to everything else. But today, engineers know the code in much less detail. Instead, engineers need to care more about what the output of the system is, and how it can be validated to work correctly.

</details>

几乎没有什么工作是不值得做的，或是无法完成的。在 Inspect 团队工作的 Dylan 举了一个 agent 所做的复杂工作的例子——在 AI 时代之前，这做起来会非常痛苦：

<details><summary>Original English</summary>

There is very little work that’s not worth doing or is impossible. Dylan, who works on the Inspect team, gave an example of complex work the agent does. It would have been a pain to do before AI:

</details>

> “只需告诉 agent，‘去看看提示词启动时间、会话启动时间和 LLM 推理时间’，然后所有结果就能一次性回来，这是一个非常有价值的功能，让工作比以前轻松多了。”

<details><summary>Original English</summary>

> “Being able to just tell the agent, ‘Go look at prompt start times and session startup times and LLM inference times’ and have everything come back at once, is a significantly beneficial feature and makes work a lot easier than before.”

</details>

Brian 表示，以前那种连考虑去做都显得很蠢的工作——比如一些非关键任务，像清理一点点技术债，或者修复几乎没人受影响的小 bug——现在他和其他开发者一直在做。正如他所说：

<details><summary>Original English</summary>

Brian said that work which it used to be silly to even consider tackling, such as non-mission-critical stuff like modest tech debt removal, or fixing small bugs that affect almost nobody, is now being done by himself and other devs all the time. As he put it:

</details>

> “现在我知道自己可以简单地把这些事委托给 Inspect 去修复或解决，我就开始启动以前根本不会碰的工作了。这些工具无疑让我变得更有野心，也不断给我带来更多关于该做什么的新想法。”

<details><summary>Original English</summary>

> “Now that I know I can just simply delegate to Inspect to fix it or sort it out, I kick off work that I would have not touched before. These tools have definitely made me more ambitious, and keep giving me more ideas about what to work on.”

</details>

重写的成本前所未有地“低廉”，但也很容易忽视其中的风险。同样来自 Brian 的观点：

<details><summary>Original English</summary>

Rewrites have never been so “cheap” and it’s easy to ignore the risks. Also from Brian:

</details>

> “审视一个代码库时，人们常常会说：‘我们攒了一堆代码，架构变得很复杂。总有一天，我们大概应该重写它。’只是那一天从来没有到来。但如今，我觉得人们低估了重写成本下降的幅度。
> 话虽如此，重写如此便宜会给你一种危险的自信。在现实中，重写过程中很容易遗漏那些日积月累的边缘情况。所以，尽管我知道重写很便宜，但我还是会谨慎对待，不会不怎么思考‘为什么’就直接去重写一个系统。”

<details><summary>Original English</summary>

> “It’s pretty common to look around a codebase and say: ‘we’ve got a bunch of code, and the architecture has gotten complicated. One day, we should probably rewrite it.’ Except that day never came. But today, I feel it’s underpriced just how much the cost of rewrites has gone down.
> That said, rewrites being so cheap gives you a dangerous sense of confidence. In reality, it’s easy to forget the accumulated edge cases during a rewrite. So, even though I know that rewrites are cheap, I’m cautious to just go and rewrite a system without much consideration of the ‘why’”.

</details>

规划变得更加轻量，而且往往从 Slack 开始。Brian 和 Pranjal 观察到 Ramp 内部的规划流程正在发生变化：

<details><summary>Original English</summary>

Planning is more lightweight and often starts in Slack. Brian and Pranjal observe the planning process changing in their work at Ramp:

</details>

agent 往往是规划的起点。Pranjal 说他“显然”会先通过与自己的 agent 对话来开始规划，和它碰撞想法，并搭起初步结构。

<details><summary>Original English</summary>

Agents are often the starting point of planning. Pranjal said he “obviously” starts planning by talking to his agent, bouncing ideas off it, and kicking off the structure.

</details>

在团队里开一个 Slack 讨论串来聊某个项目、问问同事以前是否尝试过类似的事情、有没有什么有用的提示，这已经很常见了。之后，这个 Slack 讨论串会作为编程 agent 的输入。

<details><summary>Original English</summary>

It’s common to open a Slack thread with the team about a project and ask if colleagues have tried similar before, and whether they have any helpful pointers. Later, the Slack thread is input for the coding agent.

</details>

设计文档仍然在写，但通常比以前单薄了。

<details><summary>Original English</summary>

Design documents are still written, but are often thinner than they used to be.

</details>

没有改变的是团队对齐、关注客户和产品打磨。在 Ramp 总部期间，我问了好几个人，与 AI 时代之前相比，哪些东西保持不变。大家提到了几个共同的主题：

<details><summary>Original English</summary>

What’s not changed is team alignment, customer focus, and product polish. While at Ramp’s HQ, I asked several people what remains the same from pre-AI days. There were some common themes:

</details>

跨团队对齐：确保其他团队的人达成共识，这和以往一样重要（也一样困难）。

<details><summary>Original English</summary>

Cross-team alignment: ensuring that people on other teams are on the same page is just as important (and as hard) as ever

</details>

关注客户：进行客户访谈、倾听反馈并付诸行动。这在 Ramp 2019 年创立时就是软件工程工作的核心部分，今天依然如此。

<details><summary>Original English</summary>

Customer focus: holding customer interviews and listening to feedback, then acting on it. This was a core part of the software engineering job when Ramp was founded in 2019, and still is today

</details>

打磨细节：Ramp 的工程师以多走一步、发布极其精致的产品而自豪。这包括将 AI 功能“隐藏”在产品内部，以至于大多数人甚至不会察觉，比如根据客户的上下文预选表单默认值。这种对细节的密切关注并没有因为 AI 工具而改变。

<details><summary>Original English</summary>

Polish: engineers at Ramp pride themselves on going the extra mile to release very polished products. This includes “hiding” AI features inside products that most people would not even spot, like having form defaults pre-selected based on a customer’s context. This close focus on detail has not changed with AI tools.

</details>

正如 Ramp 的应用 AI 负责人 Veeral Patel 告诉我的：

<details><summary>Original English</summary>

As Ramp’s Head of Applied AI, Veeral Patel, told me:

</details>

> “当人们有能力构建更多东西时，沟通和协调反而变得更加重要。”

<details><summary>Original English</summary>

> “When people are capable of building so many more things, it’s even more important to communicate and coordinate.”

</details>

## 决策四：不要强制规定工具使用（Decision #4: Do NOT mandate tool usage）

尽管很明显 AI 工具随着时间的推移会变得越来越重要，但 Ramp 并没有强制规定必须使用任何特定的工具。

<details><summary>Original English</summary>

Even though it was clear that AI tools would become important over time, there were no mandates on any specific tools to use.

</details>

本文仅限付费订阅用户阅读。

<details><summary>Original English</summary>

This post is for paid subscribers

</details>