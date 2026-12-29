---
author: AI Engineer
date: '2026-09-09'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=lbaXnx0KLA8
speaker: AI Engineer
tags:
  - mcp
  - ai-application
  - ui-design
  - model-interaction
  - data-processing
title: Dustin Maholic 分享 Indeed 构建 MCP apps 的实战经验与核心原则
summary: Indeed 工程师 Dustin Maholic 分享了构建 MCP apps 的实战经验，提出三条核心原则：展示给用户的數據需同步提供给模型、用户交互需同步给模型、以及分离数据处理与 UI 渲染。他强调先关注数据再关注 UI，并使用小而可组合的工具以提升模型探索数据的灵活性。
insight: ''
draft: true
series: ''
category: ai-application
area: tech-engineering
project: []
people:
  - Dustin Maholic
companies_orgs:
  - Indeed
products_models:
  - Claude
  - ChatGPT
  - Career Scout
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
大家好，我是 Dustin Maholic。我在 Indeed 工作，我们是全球排名第一的招聘网站。先跟大家道个歉，我嗓子有点哑，上周感冒还没完全好。

<details><summary>Original English</summary>

Hey everyone, I'm Dustin Maholic. I work at Indeed, we're the number one job site in the world, and I have to apologize for my voice. I'm recovering from a cold that I had last week.

</details>

我们在 Indeed 做的是职位搜索，我所在的团队也负责 AI 平台，做 AI 护栏、网关以及合规相关的工作。因为我们和各家厂商有合作关系，团队偶尔会拿到一些很酷的项目，MCP apps 就是其中之一，还有 MCP connectors。所以今天分享的是比较偏实战的 MCP apps 内容。刚才大家已经对 MCP apps 做了很棒的介绍，我这里更像是从一线实战中总结的经验——也就是我们在为 Claude、ChatGPT 以及我们内部面向求职者的 agent Career Scout 构建 MCP 和 MCP apps 的过程中学到了什么。

<details><summary>Original English</summary>

Yeah, so at Indeed, we build job search, and I also work on a team that does AI platform, and I do like AI guardrails and gateways and compliant stuff. Occasionally, my team gets cool projects to work on because we have relationships with the vendors. MCP apps is one of those, and MCP connectors. So this is a little bit of like practical MCP apps. They gave a great introduction to MCP apps. This is a little bit of a lessons from the trenches, which is a little bit of like what did we learn building MCP and MCP apps for Claude, ChatGPT, and our own internal career scout, which is our agent that we have for job seekers.

</details>

这是基于聊天的界面。我今天的很多例子都会是职位搜索，截了好多职位搜索的图。比如这次搜索，我 basically 是在找奥斯汀的咖啡师，这是一个纯文本的回复，效果其实还不错。就像刚才讨论的，这里没有任何品牌露出，没有 Indeed 的品牌标识。Claude 自己决定把结果分成奥斯汀市区的职位和奥斯汀郊区的职位，这挺酷的，对用户来说大概也挺好。

<details><summary>Original English</summary>

So this is the this is the chat based interface. So a lot of my examples are going to be job search. It's I have a lot of screenshots of job searches. So this is this is a job search, which is basically, you know, I'm looking for barista in Austin, and this is a text based response, and this works pretty well. As we kind of discussed, like there's no branding here, there's no Indeed branding. You know, Claude decided to say these are some jobs in Austin, these are some jobs in some suburbs of Austin. That's cool. That's probably good for the user.

</details>

我们在品牌展示和控制呈现方式上可能会受到一些限制。而且除非你自己试过，否则你可能会很惊讶：让 Claude 或 ChatGPT 给出外部链接其实非常难，因为它们不想让你离开它们的环境。这完全可以理解，但如果它返回的是“这是网上的五个职位”，却没有任何链接，那用户体验就太糟糕了。所以我们花了多到离谱的时间和大量 evals，才确保 Claude 能够稳定地附上链接。

<details><summary>Original English</summary>

There may be some limitations of like what we can do for branding or how we can, you know, how we can control things. And you'd actually be surprised, unless you've tried to do this yourself, that it's really hard to get Claude or ChatGPT to link to things because they don't want you to leave their environment. It makes complete sense, but if you get back, here's five jobs that are somewhere on the internet without any links. That's a terrible user experience. So it took us a ridiculous number of hours and evals to make sure that like Claude would consistently link to things.

</details>

有了 MCP apps 和 apps SDK，我们就能在一定程度上掌控这些事情。我们可以决定放一个申请按钮，可以决定把哪些重要信息突出显示在顶部，还可以提供一个查看详情的链接——点击后会弹出一个模态框，里面有全部职位详情，这样你就不用离开当前环境了。所以这对两家公司来说是双赢。

<details><summary>Original English</summary>

So with MCP apps and with apps SDK, we can kind of control that. We can decide, you know, that we've got an apply button. We can decide what stuff is important that we want to highlight at the top. We can provide a link to view details, so that when you click it, you get a pop up, a modal that has all the job details, so you don't have to leave the environment. So it's it's a win win for for both for both for both companies.

</details>

MCP apps 确实很棒，但如果你在想“我也想做一个 MCP app，或者把我的网站搬到 ChatGPT 或 Claude 里”，它其实并没有“直接拖放进聊天界面”那么简单。你真的需要仔细思考怎么呈现数据，以及怎么把数据提供给用户。

<details><summary>Original English</summary>

So MCP apps is really good, but if you're thinking about, hey, I want to build an MCP app or I want to take my website, I want to put it in ChatGPT or Claude, it's not quite just as easy as like dragging and dropping into a chat interface. You really want to think about how you are representing the data, how you're making it available to the user.

</details>

### 展示给用户的数据也要给模型

如果你采用一种非常朴素的做法，也就是依然调用现有的 API 来加载数据，那对模型来说它基本上就成了一个黑盒。用户说“我想做某件事”，模型说“好的，我来调用一个工具”，工具说“行，我来展示一些东西”，但模型完全不知道你展示了什么。于是用户只要继续追问，比如“跟我说说第一个结果”或者“请给这几家公司排个序”，模型根本不知道界面上显示的是什么数据。

<details><summary>Original English</summary>

So if you do a very naive thing, which is you still call your existing APIs for loading data, then it basically becomes a black box to the model, right? So you say, hey, I want to do something. The model says, cool, I'll call a tool. The tool says, okay, I'm going to show some stuff, but the model has no idea what what you're displaying. So there's all these like follow up questions, like tell me about the first result or please rank this list of companies. The model has no idea what data is being displayed.

</details>

所以我构建 MCP apps 的第一条铁律就是：任何展示给用户的内容，也必须作为数据提供给模型。我觉得这很符合直觉，但我确实见过一些 MCP apps，它们只是往页面里注入一些 HTML，然后再去调 API，这直接给模型造了一个大黑盒。

<details><summary>Original English</summary>

So the very first rule for me building MCP apps, anything that you show to the user also needs to be provided as data to the model. I think this makes sense, but I've definitely seen some MCP apps where they just, you know, use it to inject some HTML on the page and then call some APIs, and that that just makes a big black box for the model.

</details>

使用 MCP 规范和 MCP app 规范实现这一点其实非常简单。这个 structured content 就是你在做纯文本 MCP 时本来就会返回的东西，再加上指向 HTML 位置的 resource URI。你需要把这两者都返回，并且让它们保持同步。如果你给 API 加了新字段，就要确保把同样的数据也返回给模型。

<details><summary>Original English</summary>

So this is really easy to do using MCP spec and the MCP app spec. This structured content, this is what you would already be returning if you were doing just text based MCP, and then this resource URI that points to where the HTML is. You need to return both of these and you need to keep them in sync, right? If you add something new to the API, you make sure you add something add that same data back.

</details>

做到这一步之后，你马上会发现下一个问题：现在你既给模型提供了数据，也给了它一个它一无所知的黑盒。它还是会试着像平时一样去把输出内容描述一遍。结果就变成了：上面是你的界面展示，下面模型又把差不多的内容再说一遍。所以你需要更新工具描述，告诉模型这些内容会展示在 MCP app 里。这样你就能得到很清爽的效果——比如模型只做个简短摘要，并说明“结果已在上方展示，附有链接”，而不是再把全部内容用纯文本重新列一遍。

<details><summary>Original English</summary>

So kind of the next step that that once you do that, you'll find is that now you've provided data to the model and you provided this black box that it has no idea about. It's still going to try and describe the, it's still going to try and take the output and describe it as it normally would. So you end up with like here's your display and then here's the model doing basically the same thing that it would normally do. So what you need to do is you need to update your description in order to tell it that you're going to be displaying stuff in your MCP app. That way you get this like nice, you know, here's a list of, you know, here's a little summary of things, and you know the results are are are shown above with links rather than it trying to like do a whole text based display.

</details>

UI 展示什么和模型展示什么之间，会有一点小小的拉锯战。你可以试着通过描述来引导它。哪怕只是在工具描述开头加上一句简单的话：“结果会自动以 UI 组件的形式展示给用户”，就能覆盖相当大一部分情况。所以一旦你同时提供了数据和 API 访问，这就是你接下来要做的事情之一。

<details><summary>Original English</summary>

You'll end up with this a little bit of a battle between like what gets displayed in UI and what gets displayed by the model. You can try and steer that with descriptions. So even something as simple as results are automatically displayed to the user as UI components at the top of your description, your tool description. That covers that covers quite a bit of the cases. So that's one of the next things that you're going to want to do once you're providing both data and API access.

</details>

### 用户交互也要同步给模型

接下来还有这些可交互的元素。比如申请按钮、点击后会弹出完整职位描述的查看详情按钮。这里也是一样的情况：当你和这些元素交互时，模型不一定知道你在看什么。比如你点击查看详情，弹出一个大模态框，里面有关于这个职位的一切信息。

<details><summary>Original English</summary>

The next thing is there's these interactable pieces, right? There's the apply button, there's a view details button which pops up a big job description. This is the same case where, you know, as you interact with those, the model's not going to know necessarily what you're looking at. So when you click view details, you get a big modal that's here's everything about the job.

</details>

同样，用户可能会问一大堆问题：“帮我为这个职位写一封求职信”、“总结一下这个职位描述”。但模型完全不知道，因为这些数据是你通过 API 加载的，或者是动态加载的。你返回了 10 个职位，用户点了其中一个，模型根本不知道你点的是哪一个。

<details><summary>Original English</summary>

There's once again a whole bunch of questions that the user could ask. Write a cover letter for this job. Summarize this job description. It has no idea because you've loaded that data in either via API or you loaded it in dynamically. You know, you return 10 jobs and user clicks on one, the model has no idea which one you've clicked on.

</details>

所以关于用户交互的任何信息，你也需要提供给模型。MCP app 规范同样有一个很简单的方法来处理这件事：它提供了一个 update model context 方法，允许你传入一个字符串。在 MCP apps 里，它就是单个字符串，所以如果你想随着时间追踪多个事件，就得往这个字符串里不断追加内容。这是 MCP apps 文档里的一个例子：一个购物车应用，它会把总价和购物车里的所有商品都加进去，这样用户就可以问“告诉我购物车里这些商品的信息”。

<details><summary>Original English</summary>

So any information about user interactions, you also need to provide to the model. And once again, MCP app spec has a pretty easy way to handle it. There's this update model context method which lets you pass in a string that is. So for MCP apps, there's a single string. So if you like want to track multiple events over time, you kind of have to append multiple things to the string. But this is this is this is an example from the MCP apps documentation where basically, you know, this is a shopping cart application and they add the total cost and all the items that are on the shopping cart, so the user can ask for, you know, tell me information about the items that are in my shopping cart.

</details>

这两件事能让你做出一个模型勉强看得懂的 app，但它还算不上一个真正好的 MCP app。它确实能给你一些你想要的 UI，但我平时的做法是，我不会把简单问题丢给 Claude 去解决，我只会把真正难的问题交给它。如果我只是想做一次搜索，我直接去网页上搜一下就行了；我想做的是一大批搜索。

<details><summary>Original English</summary>

So these two things give you an app that like the model could kind of see what's going on, but it doesn't necessarily make a really good MCP app yet because it gives you it gives you some UI that looks like what you want, but the thing that I usually do, I don't give I don't give the I don't I don't give Claude my easy problems to solve. I give Claude my really hard problems to solve, right? Like if I just want to do one search, I would go to the web and do one search. I want to do a whole bunch of searches.

</details>

这张图有点过时了，因为这里还没有 Sonnet 5，不过这是两天前的截图。这次职位搜索是这样的：“我在找这个岗位，我愿意搬家，所以我想在很多不同的城市搜。我想找薪水最高的选项，你帮我从中精选几个。另外有几个行业我绝对不想去。”

<details><summary>Original English</summary>

This is this is out of date because there's no Sonnet five here yet, but this is screenshot from two days ago. But yeah, so so like this job search is, hey, I'm looking for this I'm looking for this title. I'm willing to relocate, so I want to search across a whole bunch of different cities. You know, I'm looking for the highest paying options, so I want you to just cherry pick a few out of there. There's some industries that I absolutely don't want to work in.

</details>

纯文本 MCP 在这种场景下表现得非常好。大家都见过吧：Claude 会发起 10 次、15 次不同的搜索，它会自己筛选、把各个碎片信息提取出来，最后在底部给我整理出一张漂亮的表格，非常棒。

<details><summary>Original English</summary>

Text based MCP does really well. Like we all see this, right? Claude will do 10 different searches, 15 different searches. It'll filter, it'll pull out all the individual pieces, and then it gives me a nice table at the bottom, which is which is super nice.

</details>

但如果是我们刚才讨论的那个 MCP app，因为我们告诉模型“结果会在这个 UI 里展示”，Claude 调用一次之后就会觉得“哦，结果好像已经展示过了，那我就不深入挖掘了”。作为用户，你肯定也不想看到 10 个不同的轮播卡片，Claude 自己也会意识到它已经展示过一些东西了，所以它不会再去调用工具展示 10 个轮播卡片。

<details><summary>Original English</summary>

But with the MCP app that we were just discussing, you know, we we said, hey, you know, my results are going to be displayed in this UI. We don't Claude Claude will call it once and then it'll be like, oh, I guess the results are already displayed. I'm not going to like do a deep dive, right? Like it doesn't it's you as a user are not going to want 10 different carousels and Claude will also notice that like it's already been displaying some stuff and it won't call to show 10 different carousels.

</details>

### 分离数据处理与 UI 渲染

所以你真正想做的——这也是第三条规则，它的优先级高于前面所有规则——就是把数据处理和 UI 渲染分离开来。这个具体措辞我是从 OpenAI Apps SDK 文档里偷来的，文档里有好几个地方都提到了这一点，核心意思就是要把数据处理和 UI 渲染分开。

<details><summary>Original English</summary>

And so what you really want to do, and this is rule three, this like supersedes all the other rules, which is basically you want to separate your data processing from your UI rendering. And this particular wording I stole from OpenAI OpenAI apps SDK documentation. There's a couple places where they say this, but basically they want to you want to separate your data processing from your UI rendering.

</details>

所以我们原本的职位搜索，直接保留为一个标准的纯文本 MCP 应用。Claude 想调多少次就调多少次。然后我们再提供一个渲染工具，你可以让模型把想渲染的全部数据直接传进去，或者只传一个引用。在我们的实际案例中，以前是 search jobs；现在我们有一个不返回任何 UI 的 search jobs，外加一个接收 ID 列表的 render jobs widget。这样 Claude 就可以先搜索，拿到它关心的一百个职位，进行筛选，找出最符合条件的五个，再把这五个展示给用户。当然，在做这些渲染调用时，你需要更新工具描述，说明数据从哪里来、应该是什么格式。不过这很简单，只要在工具描述里写明“你必须先调用这三个工具中的一个，以获取用于渲染的数据”就行了。

<details><summary>Original English</summary>

So the job search that we had, we're just going to have that be a standard text based MCP application. Claude can call that as many times as it wants, and then we have a render tool that either you could pass, you could have the model basically pass all the data that it wants to render in, or you can do a reference to it. So in our particular case, you know, we had search jobs. Now we have a search jobs that doesn't return any UI, and we have a render jobs widget that takes a list of IDs, and so that list of IDs can be, you know, Claude can do a search. It can get a hundred different jobs that it cares about. It can filter those. It could find five that it cares about, and it can show those five to the user. Now as you make these like render as you make these render calls, you need to update the descriptions to say like where they get the data, what format the data should be, but it's a fairly easy fairly easy mechanism to update your tool description to say you need to always call one of these three tools first in order to get the data that you're going to be using for rendering.

</details>

search jobs 就是一个很好地说明该在哪里把数据和渲染拆开的例子。我觉得在大多数行业里，你都可以想到类似的拆分点：我想让模型先去探索这些数据，然后再由它决定怎么渲染出来。比如电商场景，有一大堆商品选项；如果你有地图，也许你想让模型先选出五个不同的地址，再把地址传给渲染工具。

<details><summary>Original English</summary>

So search jobs, this is a pretty good is a pretty good example of of how we where we want to split data from rendering. I think there's a ton of other like in most industries, you can kind of come up with like, hey, where do I want to, you know, where do I want to split? Like I want to be I want the model to be able to explore this data, and then I want it to turn around and choose to be able to render it, right? Like there's there's examples of you know e-commerce, right? Like a bunch of e-commerce options. If you've got a map, you know, maybe you want to come up with like five different addresses and then you pass in addresses.

</details>

你还能做的另一件事，是让模型发挥更大的创造力。我们在纯文本交互里经常看到，模型会说“这是我选这个的原因”或者“这个职位好在哪里”。所以我们也许可以在 render jobs widget 里加点东西，比如让模型传入“一个 ID，以及你认为它很合适的原因”，或者“一个 ID，以及职位描述中最值得高亮的一段”。这样你就可以在渲染工具上玩出很多花样，让模型注入一些额外的个性，从而给用户带来好得多的体验。

<details><summary>Original English</summary>

The other thing that you can do is you can let the model be a lot more creative. Like one of the things that we've seen in some of this text based stuff is that you know the model will say like this is a this is a reason why I picked this one or this is a reason why this is really good. And so you know potentially we can add something to the render jobs widget where you say give us an ID and a reason why you think that this is a good fit, or give us an ID and highlight a section of the job description that is really good. So you could get really creative with your render tools to be able to have to be able to give some extra character that the model can inject into those so that so that you've got a much better experience for the user.

</details>

### 核心要点总结

所以核心要点是什么呢？构建 MCP apps 时，你应该先关注数据，再关注 UI。这听起来跟我们最初的想法正好相反——一开始我们觉得 MCP apps 就是怎么把 UI 塞进 ChatGPT。但我觉得，如果你真的想做出体验很好的 MCP apps，你需要先看清楚：我想给模型什么数据？我想让模型能对这些数据做什么？而渲染，其实是模型探索数据之后的一个副作用，或者说是结果。

<details><summary>Original English</summary>

So the key takeaways, right? When building MCP apps, you want to focus on the data before you focus on the UI, which sounds sounds opposite of you know how we were thinking about it of like, hey, there's all these there's these MCP apps like it's how I put UI into ChatGPT. I think if you want to really have a good MCP apps experience, you need to you need to look at and see what data do I want to what data do I want to give to the model, what data do I want it to be able to do, and then rendering is a side effect of of that or it's a result of the the model exploring the data.

</details>

另外一点就是小而可组合的工具。比如，搜索职位可能有两三种不同的方式，那我们就做两三个不同的搜索工具，再配一个渲染工具；或者配两个渲染工具，一个用来渲染职位列表，一个用来重点展示某个特定职位。这样你可以构建一堆更小的工具，每个工具的描述都可以保持非常简单，不会让模型过载，同时又给了模型很大的灵活性，让它决定怎么探索数据、怎么调用渲染工具。

<details><summary>Original English</summary>

And then I think small composable tools, right? So basically, you know, maybe there's like two or three different ways you could search for jobs. We could build two or three different search tools, and then there's one render tool, or maybe there's like maybe there's two render tools: is one that's render a list of jobs, one that's you know highlight one particular job. So you could build a bunch of much smaller tools. The descriptions can be fairly simple, so you don't overload the model, but it gives the model flexibility about how it wants to explore the data and how it wants to render the tools.

</details>

以上就是我今天的全部内容。我讲得比预定时间快了几分钟，我也没有展位可以待着，不过如果大家有任何问题，我会在大厅里转转。在大多数社交媒体平台上，搜我的姓，或者我名字的首字母加姓就能找到我。谢谢大家。

<details><summary>Original English</summary>

So that's basically basically my talk. I'm a few minutes few minutes fast, but I don't have a booth that I'm going to hang out in, but I'll I'll hang out in the hall if anyone has any questions. And I am either my last name or my first initial last name on most social media platforms. Thank you.

</details>