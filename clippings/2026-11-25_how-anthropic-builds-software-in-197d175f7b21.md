---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in
web_feed:
  articleId: cmxn97h050006xvyel3x9dz0l
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in
  sourceUrl: https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in
speaker: The Pragmatic Engineer
title: 2026 年 Anthropic 如何构建软件：对话 Katelyn Lesse
original_title: How Anthropic builds software in 2026 with Katelyn Lesse
date: '2026-11-25'
summary: 本文介绍了Anthropic在2026年的软件工程实践，核心包括将Claude API从Python重写为Rust以提升性能，以及利用AI代理（如Claude）深度融入代码审查、值班响应、新员工入职和招聘流程。文章指出，虽然AI加速了开发并改变了技能需求（如不再依赖传统编码面试），但工程规划、团队协调及解决代理基础设施问题的重要性依然未减。
area: tech-engineering
category: software-development
tags:
  - anthropic
  - rust
  - ai-agents
  - software-engineering
  - claude
people:
  - Katelyn Lesse
  - Gergely Orosz
companies_orgs:
  - Anthropic
  - Stripe
products_models:
  - Claude
  - Claude API
  - Claude Code
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

Katelyn Lesse 解释了 Anthropic 如何用 Rust 重写 Claude 的 API，以及 AI agent 如何改变公司的工程实践。

<details><summary>Original English</summary>

Katelyn Lesse explains how Anthropic rewrote Claude’s API in Rust and how AI agents are changing engineering at the company.

</details>

节目预告：明天没有 The Pulse。祝过节的朋友们感恩节快乐！下周恢复正常更新。

<details><summary>Original English</summary>

Programming note: there will be no The Pulse tomorrow. For those of you who celebrate, Happy Thanksgiving! The regular schedule returns next week.

</details>

现在就前往 [YouTube](https://youtu.be/9oNvKMd7xJo)、[Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199) 和 [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD) 收听和观看。本期文字实录见本页顶部，时间戳见底部。

<details><summary>Original English</summary>

Listen and watch now on [YouTube](https://youtu.be/9oNvKMd7xJo), [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199), and [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD). See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

</details>

### 本期赞助（Brought to You by）

![](https://substackcdn.com/image/fetch/$s_!AlJu!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8e3d3c6f-6a37-411e-aa1a-dfcefc979af3_1600x140.png)

• [turbopuffer](http://turbopuffer.com/pragmatic) – Anthropic、Cognition 和 Notion 等公司都在 turbopuffer 上构建搜索基础设施，因为它在 AI 规模的前沿极其可靠且高性能。它也驱动着 [The Pragmatic Engineer 搜索](http://pragmaticengineer.com/search) 网站。[立即注册](http://turbopuffer.com/pragmatic) 并开始构建。

<details><summary>Original English</summary>

• [turbopuffer](http://turbopuffer.com/pragmatic) – companies like Anthropic, Cognition, and Notion build their search infrastructure on turbopuffer because it is insanely reliable and performant at the frontier of AI scale. It also powers the [The Pragmatic Engineer search](http://pragmaticengineer.com/search) site. [Sign up today](http://turbopuffer.com/pragmatic) and start building.

</details>

• [Antithesis](https://antithesis.com/pragmatic) – 无需人工审查或传统集成测试即可验证系统的正确性，避免 bug 和宕机。Antithesis [推出了一款插件](https://antithesis.com/blog/2026/plugin-launch/?utm_medium=podcast&utm_campaign=pragmatic_2026&utm_source=pragmatic&utm_content=pragmatic_20260513&discount=PRAGMATIC)，能让你的编程 agent 在发现和修复 bug 方面极其高效，而且设置非常简单。此外还推出了全新的自助式 Team 套餐，每月 2,999 美元。使用优惠码 PRAGMATIC50 首月可打五折。[了解更多](https://antithesis.com/pragmatic)

<details><summary>Original English</summary>

• [Antithesis](https://antithesis.com/pragmatic) – Verify your system’s correctness without human review or traditional integration tests, and avoid bugs and outages. Antithesis [launched a plugin](https://antithesis.com/blog/2026/plugin-launch/?utm_medium=podcast&utm_campaign=pragmatic_2026&utm_source=pragmatic&utm_content=pragmatic_20260513&discount=PRAGMATIC) that makes your coding agent incredibly effective at finding and fixing bugs, and is dead simple to set up. There’s also a new, self-service Team plan for $2,999/month. Use the code PRAGMATIC50 for 50% off your first month. [Learn more](https://antithesis.com/pragmatic)

</details>

• [Entire](https://entire.io/pragmatic) – Entire 推出了自己的 Git 托管平台，你现在可以直接在美国、欧洲、印度、澳大利亚、巴西和新加坡托管私有仓库。他们还用 [Trails](https://entire.com/about?utm_source=pragmatic#trails) 重塑了 pull request，当 agent 根据反馈迭代并推送新更改时，这是一种自然得多的工作流。你可以获得更多上下文，并更好地掌控更改何时可以合并。[去看看](https://entire.com/pragmatic)

<details><summary>Original English</summary>

• [Entire](https://entire.io/pragmatic) – Entire has launched its own Git forge, and you can now host private repos directly in the US, Europe, India, Australia, Brazil, and Singapore. They’ve also reinvented the pull request with [Trails](https://entire.com/about?utm_source=pragmatic#trails), which is a much more natural workflow when agents are pushing new changes after iterating on feedback. You get more context and control on when a change is ready to merge. [Check it out](https://entire.com/pragmatic)

</details>

### 本期内容（In this episode）

Anthropic 是如何把服务于每一个 Claude token 的 API 从 Python 重写成 Rust 的？

<details><summary>Original English</summary>

How did Anthropic rewrite the API serving every Claude token from Python to Rust?

</details>

今天的嘉宾是 Katelyn Lesse，她负责 Anthropic 的平台工程，此前曾在 Stripe 带领工程团队。她的团队负责 Claude API，以及 Claude Code 和 Claude Desktop 等产品背后的基础设施。

<details><summary>Original English</summary>

Today’s guest is Katelyn Lesse, who leads platform engineering at Anthropic and previously led engineering teams at Stripe. Her team owns the Claude API and the infrastructure behind products like Claude Code and Claude Desktop.

</details>

我们从 Anthropic 从 Python 单体应用迁移到 Rust 讲起。Katelyn 解释了为什么由于全球 CPU 短缺导致增加 CPU 容量变得棘手、Claude 如何帮助工程师快速上手 Rust，以及团队如何利用流量镜像（shadowing）针对生产流量验证重写结果。就在今天，Katelyn 和团队发布了 [一篇关于他们从 Python 迁移到 Rust 的深度文章。](https://www.anthropic.com/research/migrating-api-to-rust)

<details><summary>Original English</summary>

We start with Anthropic’s move from a Python monolith to Rust. Katelyn explains why adding CPU capacity is tricky due to a global CPU shortage, how Claude helped engineers get up to speed in Rust, and how the team used shadowing to verify the rewrite against production traffic. Just today, Katelyn and the team published [a deepdive on their Python → Rust migration.](https://www.anthropic.com/research/migrating-api-to-rust)

</details>

Katelyn 带我们了解了如今在 Anthropic 做软件工程师是什么样子，以及代码审查和 oncall 如何与 agent 工作流协作。我们还聊到了这家前沿实验室的“软件工厂”、一名产品经理如何将功能发布到生产环境，以及为什么 Anthropic 正在用基于 agent 的练习取代传统编程面试。

<details><summary>Original English</summary>

Katelyn walks us through what the software engineering job looks like today at Anthropic, and how code review and oncall interact with agentic workflows. We also get into the frontier lab’s “software factory”, how a product manager shipped a feature to production, and why Anthropic is replacing traditional coding interviews with agent-based exercises.

</details>

截至上周，Anthropic 已成为一家上市公司，市值约 1 万亿美元，而员工人数仅为其他同等市值公司的十分之一。了解 Anthropic 如何做软件工程，或许能给想要建立类似架构的公司带来启发。

<details><summary>Original English</summary>

As of last week, Anthropic is a publicly traded company, with a market capitalization of around $1T, all while having a tenth of the headcount of other businesses with similar market capitalizations. Learning how Anthropic does software engineering might be instructive for companies that want a similar structure.

</details>

### 与 Katelyn 对话的要点（Takeaways from the conversation with Katelyn）

以下是关于 Anthropic 内部软件工程正在发生变化的 12 个有趣发现：

<details><summary>Original English</summary>

Here are 12 interesting learnings on how software engineering is changing inside of Anthropic:

</details>

<https://www.youtube.com/watch?v=9oNvKMd7xJo>

1. Anthropic 在大约五个月内将其 API 从 Python 重写为 Rust。这个名为 ‘Messages API’ 的接口对外服务所有 Claude token，同时也服务于 Claude Code 和 Claude Desktop。该服务负责身份验证、分词、计费和安全检查，然后调用 GPU 栈生成 token。它原本是一个 Python 单体应用，团队起初对 Python 进行了优化，但发现性能开销依然很大。最终，他们决定用 Rust 重建它。整个过程只用了几名工程师和几个月时间，而且没有任何人是 Rust 专家！

<details><summary>Original English</summary>

1. Anthropic rewrote its API from Python to Rust in around five months. The API called ‘Messages API’ serves all Claude tokens externally, as well as for Claude Code and Claude Desktop. This service does authentication, tokenization, billing, and safety checks, then calls the GPU stack to generate tokens. The service was a Python monolith and the team initially optimized Python, but found the performance overhead was still large. Eventually, they decided to rebuild it in Rust. It took a few engineers and a few months in total; all without anyone being expert in Rust!

</details>

[![](https://substackcdn.com/image/fetch/$s_!c2Iv!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe18955d2-25dd-431b-a5b9-55727dc8789f_1374x860.png)](https://substackcdn.com/image/fetch/$s_!c2Iv!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe18955d2-25dd-431b-a5b9-55727dc8789f_1374x860.png)

Claude API 团队如何让 Rust 系统镜像 Python 系统。更多详情请参阅 [关于此次迁移的 Anthropic 工程博客](https://www.anthropic.com/research/migrating-api-to-rust)

<details><summary>Original English</summary>

How the Claude API team had the Rust system shadow the Python one. See more details in the [Anthropic engineering blog about the migration](https://www.anthropic.com/research/migrating-api-to-rust)

</details>

Anthropic 团队发表了一篇关于此次迁移的更长介绍——[去看看吧。](https://www.anthropic.com/research/migrating-api-to-rust)

<details><summary>Original English</summary>

The Anthropic team published a longer walkthrough of the migration – [check it out.](https://www.anthropic.com/research/migrating-api-to-rust)

</details>

2. 等等，为什么这个单体应用最初是用 Python 写的？回到 2023 年，Anthropic 决定创建 API 时还是一家研究型公司，构建团队规模很小，而且与研究团队有很大重叠。研究人员主要使用 Python，这使得将 API 与推理及其他基础设施代码集成变得非常容易。同样，OpenAI 的 API [最初也是用 Python 写的](https://newsletter.pragmaticengineer.com/i/215812293/solving-load-challenges)——后来重写 [成了 Rust](https://newsletter.pragmaticengineer.com/i/215812293/solving-load-challenges)。Anthropic 和 OpenAI 在 Python 单体上面临着同样的挑战：单体应用的 CPU 占用开始成为一个日益严重的问题。

<details><summary>Original English</summary>

2. Hang on, why was the monolith written in Python in the first place? Back in 2023, Anthropic was still a research company when it decided to create an API, and the team that built it was small, with a large crossover to Research. It was the case that researchers worked mostly with Python, which made it very easy to integrate the API with inference and other infrastructure code. Similarly, OpenAI’s API [was also written in Python](https://newsletter.pragmaticengineer.com/i/215812293/solving-load-challenges) – and later rewritten [to Rust](https://newsletter.pragmaticengineer.com/i/215812293/solving-load-challenges). Anthropic and OpenAI faced the same challenge with the Python monolith: the CPU footprint of the monolith started to become a growing problem.

</details>

3. 这次重写是在团队没有 Rust 专家、也没有严格代码审查的情况下完成的。一年前，同一个团队为新服务选择了 Go，因为那是团队成员会读会写的语言。但到了 2026 年，他们觉得 Claude 的 Rust 能力已经足够强，而且在重写过程中 Claude 帮助工程师学习了更多 Rust 知识。团队没有做严格的代码审查，但拥有一个“不公平”的优势：现有的 Python API 本身就是完美的测试套件。他们设置让新的 Rust API 镜像现有 API，不断迭代直到所有响应完全一致。此外，Katelyn 估计工程师只仔细查看了约 20% 的生成代码：

<details><summary>Original English</summary>

3. The rewrite was done without Rust experts on the team or strict code reviews. A year earlier, the same team picked Go for their new services because it was a language that team members knew how to read and write. But by 2026, they felt that Claude was good enough at Rust, and Claude helped engineers learn more about Rust during the rewrite. The team did not do strict code reviews, but had the “unfair” advantage of the existing Python API being a perfect test harness. They set up the new Rust API to shadow the current API, and iterated until all responses were identical. Also, Katelyn estimates that engineers looked closely at only ~20% of the code generated:

</details>

> “只要你真的能把事情精简到某种可验证的程度，那么你就不必去查看每一行被写出来的 Rust 代码。”

<details><summary>Original English</summary>

> “As long as you can really boil something down to make it verifiable in some way, then you don’t have to look at every single line of Rust code that’s getting written.”

</details>

4. Anthropic 有一个全天候运行的代码审查 agent。该公司为所有 pull request 运行一个 Claude 代码审查分类器。它负责决定：

<details><summary>Original English</summary>

4. Anthropic has its own code review agent running at all times. The company has a Claude code review classifier running for all pull requests. It decides:

</details>

是否需要人工审查？对于“机械性”且低风险的更改，比如升级 SDK 版本或使用更新的模型，Claude 可以决定不需要人工审查。修复不稳定的测试（flaky tests）也是如此——在这种情况下，另一个 Claude 会进行审查，然后合并并部署。

<details><summary>Original English</summary>

Does it need a human review? For “mechanical” and low risk changes like an SDK version bump or using a newer model, Claude can decide there’s no human review needed. This is also the case for fixing flaky tests, in which case, another Claude does the review, then merges and deploys it.

</details>

需要多少人审查？对于确实需要人工审查的更改，Claude 会评估风险并结合其他规则来决定需要多少名人类审查者。

<details><summary>Original English</summary>

How many human reviews does it need? For changes that do need human reviews, Claude scores the risk and takes into account additional rules to decide how many human reviews are needed.

</details>

需要哪个团队来审查？Claude 会将 PR 路由给合适的团队。

<details><summary>Original English</summary>

Which team needs to do a review? Claude routes the PR to the right teams.

</details>

5. 在 API oncall 中，Claude agent 会比人类先收到报警。几个月来，一个 Claude agent 一直在镜像 API 团队的 oncall 轮值以进行训练。随着团队越来越确信 Claude 能够判断报警是“真实问题”还是“噪音”，他们现在会让这个 agent 先对传入的报警进行分类。长期目标是让 Claude 在不叫醒人类的情况下处理实际故障——但他们目前还没到那一步。我们在最近的深度文章 [AI SRE：它是什么，它将如何改变 on-call，以及它真的管用吗？](https://newsletter.pragmaticengineer.com/p/ai-sre) 中更详细地探讨了 AI SRE 初创公司是如何应对这一挑战的。

<details><summary>Original English</summary>

5. A Claude agent is paged before a human for API oncall. For months, a Claude agent has been shadowing the API oncall rotation of the API team for training. As the team have gained confidence that Claude can tell if an alert is “real” or “noise,” they now let this agent categorize an incoming alert first. The long-term goal is for Claude to handle actual incidents without waking up a human – but they’re not there yet. We cover more on how AI SRE startups are tackling the same challenge in our recent deepdive, [AI SRE: what is it, how could it change on-call – and does it work?](https://newsletter.pragmaticengineer.com/p/ai-sre)

</details>

6. 新入职 Anthropic 的工程师的上手方式是“和 Claude 聊”。以前科技公司的新员工会有“入职导师”，由工程师通常通过画框和画图来向他们解释系统架构。但在 Anthropic 不是这样，Claude 连接到了代码库和内部系统，工程师只需让它解释东西是如何运作的。Claude 甚至可以创建交互式教程和可视化图表。这和 OpenAI 工程师使用 Codex 进行入职上手非常相似，我们在 [与 Tibo Sottiaux 的播客节目](https://newsletter.pragmaticengineer.com/p/building-codex-with-tibo-sottiaux) 中也聊过这一点。

<details><summary>Original English</summary>

6. Onboarding for new Anthropic engineers is “talk to Claude.” New joiners at tech companies used to have “onboarding buddies” and engineers who explained the architecture of systems to them, often by drawing boxes and diagrams. Not so at Anthropic, where Claude is connected to the codebase and internal systems, and engineers just ask it to explain how things work. Claude can even create interactive tutorials and visualizations. It’s pretty similar to how OpenAI engineers use Codex for onboarding, as covered in our [podcast episode with Tibo Sottiaux](https://newsletter.pragmaticengineer.com/p/building-codex-with-tibo-sottiaux).

</details>

7. 有一件事没有改变，那就是对规划和对齐的需求。Katelyn 的团队与推理（Inference）、研究（Research）、安全（Safety）和应用（App）团队打交道。启动一个项目时，会花大量时间和精力让所有人达成共识。Katelyn 说，规划时间与“AI 之前”相比没有太大变化。普通工程师实际上花在协调上的时间比花在实现上的时间还要多！

<details><summary>Original English</summary>

7. One thing that hasn’t changed is the need for planning and alignment. Katelyn’s team interacts with Inference, Research, Safety, and App teams. When kicking off a project, a lot of time and effort is spent on getting everyone on the same page. Katelyn says that planning time has not changed much from “pre-AI”. The average engineer actually spends more time coordinating than on implementation!

</details>

8. 另一件没有改变的事是“两张披萨团队”（two-pizza teams）。Anthropic 的团队仍然是约 5-8 人的两张披萨团队。Katelyn 说，这是因为这是理解复杂系统和安排 oncall 轮值的合适规模。团队仍然拥有系统并负责响应报警。而且对每个系统负责的是一个团队，而不是某个个人！

<details><summary>Original English</summary>

8. Another thing that has not changed is two-pizza teams. Teams at Anthropic are still two-pizza teams of around 5-8 people. Katelyn says it’s because this is the right size for understanding a complex system and staffing an oncall rotation. Teams still own systems, and get paged. And it is a team – not an individual – that’s responsible for each system!

</details>

9. Anthropic 的工程师花在构建工具上的时间比以前多得多。即使在产品团队中，工程师也在花更多时间构建能加速自己工作的工具。例如，Katelyn 团队的一名工程师搭建了一个 Slack 频道，运行一个多 agent 团队来朝着同一个目标推进，尽管这并不是分配给该工程师的任务。

<details><summary>Original English</summary>

9. Engineers at Anthropic spend a lot more time building tooling than before. Even on product teams, engineers are spending a lot more time building tools that help them to accelerate their own work. For example, an engineer on Katelyn’s team set up a Slack channel that runs a multi-agent team towards a single goal, even though it was not a task assigned to the engineer.

</details>

10. 精通某门编程语言开始变得不再重要。在 AI 时代之前，Katelyn 花了大量时间学习编程语言。我问她，如今有了 AI，想到编程语言变得不那么重要，作为工程师会不会觉得难受。Katelyn 指出，有些工程师一直就不太在意语言本身；而对于热爱语言的工程师，她说在语言和框架本身上仍然有很多工作可做。

<details><summary>Original English</summary>

10. Knowing a programming language well is starting to not matter. Katelyn invested a lot of time, pre-AI, into learning languages. I asked if it hurts as an engineer to consider that programming languages matter less these days, with AI. Katelyn pointed out that some engineers always cared little about languages, and for engineers who love languages, she says there’s still work to be done on languages and frameworks themselves.

</details>

11. 在优秀候选人接连挂掉编程面试后，Katelyn 的团队淘汰了传统编程面试。那些在其他面试中表现极其出色的候选人开始挂在编程面试上，因为他们不再手写代码了。在还没有固定替代方案的情况下，团队正在积极尝试与编程 agent 一起进行的面试。设计（架构）面试和项目深挖面试则保持不变。

<details><summary>Original English</summary>

11. Katelyn’s team phased out the coding interview after strong candidates kept failing it. Candidates who crushed other interviews were starting to fail the coding one because they no longer write code by hand. In the absence of a set replacement, the team is actively experimenting with interviews conducted together with coding agents. The design (architecture) and project deepdive interviews remain unchanged.

</details>

12. 对于晋升来说，“完成一个项目所花的时间”现在已经毫无意义。Anthropic 仍然有职级和晋升流程。但当一个原本需要一年的项目现在借助 AI 几天或几周就能完成时，完成所花的时间就没什么意义了！Katelyn 说，他们转而回归到评估项目的影响力；例如，节省了多少 CPU 使用量、降低了多少延迟，或者避免了多少次故障。

<details><summary>Original English</summary>

12. For promotions, the “time to complete a project” is now meaningless. Anthropic still has levels and a promotion process. But the time taken to completion is pretty meaningless when a year-long project can now be done in days or weeks with AI! Katelyn says that they fall back on evaluating the impact of projects; for example, how much CPU usage was saved, how much was latency reduced by, or how many incidents were avoided.

</details>

Katelyn 写给陷入身份危机的工程师的话：人类还有大量与 agent 相关的工程问题要解决。她曾对此写过一篇 [详细的文章](https://www.katelynlesse.com/blog/new-problems-for-engineers-to-solve)。核心观点如下：

<details><summary>Original English</summary>

Katelyn’s message to engineers with an identity crisis: humans have plenty of engineering to solve, related to agents. She has written about this [in detail](https://www.katelynlesse.com/blog/new-problems-for-engineers-to-solve). The takeaway:

</details>

> “这是写给那些因为觉得自己的知识和技能将不再重要而陷入身份危机的工程师的：你和你的技能可能决定着与 agent 相关的基础设施问题能否得到解决，以及多 agent 系统能否解决世界上最困难的问题。你们可以而且应该深入这些领域，学习新东西，形成自己的观点。这个领域还有如此广阔的空间等待新的解决方案。这是一个让你的技能大展身手的极其令人兴奋的时代。”

<details><summary>Original English</summary>

> “This is for the engineers feeling an identity crisis because they think their knowledge and skills won’t be important: you and your skills can be the difference in whether or not agentic infrastructure-related problems get tackled, and whether multiagent systems can solve the world’s hardest problems. You can and should go deep in these domains, learn new things, and form opinions. So much of this problem space is wide open for new solutions. It’s an incredibly exciting time to put your skills to work.”

</details>

### 与本期相关的 The Pragmatic Engineer 深度文章（The Pragmatic Engineer deepdives relevant for this episode）

• [Anthropic 的软件构建方式正在如何变化](https://newsletter.pragmaticengineer.com/p/inside-anthropic)

<details><summary>Original English</summary>

• [How building software is changing at Anthropic](https://newsletter.pragmaticengineer.com/p/inside-anthropic)

</details>

• [Claude Code 是如何构建的](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built)

<details><summary>Original English</summary>

• [How Claude Code is built](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built)

</details>

• [走进 OpenAI 的 agent 软件工厂](https://newsletter.pragmaticengineer.com/p/openai-software-factory)

<details><summary>Original English</summary>

• [Inside OpenAI’s agentic software factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory)

</details>

• [代码审查正在发生什么？](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)

<details><summary>Original English</summary>

• [What is happening with code reviews?](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)

</details>

• [当 AI 写了几乎所有代码，软件工程会怎样？](https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what)

<details><summary>Original English</summary>

• [When AI writes almost all code, what happens to software engineering?](https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what)

</details>

• [AI SRE：它是什么，它将如何改变 on-call，以及它真的管用吗？](https://newsletter.pragmaticengineer.com/p/ai-sre)

<details><summary>Original English</summary>

• [AI SRE: what is it, how could it change on-call – and does it work?](https://newsletter.pragmaticengineer.com/p/ai-sre)

</details>

• [把迁移做好](https://newsletter.pragmaticengineer.com/p/migrations)

<details><summary>Original English</summary>

• [Migrations Done Well](https://newsletter.pragmaticengineer.com/p/migrations)

</details>

• [走进 Stripe 的工程文化](https://newsletter.pragmaticengineer.com/p/stripe)

<details><summary>Original English</summary>

• [Inside Stripe’s Engineering Culture](https://newsletter.pragmaticengineer.com/p/stripe)

</details>

• [Anthropic 是如何构建 Artifacts 的](https://newsletter.pragmaticengineer.com/p/how-anthropic-built-artifacts)

<details><summary>Original English</summary>

• [How Anthropic built Artifacts](https://newsletter.pragmaticengineer.com/p/how-anthropic-built-artifacts)

</details>

### 时间戳（Timestamps）

[00:00](https://www.youtube.com/watch?v=9oNvKMd7xJo) 开场

<details><summary>Original English</summary>

[00:00](https://www.youtube.com/watch?v=9oNvKMd7xJo) Intro

</details>

[03:09](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=189s) Stripe

[07:04](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=424s) Claude API 的工作原理

<details><summary>Original English</summary>

[07:04](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=424s) How the Claude API works

</details>

[10:21](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=621s) 用 Rust 重写 Claude API

<details><summary>Original English</summary>

[10:21](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=621s) The Rust rewrite of the Claude API

</details>

[23:40](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=1420s) 用镜像流量验证重写结果

<details><summary>Original English</summary>

[23:40](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=1420s) Verifying the rewrite with shadow traffic

</details>

[31:11](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=1871s) 用 Claude 让新员工入职上手

<details><summary>Original English</summary>

[31:11](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=1871s) Onboarding new hires with Claude

</details>

[44:35](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=2675s&pp=0gcJCWMAwfN6Pr3D) 构建 Claude Managed Agents

<details><summary>Original English</summary>

[44:35](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=2675s&pp=0gcJCWMAwfN6Pr3D) Building Claude Managed Agents

</details>

[53:59](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=3239s) Anthropic 的工程团队如何运作

<details><summary>Original English</summary>

[53:59](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=3239s) How engineering teams work at Anthropic

</details>

[58:43](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=3523s) agent 独立处理的工作

<details><summary>Original English</summary>

[58:43](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=3523s) What agents handle on their own

</details>

[1:04:47](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=3887s) 人工代码审查

<details><summary>Original English</summary>

[1:04:47](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=3887s) Human code review

</details>

[1:06:41](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=4001s) 与 Claude 一起 oncall

<details><summary>Original English</summary>

[1:06:41](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=4001s) Oncall with Claude

</details>

[1:09:31](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=4171s) 产品经理向生产环境发布功能

<details><summary>Original English</summary>

[1:09:31](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=4171s) Product managers shipping to production

</details>

[1:16:25](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=4585s) Anthropic 的软件工厂

<details><summary>Original English</summary>

[1:16:25](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=4585s) Anthropic’s software factory

</details>

[1:24:13](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=5053s) 淘汰传统编程面试

<details><summary>Original English</summary>

[1:24:13](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=5053s) Phasing out traditional coding interviews

</details>

[1:28:24](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=5304s) 职级、晋升和绩效评估

<details><summary>Original English</summary>

[1:28:24](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=5304s) Levels, promotions, and performance reviews

</details>

[1:33:21](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=5601s) 软件工程师的身份危机

<details><summary>Original English</summary>

[1:33:21](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=5601s) The software engineer identity crisis

</details>

[1:47:23](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=6443s&pp=0gcJCWMAwfN6Pr3D) 书籍推荐

<details><summary>Original English</summary>

[1:47:23](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=6443s&pp=0gcJCWMAwfN6Pr3D) Book recommendation

</details>

[1:48:12](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=6492s) 结语与要点

<details><summary>Original English</summary>

[1:48:12](https://www.youtube.com/watch?v=9oNvKMd7xJo&t=6492s) Closing takeaways

</details>

### 参考资料（References）

在哪里找到 Katelyn Lesse：

<details><summary>Original English</summary>

Where to find Katelyn Lesse:

</details>

• 网站：[https://www.katelynlesse.com/](https://www.katelynlesse.com/)

<details><summary>Original English</summary>

• Website: [https://www.katelynlesse.com/](https://www.katelynlesse.com/)

</details>

• X: [https://x.com/katelyn_lesse](https://x.com/katelyn_lesse)

• LinkedIn: [https://www.linkedin.com/in/katelynlesse/](https://www.linkedin.com/in/katelynlesse/)

书籍推荐：

<details><summary>Original English</summary>

Book recommendation:

</details>

• Andy Weir 著《挽救计划》（Project Hail Mary）：[https://www.penguinrandomhouse.com/books/611060/project-hail-mary-by-andy-weir/](https://www.penguinrandomhouse.com/books/611060/project-hail-mary-by-andy-weir/)

<details><summary>Original English</summary>

• Project Hail Mary by Andy Weir: [https://www.penguinrandomhouse.com/books/611060/project-hail-mary-by-andy-weir/](https://www.penguinrandomhouse.com/books/611060/project-hail-mary-by-andy-weir/)

</details>

节目中提到的内容：

<details><summary>Original English</summary>

Mentions during the episode:

</details>

• Michael Hartl 著《Ruby on Rails 教程》：[https://www.railstutorial.org/](https://www.railstutorial.org/)

<details><summary>Original English</summary>

• Ruby on Rails Tutorial by Michael Hartl: [https://www.railstutorial.org/](https://www.railstutorial.org/)

</details>

• 通过稳定接口扩展 Managed Agents：[https://www.anthropic.com/research/managed-agents](https://www.anthropic.com/research/managed-agents)

<details><summary>Original English</summary>

• Scaling Managed Agents with stable interfaces: [https://www.anthropic.com/research/managed-agents](https://www.anthropic.com/research/managed-agents)

</details>

• Anthropic 的超级碗广告“Claude is a space to think”：[https://www.anthropic.com/news/claude-is-a-space-to-think](https://www.anthropic.com/news/claude-is-a-space-to-think)

<details><summary>Original English</summary>

• Anthropic’s Super Bowl campaign, Claude is a space to think: [https://www.anthropic.com/news/claude-is-a-space-to-think](https://www.anthropic.com/news/claude-is-a-space-to-think)

</details>

• Katelyn Lesse 著《CPU 短缺对软件团队意味着什么》：[https://www.katelynlesse.com/blog/cpu-shortage-software-teams](https://www.katelynlesse.com/blog/cpu-shortage-software-teams)

<details><summary>Original English</summary>

• What the CPU shortage means for software teams by Katelyn Lesse: [https://www.katelynlesse.com/blog/cpu-shortage-software-teams](https://www.katelynlesse.com/blog/cpu-shortage-software-teams)

</details>

• 与 Alice Ryhl 探讨为什么 Rust 与众不同：[https://newsletter.pragmaticengineer.com/p/why-rust-is-different-with-alice](https://newsletter.pragmaticengineer.com/p/why-rust-is-different-with-alice)

<details><summary>Original English</summary>

• Why Rust is different, with Alice Ryhl: [https://newsletter.pragmaticengineer.com/p/why-rust-is-different-with-alice](https://newsletter.pragmaticengineer.com/p/why-rust-is-different-with-alice)

</details>

• Felix Rieseberg 著《渴望胜过资历：给初级工程师的建议》：[https://felixrieseberg.com/hunger-beats-tenure-advice-for-junior-engineers/](https://felixrieseberg.com/hunger-beats-tenure-advice-for-junior-engineers/)

<details><summary>Original English</summary>

• Hunger beats tenure: Advice for junior engineers by Felix Rieseberg: [https://felixrieseberg.com/hunger-beats-tenure-advice-for-junior-engineers/](https://felixrieseberg.com/hunger-beats-tenure-advice-for-junior-engineers/)

</details>

• Katelyn Lesse 著《留给工程师解决的新问题》：[https://www.katelynlesse.com/blog/new-problems-for-engineers-to-solve](https://www.katelynlesse.com/blog/new-problems-for-engineers-to-solve)

<details><summary>Original English</summary>

• The new set of problems for engineers to solve by Katelyn Lesse: [https://www.katelynlesse.com/blog/new-problems-for-engineers-to-solve](https://www.katelynlesse.com/blog/new-problems-for-engineers-to-solve)

</details>

• Thariq 关于工程师和非工程师如何看待自己技能的帖子：

<details><summary>Original English</summary>

• Thariq’s post on how engineers and non-engineers feel about their skills:

</details>

[![X avatar for @trq212](https://substackcdn.com/image/fetch/$s_!dAX_!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1976939058741039104%2Fr3GgzqRh.jpg)  Thariq@trq212       现在正发生一件很奇怪的事：技术人很伤心，他们觉得自己的技能现在没用了；非技术人却拼命希望自己更懂技术，这样就能更好地使用 agent  2026年10月28日 晚上8:39 · 198万次浏览    1,550条回复 · 2,410次转帖 · 3.69万个赞](https://x.com/trq212/status/2115544056038350960)

<details><summary>Original English</summary>

[![X avatar for @trq212](https://substackcdn.com/image/fetch/$s_!dAX_!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1976939058741039104%2Fr3GgzqRh.jpg)  Thariq@trq212       very weird thing happening rn technical people are sad, they think their skills are now useless non-technical people are desperately wishing they were more technical so they could use agents better  8:39 PM · Oct 28, 2026 · 1.98M Views    1.55K Replies · 2.41K Reposts · 36.9K Likes](https://x.com/trq212/status/2115544056038350960)

</details>

技术、工具和供应商：

<details><summary>Original English</summary>

Technologies, tools, and vendors:

</details>

• Claude Messages API: [https://platform.claude.com/docs/en/api/http/messages](https://platform.claude.com/docs/en/api/http/messages)

• Model Context Protocol (MCP): [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)

• Stripe Accounts v2: [https://docs.stripe.com/connect/accounts-v2](https://docs.stripe.com/connect/accounts-v2)

• Claude Managed Agents: [https://platform.claude.com/docs/en/managed-agents/overview](https://platform.claude.com/docs/en/managed-agents/overview)

• Claude Tag: [https://support.claude.com/en/articles/15594475-what-is-claude-tag](https://support.claude.com/en/articles/15594475-what-is-claude-tag)

• Claude prompt-cache 诊断：[https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics](https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics)

<details><summary>Original English</summary>

• Claude prompt-cache diagnostics: [https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics](https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics)

</details>

• 重新设计 Anthropic 的源代码管理（Scion）：[https://www.anthropic.com/research/redesigning-source-control](https://www.anthropic.com/research/redesigning-source-control)

<details><summary>Original English</summary>

• Redesigning source control at Anthropic (Scion): [https://www.anthropic.com/research/redesigning-source-control](https://www.anthropic.com/research/redesigning-source-control)

</details>

• Betterment: [https://www.betterment.com/](https://www.betterment.com/)

• Stripe Capital: [https://stripe.com/capital](https://stripe.com/capital)

—

制作与营销：[Pen Name](https://penname.co/)。

<details><summary>Original English</summary>

Production and marketing by [Pen Name](https://penname.co/).

</details>