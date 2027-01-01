---
author: AI Engineer
date: '2026-10-12'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=8g0g1ncwzG0
speaker: AI Engineer
tags:
  - ai-workflow
  - compliance
  - llm-optimization
  - enterprise-architecture
title: Karthik 探讨在受监管金融领域构建可靠智能工作流的边界
summary: Perpetual CTO Karthik 提出在金融与财富管理领域构建 AI 工作流时，需划定确定性与智能的边界。确定性掌管控制流与副作用，智能仅用于解释与判断，以此在满足合规要求的同时最小化对大型语言模型的依赖。
insight: ''
draft: true
series: ''
category: ai-application
area: tech-engineering
project: []
people:
  - Karthik
companies_orgs:
  - Perpetual
products_models: []
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
大家好，我是 Karthik，Perpetual 的 CTO。在这次演讲中，我将讨论如何为金融、财富管理和保险领域构建既可靠又智能的工作流。在受监管的领域中，工作流必须足够可靠，以满足监管标准，同时又足够智能，以应对现实世界的复杂情况。在金融和财富管理等领域，这既是一个技术问题，也是一个合规问题。可靠性和智能并不是对立的。由你决定在两者之间划定怎样的边界，而这正是本次演讲的重点：决定这条边界在哪里。对我们来说，这不仅仅是一个思想实验，而是一个会带来严重后果的问题。

<details><summary>Original English</summary>

Hello, I'm Karthik, CTO at Perpetual. In this presentation, I'll talk about building workflows that are both reliable and intelligent for finance, wealth, and insurance. In regulated domains, workflows must be reliable enough to meet regulatory standards while still being intelligent enough to handle the real world. In fields such as finance and wealth management, this presents both a technical and a compliance issue. Reliability and intelligence are not opposites. It is up to you where you draw the boundary between them, and that is the point of this talk: deciding where that boundary lies. For us, it's not merely a thought experiment, but a question that surfaces serious consequences.

</details>

Perpetual 是一家财富管理整合收购公司。我们收购并运营传统的财富管理公司，并借助 AI 最大化它们的处理能力和营收。财富管理是一个受监管的行业，而这正是我们在生产环境中构建 AI 的领域。本次演讲中的所有内容，都基于在这些约束条件下进行构建的实践。

<details><summary>Original English</summary>

Perpetual is a wealth management rollup. We acquire, running traditional wealth management firms, and we maximize their throughput and revenue with the help of AI. Wealth management is a regulated industry, and that is where we build with AI in production. Everything in this talk is grounded in building for those constraints.

</details>

金融和财富管理领域的工作流存在四个事实，每一个事实都将架构推向同一个方向。第一，它们很复杂，随着流程的推进，需要运行时的策略。你无法事先为每一条路径编写脚本。第二，数据很敏感，因此你需要一条路径，将这些工作流完全迁移到私有化部署的模型上。第三，在高度受监管的行业中，违规不是一个 bug 报告，它会产生严重的后果。因此，第四，执行必须高度可靠且具有确定性。只在真正需要运行时判断的地方注入智能，在其他所有地方尽量减少对 LLM 的依赖。

<details><summary>Original English</summary>

Workflows in finance and wealth management come with four facts, and each of them pushes the architecture in the same direction. First, they're complex, and they need runtime strategies as the process unfolds. You can't script every path in advance. Second, the data is sensitive, so you need a path to move these workflows entirely onto privately hosted models. Third, in a highly regulated industry, a policy violation isn't a bug report. It has severe consequences. So, fourth, execution has to be highly reliable and deterministic. Inject intelligence only where runtime judgment is genuinely required, and minimize reliance on LLMs everywhere else.

</details>

AI 正在受监管的行业中普及，但对于如何构建一种架构，既能提供高可靠性，又能最少地使用 LLM 智能，目前仍没有共识。与此同时，开发者从大实验室听到的大多是如何消耗更多 token。但在受监管的行业中，最大化 token 消耗是错误的目标。这些任务接近封闭域。你可以事先把它们规划好，构建成一个庞大的状态机，而这台机器只需要一点点智能就能在其中导航。大多数步骤只是沿着下一条边推进，只有在少数几个判断点，模型才会选择一个分支。因此，明智的构建方式是最小化并有目的地使用智能。

<details><summary>Original English</summary>

AI is spreading through regulated industries, but there's still no consensus on an architecture that gives you high reliability with the least use of LLM intelligence. Meanwhile, most of what developers hear from the big labs is how to burn more tokens. But in a regulated industry, token maxing is the wrong goal. These tasks are close to main. You can lay them out in advance and build them into a massive state machine, and that machine needs only a sprinkle of intelligence to navigate it. Most steps just follow the next edge. Only at a few judgment points does the model pick a branch. So the intelligent way to build is to use intelligence minimally and on purpose.

</details>

### 以 W-9 表格为例

让我们用一个真实的财富管理工作流来具体说明。一位财富顾问转向助手，说了一句话：帮 Harper 先生填写 IRS 的 W-9 表格。这是一个简单的指令。看看当人类真正去执行它时，会触发什么。这项任务的复杂程度超出了表面所见。

<details><summary>Original English</summary>

Let's make this concrete with a real wealth management workflow. A wealth advisor turns to their assistant and says one sentence: fill out the IRS W-9 for Mr. Harper to a person. That's a simple instruction. Watch what it actually triggers when a human being executes it. The task has complexities that go beyond what meets the eye.

</details>

首先，助手从公司的记录中或 IRS 网站上找到 W-9 表格。然后，他们在记录系统中查找 Harper 先生，结果发现了三个 Harper 家庭。于是他们打电话给顾问：您指的是哪位 Harper？只有在这层歧义解决之后，他们才会继续处理表格。一次查找、一个歧义、一次人工介入，全都发生在这一句话任务的第一分钟里。

<details><summary>Original English</summary>

First, the assistant finds Form W-9 from the firm's records or from the IRS website. Then they look for Mr. Harper in the system of record and find three Harper households. So they call the advisor: which Harper do you mean? Only once that ambiguity is resolved do they move on to the form. A lookup, an ambiguity, and a human in the loop, all in the first minute of a one-line task.

</details>

填表听起来像是数据录入。其实不是。每一张表格都是一个小程序。

<details><summary>Original English</summary>

Filling a form sounds like data entry. It isn't. Every form is a small program.

</details>

W-9 表格首先要决定谁是纳税人：如果是被忽略实体，则是个人还是所有者。外国人到这里就停下了，因为他们需要的是 W-8 表格。然后是如何纳税：第 3A 行恰好选一个框，而 LLC 还要加上它的字母代码。这决定了哪个名字写在第 1 行，哪个写在第 2 行。接着是谁的号码：SSN 还是 EIN？绝不能两者都填。号码必须来自经过验证的文件，绝不能凭记忆。豁免代码只适用于部分实体，绝不适用于 S 型公司。最后，谁来签字？在伪证罪的处罚约束下，每一个回答都会改变下一个问题，而相关人员只会看到三种类型的关卡：一个问题、一份需要收集的文件，或者一个签名。

<details><summary>Original English</summary>

A W-9 first decides who the taxpayer is: the person or the owner if it's a disregarded entity. A foreign person stops right here because they need a W-8 instead. Then how they're taxed. Exactly one box on line 3A, and an LLC adds its letter. That decides which name goes on line one and which on line two. Then whose number: an SSN or an EIN? Never both. Taken from a verified document, never from memory. Exemption codes apply only to some entities and never to an S corporation. And finally, who signs? Under penalties of perjury, each answer changes the next question, and the people involved only ever see three kinds of gates: a question, a document to collect, or a signature.

</details>

现在他们开始填表，却发现记录系统中缺少所需的三个值。他们再次检查存档文件和记录系统，仍然缺失。于是他们给客户发邮件，明确索要这三个值。现在这项任务依赖于公司外部的人，以及他们的时间安排。工作流开始等待。

<details><summary>Original English</summary>

Now they start filling the form and realize the system of record is missing three of the values it needs. They check the documents on file and the system of record again, still missing. So they start an email thread with the client, asking for exactly those three values. The task now depends on someone outside the firm on their timeline. And now the workflow waits.

</details>

请求发给了客户，而这三个值仍然缺失。如果客户在两天内没有回复，助手就会跟进，并在每日站会上向顾问汇报。如果客户只回复了三个值中的两个，助手会再次跟进缺少的那个。当三个值全部收到后，他们完成表格，并将新信息写回记录系统，包括他们如何获取这些值的记录。在这个行业里，你如何得知一个值，和这个值本身同样重要。

<details><summary>Original English</summary>

The request is with the client, and all three values are still missing. If the client doesn't reply within two days, the assistant follows up and brings it to the advisor at the daily standup. If the client replies with only two of the three values, they follow up again for the missing one. When all three arrive, they complete the form and write the new information back to the system of record, including the trail of how they obtained those values. In this industry, how you know a value matters as much as the value itself.

</details>

表格填好后，就会发出去进行电子签名。如果客户在一两天内没有签署，助手会再次提醒他们。签署完成后，助手为客户归档，发送确认函，并在第二天的站会上向顾问更新进展。顾问的一句话，变成了一个持续数天、跨越多个系统、等待两个人，并且多次循环回退的流程。

<details><summary>Original English</summary>

Once the form is filled, it goes out for e-signature. If the client doesn't sign within a day or two, the assistant nudges them again. Once it's signed, they file it for the client, send the acknowledgement, and update the advisor at the next day standup. One sentence from the advisor became a process that runs for days, crosses several systems, waits on two people, and loops back on itself more than once.

</details>

看看那一句话里包含了什么：需要解决的歧义、需要收集的数据、审批、以天为单位的等待、跟进循环，以及最后的证据链。工作流自动化工具确实存在，但它们很少能处理这种现实世界的复杂性和歧义。固定的流程图在第一个“哪位 Harper”的问题上就会卡住，而且也缺乏带有集成的原生记录系统；而一个临场发挥的 agent，恰恰是合规团队无法签字批准的。一个在歧义面前崩溃，另一个无法通过合规审批。两者都处理不了那一句话里的内容。

<details><summary>Original English</summary>

Look at what's inside that one sentence: ambiguity to resolve, data to gather, approvals, waits measured in days, follow-up loops, and an evidence trail at the end. Workflow automation tools exist, but they rarely handle this real-world complexity and ambiguity. A fixed flowchart breaks at the first which Harper, and the lack of a native system of record with an integration, and an agent that improvises its way through is exactly what a compliance team can't sign off on. One breaks on ambiguity; the other can't be signed off. Neither handles what's inside that sentence.

</details>

### 确定性与智能的边界

那我们该怎么办？时髦的说法是给更多自主权和更好的模型：把整个任务交给 agent，等下一代模型把它变得可靠。而本能的反应，尤其是在受监管的公司内部，正好相反：减少自主权，增加规则，把它锁死，把每一条路径都硬编码。这两种方式都选错了维度。在受监管的垂直行业中，可靠性来自你在两者之间划定边界的位置：在必须具有确定性的部分和真正需要判断的部分之间。

<details><summary>Original English</summary>

So what do we do about it? The fashionable framing is more agency and better models. Given agent the whole task and wait for the next model to make it reliable. The reflexive answer, especially inside regulated firms, is the opposite: less agency, more rules, lock it down, and hardcode every path. Both are the wrong axis. In regulated verticals, reliability comes from where you place the boundary between the two: between the parts that must be deterministic and the parts that genuinely need judgment.

</details>

原则如下：确定性掌管控制流、证据和副作用。也就是说，下一步运行什么、我们知道什么以及我们是如何知道的，还有任何会改变世界的事情，比如写入记录、发送邮件或提交表格。智能负责解释和判断：阅读有歧义的指令、决定是哪位 Harper、理解客户的回复。模型回答一个有类型定义的问题，确定性系统决定如何处理这个答案，而且这种交互是递归的。一次判断可能会打开一个新的、更小的计划，而这个计划同样会被编译、设关并保持确定性。待会儿在跟进流程中你就会看到这一点。两者之间的边界就是设计本身。

<details><summary>Original English</summary>

Here's the principle: determinism governs control flow, evidence, and side effects. What runs next, what we know, and how we know it, and anything that changes the world, like a record written, an email sent, or a form filed. Intelligence provides interpretation and judgment: reading an ambiguous instruction, deciding which Harper, understanding a client's reply. The model answers a typed question, and the deterministic system decides what to do with the answer, and the interplay is recursive. A judgment can open a new, smaller plan that's compiled, gated, and deterministic again. You'll see that in a moment with follow-ups. The boundary between the two is the design.

</details>

下面是在我们构建的工作流引擎中，这一切是如何运作的。请求会发送给 planner。那是一次模型调用，它唯一的工作就是翻译。它会输出一个带有类型定义的语义图，包含意图、实体、事实、产出物、事件和约束，每一个都锚定在请求的原话中，并标出它发现的任何歧义。每个节点都指向它所来源的原话。

<details><summary>Original English</summary>

Here's how that works in the workflow engine we've built. The request goes to a planner. That is a model call, and its only job is translation. It emits a typed semantic graph of intents, entities, facts, artifacts, events, and constraints, each grounded in the words of the request with any ambiguities it found. Every node points back to the words it came from.

</details>

这个图会交给一个从不调用模型的编译器。在十一个确定性阶段中，它将图转化为一个执行 DAG，否则就会安全失败。结果只有三种判定：有效、需要澄清或拒绝。“哪位 Harper”会作为一个问题返回，而不是一个猜测。计划会被编译、不可变，并通过其哈希值锁定。模型负责翻译，计划负责编译。

<details><summary>Original English</summary>

That graph goes to a compiler that never calls a model. In eleven deterministic stages, it turns the graph into an execution DAG, or it fails closed. There are only three verdicts: valid, needs clarification, or refused. Which Harper comes back as a question, not a guess. The plan is compiled, immutable, and pinned by its hash. The model translates. The plan is compiled.

</details>

编译器会根据一套语法来检查计划，也就是公司被允许做的事情的词汇表：跨越表格、文档、邮件、电子签名、日历和人工步骤的 42 个有类型定义的动作契约。planner 请求的每一个动作都必须匹配一个契约。在这里，填表会找到其表格对应的契约并锁定。如果 planner 请求了一个不在语法中的动作，或者连线方式有误，编译器就会拒绝。大约有 40 种安全失败的情况：从图中存在环，到不支持的动作。而且同一个契约摘要被固定在引擎、后端和 UI 中，因此三方对一个动作的含义达成一致。这就是封闭域带来的好处：模型只能请求公司已经知道如何安全执行的事情。

<details><summary>Original English</summary>

The compiler checks the plan against a grammar, the vocabulary of what the firm is allowed to do: 42 typed action contracts across forms, documents, email, e-signature, calendar, and human steps. Each action the planner asks for has to match a contract. Here, form fill finds its form's contract and locks in. If the planner asks for an action that isn't in the grammar or wires one up wrong, the compiler refuses. There are about 40 ways to fail closed: from a cycle in the graph to an unsupported action, and the same contract digest is pinned in the engine, the back end, and the UI, so all three agree on what an action means. That is what a closed domain buys you. The model can only ask for things the firm already knows how to do safely.

</details>

这是一个用于催收 W-9 表格的已编译计划：把表格发给客户、等待发回、检查并归档。在任何步骤运行之前，需要有人批准这个计划本身：找到表格、准备好供客户填写、渲染 PDF 并起草邮件。起草是一次模型调用，所以它是紫色的。发送是一个动作关卡。在有人批准那封确切的邮件之前，没有任何东西会发出公司。然后计划等待回复，并由一个 judge 介入阅读。返回的表格会被验证。如果匹配，它会在另一个关卡之后归档；如果不匹配，计划就会跟进。

<details><summary>Original English</summary>

Here is a compiled plan for a W-9 chase: send the client the form, wait for it to come back, check it, and file it. Before anything runs, a person approves the plan itself: find the form, prepare it for the client to fill, render the PDF, and draft the email. Drafting is a model call, so it is violet. Sending is an action gate. Nothing leaves the firm until a person approves that exact email. Then the plan waits for a reply, and a judge steps in to read it. The returned form is verified. If it matches, it's archived behind another gate. If it doesn't, the plan follows up.

</details>

现在看那些虚线步骤：渲染 PDF、添加附件、判断回复。planner 从未要求做这些。是语法加上了它们，因为契约要求这样做。在那个故事里，等待、审批和跟进占了大部分工作。而在这里，它们是计划中的节点，而不是 prompt。

<details><summary>Original English</summary>

Now look at the dashed steps: rendering the PDF, attaching it, judging the reply. The planner never asked for them. The grammar added them because the contracts require them. In the story, waiting, approvals, and follow-ups were most of the work. Here, they are nodes in the plan, not prompts.

</details>

等待回复的默认时间是 72 小时，显式截止时间可以是 1 分钟到 30 天之间的任意值。超时后，由规则决定接下来发生什么，而不是模型。一次审批覆盖整个计划，而每一个外部动作，比如发送邮件或签名请求，都有自己的关卡。审批与确切载荷的哈希值绑定，并在发送前再次检查。

<details><summary>Original English</summary>

A reply wait defaults to 72 hours, and an explicit deadline can be anything from a minute to 30 days. When it passes, a rule decides what happens, not a model. One approval covers the plan, and every external action, like sending an email or a signature request, has its own gate. The approval is tied to a hash of the exact payload, and it's checked again right before sending.

</details>

当客户只回复了我们要求的一部分内容时，回复 judge 会将其标记为“部分完成”。这个判断是临时性的。该步骤会保持阻塞，直到有人确认它。一旦有人确认，该步骤解除阻塞。然后跟进会作为一个新的子计划运行。已批准的父计划永远不会被修改，而且最多有五轮。

<details><summary>Original English</summary>

When a client replies with only part of what we asked, the reply judge marks it partial. That judgment is provisional. The step stays blocked until a person confirms it. A person confirms it, and the step unblocks. Then the follow-up runs as a new child plan. The approved parent is never changed, and there are at most five rounds.

</details>

一旦计划获得批准，状态机就会运行它。它挑选每一个步骤并记录每一个结果。当某个步骤需要判断时，它会进行一次固定 schema 的模型调用：起草邮件、判断回复、发现缺失值、提取字段、验证文档。答案以有类型定义的形式返回，状态机决定如何处理它。副作用有自己的生命周期：准备、派发中、成功；或者当外部世界没有清晰回应时，进入结果未知和人工审核状态。这里没有自动重试。

<details><summary>Original English</summary>

Once a plan is approved, a state machine runs it. It picks every step and records every result. When a step needs judgment, it makes one fixed schema model call: compose an email, judge a reply, spot missing values, extract fields, verify a document. The answer comes back typed, and the state machine decides what to do with it. Side effects get a life cycle of their own: prepare, dispatching, succeeded, or when the world doesn't answer cleanly, outcome unknown, and manual review. There are no automatic retries.

</details>

一条聊天消息可以批准一个步骤或回答一个问题。它不能修改一个已经批准的计划。模型负责掌舵，绝不负责驾驶。

<details><summary>Original English</summary>

A chat message can approve a step or answer a question. It can't change an already approved plan. The model steers; it never drives.

</details>

### 走向本地推理与总结

现在看看留给模型去做的事情还有什么。在 planner 之外，这些判断都很小而且有类型定义：这份回复完整吗？这份文档匹配吗？哪个字段对应哪个？它们不需要 frontier 级别的智能。一个快速的小模型，即 flash 档位，就能处理它们。在这个包含 20 次决策的示例运行中，19 次交给了 flash 档位，1 次交给了 frontier 模型。这就是为什么我们在设计上让工作流中约 95% 的模型决策永远不需要 frontier 模型，而且 flash 档位可以运行在你自己控制的硬件上。只有真正困难的情况才会交给 frontier 模型。

<details><summary>Original English</summary>

Now look at what is left for the model to do. Outside the planner, the judgments are small and typed: is this reply complete? Does this document match? Which field is which? They don't need frontier intelligence. A fast, small model, the flash tier, can handle them. In this illustrative run of 20 decisions, 19 go to the flash tier, and one goes to the frontier. That is why we designed for about 95% of model decisions in a workflow never needing a frontier model, and the flash tier can run on hardware you control. Only the genuinely hard cases go to a frontier model.

</details>

而且这 5% 并不是一项永久的税收，因为每一次判断都有类型定义并被记录下来，临时性的判断也会由人工确认或拒绝。每一次 frontier 决策从结构上都会产生评估级别的真实训练数据。这些数据可以用来对 flash 档位进行后训练。日志记录和评估今天就已经存在了。下一步是训练闭环，这样随着版本迭代，frontier 模型的占比就会不断缩小，直到连最困难的情况也能在本地运行。

<details><summary>Original English</summary>

And the 5% is not a permanent tax, because every judgment is typed and logged, and the provisional ones are confirmed or rejected by a person. Each frontier decision produces eval grade distribution real training data by construction. That data can post-train the flash tier. Logging and evals exist today. The training loop is next, so the frontier share shrinks, release over release, until even the hard cases run locally.

</details>

还记得我们一开始提到的要求吗：因为数据敏感，你需要一条路径将工作流完全迁移到私有化部署的 LLM 上。那么这个设计真的能做到吗？拿 Harper 的 W-9 计划中的一次有类型调用来看。每一次模型调用都很小、有类型定义，并针对 schema 进行检查，因此把它指向私有化部署的模型只是配置更改，而不是重写。改一行配置，返回的结果是一样的。其他所有调用都有同样小巧、有类型定义的形状，所以同样的更改适用于几乎所有调用。这就是为什么约 95% 的本地推理会成为现实，这是架构带来的必然结果，而不是政策承诺。这就是敏感数据所要求的路径，合规风险也会作为一个工程路线图，随着每个版本发布而不断降低。

<details><summary>Original English</summary>

Remember the requirement we started with: because data is sensitive, you need a path to move workflows entirely to privately hosted LLMs. So can this design really get there? Take one typed call from the Harper W-9 plan. Every model call is small, typed, and checked against a schema, so pointing it at a privately hosted model is a configuration change, not a rewrite. One line changes, and the same answer comes back. Every other call has that same small, typed shape, so the same change applies to almost all of them. That is how about 95% local inference becomes viable, as an architectural consequence, not a policy promise. That is the path that sensitive data demands, and compliance risk goes down as an engineering roadmap, release by release.

</details>

所以如果你只能记住一件事，不要问你的系统应该有更多还是更少的自主权。要问边界在哪里。让确定性掌管控制流、证据和副作用。让智能处理解释和判断。在有类型定义的节点上，你可以检查并利用你记录下的每一次判断，以便下次减少对它的依赖。问自己：边界在哪里。

<details><summary>Original English</summary>

So if you remember one thing, don't ask whether your system should have more agency or less. Ask where the boundary is. Let determinism govern control flow, evidence, and side effects. Let intelligence handle interpretation and judgment. At typed points, you can inspect and use every judgment you log to need less of it next time. Ask where the boundary is.

</details>

谢谢大家。我是 Karthik，Perpetual 的 CTO。如果你也在受监管的工作中构建 AI，我很乐意交流经验。

<details><summary>Original English</summary>

Thank you. I'm Karthik, CTO at Perpetual. If you're building AI into regulated work, I'd love to compare notes.

</details>