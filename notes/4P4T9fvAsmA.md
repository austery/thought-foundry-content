---
author: AI Engineer
date: '2026-12-10'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=4P4T9fvAsmA
speaker: AI Engineer
tags:
  - agent-search
  - semantic-indexing
  - knowledge-retrieval
  - llm-limitations
title: Exa CTO 阐述 Agent 搜索需求：语义索引与知识提取提升性能
summary: Exa CTO Jeff Pinner 指出，前沿模型存在知识滞后且训练数据有限，Agent 需依赖实时搜索。Exa 通过语义索引、扩展专有数据及提取高密度答案，在 Atlas 基准测试中将准确率从 9% 提升至 56%，并降低 28% 成本。
insight: ''
draft: true
series: ''
category: ai-application
area: tech-engineering
project: []
people:
  - Jeff Pinner
companies_orgs:
  - Exa
  - OpenAI
  - Google
products_models:
  - Atlas
  - ChatGPT
media_books: []
status: evergreen
---
## 开场与 Agent 为何需要搜索

大家好，我叫 Jeff Pinner，是 Exa 的 CTO。感谢各位邀请我们来到这里。今天我们要聊一点关于你的 agent 所不知道的事情。网页搜索到现在已经存在大约 30 年了，久到我们已经习以为常，不再去质疑现状，也不太去思考在 agent 时代它会有怎样的不同。在过去大约 18 个月里，搜索开始把 agent 当作一种新客户，它们在代表我们进行搜索。因此在 Exa，我们专门为 agent 构建作为知识层的网页搜索。我们的请求量从两年前的每月大约 1,250 万次，增长到今年 10 月的略高于 13 亿次，两年间增长了大约 100 倍。这并非 Exa 独有的现象。OpenAI 刚刚宣布 ChatGPT 处理着大约相当于 Google 搜索量五分之一的请求，而总体而言，agent 目前大约占了网络流量的一半。

<details><summary>Original English</summary>All right. Hello, everyone. My name is Jeff Pinner. I'm the CTO of Exa. Thank you guys for having us here. And we're going to talk a little bit today about things your agent doesn't know. So web search has been around now for about 30 years, long enough where at this point we're kind of used to it and we don't really question the status quo or how it could be different with agents. Over the last 18 months or so, search has picked up agents as sort of a new customer. They're searching on our behalf. And so at Exa, we specifically build web search as a knowledge layer for agents. We've gone from about 12 and 1/2 million requests a month two years ago to a little over 1.3 billion this past October. So about 100x over two years. And it's not unique to Exa. If you talk, OpenAI just announced that ChatGPT handles about a fifth of Google search volumes, and agents in general make up just around half the volume of web traffic now.</details>

所以我觉得很自然的一个问题是：为什么 agent 到底需要搜索？在讨论我们如何为 agent 做搜索之前，我们先试着回答这个问题。前沿模型可以依靠参数化知识完成很多任务，但不幸的是，对于现实世界的任务来说，这远远不够。通常情况下，前沿模型无论能力多强，总是过时的。模型发布从训练截止到正式推出需要两到五个月，之后通常还要再过几个月才会发布下一个前沿模型。把这些时间加起来，无论知识库是什么，模型都会滞后大约四到八个月。而在此期间，世界并不会因为模型从训练阶段进入推理阶段就停止变化。新的库在发布，API 在变化，价格在变动，新法规出台，法院判决也在发生，世界在不断运转。

<details><summary>Original English</summary>And so I think the natural question is why do agents need search at all? So let's start with trying to answer this before we talk about how we do search for agents. So frontier models can do a lot of tasks from parametric knowledge. But unfortunately for real world real world tasks, that simply isn't enough. Generally frontier models, no matter how capable they are, are always out of date. Model launches take two to five months from training cutoff to launch. Then there's generally a few months after that before the next frontier model is released. And so taking that together, you're about four to eight months out of date with whatever the knowledge base is. And in the meantime, the world doesn't stop changing just because a model has moved from training to inference. Libraries launch, APIs change, prices change, new regulations appear, court rulings happen. Um, the world continues to go.</details>

即便事实并非如此，训练数据本身其实也只是模型所训练知识中的很小一部分。市面上最大的模型大约是在 50 万亿个 token 上训练的，而整个网络大约有 3,100 万亿个 token，其中包括登录页面和应用背后的深网。如果把范围缩小到仅被索引的网络——也就是搜索引擎能看到的部分——那也仍然有大约 510 万亿个 token。这意味着，即使世界在模型训练截止后不再演变，模型所包含的也只是外面世界里模型需要去寻找的极小一部分知识。而对于我们希望模型和 agent 去做的这类任务，无论是编程、法律工作还是尽职调查，其中有价值的工作都是基于外部知识的。通常所有这些任务都需要跨多个来源的正确且完整的知识。这就是我们试图弥合的差距。

<details><summary>Original English</summary>And even if that weren't true, training data itself is actually just a small amount of knowledge that the model is trained on. The biggest models out there are trained on around 50 trillion tokens. The web itself is around 3,100 trillion. And that includes the deep web behind things like login and apps. If you focus it down to just the web that is indexed, the thing that search engines can see, that's still about 510 trillion tokens, which means even if the world didn't continue to evolve after the model cutoff happened, you would still only be indexing a very small amount of the knowledge that's out there that that models have to go and find. And for the type of tasks we want models to do, we want agents to do, there is valuable work that happens that is based on outside knowledge, whether it's across coding, legal work, due diligence work. Generally, all these tasks require correct, complete knowledge across multiple sources. And so this is what we're trying to the gap we're trying to close.</details>

## 用 Atlas 基准测试衡量差距

现在，当我们试图弥合任何差距时，要做的第一件事就是去衡量它。因此我们做的第一件事是创建一个名为 Atlas 的基准测试，用来测试系统框架利用现实世界知识的能力。我们创建 Atlas 基准测试是为了在这些任务中测试 agent。首先，我们要求 agent 找到符合条件的实体；接着，我们要求 agent 尽可能多地搜集信息来丰富这些知识；最后，我们根据标准答案对其进行评分，并且只有正确识别出我们所寻找的所有方面的行才算正确。因此，要在 Atlas 上取得好成绩，你必须持续保持准确，而不仅仅是在单次搜索中有不错的命中率。

<details><summary>Original English</summary>Now, the first thing to do when we're trying to close any gap is to try to measure it. And so the first thing we do is create a benchmark called Atlas, which tries to test how well harnesses can leverage real-world knowledge. So we created the Atlas benchmark to try to test agents in these tasks. First, we require agents to find entities that match a condition. Then we require agents to enrich the knowledge with as much information as they can find. And finally, we score them against the golden answer key. And we only count roses correct that correctly identify all aspects of what we're looking for. And so to succeed at Atlas, you need to be consistently right and not just have a decent hit rate for individual searches.</details>

因此，我们将以此作为衡量 agent 在知识检索方面表现的基准。我们发现的第一件事是，模型的记忆会随着信息的新近度而衰减。当我们在 Atlas 上测试 agent 时，我们看到一旦它们遇到训练集未涵盖的数据，模型成功率就会急剧下降。事实越新，模型知道得就越少。而模型——或者我应该说 agent——需要数据来完成这些任务。因此我们首先看到的是，仅仅依靠记忆，也就是参数化记忆是不够的。当我们在没有网页搜索的情况下仅使用参数化记忆运行 agent 时，它们在 Atlas 上的得分大约只有 9%。我们将以此为起点，定量地理解网页搜索如何提升性能。

<details><summary>Original English</summary>So we're going to use this as a benchmark for how we measure agent performance when it comes to knowledge retrieval. And the first thing that we find is that model memory falls off with recency. When we test agents on Atlas, we see that model success rates fall off sharply as soon as they enter as soon as they encounter data that's not covered in the training set. The newer the fact is, the less the models know. And models require or I should say agents require data to try to achieve these tasks. And so the first thing that we can see is that memory alone, parametric memory isn't sufficient. So when we run agents with just parametric memory without web search, they score around 9% on Atlas. And so we'll use this to try to understand quantitatively how web search improves performance.</details>

## 为什么传统关键词搜索不够用

那么下一个很自然的问题是：为什么它们不直接用 Google 搜呢？第一个原因是，agent 的搜索方式和人类不同。通常人们在 Google 里输入大约三个词——这比六年前的大约两个词有所增加。而另一方面，agent 基本上是用完整的句子进行搜索。Exa 上的平均搜索长度大约是 12 个词，大约 10% 的查询达到 17 个词或更多。这些词增加了限制条件、版本信息、日期、地点以及各种不同类型的搜索条件，而关键词排序最初并不是为处理这些而设计的。

<details><summary>Original English</summary>So the next natural question is why don't they just Google it? And the first reason is agents don't search like people. Generally, people type about three words into Google. Uh and that's up from about two words six years ago. Agents on the other hand search with more or less full sentences. The mean search on X is about 12 words. About 10% of queries on X are 17 words or higher. And these words add constraints, versioning information, dates, places, all different types of conditions on the on the search that keyword ranking wasn't really designed to handle.</details>

我们来看一个这样的例子。这是来自 Exa 的一个真实查询，它请求查找一些公司，是一个完整的句子，附带了一堆限制条件。当你把这段话输入关键词检索算法时，你真正得到的只是一小撮并没有真正回答查询要求的结果。搜索并没有理解这个查询。第三个结果明确是在美国的，而查询要求的是美国以外的数据。我们几分钟后会再回到这个问题，因为我想重点讨论的第二件事是，对于网络上的大量知识，搜索引擎根本无法访问。

<details><summary>Original English</summary>And so we'll take a look at an example of that. So this is an actual query from Exa. It's a request for companies. It's a full sentence. It adds a bunch of constraints. And when you feed this into a keyword retrieval algorithm, what you really get is a handful of results that don't really answer what the query asks for. Uh the search didn't understand the query. The result, the third one is specifically in the US and the result asks for data outside the US. And so we're going to come back to this in a few minutes because the second thing I want to focus on is the fact that for a lot of knowledge on the web, search just doesn't have access to it.</details>

最有价值的信息大多不在开放网络上。新闻报道、人物数据、金融数据、研究报告，它们全都被付费墙挡在了外面。因此，抓取开放互联网的搜索引擎永远看不到这些页面。最后，即使知识在开放网络上且你的 agent 可以访问它，还存在第三个问题，那就是效率。试想如果一个 agent 进行 10 次搜索，从每次搜索中读取 5 个页面，每个页面获取大约 16K 的原始 HTML，那么仅处理结果就需要大约 86 万个 token。如果你还记得第一张幻灯片，我们每月处理大约 13 亿次请求，所以为了提取信息而空转消耗的 token 数量非常庞大。最后，当你加入关键词搜索，再看 Atlas 基准测试的变化时，分数确实提高了，因为它加入了近期知识，但我们只提升到了大约 28%，因为大多数行返回的数据仍然不完整，或者干脆就是错误的数值。因此，我们在看待搜索时面临的挑战是：如何真正向 agent 提供它们实际需要的知识。

<details><summary>Original English</summary>Most of the valuable information isn't on the open web. Reported news, people data, financial data, research, they're all paywalled off. And so search engines that crawl the open internet don't ever see these pages. And then lastly, even when knowledge is on the open web and your agents can access it, there's a third problem which is efficiency. You know, if an agent makes 10 searches, reads five pages from that search, gets about 16K of raw HTML from each page, that's about 860,000 tokens just in processing results. And if you remember from the first slide, we serve about 1.3 billion requests a month. So that's a lot of tokens that are just churning to extract information. And then finally, when you add keyword search and we look at what happens to our Atlas benchmark, the score definitely improves. It's added recent knowledge. But we've gone up to about 28% because most of the rows still come back with incomplete data or just wrong values. And so the challenge when we look at search is how do we actually provide the knowledge to agents that they actually require.</details>

## Exa 如何解决 Agent 搜索难题

我之前说过会回到刚才那个查询，因此至少在 Exa，我们为解决这一任务所做的第一件事，是从信息中提取语义，而不仅仅是做句法匹配或关键词匹配。因此我们浏览页面，理解查询的意图，在这里我们为你提供专门回答该意图并附带所有限制条件的结果。为了做到这一点，我们采用现代网络爬虫的做法：抓取互联网，进行语义提取，将其嵌入向量空间并建立索引。当你的查询进来时，我们在同一个向量空间中嵌入该查询，并找到最接近的匹配项。这使我们能够从句法理解和关键词匹配，转向对查询和网络的语义理解。我们以每秒高达 100 万个页面的规模处理这些数据，从抓取到建立索引的延迟大约为 3 分钟。

<details><summary>Original English</summary>So the first thing, I told you we'd come back to this query, is at least at Exa, the first thing we do to try to tackle this task is to extract meaning out of information as opposed to just syntactical matches or keyword matches. And so we look through pages, we understand the intent of queries and here we give you results that specifically answer the intent with all of the conditionals attached. And so in order to do this we do what you would for a modern web crawler. We crawl the internet, we do a semantic extraction, we embed it in a vector space, we index it. When your query comes in we embed the query in the same vector space and we find the nearest matches. And this lets us move from syntactical understanding and keyword matching to a semantic understanding of the query in the web. And we do this at a volume of up to a million pages a second with a latency of about 3 minutes from crawl to index.</details>

至于第二个问题，我们需要将范围扩展到开放网络之外。因此在这里，我们必须用合作获取的专有数据以及我们提取和表示的知识图谱数据，来扩展公共网络上的内容。这样一来，agent 就可以通过单一 API 检索出回答问题所需的问答内容，而无需知道去哪里寻找它们。

<details><summary>Original English</summary>Now for the second problem we need to extend it just beyond the open web. And so here we have to extend what's on the public web with both proprietary data that's partnered and knowledge graph data that we extract and represent. And this way the agent can retrieve questions and answers that it needs to its questions without having to know where to look for them doing this behind a single API.</details>

而对于最后一个挑战，为了支撑 agent 发起的查询量，我们不能只是把它们指向网页，我们必须从页面中提取答案，并创建一个 token 密度高的表示供 agent 处理。仅仅说“这个查询的答案就在这个网页上”是不够的。你可以举个例子，比如“谁获得了锂离子电池的诺贝尔奖”这个问题。如果你只是指向维基百科页面，你会得到数千个字符，而对引用和事实依据真正重要的实际摘录大约只有 500 个字符。因此，直接处理来自 Google 的数据比提取该数据要多出大约 16 倍的 token。而且这些提取的内容必须在语义上足够丰富，你必须挑选出回答问题的那段文本，所以查询本身很重要。

<details><summary>Original English</summary>And for the last challenge in order to support the volume of queries that agents make we can't simply point them to web pages. We have to extract the answers from the page and create a token dense representation for agents to process. It's not sufficient to say the answer to this query lives on this web page. You could take for example this question of who won the Nobel Prize for lithium-ion batteries. If you just point to the Wikipedia page you'll get thousands of characters. The actual excerpt that matters for citation and grounding is about 500. So there's about 16 X more tokens when you have to process data directly from Google than when you can extract that data. And those extractions have to be semantically rich. You have to pick a segment of the text that answers the question and so the query matters.</details>

## 效果与总结

那么这实际给我们带来了什么？当我们在 Atlas 上再次进行测试来验证时，我们看到，在互联网和扩展知识上执行语义提取后，得分从闭卷测试的大约 9% 提升到了大约 56%。因此，我们不仅获得了大约 5 倍高的分数，抱歉，同时由于提取带来的 token 效率，我们还将成本降低了大约 28%。由此我们开始定量地证明，改善对知识的获取确实能提升底层 agent 的性能。总的来说，我想我们希望表达的主要结论是：虽然我们前沿模型的推理能力相对固定，但通过扩展系统框架并让它能够获取整个互联网的语义信息，agent 的性能可以获得很大的提升。就这些，谢谢大家。

<details><summary>Original English</summary>And so what does this actually get us? When we measure with Atlas again to ground ourselves, we seen that we've improved from about 9% on our closed book test to about 56% when we do a semantic extraction over the internet and extended knowledge. So not only do we get about 5X higher of a score, excuse me, but we also reduce the cost by about 28% due to the token efficiency of the extraction. And so we start to demonstrate quantitatively that improving access to knowledge actually improves performance of the underlying agent. And so yeah, in general, I think the main takeaway that we've hopefully expressed is that while reasoning capabilities on our frontier models are relatively fixed, a lot of improvement can be done in agentic performance by extending the harness and giving it access to semantic meaning across the internet. That's it. Thank you.</details>