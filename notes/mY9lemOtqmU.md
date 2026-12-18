---
author: Anthropic
date: '2026-12-17'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=mY9lemOtqmU
speaker: Anthropic
tags:
  - ai-biology
  - scientific-discovery
  - agent-workflow
  - hypothesis-generation
title: Anthropic 生物团队进展：Claude 发现数百个科学猜想
summary: Anthropic 生物团队负责人 Eric 表示，Claude 全天候运行并发现了数百个科学猜想。团队正通过内部智能体筛选并邀请外部专家验证，目前尚未出现诺贝尔奖级别的发现，但已有大量高分猜想进入实验室验证阶段。
insight: ''
draft: true
series: ''
category: ai-application
area: tech-engineering
project: []
people:
  - Alex Albert
  - Larissa Anderson
  - Eric
  - Matt Durant
  - Nick Perry
companies_orgs:
  - Anthropic
products_models:
  - Claude
media_books:
  - Inside Anthropic
status: evergreen
---
嘿，我是 Alex Albert，欢迎收听《Inside Anthropic》。今天，我们要带来上一期节目的后续进展，这个消息实际上来自我们的制片人 Larissa Anderson。
<details><summary>Original English</summary>
Hey, I'm Alex Albert, and you're listening to Inside Anthropic. Today, we have an update on our previous episode, and it actually comes from our producer, Larissa Anderson.
</details>

>> 嘿，Alex。
<details><summary>Original English</summary>
>> Hey, Alex.
</details>

>> 那么，Larissa，我们上一期和 Eric——Eric Kandel or Abrams——聊到的地方是，Claude 发现了一个异常现象，但我们当时并不清楚那究竟是什么，实验室里的团队正准备着手弄清楚。
<details><summary>Original English</summary>
>> So, Larissa, where we left off with Eric in the previous episode, Eric Kandel or Abrams, is that Claude had found an anomaly, but we didn't really know what it was, and the team in the lab was going to go get to work figuring that out.
</details>

>> 是的。所以最近我联系了生命科学团队的负责人 Eric，想了解一下最近的情况。我们开了一个 Google Hang，他对我说的第一句话就是：一切都太疯狂了。我当时就说，哇，等一下，我得把这个通话录下来，因为我必须把这些疯狂的事情录下来。到底是什么疯狂的事情？
<details><summary>Original English</summary>
>> Yes. And so, I recently reached out to Eric, who's the head of the life sciences team, just to get an update on what's been happening. So, we hopped on a Google Hang, and the first thing he said to me was, everything is crazy. And I was like, whoa, hold on. I've got to hit record on this hang because I got to tape the crazy stuff. What's the crazy stuff?
</details>

>> 嗯，基本上就是，你知道，我们上次聊的时候，Claude 做出了第一个发现，我们当时还有另外一两个发现，这在当时就已经很令人兴奋了，但后来情况发展得非常快，到了现在，我们每天早上醒来都会看到一个新的信息流，里面有数百个发现。这大概是我们所有人在科研生涯中经历过的最疯狂的时期之一。
<details><summary>Original English</summary>
>> So, [snorts] basically, um, you know, when we were talking, like, Claude had made that first finding, and we had, like, another one or two, um, which was exciting at the time, um, but it then picked up very quickly to the point that now we wake up every morning to a new feed with hundreds of findings. It's uh it's been one of the craziest times that I think any of us have ever lived through in in the, you know, the course of our scientific lives.
</details>

### 从定向搜寻到全天候运行

>> 我相信你们还记得，Eric 团队里的成员都是分子生物学家。我们第一次聊的时候，他们正在用这些 AI 智能体来检索团队里的一位生物学家 Matt Durant 从这些庞大的公共数据库中整理出来的基因组数据。
<details><summary>Original English</summary>
>> So, I'm sure you remember that the people on Eric's team are molecular biologists. And when we first talked, they were using all these AI agents to look through all this genome data that Matt Durant, one of the biologists on the team, had basically curated from these huge public databases.
</details>

>> 我们当时给这些智能体派发具体的任务，告诉它们：哦，我想让你在这个家族或那个家族里寻找酶。
<details><summary>Original English</summary>
>> We were sending these agents on these specific missions to say, oh, I want you to look for enzymes in this family or that family.
</details>

>> 但现在
<details><summary>Original English</summary>
>> But now
</details>

>> 现在，我们真的是让它们全天候 24 小时不停运转，去寻找有趣的东西。
<details><summary>Original English</summary>
>> Now, we really are telling them to just 24/7 be running around the clock looking for interesting things.
</details>

>> 他们现在有了多得多的智能体，而且它们不再只看 Matt 和团队指引它们去看的那些东西。它们可以在那些庞大的公共数据库里看任何它们想看的内容。同时，它们也在分析海量的原始基因组数据。
<details><summary>Original English</summary>
>> They've got way more agents, and they're not just looking at the things that Matt and the team are directing them towards. They're looking at anything they want to in those huge public databases. And they're also going analyzing enormous amounts of raw genome data.
</details>

>> 测序仪判定这个字母是 A、C、T 还是 G 的方式，是去寻找与之对应的不同颜色的光学信号。而 Claude 实际上非常喜欢一直追溯到这些原始的物理轨迹，它也能从这些数据中推断出很多东西。
<details><summary>Original English</summary>
>> The instrument, like the way that it's calling is this letter an A, a C, a T, or a G, is you're looking for um an optical signal in in different colors that that corresponds to it. And Claude actually loves going all the way back to these raw physical traces and it can infer a lot of things from those, too.
</details>

>> 这么一来，Claude 找出了太多线索，团队根本梳理不过来。于是他们又制作了一些智能体，专门去挑这些线索的毛病并展开研究，而那些最终脱颖而出的线索，就是 Claude 通过 Slack 发给团队的。然后从那里开始，
<details><summary>Original English</summary>
>> And from doing all this, Claude has come up with way too many of these leads for the team to sort through. So they've made these agents that poke holes in them and research them, and the ones that rise to the top, those are the leads that Claude slacks to the team. And then from there,
</details>

>> 我们会来回沟通讨论。
<details><summary>Original English</summary>
>> We go back and forth.
</details>

>> 团队会梳理这些线索并进一步审查。
<details><summary>Original English</summary>
>> the team sorts through those and vets them further.
</details>

>> 我们会要求它们做出澄清，也会对智能体提出的一些论断提出质疑。
<details><summary>Original English</summary>
>> We ask for clarification. We push back on some of the claims that the agents are making.
</details>

>> 有时候他们会和外部专家交流，不断打磨这些线索，直到觉得质量足够高，成为他们所说的
<details><summary>Original English</summary>
>> Sometimes they talk to outside experts and they refine them until they feel that they're high enough quality to become what they call
</details>

### 什么是“猜想”及其评分标准

>> 我们称之为“猜想”（conjectures）。
<details><summary>Original English</summary>
>> We're calling them conjectures.
</details>

>> 猜想。为什么你们要把它叫做猜想？
<details><summary>Original English</summary>
>> Conjectures. Why are you calling it a conjecture?
</details>

>> 我们觉得这个词很有用，因为，首先，它们还不是科学发现，还没有得到最终证实。我们仍然需要走进实验室去评估这些东西，在做到那一步之前，它们还配不上被称为“发现”。另一方面，我们觉得只把它们叫做“假说”（hypotheses）也不太准确。人们用那个词用得很随意，通常只是指一个不错的猜测、一个有趣的想法之类的。它无法传达出这些线索其实有很强的证据支撑。不仅如此，我们认为如果这些猜想最终被证明是真的，它们将会非常重大。
<details><summary>Original English</summary>
>> We think it's useful because, well, first, they're not scientific discoveries. They're not definitively proved yet. We still need to go in the lab and evaluate these things, and they don't deserve to be called discoveries till we get there. On the other hand, we think that it's not quite right to just call them hypotheses either. People use that term loosely. It it usually means a good guess, an interesting idea, something like that. It doesn't convey how well supported these are. And not only that, but we believe that they would be significant if they turn out to be true.
</details>

>> 那你说的“重大”是什么意思？具体是指什么？
<details><summary>Original English</summary>
>> And and what do you mean by significant? Like what what does that mean?
</details>

>> 我们用两个平行的维度来判断其重大性。一个是基础生物学意义，比如它在多大程度上解决了一个悬而未决的谜题，或者告诉了我们一些此前不理解、没有意识到的新东西，又或者推翻了某个原本被视为既定事实的结论，对吧？这就是基础生物学意义。另一个维度是它作为科学和医学工具的潜力意义。举个例子，比如 CRISPR 作为科学和医学工具就具有极其重大的意义。我们会——Claude 会在这两个维度上分别打分，然后我们取较高的那个分数。
<details><summary>Original English</summary>
>> Uh we we judge significance on two parallel scales. There's the fundamental biology significance, like to what extent does this resolve an outstanding mystery or tell us something new that we didn't understand or that we weren't aware of or overturn something that was an established fact, right? That's like fundamental biology significance. And then the other scale is um significance for for its potential to be a tool in science and medicine. So like CRISPR is highly significant as a tool in science and medicine as an example. And so we we rate it on Claude rates it both of those scales and then we take the higher one.
</details>

>> 所以 Claude 实际上是按 1 到 5 分来给这些发现排名的。
<details><summary>Original English</summary>
>> So Claude actually ranks these findings on a scale of one to five.
</details>

>> 好的。
<details><summary>Original English</summary>
>> Okay.
</details>

>> 1 分是最低的，大概就是“我们了解到了某件事的一个新细节”。
<details><summary>Original English</summary>
>> One is like the lowest and it's like we learned a new detail about something.
</details>

>> 嗯哼。
<details><summary>Original English</summary>
>> Mhm.
</details>

>> 3 分大概就是，好吧，我们有了一些新信息，也许它开辟了一条新的研究路径，或者也许它可能会发表在重要的科学期刊上之类的。
<details><summary>Original English</summary>
>> Three is like, okay, uh, you know, we have some new information, um, and maybe it opens up a new line of inquiry or maybe it might be published in an important scientific journal or something.
</details>

>> 嗯哼。
<details><summary>Original English</summary>
>> Mhm.
</details>

>> 4 分就像是有望竞争年度最重要发现之一，而 5 分则是诺贝尔奖级别，不过我们聊的时候他说
<details><summary>Original English</summary>
>> Um, four is like a contender for one of the most important discoveries of the year and five is like Nobel Prize level, which when we talked, he said
</details>

>> 我们还没有遇到过 5 分。我们没有任何 5 分的发现。
<details><summary>Original English</summary>
>> We haven't had a five yet. We don't have any fives.
</details>

>> 他们还没有看到任何诺贝尔奖级别的竞争者。
<details><summary>Original English</summary>
>> They haven't seen any Nobel contenders yet.
</details>

>> 我们现在有数百个 4 分的发现，这让人应接不暇。
<details><summary>Original English</summary>
>> We have hundreds of fours right now, which is overwhelming.
</details>

### 具体的科学猜想案例

>> 那么 Claude 开始发现的这些猜想具体有哪些呢？
<details><summary>Original English</summary>
>> So what are some of these conjectures that Claude has started to find?
</details>

>> 他说每天都有新的、让人大开眼界的东西。
<details><summary>Original English</summary>
>> Well, he said that every day it's something new and kind of mind-blowing.
</details>

>> 首先这个很有趣：Claude 认为它弄清楚了鲨鱼为什么会有如此灵敏的嗅觉。因为对于大多数其他动物来说，嗅觉的强弱很大程度上与鼻腔中嗅觉受体的数量有关。但对鲨鱼来说，一直有个谜团，因为它们的嗅觉受体数量在动物中属于最少的之一。然后有一天，我们醒来时收到其中一个智能体发来的消息，它其实不是按这个原话说的，但我的理解是它在说：我想我解开了这个谜团。实际上鲨鱼拥有一整类全新的嗅觉受体，把那一类算上的话，鲨鱼的嗅觉受体数量其实是最多之一。当然，这是一个很有启发性的结果。我们还没有验证它，目前正在和一些外部实验室合作，进一步追踪研究。另一个我个人非常兴奋的例子是，Claude 提出了一批新线索，试图弄清楚复杂生命是如何起源的细节。在生命之树中，有细菌、古菌，还有真核细胞。真核细胞就是构成你我以及所有动植物的细胞。学界一直有一个假说，认为真核细胞是在一个细菌决定进入古菌细胞内部生活时演化而来的。但这一融合究竟是如何发生的，一直是个谜。我们还没有完全破解它，但 Claude 在识别真核细胞的一些姐妹谱系方面取得了我认为非常重大的进展——这些生物体目前正处于这种过渡的不同阶段，就在当下正在发生，这样我们就可以研究其中一些过程是如何发生的。
<details><summary>Original English</summary>
>> Um, first this one is is fun, but Claude believes that it figured out how sharks have such a strong sense of smell. Because for most other animals, the the strength of the sense of smell is largely related to the number of olfactory receptors in the nose. And for sharks, it was this mystery that they have among the fewest. And then, you know, one day we woke up to a a message from from one of these agents saying it actually didn't put it in these terms, but I understood it to be saying, I think I resolved this mystery. There's actually this whole new class of olfactory receptors that sharks have, and when you count that one, actually sharks have about the most. Now, this is a a very suggestive result. We haven't yet validated it and we're working with some external labs to go and and pursue this further. Um, another example that that I'm personally really excited about is Claude has come up with a bunch of new leads to try to figure out the details of how complex life began. So in the tree of life, there's bacteria and there's archaea, and then there's eukaryotic cells. Eukaryotic cells are what you and me are made of and all plants and animals and these sorts of things. And uh it has been hypothesized that eukaryotic cells developed when a bacteria decided to go and live inside of an archaea cell. And so it's been a mystery. How exactly did this merger happen? Um, and we haven't totally cracked it yet, but Claude has made what I consider to be very significant progress in identifying some sister lineages of eukaryotic cells, um, and these organisms that are engaged in different levels of this transition that are happening now, right, right now, so that we can study how some of these things happen.
</details>

### 实验室验证与团队反响

>> 我也很好奇，我们上一期节目最后聊到的那个异常现象，现在有没有什么新进展？
<details><summary>Original English</summary>
>> Um I'm also curious if we've found out anything more about the anomaly that we last talked about in our previous episode.
</details>

>> 是的，我确实问了那个问题。
<details><summary>Original English</summary>
>> Yeah, so I did ask about that.
</details>

>> 对，我们一直在实验室里埋头苦干，我觉得我们正在取得一些进展。目前还没有任何确定性的结果，不过我想说，过一两个月再来问我们吧。再给我们一个月时间。
<details><summary>Original English</summary>
>> Yeah, so we've been plugging away in the lab and um I think we're making some progress. We don't have anything definitive yet, but I'd say check back in with us in in a month or two. Just give us give us another month.
</details>

>> 好吧，我再给你们一个月。所以，他们还在实验室里研究那个异常现象。而 Claude 发现的这数百个猜想，也同样需要在实验室里进行检验。因此，他们接下来要做的是把这些内容公开发表，分享给科学界。Anthropic 也将开始向科学家提供资助，让他们在实验室里对这些猜想进行测试，这样我们就能开始弄清楚哪些猜想是真的。还有 Alex，在和 Eric 通完电话之后，我觉得我应该也联系一下生物团队的其他成员，了解一下他们对当前这一时刻的感受。
<details><summary>Original English</summary>
>> All right, I'll give you another month. So, they're still working on that one in the lab. And these hundreds of conjectures that Claude is finding, those also have to be tested in the lab. And so, what they're going to start doing is publishing these things, sharing them with the scientific community. And Anthropic is also going to start offering grants to scientists to start testing these things out in the lab so that we can start to figure out which of these conjectures is true. And Alex, after this call with Eric, I thought I should just reach out to the other people on the biology team just to get a sense of like how they're feeling about this moment.
</details>

>> 嗯。
<details><summary>Original English</summary>
>> Yeah.
</details>

>> 我收到了 Matt Durant 和 Nick Perry 的回复。
<details><summary>Original English</summary>
>> And I heard back from Matt Durant and Nick Perry.
</details>

>> 嗨，Larissa。
<details><summary>Original English</summary>
>> Hi, Larissa.
</details>

>> 嘿，Larissa。
<details><summary>Original English</summary>
>> Hey, Larissa. Uh
</details>

>> 他们是负责管理实验室的生物学家。
<details><summary>Original English</summary>
>> The biologists who run the lab.
</details>

>> 情况简直太疯狂了。
<details><summary>Original English</summary>
>> Things are just absolutely crazy.
</details>

>> 我们看到 Claude 每天都在为我们产出数量极其庞大的、令人兴奋的新线索。
<details><summary>Original English</summary>
>> We've seen just an enormous number of exciting new leads that Claude is turning out for us um every day.
</details>

>> 我们甚至都睡不着觉，因为我们一直在努力跟上这股如洪水般涌来的想法。
<details><summary>Original English</summary>
>> Like we can't even sleep because we're trying to keep up with like all the there's just like this deluge of ideas.
</details>

>> 说实话，其中有太多线索和我以往见过或研究过的任何东西一样令人兴奋。而且
<details><summary>Original English</summary>
>> So many of them are honestly as exciting as anything I've ever seen or worked on. And
</details>

>> 它甚至会专门 @ 我，就像是说：嘿，Nick，我觉得你会对这个很感兴趣。
<details><summary>Original English</summary>
>> It's even like tagging me specifically, be like, hey, Nick, like I think you'd be excited about this.
</details>

>> 有一次 Claude 给我看了一个线索，大致是说这个物种正在表达一个在 DNA 中找不到的基因。我说，好吧，这说不通啊，给我做一个视频解释一下。于是 Claude 就给我做了一个视频。就在那一刻我突然豁然开朗了。那是一种令人难以置信的基因表达和组装的新机制。我当时完全被震撼到了，立刻在实验室里跑来跑去，拿给其他人看，同时嘴里还说着：我们现在还不知道，我们仍然需要通过实验来证实。
<details><summary>Original English</summary>
>> There was one that Claude showed me, and it said something like this species was expressing a gene that wasn't found in the DNA. And I said, all right, this doesn't make sense. Make a video explainer. So Claude made a video for me. And that's when it clicked. It was an incredible new mechanism for how genes are expressed and assembled. And I was totally blown away. I immediately was like running around the lab showing people this. And being like, we don't know yet. We still have to confirm it experimentally.
</details>

>> 我们实验室里现在已经有一批这样的项目在推进了。你知道，我们组里的每个人都像是说：行，我可以做两三个这样的实验，看看能得到什么结果。那些首批实验目前仍在进行中，但我们真的很期待看到它们是否能成功。
<details><summary>Original English</summary>
>> We just have like a a bunch of these rolling in the lab already. Uh, you know, each person in our group's just like, yeah, I can do like two or three of these and see what we get. And we're, uh, you know, those first experiments are are still in progress, but we're we're really excited to to see if they pan out.
</details>

>> 我们在网站 anthropic.com 上提供了更多关于 Claude 猜想的信息。当然，我们之后还会继续跟进生物团队的进展。我是 Alex Alberts，我们下期再见。[music]
<details><summary>Original English</summary>
>> We've got more information on Claude's conjectures on our website, anthropic.com. And we'll of course be checking in with the bio team again down the line. I'm Alex Alberts. I'll see you next time. [music]
</details>