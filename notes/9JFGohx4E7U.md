---
author: AI Engineer
date: '2026-09-27'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=9JFGohx4E7U
speaker: AI Engineer
tags:
  - large-language-model
  - open-weight
  - ai-model
  - agent
title: Teshen 介绍 GLM 5.2 开放权重模型及 Z code 框架
summary: Z.ai 代表 Teshen 在 World's Fair 演讲中发布 GLM 5.2 开放权重模型，强调其在编程、Agent 及推理能力上接近前沿水平。演讲阐述了开放权重的原因，并介绍了专为 GLM 5.2 打造的 Z code 工具框架。
insight: ''
draft: true
series: ''
category: ai-ml
area: tech-engineering
project: []
people:
  - Teshen
  - Zixuan Li
companies_orgs:
  - Z.ai
  - 智谱
  - AIE Singapore
  - Hugging Face
  - NVIDIA
  - OpenAI
  - Anthropic
  - DeepMind
  - DeepSeek
  - Harvey
products_models:
  - GLM 5.2
  - GLM 5.1
  - GLM 4.7
  - GLM 4.5
  - GLM 4.2
  - Z code
  - Opus 4.7
  - Opus 4.8
  - o1
  - Codex
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
话不多说，如果大家都准备好了，我们这就请出 Teshen 来做主题演讲。你好，最近怎么样？

<details><summary>Original English</summary>

Without further ado, we're going to bring on Teshen for for his keynote. If we're all set. Hey, how are you?

</details>

挺好的，我在线上了。

<details><summary>Original English</summary>

Great, I'm here.

</details>

是的，多亏了神奇的互联网。很高兴再次见到你，Teshen。你一直在和 AIE Singapore 交流，而且显然 GLM 现在是全场热议的话题。楼下展区有一个非常棒的展位，我想很多人都非常期待听你讲讲 Z.ai 的最新进展。请开始吧。

<details><summary>Original English</summary>

Yes, to the magic of the internet. It's really good to see you again, Teshen. Has you've been speaking with AIE Singapore, and obviously GLM is the talk of the town right now. There's been an amazing booth downstairs in the expo, and I think a lot of people are just very excited to hear from you on what all's going on in ZAI. So if you want to take it away.

</details>

好的，再次抱歉没能亲自到场，不过我派了一个团队，整个团队都到了现场，我们也有展位。如果大家有任何问题，欢迎在 X 和 LinkedIn 上联系我，也可以去展位找我的团队。因为我看不到自己的幻灯片，所以我需要 Swix 帮我翻页。

<details><summary>Original English</summary>

Yes, sorry again for not showing up in person, but I have a team, whole team coming to the town, and we have a booth. So you have any questions? Feel free to reach out to me on X, LinkedIn, and also you can look for my team and our booth. And since I cannot see my slides, so I will need Swix to help me flip through all the slides for me.

</details>

好的，没问题。

<details><summary>Original English</summary>

Yeah. You're good.

</details>

能告诉我我们现在在哪一页幻灯片吗？

<details><summary>Original English</summary>

Can you share like which slides we are in right now?

</details>

好的，我们现在在开场页，标题讲的是智能和 Z.ai。

<details><summary>Original English</summary>

Yeah, so we're we're on the opening slide. We're talking about intelligence and ZAI.

</details>

好的，大家现在可以看到，这是我们首次向世界介绍 GLM 4.2 和 5.2，同时我们也会分享一些关于 Z.ai 和 GLM 的事情，因为大家可能会觉得 Z.ai 和 GLM 没什么关系：你们公司不叫 G.ai，模型也不叫 Z1 或 Z2。大家可以在这里找到我和公司的 X 账号，直接搜索我的名字 Zixuan Li 和 ZAI.Org，关注它们就能看到后续动态。好的，我们可以翻到第二页了。

<details><summary>Original English</summary>

Okay, so yeah, so you can you can see now it's the first time for us to introduce GLM 4. 2, 5. 2 to the world, and also we're going to share something about Z. AI and GLM because maybe people will think Z. AI and GLM they're irrelevant, right? Your your company is not G. AI or your models called Z1 or Z2, and you can find my X and our company's X account here. So you can just search for my name Zishuan Li and ZAI. Org, and you can follow them for the follow ups. So yeah, we can go to the second slide.

</details>

其实我也看不到幻灯片，所以我会尽量核对，确保是对的。

<details><summary>Original English</summary>

Yeah, actually, I cannot see the slide, so I'll try to. So we. Yeah, try to make sure that it is correct.

</details>

公司其实叫智谱（Zhipu），也许有些人听说过。而模型叫 GLM，它其实不是一个品牌名，而是一个通用术语。GLM 代表的是基于自回归空白填充的通用语言模型预训练（General Language Model），那篇论文早在 2021 年就发表了。

<details><summary>Original English</summary>

So the company X actually is called Zhipu. Maybe some people have heard of it. And the model the models so it's it's called GLM. Actually, it's not a brand name; it's a generic term. So GLM actually represent general language model pretraining with autoregressive blank filling, and that paper was published back in 2021.

</details>

所以实际上，我们是最早探索大语言模型的实验室之一，与 OpenAI、Anthropic 和 DeepMind 在同一时期。哪怕到了今天，我们已经不再使用 GLM 作为底层架构了，我们依然保留 GLM 作为品牌名。所以我们使用 GLM 5.1、5.2，它也成了我们最引以为傲的产品和模型之一。

<details><summary>Original English</summary>

So actually, we were the one of the first labs to do explorations on large language models. So at the same time with OpenAI and Anthropic and DeepMind, and even today we we no longer use GLM as the architecture. We still use the name GLM as our brand name. So we use GLM 5. 1, 5. 2, and it become like one of our like most prod proudest product and model.

</details>

第二件我们追求的事情是智能的上限。说到智能，我们可能会觉得它代表智商（IQ）之类的东西。当 DeepSeek 发布以及 o1 发布时，大家都在谈论模型解决数学题、物理题的能力。但智能真正意味着的，不只是智商、AIME 或其他物理题。所以从 GLM 4.5 到 GLM 4.7，我们一直在探索几件事，比如推理、编程和 agent 能力。

<details><summary>Original English</summary>

And the second thing that we look for is intelligence upper bound. So in terms of intelligence, we we may feel that it's represent IQ something something like that. And when DeepSeek launched one o1 launched, people are talking about the model's capability to solve math problems, physics problems. But what actually intelligence mean is not just like IQ, AME, or other other physics problem. So from GLM 4. 5 to GLM 4. 7, we are exploring like several things like reasoning, coding, agentic capabilities.

</details>

大家从幻灯片上可以看到，我们加了……上一页幻灯片其实我还没讲完。

<details><summary>Original English</summary>

So as you can see from the slides, so we add like yeah the last slide yeah we haven't I haven't like finished that slide. Yeah.

</details>

好吧，需要往回翻两页，往回翻。

<details><summary>Original English</summary>

So okay, yeah, need to go back to the to to slides. Back.

</details>

我没有返回按钮。谢谢。我不理解为什么有的演讲者不准备返回按钮，真是搞不懂。算了，你继续吧。

<details><summary>Original English</summary>

I don't have a back button. Thank you. I would I don't understand speakers that don't have back buttons. Like why? Okay, you know. Anyway, go ahead.

</details>

### GLM-5.2 的能力与思考等级

没关系，反正大家想看的是 GLM 5.2，不想看 GLM 5.1 或 5。GLM 5.2 实际上专门针对编程和 agent 任务进行了优化。

<details><summary>Original English</summary>

Yeah, never mind. Yeah, because people want to see the GLM 5. 2, they they don't want to see like GLM 5. 1 or five, but like GLM 5. 2 actually specializes in coding agentic tasks.

</details>

大家可以从图表中看到，因为外面有很多传言，猜测我们的模型是否接近 Mythos Fable，其实我想把这张幻灯片分享给大家。大家可以看到，它的水平大概在 Opus 4.7 和 4.8 之间。我们使用了最难的测试集，比如 OpenAI 团队几分钟前刚提到的 DeepSeek Terminal Bench 2.1。所有长时程任务和基准测试都表明，它的能力至少与 Opus 4.7 持平，并且相比 5.1 有了显著提升。

<details><summary>Original English</summary>

You can see from the graph because there are a lot of rumors whether your model is close to Mythos Fable, but actually I want to share this slides to all of you. So you can see it's somewhere between Opus 4. 7 and 4. 8, and we use the hardest problems like DeepSeek Terminal Bench 2. 1, which was mentioned by the OpenAI team several minutes ago. And all the like long horizon tasks and benchmark shows that the the capabilities on par with at least Opus 4. 7, and it it shows a significant improvements over 5. 1.

</details>

另外，针对 GLM 5.2，我们新增了一个名为 high 的思考等级。因为我们也注意到，随着任务变得更难，它可能会消耗更多 token，而我们非常关注 token 效率。所以这是我们第一次为思考预算加入 high 等级。但即使不开启思考，非思考模式的模型也比 5.1 的思考模式更强。我认为这对开放权重模型来说是一个巨大的进步，也正因如此，它让世界感到震撼，成了大家最近热议 GLM 5.2 的原因。好的，下一页。

<details><summary>Original English</summary>

Also for GLM 5. 2, we add a thinking level called high. So because we also notice as we move to the harder task, it may consume more tokens, and also we we care a lot about the token efficiency. So it's the first time we add the high level for thinking budget. But even without thinking, the non-thinking model is better than the 5. 1 thinking model. So I think it's a huge improvement for the open weight model. That's really impressed the world and why people are talking about GLM 5. 2 lately. Okay, the next slide.

</details>

还有一件事我想提一下，GLM 不只是一个编程模型。虽然大家会在 CodeCo、Codex、OpenCode 里使用它，但实际上我们在编程之外也训练了很多东西。比如我们在 GDP Val 和数学题上都有很大提升。坦白说，我们也很关注数学题，同时也训练了很多与角色扮演、通用对话相关的内容。我们希望提升模型的方方面面。所以大家可以从 Artificial Analysis 智能指数中看到，它大幅领先其他开放权重模型，并且接近前沿模型。所以如果你还没有体验过 GLM，可以用它来做日常对话、处理日常工作流，不只限于编程，可以在编程之外探索这个模型。下一页。

<details><summary>Original English</summary>

And one one thing that I want to mention is that GLM is more more than coding model because people use it inside CodeCo, Codex, OpenCode, but actually we have trained a lot of things outside coding. For example, we improve a lot in GDP Val and also math problems. We also care about math problems, frankly speaking, and also we train a lot of things related to role play, general chat. We want to improve every aspects of the model, so you can see from the artificial analysis intelligence index actually leads the other open weight model a lot and close to the frontier model. So I want you if you you haven't experienced GLM yet, you can use GLM to do general chat, use it to process your daily workflow, not just for coding, but you can explore the model like beyond the coding scope. Next slide.

</details>

### 为什么选择开放权重

GLM 5.2 是一个开放权重模型。大家总是问我：你们为什么要开放权重？你们不担心自己的业务吗？不担心把市场拱手让给推理服务商吗？但其实我们开放权重有几个原因，既有用户的需求，也有我们自己的需求。如果我们能满足这些需求，我觉得开放模型完全没问题。

<details><summary>Original English</summary>

And GLM 5. 2 is a open weight model. So people always ask me why do you open weight? So do you care about your business or like do you care about losing market to some inference providers? But actually we open the weights for several things because there are users' needs and there are ours' needs. If we can meet their needs, I think it's okay. It's definitely okay for us to to open the model.

</details>

比如，如果我们的用户需要安全性和控制权，而我们也想建立信任，那我们就可以开放模型权重。在某些情况下，如果企业或政府——尤其是西方世界的——想使用这个模型，我们把权重上传到 Hugging Face，他们就可以进行本地部署。我认为这对整个生态探索模型非常有帮助，尤其是当它的能力接近前沿模型的时候。

<details><summary>Original English</summary>

For example, if our users want security and control, and we want to build trust, we can open weight the model. For for some cases, if an enterprise or government, especially in the Western world, want to use the model, we open weight we upload to the Hugging Face so that they can use the model on premise. I think it's very beneficial for the whole ecosystem to explore the model, especially when the capabilities is close to the frontier model.

</details>

其次，如果人们想要多样性——我说的多样性是指法律、金融、安全等领域的能力——他们可以对模型进行微调。所以我们需要开放模型让他们微调。比如 Harvey 正在微调 GLM 4.1，也许之后他们也会考虑微调 GLM 5.2。我也和其他很多公司聊过，他们都在考虑把微调 GLM 作为下一步的战略，用来与其他应用公司形成差异化。

<details><summary>Original English</summary>

And second, if people want diversity, so in terms of diversity, I mean the capabilities in legal, finance, security, they can fine tune the model. So we need to open the model to let them fine tune. For example, Harvey is fine tuning GLM 4. 1, and maybe they're thinking about fine tuning GLM 5. 2 afterwards. And I have I have like talked to a lot of other companies. They are also thinking about fine tuning GLM as their next step or next strategy to differentiate themselves from other application company.

</details>

第三，如果客户或个人想要共同设计并预测未来，有时他们需要看到模型的架构，需要看到训练配方。我们希望树立标准，做出正确的赌注，所以我们希望和客户、和开源社区一起塑造未来。我认为我们的需求和生态是高度契合的。

<details><summary>Original English</summary>

And third, if our customer or an individual want to co-design and predict the future, sometimes they need to see the architecture of the model. They need to see the recipe of how you train the model. So we want to make the norm. We want to make right bets. So we want to co-shape the future with our customers with the open source community. So I think our needs and our ecosystem really like fits into each other.

</details>

而且，没有你们，没有所有开源社区的参与者——比如 Anthos、NVIDIA，还有一些个人超级开发者——GLM 5.2 不可能取得成功。他们都是其中一份子，也非常感谢像 Peter 这样的应用构建者，因为开源不只是开源模型，还包括开源软件和其他各种支持。大家的支持和正在做的事情，都在推动我们做出更好的模型。我认为你们才是真正的英雄。

<details><summary>Original English</summary>

And GLM 5. 2 couldn't succeed without you, all the open source community players, like Anthos, NVIDIA, and and some like individuals, super developers. They are part of it, and thanks a lot to application builders like Peter, right? Because open source doesn't just include open source model, but also open source softwares and open source other sorts of support. So all your support and what are you you're doing right now pushes to to make better models. I think you you are the true hero.

</details>

最后，我想给大家分享一个深入了解 GLM 5.2 的好资源，那就是我们的技术博客。在博客里，我们分享了几个内容，比如我们的 Hugging Face 仓库、如何试用 GLM 5.2——你可以在聊天机器人 agent 里试用，也可以调用 API，而且我们也有类似 Codex 或 CodeCo 订阅制的编程套餐，方便个人使用 token。我们还分享了部分训练流水线和训练配方，让大家理解为什么这是一个好模型。模型背后有很多东西，不只是拥有优质数据，我们背后还有非常出色的技术。大家可以自己去探索这个模型，看看我们克服了哪些困难。

<details><summary>Original English</summary>

And the last, I want to share a great resource for you to go through GLM 5. 2 is our tech blog. So actually, in that tech blog, we share several things like our Hugging Face repo, how how you can try the GLM 5. 2, you can try the inside the chatbot agent, and also you can call the API, and also we have a coding plan like the Codex or CodeCo subscription for you to use your tokens as individuals. And also we share something about our training pipeline training recipe, which you can understand why it's a good model. So there are a lot of things behind the behind the model, not just a a model that has great data. We also have fantastic technologies behind the model. So you can explore the model yourself. You can see what difficulties we have gone through.

</details>

最后一页幻灯片，其实算是一个“one more thing”。这是我们第一次向整个社区分享 Z code。这个“one more thing”就是我们其实有自己的工具框架（harness），叫做 Z code。它是为 GLM 5.2 打造的，但也支持所有前沿模型。你可以自带 API 密钥接入 Z code。我觉得它的操作方式和 Codex 很像，你可以尝试一些技巧，比如设定目标（goal）或其他压缩上下文（compact）的技巧，就像你在 Codex 和 CodeCo 里做的那样。我觉得这个框架对 GLM 5.2 来说是绝配。

<details><summary>Original English</summary>

And the last slides, actually, it's kind of one more thing. So it's the first time we share Z code to the whole community. So that one more thing is we actually have our own harness, the Z code. Actually, it's built for GLM 5. 2, but also support all frontier models. You can bring your own key. You can connect to Z code. Actually, the I think the operations is similar to Codex. Actually, you you can try some techniques like goal or other like compact technique techniques like what you've done in in Codex and CodeCo, and this harness I think it's the perfect one for GLM 5. 2.

</details>

如果你还没体验过，可以直接搜索 Z code，或者去我们的展位。我们的团队成员正在现场为大家演示这个框架。欢迎来我们的展位，也欢迎以后随时找我交流。下次我一定会亲自去旧金山和大家面对面聊天。谢谢。

<details><summary>Original English</summary>

If you haven't experienced it, you can just search Z code, or you can go to our booth. We have our team members showing this harness to you, and welcome to to our booth, and welcome to like talk to me in the future. And next time I'll definitely be in SF talking to everyone. Yeah, thanks.

</details>

非常感谢。相信我，第一届 World's Fair 的时候，我自己办的会议我却不被允许入境，所以我完全懂这种感觉。不过没关系。非常感谢 Z.ai 团队做出的努力，他们真的很想见见大家。这就是 World's Fair 的全部意义所在：把全球顶尖的 AI 公司和实验室都聚集到一个地方，让大家可以谈合作、见见所用模型背后的团队，问那些他不能公开回答、但私下可以聊的问题。

<details><summary>Original English</summary>

Thank you very much. So trust me, the very first World's Fair, I wasn't allowed to come back in the country for for my own conference, so I know exactly this feeling. But it's all good. The ZAI team really appreciate them making the effort. They really want to meet you. They're here to meet you, and this is the whole point of the World's Fair to bring all the top world's AI companies and labs all in one place so you can do business together, meet the people behind the models that you use, ask the questions that he cannot answer in public, but you can ask in private.

</details>

我也很自豪，Teshen 展示了 Hugging Face 顶级贡献者名单。我觉得那份名单里八个人中有四个都在 World's Fair 现场。我们也在和 NVIDIA、Unsloth、Ollama 以及各种微调团队合作，一起打造大家接下来几天会看到的推理和本地化议题。

<details><summary>Original English</summary>

I'm also very proud. He showed Teshen showed that list of Hugging Face you know top contributors. I think we are four for eight in that list present at World's Fair. We're working with NVIDIA and Unslav and Ollama and and all those sort of fine tuners as well to to make sort of the inference and the local tracks that you're going to see over the next few days.

</details>

那么，再次非常感谢 Teshen。接下来我要请上另外几位嘉宾，我觉得我可能抢了 Ali 的活。接下来我们会和 Hugging Face 以及 MiniMax 聊聊。谢谢。

<details><summary>Original English</summary>

With that, thank you so much, Teshen. I'm going to invite on the next couple folks. I think I think I might be doing Ali's job here. So we'll we'll talk to Hugging Face next and and Minimax. Thank you.

</details>