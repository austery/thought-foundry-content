---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones
web_feed:
  articleId: cmxrjovz90000p9edduwf2q6p
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones
  sourceUrl: https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones
speaker: The Pragmatic Engineer
title: 与 Angie Jones 聊构建 AI agent
original_title: Building AI agents with Angie Jones
date: '2026-12-16'
summary: 本文介绍了 Agentic AI Foundation VP Angie Jones 关于构建 AI Agent 的经验与见解。她指出在 Block 公司，尽管 AI 采用率高达 95%，但初期因主要使用自动补全功能，开发速度并未提升；只有当工程师开始将任务委托给 Agent 时，生产力才显著提高。文章详细阐述了 Agent 的核心组件（循环、模型、工具、上下文与记忆）、MCP 协议的重要性以及测试与评估在确保 Agent 可靠性中的作用，并建议工程师从构建 Agent 开始以掌握这一新技能。
area: tech-engineering
category: ai-application
tags:
  - ai-agents
  - mcp-protocol
  - software-engineering
  - ai-testing
  - block-inc
people:
  - Angie Jones
  - Gergely Orosz
companies_orgs:
  - Block
  - Agentic AI Foundation
  - Anthropic
  - OpenAI
  - Goose
products_models:
  - MCP
  - Goose
  - AGENTS.md
  - Mastra
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

Agentic AI Foundation 副总裁 Angie Jones 解释了为什么 Block 大约 95% 的 AI 采用率几乎没有提升交付速度，以及工程师如何构建、测试并保护自己的 agent。

<details><summary>Original English</summary>

Agentic AI Foundation VP Angie Jones explains why roughly 95% AI adoption barely moved shipping speed at Block, and how engineers can build, test, and secure agents of their own.

</details>

现在就在 [YouTube](https://youtu.be/ASQOSHacnS8)、[Spotify](https://open.spotify.com/episode/2fG7LaDH87Cfhml2yTPmFj?si=ZF53QMsmS9q9zhjlt8d8Bw) 和 [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199) 上收听和观看。本期节目的文字实录见本页顶部，时间戳见本页底部。

<details><summary>Original English</summary>

Listen and watch now on [YouTube](https://youtu.be/ASQOSHacnS8), [Spotify](https://open.spotify.com/episode/2fG7LaDH87Cfhml2yTPmFj?si=ZF53QMsmS9q9zhjlt8d8Bw) and [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199). See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

</details>

### 本期赞助商（Brought to You by）

![](https://substackcdn.com/image/fetch/$s_!PDDS!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa3e14da4-b493-4b54-b18d-0b618a4a59f4_1600x140.png)

• [turbopuffer](https://turbopuffer.com/pragmatic)——当你需要将搜索扩展 10 到 100 倍，或者手头有必须保持隔离的敏感数据时，就会用到这个搜索数据库。Anthropic、《纽约时报》、Harvey 和 Cognition 都在 tpuf 上运行关键的搜索工作负载。[立即了解](https://turbopuffer.com/pragmatic)

<details><summary>Original English</summary>

• [turbopuffer](https://turbopuffer.com/pragmatic) – the search database you turn to when you need to scale search by 10-100x, or when you have sensitive data that has to remain isolated. Anthropic, The New York Times, Harvey, and Cognition all run critical search workloads on tpuf. [Check it out](https://turbopuffer.com/pragmatic)

</details>

• [WorkOS Agent Auth](https://agentauth.com/)：agent 的前门。它处理 agent 连接到你应用的所有可能方式，并内置了控制和监控功能。[申请抢先体验](https://agentauth.com/)

<details><summary>Original English</summary>

• [WorkOS Agent Auth](https://agentauth.com/): the front door for agents. It handles every possible way that agents connect to your app, with controls and monitoring included. [Request early access](https://agentauth.com/)

</details>

• [Linear](https://linear.app/pragmatic)——认识全新的 Linear：从第一条客户反馈到代码部署的全新软件交付方式。Linear 现已推出 Signals（了解客户需求）、Workbench（其云端 IDE）以及审查 agent——它们都能与你现有的 agent 和工具良好配合。立即体验并获赠 [六个月免费的 Business 计划](https://linear.app/pragmatic)。

<details><summary>Original English</summary>

• [Linear](https://linear.app/pragmatic) – meet the new Linear: a new way to ship software from the first piece of customer feedback to deployed code. Linear now comes with Signals (understand what customers want) Workbench (their cloud IDE), and their review agent – which all works nicely with your existing agents and tools. Check it out and get [six months of Business for free](https://linear.app/pragmatic).

</details>

[![](https://substackcdn.com/image/fetch/$s_!nK6D!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F94e2ee72-7ced-4315-8467-d670ab5d86bf_1234x716.png)](https://substackcdn.com/image/fetch/$s_!nK6D!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F94e2ee72-7ced-4315-8467-d670ab5d86bf_1234x716.png)

全新的 Linear 系统。[立即了解](https://linear.app/releases/2026)

<details><summary>Original English</summary>

The new Linear system. [Check it out](https://linear.app/releases/2026)

</details>

### 本期内容（In this episode）

Block 几乎所有工程师都在使用 AI，但这并没有让发布到生产环境变得更快。这是为什么？

<details><summary>Original English</summary>

Almost all engineers at Block used AI – but it didn’t make shipping to production faster. How come?

</details>

今天的嘉宾是 [Angie Jones](https://angiejones.tech/)，她是 Agentic AI Foundation 的开发者体验副总裁，同时也是 Java Champion 和开源 AI agent [Goose](https://goose-docs.ai/) 的维护者。在 Block，她负责 AI 教育，教工程师和非工程师如何使用 agent。她回顾了高采用率数字未能反映的问题，讲述了 Block 作为早期设计合作伙伴如何深刻影响了 MCP 协议，以及在更多团队开始将工作委托给 Slack 和 CI 中的 agent 后，生产力是如何提升的。

<details><summary>Original English</summary>

Today’s guest is [Angie Jones](https://angiejones.tech/), VP of Developer Experience at the Agentic AI Foundation, who’s also a Java Champion, and a maintainer of [Goose](https://goose-docs.ai/), an open-source AI agent. At Block, she headed up AI education, teaching engineers and non-engineers how to use agents. She reflects on what high adoption numbers fail to capture, how Block heavily influenced the MCP protocol as an early design partner, and how productivity improved after more teams started delegating work to agents in Slack and CI.

</details>

我们聊到了 Angie 对 agent 的心智模型：循环、模型、工具、上下文和记忆。我们探讨了何时使用 skills 而非 AGENTS.md，Goose 如何将单元测试与 evals 结合起来，以及 Block 安全团队对 Goose 进行“[红队演练](https://en.wikipedia.org/wiki/Red_team)”时获得的有趣发现。

<details><summary>Original English</summary>

We talk about Angie’s mental model for agents: the loop, the model, tools, context, and memory. We get into when to use skills versus. AGENTS.md, how Goose combines unit tests with evals, and interesting learnings from Block’s security team “[red-teaming](https://en.wikipedia.org/wiki/Red_team)” Goose.

</details>

Angie 还回顾了自己和团队所有人一起在 Block 失业的那段经历，以及构建 AI agent 如何带来与写代码相似的心流状态。

<details><summary>Original English</summary>

Angie reflects on losing her job at Block along with everyone else on her team, and how building AI agents creates a similar flow state to that which she experiences during coding.

</details>

### 与 Angie 对话的要点（Takeaways from the conversation with Angie）

<https://www.youtube.com/watch?v=ASQOSHacnS8>

以下是与 Angie 对话中的 10 个有趣部分：

<details><summary>Original English</summary>

Here are 10 interesting parts from this chat with Angie:

</details>

1. Angie 在没有学过 Rust 的情况下，成为了 Rust 项目 [Goose](https://github.com/aaif-goose) 的维护者。Angie 是 C++ 和 Java 专家，从未学过 Rust——但借助 AI agent，她能对代码库进行复杂的修改（[比如这个](https://github.com/aaif-goose/goose/commit/40246432dc6cc9a59a20d400c4f252bcd9d12bc1)），依靠 agent 来保证语法正确。

<details><summary>Original English</summary>

1. Angie became a maintainer of [Goose](https://github.com/aaif-goose), a Rust project, without learning Rust. Angie is a C++ and Java expert, and never learned Rust – but with AI agents, she can make complex changes ([like this](https://github.com/aaif-goose/goose/commit/40246432dc6cc9a59a20d400c4f252bcd9d12bc1)) to the codebase, relying on the agent to get the syntax right.

</details>

[![](https://substackcdn.com/image/fetch/$s_!WIP-!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F71a9f01a-a922-44da-aaf2-e73bc67becfc_940x632.png)](https://substackcdn.com/image/fetch/$s_!WIP-!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F71a9f01a-a922-44da-aaf2-e73bc67becfc_940x632.png)

按增删代码行数计算，Angie 是 Goose 的第 5 大贡献者。来源：[GitHub](https://github.com/aaif-goose/goose/graphs/contributors?from=2024-08-22T03%3A56%3A27.610Z&to=2026-12-13T00%3A00%3A00.000Z)

<details><summary>Original English</summary>

Angie is the #5 contributor to Goose by lines added and deleted. Source: [GitHub](https://github.com/aaif-goose/goose/graphs/contributors?from=2024-08-22T03%3A56%3A27.610Z&to=2026-12-13T00%3A00%3A00.000Z)

</details>

2. Angie 早在 2018 年就预言测试对 AI 至关重要。在 ChatGPT 出现前好几年，Angie 写了一篇博客文章《[人工世界中的测试现实](https://angiejones.tech/the-reality-of-testing-in-an-artificial-world/)》，指出 AI 应用比“确定性”应用需要多得多的测试。她当时谈的是基于 ML 的 AI 系统，但这同样适用于基于 LLM 的系统。

<details><summary>Original English</summary>

2. Angie predicted that testing would be crucial with AI back in 2018. Years before ChatGPT, Angie wrote the blog post ‘[The Reality of Testing in an Artificial World](https://angiejones.tech/the-reality-of-testing-in-an-artificial-world/),’ which argues that AI applications require a lot more testing than “deterministic” applications. Angie was talking about ML-based AI systems at the time, but it applies to LLM-based systems.

</details>

3. Goose 是有史以来第一个 MCP 客户端，由 Block 与 Anthropic 合作构建。在 Block，ML 工程师 Bradley Axen 在 AI 模型还不支持工具调用之前就构建了一个 AI agent。他为每个系统都写了定制集成，随后意识到需要某种协议会很有帮助。Block 联系了 Anthropic，对方回复说他们正在创建一个名为 MCP 的新协议，并且正好在寻找设计合作伙伴。双方展开了合作，Block 随后深刻影响了 MCP 协议的第一个版本！

<details><summary>Original English</summary>

3. Goose was the first-ever MCP client, and Block built it with Anthropic. At Block, ML engineer Bradley Axen built an AI agent before tool calling was available for AI models. He wrote one-off integrations for every system, and realized some kind of protocol would be helpful. Block reached out to Anthropic, which replied that it was creating a new protocol called MCP – and happened to be seeking a design partner. They teamed up and Block went on to heavily influence the first version of the MCP protocol!

</details>

4. 在 Block，约 3,500 名工程师中有 95% 在使用 AI，但开发速度却停滞不前。Angie 对此进行了调查，发现截至 2025 年底，工程师们主要用 AI 来做自动补全，于是她和团队设定了一个目标：让 agent 成为 sprint 团队的成员，并能够从看板上认领工单。当他们在让 AI agent 变得更自主方面开始取得进展时，工程生产力随即上升。

<details><summary>Original English</summary>

4. At Block, 95% of ~3,500 engineers used AI, but developer velocity stayed flat. Angie looked into it and found out that at the end of 2025 engineers used AI mostly for autocomplete, so she and her team set the goal of making agents members of sprint teams, and be able to pick up tickets from the board. When they started to make progress on AI agents being more autonomous, engineering productivity rose.

</details>

5. Angie 的 AI 成熟度模型：

<details><summary>Original English</summary>

5. Angie’s AI maturity model:

</details>

第 0 级：不使用

<details><summary>Original English</summary>

Level 0: not using it

</details>

第 1 级：自动补全

<details><summary>Original English</summary>

Level 1: autocomplete

</details>

第 2 级：对话式使用

<details><summary>Original English</summary>

Level 2: conversational usage

</details>

第 3 级：委托一个大任务中的一部分

<details><summary>Original English</summary>

Level 3: delegating a piece of a bigger task

</details>

第 4 级：委托整块工作

<details><summary>Original English</summary>

Level 4: delegating entire pieces of work

</details>

第 5 级：agent 自己挑选工作并交付

<details><summary>Original English</summary>

Level 5: the agent picks its own work and ships it

</details>

值得将 Angie 的模型与 Steve Yegge 的 [AI 采用八个阶段](https://newsletter.pragmaticengineer.com/i/187563524/3-eight-levels-of-ai-adoption) 进行比较。

<details><summary>Original English</summary>

It’s worth comparing Angie’s model to Steve Yegge’s [eight levels of AI adoption](https://newsletter.pragmaticengineer.com/i/187563524/3-eight-levels-of-ai-adoption).

</details>

6. Angie 心智模型中的 agentic 原语：

<details><summary>Original English</summary>

6. Agentic primitives in Angie’s mental model:

</details>

agent 循环：harness

<details><summary>Original English</summary>

The agent loop: the harness

</details>

模型：比如 Opus 或 GPT-Sol。它是无状态且非确定性的

<details><summary>Original English</summary>

The model: the likes of Opus or GPT-Sol. It’s stateless and nondeterministic

</details>

系统指令：传递给模型的设置指令

<details><summary>Original English</summary>

System instructions: setup instructions passed to the model

</details>

工具：agent 可以访问以完成任务的 CLI 和 MCP

<details><summary>Original English</summary>

Tools: CLIs and MCPs the agent can access to get things done

</details>

上下文 + 记忆：传递给模型的额外信息，以及用于在上下文窗口装不下时存储和召回上下文的系统

<details><summary>Original English</summary>

Context + memory: additional information passed to the model, and a system to store and recall context that does not fit into its context window

</details>

7. Agentic AI Foundation（[AAIF](https://aaif.io/)）是发展最快的开源基金会。AAIF 由 Anthropic、OpenAI 和 Block 创立，如今拥有超过 300 家成员公司，旗下有 10 个项目，包括 [MCP](https://aaif.io/projects/model-context-protocol)、[OpenSandbox](https://aaif.io/projects/opensandbox)、[Agents.md](http://agents.md/) 和 [Goose](https://aaif.io/projects/goose)。Angie 正在参与的一个令人兴奋的新项目属于 agentic 商业领域：Visa、Shopify 和 Stripe 每两周开一次会，共同推进面向行业的新 agentic 协议。

<details><summary>Original English</summary>

7. The Agentic AI Foundation ([AAIF](https://aaif.io/)) is the fastest-growing open-source foundation. Founded by Anthropic, OpenAI, and Block, the AAIF has more than 300 member companies today, and owns 10 projects, including the [MCP](https://aaif.io/projects/model-context-protocol), [OpenSandbox](https://aaif.io/projects/opensandbox), [Agents.md.](http://agents.md/) and [Goose](https://aaif.io/projects/goose). One new, exciting project Angie is working on is in agentic commerce: Visa, Shopify, and Stripe meet once a fortnight to make progress on a new agentic protocol for the industry.

</details>

8. Block 的裁员非常艰难。Block 在 AI 采用和使用方面远超行业，今年早些时候生产力收益开始显现。但这一切在 2 月改变了，当时 Block [裁员了 40%](https://newsletter.pragmaticengineer.com/i/190020609/2-job-cuts-at-block-what-if-ais-not-to-blame)。迄今为止，这仍然是科技行业最大规模的 AI 相关裁员。Angie 和她的团队被裁掉，她回忆说自己曾质疑这是不是她的错：毕竟，如果 AI 采用率没有那么高，裁员规模会不会小一些？我们永远不会知道。

<details><summary>Original English</summary>

8. Layoffs at Block were tough. Block was well ahead of the industry in AI adoption and usage, and early this year the productivity benefits began to show. That all changed in February when Block [laid off 40% of its staff](https://newsletter.pragmaticengineer.com/i/190020609/2-job-cuts-at-block-what-if-ais-not-to-blame). To date, it remains the biggest AI-related layoff in tech. Angie and her team were let go and Angie recalls that she questioned whether she was to blame: after all, if AI adoption was not so high, could have layoffs been smaller? We’ll never know.

</details>

幸运的是，Angie 和团队里的每个人都很快找到了新工作，因为市场对擅长使用、教授和推广 AI 的专家需求很高。这提醒我，从职业稳定性的角度看，成为一项新技术的专家永远不会是糟糕的投资。

<details><summary>Original English</summary>

Happily, Angie and everyone on the team found new jobs quickly because demand was high for experts in using, teaching, and adopting AI. This reminds me that it’s never a bad investment to become an expert in a new technology in terms of career stability.

</details>

9. Angie 认为编程面试将会失宠。大多数雇主会寻找熟练、实战经验丰富的 AI 使用者——能使用 agent，而且更重要的是——他们会看重构建和部署 agent 的经验与过往业绩。

<details><summary>Original English</summary>

9. Angie believes coding interviews will fall out of favor. Most employers will be looking for skilled, hands-on users of AI, in terms of being able to use agents, and – more importantly – they’ll value experience and a track record of building and deploying agents.

</details>

10. “现在就开始从零构建 agent。”以下是 Angie 给工程师的建议，用她的原话来说：

<details><summary>Original English</summary>

10. “Start building agents from scratch now.” Angie’s advice to engineers, in her words:

</details>

> “很快就会要求你为公司创建 agent，或者在面向客户的应用中构建 agentic 能力。
> [工程师应该问自己]作为一名工程师，是什么让你区别于市场部那个把这些 agent 用得出神入化的“Bob”？”

<details><summary>Original English</summary>

> “The time is coming very soon when you’ll be expected to create agents for your company or build agentic capabilities into customer-facing applications.
> [An engineer should ask] what differentiates them as an engineer from the “Bob” in marketing, who’s a beast at using these agents?”

</details>

我同意：我们工程师不仅要会使用 agent，还需要能够构建可靠的 agent，对其进行推理并做出合理的权衡。Angie 的建议是选一个框架（她喜欢 [Mastra](https://mastra.ai/)），然后开始构建一个除编程以外任何用途的 agent；你会在这个过程中培养构建新原语的宝贵技能。

<details><summary>Original English</summary>

I agree: we engineers need to be able to build reliable agents, reason about them – and make sensible tradeoffs – as well as use them. Angie’s advice is to pick a framework (she likes [Mastra](https://mastra.ai/)) and start building an agent that does anything except coding; you’ll develop valuable skills in building a new primitive.

</details>

### 与本期相关的 The Pragmatic Engineer 深度文章（The Pragmatic Engineer deepdives relevant for this episode）

• [OpenAI 的 agentic 软件工厂内部](https://newsletter.pragmaticengineer.com/p/openai-software-factory)

<details><summary>Original English</summary>

• [Inside OpenAI’s agentic software factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory)

</details>

• [Ramp AI 转型内部](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation)

<details><summary>Original English</summary>

• [Inside Ramp’s AI Transformation](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation)

</details>

• [Steve Yegge 谈 AI agent 与软件工程的未来](https://newsletter.pragmaticengineer.com/p/steve-yegge-on-ai-agents-and-the)

<details><summary>Original English</summary>

• [Steve Yegge on AI Agents and the Future of Software Engineering](https://newsletter.pragmaticengineer.com/p/steve-yegge-on-ai-agents-and-the)

</details>

• [在真实世界中构建 MCP 服务器](https://newsletter.pragmaticengineer.com/p/mcp-deepdive)

<details><summary>Original English</summary>

• [Building MCP servers in the real world](https://newsletter.pragmaticengineer.com/p/mcp-deepdive)

</details>

• [MCP 协议：新的 AI 开发工具构建块](https://newsletter.pragmaticengineer.com/p/mcp)

<details><summary>Original English</summary>

• [MCP Protocol: a new AI dev tools building block](https://newsletter.pragmaticengineer.com/p/mcp)

</details>

• [面向开发者的 LLM evals 实用指南](https://newsletter.pragmaticengineer.com/p/evals)

<details><summary>Original English</summary>

• [A pragmatic guide to LLM evals for devs](https://newsletter.pragmaticengineer.com/p/evals)

</details>

• [与 Hillel Wayne 聊形式化方法](https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne)

<details><summary>Original English</summary>

• [Formal methods with Hillel Wayne](https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne)

</details>

• [与 Matt Pocock 聊 AI Skills](https://newsletter.pragmaticengineer.com/p/ai-skills-with-matt-pocock)

<details><summary>Original English</summary>

• [AI Skills with Matt Pocock](https://newsletter.pragmaticengineer.com/p/ai-skills-with-matt-pocock)

</details>

• [与 Dex Horthy 聊上下文工程](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy)

<details><summary>Original English</summary>

• [Context engineering with Dex Horthy](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy)

</details>

• [与 Steve Yegge 聊从 IDE 到 AI agent](https://newsletter.pragmaticengineer.com/p/from-ides-to-ai-agents-with-steve)

<details><summary>Original English</summary>

• [From IDEs to AI Agents with Steve Yegge](https://newsletter.pragmaticengineer.com/p/from-ides-to-ai-agents-with-steve)

</details>

### 时间戳（Timestamps）

[00:00](https://www.youtube.com/watch?v=ASQOSHacnS8) 开场

<details><summary>Original English</summary>

[00:00](https://www.youtube.com/watch?v=ASQOSHacnS8) Intro

</details>

[03:08](https://www.youtube.com/watch?v=ASQOSHacnS8&t=188s) Angie 如何进入科技行业

<details><summary>Original English</summary>

[03:08](https://www.youtube.com/watch?v=ASQOSHacnS8&t=188s) How Angie got into tech

</details>

[05:56](https://www.youtube.com/watch?v=ASQOSHacnS8&t=356s) Twitter

[07:39](https://www.youtube.com/watch?v=ASQOSHacnS8&t=459s) Test Automation University

[09:35](https://www.youtube.com/watch?v=ASQOSHacnS8&t=575s) 从 Java Champion 到 Rust 维护者

<details><summary>Original English</summary>

[09:35](https://www.youtube.com/watch?v=ASQOSHacnS8&t=575s) From Java Champion to Rust maintainer

</details>

[15:26](https://www.youtube.com/watch?v=ASQOSHacnS8&t=926s) Block 的 Goose

<details><summary>Original English</summary>

[15:26](https://www.youtube.com/watch?v=ASQOSHacnS8&t=926s) Goose at Block

</details>

[18:50](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1130s) 在整个 Block 推广 agent

<details><summary>Original English</summary>

[18:50](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1130s) Rolling out agents across Block

</details>

[20:02](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1202s) Block 的高 AI 采用率几乎没影响交付速度

<details><summary>Original English</summary>

[20:02](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1202s) High AI adoption at Block barely impacted shipping speed

</details>

[21:36](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1296s) AI agent 构建块

<details><summary>Original English</summary>

[21:36](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1296s) AI agent building blocks

</details>

[25:08](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1508s) AI agent 的构成要素

<details><summary>Original English</summary>

[25:08](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1508s) The building blocks of an AI agent

</details>

[27:56](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1676s) agent 循环

<details><summary>Original English</summary>

[27:56](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1676s) The agent loop

</details>

[31:37](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1897s) MCP、CLI、skills 和 AGENTS.md

<details><summary>Original English</summary>

[31:37](https://www.youtube.com/watch?v=ASQOSHacnS8&t=1897s) MCP, CLIs, skills, and AGENTS.md

</details>

[35:24](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2124s) 模型路由

<details><summary>Original English</summary>

[35:24](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2124s) Model routing

</details>

[39:19](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2359s) Agentic AI 基金会

<details><summary>Original English</summary>

[39:19](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2359s) The Agentic AI Foundation

</details>

[45:17](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2717s) 如何构建你的第一个 agent

<details><summary>Original English</summary>

[45:17](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2717s) How to build your first agent

</details>

[48:31](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2911s) 让 agent 变得可靠

<details><summary>Original English</summary>

[48:31](https://www.youtube.com/watch?v=ASQOSHacnS8&t=2911s) Making agents reliable

</details>

[56:57](https://www.youtube.com/watch?v=ASQOSHacnS8&t=3417s) Evals 与测试 agent

<details><summary>Original English</summary>

[56:57](https://www.youtube.com/watch?v=ASQOSHacnS8&t=3417s) Evals and testing agents

</details>

[1:01:25](https://www.youtube.com/watch?v=ASQOSHacnS8&t=3685s) agent 安全

<details><summary>Original English</summary>

[1:01:25](https://www.youtube.com/watch?v=ASQOSHacnS8&t=3685s) Agent security

</details>

[1:06:35](https://www.youtube.com/watch?v=ASQOSHacnS8&t=3995s) 为什么 Angie 不怀念写代码

<details><summary>Original English</summary>

[1:06:35](https://www.youtube.com/watch?v=ASQOSHacnS8&t=3995s) Why Angie doesn’t miss writing code

</details>

[1:11:57](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4317s) 给热爱编程的工程师的建议

<details><summary>Original English</summary>

[1:11:57](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4317s) Advice for engineers who love coding

</details>

[1:14:30](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4470s&pp=0gcJCWYAwfN6Pr3D) Block 的裁员

<details><summary>Original English</summary>

[1:14:30](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4470s&pp=0gcJCWYAwfN6Pr3D) Block’s layoffs

</details>

[1:20:50](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4850s) 书籍推荐

<details><summary>Original English</summary>

[1:20:50](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4850s) Book recommendation

</details>

[1:21:17](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4877s) 总结要点

<details><summary>Original English</summary>

[1:21:17](https://www.youtube.com/watch?v=ASQOSHacnS8&t=4877s) Takeaways

</details>

### 参考资料（References）

在哪里找到 Angie Jones：

<details><summary>Original English</summary>

Where to find Angie Jones:

</details>

• 网站：[https://angiejones.tech/](https://angiejones.tech/)

<details><summary>Original English</summary>

• Website: [https://angiejones.tech/](https://angiejones.tech/)

</details>

• LinkedIn: [https://www.linkedin.com/in/angiejones/](https://www.linkedin.com/in/angiejones/)

• X: [https://x.com/techgirl1908/](https://x.com/techgirl1908/)

• GitHub: [https://github.com/angiejones](https://github.com/angiejones)

书籍推荐：

<details><summary>Original English</summary>

Book recommendations:

</details>

• Donella H. Meadows《系统之美》（Thinking in Systems: A Primer）：[https://www.penguinrandomhouse.com/books/801035/thinking-in-systems-by-donella-meadows/](https://www.penguinrandomhouse.com/books/801035/thinking-in-systems-by-donella-meadows/)

<details><summary>Original English</summary>

• Thinking in Systems: A Primer by Donella H. Meadows: [https://www.penguinrandomhouse.com/books/801035/thinking-in-systems-by-donella-meadows/](https://www.penguinrandomhouse.com/books/801035/thinking-in-systems-by-donella-meadows/)

</details>

链接

<details><summary>Original English</summary>

Links

</details>

• 与 Hillel Wayne 在 The Pragmatic Engineer Podcast 上聊形式化方法（YouTube）：

<details><summary>Original English</summary>

• Formal methods with Hillel Wayne on The Pragmatic Engineer Podcast (YouTube):

</details>

<https://www.youtube.com/watch?v=KSkcgIYQy0U>

• Angie 2018 年的文章《人工世界中的测试现实》：[https://angiejones.tech/the-reality-of-testing-in-an-artificial-world/](https://angiejones.tech/the-reality-of-testing-in-an-artificial-world/)

<details><summary>Original English</summary>

• Angie’s 2018 article, The Reality of Testing in an Artificial World: [https://angiejones.tech/the-reality-of-testing-in-an-artificial-world/](https://angiejones.tech/the-reality-of-testing-in-an-artificial-world/)

</details>

• Angie 的文章《Skills 杀死了 MCP 吗？》：[https://angiejones.tech/did-skills-kill-mcp/](https://angiejones.tech/did-skills-kill-mcp/)

<details><summary>Original English</summary>

• Angie’s article, Did Skills Kill MCP?: [https://angiejones.tech/did-skills-kill-mcp/](https://angiejones.tech/did-skills-kill-mcp/)

</details>

• 《Skill 问题：为什么你的 AI agent 还是那么烂》（All Things Open 2026）：[https://2026.allthingsopen.org/sessions/skill-issue-why-your-ai-agent-still-sucks](https://2026.allthingsopen.org/sessions/skill-issue-why-your-ai-agent-still-sucks)

<details><summary>Original English</summary>

• Skill Issue: Why Your AI Agent Still Sucks (All Things Open 2026): [https://2026.allthingsopen.org/sessions/skill-issue-why-your-ai-agent-still-sucks](https://2026.allthingsopen.org/sessions/skill-issue-why-your-ai-agent-still-sucks)

</details>

• 《构建自主工程组织》（AI Engineer 演讲）：[https://ai.engineer/talks/building-an-autonomous-engineering-org](https://ai.engineer/talks/building-an-autonomous-engineering-org)

<details><summary>Original English</summary>

• Building an Autonomous Engineering Org (AI Engineer talk): [https://ai.engineer/talks/building-an-autonomous-engineering-org](https://ai.engineer/talks/building-an-autonomous-engineering-org)

</details>

• 《如今的系统设计师》：[https://mega.dev/system-designers-now](https://mega.dev/system-designers-now)

<details><summary>Original English</summary>

• System designers now: [https://mega.dev/system-designers-now](https://mega.dev/system-designers-now)

</details>

• Steve Yegge 的《欢迎来到 Gas Town》：[https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04](https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04)

<details><summary>Original English</summary>

• Steve Yegge’s Welcome to Gas Town: [https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04](https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04)

</details>

• Gergely 的深度文章《工程领导者的重大职业休整》：[https://newsletter.pragmaticengineer.com/p/the-great-engineering-leader-career-break](https://newsletter.pragmaticengineer.com/p/the-great-engineering-leader-career-break)

<details><summary>Original English</summary>

• Gergely’s deep dive, The great engineering leader career break: [https://newsletter.pragmaticengineer.com/p/the-great-engineering-leader-career-break](https://newsletter.pragmaticengineer.com/p/the-great-engineering-leader-career-break)

</details>

• Kent Beck 的《增强编程：超越氛围》：

<details><summary>Original English</summary>

• Kent Beck’s Augmented Coding: Beyond the Vibes:

</details>

[Software Design: Tidy First? 增强编程：超越氛围 我最近在一个颇具野心的项目上告一段落——使用增强编程构建一个 B+ Tree 库。成果是 BPlusTree3，一个用 Rust 和 Python 编写的、性能有竞争力且或许可用于生产的实现。我和一位朋友坐下来讲述了我的故事，并反思了它所揭示的 GenAI 时代编程的未来……](https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes?utm_source=substack&utm_campaign=post_embed&utm_medium=web&embedding_publication_id=458709)

<details><summary>Original English</summary>

[Software Design: Tidy First?  Augmented Coding: Beyond the Vibes  I recently came to a good stopping spot on an ambitious project to build a B+ Tree library using augmented coding. The result is BPlusTree3 - a performance-competitive, maybe-production-ready implementation in Rust & Python. I sat down with a friend to tell my story and reflect on what it reveals about the future of programming in the GenAI era…](https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes?utm_source=substack&utm_campaign=post_embed&utm_medium=web&embedding_publication_id=458709)

</details>

• Test Automation University: [https://testautomationu.applitools.com/](https://testautomationu.applitools.com/)

• Angie 的演讲《人工世界中的测试现实》：

<details><summary>Original English</summary>

• Angie’s talk, The Reality of Testing in an Artificial World:

</details>

<https://www.youtube.com/watch?v=ouLawtQ87Dw>

• Angie 关于 goose 从 Slack 修复 bug 的帖子：[https://www.linkedin.com/posts/angiejones_i-dont-think-most-people-get-just-how-much-activity-7382399518987689985-69Lw](https://www.linkedin.com/posts/angiejones_i-dont-think-most-people-get-just-how-much-activity-7382399518987689985-69Lw)

<details><summary>Original English</summary>

• Angie’s post about goose fixing a bug from Slack: [https://www.linkedin.com/posts/angiejones_i-dont-think-most-people-get-just-how-much-activity-7382399518987689985-69Lw](https://www.linkedin.com/posts/angiejones_i-dont-think-most-people-get-just-how-much-activity-7382399518987689985-69Lw)

</details>

• Angie 的演讲《构建系统，而非代码》：

<details><summary>Original English</summary>

• Angie’s talk, Build Systems, Not Code:

</details>

<https://www.youtube.com/watch?v=ZD9-4fW2HhM>

• Agentic AI Foundation: [https://aaif.io/](https://aaif.io/)

• Linux 基金会介绍 AAIF、MCP、goose 和 AGENTS.md 的公告：[https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-Agentic-ai-foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-Agentic-ai-foundation)

<details><summary>Original English</summary>

• The Linux Foundation announcement introducing AAIF, MCP, goose, and AGENTS.md: [https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-Agentic-ai-foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-Agentic-ai-foundation)

</details>

• 引入无状态协议核心的 MCP 规范发布：[https://blog.modelcontextprotocol.io/posts/2026-07-28/](https://blog.modelcontextprotocol.io/posts/2026-07-28/)

<details><summary>Original English</summary>

• The MCP specification release that introduced a stateless protocol core: [https://blog.modelcontextprotocol.io/posts/2026-07-28/](https://blog.modelcontextprotocol.io/posts/2026-07-28/)

</details>

• Jack Dorsey 关于 Block 2026 年 2 月裁员的信：[https://www.sec.gov/Archives/edgar/data/1512673/000119312526076557/d108590dex991.htm](https://www.sec.gov/Archives/edgar/data/1512673/000119312526076557/d108590dex991.htm)

<details><summary>Original English</summary>

• Jack Dorsey’s letter on Block’s February 2026 layoffs: [https://www.sec.gov/Archives/edgar/data/1512673/000119312526076557/d108590dex991.htm](https://www.sec.gov/Archives/edgar/data/1512673/000119312526076557/d108590dex991.htm)

</details>

• OWASP Top 10: [https://owasp.org/www-project-top-ten/](https://owasp.org/www-project-top-ten/)

• OWASP GenAI 安全项目：[https://genai.owasp.org/](https://genai.owasp.org/)

<details><summary>Original English</summary>

• OWASP GenAI Security Project: [https://genai.owasp.org/](https://genai.owasp.org/)

</details>

技术、工具与供应商

<details><summary>Original English</summary>

Technologies, tools, and vendors

</details>

• goose: [https://github.com/block/goose](https://github.com/block/goose)

• Model Context Protocol (MCP): [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)

• AGENTS.md: [https://agents.md/](https://agents.md/)

• Agent Skills: [https://agentskills.io/home](https://agentskills.io/home)

• Mastra: [https://mastra.ai/](https://mastra.ai/)

• Applitools: [https://applitools.com/](https://applitools.com/)

• TypeSafe AI 推出的 Jev（决策模型）：[https://typesafe.ai/blog/introducing-system-one-models-and-jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)

<details><summary>Original English</summary>

• Jev by TypeSafe AI (decision model): [https://typesafe.ai/blog/introducing-system-one-models-and-jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)

</details>

—

制作与营销：[Pen Name](https://penname.co/)。

<details><summary>Original English</summary>

Production and marketing by [Pen Name](https://penname.co/).

</details>