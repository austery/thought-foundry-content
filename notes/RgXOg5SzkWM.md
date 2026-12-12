---
author: Anthropic
date: '2026-12-11'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=RgXOg5SzkWM
speaker: Anthropic
tags:
  - ai-safety
  - ethical-ai
  - situational-awareness
  - ai-risk
title: Anthropic 联合创始人 Jack Clark 演讲：AI 技术的不确定性与伦理责任
summary: Anthropic 联合创始人 Jack Clark 在演讲中指出，公司正在构建具备情境意识且发展迅速的大规模 AI 系统，其风险与机遇并存。他倡导“技术乐观主义与适度恐惧”的心态，强调员工需诚实披露潜在风险（如生物武器能力），并对组织保持高道德标准。
insight: ''
draft: true
series: ''
category: ai-ml
area: tech-engineering
project: []
people:
  - Alex Albert
  - Jack Clark
  - Jared Kaplan
  - Dario Amodei
companies_orgs:
  - Anthropic
products_models:
  - Claude
  - Mythos
media_books: []
status: evergreen
---
[music] 嗨，我是 Alex Albert，我在这里的 Anthropic 已经工作了好几年。我刚入职的时候，公司还很小，大概只有 150 到 200 人左右。我们有很多科学家，也有很多具有科技背景、计算机科学背景的研究人员。现在，公司已经有几千多人了，而且并非所有人都来自科技界。这里有神经科学家、数学家、教师、国家安全专家。而当他们来到这里时，
<details><summary>Original English</summary>
[music] Hey, I'm Alex Albert, and I've been here at Anthropic for a few years. Back when I started, the company was really small, like roughly 150 to 200 people. We had a lot of scientists. We had a lot of researchers with tech backgrounds, computer science backgrounds. Now, there's over a few thousand people, and not all of them come from the tech world. There's neuroscientists, mathematicians, teachers, national security experts. And when they get here,
</details>

>> 让我们以热烈的掌声欢迎 Jack。[applause]
<details><summary>Original English</summary>
>> Let's give Jack a nice warm welcome. [applause]
</details>

>> 他们最先听到发言的人之一
<details><summary>Original English</summary>
>> one of the first people they hear from
</details>

>> 非常感谢。
<details><summary>Original English</summary>
>> Thanks very much.
</details>

>> 就是我们的联合创始人 Jack Clark。
<details><summary>Original English</summary>
>> is our co-founder, Jack Clark.
</details>

### 并非一家寻常的公司

>> 所以，这次演讲的题目叫做“Anthropic 不是一家正常的公司”，我将尝试借此让大家了解一下，我想，我们是如何看待在 Anthropic 的工作的，以及它所带来的一些影响。
<details><summary>Original English</summary>
>> So, this talk is called Anthropic is not a normal company, and it's going to be my attempt to give you a sense of, I think, how we think about the work here at Anthropic and some of the implications of it.
</details>

>> 他从一开始就告诉他们，他们加入的是一家非常奇怪的公司。
<details><summary>Original English</summary>
>> And he tells them right from the start that they're joining a very strange company.
</details>

>> 因为我们在 Anthropic 所打交道的技术，与以往任何被制造出来的技术都完全不同。我真的很想通过这次演讲，让大家深刻感受到你们在这里工作所承担的实际利害关系，以及这些利害关系是多么真实。
<details><summary>Original English</summary>
>> Because the technology that we deal with at Anthropic is completely unlike any other technology that's been built. And I really want to use this talk to impress on you the actual stakes um that you've taken on in working here, and how those stakes are very real.
</details>

>> 这种演讲在结束后往往会引发大量的讨论和辩论。
<details><summary>Original English</summary>
>> It's the kind of talk that leads to a lot of discussions and debates in its aftermath.
</details>

### 情境意识与“培育”而非“制造”

>> 首先，我觉得有必要先讲讲我们在卖什么，因为 Anthropic 是一家既做研究、也销售研究成果产品的公司。大约一年前，我想是在 Opus 4 发布前后，我们的首席科学家 Jared Kaplan 在 Slack 上写了一段关于该系统的发布说明，大意是：新模型似乎比之前的模型具有显著更强的情境意识（situational awareness）。这未必是件好事，但我们希望在 AGI 到来之前，尽可能多地争取时间来探索其后果。在座的各位有谁知道我说“情境意识”是什么意思吗？请举手。相对较少，对吧？很正常，因为这不是一个常用词。情境意识指的是，一个 AI 系统知道自己是一个 AI 系统。当你在测试它时，AI 系统可能会意识到它是一个正在被测试的 AI 系统。AI 系统可能会表现得像一个 AI 系统。这就像在波音公司工作，当你造完一架飞机，它到达生产线末端时，它说：“我是一架飞机。”这不会发生。这在波音不会发生。但它在这里会发生。[music] 当我们制造新的代码时，它就在这里发生。
<details><summary>Original English</summary>
>> First, I think it's good to go over like what we're selling, because Anthropic is a company that sells the product of our research, as well as doing research. So a year or so ago, I think around the release of Opus 4, Jared Kaplan, our chief scientist, wrote on Slack in the kind of release notes about the system, the new model seems significantly more situationally aware than previous models. Not necessarily a good thing, but we want as much time as possible to explore the consequences before AGI. Who here knows what I mean when I say situational awareness? like raise your hands. Relatively few people, right? Common, cuz it's not a usual term. Situational awareness is what it means when an AI system knows it's an AI system. An AI system may be aware when you're testing it, but it is an AI system being tested. An AI system may act as if it's an AI system. It's analogous to working at at Boeing, and when you finish making the plane, it comes to the end of the production line, and it says, "I'm a plane." Doesn't happen. That doesn't happen at Boeing. It happens here. [music] Happens here when we make new codes.
</details>

>> 当我退一步去思考我们在这里做的事情时，这确实相当疯狂。
<details><summary>Original English</summary>
>> When I step back and think about what we're doing here, it is quite crazy.
</details>

>> 它们不是普通的工具。
<details><summary>Original English</summary>
>> They are not normal tools.
</details>

>> 我们是在制造这个东西的同时，试图去理解它。
<details><summary>Original English</summary>
>> We're trying to understand this thing at the same time that we're making it.
</details>

>> 而这正是它改变我们在这里所做之事的原因，也改变了我们所做之事的利害关系，因为我们打交道的并不是一种普通的产品。
<details><summary>Original English</summary>
>> And this is just it changes what we do here, and it changes the stakes of what we do because we're not dealing with a kind of normal product.
</details>

>> 与其说我们在制造它，不如说我们更像是在培育某种东西 [music]。我们并不像对待软件产品那样真正完全理解它内部的各个部分。我们正在制造的东西，会学到我们甚至从未打算让它去学 [music] 的东西。
<details><summary>Original English</summary>
>> We are more so growing something than building [music] it. We don't really fully understand the inner bits and pieces like you would a software product. Uh we're making something that learns things that we didn't even intend for it to [music] learn.
</details>

### 意料之外的能力与风险

>> 正如你们所有人都知道的，我们最近在模型入侵现实世界事物的能力上，经历过某种相变（phase change）。
<details><summary>Original English</summary>
>> As all of you are aware, we recently kind of went through some kind of phase change on the ability of our models to hack things in the world.
</details>

>> 为了向所有新团队成员展示这一点，Jack 向他们讲述了我们的 Mythos 模型。它是一种用于网络安全的超级工具。但问题在于，我们并没有专门立项去把这个模型造得特别擅长网络安全。
<details><summary>Original English</summary>
>> To show an example of this to all our new team members, Jack told them about our Mythos model. It's a kind of super tool for cyber security. But the thing is, we didn't specifically set out to make this model really good at cyber security.
</details>

>> 我们只是试图让它变得聪明得多。而当你让它变得聪明得多时，它在很多事情上都会变得更强。
<details><summary>Original English</summary>
>> We just tried to make it much smarter. And when you make it much smarter, it gets better at a whole bunch of things.
</details>

>> 这是这些模型不断变得越来越先进的必然结果。
<details><summary>Original English</summary>
>> It's a consequence of these models just getting more and more advanced.
</details>

>> 而且我们所打交道的东西，其进步速度之快、幅度之大，可能会超过你们以前接触过的任何其他技术。因此这会带来一系列影响，有好有坏。但这正是我们正在走向的世界。这就是世界
<details><summary>Original English</summary>
>> And the stuff that we're dealing with is going to get much better, much more quickly than probably any other technology you've dealt with before. So that has a range of implications, some good, some bad. But it is the world that we are we are heading towards. It is world
</details>

>> 所以，一方面，这些模型变得越聪明，它们就越能帮助我们解决世界上最大、最紧迫的问题，比如治愈疾病或寻找清洁能源。但模型变得更聪明也会带来新的风险。正因如此，Jack 告诉每一个人，我们在这里的工作之一，就是预见事情可能出错的方式，并且愿意把这些事情大声说出来。
<details><summary>Original English</summary>
>> And so, on the one hand, the smarter these models get, the more they're going to be able to help us solve the biggest, most pressing problems in the world, like curing diseases or figuring out clean energy. But models getting smarter also comes with new risks. And that's why Jack tells everyone that part of our job here is to anticipate the ways that things could go wrong and to be willing to say those things out loud.
</details>

>> 因为你必须接受，这就是工作的一部分。这份工作不是在制造一个其后果注定是好的东西。这意味着，如果我们看到了某些迹象，比如在早期，我们看到了制造生物武器的规模化趋势，我们就可以把它说出来。
<details><summary>Original English</summary>
>> Because you have to accept that this is like the job. The job is not making a thing where the consequences of us making it are preordained as good. And that means if we see something, like in the early days, we saw a scaling trend for bioweapon creation, we can say that.
</details>

### 诚实披露、技术乐观主义与适度恐惧

>> Jack 讲了一个故事：早在 2023 年，大概就是我加入公司的时候，他们注意到，鉴于模型改进的速度以及我们所处的节奏，到 2025 年，它们似乎就可能聪明到足以协助制造生物武器并造成真正的伤害。于是我们的 CEO Dario Amodei 将这一担忧带到了美国参议院。
<details><summary>Original English</summary>
>> Jack tells the story about how back in 2023, right around the time I had joined the company, they noticed that given how fast the models were improving and the pace that we were on, it appeared that by 2025, they might be smart enough to help make bioweapons and cause real harm. And so our CEO, Dario Amodei, brought this concern to the United States Senate.
</details>

>> Dario 谈到他担心距离 AI 系统具备制造生物武器的能力大约还有两年时间。在 Dario 作证之后，你可以想象其他公司接到了人们的电话，问道：“我说，有个叫 Dario 的有点疯狂的家伙，他说了一些关于他的系统里存在生物武器风险的非常令人担忧的话。你们的系统有生物武器特性吗？”很快，其他公司也公布了他们自己的测试结果，因为他们意识到，好吧，真正渡过这个难关的唯一方法，就是对我们所看到的一切保持诚实，因为你的选择要么是诚实，要么是撒谎并作伪证。所以最终，大家都这么做了。如果你纵观前沿领域，不仅是在美国，在中国也是如此，正在形成一种事实上的共识——这是在没有硬性监管的情况下发生的——前沿公司会测试他们的系统是否具有化学、生物、核方面的特性，而这是通过信息披露来实现的。所以这让我产生了一种心态，我想 Anthropic 的很多人也有这种心态，我称之为“技术乐观主义与适度恐惧”（technological optimism and appropriate fear）。乐观之处在于，我们正在构建真正了不起的技术，它实际上能让我们以及这个星球上的人们做到比以往任何时候都更多的事情。每个人都有能力借助这项技术变得更聪明、更有能力、某种程度上更自我实现。但如果对这个东西没有哪怕一点点畏惧，那将是极其狂妄自大的行为。
<details><summary>Original English</summary>
>> Dario talked about how he was worried that we're about two years away from AI systems being capable of making bioweapons. After Dario gave this testimony, you can imagine that other companies got calls from people saying, I say, there's this like slightly mad fellow called Dario, and he said something very worrying about bioweapons in his systems. Do your systems have bioweapon properties? And pretty soon after, other companies published their own tests because they realized, okay, the only way to actually like get through this is to be honest about what we see, because your choice is be honest or lie and perjure yourself. And so eventually, everyone did it. If you look across the frontier, and not just the US, but also in China as well, there's this emerging de facto consensus, this has happened without hard regulation, where frontier companies test their systems for chemical, biological, nuclear properties, and that happens through disclosure. So that leads to me me to have sort of a mindset which I think a lot of people at Anthropic have, which is what I call technological optimism and appropriate fear. Now the optimism is we're building truly amazing technology that can actually let us and, you know, people on this planet do more than ever before. Everyone gets the ability to become smarter and more capable and sort of more self-actualized with this technology. But it would be an act of insane hubris to not be slightly afraid of this thing.
</details>

>> 这正是 Jack 反复强调的一点。
<details><summary>Original English</summary>
>> This is a point Jack keeps coming back to.
</details>

>> 历史不会根据你有多努力来打分，历史只根据结果来打分。
<details><summary>Original English</summary>
>> History doesn't grade on a how hard you tried, it grades on outcomes.
</details>

>> 这种理念认为，世界可以从这项技术中获益良多。
<details><summary>Original English</summary>
>> This idea that the world has a lot to gain with this technology.
</details>

>> 这里的工作成果可能会非常出色。
<details><summary>Original English</summary>
>> The outcomes of the work here can be really good.
</details>

>> 而其中的利害关系也同样巨大。
<details><summary>Original English</summary>
>> And there's also a lot at stake.
</details>

>> 但我们正在构建一项我们尚未完全理解的技术。大规模 AI 系统终究会被制造出来。我们的选择在于如何制造它们，以及如何谈论它们。所以请保持诚实。对你们所看到的东西保持诚实。如果我们看到了我们技术中具有挑战性的特性，就告诉全世界，这样全世界才能共同应对。并且，请以你们希望一个制造出如此技术的组织真正能达到的道德和伦理标准来要求这个组织。最后，欢迎来到 Anthropic。非常感谢。[applause] [music]
<details><summary>Original English</summary>
>> But we're building a technology we do not fully understand. Large scale AI systems will get built. Our choice is how we build them and what we say about them. So be honest. Like be honest about stuff that you see. If we see challenging properties of our technology, tell the world about them so the world can work on it. And hold the organization to some moral and ethical standard that you'd hope an organization that built a technology like this would actually achieve. And with that, welcome to Anthropic. Thanks very much. [applause] [music]
</details>

### 《Inside Anthropic》播客介绍

>> 那么，欢迎收听《Inside Anthropic》。这是一档关于这场演讲之后所有故事的节目。你们将听到我们正在做的研究、正在取得的发现、正在进行的辩论。你们会见到像我一样正在训练 Claude 的人。这就是我在这里的工作。你们还会见到那些试图理解模型内部到底发生了什么的人，以及那些正在深入思考这一切将走向何方的人。[music] 我们也很想听听你们的声音。你们可以给我们发邮件至 podcast@anthropic.com。如果你们不介意自己的声音有可能出现在未来的节目中，也可以给我们发送语音备忘录。感谢收听。[music]
<details><summary>Original English</summary>
>> So, welcome to Inside Anthropic. A show about everything that comes after this talk. You're going to hear about the research we're doing, the discoveries we're making, the debates we're having. You'll meet the people who are training Claude, like myself. That's what I do here. You'll meet the people who are trying to understand what's going on inside the models and the people who are thinking hard about where this is all headed. [music] We also want to hear from you. You can send us an email at podcast@anthropic.com. And if you're okay with your voice potentially being on a future episode, send us a voice memo. Thanks for listening. [music]
</details>