---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/exact-deepdive
web_feed:
  articleId: cmxq48bnb0000vwedpidohheu
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/exact-deepdive
  sourceUrl: https://newsletter.pragmaticengineer.com/p/exact-deepdive
speaker: The Pragmatic Engineer
title: 一名开发者，一门新语言，三个月：Exact 的故事
original_title: 'One dev, a new language, three months: the story of Exact'
date: '2026-12-15'
summary: Expo创始人Charlie Cheever在三个月内主要独立开发了一款名为Exact的全新跨平台框架及其配套语言Contract，旨在解决React Native的性能瓶颈。该框架通过静态编译、依赖可见性以及利用AI代理进行自动化开发（如Literate Programming），实现了在Web、iOS、Android、Windows、Mac和Linux上的原生级性能，挑战了跨平台框架必须牺牲性能的传统观念。
area: tech-engineering
category: software-development
tags:
  - exact-framework
  - contract-language
  - cross-platform
  - ai-agents
  - native-performance
people:
  - Charlie Cheever
  - Chris Lattner
  - Gergely Orosz
  - Ivan Klaric
companies_orgs:
  - Expo
  - The Pragmatic Engineer
  - Meta
  - Facebook
  - Quora
products_models:
  - Exact
  - Contract
  - React Native
  - SwiftUI
  - Jetpack Compose
  - UIKit
  - Hermes
  - LLP
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

Expo 的创始人构建了一门新的“AI 原生”语言和框架，以解决 React Native 的问题。这个在去年还几乎不可能完成的项目，在短短 3 个月内（几乎）由一人独立完成。

<details><summary>Original English</summary>

The creator of Expo built a new “AI-native” language and framework to address issues with React Native. A near-impossible project only last year, it has been pulled off (almost) solo in just 3 months.

</details>

去年，我和 Swift 编程语言的创始人 Chris Lattner 进行了一次[有趣的对话](https://newsletter.pragmaticengineer.com/p/from-swift-to-mojo-and-high-performance)，讨论为 AI agent 构建一门优化的新编程语言是否有意义。他说：

<details><summary>Original English</summary>

Last year, I had [an interesting conversation](https://newsletter.pragmaticengineer.com/p/from-swift-to-mojo-and-high-performance) with Chris Lattner, creator of the Swift programming language, about whether it makes sense to build a new programming language optimized for AI agents. He said:

</details>

> “我认为为 LLM 优化完全不是正确的做法，因为[最]重要的是阅读代码。AI 让快速产出代码变得比以往任何时候都容易得多。所以我[在新语言中]关心的是表达力（……）和可读性。”

<details><summary>Original English</summary>

> “I don’t think that optimizing for the LLM is the right thing to do at all because the [most] important thing is reading the code. AI has made it way easier to crank out the code than it ever has been. And so what I care about [in new languages] is expressivity (...) and readability.”

</details>

这在当时很有道理，但现在 AI 编程 agent 已经强大得多，情况已经发生了很大变化。如今许多工程团队生成的代码量如此之大，以至于在越来越多的公司里，人工代码审查[正在变得不那么常见](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)。这意味着为 agent 设计一门优化的新编程语言不再是异想天开。

<details><summary>Original English</summary>

This made a lot of sense at the time, but much has changed now that AI coding agents have become far more capable. Many engineering teams generate so much code today that human code review [is starting to become less commonplace](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews) inside more companies. It means that designing a new programming language optimized for agents is no longer far-fetched.

</details>

事实上，已经有一位工程师跨过了那道门槛，启动了一个极其雄心勃勃的项目：他构建了一门全新的语言和一个专为 AI agent 使用而量身定制的新框架。而这一切只花了他三个月时间，且大部分是独自完成的——在 AI 出现之前，这原本需要数年。

<details><summary>Original English</summary>

In fact, one engineer has crossed that Rubicon with a wildly ambitious project in which he built a whole new language and a new framework tailored for AI agents to use. And all this took him just three months of working mostly solo, instead of the years it would’ve taken, pre-AI.

</details>

这位工程师就是 [Charlie Cheever](http://x.com/ccheever)，他打造了用于将 React 投入生产的流行框架 [Expo](https://expo.dev/)，目前担任该公司的联合创始人兼 CEO。Expo 是 Exact 背后的公司，在 Charlie 主要独自推进 Exact 的过程中，他的 Expo 同事贡献了额外的力量。他还是早期的 Facebook 工程师，以及 Quora 的联合创始人。我们此前曾发布过一篇关于[使用 Expo 进行跨平台移动开发](https://newsletter.pragmaticengineer.com/p/expo)的深度解析。

<details><summary>Original English</summary>

That engineer is [Charlie Cheever](http://x.com/ccheever), who made a popular framework to productionize React called [Expo](https://expo.dev/), of which he is co-founder and CEO today. Expo is the company behind Exact, and it was his colleagues at Expo who contributed the additional labor to Charlie’s mainly solo efforts on Exact. He was also an early Facebook engineer, and cofounder of Quora. We previously published a deepdive on [cross-platform mobile development with Expo](https://newsletter.pragmaticengineer.com/p/expo).

</details>

Exact 的野心极大，声称在 Web、iOS、Android、Windows、Mac 和 Linux 上都能达到与原生相当的性能（！！）。在过去三个月里，Charlie 还构建了自己的 JavaScript 引擎，其性能与 Meta 的 [Hermes](https://github.com/meta/hermes) 相当。哦，而且这一切都是[开源](https://github.com/expo/exact)的，并且在公开环境中构建。

<details><summary>Original English</summary>

Exact is wildly ambitious, claiming native equivalent performance on the web, iOS, Android, Windows, Mac, and Linux (!!). Over the past three months, Charlie also built its own JavaScript engine that’s as performant as [Hermes](https://github.com/meta/hermes) by Meta. Oh, and it’s all [open source](https://github.com/expo/exact) and being built in the open.

</details>

我们想进一步了解这种构建高质量软件的全新且雄心勃勃的方式，于是花了好几个小时和 Charlie 聊了聊。今天我们涵盖以下内容：

<details><summary>Original English</summary>

We wanted to learn more about this new, ambitious way of building quality software, and got to spend a few hours with Charlie talking about it. Today we cover:

</details>

为什么要考虑为 agent 构建一门新语言？传统观点认为，AI agent 擅长用它们拥有大量训练数据的语言编写代码，这意味着任何新语言几乎从一开始就注定失败。Charlie 推翻了这一广泛持有的观点，同时也驳斥了创建一门新语言需要数年的传统看法。

<details><summary>Original English</summary>

Why even entertain the idea of building a new language for agents? Conventional wisdom says that AI agents are good at writing code in languages they have extensive training data on, meaning that any new language is pretty much dead on arrival. Charlie debunked this widely held view, also disproving the conventional wisdom that creating a new language takes years.

</details>

跨六个平台开发一个框架。Charlie 连接了 19 台不同的机器和六台 iOS 及 Android 设备，运行 AI agent 来跨 Web、Mac、Windows、Linux、iOS 和 Android 构建并验证 Exact 的能力。本文包含工具链和配置的详细信息。

<details><summary>Original English</summary>

Developing a framework across six platforms. Charlie has 19 different machines and half a dozen iOS and Android devices hooked up, running AI agents to build and verify Exact’s capabilities across web, Mac, Windows, Linux, iOS and Android. Details on the tooling and setup.

</details>

跨平台框架的性能损耗是否已经消失？像 React Native 和 Electron 这样的跨平台移动端和桌面端框架提供了优雅的抽象和更少的开发工作量，但代价是由于跨平台运行时的存在，运行时性能会有所下降。AI 代码生成现在能否比以往更深入地优化跨平台运行时？

<details><summary>Original English</summary>

Is the performance penalty gone for cross-platform frameworks? Cross-platform mobile and desktop frameworks like React Native and Electron offer elegant abstractions and less development work in exchange for some degradation in runtime performance, due to the cross-platform runtime. Could AI code generation now optimize cross-platform runtime more than has been seen before?

</details>

跨平台框架的原生性能。深入了解 Exact 如何实现与原生相当的性能：一门新语言（Contract）、大量使用 Rust，以及为每个操作系统生成运行时。

<details><summary>Original English</summary>

Native performance from a cross-platform framework. A walkthrough of how Exact achieves native-equivalent performance. A new language (Contract), heavy use of Rust, and generating a runtime for each operating system.

</details>

iOS、Android、桌面端和 Web 的统一代码库。大多数跨平台框架要么面向原生移动平台（iOS 和 Android），要么面向原生桌面平台（如 Mac、Windows 和 Linux）。Exact 的野心更大，同时面向所有这些平台，并增加了一流的 Web 支持。

<details><summary>Original English</summary>

Unified codebase for iOS, Android, desktop – and web. Most cross-platform frameworks target native mobile platforms (iOS and Android) or native desktop ones like Mac, Windows, and Linux. Exact is more ambitious and targets all of these, while adding first-class web support.

</details>

设计一门新的、对 agent 友好的语言的原则。错误消息成为一等公民，不再期望人类来编写这门语言，以及健壮的应用验证层。

<details><summary>Original English</summary>

Principles of designing a new, agent-friendly language. Error messages become first-class citizens, humans are no longer expected to write the language, and robust app verification layers.

</details>

软件开发的“新规则”？Charlie 挑战了延续数十年的实践，选择在项目进行中进行全面重写，而不是制定庞大的前期计划，并将规范（spec）而非代码本身视为系统的“源代码”。其野心的规模超过了在 AI 出现之前一整个团队所能承担的范围。

<details><summary>Original English</summary>

“New rules” of software development? Charlie has challenged decades-long practices, opting for full-on, mid-project rewrites instead of a big, upfront plan, and treating specs as the “source code” for his system (and not the code itself). The scale of ambition exceeds what a whole team would’ve taken on, pre-AI.

</details>

本文底部在某些邮件客户端中可能会被截断。[在线阅读完整无删减文章。](https://newsletter.pragmaticengineer.com/p/exact-deepdive)

<details><summary>Original English</summary>

The bottom of this article could be cut off in some email clients. [Read the full article uninterrupted, online.](https://newsletter.pragmaticengineer.com/p/exact-deepdive)

</details>

[在线阅读完整文章](https://newsletter.pragmaticengineer.com/p/exact-deepdive)

<details><summary>Original English</summary>

[Read the full article online](https://newsletter.pragmaticengineer.com/p/exact-deepdive)

</details>

## 1. 为什么要考虑为 agent 构建一门新语言？（1. Why even entertain the idea of building a new language for agents?）

传统观点认为，agent 只擅长它们训练过的语言。例如，它们擅长编写 Python、TypeScript、Rust——甚至 Swift 和 Kotlin——因为训练数据中有大量这些主流语言的代码示例。这就是为什么如果你在执行编程任务时没有指定语言，agent 通常会选择 TypeScript 或 Python。

<details><summary>Original English</summary>

Conventional wisdom states that agents are only good at the languages they’ve been trained on. For example, they’re good at writing Python, TypeScript, Rust – and even Swift and Kotlin – because there are so many code examples from these mainstream languages in training data. This is why agents typically go for TypeScript or Python if you don’t specify a language for a coding task.

</details>

因此，构建一门全新编程语言的一个主要缺点是，根据定义，它不包含在其诞生之前的训练数据中。为了弥补这一点，一门新语言必须提供大量额外的优势，而 Charlie 认为这样的优势有很多，例如：

<details><summary>Original English</summary>

As such, a major downside of building a brand new programming language is that by definition it’s not included in training data from before it existed. To offset this, a new language must offer a lot of additional upsides, and Charlie reasoned that there would be plenty, such as:

</details>

性能：一门新语言会非常快，因为它能感知整个技术栈中的所有依赖关系。在 Exact 中，UI、应用状态、操作系统事件和用户操作都明确地关联在一起。之所以能让依赖关系可见，是因为运行 Exact 框架的 Contract 是 Charlie 专门为这个用例构建的。

<details><summary>Original English</summary>

Performance: a new language would be very fast because it is aware of all dependencies across the whole stack. The UI, application state, operating system events, and user actions are all explicitly linked in Exact. Making dependencies visible is possible because Contract, which the Exact framework runs on, is specifically built by Charlie for this use case.

</details>

完全掌控技术栈：Expo 基于 React Native（RN）运行，因此有些改进如果不改动 RN 就无法实现。这既困难又缓慢，因为需要与 RN 社区达成一致。相比之下，新语言覆盖了技术栈的所有层级，因此在需要时很容易进行改进。

<details><summary>Original English</summary>

Full control of the stack: Expo operated on React Native (RN), so some improvements couldn’t be done without changing RN. This is hard and slow because it requires alignment with the RN community. In contrast, the new language covers all the layers of the stack, so improvements are easy when needed.

</details>

agent 通过试错来学习。Charlie 很早就注意到，agent 能够正确解读编译器错误。因此，他专注于编写有用的编译器错误，使 agent 能够轻松采用这门新的编程语言。

<details><summary>Original English</summary>

Agents learn by trial and error. Charlie noticed early on that agents correctly interpret compiler errors. He therefore focused on writing useful compiler errors, making it easy for agents to adopt the new programming language.

</details>

借助 AI 进行更具野心的思考：以前为一门新语言构建编译器和运行时需要数年时间；例如，一个小团队花了两年时间才构建出 Kotlin。但有了 AI 工具，现在单个开发者在几个月内就能做到！迭代更快了，现在可以尝试那些以前实验成本太高的想法。

<details><summary>Original English</summary>

More ambitious thinking with AI: Building a compiler and the runtime for a new language used to take years; it took two years to build Kotlin with a small team, for example. But with AI tools, this is now doable by a single developer in months! Iterations are faster, and it’s possible to try ideas that used to be too expensive to experiment with.

</details>

Exact 中的一些性能改进想法，是 Charlie 在从事 Expo 工作时在脑海中酝酿了一段时间的。但以前，在经营一家 80 人公司的同时，他从来没有足够专注的时间去尝试实现这些改进想法。

<details><summary>Original English</summary>

Some performance improvement ideas in Exact were brewing for a while in Charlie’s mind from his work on Expo. But previously, there was never enough focus time to try implementing his improvement ideas, while also running an 80-person business.

</details>

但今年夏天，随着能力更强的新一代 LLM 出现，这一切都改变了，终于有可能尝试构建 Exact。以下是事情的大致时间线：

<details><summary>Original English</summary>

But all that changed this summer with newly capable LLMs that finally made it possible to take a shot at building Exact. Here’s a rough timeline of how it went:

</details>

2026 年 1 月：早期实验。Charlie 开始在周末小试牛刀，编写了负责布局的 Exact 内核。在这个阶段，它默认围绕 JavaScript 和 React 构建。虽然也允许使用 Solid 等其他框架，但由于模型无法很好地进行优化，进展停滞了。

<details><summary>Original English</summary>

January 2026: early experiments. Charlie started dabbling on weekends and wrote Exact’s kernel, which handles layout. At this stage, it was built around JavaScript and React by default. Other frameworks like Solid were allowed and progress stalled because the models couldn’t do optimizations well.

</details>

2026 年 6 月左右：Exact “v1”。当 Fable 发布时，Charlie 觉得困难的部分现在已经可以构建了，于是他针对一门新语言做了一些实验，最终放弃了 React，转而在新语言 Contract 之上构建 Exact。

<details><summary>Original English</summary>

~June 2026: Exact “v1”. When Fable came out, Charlie felt the hard parts were now buildable, so he did a few experiments on a new language, and eventually dropped React in favour of building Exact on top of a new language, Contract.

</details>

2026 年 9 月：Exact “v2”。在花几个月探索了 Exact 的各种实现思路后，Charlie 积累了足够的经验，决定从头重写 Exact。他将新仓库命名为 Exact 2。当 Charlie 意识到性能目标应该是 SwiftUI 和 Jetpack Compose 而不是 React Native 时，便启动了 Rust + Contract 的重写。

<details><summary>Original English</summary>

September 2026: Exact “v2.” After a few months of exploring various implementation ideas with Exact, Charlie knew enough to rewrite Exact from scratch. He called the new repository Exact 2. The Rust + Contract rewrite came about when Charlie realized the performance target was SwiftUI and Jetpack Compose, and not React Native.

</details>

2026 年 11 月：Exact [公开发布](https://github.com/expo/exact)，为了清晰起见，Charlie 去掉了“Exact 2”这个名字。它目前处于 pre-alpha 阶段，但在 Web 和 iOS 上已具备完整功能。

<details><summary>Original English</summary>

Nov 2026: Exact is [publicly released](https://github.com/expo/exact) and Charlie ditched the “Exact 2” name for clarity. It’s in pre-alpha, but is fully functional on web and iOS.

</details>

2026 年 12 月：Exact “v3”。本月，Exact 核心的另一次重写在 GitHub 上发布，位于一个独立的 Exact 3 [仓库](https://github.com/expo/exact3/commits/main/?after=d5504d9b233c8f09f5cf0c66218affd4d017753a+69)中。它进一步提升了引擎性能，包括实现了一个 JavaScript 引擎来取代 [Hermes](https://github.com/meta/hermes)——后者是 Exact 中用于业务逻辑的引擎。

<details><summary>Original English</summary>

Dec 2026: Exact “v3.” Another rewrite of Exact’s core was published on GitHub this month, in a separate Exact 3 [repository](https://github.com/expo/exact3/commits/main/?after=d5504d9b233c8f09f5cf0c66218affd4d017753a+69). It further improved engine performance, including implementing a JavaScript engine to replace [Hermes](https://github.com/meta/hermes), the engine used for business logic in Exact.

</details>

总的来说，Exact 在 9 月到 11 月之间被从头重写了一遍。仅在 11 月，Exact 仓库就有超过 5,000 次提交，其中大部分是由 Charlie 提交的。

<details><summary>Original English</summary>

In all, Exact was rewritten from scratch between September and November. The Exact repo had over 5,000 commits in November alone, mostly committed by Charlie.

</details>

### 文学编程（Literate programming）

Charlie 创建了一个名为[链接文学编程](https://github.com/ccheever/llp)（Linked Literate Programming，LLP）的框架，用于自主的 agent 编程，而不是通过提示词让 agent 逐个功能构建。通过 LLP，Charlie 在 Donald Knuth 1980 年代提出的“[文学编程](https://en.wikipedia.org/wiki/Literate_programming)”理念基础上进行了扩展。Knuth 最初的想法是，代码的组织和文档编写方式应该便于人类理解，而不是便于编译。

<details><summary>Original English</summary>

Charlie created a framework called [Linked Literate Programming](https://github.com/ccheever/llp) (LLP) for autonomous agentic programming, instead of prompting agents to build feature by feature. With LLP, Charlie built on Donald Knuth’s idea from the 1980s called ‘[literate programming](https://en.wikipedia.org/wiki/Literate_programming).’ Knuth’s original idea was that code should be organized and documented in a way that’s easy for humans to understand, not the way it’s easy to compile.

</details>

Knuth 的想法在 1980 年代有点笨拙，因为当时缺乏相应的开发工具。但在 Charlie 的项目中，它的时代似乎到来了，因为 agent 可以像人类一样阅读 LLP 文档并据此采取行动。LLP 可以从代码中链接，并且彼此关联，因此 agent 在开始工作之前不必阅读所有文档。

<details><summary>Original English</summary>

Knuth’s idea was a bit clunky in the 1980s because the development tooling didn’t exist back then. But now its time has seemingly arrived in Charlie’s project, as agents can read LLP docs as a human would and act on them. LLPs can be linked from the code and relate to each other, so that agents don’t have to read all the documentation before starting work.

</details>

例如，下面这个 LLP 是一份 [RFC](https://en.wikipedia.org/wiki/Request_for_Comments) 文档，描述了从用户报告中发现的具体 Windows 问题：

<details><summary>Original English</summary>

For example, the following LLP is an [RFC](https://en.wikipedia.org/wiki/Request_for_Comments) document describing specific Windows problems identified from user reports:

</details>

[![](https://substackcdn.com/image/fetch/$s_!UyNH!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1b58eb99-2787-4881-b293-e8859d03985a_885x852.png)](https://substackcdn.com/image/fetch/$s_!UyNH!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1b58eb99-2787-4881-b293-e8859d03985a_885x852.png)

Exact 中的一份 LLP 文档：[LLP 1197](https://github.com/expo/exact3/blob/main/llp/1197-the-windows-host-in-exact3.rfc.md)

<details><summary>Original English</summary>

An LLP document in Exact: [LLP 1197](https://github.com/expo/exact3/blob/main/llp/1197-the-windows-host-in-exact3.rfc.md)

</details>

注意它引用了其他 LLP 文档。例如，上述 RFC 是对 Exact 用户在 Windows 上注意到的问题进行研究后创建的。该文档还在 D1-D4（如上所示）中做出了一些架构决策，这些决策在源代码中被明确引用：

<details><summary>Original English</summary>

Notice that it references other LLP documents. For example, the RFC above was created as a result of research into problems Exact users noticed on Windows. The document also makes a few architectural decisions in D1-D4 (above) which are explicitly referenced in the source code:

</details>

[![](https://substackcdn.com/image/fetch/$s_!cKLa!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F84f21ce3-b036-485f-a228-0eb00a245b58_991x622.png)](https://substackcdn.com/image/fetch/$s_!cKLa!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F84f21ce3-b036-485f-a228-0eb00a245b58_991x622.png)

Exact 代码库的代码摘录，展示了代码中的 LLP 引用

<details><summary>Original English</summary>

Code excerpt from Exact codebase, showing LLP references in the code

</details>

如今，Exact 由大约 2,000 个交叉链接的 markdown 文件定义，并组织为以下几个类别：

<details><summary>Original English</summary>

Today, Exact is defined by roughly 2,000 cross-linked markdown files organized in a few categories:

</details>

研究笔记（Research notes）：记录 AI 对话和决策，以及基准测试（“我们在这台 iPad、这台 Android 手机和这台 Mac 上运行了它”）。[示例](https://github.com/expo/exact3/blob/main/llp/1197.000-what-windows-bugs-and-code-show.research.md)。

<details><summary>Original English</summary>

Research notes record AI conversations and decisions, plus benchmarks (”we ran it on this iPad, this Android phone and this Mac”). [Example](https://github.com/expo/exact3/blob/main/llp/1197.000-what-windows-bugs-and-code-show.research.md).

</details>

RFC：与 agent 共同迭代的设计提案。不同的模型可以审查它们，当实现遇到问题时会进行修订。[示例](https://github.com/expo/exact3/blob/main/llp/1197-the-windows-host-in-exact3.rfc.md)。

<details><summary>Original English</summary>

RFCs: design proposals that you iterate over with agents. Different models can review them and they are revised when implementation hits problems. [Example](https://github.com/expo/exact3/blob/main/llp/1197-the-windows-host-in-exact3.rfc.md).

</details>

规范（Specs）：agent 必须遵循的规则。规范通常是已接受 RFC 的子文档。[示例](https://github.com/expo/exact3/blob/c17aa213f/llp/1186.000-css-layout-specification.spec.md)。

<details><summary>Original English</summary>

Specs: rules that agents must follow. A spec will frequently be the child document of an accepted RFC. [Example](https://github.com/expo/exact3/blob/c17aa213f/llp/1186.000-css-layout-specification.spec.md).

</details>

解释文档（Explainers）：子系统或概念的教学材料。所有基于 LLP 的系统都从一份根解释文档开始。[示例。](https://github.com/expo/exact3/blob/c17aa213f/llp/0000-exact3.explainer.md)

<details><summary>Original English</summary>

Explainers: Teaching material for a subsystem or concept. All LLP-based systems start with a root explainer doc. [Example.](https://github.com/expo/exact3/blob/c17aa213f/llp/0000-exact3.explainer.md)

</details>

计划（Plans）：逐步实施计划。[示例](https://github.com/expo/exact3/blob/c17aa213f/llp/1177-exact3.rfc.md)。

<details><summary>Original English</summary>

Plans: step-by-step implementation plan. [Example](https://github.com/expo/exact3/blob/c17aa213f/llp/1177-exact3.rfc.md).

</details>

原则（Principles）：与特定系统无关的文档。原则涵盖了横切关注点或过去实验的背景信息。[示例](https://github.com/expo/exact3/blob/c17aa213f/llp/1206-exact3-values.principle.md)。

<details><summary>Original English</summary>

Principles: documentation that’s unrelated to a specific system. Principles cover context for cross-cutting concerns or past experiments. [Example](https://github.com/expo/exact3/blob/c17aa213f/llp/1206-exact3-values.principle.md).

</details>

LLP 支持将代码链接到 LLP、以及将 LLP 彼此链接的工具，这样 agent 可以在工作过程中按需发现文档，而不必预先将全部 2,000 份文档加载到上下文中。即使在 AI 出现之前，高效能的工程团队也[使用过 RFC 和规划文档](https://newsletter.pragmaticengineer.com/p/rfcs-and-design-docs)，它们与 LLP 文档非常相似。这些文档背后的原则是相同的，只不过这次是由 agent 来实现。

<details><summary>Original English</summary>

LLP supports tooling for linking code to LLPs, and LLPs to each other, so that agents can discover documentation as they go, without having to load all 2,000 into their context upfront. Even pre-AI, high-performing engineering teams [used RFC and planning docs](https://newsletter.pragmaticengineer.com/p/rfcs-and-design-docs) that were pretty similar to LLP documents. The principles behind these docs are the same, except this time they’re implemented by agents.

</details>

这些规范——即 LLP 文档——才是 Exact 真正的源代码！在 LLP 驱动的软件系统中，它们是生成应用的源头；正是借助 LLP，agent 才能在几个月内从头重写 Exact2。Charlie 对待 Exact 外部贡献的方式也说明了这一点：相比于由 agent 处理的 PR，他更喜欢描述清晰的问题（issue）和功能想法。

<details><summary>Original English</summary>

The specs – the LLP docs – are the actual source code of Exact! In an LLP-driven software system, they are the source from which the app is generated; it’s with LLPs that agents can rewrite Exact2 from scratch in a couple of months. How Charlie treats external contributions to Exact demonstrates this: he prefers well-described issues and feature ideas rather than PRs, which agents handle.

</details>

Charlie 告诉我们，在这样的设置下，agent 能完成的改动量大约是单个工程师的 100 倍。[Exact 仓库](http://github.com/expo/exact)在 11 月有 5,600 次提交，大约每天 180 次。其中 75% 来自单个工程师，即 Charlie 本人。

<details><summary>Original English</summary>

Agents can do~100x more changes within such a setup than a single engineer, Charlie told us. The [Exact repo](http://github.com/expo/exact) had 5,600 commits in November, circa 180 per day. Of those, 75% came from a single engineer, Charlie himself.

</details>

## 2. 跨六个平台开发一个框架（2. Developing a framework across six platforms）

Charlie 的 agent 运行在一个多样化的机器集群上：

<details><summary>Original English</summary>

Charlie’s agents run on a diverse fleet of machines:

</details>

Mac 机器（用于 Mac、iOS、Android 和 Web 平台）：2 台 Mac Studio、2 台 Mac Mini M5、2 台 Mac Mini M4、5 台 MacBook

<details><summary>Original English</summary>

Mac machines (for Mac, iOS, Android and web platforms): 2 Mac Studios, 2 Mac Mini M5s, 2 Mac Mini M4s, 5 MacBooks

</details>

Linux 机器（用于 Linux 和 Web 平台）：2 台 Linux 迷你主机、3 台位于德国 Hetzner 的远程 Linux 服务器

<details><summary>Original English</summary>

Linux machines (for Linux and web platforms): 2 Linux mini PCs, 3 remote Linux boxes in Germany from Hetzner

</details>

Windows 机器（用于 Windows 和 Web 平台）：3 台 Windows 机器

<details><summary>Original English</summary>

Windows machines (for Windows and web): 3 Windows machines

</details>

实体 iOS 和 Android 设备：几台 Mac 和 Windows 机器连接着 iPhone 或 Android 手机，使 agent 能够在真机上运行和调试应用。

<details><summary>Original English</summary>

Physical iOS and Android devices: Several Mac and Windows machines are hooked up to an iPhone or an Android phone, giving agents the capability of running and debugging the apps on the devices.

</details>

所有机器都通过 [Tailscale](https://tailscale.com/) 连接，并且可以彼此 SSH 登录。agent 通过 Dropbox 上共享的一个文件了解其他机器的情况，该文件列出了所有机器、它们的相对性能评分以及配置（内存、磁盘容量）。

<details><summary>Original English</summary>

All machines are connected via [Tailscale](https://tailscale.com/) and can SSH into each other. Agents are aware of other machines via a single file shared on Dropbox that lists all machines, their relative strength scores, and their capabilities (RAM, disk capacity).

</details>

这个集群特意保持多样化，因为 Exact 应用需要在所有操作系统和硬件上都运行良好。该集群覆盖了所有主流操作系统（iOS、Android、Windows、Mac、Linux）以及不同的性能级别。例如，集群中有一台 iPhone 12 和几台中端 Android 手机。

<details><summary>Original English</summary>

The fleet is deliberately diverse as Exact apps need to run well on all operating systems and hardware. The fleet covers all the high-profile operating systems (iOS, Android, Windows, Mac, Linux) and different performance levels. For example, there is an iPhone 12 and some mid-range Android phones in the fleet.

</details>

Charlie 通过在 GitHub 上名为 issues 的目录中组织的 markdown 文件来跟踪工作。当 agent 完成一项任务时，会将其移动到 closed 目录：

<details><summary>Original English</summary>

Charlie tracks work through issues organized as markdown files in a directory called issues on GitHub. When an agent finishes a task, it moves it to the closed directory:

</details>

[![](https://substackcdn.com/image/fetch/$s_!Yu_d!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6422509c-7433-4e69-afe8-f26f21bb62d7_590x576.png)](https://substackcdn.com/image/fetch/$s_!Yu_d!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6422509c-7433-4e69-afe8-f26f21bb62d7_590x576.png)

Exact 使用基于文件的 issue 来编排 agent

<details><summary>Original English</summary>

Exact uses file based issues to orchestrate agents

</details>

Charlie 使用多会话终端进行开发工作。最近他用的是 [Rex](https://www.superlogical.com/rex)，以前用的是 [cmux](https://cmux.com/) 和 [tmux](https://tmux.app/)。开发框架（harness）和模型的配置也相当多样：

<details><summary>Original English</summary>

Charlie does his development work using a multi-session terminal. These days it’s [Rex](https://www.superlogical.com/rex), and used to be [cmux](https://cmux.com/) and [tmux](https://tmux.app/)). The harness/model setup is also quite diverse:

</details>

编程 harness：使用了主流提供商的工具，包括 Claude Code、OpenAI Codex 和 Google 的 Antigravity CLI。

<details><summary>Original English</summary>

Coding harnesses: The mainstream providers are used, Claude Code, OpenAI Codex, and Google’s Antigravity CLI.

</details>

模型：Fable 5.2 或 Opus 5.5 是主要的编排器模型，负责将工作拆分为更小的子任务并选择合适的机器来运行。Codex 模型（GPT-Sol 6.2）负责编写代码，而 Codex 和第二个模型（Opus 或 Fable）负责审查，其中基础代码由两位“吹毛求疵的审查者”把关。Charlie 最近开始在 Antigravity 中使用 Neon 模型。

<details><summary>Original English</summary>

Models: Fable 5.2 or Opus 5.5 are the main orchestrator models, responsible for splitting work into smaller subtasks and picking the appropriate machine to run on. Codex models (GPT-Sol 6.2) write code, while Codex and a second model (Opus or Fable) do reviews with two “pedantic reviewers” for foundational code. Charlie started using Neon models with Antigravity recently.

</details>

机器负载均衡直接委托给 agent，只需告诉 agent：“如果你想的话，可以使用集群”。agent 会根据所需的能力通过 SSH 登录到选定的另一台机器。例如，在调试 Windows 桌面应用上的 bug 时，agent 会 SSH 登录到一台 Windows 机器并在那里运行工作。

<details><summary>Original English</summary>

Machine load balancing is delegated directly to agents by simply telling the agent: “use the fleet if you want”. Agents will SSH into another machine chosen according to the required capability. For example, when debugging a bug on a Windows desktop app, the agent will SSH into a Windows machine and run the work there.

</details>

agent 非常擅长选择合适的机器、检查负载，并在所选机器过载时切换到另一台。例如，如果 agent 想运行性能基准测试，它需要机器处于空闲状态，因为其他并发任务会导致性能指标产生误导。

<details><summary>Original English</summary>

Agents are fairly good at picking the appropriate machine, checking the load, and moving to another if the selected one is overloaded. For example, if an agent wants to run a performance benchmark, it needs the machine to be idle because other concurrent tasks would render the performance metric misleading.

</details>

[![](https://substackcdn.com/image/fetch/$s_!hnxD!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa37cc501-2d5d-4d07-8352-1be4966b22cc_2048x1372.png)](https://substackcdn.com/image/fetch/$s_!hnxD!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa37cc501-2d5d-4d07-8352-1be4966b22cc_2048x1372.png)

Charlie 通过 SSH 登录到不同的机器并直接在那里运行 agent 来构建 Exact

<details><summary>Original English</summary>

Charlie builds Exact by SSHing into different machines and running agents there directly

</details>

大多数开发工作开始于 Charlie SSH 登录到集群中的某台机器，然后让 agent 去处理 GitHub 上的某个 issue 或规范。自从早期采用者开始通过 GitHub issue 提交反馈以来，agent 现在正在 24/7 全天候修复报告的问题。

<details><summary>Original English</summary>

Most development work starts with Charlie SSHing into a machine in the fleet and pointing an agent to an issue or spec on GitHub. Since early adopters started posting feedback via GitHub issues, agents are now fixing reported issues, 24/7.

</details>

Charlie 的 agent 设置很简单，使用的都是基础工具。到目前为止，优先级一直是构建 Exact，他计划随着 Exact 协作者人数的增加，在工具链上投入更多。例如，在 Expo，他们使用 Linear 进行协调，但对于 Exact，Charlie 认为连 Linear 都显得多余了，于是把任务直接保存在 GitHub 的文件里。同样，正如上文提到的，他最近开始尝试 [Rex](https://www.superlogical.com/rex) 和 [T3Code](https://t3.codes/)，此前一直使用 [cmux](https://cmux.com/) + [tmux](https://tmux.app/)。他说：

<details><summary>Original English</summary>

Charlie’s agentic setup is simple and employs basic tooling. So far, the priority has been building Exact, and he plans to invest more in tooling as the number of Exact collaborators grows. For example, at Expo, they use Linear for coordination, but with Exact, Charlie decided even that is overkill, and so keeps tasks in files on GitHub. Similarly, he recently started experimenting with [Rex](https://www.superlogical.com/rex) and [T3Code](https://t3.codes/), having previously used [cmux](https://cmux.com/) + [tmux](https://tmux.app/), as mentioned above. He says:

</details>

> “我觉得我的配置对我来说很管用，但绝对不是最优的。我把大部分时间和精力都花在了做产品上，而不是优化配置。如果过段时间有空，我可能会花几天时间专门打造一套非常棒的配置。”

<details><summary>Original English</summary>

> “I think my setup works for me but is definitely suboptimal. I’ve been putting most of my time and energy into making products rather than optimizing my setup. If I get a break in a bit, I’ll probably take a few days to just try to create a really great setup.”

</details>

## 3. 跨平台框架的性能损耗是否已经消失？（3. Is the performance penalty gone for cross-platform frameworks?）

上个月初，Charlie [宣布](https://x.com/ccheever/status/2119764254861726148)他正在开发 Exact——一个对 agent 友好、注重性能的 React Native 替代框架。他将 Exact 的网页加载性能与原生 Web 框架（React、Svelte）以及 iOS 上的原生 UI 框架进行了基准测试（详见[完整视频](https://x.com/ccheever/status/2119764254861726148/video/1)：）

<details><summary>Original English</summary>

Early last month, Charlie [announced](https://x.com/ccheever/status/2119764254861726148) he was working on Exact, an agent-friendly React Native replacement framework, focused on performance. He benchmarked Exact’s web page loading performance against native web frameworks (React, Svelte), and native UI ones on iOS (see [the full video](https://x.com/ccheever/status/2119764254861726148/video/1):)

</details>

上述基准测试使用三个关键指标来衡量滚动流畅度：

<details><summary>Original English</summary>

The benchmark above measures scrolling smoothness using three key metrics:

</details>

[![](https://substackcdn.com/image/fetch/$s_!zW8U!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F51bf0adb-1846-4925-b074-e48b96d4e566_1233x658.png)](https://substackcdn.com/image/fetch/$s_!zW8U!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F51bf0adb-1846-4925-b074-e48b96d4e566_1233x658.png)

UIKit、SwiftUI 和 Exact 之间的滚动流畅度对比。

<details><summary>Original English</summary>

Scrolling smoothness comparison across UIKit, SwiftUI, and Exact.

</details>

这些指标包括：

<details><summary>Original English</summary>

The metrics:

</details>

FPS（每秒帧数）：显示平均帧渲染速率。FPS 越高，滚动越流畅。

<details><summary>Original English</summary>

FPS (Frames Per Second): Shows average frame rendering rate. Higher FPS means smoother scrolling.

</details>

延迟帧数/秒（Late frames/sec）：每秒有多少帧未能按时准备好渲染。发生这种情况时，会重新显示上一帧。如果这种情况经常发生，用户就会感到画面卡顿。

<details><summary>Original English</summary>

Late frames/sec: how many frames per second aren’t ready to be rendered on time. When this happens, the previous frame is reshown. If this happens often, users experience screen stutter.

</details>

最差帧耗时/毫秒（Worst frame time/ms）：渲染最差那一帧所花费的时间。它显示了最严重的画面卡顿有多[糟糕。](http://was.if/)在 120 FPS 下，平均每帧渲染耗时约 8 毫秒（1000 毫秒 / 120 FPS）。如果最差的一帧花了 95 毫秒才渲染完，那就意味着渲染丢了约 12 帧（95/8）。

<details><summary>Original English</summary>

Worst frame time/ms: how long it took to render the worst frame. It shows how bad the worst screen stutter [is.](http://was.if/) At 120 FPS, the average frame takes ~8ms to render (1000 ms / 120 FPS). If the worst frame takes 95ms to render, that means rendering missed ~12 frames (95/8).

</details>

根据基准测试，Exact 比 SwiftUI 更快，在性能方面几乎与 UIKit 相同。如今，SwiftUI 是大多数开发者首选的 iOS 原生 UI 框架，尽管它比“上一代”iOS UI 工具包 UIKit 慢。在 Charlie 测量的大多数领域中，Exact 都决定性地快于 SwiftUI，并且与 UIKit 的性能不相上下。Android 上的数据也很相似：Exact 的速度与目前 Android 上最流行的 UI 框架 Jetpack Compose 相当。

<details><summary>Original English</summary>

Exact is faster than SwiftUI and nearly identical to UIKit in performance terms, based on benchmarks. These days, SwiftUI is the preferred iOS-native UI framework of most devs, even though it’s slower than UIKit, the “last-gen” iOS UI kit. Exact is decisively faster than SwiftUI and on a par with UIKit’s performance in most areas which Charlie measured. The numbers on Android are similar: Exact is comparably fast to Jetpack Compose, currently the most popular UI framework on Android.

</details>

### 跨平台框架仍然必然性能不佳吗？（Do cross-platform frameworks still need subpar performance?）

让我们把 Exact 的性能声明放到更广泛的背景中来看。我们[此前](https://newsletter.pragmaticengineer.com/p/cross-platform-mobile-development?utm_source=publication-search)探讨过不同跨平台框架的利弊，长期以来，团队选择使用跨平台框架主要出于两个原因：

<details><summary>Original English</summary>

Let’s place Exact’s performance claims in wider context. We [previously](https://newsletter.pragmaticengineer.com/p/cross-platform-mobile-development?utm_source=publication-search) covered the pros and cons of different cross-platform frameworks, and over time, teams have chosen to work with cross-platform frameworks for two reasons:

</details>

一致性：有了跨平台框架，团队只需维护一个覆盖所有平台的代码库。引入变更、查找和修复 bug 以及提升性能都在这一个代码库中进行。

<details><summary>Original English</summary>

Consistency: with a cross-platform framework, teams had a single codebase covering all platforms. A single codebase was a place to introduce changes, find and fix bugs, and improve performance.

</details>

效率：只需学习一门语言和一个框架，团队规模可以更小。单个工程师就可以负责跨多个平台的功能。

<details><summary>Original English</summary>

Efficiency: Teams could be smaller with a single language and framework to learn. A single engineer could own a feature across multiple platforms.

</details>

使用跨平台框架的主要缺点一直是性能。跨平台代码通常运行在解释器上，并通过跨平台运行时组件绑定到原生 UI。解释器和跨平台运行时增加了原生应用没有的额外系统负载，因此跨平台应用通常比同等的原生应用慢。基于跨平台框架构建应用的团队是在用性能换取一致性和效率。

<details><summary>Original English</summary>

The main drawback of using cross-platform frameworks has always been performance. Cross-platform code typically runs on an interpreter and binds to the native UI through the cross-platform runtime component. The interpreter and cross-platform runtime add extra system load that native apps don’t have, so cross-platform apps have often been slower than equivalent native apps. Teams building on cross-platform apps traded performance for consistency and efficiency.

</details>

但有了编程 agent，这种性能上的权衡不再需要被接受：

<details><summary>Original English</summary>

But this performance tradeoff no longer needs to be accepted with coding agents:

</details>

编程 agent 可以跨多个代码库对比和实现功能，这使得一致性方面的论据变弱了。

<details><summary>Original English</summary>

Coding agents can compare and implement features across multiple codebases, making the consistency argument weaker.

</details>

agent 让单个工程师的生产力大大提高，以至于单一代码库带来的效率优势变得微不足道。

<details><summary>Original English</summary>

Agents make individual engineers so much more productive that the efficiency benefits of a single codebase are marginal.

</details>

如今，许多公司正在探索全面转向原生开发，正如我们最近在 [Shopify 的案例](https://newsletter.pragmaticengineer.com/p/shopify-native-mobile)中报道的那样。该公司曾是 React Native 的重度用户，但最近决定转回原生，因为 AI 擅长编写原生代码。

<details><summary>Original English</summary>

These days, many companies are exploring the switch to full native, as we recently [covered at Shopify](https://newsletter.pragmaticengineer.com/p/shopify-native-mobile). The company was a big React Native user, but recently decided to switch back to native because AI is good at writing native code.

</details>

Exact 旨在兼得两者之长：单一代码库的应用，同时在所有平台上拥有原生性能。团队仍然可以拥有一个单一的跨平台代码库，同时实现与原生应用相同的性能。Exact 通过引入 Charlie 创建的一门名为 [Contract](https://exact.expo.dev/docs/learn/contract-for-humans) 的新编程语言来实现这一点。借助它，Exact 应用可以用同一种语言描述 UI、数据模型和应用数据流。

<details><summary>Original English</summary>

Exact is aiming for the best of both worlds: single-codebase applications with native performance on all platforms. Teams can still have a single, cross-platform codebase, while achieving the same performance as native apps. Exact does this by introducing a new coding language called [Contract](https://exact.expo.dev/docs/learn/contract-for-humans), which Charlie created. With this, Exact apps describe the UI, the data model, and application data flows in the same language.

</details>

### Exact 恰好解决了 Expo 的性能痛点（Exact happens to address Expo’s performance frustrations）

Charlie 处于构建 Exact 的绝佳位置，因为他花了十多年时间打造 Expo——一个流行的 React Native SDK 和开发者工具链。Expo SDK 抽象了常见功能，如应用路由以及相机、通知、传感器等手机能力。此外，Expo 云服务让 Expo 能够掌控完整的开发旅程；开发者不再需要进入 Xcode 或 Android Studio 来合并生成的代码库。此外，Expo 云服务还提供对模拟器的统一访问以供调试。

<details><summary>Original English</summary>

Charlie is in an excellent position to build Exact because he has spent more than a decade building Expo, a popular SDK and developer toolchain for React Native. Expo SDK abstracts away common functionality like app routing and phone capabilities like camera, notifications, sensors, etc. Additionally, Expo Cloud services allow Expo to own the full developer journey; devs no longer have to go into Xcode or Android Studio to merge their generated codebase. Additionally, Expo Cloud provides unified access to simulators for debugging.

</details>

我们曾发布过[一篇关于 Expo 的深度解析](https://newsletter.pragmaticengineer.com/p/expo)。以下是它在典型跨平台开发技术栈中所扮演角色的回顾：

<details><summary>Original English</summary>

We published [a deepdive on Expo](https://newsletter.pragmaticengineer.com/p/expo). Below is a refresher of the role it plays in a typical cross-platform development stack:

</details>

[![](https://substackcdn.com/image/fetch/$s_!A-bV!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F20393963-abab-4eaa-a748-5c89177835bf_599x469.png)](https://substackcdn.com/image/fetch/$s_!A-bV!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F20393963-abab-4eaa-a748-5c89177835bf_599x469.png)

典型 Expo 应用的技术栈

<details><summary>Original English</summary>

Tech stack of a typical Expo app

</details>

通过 Exact，Expo 旨在“掌控”整个技术栈并优化端到端性能。很方便的是，Exact 从第一天起就内置了对 Expo 云服务的原生支持——这有助于支持这个新框架背后的商业模式，并提供了 Expo 开发者已经在使用的开发工具。

<details><summary>Original English</summary>

With Exact, Expo is aiming to “own” the whole stack and optimize end-to-end performance. Conveniently, Exact is built to work natively with the Expo cloud services from day one – which helps with the business model behind this new framework, and offers the developer tools that Expo devs already use.

</details>

## 4. 跨平台框架的原生性能（4. Native performance from a cross-platform framework）

那么，作为一个平台无关的框架，Exact 是如何实现原生级别性能的呢？答案是运行原生编译的代码。为了能够静态编译所有应用工作流，Exact 需要在编译时了解所有组件依赖关系。通过 Contract，应用开发者可以描述：

<details><summary>Original English</summary>

So, how does Exact achieve native-level performance when it’s a platform agnostic framework? The answer is by running natively compiled code. To be able to statically compile all application workflows, Exact needs to know all component dependencies at compile time. With Contract, application developers describe:

</details>

用户界面

<details><summary>Original English</summary>

The UI

</details>

应用状态

<details><summary>Original English</summary>

Application state

</details>

应用操作

<details><summary>Original English</summary>

Application actions

</details>

基础业务逻辑

<details><summary>Original English</summary>

Basic business logic

</details>

借助 Contract，编译器在编译时就知道了 UI 和所有上游依赖关系。运行时只执行必要的 UI 和数据变更。而在 React Native 中，运行时需要维护两份组件树副本，在其中一份上执行变更，然后对比两份组件树以了解发生了什么变化。Exact 在运行时跳过了重新渲染和树比对（tree diffing）的工作，因为它从编译器那里就已经知道了 UI 的各个部分读取了哪些状态。

<details><summary>Original English</summary>

With Contract, the compiler knows the UI and all upstream dependencies at compile time. The runtime only executes the required UI and data changes. With React Native, the runtime maintains two copies of the component tree, executes changes on one copy, and compares both component trees to understand what changed. Exact skips the re-rendering and tree diffing work at runtime because it knows from the compiler which state is read by all parts of the UI.

</details>

Contract 还可以链接自定义的 Rust 或 TypeScript（TS）代码。这在实现复杂业务逻辑或使用 npm 包、Rust crate 等外部库时非常有用。让我们仔细看看构建时和运行时组件在 Exact 中是如何交互的：

<details><summary>Original English</summary>

Contract can also link custom Rust or TypeScript (TS) code. This is useful when implementing complex business logic or using external libraries like npm packages or Rust crates. Let’s take a closer look at how build and run time components interact in Exact:

</details>

[![](https://substackcdn.com/image/fetch/$s_!Egat!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe44f2c68-04c2-4aa9-9af4-0b4691969793_695x734.png)](https://substackcdn.com/image/fetch/$s_!Egat!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe44f2c68-04c2-4aa9-9af4-0b4691969793_695x734.png)

Exact 应用的生命周期：构建、运行时与操作系统集成

<details><summary>Original English</summary>

Lifecycle of an Exact app: build, runtime, and the operating system integration

</details>

它的工作原理如下：

<details><summary>Original English</summary>

Here’s how it works:

</details>

这篇文章仅供付费订阅者阅读

<details><summary>Original English</summary>

This post is for paid subscribers

</details>