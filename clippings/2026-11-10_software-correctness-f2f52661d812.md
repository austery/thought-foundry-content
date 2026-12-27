---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/software-correctness
web_feed:
  articleId: cmxn99v58000dxvyefpe6k3up
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/software-correctness
  sourceUrl: https://newsletter.pragmaticengineer.com/p/software-correctness
speaker: The Pragmatic Engineer
title: 软件正确性与供应链安全：对话 Sean Allen
original_title: Software correctness & supply chain security, with Sean Allen
date: '2026-11-10'
summary: 本文是对软件工程师 Sean Allen 的深度访谈，核心探讨在 AI 生成代码日益普及的背景下，如何回归软件工程的根本——软件正确性（Software Correctness）。Sean 主张通过强类型系统（如 ML 家族语言）和“使非法状态不可表示”的设计原则，在编译阶段捕获错误，而非依赖后期的测试。他反对将质量视为开发流程末端的“关卡”，提倡从设计初期就构建验证机制，并介绍了通过定义“工作负载”（如 Bank Test）来验证分布式系统一致性的方法。此外，文章还讨论了技术债务的重新评估以及供应链安全的挑战。
area: tech-engineering
category: software-development
tags:
  - software-correctness
  - type-systems
  - distributed-systems
  - testing-strategies
  - supply-chain-security
people:
  - Sean Allen
  - Gergely Orosz
companies_orgs:
  - Antithesis
  - Microsoft
  - Sense/Net
products_models:
  - Pony
  - Ada
  - Rust
  - OCaml
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

一场关于使用 AI 进行开发时最大挑战的深度对话——同时尽量一次也不提“AI”这个词。为什么？为了挖掘那些一如既往重要的基本功

<details><summary>Original English</summary>

A deep conversation on the biggest challenges of developing with AI – while trying not to mention the phrase “AI” once. Why? To dig up the fundamentals that are as important as ever

</details>

在开始之前，我想分享一个令人兴奋的消息：[The Pragmatic Summit](https://www.pragmaticsummit.com/) 即将回归！这是一场为期一天的活动，将于 2 月 10 日在旧金山举行，距离首届峰会刚好差不多一年。我将担任主持人，首批几位演讲嘉宾已经确认。有些面孔对常读文章和听播客的朋友来说可能会很熟悉！

<details><summary>Original English</summary>

Before we start, I’d like to share some exciting news: [The Pragmatic Summit](https://www.pragmaticsummit.com/) is returning! It’s a one-day event on 10 February in San Francisco, almost exactly one year after the first Summit. I’ll be hosting and the first few speakers are confirmed. Some faces may be familiar to regular readers and listeners!

</details>

[![](https://substackcdn.com/image/fetch/$s_!tfR_!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F95e78534-cbf9-4298-80a3-7337c4615ab9_1456x1334.png)](https://substackcdn.com/image/fetch/$s_!tfR_!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F95e78534-cbf9-4298-80a3-7337c4615ab9_1456x1334.png)

The Pragmatic Summit 首批演讲嘉宾已确认，后续还将公布更多！

<details><summary>Original English</summary>

First speakers confirmed for The Pragmatic Summit, with more to come!

</details>

我对这次峰会的目标，是把它打造成结识志同道合的工程负责人、工程师以及充满好奇心和干劲的人的最佳活动。去年的反馈表明，正是参会者本身以及高质量的思辨讨论，让这场活动脱颖而出。这次我们和筹备团队也打算延续这一点，包括安排圆桌讨论的空间，以及让演讲嘉宾在演讲后留下来与大家交流。The Pragmatic Engineer 团队也会到场。

<details><summary>Original English</summary>

My goal with the Summit is to make it the single best event for connecting with like-minded engineering leaders and engineers, and curious, driven people. Feedback from last year was that it was the attendees and the quality of debate that made it a standout event. We aim to deliver the same this time with the organizing team, including space for roundtable discussions, and talking with speakers who can stay around after their talk. The Pragmatic Engineer team shall be there too.

</details>

[报名现已开放](https://www.pragmaticsummit.com/)：本次峰会面向资深及以上工程师和工程负责人，他们正在塑造现代工程团队构建软件、交付产品以及为应对极具挑战的需求曲线而进行规模化扩展的方式。门票价格为 1,000 美元。你可以查看[去年的演讲](https://www.pragmaticsummit.com/2026)，或者观看一段[一分钟的视频回顾。](https://www.youtube.com/watch?v=wtsWgqi5iwA)

<details><summary>Original English</summary>

[Applications are open](https://www.pragmaticsummit.com/): this summit is for senior+ engineers and engineering leaders who are shaping how modern engineering teams build software, ship products, and scale up to meet challenging demand curves. Tickets are priced at $1,000. You can check out [last year’s talks](https://www.pragmaticsummit.com/2026), or watch a [one-minute video summary.](https://www.youtube.com/watch?v=wtsWgqi5iwA)

</details>

今年的峰会得以举办，要感谢 [WorkOS](https://workos.com/) 的朋友们，他们协助组织了这次活动，并且是独家赞助商。谢谢你们！

<details><summary>Original English</summary>

This year’s Summit is made possible by friends at [WorkOS](https://workos.com/), which is helping organize the event and is the exclusive sponsor. Thank you!

</details>

希望能在现场见到你们中的许多人！现在，进入今天的文章。

<details><summary>Original English</summary>

I hope to see many of you there! Now, onto today’s article.

</details>

[Sean Allen](https://www.seantallen.com/) 是一位软件工程师，在构建大型分布式系统、流处理和机密计算方面拥有深厚的专业知识。他是专为并发设计的编程语言 [Pony](https://www.ponylang.io/) 的核心贡献者。Sean 是 Antithesis 的杰出工程师。

<details><summary>Original English</summary>

[Sean Allen](https://www.seantallen.com/) is a software engineer with deep expertise in building large distributed systems, stream processing, and confidential computing. He is a core contributor to the programming language [Pony](https://www.ponylang.io/), which is designed for concurrency. Sean is a distinguished engineer at Antithesis.

</details>

我很想和 Sean 聊聊，因为他在微软做过机密计算的工作，在 Pony 语言方面投入了大量精力，而且他对软件正确性充满热情——这也是他在 Antithesis 的全职工作。

<details><summary>Original English</summary>

I was keen to talk with Sean due to his work on confidential computing at Microsoft, as well as his extensive work on the Pony language, and his passion for software correctness, which he works on fulltime at Antithesis.

</details>

在这场对话中，我们给自己定了一个挑战：在讨论现代软件工程时，一次也不使用“AI”这个词。继续读下去，看看这在 2026 年是否可能……

<details><summary>Original English</summary>

For this conversation, we set ourselves the challenge of discussing modern software engineering without using the phrase “AI” a single time. Read on to see if it’s possible in 2026…

</details>

在本文中，我的问题以粗体显示，Sean 的话以常规字体显示。

<details><summary>Original English</summary>

In this article, the questions are posed by me in bold font, with Sean’s words in normal font.

</details>

今天我们涵盖的内容：

<details><summary>Original English</summary>

Today we cover:

</details>

软件正确性与为正确性而设计的语言。为什么围绕强类型系统构建的 Meta Language（ML）家族语言，能在编译期比 Algorithmic Language（ALGOL）家族语言捕获更多错误。

<details><summary>Original English</summary>

Software correctness & languages built for correctness. Why languages in the Meta Language (ML) family that are built around strong type systems catch more errors during compilation time than those in the Algorithmic Language (ALGOL) family.

</details>

还有人在乎测试吗？对于一个对正确性充满热情的人来说，Sean 竟然出人意料地反对测试。他认为手动测试是确保正确性的最差方式，因为你应该在测试之前，就让语言本身禁止表达非法状态。

<details><summary>Original English</summary>

Does anybody care about testing? For someone passionate about correctness, Sean is surprisingly anti-testing. He argues that manual testing is the worst way to ensure correctness because you want illegal states to be prohibited from being expressed in a language – even before testing.

</details>

工作负载与正确性。比单元测试等方法更稳健的一种测试方式，是定义可以在测试期间反复执行的“工作负载”。一个常见的工作负载例子是“银行测试”（The Bank Test），用来对数据库的隔离保证进行压力测试。

<details><summary>Original English</summary>

Workloads & correctness. A more robust way of testing stuff than things like unit tests, is to define “workloads” that can be executed numerous times during a test. A common workload example is The Bank Test to stress test database isolation guarantees.

</details>

质量是一道“关卡”吗？我们很容易把质量检查想象成把劣质代码挡在门外的紧闭关卡。Sean 对此表示反对；他说从一开始就考虑质量非常重要，并且要使用能对正确性提供反馈的验证技术来进行构建。比起在开发流程后期加上 CI/CD 质量“关卡”，他更倾向于这种做法。

<details><summary>Original English</summary>

Is quality a “gate” or not? It’s tempting to think of quality checks as closed gates that keep out poor quality. Sean pushes back against this; he says it’s important to consider quality from the very start, and to build with validation techniques that provide feedback on correctness. He prefers this to adding CI/CD quality “gates” late in the development process.

</details>

技术债只有在你必须偿还时才会带来痛苦。别再害怕技术债了，因为很多时候你根本不需要偿还它！Sean 说，当一个系统变得流行并在重写时，技术债被直接丢弃是很常见的事。

<details><summary>Original English</summary>

Tech debt only hurts if you have to pay it back. Stop being afraid of tech debt because you often don’t need to pay it back at all! Sean says it’s common that tech debt is disregarded during rewrites when a system has become popular.

</details>

供应链安全没有好的解决办法。供应链攻击——即某个软件包被攻击者劫持，恶意代码在机器或服务上执行——非常难以防御，因为像 E 这样拥有真正强大防御能力的语言并不流行，而流行的语言又默认生态系统是值得信任的。Sean 说，这没有单一或简单的解决办法。

<details><summary>Original English</summary>

No good fix for supply chain security. Supply chain attacks – when a package gets hijacked by an attacker and malicious code is executed on a machine or service – are very hard to defend against because languages with truly robust defenses, like ‘E’, are unpopular, while popular languages assume a trustworthy ecosystem. There’s no single or simple fix, says Sean.

</details>

垃圾回收很慢——但其实不必如此。总结了为什么垃圾回收对运行时性能是毁灭性的，以及 Sean 如何在 Pony 语言中构建了一种性能可预测的方法。

<details><summary>Original English</summary>

Garbage collection is slow – but doesn’t have to be. A summary of why garbage collection is devastating for runtime performance, and how Sean built a predictably performant approach in the Pony language.

</details>

欲速则不达。一条反直觉的建议：前期多花时间进行设计并让所有人达成一致，之后你就会推进得非常快！

<details><summary>Original English</summary>

Go slow to go fast. Counter-intuitive advice: spend more time designing upfront and aligning everyone, and then you’ll move fast!

</details>

你也可以[在 YouTube 上](https://youtu.be/OrXKvOjR-vI)观看这段对话：

<details><summary>Original English</summary>

You can also watch this conversation [on YouTube](https://youtu.be/OrXKvOjR-vI):

</details>

<https://www.youtube.com/watch?v=OrXKvOjR-vI>

一个有趣的细节：Sean 和我发现我们的第一份全职雇主居然同名。我们职业生涯开始时都在一家叫“Sense/Net”的公司工作，尽管它们是位于不同国家的两家完全独立的企业。两家的创始人肯定都是奠基性赛博朋克小说——William Gibson 的《神经漫游者》（Neuromancer）的粉丝，因为“Sense/Net”这个名字正是[源于此书](https://williamgibson.fandom.com/wiki/Sense/Net)。

<details><summary>Original English</summary>

An amusing detail: Sean and I discovered we share in common a first fulltime employer. We both worked at a company called ‘Sense/Net’ at the start of our careers, although they were totally separate businesses in different countries. The founders of each must’ve been fans of the foundational cyberpunk novel, ‘Neuromancer’ by William Gibson, where the ‘Sense/Net’ name [comes from](https://williamgibson.fandom.com/wiki/Sense/Net).

</details>

注：Antithesis 是本播客的赞助商，但本次深度访谈并未受其赞助。我只是最近一直在思考软件正确性的问题，因为在 AI agent 产出比以往更多代码的背景下，被发布到生产环境中的 bug 机会也比以往更多了。我想向一位在这个领域经验丰富的工程师多请教一下。

<details><summary>Original English</summary>

Note: Antithesis is a podcast sponsor, but this deepdive is not sponsored by them. I’ve just been thinking a lot more about software correctness in the context of AI agents producing more code than ever, thereby creating opportunities for more bugs to ship to prod than ever. I wanted to learn more about this from an engineer with extensive experience in this area.

</details>

## 1. 软件正确性与为正确性而设计的语言（1. Software correctness & languages built for correctness）

Gergely：你如何定义“软件正确性”？

<details><summary>Original English</summary>

Gergely: How do you define ‘software correctness’?

</details>

Sean：“归根结底，就是我的程序是否按我的预期运行。我倾向于用‘不变量’（invariants）来讨论这件事，这是一个更偏形式化规约的术语。不变量是指我的软件会按预期行事的一种保证。但问题在于：在很多情况下，人们一开始并不知道自己期望软件做什么！他们知道软件什么时候坏了，但未必知道软件正常运行意味着什么。

<details><summary>Original English</summary>

Sean: “It’s down to whether my program does what I expect. I tend to talk about things in terms of ‘invariants,’ which is a more formal specification term. An invariant is a guarantee that my software does what’s expected of it. But here’s the problem: in lots of cases, people don’t know what they expect their software to do upfront! They know when it’s not working, but they don’t necessarily know what it means for it to be working.

</details>

‘正确’的软件能完成它的业务目标，并且不会在凌晨两点因为故障把任何人吵醒。对我来说，这就足够正确了。”

<details><summary>Original English</summary>

‘Correct’ software does its business purpose and doesn’t wake anybody up at 2 a.m. with an outage. That is correct enough for me.”

</details>

[![](https://substackcdn.com/image/fetch/$s_!3Sb7!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcb1de4c0-edfc-42d8-ac7f-056d5397eb71_2048x1263.png)](https://substackcdn.com/image/fetch/$s_!3Sb7!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcb1de4c0-edfc-42d8-ac7f-056d5397eb71_2048x1263.png)

Sean Allen（右）讨论软件正确性

<details><summary>Original English</summary>

Sean Allen (right) discusses software correctness

</details>

你个人对“优美代码”的定义也与此呼应。

<details><summary>Original English</summary>

Your personal definition of ‘beautiful code’ mirrors this.

</details>

Sean：“我之前参加 [CoRecursive 播客](https://corecursive.com/)时，聊到了 Ruby 中的优美代码。我其实不太明白大家说‘优美代码’时到底是什么意思。最后我想出了自己的定义：优美代码能实现它被编写的目的，并且不会在凌晨两点把任何人吵醒。这就是我眼中的优美代码！”

<details><summary>Original English</summary>

Sean: “I was on the [CoRecursive podcast](https://corecursive.com/) when the subject of beautiful code in Ruby came up. I didn’t really know what people meant when they said ‘beautiful code’. Eventually, I came up with my own definition: beautiful code serves the purpose for which it was written and does not wake anyone up at 2 a.m.. That’s beautiful code to me!”

</details>

在职业生涯早期，你用过 Ada 语言编程。那教会了你什么？

<details><summary>Original English</summary>

Early in your career, you programmed in the Ada language. What did that teach?

</details>

Sean：“我刚学编程的时候，决定选一门语言并专注投入一段时间。最后我选定了 Ada 和 C。

<details><summary>Original English</summary>

Sean: “When I was learning to program, I decided to pick a language and dedicate myself to it for a while. I ended up settling on Ada and C.

</details>

Ada 在很大程度上是由美国国防部的需求推动的：一门规约非常严谨、不允许你写出不正确程序的语言。NASA 和美国国防部就是这种语言的目标用户。Ada 今天依然存在，而且 Ada 公司的推销词是：‘怎么，你喜欢 Rust？那你想不想拥有更强的正确性保证？’

<details><summary>Original English</summary>

Ada was driven in a lot of ways by what the US defense department wanted: a language which is very deeply specified and will not let you write incorrect programs. NASA and the US Defense Department were the types who this language was aimed at. Ada still exists today, and the pitch that Ada companies make is ‘so, you like Rust, how would you like more correctness guarantees?’

</details>

我的一大遗憾是，当时因为对编程了解不多，我在 Ada 里怎么也编译不过程序。真是太令人沮丧了！

<details><summary>Original English</summary>

One of my great regrets is I could not get programs to compile in Ada because I didn’t know much about programming back then. It was so frustrating!

</details>

与此同时，我的 C 程序倒是可以编译通过，但它们一直在段错误（segfault）！多年来，我培养出了一种在 C 里写代码的直觉，让我的程序不会段错误崩溃。我总结了一大堆正确编写并发 C 和 C++ 的规则。尽管我变得非常严谨，但人终究会犯错，我还是把事情搞砸过。

<details><summary>Original English</summary>

Meanwhile, I could get C programs to compile, but they were segfaulting all the time! Over the years, I developed an intuition for how to do things in C so that my programs would not segfault and die. I had all these rules for writing concurrent C and C++ correctly. And even though I became really rigorous, I’m human and screwed up stuff.

</details>

在正确性方面，C 几乎什么也没给我。它就像一把我指着自己脚面、一次又一次扣动扳机的大枪。回想起来，我明白了当年我的 Ada 程序之所以编译不过，是因为它们从根本上就是内存不安全的。所以 Ada 拒绝编译，因为程序运行起来迟早会出现内存损坏、崩溃或数据竞争。”

<details><summary>Original English</summary>

C gave me almost nothing in terms of correctness. It was just a big gun that I pointed at my own foot and shot it off with, over and over again. Looking back, I understand the reason my Ada programs wouldn’t compile was that they were fundamentally memory-unsafe. And so, Ada refused to compile, given the program would have ended up with memory corruption, a crash, or a data race.”

</details>

那 ML 家族的语言呢，比如 OCaml？

<details><summary>Original English</summary>

What about languages in the ML family, like OCaml?

</details>

Sean：“说到编程语言，有几个不同的家族：

<details><summary>Original English</summary>

Sean: “When it comes to programming languages, there’s a few families:

</details>

ALGOL 家族：命令式编程的基础。这些是带有局部变量的块结构语言。像 Python、Perl、Ruby、C 和 C++ 都属于这里。

<details><summary>Original English</summary>

ALGOL family: the foundation for imperative programming. These are block-structured languages with local variables. Languages like Python, Perl, Ruby, C, and C++ all belong here.

</details>

ML 家族：ML 语言围绕强类型系统构建。Standard ML、OCaml 和 F# 都属于这个家族。一个有趣的事实：Rust 是当今受 ML 影响最深、最著名的语言。Rust 的和类型（sum types）和模式匹配（pattern matching）都来自 ML。

<details><summary>Original English</summary>

ML family: ML languages are built around strong type systems. Standard ML, OCaml, and F# belong in this family. Fun fact: Rust is the most famous ML-influenced language today. Rust’s sum types and pattern matching come from ML.

</details>

和类型的意思是‘这个值可能是这些东西中的一个’，有点像 Java 里的枚举。你把它和模式匹配结合起来，再加上穷举匹配（exhaustive matching）。假设我有一个和类型，它可能是五种不同的东西。我不用 if 语句，而是通过模式匹配来判断它是哪一种。例如，下面是用 Rust 表达的一个和类型：

<details><summary>Original English</summary>

A sum type says ‘this value could be one of these things’, a bit like enumerations in Java. You combine that with pattern matching, and then with exhaustive matching. Say I have a sum type, which could be five different things. Instead of an if statement, I pattern match for which one it is. For example, here’s a sum type expressed in Rust:

</details>

[![](https://substackcdn.com/image/fetch/$s_!LcH0!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F05c75bec-c599-4f4e-88ba-7874d66a728e_1290x896.png)](https://substackcdn.com/image/fetch/$s_!LcH0!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F05c75bec-c599-4f4e-88ba-7874d66a728e_1290x896.png)

Rust 中的和类型

<details><summary>Original English</summary>

A sum type in Rust

</details>

和类型最棒的地方在于：假设你修改了一个和类型，把五种值类型改成了六种。你刚改完，只要配合了穷举匹配，编译器就会告诉你代码库里每一个没有处理这第六种类型的地方！换句话说，穷举匹配把每一个‘忘了处理新情况’的 bug 都变成了一个编译错误。使用这样的语言，体验简直美妙极了。”

<details><summary>Original English</summary>

Here’s the neat thing about a sum type: say you make a change to a sum type by going from five value types to six. As soon as you do it, the compiler will tell you every single place in your codebase where you’re not handling that sixth type, when combined with exhaustive matching! In other words, exhaustive matching turns every “forgot to handle the new case” bug into a compilation error. It is a gloriously wonderful experience to work with such a language.”

</details>

## 2. 还有人在乎测试吗？（2. Does anybody care about testing?）

你曾[写道](https://www.seantallen.com/posts/how-do-i-know-its-working/)：“没人在乎测试。我不看重测试。”作为一个确实关心正确性的人，从你嘴里听到这话挺奇怪的。

<details><summary>Original English</summary>

You’ve [written](https://www.seantallen.com/posts/how-do-i-know-its-working/) “no one cares about testing. I don’t value tests,” but it’s odd to hear this from you as someone who does care about correctness.

</details>

Sean：“我这么写，是因为大家把 Antithesis 当成一家测试公司，而我并不这么看。我觉得它是一家软件验证和正确性公司——这两者非常不同。

<details><summary>Original English</summary>

Sean: “I wrote that because people think of Antithesis as a testing company, and I don’t think of it that way. I think of it as a software verification and correctness company – which is very different.

</details>

对于那些你没有更好办法去验证的东西，测试是你用来验证它们是否正常工作的手段。最糟糕的测试类型是手动测试。你可以把它自动化，在自动化测试上越做越复杂，但你仍然是在开发的后期阶段做这件事。你应该在走到测试这一步之前，尽可能多地完成工作。

<details><summary>Original English</summary>

Tests are things that you do to verify that things are working, for things you have no better way to verify. The worst type of testing is manual testing. You can automate it, and get more and more sophisticated with automated tests, but you are still doing something at the late stage of development. You should do as much as possible before you get to testing.

</details>

使用 ML 语言时，你通常可以在类型系统里表示出有哪些状态，以及允许进行哪些状态转换。一旦把这些定义好，你就能确保程序永远不会转换到你意料之外的状态。能做到这一点意义重大！

<details><summary>Original English</summary>

With ML languages, you can usually represent within the type system what the states are, and what the allowable transitions are. Once you have these in place, you can make sure that things can never transition to a state you don’t expect. Being able to do so is huge!

</details>

在实践中，当你试图弄清楚自己的系统是否正常工作时，你并不会从头到尾去思考整个系统的所有细节。你只需要思考那些类型系统不允许你表达的东西。这就是‘让非法状态无法表示’背后的理念。”

<details><summary>Original English</summary>

In practice, when you’re trying to work out whether your system works, you’re not thinking about the entire thing all the way down. You’re only thinking about the stuff your type system will not allow you to express. This is the idea behind “make illegal states unrepresentable.”

</details>

我来唱个反调：在测试驱动开发（TDD）中，你是先写测试的，所以那不就是在前期做测试吗？

<details><summary>Original English</summary>

Playing devil’s advocate, you write the tests first in test-driven development (TDD), so that’s doing testing upfront, isn’t it?

</details>

Sean：“我很喜欢 TDD。我认为它是编写优秀 API 的最佳机制之一，因为你在主动审视自己将如何与这个东西交互。

<details><summary>Original English</summary>

Sean: “I love TDD. I think it’s one of the best mechanisms for writing great APIs because you’re actively looking at how you’ll work with the thing.

</details>

此外，TDD 社区很喜欢 kata（小型编程练习）。其中一种是结对完成的：一个人写测试，另一个人写能让测试通过的实现。写实现的人应该做最简单的事情。

<details><summary>Original English</summary>

Also, the TDD community loves katas (little programming exercises). One of these is done in pairs: one person writes the test, and another writes the implementation which makes the test pass. The person writing the implementation is supposed to do the simplest possible thing.

</details>

当大家和我一起做这些 kata 时，他们很快发现我把‘只写最少的代码来通过测试’理解得非常字面。我会直接把答案硬编码进实现里，好让他们的示例测试通过。比如，如果唯一的测试是‘2 + 2 等于几？’，我就会直接硬编码返回‘4’。

<details><summary>Original English</summary>

When people did these katas with me, they quickly discovered that I took writing the least amount possible to pass very literally. I would hard-code answers into the implementation to make their example-based tests pass. For example, if the only test is ‘what’s 2 + 2?’, I would just return a hardcoded ‘four’.

</details>

[![](https://substackcdn.com/image/fetch/$s_!G8jS!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F70f88b92-b0e3-4ee1-8964-189a33e3af9e_2048x1312.png)](https://substackcdn.com/image/fetch/$s_!G8jS!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F70f88b92-b0e3-4ee1-8964-189a33e3af9e_2048x1312.png)

Sean 谈 TDD 生态对“kata”的热爱

<details><summary>Original English</summary>

Sean on the TDD ecosystem being in love with “katas”

</details>

通过 TDD kata，你很快就会接触到基于属性的测试（property-based testing）。因为 kata 只有当写测试的人对实现满意时才会结束，所以想要‘击败’像我这么死抠字眼的人，唯一的方法就是开始随机化输入。一旦你随机化输入，你就进入了基于属性的测试领域，因为你在生成输入，以覆盖比你在示例里能想到的更广阔的空间。”

<details><summary>Original English</summary>

You get to property-based testing with TDD katas pretty quickly. The kata isn’t supposed to end until the person writing the tests is happy with the implementation, so the only way to ‘beat’ somebody who’s as literal as I was, is to start randomizing the inputs. The moment you randomize inputs, you’re in the land of property-based testing because you’re generating inputs to cover more space than you’d come up with in examples.”

</details>

老实说，如果当时是我负责写测试，我可能会觉得你有点欠揍！

<details><summary>Original English</summary>

To be brutally honest, if I was writing the tests, I might think you were being a bit of a jerk!

</details>

Sean：“再加点脏话，那就是大家经常对我说的话！

<details><summary>Original English</summary>

Sean: “Make that a bit more profane, and that is what people said to me on a regular basis!

</details>

在一家所有工程师都做这个练习的公司里，跟我结对的人出来时都会说，他们是唯一一组没完成的。但他们也会说：‘我觉得我现在更会写测试了。’

<details><summary>Original English</summary>

At one place where all the engineers did this exercise, whoever was paired with me would come out saying they were the only one who didn’t finish. But they’d also say, ‘I think I’m going to be much better at writing tests now.’

</details>

我们在 kata 中测试的很多东西，如果有一个更强的编译器，根本就不需要去测。很多年来，我都喜欢动态语言；Smalltalk 至今仍然是我最喜欢的语言之一，我也写过大量 Ruby、Perl 和 Python。我曾告诉自己不需要编译器的帮助。

<details><summary>Original English</summary>

An awful lot of what was being tested with our katas were things you wouldn’t have to test with a stronger compiler. For years, I loved dynamic languages; Smalltalk is still one of my favorite languages, and I wrote a lot of Ruby, Perl, and Python. And I told myself I didn’t need the compiler’s help.

</details>

后来我意识到，我以前之所以能在没有编译器太多帮助的情况下应付过来，是因为我主要做小系统，可以把所有东西都装在脑子里。当我开始在更大的公司、和更多人一起做更大的系统时，我就开始看重诸如‘删掉一个类，然后编译器能告诉我每一个因此出错的地方’这样的能力了。”

<details><summary>Original English</summary>

Eventually, I realized I could get by without much compiler help because I mostly worked on small systems, and I could hold everything in my head. When I started working on bigger systems at bigger companies with more people, I started to value things like being able to delete a class and have the compiler tell me every single place that breaks.”

</details>

## 3. 工作负载与正确性（3. Workloads and correctness）

你之前说过，很多人的测试策略里没有“工作负载”（workloads）。什么是工作负载？

<details><summary>Original English</summary>

You’ve previously said that many people don’t have ‘workloads’ in their testing strategy. What are workloads?

</details>

Sean：“大多数人对基于属性的测试举的例子都很简单：

<details><summary>Original English</summary>

Sean: “Most people’s examples of property-based testing are simple:

</details>

反转一个列表

<details><summary>Original English</summary>

Reverse a list

</details>

→ 然后再反转一次

<details><summary>Original English</summary>

→ then reverse it again

</details>

→ 确认你得到了和最初一样的列表。

<details><summary>Original English</summary>

→ confirm you have the same list you started with.

</details>

然而，如果你想把基于属性的测试应用到分布式系统或数据库上，那么工作负载就是以下两者的结合：

<details><summary>Original English</summary>

However, if you want to apply property-based testing to a distributed system or database, then the workload is a combination of:

</details>

输入：由你创建，用于驱动你的代码

<details><summary>Original English</summary>

Inputs: created by you to drive your code

</details>

验证：任何你用来验证系统是否正常工作的手段

<details><summary>Original English</summary>

Validation: whatever you use to validate that the thing is working

</details>

举个例子，假设有一个只有三个操作的键值存储。工作负载就是以下两者的结合：

<details><summary>Original English</summary>

For example, let’s take a key-value store with three operations. The workload is the combination of:

</details>

输入：GET、PUT 和 DELETE 操作

<details><summary>Original English</summary>

Inputs: the GET, PUT, and DELETE operations

</details>

验证：决定有多少个键、键的范围是什么，以及键和它们的值可以有多大

<details><summary>Original English</summary>

Validation: deciding how many keys there are, what the range of keys is, and how big the key and their values can be

</details>

在阅读关于基于属性的测试的内容时，很容易让人觉得随机性会替你完成测试。比如，假设你在 GET、PUT 和 DELETE 操作中随机选一个。这样做并不会触发你代码里很多有趣的地方，因为在执行一次 PUT 之后，你很可能很快就会执行一次 DELETE。连续执行 10,000 次 PUT——从而把存储推到需要交换到磁盘、触发垃圾回收或重新分片的区域——的概率微乎其微。把这一切都交给运气，就像喝醉了酒走路一样：人们根本走不了离起点多远。”

<details><summary>Original English</summary>

When reading about property-based testing, it’s easy to think that randomness is going to do the testing for you. For example, say you pick one of GET, PUT, and DELETE operations at random. By doing so, you won’t trigger many interesting places in your code because after a PUT, you’ll probably do a DELETE nearby. The odds of doing 10,000 PUTs in a row – pushing into areas where your store needs to swap to disk, garbage collect, or reshard – are tiny. Leaving all of this to chance is like walking when drunk: people don’t get very far from where they start.”

</details>

有什么具体的工作负载可以帮助测试吗？

<details><summary>Original English</summary>

What’s a specific workload that can help with testing?

</details>

Sean：“有一个工作负载常被用来测试 ACID 数据库中的隔离保证，而这是你在数据库中最想要保证的唯一最重要的事情。它叫做‘银行测试’（Bank Test）：

<details><summary>Original English</summary>

Sean: “There’s one workload commonly used for testing isolation guarantees in ACID databases, and it’s the single most important thing you want to guarantee in a database. It’s called the ‘Bank Test’:

</details>

我们来看这个设置：

<details><summary>Original English</summary>

Let’s take this setup:

</details>

系统里共有 10,000 美元

<details><summary>Original English</summary>

There’s $10,000 in the system

</details>

你把这 10,000 美元分到 10 个账户里，每个账户 1,000 美元。

<details><summary>Original English</summary>

You split this $10,000 between 10 accounts. Each account has $1,000.

</details>

工作负载会在一个事务内把钱从一个账户转到另一个账户

<details><summary>Original English</summary>

The workload transfers money from one account to another inside a transaction

</details>

在运行这个账户间转账的工作负载时，你还有另一个组件不断查询系统里的总金额。如果隔离保证成立，它唯一应该看到的值就是 10,000。

<details><summary>Original English</summary>

While running the workload which does transfers between accounts, you have another component constantly querying the total amount of money in the system. If the isolation guarantees hold, the only value it should ever see is 10,000.

</details>

[![](https://substackcdn.com/image/fetch/$s_!35VR!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F72670f25-84ef-4810-885f-5fe56b0c5f9f_1132x1672.png)](https://substackcdn.com/image/fetch/$s_!35VR!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F72670f25-84ef-4810-885f-5fe56b0c5f9f_1132x1672.png)

银行测试：转账在不断发生，但检查器始终应该看到系统里的总金额不变

<details><summary>Original English</summary>

Bank Test: transfers happen, but the checker should always see the same amount in the system

</details>

如果你的数据库足够好，你永远不应该看到奇怪的故障。但如果我们谈论的是一个分布式数据库，并且你把它放在一个会注入故障的环境中——比如节点之间的网络故障，或者直接杀掉节点——那么各种有趣的 bug 就会开始冒出来。Kyle Kingsbury 通过他在分布式系统安全研究领域的 [Jepsen](https://jepsen.io/) 工作让这种方法出了名；这和我们在 Antithesis 做的事情是一脉相承的。

<details><summary>Original English</summary>

If your database is good, you should never see weird failures. But if we’re talking about a distributed database and you run it in an environment where you introduce faults – like network ones between nodes or killing nodes – then all sorts of interesting bugs start popping out. Kyle Kingsbury made this famous with his [Jepsen](https://jepsen.io/) work on distributed systems safety research; it’s in the same vein as what we do at Antithesis.

</details>

一个简单的工作负载会检验一个核心不变量：在这个例子里，不变量就是‘我永远不应该看到另一个正在进行的事务内部操作所产生的影响。’

<details><summary>Original English</summary>

A simple workload exercises a core invariant: in this case, the invariant is ‘I should never see the effects of an operation that is happening inside of another transaction.’

</details>

所以，用工作负载的话，你只需要设定规则，然后让事情自行运转？而且在这个银行测试里，我们从不指定每次转多少钱或什么时候转，只是描述转账是如何发生的？

<details><summary>Original English</summary>

So, with a workload, you set the rules and let things work themselves out? And with this Bank Test, we never specify how much money to transfer or when: it just describes how transfers happen?

</details>

Sean：“没错。对于已经存在了一段时间、并且经过严格测试的软件来说，像银行测试这样的东西不应该测出任何 bug。但一旦你让它经受 Jepsen 或 Antithesis 式的考验，bug 就会疯狂冒出来。这也是生产环境中一直在发生的那种情况，软件工程师 [Lorin Hochstein](https://surfingcomplexity.blog/) 在他的[故障复盘](https://surfingcomplexity.blog/)中写得非常精彩。”

<details><summary>Original English</summary>

Sean: “Exactly. For software that’s been around for a while and has gone through rigorous testing, no bugs should pop out of something like the bank test. But bugs start popping out like crazy once you subject it to a Jepsen or Antithesis-type experience. That’s also the type of experience that happens all the time in production environments, which software engineer [Lorin Hochstein](https://surfingcomplexity.blog/) does an incredible job of writing up in his [incident breakdowns](https://surfingcomplexity.blog/).”

</details>

## 4. 质量到底是不是一道“关卡”？（4. Is quality not a “gate” or not?）

你认为质量不是一道关卡。“关卡”这个概念建立在一种信念之上，即质量是你通过把坏东西挡在门外来维持的——但好团队并不是靠这样保持优秀的。你是什么意思？

<details><summary>Original English</summary>

You believe quality is not a gate. The “gate” concept rests on a belief that quality is something you hold by keeping out the bad – but this isn’t how good teams stay good. What do you mean?

</details>

[![](https://substackcdn.com/image/fetch/$s_!9XeZ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F84b332d6-abb2-4b9c-9fcf-20477a88abb0_2048x1440.png)](https://substackcdn.com/image/fetch/$s_!9XeZ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F84b332d6-abb2-4b9c-9fcf-20477a88abb0_2048x1440.png)

我向 Sean 询问“关卡”这个概念

<details><summary>Original English</summary>

Me asking Sean about the “gate” concept

</details>

Sean：“这就是我更喜欢谈论正确性而不是测试的一个重要原因。

<details><summary>Original English</summary>

Sean: “This is a big reason why I prefer talking about correctness rather than testing.

</details>

本文仅供付费订阅者阅读

<details><summary>Original English</summary>

This post is for paid subscribers

</details>