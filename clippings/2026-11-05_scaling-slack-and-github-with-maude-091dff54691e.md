---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/scaling-slack-and-github-with-maude
web_feed:
  articleId: cmxn9abks000fxvyedilqkitx
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/scaling-slack-and-github-with-maude
  sourceUrl: https://newsletter.pragmaticengineer.com/p/scaling-slack-and-github-with-maude
speaker: The Pragmatic Engineer
title: 与 Maude Lemaire 探讨 Slack 和 GitHub 的扩展之道
original_title: Scaling Slack and GitHub with Maude Lemaire
date: '2026-11-05'
summary: 本文通过 Slack 和 GitHub 的扩展案例，探讨了大规模软件系统的工程挑战。Maude Lemaire 分享了在 Slack 通过限制自定义表情和构建专用工具解决“惊群效应”及 WebSocket 负载测试问题的经验，以及在 GitHub 处理 Rails 单体应用和数据库分片限制（如散列查询问题）的教训。此外，文章还讨论了在 AI 时代保持人类工程判断力的重要性，以及平台工程师与产品工程师轮岗的建议。
area: tech-engineering
category: architecture
tags:
  - scaling
  - system-architecture
  - slack
  - github
  - performance
people:
  - Maude Lemaire
  - Gergely Orosz
companies_orgs:
  - Slack
  - GitHub
  - Cursor
  - Rent the Runway
products_models:
  - Koi Pond
  - Active Record
  - Copilot
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

Maude Lemaire 分享了扩展 Slack 和 GitHub、提升 Cursor 性能的经验教训，以及如何在利用 AI 的同时将工程判断力掌握在人类手中。

<details><summary>Original English</summary>

Maude Lemaire shares lessons from scaling Slack and GitHub, improving performance at Cursor, and using AI while keeping engineering judgment in human hands.

</details>

立即在 [YouTube](https://youtu.be/x6WqD4qHxSc)、[Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199) 和 [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD) 上收听和观看。本期节目的文字实录位于本页顶部，时间戳位于底部。

<details><summary>Original English</summary>

Listen and watch now on [YouTube](https://youtu.be/x6WqD4qHxSc), [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199), and [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD). See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

</details>

### 本期节目由以下赞助商提供支持（Brought to You by）

![](https://substackcdn.com/image/fetch/$s_!AlJu!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8e3d3c6f-6a37-411e-aa1a-dfcefc979af3_1600x140.png)

• [turbopuffer](http://turbopuffer.com/pragmatic) – tpuf 工程团队正在从第一性原理出发，彻底重新设计他们的存储架构。而且他们把整个过程都记录了下来！他们取得了惊人的进展；快来看看：[turbopuffer.com/v3](http://turbopuffer.com/v3)

<details><summary>Original English</summary>

• [turbopuffer](http://turbopuffer.com/pragmatic) – The tpuf eng team is completely redesigning their storage architecture from first principles. And they’re documenting all of it! They made epic progress; take a look: [turbopuffer.com/v3](http://turbopuffer.com/v3)

</details>

• [Antithesis](https://antithesis.com/pragmatic) – 放心让 AI agent 处理关键系统，无需担心正确性。Antithesis 会在恶劣环境中运行你的完整系统，分析其行为，并完美复现每一个问题。[了解更多](https://antithesis.com/pragmatic)

<details><summary>Original English</summary>

• [Antithesis](https://antithesis.com/pragmatic) – use AI agents to work on critical systems without worrying about correctness. Antithesis runs your complete system in a hostile environment, analyzes its behavior, and reproduces every issue perfectly. [Learn more](https://antithesis.com/pragmatic)

</details>

• [Entire](https://entire.io/pragmatic) – Entire [推出了](https://entire.com/about?utm_source=pragmatic#code-hosting)自己的 Git 托管平台，发布了 [Continuous Memory](https://entire.com/about?utm_source=pragmatic#continuous-memory)，并重新发明了 pull request（称为 [Trails](https://entire.com/about?utm_source=pragmatic#trails)）。当 agent 在根据反馈迭代并不断推送新改动时，Trails 是一种自然得多的工作流——而且你对改动何时准备好合并拥有更多的上下文和控制权。[去看看吧](https://entire.com/pragmatic)

<details><summary>Original English</summary>

• [Entire](https://entire.io/pragmatic) – Entire [launched](https://entire.com/about?utm_source=pragmatic#code-hosting) its own Git forge, shipped [Continuous Memory](https://entire.com/about?utm_source=pragmatic#continuous-memory), and reinvented the pull request (called [Trails](https://entire.com/about?utm_source=pragmatic#trails)). Trails are a much more natural workflow when agents keep pushing new changes, after iterating on feedback – and you have more context and control on when a change is ready to merge. [Check it out](https://entire.com/pragmatic)

</details>

[![](https://substackcdn.com/image/fetch/$s_!Patg!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc2711f84-e939-4315-a4b4-4462f1e45735_2360x1338.png)](https://substackcdn.com/image/fetch/$s_!Patg!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc2711f84-e939-4315-a4b4-4462f1e45735_2360x1338.png)

面向 agentic 开发的重新构想的 pull request 概念：Entire 将其称为“[Trails](https://entire.com/about?utm_source=pragmatic#trails)”

<details><summary>Original English</summary>

The reimagined concept of the pull request for agentic development: Entire calls them ‘[Trails](https://entire.com/about?utm_source=pragmatic#trails)’

</details>

### 本期内容（In this episode）

在 Slack 和 GitHub 这样的公司，扩展大型热门产品需要做些什么？

<details><summary>Original English</summary>

What is involved in scaling up large, popular products at places like Slack and GitHub?

</details>

我们从首席工程师、[《](https://www.oreilly.com/library/view/refactoring-at-scale/9781492075523/)[Refactoring at Scale: Regaining Control of Your Codebase](https://www.oreilly.com/library/view/refactoring-at-scale/9781492075523/)》的作者 [Maude Lemaire](https://www.linkedin.com/in/lemairemaude) 那里获得了内部视角。她在 Slack 工作了近八年，领导后端性能基础设施团队，之后加入 GitHub 解决数据库扩展挑战。最近，她在 Cursor 致力于提升性能——包括首字延迟（time to first token）。

<details><summary>Original English</summary>

We get an insider’s view on this from [Maude Lemaire](https://www.linkedin.com/in/lemairemaude), a principal engineer and author of [‘](https://www.oreilly.com/library/view/refactoring-at-scale/9781492075523/)[Refactoring at Scale: Regaining Control of Your Codebase](https://www.oreilly.com/library/view/refactoring-at-scale/9781492075523/).’ She spent nearly eight years at Slack, where she led the backend performance infrastructure team, before joining GitHub to tackle database scaling challenges. Most recently, she worked on improving performance at Cursor – including time to first token.

</details>

在本期《The Pragmatic Engineer》中，Maude 和我深入探讨了扩展全球一些最大型软件产品的挑战。我们探讨了 Slack 如何应对不断增长的企业客户数量，它如何演进负载测试方法，以及 Maude 在扩展 Slack 基础设施近八年期间学到的经验教训。

<details><summary>Original English</summary>

In this episode of The Pragmatic Engineer, Maude and I dig into the challenges of scaling some of the world’s largest software products. We explore how Slack handled growing numbers of enterprise customers, how it evolved its approach to load testing, and the lessons Maude learned during nearly eight years of scaling Slack’s infrastructure.

</details>

她还告诉我们 2024 年 Copilot 刚起飞时加入 GitHub 是什么感觉，处理 GitHub 庞大的 Rails 单体应用的挑战，以及 Maude 如何在工作中使用 AI——同时将判断和决策牢牢掌握在自己手中。

<details><summary>Original English</summary>

She also tells us what it was like joining GitHub in 2024 when Copilot was taking off, the challenges of working with GitHub’s gigantic Rails monolith, and how Maude uses AI in her work – while keeping judgment calls and decision-making firmly in her own hands.

</details>

### 与 Maude 对话的核心要点（Takeaways from the conversation with Maude）

<https://www.youtube.com/watch?v=x6WqD4qHxSc>

以下是我们讨论中的八个有趣观点：

<details><summary>Original English</summary>

Here are eight interesting points from our discussion:

</details>

1. 即使没有竞争，性能也应该重要。2015 年，由于网站上的一张高分辨率首图，Rent the Runway 的主页完全加载最多需要 10 秒。Maude 被告知这不是问题，因为没有竞争对手需要担心。她不这么认为：“最好的竞争是与自己的竞争，知道自己可以做得更好，知道自己可以带来更好的体验，”她说。Maude 没有征求许可，就花了一些空闲时间加快了网站速度，因为这是正确的决定。

<details><summary>Original English</summary>

1. Performance should matter even if there’s no competition. In 2015, the homepage of Rent the Runway took up to 10 seconds to fully load due to a high-resolution hero image on the site. Maude was told it wasn’t an issue because there were no competitors to worry about. She thought differently: “The best competition is competition with yourself, knowing that you can do better, knowing that you can drive a better experience, ” she said. Maude spent some free time on speeding up the website without asking for permission to do so because it was the right call.

</details>

2. Slack 将自定义表情符号限制为 23 个，以避免惊群效应。这里有一个[惊群效应](https://en.wikipedia.org/wiki/Thundering_herd_problem)的例子：一个有 10 万名成员的 Slack 频道的 CEO 发布了一条消息：“周五全体放假！”作为回应，人们开始发送自定义表情符号——几百个。问题是，每一个自定义表情符号都必须扇出（fan out）给所有 10 万名用户。10 个自定义表情符号就是 100 万次扇出，100 个就是 1000 万次；网络负载非常巨大！Slack 将自定义表情符号限制为 23 个，以避免这个问题。实际上，少了第 24 个自定义表情符号也不会有人想念。

<details><summary>Original English</summary>

2. Slack limits custom emojis to 23 to avoid thundering herds. Here’s an example of a [thundering herd](https://en.wikipedia.org/wiki/Thundering_herd_problem): the CEO of a 100,000-member Slack channel posts “everyone gets Friday off!” In response, people start posting custom emojis – hundreds of them. The problem is that every single custom emoji has to fan out to all 100,000 users. With 10 custom emojis, that’s 1,000,000 fan-outs, with 100 it’s 10,000,000; a lot of network load! Slack limits custom emojis to 23 to avoid this problem. In reality, the absent 24th custom emoji is not missed.

</details>

3. 事件洪泛可能会拖垮 Slack 重度用户的机器。事件洪泛是惊群效应的表亲：当单个客户端被通过其自身 WebSocket 传入的事件淹没时，就会发生这种情况。例如，当一名 IT 员工登录了许多繁忙的频道，而这些频道都收到了“周五全体放假！”的消息——以及所有相关的自定义表情符号和消息。这位“重度用户”会突然收到大量没有去重的消息，机器就会不堪重负。

<details><summary>Original English</summary>

3. Event floods can cripple the machines of Slack’s power users. Event floods are the cousin of thundering herds: they occur when a single client is overwhelmed by events coming through its own WebSocket. For example, when an IT worker is logged into lots of busy channels and they all receive the “everyone gets Friday off!” message – along with all the associated custom emojis and messages. This “power user” gets a sudden influx of messages with no deduplication and they struggle.

</details>

4. 用简单的方法对 50 万个 WebSocket 连接进行负载测试，每次运行需要花费 15 万美元。一位拥有 50 万用户的新客户即将签约 Slack，Maude 需要运行负载测试以确认服务能够承受负载。最初，她计划启动无头 Chrome 实例——每个实例运行一个 Slack 会话，每台实例每五小时会话的费用为 0.37 美元。总价会贵得离谱。相反，Maude 构建了一个名为 [Koi Pond](https://slack.engineering/load-testing-with-koi-pond/) 的工具，用 Go 编写，用于启动精简版的 Slack（“Koi”）来建立 WebSocket 连接。

<details><summary>Original English</summary>

4. Load testing 500,000 WebSocket connections the simple way would have cost $150,000 per run. A new customer with 500,000 users was about to sign up to Slack, and Maude needed to run a load test to confirm the service could handle the load. Initially, she planned to spin up headless Chrome instances – each instance running a Slack session, and that would have cost $0.37 per five-hour session, per instance. The total price would’ve been crazily expensive. Instead, Maude built a tool called [Koi Pond](https://slack.engineering/load-testing-with-koi-pond/) that spins up slimmed-down versions of Slack (‘Koi’), written in Go to establish the WebSocket connections.

</details>

5. Active Record 的缺点：数据库负载过高！GitHub 过去是一个 Ruby on Rails 单体应用，使用 [Active Record](https://guides.rubyonrails.org/active_record_basics.html) 作为数据库抽象层。这导致了意想不到的负载：GitHub 的主页在大多数重新加载时都会从数据库获取实时数据，加载主页通常会跨三个数据库集群触发 100 条 SQL 查询。这向 Maude 揭示了像 Active Record 这样的抽象的缺点：当开发者使用它时，他们不知道也不关心自己在为正在开发的功能获取数据时，无意中给数据库增加了多少额外负载。

<details><summary>Original English</summary>

5. Active Record downside: too much database load! GitHub used to be a Ruby on Rails monolith, which used [Active Record](https://guides.rubyonrails.org/active_record_basics.html) as a database abstraction layer. This caused unexpected load: GitHub’s home page fetched live data from the database for most reloads, and loading the home page regularly triggered 100 SQL queries across three database clusters. This revealed a downside of abstractions like Active Record to Maude: when devs used it, they didn’t know or care about the additional load they unwittingly placed on the database while fetching data for whatever they were working on.

</details>

6. 由于分散查询（scatter query）问题，GitHub 无法添加超过 16 个数据库分片。分散查询是指没有主键（分片键）的查询，它需要在所有[分片实例](https://en.wikipedia.org/wiki/Shard_%28database_architecture%29)上运行。但分片越多，这类查询就越慢。

<details><summary>Original English</summary>

6. GitHub could not add more than 16 database shards because of scatter query problems. A scatter query is one without a primary key (a sharding key), and it needs to be run across all [shard instances](https://en.wikipedia.org/wiki/Shard_%28database_architecture%29). But more shards make such queries slower.

</details>

当年在 GitHub，许多通过 Active Record 发出的查询（其中很多在主页上）都是分散查询。这个限制阻止了 GitHub 添加超过 16 个分片。我觉得这个细节非常迷人：它说明了为什么一个对开发者友好的抽象（Active Record）实际上可能在基础设施层面造成严重痛苦！

<details><summary>Original English</summary>

Back in the day at GitHub, lots of queries made through Active Record (many on the homepage) were scatter queries. This limitation prevented GitHub from adding more than 16 shards. I find this detail fascinating: it shows why a developer-friendly abstraction (Active Record) can actually cause severe pain at the infra level!

</details>

7. 对于平台工作，Maude 会亲自验证她从 LLM 获得的每一项内容。在做基础性工作时，Maude 非常注重验证 LLM 的输出，因为她相信宏伟的建筑只能建立在稳固的基础之上。将“基础性”和“非基础性”工作分开，以便对前者（最关键的类型）给予更多关注，这是一个很有趣的方法。

<details><summary>Original English</summary>

7. For platform work, Maude personally verifies everything she gets from an LLM. When doing foundational work, Maude pays close attention to verifying the output of LLMs because she believes that ambitious structures can only be built on stable foundations. It’s an interesting approach to separate “foundational” and “non-foundational” work in order to give more attention to the former, most critical, type.

</details>

8. 平台工程师和产品工程师应该更多地轮岗。Maude 共事过的最好的平台工程师，都是那些曾多次重新实现类似功能、对重复性繁琐工作感到厌倦，于是构建工具一劳永逸地消除它们的产品工程师。但当平台工程师与产品开发脱节、远离工程师使用产品的体验时，问题就会出现。为了解决这个问题，Maude 建议实行轮岗周期：让平台工程师加入产品团队去构建功能，让产品工程师加入平台团队。

<details><summary>Original English</summary>

8. Platform and product engineers should rotate more. The best platform engineers Maude has worked with are product engineers who reimplemented similar features a few times, grew frustrated with the repetitive toil, and so built tools to remove it once and for all. But an issue arises when platform engineers become detached from product development and drift away from engineers’ experience of using the product. To remedy this, Maude suggests rotation cycles where a platform engineer joins a product team to build a feature, and a product engineer joins the platform team.

</details>

### 与本期节目相关的《The Pragmatic Engineer》深度文章（The Pragmatic Engineer deepdives relevant for this episode）

• [真实世界的工程挑战：构建 Cursor](https://newsletter.pragmaticengineer.com/p/cursor)

<details><summary>Original English</summary>

• [Real-world engineering challenges: building Cursor](https://newsletter.pragmaticengineer.com/p/cursor)

</details>

• [用“餐巾纸数学”突破软件工程极限](https://newsletter.pragmaticengineer.com/p/pushing-software-engineering-limits)

<details><summary>Original English</summary>

• [Pushing software engineering limits with “napkin math”](https://newsletter.pragmaticengineer.com/p/pushing-software-engineering-limits)

</details>

• [代码审查正在发生什么变化？](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)

<details><summary>Original English</summary>

• [What is happening with code reviews?](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)

</details>

• [为什么大规模下的可靠性很难：基础设施故障的经验教训](https://newsletter.pragmaticengineer.com/p/why-reliability-is-hard-at-scale)

<details><summary>Original English</summary>

• [Why reliability is hard at scale: learnings from infrastructure outages](https://newsletter.pragmaticengineer.com/p/why-reliability-is-hard-at-scale)

</details>

• [什么是可靠性工程？](https://newsletter.pragmaticengineer.com/p/reliability-engineering)

<details><summary>Original English</summary>

• [What is Reliability Engineering?](https://newsletter.pragmaticengineer.com/p/reliability-engineering)

</details>

• [做得好的迁移](https://newsletter.pragmaticengineer.com/p/migrations)

<details><summary>Original English</summary>

• [Migrations Done Well](https://newsletter.pragmaticengineer.com/p/migrations)

</details>

• [发布到生产环境](https://newsletter.pragmaticengineer.com/p/shipping-to-production)

<details><summary>Original English</summary>

• [Shipping to Production](https://newsletter.pragmaticengineer.com/p/shipping-to-production)

</details>

• [Uber 的平台与项目团队拆分](https://newsletter.pragmaticengineer.com/p/program-platform-split-uber)

<details><summary>Original English</summary>

• [The Platform and Program Split at Uber](https://newsletter.pragmaticengineer.com/p/program-platform-split-uber)

</details>

• [GitHub 的现在、过去和未来](https://newsletter.pragmaticengineer.com/p/github)

<details><summary>Original English</summary>

• [The present, past and future of GitHub](https://newsletter.pragmaticengineer.com/p/github)

</details>

• [为什么高性能代码很重要（但却被广泛忽视），与 Casey Muratori 对谈](https://newsletter.pragmaticengineer.com/p/why-performant-code-matters-but-gets)

<details><summary>Original English</summary>

• [Why performant code matters (but gets widely ignored), with Casey Muratori](https://newsletter.pragmaticengineer.com/p/why-performant-code-matters-but-gets)

</details>

• [与 Martin Kleppmann 探讨《数据密集型应用系统设计》](https://newsletter.pragmaticengineer.com/p/designing-data-intensive-applications)

<details><summary>Original English</summary>

• [Designing Data-intensive Applications with Martin Kleppmann](https://newsletter.pragmaticengineer.com/p/designing-data-intensive-applications)

</details>

### 时间戳（Timestamps）

[00:00](https://www.youtube.com/watch?v=x6WqD4qHxSc) 开场

<details><summary>Original English</summary>

[00:00](https://www.youtube.com/watch?v=x6WqD4qHxSc) Intro

</details>

[03:15](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=195s) 早年经历与走上软件工程之路

<details><summary>Original English</summary>

[03:15](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=195s) Early years and path to software engineering

</details>

[07:32](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=452s) 在 Rent the Runway 的第一份工作

<details><summary>Original English</summary>

[07:32](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=452s) First job at Rent the Runway

</details>

[09:17](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=557s) HipChat 数据泄露事件

<details><summary>Original English</summary>

[09:17](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=557s) The HipChat data leak

</details>

[10:54](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=654s) 加入 Slack 以及扩展的挑战

<details><summary>Original English</summary>

[10:54](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=654s) Joining Slack and the challenges of scaling

</details>

[26:30](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=1590s&pp=0gcJCWMAwfN6Pr3D) 负载测试与惊群效应

<details><summary>Original English</summary>

[26:30](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=1590s&pp=0gcJCWMAwfN6Pr3D) Load testing and thundering herds

</details>

[32:29](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=1949s) 事件洪泛

<details><summary>Original English</summary>

[32:29](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=1949s) Event floods

</details>

[38:30](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=2310s) Slack 负载测试的演进

<details><summary>Original English</summary>

[38:30](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=2310s) Evolving load testing at Slack

</details>

[48:38](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=2918s) 2024 年加入 GitHub

<details><summary>Original English</summary>

[48:38](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=2918s) Joining GitHub in 2024

</details>

[56:52](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=3412s) Rails 单体应用的挑战

<details><summary>Original English</summary>

[56:52](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=3412s) The challenges of the Rails monolith

</details>

[1:02:26](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=3746s) Maude 如何使用 AI

<details><summary>Original English</summary>

[1:02:26](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=3746s) How Maude uses AI

</details>

[1:12:40](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=4360s) 给对产品/平台工作感兴趣的工程师的建议

<details><summary>Original English</summary>

[1:12:40](https://www.youtube.com/watch?v=x6WqD4qHxSc&t=4360s) Advice for engineers interested in product/platform work

</details>

### 参考资料（References）

在哪里可以找到 Maude Lemaire：

<details><summary>Original English</summary>

Where to find Maude Lemaire:

</details>

• X: [https://x.com/QcMaude](https://x.com/QcMaude)

• LinkedIn: [https://www.linkedin.com/in/lemairemaude](https://www.linkedin.com/in/lemairemaude)

• 网站：[https://maudethecodetoad.com](https://maudethecodetoad.com/)

<details><summary>Original English</summary>

• Website: [https://maudethecodetoad.com](https://maudethecodetoad.com/)

</details>

节目中提到的内容：

<details><summary>Original English</summary>

Mentions during the episode:

</details>

• The Manager’s Path: A Guide for Tech Leaders Navigating Growth and Change: [https://www.amazon.com/dp/1491973897](https://www.amazon.com/dp/1491973897)

• Building Koi Pond: Simulating Millions of Slack Clients：[Strange Loop](https://www.thestrangeloop.com/2023/building-koi-pond-simulating-millions-of-slack-clients.html)、[LeadDev](https://leaddev.com/technical-direction/building-koi-pond-simulating-millions-slack-clients)、[演示文稿 PDF](https://leaddev.com/wp-content/uploads/2022/12/Building-Koi-Pond-Simulating-Millions-of-Slack-Users.pdf)

<details><summary>Original English</summary>

• Building Koi Pond: Simulating Millions of Slack Clients: [Strange Loop](https://www.thestrangeloop.com/2023/building-koi-pond-simulating-millions-of-slack-clients.html), [LeadDev](https://leaddev.com/technical-direction/building-koi-pond-simulating-millions-slack-clients), [Presentation PDF](https://leaddev.com/wp-content/uploads/2022/12/Building-Koi-Pond-Simulating-Millions-of-Slack-Users.pdf)

</details>

• 使用 Koi Pond 进行负载测试：[https://slack.engineering/load-testing-with-koi-pond/](https://slack.engineering/load-testing-with-koi-pond/)

<details><summary>Original English</summary>

• Load Testing with Koi Pond: [https://slack.engineering/load-testing-with-koi-pond/](https://slack.engineering/load-testing-with-koi-pond/)

</details>

• 惊群效应（Thundering herd problem）：[https://en.wikipedia.org/wiki/Thundering_herd_problem](https://en.wikipedia.org/wiki/Thundering_herd_problem)

<details><summary>Original English</summary>

• Thundering herd problem: [https://en.wikipedia.org/wiki/Thundering_herd_problem](https://en.wikipedia.org/wiki/Thundering_herd_problem)

</details>

• Flamework: [https://github.com/exflickr/flamework](https://github.com/exflickr/flamework)

• Vitess: [https://vitess.io/](https://vitess.io/)

• Prisma: [https://www.prisma.io/](https://www.prisma.io/)

• Uchat: [https://www.uber.com/us/en/blog/uchat/](https://www.uber.com/us/en/blog/uchat/)

• Mattermost: [https://mattermost.com/](https://mattermost.com/)

• Rent the Runway: [https://www.renttherunway.com/](https://www.renttherunway.com/)

• 2038 年问题：[https://en.wikipedia.org/wiki/Year_2038_problem](https://en.wikipedia.org/wiki/Year_2038_problem)

<details><summary>Original English</summary>

• Year 2038 problem: [https://en.wikipedia.org/wiki/Year_2038_problem](https://en.wikipedia.org/wiki/Year_2038_problem)

</details>

• HipChat: [https://en.wikipedia.org/wiki/HipChat](https://en.wikipedia.org/wiki/HipChat)

• 大规模重构：重新掌控你的代码库：[https://www.oreilly.com/library/view/refactoring-at-scale/9781492075523](https://www.oreilly.com/library/view/refactoring-at-scale/9781492075523)

<details><summary>Original English</summary>

• Refactoring at Scale: Regaining control of your codebase: [https://www.oreilly.com/library/view/refactoring-at-scale/9781492075523](https://www.oreilly.com/library/view/refactoring-at-scale/9781492075523)

</details>

• X 上关于构建 uChat 的讨论串：

<details><summary>Original English</summary>

• Thread about building uChat on X:

</details>

[![X avatar for @GergelyOrosz](https://substackcdn.com/image/fetch/$s_!iuo8!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F673095429748350976%2Fei5eeouV.png)  Gergely Orosz@GergelyOrosz       哦，HipChat 甚至在更早之前就在 Uber 崩溃过（顺便说一句，Atlassian 真的把 HipChat 搞砸了——它本可以成为今天的 Slack，当时势头正盛！结果它就……死了，Atlassian 彻底关停了它）       ![X avatar for @benjaminbooth](https://substackcdn.com/image/fetch/$s_!sSjD!,w_20,h_20,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1391859107204902916%2Fzw423dgj.jpg)  Benjamin Booth @benjaminbooth  @GergelyOrosz 到 10 月时，我们离任何可发布的东西都还差得远。别提安全性、上 App Store、测试之类的了。万圣节过去是、现在可能仍然是 Uber 的关键之夜，因为会有醉酒狂欢的人群。再一次，由于 HipChat 不可用，Uber 遭遇了代价高昂的故障。我们的重点是 2017 年跨年夜。    2026年3月14日 下午3:26 · 1.07万次查看    1 条回复 · 28 个赞](https://x.com/GergelyOrosz/status/2032840848979755012)

<details><summary>Original English</summary>

[![X avatar for @GergelyOrosz](https://substackcdn.com/image/fetch/$s_!iuo8!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F673095429748350976%2Fei5eeouV.png)  Gergely Orosz@GergelyOrosz       Oh, HipChat broke down for Uber even before (Atlassian btw really fumbled HipChat - it could have become what Slack is today, it had the momentum! And then it just... died, and Atlassian retired it for good)       ![X avatar for @benjaminbooth](https://substackcdn.com/image/fetch/$s_!sSjD!,w_20,h_20,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1391859107204902916%2Fzw423dgj.jpg)  Benjamin Booth @benjaminbooth  @GergelyOrosz By Oct, we weren’t close to anything releasable. Forget secure, on the App Store, tested, etc. Halloween was and may still be a critical night for Uber, due the drunken revelree. Again, Uber had expensive outages exacerbated by unavailable HipChat. 2017 NYE was our focus.    3:26 PM · Mar 14, 2026 · 10.7K Views    1 Reply · 28 Likes](https://x.com/GergelyOrosz/status/2032840848979755012)

</details>

• Cal Henderson 的 X：[https://x.com/iamcal](https://x.com/iamcal)

<details><summary>Original English</summary>

• Cal Henderson on X: [https://x.com/iamcal](https://x.com/iamcal)

</details>

• GitHub: [https://github.com](https://github.com/)

• GitHub 的现在、过去与未来：[https://newsletter.pragmaticengineer.com/p/github](https://newsletter.pragmaticengineer.com/p/github)

<details><summary>Original English</summary>

• The present, past and future of GitHub: [https://newsletter.pragmaticengineer.com/p/github](https://newsletter.pragmaticengineer.com/p/github)

</details>

• Azure: [https://azure.microsoft.com](https://azure.microsoft.com/)

• Cursor: [https://cursor.com](https://cursor.com/)

• 真实世界的工程挑战：构建 Cursor：[https://newsletter.pragmaticengineer.com/p/cursor](https://newsletter.pragmaticengineer.com/p/cursor)

<details><summary>Original English</summary>

• Real-world engineering challenges: building Cursor: [https://newsletter.pragmaticengineer.com/p/cursor](https://newsletter.pragmaticengineer.com/p/cursor)

</details>

—

制作与营销：[Pen Name](https://penname.co/)。

<details><summary>Original English</summary>

Production and marketing by [Pen Name](https://penname.co/).

</details>