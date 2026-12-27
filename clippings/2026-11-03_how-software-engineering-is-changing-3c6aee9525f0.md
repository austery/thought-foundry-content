---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/how-software-engineering-is-changing
web_feed:
  articleId: cmxn9akn8000gxvyes8cijx8d
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/how-software-engineering-is-changing
  sourceUrl: https://newsletter.pragmaticengineer.com/p/how-software-engineering-is-changing
speaker: The Pragmatic Engineer
title: 软件工程正在如何变化：两个时代的故事
original_title: 'How software engineering is changing: a tale of two eras'
date: '2026-11-03'
summary: 文章通过对比作者在AI时代前（PostHog）与AI原生初创公司（Tano）的工作数据，展示了AI编程代理如何使软件工程师的PR产出量增加约11倍。这种变化消除了沟通成本和人工代码审查等传统约束，但也带来了上下文切换、认知过载、团队共享知识缺失等新挑战。结论指出，AI是初创公司速度的倍增器，但成功的关键在于建立鼓励实验、适应新约束并优化工作文化的工程体系。
area: tech-engineering
category: ai-application
tags:
  - ai-agents
  - software-engineering
  - productivity
  - code-review
  - startup-culture
people:
  - Neil Kakkar
  - Gergely Orosz
companies_orgs:
  - Tano
  - PostHog
  - Bloomberg
  - Anthropic
products_models:
  - Claude Code Desktop
  - Claude Max
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

我们曾举办征文挑战，邀请读者写下软件构建方式的变化。许多读者踊跃参与，今天我们从众多优秀投稿中分享优胜作品。

<details><summary>Original English</summary>

We invited readers to write about how building software changed, in an essay challenge. Many of you took part, and today we’re sharing the winning piece from a strong set of entries

</details>

开始之前：我这周在旧金山，以下线下活动还有少量余票（需注册）：

<details><summary>Original English</summary>

Before we start: I’m in San Francisco this week and there are a few remaining spots for these live events (registration required):

</details>

周三（11 月 4 日）：在标志性的 SFJAZZ Center 举办 [The Pragmatic Engineer Unplugged](https://luma.com/pragmatic-engineer-unplugged)。嘉宾包括 Diogo Almeida（Jev 的创建者兼 ChatGPT 的共同发明者），以及 Bryan Cantrill（Oxide 的联合创始人兼 CTO）。

<details><summary>Original English</summary>

Wednesday (4 Nov): [The Pragmatic Engineer Unplugged](https://luma.com/pragmatic-engineer-unplugged) at the iconic SFJAZZ Center. With Diogo Almeida (creator of Jev & co-inventor of ChatGPT), and Bryan Cantrill (cofounder and CTO of Oxide).

</details>

周四（11 月 5 日）：在 The Howard SF 举办 [System Update](https://luma.com/systemupdate)。嘉宾包括 Karri Saarinen（Linear）、Kath Korevec（OpenAI）、David Cramer（Sentry）和 Adam Rogal（DoorDash）。

<details><summary>Original English</summary>

Thursday (5 Nov): [System Update](https://luma.com/systemupdate) at The Howard SF. With Karri Saarinen (Linear), Kath Korevec (OpenAI), David Cramer (Sentry) and Adam Rogal (DoorDash)

</details>

另外，本周四将暂停发布一期 The Pulse。下周恢复正常排期！

<details><summary>Original English</summary>

Also, this week there will be no issue of The Pulse on Thursday. Regular scheduling returns next week!

</details>

今年 9 月，在 The Pragmatic Engineer [成立五周年](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-five-years)之际，我[宣布](https://blog.pragmaticengineer.com/how-software-engineering-is-changing-an-essay-challenge/)了一项征文挑战，邀请读者分享科技职场和我们项目中的变化，我们最喜欢的文章将获得 10,000 美元大奖。

<details><summary>Original English</summary>

In September, when The Pragmatic Engineer [turned five](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-five-years), I [announced](https://blog.pragmaticengineer.com/how-software-engineering-is-changing-an-essay-challenge/) an essay challenge, inviting readers to write about how things have changed in tech workplaces and in our projects, for the chance to win a grand prize of $10,000 awarded to our favorite article.

</details>

我们共收到 125 篇投稿，涵盖了广泛的观点和经历。非常感谢每一位参与者。在今天的期刊中，我们全文刊登优胜作品。

<details><summary>Original English</summary>

We received 125 submissions, covering a wide range of viewpoints and experiences. Many thanks to everyone who took part. In today’s issue, we publish the winning piece in full.

</details>

恭喜软件工程师 [Neil Kakkar](https://neilkakkar.com/)！我们非常赞赏 Neil 收集了大量关于自己产出如何随时间变化的数据。Neil 是一位常驻伦敦的开发者，拥有九年专业经验；他曾在 Google 实习，并先后在 Bloomberg、PostHog 和 Tano 担任软件工程师。他的上一家公司 PostHog 是一个开源项目，这无疑有助于收集历史数据。

<details><summary>Original English</summary>

Congratulations to software engineer [Neil Kakkar](https://neilkakkar.com/)! We appreciate the sheer volume of data that Neil has collected about how his own output has changed over time. Neil is a dev based in London, with nine years of professional experience; he has interned at Google, and been a software engineer at Bloomberg, Posthog, and Tano. His previous workplace, PostHog, is an open source project, which must’ve been useful for gathering historic data.

</details>

在后续期刊中，我们将重点介绍入围文章，并附上那些以扎实付出和有趣思考打动我们的作品链接。

<details><summary>Original English</summary>

In a follow-up issue, we’ll highlight runner-up essays, and link to the ones that impressed us for the effort on show and interesting thoughts.

</details>

接下来，交给 Neil。他探讨的内容包括：

<details><summary>Original English</summary>

With that, it’s over to Neil. He covers:

</details>

交付的两个时代。直到去年，他每月合并的 pull request（PR）在 8 到 20 个之间。但自从加入一家 AI 原生初创公司后，Neil 现在每月交付 200 多个 PR，大约增长了十倍。

<details><summary>Original English</summary>

Two eras of shipping. Until last year, he was merging between eight and 20 pull requests (PRs) per month. But since joining an AI-native startup, Neil now ships 200+ PRs per month, approximately a tenfold increase.

</details>

消失的旧约束。不再有沟通开销或代码审查。代价是：行动更快，也会弄坏东西。

<details><summary>Original English</summary>

Old constraints that disappeared. No more communications overhead or code reviews. The tradeoff: moving faster and breaking things.

</details>

出现的新约束。过多的上下文切换（反复折腾）、丢失共享上下文、更难把控节奏、对设计的关注减少，以及担心 AI 套餐额度限制。

<details><summary>Original English</summary>

New constraints that appeared. Too much context switching (thrashing), losing shared context, pacing yourself is harder, less focus on design, and worries about AI plan limits.

</details>

AI 如何改变软件工程。每个人都需要接受 AI 才能在工作中获益，鼓励实验能带来不同，而且许多现有技术和流程会在这种变化下崩溃。

<details><summary>Original English</summary>

How AI is changing software engineering. Everyone needs to be onboard with AI to get the benefits at work, encouraging experimentation makes a difference, and many existing technologies and processes crack under the change.

</details>

过去八个月，我一直在一家 AI 原生初创公司工作。加入 [Tano](https://www.tano.ai/pragmatic) 之前，我在 [PostHog](https://posthog.com/) 待了四年，那是一家前 AI 时代节奏很快的初创公司；而我的职业生涯始于大型金融科技私企 [Bloomberg](https://www.bloomberg.com/uk)，在那里工作了三年。这三家公司各不相同：Bloomberg 规模庞大，有 20,000 名员工和非常明确的流程。PostHog 规模较小，我加入时约有 10 人，现在有 200 人。在 Tano，我是第一位工程师，现在我们总共有约 10 人。

<details><summary>Original English</summary>

I’ve been working at an AI native startup for the past eight months. Before joining [Tano](https://www.tano.ai/pragmatic), I was at [PostHog](https://posthog.com/) for four years, a fast moving pre-AI startup, and started my career at [Bloomberg](https://www.bloomberg.com/uk), a big fintech private company, where I spent three years. All three workplaces are different: Bloomberg is huge, with 20,000 people and very defined processes. PostHog is smaller, at around 10 people when I joined, and now at 200. At Tano, I was the first engineer and we’re now around 10 people in total.

</details>

在每一份工作中，我都看到了速度和文化带来的巨大差异，以及最近文化需要如何改变才能跟上 AI 的步伐。

<details><summary>Original English</summary>

In each job, I’ve seen what a difference speed and culture make, and more recently, how culture needs to change to keep up with AI.

</details>

为了支撑这些观点，我使用了我在 PostHog 和 Tano 工作的深入统计数据，也有一些来自 Bloomberg 的非常粗略的数字。到目前为止，我在 Tano 写的代码和提交的 PR 远多于在 PostHog 时，这很大程度上要归功于 AI，而推动这一转变的是工程文化。

<details><summary>Original English</summary>

To back things up, I use in-depth stats about my work at PostHog and Tano. I also have some very rough numbers from Bloomberg. By far, I’ve written more code and made a lot more PRs at Tano than I did at PostHog, and a major part of this is down to AI. Facilitating the shift is engineering culture.

</details>

在深入之前先说明一点：PostHog 的统计数据来自前 AI 时代。我一直在关注他们的发展，PostHog 现在对 AI 的投入已经非常彻底，产出也在显著增长。在本文中，我将其视为优秀工程工作的“前 AI 基准”。Tano 则是一家在 AI agent 出现后创立、节奏飞快的 AI 原生初创公司。

<details><summary>Original English</summary>

One disclaimer before we get into it: the PostHog stats are from pre-AI. I’ve been following their journey, and PostHog is as “AI-pilled” as it gets now, and output is increasing significantly. In this article, I treat it as a ‘pre-AI baseline’ for excellent engineering work. Tano is a fast-moving AI-native startup, founded after AI agents emerged.

</details>

# 1. 交付的两个时代（1. Two eras of shipping）

先看一些原始数据。我在 Tano 交付的 PR 数量是 PostHog 的 11 倍，而在 PostHog 时是 Bloomberg 的 2.4 倍。

<details><summary>Original English</summary>

Let’s start with some raw numbers. I’m shipping 11x more PRs at Tano than at PostHog, where I shipped 2.4x as many as I did at Bloomberg.

</details>

在 Bloomberg 时我刚步入职场，所以速度不算最快；跳槽到 PostHog 让我见识了快节奏初创公司文化的真正面貌：我们被鼓励承担责任、快速交付、倾听客户意见，并尽快解决他们的问题。

<details><summary>Original English</summary>

At Bloomberg, I was just starting my career, so I wasn’t the fastest, and moving to PostHog opened my eyes to what a fast-moving startup culture really looks like: we were encouraged to take responsibility, ship things quickly, listen to customers, and solve their issues ASAP.

</details>

在 Bloomberg 和 PostHog，代码标准都很高：所有代码都必须经过同行审查，随着我成为资深工程师，我花了很大一部分时间来审查代码。

<details><summary>Original English</summary>

At Bloomberg and PostHog there was a high bar for code: everything had to be peer reviewed, and as I became senior, I spent a big chunk of my time reviewing code.

</details>

[![](https://substackcdn.com/image/fetch/$s_!N8p2!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F094d1c3e-53a2-443d-bc87-5eecbd3e3b5e_1920x566.png)](https://substackcdn.com/image/fetch/$s_!N8p2!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F094d1c3e-53a2-443d-bc87-5eecbd3e3b5e_1920x566.png)

在 Bloomberg、PostHog 和 Tano 每月合并的 pull request 数量

<details><summary>Original English</summary>

Pull requests merged per month at Bloomberg, PostHog, and Tano

</details>

[![](https://substackcdn.com/image/fetch/$s_!WYGs!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F25c874c2-9b02-4a24-9046-879cb1500023_1920x899.png)](https://substackcdn.com/image/fetch/$s_!WYGs!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F25c874c2-9b02-4a24-9046-879cb1500023_1920x899.png)

在 PostHog 和 Tano 累计合并的 pull request 数量。查看 Neil 的[交互式图表](https://neilkakkar.com/assets/html/two-eras-charts.html?card=cumulative-merged-prs)

<details><summary>Original English</summary>

Cumulative merged pull requests at PostHog and Tano. See Neil’s [interactive chart](https://neilkakkar.com/assets/html/two-eras-charts.html?card=cumulative-merged-prs)

</details>

[![](https://substackcdn.com/image/fetch/$s_!DMn2!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F63ebcb54-070a-489f-b6d4-8169ea00f1b3_1920x900.png)](https://substackcdn.com/image/fetch/$s_!DMn2!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F63ebcb54-070a-489f-b6d4-8169ea00f1b3_1920x900.png)

在 PostHog 和 Tano 每月合并的 pull request 数量。查看 Neil 的[交互式图表](https://neilkakkar.com/assets/html/two-eras-charts.html?card=merged-prs-per-month)

<details><summary>Original English</summary>

Merged pull requests per month at PostHog and Tano. See Neil’s [interactive chart](https://neilkakkar.com/assets/html/two-eras-charts.html?card=merged-prs-per-month)

</details>

PR 是一个很容易被刷的数据指标，但我并没有试图去刷数字，所以它们如实反映了所完成的工作。下面详细列出我做过的一切，以支撑这个 11 倍的 PR 倍数。

<details><summary>Original English</summary>

PRs can be an easily gamed metric, but I was not trying to game the numbers, so they’re an honest representation of the work done. Below are details of everything I worked on to justify the 11x PR multiplier.

</details>

## 我做过的工作（What I worked on）

我以全栈软件工程师的身份加入 PostHog，参与了产品的各个层面，从数据摄入管道到在 ClickHouse 上优化漏斗和留存的分析查询，将其扩展到处理十亿级以上的事件规模，并最终从零构建了实验功能产品。后来我领导了 Feature Success 团队，在那里我们构建了两个新产品：调查问卷和抢先体验功能，同时改进了实验功能和特性开关。

<details><summary>Original English</summary>

I joined PostHog as a full stack software engineer and worked across the product, from the ingestion pipeline to optimising our analytics queries for funnels and retention on Clickhouse, scaling it up to handle a billion+ events scale, and eventually building out the experimentation product from scratch. I later led the Feature Success team, where we built out two new products: surveys and early access features, while improving experimentation and feature flags.

</details>

我以创始工程师的身份加入 Tano，负责的产品广度与在 PostHog 时相似，但全部压缩到了 8 个月而不是 45 个月内。我构建了我们新的联盟营销平台，大幅提升了内容监控系统的效率，并完成了一些大型迁移，比如将整个 agent 架构迁移到具有持久记忆、更好工具和更优可观测性的新系统。

<details><summary>Original English</summary>

I joined Tano as a founding engineer and focused on a similar breadth of product as at PostHog, but all compressed into eight months instead of 45. I built out our new affiliate platform, made our content monitoring system a lot more efficient, and did some big migrations, like moving the entire agent architecture to a new system with persistent memory, better tools, and superior observability.

</details>

以下是我在两家公司完成的工作摘要：

<details><summary>Original English</summary>

Here’s a summary of work I did at both companies:

</details>

[![](https://substackcdn.com/image/fetch/$s_!JGVx!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5fca7a67-ccd1-4fc3-8e69-bb36e3bc5fa5_2200x2998.png)](https://substackcdn.com/image/fetch/$s_!JGVx!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5fca7a67-ccd1-4fc3-8e69-bb36e3bc5fa5_2200x2998.png)

我在 PostHog 四年和在 Tano 一年里做过的事情

<details><summary>Original English</summary>

Things I worked on during four years at PostHog, and one at Tano

</details>

## 我如今的工作方式（How I work today）

直到 2024 年底在 PostHog 时，AI 的应用还仅限于 Tab 补全。它非常适合自动化重复测试用例这类琐碎工作，但离如今能无需人工干预就构建整个功能的自主 agent 还差得很远。

<details><summary>Original English</summary>

At PostHog until late 2024, the extent of AI was tab completion. It was great for automating menial work like repetitive test cases, but was a long way away from today’s autonomous agents that can build an entire feature with no human input.

</details>

今年我加入 Tano 时，Claude Code Desktop 已经具备非常出色的 agent 支持，几乎不需要手把手指导就能构建出整个功能。我始终没习惯命令行界面（CLI），一直坚持使用 Claude Code Desktop。我非常喜欢它集成的浏览器，让 Claude 控制那个浏览器，而不是我自己的浏览器——否则 Claude 接管并打断我的工作会非常烦人。过去一年里，桌面版在功能上已经追上了 CLI，而且还拥有浏览器等 CLI 无法直接提供的功能。

<details><summary>Original English</summary>

When I joined Tano this year, Claude Code Desktop was already present with really good agent support, and could build out entire features with little hand-holding. I never got used to the command line interface (CLI), and stuck to Claude Code Desktop. I really like the integrated browser and let Claude control it, rather than with my own browser where it’s very annoying if Claude takes over and blocks me from working. Over the last year, the desktop version has caught up to the CLI in features, and has some, like the browser, that a CLI doesn’t directly have.

</details>

任何时候，我都在同时推进 3 到 5 件不同的事情。我一开始会过一遍计划，但大部分时间会让 agent 自己运行，直到准备好 PR 并处理完评论。然后我通过一份易于消化的 HTML 产物来查看它做了什么——我有指示让 Claude 在每个 PR 中生成它。它大概长这样：

<details><summary>Original English</summary>

At any one time, I’m working on 3-5 different things. I start by running through the plan, but mostly let the agent run until it has a PR ready and the comments addressed. Then I run through what it did via a digestible HTML artifact which Claude has instructions to generate with every PR. It looks something like this:

</details>

[![](https://substackcdn.com/image/fetch/$s_!012q!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Facd253e3-5e19-4cb0-8dba-a7dda4445cba_2048x1309.png)](https://substackcdn.com/image/fetch/$s_!012q!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Facd253e3-5e19-4cb0-8dba-a7dda4445cba_2048x1309.png)

Claude 为每个 PR 生成的 HTML 摘要

<details><summary>Original English</summary>

HTML summary that Claude generates with every PR

</details>

我的 agent 运行一次可能需要 1 到 2 个小时。这是用于端到端构建完整功能的，考虑到审查、验证和截图这一整套流程，我的 agent 通常都需要这么长时间。如果我在做需要调查大量数据、处理图像和视频，或者朝着某个目标迭代的研究任务，运行时间甚至可能更长。我还没有使用云端 agent，因为原生的 Claude agent 似乎限制太多，无法像在本地那样运行各种东西。

<details><summary>Original English</summary>

My agents can take 1-2 hours to run. This is for building a full feature, end to end, and given all of the machinery of reviews, verification, and screenshots, it usually takes my agents that long. The run can go even longer if I’m doing a research task that requires investigating a lot of data, processing of images and videos, or iterating towards a goal. I don’t yet use cloud agents because the native Claude agents seem too limited to run things as you would locally.

</details>

大公司已经投入资源构建自己的云端 agent，在那里这些集成已经就绪。这对它们来说很合理，但就我们目前的规模而言还不太划算——至少现在还不划算。

<details><summary>Original English</summary>

Larger companies have invested in building their own cloud agents where these integrations are present. It makes sense for them, but not so much at our scale – just yet.

</details>

# 2. 消失的旧约束（2. Old constraints that disappeared）

如果没有 AI，在 Tano 每月多出 11 倍的 PR 是不可能的；我不可能手写每月超过 10 万行代码，更不用说想清楚这么多事情了。此外，正常工作日的各种干扰——比如新 bug、小功能需求、紧急故障——会打断心流并降低生产力。有了 AI，这些都可以交给并行的工作线程，而不必占据我最核心的注意力。

<details><summary>Original English</summary>

Eleven times more PRs per month at Tano wouldn’t be possible without AI; I couldn’t write 100k+ lines of code a month by hand, let alone think through that many things. Furthermore, distractions during a normal work day – like new bugs, small feature requests, emergency incidents – break flow and decrease productivity. With AI, these can be passed onto a parallel work thread and not take up focus, front and centre.

</details>

除了 AI 之外，其他一切因素对这个 11 倍的提升有多大贡献？想象一下，你是一名来自 2026 年的时间旅行者，回到必须进行代码审查的前 AI 时代 PostHog，并且你是那里唯一秘密拥有未来 AI 技术的工程师。我认为你最多能获得 1 到 2 倍的生产力提升，因为瓶颈从写代码转移到了 PR 审批——而且仅限于你一个人。其他人仍然没空审查你完成的 PR，你的 PR 产出越快，审查队列就越长。

<details><summary>Original English</summary>

How much does the 11x multiplier stack because of everything else, apart from AI? Imagine visiting a pre-AI PostHog where reviews are mandatory as a time traveller from 2026, and you’re the only engineer there with secret access to AI tech from the future. At best, I think you’ll hit a 1-2x productivity gain because the bottleneck shifts from writing to PR approvals – but only for you. Others still aren’t free to review your completed PRs, and your PR output being much faster makes the review queue longer.

</details>

在交付速度提升 10 倍的 Tano，这类瓶颈以及其他瓶颈也出现了，比如与同事沟通你在做什么、审查代码，以及弄清楚下一步要构建什么。让我们来聊聊其中几个。

<details><summary>Original English</summary>

At Tano where we’re shipping 10x more, bottlenecks like this and others appear, like communicating with colleagues about what you’re doing, reviewing code, and figuring out what to build next. Let’s talk about some of these.

</details>

## 沟通开销：工程团队如何协作（Communication overhead: How engineering works together）

Tano 的工程师尽可能独立工作。我们会聚在一起讨论影响整个产品的重大架构决策，但在大多数事情上，公司给予我足够的信任，让我去做我认为最合适的事。他们也信任我，如果我不确定该怎么做，或者存在风险，我会主动提出风险并权衡利弊。

<details><summary>Original English</summary>

Engineers at Tano work as independently as possible. We come together and talk through big architecture decisions that affect the whole product, but for most things, there’s enough trust at the company that I can go do what I think is best. They also trust that if I’m not sure about what to do, or if there’s risks involved, that I’ll flag the risks and account for trade-offs.

</details>

快速行动的一个重要部分是只让一个人对某件事负责。当然，这前提是他们能自己想办法搞定并交付上线。

<details><summary>Original English</summary>

A big part of moving fast is having just one person responsible for things. Of course, this assumes that they can figure out how to do it themselves, and go ship it.

</details>

在 PostHog 构建调查问卷功能时，两名工程师和一名设计师合作，用一个月时间交付了 V1。我们三个人一起在设计、后端和前端上迭代。当我发现后端需要做某项改动时，通常意味着另一位工程师也需要在前端做相应改动。这就是沟通开销。尽管如此，工程师协作仍然比我一个人先搞定后端、再构建前端、再针对任何新约束进行迭代要快。

<details><summary>Original English</summary>

At PostHog, when building out surveys, two engineers and one designer worked together to ship V1 in a month. All three of us iterated on the design, backend, and frontend. When I discovered something that needed to change on the backend, it often meant the other engineer needed to change something on the frontend as well. This was the communication overhead. Even so, engineers who worked together went faster than I would, figuring out the backend, then building out the frontend, and then iterating over any new constraints.

</details>

现在写代码变快了，沟通开销就没什么意义了。如果想象今天要构建同样的调查问卷功能，由一个人端到端负责整个技术栈——设计、前端、后端——效率要高得多。有了 Claude Code，一位工程师完全可以做到。

<details><summary>Original English</summary>

Now that writing code is faster, a communication overhead makes little sense. If I imagine that we’d be building the same survey functionality today, it’s now a lot more efficient if one person owns the entire stack end-to-end; design, frontend, backend. With Claude Code, this is doable by one engineer.

</details>

与其他工程师讨论“未知的未知”以及我不确定的事情仍然很有价值，但如果产出基本明确，只是一个直接的功能或产品，那么我认为一个人单干更有效率。

<details><summary>Original English</summary>

There’s still value in talking about unknown unknowns and things I’m not sure about with other engineers, but where the output is mostly known and it’s a straightforward feature or product, then I think one person working solo is more effective.

</details>

## 代码审查（Code reviews）

在 Tano，代码审查是可选的。也就是说，一旦你熟悉了代码库，它就是可选的。建立信心所需的时间因人而异，取决于你上手的速度以及人工 PR 审查评论降为零的速度。我入职三周后就感觉足够自如了，但根据经验不同，这个时间可能长达八周。

<details><summary>Original English</summary>

Code reviews are optional at Tano. That is, they are optional once you have a handle on the codebase. The time to confidence is variable, depending on how quickly you can get onboarded and how quickly human PR review comments go down to zero. I felt comfortable enough three weeks after I started, but depending on experience it varies, going up to eight weeks.

</details>

我通过 Claude Code GitHub Actions 构建了一个代码审查 agent，会在每个 PR 上运行，现在它已经成为所有人代码库的标准配置，并在持续集成（CI）中运行。如果涉及高风险改动，我们还可以按需运行一个更深入、更强大的 agent。

<details><summary>Original English</summary>

I built a code review agent via Claude Code Github Actions that runs on every PR, which is now standard across the codebase for everyone and runs in continuous integration (CI). There’s also a deeper, stronger agent we can run on demand if there’s a risky change.

</details>

在大多数情况下，这个自动审查器是 PR 上唯一的审查。没有人工 PR 审查。

<details><summary>Original English</summary>

In most cases, this automated reviewer is the only review on PRs. There are no human PR reviews.

</details>

[![](https://substackcdn.com/image/fetch/$s_!VTpg!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F91ab7783-b32e-44d7-beb1-6b183a9dcce5_921x790.jpeg)](https://substackcdn.com/image/fetch/$s_!VTpg!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F91ab7783-b32e-44d7-beb1-6b183a9dcce5_921x790.jpeg)

一个 PR 代码审查示例

<details><summary>Original English</summary>

An example PR code review

</details>

有时东西会出错。例如，在一次报表更新中，我们需要处理货币的最小单位，比如美元中的美分。agent 决定将这些最小单位解析为浮点数，然后乘以 100。

<details><summary>Original English</summary>

Sometimes, things break. For example, in one reporting update, we needed to deal with minor currency units, like cents in the dollar. The agent decided to take these minor units, parse them as floats, and multiply by 100.

</details>

你看出错误了吗？

<details><summary>Original English</summary>

Do you see the mistake?

</details>

如果你做过金融系统，可能也遇到过这种情况。假设每种货币都有 100 个最小单位是个愚蠢的错误。例如，巴林第纳尔的最小单位是费尔斯（fulūs），1 第纳尔等于 1,000 费尔斯。但生成的代码假设它是 100，这导致了问题！

<details><summary>Original English</summary>

If you’ve worked with financial systems, you’ve probably been here. It’s a dumb mistake to assume every currency has 100 minor units. For example, the minor unit of the Bahraini dinar is the fulūs, and one dinar is 1,000 fulūs. But the generated code assumed it was 100 and this caused issues!

</details>

而且，我们已经有了一个处理所有货币计算的工具函数，人工审查者肯定会发现生成的代码没有使用它。

<details><summary>Original English</summary>

Plus, we already had a utility to handle all currency calculations and a human reviewer would have caught the generated code not using it.

</details>

我们愿意在“自动 agent 审查 + 快速行动、出问题再修”之间做权衡。我们牺牲了每个 PR 都要经过严格人工审查的流程，因为我们可以快速对这些问题进行前向修复。在这个案例中，我们在部署后不久就注意到报表数字对不上，并在一小时内修复了它们。

<details><summary>Original English</summary>

We’re willing to make the trade-off between automated agent review & moving quickly and fixing things as they break. We make it at the cost of not going through a solid human review for every PR because we can do forward fixes on these issues quickly. In this case, we noticed the issue soon after deployment that reporting numbers were not matching up, and fixed them within the hour.

</details>

有时，东西会以新的方式出错。例如，我们在 Postgres 中的 posts 表变得越来越大，大约有 25 GB 和 600 万行。我们想给这张表添加一个新的部分索引，而在 500 万行以上的表上做迁移并不简单。我们在稍后才意识到这一点——当时我们执行了一次阻塞式迁移，锁住了写入操作，导致数据摄入管道停止保存新帖子。它还超时了，所以新的部署也无法运行。现在，每次此类迁移都必须[并发](https://www.postgresql.org/docs/current/sql-createindex.html)执行，以确保不会阻塞部署或表的写入。

<details><summary>Original English</summary>

Sometimes, things break in new ways. For example, our posts table in Postgres was getting large, at about 25 GB and 6 million rows. We wanted to add a new partial index to this table, and migrations at 5 million+ rows aren’t straightforward. We realised this a bit later, when we did a blocking migration that blocked writes, and our ingestion pipeline stopped saving new posts. It also timed out, so new deploys failed to run. Now, every such migration needs to happen [concurrently](https://www.postgresql.org/docs/current/sql-createindex.html), which ensures it doesn’t block deploys or writes to the table.

</details>

我们确保把所有新的出错方式都添加到审查 agent 中。现在，它有一份最大表的清单，不允许在上面执行阻塞式迁移。

<details><summary>Original English</summary>

We make sure to add any new way that things can break to the review agent. Now, it has a list of the largest tables and doesn’t allow blocking migrations on them.

</details>

[![](https://substackcdn.com/image/fetch/$s_!VG2h!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F393beaf2-631b-4a7a-8cc4-ee0cbff935d6_2048x576.png)](https://substackcdn.com/image/fetch/$s_!VG2h!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F393beaf2-631b-4a7a-8cc4-ee0cbff935d6_2048x576.png)

代码审查提示词中的迁移安全防护

<details><summary>Original English</summary>

Migration safety guards in code review prompt

</details>

在没有代码审查、只有 agent 写代码的情况下，速度、PR 回滚率和 PR 规模中位数发生了什么变化？我有一些有趣的数据。Tano 的回滚率低了 6 倍，因为我们大多数时候是前向修复而不是回滚。但另一部分原因是，随着模型改进，自动代码审查和 agent 写出的代码 bug 更少了。

<details><summary>Original English</summary>

Given no code reviews and only agents writing the code, how has it changed velocity, PR-revert rate, and the median size of PRs? I have some interesting data. The revert rate is 6x lower at Tano because we fix things forward most of the time, rather than revert. But another part of it is that automated code reviews and agents are writing more bug-free code as the models improve.

</details>

因为我不需要等任何人合并我的 PR，合并时间的中位数不到一小时。

<details><summary>Original English</summary>

Since I don’t have to wait for anyone to merge my PRs, the median time to merge is less than an hour.

</details>

[![](https://substackcdn.com/image/fetch/$s_!yjA3!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa7a1e0bf-25e3-4317-bd27-0e3fa750808c_1920x1523.png)](https://substackcdn.com/image/fetch/$s_!yjA3!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa7a1e0bf-25e3-4317-bd27-0e3fa750808c_1920x1523.png)

PostHog 和 Tano 的吞吐量与 PR 规模统计

<details><summary>Original English</summary>

Throughput and PR size stats from PostHog & Tano

</details>

[![](https://substackcdn.com/image/fetch/$s_!ZOYb!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa472b684-dee9-4c7b-b1e5-dd77817a2074_1920x1689.png)](https://substackcdn.com/image/fetch/$s_!ZOYb!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa472b684-dee9-4c7b-b1e5-dd77817a2074_1920x1689.png)

PostHog（2021 年 5 月–2025 年 1 月）和 Tano（2026 年 1 月–9 月）的速度与审查统计

<details><summary>Original English</summary>

Speed and review stats from PostHog (May 2021–Jan 2025) & Tano (Jan–Sep 2026)

</details>

## “最大化上下文”来决定构建什么（“Context-maxxing” what to build）

在 Bloomberg，我与客户隔绝，只与帮我们排优先级的新产品经理打交道。在大公司里，明确区分工程师和产品经理很合适，但随着公司规模变小，这些角色会合并。在 Bloomberg，每个工程师团队都有一位专属产品经理。在 PostHog，几位团队共用一位产品经理。在 Tano，一个也没有。

<details><summary>Original English</summary>

At Bloomberg, I was shielded from customers and interacted only with our product manager who helped us prioritise what to work on. Having a clear-cut distinction between engineers and product managers is great when working at huge companies, but these roles merge as workplaces get smaller. At Bloomberg, every team of engineers had a dedicated product manager. At PostHog, there was one product manager for several teams. At Tano, there are none.

</details>

PostHog 的产品经理帮我们做了大量研究并制定了产品方向，但工程师也被期望在需要时亲自投入，与客户交流，自己做研究，并对产品方向形成自己的看法。我在那种环境中如鱼得水。

<details><summary>Original English</summary>

The product managers at PostHog helped with lots of research and setting of the product direction, but engineers were also expected to dive in, talk to customers, do our own research, and form our own opinions on product direction as and when needed. I thrived in that environment.

</details>

在我现在的角色中，我同时也是产品经理。我们每周一都会开路线图会议，每个人都会提出自己遇到的问题、我们需要修复的事情，以及很快会变成问题的事情，比如每个客户的工单数量在增加——这意味着随着客户增多，人工将无法跟上需要处理的工单数量。

<details><summary>Original English</summary>

In my current role, I am the product manager, too. We have a roadmapping session every Monday where everyone comes up with issues they’ve faced, things we need to fix, things that will become a problem soon, such as the number of support tickets per customer increasing – which means that as we get more customers, humans could not keep up with the number of tickets to solve.

</details>

CEO 和 CTO 在要做的事情上提供最多的上下文，通常也更清楚优先级。他们会向工程师提供关于客户流失风险、促成新销售所需功能等方面的上下文。我们一起决定做什么最合理，然后把工作分给工程师。通常，每位工程师会挑一件独立的事情来做。

<details><summary>Original English</summary>

The CEO and CTO provide the most context on things to be done, and usually have a better idea of prioritisation. They give engineers context on things like customer churn risk, features needed for a new sale to close, etc. Together, we decide what makes sense to tackle, then divide the work among engineers. Usually, every engineer picks up a separate thing to work on.

</details>

过去需要一个月的事情，现在往往一周就能完成。这是因为 agent 构建东西快得多，而且我通常同时推进多个项目，不再需要等产品经理给我派活。因此，我们只需共享上下文和优先级，然后就去构建实现周目标所需的东西。

<details><summary>Original English</summary>

What used to take a month now often takes a week. This is because agents build things much faster, and I’m typically working on multiple projects at the same time, and no longer have to wait on a product manager to feed me items to build. Hence, we just share context and priorities, and go build things to achieve our weekly goals.

</details>

## 快速行动，打破常规（Move fast and break things）

在我的职业生涯中，我参与过五次大型迁移：一次在 Bloomberg，一次在 PostHog，还在 Tano 主导了三次。

<details><summary>Original English</summary>

Over my career, I’ve been part of five big migrations; one at Bloomberg, one at PostHog, and I’ve led three at Tano.

</details>

在 PostHog，那次大型迁移耗时一年。它是关于 [person-on-events](https://posthog.com/blog/persons-on-events) 的。我们在 PostHog 有两张巨大的表：events 表，包含超过 200 亿条记录某个匿名 ID 行为的事件；persons 表，存储用户及其属性。构建漏斗或独立用户查询时，我们需要将这两张表连接（join）起来，然后按用户聚合。这些查询非常慢，对大客户来说简直没法用。person-on-events 迁移将用户标识符和属性连同匿名 ID 一起移到了 events 表上。更新每一条查询以不再使用 join 是一项全公司规模的庞大工程。

<details><summary>Original English</summary>

At PostHog, the big migration took a year. It was about [person-on-events](https://posthog.com/blog/persons-on-events). We have two huge tables at PostHog: the events table, with 20 billion+ events of what some anonymous id did; the persons table, which stores persons and their properties. When building funnels or unique user queries, we needed to join these two tables, then aggregate by the person. These queries were very slow, and downright unusable for larger customers. The person-on-events migration moved the person identifier and properties onto events, alongside the anonymous id. It was a massive company-wide effort to update every query to not use joins.

</details>

这次 person-on-events 迁移非常痛苦，所有代码更新都是手写的。我们花时间确保它面向未来，因为在 events 表上再做一次类似的迁移是不现实的。

<details><summary>Original English</summary>

This person-on-events migration was very painful, and all of the code updates were written by hand. We took the time to make sure we future-proofed it because doing another similar migration on events was unfeasible.

</details>

在 Tano，我们仅用几周就完成了两次复杂的迁移。Tano 是一家网红营销机构，构建 AI agent 来与创作者沟通、谈判、完成内容审核，然后提交给品牌方最终审批以便内容上线。这个 agent 的第一版是一份自由形式的清单，列出了我们想让 agent 做的事情，以及大量供它完成这些事情的工具。我们当时对这个系统缺乏良好的可观测性，agent 有时会非常困惑，用错工具。解决方案是转向一种工作流，其中每个任务都定义明确，并拥有自己有限的一组工具。

<details><summary>Original English</summary>

At Tano, we finished two complex migrations in just a few weeks. Tano is an influencer marketing agency that builds AI agents to talk to creators, negotiate with them, go through content review with them, then pass it on to brands for final approval so that content can go live. The first iteration of this agent was a free-form checklist of what we wanted the agent to do, and lots of tools for it to accomplish those things. We didn’t have good observability in this system, and the agent would get pretty confused from time to time, using the wrong tool. The solution was to move to a workflow where each task is well defined with its own limited set of tools.

</details>

Tano 的迁移将每位创作者都转到了新工作流上，把原有的清单项映射为工作流任务，并为每个工作流构建了新的 agent 工具。随着我们逐步扩展这个系统，我们意识到 agent 在同一位创作者的多个对话线程上往往缺乏上下文。下一次迁移解决了这些缺陷。这两次迁移都只花了几周，而不是一年。

<details><summary>Original English</summary>

The migration at Tano moved every creator over to the new workflow, mapping existing checklist items into workflow tasks, and building new agent tools for each workflow. As we scaled this system over time, we realised the agent often lacked context on multiple threads with the same creator. The next migration addressed these deficiencies. Both these migrations took weeks, instead of a year.

</details>

如今，我们想推进多快是一个有意识的决定。在第二次迁移中，我漏掉了一些护栏机制，导致创作者同一份工作收到了两次报酬。重复付款固然不好，但快速行动、打破常规是我们非常愿意做出的权衡，因为让新架构就位意味着我们能更快地扩展。而在 PostHog，我们根本没有快速迁移的选项。

<details><summary>Original English</summary>

How fast we want to move is a conscious decision now. In the second migration, I missed some guardrails, which led to creators getting paid twice for the same work. Duplicate payments are not great, but moving fast and breaking things was a trade-off we were very willing to make because getting the new architecture in place meant we could scale faster. At PostHog, we didn’t have the option to migrate quickly.

</details>

我们的产品架构从一种基本不可逆的决策变成了可逆的决策，这改变了你对可以做哪些实验、可以构建哪些产品以及能为特定客户定制到什么程度的权衡。我们不需要在一开始就把每个细节都做对，而是可以优先在生产环境中获取更多信息，再基于这些信息快速迭代。

<details><summary>Original English</summary>

Our product architecture went from a mostly irreversible decision to a reversible one, which changes the calculus of what kind of experiments you can run, what kind of products you can build, and how specialised they can be for specific clients. We don’t need to get every detail right at the beginning, and can optimize for more information in production, then quickly iterate based on that information.

</details>

# 3. 新出现的约束（3. New constraints that appeared）

当然，AI 原生工作文化并非一切都尽如人意。前面我已经讲了它带来了哪些可能，现在我要聚焦于它的代价。瓶颈并没有消失，只是转移到了我身上。快节奏的工作带来了实实在在的代价：精力很快耗尽、脑子里要装多得多的事情、很容易被新事物分心，以及对其他人在做什么了解得太少。

<details><summary>Original English</summary>

Of course, not everything is ideal with an AI-native work culture. I’ve gone into what’s possible with it, and now I’m going to focus on its costs. The bottlenecks aren’t gone, they just move on to me. Fast-paced work comes at the real cost of exhausting myself quickly, keeping a lot more things in my head, how easily new things distract me, and how little I know about what everyone else is working on.

</details>

## 并行构建（Building in parallel）

我几乎总是在同时推进多个项目。一次做不止一件事会带来相当多的上下文切换，我发现有时候很难跟上我的 agent 生成的所有 PR。我会限制自己同时推进的事情数量，但相比 AI agent 出现之前，精神上的消耗和疲惫感依然强得多。

<details><summary>Original English</summary>

I’m almost always working on multiple projects at once. Working on more than one at a time involves a fair amount of context switching, and I find it can get hard to keep up with all the PRs generated by my agents. I limit the number of things I work on at the same time, but it still feels a lot more mentally draining and exhausting than it was before AI agents.

</details>

[![When each area was active](https://substackcdn.com/image/fetch/$s_!QHCJ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6068d23c-e407-477e-b0f7-3613d423bc39_1920x908.png)](https://substackcdn.com/image/fetch/$s_!QHCJ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6068d23c-e407-477e-b0f7-3613d423bc39_1920x908.png)

我在 PostHog 参与的项目，以及它们如何重叠。[查看交互式图表](https://neilkakkar.com/assets/html/work-areas-heatmap.html?card=areas-posthog)

<details><summary>Original English</summary>

Projects I worked on at PostHog, and how they overlapped. [See the interactive chart](https://neilkakkar.com/assets/html/work-areas-heatmap.html?card=areas-posthog)

</details>

[![When each area was active](https://substackcdn.com/image/fetch/$s_!qxzU!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd381422d-dcf6-487d-85c6-4c39869f5bca_1920x684.png)](https://substackcdn.com/image/fetch/$s_!qxzU!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd381422d-dcf6-487d-85c6-4c39869f5bca_1920x684.png)

我在 Tano 参与的项目，以及它们如何重叠。[查看交互式图表](https://neilkakkar.com/assets/html/work-areas-heatmap.html?card=areas-tano)

<details><summary>Original English</summary>

Projects I worked on at Tano, and how they overlapped. [See the interactive chart](https://neilkakkar.com/assets/html/work-areas-heatmap.html?card=areas-tano)

</details>

在上面的图表中，注意在 Tano，代表一个月内同时涉及多项事务的柱子比在 PostHog 时要满得多。每天结束时，我感觉比以前更加心累。

<details><summary>Original English</summary>

In the charts above, notice how the columns representing multiple things touched in a month are much fuller at Tano than at PostHog. I feel more mentally tired at the end of each day than I used to.

</details>

## 抖动（Thrashing）

由于现在修复和构建东西都太容易了，我注意到工程工作变得越来越被动响应。一个新问题进来，我立刻就开一个 Claude 会话去修它，因为我知道端到端不会超过一小时，而且不需要我真正主动投入。

<details><summary>Original English</summary>

Since things are so easy to fix and build now, I notice engineering is becoming a lot more reactive. A new issue comes in, and immediately I fire a Claude session up to fix it because I know that it won’t take more than an hour end to end, with no real active input from me.

</details>

以前我选择去做一件新事情时会谨慎得多。比如在 PostHog，我会根据问题的严重程度以及它与我 sprint 目标的优先级竞争情况，做出审慎的决定。而在 Bloomberg，在 sprint 规划会之前，我根本不会听到任何新的工作安排。

<details><summary>Original English</summary>

I used to be much more careful about choosing to work on something new. For example, at PostHog, I’d make a measured decision based on the criticality of an issue, and how it competed on priority with my sprint goals. And at Bloomberg, I wouldn’t hear about new work to do at all until a sprint planning session.

</details>

在计算机科学中，抖动（thrashing）指的是系统把大部分时间花在任务切换上，而不是真正执行任务。解决方法是限制并发度，并先完成优先级最高的任务。

<details><summary>Original English</summary>

In computer science, thrashing occurs when a system spends most of its time switching between tasks, rather than doing them. The fix is to limit concurrency and get the highest priority tasks done first.

</details>

由于同时处理的事情多得多，我被拉向太多不同的方向，以至于整天都在被动响应一切、修复每天冒出来的新 bug，而不是做我本来该做的事。就像一台计算机一样，我花在切换任务和修 bug 上的时间，比专注自己 sprint 目标的时间还多。

<details><summary>Original English</summary>

Thanks to working on a lot more things, I get pulled in so many different directions that I’m reacting to everything and fixing new bugs that come up day-to-day, instead of what I should be doing. Like a computer, I’m spending more time switching between tasks and getting bugs fixed, than focusing on my own sprint goals.

</details>

有时当 bug 很严重时，调整优先级是合理且有用的。但如果我只是因为每件单独的任务花不了多少时间就这么做，那对推动公司前进并没有多大好处。

<details><summary>Original English</summary>

Sometimes, when bugs are critical, changing priorities is valid and useful. But when I do it just because each individual task doesn’t take long, then it’s not great at moving the company forward.

</details>

难怪抖动问题会让上下文最大化（context-maxxing）变得更糟。我最后更加精神疲惫，是因为我本来应该推进 sprint 目标，却揽了更多修小 bug 的活。

<details><summary>Original English</summary>

It’s no wonder that the thrashing problem makes context-maxxing worse. I end up more mentally exhausted because I picked up more work in fixing quick bugs, when I should’ve been working on sprint goals.

</details>

## 失去共享上下文（Losing shared context）

既然不再有代码审查了，我也停止审查大多数代码。当然，我们会审查自己的代码和新成员的代码，但很少审查资深同事的代码。

<details><summary>Original English</summary>

Since there are no more code reviews, I’ve stopped reviewing most code as well. Of course, we review our own code and new team members’, but seldom for experienced colleagues.

</details>

代码审查曾经是我在 PostHog 最喜欢的事情之一。我有一个订阅源能看到每一个新提交的 PR，我会全部读一遍。阅读这些 PR 帮助我了解每个人都在做什么，并在需要时介入帮忙，比如提醒对方代码库的其他地方可能已经存在类似的东西。随着 PostHog 从 20 人扩展到约 100 人，每个工作日的新增 PR 数量也从 15 个增加到 30 个。继续读完每个 PR 变得不可能了。

<details><summary>Original English</summary>

Code reviews used to be one of my favourite things at PostHog. I had a feed of every PR coming in and I read them all. Reading helped me keep context of what everyone was working on, and I could jump in to help where needed, i.e., by suggesting things that already might exist in another part of the codebase. As PostHog grew from 20 to ~100 people, the number of new PRs per working day also grew from 15 to 30. It was impossible to keep reading every PR.

</details>

在 Tano，我们每天也在合并大约 30 个 PR，而且我并不是一个夸张的特例。Tano 的另一位工程师产出非常相近，新来的工程师加上 CTO 的产出大约是这个数字的三分之一，因为他们刚加入或者还有其他职责。

<details><summary>Original English</summary>

At Tano, we are merging about 30 PRs a day as well, and I’m not a big outlier. Another engineer at Tano has very similar output, and newer engineers + CTO are at roughly a third of that because of being new or having other responsibilities.

</details>

没时间读所有 PR 意味着会缺失跨业务的上下文。代码审查曾是我了解其他工程师在做什么以及产品如何发展的方式之一。此外，孤立的上下文也会影响团队文化，因为我们最终各自为政，不利于协作。积极的一面是，一个人可以负责产品的大块区域并快速推进。消极的一面是，这也意味着只有一个人拥有那部分上下文。

<details><summary>Original English</summary>

Having no time to read all PRs means missing context across the business. Doing code reviews was one way I used to keep up with what other engineers were doing, and how the product was growing. Also, isolated contexts affect team culture, as we end up working in silos and this discourages collaboration. On the upside, one person owns big patches of the product and can move fast. On the downside, it also means only one person has that context.

</details>

在软件工程中，“巴士系数”（bus factor）是指一个项目需要消失多少人就会陷入停滞。如果只有一个人拥有该项目的上下文，巴士系数就是 1。巴士系数过低是我工作过的每个团队都面临的开放性问题。有了 AI，我一个人就能干完以前整个团队的活，这让巴士系数问题变得更严峻。我认为 AI 也提供了解决方案：如果我善于在自己负责的产品区域里的 [AGENTS.md](http://agents.md/) 文件中把上下文写清楚，任何人都可以迅速上手、借助 AI 学习并作出贡献。

<details><summary>Original English</summary>

In software engineering, the “bus factor” is the number of people who need to disappear from a project in order for it to stall. If only one person has the context for the project, the bus factor is one. Having a low bus factor is an open problem for every team I’ve worked on. With AI, I do alone what my whole team used to do, which makes the bus factor problem more acute. I think AI provides the solution: if I’m good at writing down context in [AGENTS.md](http://agents.md/) files in my product areas, anyone can hit the ground running, learn with AI, and contribute.

</details>

[![The review ratio](https://substackcdn.com/image/fetch/$s_!9mGk!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F43bc7d31-570e-4a3f-80c9-67dec40ee11c_1920x652.png)](https://substackcdn.com/image/fetch/$s_!9mGk!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F43bc7d31-570e-4a3f-80c9-67dec40ee11c_1920x652.png)

更多合并，更少审查：Tano 每月合并与审查的 PR 数量

<details><summary>Original English</summary>

More merges, fewer reviews: number of PRs merged and reviewed monthly at Tano

</details>

当我把它可视化为已审查 PR 除以已合并 PR 的比率时，这种差异就更加惊人了：

<details><summary>Original English</summary>

The difference is even more striking when I visualize it as the ratio of PRs reviewed, divided by PRs merged:

</details>

[![](https://substackcdn.com/image/fetch/$s_!z2Bz!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbfe0009c-10dd-438f-a89f-76255e6ec98e_1920x817.png)](https://substackcdn.com/image/fetch/$s_!z2Bz!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbfe0009c-10dd-438f-a89f-76255e6ec98e_1920x817.png)

已审查/已合并 PR 的比率。在 Tano 它几乎为零

<details><summary>Original English</summary>

PRs reviewed/merged ratio. At Tano it’s nearly zero

</details>

## 把握自己的节奏（Pacing myself）

以前在 Bloomberg 和 PostHog，写代码定义了我一天的作息。我会早上花时间写代码，下午开 PR，等拿到批准后就合并。从下面的图表可以看出，我在 PostHog 大部分 PR 是在上午 10 点到下午 3 点之间开的，然后等批准，当天晚些时候再合并。

<details><summary>Original English</summary>

Writing code used to define how my day looked at Bloomberg and PostHog. I’d spend time writing code in the morning, open PRs in the afternoon, and get them merged once I got approvals on them. As you can see in the graph below, I opened most of my PRs at PostHog between 10 AM and 3 PM and then waited for approvals, then got them merged later in the day.

</details>

[![](https://substackcdn.com/image/fetch/$s_!MzHi!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F07be7f86-649b-46c4-be88-2b10c3430186_1920x966.png)](https://substackcdn.com/image/fetch/$s_!MzHi!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F07be7f86-649b-46c4-be88-2b10c3430186_1920x966.png)

PostHog PR 最忙的一个月：大多数是在上午 10 点到下午 3 点之间开的。[查看交互式图表](https://neilkakkar.com/assets/html/shape-of-a-day-charts.html?card=day-strip-posthog)

<details><summary>Original English</summary>

Busiest month for PRs at PostHog: I opened most between 10am and 3pm. [See the interactive chart](https://neilkakkar.com/assets/html/shape-of-a-day-charts.html?card=day-strip-posthog)

</details>

[![](https://substackcdn.com/image/fetch/$s_!t0UR!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F02f13543-787c-4a9a-8703-ebe7e365ee63_1920x876.png)](https://substackcdn.com/image/fetch/$s_!t0UR!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F02f13543-787c-4a9a-8703-ebe7e365ee63_1920x876.png)

我在 Tano 最忙一个月里的 PR：数量多得多，通常在上午 10 点到下午 6 点之间开。[查看交互式图表](https://neilkakkar.com/assets/html/shape-of-a-day-charts.html?card=day-strip-tano)

<details><summary>Original English</summary>

PRs during my busiest month at Tano: a LOT more PRs, usually opened between 10am-6pm. [See the interactive chart](https://neilkakkar.com/assets/html/shape-of-a-day-charts.html?card=day-strip-tano)

</details>

在 Tano，这张图的分布要分散得多。agent 一干完活 PR 就会提上去，然后我根据风险概况和上下文来审查代码。我指挥 agent、和它讨论要构建什么、阅读多得多的代码，并在一天中更频繁地合并，我需要好好把握自己的节奏。

<details><summary>Original English</summary>

At Tano, this graph is a lot more diffuse. PRs go up as and when the agent finishes working, and I then review the code, depending on risk profile and context. I instruct the agent, talk to it about what to build, read a lot more code, and merge much more often throughout the day, and I need to pace myself well.

</details>

在 Tano，我们的核心工作时间是上午 9 点到下午 6 点，很多人工作得更久。刚加入 Tano 时，我想尽可能多干点活，结果就是把任务都堆在早上、同时跑好几个工作流、多任务并行。到了下午 3 点我就精疲力竭，一点精力都没剩。在 Tano 之前，我受限于自己写代码的速度，而且我没法同时写两行不同的代码，所以也做不了多任务并行。

<details><summary>Original English</summary>

At Tano, we have core working hours of 9AM to 6PM and many work longer. Early on when I joined Tano, I wanted to get as much done as possible, which led to front-loading tasks in the morning, running several workstreams at once, and multitasking. I’d get mentally exhausted by 3PM and have nothing left in the tank. Before Tano, I was constrained by my speed at writing code, and I can’t write two different lines of code at the same time, so I couldn’t multitask.

</details>

我学会了控制节奏。这是为了优先处理最重要的任务，不要同时并行十件事，也不要试图在早上把所有事情都做完。如果我在晚上精力耗尽时还试图做重要改动，我就会犯错，而且漏掉本来能发现的问题。

<details><summary>Original English</summary>

I learned to pace myself. This was in order to prioritise the most important tasks, not multitask ten things at once, and to not try and do everything in the morning. If I try doing important changes in the evening when mentally drained, I make mistakes and don’t catch issues I otherwise would.

</details>

## 工作习惯（Working habits）

每天晚上，我都会把笔记本电脑留在公司，让我的 agent 在本地运行。它们通常会在一两个小时后停下来，所以第二天早上我到公司时，我的 PR 就已经准备好了。早上 PR 的差异在下面的图中最明显。在 Tano，上午 9 点到 11 点之间我开了 18% 的 PR，而在 PostHog 只有 9%。除了清早和午饭时间，Tano 每小时开 PR 的占比非常稳定，大约是每小时 11%，因为 agent 全天都在跑。PostHog 则在午饭时间前后达到峰值，而且全天的波动稍微大一些，因为临近傍晚时我写代码的效率会下降，所以我会留出一些时间做其他任务，比如审查代码、行政工作，以及补看 Slack 上的表情包。

<details><summary>Original English</summary>

Every evening, I leave my laptop at work and let my agents run locally. They usually stop an hour or two later, so when I come in in the morning, my PRs are ready to go. The difference in morning PRs is clearest in the graph below. At Tano, between 9 and 11 AM, I open 18% of my PRs, while at PostHog, it was only 9%. Except in early mornings and during lunch, the percentage of PRs per hour opened at Tano is pretty stable at roughly 11% per hour because the agents run all day. PostHog peaked around lunch time, and variance throughout the day got slightly larger because as evening approached, my efficiency at writing code went down, so I reserved some time for other tasks, like reviewing code, admin work, and catching up on Slack memes.

</details>

[![](https://substackcdn.com/image/fetch/$s_!EHTO!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F65788241-e10c-4700-b47c-183ada759eb5_1920x776.png)](https://substackcdn.com/image/fetch/$s_!EHTO!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F65788241-e10c-4700-b47c-183ada759eb5_1920x776.png)

按小时统计的 PR 开启占比。[查看交互式图表](https://neilkakkar.com/assets/html/shape-of-a-day-charts.html?card=prs-opened-by-hour)

<details><summary>Original English</summary>

Share of PRs opened, by hour. [See the interactive chart](https://neilkakkar.com/assets/html/shape-of-a-day-charts.html?card=prs-opened-by-hour)

</details>

PostHog 是全远程的，所以我以前在家办公，没有明确的下班时间。笔记本电脑总是带在身边，有些晚上我会加班到很晚，因为我想把事情做完，而不是惦记一整晚。在 Tano，我总是把笔记本电脑打开留在公司，回到家就彻底下线。把笔记本留在公司在同事看来有点奇怪，但这对我来说太棒了：不仅我的 agent 能按我希望的继续跑，更重要的是，我在一天结束时有了一个明确的下线节点。

<details><summary>Original English</summary>

PostHog was fully remote, so I’d work from home with no proper end-time for work. My laptop was always with me, and I’d spend some evenings working late because I wanted to get something done, rather than think about it all night. At Tano, I always leave my laptop open at work and I switch off at home. Leaving my laptop at work was a bit weird to colleagues, but it’s been amazing for me: not only do my agents keep running like I want them to, but more importantly, I have a clear switching-off point for the end of the day.

</details>

我设置这个护栏是为了防止被 AI 压垮。有时候我确实会觉得自己没有发挥出 AI 的全部潜力；它就在那里，等着被使用，等着用来构建更多东西，等着接受指令，而我却在睡觉？这种工作比以往任何时候都拼命、却仍觉得自己做得不够的感觉，让人喘不过气。

<details><summary>Original English</summary>

I put this guardrail in place to stop being overwhelmed by AI. Sometimes I do feel that I’m not living up to my potential with AI; it’s here, waiting to be used, waiting to build more things with, waiting for direction, and I’m sleeping? The sense of not doing enough while working harder than ever feels overwhelming.

</details>

我的这些护栏——比如不把工作电脑带回家——防止了我陷入失控。像总是下午 6 点结束工作这样的例行习惯，帮助我保持脚踏实地。我花了一段时间才接受“没有发挥出全部潜力”的这种感觉，但现在我已经接纳并重构了这种心态：生活里除了构建东西，还有更多东西。

<details><summary>Original English</summary>

My guardrails – like no work laptop at home – save me from getting carried away. Routines like always ending the work day at 6pm help me stay grounded. It took a while to come to terms with the feeling of not living up to my potential, but I’ve accepted and reframed this feeling: there’s more to life than just building.

</details>

我可以对想构建的东西[更有野心](https://neilkakkar.com/ai-made-me-braver.html)，而且我应该优先决定要构建什么，而不是仅仅因为现在做得到，就去把所有东西都做出来。比如，我最近开了一个新的半匿名 [Instagram](https://www.instagram.com/rathersurprising/) AI 动画频道，把我的博客想法变成很酷的动画。我一直想做动画，但以前觉得太耗时了。相比我还想做的音乐生成器、短视频编辑器、播客应用和电视流媒体应用，我选择专注在这个副业项目上。

<details><summary>Original English</summary>

I can be [more ambitious with the things](https://neilkakkar.com/ai-made-me-braver.html) I want to build, and I should prioritise what to build over building absolutely everything just because that’s possible now. For example, I recently started a new pseudo-anonymous [Instagram](https://www.instagram.com/rathersurprising/) AI animations channel, which takes ideas from my blog and converts them into cool animations. I always wanted to make animations, but found it too time-consuming. I’m focusing on this side project over the music generator, reel editor, podcast app, and tv streaming app I also want.

</details>

## 设计（Design）

PostHog 最初招募的十个人里，有一位艺术家和一位设计师。他们俩在很大程度上成就了 PostHog 古怪、设计精良、漂亮的品牌形象。

<details><summary>Original English</summary>

Among the first ten hires at PostHog, one was an artist, and one a designer. Both are heavily responsible for the quirky, well designed, beautiful brand that is PostHog.

</details>

有了 AI 之后，我观察到早期初创公司正在轻视设计工作。我猜它们这么做是因为 AI 已经能把东西做得足够好看了。但与此同时，AI 的设计与外面很多其他设计非常相似。新粗野主义（neo-brutalist）设计试图脱颖而出，但大多数 AI 生成的新粗野主义设计依然大同小异。在 Tano，我们最后也落入了这种风格，目前正在想办法弄清楚我们的品牌到底应该长什么样。

<details><summary>Original English</summary>

With AI, I observe early-stage startups discounting design work. I assume they do so because AI can do a good-enough job at making things look nice. But at the same time, AI designs are very similar to a lot of other designs out there. Neo-brutalist design tries to stand out, but most AI-generated neo-brutalist design is still pretty similar. At Tano, it’s what we’ve ended up with, and we’re taking steps to figure out what our brand should look like.

</details>

[![](https://substackcdn.com/image/fetch/$s_!US_S!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F40910634-d975-45db-9f34-8a582190de68_2048x550.png)](https://substackcdn.com/image/fetch/$s_!US_S!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F40910634-d975-45db-9f34-8a582190de68_2048x550.png)

左：PostHog 手工打磨的品牌；中：Tano 由 AI 生成的新粗野主义网站；右：现成的新粗野主义组件套件

<details><summary>Original English</summary>

Left: PostHog’s hand-crafted bran; middle: Tano’s AI-generated neo-brutalist site; right: an off-the-shelf neo-brutalism component kit

</details>

## 触及 AI 限制（Hitting AI limits）

Token 最大化（Tokenmaxxing）指的是尽可能多地消耗 AI token，往往不管这么做到底有没有带来实际的生产力提升。

<details><summary>Original English</summary>

Tokenmaxxing is the idea of using as many AI tokens as possible, often with no regard for the actual productivity gains of doing it.

</details>

在 Tano，并没有“无限”的 AI 预算。每个人都有一份 20x 的 Claude Max 订阅方案，仅此而已。

<details><summary>Original English</summary>

At Tano, there is no ‘infinite’ AI budget. Everyone has one 20x Claude Max plan subscription, and that’s it.

</details>

我们没有无限的资金，而是把 AI 当作帮助我们更快推进的工具，而不是自主队友。如果按 API 费率计费，我的用量每月会超过 8000 美元。

<details><summary>Original English</summary>

We don’t have infinite funding, and use AI as a tool to help us move faster instead of it being an autonomous teammate. If we were paying API rates, my usage would come to $8,000+ per month.

</details>

我的 Claude Max 方案依然会触及上限。当我在实验把 AI 当作自主队友、让它循环运行并修复日志里发现的任何错误时，这种情况会更频繁。触及上限迫使我专注在当下最重要、最该做的事情上。

<details><summary>Original English</summary>

Hitting limits on my Claude max plan does still happen. It is more frequent when experimenting with using AI as an autonomous teammate running loops and fixing any errors it finds from our logs. Hitting the limit forces me to focus on what’s the most important thing to be doing.

</details>

奇怪的是，我还想从我的工具里榨出更多东西。靠着 AI 我的交付量已经是原来的 11 倍了，但为什么止步于此？我想探索如果没有 token 限制能做到什么：Claude 在自主运行、盯着日志和 PostHog 上的会话录屏，然后根据这些信息自己开 PR 方面能有多有效？它能不能监控 Tano 里的 agent 行为，阅读与每位创作者的每一段对话，并在我们因为迁移 bug 给某位创作者付了两次钱时告诉我们？

<details><summary>Original English</summary>

Weirdly, I want more out of my tools. I’m already shipping 11x more thanks to AI, but why stop there? I want to explore what’s possible if I had no token limits: how effective is Claude at running autonomously, watching logs, session recordings on PostHog, and acting on this information by opening PRs on its own? Can it monitor agent behaviour at Tano, read every conversation with every creator, and tell us when we paid one creator twice because of a bug in our migration?

</details>

现在 AI agent 已经在替我写代码了。但如果你有足够的 token 可花，有些 agent 似乎能做到多得多的事情。我还能把它们推到多远？我还不知道答案，但这是我很想进一步实验的方向。

<details><summary>Original English</summary>

Already, AI agents are writing my code. But some seem far more capable if you have the tokens to spend. How much further can I push them? I don’t know the answer yet, but it’s something I would love to experiment further on.

</details>

总体而言，世界似乎在飞速变化，我非常兴奋能身处其中。

<details><summary>Original English</summary>

Overall, it seems like the world is changing very quickly, and I’m super excited to be in the middle of it all.

</details>

# 4. AI 如何改变软件工程（4. How AI is changing software engineering）

那么，这些变化中有多少归因于 AI，又有多少来自它周围的其他一切？

<details><summary>Original English</summary>

So, how much of the change is due to AI, and how much is from everything else around it?

</details>

AI 是一个速度倍增器。速度是初创公司的决定性特征，也是它们通过快速实验、适应市场需求以及在功能上追赶老牌企业来击败在位者的方式。PostHog 并不是第一个产品分析平台——事实上，它入场晚了十年。但 PostHog 的人们执行得很快，追上了竞争对手，现在产品已经扩展到多个不同的品类，比如实验、数据仓库、错误追踪和会话录屏。

<details><summary>Original English</summary>

AI is a speed multiplier. Speed is a defining feature of start ups, and how they outcompete incumbents by experimenting and adapting to market demand quickly, and catching up to incumbents in terms of features. PostHog was not the first product analytics platform – in fact, it was ten years late to the party. But people at PostHog executed quickly, caught up with the competition, and the product has now expanded into several different categories, like experimentation, data warehouse, error tracking, and session recordings.

</details>

我们在 AI 之前构建了这些产品。今天，一家使用 AI 的初创公司可以靠执行力击败另一家不使用 AI 的初创公司，而且既然速度是决定性特征，不使用 AI 的初创公司将会非常艰难。

<details><summary>Original English</summary>

We built these products before AI. Today, a startup with AI can out-execute another without AI, and since speed is a defining feature, the startup without AI will have a very difficult time.

</details>

如果公司里的其他人没有跟上 AI 的步伐，你的生产力提升就是有限的。很明显，AI 是必要的，但并非充分条件。举个例子，如果你是穿越回 AI 出现之前的 PostHog 的时间旅行者，即使带着今天所有的 AI 工具，你的生产力也不会高到哪里去。这是因为如果必须由其他工程师进行代码审查，那么由于我们产出的速度比审查的速度快，审查队列就会无限增长。

<details><summary>Original English</summary>

Your productivity gains are limited if the rest of the company is not onboard with AI. It’s clear that AI is necessary, but it’s not sufficient. For example, if you were a time-traveller visiting PostHog, pre-AI, you’d still not be all that productive with all of today’s AI tools. This is because with mandatory code reviews from fellow engineers, the review queue keeps increasing endlessly since we produce faster than we can review.

</details>

鼓励在工作方式上进行实验可能会带来回报。我看到采取这种做法的团队最终表现更好。像 Tano 这样的团队鼓励实验，不会因为我把笔记本留在公司、让 agent 整夜运行而对我皱眉。

<details><summary>Original English</summary>

Encouraging experimentation in ways of working can pay off. I’ve seen teams with this approach end up better off. A team like Tano encourages experimentation by not frowning upon me for leaving my laptop at work and letting agents run overnight.

</details>

此外，一家灵活的公司——能在新约束出现时及时识别它们，并努力消除这些约束以便走得更快——似乎比那些采用一种工作方式就固守不变的公司表现更好。比如，Anthropic 也把代码审查自动化掉了，但随后发现自己[受限于持续集成（CI）流水线](https://claude.com/resources/articles/agentic-coding-is-straining-ci-heres-how-we-scaled-test-impact-analysis-at-anthropic)。他们疏通了 CI 这个新约束，然后又发现源代码管理跟不上了。为了继续提速，他们[重新设计了源代码管理](https://www.anthropic.com/research/redesigning-source-control)。

<details><summary>Original English</summary>

Further, a company that is flexible, recognises new constraints when they show up, and works towards removing them so it can move even faster, seems to do better than ones that adopt one way of working and stick to it. For example, Anthropic also automated code reviews away, but then ended up [constrained by continuous integration (CI) pipelines](https://claude.com/resources/articles/agentic-coding-is-straining-ci-heres-how-we-scaled-test-impact-analysis-at-anthropic). They unblocked CI as the new constraint and then found out their source control couldn’t keep up. In order to keep moving faster, they [redesigned source control](https://www.anthropic.com/research/redesigning-source-control).

</details>

当你采用 AI 来加快速度时，很多原本管用的技术和团队流程都会出现裂痕。至少，它们会在更多工作的负载下不堪重负。很多初创公司可能不会发展到需要重新设计源代码管理的规模，但普遍原则依然成立：你可以限制 AI，在我看来这会带来次优的结果；或者你可以顺势而为，找出新约束落在了哪里——比如代码审查——然后通过自动化那些审查来放松约束，以便继续更快前进。

<details><summary>Original English</summary>

As you adopt AI to move faster, a lot of working technologies and team processes will crack. At the very least, they will strain under the load of getting more work done. A lot of startups will probably not end up at the scale where they have to redesign source control, but the general principle stands: you can restrict AI for what I believe suboptimal results, or you can lean into it, find out where new constraints end up – like in code reviews – and relax those constraints by automating those reviews so you can continue moving faster.

</details>

我珍视这样一种团队文化：我们勇于实验、乐于被证明是错的、保持谦逊和好奇心，并尽力发挥手头工具的最大价值。在 Tano，这种文化是我们成功采用 AI 的决定性因素，我相信文化是每家 AI 时代初创公司成功的必要——也是充分——条件。

<details><summary>Original English</summary>

I value a team culture where we experiment, are open to being proven wrong, humble, curious, and try to make the most of the tools we have. At Tano, this culture is a defining factor in our successful AI adoption, and I believe culture is a necessary – and sufficient – condition of success at every AI-era startup.

</details>

# 总结（Takeaways）

又是 Gergely。

<details><summary>Original English</summary>

Gergely, again.

</details>

感谢 Neil 写了这篇数据驱动的文章，分享了他眼中行业正在发生的变化，以及这一切发生得多快。

<details><summary>Original English</summary>

Thanks to Neil for this data-driven essay on how he sees things changing in the industry, and how quickly it’s happening.

</details>

Neil 讲述自己从年初以来 PR 产出翻了十倍的故事很有意思。这背后有两股力量在起作用：

<details><summary>Original English</summary>

Neil’s story about how his PR output increased tenfold from the beginning of the year is an interesting one. Two forces are at play:

</details>

自一月以来，行业开始更广泛地采用 AI 编程 agent。我们在整个行业内平均看到了大约两倍的 PR 产出增长，正如我们在[关于 PR 频率与 AI 成本的深度分析](https://newsletter.pragmaticengineer.com/p/whats-the-roi-of-software-engineers)中所介绍的那样

<details><summary>Original English</summary>

Since January, the industry has started to adopt AI coding agents more. We’re seeing around a twofold increase in PR output on average, across the industry, as covered in our [deepdive on PR frequency and AI cost](https://newsletter.pragmaticengineer.com/p/whats-the-roi-of-software-engineers)

</details>

Neil 从一家在 AI 前时代就行动迅速的初创公司（PostHog），跳到了一家更年轻、真正“AI 原生”的初创公司，在那里不会因为走得太快而把什么东西置于风险之中

<details><summary>Original English</summary>

Neil moved from a startup that was fast-moving in the pre-AI era (PostHog) to an even younger, truly “AI-native” startup where nothing could be put at risk by moving too fast

</details>

我很欣赏这种对比。

<details><summary>Original English</summary>

I appreciate this contrast.

</details>

从 AI 前时代的初创公司跳到 AI 原生公司时，交付节奏的突然变化让人难以忽视。当然，我们知道，如果不结合寻找产品市场契合度（PMF）、创收或者拥有健康的单位经济效益等因素来看，迭代速度本身并没有太大意义。

<details><summary>Original English</summary>

The sudden change in shipping pace when going from a pre-AI startup to an AI-native one is hard to ignore. Of course, we know that iteration speed is pretty meaningless by itself, without looking at things like finding product-market-fit, generating revenue, or having healthy unit economics.

</details>

[![](https://substackcdn.com/image/fetch/$s_!pBhe!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F192d7b8f-6865-4f84-94c4-df6257cb7ae6_1920x899.png)](https://substackcdn.com/image/fetch/$s_!pBhe!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F192d7b8f-6865-4f84-94c4-df6257cb7ae6_1920x899.png)

PR 只是其中一个指标，但“AI 原生”与“AI 前时代”初创公司之间的这种反差依然很大。见 Neil 的[交互式图表](https://neilkakkar.com/assets/html/two-eras-charts.html?card=cumulative-merged-prs)

<details><summary>Original English</summary>

PRs are just one metric, but this contrast between an “AI-native” and a “pre-AI” startup is still a big one. See Neil’s [interactive chart](https://neilkakkar.com/assets/html/two-eras-charts.html?card=cumulative-merged-prs)

</details>

不过，我也在想，新一代“AI 原生”初创公司是否拥有这样一种暂时性的优势：比仅比它们早成立几年的公司迭代得快得多。我毫不怀疑“AI 前时代”的初创公司最终会追上来，但当你已经有一门运转良好的业务时，你在改变流程和工具时会想更加谨慎和审慎。你最不想做的事就是因为粗心大意而把自己的业务搞垮！

<details><summary>Original English</summary>

Still, I wonder if this new generation of “AI-native” startups have this temporary advantage of iterating much faster than companies that are only a few years older than they are. I have no doubt that “pre-AI” startups will eventually catch up, but when you have a business that works well, you want to be more careful and deliberate in changing your processes and tooling. The last thing you want to do is to break your business by being careless!

</details>

我也很喜欢 Neil 大量谈到了使用 AI 带来的压力。他觉得有必要设置好几道护栏，这样他才有个人时间去放松，回来时才能精力充沛、专注投入。这一点很积极，因为使用 AI 确实很容易让人过度投入、永远停不下来：今年三月，我们和 Steve Yegge 聊过[这种“德古拉效应”](https://newsletter.pragmaticengineer.com/p/from-ides-to-ai-agents-with-steve)，包括使用 AI agent 似乎会如何耗尽工程师的精力。

<details><summary>Original English</summary>

I also like that Neil talks a lot about the pressure that comes with using AI. He feels the need to put several guardrails in place, so that he has personal time to unwind and come back refreshed and focused. This is positive because it’s really easy to use AI too much and never stop working: in March, we talked [about this “Dracula-effect”](https://newsletter.pragmaticengineer.com/p/from-ides-to-ai-agents-with-steve) with Steve Yegge, including how using AI agents seems to drain the energy of engineers.

</details>

再次祝贺 Neil 分享了这段极其详尽的个人工作变化记录。感谢所有参与本次征文挑战的朋友！敬请期待更多文章。

<details><summary>Original English</summary>

Congratulations to Neil once more for his personal, highly detailed account of what’s changed in his work. Thanks to everyone who took part in this essay challenge! Look out for more essays to come.

</details>