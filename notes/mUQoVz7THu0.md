---
author: AI Engineer
date: '2026-10-06'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=mUQoVz7THu0
speaker: AI Engineer
tags:
  - agent-quality
  - llm-evaluation
  - observability
  - system-design
  - data-challenges
title: 构建 Agent 质量平台为何困难：从 Evals 到系统架构的演进
summary: 演讲者指出构建 Agent 质量平台面临挑战，核心在于 LLM 的非确定性、多角色协作需求及海量 Trace 数据的处理。平台需从简单的电子表格演进为支持实时查询、闭环改进的系统，以应对生产环境中的复杂性与规模问题。
insight: ''
draft: true
series: ''
category: ai-application
area: tech-engineering
project: []
people: []
companies_orgs:
  - Braintrust
  - Salesforce
  - Databricks
products_models:
  - BTQL
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
感谢大家来参加这场关于“为什么构建 agent 质量平台很难”的分享。我叫 Hossein，负责 Braintrust 美西地区的解决方案工程团队。我曾在 Salesforce 和 Databricks 从事了 15 年的解决方案工作。我一辈子都是个技术爱好者，从五岁就开始组装电脑，对技术有着无止境的热情，这也让我来到了 Braintrust，身处 AI 的最前沿。

<details><summary>Original English</summary>

Thank you for joining this session on why building agent quality platforms is hard. My name is Hossein. I lead the solution engineering organization on the West for Braintrust. I spent 15 years in solutions between Salesforce and Databricks. I've been a lifelong technologist. I've built computers since I was five years old, so I have this like insatiable appetite for technology, which finds me kind of on the bleeding edge of AI here at Braintrust.

</details>

我知道你们当中有些人刚才听过上一场分享，当时我看到有人举手说了解 evals。有多少人知道 Braintrust 是什么以及我们公司是做什么的？请举个手。很好，我看到有一两个人举手。

<details><summary>Original English</summary>

For those of you, I know some of you were in the room earlier when Jested her session. I saw some hands about evals. How many of you know what Braintrust is and what we do as a company? Just show of hands. Perfect. I see one or two.

</details>

简单来说，Braintrust 这个平台专注于 agent 质量，核心理念是帮助团队在交付 AI 功能或 AI agent 时建立并保持信心。agent 质量有两大核心支柱。第一是 evals，我们之前提到过。Evals 是你在 agent 上线生产环境之前做的事情。在这个阶段，团队进行实验、测试行为，并在发布到生产环境之前建立起应有的信心。

<details><summary>Original English</summary>

So at a glance, Braintrust as a platform is focused around agent quality, and the core idea is helping teams build and maintain confidence with the AI features or the AI agents that they're shipping. And there are two key pillars of agent quality. The first is evals, which we talked about earlier. Evals is what you do before your agent reaches production. This is when teams experiment, they test the behavior, and they build the confidence that they want to have before they ship to production.

</details>

第二大支柱是可观测性。可观测性是指一旦你的 agent 进入生产环境并开始与真实用户交互、产生互动数据时，你通过持续监控，把在线下开发过程中建立的假设放到生产场景中去验证和强化。Evals 和可观测性针对的是同一个紧密相关的问题：一个发生在生产环境，另一个发生在开发阶段，两者的目的都是加深理解，从而提升 agent 质量。

<details><summary>Original English</summary>

The second pillar is observability. Observability is once your agent is in production and is interfacing with real life users, it's creating interactions, and the goal is to take that hypothesis that you built in your offline development process and then reinforce that in your production scenario through continuous monitoring. Evals and observability are closely related to the same problem. One happens in production, the other one happens in development, and both is the understanding to improve agent quality.

</details>

### 为什么 evals 很重要

这里我就不多花时间了，先翻篇。我们来聊聊今天聚在这里的原因，也就是为什么 evals 很重要。

<details><summary>Original English</summary>

Now I won't spend much more time here. We close that. Let's talk about why we're here, which is why are evals important.

</details>

evals 之所以重要，是因为 LLM 本质上是非确定性的，它们具有高度的波动性。而这种波动性恰恰是它们如此强大的原因：它们可以在许多不同领域进行推理，解决各种问题，并满足广泛的用户需求。

<details><summary>Original English</summary>

You know, evals matter because LLMs by nature are nondeterministic; they are highly variable. That variability is exactly what makes them so powerful. They can reason across many different domains. They can solve different kinds of problems, and they can handle a wide range of user needs.

</details>

但同样的灵活性也带来了风险。agent 把 LLM 当作大脑，而且基于 agent 的体验正开始成为用户与公司互动的主要方式。因此，团队需要有信心确保自己的 agent 能够可靠地运行，并产生预期的结果。如果没有 evals，公司将面临实实在在的风险：如果行为不一致，品牌会受损；如果 agent 说错话或做错事，会有合规风险；如果系统难以或无法可靠地调试和控制，还会有成本和维护风险。evals 的目标就是在上线前降低这种不确定性，让客户获得良好的体验，也让 agent 按照你预期的方式运行。

<details><summary>Original English</summary>

But that same flexibility also creates risk. Agents use LLM as their brain, and agentic experiences are starting to become the primary way in which users will interact with companies. So teams need confidence in their agents that they will behave reliably and produce the outcomes that they expect. And without evals, companies face real risks. Brand brands become a risk if there's inconsistent behaviors, compliance if the agent says or does the wrong thing, and there's a cost and maintenance risk if the systems are hard or unreliable to debug or control. The goal of evals is to reduce that uncertainty before launch, so that customers have a good experience and the agents behave the way that you expect them to.

</details>

你可能会想：“好吧，evals 不就是电子表格上的一个 UI 吗？”我觉得我应该问问在座的各位。请举个手，有多少人跑过 evals 并把结果记在电子表格里？有过吗？好，我看到有一两个人。

<details><summary>Original English</summary>

So you might be thinking, okay, well, evals is just a UI on a spreadsheet, right? And I guess I should ask the audience. Just show of hands, how many of you have run evals and logged the results into a spreadsheet? Has that happened? Okay, I see one or two.

</details>

顺便说一句，这没什么好丢脸的，其实这是一个很好的第一步。重要的是团队承认这是一个真实存在的问题，并且需要一种方式来理解 agent 在不同输入下的行为。

<details><summary>Original English</summary>

So there's no shame in that, by the way. It's actually a good first step. The important thing is that teams acknowledge that this is a real problem and they need a way to understand how agents behave based on different inputs.

</details>

从最简单的层面来看，一个 eval 系统有三个要素。第一，有一种方式可以用测试输入来执行 agent。第二，有一种方式来查看输出或评分，哪怕这些内容只是记在电子表格里。第三，一组能触发 agent 的测试输入或示例。输入示例是指启动 agent 运行所需的任何信息，它可以是提示词、请求，或者能促使 agent 采取行动的上下文。

<details><summary>Original English</summary>

At the simplest level, an eval system tests against or it has three different kind of criteria. It has a way to execute agents against test inputs. Second, a way to view the outputs or the scores, even if those are being logged in a spreadsheet, and third, a set of test inputs or examples that could invoke the agent. An input example is whatever information is needed to start the agent run. It could be a prompt, a request, or context that causes the agent to act.

</details>

基于电子表格的 evals 并没有错，它通常是一个有用的 eval 工作流的第一步。但当然，你能想到，冰山之下还有远比我们刚才谈到的更多东西。如果 evals 真的只是“运行 agent、查看输出、然后在电子表格里打分”，那我今天的演讲现在就可以结束了。

<details><summary>Original English</summary>

Now, spreadsheet-based evals are not wrong. However, they're often the first step for a useful version of eval workflow. But of course, as you can imagine, there's more to the iceberg than just what we just talked about. And if evals were only, you know, run the agent, view the output, and then score it in a spreadsheet, this talk would be over right now.

</details>

但幕后或冰山之下还发生着很多事情。许多支撑团队最终需要构建更好的数据集、评分系统、评审流程、调试工具，以及将预发布测试与生产行为连接起来的方法。今天我们会聊到其中一部分，没聊到的部分欢迎大家会后过来找我交流。

<details><summary>Original English</summary>

But there's a lot more that happens behind the scenes or underneath the iceberg. There are many supporting teams that eventually need to build better data sets, scoring systems, review processes, debugging tools, and the way to connect pre-production testing with production behavior. We'll touch on some of these today, and anything I don't get to, you feel free to come up afterwards and we could chat about.

</details>

事情就是从这里开始变得复杂的。底层技术本身就很复杂，LLM 并不是简单的确定性系统。

<details><summary>Original English</summary>

And this is where things start to get complicated. The underlying technology is complex. LLMs are not simply deterministic.

</details>

agent 质量是一个多角色的问题。它不仅仅是软件工程师和 AI 工程师的事。过去写 PRD 的 PM 现在也在跑 evals，还有对你所构建产品拥有领域专业知识的 SME。

<details><summary>Original English</summary>

Agent quality is a multi-persona problem. It's not just software engineers and AI engineers. There are PMs who used to build PRDs that are now running evals. There are SMEs who have the domain expertise of the product that you're building.

</details>

而且 evals 本身只是开发和运营工作流中的一部分。那种写一次单元测试和回归测试、发布到生产环境就不用管了的日子已经一去不复返了。evals 是一种让你围绕同一个目标持续爬坡优化的方式，这个目标就是 agent 质量。

<details><summary>Original English</summary>

And evals themselves are just one part of the development and operating workflow. And gone are the days where you build once with unit tests and regression tests, you ship to production, and you don't think about it. Evals are a way for you to continue hill climbing against one target, which is agent quality.

</details>

### eval 平台的演进阶段

那我们来聊聊我们所看到的 eval 平台的不同阶段。在此之前，先说说许多团队的北极星目标：他们希望构建一个改进闭环。也就是说，我有一个在生产环境中运行的功能或应用，我可以根据自己定义的维度去观察出现的失败模式。

<details><summary>Original English</summary>

So let's talk about the different stages of the the eval platforms that we see. And before we do that, this is the north star for many teams. They want to build the improvement loop, which is: I have a feature or application that's in production. I can observe the failure modes that happen based on dimensions that I define.

</details>

我希望能够抓取这些失败模式并创建测试用例，这样我就可以在线下迭代，在不引入新回归的前提下提升 agent 质量。然后随着时间推移持续迭代，因为就像经典机器学习一样，漂移是真实存在的：用户与 agent 互动的方式会随时间变化，你构建 agent 的方式也会随时间变化。

<details><summary>Original English</summary>

I want to be able to grab those failure modes and create test cases so that I can iterate offline, so I can improve my agent quality without introducing new regressions, and then you continue iterating over time because just like in classical ML, drift becomes a real thing. The way users interact with your agents will change over time. The way you build your agents will change over time.

</details>

那么第一阶段是什么样的呢？刚才有人针对电子表格举了手，这没什么好羞愧的，很多人都是从这里开始的。

<details><summary>Original English</summary>

So what does phase one look like? There were some hands that were raised around spreadsheets, and it is not. There's nothing to be shameful about. This is where many people start.

</details>

基本搭建非常简单：就是一个 for 循环，配上一组输入示例和一种执行 agent 的方式。有了它，你就可以反复运行相同的示例，并在调整后观察 agent 的输出随时间如何变化。

<details><summary>Original English</summary>

And the basic setup is pretty simple. It's a for loop with a set of input examples and a way to execute the agent. And with that, you can run the same examples that you tweak and see how the agent responds with the outputs over time.

</details>

最大的优势是易上手和省时间，你几乎可以零门槛启动。但回报递减得非常快。在这个阶段，你基本只是在做记录，还谈不上真正的实验，更别提做任何长期分析了。

<details><summary>Original English</summary>

The biggest advantage is accessibility and time. You can start this with basically zero barrier to entry. But the the returns diminish pretty quickly. At this stage, you're pretty much only documenting. You can't really do true experimentation, and let alone do any kind type of analysis over time.

</details>

常见的局限性包括：分析很困难，全靠手动；人工评分很有价值但难以执行；协作非常薄弱；领域专家通常被排除在这类结果之外。所以再次强调，电子表格是个不错的起点，但很难演进。

<details><summary>Original English</summary>

Common limitations are analytics are hard; they're manual. Human scoring is valuable but difficult to do. Collaboration is very weak, and domain experts are usually boxed out of these type of results. So again, spreadsheets are a great starting place, but difficult to evolve.

</details>

接着，通常会有一位产品工程师看到这个问题，心想：“我可以做一个漂亮的、定制的 UI 来解决这个问题。”乍一看这确实不错，它能帮你把原本无法参与的不同角色拉进来，让 PM 现在也能进入 evals 的闭环。但你大概也想到了，原有的局限性依然存在：虽然文档和评审流程在视觉上更好看了，协作依然困难；虽然迭代周期变快了，用户仍然不容易持久化这些数据并做长期分析。它本质上仍然只是一个报表工具。

<details><summary>Original English</summary>

Then someone, usually a product engineer, you know, they see this problem and they think, okay, I can build a nice UI, a bespoke UI to help serve to solve this problem. And while it might be nice at a glance, it helps you bring in the different personas that you would otherwise not have access to. This allows PMs to now kind of get into the loop of doing evals. But the limitation that you might have thought about it continues. That the documentation, the review process, though it might visually look nicer, still collaboration becomes difficult, and though iteration cycles become quicker, it is still not easy for users to persist that data and do long horizon analytics on. Still, just a reporting tool.

</details>

于是下一个演进阶段就变成：“我希望我的非技术用户能有一个界面，不只是用来记录结果，还能真正做实验。”我想能调整系统提示词，我想能更换底层模型，我想能迭代一些参数值。所以，能够做这种并排对比，成了我们看到的 eval 周期的下一个演进阶段。

<details><summary>Original English</summary>

Then the next evolution becomes, hey, I want my non-technical users to have an interface where not that they just log the results, but they should be able to experiment. I want to be able to tweak a system prompt. I want to change the underlying model. I want to iterate on some parameter values. So being able to do this type of side-by-side comparison becomes the next evolution of the eval cycle that we see.

</details>

但这里依然有一个主要缺口，那就是你用来做这些对比的测试用例，仍然是在线下 evals 中整理出来的精选集合。那生产环境里会发生什么呢？我在这里完成了迭代，大概知道生产环境里会预期发生什么，但一旦发布到生产环境，我就像在盲飞一样。我完全不知道我的 agent 在采取什么步骤，也不知道在线上环境中这些失败到底是什么时候发生的。

<details><summary>Original English</summary>

But there's still one primary gap, and that is that the test cases in which you use to do these kind of comparisons are still a curated set that arise in your offline evals. But what happens in production? I've done my iterations here. I have a good idea of what I can expect to happen in prod, but once I ship it to production, I'm operating in the blind. So I have no idea what steps my agent is taking and when those failures are actually happening in my live environment.

</details>

再回到飞轮来看，当我们思考什么样的系统最能支撑这个飞轮时，你应该能从顶部开始：观察失败模式，记录每一次输入输出以及 agent 执行的每一步 trace；进行分析，理解哪里出了问题；因为你知道结果，所以可以定义失败和成功的维度；然后抓取这些失败模式——也就是用户体验不好的各种场景——并在你的线下流程中将其创建为 evals，对它们进行迭代，在不引发新回归的前提下做出改进，最后发布到生产环境并持续爬坡优化。

<details><summary>Original English</summary>

And when we think kind of going back to the flywheel, when we think about what are the best systems that enable this, well, you should be able to starting at the top, observe the failure modes, log every input output, every step of your trace execution that your agent takes, analyze, understand what went wrong. You create the dimensions of failure and success because you know the outcomes. Then grabbing those failure modes, those different scenarios where your users had poor interactions, and creating evals in them in your offline process, iterating on them so you can create the improvements without developing new regressions, and then shipping to production and hill climbing against this.

</details>

说到最终的结果，你会看到团队确实把飞轮建起来了，在自己的平台里跑通了整个开发周期。但随之而来的问题是，你必须维护它，你得为自己构建的这个产品负责。在规模较小、或者是 POC 和演示环境下，这确实很容易做到。

<details><summary>Original English</summary>

And when you think about the final outcome of this, well, you get teams that are building the flywheel. You get that entire development cycle inside of your platform, but then the problem becomes you have to you have to maintain it. You own this this product that you've built, and especially this is easy to do when it comes to smaller scale or POC and demo environments.

</details>

### 为什么这是个系统问题

但 agent 的 trace 非常棘手，它们是半结构化的 JSON。在有些案例里，我们看到团队在单次交互中记录的数据量相当于一部电影那么大，高达数百兆字节。因此，查询这类数据会非常困难，你通常使用的云数据仓库在这种数据量和负载下基本会崩溃。

<details><summary>Original English</summary>

But agent traces are nasty. They are semi-structured JSON. In some cases, we see teams that are logging a movie's worth of data in each interaction, hundreds of megabytes. So being able to query that type of data can be difficult, and your typical cloud data warehouses kind of collapse under this type of volume and load.

</details>

这也是我们自己遇到的问题。我不会花太多时间讲 Braintrust，但当生产 trace 源源不断地进来时，你希望数据一落地就能实时查询，因为如果用户的体验很差，你想实时知道发生了什么、为什么会这样、以及怎样尽快补救。同时，你还需要支持长时间运行的查询。比如你想微调 agent 体验，或者让人工通过标注评判器的输出来做对齐，这是两种完全不同的工作负载。所以我们构建了一个叫 BTQL 的抽象层，这又增加了一层复杂度，因为你需要给人们提供一个能查询这些数据的接口。

<details><summary>Original English</summary>

And this is the same problem that we ran into. I won't spend much time talking about Braintrust, but when you have production traces coming in, you want to be able to query that data in real time as it lands in there, because if your users are having poor experiences, you want to be able to know in real time what is happening, why are they having these poor experiences, and how can I remedy that as soon as possible. You also want to be able to do long-running queries. If you think about being able to fine-tune your your agent experience, or even have humans who are doing alignment by annotating your your judge's outcomes, two different workloads. So we built an abstraction layer called BTQL, which is another form of complexity because you want an interface for people to be able to query that data.

</details>

所以这不一定只是一个 UI 或 UX 的问题，构建 eval 平台真正成了一个系统问题。自几年前 ChatGPT 爆发以来，出现了一组全新的挑战：我需要做实时写入；我的数据载荷非常庞大，有时达到几十甚至几百兆字节，而传统的心跳式可观测性数据只有几千字节；数据的结构和形态也完全不同。

<details><summary>Original English</summary>

So it's not necessarily that it's just a UI or UX problem, but building an eval platform truly becomes a systems problem. And there are a novel set of issues when the ChatGPT boom happened a few years ago, where I need to do real-time ingest. I have huge payloads that are tens of megabytes, hundreds of megabytes in size sometimes, compared to traditional heartbeat observability, which are just kilobytes in size. The structure and the shape of the data is different.

</details>

深度嵌套、半结构化、全文内容非常难以查询，而且读取模式也不同：你既希望能做大规模聚合，又希望能获取某个时间点的数据快照。构建正确的系统不仅要赋能 AI 工程师，还要赋能 PM 和 SME。

<details><summary>Original English</summary>

Having deeply nested, semi-structured, full text is difficult to query, and the read patterns are different as well. You want to be able to aggregate in large volumes, but also be able to do snapshots of of of in time data. And building the right system should allow you to not only empower the AI engineer but also the PMs, as well as the SMEs.

</details>

更近一些时候，我们看到 agent 已经成了这些 eval 平台的一等公民。你希望能以无头模式使用自然语言，直接对你常用的编程 agent 说：“帮我找出过去 24 小时里用户体验不好的所有 trace，帮我跑一下 evals。”而且因为这些编程 agent 能访问你的全部底层基础设施和代码库，它们本身就成了运行 evals 并记录结果的执行机制。

<details><summary>Original English</summary>

And more recently, we've seen that agents have become a first-class citizen of these eval platforms, where you want to be able to use natural language in a headless experience, where you can tell your coding agent of choice. Find me all traces in the last 24 hours where the user had a poor experience. Run the evals for me, and because these coding agents have access to all of your underlying infrastructure and your code base, they become the mechanism to run the evals and log those results.

</details>

于是问题就变成了：那又怎样？为什么这很重要？因为到目前为止我向大家展示的一切，都需要人——工程师、PM——深度参与其中，有时候这会非常费力。

<details><summary>Original English</summary>

And then it becomes a question of like, so so what? Why is this a why is this important? Well, the goal is everything that I've shown you so far. It requires the humans, the the engineer, the PM, to be deeply involved in this process, and it can be laborious at times.

</details>

在 Braintrust，我们的思路是帮助你规模化地运作。与其让你自己去费心思索 AI agent 的成功与失败维度，Braintrust 可以自动浮现这些洞察，因为我们把你的 tracing 数据记录在了平台上，我们可以对它们运行推理，告诉你那些“未知的未知”：例如我的 agent 在哪些场景下会静默失败，或者用户在哪些场景下因为得不到满意的结果而不得不反复向 agent 发出同样的请求。

<details><summary>Original English</summary>

At Braintrust, the way we think about this is we want to help you operate at scale. Rather than you having to think about these dimensions and of success and failure for your AI agent, Braintrust can surface these insights automatically because we log your tracing data into our platform. We can run inference on them, and we can tell you the unknown unknowns. Hey, what are what are scenarios and when my agent is failing silently, or when are scenarios that my users are experiencing frustration by prompting my agent for the same request over and over again?

</details>

还有很多我们没来得及聊到的东西，比如支撑它的底层数据库、为管理控制和权限而必须内置的 RBAC，还有数据脱敏。每一项功能都证明了，这不仅仅是一个 UI 加一个电子表格，而是一个支撑这一切的系统问题。

<details><summary>Original English</summary>

And it's a lot of things that we didn't talk about, things like the underlying database that powers it, or having to build RBAC into the system to manage controls and permissions, or data masking. You know, each one of these features proves that this is not just a UI and a spreadsheet, but rather it is a a systems problem that powers it.

</details>

再回到改进闭环的演进上，我前面提到过，过去是由人来执行改进闭环，而现在我们看到编程 agent 可以迭代地进行修改，并建议你应该对应用做哪些改进；最终人类的职责是评审结果。如果我的编程 agent 跑出了不同版本的 evals 迭代，我可以查看结果，决定哪个版本最适合发布到生产环境。

<details><summary>Original English</summary>

And as we think about the evolution of of the improvement loop, I said this earlier, where humans were doing the improvement loop, and now we see coding agents where they could iteratively make changes and suggest what kind of improvements you should be making to your application, and ultimately the humans' responsibility is to review the outcome. If I have different iterations of these evals that are run by my coding agent, I can look at the outcome and make the decision of which version of it is the best for what I want to ship to production.

</details>

我的演讲到此结束。感谢大家前来了解为什么构建 eval 系统这么难。谢谢。

<details><summary>Original English</summary>

So with that, that is the end of my talk. I appreciate you all coming out and learning about why it's hard to build eval systems. Thank you.

</details>