---
author: EO
date: '2026-12-28'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=9Fx-esx3mAw
speaker: EO
tags:
  - robot-learning
  - world-model
  - foundation-model
  - entrepreneurship
title: Dream Labs 创始人讲述从 NVIDIA 离职创业及机器人大脑技术
summary: Dream Labs 联合创始人 Joe Jang 等人讲述从 NVIDIA 离职创业经历，介绍其构建的零样本泛化机器人大脑模型 Dream1 及公开 API，并探讨与 OpenAI Astra 等竞品的关系及行业趋势。
insight: ''
draft: true
series: ''
category: ai-ml
area: tech-engineering
project: []
people:
  - Joe Jang
  - Yuliang
  - Cason
  - Jensen
  - Yuhong
companies_orgs:
  - NVIDIA
  - Dream Labs
  - OpenAI
  - Beeper
products_models:
  - Dream Labs
  - Dream1
  - DreamZero
  - DreamGen
  - DreamDoJo
  - Astra
  - Fable
  - Gemini Robotics
  - RT-2
  - SO-101
media_books:
  - CoRL
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
NVIDIA 是世界上最大的公司。他们的机器人团队是 Frontier。

<details><summary>Original English</summary>

NVIDIA is the largest company in the world. Their robotics team is Frontier.

</details>

>> 在 NVIDIA，我负责 world model 团队。

<details><summary>Original English</summary>

>> At NVIDIA, I led the world model team.

</details>

>> 我大概是第四或第五名全职员工。

<details><summary>Original English</summary>

>> I was probably around like fourth or fifth full-time employee.

</details>

>> Jensen 说服我们转向 Physical AI。那次和他聊了什么？

<details><summary>Original English</summary>

>> Jensen persuaded us to pivot for physical AI. What this talk with him?

</details>

>> 我好像没怎么跟别人说过这件事，但他给我发邮件说，别离开 NVIDIA。但我们还是直接发了辞职信，就这么离开了。

<details><summary>Original English</summary>

>> So, I think I haven't really [music] told this to a lot of people, but um he emailed me and said, don't leave NVIDIA. But we all just sent our resignation letter and we just left.

</details>

>> 离开 NVIDIA 的时候，我们一无所有。

<details><summary>Original English</summary>

>> When we left NVIDIA, we have nothing.

</details>

>> 我们没怎么睡觉，每天睡 3 个小时。

<details><summary>Original English</summary>

>> We didn't really get a lot of sleep, 3 hours per day.

</details>

>> 和巨头实验室相比，我们没有那么多钱，也没有那么多人，但我们拥有的人都极度专注。

<details><summary>Original English</summary>

>> Compared to a giant lab, we don't have as much money or or or people, but the people we do have are laser focused.

</details>

>> 有些人问我，你为什么要创业？我只想让他们问自己一件事：你觉得做这件事酷吗？酷到超级兴奋，甚至洗澡或吃饭的时候都想着怎么解决它？

<details><summary>Original English</summary>

>> Some people ask me, why why you do startup? The only thing I want them to ask themselves is, do you feel cool to do this stuff? Like super exciting, like even you taking a shower or eating, you won't solve it.

</details>

>> 我深信，再过二三十年，机器人的数量会超过人类。我们真的想成为解决机器人问题的人。我们在四月创办了公司，融资大约 9000 万美元。目前我们的用户来自 72 个国家、900 个城市，仅今天上午我们就完成了超过 600 万次推理调用。

<details><summary>Original English</summary>

>> I had a strong conviction that there will be more number of robots than [music] humans in like 20, 30 years. We do want to be the ones to solve robotics. We started the company about back in April, fundraise about 90 million. We currently [music] have users from 72 countries, 900 cities, and we made over uh 6 million inference calls just this morning.

</details>

>> 但机器人领域的风向一直在变。

<details><summary>Original English</summary>

>> But the robotics spirits keep changing.

</details>

>> Fable 5.2

>> Gemini Robotics 2.0

>> OpenAI 的 Astro 模型在机器人领域的表现强得令人震惊。

<details><summary>Original English</summary>

>> OpenAI's Astro [music] model is shockingly good at robotics.

</details>

>> Agentic robotics 是个非常热门的话题，在 CoRL 上也是个大热门。

<details><summary>Original English</summary>

>> Agentic robotics is a huge topic. It's been a huge topic in Coral as well.

</details>

>> 机器人的 ChatGPT 时刻什么时候到来？结果 GPT 的机器人时刻先来了。

<details><summary>Original English</summary>

>> When is ChatGPT moment for robotics? Robotics moment for GPT arrived first.

</details>

>> 我知道大家现在很恐慌，但我们只是有了更多武器、更多工具。

<details><summary>Original English</summary>

>> I know uh people are panicked now, but we just have more [music] weapon, more tools.

</details>

### Dream Labs 简介与办公空间

>> 我叫 Joe Jang，是 Dream Labs 的联合创始人兼 CEO。Dream Labs 正在构建能够零样本泛化到未见过环境、任务和机器人的机器人基础模型，而且价格非常实惠。我们每小时收费 3 美元，让甚至没有机器人背景的人也能开始用机器人去解决他们想解决的任务。

<details><summary>Original English</summary>

>> My name is Joe Jang. I'm the co-founder and CEO of Dream Labs. Dream Labs is building uh robot foundation models that could zero shot generalize to unseen environments, tasks, and robots at a very affordable price. We [music] charge $3 per hour so that we can enable people without even robotics background to start using robots to [music] solve tasks that they want to solve.

</details>

>> 这是一间两层楼的办公室。这个区域主要是我们的桌面区，我们在这里做一些评估和数据采集。这里基本就是机器人游乐场。

<details><summary>Original English</summary>

>> This is a two floor office. So this area is mainly most of our tabletop We do some uh evaluation, data collection. This is basically the robot playground.

</details>

我们这里有一台连着互联网的机器人，还有一台全天候运行的直播摄像头。我们把模型 24/7 部署在网站上，你可以随心所欲地给机器人大脑发提示词。这不是演示 demo，而是你可以直接试用。

<details><summary>Original English</summary>

So, we have one of the robots here which is connected to the internet and you have a live stream camera running all that time. We just host our model here 24/7 in our website and then you can just prompt the robot brain as much as you want. This is no demo. This is just you can try it.

</details>

你想拿起什么、插入什么、倒点什么都可以。比如这里有各种在家里或工厂里可能遇到的常见物品，也有我们随机想出来的点子。我们就是想把它们组合起来，模拟人们使用我们 API 时的真实世界场景，而不是只专注于某一个特定任务，比如叠衣服或者收拾桌子。

<details><summary>Original English</summary>

You want pick up something, insert something, pour something. For example, there are different most of the common objects we may have we may face in our house or in the factory or like random ideas we propose. We just want to combine them to simulate the real world when the people use our API instead of like only focus on one specific task, like folding or like table busting.

</details>

>> 你们是什么时候做这个游乐场的？这个想法从哪来的？

<details><summary>Original English</summary>

>> When did you make playground and where is this idea from?

</details>

>> 其实第一天就决定好了。我们真的很想证明，如果它真的是一个通用机器人大脑，它可能不完美，但我们应该让大家来试试看。

<details><summary>Original English</summary>

>> Yeah, it's actually decided at day one. So, we really want to show if it's a really general purpose robot brain, it may not perfect, but we should let people try it.

</details>

>> 我是 Yuliang，Dream Labs 的联合创始人之一。如果非要给个头衔，我大概是首席机器人官。我大概是 GEAR 团队的第四或第五名全职员工。我们在那里做的事有点像创业，但背后有 NVIDIA 强大的资源支持。

<details><summary>Original English</summary>

>> I'm Yuliang, one of the co-founder of Dream Labs. If you need a title, I'm like chief robot officer. I was probably around like fourth or fifth full-time employee in uh the gear team. We kind of ran something at startup but with a strong backing of resources from Nvidia.

</details>

>> 失败了。

<details><summary>Original English</summary>

>> It failed.

</details>

>> 在研究文化或创业文化里，我们需要鼓励失败，鼓励大家分享行不通的事情。在日常生活中也一样，我们应该分享局限性，分享行不通的事情，而不只是分享成功的东西。因为行不通的事情可能更有价值，它能让我们知道为了取得进展，什么事情不该做。

<details><summary>Original English</summary>

>> In a research culture or a startup culture, we need to encourage failure, encourage people to share about things that doesn't work. In general in life, we should share about uh limitation, things that doesn't work. It's not just things that work because things that doesn't work can be more valuable because we know what we shouldn't do in terms of uh making progress.

</details>

>> 我们能试试让这台机器人抓起这个头吗？

<details><summary>Original English</summary>

>> Can we try to make this robot grab this head?

</details>

>> 哦，可以啊。

<details><summary>Original English</summary>

>> Oh, yeah.

</details>

>> 你想试试吗？

<details><summary>Original English</summary>

>> You wanna try?

</details>

>> 当然想。

<details><summary>Original English</summary>

>> Yeah, of course.

</details>

>> 绝对不是完美的。

<details><summary>Original English</summary>

>> 100% not perfect.

</details>

>> 把它放进篮子里。

<details><summary>Original English</summary>

>> Put it in the basket.

</details>

>> 哦。

<details><summary>Original English</summary>

>> Oh.

</details>

>> 太棒了！

<details><summary>Original English</summary>

>> Let's go.

</details>

>> 它抓住了！是我的头。你们在构建机器人大脑。什么是机器人大脑？

<details><summary>Original English</summary>

>> He grabbed it. [laughter] It's my head. You're building robot brain. What is robot brain?

</details>

### 什么是机器人大脑

>> 这么说吧，在

<details><summary>Original English</summary>

>> Let's see. In

</details>

>> 行业里有很多这类任务，对吧？在大脑的设计上，非常传统的方式是解耦出很多规则，我们称之为基于规则的方法。

<details><summary>Original English</summary>

>> the industry, there are a lot of this kind of tasks, right? So in the brain, uh very traditional way is like it decouple a lot of rules. We call like maybe rule based.

</details>

>> 要让它工作起来，你需要编程告诉机器人该做什么。这无法规模化。每台机器人都有不同的夹爪、不同的摄像头，各种各样的差异。

<details><summary>Original English</summary>

>> To make it work, you need to program what the robot should do. It's not scalable. Each robot will have different grippers, different cameras, all this kind of thing.

</details>

>> 然后大家可能会想，好吧，我不想为每个任务都收集大量数据，这真的很难。是时候借用一些其他知识了。知识从哪来呢？

<details><summary>Original English</summary>

>> And then people may think, okay, I don't want to gather a lot of data for each task, right? This is really [music] hard. It's time to borrow some other knowledge. Where will the knowledge from?

</details>

一种方式就是我们所说的 VLA。VLA 是从视觉语言模型（VLM）那里借用先验知识。当然，你能从语言里带来很多知识，但它很难泛化到新任务上。机器人是一个非常复杂的 3D 任务，需要很多常识，需要了解世界是如何演变的。这类知识未必容易从语言模型里获得。

<details><summary>Original English</summary>

Like one way is uh we call it VLA. So VLA is kind of borrow the prior knowledge from vision language [music] model. Of course, you you bring a lot of knowledge from language, but it's really hard to generalization to new tasks. Robotics a really 3D complex task. It needs a lot of common sense. It need a lot of like how the world evolve. Those kind of knowledge may not easy to gather from language model.

</details>

这就是为什么我们尝试说，好吧，与其直接从语言借用知识，不如从 world model 借用知识？这就是 world action model 的由来。关键区别在于，我们不只输出动作，还输出未来的世界状态。就像下一帧，world model 已经模拟出了世界会如何演变。

<details><summary>Original English</summary>

That's the reason we try say, okay, instead of directly borrow knowledge from language, why not like borrow knowledge from like world model? Like that's where we have like world action model. The key difference is we don't only output action, we also output the future world. Like next frame, the world model already simulate how the world will evolve.

</details>

举个例子，我要抓取这个东西。如果我想把这杯水倒进一个大盘子里，我需要把它抬起来，移动，然后旋转倒出来，对吧？这些知识可能已经从 world model 本身学到了。我们提出了 world action model 这个概念，并在 NVIDIA 时期就把它开源了。

<details><summary>Original English</summary>

For example, I will grasp this one. If I want to pull this cup of water into a big plate, I need [music] to lift it up and then move and then pull like rotate, right? Those knowledge may already learn from the world model itself. And we call the term what action model and open source it uh back at NVIDIA.

</details>

>> 现在如果你去问很多人，大家基本都同意，从视频模型预训练的下一状态预测中继承来的先验知识，要强大得多。

<details><summary>Original English</summary>

>> Now, if you ask a lot of people, it's pretty much agreed upon that inheriting the the priors from next state prediction from the video model pre-training is just much more stronger priors.

</details>

>> 这可能是个蠢问题，但为什么机器人要从视频里学习？

<details><summary>Original English</summary>

>> This might be a dumb question, but why should a robot learn from a video?

</details>

>> 我觉得有两个原因。第一，我们的方法依赖于大规模且多样化的数据，而机器人数据在形态上既不多样，规模也不够，采集起来还非常昂贵。第二，视频能帮你理解世界是怎么运转的，因为它直接展示了世界的运转方式。

<details><summary>Original English</summary>

>> I guess there's two reasons. First is that our methods rely on having large scale data and diverse data. And robot data does not exist in any diverse form factor or at scale, and it's very expensive to collect. And the second thing is that it helps you understand how the world works because it shows how the world works.

</details>

>> 我开始

<details><summary>Original English</summary>

>> I started

</details>

>> 我的职业生涯、研究经历是从 NLP 起步的，也就是做 LLM。2023 年，第一代机器人基础模型 RT-2 开始出现。当时非常混乱，现在也依然混乱。当一个领域很混乱、没有共识的时候，也就意味着有机会真正推动这个领域向前发展，产生巨大影响。这就是吸引我进入机器人领域的原因。

<details><summary>Original English</summary>

>> my career, a research career in NLP. So that's creating LLMs. In 2023, the first generation of robot foundation models started to come out, RT-2. It was very chaotic. It's still chaotic now. When a field is chaotic, there's no consensus. So there's also an opportunity to really push the field forward and make a huge impact. So that's what really uh drawn me to the field of robotics.

</details>

读博第一年结束后，我加入了 NVIDIA，把博士学业先搁置了。在 8 个月前创办这家公司之前，我在 NVIDIA 工作了大约两年。我加入 NVIDIA 只有一个原因：当像 Sora 这样的视频模型刚开始出现时，人们可以上传一张图片并输入提示词，它就能从那张图开始生成视频。而那张初始图片可以是任何东西。那为什么不能是机器人呢？如果你上传一张机器人的初始图片并给它提示词，你就能控制机器人移动。对我来说，这非常清楚，这就是我们在机器人领域实现泛化的方式。

<details><summary>Original English</summary>

After my first year of PhD, I joined NVIDIA and I put my PhD on pause and I've been working at NVIDIA for about 2 years before starting the company uh 8 months ago. There was one reason why I uh joined NVIDIA. When video models started first coming out like Sora, people can upload an image and prompt it and it will generate a video starting from that image. And that initial image can be anything. So why not robots? So if you upload an initial image of a robot and you prompt it, you can control the robot to move. And to me, it was very crystal clear this is how we're going to enable generalization in robotics.

</details>

有一天我看了一期 Jensen 的播客，他说，如果你能预测下一个像素，你就能预测动作。这就是 world action model。他在 2024 年就这么说了，甚至在研究界还没证实这一点之前。后来我负责 world model 团队一年半，主导了 Dream 系列模型：DreamGen、DreamDoJo，我主导的最后一个模型是 DreamZero。

<details><summary>Original English</summary>

I saw a podcast one day of Jensen and he said, if you can predict the next pixel, you can predict the action. That's world action model. He said that in 2024 before even like this was proven in research. I ended up leading the real model team for a year and a half. I led the dream series of models, the DreamGen, DreamDoJo, and the last model I led was a DreamZero.

</details>

>> 我们的模型对大家如此有价值，第一是因为它排在榜单榜首，是世界级的。

<details><summary>Original English</summary>

>> Our model is so valuable to all of you because number one, it's on the top of the leaderboard. World class.

</details>

>> 这就是 Jensen 重点提到的工作——DreamZero。

<details><summary>Original English</summary>

>> So this is a work, DreamZero that Jensen highlighted.

</details>

>> 他们的 DreamZero 论文首次尝试把用来生成视频的视频生成模型拿来做世界理解，并利用这种世界理解来控制机器人。

<details><summary>Original English</summary>

>> Their DreamZero paper was the first to try to like attempt to take video generation models that generate video and use them for like world understanding and leverage that world understanding for robot control.

</details>

>> 本期视频由 Beeper 赞助。Beeper 是一站式创作者平台。写下你的 newsletter 并发布到内置网站上，通过广告、付费推荐和订阅开始变现。通过简介里的链接可享前 3 个月七折优惠。

<details><summary>Original English</summary>

>> This video is sponsored by Beeper. Beeper is an all-in-one creator platform. [music] Write your newsletter and publish it to your built-in website. Start earning with ads, paid recommendations, [music] and subscriptions. Get 30% off for 3 months with the link in the description.

</details>

>> 表面上最长要 90 天，但我们最快可能下周就能拿到。

<details><summary>Original English</summary>

>> apparently up to 90 days, but we can get it as fast as like maybe next week.

</details>

>> 所以我们在路线图上规划好了。创业一直是我未来要做的事。我从来没想象过自己过着不是创始人的生活，从来没有。

<details><summary>Original English</summary>

>> So so we we have a road map on the Wi-Fi. Starting a company has always been future. [music] I've never imagined living a life that I wasn't a founder. I never imagined it.

</details>

### 离开 NVIDIA 创立 Dream Labs

那是在我们发布 DreamZero 的两周前。我和我们的首席机器人官兼联合创始人 Yuliang 聊到，他提议说，我们来做个实验吧。只给一段我们从未训练过的特定机器人数据，大概只有 30 分钟，试试对我们的模型做后训练，看看效果怎么样。我们试了一下，只用了 30 分钟的特定本体数据，它就开始泛化了。这真的震惊了我，因为在文献里，你必须有海量的机器人数据，比如几千小时的机器人数据，才能开始泛化。但意识到只需要 30 分钟的特定硬件数据，这意味着商业上是可行的，因为它可以规模化，对吧？我们可以泛化到不同的硬件公司，真正把通用模型提供给很多人。所以就在那一刻，我们意识到，好吧，这是一个突破。

<details><summary>Original English</summary>

It was two weeks before we released Dreamer Zero. [music] I was talking to Yuliang, our chief robot officer and co-founder, and he mentioned to me, let's try this experiment. Given only like 30 minutes of a specific robot data that we never trained on, let's try to just post-train our model and see what it does. And we tried it and it just started generalizing with only 30 minutes of a specific embodiment data. It just shocked me cuz in literature, you had to really have a lot of robot data, like thousands hours of robot data to even start generalizing. But realizing that you only need like 30 minutes of a specific hardware data, that meant a business was possible because it's scalable, right? We can generalize to different hardware companies and then we can really provide this general model to a lot of people. So that's when, yeah, we realized, okay, this is a breakthrough.

</details>

我们去了一家酒吧。当时有八个人，包括 world model 团队的人，还有 Scott、Yunhao、Yuliang，我们都在场，另外还有四个人。我们开玩笑说，我们应该基于这个开一家公司。当时只是个玩笑，但一旦明确这就是前进的方向，我们在两周内就做了决定。

<details><summary>Original English</summary>

We went to a bar. So it was eight people and it was people from the world model team as well as Scott, Yunhao, Yuliang, we were all there along with four other people. And jokingly we said, you know, we should start a company on this. It was a joke, but once it was crystal clear that this is the way forward, we made a decision in two weeks.

</details>

>> 大家离开某个团队总是非常敏感的，因为外界的看法会变，会想为什么团队里有些人想离开去追求不同的东西。Jim 创立 GEAR 作为一个研究实验室，致力于研究机器人基础模型。我和 Jim 合作很紧密，我们一起把团队从零到一扩展起来，从不到五个人的团队扩展到超过 100 人。我其实先告诉了你，因为当时 Jim 在出差。我们进行了一次非常坦诚的对话，当然他们希望我们留下来，但总体上他们还是很鼓励我们去尝试做自己的事情。

<details><summary>Original English</summary>

>> It's always very sensitive for people to leave certain teams because external perception will change because of why, why some, some people in the team want to like uh leave and then pursue pursue something different. Jimen, you could start the gear as an uh research lab to try to work on foundation model of robotics. I worked with Jim closely. We did scale the team from zero to one, less than five people team to like more than 100. I kind of told you first actually because [music] Jim was traveling uh back then. We had a very candid conversation and then of course they would want us to stay, but they are in general very encouraging of us trying to do [music] our things.

</details>

>> 最大的问题在于方向和最佳路径上的不一致。我们坚信，真正最快推动前进的方式是商业化。因为如果你商业化了，你就能开始产生收入，就能获得更多资源来继续推进，对吧？一旦它一直停留在研究阶段，它就会永远停留在研究阶段。但我们认为它已经准备好商业化了，而且商业化会启动飞轮，让模型变得越来越好。

<details><summary>Original English</summary>

>> The biggest thing was misalignment in the direction [music] and the optimal path. Our belief to really push the fastest way forward was to commercialize it. Because if you commercialize it, you start generating revenue and you get more resources to really push it, right? Once it just stays research, it stays research forever. But we thought it was ready for commercialization and actually commercialization is going to start the flywheel, which will make the models better and better.

</details>

所以我们问 NVIDIA，我们能把它作为产品发布吗？但 NVIDIA 从来没有打算这么做。他们是卖芯片给那些做机器人基础模型的公司的。就像他们不会去做像 ChatGPT 或 Claude 这样的 LLM 产品一样，他们也没有打算去做机器人基础模型产品。

<details><summary>Original English</summary>

So we asked Nvidia, can we ship this as a product? But Nvidia never had the intent to do that. They're selling chips to companies creating a robot foundation model. So the same reason they're not creating any LLM products like ChatGPT or Claude, they have no intent to create a robot foundation model products.

</details>

谈完之后，大概一两天后，我们所有人就直接发了辞职信，就这么离开了。所以那是一个非常迅速的时刻。

<details><summary>Original English</summary>

After we talked, like one or two days later, we all just sent our resignation letter and we just left. So it was a very rapid moment.

</details>

>> 离开 NVIDIA 时，我们一无所有。但我们有非常宝贵的东西：四位目标非常坚定的联合创始人。不过我们没有数据、基础设施和算力。

<details><summary>Original English</summary>

>> When we left Nvidia, we have nothing. We have very valuable thing. We have four co-founders with a very dedicated goal, but we don't have data infra compute.

</details>

>> 我叫 Cason，是 Dream Labs 的运营人员。我是公司第一个入职的运营。我刚加入的时候，只有我和另一个人。那时候我们只有一台机器人，在搬到这间办公室并扩大规模之前，基本上就是单打独斗。

<details><summary>Original English</summary>

>> So my name is Cason. I'm a operator at Dream Labs. I joined as the first operator for the company. When I first joined, it was me and one other person. Back then, we only had like one robot and it was just like a one-man operation back then before we moved to this office and scaled.

</details>

>> 我职业生涯中不确定性最高的时刻，是在我们第一次融资的时候。你需要认识对的人，建立对的人脉，获得对的引荐。作为第一次创业的人，我不认识任何投资人。我们就这么开始和这些投资人聊起来。

<details><summary>Original English</summary>

>> The moment that had the highest level of uncertainty in my career was during our first fundraise. You need to know the right people to get the right connections, to get the right intros. As a first time entrepreneur, I didn't know any investors. We just started talking to these investors.

</details>

>> 大概在四月，我记得创始人之一 Yuhong 在 LinkedIn 上发了条帖子，说他离开了 NVIDIA GEAR。我和 Yuhong 在读硕士时一起合作过。他告诉我他在创业。之后我就问，你们招人吗？因为我真的很喜欢和 Yuhong 一起工作。

<details><summary>Original English</summary>

>> Around April, I recall that Yuhong, one of the founders, had made a LinkedIn post that he had left Nvidia Gear. So I'd actually worked with Yuhong in our masters together. He told me that he's starting a startup. And after that, I said, are you hiring? Because I really enjoyed working with Yuhong.

</details>

发完那条短信大概 10 分钟后，他就跟我视频通话了。我们聊了大概一个小时。然后那个周一，我和核心团队进行了面试。他们动作非常快，周二我就拿到了录用通知。

<details><summary>Original English</summary>

And maybe 10 minutes after I sent that text, he video chatted me. And so we talked for maybe an hour. And then that Monday, I had interviews with the core team. And then they moved very fast. So then on Tuesday, I got the job offer.

</details>

我知道这几位创始人有能力做出顶尖成果，他们已经证明过自己了。在研究界有一个常听到的说法，就是研究者会有一段所谓的黄金时期，那时候他们产出极高，想法非常前瞻。我觉得这几位创始人正处于那个阶段。对我来说，这甚至不像是一个大风险，我只是对这个团队很有信心。

<details><summary>Original English</summary>

I knew that the founders were capable of state of the art. They'd already proven themselves. I think one common story people say in research is that people a sort of golden era uh within the research where they are very, very productive and have very uh forward-looking ideas. And I think the founders are at that point. It didn't even seem like a large risk to me. I just had a lot of confidence in the team.

</details>

### 十周冲刺与发布公开 API

>> 一开始，我觉得我们处于一种相当偏研究的模式。所谓研究模式，就是我们没有一个非常清晰的目标。我们有一个大方向，但不知道什么时候该发布、时间表是什么。这样每个人都可以按自己的兴趣去探索觉得可能有帮助的东西。所以在那个阶段，进度其实不算多。那时候我们深入讨论了一件事：我们要不要设定一个时间表？设定时间表意味着大家要进行一次冲刺，会非常辛苦，但也意味着我们可能推出一个不完美的东西。但最后我们觉得这是正确的决定，应该这么做，因为这给了整个团队一个信号，一个可以一起去攻克的目标。

<details><summary>Original English</summary>

>> At the beginning, we are in a quite research mode, I would say. So, in the research mode means we don't have a really clear goal. We have a general goal, but we don't have we don't know when should we release. What's the timeline? Then everyone can explore in a way that, okay, it may help, but it's purely on your interest. So the progress I would say is not that much at that stage. At that stage, we have a deep discussion on like should we set a timeline on it? Set timeline means everyone to have a sprint, we work very hard, but also means like we may shape something not perfect, but we in the end we feel it's the right move or we should do this because this give us the whole team a signal, a goal to conquer together.

</details>

>> 我们的目标是发布公开 API。我觉得很多公司会失去焦点，因为要做的目标太多了。但我们有一个清晰的目标，就是创办公司的唯一目标：打造一个公开 API，把这些能力交给尽可能多的用户。

<details><summary>Original English</summary>

>> Our goal was to ship the public API. A lot of the companies I think [music] they lose focus because there's so many objectives to do. But we had a clear objective, just a single goal of why we create the company, which was to create a public API and get this capabilities to as many number of users as possible.

</details>

>> 所以我们稍微缩小了范围，专注于双手操作：两只手、三个摄像头，先在桌面环境下做事情，或者甚至可以移动起来，开始做一些有用的事情。

<details><summary>Original English</summary>

>> So we scoped down a little bit, focus on bimanual manipulation, two hands, three cameras, and then start doing things on a tabletop setup or even uh you can move it around to start doing uh useful things.

</details>

>> 我们最初计划做七周的冲刺，后来变成了十周。我们以为能准备好，但并没有，所以又多花了三周。

<details><summary>Original English</summary>

>> We went on a seven week sprint initially and then it turned to a 10 week sprint. We thought we will be ready, but we weren't. So took another three weeks.

</details>

>> 那次冲刺非常高强度。那十周感觉像活在《黑客帝国》里一样。我记得结束的时候，我脑子里完全没在想刚才发生了什么，那十周就是不停地埋头产出。

<details><summary>Original English</summary>

>> The sprint was very intense. It was like 10 weeks of like being in the matrix. I remember at the end of it, like I had no thoughts about what had just happened. There was just like 10 weeks of just producing.

</details>

>> 我们没怎么睡觉。我觉得那一周大家平均每天只睡大概三个小时。最后一天大家好像连续熬了 48 个小时，因为有太多事情要做。

<details><summary>Original English</summary>

>> We [music] didn't really get all of sleep. I think for that week, everyone got like about three hours per per day on average. The last day everyone like stayed awake for like 48 [music] hours cuz there's a lot of things to do.

</details>

>> 我记得冲刺前一天，我、Namra 和 Jeremy 三个人通宵干活，到了早上 7 点，我们发现代码里有一个巨大的 bug。离冲刺结束只剩 3 个小时，我们试着去修那个 bug，但没有足够的时间测试了。所以我只能祈祷上帝，直接来了一次 YOLO push。结果部署正在进行的时候，Dream Labs 宕机了——就是我们用来部署基础设施的平台，全球范围都挂了。所以我们主发布版本的部署被卡住了。我只能双手合十祈祷这个问题能在截止时间前修好。谢天谢地，一切都顺利解决了，部署圆满成功。

<details><summary>Original English</summary>

>> I remember like the day before the sprint, me, Namra and Jeremy, we all like pulled an all-nighter and then at morning like 7:00, we realized that there was like a huge bug in the code. It was like 3 hours before the sprint and then we tried to fix that bug. We not have enough time to test that bug. So I was just like praying to God doing like a YOLO push. And then when the deployment was ongoing, Dream Labs was down, which is like the infrastructure that we use to deploy our infrastructure and it was like down for like the rest of the world. So we were like blocked for the main release deployment. I was just like keeping my fingers crossed, praying to God that the issue is fixed before time. Thankfully everything worked well and then the deployment was a good success.

</details>

>> 发布前那一周可能是我职业生涯中最难忘的一周之一。一切都开始水到渠成。产品准备好了，基础设施也准备好了，等到发布的时候，每个人都特别兴奋。

<details><summary>Original English</summary>

>> The week before the launch was probably one of the most memorable weeks of my career. Just everything started coming together. The product was ready, the infra was ready, and by the time we launched, everyone was excited.

</details>

>> 今天，Dream Labs 结束隐身模式，宣布获得 9000 万美元种子轮融资。

<details><summary>Original English</summary>

>> Today, Dream Labs is coming out with stealth with 90 million in seed funding.

</details>

>> 我们大约 4 周前发布了这个产品，目前我们的用户来自 72 个国家、900 个城市，仅今天上午我们就完成了超过 600 万次推理调用。这可能是有史以来使用最广泛的机器人策略检查点，因为大多数机器人策略都需要后训练，也就是针对单个任务单独训练。但我们的模型是零样本工作的，这就是为什么我们在世界各地都有用户。

<details><summary>Original English</summary>

>> We shipped that product about 4 weeks ago, and we currently have users from 72 countries, 900 cities, [music] and we made over 6 million inference calls just this morning. So probably the most widely used robot policy checkpoint ever, because most robot policies need post training, so separate training on the individual tasks. But our model works zero shot. So that's why we have users all over the world.

</details>

>> 这个面板帮我们监控大家怎么使用我们的 API，你可以看到遍布世界各地。这让我们更有野心去服务全世界，打造通用的机器人大脑。

<details><summary>Original English</summary>

>> This is help us to monitoring how the people use our API and you can see it's all over the world. It's like make us feel more ambitious for serving all over the world, the general purpose robot brain.

</details>

>> 都是哪些人在用 Dream Labs？Dream Labs 是怎么赚钱的？

<details><summary>Original English</summary>

>> What kind of people are using Dream Labs? And how is Dream Labs making money?

</details>

>> 4 周前我们发布了两款产品。第一款是 Dream One，这是首个公开的机器人 API。用户里有拿着便宜机器人的爱好者，也有机器人开发者。比如有一位用户，把最便宜的机械臂 SO-101 装在了 Roomba 上——就是扫地机器人，然后开始打扫整个屋子、捡玩具。这就是我们的第一款产品，收费每小时 3 美元。但如果它对于用户的任务或机器人来说还不够用，他们可以用我们的第二款产品，我们称之为微调即服务（Fine-tuning as a Service）。我们让用户上传特定机器人或任务的数据集，我们对 Dream1 进行微调，并提供定制的 API 端点。

<details><summary>Original English</summary>

>> 4 weeks ago we shipped two products. So the first is Dream One. Um, it's a the first public robotics API. So there's robot hobbyists that have affordable robots and robot developers. For example, there was one of the users that mounted a SO11 with the most cheapest arms on top of a Roomba. It's like a cleaning robot, right? And they started cleaning their entire house, picking up toys. So that's our first product that we charge a $3 per hour. But if it's not sufficient enough for their task or robot, they can use our second product. And we call it a fine tuning as a service. So we let users upload data sets of specific robots or tasks, and we fine-tune Dream1 and provide a customized API endpoint.

</details>

>> 我们已经知道 Dream1 能够零样本完成很多不同的任务，对吧？所以我关注的是更进一步，也就是帮助我们的部署合作伙伴在真实的工业场景中实现自动化，比如仓库、生产线、家庭、数据中心、酒店。为了实现这一点，我们先在内部做起：我们采集数据，我们做微调。

<details><summary>Original English</summary>

>> So, we already know that Dream1 is able to zero-shot do a lot of diverse tasks, right? So my focus is a step forward, which is help our deployment partners automate their tasks in real like industrial settings. For example, warehouses, production lines, people's home, uh data centers, hotels. And in order to achieve that, we start it in house. We collect data, we do the fine tuning.

</details>

这是一个分拣任务。把所有饺子放到左边的托盘里，把所有南瓜放到右边的托盘里，然后再倒回去，重新再来一遍。这有点像真实工业生产线上的分拣任务复刻。在这个任务上，我们在大约 4 小时的无限循环运行中达到了大约 98% 的成功率。

<details><summary>Original English</summary>

This is a sorting task. Put all the dumplings on the left tray, put all the pumpkins in the right tray, and then pouring it back, and then redo [music] it again. This is sort of like a recreation of a real industrial task on the production line, a sorting [music] task. This one task we achieve about 98% success rates during like a four hour run, infinite loop.

</details>

我们还有另一位部署合作伙伴，有非常有趣的用例。他们也在数据中心部署。他们用 Dream1 做的其中一项任务，就是拆卸数据中心的服务器机架。我们还在现实生活中看到 Dream1 在圣何塞开车。

<details><summary>Original English</summary>

We have another deployment partner that has like really interesting use case. They're also deploying in data centers. Uh one of the tasks they're using Dream1 on is to disassemble a server rack for data centers. We see in real life Dream1 driving a car in San Jose.

</details>

>> 部署到真实用户那里需要多长时间？

<details><summary>Original English</summary>

>> How long does it take to deploy to actual users?

</details>

>> 以前需要一周，现在不到一天，因为我们在内部把所有这些实验都跑过了，能够为部署合作伙伴提供最佳的数据采集方式、在 Dream1 上微调的最优步骤，以及如何正确地做评估。

<details><summary>Original English</summary>

>> It used to be a week, and now it's under a day because we run all these experiments in house and we are able to provide to our deployment partners the best way to collect data, what are the optimal steps to train on top of Dream1, and then how to do evals properly.

</details>

>> 如果你想通过 API 把模型提供给未知数量的用户，你就必须能泛化到各种环境、任务和机器人上。你不能发布一个只适用于一台机器人和一个任务的模型，没人会用的，也没人能用。所以之前的模型从来没有具备足够的泛化能力。这就是为什么以前不存在这类产品。

<details><summary>Original English</summary>

>> If you want to provide a model via API to unknown number of users, you need to generalize to environments and tasks and robots. You can't ship a model that only works for one robot and one task. No one's going to use it. No one can use it. So the models have never been generalizable enough so far. That that's why this kind of product doesn't exist.

</details>

>> 我们有这样一个理念：如果我们要失败，那就公开地失败。我们不怕失败，也不会等很久直到做出一个完美产品才发布。比如 PI、Generalist，他们都做了一年多了，不断打磨模型，但仍然没有公开 API。我猜是因为他们想做出最好的 API，但我们的做法是快速行动、失败、犯错、从中学习，然后再继续快速行动。

<details><summary>Original English</summary>

>> That this notion that like if we fail, then we fail publicly. Like we were not afraid to fail and you know like wait a long time before we have a perfect product and then we ship. For example, Pi, Generalist, they all have been working like over a year, you know, perfecting their model, but they still don't have a public API. I assume it is because they're trying to have like the best API, but our approach is to like move fast, fail, make mistakes, learn from that, and then you know like again move fast.

</details>

### CoRL、Astra 与真正的护城河

>> CoRL 是 Conference on Robot Learning 的简称，是这个领域非常著名的研究会议。

<details><summary>Original English</summary>

>> CORL stands for Conference on Robot Learning. It's a very famous uh research conference in this [music] area.

</details>

>> 大约两个月前，那是一个愉快的星期四，9 月 3 日。作为一名机器人研究者的日子本来过得很惬意。然后就在那一天，Astra 发布了。

<details><summary>Original English</summary>

>> About 2 months ago was happy Thursday, September the 3rd. Life as a roboticist was good. And that's the day Astra dropped.

</details>

>> OpenAI 的 Astra 模型在机器人领域的表现强得令人震惊。

<details><summary>Original English</summary>

>> Open AI's Astra model is shockingly good at robotics.

</details>

>> 我这辈子从没见过哪幅画击碎过这么多梦想。没错，我承认，我能听到你们心碎的声音。

<details><summary>Original English</summary>

>> I have never seen a painting in human history that shattered so many dreams. Yeah, I admit it. I can hear the sound of your hearts breaking.

</details>

>> Agentic robotics 是个非常热门的话题，在 CoRL 上也是个大热门。简单来说，就是像 Claude、Astra、Fable 这样的 LLM 通过调用工具来完成任务。这是一项突破，它会改变很多机器人领域的做事方式。

<details><summary>Original English</summary>

>> Agent to robotics is a huge topic. I mean, it's been a huge topic in CORL as well. So it's just LLMs like Claude, Astra, Fable, calling tools to accomplish a task. It is a breakthrough. It will change a lot of the things uh robotics is being done.

</details>

>> 机器人的 ChatGPT 时刻什么时候到来？机器人学习社区问这个问题已经很多年了。我们一直在等机器人的 GPT 时刻，结果 GPT 的机器人时刻先来了。

<details><summary>Original English</summary>

>> When is ChatGPT moment for robotics, right? The robot learning community has been asking this question for years. You know, we're waiting for a GPT moment for robotics, like robotics moment for GPT arrived first.

</details>

>> 我觉得大家心情很复杂。每次出现大突破时，有些人会觉得自己把研究投入到了没跑通的想法上，或者会被新东西取代。另一些人则很兴奋，因为原本卡住他们研究的障碍被扫清了。

<details><summary>Original English</summary>

>> I think there's mixed feelings. Uh every time there's a big breakthrough, some people feel like they might have invested their research in ideas that didn't pan out or are going to be overridden by the new thing. Other people are excited because they are unblocked by what they thought was going holding up their research.

</details>

没人知道接下来会发生什么，会有什么影响，但短期内，它们会非常擅长编排、规划、记忆这类高层任务。但对于需要更快动作、更灵巧操作的行为，我们仍然需要专门的机器人模型。我觉得这两部分真的需要彼此。而且在某种程度上，我觉得它们双方都会试图把自己互补的那一部分商品化。

<details><summary>Original English</summary>

Um no one knows what's going to happen, what the implications will be, but in the near term, they're going to be really good for orchestration and uh planning, memory, those kinds of high level tasks. But for behaviors that require faster uh actions, more dextrous behaviors, we still need a specialist robot model. I think these two pieces really need each other. And in some to some extent, I think they will both be trying to commoditize their complement.

</details>

对于像打扫厨房这样的任务，我觉得大脑模型会负责导航、规划，可能在出错时介入。而底层策略会处理那些很难用语言或代码描述的动作，特别是涉及力控以及需要高控制频率的高维动作。

<details><summary>Original English</summary>

For something like clean the kitchen, I think the big brain model is going to do navigation, planning, maybe intervene if it's uh doing something wrong. And the low-level policy will handle the motions that are difficult to describe in language or in code, especially dealing with uh forces um and high dimensional actions that need to occur at a high control rate.

</details>

>> 我听到了不同的想法、不同的观点，但总的来说，我们都觉得我们想解决的问题——也就是零样本泛化——是正确的方向。这是整个社区的核心问题。是的，我觉得我们在解决正确的问题。

<details><summary>Original English</summary>

>> I heard different ideas, different opinions, but all of them we feel the problem we want to solve, which is the zero-shot generalization is the right problem we want to tackle. This is the core problem for the whole community. Yeah, I think we are solving the right problem.

</details>

这也引发了一个问题：对于 AI 创业公司或我们来说，真正的护城河是什么？做得越多，我越发现，护城河是一个新模型吗？是一个新数据源，还是某个非常著名的研究员？模型会变，人员也可能更迭，但对我们或者对我来说，真正的护城河是如何运营一个研究实验室。这需要来自不同背景的人觉得自己能一起成长，能互相帮助，在这个领域里形成正向循环。这才是真正的护城河。

<details><summary>Original English</summary>

This also trigger the question like uh what's the real moat uh for AI startup or for us. The more we do, the more I find is the moat a new model? Is the moat a new data source or a new very famous researcher? Model [gasps] will change. People may have like the upside down, but the real moat for us or to me is the how to run a research lab. This requires different people from different background feel they can growing together and they can help each other to help create a positive loop in this area. This is a real moat.

</details>

我知道大家现在很恐慌，他们可能会觉得，好吧，一切都要被取代了。一项技术来来去去，这其实非常正常。

<details><summary>Original English</summary>

I know uh people are panic now. They may think, okay, I'm take everything. One technology comes and go. This is really common.

</details>

我真的觉得这对我、对社区都是一个非常积极的信号。因为再说一次，如果我们解决的是一个真正的硬核难题，新技术的到来对我们来说是好事。有时候如果我们太执着于自己原本擅长的东西，很难吸收新技术，就会很容易碰到天花板。还是那句话，护城河是如何运营一个研究实验室，让优秀的人能聚在一起，互相帮助、共同成长。我觉得我们能解决任何问题。

<details><summary>Original English</summary>

I really feel like this is a really positive signal to me or to the community because again, if we solve a real crack problem, as a really hard problem, the new technology come is it's a good thing for us. Well, sometimes if we really stuck on the one we really good at, right? It's really hard to absorb some new technology, then we may easily find a ceiling there. Again, the moat is how to run research lab. Make the good people can involve together, help each other, grow together. I feel we can solve anything.

</details>

另外在移动能力方面，我们可能会从轮式开始。这台轮式机器人叫 Dexmate。它不仅有两条手臂、平行夹爪，还有轮子，可以像人类一样移动。我们用这台机器人作为演示或研究试点，来测试在我们的模型 Dream1 驱动下，除了桌面任务之外，它还能不能做移动类的任务。

<details><summary>Original English</summary>

And also for the locomotion, we may start with wheel. This is the wheel robot called Dexmate. It has not only the two arms, parallel gripper, and also have the wheels. It can move uh like the locomotion as human. We use this robot as a demo or as a uh research pilot to understood power by our model, Dreamer One can do the like locomotion stuff without not or not only the the tabletop.

</details>

不只是桌面，有了移动能力之后，它能做的事情多得多。它可以移动底座。我觉得移动能力绝对打开了新的能力维度，我们会在下一个版本里支持它。

<details><summary>Original English</summary>

Not only tabletop, with the locomotion, can do way more stuff. It can move the base. With locomotion, I would say it's definitely open the new access for capability, and we will support this in next version.

</details>

>> 那么，你们离开 NVIDIA 的时候觉得胜算有多大？现在呢？

<details><summary>Original English</summary>

>> So, when you left Nvidia, what were the odds and what are they now?

</details>

>> 我们内部其实也刚聊过这个。我想说，我们解决机器人问题的胜算相当高，这是我们的信念。即使那未必是事实，我们也要这么相信，这就是我们的动力。

<details><summary>Original English</summary>

>> We kind of actually just talk about this internally as well. I would like to say it's quite high that we solve robotics, and that's our belief. Even though that might not be true, that's how we want to believe, and that's the drive.

</details>

>> 我觉得接下来会有各种不同硬件机器人的大爆发，把我们的大脑真正应用上去，看看它表现得有多好，这在很大程度上一直都非常令人兴奋。

<details><summary>Original English</summary>

>> I think [music] there's going to be like a boom of like different hardware robots and just like really applying our brain and seeing how well it works has been really exciting for the most part.

</details>

>> 它可以叠衣服，可以洗碗。我们现在之所以还没有机器人，是因为缺少智能，但它正在到来。

<details><summary>Original English</summary>

>> You can fold clothes, you can clean dishes. The reason why we don't have robots was because of intelligence, but it's coming.

</details>

>> 有好几个人问我，你为什么要创业？为什么现在是好时机？我只想让他们问自己一件事：你觉得做这件事酷吗？你想不想倾尽全部精力去解决它？你是不是兴奋到甚至洗澡或吃饭的时候都想着要解决它？这始终关乎好奇心，以及你觉得这件事酷不酷。我觉得机器人就是正确的方向，它促使我创业，也解释了为什么我想解决它、倾尽我全部的精力。

<details><summary>Original English</summary>

>> Several people ask me, why why you do startup? Like, why why it's the right time? The only thing I want them to ask themselves is, do you feel cool to do this stuff? Do you want to put your all of your energy to solve it? Do you feel like super exciting, like even you take a shower or eating, you want to solve it, right? It's always about like curiosity, and do you feel cool on this? I feel like robotics is the right direction. It triggered me to do the startup, and why I want to solve it, put all of my energy.

</details>