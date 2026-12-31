---
author: AI Engineer
date: '2026-09-23'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=ZZcE0HeO-Hc
speaker: AI Engineer
tags:
  - embodied-ai
  - foundation-models
  - multi-modal-learning
  - scaling-laws
  - robotics
title: Perceptron 提出具身基础模型：统一多模态感知与控制，利用视频数据替代遥操作
summary: Perceptron CEO Armen 介绍其“具身基础模型”，旨在统一感知、推理与控制。该模型通过解决稀疏性与上下文膨胀挑战，利用通用视频预训练数据替代昂贵的遥操作数据，并在具身推理任务上展现前沿能力。
insight: ''
draft: true
series: ''
category: ai-ml
area: tech-engineering
project: []
people:
  - Armen
companies_orgs:
  - Perceptron
  - FAIR
  - AI2
products_models:
  - Mark One
  - Gemini 3.1 Pro
  - MOMO Act
media_books: []
status: evergreen
prompt_versions:
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
### 从 VLM/VLA 到具身基础模型

好，我们开始吧。我是 Armen，Perceptron 的联合创始人兼 CEO。稍后会稍微介绍一下我们做的事情，但今天我主要想讲的是我们的研究立场：我们希望摆脱 VLM、VLA、世界模型之类的区分，走向我们称之为“具身基础模型”（embodied foundation models）的方向。

<details><summary>Original English</summary>

Yeah, I guess let's get started. I'm I'm Armin. I'm I'm the co-founder and CEO of Perceptron. We'll get a little bit into into what we do, but primarily what I want to talk about today is kind of our research stance that we want to move away from distinctions between VLMs, VLAs, world models, whatever you want to call it, to something that we call embodied foundation models.

</details>

具体来说，Perceptron 的北极星目标是构建物理 AI 基础能力，让我们能够实时感知、理解物理世界并与之交互。所以我们的北极星使命是连接物理世界和数字世界，本质上意味着我们的目标是：只要有设备、仪器、机器人、

<details><summary>Original English</summary>

So specifically, what we what we do at Perceptron, kind of our north star really is, we want to be able to build physical AI foundations that give us the ability to perceive, understand, and interact with the physical world in real time. And so, kind of the the north star mission is really to bridge the the physical and digital worlds, fundamentally meaning that our our goal is kind of wherever there is a a device, an instrument, a robot,

</details>

摄像头、传感器，我们就能为它提供智能。具体到“能够感知、能够推理、能够行动”这一范式，我们认为这是传统多模态建模的统一。我之前在 FAIR 工作了六年，当时的目标就是研究如何规模化多模态模型的训练配方。

<details><summary>Original English</summary>

a camera, a sensor, we're essentially there providing intelligence to it. And specifically, when we talk about this paradigm of being able to perceive, being able to reason, being able to act, we view this as kind of a a unification of traditional multimodal modeling. So I came from Fair. I was there for six years, and and and my target there was really to try to figure out how to scale up recipes for multimodal models.

</details>

所以我们早期开始做、并且在这个领域发表了很多论文的一个方向是早期融合（early fusion）。这个理念是尽量在早期就把所有模态引入进来，而真正的难点在于弄清楚如何正确地表示所有不同的模态——无论是输入端还是输出端，都能进行整体性的表示。

<details><summary>Original English</summary>

And so, one of the early things that we we started working on, and we've published a lot in this domain, was around early fusion. So this concept that you want to bring in all these modalities as early as you can, and and the real complexity there is trying to figure out what is the correct way to actually properly represent all the different modalities, both on the input and on on the output that you want to be able to represent holistically.

</details>

提到多模态模型时，大家想到的可能是 VLM。它能够接收图像、视频和一些文本，然后输出一些文本。它还有一些变体，比如 ER 模型，也就是具身推理模型（embodied reasoning models），能够输出一些定位点（grounding points），在空间理解或推理上表现更好一些。

<details><summary>Original English</summary>

And so, VLMs have kind of became the when I talk about multimodal models, you probably think of VLMs. So this is the ability to take in some image, video, and some text, and be able to output some some text essentially. And there's there's variations of this. There's there's models like the ER models, the embodied reasoning models, that are able to output maybe some grounding points that are able to do spatial understanding or reasoning a little bit better.

</details>

然后还有 VLA 这样的模型，把输出域从单纯的文本扩展到了动作。传统上，它们当然还是继续基于标准的 VLM 骨干网络构建的。虽然也有一些尝试想从 VLM 迁移到世界模型或世界动作模型之类的方向，但目前还没有特别丰硕的成果。

<details><summary>Original English</summary>

Then we have things like VLAs that extend kind of the output domain apart from just text to now actions. And these are traditionally, of course, continue to be built on by standard VLM backbones. Although there's been some efforts to try to migrate away from from VLMs to things like world models or world action models. Although nothing that's been super fruitful just yet.

</details>

再往后就是更有趣、更复杂的多模态模型变体，比如世界模型，它本质上是根据一些输入来输出视频，输入可以是图像或视频，也可以是图像、视频加动作。我要讲的最后一点是最近提出的一个概念，我们称之为语义世界模型（semantic world models），也就是它不真正输出什么东西，而是学习某种我们认为对未来有用的表示。

<details><summary>Original English</summary>

And then we get into kind of more interesting and complex variants of multimodal models like world models, where you essentially are outputting video from some inputs, and the inputs can be either image or video, or honestly, image, video, and actions. And the last point that I'll talk about is something recent, which we call semantic world models, which is you don't really output anything, but you learn some type of representation that you think is useful in the future.

</details>

我们理解的具身基础模型，实际上是一种框架，让你能够在同一个模型里同时完成标准感知、具身推理，以及控制的北极星目标。也就是说，能够在输入端跨不同感官模态进行推理，同时在输出端完成我刚才提到的绝大部分任务，全都统一在一个单一的模型中。

<details><summary>Original English</summary>

What we kind of view as an embodied foundation model is actually a framing that allows you to both do the standard perception, the embodied reasoning, and then the north star target of control all within one model. So being able to reason across different senses of modalities on the input and being able to do kind of most of what I mentioned on the output all within one single unified model.

</details>

### 挑战一：稀疏性与自然感知目标

接下来我很快讲两个挑战，这些是我们面临的基础研究挑战，我也会谈谈我们公司是怎么应对的，以及其他团队都在做什么。首先是纯视频建模的问题，比如一小时的视频。根据表示方式的不同，进来的视觉 token 可能有大约一百万个。

<details><summary>Original English</summary>

And so, very quickly, I'm going to talk about two challenges, and these are kind of fundamental research challenges that we face, and I'll talk about kind of how our company has approached this, and and and what other folks are doing in here as well. So the very first thing is think about purely if you're going to try to model something like video, like one hour of video. Depending on the representation, you might have something like one million visual tokens that are coming in.

</details>

但事实上，并没有什么真实标签（ground truth）能让你有效利用。当然大家也做过一些事情，比如提取字幕、从视频预测字幕，或者合成一些帧的标签、问它一些问题，但结果证明这是一种巨大的浪费。

<details><summary>Original English</summary>

The truth is is that there's not actually any ground truth that you can use effectively, right? So you can do things like, and people have done this, of course, like pull out the transcripts, predict the transcripts from the video, or or maybe synthetically label some frames, ask it some questions, and it turns out that this is kind of a humongous waste, right?

</details>

你可以想想输入到模型里的东西：进来一百万个 token，而你本质上只是在其中大约 0.2% 的 token 上计算损失。这从根本上就是有问题的。不管你怎么想办法去修补，本质上都是在注入错误的训练信号：要么信号太稀疏，要么太合成化，要么太无差别。

<details><summary>Original English</summary>

So if you think about what's going into your model, you have one million tokens going in, and you're essentially calculating a loss on something like you know 0. 2 percent of all the tokens that are going in. And so this is very fundamentally problematic, and and and the truth is is any way you try to figure out how to fix this, you're essentially injecting a wrong training signal. Either the signal is too sparse, it's too synthetic, or it's too indiscriminate.

</details>

除了合成数据增强之外，还有一种方法是预测每一个像素。这确实是一个非常稠密的信号，但它的注意力分配非常糟糕。你是在把一个背景像素和夹爪尖端、接触点、具体故障或物理规律当作同等重要的东西来处理。

<details><summary>Original English</summary>

And so approaches beyond just synthetic enrichment have been well, let's predict every single pixel. I mean, true, this is a very dense signal, but it actually very poorly allocates attention. There's you know you're comparing a you're treating a background pixel with the same degree of importance as you're treating a gripper tip or the contact points or the specific failures or the physics.

</details>

所以我们在 Perceptron 做的——这也是我们核心 IP 的一部分——是思考什么才是自然的感知目标（natural perceptive objective）。具体来说，我如何以一种非常自动化的方式，去预测我们认为在未来会很重要的感知信息（percepts）？举个例子，如果你有一个机械臂，你可以硬编码一个规则：夹爪尖端是一个非常有用的感知信息，可以预测它在未来的状态。

<details><summary>Original English</summary>

And so what we do kind of at Perceptron is, and this is kind of some of our core IP, is we think about what does a natural perceptive objective look like. So specifically, how can I predict a percepts that we think will matter in in the future in a very very automatic way? So as an example, you might hardcode something like, well, if you have a robotic arm, well, the the the tip of the grippers turns out to be a very useful percept that you can predict into the future.

</details>

大家也已经开始这么做了，比如 AI2 的 MOMO Act 团队做过，还有其他一些 VLA 也做过，但这依然是硬编码的感知信息。所以问题是，你能不能找到一种自动的方法，让模型在语义上自己学会这种非常独特的目标？事实上，我们已经找到了方法。我们今天不会在这里分享具体怎么做，但这只是提示一下我们是如何处理稀疏性问题的。

<details><summary>Original English</summary>

And folks have started doing this, like the MOMO Act folks from AI2 have done this. There are other VLAs that have done this, but this is still a hard coded percept. So the question is, can you figure out an automatic way that the model semantically is able to learn this very unique objective? And the truth is, we have figured out a way. We're not going to share how we do it here, but this is just kind of hinting at how we approach the the problem of of sparsity.

</details>

### 挑战二：上下文膨胀与稀疏路由

我们花了很多时间关注的第二个核心问题是上下文膨胀（context bloat）。如果你有常开的摄像头，有不会停下来等待的机器人，你本质上就需要在非常非常长的 token 序列上进行推理。文本相对稠密，而视频相对稀疏。

<details><summary>Original English</summary>

The the second core problem that we've spent a lot of time focusing on is is context bloat. So if you have always on cameras, if you have robots that don't necessarily wait, they don't stop, you're essentially having to reason over a very very long very long amount of tokens, and and so text is relatively dense, and video is relatively sparse.

</details>

所以问题是，有没有什么架构上的突破，能让你从原生层面解决这个问题，而不是仅仅在合成层面去想办法修复这种不平衡？有几件事可以做。一个核心的第一性原理是，你需要开始把不同的模态完全分开训练。你不能把文本 token、图像 token、音频或视频 token 当成一样的东西。

<details><summary>Original English</summary>

And so the question is, are there architectural breakthroughs that are there in order for you to be able to deal with this problem problem natively, rather than just trying to on some synthetic level figure out how to fix this imbalance? And so there's a couple things that you can do. One kind of core first principle is you need to start training different modalities as completely different. So you can't treat text tokens as the same as image tokens as the same as audio or or video tokens.

</details>

所以你可以开始考虑空间压缩（spatial compression）或 token 压缩。大家会做一些很笨的事，我们一开始也做过那些笨事，而且确实管用。你可以考虑对视频或图像按 patch 做平均表示，这样能拿到一些不错的压缩率，最高能到 10 倍。

<details><summary>Original English</summary>

So one thing that you can start thinking about doing is focusing on spatial compression or token compression. And people do really dumb things, and we started off doing the dumb things, and it does work. You can start thinking about averaging, you know, patch wise representations across a video or an image, and you can start getting some interesting compression rates, you know, up up up to 10x.

</details>

但这终究还是个权宜之计，目前还没有被广泛采用的架构方法能真正解决这个问题。过去几个月里，我们发布了我们认为用来应对不同稀疏度的方法，那就是让模型自己决定该看哪些 token、不该看哪些 token。为此我们发表了数据稀疏混合专家（data sparse mixture of experts）论文，本质上就是做这件事的。

<details><summary>Original English</summary>

But still, this is relatively of a hack, and there's there's not you know well used architectural methods to actually solve this. So what we've done in in the last couple of months, we've released what we think is our approach to dealing with varying degrees of sparsity, which is just let the model figure out what tokens it should look at and what tokens it shouldn't look like. And so we released our data sparse mixture of experts paper, which essentially allows you to do this.

</details>

模型里有一个路由器（router），能够预测应该输入哪些 token、跳过哪些 token，而且让我们能够在所有不同层中“免费”做到这一点。事实证明，如果你让模型自己去学，不硬编码太多显著的架构先验，模型真的能学会。

<details><summary>Original English</summary>

It allows the model. Well, there's a router in the model allows it to actually predict what token I should input, what token I should skip, and it allows us to do it kind of for free through all the different layers. And it turns out that if you just let the model learn, if you're not actually hardcoding any significant architectural priors, the model actually does learn.

</details>

如果你把模型使用的数据稀疏计算可视化出来，就会看到模型本能地学会了聚焦在信息密度非常高或者与任务相关的区域。在右上角可以看到，模型决定聚焦在图表上，而你作为人类其实也会放大去看这里，因为这很可能就是这张图里最有趣的部分。

<details><summary>Original English</summary>

So if you end up visualizing the data sparse compute that our models use, you actually see that our models innately learn to start focusing on very high density information or task relevant information. So in in upper right, you can kind of see that the model decides to focus in on the graph, which actually you as a human would also kind of zoom into because this is likely what's interesting within the figure.

</details>

而且它甚至还能实现任务相关的分配。看左下角，如果你只问一个非常笼统的问题，注意力图会分散在整张图像上，因为模型不知道该怎么合理分配算力。

<details><summary>Original English</summary>

And it turns out that even task dependent task dependent allocation ends up happening as well. So if you look at the bottom left, if you just ask you know very very general question, you're kind of going to see an attention graph that is throughout the whole image. So the model just doesn't know what the proper way to allocate compute is.

</details>

但同时，如果你让它把所有水果都分割出来，就能看到它会把更多 token 分配给它认为是水果的区域。这是我们采用并发表的一个非常巧妙的技巧，其他人也开始用了：在架构中嵌入一些先验，用来处理模态之间的稀疏度不平衡，但又不能太僵化，以免妨碍模型原生学习。

<details><summary>Original English</summary>

At the same time, if you ask it to do something like you know segment out all the fruit, you can see that it's going to allocate more tokens to what it thinks are fruit tokens. And so this is a very nice and clever trick that that we use and we've published, and and other folks are starting to use around embedding priors into the architecture that are useful to deal with the sparsity imbalances of your modalities, but not too harsh to the point that the models aren't actually learning natively.

</details>

### 具身基础模型发布与 agent 能力

我们把所有这些东西整合在一起，大家可能已经看到发布了：几周前我们发布了我们认为是第一个具身基础模型的产品。这个模型基本上达到了 Gemini 3.1 Pro 的前沿水平，在具身推理上甚至比 Gemini 更强，而且成本大约便宜 15 倍。它本质上是在我们收集的 1 PB 数据集上训练出来的，涵盖了一切内容。

<details><summary>Original English</summary>

And so kind of we we put all this together, and you guys might have seen the release, but we essentially released our our our model, which was what we consider to be the first embodied foundation model a couple weeks ago. And this model is essentially frontier with respect to Gemini 3. 1 Pro. It's actually better than Gemini embodied reasoning, and it's something like 15 times cheaper, and it's essentially trained on this one petabyte dataset that we've collected across literally everything.

</details>

从互联网抓取数据，到我们自己的定制中期训练配方和合成数据流水线，我们有 1 PB 的数据，跨越文本、图像、视频和轨迹（trajectories），而且这些轨迹非常通用，可以是桌面操作轨迹，也可以是玩视频游戏的轨迹。事实证明，当你开始这样做之后，一些非常有趣的性质就会涌现出来。

<details><summary>Original English</summary>

It's a from from internet crawls to to our own custom mid training recipes or synthetic data pipelines. We have this one one petabyte of data across text, images, videos, trajectories, and these trajectories can be very very general. It could be desktop use trajectories. It can be playing a video game trajectory. And it turns out that once you start doing these things, very interesting properties end up emerging.

</details>

我们看到的最明显——事后看也觉得很理所当然——的一个性质是，你可以开始把经典的计算机视觉任务当作 agent 任务来做了。在这个例子里，我们把目标检测重新定义为 agent 任务。我们的模型可以写代码，可以要求放大特定区域，可以调整对比度，你可以在这里看到这是一个非常难的问题。

<details><summary>Original English</summary>

And so the the biggest property that we kind of saw, which is kind of obvious in retrospect, is that you can actually start thinking of doing classical CV tasks as being an agentic task. And so in this case, we essentially reframe detection as an agentic task. So our model can you know write code. It can it can ask to zoom in into specific portions. It can change the contrast, and you can actually see here this is a very hard problem.

</details>

我记得 Reddit 上专门有个板块，全是这种在图像里找极难发现物体的题目。我们的模型在这方面做得非常好，但它是以 agent 的方式做的。这不是经典的那种直接检测一个框，而是模型自己决定需要分块查看、需要改变对比度，它先在这里提出一个框，然后提高对比度，最后找到了那只鸟。

<details><summary>Original English</summary>

I think there's a whole Reddit subreddit of these problems of trying to find very hard objects in images, and our models essentially do this very well, but they do this in an agentic sense. So this isn't the this isn't a classical you know detect this one box. This is the model actually deciding that it needs to tile things up, it needs to change the contrast, it proposes a box here, and here it yeah increases contrast, and it can find the bird.

</details>

再说一次，这就算对人类来说也很难——而人类在感知任务上已经非常强了。这一切都源于我们拥有原生的具身模型，它真正理解如何去看不同的模态。那么顺着往下讲，这和整个物理 AI 在机器人领域的大方向有什么关系？我从 GDM 团队那里“偷”了这张幻灯片。

<details><summary>Original English</summary>

So again, very hard to do if if like even for a human, and humans are very good at perceptive tasks, this is a relatively tough thing to do. And this all comes from just having natively embodied models that actually understand how to look at different modalities. And so, following up, kind of how does this relate to the general physical AI stance around robotics? So I kind of stole this slide from from GDM folks.

</details>

我们在机器人 agent 系统中开始看到一种分离：一边是具身推理模型（或者叫编排器 orchestrators），另一边是触觉策略模型（tactile policy models）。可以这样想：如果我要做一杯咖啡，需要三分钟，一种做法是强迫整个 VLA 自己去弄清楚怎么完成这个任务；另一种做法是，

<details><summary>Original English</summary>

And so one thing we we're starting to see from kind of robotics agentic systems is this separation between what we call kind of embodied reasoning models or orchestrators and tactile policy models. So you can think of problems as like you know if I have a if I'm making coffee and that takes me three minutes to do, I mean, one thing I can do is try to force my whole you know VLA to try to figure out how to do this individual task, or what I can use,

</details>

我用一个编排器模型把任务拆解成子任务，上面再跑一个触觉控制策略。在纯 VLA 和这种 agent 系统之间存在一个完整的光谱。但我想重点强调的是，具身推理实际上是一个非常有趣且复杂的问题，目前还没有被完全解决。

<details><summary>Original English</summary>

I can have an orchestrator model that breaks up this tasks into subtasks, and there's a tactile control policy that's running on top, and there's kind of a full spectrum between you know full VLA only all the way to this kind of agentic system. But the main thing I'm trying to highlight is that embodied reasoning is actually a very interesting and complex problem that is yet to be solved.

</details>

话虽如此，我们的模型在具身推理上依然处于前沿水平，也正因为如此，我们开始看到以前没见过的很酷的东西。这是一个具体的例子：做非常复杂的机器人数据标注（不是第一人称视角的）。你可以看到模型在视频的不同部分之间跳来跳去，剪辑片段，判断字幕是否正确，

<details><summary>Original English</summary>

That being said, our models continue to be frontier on embodied reasoning, and because they're frontier, we start seeing really cool things that we haven't seen before. Here's a concrete example of doing very complex egocentric or not egocentric, but this is robotic data annotation, and you can kind of see here the model is jumping around, looking at different portions of the video, you know, clipping it, figuring out whether or not the captions are correct,

</details>

然后自我验证。我们能做到这一切，是因为自回归模型速度快，而且比市面上其他任何方案都便宜得多。如果用 Gemini 来处理这个视频，大概需要几美元，而用我们的模型可能只要几美分。这些都源于拥有我们以前在其他模型上从未见过的前沿具身推理能力。

<details><summary>Original English</summary>

self verifying, and we can all do this because AR models are fast. They're significantly cheaper than anything else that's out there. So if you try to do this with Gemini, this video would probably cost you a couple of dollars, or for us, it's probably in the cents. And these all kind of emerge from being able to have these frontier embodied reasoning capabilities that we just previously have not seen from other models.

</details>

### 新 Scaling Laws：视频替代遥操作

好，接下来我可能会分享我们迄今为止最大的研究突破，未来几周我们应该会在 Twitter 上分享更多细节。我们发现，具身基础模型存在新的 Scaling Laws。这些模型可以联合进行基于控制的训练、轨迹训练、感知训练和具身推理训练。

<details><summary>Original English</summary>

Um, okay, probably going to share the the biggest research breakthrough that we've had, and I think we'll we'll share more of this in upcoming weeks, probably on Twitter. But one thing that we found is we've we've we've discovered new scaling laws for embodied foundation models. So these are models again that you can jointly do control based training, you can do trajectory training, you can do perceptive training, you can do embodied reasoning training.

</details>

只要你弄清楚如何正确地把这些混合在一起、用什么正确的目标，你就能看到一些以前从未见过的非常有趣的杠杆。我要讲的具体杠杆是：可以用通用的视频预训练数据来替代遥操作（teleop）数据。大家都知道遥操作数据非常昂贵，每小时大约要 100 美元。

<details><summary>Original English</summary>

If you just figure out what the right way to mix this all together is and the right objectives to use, you actually start seeing very interesting levers that you maybe previously haven't been able to see before. So the concrete lever that I'll talk about is this ability to trade this ability to trade general video pre-training data for teleop data. So kind of as we know, teleop data is very expensive. It's on the orders of you know 100 dollars per hour of data for 100 you know dollars.

</details>

我可以收集多得多的视频预训练数据。这张图展示的是：如果你只训练纯 VLA、纯策略模型，你会受限于一个区间。虽然依然有 Scaling Laws，更多遥操作数据确实能带来收益，但这种收益远不如你真正训练这种统一的具身基础模型来得显著。

<details><summary>Original English</summary>

I can collect significantly more video pre-training data, and so what this graph is showing is that if you're just training pure VLAs, pure policies, there's this band that you have. So you do actually still have scaling laws. So you do get benefits from more more teleop data. That being said, the benefits are not as substantial as if you are really training these unified embodied foundation models.

</details>

这就是图表下半部分展示的内容。我们得到的非常酷的杠杆是：如果你有 10 倍多的视频预训练数据，基本上就可以减少 10 倍的遥操作数据。到目前为止，这在我们公司现有的算力规模下一直成立，我们也会继续探索能把具身基础模型推进到多远。

<details><summary>Original English</summary>

And so this is what kind of the bottom bottom half of the graph is, and the really cool kind of lever that we get is you can essentially trade 10x less teleop data if you have 10x more video pre-training data, and so far this is kind of held for the amount of compute that our company has, and it will be continuing to to kind of push the fold on how far you can push these embodied foundation models.

</details>

这里是几个策略运行的视频，希望未来几周我们能开源其中一个较小的模型。这些都是原生运行在同一个模型里的，它既能做具身推理来弄清楚任务，又能直接输出控制 token。你可以看到动作还有点抖动，但没关系。

<details><summary>Original English</summary>

So here's a couple of videos of of a policy that hopefully we'll we'll we'll open source one of the smaller models in a couple of weeks, but this is all running natively within a single model that is capable of doing the embodied reasoning in order to figure out the task. Actually, is outputting control tokens. You can see it's a little bit jittery, but that's okay.

</details>

希望规模化之后能解决这个问题。而且你能看到一些非常复杂的任务，我认为以前对纯 VLA 来说真的很难做到。看右边的视频，这要求模型真的读出书名，知道这本书是什么类型，然后把它正确放进对应的箱子里。

<details><summary>Original English</summary>

Hopefully, we'll be figured out at scale, and you can actually see very complex tasks that previously I think would be really tough for pure VLAs to do. So I think if you look at the right hand video, this is requiring the model to actually read the title of the book, have the knowledge about what type of book this is, and then properly allocated within one of the bins.

</details>

这是一个跨越感知和控制的多步任务，如果你用的是纯端到端控制模型，它意识不到为了完成任务需要先完成哪些不同的感知子任务，那就真的非常难。挺酷的，而且它开箱即用的零样本（zero-shot）效果也还不错。所以我们很期待在未来几周——大概七月的某个时候——把它交到大家手里。好，接下来留几分钟给大家提问。

<details><summary>Original English</summary>

So this is actually a multi-step task between perception and control that is really really tough to do if you have a kind of a pure end-to-end control model that is not aware of the different perceptive tasks that it needs to accomplish in order to do this task. Yeah, it's pretty cool. It also works zero shot relatively well out of the box, so we're excited to get this in the hands of folks in in a couple of weeks, sometime in July. Um, yeah, going to leave a couple of minutes for for for

</details>

### 问答：时间理解、鲁棒性与知识库

不过如果大家感兴趣，欢迎联系我们。我们公司有一件很酷的事，就是会向有限的一批合作伙伴开放 Mark One 权重，也就是我们更大的具身基础模型的权重。所以给我发邮件，或者在 Twitter 上私信我，怎么方便怎么来。好，现在还有几分钟可以提问。问题是：我们是怎么把时间理解做到这种程度的？

<details><summary>Original English</summary>

general questions, but if you guys are interested, let's let's connect. So one cool thing that we do with our company is we actually for a limited set of partners give access to our Mark One weights. We give access to our larger embodied foundation models weights. So email me, DM me on Twitter, whatever is easier, and then yeah, I'll open up. There's a couple minutes left for for questions. Yeah, I think it's it's so yeah. So the question is, how are we able to nail temporal and understanding

</details>

好问题。老实说，还没有完全搞定，要做到可以可靠部署的程度，还有很多工作要做。核心在于怎么考虑上下文管理。你的上下文相对有限——虽然这里的模型有一百万上下文，但用高帧率视频很快就会填满。所以你必须开始思考有没有什么有趣的方法。

<details><summary>Original English</summary>

to this degree? It's a good question. I mean, to be honest, it's not nailed, so there's still a lot of work to actually get it to a place where you can reliably deploy. The the core thing is how do you think about context management? So you have a relatively limited context. So I think the the the models here have one million contexts, but that's relatively easy to fit in with the you know high FPS video. And so you have to start thinking about are there interesting things that you can do?

</details>

我随便举个例子，这是我们以前做过、后来已经跨过去的方法：怎么看待关键帧（keyframes）和增量帧（delta frames）？怎么通过权衡这两者来管理上下文？然后你会开始思考，在预训练目标里，怎么原生引入那些我认为对机器人任务有用的东西。举一个很基础的例子，连 Gemini 模型以前都觉得很吃力——我觉得新版本应该

<details><summary>Original English</summary>

I'll throw something out there. We we used to do this, but we got past this. But like, how do I think about like keyframes versus delta frames? How can I manage my context by training these two off? And then you start thinking about during your pre-training objective, how can I start kind of natively ingesting things that I think will be useful for the robotics tasks? So for example, a very basic thing that even kind of the the Gemini models used to struggle at. I think the new ones are

</details>

挺不错了——但要分辨方位关系，比如左右，如果只靠互联网规模的抓取数据是非常难学会的，因为互联网上没人会去标注“这个物体在那个物体左边”或“在它下面”。所以早期就认真考虑数据分布，能让你相对较快地获得这种能力。而且具身推理（ER）本来就是我们非常具体的重点，这也是为什么我觉得我们能用相对更少的算力超过 Gemini ER。

<details><summary>Original English</summary>

pretty good, but being able to tell cardinalities, so like left and right, is very hard to tell if you do internet scale crawls because no one on the internet is necessarily labeling things as you know this object is to the left of this object, it's below this object. So really thinking about data distributions early on gives you this ability relatively quickly, and it's also like ER. This type of embodied reasoning was a very concrete focus with us, which is why I think we were able to kind

</details>

我们看到的最酷的鲁棒性体现在这里：对于 VLA 模型来说，如果你拿一个国内的开源模型去微调某个特定策略，哪怕你只是换一下桌子的背景，策略就会直接失败。而真正有趣的是，如果你做这种感知和控制的联合建模，

<details><summary>Original English</summary>

of surpass Gemini ER with relatively less compute. Yeah, so probably the coolest robustness that we've seen is that for VLA model specifically, like if you go and you take one of the Chinese ones and you try to fine tune it for a specific policy, if you just change the background of the I don't know, even like in the table, if you change the the background of the table, the policy will actually fail. What's really interesting if you do this type of joint perceptive and control modeling,

</details>

你对这类误差的鲁棒性会强得多，或者光线打过来的角度稍微变一点也没那么容易挂。我们主要把这看作是对背景变化的鲁棒性，这是传统模型不一定具备的。不过我也不想过度吹嘘，这依然相对较难。如果我直接拿个手电筒往其中一只机械臂上照，它大概还是会失效。但把这些东西联合建模确实有很大帮助。

<details><summary>Original English</summary>

you're much more robust to these types of errors, or if the light is hitting it a slightly different way. And I think we primarily view this as robustness to background in a way that I think traditional models don't necessarily have. That being said, I'm not going to overclaim. Like I mean, like it's still relatively hard. I think if I was going to go and shine a flashlight into one of the one of the arms, it's probably not going to work. But being able to jointly model these things helps a

</details>

我们也做了很多在线数据增强，比如伪造某一个臂上摄像头关掉了，或者伪造从某个方向射进来的阳光。我们在训练中做这些事来提升鲁棒性，但最大的收益还是来自把早期融合范式引入到机器人领域。哦，知识库方面，如果你想给图像、视频加字幕，它的效果相对不错。

<details><summary>Original English</summary>

significant amount. We also do a lot of online augmentation, so so we do actually you know fake I don't know one of the one of the arm cameras being off, right? We fake you know sunlight coming in from a certain direction, right? So we do these things during training to improve robustness, but the big gains come from taking this early fusion paradigm and then moving it into the robotics domain. Cool. Oh, knowledge bases, it's useful for like I mean, if you want to caption images, videos, it's

</details>

我们和机器人领域的合作伙伴一起做这种非常复杂的第一人称视角标注。所以它不一定是构建在某个本体（ontology）之上的，而是能够做非常深入的结构化提取。我觉得我们的模型在这方面非常擅长。顺便说一句，我这里展示的所有东西基本都有公开 API，大家可以去玩玩，基准测试也是公开的。我时间到了，他们要掐我麦了，大家可以到外面找我聊。谢谢大家。

<details><summary>Original English</summary>

relatively well. We work with robotics partners for like very complex egocentric annotation like this. So it's not necessarily building on an ontology, but being able to do kind of very deep structured extraction. I think our models are very good at. Yeah. By the way, everything that I kind of showed here is kind of public APIs, so you can go play around with it. The benchmarks are public. I think I'm out of time. They're cutting me off, so I can talk with folks outside. But thank you, guys.

</details>