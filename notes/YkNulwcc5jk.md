---
author: AI Engineer
date: '2026-09-09'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=YkNulwcc5jk
speaker: AI Engineer
tags:
  - ai-agent
  - protocol-design
  - interoperability
  - client-server
title: Alex Hancock 介绍 Agent Client Protocol (ACP)：解决 AI Harness 接口困境
summary: Block 工程师 Alex Hancock 提出 Agent Client Protocol (ACP)，旨在为 AI Agent 客户端与 Harness 之间建立通用标准。该协议基于 JSON-RPC，支持本地及远程传输，旨在打破现有客户端与 Harness 的绑定，提升互操作性与用户体验。
insight: ''
draft: true
series: ''
category: ai-application
area: tech-engineering
project: []
people:
  - Alex Hancock
companies_orgs:
  - Block
  - Linux Foundation
  - Zed
  - JetBrains
  - Poolside AI
products_models:
  - Goose
  - MCP
  - ACP
  - Cash App
  - Square
  - Title
  - Zed
  - IntelliJ
  - Codex
  - Klein
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
大家好，我叫 Alex Hancock。今天我要讲的是 AI 的通用遥控器。在开始之前，我想说一下，上一位演讲者提到 MCP 客户端维护者没有实现任务支持是因为他们很聪明。我就是 MCP 客户端维护者，我可以告诉你们，纯粹是因为我懒。我还没做呢。好。

<details><summary>Original English</summary>

Hey everybody, my name is Alex Hancock. Today I'm going to talk about universal remote control for AI. And before I start, I just want to say the previous speaker said that MCP client maintainers haven't implemented support for tasks because they're smart. I'm an MCP client maintainer. I can tell you it's just because I'm lazy. I haven't done it. Okay.

</details>

开始前先简单介绍一下我自己。我是 Block 的一名软件工程师，Block 是 Cash App、Square 和 Title 的母公司。我们现在同时推进着好几个不同的项目。我在那里工作很久了，之前做过 Square 和 Cash App 的产品，但过去几年一直在做开源 AI。

<details><summary>Original English</summary>

So a little bit about me before we start. I am a software engineer at Block, which is the parent company of Cash App and Square and Title. We have a few different things going on now. And I've worked there for a long time. I worked on Square products stuff and Cash App stuff, but I've been doing open source AI for the last couple years.

</details>

具体来说，我参与了一个叫 Goose 的开源 harness 项目，它最初是 Block 的一个内部项目。现场也有一些 Goose 的粉丝。后来我们把它开源了，并捐赠给了 Linux Foundation。所以现在它的知识产权归属于那里，但我们 Block 还有很多同事依然在维护这个项目。

<details><summary>Original English</summary>

Specifically, I work on this open source harness project called Goose, which started as an internal project at Block. Yeah, some Goose fans out there. And then yeah, we open sourced it and we donated it to the Linux Foundation. So now the IP is there, but we still lots of us from Block still work on it.

</details>

我也是 MCP（Model Context Protocol）的维护者之一，主要负责这个项目的 Rust SDK。最近我还开始参与 ACP（Agent Client Protocol）的一些工作，这也是我今天要讲的内容。

<details><summary>Original English</summary>

I'm also a maintainer of MCP, the Model Context Protocol. I work on the Rust SDK for that project, and more recently I've also started some work on ACP, the Agent Client Protocol, which is what I'm going to talk about today.

</details>

### Harness 的接口困境

我觉得我们现在在 harness 方面存在一个问题，今天我想把它作为一个问题提出来，然后向大家推荐一个解决方案。我最近注意到，市面上有很多很棒的 harness。有各大实验室做的，也有不同公司做的，还有很多基于开放标准的。但我发现，它们的接口往往是定制的或者专属的，最糟糕的情况是，某些 harness 实际上只有一个客户端应用可以用来控制它。

<details><summary>Original English</summary>

So I think I think we have an issue with harnesses that I want to I want to try to put to you all today, propose to you all today as a problem, and then and then recommend a a solution. So what I've been noticing recently is that we've got lots of great harnesses out there, right? There are ones from the labs, there are one from ones from different companies. There's lots of open standards-based ones, but I noticed that the interface to them is often custom or bespoke, and in in the worst case it's like you might have some harnesses where there's literally only one client application you can use to control that harness, right?

</details>

我认为这带来了一些问题。如果用 Web 来打个比方，这就像你必须用某一个特定浏览器或某一个特定协议才能连接每一个网站一样。这根本行不通。如果浏览器真的是那样，就不会有开放的 Web 了。所以我觉得我们可以做得更好。

<details><summary>Original English</summary>

And I think this has a couple issues with it, but the analogy that I'll make with the web is it would be like if you had to use one browser or a one given protocol to connect to to every website, right? That just wouldn't work. You wouldn't have something like the open web if if that were the reality with browsers. And so I think we can do better.

</details>

标准的作用就在于通过确立一个标准来创造生态系统和市场。我认为在 agentic AI 领域，我们已经有一个很好的标准来让 agent 走出去执行任务了：调用工具、在其他系统中采取行动、读取资源、读取数据。作为社区，我们都受益于 MCP。而 MCP 最强大的地方并不在于 MCP 本身，而在于所有人都在使用 MCP，这就是为什么全球有成千上万甚至数万个服务器，所有的 agent 都可以连接到它们，去其他系统中完成任务。

<details><summary>Original English</summary>

And the thing about standards by finding a standard. And the thing about standards is that they create ecosystems and markets. And I would argue that in the agentic AI space we have a good standard for the agent going out and doing things, right? Calling tools, taking actions in other systems, reading resources, reading data. We've all benefited as a community from having MCP, right? And the most powerful thing about MCP is not anything about MCP itself, but it's that everyone uses MCP, and that's why we have you know thousands or tens of thousands of servers around the world, and all the agents can connect to them and go and do things in those other systems.

</details>

但在客户端软件如何告诉 agent 该做什么、给它分配任务、告诉它处理什么以及获取更新方面，我觉得我们还没有一个好的解决方案或标准。所以今天我想提出一个选项，我认为它很不错，我们团队一直在做这方面的工作，而且我们觉得它是开放标准领域的一个好方案。

<details><summary>Original English</summary>

I would say that we don't yet have a good solution or a standard for client software to tell agents what to do, giving it tasks, telling it what to work on, and getting updates. And so I'm going to put forward an option today that I think is a good option that that we on our team have been working on, and we think is a good a good solution in the open standard space.

</details>

### ACP 协议与设计

这就是 ACP，项目全称是 Agent Client Protocol，它源自编辑器公司。如果你用过 Zed 文本编辑器或者 JetBrains 的任何产品，Zed 和 JetBrains 的团队联手提出了一个标准，让客户端能够控制 harness。如果换位思考，这非常合理。他们想做的，是在编辑器里——比如在 Zed 或 IntelliJ 里——只写一个高质量的客户端实现，就能用这一个客户端去控制任何 harness，发送任务、接收结果、查看正在编辑哪些文件等等。换位思考的话，这确实非常有道理。

<details><summary>Original English</summary>

And this is ACP, so Agent Client Protocol is the name of this project, and it came from the editor companies. It came from like if you've used the Zed text editor or you've used any of JetBrains products, the Zed folks and the JetBrains JetBrains folks teamed up and proposed a standard for clients to be able to control harnesses. And it makes sense if you put yourself in their shoes, right? What they wanted to be able to do is write a single high quality client implementation in an editor, maybe in Zed or in IntelliJ or something like that, and be able to control any harness by with that single client implementation, sending tasks, getting results back, seeing what files are being edited, et cetera. It makes a ton of sense if you put yourself in their shoes, right?

</details>

但我们 Goose 团队看到这个之后，觉得它的用处远不止于编辑器。它相对中立，没有太多编辑器特有的功能。所以我们认为它可以推广到更广泛的客户端软件中。

<details><summary>Original English</summary>

But we saw this on the Goose team, and we think that there is a much broader utility than just editors, right? So it's a it's it's relatively neutral and it doesn't have many editor-specific features. And so we think that this can can go to a be spread to a wider range of client software.

</details>

再深入一点讲讲 ACP 的设计以及能用它做什么：它让你在客户端和 agent harness 之间建立连接，这些连接带有给定的一组能力，然后你可以创建会话。在会话中，你可以发送用户消息，也就是用户在应用里输入的内容，或者客户端软件想要发送的内容。随后，agent 可以用文本、图片或音频等形式回复，或者发送关于当前进展的更新。比如，如果调用了某个工具，它可以发送工具调用通知，说明调用了什么工具以及元数据是什么。它还可以发送权限请求之类的东西，这样如果客户端软件需要向用户展示“我应该执行这个工具调用吗，是还是不是？”，就可以通过这个协议来传递。

<details><summary>Original English</summary>

To go into a little bit more depth about ACP's design and what you can do with it, it lets you establish connections between clients and agent harnesses that have a given a set of capabilities associated with the the connection, and then you can make sessions. Within sessions, you can send user messages, the things that a user is maybe typing into the app or that the client software wants to send. The agent can then respond to those with text, more images or audio, text, et cetera, or updates about what's going on. So like if a tool is called, it can send a tool call notification and explain what tool was called and what the metadata was. And it can also send things like permission requests, so that if the client software needs to show the user, you know, should I do this tool call, yes or no? It can go over this this protocol.

</details>

它的设计非常简单，使用 JSON RPC 消息。我们最喜欢的一点是它也具有可扩展性。所以你不必局限于原版协议里的内容，可以添加自定义方法。惯例是先加一个下划线，然后就可以写你的自定义方法了。我喜欢这一点是因为，如果有足够多的 harness 项目或客户端项目采用它，我们就能看到大家都在做哪些相同的事情。比如，如果 Codex 团队有一些自定义方法，Goose 团队有一些自定义方法，Klein 团队或其他团队也有一些自定义方法，我们就能看到生态系统中涌现出了什么，以及哪些东西适合走标准化流程并纳入协议本身，这样它就能由实际使用和社区共同塑造。

<details><summary>Original English</summary>

And it's it's pretty simple in its design. It uses JSON RPC messages, and the thing we like about it most is that it's extensible as well. So you're not limited to just what's in the vanilla protocol. You can add custom methods. So the the convention is you put an underscore and then you start to put your custom methods. And the thing I like about this is that if enough harness projects or client projects adopt this, we can start to see what we're all doing that's the same, right? Like if the Codex team has some custom methods, the Goose team has some custom methods, the Klein team has some custom methods, whoever, we can see what emerges in the in the ecosystem and what makes sense to get on a standards track and bring into the protocol itself, so that this is sort of shaped by usage and shaped by the community.

</details>

下面我来演示一个基于标准输入输出的本地版本。我打开 Zed，这里有一个非常简单的项目，我输入“介绍一下这个项目”。这是一个单独的 HTML 文件。可以看到，我把查询输入到了 Zed 里，这里起作用的 agent 是 Goose，它使用的是 Goose 的 ACP 接口。可以看到它在发回文本，也在发回工具调用信息，说明它读取了什么、做了什么，然后它发现这是一个单独的 HTML 文件并作了解释。

<details><summary>Original English</summary>

I'm going to do a demo of a standard IO version of this. So I'm going to open Zed, and I just have a really simple project here where I'll say tell me about this project. And so this is a single HTML file. So you can see I was able to type my query into Zed, and this is the agent in play here is Goose, so it's using Goose's ACP interface, and it's you can see it's like sending text back, it's sending tool call information back about what it read and what it did, and then it found you know that it's a single HTML file and explained it.

</details>

我再来演示另一个。这个来自一家叫 Poolside AI 的公司。在同一个项目里，我还是输入“介绍一下这个项目”。这是一个基于终端的客户端，从同一个 agent 获得了完全相同的体验。harness 端只需要一次实现，现在你就可以使用任何客户端了。可以看到它做了同样的事情：返回了一些文本结果，展示了工具调用，然后正在流式输出一段总结。

<details><summary>Original English</summary>

And I'll do another I'll do another one. This is one from a company called Poolside AI. I'll say tell me about this project in the same project. And so this is a terminal-based client getting exactly the same experience from the same agent, one implementation on the harness side, and you can now use any client, right? And so you can see it did the same thing. It showed me some text results back. It showed a tool call, and then it showed a it's it's streaming in a summary.

</details>

### 远程传输与技术栈

刚才这个基础演示展示了两个客户端在本地通过标准输入输出与同一个 agent 通信，但仅靠本地显然是不够的。如果想让它真正流行起来，就必须也支持远程。agent 将来会运行在云端，所以当我们接触这个项目时，发现它还没有远程支持。于是我们制定了一个 HTTP 传输规范。既有 HTTP 版本，也有 WebSocket 升级机制，现在消息还是一样的，协议语义也一样，但新增了一种传输方式，目前刚刚落地，使远程通信成为可能。

<details><summary>Original English</summary>

So that's a basic demo showing two clients talking to the same agent over standard IO locally in this case, but local obviously isn't enough, right? If you want this to take off, you have to be able to do remote as well. Agents are going to be running in the cloud, and so when we came to this project, we saw that it did not have remote support yet. So we specified an HTTP transport. There's an HTTP version and there's a WebSocket upgrade, and so now the messages are the same, the protocol semantics are the same, but there's a new transport that is just landing now that enables remote.

</details>

我们 Goose 团队是这样看待 agentic 技术栈的，里面有四个重要组件：客户端，也就是用户正在使用的应用或运行在某台机器上的无头应用；harness，也就是实现工具调用循环的程序；工具本身，通常是 MCP；然后还有模型。

<details><summary>Original English</summary>

And the way we think about this on the Goose team, the agentic stack is there's sort of these four important components, right? You have the client, which is like the app that the user is using or a headless app running somewhere on a machine. There's the harness, which is the program that implements the tool calling loop. There are the tools themselves, as often MCP, and then there's the model, right?

</details>

如果你为 Agent Client Protocol 加上远程传输，MCP 也有用于工具调用的远程传输，而模型一直以来也都有像 Responses API 这样的远程端点，现在你就有灵活性来随意挪动这四个组件了。它们可以都在同一台机器上；harness 可以和客户端不在同一台机器上；模型可以是唯一在远程的部分；工具也可以是唯一在远程的部分。在标准上达成一致，并确保它们有良好的传输方案，才能让我们把这套 agentic 技术栈里的各个部分灵活拆解和部署。

<details><summary>Original English</summary>

And if you do a remote transport for the agent client protocol, and MCP has remote transport for tool calling, and the models have kind of all had remote endpoints like responses APIs for a long time, now you have the flexibility to move all of these four components around. They could all be on the same machine. The harness could be on a different machine than the client. The model could be the only thing that's remote. The tools could be the only thing that's remote. Aligning on standards and making sure that they have good transport stories is what's going to let us move all the pieces of this agentic stack around.

</details>

我也可以快速演示一下这个。这个客户端只是为了展示创建客户端有多容易，我昨晚刚用 vibe coding 写出来的。我输入“写一首诗”。它同样连接到了我机器上的同一个进程。这次我是通过网络运行的，但它就在我机器上。它在连接并远程向 Goose 发送执行指令。这也可以放在容器里，或者放在云端，但消息是一样的，用的库也是一样的，所以你可以在本地和远程之间非常非常轻松地切换。

<details><summary>Original English</summary>

And I can show a quick demo of this as well. So this is a a client just to show how easy it is to create clients for this. I just vibe coded this you know last night, and I'll say write a poem. So this is again connecting to that same process on my machine. In this case, I'm running it over the network, but it's on my machine. It's connecting and sending Goose instructions for what to do remotely. So this could be in a container, it could be up in the cloud, but the messages are the same and the library you use is the same, so you can just switch between local and remote very very easily.

</details>

### 生态前景与结语

如果你想加入这个生态系统，可以开始尝试添加支持，无论是自己开发客户端还是给 harness 加上相关功能。这个链接会带你去 Agent Client Protocol 的网站了解如何上手。目前市面上已经有不少客户端和 agent 服务器了，涵盖编辑器、桌面应用、移动应用、终端工具等等，可以说是百花齐放，我觉得潜在的应用场景非常庞大。

<details><summary>Original English</summary>

So if you want to get plugged into this ecosystem, start experimenting with support either making your own clients or adding stuff to harnesses. This is a this will link you to the Agent Client Protocol site for how to get started. There's a number of clients and and agent servers already out there. This ranges from editors, desktop applications, mobile applications, terminal-based things like there's a proliferation, and I think the use cases are are are potentially huge, right?

</details>

如果我们能在这里实现一定程度的互操作性，大家就可以制作完全符合自己心意的个人客户端来编排自己的 agent。也可以为特定的业务领域、某一家公司，或者一家公司的一组客户端定制应用。你还可以定制一个白牌客户端，让它和所有的 harness 一起工作。

<details><summary>Original English</summary>

If we if we get some interoperability going here, because you can have people can make personal clients. That's exactly how you want it, orchestrating your agents. You could have sort of clients created for certain business domains or an individual company or a set of clients from a company. You could customize like a white label client and have it work with all the harnesses.

</details>

我同时认为，如果我们在这里开辟出一个新品类，客户端的质量将会提升。因为只要有了一个生态系统或市场，并且有很多选择，当客户端不能满足需求时，用户就可以用脚投票，这样大家就会开始在用户体验的质量上展开竞争，总体而言，我觉得这会提升使用 AI 的用户体验。

<details><summary>Original English</summary>

And I also think if we make a new category here, we're going to see quality of the clients go up, right? Because any any time you get an ecosystem or a marketplace going and there's many options, users can vote with their feet if clients aren't meeting their needs, and so people will start to compete on the quality of the user experience and and like overall, I think this should drive up the user experience of using AI.

</details>

我今天要讲的就是这些，非常感谢大家。如果想和我聊聊，会后可以找我，或者给我发邮件。我很乐意带大家参与到这项工作中来。谢谢。

<details><summary>Original English</summary>

That's what I've got today. Thank you very much. And if you want to chat with me, find me after or send me an email. Happy to get you plugged into this work. Thank you.

</details>