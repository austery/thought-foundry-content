---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai
web_feed:
  articleId: cmxn96za80004xvyewq1r5z2i
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai
  sourceUrl: https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai
speaker: The Pragmatic Engineer
title: Ramp 如何用 AI 构建产品
original_title: How Ramp builds with AI
date: '2026-12-02'
summary: 本文介绍了金融科技公司 Ramp 如何构建其 AI 原生工程体系。Ramp 开发了内部编码代理 Inspect、托管代理平台 Laminar 和模型路由器 Ramo Router，实现了自动化代码审查、云开发环境以及智能模型路由。文章还探讨了 Ramp 在降低 AI 成本（如利用闲时 GPU 容量）、停止微调以依赖模型扩展、以及无工程经理的“球员/教练”管理模式等方面的实践与见解。
area: tech-engineering
category: ai-application
tags:
  - ai-coding-agent
  - software-engineering
  - ramp
  - ai-infrastructure
  - model-routing
people:
  - Gergely Orosz
  - Rahul Sengottuvelu
  - Veeral Patel
companies_orgs:
  - Ramp
  - The Pragmatic Engineer
  - OpenAI
  - Anthropic
  - Cohere.io
products_models:
  - Inspect
  - Laminar
  - Ramo Router
  - Review Buddy
  - Stamp Buddy
  - Glass
  - OCA
  - SGLang
  - vLLM
  - MCP
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

Ramp 的 CTO 和 Head of Applied AI 解释了这家金融科技公司如何自建编程 agent、实现自动化代码审查，并将内部 AI 工具转化为产品。

<details><summary>Original English</summary>

Ramp’s CTO and Head of Applied AI explain how the fintech built its own coding agent, automated code review, and turned internal AI tools into products.

</details>

立即在 [YouTube](https://youtu.be/wFj0jbgSJmU)、[Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199) 和 [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD) 上收听和观看。本页顶部提供本期文字稿，底部提供时间戳。

<details><summary>Original English</summary>

Listen and watch now on [YouTube](https://youtu.be/wFj0jbgSJmU), [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199), and [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD). See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

</details>

### 本期赞助商（Brought to You by）

![](https://substackcdn.com/image/fetch/$s_!PDDS!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa3e14da4-b493-4b54-b18d-0b618a4a59f4_1600x140.png)

• [turbopuffer](http://turbopuffer.com/pragmatic) – Anthropic、Cognition 和 Notion 等公司都在 turbopuffer 上构建搜索基础设施，因为它在 AI 规模的前沿领域极其可靠且高性能。它还为 [The Pragmatic Engineer 搜索](http://pragmaticengineer.com/search)网站提供支持。[立即注册](http://turbopuffer.com/pragmatic)并开始构建。

<details><summary>Original English</summary>

• [turbopuffer](http://turbopuffer.com/pragmatic) – companies like Anthropic, Cognition, and Notion build their search infrastructure on turbopuffer because it is insanely reliable and performant at the frontier of AI scale. It also powers [The Pragmatic Engineer search](http://pragmaticengineer.com/search) site. [Sign up today](http://turbopuffer.com/pragmatic) and start building.

</details>

• [WorkOS Atlas](https://workos.com/atlas) – 用 AI 构建内部应用，并配合公司登录与访问控制进行部署。Atlas 通过 SSO、基于角色的访问控制和审计日志来保护每个应用。[立即了解](https://workos.com/atlas)

<details><summary>Original English</summary>

• [WorkOS Atlas](https://workos.com/atlas) – build internal apps with AI and deploy with company sign-in and access controls. Atlas secures every app with SSO, role-based access, and audit logs. [Check it out](https://workos.com/atlas)

</details>

• [Linear](https://linear.app/pragmatic)：一款无缝协作的产品开发工具，支持数百名工程师和数千个 agent 生成更多变更。最近，Zalando 将超过 3,000 名工程师和 19,000 个 GitHub 仓库[迁移](https://linear.app/customers/zalando)到了 Linear。[免费获取六个月的 Linear for Business](https://linear.app/pragmatic)。

<details><summary>Original English</summary>

• [Linear](https://linear.app/pragmatic): the product development tool that works seamlessly, with hundreds of engineers and thousands of agents generating even more changes. Most recently, Zalando [migrated over](https://linear.app/customers/zalando) 3,000 engineers and 19,000 GitHub repos to Linear. [Get six months of Linear for Business for free](https://linear.app/pragmatic).

</details>

### 本期内容（In this episode）

在上一篇文章中，我们报道了一家诞生于 AI 时代之前的金融公司的 [AI 原生转型](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation)——而今天的播客节目将进一步探讨 Ramp 一直在做的事情。那篇深度分析探讨了该公司为何以及如何从零构建自己的 AI 基础设施，并开始向市场推出模型路由器和编程 agent 等产品。本期 Pragmatic Engineer Podcast 邀请了两位从 Ramp AI 原生转型之初就参与其中的嘉宾，带来更多细节。

<details><summary>Original English</summary>

In the latest article, we covered the [AI-native transformation](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation) of a finance company from before the AI era – and today’s podcast episode looks further into what Ramp has been doing. The deepdive explored why and how the business built its own AI infra from scratch, and has started launching products into the market like its model router and coding agent. This episode of the Pragmatic Engineer Podcast brings more details from two people who were there at the very start of Ramp’s AI-native pivot.

</details>

今天的嘉宾是 Ramp 的 CTO Rahul Sengottuvelu，以及创始工程师兼 Head of Applied AI Veeral Patel。我们聊到了 Ramp 的 CTO 如何合并数百个 pull request，以及 Ramp 如何在产品内部以“无形”的方式使用 AI。

<details><summary>Original English</summary>

Today’s guests are Rahul Sengottuvelu, CTO of Ramp, and Veeral Patel, a founding engineer and the Head of Applied AI there. We talk about with how Ramp’s CTO merges hundreds of pull requests, and how Ramp uses AI in “invisible” ways inside its product.

</details>

接着，我们深入探讨了 Ramp 的核心系统：Inspect（编程框架）、Laminar（托管 agent 平台）以及 Ramo Router（智能模型路由）。Rahul 和 Veeral 解释了团队如何决定何时升级模型、如何利用闲置 GPU 算力，以及如何控制 AI 成本。

<details><summary>Original English</summary>

We then get into Ramp’s systems: Inspect (coding harness), Laminar (managed agents platform), and Ramo Router (smart model routing). Rahul and Veeral explain how teams decide when to upgrade models, how they take advantage of spare GPU capacity, and how they curb AI costs.

</details>

我们还梳理了 Inspect 打开 pull request 之后会发生什么。审查 agent 可以与编写代码的 agent 就某项变更展开辩论，而一些前端 bug 修复还会附带一段由 AI 配音的前后对比视频。节目最后探讨了非工程师如何贡献修复、为什么工程负责人仍然写代码、Ramp 在能够反驳模型的候选人身上看重什么，以及将 Inspect、Router 和 Glass 推向客户需要做些什么。

<details><summary>Original English</summary>

We also walk through what happens after Inspect opens a pull request. A reviewer agent can debate a change with the agent that wrote it, and some frontend bug fixes come with an AI-narrated before-and-after video. The episode closes with a look at how non-engineers contribute fixes, why engineering leads still code, what Ramp seeks in candidates who can push back against a model, and what it took to bring Inspect, Router, and Glass to customers.

</details>

### 与 Rahul 和 Veeral 对话的核心要点（Takeaways from the conversation with Rahul and Veeral）

<https://www.youtube.com/watch?v=wFj0jbgSJmU>

以下是本次对话中 12 个有趣的要点，这些内容并未出现在昨天的深度文章《[Ramp AI 转型内幕](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation)》中：

<details><summary>Original English</summary>

Here are 12 interesting takeaways from our conversation that aren’t in yesterday’s deepdive ‘[Inside Ramp’s AI transformation](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation)’

</details>

1. Ramp 的 CTO 每月合并 100 到 300 个 PR。Rahul 表示，他合并的 PR 中有很大一部分来自 Inspect 的自动化流程，其余则是他在 AI 之前会委派给工程师的任务。但现在，他只需用 AI 编程 agent 就能自己完成。

<details><summary>Original English</summary>

1. Ramp’s CTO merges 100-300 PRs per month. Rahul says a good chunk of his merges come from Inspect automations, and the rest are things he’d otherwise delegate to engineers before AI. But now he can just do it himself with the AI coding agent.

</details>

2. Ramp 混合使用自建推理和外部 AI 提供商。Ramp 向所有大型实验室和几家开源提供商购买 token。对于较小的模型，它也会运行自己的推理服务；例如，用于 embedding 模型、重排序器，以及几个部署在 [SGLang](https://github.com/sgl-project/sglang) 或 [vLLM](https://vllm.ai/) 上的较小 LLM。他们通过使用托管 GPU 提供商，以及向大型云厂商购买 GPU 算力来运行这些推理。

<details><summary>Original English</summary>

2. Ramp uses a mix of its own inference and AI providers. Ramp buys tokens from all the big labs and several open-source providers. For smaller models, it also runs its own inference; for example, for embedding models, re-rankers, and a few smaller LLMs served on [SGLang](https://github.com/sgl-project/sglang) or [vLLM](https://vllm.ai/). They run their inference by using managed GPU providers, as well as buying GPU capacity from the bigger cloud players.

</details>

3. 得益于 OpenAI 和 Anthropic 的 flex 层级，AI token 在夜间和周末几乎半价。两家实验室都提供了一个不保证首 token 延迟（time-to-first-token）的层级。Veeral 告诉我，在非高峰时段，这个层级的性能大约有一半时间与标准层级基本持平。因此，Ramp 会自动切换到该层级。

<details><summary>Original English</summary>

3. AI tokens are practically half price at night and on weekends, due to the flex tiers of OpenAI and Anthropic. Both labs offer a tier without a guaranteed time-to-first-token. Veeral told me that outside peak load periods, this tier basically matches the standard tier in performance around half of the time. So, Ramp switches to it automatically.

</details>

4. 新的 API 抽象在提升生产力方面不亚于更聪明的模型。Rahul 举了一些例子，说明新的抽象和原语带来的生产力提升与更强大的新模型不相上下：

<details><summary>Original English</summary>

4. New API abstractions match smarter models at improving productivity. Rahul gives examples where new abstractions and primitives provided as much of a boost to productivity as new, more capable models:

</details>

Chat completions：让人们不再把 agent 仅仅看作“文本补全”，而是更多地把它看作一个助手

<details><summary>Original English</summary>

Chat completions: made people think of agents less as “text completion” and more as an assistant

</details>

MCP：一种让组件之间相互通信的新方式

<details><summary>Original English</summary>

MCP: a new way to have components communicate with one another

</details>

Agent skills：让提示词变得更可复用、更可组合

<details><summary>Original English</summary>

Agent skills: these made prompts more reusable and compsable

</details>

Jev 的 decision API：一个低延迟且非常便宜的构建模块，可靠程度令人惊讶

<details><summary>Original English</summary>

Jev’s decision API: a low-latency and very cheap building block that is surprisingly reliable

</details>

5. AI 支出呈现长尾分布，因此少数精准的优化胜过几十个小改动。Rahul 说：“很小一部分人、功能或模型贡献了绝大部分支出。因此，只需采取少量干预措施，就能大幅降低成本！”例如，在任务级别上，OpenAI 的 Luna 模型比 OpenAI Astra 便宜约 50 倍，这意味着数百名 Luna 用户的花费可能还不到少数几名 Astra 用户的花费。

<details><summary>Original English</summary>

5. AI spend has a long tail, so a few well-targeted optimizations beat dozens of small tweaks. Rahul says: “A small percentage of people or features or models contribute to the vast majority of the spend. And so, a small set of interventions will cut down your costs a lot!” For example, OpenAI’s Luna model is about 50x cheaper at a task-level than OpenAI Astra, meaning that hundreds of Luna users can spend less than a handful of Astra users.

</details>

6. 新入职工程师不再配置本地开发环境。新员工使用的开发环境是 Ramp 的云端开发环境 Inspect。工程师在 Web 界面、CLI 或 Slack 中工作，但再也不用进行本地配置了。

<details><summary>Original English</summary>

6. New joiner engineers no longer set up local development environments. The dev environment used by new joiners is Inspect, Ramp’s cloud-based dev environment. Engineers work in the web interface, or over the CLI or Slack, but they no longer have to do local setup.

</details>

7. AI 代码审查的彻底程度是与成本之间的权衡。通过让多个 agent 相互辩论，对单个 PR 进行彻底的代码审查可能要花费数万美元。这是一个极端的例子，旨在说明代码审查的彻底程度通常需要与实现它所消耗的 token 成本进行权衡。

<details><summary>Original English</summary>

7. AI code review thoroughness is a trade-off vs cost. It’s possible to spend tens of thousands of dollars on doing a thorough code review of a single PR, by having agents debate each other. This is an extreme example to illustrate that the thoroughness of code review is typically traded off against the tokens spent on achieving it.

</details>

8. Review Buddy 和 Stamp Buddy 是同一个 agent，只是配置不同。Review Buddy 负责 AI 代码审查，而 Stamp Buddy 决定是否需要人工审查员。两者都是 Inspect 会话，只是配置不同并在独立会话中运行。

<details><summary>Original English</summary>

8. Review Buddy and Stamp Buddy are the same agent with different setups. Review Buddy does AI code review, and Stamp Buddy decides if a human reviewer is needed. Both are Inspect sessions, just with different setups and running in independent sessions.

</details>

9. Ramp 正在实验无需人工介入即可推送到生产环境的 PR。目前这些功能尚未上线，但其理念是，随着 Ramp 越来越熟练地运用 Review Buddy 和 Stamp Buddy，他们将允许某些确保低风险的代码变更在没有任何人工交互的情况下直接进入生产环境。

<details><summary>Original English</summary>

9. Ramp is experimenting with PRs that push to production without human involvement. So far, these are not live, but the idea is that as Ramp becomes adept with Review Buddy and Stamp Buddy, they will allow certain code changes that are guaranteed low-risks to go to production without any human interaction.

</details>

10. Ramp 对模型微调的看法：这相当于押注模型扩展不会持续带来改进。Ramp 以前会对模型进行微调，但现在已经停止了。原因有以下几点：

<details><summary>Original English</summary>

10. Ramp’s take on fine-tuning models: it’s a bet against model scaling improvements. Ramp used to fine-tune models, but has stopped this. A few reasons why:

</details>

重复劳动：每次模型发布新版本时都需要重新微调，而新版本本身可能已经大幅改进，导致微调变得毫无意义

<details><summary>Original English</summary>

Repeat work: fine-tuning needs to be repeated with new versions of models which may be much improved, rendering fine-tuning pointless

</details>

变动太多：面对数百个功能和大量微调，很难搞清楚究竟有哪些额外数据被喂进了模型

<details><summary>Original English</summary>

Too many changes: with hundreds of features and lots of fine-tuning, it’s hard to tell what additional data has gone into the model

</details>

模型行为异常：防止模型犯错的典型修复方式是告诉它不要犯什么错。然而，当对模型进行微调以避免某一类特定错误时，它可能会偏离原有分布，并开始以意想不到的方式响应那个“修复”提示词。

<details><summary>Original English</summary>

Models acting weirdly: A typical fix for a model to avoid an error is to tell it what mistake to not make. However, when fine-tuning a model to avoid a specific class of errors, it may go out of distribution, and can start acting on the “fix” prompt in unexpected ways.

</details>

Ramp 如今很少进行微调，只有在团队确信微调能带来持久“优势”的高流量用例中才会这样做。

<details><summary>Original English</summary>

Ramp still does fine-tuning rarely, in high-volume use cases where the team is certain there’s a durable “edge” achievable with fine-tuning.

</details>

11. Ramp 没有、也从未有过工程经理（engineering manager）岗位。这让我很惊讶。Veeral 说，这是因为他们从未招聘过不会写代码或不写代码的工程经理，而且公司一直信奉“球员兼教练（player/coach）”模式。

<details><summary>Original English</summary>

11. Ramp has no engineering manager role, and never has. I was surprised by this. Veeral says it’s because they never hired engineering managers who could not code, or did not code, and the company has always believed in the “player/coach” model.

</details>

12. 对于绩效考核：业务影响是更重要的指标。我们聊到了绩效考核正在如何变化。Ramp 关注的是业务和客户影响，而不是 pull request 的数量。并不是完全忽略 PR 数量，只是它并非主要指标。这个话题让人想起之前[播客中与 Katelyn Lesse 关于 Anthropic 晋升绩效考核的讨论](https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in)。

<details><summary>Original English</summary>

12. For performance reviews: business impact is the more important metric. We talked about how performance reviews are changing. Ramp focuses on business and customer impacts, not on the number of pull requests. It’s not that the number of PRs is ignored; it’s just not a primary metric. This topic recalls a [discussion on the podcast about promotions performance reviews at Anthropic](https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in) with Katelyn Lesse.

</details>

### 与本期相关的 The Pragmatic Engineer 深度文章（The Pragmatic Engineer deepdives relevant for this episode）

• [为什么 Ramp 自建了内部编程 agent Inspect](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)

<details><summary>Original English</summary>

• [Why Ramp built its own in-house coding agent, Inspect](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)

</details>

• [OpenAI 的 agent 化软件工厂内幕](https://newsletter.pragmaticengineer.com/p/openai-software-factory)

<details><summary>Original English</summary>

• [Inside OpenAI’s agentic software factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory)

</details>

• [Anthropic 的软件构建方式正在如何改变](https://newsletter.pragmaticengineer.com/p/inside-anthropic)

<details><summary>Original English</summary>

• [How building software is changing at Anthropic](https://newsletter.pragmaticengineer.com/p/inside-anthropic)

</details>

• [软件工程师在 AI 上的支出 ROI 是多少？](https://newsletter.pragmaticengineer.com/p/whats-the-roi-of-software-engineers)

<details><summary>Original English</summary>

• [What’s the ROI of software engineers’ spending on AI?](https://newsletter.pragmaticengineer.com/p/whats-the-roi-of-software-engineers)

</details>

• [面向软件工程师的推理工程](https://newsletter.pragmaticengineer.com/p/inference-engineering-for-software-engineers)

<details><summary>Original English</summary>

• [Inference engineering for software engineers](https://newsletter.pragmaticengineer.com/p/inference-engineering-for-software-engineers)

</details>

• [AI SRE：它是什么，它将如何改变值班——以及它管用吗？](https://newsletter.pragmaticengineer.com/p/ai-sre)

<details><summary>Original English</summary>

• [AI SRE: what is it, how could it change on-call – and does it work?](https://newsletter.pragmaticengineer.com/p/ai-sre)

</details>

• [Uber 如何用 AI 进行开发：内部视角](https://newsletter.pragmaticengineer.com/p/how-uber-uses-ai-for-development)

<details><summary>Original English</summary>

• [How Uber uses AI for development: inside look](https://newsletter.pragmaticengineer.com/p/how-uber-uses-ai-for-development)

</details>

• [现实世界中的 AI 工程](https://newsletter.pragmaticengineer.com/p/ai-engineering-in-the-real-world)

<details><summary>Original English</summary>

• [AI Engineering in the real world](https://newsletter.pragmaticengineer.com/p/ai-engineering-in-the-real-world)

</details>

• [与 Harjot Gill 聊软件工厂和代码审查](https://newsletter.pragmaticengineer.com/p/software-factories-and-code-reviews)

<details><summary>Original English</summary>

• [Software factories and code reviews with Harjot Gill](https://newsletter.pragmaticengineer.com/p/software-factories-and-code-reviews)

</details>

• [Uber 的 AI 基础设施内部揭秘](https://newsletter.pragmaticengineer.com/p/ubers-ai-infra-from-the-inside)

<details><summary>Original English</summary>

• [Uber’s AI infra, from the inside](https://newsletter.pragmaticengineer.com/p/ubers-ai-infra-from-the-inside)

</details>

### 时间戳（Timestamps）

[00:00](https://www.youtube.com/watch?v=wFj0jbgSJmU) 开场介绍

<details><summary>Original English</summary>

[00:00](https://www.youtube.com/watch?v=wFj0jbgSJmU) Intro

</details>

[02:50](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=170s) Veeral 和 Rahul 如何加入 Ramp

<details><summary>Original English</summary>

[02:50](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=170s) How Veeral and Rahul joined Ramp

</details>

[04:51](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=291s) Ramp 的 CTO 如何在一个月内合并数百个 PR

<details><summary>Original English</summary>

[04:51](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=291s) How Ramp’s CTO merges hundreds of PRs in a month

</details>

[10:13](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=613s) 将 AI 融入表单、下拉菜单和商户名称

<details><summary>Original English</summary>

[10:13](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=613s) Putting AI into forms, dropdowns, and merchant names

</details>

[13:42](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=822s) Ramp Labs 以及团队如何选择模型

<details><summary>Original English</summary>

[13:42](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=822s) Ramp Labs and how teams choose models

</details>

[20:15](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=1215s) 微调、推理和闲置 GPU 算力

<details><summary>Original English</summary>

[20:15](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=1215s) Fine-tuning, inference, and spare GPU capacity

</details>

[27:22](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=1642s) Laminar，Ramp 的托管 agent 平台

<details><summary>Original English</summary>

[27:22](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=1642s) Laminar, Ramp’s managed agent platform

</details>

[34:38](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=2078s) Ramp Router 与追踪 AI 支出

<details><summary>Original English</summary>

[34:38](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=2078s) Ramp Router and tracking AI spend

</details>

[40:20](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=2420s) Ramp 从哪里着手削减 AI 成本

<details><summary>Original English</summary>

[40:20](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=2420s) Where Ramp looks to cut AI costs

</details>

[43:32](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=2612s) 入职引导以及使用 Inspect 工作

<details><summary>Original English</summary>

[43:32](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=2612s) Onboarding and working with Inspect

</details>

[47:59](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=2879s) agent 如何相互审查代码

<details><summary>Original English</summary>

[47:59](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=2879s) How agents review each other’s code

</details>

[51:21](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=3081s) 值班辅助、回滚以及人工问责

<details><summary>Original English</summary>

[51:21](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=3081s) On-call assistance, rollbacks, and human accountability

</details>

[56:03](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=3363s) 用于 bug 修复的 AI 配音前后对比视频

<details><summary>Original English</summary>

[56:03](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=3363s) AI-narrated before-and-after videos for bug fixes

</details>

[1:00:20](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=3620s) Glass，Ramp 的全公司 AI 工作区

<details><summary>Original English</summary>

[1:00:20](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=3620s) Glass, Ramp’s company-wide AI workspace

</details>

[1:04:42](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=3882s) 非工程师如何贡献代码并分享 agent 会话

<details><summary>Original English</summary>

[1:04:42](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=3882s) How non-engineers contribute code and share agent sessions

</details>

[1:08:50](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=4130s) 仍然写代码的工程负责人

<details><summary>Original English</summary>

[1:08:50](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=4130s) Engineering leads who still code

</details>

[1:10:27](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=4227s) 招聘和评估与 AI 协作的工程师

<details><summary>Original English</summary>

[1:10:27](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=4227s) Hiring and evaluating engineers who work with AI

</details>

[1:18:43](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=4723s) 构建内部工具并将其推向市场

<details><summary>Original English</summary>

[1:18:43](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=4723s) Building internal tools and bringing them to market

</details>

[1:25:46](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=5146s) agent 如何改变工程工作

<details><summary>Original English</summary>

[1:25:46](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=5146s) How agents are changing the engineering job

</details>

[1:27:06](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=5226s) 建立对 AI 的信任以及未来展望

<details><summary>Original English</summary>

[1:27:06](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=5226s) Building trust in AI and what comes next

</details>

[1:32:05](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=5525s) 书籍推荐

<details><summary>Original English</summary>

[1:32:05](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=5525s) Book recommendation

</details>

[1:33:16](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=5596s) 结语与总结

<details><summary>Original English</summary>

[1:33:16](https://www.youtube.com/watch?v=wFj0jbgSJmU&t=5596s) Closing takeaways

</details>

### 参考资料（References）

在哪里找到 Rahul Sengottuvelu：

<details><summary>Original English</summary>

Where to find Rahul Sengottuvelu:

</details>

• X: [https://x.com/rahulgs](https://x.com/rahulgs)

在哪里找到 Veeral Patel：

<details><summary>Original English</summary>

Where to find Veeral Patel:

</details>

• 网站：[https://veeralpatel.com/](https://veeralpatel.com/)

<details><summary>Original English</summary>

• Website: [https://veeralpatel.com/](https://veeralpatel.com/)

</details>

• X: [https://x.com/vral](https://x.com/vral)

• LinkedIn: [https://www.linkedin.com/in/patelveeral/](https://www.linkedin.com/in/patelveeral/)

书籍推荐：

<details><summary>Original English</summary>

Book recommendation:

</details>

• Veeral Patel 推荐的 Ari Emanuel 所著《Roll the Calls》：[https://www.penguinrandomhouse.com/books/835662/roll-the-calls-by-ari-emanuel/](https://www.penguinrandomhouse.com/books/835662/roll-the-calls-by-ari-emanuel/)

<details><summary>Original English</summary>

• Roll the Calls by Ari Emanuel, recommended by Veeral Patel: [https://www.penguinrandomhouse.com/books/835662/roll-the-calls-by-ari-emanuel/](https://www.penguinrandomhouse.com/books/835662/roll-the-calls-by-ari-emanuel/)

</details>

相关链接：

<details><summary>Original English</summary>

Links:

</details>

• Ramp 收购 Cohere.io：[https://ramp.com/blog/welcome-cohere](https://ramp.com/blog/welcome-cohere)

<details><summary>Original English</summary>

• Ramp’s acquisition of Cohere.io: [https://ramp.com/blog/welcome-cohere](https://ramp.com/blog/welcome-cohere)

</details>

• 为什么我们自建了后台 Agent：[https://engineering.ramp.com/post/why-we-built-our-background-agent](https://engineering.ramp.com/post/why-we-built-our-background-agent)

<details><summary>Original English</summary>

• Why We Built Our Own Background Agent: [https://engineering.ramp.com/post/why-we-built-our-background-agent](https://engineering.ramp.com/post/why-we-built-our-background-agent)

</details>

• 构建 Laminar：Ramp 的托管 Agent 平台：[https://builders.ramp.com/post/building-laminar](https://builders.ramp.com/post/building-laminar)

<details><summary>Original English</summary>

• Building Laminar: Ramp’s Managed Agents Platform: [https://builders.ramp.com/post/building-laminar](https://builders.ramp.com/post/building-laminar)

</details>

• 我们如何构建了 AI 值班助手 OCA：[https://builders.ramp.com/post/how-we-built-oca-our-ai-on-call-assistant](https://builders.ramp.com/post/how-we-built-oca-our-ai-on-call-assistant)

<details><summary>Original English</summary>

• How we built OCA, our AI on-call assistant: [https://builders.ramp.com/post/how-we-built-oca-our-ai-on-call-assistant](https://builders.ramp.com/post/how-we-built-oca-our-ai-on-call-assistant)

</details>

• 推出 Router.com：[https://ramp.com/blog/router-launch/](https://ramp.com/blog/router-launch/)

<details><summary>Original English</summary>

• Introducing Router.com: [https://ramp.com/blog/router-launch/](https://ramp.com/blog/router-launch/)

</details>

• 推出 Glass：一次学习，处处复用：[https://ramp.com/blog/introducing-glass](https://ramp.com/blog/introducing-glass)

<details><summary>Original English</summary>

• Introducing Glass: Learn things once: [https://ramp.com/blog/introducing-glass](https://ramp.com/blog/introducing-glass)

</details>

• Ramp AI 指数：[https://ramp.com/data/ai-index#adoption#overall](https://ramp.com/data/ai-index#adoption#overall)

<details><summary>Original English</summary>

• Ramp AI Index: [https://ramp.com/data/ai-index#adoption#overall](https://ramp.com/data/ai-index#adoption#overall)

</details>

技术、工具与供应商：

<details><summary>Original English</summary>

Technologies, tools, and vendors:

</details>

• Ramp Inspect: [https://inspect.com](https://inspect.com/)

• Ramp Router: [https://router.com/](https://router.com/)

• Ramp Glass: [https://ramp.com/glass](https://ramp.com/glass)

• Ramp Labs: [https://labs.ramp.com/](https://labs.ramp.com/)

• Jev AI: [https://jevai.net/](https://jevai.net/)

• Gong: [https://www.gong.io/](https://www.gong.io/)

• CodeRabbit: [https://www.coderabbit.ai/](https://www.coderabbit.ai/)

• NVIDIA NeMo Switchyard: [https://github.com/NVIDIA-NeMo/Switchyard](https://github.com/NVIDIA-NeMo/Switchyard)

• Modal Labs: [https://modal.com/](https://modal.com/)

• OpenCode: [https://opencode.ai/](https://opencode.ai/)

• Modal Sandboxes: [https://modal.com/docs/guide/sandbox](https://modal.com/docs/guide/sandbox)

• Cloudflare Workers: [https://developers.cloudflare.com/workers/](https://developers.cloudflare.com/workers/)

• Claude Managed Agents: [https://platform.claude.com/docs/en/managed-agents/overview](https://platform.claude.com/docs/en/managed-agents/overview)

• SGLang: [https://github.com/sgl-project/sglang](https://github.com/sgl-project/sglang)

• vLLM: [https://vllm.ai/](https://vllm.ai/)

• Model Context Protocol (MCP): [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)

• OpenAI Structured Outputs: [https://platform.openai.com/docs/guides/structured-outputs](https://platform.openai.com/docs/guides/structured-outputs)

• Agent Skills: [https://agentskills.io/](https://agentskills.io/)

—

制作与营销：[Pen Name](https://penname.co/)。

<details><summary>Original English</summary>

Production and marketing by [Pen Name](https://penname.co/).

</details>