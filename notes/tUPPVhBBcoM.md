---
author: AI Engineer
date: '2026-09-27'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=tUPPVhBBcoM
speaker: AI Engineer
tags:
  - ai-agent
  - software-factory
  - open-source
  - automation
  - software-engineering
title: Zach Lloyd 演讲：软件工厂与 AI 驱动的开发自动化
summary: 前 Google 工程师 Zach Lloyd 提出软件工程正演变为“软件工厂”，通过 AI agent 实现从分诊、规格说明、实现到监控的闭环自动化。他主张通过开源构建生态，并强调人类在产品直觉和关键节点上的不可替代性。
insight: ''
draft: true
series: ''
category: ai-application
area: tech-engineering
project: []
people:
  - Zach Lloyd
companies_orgs:
  - Google
  - Warp
products_models:
  - Warp
  - Claude Code
  - Cursor
  - Copilot
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
好的，大家好。很高兴来到这里。我叫 Zach Lloyd。今天我想聊聊能够自我改进的软件工厂、新的开源模式，以及我认为软件开发正在发生的变化。

<details><summary>Original English</summary>

Okay. Hello, everyone. I'm excited to be here. My name is Zach Lloyd. Today, I'm going to be talking about self-improving software factories, the new open-source model, and basically what I think is happening to development.

</details>

首先简单介绍一下我自己。我曾是 Google 的首席工程师，负责领导 Google Docs 套件的工程团队。我做工程师已经超过 20 年了，时间很长。我现在依然经常发布代码，但在过去六个月里，我一行代码也没写过。我是一家叫 Warp 的公司的创始人。

<details><summary>Original English</summary>

A little bit about me, just to begin. So, I am a former principal engineer from Google, lead lead engineering on the Google Docs suite. I've been an engineer now for over 20 years, long time. I am still shipping frequently, but I haven't written a line of code in the last six months. And I'm the founder of a company called Warp.

</details>

如果大家不太了解 Warp，它是一个开源的 agent 开发环境。你们可能知道我们是做终端的，公司确实是从那起家的。我们本质上是一个内置了 agent 的终端。几个月前我们把它开源了，稍后我会聊聊那段经历以及背后的动机。

<details><summary>Original English</summary>

Warp, if you're not familiar, is an open-source agentic development environment. You may know us as a terminal. That is how the company started. We're basically a terminal that has agents built in. We open sourced it a couple months ago, and I'm going to talk a little bit about that experience and the motivation for it.

</details>

这是一个很受欢迎的开源项目，GitHub 上有超过 60,000 颗星。已经有几百位贡献者参与其中，有超过 800,000 名活跃开发者在使用 Warp。如今，我们越来越不只关注终端和交互式开发，而是更多关注如何让开发自动化。我今天主要就讲这个。

<details><summary>Original English</summary>

It's popular open-source project over 60,000 GitHub stars. We've had a couple hundred people contributing. We have over 800,000 active developers who are using Warp, and increasingly, we are focused not just on the terminal aspect and the interactive aspect of development, but more so on how do you automate development. I'm going to talk mostly about that.

</details>

所以我的核心观点是，软件工程这门学科正在变成更像是工厂工程的东西，我待会儿会解释这是什么意思。大家先记着这个观点，这就是我认为将会发生的事情。

<details><summary>Original English</summary>

So, the thesis that I have is that the discipline of software engineering is going to become something more like factory engineering, and I'll explain what I mean by this in a minute. But just keep that in mind. That's that's what I think is going to happen.

</details>

回头看过去几年的开发方式，变化真的大到离谱。我们从聊天和 AI 自动补全、Cursor、Copilot 的世界，走到了现在的阶段——我认为主要是交互式 agent。你坐在电脑前，告诉 Claude Code 去做什么，告诉 Warp 去做什么。我认为在未来六个月到一年里——具体速度很难预测——我们会大幅迈向一个自动化的世界。

<details><summary>Original English</summary>

If you look at development over the past couple years, it's I mean, it's just crazy how it's changed. We've gone from a world of chat and AI autocomplete, cursor copilot, to the phase that we're in now, which I consider to be mostly interactive agents. So, you're sort of sitting at your computer and you are telling Cloud Code to do something. You're telling Warp to do something, and I believe what's going to happen over the next six months, a year—hard to predict the pace—is that we're going to move much more towards a world of automation.

</details>

不过在正式展开之前，先快速举手调查一下：在座有多少人在用 agent 构建东西？百分之百，非常合理。

<details><summary>Original English</summary>

But before I get into that, just quick show of hands: How many folks in here are building with agents? Every 100% makes sense.

</details>

有多少人通常会同时用多个 agent 来构建？同样，几乎所有人。

<details><summary>Original English</summary>

How many How many folks are building, typically, with multiple agents at one time? So, again, almost everyone.

</details>

有多少人现在正在跑着 agent？我不会介意的，我自己也会。好，完全没关系，换我也会这么干。

<details><summary>Original English</summary>

How many people are running an agent right now? I'm not offended. I would. Okay, that's totally cool. I would be doing it too.

</details>

好奇问一下，有多少人是在云端运行 agent 的？看起来不到一半，但已经相当可观了。

<details><summary>Original English</summary>

How many folks are running agents in the cloud? Out of curiosity. So that looks like less than half, but still significant.

</details>

又有多少人在内部搭建了一套系统，用来自动化整个软件开发生命周期？包括分诊、写规格说明、实现、评审这些所有环节。我看到有人举手了，确实有一些人在这么做。

<details><summary>Original English</summary>

And how many folks have have set up a system internally to automate the whole software development lifecycle? So everything from like triaging, specing, implementing, reviewing. So I see some hands. So some people are doing this.

</details>

### 软件开发生命周期的闭环

这就是接下来会发生的事情。我相信，每个有一定规模的项目，都会有类似的东西，它看起来会像这样一个大闭环。现在大家都在谈闭环，闭环其实没那么复杂。这个闭环上写着“云端软件工厂”，但其实直接写成“软件开发生命周期”也行，是一回事。简单走一遍这个闭环：想法从顶部进来。

<details><summary>Original English</summary>

So this is what's going to happen. Every project of significant size, I believe, is going to have something like this, and it's going to look kind of like this big loop. And everyone is talking about loops. There's nothing that complicated about loops. This loop says a cloud software factory. This loop could literally just say like the software development lifecycle. It's the same thing, but just to go through this loop, it's like ideas are going to come in at the top.

</details>

agent 会先做分诊。如果事情比较复杂，它们会写一份规格说明。图上这些蓝色的小方块，就是人类介入的地方。人类会评审这份规格说明。

<details><summary>Original English</summary>

Agents are going to do triage. If something is complicated, they will write a spec. These little blue boxes are where humans step in. Humans will review the spec.

</details>

然后 agent 负责实现。人类和 agent 一起评审代码。agent 进行验证，人类评审产品。然后发布、监控，周而复始地转下去。

<details><summary>Original English</summary>

Agents will do the implementation. A human and agent review the code. Agents will verify. Human will review the product. You ship, and then you monitor, and round and round you go.

</details>

无论好坏，我认为这就是软件开发最终会变成的样子。所以我再重复一遍我的观点：如果软件工程将变成这样，那么软件工程师最终就会成为搭建和管理这些工厂的人。

<details><summary>Original English</summary>

And this is what software development, for better or worse, I think is going to end up looking like. So I repeat the thesis, which is that if this is what software engineering is going to look like, software engineers are going to be the ones who end up building and managing these factories.

</details>

### 开源与公开构建软件工厂

我在开头承诺过，演讲标题里也写了要聊开源，所以我想花几分钟说说这个，稍微跑个题。我提到开源，是因为 Warp 开源的一个主要原因，就是为了建一座公开的工厂。这张图是我们做的一个网站，叫 Build Warp Dev，上面展示了所有流经我们系统的 issue，它们处于什么状态，有哪些 agent 在处理，有哪些贡献者在跟进。它有点像一个规模化的原型工厂。现在运行得还不是非常完美，但确实在跑着，而我们开源的目的之一，就是想把它建起来。

<details><summary>Original English</summary>

Now, I promised at the beginning, and I put in the title of the talk that I was going to talk about open source, and so I want to do that for a few minutes. I'm going to take a quick digression. I bring up open source because one of the main reasons that Warp open sourced was to build build a public factory, and so this is a picture of this website we've built called Build Warp Dev, which shows all of the issues that are flowing through our system and what state they're in, what agents are working on them, what contributors are working on them, and it's kind of like a proto factory done at scale. It's not working perfectly, but it is working, and one of the reasons we open source was to try to build this.

</details>

从更宽泛的角度看，我觉得在 agent 开发时代聊聊开源也很有意思。这是一张很蠢的图，但你一看就懂：构建软件的成本正在大幅下降。随之而来的一个推论是，克隆软件变得轻而易举。所以如果你做的是软件生意——不知道在座有多少人本身就在做软件生意——如果构建软件几乎免费，那你就很难做成一门软件生意，很难获取价值，尤其是竞争对手随时可以克隆你的时候。

<details><summary>Original English</summary>

Just in general, I think it's interesting to talk about open source in the time of agentic development. This is a really stupid graph, but it's like it just you get it. It's like it's becoming much cheaper to build software. A corollary of that is that it's becoming trivial to clone software, and so if you are in the software business, I don't know how many folks in this room are in the software business per se, but it's very hard to build a software business if it's free to build software. It's hard to capture the value, especially if a competitor can clone.

</details>

所以，我给在座各位最大的建议或者诀窍就是：第一件事应该是给你的代码申请专利。开玩笑的，纯粹是笑话，千万别这么干。

<details><summary>Original English</summary>

And so, my big takeaway or a big tip for everyone in here is that the first thing you should do is patent your code. I'm kidding. Don't just it's a complete joke. Don't don't do this.

</details>

我的第一条建议显然是，你必须有一个好产品。这一直都是前提，但我想说，光有好产品可能从来都不够。而现在比以往任何时候都更是如此：如果你以为靠做出并发布一个好产品就能成就一门伟大的软件生意，你大概率会失败。

<details><summary>Original English</summary>

My My first tip is obviously you need to have a great product. This has always been the case, but I would say a great product probably was never enough. But even now, more than ever, if you think that you're going to build a great software business just by building and shipping a great product, you're probably not going to succeed.

</details>

你需要产品之外的优势，这些优势可能是分发渠道、生态系统，也可能是强大的品牌或数据护城河，或者你有充足的资本。但如果你是一家创业公司——我来自创业圈——你根本没有这些优势，却依然想要突围。我建议的方式之一，就是公开构建。

<details><summary>Original English</summary>

You need advantages beyond the product, and so those advantages could look like distribution, ecosystem. It could be that you have a great brand or a data moat. You might have capital, but if you're a startup, again, I'm coming from the startup world here, you just don't have these advantages, and so you you still want to break through. And one of the ways that I suggest doing this is by building in the open.

</details>

先说清楚，Warp 闭源做了五年，才迈出公开构建这一步，待会儿我会解释原因。但如果你公开构建，它有助于建立生态系统，能让你从在 Hacker News 上人人喊打变成至少能被容忍，能擦亮你的品牌，还能建立社区，好处很多。

<details><summary>Original English</summary>

And so, to be clear, it took Warp five years of building closed to sort of make the leap into building in the open, and I'll explain why. But if you build in the open, it helps build your ecosystem. It can take you from being like hated on Hacker News to like tolerated. It can burnish your brand. It creates community, and so there's all these advantages to it.

</details>

而且，我觉得传统上让人头疼的一些问题，现在已经可以管理起来了。传统上开源的痛点，比如你会收到大量充满噪声的 issue，收到敷衍潦草的 PR，掉进代码评审地狱，还要花大量时间验证改动。所以我绕了这么大一圈想说的解决方案是：至少对 Warp 而言，最终让我们下定决心开源的原因，是我们围绕开源项目的管理，搭建了一整套自动化流程——说白了，就是一座软件工厂。

<details><summary>Original English</summary>

And some of the things that I think have traditionally been a pain can now be managed. And so, like the traditional, you know, pain of open source might be something like you get a lot of noisy issues, you get sloppy PRs, you can end up in code review hell, you can end up having to spend a lot of time verifying changes, and so the solution, so kind of a long-winded way of getting to this, for open source or at least for Warp in the case of open source, the thing that made us finally decide to do this was that we built a whole set of automations, really a software factory around managing the open source project.

</details>

就像我刚才说的，我认为这就是未来的样子。接下来我想再往深里挖一点，讲点更偏技术的内容，给那些想为自己的项目搭建类似东西的人参考。

<details><summary>Original English</summary>

And so, like I said, this is what I think the future is going to look like. I'm going to drill into it a bit just to get a little bit more technical for folks who want to try to build something like this for their own projects.

</details>

### 软件工厂的核心组件与流程

那么，一座高效的软件工厂包含哪些组件？起步其实没那么复杂。从宏观上看，你需要一套自动化流程，需要一种提供上下文和技能的方式，需要一种在合适的时候让人类介入的机制——比如当工厂里的某个环节卡住的时候——还有一个非常关键的东西，就是你需要某种自我改进的能力。你可以把它理解成闭环。

<details><summary>Original English</summary>

So, what are the components of an effective software factory? It's really not that complicated to start, or at a high level, you need a set of automations. You need a way of providing context and skills. You need a way of bringing humans in at the correct time to sort of like when things get stuck on the factory, and then a really important thing is you need some set of self-improvement capabilities. So, think of this as loops.

</details>

如果在开源世界里把它做好，你就能看到这样一种局面：agent 在帮贡献者贡献代码，也在帮维护者维护项目。而且我想强调，这并不是开源独有的东西。我认为每个有一定规模的项目都能从这种方法中受益。我预测，每家公司、每个开源项目，未来都会以软件工厂为核心，就像当年 CI/CD 变成“那当然得有”的东西一样——大概是十年前的事吧。

<details><summary>Original English</summary>

And if you do this right in the open source world, you can get a you know world where agents are helping contributors contribute. They're helping maintainers maintain. And I want to emphasize: there's nothing special about open source here. I think every sizable project can benefit from this approach, and I I predict that every every company, every open source project will have at its core a software factory, kind of like the way that CICD became just like oh, of course you have that. Maybe I don't know when that happened ten years ago.

</details>

我们稍微逛一下工厂车间。这张图你们不用细看，内容太多了。这页幻灯片的目的不是让你们读懂这个工作流，而是想说明，工厂车间本质上就是一张由步骤组成的图，你在上面定义：我的产品的软件是怎么构建出来的？每个产品看起来都大同小异。东西进来，往前流转，在某些节点卡住。我们退一步从宏观上看。

<details><summary>Original English</summary>

Let's tour the the factory floor for a second here. So, you're not going to look at this. This is too much. The the point of this slide is not to have you read the workflow. It's that the factory floor is basically a graph of steps where you are defining like okay, how does software get built for my product? And it looks pretty similar for every product. Things come in, they flow through, they get stuck at certain points, and you know, broadly speaking, just to back out a second.

</details>

首先是输入。输入其实就是想法，可能来自你的团队，也可能来自你的用户。输入本身往往通过某些特定的渠道进来，比如任务追踪工具是最常见的，还有 Slack、Teams 这类沟通渠道；也可能直接来自你的终端或 IDE，或者来自监控系统。总之，会有这么一组输入源，把工作带进工厂。

<details><summary>Original English</summary>

So, there's the inputs. The inputs are really ideas. The inputs could be coming from your team. They could be coming from your users. The inputs themselves tend to come in through certain channels that you should think about as like your task tracker is an obvious one or Slack, your teams, like your communication channels. It could come directly from like your terminal or IDE. They could come from your monitoring systems, but there's some set of inputs that bring work into the factory.

</details>

接下来是分诊。这是非常关键的一步。我再把它简化得非常直白：你需要一个 agent，在 issue 进来时查看它，然后判断，如果这个问题简单又明确，就直接去实现它。这就是你真正启动一座工厂的方式。

<details><summary>Original English</summary>

There's triage. This is a really important step. So, again, I boil it down to something very simple, but like you want an agent that is looking at issues as they come in and just saying, you know, if this is easy and this is unambiguous, just implement it. And this is how you can actually get going with a factory.

</details>

如果一个 issue 很难，我建议让一个 agent 去写规格说明。在座有多少人在用规格说明驱动开发？举个手。有人在这么做。好，这有很多种做法，但我认为它非常有效。我们在 Warp 的做法是——我也推荐这么做——让 agent 写两份东西：一份叫产品规格说明，一份叫技术规格说明。产品规格说明描述你要构建的产品不变量，技术规格说明描述代码的架构和形态。

<details><summary>Original English</summary>

If an issue is hard, I recommend having an agent that produces specs. Folks in here using spec-driven development, show hands. People follow this. Okay, you can do this many different ways, but I think it's very effective. The way that we do it at Warp that I recommend is having an agent write what we call a product spec and a tech spec. Product spec describes the product invariants that you're building towards. Tech spec describes the architecture and the shape of the code.

</details>

然后你有一个实现 agent。它本质上是一个运行在云端某个地方的编程 agent，用来生成 diff。这一步你可以用各种各样的编程 agent。

<details><summary>Original English</summary>

Then you have an implementation agent. This is basically a coding agent that runs somewhere in the cloud. It makes a diff. You can use all sorts of coding agents for this.

</details>

接着是评审。这在很多方面是最痛苦的部分，我想大家对评审 agent 产出的垃圾代码都已经有点厌倦了。我的建议是先让 agent 做代码评审，随着时间推移，这会变成一个风险管理练习——判断什么时候需要让人类介入做代码评审，但你一定要在这里保留人类可以介入的环节。

<details><summary>Original English</summary>

You have review. This is in many ways the most painful part. Like I expect that people are a little bit tired of reviewing agentic slop. I would have an agent to code review first, and then it becomes over time like a risk management exercise of like when do you bring in humans to do code review, but you want to have a step in here where humans can do it.

</details>

对某些类型的应用来说，验证是非常重要的一步。这包括像 computer use 这样的手段。如果你在构建某种 UI，就让电脑实际去使用 agent 写出来的代码，并生成视频和截图。CI/CD 当然也还要用。再往后是监控，所以工厂里的 agent 不能在代码发布后就停下来，它们应该观察已经发布的东西：是不是崩溃了？有没有人在用？然后周而复始，因为你要把监控这一步的输出再喂回到工厂的顶部。

<details><summary>Original English</summary>

This is a very important step for certain types of apps, the verification step. So this would be things like computer use. If you're building a sort of UI, having the computer actually use the code that the agent produced and producing videos and screenshots, CICD still use it, obviously, and then monitoring so agents don't stop in your factory when code is shipped. They should observe what's been shipped. Is it crashing? Is it being used? And round and round you go because you take the output of this monitoring step and you feed it back into the top of the factory.

</details>

现在你也可以尝试自己去建这一套。我之前去听了朋友 Adam 的一场演讲，Uber 就在内部建了一个这样的版本，相当酷。但我觉得对大多数机构来说，这要看你处在什么阶段。搭一个简单版本很容易，但要建一个真正能规模化运行的东西，你大概还是应该专注于自己的产品，而不是去搭这种基础设施，因为你最终会需要一大堆东西。同样，这张图不用读，只是想说明东西确实很多。

<details><summary>Original English</summary>

Now you could try and build this, and I went to a talk earlier that my friend Adam gave where Uber has built an internal version of this, and it's pretty cool. I would say for most, you know, most organizations, it really depends where you are. You'll be able to build a simple version of this easily, but to build a thing that actually scales is probably like you should probably be focusing on your own product, not building this infrastructure because there's a lot of stuff that you end up wanting. You're not again not supposed to read this. It's just a lot of stuff.

</details>

无论你是自建还是采购，最终都会得到类似这样的结构：顶部有一堆把工作送进工厂的入口；中间有一个控制平面，用来决定工作如何在工厂车间里分发；下面有真正干活的地方，也就是云端沙箱，还要决定运行什么 agent——用什么 harness，用什么模型；最后，我觉得这一点非常重要，你需要在工厂下面搭建某种数据平面，让 agent 能记住自己做过什么，从而不断学习、随时间推移自我改进。

<details><summary>Original English</summary>

If you do build it, or if you buy it, you'll end up with something that looks kind of like this, which is you're going to have a bunch of ways of getting work into your factory. That's what's at the top here. You're going to have a sort of control plane for figuring out how work gets distributed across your factory floor. You're going to have the actual place where the work happens, and so that's going to be cloud sandboxes. It's going to be figuring out what agent to run. So, what's the harness? What's the model? And then finally, I think this is a really important thing. You're going to want to set up some kind of data plane that sits below your factory, and so that's something that lets agents remember what they've done, learn, improve over time.

</details>

### 工厂思维与自我改进闭环

工厂不仅是一种产品，也是一种思维方式，这就回到了我开头提出的观点。你需要度量和改进。既然是工厂——这个比喻你想延伸多远都可以——你就应该考虑效率：你到底发布了多少软件？花了多少人力时间和 token 时间？你要把这些度量起来，并想办法不断改进。

<details><summary>Original English</summary>

The factory is not just like a product; it's also a mindset, and this brings me back to the thesis I had at the beginning. You need to measure and improve. So, factory. This is where the I don't know. You can stretch this metaphor as far as you want, but like you should be thinking of efficiency, and so that means like how much software did you ship? How much did it cost in terms of human time and token time? And you're going to want to measure this and try to improve it over time.

</details>

其中的关键一环是创建闭环。闭环听起来很复杂，其实不然。闭环本质上就是让 agent 通过观察自己在做什么、在哪里失败，来不断改进。一个很常见的闭环是技能闭环：你有工厂 agent 在执行某些技能，同时还有观察者 agent 在看这些技能是怎么被应用的，寻找问题并尝试改进技能。比如，如果你有一个代码评审 agent 在留评论，而你们团队的资深工程师过去修正了这些评论，你就需要一个观察者 agent 去查看这件事，进而在下次运行时改进这个代码评审 agent。

<details><summary>Original English</summary>

A key part of this is creating loops. So loops are again they sound complicated. They're not that complicated. Loops are basically ways of having agents improve by like observing what they're doing, where they're failing, and so a common kind of loop that you're going to want to put in your factory is like a skill loop. That means you're going to have your factory agents that are running skills, and then you'll have observer agents that are seeing how those skills are being applied, looking for issues and trying to improve the skills. So, for instance, if you had a code review agent and it was leaving comments, and a senior engineer on your team was going and correcting those comments, you'd want an observer agent that would look at that and basically improve the code review agent for the next run.

</details>

最后我想留给大家一个思考：这对工程师意味着什么？我认为大家必须转变到这种思维方式上来，我也在很努力地让我们的团队进入这种状态，这并不总是容易——你不只是在构建产品，而是在构建那个用来构建产品的东西。这完全不一样了，它更像是工艺工程或制造业之类的东西。

<details><summary>Original English</summary>

This is one thought just to leave folks with like what is where does this leave engineers? I think you're going to have to get into this mindset, and I'm trying very hard to get our team into this mindset. It's not always easy that you're not just building the product, but you're building the thing that builds the product, and that's like it's just different. It's more like process engineering or manufacturing or something like that.

</details>

你可能会想，好吧，那是不是挺扫兴的？确实扫兴吗？这要看情况，看你从软件工程中获得的乐趣是什么。如果你的乐趣在于写代码，我认为在座每一位软件工程师以后写的代码都会变少；但如果你的乐趣在于发布产品，那现在就是最好的时代，而这正是我找到乐趣的地方——我喜欢把东西做出来并发布出去。所以在座的每个人都会少写代码，但会发布更多东西，这就是一种权衡。

<details><summary>Original English</summary>

And you could think like okay, maybe that's a bummer. Like, is that a bummer? Is that you know? And it depends. Like, it depends what joy you get out of software engineering. If your joy is in writing the code, I think you're everyone in here who is a software engineer is going to be writing less code, but if your joy is in shipping products, like it's never been a better time, and this is actually where I find my joy. It's like I like building and shipping the thing. So everyone in here is going to code less, but they're going to ship more, and that's going to be a trade-off.

</details>

但如果你把自己当成一名工厂工程师来看待，我认为你会发现其中依然有一系列非常酷的工程挑战。你几乎可以把它理解成一种“元工程”：怎么把你的 agent 系统工程化，让它成为最擅长做工程的系统？我觉得这是一组非常迷人、非常值得解决的挑战。

<details><summary>Original English</summary>

But if you approach it like you're a factory engineer, I think you can see like that there's still a really cool set of engineering challenges. You can almost think of it as like meta engineering, like how do you engineer your system of agents to be the best possible at engineering? That I think is a very compelling and interesting set of challenges to solve.

</details>

就讲到这里。如果大家感兴趣，扫这个二维码的链接，我建了一个开源的 GitHub 仓库，任何想尝试自己搭建工厂 agent 的人都可以去看看。它的一部分用到了 Warp 的 agent 平台，但老实说你不一定非要用它，我不是想向大家推销我们的产品。它能让你很直观地看到：如果你想搭一个做分诊的 agent 或者写规格说明的 agent，到底该怎么做？怎么从“工厂理论”真正走到落地实践？

<details><summary>Original English</summary>

So that's it for folks who are interested. This, if you follow the link on this QR code, I've set up a open source GitHub repo where anyone who wants to try building their own factory agents can do it. This uses Warp's agent platform as part of it, but you honestly you don't have to use it. I'm not trying to like push into our product, but this should give you a good sense of like okay, if you want to set up an agent that does triage or an agent that does spec writing, how do you actually do that? How do you get from like the theory of working with a factory to actually putting it into practice?

</details>

### 问答环节

不知道我们这里能不能安排提问。我留了几分钟给 Q&A，如果大家有问题可以问，没有的话我就收尾了。好，请讲。

<details><summary>Original English</summary>

I don't know if we have the capability to do questions in here. I saved a few minutes for questions. If anyone has questions, otherwise, I will I will wrap up. Yes. Yes.

</details>

这是个很好的问题。我刚才确实说了听起来几乎自相矛盾的话。我觉得应该这样理解：每个人都会部署某种形式的工厂，但工厂的调优——比如这些技能是不是适合我的业务领域？这座工厂构建我产品的方式对不对？——这里面依然有一堆很有意思的工程挑战。有些地方你可以自己建，但我还是觉得，你大体上应该专注于打造公司的核心产品，不过围绕“如何让工厂适配你的产品”所做的大量调优和摸索，同样非常重要。好问题。

<details><summary>Original English</summary>

It's a great question. So I said something that's almost contradictory. I think you should the way you should think of it is like everyone's going to deploy some sort of factory, but then the tuning of the factory, the like are these the right skills for my domain? Is this factory building my product in the right way? I still think there's a bunch of interesting engineering challenges, and for some places you can build this, but again, I think I think that the you should probably be focusing on building the core product for your company for the most part, but there's a bunch of like tuning and like figuring out how to make the factory work for your product that matters. That's a great question.

</details>

好，请讲。

<details><summary>Original English</summary>

Yes. Yes. Yeah.

</details>

万一有人没听清，我复述一下问题：如果我是一个即将毕业、步入职场的大学生，该如何应对？我认为在这个新世界里，最重要的技能是适应能力，还有批判性思维，以及你学习的速度。虽然我不知道你是不是学计算机科学的，但我依然认为，理解底层系统和架构，以及能够推理和理解 agent 写出来的代码和规格说明，依然非常有价值。

<details><summary>Original English</summary>

So the the question in case people couldn't hear was like if I was a college student graduating and entering the workforce right now, so I think that the most important skills in this new world are adaptability. I think that that's critical thinking. It's like this the speed at which you can learn. I do think I don't know if you're a computer science student, but I still think there's a ton of value in understanding like the underlying systems and architecture and being able to reason and understand the code, understand the specs that agents are written. Sorry, are writing.

</details>

所以我会专注于这些技能。而且我们现在的招聘人数比以往任何时候都多。外面有很多误导性的说法，说因为 AI 所以不招人了，至少到目前为止，我们的经历完全不是这样。我寻找的是真正适应力强、关注产品、即便底层技术不断变化也能成为出色问题解决者的人。

<details><summary>Original English</summary>

So I would focus on on those skills and like I don't know, we're hiring more people than we've ever hired. There's a lot of kind of like misdirection around like you know people not being hired because of AI. That's not the experience we've had so far. And what I'm looking for are like really adaptable, product-focused thinkers who can like basically be great problem solvement problem solvers, even as the underlying technology changes.

</details>

好，我想我还有时间回答最后一个问题。请讲，关于什么？

<details><summary>Original English</summary>

Yeah, I think I have time for one more question. Yes. What about the like?

</details>

问题是：那产品品味呢？如何才能真正做出有用的东西？我觉得这可能才是更准确的问法——以及想法从哪里来？尽管我很推崇工厂这个比喻，因为它确实很有道理，但它的问题在于，听起来可能有点机械化、甚至非人化。我依然认为，在这一切背后，唯一重要的事情是：你是不是在做有用的东西？如果你有一座工厂，每天疯狂吐出一堆没人关心的垃圾，那有什么意义呢？

<details><summary>Original English</summary>

So the question was, what about the the product taste and like the how do you actually build something useful? I think is probably the right like maybe the framing and like where do the ideas come from? And so I think that the problem with the factory metaphor, even though I'm like leaning into it because I think that's like there's something to it, is that it can kind of sound like mechanizing or dehumanizing, and I still think underlying all of this, the only thing that matters is like are you building something useful? And if you have like a factory that is like churning out shit that no one cares about, it's like what's the point?

</details>

所以我认为，人类的品味、人类的输入、人类的产品直觉，以及人类在那些无法自动化的关键节点上的引导，是绝对不可或缺的。这正是我自己在做的事——我在努力弄清楚客户想要什么、人们想要什么、什么东西对他们有价值。所以我认为这是最核心的一点。

<details><summary>Original English</summary>

And I think that human taste, human input, human product sense, humans like guiding at those touch points where you can't automate stuff is absolutely like essential and like. That's like what I do. Like I'm trying to figure out what do what do customers want, what do people want, what's going to be valuable to them. So I think that's an absolutely key point to it.

</details>

我觉得时间到了，我得下台了。希望大家喜欢今天的分享，非常感谢主办方邀请我来演讲。非常感谢大家。

<details><summary>Original English</summary>

I think I'm at time, so I have to go. I hope folks enjoyed this chat. I'm really grateful for being invited to speak. So thank you all very much.

</details>