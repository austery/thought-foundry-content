---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2
web_feed:
  articleId: cmxz6q9yx0000uvedtdrqc4a5
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2
  sourceUrl: https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2
speaker: The Pragmatic Engineer
title: The Pragmatic Engineer 征文挑战赛：各组别获奖文章及值得一读的文章（下）
original_title: 'The Pragmatic Engineer essay challenge: category winners and essays worth reading (Part 2)'
date: '2026-12-22'
summary: 本文总结了 The Pragmatic Engineer 征文比赛第二部分的获奖作品，聚焦于 AI 工具如何重塑软件工程实践。文章通过三个类别展示了行业变化：一是构建“软件工厂”以应对 AI 生成代码带来的维护挑战，强调护栏机制的重要性；二是企业内部组织变革，工程师角色向通才转变，团队规模缩小但职责扩大；三是资深工程师对 AI 时代的反思，指出虽然开发速度提升，但认知负荷增加，测试驱动开发（TDD）等传统实践正在被新的工作流取代。
area: tech-engineering
category: software-development
tags:
  - ai-agents
  - software-engineering
  - software-factory
  - developer-experience
  - organizational-change
people:
  - Gergely Orosz
  - Cate Huston
  - Brittany Ellich
  - Adam Tornhill
companies_orgs:
  - The Pragmatic Engineer
  - Twill
  - Bluesky
  - CodeScene
  - GitHub
  - Meta
  - Atlassian
  - Etsy
products_models:
  - Claude
  - GitHub Copilot
  - CodeScene
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
  web_feed_classifier: f077a6a1b8fd
---

构建软件工厂、从内部推动组织变革，以及资深软件工程师的反思——另附 36 篇一线软件从业者的文章链接

<details><summary>Original English</summary>

Building software factories, organizational change from the inside, & reflections from veteran software engineers – plus links to 36 more essays by hands-on software professionals

</details>

开始之前：[The Pragmatic Engineer 峰会](https://www.pragmaticsummit.com/)的嘉宾阵容已确定 95%。新确认的演讲嘉宾包括 Nicole Forsgren（DORA、SPACE 和 Accelerate 的主要作者，此前曾[做客播客](https://newsletter.pragmaticengineer.com/p/developer-productivity-with-dr-nicole)）、Theo Browne（T3 Code 的创始人）、Will Larson（CTO、作者以及[近期的播客嘉宾](https://newsletter.pragmaticengineer.com/p/the-revised-rules-of-engineering)）和 Will Wilson（我曾在 2024 年[深入剖析过他的 multiverse debugger](https://newsletter.pragmaticengineer.com/p/antithesis) 和 Antithesis）。

<details><summary>Original English</summary>

Before we start: the lineup for [The Pragmatic Engineer Summit](https://www.pragmaticsummit.com/) is 95% complete. Newly confirmed speakers include Nicole Forsgren (lead author of DORA, SPACE and Accelerate, previously [on the podcast](https://newsletter.pragmaticengineer.com/p/developer-productivity-with-dr-nicole)), Theo Browne (the creator of T3 Code), Will Larson (CTO, author and [recent podcast guest](https://newsletter.pragmaticengineer.com/p/the-revised-rules-of-engineering)), and Will Wilson (I did a [deepdive on his multiverse debugger](https://newsletter.pragmaticengineer.com/p/antithesis) and Antithesis in 2024).

</details>

资深的 newsletter 读者或播客听众无疑会对大多数演讲嘉宾感到熟悉，因为他们几乎都曾出现在 newsletter、播客中——或者两者皆有！

<details><summary>Original English</summary>

Longtime newsletter readers or podcast listeners speakers will no doubt be familiar with most speakers as nearly all of them have been part of the newsletter, podcast – or both!

</details>

[![](https://substackcdn.com/image/fetch/$s_!Wt6q!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcd4198a4-2b3e-4593-844b-cdde2c6a737f_2048x1651.png)](https://substackcdn.com/image/fetch/$s_!Wt6q!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcd4198a4-2b3e-4593-844b-cdde2c6a737f_2048x1651.png)

非凡的阵容：The Pragmatic Summit 2027，2 月 10 日（周三），旧金山。[完整名单](https://www.pragmaticsummit.com/)

<details><summary>Original English</summary>

An exceptional lineup: The Pragmatic Summit 2027, San Francisco, on Wednesday, 10 February. [The full list](https://www.pragmaticsummit.com/)

</details>

今年门票的销售速度比去年更快，目前已售出约 75%。[申请参会。](https://www.pragmaticsummit.com/)

<details><summary>Original English</summary>

This year, tickets are going faster than they did last year, and about 75% of the tickets are already sold. [Apply to attend.](https://www.pragmaticsummit.com/)

</details>

[申请参会](https://www.pragmaticsummit.com/)

<details><summary>Original English</summary>

[Apply to attend](https://www.pragmaticsummit.com/)

</details>

最近，我通过一场征文比赛来庆祝 The Pragmatic Engineer 创办五周年，邀请软件工程师撰文探讨自 2024 年左右以来，AI 工具如何改变了他们的工作和整个行业。投稿数量远超我们的预期，我们共收到了近 100 篇来自一线技术从业者的高质量文章。最终，Neil Kakker 凭借《[软件工程如何改变：两个时代的故事](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge)》赢得了 10,000 美元的现金大奖。

<details><summary>Original English</summary>

Recently, I marked The Pragmatic Engineer’s fifth birthday with an essay contest, inviting software engineers to write about how things in their job and industry-wide have changed with AI tools, since around 2024. Many more of you sent in essays than we expected, and we received nearly 100 high-quality articles from hands-on tech professionals. The $10,000 cash prize was eventually won by Neil Kakker for his ‘[How software engineering changed: a tale of two eras](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge)’.

</details>

其他文章还在六个组别中获奖，每个组别获得 2,500 美元奖金，每位参与者都收到了 The Pragmatic Engineer 团队送出的礼物。几周前，[我们介绍了](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge)“[当 AI 写出所有代码时会发生什么？](https://newsletter.pragmaticengineer.com/i/226374821/1-what-happens-when-ai-writes-all-the-code)”、“[独立开发者的故事](https://newsletter.pragmaticengineer.com/i/226374821/2-essays-by-solo-builders-and-tiny-teams)”和“[对 AI 的反思](https://newsletter.pragmaticengineer.com/i/226374821/3-reflections-on-ai)”这三个组别的获奖作品。

<details><summary>Original English</summary>

Other essays also won in six categories, each receiving a $2,500 prize, and everyone who took part received a gift from The Pragmatic Engineer team. A few weeks ago, [we covered the three](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge) winners in the categories of ‘[What happens when AI writes all the code?’](https://newsletter.pragmaticengineer.com/i/226374821/1-what-happens-when-ai-writes-all-the-code), ‘[Stories from solo builders](https://newsletter.pragmaticengineer.com/i/226374821/2-essays-by-solo-builders-and-tiny-teams)’ and ‘[Reflections on AI](https://newsletter.pragmaticengineer.com/i/226374821/3-reflections-on-ai)’.

</details>

今天，我们聚焦另外三个组别：

<details><summary>Original English</summary>

Today, we focus on the other three categories:

</details>

构建软件工厂。来自大小公司的开发者们描述了如何搭建定制的“软件工厂”。获奖文章是 CTO Cate Huston 的《[通过构建软件工厂逃离无代码平台](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/)》

<details><summary>Original English</summary>

Building the software factory. Devs working at small and large companies described putting together custom-built ‘software factories.’ The winning piece is [Escaping the no-code platform by building a software factory](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/) by CTO Cate Huston

</details>

从内部推动组织变革。不出所料，AI 正在公司和技术团队内部引发巨大变革：不仅限于“传统”团队，AI 原生团队同样如此！获奖文章是软件工程师 Brittany Ellich 的《[揉捏黏土：在 AI 接管我工作流的这一年里，从 GitHub 到 Bluesky](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay)》

<details><summary>Original English</summary>

Organizational change from the inside. Unsurprisingly, AI is causing large changes inside of companies and tech teams: not just for ‘traditional’ teams, but also AI-native ones! The winner is [Working with clay: from GitHub to Bluesky in the year AI took over my workflow](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay) by software engineer Brittany Ellich

</details>

资深工程师的反思。不急于追捧新技术的经验丰富的工程师，往往能极其清晰地评估技术的利弊，我们发现了几篇正是如此的文章。获奖文章是 CodeScene 创始人 Adam Tornhill 的《[变化中的软件领域里一位老程序员的自述](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing)》。

<details><summary>Original English</summary>

Reflections from veteran engineers. Experineced engineers who don’t rush to benefit technologies often assess both the upsides and downsides with lots of clarity, and we found several essays to do just this. The winning essay is [Tales of an old programmer in a changing software](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing) field by CodeScene founder Adam Tornhill.

</details>

在某些邮件客户端中，本文底部可能会被截断。[在线阅读完整无删减的文章。](https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2)

<details><summary>Original English</summary>

The bottom of this article could be cut off in some email clients. [Read the full article uninterrupted, online.](https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2)

</details>

[在线阅读全文](https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2)

<details><summary>Original English</summary>

[Read the full article online](https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2)

</details>

## 1. 构建软件工厂（1. Building the software factory）

有相当一部分文章探讨了构建“软件工厂”的主题：让 agent 以 AI 出现前不可能实现的方式生成软件的工具、流程和工作流。

<details><summary>Original English</summary>

A good chunk of essays covered the topic of building ‘software factories’; tools, processes, and workflows of agents generating software in ways that weren’t possible before AI.

</details>

### 获奖作品：《通过构建软件工厂逃离无代码平台》（Winner: ‘Escaping the no-code platform by building a software factory’）

节选自 [Cate Huston 的文章](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/)（经编辑）。Cate 是 [Twill](https://www.withtwill.com/)（一家基于内推的招聘初创公司）的 CTO，也是 [DRI Your Career](https://www.driyourcareer.com/) 的联合创始人，此前曾在 Google、Automattic 和 DuckDuckGo 担任工程师和工程领导。

<details><summary>Original English</summary>

Edited excerpt from [Cate Huston’s essay](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/). Cate is CTO of [Twill](https://www.withtwill.com/) (a recruitment startup built on top of referrals), as well as cofounder of [DRI Your Career](https://www.driyourcareer.com/), and is a former engineer and engineering leader at Google, Automattic, and DuckDuckGo.

</details>

作为工程师，我们会规划要构建的内容，并预留出维护时间。像线上事故和 bug 这样的事情需要第二份路线图，我们通常不会把它写下来，除非是在解释为什么第一份路线图没有完全交付！

<details><summary>Original English</summary>

As engineers, we plan what we build and also factor in some time to maintain it. Things like Incidents and bugs require a second roadmap which we don’t write down, except when explaining why the first roadmap wasn’t fully delivered!

</details>

我们都看到了有关 Meta 计划用 AI 替代员工以及该计划如何缩减的新闻。该公司自己的数据显示，尽管内部平台和基础设施的代码变更增加了 220%，但触达用户的变更仅增加了 36%。这与重大事故增加 40% 的幅度相当，而用于扑救此类事故的时间增加了 70%。（[路透社特别报道，Katie Paul 与 Jeff Horwitz](https://www.reuters.com/investigations/mark-zuckerberg-had-bold-plan-replace-meta-staff-with-ai-heres-how-it-imploded-2026-08-26/)）

<details><summary>Original English</summary>

We’ve all seen the news about Meta’s plan to replace staff with AI, and how it was scaled back. The company’s own data shows that while code changes to internal platforms and infrastructure went up 220%, there was only a 36% increase in changes reaching users. That’s comparable to the increase in major incidents of 40%, while time spent on firefighting such incidents went up by 70%. ([Reuters special report, Katie Paul and Jeff Horwitz](https://www.reuters.com/investigations/mark-zuckerberg-had-bold-plan-replace-meta-staff-with-ai-heres-how-it-imploded-2026-08-26/))

</details>

因此，提高产出似乎并不是问题所在。真正的挑战是将增加的产出转化为业务价值，这就引出了 guardrails（护栏）的话题。我经常听到这个词，但它很少带有定义。以下是我的定义。

<details><summary>Original English</summary>

So, it seems that increasing output is not the problem. The real challenge is to turn increased output into business value and that leads us to the topic of guardrails. I’ve been hearing this word a lot, but it rarely includes a definition. Here’s mine.

</details>

“guardrail 是一种预防问题的方法。”

<details><summary>Original English</summary>

‘A guardrail is a way to prevent problems.’

</details>

这个定义刻意写得比较宽泛，因为什么算作合理的 guardrail 因情况而异。我们之所以频繁谈论它，是因为在 agent 时代这发生了巨大的变化。

<details><summary>Original English</summary>

This is intentionally broad because what constitutes a sensible guardrail varies. We’re talking about them a lot because this has changed so much in the agentic era.

</details>

[![](https://substackcdn.com/image/fetch/$s_!xMvD!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac3c42d3-5a39-4c70-b49a-b91174d500d9_1600x852.png)](https://substackcdn.com/image/fetch/$s_!xMvD!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fac3c42d3-5a39-4c70-b49a-b91174d500d9_1600x852.png)

Twill 代码库的月末快照

<details><summary>Original English</summary>

Month-end snapshots of the Twill repo

</details>

[![](https://substackcdn.com/image/fetch/$s_!_Bg1!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5d236ed7-0d02-43f0-b8f8-855e46eb7301_1600x1108.png)](https://substackcdn.com/image/fetch/$s_!_Bg1!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5d236ed7-0d02-43f0-b8f8-855e46eb7301_1600x1108.png)

2026 年 4 月至 9 月已合并的 PR：注意包含 guardrails 的 PR 如何持续增加

<details><summary>Original English</summary>

Merged PRs, Apr-Sep 2026: Note how PRs with guardrails included kept going up

</details>

以前，我们的纪律是这样的：发现一个 bug，写一个测试防止它再次出现。这是好习惯。现在，我做完这些后会接着问：我们如何防范这一类问题？因为称职的人类很少犯两次同样的错误，而 AI 会无休止地犯同样的错误。

<details><summary>Original English</summary>

Before, the discipline was this: you found a bug and wrote a test so it wouldn’t come back. Good practice. Now, I do that and then ask: how do we guard against this class of problem? Because competent humans rarely make the same mistake twice. AI will make the same mistake endlessly.

</details>

让一类问题变得“不可能发生”并不便宜。这就是为什么我们过去不这么做，而是依赖事故复盘（postmortem）、代码审查（code review）以及团队对那次搞砸了的深刻共同记忆。如今，一个小 bug 会催生五个以上的后续任务——复杂度递增的阶梯式解决方案。

<details><summary>Original English</summary>

Making a class of issues ‘impossible’ is not cheap. This is why we didn’t used to do it and relied on the incident postmortem and code review, and the visceral shared memory of the team about that time we messed up. Nowadays, a minor bug spawns five-plus follow-ups – graduated solutions of increasing complexity.

</details>

工厂的演进。以下是它的发展脉络。

<details><summary>Original English</summary>

The evolution of the factory. Here’s the arc of how it went.

</details>

[![](https://substackcdn.com/image/fetch/$s_!A44z!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F42e4b8cc-2aa2-4d30-9b60-acdbf22bd193_1536x1311.png)](https://substackcdn.com/image/fetch/$s_!A44z!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F42e4b8cc-2aa2-4d30-9b60-acdbf22bd193_1536x1311.png)

Twill 每月合并的 PR 数量，团队有 2 名工程师，7 月和 8 月有 1 名实习生

<details><summary>Original English</summary>

PRs merged per month within Twill, with 2x engineers, and 1x intern in July and August

</details>

9 月份，修复类 PR 占合并 PR 总数的三分之一以上，其中包括对刚发布内容的打磨和迭代，以及 bug 修复。

<details><summary>Original English</summary>

In September, fixes made up more than a third of merged PRs, which includes polish and iteration on things we’d just shipped, as well as bugs.

</details>

最终，对于“guardrails 应该占产出的多大比例”这个问题，我的答案是三分之一左右。这是我的直觉，也与数据吻合。请注意，这并不是指人类的时间占比，因为其中大部分工作都相当机械化。

<details><summary>Original English</summary>

In the end, my answer to the question of what percentage of output should be guardrails is around a third. This was my intuition and it aligns with the data. Note that this isn’t human time because so much of this work is quite mechanical.

</details>

运营成本：9 月份，我们的 CI 支出高于 AI 支出，部分原因是使用了 Max 订阅计划；如果按 API 计量付费就不会是这样。另一个因素是能够在安静时段——比如周末和夜间——运行工厂，那时我们不需要把 token 用在其他所有事情上，而且 CI 会在人类休息时提供 guardrails。

<details><summary>Original English</summary>

Operational costs: In September, our CI spend was higher than our AI spend, in part thanks to the Max subscription, which wouldn’t have been the case on API metered usage. Also a factor was the ability to run the factory during quiet periods – like weekends and overnight – when we don’t need tokens for everything else and CI provides guardrails while humans are resting.

</details>

我喜欢将运营成本分为基础成本和速度成本。“基础”成本是运行平台的费用，无论如何我们都要支付。“速度”成本是产出的函数，因此相对于我们为业务交付的价值，它应该显得物有所值。8 月是我们完整上线的第一个月，速度成本（不含 Claude）约占基础成本的一半。

<details><summary>Original English</summary>

I like to split our running costs into base and velocity costs. ‘Base’ is the cost of running the platform; we’re paying that either way. ‘Velocity’ costs are a function of output, so they should look like good value against what we’ve delivered for the business. August was our first full month of being live, and velocity cost (excl. Claude) made up around half of the base.

</details>

guardrails 的数量不是目标，可靠的软件才是理想的结果；一切都需要创造价值。我至少每月检查一次是否确实如此。

<details><summary>Original English</summary>

The number of guardrails is not the goal, reliable software is the desired outcome; everything needs to add value. I check at least monthly that this is the case.

</details>

[阅读全文](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/)，了解更多关于 Cate 和一个小团队如何构建这座工厂、如何运营它，以及如何为现有团队“改造”工厂的细节：

<details><summary>Original English</summary>

[Read the full essay](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/) for more details on how Cate and a small team built this factory, how they operate it, and how to “retrofit” factories for existing teams:

</details>

[阅读全文](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/)

<details><summary>Original English</summary>

[Read the full essay](https://cate.blog/2026/10/27/escaping-the-no-code-platform-by-building-a-software-factory/)

</details>

### 入围佳作（Runners-up）

在这个组别中，我们特别喜欢阅读并从中获益的文章：

<details><summary>Original English</summary>

Essays we especially enjoyed reading and learning from in this category:

</details>

10 人 AI 原生初创公司的软件工厂：[Aarden](http://aarden.com/)（一家针对美国土地的 AI 原生“土地情报”初创公司）的创始 CTO Jasper Croome 撰写的《[没有规模化的速度](https://www.aarden.com/blog/speed-without-the-scale)》。这篇文章总结了一个 12 人团队（其中 4 人是软件工程师）如何每月交付 300 多个 PR。文章配有图表进行深入解释，并描述了关于 monorepo、基础设施即服务（IaaS）、agent 代码审查等方面的技术决策。[阅读全文](https://www.aarden.com/blog/speed-without-the-scale)

<details><summary>Original English</summary>

The software factory at a 10-person, AI-native startup: ‘[Speed without the Scale](https://www.aarden.com/blog/speed-without-the-scale)’ by Jasper Croome, founding CTO at [Aarden](http://aarden.com/), an AI-native ‘land intelligence’ startup for US land. A summary of how a team of 12 (of whom four are software engineers) ships 300+ PRs per month. An in-depth explanation with diagrams, and descriptions of technical decisions on monorepos, infrastructure-as-a-service (IaaS), agentic code reviews, and more. [Read the full essay](https://www.aarden.com/blog/speed-without-the-scale)

</details>

当代码变得廉价，判断力就成了本职工作：生物技术初创公司 [Plasmidsaurus](https://plasmidsaurus.com/) 的软件工程师、同时也是《[快速扩展](https://www.scalingfastbook.com/)》一书作者的 Swizec Teller 深入探讨了[一家拥有 21 名工程师的公司里开发方式的变化](https://swizec.com/blog/when-code-is-cheap-judgement-becomes-the-job)。Swizec 97% 的代码由 AI 编写，很大一部分工作是代码审查，并且他不断构建工具以实现更多 PR 的自动审查和自动合并。他总结道：“我们现在工作起来都像 staff+ 工程师了。”[阅读全文](https://swizec.com/blog/when-code-is-cheap-judgement-becomes-the-job)

<details><summary>Original English</summary>

When code is cheap, judgement becomes the job: a dive into [how development has changed at a 21-engineer company](https://swizec.com/blog/when-code-is-cheap-judgement-becomes-the-job) by Swizec Teller, who works as a software engineer at biotech startup [Plasmidsaurus](https://plasmidsaurus.com/), and is also the author of [Scaling Fast](https://www.scalingfastbook.com/). AI writes 97% of Swizec’s code, a good part of the job is reviewing, and Swizec keeps building tools to have more PRs auto-reviewed and auto-merged. He concludes: “we all work like staff+ engineers now.” [Read the full essay](https://swizec.com/blog/when-code-is-cheap-judgement-becomes-the-job)

</details>

杜比实验室（Dolby Laboratories）“棕地”（brownfield）工程的现实：工程经理 Daniel Dallos 撰写的《[Dolby OptiView 中使用 AI agent 进行棕地工程](https://l1minal.substack.com/p/brownfield-engineering-with-ai-agents)》。这是一个有趣的故事，讲述了一个成熟的工程团队如何在开发跨平台视频播放器 SDK 时使用 AI。两个 agent 分别编写两份计划，而工程师继续审查并批准所有变更。对于没有条件从头构建软件工厂的人来说，这是一篇很有价值的读物。[阅读全文](https://l1minal.substack.com/p/brownfield-engineering-with-ai-agents)

<details><summary>Original English</summary>

The reality of ‘brownfield’ engineering at Dolby Laboratories: ‘[Brownfield engineering with AI agents at Dolby OptiView](https://l1minal.substack.com/p/brownfield-engineering-with-ai-agents)’ by engineering manager Daniel Dallos. An interesting story about how a mature engineering team uses AI while working on a cross-platform video player SDK. Two agents write two plans and engineers keep reviewing and approving all the changes. It’s a useful read for anyone without the luxury of building a software factory from the ground up. [Read the full essay](https://l1minal.substack.com/p/brownfield-engineering-with-ai-agents)

</details>

在 5 人公司构建软件工厂：《[在 Aviator 构建生产力工具的经验教训](https://www.aviator.co/blog/dev-productivity-tools-ai/)》。作者 Ankit Jain 是这家开发者生产力工具初创公司的联合创始人兼 CEO，记录了团队构建自己的“软件工厂”的历程，包括一个名为 Runbooks（一个 spec 驱动的多人协作框架）的失败 AI 产品。

<details><summary>Original English</summary>

Building a software factory at a five-person company: ‘[Learnings from building productivity tools at Aviator](https://www.aviator.co/blog/dev-productivity-tools-ai/).’ The author Ankit Jain is cofounder and CEO of this dev productivity tools startup and documents the journey of the team building their own ‘software factory,’ including a failed AI product called Runbooks (a spec-driven multiplayer framework).

</details>

AI 原生初创公司的 AI 原生工程：《[Headstart 的软件工程如何改变](https://substack.com/home/post/p-222190218)》，作者是公司联合创始人 Nicole Hedley。作为一家应用 AI 服务公司，Headstart 自 2024 年以来超过 90% 的代码都由 AI 编写，但 Nicole 坚持认为 AI 在代码审查方面仍然不如人类开发者。

<details><summary>Original English</summary>

AI-native engineering at an AI-native startup: ‘[How software engineering is changing at Headstart](https://substack.com/home/post/p-222190218)’ by Nicole Hedley, who’s cofounder of the company. As an applied AI services company, Headstart has written more than 90% of its code with AI since 2024, but Nicole insists AI is still not as good at code review as human devs.

</details>

当 AI 写出 100% 的代码时：《[我们不需要更多的仪表盘](https://adilet.fyi/blog/software-changes)》，作者是总部位于西班牙马德里的 17 人 AI 初创公司 Orbito AI 的创始工程师 Adilet Gaparov。文章概述了团队的软件工厂 Ada，并探讨了他们为什么要自建工单支持系统。

<details><summary>Original English</summary>

When AI writes 100% of the code: ‘[We don’t need more dashboards](https://adilet.fyi/blog/software-changes)’ by Adilet Gaparov, founding engineer at Orbito AI, a 17-person AI startup, headquartered in Madrid, Spain. An overview of Ada, the team’s software factory, plus a look at why they build their own support ticket system.

</details>

### 特别推荐（Shout outs）

也请看一看读者们撰写的这些文章：

<details><summary>Original English</summary>

Do give these other essays by readers a peek:

</details>

EffortlessMetrics（一家帮助团队发现并自动化工作流问题的咨询公司）创始人 Steven Zimmerman 撰写的《[每周 2,000 个 PR 时，CI 成为瓶颈](https://effortless.sh/solving-the-halting-problem/)》。

<details><summary>Original English</summary>

[CI as the bottleneck at 2,000 PRs per week](https://effortless.sh/solving-the-halting-problem/) by Steven Zimmerman, founder of EffortlessMetrics, which is a consultancy that helps teams find and automate workflow problems.

</details>

在帮助工程组织采用 AI 的咨询公司工作的开发者 Brian Conn 撰写的《[极小型初创公司中软件工厂的现实](https://www.connsulting.io/blog/the-evolution-of-software-engineering)》。Brian 与拥有 3 到 7 名工程师的初创公司合作，分享了一些观察，比如人类代码审查正变得不那么常见。

<details><summary>Original English</summary>

[The reality of factories at very small startups](https://www.connsulting.io/blog/the-evolution-of-software-engineering) by Brian Conn, a builder at a consultancy helping engineering organizations to adopt AI. Brian works with startups of 3-7 engineers and shares observations such as human code reviews becoming less common.

</details>

DocuSign 的 Fellow Abhishek Chaturvedi 撰写的《[设计师在 DocuSign 提交 pull request](https://medium.com/@abhishekchaturvedi_74630/do-i-still-need-to-understand-the-code-de0d2f0ef146)》。Abhishek 构建了一个内部云端编程 agent，公司的设计师在“Fix-it day”期间用它提交了 80 个 PR。

<details><summary>Original English</summary>

[Designers pushing pull requests at DocuSign](https://medium.com/@abhishekchaturvedi_74630/do-i-still-need-to-understand-the-code-de0d2f0ef146) by Abhishek Chaturvedi, Fellow at Docusign. Abhishek built an internal cloud coding agents which designers at the company used to send 80 PRs during a ‘Fix-it day.’

</details>

Miro 的高级 AI 工程师 Theresa Fruhwuerth 撰写的《[非工程师编写 Claude Code Skills](https://miro.com/blog/build-the-builder/)》：为非工程师构建工具，让他们借助 AI 创造更多成果。

<details><summary>Original English</summary>

[Non-engineers authoring Claude Code Skills](https://miro.com/blog/build-the-builder/) by Theresa Fruhwuerth, Senior AI Engineer at Miro: building tools for non-engineers to create more with AI.

</details>

后端工程师 Irina Bednova 撰写的《[Gradient Labs 的 AI 采用之路](https://gradient-labs.ai/blog/trust-the-team-not-the-process-how-ai-adoption-evolved)》。讲述了一家为受监管行业构建工具的初创公司，如何在没有强制要求的情况下自发普及 AI 使用的故事。

<details><summary>Original English</summary>

[AI adoption at Gradient Labs](https://gradient-labs.ai/blog/trust-the-team-not-the-process-how-ai-adoption-evolved) by backend engineer Irina Bednova. A story about how AI usage spread organically without a mandate at a startup building tools for regulated industries.

</details>

Vasil Manolov 撰写的《[低预算下的 AI 工具](https://medium.com/@manolov.vasil/how-software-engineering-is-changing-4e545fc95083)》：概述了如何在每月约 30 美元的预算下构建新的 AI 工具。

<details><summary>Original English</summary>

[AI tools on a budget](https://medium.com/@manolov.vasil/how-software-engineering-is-changing-4e545fc95083) by Vasil Manolov: an overview of building new AI tooling on a budget of around $30/month.

</details>

软件咨询公司 Makimo 创始人 Michał Moroz 撰写的《[减少审查、增加验证的五种方法](https://makimo.com/blog/how-i-learned-to-review-less-and-verify-more/)》。

<details><summary>Original English</summary>

[Five ways to review less and verify more](https://makimo.com/blog/how-i-learned-to-review-less-and-verify-more/) by Michał Moroz, founder of software consultancy, Makimo.

</details>

Bosch Digital 总经理 Sinisha Djukic 撰写的《[确定性是 AI 原生软件开发中缺失的一环](https://www.linkedin.com/pulse/determinism-missing-piece-ai-native-software-sinisha-djukic-ibfpf/)》。

<details><summary>Original English</summary>

[Determinism is the missing piece of AI-native software development](https://www.linkedin.com/pulse/determinism-missing-piece-ai-native-software-sinisha-djukic-ibfpf/) by Sinisha Djukic, GM at Bosch Digital.

</details>

后端负责人 Jan Giacomelli 撰写的《[Ren Systems 内部软件工程的演变](https://jangiacomelli.com/blog/how-is-software-engineering-changing/)》。内容涉及在代码库标准化、定制 linting 和 AI 代码审查方面的投入。

<details><summary>Original English</summary>

[How software engineering changed inside of Ren Systems](https://jangiacomelli.com/blog/how-is-software-engineering-changing/) by backend lead Jan Giacomelli. Investments in codebase standardization, custom linting and AI code review.

</details>

## 2. 从内部推动组织变革（2. Organizational change from the inside）

下一组文章记录了软件工程工作在公司内部发生的变化，以及工程师们对此的感受。

<details><summary>Original English</summary>

The next category of essays documents the ways in which software engineering work has changed inside companies, and how engineers feel about it.

</details>

### 获奖作品：《揉捏黏土》（Winner: ‘Working with clay’）

[Brittany Ellich](https://bsky.app/profile/brittanyellich.com) 是 Bluesky 的产品工程师，此前曾在 GitHub 工作四年。以下节选自[她的文章](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay)（经编辑）：

<details><summary>Original English</summary>

[Brittany Ellich](https://bsky.app/profile/brittanyellich.com) is a product engineer at Bluesky, who also spent four years at GitHub. An edited excerpt from [her essay](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay):

</details>

GitHub 是一个学习使用 AI 的有趣地方。GitHub Copilot 的模型无关（model-agnostic）方法意味着我有很多机会去实验不同模型的输出效果。在计费团队工作，我非常清楚自己使用 Copilot 的程度与组织内其他人及外部相比如何。而且我还能在很多工具公开发布前就进行内部试用（dogfood），这意味着我可以在博客文章和会议演讲中有很多内容可讲。到 2025 年底，我完全成了 AI 的忠实信徒，并且非常想了解其他开发者是如何利用 AI 来扩展自己的开发能力的。

<details><summary>Original English</summary>

GitHub was an interesting place to learn to use AI. The model-agnostic approach to GitHub Copilot meant I had a lot of opportunity to experiment with outcomes from different models. Working in billing, I had a lot of understanding around how much Copilot I used compared to other people at my organization and beyond. And I had access to dogfood a lot of tools before they were available to the public, which meant I had a lot to say about them in blog posts and conference talks. By the end of 2025, I was fully AI-pilled and very interested in learning how other developers were using AI to expand their development capabilities.

</details>

今年 5 月我离开 GitHub，去 Bluesky 为 Atmosphere（[Bluesky 的网络](https://atmosphereconf.org/)）开发 AI，感觉简直是绝配。我很高兴有机会参与一项比个人更宏大的事业，加入一家规模更小、工程师都深度拥抱 AI 的公司，从而发挥出比在 GitHub 计费团队当三十名工程师之一大得多的影响力。

<details><summary>Original English</summary>

When I left GitHub in May this year, going to Bluesky to work on AI for the Atmosphere ([Bluesky’s network](https://atmosphereconf.org/)) felt like an unbelievably perfect fit. I was delighted by the opportunity to work on something bigger than myself, and to go to a smaller company of very AI-engaged engineers and have a much larger impact compared to being one of thirty engineers in billing at GitHub.

</details>

我是以产品工程师的身份起步的；我一直是一个非常[具有产品思维的工程师](https://blog.pragmaticengineer.com/the-product-minded-engineer/)，并且热衷于在不止一个领域做到出色。

<details><summary>Original English</summary>

I began as a product engineer; I’ve always been a very [product-minded engineer](https://blog.pragmaticengineer.com/the-product-minded-engineer/) and passionate about being good at more than one thing.

</details>

鉴于 AI 目前的发展水平，现在正是扩展你技能树的好时机，这样你就不会只依赖单一的、可能一夜之间被 AI 取代的技能。尽管关于 AI 的未来有很多末日论和科幻想象，但实际上没有人知道未来会是什么样子。AI 很容易在任何技能领域取得重大突破，如果那是你专精的领域，那你很可能会失业。

<details><summary>Original English</summary>

With AI advancement being where it’s at, now is a great time to expand your skillset so you aren’t dependent on a single thing that can be replaced overnight by AI. Despite much doomerism and science fiction about the future of AI, no one actually knows what the future is going to look like. AI could easily make major breakthroughs in any skill set, and if it’s one that you’ve become an expert in, then you will likely be out of a job.

</details>

如今，仅仅构建出色的软件已经不够了。你还必须涉足基础设施、产品、营销或销售。在这个任何单一技能都可能轻易变得多余的世界里，你需要不止一项技能才能保持竞争力。

<details><summary>Original English</summary>

It’s not enough to build great software anymore. You have to also get involved in infrastructure, or product, or marketing, or sales. You need more than one skill to be competitive in a world where any one of those skills can be easily made redundant.

</details>

在没有任何背景的情况下快速上手一个新领域，现在比以往任何时候都容易。在加入 Bluesky 之前，我从未在社交媒体公司工作过，信任与安全（T&S）工作对我来说是全新的。T&S 是我工作中很小但非常重要的一部分。它意味着防止人们利用我们的工具进行骚扰、传播非法内容，或者做任何他们不应该被允许做的事情。

<details><summary>Original English</summary>

Getting up to speed in a new area without any background in it is now easier than ever. I had never worked for a social media company before Bluesky, and trust and safety (T&S) work was completely new to me before this role. T&S is a small but very important part of my job. It means preventing folks from using our tool for harassment, illegal content, or just generally doing things they shouldn’t be able to.

</details>

我依靠用 AI 学习、生成实验数据，并测试我部署的新 T&S 方法，以了解它们的效果如何。如果不使用 AI 来帮助我做到这些，我根本不可能完成我在产品 T&S 方面所做的工作。

<details><summary>Original English</summary>

I relied on learning with AI, generating data to experiment, and testing the new T&S methods I put in place to understand how well they were working. There’s no way I could have done what I did on the T&S side of the product without using AI to get me there.

</details>

我并不是说在 AI 主导的世界里没有专家的容身之地；当你需要迅速了解风险和利害关系时，专家非常有帮助，但世界上通才的数量很可能会远远多于专才，这意味着能够快速采纳某个特定领域专家的建议或意见，并将其转化为实际可执行的任务，是一项至关重要的技能。

<details><summary>Original English</summary>

I’m not saying there isn’t room for experts in a world where AI is dominant; experts are extremely helpful during the times when you need to quickly understand the risks and what’s at stake, but there are likely to be a lot more generalists than specialists in the world, meaning that being able to quickly take advice or input from someone specializing in a particular role and turn that into actual work to be done is a critical skill.

</details>

当工程师使用 AI 进行开发时，我认为大型团队不再合理了。在我离开 GitHub 之前，团队仍有常规的代码审查签字流程，工作节奏也慢得多，当时我就意识到，我们团队里有太多人在同一个领域工作。完成工作根本不需要那么多人——在很多情况下，这甚至会成为一种阻碍。

<details><summary>Original English</summary>

I don’t think large teams make sense anymore when engineers are building with AI. When I was leaving GitHub and still had regular code review sign-offs, and was working at a much slower pace, I realized that there were a lot of people working in one space on my team. You just don’t need that many people to get things done – in many cases it can even become a hindrance.

</details>

这种认识令人沮丧。我不想给那些声称因为 AI 可以裁员两位数百分比的说法增添任何分量，但我认为这实际上是真的，这也是为什么现在比以往任何时候都更需要努力工作的原因。

<details><summary>Original English</summary>

This realization sucks. I don’t want to grant any weight to claims about being able to cut a workforce by some double-digit percentage due to AI, but I think it’s actually true, which is also why it’s important to work harder now than ever.

</details>

好消息是，我认为软件存在着巨大的潜在需求。我仍然希望软件岗位的总数不会减少。这只是意味着巨头公司可能会变少，而更多的人会在规模较小的公司工作。作为最近完成这种转变的人，我可以说这种感觉相当不错。

<details><summary>Original English</summary>

The good news is that I think there is a lot of latent demand for software. I’m still hopeful that the overall number of software jobs is not going to reduce. It just means that there may be fewer giant mega-corporations, and more folks working at smaller companies. Having made that switch recently, I can say it’s pretty nice.

</details>

深度拥抱 AI 令人精疲力竭。在所有围绕 AI 的积极声音中，我认为现实地看待它在日常工作中的意义也很重要。做一个极度拥抱 AI 的开发者非常累人：不断地重构我的开发环境、同时在多件事情之间进行上下文切换，以及承担大量日常开发工作之外的职责，这些事情加起来很多，我感到非常疲惫。

<details><summary>Original English</summary>

Being AI-pilled is exhausting. With all the positivity around AI, I think it’s also important to be realistic about what it means day-to-day. Being an extremely AI-pilled developer is exhausting: re-rolling my development setup constantly, context switching between many things at a time, and taking on a lot of responsibilities outside of my normal development work is a lot, and I’m pretty tired.

</details>

基于 AI 进行构建需要学习大量安全知识和 guardrails，坦白说我对此一直没什么兴趣，比如构建隔离的测试环境来开展工作。它引发了一种全天候在线的文化，我觉得自己至今还没有掌握好应对之道。我的工作变得非常分散。有些日子我在规划新功能，有些日子我在规划我们应用的沟通传播，还有些日子我在访谈用户并为我们的产品提供支持。我的工作日变得比以前难以预测得多，虽然它在智力上很有刺激性，也让我以一种非常令人满足的方式感到受到挑战，但它同样令人精疲力竭。

<details><summary>Original English</summary>

Building on AI requires a lot of security learning and guardrails that I quite frankly have never been that interested in learning, like building isolated test environments to work from. It invokes an always-on culture that I still don’t think that I’ve mastered. My job is all over the place. Some days I’m planning new features, other days I’m planning communications for our app, and other days I’m interviewing users and providing support for our product. My workday is much less predictable than it used to be, and while it’s intellectually stimulating and I feel challenged in a very satisfying way, it’s also exhausting.

</details>

试图在这个世界上保持竞争力很难，而且我关于“尝试扩展技能树、成为更偏向通才的人”的理论很有可能是错的。

<details><summary>Original English</summary>

Trying to stay competitive in this world is hard, and there’s a solid chance my theory of trying to expand my skillset and be more of a generalist could be wrong.

</details>

这在经济、政治和社会上也是一个极其不确定的时代。我有孩子；十年后他们到底会做什么工作，我应该鼓励他们去探索什么？也许 STEM 真的会留给机器人，我其实应该鼓励他们去追求自己的艺术热情，因为等他们成年时，那可能是唯一剩下的选择了。

<details><summary>Original English</summary>

It’s also such an uncertain time economically, politically, and socially. I have kids; what the hell are they going to be doing for work in a decade from now, what should I be encouraging them to explore? Maybe STEM will truly be left up to the robots and I should actually be encouraging them to follow their artistic passions as that may be the only option available when they become adults.

</details>

我们都在尽力猜测未来会是什么样子。有些人会猜对，但这其实更多靠的是运气。如果说我从曲折的职业道路中学到了什么，那就是做更多种类的事情会带来更多机会。当你在构建软件之外做很多事情时，比如写作、演讲或画搞怪漫画，它会给你一套额外的技能组合，帮助你脱颖而出。所以，我想这就是给我的孩子们的建议：去做很多不同的事情，追随那些能带来喜悦的事物。不要局限于只做一件事，因为你永远不知道那件事什么时候就不再够用了。”

<details><summary>Original English</summary>

We’re all just making our best guesses on what the future will be. Some will be right, but that’s really more about luck than anything else. If there’s one thing I’ve learned from my meandering path through my career, it’s that doing a larger variety of things has led to more opportunities. When you do lots of things outside of building software, like writing, speaking, or drawing silly comics, it gives you an additional skill set that can help set you apart from others. So, I suppose that’s the advice for my kids: do lots of different things and follow what sparks joy. Don’t get stuck doing just one thing because you never know when that one thing won’t be enough anymore.’

</details>

[阅读 Brittany 的全文](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay)，了解更多关于 Bluesky 团队如何运作的细节，以及为什么她认为自己构建的应用“好用”，比她使用 AI 的多少或方式更重要。

<details><summary>Original English</summary>

[Read Brittany’s full essay](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay) for more details on how the Bluesky team operates, and why she believes it’s more important that the app she builds is “good”, rather than how much or how she uses AI.

</details>

[阅读全文](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay)

<details><summary>Original English</summary>

[Read the full essay](https://brittany-ellich.offprint.app/a/3mypjxxufes23-working-with-clay)

</details>

### 入围佳作（Runners-up）

该类别中我们喜欢的其他文章：

<details><summary>Original English</summary>

Other essays in this category that we enjoyed:

</details>

根据资深性能工程师 Jacob Groß 在他的文章《[Framer 的软件工程正在如何变化](https://kurtextrem.de/posts/engineering-at-framer)》中的说法，更多 AI 并不意味着更少工程师。2025 年，Framer 冻结了招聘，因为 AI 增加了生成的 PR 数量。但 PR 变得更复杂了，周转时间实际上增加了。虽然写代码变快了，但审查代码并没有变快。[阅读全文](https://kurtextrem.de/posts/engineering-at-framer)

<details><summary>Original English</summary>

More AI does not mean fewer engineers, according to Staff Performance Engineer, Jacob Groß, in his essay ‘[How software engineering is changing at Framer](https://kurtextrem.de/posts/engineering-at-framer).’ In 2025, Framer froze hiring because AI had increased the number of PRs produced. But the PRs got more complex and turnaround time actually went up. While writing the code became faster, reviewing it did not. [Read the full essay](https://kurtextrem.de/posts/engineering-at-framer)

</details>

手写代码在 Mercedes-Benz 逐渐消失。在《[Mercedes-Benz 的软件工程正在如何变化](https://paulo-aragao.com/post/ai-software-engineering-mercedes-benz/)》中，高级软件工程师 Paulo Aragao 总结了负责任的 AI 使用和 AI 倡议等实践。他还写到了害怕错过、孤立感以及被文档淹没等问题。

<details><summary>Original English</summary>

Hand-written code fading out at Mercedes-Benz. In ‘[How software engineering is changing at Mercedes-Benz](https://paulo-aragao.com/post/ai-software-engineering-mercedes-benz/),’ senior software engineer Paulo Aragao summarizes practices like responsible AI usage and AI initiatives. He also writes about things like fear of missing out, isolation, and being overloaded by documentation.

</details>

在 AI 原生初创公司中增加摩擦的理由：在《[即使我们的玩法变了，游戏规则依然没变](https://arthurshi.bearblog.dev/the-game-hasnt-changed-even-if-the-way-we-play-has/)》这篇文章中，总部位于旧金山的 AI 原生销售与营收初创公司 [Monaco](https://www.monaco.com/) 的创始工程师 Arthur Shi 深入探讨了几乎所有代码都是如何由 AI 生成的，但今年早些时候，一系列事故困扰了向使用 AI 的转型。

<details><summary>Original English</summary>

The case for adding friction to an AI-native startup: in the piece ‘[The game hasn’t changed, even if the way we play has](https://arthurshi.bearblog.dev/the-game-hasnt-changed-even-if-the-way-we-play-has/)’, Arthur Shi, founding engineer at [Monaco](https://www.monaco.com/), an AI-native sales and revenue startup headquartered in San Francisco, gets into how nearly all code is AI-generated, but earlier this year, a series of incidents plagued the transition to using AI.

</details>

强制规定“不再手写代码”：dbt Labs 的软件工程师 Junaid Rahim 撰写的《[如今，充实的一天看起来不一样了](https://junaid.foo/posts/good-days-work)》。今年一月，该公司创始人强制要求新系统不能包含手写代码。Junaid 回忆说这个过渡相当艰难，我们很欣赏他对好坏两方面的坦诚。[阅读全文](https://junaid.foo/posts/good-days-work)

<details><summary>Original English</summary>

“No more hand-written code” by mandate: ‘[A good day’s work looks different now](https://junaid.foo/posts/good-days-work)’ by Junaid Rahim, Software Engineer at dbt Labs. In January this year, the company’s founder mandated that new systems cannot include hand-written code. Junaid recalls the transition was pretty rough, and we appreciate his honesty on both the good and the bad. [Read the full essay](https://junaid.foo/posts/good-days-work)

</details>

一位最初对 AI 持怀疑态度的人在《[machtfit 的软件工程正在如何变化](https://medium.com/@diptigautam/how-software-engineering-is-changing-at-machtfit-e1f804ecbcc5)》中讲述了 AI 的采用过程。Dipti Gautam 是柏林 B2B 平台 machtfit 的软件工程师。Dipti 是七人团队中最后一个采用 agentic coding 的人，她盘点了哪些方面变好了，哪些方面变糟了。[阅读全文](https://medium.com/@diptigautam/how-software-engineering-is-changing-at-machtfit-e1f804ecbcc5)

<details><summary>Original English</summary>

An initial AI skeptic recounts how AI adoption went in ‘[How software engineering is changing at machtfit](https://medium.com/@diptigautam/how-software-engineering-is-changing-at-machtfit-e1f804ecbcc5).’ Dipti Gautam is a software engineer at Berlin-based B2B platform, machtfit. Dipti was the last on a team of seven to adopt agentic coding, and takes stock of what has gotten better or worse. [Read the full essay](https://medium.com/@diptigautam/how-software-engineering-is-changing-at-machtfit-e1f804ecbcc5)

</details>

### 特别推荐（Shout outs）

感谢以下所有撰写关于 AI 如何改变团队和公司的文章的作者；它们都是非常精彩的案例研究：

<details><summary>Original English</summary>

Thank you to everyone who wrote the essays below about how AI is changing teams and companies; they’re fascinating case studies:

</details>

[从领导百人团队到经营 4 人 AI 原生公司](https://andyhartnett.com/blog/how-software-engineering-is-changing)：Andrew Hartnett 辞去了领导近百人组织的工程副总裁职位，去领导一家 AI 原生初创公司。

<details><summary>Original English</summary>

[From leading a 100-person team to running 4-person AI-native company](https://andyhartnett.com/blog/how-software-engineering-is-changing): Andrew Hartnett left his VP of Engineering job heading up a nearly 100-person org, to lead an AI-native startup.

</details>

[AI 不仅改变了编程，还改变了 Delivery Hero 的文化](https://www.linkedin.com/pulse/ai-transformed-just-coding-also-culture-sojjwal-kelkar-ijgef)：Delivery Hero 的工程经理 Sojjwal Kelkar 列举了这家柏林外卖初创公司的工程实践是如何发生显著变化的。

<details><summary>Original English</summary>

[AI transformed not just coding, but also culture at Delivery Hero](https://www.linkedin.com/pulse/ai-transformed-just-coding-also-culture-sojjwal-kelkar-ijgef): Sojjwal Kelkar, Engineering Manager at Delivery Hero lists how engineering practices have significantly changed at the Berlin-based food delivery startup

</details>

[一家日本公司的开发者速度提升了 33 倍](https://qylog.vercel.app/writing/pe-essay-2026)，作者是日本一家系统集成商公司的软件工程师 Qin Yinglan。由于复杂性，在 AI 出现之前将 C# 支付模块迁移到 Java 大约需要近三年时间，但 Qin 借助 AI 在一个月内就完成了所有工作。

<details><summary>Original English</summary>

[A 33-fold increase in developer speed at a Japanese company](https://qylog.vercel.app/writing/pe-essay-2026) by Qin Yinglan, who is a software engineer at a Japanese systems integrator company. Migrating a C# payments module to Java would have taken nearly three years before AI due to the complexity, but Qin completed all the work in a single month with AI.

</details>

[带领 650 名工程师步入“agentic 时代”](https://engleadership.substack.com/p/our-ai-transformation-journey-so)：VistaPrint 的工程执行副总裁 Adam Denenberg 分享了他们是如何实现这一目标的，包括为期八周的训练营、200 多个共享 skills 等。

<details><summary>Original English</summary>

[Bringing 650 engineers into the “agentic era”](https://engleadership.substack.com/p/our-ai-transformation-journey-so): Adam Denenberg, EVP of Engineering at VistaPrint, shares how they achieved it, including through an eight-week bootcamp, 200+ shared skills, and more.

</details>

[一家围绕 AI 重组的产品公司](https://barmac.dev/blog/how-software-engineering-is-changing/)，作者是工作流自动化平台 Camunda 的高级软件工程师 Maciej Barelkowski。

<details><summary>Original English</summary>

[A product company reorganizes itself around AI](https://barmac.dev/blog/how-software-engineering-is-changing/) by Maciej Barelkowski, Senior Software Engineer at Camunda, a workflow automation platform.

</details>

[一家设计师也会发布生产代码的公司](https://www.ersin.nz/articles/travel-advisory-2026)，作者是新西兰道路施工协调平台 myWorksites 的产品工程负责人 Ersin Buckley。

<details><summary>Original English</summary>

[A company where designers also ship production code](https://www.ersin.nz/articles/travel-advisory-2026) by Ersin Buckley, Product Engineering Lead at myWorksites, a New Zealand-based platform for coordinating roadworks.

</details>

[在 AI 原生公司，AI 依然不是银弹](https://victorgram.com/blog/still-no-silver-bullet)，作者是丹麦旅游预订网站 [Tryp.com](http://tryp.com/) 的联合创始人兼基础设施负责人 Victor Gram Thomsen，该网站使用 AI 来创建低成本旅游套餐。

<details><summary>Original English</summary>

[AI is still no silver bullet at AI-native companies](https://victorgram.com/blog/still-no-silver-bullet) by Victor Gram Thomsen, cofounder and Head of Infrastructure at [Tryp.com](http://tryp.com/), a Danish travel booking site using AI to create low-cost trip packages.

</details>

[金融科技公司 Clair 如何在 agentic 世界中协作](https://getclair.com/about/news/clair-collaborating-agentic-world)，作者是总部位于纽约的 HR 科技公司的资深主任工程师 Rob Ambrose。

<details><summary>Original English</summary>

[How fintech Clair is collaborating in the agentic world](https://getclair.com/about/news/clair-collaborating-agentic-world) by senior staff engineer Rob Ambrose at the New York-headquartered HR tech company.

</details>

[非工程师构建并运行生产工具](https://hellorumi.ai/blog/engineering-transformation-at-taleemabad) 讲述了巴基斯坦教育非营利组织 Taleemabad 的工程转型故事，作者是 Chief of Agentic Staff Mashhood Rastgar。

<details><summary>Original English</summary>

[Non-engineers building and running production tools](https://hellorumi.ai/blog/engineering-transformation-at-taleemabad) is the story of engineering transformation at Taleemabad, written by Chief of Agentic Staff Mashhood Rastgar. Taleemabad is an educational nonprofit in Pakistan.

</details>

## 3. 资深工程师的反思（3. Reflections from veteran engineers）

我们非常看重那些积累了数年乃至数十年经验的技术专业人士的观点。对于那些深思熟虑地采用 AI、反思它在哪些地方有效并对其弊端保持警惕的人来说尤其如此。这种来之不易的视角带来了那些刚入行或最近加入行业的人所不具备的洞察力。

<details><summary>Original English</summary>

We very much value the perspectives of tech professionals who have racked up years and decades of experience. This is especially true for folks who are thoughtful about adopting AI, reflect on where it works, and exercise caution about its downsides. This hard-won perspective brings the benefit of insights which aren’t available to folks who are new in the industry, or recently joined.

</details>

### 获奖作品：一位老程序员在变化中的软件领域的故事（Winner: Tales of an old programmer in a changing software field）

节选并编辑自 Adam Tornhill 的[文章](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing)。他是代码分析工具 [CodeScene](https://codescene.com/) 的创始人，也是《[你的代码就像犯罪现场](https://pragprog.com/titles/atcrime2/your-code-as-a-crime-scene-second-edition/)》一书的作者。

<details><summary>Original English</summary>

Edited excerpt from [the essay](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing) by Adam Tornhill. He’s the founder of code analysis tool [CodeScene](https://codescene.com/) and author of the book, ‘[Your Code as a Crime Scene](https://pragprog.com/titles/atcrime2/your-code-as-a-crime-scene-second-edition/).’

</details>

“明年，我将庆祝自己成为程序员 40 周年。对于一个与一年前截然不同的角色来说，这是一个值得纪念的周年。2025 年 9 月的某一天，我写下了自己最后一行手写代码。我不打算再回头了。agentic coding 消除了团队内部协作中几个传统的障碍，同时在我们的任务上带来了平均 2-3 倍的提速。

<details><summary>Original English</summary>

‘Next year, I’m celebrating 40 years as a programmer. It’s an anniversary for a role that is radically different today than just a year ago. Sometime in September 2025, I wrote my final line of code by hand. I’m not planning on going back. Agentic coding has removed several traditional obstacles around intra-team coordination, as well as delivering an average speedup of 2-3x on our tasks.

</details>

CodeScene 的产品由一个 10 名工程师的小团队构建和维护。我们的核心分析引擎已经演进了十年。与此同时，我们也在构建新产品，这意味着我们得以在两种不同的情况下体验 AI：全新项目（greenfield），以及一个有十年历史的代码库。

<details><summary>Original English</summary>

CodeScene’s products are built and maintained by a small team of 10 engineers. Our core analysis engine has evolved for a decade. At the same time we’re building new products, which means we get to experience AI in two different situations: greenfield, plus a ten-year-old codebase.

</details>

agent 登场，TDD 退场

<details><summary>Original English</summary>

Enter agents, exit TDD

</details>

在过去的 25 年里，测试驱动开发（TDD）一直是我默认的编程模式。它一直是底层设计中非常宝贵的技术。它允许人类程序员以非常契合我们认知的方式增量设计代码：通过可见的进度，在小增量中解决更大的问题。

<details><summary>Original English</summary>

Test-Driven Development (TDD) has been my default programming mode for 25 years. It’s been an invaluable technique for low-level design. It allows the human programmer to incrementally design code which aligns nicely with our cognition: tackle larger problems in small increments with visible progress.

</details>

但对于 agent 来说，我们可以迈出更大的步子。事实上，我们需要迈出更大的步子才能实现任何有意义的提速，否则就没有太多动力去承受 AI 带来的明显更具挑战性的流程。

<details><summary>Original English</summary>

For agents though, we can take larger steps. In fact, we need to take larger steps to achieve any meaningful speedup, otherwise there’s not much motivation for the significantly more challenging process that comes with AI.

</details>

如今，一次 agentic 迭代所做的事情，在以前可能要跨越数十个红-绿-重构循环以及大量小的设计决策。现在，这一切都在一次扫荡中完成。因此，TDD 必须退场。

<details><summary>Original English</summary>

Today, one agentic iteration does what would have previously spanned tens of red-green-refactor cycles with tons of small design decisions. Now, it’s all done in one sweep. So, TDD had to go.

</details>

超越代码审查：强制执行你未检查的内容

<details><summary>Original English</summary>

Beyond code reviews: enforce what you don’t inspect

</details>

作为开发者，我们要对自己写的所有代码负责。AI 并不会改变这一点。但我们需要高效地利用时间：试图详细掌握生成的代码已经不再高效。如果我们尝试这样做，基本上就会把自己变成遗留代码维护者，这既浪费时间又耗费认知精力。

<details><summary>Original English</summary>

As developers, we are accountable for all code we write. AI does not change that. But we need to use our time effectively: trying to grasp generated code in detail is no longer efficient. If we tried, then we’d basically turn ourselves into legacy code maintainers, which is both wasteful and cognitively effortful.

</details>

因此，我不得不接受自己将不再了解每一行代码。事实上，我从来不读所有 AI 生成的代码。但是——这一点很重要——我让自己读的代码物有所值。

<details><summary>Original English</summary>

So, I had to accept that I will no longer know every line of code. In fact, I never read all AI-generated code. But – and this is important – I make the code I do read count.

</details>

它的运作方式是建立高层测试作为人类与 agent 之间的抽象边界。一旦我完成了对想要构建内容的计划迭代，我会要求 agent 首先生成这些测试。我把 90% 或更多的人工审查时间都花在这些高层测试上。

<details><summary>Original English</summary>

The way this works is by erecting high-level tests as human/agent abstraction boundaries. Once I’m done iterating on a plan for what I want to build, I ask the agent to generate those tests first. I spend 90% or more of my manual review time on those high-level tests.

</details>

与 TDD 不同，我不太关心单个构建块会是什么样子。我关心的是：a) 代码可以通过 agent 进行维护，以及 b) 架构能够经受住考验。代码可维护性在很大程度上是通过确定性工具自动实现的，比如 linter 和通过我们的 MCP 进行的代码健康检查，并辅以内部定制的特定领域规则扩展。这种确定性是关键；我们不想把代码库的未来押在 Claude 某天心情好不好上。

<details><summary>Original English</summary>

Unlike TDD, I don’t care much about what the individual building blocks will look like. What I do care about is, a) that the code is maintainable via agents, and b) that the architecture holds up. Code maintainability is largely automated via deterministic tools like linters and code health checks via our MCP, complemented with in-house custom-built domain-specific rule extensions. This determinism is key; we don’t want to bet the future of our codebase on Claude having a good day.

</details>

从失败中学习：适应不确定性

<details><summary>Original English</summary>

Learning from failure: adapting to uncertainty

</details>

更具体地说，是每个任务中固有的不确定性决定了 AI 自主权与人类参与之间的平衡。

<details><summary>Original English</summary>

More specifically, it’s the inherent uncertainty in each task that determines the balance of AI-autonomy vs. human involvement.

</details>

考虑一个 bug 修复：这些通常是局部的且自然受限，因此 agent 可以依赖现有的测试和代码中已建立的模式。因此，检查修复的证据（即一个新的测试用例）就足够了。我从来不检查代码本身。不过，我确实会先要求 agent 创建一个用于复现该 bug 的失败测试用例。（这种复式记账法是 TDD 幸存下来的一部分）。我遇到过好几次这样的情况：AI 对失败测试的反应是直接删除它，或者修改测试条件以匹配错误的代码。呼。

<details><summary>Original English</summary>

Consider a bug fix: these are typically local and naturally constrained, so agents can lean on existing tests and the patterns established in the code. Hence, it’s enough to inspect the evidence of the fix, which means a new test case. I never check the code itself. However, I do start by requiring that the agents create a failing test case for reproducing the bug first. (This double-entry bookkeeping is a part of TDD that has survived). I’ve had several situations where the AI responded to a failing test by either deleting it, or changing the test condition to match the erroneous code. Phew.

</details>

现在，将这种场景与构建新功能进行对比。有些功能已经被充分理解，不确定性很低。在这里，我通常可以依靠 agent 按照前面讨论的方式，从高层测试出发一次性驱动完成。但我必须积极参与定义验收标准。

<details><summary>Original English</summary>

Now, contrast that scenario with building a new feature. Some features are well-understood and carry low uncertainty. Here, I can usually count on agents to drive them from high-level tests in one sweep, as discussed earlier. But I have to be actively involved to define the acceptance criteria.

</details>

然而，最有趣的任务并不是这样的。我们公司的竞争优势在于我们的指标基于研究——真正的、经过同行评审的研究。创新很有动力，但它也从来不是一个简化的流程。相反，我们来自研究的想法伴随着巨大的不确定性，有时这种不确定性在于想法的实用性；在几乎所有情况下，它都关乎扩展我们对问题本身的理解。为了学习，我们必须留在循环中。学习是一个主动的心智过程，检查 LLM 的摘要不太可能奏效。

<details><summary>Original English</summary>

Still, the most interesting tasks aren’t anything like this. Our company’s competitive edge is that we base our metrics on research – the real kind with peer reviews. Innovation is motivating, but it’s also never a streamlined process. Rather, our ideas from research come with massive uncertainty and sometimes this uncertainty lies in the practicality of an idea; in almost all cases it’s about expanding our understanding of the problem itself. To learn, we must stay in the loop. Learning is an active mental process, and inspecting an LLM summary is unlikely to do the trick.

</details>

我是吃过苦头才学到这一点的，此前有好几次我们不得不废弃整个分支从头开始，尽管已经花了一天或更多时间试图挽救一个行不通或没人真正理解的“解决方案”。

<details><summary>Original English</summary>

I learned this the hard way after multiple times when we had to scrap a whole branch and start over despite spending a day or more on trying to rescue a “solution” that didn’t work or nobody really understood.

</details>

开发者体验：尚未解决的 agentic 问题

<details><summary>Original English</summary>

Developer experience: the unsolved agentic problem

</details>

我还注意到，agentic coding 伴随着一种我在过去从未经历过的心理成本：决策疲劳。

<details><summary>Original English</summary>

I’ve also noticed that agentic coding comes with a mental cost that I never experienced in the old days: decision fatigue.

</details>

这种反馈循环是人类解决问题的一个特征，而不是一个需要解决的问题。挑战在于手动编程有一个自然的节奏机制，而 agent 压缩了这个时间线。这是心理学家称之为“决策疲劳”的经典问题：我们的决策质量会随着连续的选择而恶化。由此产生的认知负荷是真实存在的。

<details><summary>Original English</summary>

This feedback loop is a feature of human problem solving and is not a problem to be solved. The challenge is that manual coding has a natural pacing mechanism, whereas agents compress that timeline. It’s a classic problem that psychologists call ‘decision fatigue’: the quality of our decisions deteriorates with continuous choices. The resultant cognitive load is real.

</details>

因此，我发现 agentic coding 比传统方式更耗费精力。事实上，我很少能坚持超过几个小时而不需要长时间休息。哦，多么讽刺：我原本的问题是编程时间太少，现在却在抱怨编程时间太多！

<details><summary>Original English</summary>

Consequently, I find that agentic coding is more draining than the old-school way. In fact, I can rarely sustain it for more than a couple of hours without needing an extended break. Oh, the irony: I’m complaining about too much coding time when my original problem was having too little!

</details>

为了避免无聊，人们很容易忍不住并行开始第二个和第三个任务，只是为了让自己保持忙碌。这往往是一个错误，因为 agent 可以扩展，但人类的注意力不能。我试图通过设定一条个人规则来避免这种诱惑：我可以有一个不需要我时刻看管的长期维护 agent，以及唯一一个需要我集中注意力的核心任务。这是一个对我有效的平衡。

<details><summary>Original English</summary>

To avoid getting bored, it’s tempting to embark on a second and third task in parallel, just to stay busy. This is often a mistake as agents scale, but human attention doesn’t. I try to avoid that temptation by setting a personal rule: I can have one long-running maintenance agent that I don’t need to babysit, and only one focus task that demands my attention. It’s a balance that works for me.

</details>

与 agent 一起编程感觉仍然像是在编程；只是更难了。对于架构失误和捕获不足的需求，agent 是毫不留情的。再加上认知上的挑战，一幅图景开始浮现：agentic coding 不会意味着更少的工程工作。相反，它将意味着更多的工程工作，只是处于更高的层面，并跨越更广泛的技能组合。

<details><summary>Original English</summary>

Coding with agents still feels like programming; it’s just harder. Agents are relentless when it comes to architectural slips and poorly captured requirements. Add in the cognitive challenges and a picture starts to emerge: agentic coding won’t mean less engineering. Rather, it will be more engineering, but at a higher level and spanning a broader skill set.

</details>

[阅读 Adam 的全文](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing)，了解更多经验和故事，比如一位同事在三小时内将公司的 Python MCP 服务器重写为 Rust，以及为什么 Adam 现在认为合并冲突是一种架构上的“坏味道”，可能预示着更深层次的问题。

<details><summary>Original English</summary>

[Read Adam’s full essay](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing) for more learnings and stories such as a colleague who rewrote the company’s Python MCP server to Rust in three hours, and why Adam now thinks that merge conflicts are an architectural ‘smell’ that could indicate deeper problems.

</details>

[阅读全文](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing)

<details><summary>Original English</summary>

[Read the full essay](https://adamtornhill.substack.com/p/tales-of-an-old-programmer-in-a-changing)

</details>

### 入围佳作（Runners-up）

我们还推荐以下文章，其中有很多值得学习的地方：

<details><summary>Original English</summary>

We also recommend the essays below, which contain plenty to learn from:

</details>

工程变得如此之快，以至于 QA 招聘也必须加速：《[Broadwise 的软件工程正在如何变化](https://docs.google.com/document/d/1VOyqjmzdD5Zub0IWyjhBCSB1z6h50mQWiposC0Vk7EM/edit?usp=sharing)》这篇文字介绍了一家位于德国、拥有 70 名员工的公司，该公司制作会议和董事会治理软件。团队负责人 Pavlo Honcharenko 分享了在采用 GitHub Copilot agents 之后，工程师的交付速度变得如此之快，以至于 QA 无法跟上验证输出的速度。因此，该公司既在自动化更多的 QA 流程，也在招聘更多的 QA 工程师。[阅读全文](https://docs.google.com/document/d/1VOyqjmzdD5Zub0IWyjhBCSB1z6h50mQWiposC0Vk7EM/edit?usp=sharing)。

<details><summary>Original English</summary>

Engineering is getting so fast that QA hiring also has to speed up: The essay ‘[How software engineering is changing at Broadwise](https://docs.google.com/document/d/1VOyqjmzdD5Zub0IWyjhBCSB1z6h50mQWiposC0Vk7EM/edit?usp=sharing)’ is about a 70-person company in Germany that makes meeting and board governance software. Team lead, Pavlo Honcharenko, shares how after adopting GitHub Copilot agents, engineers started to ship so much faster that QA could not keep up with verifying the output. So, the company is both automating more QA flows and hiring more QA engineers. [Read the full essay](https://docs.google.com/document/d/1VOyqjmzdD5Zub0IWyjhBCSB1z6h50mQWiposC0Vk7EM/edit?usp=sharing).

</details>

通过一位主任工程师的视角看在 Atlassian 的两年：《[两年的 AI 改变了 20 年的习惯](https://reflectoring.io/two-years-of-ai-changed-20-years-of-habits/)》，作者是 Atlassian 主任工程师 Tom Hombergs。他深入探讨了工作如何从 2024 年变化到今天变得“彻底拥抱 AI”，包括最近做出的激进决定，比如归档所有 runbooks 以便从头开始。[阅读全文](https://helsachan.substack.com/p/working-at-meq-how-ai-is-changing)

<details><summary>Original English</summary>

Two years at Atlassian, through the lens of a principal engineer: ‘[Two years of AI changed 20 years of habit](https://reflectoring.io/two-years-of-ai-changed-20-years-of-habits/),’ by Tom Hombergs, Principal Engineer at Atlassian. He gets into how work changed from 2024, to becoming “AI-pilled” today, including recent radical decisions like archiving all runbooks in order to start from scratch. [Read the full essay](https://helsachan.substack.com/p/working-at-meq-how-ai-is-changing)

</details>

同样的团队，两倍的工作量：《[AI 对小团队的影响](https://docs.google.com/document/d/1_1OW7naRpTyTEDm8myfnuXtZFh8lDpS_uCm9-fxcLY0/edit?usp=sharing)》，作者是拥有 30 多年经验的工程师 Ryan Cogswell。Ryan 在明尼苏达州的 Data Solution International (DSI) 工作，这是一家拥有五人开发团队、提供员工调查和 360 度反馈软件的企业。他的文章还包含关于产出、实践以及挑战多任务处理极限的数据点。我们之前曾报道过 [Ryan 转型到 AI 工程角色的故事](https://newsletter.pragmaticengineer.com/i/159841910/2-onboarding-to-ai-engineering-as-a-software-engineer)。

<details><summary>Original English</summary>

Same team, twice the work: ‘[The impact of AI on a small team](https://docs.google.com/document/d/1_1OW7naRpTyTEDm8myfnuXtZFh8lDpS_uCm9-fxcLY0/edit?usp=sharing)’ by Ryan Cogswell, an engineer with 30+ years of experience. Ryan works at the Minnesota-based Data Solution International (DSI), a business with a five-person dev team providing employee surveys and 360-feedback software. His essay also features data points on output, practices, and pushing the limits of multitasking. We previously covered [Ryan’s story](https://newsletter.pragmaticengineer.com/i/159841910/2-onboarding-to-ai-engineering-as-a-software-engineer) of transitioning to an AI Engineering role.

</details>

[![](https://substackcdn.com/image/fetch/$s_!vloo!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F532d4810-cbb3-476d-b214-ca6c9b5162c0_1544x610.png)](https://substackcdn.com/image/fetch/$s_!vloo!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F532d4810-cbb3-476d-b214-ca6c9b5162c0_1544x610.png)

变更文件数量五年的“稳定”：但在 2026 年，这一指标开始明显增长。来源：Ryan Cogswell 的《[AI 对小团队的影响](https://docs.google.com/document/d/1_1OW7naRpTyTEDm8myfnuXtZFh8lDpS_uCm9-fxcLY0/edit?usp=sharing)》

<details><summary>Original English</summary>

Five years of “stability” in the number of files changed: but in 2026, this metric started to visibly grow. Source: ‘[The impact of AI on a small team](https://docs.google.com/document/d/1_1OW7naRpTyTEDm8myfnuXtZFh8lDpS_uCm9-fxcLY0/edit?usp=sharing)’ by Ryan Cogswell

</details>

### 特别推荐（Shout outs）

更多来自资深工程师的反思：

<details><summary>Original English</summary>

More reflections from experienced engineers:

</details>

在数小时而非数周内构建新服务：《[AI 如何改变 MEQ 的软件工程](https://helsachan.substack.com/p/working-at-meq-how-ai-is-changing)》。MEQ 是一家拥有 60 名员工的澳大利亚公司，生产用于测量肉类质量的硬件和软件。机器学习工程师 Helsa Chan 讨论了 AI 如何让繁琐的工作变得更快，“传统的”代码审查如何逐渐消失，以及使用 AI 工具进行更孤立工作的弊端。

<details><summary>Original English</summary>

Building a new service in hours, not weeks: ‘[How AI is changing software engineering at MEQ](https://helsachan.substack.com/p/working-at-meq-how-ai-is-changing).’ MEQ is a 60-person Australian company producing hardware and software to measure the quality of meat. ML Engineer Helsa Chan discusses how AI makes mundane work faster, how “traditional” code reviews are fading, and the downsides of working in more isolation with AI tools.

</details>

《[谜题从来不是工作本身](https://x.com/leo_guinan/status/2109375239914496122)》，作者是 Vext Lab 研究员 Leo Guinan。Leo 认为，我们工程师的工作是构建用于验证 AI 输出的系统。

<details><summary>Original English</summary>

‘[The puzzles were never the job](https://x.com/leo_guinan/status/2109375239914496122)’ by Leo Guinan, researcher at Vext Lab. Leo argues that the job of us engineers is to build systems that verify the output of AI.

</details>

[专家的消亡](https://jordanterry.co.uk/the-death-of-aspecialist)，作者是 Etsy 软件工程师 Jordan Terry。Jordan 写到了 LLM 如何减少工程师之间的知识共享，以及开发者之间的交流确实变少了。

<details><summary>Original English</summary>

[The death of a specialist](https://jordanterry.co.uk/the-death-of-aspecialist) by Jordan Terry, software engineer at Etsy. Jordan writes about how LLMs reduce knowledge sharing between engineers, and the fact that there’s simply less communication between devs.

</details>

[一位休闲游戏工程师在 AI 革命期间的旅程](https://kobosoft.com/blog/the-journey-of-a-casual-games-engineer-during-the-ai-revolution)，作者是 Kobosoft Interactive 的创始人兼 CEO、同时也是兼职手机游戏工程师的 Alan Morales。Alan 捡起了一个旧项目，并在短短几周内利用业余时间完成了他的游戏。

<details><summary>Original English</summary>

[The journey of a casual games engineer during the AI revolution](https://kobosoft.com/blog/the-journey-of-a-casual-games-engineer-during-the-ai-revolution) by Alan Morales, founder and CEO of Kobosoft Interactive, and a mobile games engineer on the side. Alan picked up an old project and finished his game in just a few weeks, on the side.

</details>

## 要点总结（Takeaways）

呼！在[第一部分](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge)和今天的第二部分之间，我们重点介绍了 82 篇不同的文章。非常感谢每一位在这个变革的时代抽出时间写下自己技术行业个人经历的人。这些文章来自 27 个国家，主要由初创公司、小公司的工程师以及来自 Google、Atlassian、Etsy 和 Mercedes-Benz 等知名企业的工程师撰写。

<details><summary>Original English</summary>

Phew! Between [Part 1](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge) and Part 2 today, we’ve spotlighted 82 different essays. Thank you very much to everyone who took the time to write down their personal experiences in tech at this time of change. The essays came from 27 countries, mostly written by engineers at startups, small companies, as well as from engineers working at the likes of high-profile places like Google, Atlassian, Etsy, and Mercedes-Benz.

</details>

在这些文章中，我们观察到了一些共同的主题：

<details><summary>Original English</summary>

Across these essays, we’ve observed a few common themes:

</details>

2026 年一直是在探索如何最好地使用 AI agent。无一例外，作者们都谈到了挑战和学习，而且他们中的大多数人在 2025 年底或今年年初才开始认真对待这一领域。

<details><summary>Original English</summary>

2026 has been about figuring out how to best use AI agents. Without exception, writers talk about challenges and learning, and most of them started to get serious about this area at the end of 2025 or early this year.

</details>

非科技公司比以前更有野心了。我们读到一家非科技企业过去常常雇佣外部机构来构建内部软件，因为在它的规模下，雇佣一个完整的软件团队并不划算。如今，一名配备 AI 工具的内部高级工程师就能处理过去需要外包机构团队来完成的工作。

<details><summary>Original English</summary>

Non-tech companies are far more ambitious than before. We read of a non-tech business that used to hire external agencies to build its internal software because at its scale, it didn’t make sense to hire a full software team. Today, a single internal senior engineer with AI tooling handles what used to be the work of contracted agency teams.

</details>

AI 正在引发大量的职业变动。我们读到了一些软件工程师离职去做个人项目，或者因为对 AI 的看法不一致而离开公司的故事。此外，管理者也变得更加亲力亲为了。

<details><summary>Original English</summary>

AI is triggering lots of career changes. We’ve read stories of software engineers leaving their jobs to work on personal projects, or quitting companies because opinions on AI did not align. Also, managers are getting a lot more hands-on.

</details>

写作就是思考。许多文章提到，现在编写和维护的文档比以前多得多，因为 agent 生成文档的速度很快，而且 agent 会受益于正确的文档。一些作者分享说，他们正在使用 AI 来生成用于规划的文档，比如 PRD（产品需求文档）或 RFC（征求意见文档）。

<details><summary>Original English</summary>

Writing is thinking. Many essays mentioned how there’s a lot more documentation written and maintained than before because agents generate documents quickly, and agents benefit from the right documentation. A few writers shared that they are using AI to generate documentation for planning, like PRDs (product requirement documents) or RFCs (request for comment documents).

</details>

前所未有的更多变化。几乎每个人都指出工作场所中变化的节奏和规模都在上升。作者们报告说 PR 数量、代码行数、每日构建以及已解决的 Jira 工单都出现了激增。除了团队只是向生产环境发布更多代码之外，我们还了解到许多团队正在做以前不会被排进优先级甚至不可能完成的项目。例子包括 AI 辅助的框架库迁移，以及推迟已久的重构。团队终于有能力解决技术债务了！

<details><summary>Original English</summary>

More change than ever. Nearly everyone identifies a rise in the pace and scale of change in workplaces. Writers report a surge in the number of PRs, lines of code, daily builds, and Jira tickets resolved. On top of teams simply shipping more code to production, we also learned about many teams doing projects that wouldn’t previously have been prioritized, or even possible. Examples include AI-assisted framework library migrations, and long-postponed refactors. Teams are finally finding capacity to solve technical debt!

</details>

模糊的组织角色。PM 正在构建原型，而不是等待工程师来做；而工程师正在构建 UI 模型，而不是等待设计师。在团队层面，随着人们通过使用 AI 自行解除阻塞，彼此之间的依赖减少了。

<details><summary>Original English</summary>

Blurred organizational roles. PMs are building prototypes instead of waiting on engineers to do it, while engineers are building UI mockups instead of waiting on designers. At the team level, there’s less reliance on one another as people are unblocking themselves by using AI.

</details>

自上而下的 AI 强制令出奇地少。有趣的是，读者的文章中很少提到自上而下指示工程师使用 AI 的强制令。当然，这可能部分是自我选择的结果：也许主动写文章的人也更有可能尝试新工具。

<details><summary>Original English</summary>

Top-down AI mandates are unexpectedly rare. Interestingly, there are very few mentions of top-down mandates in readers’ essays, directing engineers to use AI. This might partly be self-selection, of course: perhaps folks who take the initiative to write an essay are more likely to also experiment with new tools.

</details>

当你需要了解各种规模的公司在 2026 年如何采用 AI 的例子时，请务必收藏这篇深度分析，以及[第一部分](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge)。

<details><summary>Original English</summary>

Do bookmark this deepdive, and [also Part 1](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge), for when you want examples of how companies of all sizes adopted AI in 2026.

</details>