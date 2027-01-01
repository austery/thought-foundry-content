---
author: AI Engineer
date: '2026-10-08'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=DrfyORO8RqA
speaker: AI Engineer
tags:
  - context-engineering
  - agent-architecture
  - memory-management
  - llm-optimization
title: Elizabeth 演讲：无限上下文窗口是神话及 Context Engineering 策略
summary: 演讲者 Elizabeth 指出无限上下文窗口是神话，因注意力机制导致长文本遗忘。她提出 Context Engineering 策略，包括外部化、选择、压缩和隔离，并介绍 Strands 框架中的对话管理、内存指针及多 Agent 协作技术，以避免上下文污染和无限循环。
insight: ''
draft: true
series: ''
category: ai-workflow
area: PAI
project: []
people:
  - Elizabeth
companies_orgs:
  - Amazon
  - Neo4j
products_models:
  - Strands
  - Amazon Bedrock
  - Ollama
  - Gemini
  - Anthropic
  - OpenAI
  - FastAPI
  - AWS API Gateway
  - MCP
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
嗨。首先，我得说明一下，我是 Elizabeth，不是 Morgan，但负责议程的人从来不改议程。所以我们差不多，只是发色不同。好的，内容会是差不多的。

<details><summary>Original English</summary>

Hi. Well, first, I have to say I am Elizabeth. I am No Morgan, but the guy for the agenda, they never change agenda. So we are almost the same, but with different colors hair. Okay. So it's it's going to be similar.

</details>

今天我要讲的是“无限上下文窗口是一个神话”。没错，因为现在当工具返回大量数据时，agent 系统就会崩溃，上下文窗口溢出，agent 开始产生幻觉，表现也会退化。所以现在，context engineering 帮助我们为这些 agent 应用提供更好的架构。我们有一些技术可以改进这些 agent 应用的上下文窗口。

<details><summary>Original English</summary>

So today I'm going to talk about the infinite context window is a myth. Yes. It's because right now agent system breaks when tools returns a large amount of data, context window overflow, and the agent start to hallucinate and start the visionaries degrade. So right now, context engineering help us to give us a better architecture for this agentic application. So we have some techniques that allows us to improve the context the context window for this agentic application.

</details>

想象一下，你有一个负责监控某个应用的 agent。这个 agent 必须检索该应用的大量日志。每次这个 agent 检索日志时，都会把数据放进上下文窗口。而这个上下文窗口会不断变大，每次都在变大，因为当我们有一个会话时，每个会话都会去检索上一个会话，因为它要记住所有内容。这就是 agent 记忆的方式，它们就是用上下文窗口来记忆的。

<details><summary>Original English</summary>

So imagine that you have an agent that is responsible to supervise some application. So this agent have to retrieve lots logs for that application. So every time this agent is doing the retrieve for the logs, he's putting data for the context window. And every time this context window is going to grow, it's going to grow every time because when we have a one session and each session is going to retrieve the last session because it's going to remember everything. That's the way that agents remember, and they use the context window for that.

</details>

在过去，大概一年前，在这个 agent 时代之前，我们认为只要增加更多 token 就能解决问题，用更大的上下文窗口就能解决问题。而今天我们知道这并不对，因为存在注意力 U 型曲线。这是什么意思？我们有很多数据，但如果这些数据非常非常大，agent 就会忘记曲线中间的部分，它只会记住我们发送给上下文窗口的开头部分和结尾部分。

<details><summary>Original English</summary>

In the past, about probably one year ago, before this agentic era, we saw that just add more token that will fix it. Yeah, they use more bigger context window that is going to fix it. And today we know that it's not true because we have the attention U curve. What is this? We have a lot of data, but if that data is super super big, the agent is going to forget the middle in the in the in the curve. It's only going to remember the first part and the last part that we send to that context window.

</details>

我这里讲的是 context engineering，它是在需要的时候为模型提供它需要的信息。有时候 agent 并不需要上下文窗口里的所有信息。有时候上下文窗口反而会毒害 agent，因为你的上下文窗口里可能会出现 prompt injection。而 context engineering 帮助我们精心管理上下文窗口，以获得最佳的结果和 token 消耗。

<details><summary>Original English</summary>

And I'm talking here about context engineering, but I can move. But content engineering is giving the model the information it needs when it needs it. Sometimes the agent doesn't need all the information inside that context window. Sometimes the context window is poisoning the agent because you can have a prominent injection inside your context window. And the content engineering help us to curate the context window for optimal outcomes and token consumption.

</details>

今天我将向大家展示一些可以帮助你改进上下文窗口的技术。我把这些技术归纳为一套策略。首先是 externalize（外部化），就是把这些大数据移动到持久化存储中，你可以创建一个 memory pointer 来保存这些数据。我最后会分享幻灯片，所以大家不用急着拍，请认真听我讲，因为我会把要分享的所有信息都发给大家。

<details><summary>Original English</summary>

So today I'm going to show you some techniques that can help you to improve the context window. And these techniques I managed for a strategy. We have we have the externalize because move this that this big data to a persistent storage. You can create a memory pointer to store that data. I'm going to share the deck at the end, so you need you don't need to have to. Please pay me attention, and because I'm going to share you all the information that I'm going to talk share.

</details>

第二个是 select（选择），你可以只检索相关的内容。我们还有 compress（压缩），通过总结和精简这些信息来减少 token。最后一个是 isolate（隔离），因为你可以在不同的 agent 之间隔离上下文。我们开始吧。

<details><summary>Original English</summary>

And the second one is select. You can retrieve only what is relevant. We have compress that reduce tokens because you can summarize and you can compact that information. And the last one is isolate because you can separate context across agents. And let's start.

</details>

### 对话管理与记忆策略

起点是对话管理器。这是一种策略。有些策略会稍微复杂一点，但我们先从可以在框架内部使用的简单策略开始。

<details><summary>Original English</summary>

So the starting point conversation manager. This is strategy. Yeah, we have some strategies that are a little complicated, but we are going to start for the easy one that we can use inside the framework.

</details>

在这个策略中，我们会使用 Strands。这是我们维护的一个框架，完全开源，免费，而且完全与模型无关。

<details><summary>Original English</summary>

So here in this strategy, we are going to use a Strans engine. It's a framework that we are adorious. We maintain is completely open source. Yes, it's free and it's adorious. Yeah, it's open source free and it's completely model agnostic.

</details>

使用 Strands，你可以在框架内使用三种不同的策略。第一种是滑动窗口，让你只保留最近的消息。第二种是框架内的总结功能，让你总结较早的消息并保留最近的消息。最后一种是前两者的结合，你可以把总结较早消息和保留最近消息结合起来。

<details><summary>Original English</summary>

So here with Strans, you can use three different strategy inside the framework. So we have sliding window that allows you to keep only the most recent messages. We have summarization inside the framework that allows you to summarize older messages and keep present one. And the last one is a combination of two of them. We have that you can combine summarize of older messages with present one.

</details>

首先，我们来看看什么是 Strands。Strands 就是这样：你只需要一行代码就可以创建 agentic loop。这一行代码在背后创建了整个 agentic loop。你不需要自己创建图之类的任何东西，因为 Strands 会帮你搞定。而且你有系统提示词和工具。

<details><summary>Original English</summary>

So first, let's see what is Strans. Strans is this. So you only need one line of code to create the agentic loop. So this line here create all the agentic loop behind the scene. You don't need to create the no the graph nothing because Strans can do that for you. And you have the system prompt and the tools.

</details>

而且它之所以这么简单，是因为它在背后使用了 Amazon Bedrock。但如果你想使用 Ollama、Gemini 或 Anthropic，你只需要再加一行代码。比如，你可以导入 OpenAI 的库，然后加上模型那一行，就可以了。

<details><summary>Original English</summary>

And yes, this is simple because it's using Amazon Bedro behind the scene. But if you want to use Ollama, Gemini, and Trove, you only need to add one line because you can do that. You import the the library for OpenAI, for example, and then you add the model line, and that's it.

</details>

我们回到刚才的策略。如果你想使用总结型对话管理器，这就是你需要加到这个 agentic loop 里的唯一一行代码。你可以设置总结比例，在这个例子中是 50%，并保留最后 4 条消息。所以每次你在这个会话中调用这个 agent 时，这个会话就会按这种方式管理你的上下文窗口：保留最后 4 条消息，并总结另外 50%。

<details><summary>Original English</summary>

So let's return to our strategy. If you want to use summarization conversation manager, that's the only line that you add that you can add for this agentic loop. So you have the summary radio that is in this case is fifty percent, and you want to preserve preserve the last four messages. So every time that you invoke this agent in this session, this session is going to manage your context window in this way. So it's going to keep the four last messages and it's going to summarize the other fifty percent.

</details>

这非常棒。但如果你有很多记忆，而且你不想丢失上下文窗口里的所有记忆，该怎么办？我们总是会有短期记忆，因为短期记忆就是你最近的对话历史。所以你可以把我刚才提到的这个功能应用到短期记忆上。

<details><summary>Original English</summary>

And yes, this is amazing. But what happens when you have a lot of memory and you don't want to lose you don't want to lose all the memory inside that context window? So you can use well always we have short term memory because short term memory is when you have the recent conversation history. So you can use this uh applicate this oh it's function that I just mentioned in the short term memory.

</details>

但如果你想回来，或者你为这个 agent 开启了一个新会话，没有短期记忆了，该怎么办？你可以有长期记忆，为长期记忆创建一个向量数据库。你可以在那个向量数据库里存放不同类型的记忆，配上不同的提示词，让它理解你的对话，并说出你想要的内容。

<details><summary>Original English</summary>

But what happens when you want to return and uh you fort you uh you have a new session for this agent that you don't have short term memory, you can have long term memory, and you can create a vector database for that long term memory. You can have different type of memory inside that vector database with different prompts that can understand your conversation and say whatever you want.

</details>

第三种是关系记忆。你可以使用实体图。你可以去问 Neo4j 的同事，他们可以为你解释更多相关内容。你可以基于遍历或事物之间的连接方式来使用它，以便进行理解。

<details><summary>Original English</summary>

And the third one is relation memory. You can use entity graph. You can go to the to the guy for Neo for Jada, and they can explain you more about that. You can use traversal based or how things connect, so you can understand.

</details>

你可以把这三种结合起来使用。你可以用短期记忆来保存当前的会话，然后检索过去的记忆，也就是长期记忆；如果你有一些关系信息想以不同的方式保存，还可以再加入图记忆。

<details><summary>Original English</summary>

You can use a combination of three of those. You can have long short term memory for the mem the session that you have. Then you can retrieve the memory that is in the past, the long term long term memory, and if you have some relation thing that you want to keep in a different way, you can add for that a graph memory as well.

</details>

### 内存指针与多 agent

我们继续看下一个。回到我刚才说的那个有大量日志的应用，你不想每次调用这个 agent 应用时都把那些日志放进上下文窗口，你可以把它们保存在 memory pointer 里。这怎么运作呢？你的工具返回了一大堆日志，你可以用另一个工具把这些日志保存到存储中，然后返回一个指向该存储的 ID。

<details><summary>Original English</summary>

Let's continue with the other one. So what happens with this application where a lot of logs I told you, you don't want to put that logs inside your context window every time that you invoke the agentic application that agent, you can save that inside a memory pointer. So how this work? You have the the tools the tools returns you oof and a bunch of logs. You can use another tools that is going to capable to took that logs and save that logs in a storage, and you are going to retrieve an ID for that storage.

</details>

在 Strands 中，你可以借助 agent state 来实现这一点。在 agent state 里，你会拥有工具的所有信息。然后你可以用另一个工具去理解这些日志，并向 agent 发送消息说“日志没问题”，你不需要把日志本身放进去就能理解这一点。

<details><summary>Original English</summary>

And for that using Strans, you can have that using the agent state. In the agent state, you are going to have all the information for the tools. Then you can use another tool that is going to capable to understand that logs and is going to send a is going to send to the agent hey the logs that's okay. You don't need the logs to understand that.

</details>

但如果你确实需要查看日志怎么办？你可以过去说“这是我的 ID，把日志取回来，我需要知道里面的内容”。所以这是你可以自己构建和架构的。

<details><summary>Original English</summary>

But what happened is you need the logs. You can go and say hey this is my ID. Come on, retrieve the logs because I needed to know. So this is something that you can build and you architect.

</details>

大概是这样的。你可以有两个不同的工具。在 Strands 里我们就是这样创建工具的，只需要加上 tool 装饰器。我们有获取应用日志的工具，可以看到里面有 tool context 和 agent state。我们检索到那些信息，然后把它保存在一个 memory pointer 里，创建一个会保留在上下文窗口中的 memory pointer ID。

<details><summary>Original English</summary>

And it's something like this. You can have two different tools. That's the way that we create tools inside the Strans engine only with the tool decorator. So we have fetch application logs, and if you can see there, you have the tool context agent state state. So we retrieve that information and we save that in a memory pointer. We create a memory pointer ID that is going to preserve inside our context window.

</details>

但如果你的应用非常复杂，光靠工具不够用呢？你可以用多 agent 应用。你可以用 Strands 创建一个多 agent 的 swarm，但如果你在 agent 之间共享上下文窗口，就像给其他 agent 塞垃圾一样，因为不是所有 agent 都需要彼此的信息。所以你可以通过 invocation state pointer 来共享信息。你可以在这个 agentic swarm 里创建一个 ID，然后在 agent 之间共享这个 memory pointer，就像共享 invocation state 一样，这就是我们在 Strands 里创建 swarm 的方式。

<details><summary>Original English</summary>

But what happens is your application is super complicated and the tools is not enough. You can use ah I forget that. You can use ah multi agent application. So you can create a Strans one with multi agents, but you share the context window between agents is like add garbage to the other agents because not all the agents need the information between them. So you can share the information between the invocation state pointer. So you can create an ID between that swarm agentic swarm, and you can share the memory pointer between the like the invocation state between the agents, and that's the way that we create the swarm in a Strans engine.

</details>

天哪，只剩九分钟了，我要讲快一点。下一个问题是什么？是 agent 永远不停下来怎么办。有时候 agent 会永远停在循环里，一遍又一遍地调用同一个工具，没完没了。所以你可以通过限制循环内的调用次数来阻止这种情况。

<details><summary>Original English</summary>

And oh my God, nine minutes. I'm going to be fast. And the next one is what? The next one is what happens when the agent are going to stop never. And sometimes we have this agent that stay in the loop like forever, invoking the same tool the same tool again, and it's never ending. So you can stop that with a a minimum amount of invocation inside the loop.

</details>

那问题出在哪里？我刚才说了，当调用工具没有得到清晰的响应时，就会发生这种情况。所以你可以通过清晰的响应、限制该工具的调用次数，并像这样使用工具来避免这个问题。

<details><summary>Original English</summary>

So what is the problem? I just said the problem to sell more tool maybe available. So what does happen when you not when you you you don't have a clear response when you invoke the tool? So you can avoid that with the tool way with the clear response and with amounts of invocation for that tool and use the tool like this.

</details>

你可以设置有限的工具调用次数。比如在这个例子里，你把某个搜索工具的最大调用次数设为 3 次，另一个工具也设为 3 次。这样 agent 就永远不会陷入无限循环，它只会调用那些工具 3 次。

<details><summary>Original English</summary>

So you have a limited tool count. So you set max tool count for this example is my tools search fly. You can you only can invoke that tool three times, and the other tool yeah three times as well. So the agent never is going to do to do this eternal loop. It's only going to invoke that tools three times.

</details>

### 异步处理与反模式

最后一个，对，我快讲完了。最后一个并不是直接帮你优化上下文窗口，而是用来辅助上下文窗口的。因为有时候我们调用 MCP 工具或外部 API 时，它们不会在你需要的时间内给你响应。比如 AWS API Gateway，它有一个接收响应的最长超时时间。如果超过了那个时间，你的应用就会因为延迟而卡停。

<details><summary>Original English</summary>

And the last one, yes, I almost there. The last one is uh is not as something that help you to the context window. It's something that you can use to help your context window because sometimes we are invoking our MCB tools or MCB or we have external API that never answer you at the time that you need it. Sometimes, for example, we have API gateway AWS API gateway. It have a a maximum time that is going to receive the the answer. So if you don't have that time, it's going to like stop your application because the delay.

</details>

所以你可以用异步句柄来避免这个问题。如果你用同步方式，你的 agent 会一直等 MCP 的响应。但如果你有异步句柄，就可以先调用 MCP 或外部 API，然后保存下来，等下次调用需要的时候再去取回结果。当然，这取决于你正在构建的具体场景，但你是可以这样做的。

<details><summary>Original English</summary>

So you can avoid that using a asynchronous handle. So when you use synchronous, your agent is going to wait forever for the answer for your MCB. But if you have an async handle, you can invoke your MCB your external API. So then you can save that and you can retrieve the answer in the next invocation when you need it. Yes, this is going to depend of the case that you you are building, and you can do that.

</details>

就像这样，创建一个 MCP，这是一个使用 FastAPI 的函数，用 FastAPI 你只需要创建工具。所以我会有两个不同的工具：一个是启动日志任务，另一个是检查任务状态。我用这种异步句柄做了很多测试，差别非常大。比如，agent 再也不会停止回答我了，因为我等它完成，然后它再取回信息。

<details><summary>Original English</summary>

Like this, create MCB. This is a function that use fast API, and with fast MPI, you only need to create the tools. So I'm going to have two different tools. One is start start log job, and another one is check job status. I did a lot of tests using this a async handle, and the difference is a lot. For example, if you have the different for the well the agent never stopped to answer me. So because I wait, then he can retrieve the information.

</details>

最后六分钟，我们来看反模式。你必须避免哪些做法？你必须避免上下文塞填（context stuffing）。你不需要把什么东西都塞进上下文窗口，因为 agent 不需要那里的所有信息。你只需要共享 agent 回答用户或你提出的问题所需要的信息。

<details><summary>Original English</summary>

And to close this session, six minutes, we have the anti patterns. So why? Ah, you have to avoid. You have to avoid context stuffing. So you need you don't need to include everything at the kitchen. You know you don't have to include everything the context window because the agent doesn't need all the information there. You can only share what agent need to create the answer that your user or you're asking for.

</details>

还有天真总结（naive summarization）。有时候你做简单的总结时，agent 可能会忘记你真正需要的内容。在那个总结里，可能并没有包含 agent 回答问题所需的全部信息。还有上下文污染（context pollution），再强调一次，不要把所有东西都传给 agent，agent 不需要那么多信息。

<details><summary>Original English</summary>

You can have a native summarization. Sometimes when you do native summarization, the agent can you can forget what you need if you are doing whatever summarization what you're asking for. Probably in that summarization, you are not going to have everything that the agent is needed to answer you. And context population again, don't pass everything to the agent. The agent doesn't need all that information.

</details>

那好的做法是什么？当工具返回大数据，比如日志或数据库里的大量信息时，进行外部化、选择，并使用 memory pointer。当多个 agent 需要同一份大数据时，你可以在状态之间共享调用信息。对于 agent 循环或工具卡顿，要让工具给出清晰的响应，并限制工具调用次数，同时使用异步句柄。

<details><summary>Original English</summary>

And what is a good thing here? So tool returns large data, logs the database a lot of information, externalize, select, and use a memory pointer. Many agents need the same large data. You can share invocation between states and agent loops or tool hands. You can have clear there. You know, give a clear answer for the tool and limited tool counts and a thin handle.

</details>

谢谢大家。当然，如果你想了解更多关于 Strands 的信息，我们在那里有一个很大的展台，有很多周边小礼品，还有一些 Amazon 的小乐高可以拿。到时候见，那里有我们的专家。

<details><summary>Original English</summary>

Thank you. And of course, if you want to learn more about Strans engine, we have a huge booth there. We have a lot of swag. We have a little Legos for Amazon that you can have. And see you there. We have the specialists.

</details>

记住，我是 Elizabeth，不是 Morgan。非常感谢！

<details><summary>Original English</summary>

And I am Elizabeth No Morgan. Remember. Thank you so much.

</details>