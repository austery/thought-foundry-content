---
author: Latent Space
date: '2026-12-30'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=RlczppXDDs8
speaker: Latent Space
tags:
  - healthcare-industry
  - medical-billing
  - ai-transformation
  - health-tech
  - medical-ai
title: Commure CTO 解析美国医疗行业痛点与 AI 转型：从账单到平台化
summary: Commure CTO Dhruv Parthasarathy 指出美国医疗行业面临高昂行政负担、支付方与提供方博弈及独立诊所减少等结构性问题。Athelas 与 Commure 合并旨在整合中端与企业级市场，利用 AI 技术（如环境病历记录、语音 Agent 和智能计费）优化营收周期，并推动医疗软件向一体化平台演进。
insight: ''
draft: true
series: ''
category: healthcare-domain
area: work-career
project: []
people:
  - Dhruv Parthasarathy
companies_orgs:
  - Commure
  - Athelas
  - General Catalyst
  - Summa Health
  - Epic
  - CMS
  - United Healthcare
  - Stanford Healthcare
  - Jefferson Hospital
  - HCA
products_models:
  - 环境病历记录
  - 语音 Agent
  - 智能计费
  - 全血细胞计数设备
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
他们可能会告诉你，嘿，在我的合同里，这项服务我会付你20美元。但实际上，他们可能只付给你15美元，你只能自己去发现。你基本上得拼命去争取。

<details><summary>Original English</summary>

They can tell you like, hey, you know, in my contract, I'm going to pay you $20 for this service. And under the hood, they can just be paying you $15 and you just have to find out on your own. You have to basically fight tooth and nail.

</details>

假设针对你的问题，整个护理周期要花100美元。也许你是膝盖出了问题。医院总是在想，怎么才能让这100美元里的99%都花在我们自己的网络内，而不是流到外面去。

<details><summary>Original English</summary>

Let's say there's $100 to be spent on the life cycle of care for your issue. Maybe you have a a knee problem. A hospital is always trying to think about how do we get 99% of that $100 to be spent within our network versus outside.

</details>

医疗债务是人们面临的最大问题之一。大约50%的个人破产是由医疗费用引起的。

<details><summary>Original English</summary>

Healthcare debt is one of the biggest problems people face. About 50% of personal bankruptcies happen due to healthcare costs.

</details>

对我们来说，现在大部分账单工作都由我们的agent来处理。比如，70%的申诉是由agent撰写并发送的。大约90%需要进入门户网站查询的裁定结果，也是由agent完成的。

<details><summary>Original English</summary>

For us, our agents handle most of the billing work now. For instance, [music] 70% of appeals are written by an age uh and sent by the agent. Something like 90% of determining decisions by going into portal are done by an agent.

</details>

你可能会以更快、更激进的速度朝着一个完全错误的方向狂奔。所以错误决策的成本也大大提高了。

<details><summary>Original English</summary>

You can run in a direction which might be the totally wrong direction, way faster and way more aggressively. So the cost of bad decisions has also gone way, way up. [music]

</details>

### 开场与公司起源

>> 好的，今天我们请到了Dhruv Parthasarathy。你是Commure的CTO。是念Commure吗？

<details><summary>Original English</summary>

>> All right, we have Dhruv Parthasarathy. You're the CTO of Kamir. Is it Kamir?

</details>

>> 对，是Commure。我们内部都是这么叫的。

<details><summary>Original English</summary>

>> That's right. Kamir, yeah. Kamir is what we say on the inside.

</details>

>> 好的，Commure。谢谢你来参加。你能简单介绍一下吗？你是怎么加入Commure的？你们为什么创办这家公司？

<details><summary>Original English</summary>

>> Okay, Kamir. Um, yeah, thank you for coming. Could you just give like a brief like intro? Like how did you get involved in Kamir? Um, why did you guys start the company?

</details>

>> 是的，我是Commure的联合创始人之一。至于为什么创办这家公司，我们大概是在九到十年前起步的。我们的目标是，你可以把它想成奥巴马时代那种充满希望的氛围：技术能不能成为社会的积极力量？当时我们的想法是，好吧，市面上的应用已经够多了，SaaS应用也够多了。我们能不能在真正关系到人们日常生活的行业里做点什么？而医疗健康就是这样一个领域，我们觉得如果在这里做点事，显然能以一种没有争议且净积极的方式给人们带来非常正面的影响。所以我们一直感兴趣的是，如何把所有这些正在涌现的精彩技术带入人们的生活，特别是围绕他们的健康。

<details><summary>Original English</summary>

>> Yeah, so I help, you know, I'm one of the co-founders at Kamir. Um, in terms of why we started the company, we started it about now almost nine to 10 years ago. Uh, our goal was, you know, think about it as like kind of the Obama era hopefulness of like, can technology be a positive force in society? And um the goal was like, okay, you know, there's enough apps, there's enough like SaaS applications. Can we actually do something in industries that matter a lot to people's daily lives? And health was one of those things where we were like clearly if we do something here, there can be a really positive implication on people in a non-controversial way and a net positive way. So our interest was always like, how do we take all this awesome technology that's happening and bring it into people's lives, specifically around their health?

</details>

如果你看看过去20年美国社会里哪些东西变得贵得离谱，医疗保健是其中之一。另外两个是教育和住房，对吧？所以这就是我们投身其中的动力：技术到底能不能对医疗保健产生积极影响，降低成本，让它变得更负担得起、更充足等等。我们就是这样开始的。

<details><summary>Original English</summary>

If you look at are the things that have gotten crazy expensive in American society over the last 20 years, healthcare is one of them. The others are education and housing, right? So, that was our motivation in getting involved in all of this is can technology actually have a positive impact in healthcare, bring down costs, make it more affordable, abundant, etc. And yeah, so that that's how we got started.

</details>

### 从血检设备起步

>> 酷。所以你们一开始做的是血检设备。也许我们可以稍微看看这个时间线。你提到它有点不太准确，但我们可以将就着看。

<details><summary>Original English</summary>

>> Cool. So, you guys started with like blood testing devices. So, like maybe we can like look at this timeline a little bit. You mentioned it's like a little bit off, but you know, we can we can work with it.

</details>

>> 对，可以。没问题。

<details><summary>Original English</summary>

>> Yeah. Sure. Yeah, yeah. Sure.

</details>

>> 你们一开始做血检设备。为什么呢？当时的假设是什么？然后我们也许可以聊聊它后来的演变。

<details><summary>Original English</summary>

>> Um so yeah, you guys started with like blood testing devices. So, maybe like yeah, like why? Like what was the hypothesis there? And then maybe like um we can talk about the evolution of that.

</details>

>> 好啊。不如我直接带你过一遍完整的演变过程吧？

<details><summary>Original English</summary>

>> Yeah. Yeah, why don't I just walk you through the the full evolution? So,

</details>

>> 好的，可以。

<details><summary>Original English</summary>

>> Yeah. Sure. Yeah.

</details>

>> 我们起步的时间点，正好在CNN（也就是ConvNets）大放异彩之后不久。我们看到了一个非常明确的机会，可以把所有这些影像研究应用到血细胞分类和计数这个想法上。于是我们造了一台设备，本质上就是取你一滴血，把它制成血涂片——也就是病理学家做的事——然后做人类病理学家在显微镜下做的同样的事：数血细胞的数量，对它们进行分类，从而给出你的血细胞计数，具体来说就是所谓的CBC全血细胞计数检查，包括白细胞计数、中性粒细胞计数、淋巴细胞计数、嗜酸性粒细胞以及其他几个指标。所以我们造了——

<details><summary>Original English</summary>

>> we started kind of right after the time CNNs were having their big moment, which is ConvNets. Um and we saw a clear opportunity to start applying all this imaging research towards basically the idea of classifying blood cells and counting them. And so, we built a device that would essentially take a drop of your blood, turn it into a blood smear, which is what pathologists do, and then do the same things a human pathologist does under a microscope, which is count the number of blood cells, classify them, and by doing so, give you your blood count, specifically your what's called a CBC panel, which is your white blood count, neutrophil count, lymphocyte count, eosinophils, a few other markers. And so, yeah, that we we built

</details>

>> 正常情况下，人们基本上是靠肉眼去数。

<details><summary>Original English</summary>

>> Normally, people would have done that like by eye, basically like counting, yeah.

</details>

>> 有两种方式。一种叫流式细胞仪，就是取一管血送进这台机器，它基本上是通过光偏转来确定颗粒的大小和数量。还有一种就是人工方式，即病理学方法，用样本制作血涂片，在显微镜下拍照、数细胞。所以我们的设备本质上就是一台连着摄像头的显微镜，对细胞进行所有这些离线处理。

<details><summary>Original English</summary>

>> Uh there's there's two ways. There's something called a flow cytometer, which is you take a vial of blood uh and you send it through this machine that essentially looks at light deflection to determine the size and amount of particles. And then there's also the human manual way, which is pathology, which is you create a blood smear from the sample, you count the cells, you take images on a microscope. So, our device was essentially a microscope with a camera attached to it that did all this offline processing on on the cells.

</details>

而且我们让那款产品完全通过了FDA批准。这相当了不起。我们摸清了从如何开展临床试验到如何让设备通过FDA审批的所有流程，而且我们做到了。所以直到今天，全国仍有成千上万的肿瘤患者在家里使用我们的产品来了解自己的血细胞计数，这在我们开始之前其实是不太存在的东西。

<details><summary>Original English</summary>

Um and we got that product fully FDA cleared. So, pretty remarkable. Like we figured out everything from how to run clinical trials, how to get a device through the FDA, and we did. So, even today, there are there are thousands of oncology patients throughout the country who use our product to know their blood count at home, which is not not really something that existed before we got started.

</details>

我们就从那里起步了，非常令人兴奋。当时我们基本上对技术方面比对商业方面感兴趣得多。这有点是因为我们都是工程师。

<details><summary>Original English</summary>

So we started there, right? And exciting. We were all we were basically like much more interested in the technology side than the business side back then. And and that was kind of because we were all engineers.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 然后我们进入了这个行业，开始学习。我们开始去小型医疗诊所，跟他们说，嘿，你们可以用这个来监测病人之类的。接下来我们学到的是，好吧，医生基本上需要为与这台设备相关的服务开账单收费，这样才能赚到钱，整件事对他们来说才说得通。于是我们说，好啊，我们来帮你们开账单。当时有一个叫远程患者监测的项目，你可以开始为监测患者的各项指标收费。于是我们就想，我们能不能不仅提供设备，还负责相关服务的账单结算，这样医生就不需要把这件事外包给别人，我们的收入也不必依赖于第三方账单公司了？

<details><summary>Original English</summary>

>> And then we we got into the industry and we started learning like we started going to small healthcare practice and be like, hey, you can use this to monitor your patients, etc. The next thing we learned was, okay, doctors needed to basically bill for the services associated with this with this device to be able to make money and for this all to make sense to them. And so we're like, great. Okay, we'll help you bill for it. And there was a program called remote patient monitoring where you can start billing for monitoring things for patients, right? And so then we got into, okay, can we start not only giving the devices but billing for the services associated with it so that doctors don't need to basically hand this off to someone else and, you know, our revenue is not dependent on this third party biller, right?

</details>

于是我们开始这么做，然后意识到，天哪，第一，这比我们预想的难多了。医疗保健中简单的交易流程，比你能想象的要复杂得多。第二，我们意识到这是行业里一个完全没有解决的问题。从“我完成了服务”到“我能可靠地收到钱”，其实根本没有一个简单的方法。

<details><summary>Original English</summary>

And so we started doing that and then we realized, oh my god, this is one, a lot harder than we expected. The simple process of of transactions in health care are way, way more complicated than you can anticipate. And two, we realized it's a completely unsolved problem in in the industry. There's actually no simple way of going from I've completed the service to I'm going to get paid reliably on it.

</details>

所以我们为自己的产品搭建了一个账单平台，然后意识到这是一个更大的想法，或者说是一个更普遍的问题，我们可以为整个医疗诊所本身搭建账单系统。于是我们开始这么做，进入了更广泛的问题领域：如何确保你提供的所有服务都能收到钱。

<details><summary>Original English</summary>

So we built a billing platform for our own product and then we realized it's a much bigger idea or it's a much more generalized problem and we can build billing for the entire health care practice itself. And so we started doing that. We got into the broader problem of how do we make sure that all the services you do, you're getting paid for.

</details>

从那以后，它继续进一步演变。我们意识到，你不仅需要一个账单平台，你还需要一个病历记录平台，你需要一个EHR系统本身，你需要一个患者登记系统。要经营好一家医疗诊所，缺失的基础设施实在是太多了。这就是公司大概的演变过程。我们了解了所有这些，并且决定把它们全部做出来。

<details><summary>Original English</summary>

And then [gasps] from there, it continued to evolve further. We we realized that not only do you need a billing platform, you need a documentation platform, you need a um EHR itself, you need an intake system. So there's all this infrastructure that's missing to run a health care practice well. And that's kind of the evolution of the company. We we we we learned about all of it and we decided to build all of it.

</details>

>> 从偏硬件转向软件这边，是有某种商业原因吗？

<details><summary>Original English</summary>

>> Is there like a business reason for moving from I guess like more hardware to the software side of things?

</details>

>> 有商业原因吗？我会说，这只是因为更紧迫的问题在那里，而且特别是在医疗服务提供方（provider）的格局中，他们真的非常缺乏关键的软件工具。他们现在并不一定渴望更多的硬件来做检测之类的。

<details><summary>Original English</summary>

>> Is there a business reason? I would say it's just where the more acute problem was um and specifically in the provider landscape, they're really missing key software tools. They're not necessarily craving more hardware to do testing, etc. right now.

</details>

>> 嗯。而且之前你提到，你们试图把那款显微镜产品卖给这些小诊所。是诊所在使用它们，还是诊所把样本寄给第三方，由某个实验室来做？

<details><summary>Original English</summary>

>> Mhm. Yeah. And also previously, you mentioned that you guys were trying to sell that microscope product to like these like small clinics. Were clinics using them or were clinics like sending that off to like a third party and like there's like some lab that was doing it?

</details>

>> 不，我们不做实验室。我们做的是直接居家检测。所以他们会把设备交给患者，由患者自己进行检测。

<details><summary>Original English</summary>

>> Mhm. No, so we we didn't do labs. We were doing direct home testing. So they would give it to their patients and the patients would do testing with it.

</details>

>> 哦，我明白了。其实为什么会有这种需求呢？我很好奇。像我可能更希望由实验室来做检测，而不是自己做。

<details><summary>Original English</summary>

>> Oh, I see. Why was that a thing actually? I'm I'm curious. Like I would probably want my testing done by a lab, not myself.

</details>

>> 啊，好的。有特定类型的患者其实需要居家检测和即时检测。比如正在接受肿瘤治疗的患者。化疗的一个副作用是你的血细胞计数会降得很低，这种状况叫中性粒细胞减少症。如果中性粒细胞计数（血细胞计数的一种）降得太低，一次简单的感染就可能要了你的命。所以如果你认识正在接受化疗的人，你会知道他们一直在隔离，非常非常小心。

<details><summary>Original English</summary>

>> Ah, okay. There's specific types of patients who actually need at-home testing and immediate testing. These are patients who are undergoing, for instance, oncology treatment. So a side effect of chemotherapy is your blood count drops really low. Uh it's a condition called neutropenia. And basically what happens if your neutrophil count, which is a type of blood count, goes too low, a simple infection can take you out. So that's why if you know anyone who's going through chemotherapy, they're isolating, they're really, really careful.

</details>

所以有各种各样像这样导致血细胞计数受到抑制的病症，这些患者尤其需要监测它。还有一种情况，基本上是某种精神分裂症药物的副作用，那种药也会导致血细胞计数可能低于预期。这些就是你需要实时获取这些信息、不能干等实验室结果的各种原因。

<details><summary>Original English</summary>

Um so there's a variety of different conditions like this that cause your blood counts to be suppressed and those patients in particular need to monitor it. There's another one for essentially a side effect of a of a schizophrenia drug, and that drug also causes your blood count to potentially go lower than expected. [gasps] So um these are the variety of reasons why you need real-time information about these things and you can't just wait for a lab.

</details>

### 与Commure合并

>> 好的。也许我们可以稍微过一下这个时间线。你们从血检设备起步，然后你提到你们进入了账单服务领域。那你们是什么时候和Commure合并的？那时候你们叫Athelas。

<details><summary>Original English</summary>

>> Okay. So maybe we can go over this timeline a little bit. So okay, you guys, you started with the blood testing devices. You you said you got into um billing services. And then uh when was it that you guys like merged with Camier? So at that point, you guys were called Athelas.

</details>

>> 对。你的时间线是对的。我们是在2023年10月合并的。

<details><summary>Original English</summary>

>> Yeah. Yeah. Uh your timeline's right. October 2023 is when we merged.

</details>

>> 好的，酷。那当时是什么情况？你们为什么合并？

<details><summary>Original English</summary>

>> Yeah. Okay, cool. And yeah, what did that look like? Like why did you guys merge?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 当时的假设是什么？

<details><summary>Original English</summary>

>> What was the hypothesis there?

</details>

>> 两家公司的区别在于，Athelas更偏向于中端市场的独立执业医生。比如最多200人一起工作的医疗服务团队，那就是我们真正服务的市场。而Commure是在General Catalyst内部孵化的，它的设计初衷是服务全国最大的企业级客户。比如HCA、Jefferson Hospital，这些都是他们早期的客户。

<details><summary>Original English</summary>

>> Yeah, so um the difference in the two companies was Athelas was much more around these mid-market independent practice doctors. So think about provider groups of up to like 200 people who are working together. And that [gasps] was the market we really served. Camier was was incubated within General Catalyst and it was designed to serve the largest enterprises in in the country. So think HCA, think uh Jefferson Hospital. These were some of their early customers.

</details>

所以这次“联姻”的核心想法就是：我们能不能用一套相似的产品去同时切入这两个市场？对我们来说，进入企业级市场真的是我们长期最终想去的地方。我们能不能利用Commure已经完成的所有工作来帮助我们快速弥合这个差距？而对Commure来说，所有这些产品不仅在中端市场很有趣，在企业级市场也很有趣。在某种程度上，面临的是同一套问题。我们能不能利用他们的产品能力，同时也向高端市场拓展？或者说，把那些能力也带到高端市场。

<details><summary>Original English</summary>

And so the marriage was all about the idea of can we go after both markets with a similar product set? And, you know, for us, it was like, hey, like getting into the enterprise space is really where we want to eventually get to long term. Can we utilize all the work that Kamura has done to help bridge that gap quickly? And for Kamura, it was all about all these products are really interesting not just in the uh mid-market space, but in the enterprise. It's the same set of problems to an extent. Can we utilize their product capabilities and move up market as well? Or yeah, bring those up market as well.

</details>

### 美国医疗行业的运作方式

>> 我明白了。所以你们合并了，然后之后发生了一大堆关于AI的事情。我们可以聊聊那个。不过也许我们可以先从“医疗行业是什么样的”开始？因为我对它怎么运作非常陌生。也许我们可以稍微深入讲讲。

<details><summary>Original English</summary>

>> I see. Okay, so then you guys merge and there's like a bunch of AI stuff that happens after that. [laughter] So we can talk about that. Um but maybe yeah, maybe we can just start with like what does the healthcare industry look like? Cuz like I'm very new like to how it all works. So yeah, maybe we could go into that a little bit.

</details>

>> 你想了解哪方面呢？

<details><summary>Original English</summary>

>> What what are you interested in learning about?

</details>

>> 第一，每当我听人谈论医疗行业时，他们总是说到支付方（payers）和医疗服务提供方（providers）之类的。那到底是什么样的？我不太清楚，不过看起来Claude帮我画了一张很不错的图来解释。也许这能帮助我们展开对话。

<details><summary>Original English</summary>

>> I mean, number one, maybe like whenever I hear people talk about like the healthcare industry, they always talk about like, oh, like payers and like providers and like all that. Like what does that look like? I don't really know, but it seems like Claude did a pretty good job of making like a diagram to explain it to me. So maybe maybe this will help uh ground the conversation.

</details>

>> 当然可以。我们就从一个非常简单的方式开始讲起，那就是与美国大多数其他交易系统不同，在医疗保健中，接受服务的人并不是付钱的人。所以你可能会去看病接受护理，但通常那部分护理费用里有一部分是由保险公司支付的。这也有例外，比如如果你去打肉毒素之类的，通常是现金自付，那是其中的一个子市场。但可以说绝大多数服务都是以这种方式提供的。

<details><summary>Original English</summary>

>> Sure. Okay. Um yeah, yeah, we'll we'll start with a a very, very simple way of talking about it, which is unlike most other transaction systems in the country, healthcare is where the person receiving the service is not the one paying for it, right? So you may go and and get healthcare, but usually um some portion of that care is being paid for by an insurance company. Um there are exceptions to this. For instance, if you're getting Botox or something, usually that's cash pay or and then that that's a submarket of this. But let's say like, you know, the the vast majority of services are rendered in this way.

</details>

现在让我来讲讲在内部这是一种什么感觉，因为我觉得从宏观上看这都能理解，但背后的商业影响其实非常巨大。假设你是一家小型医疗诊所，现在你的生活变得极其复杂，我来解释一下为什么。拿最简单的类比——餐厅来说。在餐厅里，你点菜、付钱，我收钱，我知道我拿到了我应得的钱，交易就完成了。但在医疗保健里，要复杂得多。

<details><summary>Original English</summary>

Now, what let me let me talk about what that feels like on the inside because I think at a high level that all makes sense, but the business implications are pretty huge. Let's imagine you are a small provider practice, right? Uh now your life is wildly more complicated, and I'll talk about why, which is let's take the most the simplest analogy, which is a restaurant. You know, a restaurant, you order food, you pay for it, I can collect it, and I know I'm getting the money I I, you know, um deserve and my transaction's done. In healthcare, it's a lot more complicated.

</details>

第一，你进来接受服务，然后就会有一堆麻烦：等等，你到底有没有资格享受这项服务？你该不该做这个项目？第二，你该付多少钱，你的保险公司又该付多少钱？而且我需要提前把你该付的部分收上来，因为你的保险公司会让我自己回来找你要钱。而一旦你离开了诊所，想再从你这里收到钱就难多了。

<details><summary>Original English</summary>

One, you'll come in, you'll get the service, and then there's all the complication of like, wait, um are you even eligible for this service? Should you even get it? Second, how much do you owe versus how much does your insurance owe? And I need to collect what you owe upfront because your insurance is going to tell me to come back and get you. And as soon as you leave the clinic, it's way harder to get money out of you.

</details>

第三，现在我必须跟这个无名无脸的组织打交道，它会在接下来的3个月里把我丢进一个无限循环的电话迷宫里。我该怎么——

<details><summary>Original English</summary>

Third, it's now I have to work with this nameless, faceless organization uh that's going to send me in an infinite call loop for the next 3 months. And how do I

</details>

>> 作为医疗服务提供方的我。

<details><summary>Original English</summary>

>> Me as the provider.

</details>

>> 对，作为医疗服务提供方的我。第四，这个无名无脸的组织可能会突然说，其实你没有资格提供这项服务，或者我不会付给你你以为自己该拿的钱。而我得想办法去跟它抗争。

<details><summary>Original English</summary>

>> Me as the provider, yeah. Fourth, this nameless, faceless organization can suddenly say, actually, you know, you're not eligible for this service or I'm not paying you what you think you should get paid. And somehow I have to have a way of of fighting that.

</details>

最后是，他们可能会告诉你，嘿，在我的合同里，这项服务我会付你20美元。但实际上，他们可能只付给你15美元，你只能自己去发现。你得跟他们打官司。你基本上得拼命去争取。

<details><summary>Original English</summary>

Last is they can tell you like, hey, you know, in my contract, I'm going to pay you $20 for the service. And under the hood, they can just be paying you $15. And you just have to find out on your own. You have to litigate against them. You have to basically fight tooth and nail.

</details>

这就是经营一家医疗企业在内部真实的感受。它其实是我们在美国社会中听到的许多问题的一个缩影：小人物和小企业家在对抗这些巨头企业。而这仅仅是为了拿到他们已经完成的工作的报酬。然后最后一点是，患者以为自己应该付X金额，有时却要付Y金额。现在你必须当那个跟他们仲裁的人，跟他们说，嘿，我知道你以为自己只需要付10美元，但你的保险其实不报销这个，你得付50美元或者100美元之类的。所以内部真的非常非常混乱。

<details><summary>Original English</summary>

So that's the reality of what it feels like on the inside to be a healthcare business. It's really a microcosm of a lot of the problems we hear about in American society where small guys and small entrepreneurs are fighting these giant corporations. And this is to basically just get paid for work they did. And then the the last bit of it is like, you know, the patient expects that they should owe X amount and sometimes they owe Y. And now you have to be the one arbitrating with them and be like, hey, I know you think, you know, you're only supposed to pay $10, but your insurance is actually not going to cover this and you have to pay $50 or $100 or whatever. So it's very, very messy on the inside.

</details>

嗯，这就是它运作方式的一个大致概览。我回答了你的问题或者给了你足够的背景信息吗？

<details><summary>Original English</summary>

But yeah, that's a high level overview of how it works. Um did I answer your question or give you enough context?

</details>

嗯。

<details><summary>Original English</summary>

Yeah.

</details>

### 独立诊所为何减少

>> 嗯，很清楚，很有道理。也许我可以听听你对这组数据的看法。这是不是就是我们看到这个趋势的原因？这组数据显示，从2012年到2024年，独立医生诊所的比例下降了。从大约60%降到了大约42%，你会看到更多医院拥有的诊所，以及更多私募股权拥有的诊所。这就是我们看到这种趋势的原因吗？

<details><summary>Original English</summary>

>> Yeah, that makes sense. That makes sense. So maybe I can get your thoughts on this data here. So is that kind of to maybe why we're seeing this trend? Basically, what this is showing is like uh independent physician practices from 2012 to 2024 is like gone down. So, from like 60% to like 42%, you're seeing like more hospital and practices and you're seeing more like private equity owned practices. Is this kind of like why you're seeing this trend?

</details>

>> 对。这里面有几件不同的事情在发生。

<details><summary>Original English</summary>

>> Yeah. Yeah. Yeah. Um there's a couple different things going on here.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 第一，经营一家医疗诊所的行政负担实在是太庞大了，今天大多数人都不想处理这些，或者人们正试图卖掉自己的诊所，好回去专心当医生。这具体是什么样的呢？就是为了收到钱而要面对的所有官僚程序；每次你搞砸了都可能被告的法律风险；还有雇佣真正经营诊所所需劳动力的困难。这里有很多专业劳动力，比如账单员、资质认证专家，当然还有你的医生、医疗服务提供者等等。所以背后的部分原因就是，在没有新工具帮助他们工作的情况下，这件事变得难多了，他们就会想：“天哪，我当医生可不是为了做所有这些破行政工作的，对吧？”

<details><summary>Original English</summary>

>> So, the first is the administrative burden of running a healthcare practice is just gigantic and most most people today don't want to deal with that or people are trying to sell off their practices so they can just go back to being a doctor. And so, what does that look like? It's all the, you know, bureaucracy of getting paid. It's all the legal risk you take on of potentially getting sued every time you you mess up. Uh it's the difficulty in hiring the labor you need to actually run a run a practice. There's a lot of specialized labor like pillars, credentialing experts, obviously your your doctors, providers, etc. And so, [gasps] a part of what's going on behind this is it's just become a lot, lot harder with no new tools to help them do their job, and they're like, "Jeez, I did not get into I did not get into being a doctor to do all this admin crap, right?"

</details>

你看到的第二部分是，过去20年里医院的商业模式发生了一些微小的变化，医院变得更精明了，它们会说：嘿，我想把通向我医院的客流源头掌握在自己手里。让我进一步拆解一下。医院基本上是靠少数高价值的手术和特定类型的患者来赚钱的。比如肿瘤科是它们的一大业务线，心脏外科手术是一大业务线，膝关节手术之类的也是一大业务线。

<details><summary>Original English</summary>

The second part of what you're seeing is the business model of a hospital has slightly changed over the last 20 years where hospitals have become more savvy in saying, hey, I want to own the lead generation into my hospital. So, let me break this down a little further. Hospitals basically make money off a few high high dollar value procedures and and and types of patients. That's things like oncology is a big business line for them. Their cardiology surgeries are a big business line for them. Their your knee surgeries and things like that are big business lines for them.

</details>

所以医院的生意就是，如何确保所有可能需要这些高价值护理的人都来我们这里？它们的做法是去收购周围所有的门诊诊所，跟它们说，嘿，你现在是斯坦福或者我的医疗网络的一部分了。当患者因为这个来看病时，默认或者最简单的路径就是把他们转诊到主医院，对吧？

<details><summary>Original English</summary>

So, the business of of hospitals is like, how do we make sure everyone who might need one of these high dollar types of care comes to us? And the way they do that is they go and buy up all the outpatient clinics around them and say, hey, you are now part of say Stanford or you are now part of my health network. And when a patient comes in for this, you know, the the default or the simplest pathway will be for you to send them to the main hospital, right?

</details>

它们会追踪一个叫“流失率（leakage）”的指标。所谓流失率就是，假设针对你的问题，整个护理周期要花100美元。也许你是膝盖出了问题。医院总是在想，怎么才能让这100美元里的99%都花在我们自己的网络内，而不是流到外面去。所以这激励了你看到的很大一部分现象，也就是医院拥有的诊所不断增加。它们在收购自己的客流来源，以便控制医疗体系内的资金流向。与此同时，医生们也在精疲力竭，不想再经营自己的诊所了。

<details><summary>Original English</summary>

They track something called leakage, and the leakage is like, let's say there's $100 to be spent on the life cycle of care for your issue. Maybe you have a a knee problem. A hospital is always trying to think about how do we get 99% of that $100 to be spent within our network versus outside. So that's incentivized a lot of what you're seeing, which is hospital-owned practices increasing. They are buying up their lead sources so that they can control the flow of money in the healthcare system. At the same time, the physicians are burning out and don't want to run their own practices.

</details>

>> 所以当你说门诊诊所时，那些基本上是指急诊室（ER）吗？

<details><summary>Original English</summary>

>> So when you say like outpatient clinics, those are basically like ERs?

</details>

>> 也有门诊急诊室。我说的也包括家庭诊所。

<details><summary>Original English</summary>

>> There are outpatient ERs. I'm also just talking about family practices.

</details>

>> 比如紧急护理中心（urgent cares）之类的？

<details><summary>Original English</summary>

>> Like urgent cares, like that sort of thing?

</details>

>> 不只是紧急护理中心。它可以是你的全科医生、初级保健医生（PCP）。门诊基本上是指大多数不在医院大楼里发生的医疗服务。而且它们往往是更独立的诊所。

<details><summary>Original English</summary>

>> Not just urgent cares. It can be like your uh general practice doctor, your PCP, your outpatient is is basically anything that's not happening in a hospital building largely. Um and they tend to be more independent clinics.

</details>

>> 你倾向于认为这是一个好趋势还是坏趋势？

<details><summary>Original English</summary>

>> Do you tend to think that this is a good trend or a bad trend?

</details>

>> 我觉得平衡肯定被打破了。我的意思是，对于医疗服务提供者来说，我肯定Claude可能在你的准备资料里给了你这个。提供者——

<details><summary>Original English</summary>

>> I think the balance is off for sure. Um what I mean by this is for providers, if you I'm sure Claude might have given you this in in your your prep sheet. Providers

</details>

>> 不，这个是我自己做的。

<details><summary>Original English</summary>

>> No, I made this myself. [laughter]

</details>

>> 好吧。但你会发现，医疗服务提供者正在精疲力竭，他们觉得自己正在失去很多使命感。这跟大多数人的情况一样。如果你在这些巨头组织里工作，你就会变成机器里的一个齿轮，你原本可能拥有的很多热情和使命感都会被大大稀释，除非你恰好就是那种喜欢大公司的人。这是第一点。很多医生觉得自己的自主权变少了，权力变少了，创作自由变少了，对自己职业及其发展方向的控制力也变少了。

<details><summary>Original English</summary>

>> Okay. Um but one of the things that that you'll find is that providers are burning out and they're feeling like they're losing a lot of their purpose. Like most providers when like and it's the same thing that happens for most people. If you work for these giant organizations, you become a cog in the wheel and a lot of the uh passion you might have, a lot of the purpose really dilutes unless, you know, you just happen to be a big company kind of person. So that's one. A lot of doctors feel like they have less agency, less power, less creative freedom, and they have less control over their profession and where it's headed.

</details>

第二点是，患者发现很多时候他们觉得自己得到的护理没那么个性化了。他们记得30年前的世界，那时候他们知道医生的名字，医生也去他们当地的杂货店、社区中心、教堂什么的。而现在感觉冷漠多了，感觉像是在跟一家大公司打交道。

<details><summary>Original English</summary>

Second [gasps] is patients are finding that a lot of times they feel like their care is less personalized. They remember a world like 30 years ago where they knew their doctor by name, where their doctor went to their, you know, local, let's say grocery store, community center, church, whatever. Um and now it feels a lot more impersonal. It feels like they're working with a corporation.

</details>

第三点我要说的是，这些超级庞大的组织在很多方面并不一定能照顾到人们的本地需求。我觉得它们非常高效，有时也非常好，但我认为我们希望看到这样一个世界：医疗服务提供者能重新觉得自己是个医生，而且他们有独立的选择权，无论是想加入大公司，还是想自己单干——这是今天大多数工程师拥有的自由，也是大多数创意工作者拥有的自由。我确实觉得现在朝另一个方向走得太激进了。

<details><summary>Original English</summary>

The [gasps] third thing I'll say is um it's these giant, giant organizations are in many ways not necessarily tuned to the local needs of people. So I think they're heavily efficient and sometimes they're very good, but I think we want to see a world where providers can feel like they're providers again, and that they have independence over whether they want to join a big corporation or whether they want to do their own thing, which is the freedom that most engineers have today, um, or the freedom that most, like, creative people have. I do think it's moved in too aggressively the the other direction.

</details>

### 政府政策与Medicare定价

>> 那政府在这整件事里扮演什么角色？他们是不是在试图阻止这种趋势发生？我猜他们会想阻止，或者至少人们似乎很讨厌私募股权，所以不希望看到私募股权支持的医院。但我不太清楚政府或者法律在其中是怎么起作用的？

<details><summary>Original English</summary>

>> Just like government play into all of this. So like are they trying to discourage this trend from happening? Like I [gasps] would assume they want or at least like people seem to hate private equity, so like, you know, they don't want private equity backed hospitals. But yeah, I don't know, like how how does the government or like law play into this?

</details>

>> 从宏观上看，政府试图解决的大问题——至少在书呆子式的政策层面上——是我们在医疗保健上花了太多钱，但结果却不怎么样。所以他们试图激励如何以更低的价格提供同样高质量的护理，这是第一点。第二点他们试图平衡的是，很多时候，一家医院就是某个地区最大的雇主。所以你当地的代表，假设你在内布拉斯加州之类的地方，那个选区的代表肯定认识医院的CEO，因为那是最大的雇主。

<details><summary>Original English</summary>

>> The government at a high level, like the the big problem it's trying to solve, um at least at the wonky policy level is we're spending way too much on healthcare for not particularly great outcomes. So they're trying to incentivize how do we give cheaper but equal quality care, right? Uh that's one. The second thing they're trying to balance that with is oftentimes a hospital is the biggest employer in a given region. So your local representative, let's say you're in, I don't know, like uh Nebraska or something, that the rep of that of that district will know the hospital CEO because it's the biggest employer.

</details>

所以政府往往有几个不同的优先事项。第一，怎么解决我们在医疗保健上花钱太多的问题？第二，怎么同时让当地的县等等觉得他们正在接受高质量的医疗服务，并且感到被支持？因为一旦你停掉服务，人们立刻就会感受到。

<details><summary>Original English</summary>

So the government tends to have a few different priorities. One, how do I fix the problem of us spending way, way too much in healthcare? Two, how do I keep my local county or etc. feeling like they're receiving high quality healthcare services at the same time and feeling supported? Cuz the minute you stop services, people immediately feel it, right?

</details>

他们是怎么试图解决成本问题的呢？你看到的很大一件事是，他们正在激励更多的护理在门诊进行。比如，在所谓的日间手术中心（ASC）做的手术，价格只是在大医院做同样手术的一小部分。这里面有一个叫“设施费（facility fee）”的东西，设施费占了成本的很大一部分。所以他们就在想，好吧，我能不能激励更多这样的护理在更便宜的地方进行？他们的方法基本上是激励更多医疗服务提供者去创办ASC；同时鼓励推出更高免赔额的保险计划，让患者自己来做决定，也就是让他们切身感受到去大医院做手术的成本。这是一种方式。

<details><summary>Original English</summary>

How are they trying to solve the cost problem? One of the big things you're seeing is they're incentivizing more care to happen in outpatient. So for instance, a surgery done in what's called an ambulatory surgery center, ASC, is like a fraction of the price of that same done in a big hospital. There's something called a facility fee that happens, and the facility fee is like a a lion share of the cost. And so they're like, okay, can I incentivize a lot more of this care to happen in the cheaper location? And the way they do that is basically they are incentivizing more providers to start ASCs. They are uh encouraging basically higher deductible plans where patients make those decisions for themselves, as in they feel the cost of going and doing it in the big hospital. Um so that's one way.

</details>

第二是，你从这届政府那里听过，将来也会听到：他们正试图让医疗体系在“你要跳过多少道坎才能收到钱”这件事上变得更简单。这是一个更长期的政策问题，我觉得短期内不会得到解决。这些就是主要的政策讨论。

<details><summary>Original English</summary>

The second is, I mean, you you've heard it from this government, you'll hear it in the future. They are trying to make the healthcare system simpler in terms of the how many hoops you have to jump through to get paid. You know, that's a a longer term policy issue. I don't think it's going to get solved anytime soon. Those are kind of the the big policy discussions.

</details>

然后还有一个一直在进行的讨论：我们应该付给医生多少钱？这方面是由政府通过CMS费率来设定的。CMS是美国联邦医疗保险和医疗补助服务中心，他们决定所谓的Medicare收费标准，而这往往成为所有人决定为某项服务支付多少钱的锚点。所以他们来设定这些标准。现在这些标准的增长速度远低于通货膨胀，而且这是故意的。他们在试图控制医疗成本。这些就是背后正在发生的一些事情。

<details><summary>Original English</summary>

And then there's always a constant discussion that happens of how much should we pay doctors? Like that that's set by the government in terms of the CMS rates. CMS is the Center for Medicare and Medicaid services, but they determine what's called a Medicare fee schedule, and that tends to be like the anchor point around which everyone decides how much to pay for a given service. So they set those. They're growing them much slower than inflation right now, and that's on purpose. They're trying to control healthcare costs. So so those are some of the things that are happening under the hood.

</details>

>> 抱歉，能再稍微解释一下吗？所以你是说Medicaid基本上决定了医疗保健的成本？

<details><summary>Original English</summary>

>> Sorry, so could you explain that a little more? So you're saying like um Medicaid basically determines the cost of health care?

</details>

>> CMS这个国家机构，它的运作方式是有一套所谓的收费标准（fee schedule）。你可以把收费标准想象成一个合同费率，意思是——

<details><summary>Original English</summary>

>> CMS, which is the national body, the way it works is they have something called a fee schedule. A fee schedule, think about it like a contract contracted rate saying

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mhm.

</details>

>> 如果你有Medicare，Medicare是全国最大的支付方。

<details><summary>Original English</summary>

>> if you have Medicare, Medicare is the biggest payer in the country.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mhm.

</details>

>> 如果你有Medicare，而且你在这个县做了X项服务，这就是我要付给你的钱。这基本上就设定了比如膝关节手术的费率，针对那个膝关节手术有一个合同费率。大多数私人保险计划都会锚定这个标准，然后说，我们将支付Medicare费率的1.3倍，或者1.1倍之类的。这往往就是所有费率设定的锚点。

<details><summary>Original English</summary>

>> If you have Medicare and you do service X in this county, here's how much I'm going to pay you. All right? That basically sets the rate of for instance, like you have a knee surgery, here's there's a contracted rate for that knee surgery. Most private insurance plans will anchor around that and say, we are going to be, you know, we will pay 1.3 x the cost the Medicare rate, or we will pay, you know, 1.1 x the Medicare or whatever. That tends to be the anchor point around which all the rates are set, right?

</details>

而且围绕着这些费率是如何设定的，还有一整套非常有趣的游说过程。医生之间也会有内斗，比如骨科医生会说，膝关节手术应该付更多钱，XYZ应该付更少。家庭诊所医生会说，我们的报酬太低了，你们这是在打击正常的常规护理，偏向那些高度专业化的护理，我们需要解决这个问题。总之，关于这些费率怎么定，背后有一个庞大的游说过程。这些费率定下来之后，在很多方面就决定了医院、小诊所等所有人最终能拿到多少钱。

<details><summary>Original English</summary>

And there's a whole wildly interesting lobbying process around how those rates get set. Which doctors get to control Like doctors have their own infighting, as in orthopedic surgeons will say, you know, knee surgery should get paid more and XYZ should get paid less. The family [gasps] practice doctors say, we're getting underpaid. You're disincentivizing normal um general care for these highly specialized care and and, you know, we need to fix that. So anyways, there's a big lobbying process that happens for how these rates get set. Those rates get set and then that kind of defines how much hospitals, small practices, all these guys end up getting paid in [gasps] many ways.

</details>

然后还有一个私人签约的过程。所以每一家私人保险公司，比如United Healthcare，都会和你进行直接的签约流程，跟你说，你是一名医生，你想加入United Healthcare的医疗服务提供者网络。好的，这就是我将为你的服务支付的费用。你可以去谈判，而围绕着如何谈判并为自己争取更高的费率，又有一个完整的世界。

<details><summary>Original English</summary>

And then there's, you know, there is a private contracting process. So every private insurance, let's say United Healthcare, will have a direct contracting process with you saying, you're a doctor, you want to be part of the United Healthcare provider group network. Okay, here's how much I'm going to pay you for your services. And you get to negotiate that and there's a whole world around how you negotiate and get higher higher rates for yourself.

</details>

>> 为什么私人保险公司要付得比Medicare多呢？也许这是个蠢问题。他们为什么要说1.3倍？为什么那是基准？

<details><summary>Original English</summary>

>> Why do the private insurance companies pay more than Medicare? Maybe that's a dumb question. So why do they say 1.3 x? Like why is that the base?

</details>

>> 他们基本上是想表明自己能拿到最好的医疗服务提供者。所以他们想创造激励措施，让最好的医生加入他们的网络。

<details><summary>Original English</summary>

>> They want to basically show that they're getting the best providers. So they want to create incentives for the best providers joining their network.

</details>

>> 保险公司？

<details><summary>Original English</summary>

>> The insurance companies?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 哦，好的。

<details><summary>Original English</summary>

>> Oh, okay.

</details>

>> 保险公司想那么做。他们可能想跟高端品牌之类的联系在一起。

<details><summary>Original English</summary>

>> The insurance companies want to do that. They want to be potentially associated with premium brands, things like that. Um

</details>

>> 哦，有意思。所以像Stanford Healthcare收费就会比别的——

<details><summary>Original English</summary>

>> Oh, interesting. So like Stanford Healthcare will charge more than other

</details>

>> 他们会根据保险来收费。所以如果你是——

<details><summary>Original English</summary>

>> They will charge based on the insurance. So if you're

</details>

>> 嗯，他们所属的保险公司——

<details><summary>Original English</summary>

>> Well, the insurance company that they're a part of

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 大概会想要他们，因为他们有品牌影响力。

<details><summary>Original English</summary>

>> will presumably want them because they have the brand name.

</details>

>> 没错。想象一下明天你在登记公司的医疗保险，结果发现公司医疗保险不支持斯坦福。你肯定会想，搞什么鬼？我过去10年一直去斯坦福看病，现在我得换医生了。这是个问题。所以斯坦福基本上拥有议价能力，而且他们可以去争取更高的费率。你面对CMS是没有议价能力的。

<details><summary>Original English</summary>

>> Exactly. Imagine tomorrow you, you know, you're signing up for your company health insurance and you find out that the company health insurance doesn't support Stanford. You're going to be like, what the heck, dude? I've been going to Stanford for the last 10 years and now I have to change doctors. That's a problem. So Stanford has basically negotiating power, right? And uh they get to set they get to fight for higher rates. The you don't get negotiating power against CMS.

</details>

>> 这也许解释了

<details><summary>Original English</summary>

>> This is maybe explaining

</details>

>> 一点。也解释了我们刚才聊到的内容。

<details><summary>Original English</summary>

>> a little bit. So like also what we're yeah, where we're talking about.

</details>

>> 嗯，嗯，没错。从某种意义上说，这就是集体议价。医疗系统拥有更强的集体议价能力。

<details><summary>Original English</summary>

>> Yeah, yeah, yeah. Yeah, yeah, exactly. This is collective bargaining in a sense, right? And the health systems have stronger collective bargaining.

</details>

>> 我这里的另一张图表

<details><summary>Original English</summary>

>> The other, I guess graph [laughter] I have here

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah, yeah.

</details>

>> 基本上就是展示医疗支出有多少钱、其中各个部分占比是多少。所以听起来

<details><summary>Original English</summary>

>> is basically just like how much money is being spent on healthcare, like what percentage of that goes where? So it so it sounds like

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Uh-huh.

</details>

>> 就像你刚才说的，Medicaid 大约占总支出的 20%。哦，不对，Medicare 大约占 22%。所以这差不多为保险公司的收费设定了一个基准。然后是商业保险，好吧，就这样。还有自付费用。这张图表里有什么有意思的地方吗，还是没什么特别的？

<details><summary>Original English</summary>

>> yeah, what you were saying, like Medicaid is like 20% of overall spending. Um, or sorry, Medicare is like 22%. So that sets kind of like the base for what the insurance companies will charge. And then private insurance, okay, it's whatever. And then out of pocket expenses. Okay. Is there anything interesting in this graph or not really?

</details>

>> 当我们说商业保险和 Medicare 时，这两者其实非常容易混淆。Medicare 的很大一部分业务叫做 Medicare Advantage，而且它增长得很快。Medicare Advantage 基本上是这样：当你年满 65 岁时，你可以选择直接从 Medicare 获得保险，或者 Medicare 会把这笔钱交给一家商业保险公司，说：“好吧，由你来管理这项医疗服务，盈亏自负。我会针对这位患者给你这么多钱。”于是你和那家保险公司之间就签了一份私人合同，但它属于 Medicare Advantage 计划。

<details><summary>Original English</summary>

>> Yeah, you know, when we say private and Medicare, those two things can be actually pretty fungible. A lot of what Medicare does is something called Medicare Advantage. That's grown a lot. Medicare Advantage is basically, you know, when you turn 65, you can either choose to get insurance directly from Medicare or Medicare will actually give that money to a private insurance company and say, okay, you get to administer this care. You deal with all the profit loss of it. And it's like I'm going to give you this much money for this patient, right? And you will have a private contract with that insurance company, but it's a Medicare Advantage plan.

</details>

所以我不知道 Claude 在这里是怎么划分的，但你所谓的部分商业保险，实际上是由政府出资的，那就是 Medicare Advantage 计划。甚至在底层来看，当你看到 Medicaid 时，Medicaid 其实也可以由当地的私人公司来管理。所以 Medicaid 最大的分销商之一叫做 Molina，那是一家私人公司。所以我也不确定它具体是怎么划分这些东西的，但重点在于，资金来源和具体经办方之间其实是一个相当灵活的混合体。这些角色既可以是私人的，也可以是公共的。

<details><summary>Original English</summary>

So some of I I don't know what Claude has, how Claude has divided it up here, but some of what you call private insurance is actually funded by the government. That's a Medicare Advantage plan. Um, and even under the hood, when you see Medicaid, Medicaid can actually be administered by local private companies. So one of the biggest distributors of Medicaid is something called Molina. That's a private company. So again, these things are these I'm not exactly sure how it's dividing all those things up, but the point being it's actually a fairly fluid mix between where the money comes from and who administers it. Those things can be private, those things can be public. Um, yeah.

</details>

### 加拿大与美国医保体系的差异

>> 谈论其他国家的医疗体系可能是个很庞大的话题，但我很好奇，

<details><summary>Original English</summary>

>> Talking about the health system in like other countries is probably like a huge topic, but I'm curious like how does the,

</details>

>> 比如加拿大的医疗市场，在运作方式上和美国有什么不同？

<details><summary>Original English</summary>

>> let's call it like the Canadian healthcare market differ from the US in like the way that they operate?

</details>

>> 首先，我得说我不是加拿大医疗市场方面的专家。我只给你讲个大概。

<details><summary>Original English</summary>

>> One, I'll say I'm not an expert on the Canadian healthcare market. I'll give you the high levels.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 总体来说，它是单一支付方体系。这意味着很大一部分是由政府定价，每个人都由政府提供保险。你不需要向政府订阅什么计划之类的，资金通常直接来自你的税收。当然也会有一些提供额外服务的私人计划，比如你想打肉毒杆菌之类的，你可能会找到一家愿意补贴这个项目的商业保险公司。你也依然可以选择完全自费。但总体而言，大多数其他国家，比如加拿大、欧洲等，实行的都是单一支付方体系，支付方是政府，没有美国这么一套庞大的商业保险系统。

<details><summary>Original English</summary>

>> Um the high level is it's a single payer system. That means all of this largely, a big part is going to be the government setting rates and everyone gets insurance with the government. You don't have to have a subscription with the government, etc., etc. It comes out of your taxes usually. There are going to be like these private plans that do bonus services, like let's say, I don't know, you want to get Botox or something like that. You might find a private insurance company that's willing to subsidize that. And you, you still have out of pocket options potentially where you pay the whole thing; but largely, most other countries in, like, let's call it Canada, Europe, etc., they operate on single payer systems where the payer is the government and everyone, you know, there's not this whole private insurance system.

</details>

它们通常也很少有中间承包商，或者说代为管理保险计划的机构。它们做的是从头到尾的垂直整合，从提供资金、提供医院服务（它们本身就是医院的出资方），到会员流程，全都是它们在做。这就是区别所在。

<details><summary>Original English</summary>

They also will generally have less like contractors in the middle or let's call it people who administer the insurance plans for them. So they're they're doing the entire verticalized job of everything from providing the money, providing the hospital service, like they will be the funder of the hospital to the member processes, all that. Um so yeah, that that's the difference.

</details>

新加坡可能是世界上运作最好的单一支付方医疗体系之一，模式类似。我觉得其他倾向于保留一定比例商业保险的国家，比如美国，加拿大也有一小部分。印度也开始有自己的私人保险公司小生态了。这就是个大概的介绍。

<details><summary>Original English</summary>

Singapore is probably one of the best run uh single payer health systems in in the world. Similar model. I think the the other countries that tend to do some amount of private insurance like the US, um Canada has some small percent. There's uh India will have is starting to have its own, you know, cottage industry of private insurance companies. That's [gasps] kind of the high level overview.

</details>

>> 你会觉得单一支付方体系比多支付方体系更好还是更差？

<details><summary>Original English</summary>

>> Would you say that a single payer system is better or worse than [laughter] multipayer?

</details>

>> 这肯定更复杂。两者都有权衡取舍。我不打算对哪种更好、哪种更差下主观判断。

<details><summary>Original English</summary>

>> Um it's definitely more complicated. Now, they're they're trade-offs, right? The the single I I'm not going to make a editorial call on what's better and what's what's worse.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 我可以说说商业保险体系，以及为什么人们喜欢它：它的灵活性很高，你可以说，我愿意多花点钱获得更好的服务。医生也喜欢，因为他们赚得多得多，议价能力也更强。很多医生搬到美国的原因就是，提供基本相同的服务，他们在这里赚的钱是本国的两倍甚至三倍。

<details><summary>Original English</summary>

>> I'll say the the single payer system and why or sorry, the private insurance system and why people like it is they have a lot of flexibility, which is you can say, I'm going to pay more and get better service. And uh the doctors also like cuz they're getting paid a lot more and they have more bargaining power. Like the reason a lot of doctors move to the US is they're earning double, triple, whatever they could be earning in their home home uh country for basically the same services, right?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 但问题在于，我们为这些服务付出了高昂的代价，远远超过欧洲等地同等医疗结果的费用。我们的成本飙升，但医疗结果并没有随之提升。

<details><summary>Original English</summary>

>> Now, the reason it's a problem is we are paying a lot for these services, way, way more than, you know, an equivalent outcome would be in Europe or something like that, right? Our costs have skyrocketed. Our outcomes have not.

</details>

>> 这就是为什么现在只有医疗旅游成了一件事。

<details><summary>Original English</summary>

>> And that's why only medical tourism is a thing now.

</details>

>> 医疗旅游是个大产业。所以这基本上给中央政府带来了巨大压力，得想办法弄清楚到底该怎么为这一切融资。

<details><summary>Original English</summary>

>> Medical tourism is a big thing. Um and so you deal with you you're basically putting a lot of pressure on the central government to figure out how the hell to finance this whole thing.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 这种情况迟早会崩盘。但这不是说其他政府就没有问题。英国的 NHS 正面临巨大的资金困境。但他们必须做决定，比如：“嘿，我们不提供某类医疗服务。”很多他们认为是选择性的项目，在我们的保险计划里是覆盖的。所以在公共支付方体系中，很大程度上是一刀切的。你会听到人们抱怨某些情况下排队时间更长、医生经费更少等等。但身处那个体系里要简单得多。

<details><summary>Original English</summary>

>> And that's eventually going to break. But it's not to say that other governments don't have the problem. The NHS in the UK is having huge funding problems. But [gasps] they have to make calls like, hey, we are not going to provide care for certain types of services. A lot of the things that that they consider elective, we consider covered by our insurance plans. And so you you deal with a lot of those cases where it's a one size largely a one size fits all in the in the public payer system. You will deal with people saying there's more lines in certain cases, there's less funding for the doctors, etc. But it's much simpler to to be in that system.

</details>

在商业保险体系中，灵活性高得多，但在运作方式上也混乱得多，而且在到底怎么为这一切买单的问题上，给政府带来了巨大的定价压力。因为就像你的图表所显示的那样，很大一部分钱最终还是来自政府。所以这些就是需要考虑的权衡取舍。

<details><summary>Original English</summary>

In the private system, a lot more flexibility, but a lot more chaos in terms of how it's operating and a lot of pricing pressure on the government for how the hell you actually pay for all of this. Um because like like your your graph is showing, a lot of the money is in ending up coming from the government anyways. So um those are kind of the the trade-offs to think about.

</details>

我想说这里发生了一些趋势。以前，你我作为医疗服务的消费者，并没有那么直接地感受到医疗成本，因为当时没有这些免赔额计划。所以一个近期的趋势（“近期”指过去五到十年）是所谓的“高免赔额计划”，你需要和保险公司共同分担多得多的费用。这就是为什么你会看到大家在抱怨医疗账单之类的事情。现在我们所有人都切身感受到了。也正因如此，医疗成了政治经济中的一个大话题，大家都在谈论“全民医保”（Medicare for All）之类的想法。

<details><summary>Original English</summary>

I'll I'll say that there there's a few trends that have happened. Earlier, you and I as as uh consumers of healthcare weren't exposed to the cost of healthcare as much because we didn't have these deductible plans. So a a recent trend is something called a high deductible plan, recent being like 5, 10 years, um in that you have you have to cost share a lot more with the insurance companies. And that's why you see people complaining about my healthcare bills and things like that. Now, we are all feeling that. And so that's why healthcare is a big topic in in the political economy where people are saying medicare for all and things like that.

</details>

第二点是，至少可以说这是一个非常非常独特的制度：你获得医疗保险的唯一途径，要么是有雇主提供的计划，要么是有 Medicaid（也就是碰巧由当地政府照顾你）。在大多数其他国家，包括一些发展中国家，你辞职了也知道自己还有医保。但在美国，你辞职或者被解雇，突然之间可能就没有医保了。这是一个非常激进的权衡，但我认为在未来五到十年里，你会看到这种情况发生变化。

<details><summary>Original English</summary>

Second [gasps] thing is it is a very, very um unique system to say the least that the only way you you can receive healthcare is if you have an employment plan or you have medicaid, right? Uh like your local government happens to take care of you. In most other countries, like these developing countries, you can quit your job and you'll know you have healthcare. In the US, you can quit your job and be like, or if you get fired, you suddenly may not have healthcare, right? That is a pretty aggressive tradeoff, but that's that's something that um I think you will see change over the next 5 to 10 years.

</details>

### 高免赔额计划与行政成本增长

>> 为什么高免赔额计划在五到十年前流行起来了？

<details><summary>Original English</summary>

>> Why did high deductible plans become a thing 5 or 10 years ago?

</details>

>> 医疗的整体成本大幅上升了，从行政成本、我们如何为这一切筹资，到医疗设施的成本以及我们期望得到的护理类型，无一例外。比如我们期望身边就有世界级的癌症研究中心，那是非常昂贵的。所以医疗成本在行政和非行政方面都涨了不少。

<details><summary>Original English</summary>

>> The overall cost of healthcare has gone up pretty dramatically in terms of everything from the administrative cost, how how are we funding all of that to the cost of these facilities, the types of care we expect. Like we are expecting for instance, like world-class cancer research centers near us. That that's really expensive, right? Um so cost of healthcare has gone up quite a bit both in the administrative and the the non-administrative.

</details>

第二，这些保险公司拥有大得多的议价能力。本质上变成了一种寡头垄断，少数几个大玩家控制了市场，所以它们现在拥有了强得多的定价权。因此它们可以采取更激进的做法，比如强迫你共同分担费用。

<details><summary>Original English</summary>

Two, these insurance companies have way more bargaining power. Essentially turned into a oligopoly of sorts where there's a few big players who control the market and so they have a lot more pricing power now. So they can do more aggressive things like force you to cost share.

</details>

第三，保险公司认为它们需要把定价压力转嫁回消费者，这样消费者就不会只挑最贵的选项。这也是我们刚才讨论的，它们如何激励人们去做门诊手术之类的事情。部分原因就在于你的费用分担。当你自己要分担费用时，你会看着账单想：“糟了，我有 3,000 美元的免赔额。”

<details><summary>Original English</summary>

Third, the way the insurance companies see it is they need to put pricing pressure back on the consumer so that the consumer doesn't just pick the most expensive option. And so that's part of that discussion we were having earlier about how are they incentivizing going to outpatient surgeries and things. It's part of it's because of your cost share. Your cost share will make it so that you're looking at like, oh crap, uh you know, I'm going to I have a $3,000 deductible.

</details>

“我不想把这 3,000 美元全用光，还是去便宜得多的门诊吧。”

<details><summary>Original English</summary>

I don't want to use up all $3,000. Let me go to the outpatient thing where it's where it's much cheaper.

</details>

>> 我本来应该做一张图，展示成本都流向了哪里。你会说其中大部分都流向了医疗服务提供方，也就是实际的医生吗？

<details><summary>Original English</summary>

>> I should have made a graph of like where the where the costs are going, but would you say a majority of that is to the providers, like the like the actual doctors?

</details>

>> 我觉得更有意思的是聊聊成本增长发生在哪里。增长主要发生在行政部门。那块增长得相当惊人。如果你看看 CMS 给医生的费率等等，他们赚得——无意冒犯正在听这期节目的任何医生——医生一直稳居人口收入前 1%。他们赚得相当不错。他们可能会认为自己应该赚更多，这完全合理。

<details><summary>Original English</summary>

>> Um I think it's more interesting to talk about where the growth in cost has happened. The growth is largely in in the administrative brand. That's that's grown pretty remarkably. If you at like CMS rates for doctors, etc., they are earning like no offense to any doctors who are listening to this, doctors are consistently in the top 1% of population. They They earn a good amount. They might argue that, you know, they should earn more, and that's totally reasonable.

</details>

>> 我好像确实在 X 上见过这个数据。

<details><summary>Original English</summary>

>> I feel like I've seen this on X, actually.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah, yeah, yeah.

</details>

>> 我看到有人说因为计算行政人员的方式，这个数据有一点偏差，但我觉得整体趋势是说得通的。

<details><summary>Original English</summary>

>> This is a little off, I saw, because of the way that they calculate uh administrators, but I think the trend overall makes sense.

</details>

>> 经通胀调整后，医生的收入并没有多出多少，但关键在于，他们依然处于我们社会的前 1%。然而，行政人员以及围绕医疗的整个官僚机构，增长速度要快得多得多。

<details><summary>Original English</summary>

>> Yeah, like inflation adjusted, doctors haven't earned a ton more, but at the point being, they're still like top 1% of our society. [gasps] But administrators and the entire bureaucracy around healthcare has grown much, much faster.

</details>

>> 你能再解释一遍吗？所以

<details><summary>Original English</summary>

>> Could [gasps] you explain that again? So

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 大部分都是行政成本。

<details><summary>Original English</summary>

>> most of it is administrative costs.

</details>

>> 成本的增长主要是由医生周围的所有东西驱动的，也就是行政成本、建筑成本之类的。医生本人经通胀调整后的收入并没有增加多少。话虽如此，医生依然是我们社会中收入最高的群体之一。

<details><summary>Original English</summary>

>> The The growth in cost has been largely driven by all the things around the doctor, which is the administration cost, the building costs, all that kind of stuff. The doctors themselves, inflation adjusted, aren't earning a ton more. That being said, again, doctors are still among the highest earners in our society.

</details>

### 如何降低医疗成本

>> 我想你们应该是在努力降低美国的医疗成本。那么

<details><summary>Original English</summary>

>> Yeah. So I guess like you guys are trying to lower the cost of healthcare in the US, I would assume. So yeah, what's the

</details>

>> 猜得不错。

<details><summary>Original English</summary>

>> A good assumption. [laughter]

</details>

>> 解决方案是什么呢？

<details><summary>Original English</summary>

>> What is the uh Yeah, what's the solution then?

</details>

>> 有几件不同的事情。

<details><summary>Original English</summary>

>> There's a couple different things.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 最显而易见的一点，就是你刚才提到的：如何把行政成本压低到几乎为零？这是第一点。实现的方式是解决围绕“收款有多难”、“需要雇多少人只为了处理患者管理”、“要给 EHR 付多少钱”等一大堆破事。我们可以攻克所有这些问题，让创办一家医疗企业变得像创办一家科技初创公司一样简单。当你决定创办一家科技公司时，你有 Stripe、有 Rippling，有各种厉害的工具，你只要买几个 SaaS 订阅就搞定了，不需要雇佣一个庞大的团队。

<details><summary>Original English</summary>

>> Um the most obvious thing is is kind of what you're you're talking about, which is how do you just drive down administrative costs to next to nothing? That's one. And and the way you do that is a lot of this junk around, you know, how hard it is to get paid, how much you have to staff up to just deal with like patient management, how much you have to pay your EHR. We can attack all those problems and make it as simple to start a healthcare business as it is to, you know, potentially start a technology startup. Like when you decide to start, let's say a tech business, you have Stripe, you have Rippling, you have all these crazy tools where you're just like, great, I have a few SaaS subscriptions and I'm done. I'm not hiring a giant team.

</details>

但在医疗行业，你得去雇佣一个庞大的团队，你得处理资质认证，你得应对所有这些噩梦。所以这是第一点：让行政成本变得极低、简单且可预测。

<details><summary>Original English</summary>

In healthcare, you have to go and hire this giant team. You have to deal with credentialing. You have to deal with all this nightmare. So that's number one. Just make the cost of administration wildly low and simple and predictable, right?

</details>

第二点是迫使这个体系引入竞争。目前，由于自己开诊所太难了，竞争基本上非常有限。所以基本上都是地方垄断，也就是医院——第一，它们有自己的定价结构；第二，它们仍然基本上受制于当地的大型保险公司。所以第二点是要做到有更多独立的企业能够参与竞争，而且它们能够展开竞争的一个领域就是价格和透明度。

<details><summary>Original English</summary>

The second thing is forcing competition on the system. Right now, like given that it's so hard to start your own practice, there's basically very limited competition. And so you basically have local monopolies, which is what hospitals are, uh who are able to have one, uh their own pricing structure, and two, they're basically at the mercy still of the big insurance companies in their area. So the second thing is get to the point where you have more independent business who can compete, and one of the areas they can compete on is price and transparency.

</details>

>> 一家小诊所怎么在价格上竞争呢？这听起来有点反直觉。

<details><summary>Original English</summary>

>> How would a small practice compete on price? Seems like counterintuitive that

</details>

>> 这确实反直觉，但也不是完全如此。如果你想想初创公司是怎么运作的，初创公司总是在价格上竞争。它们是怎么做到的？它们就是效率高得多，因为它们人更少、官僚主义更少、麻烦更少。

<details><summary>Original English</summary>

>> Yeah, it it is counterintuitive, but it's also not. If you think about how startups operate, startups all the time compete on price. How do they do that? They're just way more efficient because they have fewer people, less bureaucracy, less headache.

</details>

同样的规模经济——或者我应该说“反规模经济”——也会出现在经营小诊所中。在医院里把事情办成，你需要 50 个人来做一件简单的事。而实际上，有时候一个人就能把那些事全干了。所以如果你是一家规模更小的企业，你可以拥有简单得多、直接得多的价格。

<details><summary>Original English</summary>

The same, you know, economies of scale will show up or or sorry, reverse economies of scale is what I should say, show up in in running a small practice. Like to get things done in a hospital, you need like 50 people to do one simple thing. And really that one person can do all of that sometimes. And so you can have much simpler prices, much more straightforward prices if you're a smaller business.

</details>

第二点是关于人情味和服务质量。医院归根结底是一个极其庞大的组织。人们喜欢和初创公司及小企业打交道是有原因的：他们能得到个性化的关怀，觉得有人在乎他们、关心他们。这些都是小企业和小诊所能独特竞争、并将继续独特竞争的方式。

<details><summary>Original English</summary>

Second thing is uh around around the human touch and the quality of service. A hospital at the end of the day is a giant, giant organization. There's a reason again, people like working with startups and small businesses. They get a personal touch. They feel like someone cares about them and checks in on them. Those are ways small businesses and smaller practices can uniquely compete and will continue to uniquely compete.

</details>

>> 但人们可能会担心有更多人涌入，毕竟这是医疗行业，它真的会影响你的健康，不像我做个什么应用。所以有些人可能会说，我们需要很多监管，我们要确保不会有坏人进入这个系统。对此你怎么看？

<details><summary>Original English</summary>

>> So like one thing that people might be afraid of with just like more people jumping in is it's health care. It's like, you know, it actually impacts your health. It's not like me making like some app. And so some people might say, oh, well, we want a lot of regulation. You know, we want to make sure that, you know, there's not these like bad actors coming into the system. So yeah, like what do you say to that?

</details>

>> 这两件事并不矛盾。我们过去曾有一个医疗经济体，里面有很多独立医生，他们非常关心健康和监管，也做得很好。如果允许我直说的话，私募股权那帮人反而比医生更不愿意把事情做对。不过

<details><summary>Original English</summary>

>> Uh-huh. Those two things are not contrary to each other. Like we used to have a a health care economy where there were a lot of independent doctors who cared a lot about health and regulation and they were doing a fine job. I would say if anything, if I'm allowed to say it, the private equity guys are [gasps] more against like doing things the right way than than the doctors are. But

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 话又说回来，这两者就像——你可以让“做正确的事”变得更容易。实现的方式就是技术。你经营一家小企业，并不意味着你就在搞什么会计欺诈。你有好的会计软件，能确保你的账目清清白白。重点是技术让做正确的事变得更容易了。医疗行业也会是如此。借助合适的技术，你可以经营一家非常合规、按章办事的医疗诊所。

<details><summary>Original English</summary>

>> again, those two are it's almost a like you can make it easy to do the right thing. And the way you do that is technology, right? Just because um you are running a small business, you're not running like an accounting fraud shop or something. You have good accounting software that makes sure you're you're keeping your books clean, right? Um the point being technology has made doing the right thing easier. It's going to be the same in healthcare. Like you can run a very compliant by the book healthcare practice with the right technology.

</details>

>> 你会从其他国家的医疗体系中借鉴哪些东西应用到美国？

<details><summary>Original English</summary>

>> What things would you take from other countries' healthcare systems and apply to the US?

</details>

>> 如果我是总统，我确实赞同其他国家的做法，那就是就业不应该必然与你获得医疗保险的能力挂钩。想象一下这个场景：无论什么原因你被解雇了——而且这种事正发生在很多人身上。假设接下来三个月你出了车祸，难道你突然就得因为这个不幸的巧合而自掏腰包支付所有费用吗？这听起来简直是疯了。而且医疗债务是人们面临的最大问题之一，大约 50% 的个人破产是由于医疗费用导致的。我会确保我们找到某种方式来确保

<details><summary>Original English</summary>

>> If I were I were um president, I do agree with how other countries operate in that employment shouldn't necessarily be tied to your ability to get healthcare. Uh like imagine the scenario where for whatever reason you got fired, and that's happening to a lot of people, right? Now, let's say you get into a car accident the next three months, right? Should you suddenly now have to pay everything out of pocket because of that unfortunate set of circumstances? That just seems like a crazy way to operate. And healthcare debt is one of the biggest problems people face. About 50% percent of personal bankruptcies happen due to healthcare costs. I would make sure that we find some way of making sure

</details>

>> 这个数据其实太疯狂了。

<details><summary>Original English</summary>

>> That's a crazy stat, actually.

</details>

>> 就算是在选举中，医疗成本也是人们非常非常不满的主要问题之一。你看看医疗账单，简直离谱。你可能只是去做个看似常规的 X 光检查之类的，出来却拿到一张 50,000 美元的账单。如果你没有保险，那时候你基本上就完蛋了，除非你碰巧很有钱。所以这对人们来说真的很难承受。

<details><summary>Original English</summary>

>> Yeah, you know, if you even in the economy like or or sorry, even in the in the elections, healthcare costs are one of the main things people are really, really upset about. And you look at the bills you can get from healthcare, they are just insane. You can go in for what looks like a routine like a x-ray or something and walk out with like a $50,000 bill. And if you don't have insurance, you are basically screwed at that point, right? Unless you happen to have money or whatever. So, that's a really difficult thing for people to work with.

</details>

社会上有很多讨论在讲如何更好地照顾儿童等等。但我们基本上创造了一个每个人都必须有工作、否则就可能离因病破产只有一步之遥的体系。所以我认为我们有必要从根本上向其他国家学习，我们应该有某种方式来保护大家免受离谱的医疗费用冲击。

<details><summary>Original English</summary>

There's a lot of talk about what is the role like how do we take more care of children, etc. in our society. We basically create a system where everyone has to have a job or else they can basically be one step away from bankruptcy because of healthcare, right? So, uh we need to I think we need to fundamentally learn from these other countries that we should have some way of protecting you from the crazy healthcare costs that happen.

</details>

第二点是政府应该继续激励人们在最经济、最合理的地方接受医疗服务。所以我认为美国正在做的把医疗推向门诊的举动是正确的，我会延续这个趋势。

<details><summary>Original English</summary>

Number two is the government should continue to incentivize care in the in the most economic and intelligent location. So I think the US is doing the right thing in pushing care back into outpatient. I would continue that that trend.

</details>

第三点，我真的很想从其他公司——或者说其他国家——学习的是价格透明度。我认为人们有权在去做某项检查或治疗之前，就知道自己大概需要付多少钱。这是我们在经济的其他各个领域都理所当然期望的东西，现在这里也正在跟上。虽然已经有了价格透明度法规，但尚未得到有效执行。

<details><summary>Original English</summary>

Third thing I I would really learn from other companies are on price transparency. I think people deserve to know how much they they should expect to pay going into into an event. And that's something we expect in all parts of the economy. That's now catching up here. There's price transparency laws, but they're not effectively enforced yet.

</details>

我认为我们绝对应该知道这些价格。这样才能真正实现价格竞争。如果你是一个资本主义者，相信市场经济，你就必须有价格透明度。否则，你谈论的根本算不上一个严肃的竞争性市场。

<details><summary>Original English</summary>

And that's definitely something I think we should know. That way you can actually have price competition. And if you are a capitalist, you believe in a market economy, you have to have price transparency. Otherwise, you're not really talking about a serious [gasps] uh competitive market.

</details>

### 产品矩阵与前端接诊流程

>> 我现在想聊聊这里。

<details><summary>Original English</summary>

>> I want to go to come here now.

</details>

>> 好。

<details><summary>Original English</summary>

>> Okay.

</details>

>> 我想聊聊你们拥有的不同产品。给我解释一下这张图。

<details><summary>Original English</summary>

>> I want to talk about the different products you guys have. Explain this to me. [laughter]

</details>

>> 好，屏幕上的词有点乱成一锅粥了，我试着用更简单的方式拆解一下。我们想要构建的是一个用于运营医疗诊所和提供医疗服务的完整平台。从底层开始就是 AI 原生、自动化优先的一站式平台。

<details><summary>Original English</summary>

>> Okay, I will uh there's a bit of word soup happening on the screen. So I'll I'll just try and break it down a little more simply. What we are trying to build is the entire platform for running and a healthcare practice and delivering care. Everything you need in one platform that's AI native and automation first from the ground up.

</details>

为什么我们要这么做？第一，医生不是工程师，这些诊所老板也不是工程师。他们不想从 20 家公司买 20 种东西，然后自己想办法把它们粘合在一起，内部简直是一场噩梦。

<details><summary>Original English</summary>

Why do we need to do that? Number one, doctors aren't engineers, and these owners are not engineers. They don't want to buy 20 things from 20 people and figure out how to glue them, and it's a total nightmare on the inside.

</details>

第二，你不能只关注整个周期中的某一个环节。所有这些东西都是高度集成的，整个医疗旅程都需要被统一管理并且彼此互通。

<details><summary>Original English</summary>

Number two, you can't really just focus on one part of the of the cycle. All these things are very, very integrated. The entire healthcare journey needs to be managed uh and have access to each other.

</details>

所以我们提供的东西，差不多就像你的图表想展示的那样。从一开始患者出现时，你怎么接诊他们？比如他们通过 AI 呼叫中心、短信服务打电话进来，或者通过一个查看传入传真并判断应该接受谁的转诊、拒绝谁的服务——我们基本上把这个叫做接诊。

<details><summary>Original English</summary>

So what we provide is, yeah, kind of kind of like what your graph is trying Everything from first when a patient shows up, how do you how do you intake them? So how do you take that call if they're calling in via an AI call center or a text messaging service or a service that looks at inbound faxes and figures out who should be accepted for referral and who shouldn't? Um we call that we call that basically intake.

</details>

>> 所以在这张图里，那就是前端。

<details><summary>Original English</summary>

>> So in this graph, that would be like front end.

</details>

>> 没错，就是前端。其中的一部分是核验承保范围，这就是为什么它与营收周期问题紧密相连。我可以解释一下核验承保范围是什么意思。

<details><summary>Original English</summary>

>> Yeah, front end, exactly. Uh and part of that is checking coverage. So that's why it's it's heavily connected to the revenue cycle problem. I can explain what checking coverage means. So

</details>

>> 嗯，我想一步一步地彻底过一遍。

<details><summary>Original English</summary>

>> Yeah, I mean, I I want to go like step by step like all the way.

</details>

>> 当然可以。那我们从预约排班开始。预约排班是一个出奇复杂的问题。每位医生都想掌控自己的日程表，比如“我不想看患者 X 和患者 Y”、“我想把我最复杂的患者都排在周一”、“我在这个时间段吃午饭”，或者 Medicare 有一些规定，比如某种服务你不能同时看两位患者。所以存在一大堆日历约束条件，你必须想办法把患者排进去。

<details><summary>Original English</summary>

>> Sure. Sure. So So okay, let's start with scheduling. Scheduling is a weirdly complicated problem. Every doctor wants to have control over their schedule, which is I don't want to see patient X and patient Y. I want like all my most complicated patients on Monday or I take lunch breaks at these times or Medicare has these rules where um you can't see two patients at the same time for this type of service. So there's all this think about it like there's a lot of calendaring constraints and you have to find a way to book patients in.

</details>

>> 现在人们用的都是行政人员之类的。

<details><summary>Original English</summary>

>> And right now people use like admins or something.

</details>

>> 疯狂的电子表格、行政人员等等。这是第一个问题。第二个问题是电话。大多数人还是打电话来预约。所以你必须有足够的人手接听这些电话，可能还要覆盖非工作时间。其中一部分业务被外包到了菲律宾，但现在正通过 AI 服务回流到国内。

<details><summary>Original English</summary>

>> Crazy spreadsheets, admins, etc. That's problem one. Problem two is calls. Most people still call to get their appointments booked. So, you know, you have to have enough people handling those calls. You have to have off hours potentially. Some of that is outsourced to the Philippines, but now it's coming back onshore through AI services.

</details>

>> 嗯，也正因为如此，你们在语音 agent 上花了很多时间。

<details><summary>Original English</summary>

>> Yeah. And you guys are spending a lot of time on voice agents because of that.

</details>

>> 没错。对于排班和处理患者沟通这个问题，它其实就是诊所的潜在客户获取。

<details><summary>Original English</summary>

>> Yeah, exactly. For for this problem of scheduling and handling patient communication, it's it's really lead generation for practices.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 而且任何你没接到的电话，都可能意味着你错失了一个潜在客户。

<details><summary>Original English</summary>

>> And any call you don't accept as a lead, you're potentially missing out on.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mhm.

</details>

>> 获取患者的第三种方式是通过转诊。假设你膝盖疼，去看了你的 PCP。你的 PCP 可能会说：“我需要给你找个骨科医生。”于是他们会给一堆骨科医生发传真，说：“嘿，这里有个患者，谁愿意接？”所以你必须接收那份传真文件，阅读并判断：“这个患者适合我吗？他的保险我收不收？”然后你必须联系他们、帮他们预约。所有这一套流程，你可以再次把它理解为潜在客户转化。这就是前端的样子。

<details><summary>Original English</summary>

>> Um the third way you get patients is through referrals. So let's say again, you have knee pain, you went and saw your PCP. Your PCP might say, I need to find you an orthopedic physician, right? And so they'll fax out and they'll fax out to a bunch of orthopedic physicians and say, hey, patient's up for grabs, who wants to who wants to help? And so you have to intake that fax document, read, okay, is this a good fit for me or not? You know, is their insurance working for me? Like do I accept their insurance or not? And then you have to reach out to them, get them booked. All all that process. Think about it again like lead conversion. So that's what the front end looks like.

</details>

>> 这也是为什么这些大型医疗系统会成形的结构性原因，或者原因之一。本质上是转诊，但现在成了它们自己的内部业务。

<details><summary>Original English</summary>

>> And that is the structural reason why uh these like big health care or one of the reasons why these like big health care systems are becoming a thing. Basically referrals, but it's like their own business now.

</details>

>> 没错，封闭系统。它是一个封闭系统。

<details><summary>Original English</summary>

>> Yeah. Closed system. It's a closed system.

</details>

>> 嗯，明白。

<details><summary>Original English</summary>

>> Yeah, okay. [gasps]

</details>

>> 第二点是，它们人手多得多，所以接收和处理这些转诊的速度也更快。

<details><summary>Original English</summary>

>> The second thing is also they have so many people that they intake these referrals faster.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 想象一下，谁最先响应转诊，谁就能拿到这个患者。而它们有更多的人手去跟进，或者有技术去跟进患者。

<details><summary>Original English</summary>

>> So imagine, you know, whoever gets to the referral fastest gets the patient. And they have way more people to go after, you know, go and get the patient or they have technology to go after them. So

</details>

>> 这说得通。

<details><summary>Original English</summary>

>> That makes sense.

</details>

>> 这就是前端。

<details><summary>Original English</summary>

>> Um yeah, that's the front end.

</details>

### 承保核验与事先授权

>> 那我们进入第二步吧。

<details><summary>Original English</summary>

>> So let's go step step two. I want to go like step

</details>

>> 好，请说。

<details><summary>Original English</summary>

>> Yeah, yeah, go ahead. Go ahead.

</details>

>> 核验承保范围。

<details><summary>Original English</summary>

>> Checking coverage.

</details>

>> 核验承保范围涉及几件事。并不是每项服务都会被保险覆盖，除非保险公司认为你“需要”这项服务。这个流程叫做事先授权。

<details><summary>Original English</summary>

>> Checking coverage. So there's a few things here. Not every service is going to be covered by insurance unless they think, you know, you quote unquote need that service. That's a process called prior authorization.

</details>

有些保险公司会说：“我不需要事先授权，可以看患者。”另一些则会说：“我需要事先授权。”所以承保核验包括：这位患者有没有事先授权，或者他是不是不需要事先授权、我可以直接看他？

<details><summary>Original English</summary>

Some insurance companies will say, I don't need a prior auth. I can see the patient, blah, blah, blah. Others will say, I need a prior auth. So coverage is everything from does this patient have a prior auth or do they not need a prior auth and I can just see them?

</details>

第二，他拥有的保险是我接受的还是不接受的？并不是每个人都必须接受 Medicaid。所以有很多服务提供方会说：“我不接 Medicaid 患者，因为给我的钱太少了。”所以你必须查看他们的保险，确定这是不是我为自己所提供的服务所接受的保险，以及我现在想不想要这类患者。这是大多数其他国家没有的事情。

<details><summary>Original English</summary>

Number two is [gasps] do they have an insurance I accept or don't accept? Not everyone needs to accept Medicaid. So there's a lot of providers who say, I don't touch Medicaid patients because they pay me too little. So you have to look at their insurance. You have to determine is it a insurance that I accept for a service that I provide and do I want this type of patient right now? And that that's something most other countries don't have, you know?

</details>

>> 听起来因为这个就把人拒之门外，感觉挺糟糕的。

<details><summary>Original English</summary>

>> Yeah. That also sounds bad [laughter] to turn somebody away because

</details>

>> 确实很糟糕。现实就是，我们国家最穷的人无法获得最高质量的医疗服务。

<details><summary>Original English</summary>

>> It is bad. It is bad. Think Yeah, basically the the the reality is the poorest people in our country don't have access to highest quality service.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 这就是 Medicaid。但医生和提供方这边会说：“你们得给更多拨款，不能指望我亏本看这些患者。”我们有很多法律规定，如果你是接受政府资助的医院，你就必须接收这类患者。但门诊基本上有时候可以自己做决定。

<details><summary>Original English</summary>

>> That's what Medicaid is, right? But you know, the doctor side and the provider side will be like, you guys got to fund it more. You know, you can't expect me to run at a loss for these patients. There's a variety of laws we have that if you are a hospital receiving government funding, you have to accept these kind of patients. But basically your your outpatients can sometimes make their own decisions on this, right?

</details>

>> 这说得通。

<details><summary>Original English</summary>

>> That makes sense.

</details>

>> 另外很多时候在核验承保范围时，患者会说我有这个保险。但那份保险可能已经过期了，档案里可能是错的，他们的会员 ID 可能错了一两位数字之类的。如果你不在最开始就把这些弄对，你基本上就是在免费提供服务。说实话，没人愿意这么干，除非他们在某种程度上自己贴钱承担这一切。

<details><summary>Original English</summary>

>> And then also a lot of times on coverage, patients will say, I have this insurance. That insurance might be out of date. They might have the wrong insurance on file. Their member ID might be off by two digits or something like that, right? Now, if you don't get that right up front, you basically you're going to provide a service for free. And no one no one honestly wants to do that unless they're they're somehow bankrolling the whole thing.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 所以他们必须检查：这是有效的保险吗？过期了吗？这是我愿意参与的保险吗？他们覆盖我的服务吗？而且就算写着是 UnitedHealthcare，UnitedHealthcare 旗下也有大约 5,000 种不同的子保单。你必须检查那个特定的子保单是否接受你的这类医疗服务。

<details><summary>Original English</summary>

>> So they have to check, is this a valid insurance? Is it expired or not? Is it an insurance I like and I I want to participate in? And are they providing coverage for my services? And so even if it says like United Health, there are like 5,000 different sub policies within United Health. And you have to check, does that given sub policy accept my type of care?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mm.

</details>

>> 所以这就是

<details><summary>Original English</summary>

>> So that that's

</details>

>> 医生做了手术，结果保险公司最后就是不付钱，这种情况有多常见？你知道吗？

<details><summary>Original English</summary>

>> How often does that happen where a doctor does a procedure and the insurance company just doesn't end up paying for it? Do you happen to know?

</details>

>> 经常发生。这真的取决于不同的诊所。有一个行业指标叫“首次通过率”，也就是首次提交就被接受的理赔比例。在管理良好的地方，这个比例通常在 80% 多。所以通常你至少要面对 15% 到 20% 的理赔直接被拒绝，对方说：“不，我们不付钱。”

<details><summary>Original English</summary>

>> All the time. I mean, the it it really depends practice to practice. You can have there's there's an industry metric called first pass rate. So what percent of claims are accepted on first pass? That's usually somewhere in like the 80s at well-run places. So usually you're dealing with like 15 to 20% at least of your claims just being rejected and being like, no, no, we're not going to pay for it.

</details>

>> 那 20% 里是不是不成比例地包含了更复杂的病例，还是你也不太清楚？

<details><summary>Original English</summary>

>> Is it the case that that 20% is disproportionately like the more complex cases or do you happen to know that or not?

</details>

>> 这同样取决于你经营的诊所类型。我给你举几个不同的例子。如果你经营的是外科手术业务，很多拒赔可能是因为：“嘿，其实这位患者没有足够的理由做这项服务。比如你做了膝盖手术，我不认为他需要做膝盖手术，我觉得他在家做理疗就会好的。”

<details><summary>Original English</summary>

>> It it [gasps] again really depends on the type of practice you're running. I'll give you some different flavors of it. If you're running a surgery business, a lot of your denials might be that, hey, actually this patient uh doesn't have justification for the service. Like you did a knee surgery. I don't believe they should have needed a knee surgery. I think they should have just done like physiotherapy at home and they would have been fine.

</details>

>> 保险公司会这么说？

<details><summary>Original English</summary>

>> The insurance company says that?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 哦，有意思。

<details><summary>Original English</summary>

>> Oh, interesting.

</details>

>> 对，而且你需要提供医学理由，因为保险公司在对抗一个

<details><summary>Original English</summary>

>> Yeah, and you need to provide medical justification because like the insurance company is fighting this world where

</details>

>> 欺诈的世界。

<details><summary>Original English</summary>

>> Fraud.

</details>

>> 对，欺诈。人们在做昂贵的服务并为此收费，却没有制衡力量。你能理解它最初是怎么来的，但现在它就变成了这个大家都痛恨的疯狂流程。

<details><summary>Original English</summary>

>> Fraud, yeah. People are doing expensive services and getting paid for them and there's no uh counterbalancing force, right? You can understand where it came from, but now it's just like this this crazy process that everyone hates, right?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 希望这回答了你的问题。

<details><summary>Original English</summary>

>> Hopefully that answers your question.

</details>

>> 好的，那我们来看第三步。

<details><summary>Original English</summary>

>> Yeah, so let's go to step three.

</details>

### 就诊与病历记录

>> 对，就诊和记录就是，假设你来做个手术或治疗。我得把所有事情都弄清楚：是谁把你转诊过来的？你为什么来？从你谈到自己的问题到现在来这里，中间发生了什么？我需要了解哪些化验结果和数据点？而且我进去的时候必须做足功课。现在一般的医生并不总是这么做。他们进来就说，告诉我你为什么来，发生了什么？然后他们就……

<details><summary>Original English</summary>

>> Yeah, visit a note is, you know, let's say you're coming in for a procedure. I have to figure out everything from who referred you? Why are you here? What has happened in since the time you talked about your problem to why you're here? What are all the labs, data points that I need to know? And I need to come in really informed, right? Your average doctor today doesn't always do that. They come in and they're like, you know, tell me why you're here, what happened? And they're

</details>

>> 因为他们还有一百万个其他病人要看。

<details><summary>Original English</summary>

>> Cuz they have like a million other patients to see.

</details>

>> 他们还有一百万个其他病人。我们在信息时代面临的一个大问题是信息太多了。所以有些人干脆直接认输，宣布“信息破产”，觉得我不可能知道所有情况，就直接开始跟你聊，边聊边弄清楚。但那样会漏掉很多重要细节。

<details><summary>Original English</summary>

>> They have a million other patients. And and a big problem that we're all dealing with in the information age is there's too much information. So some some people have just said like give like called bankruptcy and being like I I can't know everything that's going on. I'm just going to start talking to you and and figure it out. But you miss a lot of important details, right?

</details>

所以第一件事叫做诊前流程，确保我们明白病人为什么来。AI在这方面非常擅长。它能帮忙消化这些庞大的信息，把你的注意力引导到真正重要的事情上。我们做的还包括从通话记录、上次就诊记录以及各种化验和X光片中提取信息，基本上就是为你生成一份简报，说明病人为什么来以及你需要做什么。

<details><summary>Original English</summary>

So first thing is called the pre-visit process of let's make sure that we understand why the patient is here. And AI is really good at this. It it helps digest all this crazy information and bring your attention to things that matter. And what we do is also we pull in stuff from the call, from the um from their last visits, from any labs, x-rays, and we we construct basically a brief for you on why they're here and what you need to do.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Hm.

</details>

>> 然后你就进入正式就诊。作为医生，你的工作——这又回到了保险的问题——写病历有两个目的。一个是留档，让你知道他们为什么来、发生了什么，以后的其他医生等也能有一个可信赖的依据。第二个、也是更重要的原因是你得拿到钱。如果没有病历记录，你就无法证明自己提供的服务是合理的。所以就诊和写病历的很大一部分工作，都是在创建记录来证明你为什么应该得到报酬。

<details><summary>Original English</summary>

>> Then you go into the visit. Your job as a doctor, and this again comes back to insurance, is there's two purposes for a note. One is for the documentation so that you know why they were there, you know what happened, and future providers, etc. have like a a source of truth to go from. The second and more more important thing is you need to get paid. If you don't have documentation, you can't justify your services. And so a a lot of the visit and note is about creating the documentation to justify why you need to get paid.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Hm.

</details>

>> 而且围绕这个还有很多合规规定等等。这就是就诊的基本情况。如今很多就诊都是通过环境AI（ambient AI）来完成的，就是你说话，其中一个应用里有录音功能。我们也做了一款。它会把整个语音转录文本转化为具有医学意义、且能让保险公司赔付的病历。这是这轮AI转型周期中对医生最大的解放之一——以前他们基本得花一整个晚上写病历、总结当天发生的事并补完记录。现在他们走出诊室，病历就已经写好了。所以我们的医生特别喜欢它，这是他们最大的优势之一。

<details><summary>Original English</summary>

>> And it there's a lot of compliance rules around that, etc. So that that's basically the visit. And today a lot of visits are done via ambient AI, which is you speak, there's a recorder somewhere in in one of these apps. We we built one of them. It'll turn the entire uh voice transcript into a medically relevant note that can be paid by insurance. Um and that's been one of the biggest biggest unlocks for doctors over this this AI transformation cycle where now they were basically spending all night writing notes on what happened and completing it. Now now they basically just leave their leave their visit and it's done. So our providers absolutely love it. That's one of the biggest advantages they have.

</details>

>> 对，好像有一大堆初创公司都在做这个。是因为它很容易做吗？

<details><summary>Original English</summary>

>> Yeah. It seems like there's a ton of startups going after that. Is it just because it's like so easy to do?

</details>

>> 它是最早的……

<details><summary>Original English</summary>

>> It was like the it was the first

</details>

>> 就像是经典的套壳应用。

<details><summary>Original English</summary>

>> It's like the wrap classic wrapper.

</details>

>> 第一，它是一个边界非常清晰的问题。第二，它的价值也非常高，因为医生的时间可能是整个医疗体系中最昂贵的东西。这是一个精致、范围明确、直接针对最昂贵问题的解决方案。所以它需求很大，确实是个很棒的产品，但现在这个领域基本已经没有初创公司的空间了。那个市场差不多已经被瓜分完了。

<details><summary>Original English</summary>

>> It was one, it was a a very well scoped problem. Um two, it was such a high value problem also, which is provider time is probably the most expensive thing in the healthcare system. And it was like a neat scoped solution that went after the high most expensive problem. And so it was it it just had a lot of demand and it was a a really nice thing, but now it now basically like there there's no more room for startups in this area. That market's basically like gobbled up. So

</details>

>> 对，你们能做是因为你们是更大的平台，有其他解决方案，但那些只做单点解决方案的初创公司，没法靠这个建立起一家企业。

<details><summary>Original English</summary>

>> Yeah. You guys can do it because you're a bigger platform, you have other solutions, but like these startups that are like a point solution, they're not going to build a business off that.

</details>

>> 对，确实如此。也许三年前大家还没见过这类东西的时候还有可能。现在你必须成为更大平台的一部分，比如EHR厂商也开始提供这个功能了。那里的超额收益已经不像以前那么大了。不过，这个领域还有很多事可做，比如从护理工作到超越单纯写病历的事情——替医生做诊前准备、处理所有的诊后工作，朝着更偏agentic的方向发展，也就是思考“为什么不把医生必须做的所有工作都自动化呢？”等等。还有很多可做的，但新玩家在这个领域的空间已经很有限了。

<details><summary>Original English</summary>

>> Yeah. Yeah, yeah. It it was possible maybe like 3 years ago when no one had seen these. Now you have to be part of a bigger platform like the EHRs are starting to provide it, uh etc. Yeah, the the alpha there is is not as big as it used to be. Now, there there's still a lot more to be done in that space like everything from nursing to doing more than just a note, which is preparing them, handling all the post-visit work that they do, moving in a much more like agentic direction around: "Why don't we automate all the work a doctor has to do?", etc. There there's a lot more to be done, but there's limited room for new and new new players in this space.

</details>

>> 医生现在还有哪些工作是手动做的？

<details><summary>Original English</summary>

>> What stuff are doctors still doing manually?

</details>

>> 举几个例子，比如我提到的诊前准备工作，很多仍然是手动的。还有很多……

<details><summary>Original English</summary>

>> Some examples are like the prep work like I mentioned, a lot of that is still manual. Uh a lot

</details>

>> 诊前准备是指……

<details><summary>Original English</summary>

>> Prep as in

</details>

>> 试图弄清楚你为什么来这次就诊。

<details><summary>Original English</summary>

>> Trying to understand why you're here for the visit.

</details>

>> 哦，好的，明白了。

<details><summary>Original English</summary>

>> Oh, okay, okay.

</details>

>> 还有比如开化验单、开药、给转诊的医生发感谢信，以及给你发送说明你为何就诊的资料。所有这些工作都还有待自动化。现在，这些事情中的大部分很快就会被自动化。但确实，医生目前仍有一些手动工作要做。

<details><summary>Original English</summary>

>> Doing things like ordering labs, ordering medications, doing things like sending they'll send thank you notes to whoever referred them in. They'll send you documentation on why did you come in. All that work is still there to be automated. Now, most of these things will get automated in a short amount of time. But yeah, there's still some work that doctors do.

</details>

### 医疗编码与优化

>> 好的。那么下一步，编码。

<details><summary>Original English</summary>

>> Okay. All right, so next step, code. [clears throat]

</details>

>> 编码基本上就是为保险公司创建一份账单，表明我做了X、Y、Z这些服务。听起来简单，但其实极其复杂。一次就诊有无数种编码方式。你可以用不同的方式排列组合这些代码，围绕“如何优化每次就诊的收入”以及“用哪套代码能让收益最大化”，甚至形成了一整个细分行业。我说到现在你都能跟上吗？

<details><summary>Original English</summary>

>> Code is basically you are creating a bill for insurance, right? And you're saying I did X, Y, Z services. And it sounds simple, but it's actually wildly complicated. There's like there's a multitude of ways to code a given encounter. You can arrange codes in different ways and there's a whole basically cottage industry around how do I optimize the dollars per encounter and what's the right set of codes to use to maximize that. Am I making sense so far?

</details>

>> 所以基本上就是把所有生成的病历，试图转化成一份……

<details><summary>Original English</summary>

>> So basically like all of the notes that were generated, you're trying to turn that into a

</details>

>> 对，服务账单。

<details><summary>Original English</summary>

>> Bill of services, yeah.

</details>

>> 嗯，好的。你要把它编码化，是因为……

<details><summary>Original English</summary>

>> Yeah, okay. You're you're codifying it because

</details>

>> 你把它编码化，是因为保险公司已经……

<details><summary>Original English</summary>

>> You're codifying it because insurance has

</details>

>> 告诉过你，这项服务我愿意付这么多钱。

<details><summary>Original English</summary>

>> told you I will pay this much for this service.

</details>

>> 对，好的。所以……

<details><summary>Original English</summary>

>> Yeah. Okay. And so

</details>

>> 而且他们给了你一个所谓的……

<details><summary>Original English</summary>

>> And they've they've given you what's called a

</details>

>> 基本上就没有歧义了。

<details><summary>Original English</summary>

>> There's no ambiguity, basically.

</details>

>> 对，完全正确。所以，好了，现在……

<details><summary>Original English</summary>

>> Yeah, yeah, exactly. And so, okay, now

</details>

>> 但这听起来好像大家都在钻系统空子，因为你……

<details><summary>Original English</summary>

>> But it seems like the people are gaming the system because you're like

</details>

>> 哦，完全是这样。我觉得这属于那种不可避免会被钻空子的事情。

<details><summary>Original English</summary>

>> Oh, yeah, yeah, totally. I mean, I I think it's one of those things it's it's inevitable to be gamed, right?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 而且每家保险公司都有不同的规则组合，比如在这家保险公司，把这两个代码组合在一起就能拿到更多钱。这个系统里全是这种“暗黑技巧”。

<details><summary>Original English</summary>

>> And every insurance company has a different mix of like, if you mix these two codes, then you can get paid more for this insurance. There's all this like there's all this dark arts in the system.

</details>

>> 还有策略。

<details><summary>Original English</summary>

>> And strategy.

</details>

>> 对。但归根结底，医生并不懂这个领域。他们不会去跟进用哪些代码、做哪些微观优化才能拿到最多钱。行业里有专门靠这个吃饭的编码员，但现在这越来越变成AI的工作了，AI会直接说，好，这是发出去的最优……

<details><summary>Original English</summary>

>> Yeah, and but but again, the the the TL;DR of it is doctors don't understand this space, right? They're not keeping up with what codes and what, you know, micro optimizations to make to get paid the most. The industry has coders who do this for a living, but more and more this is turning into an AI job where the AI will just be like, okay, here's the optimal

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah. Yeah.

</details>

>> 最优组合。

<details><summary>Original English</summary>

>> optimal skew for to send out.

</details>

>> 你碰巧知道吗，优化代码一般能让收入提高多少？

<details><summary>Original English</summary>

>> Do you happen to know like optimizing codes, like how much will that increase your pay like generally?

</details>

>> 在极端情况下，提升幅度可能非常巨大。有些人低估编码（undercode）的情况非常严重。很多赔付差异就出在，你是把这叫作中等复杂度的治疗，还是高复杂度的治疗？高复杂度的赔付可能是中等的1.5倍。

<details><summary>Original English</summary>

>> It can yeah, it can have up to like, I mean, it can have a in extreme cases, it can be huge. Like some people undercode like crazy. You can say things like a lot of the payment discrepancies happen in terms of do you call this a medium complexity procedure or a high complexity procedure? And those can have like a high complexity can have potentially 1.5 x the payment, right?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mhm.

</details>

>> 所以你得问自己，病历记录是否足以证明这是一次高复杂度的治疗？你是否有足够的病史记录来说明病人符合这项服务的高复杂度标准？

<details><summary>Original English</summary>

>> And so you have to ask yourself, does the documentation justify a high complexity procedure here? Do you have enough medical history to say like, yeah, they qualified for the high complexity version of the service?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mhm.

</details>

>> 所以确实有超额收益，但总的来说，我觉得这比确保能接诊更多病人的那些事收益要低。但它确实是一项重要的优化。

<details><summary>Original English</summary>

>> So yeah, there is alpha, but in general, I tend to think this is lower alpha than all the stuff in making sure you can grow the number of patients you see. But it is an it is an important optimization.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 有一点要注意，医生最后必须对所有代码签字确认。所以这些服务最终必须只提供建议，然后由医生说，对，我确实做了这些。

<details><summary>Original English</summary>

>> And one thing to note is the doctor has to sign off on on all the codes at the end. So these services have to at the end of the day provide suggestions and then the doctor has to say, yeah, I did this.

</details>

>> 那目前，如果我是私立诊所的医生，我通常是把病历发给第三方来做这些编码，还是内部雇人？

<details><summary>Original English</summary>

>> So there is currently like, like if I'm a doctor at a private practice, I normally send my notes to a third party to do this these codes or I hire somebody internally or

</details>

>> 看情况。如果你每天做的工作都差不多、很标准，比如假设你是全科医生，你做的大多数事情叫做99213、99214，基本上就是普通门诊。那你就知道自己常用的那五到十个代码，一遍又一遍地用就行了。

<details><summary>Original English</summary>

>> It depends. It depends. If you're doing like fairly the same standard mix of work every day, like let's imagine are a primary practice doctor. Most of what you do is something called 99213, 99214. That's basically an in-office visit, right? And so you'll know your standard like five to 10 codes you use, and you just use those again and again.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mhm.

</details>

>> 如果你做的是更复杂的东西，比如做手术、你是骨科医生，那情况就复杂多了。这时候你可能会请一个编码员来帮你处理所有这些工作。

<details><summary>Original English</summary>

>> Uh if you're a more complex thing, like let's say you're doing surgeries, you're an orthopedic surgeon, now it gets more complicated. And so there you might have a coder helping you do to do all this work.

</details>

>> 好的，我们来看下一步。

<details><summary>Original English</summary>

>> Okay, let's go to the next step.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

### 提交理赔与诊前收费

>> 好的，提交理赔。

<details><summary>Original English</summary>

>> All right, so submitting a claim.

</details>

>> 其实前面还漏了一步。在核查保险覆盖范围之后、这里之前漏了一步：当病人进来时，你通常得先向他们收一笔钱。那是他们的诊前费用，也就是病人自付部分。

<details><summary>Original English</summary>

>> So there there's actually a a step missing. There's a step missing up here before after check coverage, which is when the patient comes in, you have to collect some amount of money from them usually. That's their pre-visit charge amount or what what their patient responsibility is.

</details>

>> 共同支付额（copay）。

<details><summary>Original English</summary>

>> The copay.

</details>

>> 可能是copay，也可能是共同保险（coinsurance）或免赔额（deductible）。如果是自费项目，可能是全额费用。有时候也会遇到部分自费、部分走保险的病人。比如在物理治疗中，有时会有干针疗法（dry needling）之类的情况，就是那些没有任何保险公司会赔付、但你确实提供的非常具体的自费项目。所以你需要提前收取自费部分的费用，后面再向保险公司收取其余部分。重点是，你必须弄清楚需要提前收多少钱。

<details><summary>Original English</summary>

>> It could be a copay, it could be a coinsurance, it could be a deductible. It could be the full charge if if it's a self-pay procedure. Sometimes Yeah, you can have people who come in for part self-pay, part uh paid. So for instance, let's say in physical therapy, sometimes you might have like cases where um they have like dry needling and things like that or like these very specific self-pay style procedures that no insurance will pay for, but you're providing it. So you need to collect the self-pay charges upfront, and then there's also an insurance company component to collect after, right? So point being is like you have to figure out how much you have to collect upfront.

</details>

>> 好。

<details><summary>Original English</summary>

>> Okay.

</details>

>> 而且你不只是要弄清楚这次就诊该收多少钱。他们在我这里还有欠费吗？欠费里我该收多少？他们是不是在分期付款计划中，不需要收全额、只需收一部分？

<details><summary>Original English</summary>

>> And not only are you trying to figure out for this visit, how much are they collecting? How much do I need to collect? Do they have a balance with me? And how much of that balance do I collect? Are they on a payment plan where, you know, I don't need to be collecting the entire amount. I need to be collecting a part of the amount.

</details>

>> 这是医生做的吗？

<details><summary>Original English</summary>

>> This is the physician, right?

</details>

>> 这通常他们会有一个……

<details><summary>Original English</summary>

>> This is usually they'll have a

</details>

>> 比如他们的诊所或……

<details><summary>Original English</summary>

>> Like their clinic or

</details>

>> 通常他们会有一名前台人员来处理所有这些工作。

<details><summary>Original English</summary>

>> Usually they'll have a front desk person who's doing all this work.

</details>

>> 所以你必须先收到病人的钱，才能提交理赔？

<details><summary>Original English</summary>

>> So you cannot submit a claim until you first get payment from the from the patient.

</details>

>> 不，你可以选择不先收。你可以不收就直接提交，只是保险公司可能会告诉你——他们会退回一个通知说，好，你收了我100美元，病人欠30美元，我欠70美元，所以我付你70美元。然后突然间你的应收账款（AR）里就多了一个30美元的窟窿，而病人已经走了。

<details><summary>Original English</summary>

>> No, you can choose to. You can choose to submit without that. It's just insurance might tell you actually, you know, they'll they'll send you back a thing being like, yeah, okay, so you charge me, let's say 100 bucks. Uh the patient owed 30 uh and I owed 70, so I'm paying you 70 bucks. And now suddenly in your AR, your accounts receivable, there's a $30 hole and the patient's gone.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mhm.

</details>

>> 然后你可以给他们打电话、发短信。

<details><summary>Original English</summary>

>> And you're like, you can call them, you can text them.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 那你打算怎么办？

<details><summary>Original English</summary>

>> What are you going to do?

</details>

>> 把他们交给催收公司。

<details><summary>Original English</summary>

>> Send them to a debt collector. Yeah.

</details>

>> 即便如此，催收也没什么用。他们会以极低的价格把这些债务卖掉，一美元只能换回几美分。

<details><summary>Original English</summary>

>> Even that, like debt collection doesn't really work. Right? They they they sell that debt for like pennies on the dollar.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 所以如果你把诊所当成一门好生意来经营，你会尽量在诊前把能收的钱都收上来。

<details><summary>Original English</summary>

>> So you need to find, like if you're running a good business there, you are trying to collect as much as you can up front.

</details>

>> 好，所以你先向病人收费，然后再提交理赔？

<details><summary>Original English</summary>

>> All right. So you get the payment from the patient and then you submit the claim?

</details>

>> 对。然后你看病，再提交理赔。提交理赔就是现在你拿到了他们的保险卡，然后需要弄清楚把这份理赔发到哪里。这并不显而易见，你其实不知道确切该发往哪里。卡上写着United Healthcare，但就像我说的，United下面可能有上千个子保单，每一个都可能有不同的理赔接收地址。也可能是工伤赔偿（workers compensation），那有时意味着你必须通过实体邮寄方式寄出理赔单。

<details><summary>Original English</summary>

>> Yeah. Then you uh you do the visit, then you submit the claim. Submitting the claim is about now you have their insurance card potentially, and you need to figure out where do I route this claim? And that's not obvious. You don't actually know exactly where to send this claim. It says United Healthcare on it, but like I said, there can be a thousand sub policies of United and each one of them might have a different place to send the claim. Uh it can be workers compensation, which might mean you have to physically mail the claim sometimes.

</details>

所以你得弄清楚把理赔发到哪里，然后提交上去。通常你是通过一个叫做信息交换中心（clearinghouse）的系统来做这件事。你把理赔发出去，理想情况下已经编好码了，而且可能还需要附上医疗必要性证明文件，说明我做了这项服务、为什么它是合理的。到那一步，主动权就在保险公司手里了。

<details><summary>Original English</summary>

So yeah, you have to figure out where to send the claim and you have to submit it. And usually you do this through something called a clearinghouse. So [gasps] you'll send the claim and you'll you you would have ideally billed it and you might have to attach medical necessity documentation to say like, I did the service, here's why it was justified. And then it's in the insurance company's hands at that point.

</details>

>> 好的。我想这就是这一步了，付款方现在得决定他们要付多少钱。

<details><summary>Original English</summary>

>> Okay. And that's this step, [snorts] I guess. The [gasps] payer now has to decide what they're going to pay.

</details>

>> 对。付款方会做决定。有时他们甚至根本不回复。但他们会做出决定，然后你现在就得看他们的决定，并说……

<details><summary>Original English</summary>

>> Yeah. Yeah. The payer will decide. Sometimes they won't even respond. But yeah, they will decide and you have to now look at their decision and say

</details>

>> 他们做这个决定要花多长时间？

<details><summary>Original English</summary>

>> How long does that process take for them to decide?

</details>

>> 看情况，真的看情况。大多数时候，Medicare通常会在30天内回复。私人保险公司可能在15天内回复。但有一个长尾情况，他们可能一直不回复，你得去追着他们问，嘿，你一直没回，怎么回事？

<details><summary>Original English</summary>

>> It depends. It really depends. Most times like Medicare will usually get back within within 30 days. Private insurance companies can get back within 15 days, right? But there's a long tail. There's a long tail where they may not respond and you have to hunt them down and be like, yo, you you never responded here. What's going on?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mhm.

</details>

>> 而工伤赔偿可能要60天，这些时间的波动非常非常大。

<details><summary>Original English</summary>

>> And then workers comp can be like 60 days and like these things are just highly, highly variable.

</details>

>> 有意思。我猜医生或诊所内部肯定有一个团队，全部工作就是干这个的。

<details><summary>Original English</summary>

>> Interesting. And I'm assuming they have like a like the physician or the clinic has like a team internally whose entire job is doing this.

</details>

>> 对，完全正确。叫作账单团队（billing team）。他们基本上负责应收账款（AR）跟进。

<details><summary>Original English</summary>

>> Yeah, exactly. It's called a billing team. They're basically in charge of AR follow up.

</details>

>> 好，我们漏掉了……

<details><summary>Original English</summary>

>> Okay, we're missing

</details>

>> 我们中间漏掉了大概15个步骤。

<details><summary>Original English</summary>

>> We're missing like 15 steps in the middle here.

</details>

>> 好吧，那中间那15个步骤里，最重要的内容是什么？

<details><summary>Original English</summary>

>> All right. So, like what's what's the most important stuff from those middle 15 steps, I guess?

</details>

>> 这里有很多复杂性，比如你可能有多份保险。你可以有主保险和次保险。假设你父母都有工作、各有自己的保险，而你还是个孩子。通常主保险会覆盖保险赔付那部分，而次保险可能会覆盖病人自付余额那部分。

<details><summary>Original English</summary>

>> Yeah, so there's a lot of complexity in you can have multiple insurances. So you can have a primary insurance and a secondary insurance. Let's say both your parents are working and have their own insurance and you're a kid. Uh you will usually have the primary insurance will cover the insurance side and your secondary insurance might cover the patient balance side.

</details>

所以可能出现的情况是，当你算出病人自付金额后，不能直接向病人收费，而得向次保险公司开账单。甚至还可能有第三份保险。所以你可能需要在多个不同的机构之间进行协调。

<details><summary>Original English</summary>

And so it might be that once you get the patient responsibility, you don't get to bill it to the patient. You have to bill it to the secondary. Like that you can also have tertiary. So you can have multiple different parties that you are trying to coordinate between.

</details>

他们甚至可能会接受，说我已经付了，但你还得检查：他们付的金额符合合同约定吗？这叫做少付检测（underpayment detection）。你得去抗争，比如五项服务里他们可能只付了三项，把另外两项晾在那里说，其实我……

<details><summary>Original English</summary>

They might even accept. They'll say I paid, but then you have to check, did they pay the amount that was owed on the contract? That's called underpayment detection. And you have to fight and say like, hey, you know, let's say there are five services, they might have only paid three and left the two hanging and say, actually, I was not

</details>

>> 只是因为他们系统里搞错了之类的吗？

<details><summary>Original English</summary>

>> Just cuz they like messed it up in their system or something?

</details>

>> 这是比较客气的说法。他们可能本来就有一种策略，就是故意过度拒赔，逼着你去跟他们争。

<details><summary>Original English</summary>

>> I mean, that's a that's a charitable way of saying it. They might have a policy to to just like over deny and force you to fight them, right?

</details>

>> 哦，因为他们会想，这些人哪有那么多时间去折腾这个。

<details><summary>Original English</summary>

>> Oh, because they'll be like, ah, these guys are not going to spend all their time doing.

</details>

>> 对，这是一个极其不对称的战争体系，你的时间成本远远高于他们的时间成本。

<details><summary>Original English</summary>

>> Yeah, it's it's like a huge asymmetric asymmetric warfare system, right? Where the cost of your time is way more than the cost of their time.

</details>

>> 太疯狂了。

<details><summary>Original English</summary>

>> That's crazy.

</details>

>> 所以他们会拒赔，会这里扣几美元、那里扣几美元，直到你不得不去……

<details><summary>Original English</summary>

>> Right? So [laughter] they'll deny, they'll um they'll leave a few things, few dollars hanging here and there until you have to go potentially

</details>

>> 那是他们商业模式的一部分。

<details><summary>Original English</summary>

>> That's part of their business model.

</details>

>> 对，完全是。积少成多嘛。所以你得去跟进所有这些事情。有时他们根本不回复，你得去查明到底怎么回事。

<details><summary>Original English</summary>

>> Yeah, totally, totally. It adds up, right? Um so yeah, you have to go follow up on all of that. Sometimes they won't even respond and you have to go find out what's going on here.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 然后最终他们会说，嘿，我付了，接着给你发一份所谓“理赔说明”（explanation of benefits，简称EOB），或者发一份“电子汇款通知”（electronic remittance advice，简称ERA）。本质上一个电子版，一个纸质版。

<details><summary>Original English</summary>

>> And so then eventually they'll they'll send a they'll say, hey, I paid, they'll send you what's called an explanation of benefits uh or an ER uh and that's an EOB or they'll send you what's called an electronic remittance advice. One's electronic, one's paper basically.

</details>

然后你读那份文件，上面会写：你收了我100美元。我核销了20美元，因为这超出了我的费率表，属于合同调整。病人欠20美元，我不会付。所以剩60美元，我已经付给你60美元了。

<details><summary>Original English</summary>

And uh you you read that and it'll say like, hey, you you charge me 100 bucks. I wrote off $20 because that's above my my fee schedule and it's a contractual adjustment. The patient owe 20 bucks and I'm not going to pay that. And so you have 60 bucks. I've paid you 60 bucks, right?

</details>

然后你心想，好，你付了我60美元。但很多时候现在你还得检查：这笔钱到底到我银行账户里了吗？所以现在又有一整个银行对账流程，你要核对银行账户里的每一笔钱。

<details><summary>Original English</summary>

And so you're like, okay, you paid me 60 bucks. But a lot of the times now what you have to do is check, didn't this thing actually show up in my bank account? And so there's an entire bank matching process now where you go through all the dollars in your bank account.

</details>

你会想，好，我收到了一张来自United的支票，金额是1万美元。他们给了我一份60美元的ERA。现在，他们所有的付款加起来等于这1万美元吗？这是个很艰难的过程，但你必须这么做才能结账，否则钱就会在中间莫名其妙地消失。

<details><summary>Original English</summary>

You're like, okay, um I have this check from United. It's for $10,000. They sent me this ERA that's for 60 bucks. Now, do all their payments add up to this $10,000 amount? That's a it's a tough process, but you have to do that to be able to close your books, otherwise money goes missing in the middle.

</details>

>> 有意思。

<details><summary>Original English</summary>

>> Interesting.

</details>

>> 付款核对和入账是一整个庞大的世界。然后当保险公司说，嘿，这20美元是合同调整，我永远不会付给你。你得决定：我接受吗？我在系统里怎么记这笔账？是记作“合同调整”（本来就拿不到）？还是记作“坏账核销”（本来该拿到，但我不打算争了）？还是说我要去争，保留未结余额？这里面有很多决策要做，因为归根结底你希望账目在一天结束时全部对得上，也就是发出的收费总额等于收到的付款加上调整额。

<details><summary>Original English</summary>

>> There's a whole world of payments reconciliation and then posting. And then when the insurance company says like, hey, this $20 like, I'm never going to pay you as a contractual adjustment. You have to decide, okay, do I accept that? Like, how do I post that in my system? Do I say that was a contractual adjustment? I was never going to get it. Do I say it's actually um a write-off where I should have gotten it, but I'm not going to fight it? Or do you say like, I'm going to fight it and keep the balance open? So there's all that decision making that has to happen there because basically you want your accounts to all line up at the end of the day that you have to basically say the charges I sent equals my payments plus my adjustments.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 你得完成所有这些会计工作，然后希望能在月底顺利结账。

<details><summary>Original English</summary>

>> You have to do all that accounting and then you get to hopefully close the books at the end of the month.

</details>

### 与保险公司的沟通与博弈

>> 诊所和这些付款方之间的所有沟通，通常就是发邮件吗？你提到有时还得邮寄实体文件。

<details><summary>Original English</summary>

>> All the communications that happen between the clinic and these payers, is that normally just like email? Uh you mentioned sometimes you have to physically mail stuff.

</details>

>> 不，完全不是邮件。通常是通过信息交换中心（clearinghouses）。它们有特定的文件格式，你按这个格式发数据，对方按这个格式返回。它们有付款方门户网站（payer portals），你可以登录进去查信息，但每个门户网站都不一样。你也可以尝试给他们打电话，但通常得在线等待两个小时。你只能硬着头皮等。而且接电话的人可能在海外，对情况几乎一无所知，只是照着屏幕念东西。

<details><summary>Original English</summary>

>> No, no, not at all. Not at all. It is not email. It is usually through the clearing houses. They have specific file formats so those you send data in this format, you'll get it back in this format. They have payer portals where you can go and log in and get information. Each payer portal is different. You can try and call them, but you'll be on on hold for like two hours. And you just have to deal with it. And you're dealing with someone probably in an offshore location who knows next to nothing about what's going on and just reading stuff from some screen.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mm.

</details>

>> 这就是试图追回这些钱的现实情况。

<details><summary>Original English</summary>

>> So that's that's the reality of trying to hunt down all that.

</details>

>> 现在美好的地方在于，你可以真正去对抗这些事情，而且你可以让agent为你把这一切都干了。

<details><summary>Original English</summary>

>> what's beautiful now is you can actually go and fight these things and you have the agents just like do all of it for you.

</details>

>> 怎么说呢？这是一场双向战争，因为他们现在也让agent来接电话了。所以这依然不容易。这确实给了人们更多对抗系统的方式和工具，但距离真正的公平竞争环境还差得远。

<details><summary>Original English</summary>

>> How do I say it? It's a dual-sided war where they also have agents answering the phone call now. So [laughter] so um it it's still not easy. It's definitely given people a lot more power over the system or like tools, but it's still not very far from an even playing field.

</details>

>> 对，我原本想说，我猜你们在构建agent来解决很多这类工作，但即便如此，你们也发现他们同样在运行agent来为难你们的agent。

<details><summary>Original English</summary>

>> Yeah. I guess I was trying to talk about like maybe you guys are I'm I'm assuming like building agents to solve a lot of this work. So but you're finding it even then that like they're they're also running agents to make it hard for your agents.

</details>

>> 对，这就是一场军备竞赛。你必须跟上，必须开始使用像我们这样的工具，否则你永远也拿不回属于你的钱。

<details><summary>Original English</summary>

>> Yeah. It's an arms race. Basically, it's kind of like you have to keep up. You have to start using tools like ours. Otherwise, you're just like you're never going to get your money back.

</details>

>> 大家有没有上法庭去打这些官司？因为这听起来就是恶劣行径。

<details><summary>Original English</summary>

>> How like have people been fighting this in court? Cuz it seems like that's just bad practice.

</details>

>> 对，很多……

<details><summary>Original English</summary>

>> Yeah, like a lot of

</details>

>> 我是说，大家痛恨保险公司，这大概是原因之一。

<details><summary>Original English</summary>

>> I mean, people hate insurance companies and this is probably one of the reasons why.

</details>

>> 对，很多诊所会在每个月底把所有未付账单收集起来，去当地的仲裁法庭强迫保险公司付款。这非常普遍，很多大型诊所都这么做。所以他们绝对在利用法律体系进行抗争。至于在宏观层面上，把这些诊所都联合起来对抗United，这很难，他们的钱比你多得多。

<details><summary>Original English</summary>

>> Yeah. Yeah, a lot of practices will collect all their unpaid bills at the end of every month and go to a local arbitration court and force the insurance company to pay. It's very common. Or like many, many big practices do this. So they're absolutely using the legal system to fight. Unlike a global level, like can you go up against United as a as like, you know, all these different practices put together? It's tough. They have way more money than you do, right? So

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 所以每个医生都痛恨保险公司——除非他们是受雇于保险公司的。而且他们都很沮丧，觉得想拿到自己应得的钱太难了。

<details><summary>Original English</summary>

>> uh it is something people are always Every doctor hates insurance, um unless they're getting they're employed by insurance. And yeah, they're all frustrated by how hard it is to get the money they think they're owed.

</details>

>> 回到agent的问题，保险公司确实也可以用agent来对抗你的agent，但我可以让我的agent全天候24/7运行啊。

<details><summary>Original English</summary>

>> Back to like why like the agents What basically the insurance companies can have agents basically like fighting your agents, but I can just have them running 24/7. So like

</details>

>> 当然。

<details><summary>Original English</summary>

>> Sure.

</details>

>> 那这不就解决问题了吗？

<details><summary>Original English</summary>

>> Is that not solving the problem?

</details>

>> 它在很大程度上消除了一堆你以前必须干的苦差事。比如对我们来说，现在大部分账单工作都是由我们的agent处理的。例如，70%的申诉信是由agent撰写并发送的。

<details><summary>Original English</summary>

>> Um there's a lot where it's removed a lot of like the grunt work you had to do. Like like for us, our agents handle most of the billing work now. For instance, 70% of appeals are written by an agent uh and sent by the agent.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 大概有90%登录门户网站查询理赔决定的工作是由agent完成的。

<details><summary>Original English</summary>

>> Like something like 90% of determining decisions by going into a portal are done by an agent.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 类似这些事情。

<details><summary>Original English</summary>

>> Things like that.

</details>

>> 甚至还有打电话。

<details><summary>Original English</summary>

>> Phone calls even. Yeah.

</details>

>> 打电话的话，除非你很小心，否则他们会封禁你的电话系统，因为如果他们检测到是agent，这违反了合同——合同里写了不能让机器人（bot）打电话。

<details><summary>Original English</summary>

>> Phone calls, unless you're careful, they will shut down your phone call system because if they detect it's an agent, it's against their contract saying you cannot have bots calling.

</details>

>> 这是新规定吗？

<details><summary>Original English</summary>

>> Is that a new thing?

</details>

>> 他们所有合同里都有这一条，不过……

<details><summary>Original English</summary>

>> In all their contracts, they have it, but

</details>

>> 他们一直都规定不能让机器人给他们打电话。

<details><summary>Original English</summary>

>> They've always had you can't have a bot calling me.

</details>

>> 对。所以这是个棘手的领域。有些付款方不介意，有些介意。你通常不想拿自己的合同冒险。试想一下，如果他们说，听着，如果我再抓到你的机器人两次，我就取消你的合同。你肯定会觉得，行吧，这不值当了。

<details><summary>Original English</summary>

>> Yeah. Yeah. Yeah. So it's you know, it's a it's a tricky territory. Some payers don't don't uh have a problem. Some payers do. And you generally don't want to put your contract at risk, right? Imagine they're like, listen, if you if I catch your bot two more times, I'm going to cancel your contract. You're going to be like, all right, this is this [laughter] is not worth it anymore.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah, yeah.

</details>

>> 所以打电话通常杠杆率也比较低。你对话的那个人离真正的决策中心非常非常远。你可以查到一些信息，大家也总觉得“我要把电话流程自动化”。但真正的钱不在那里。真正的钱在于：如何自动化、如何让你的理赔从一开始就准确无误地发出去。我们大部分时间都花在这里。

<details><summary>Original English</summary>

>> So phone calls like kind of it's also generally low leverage. You're talking to some person in a who's really, really uh far from the overall decision making, right? So you can find things out, but it's people all think like, oh, I'm going to automate the phone process. That's that's not where the that's not where the money really is. But yeah, all the stuff around how do you automate, how do you make your claims go out cleanly from the beginning? That's where all the money is, and that's where we spend most of our time.

</details>

>> 是在提交理赔这一步，而不是如果他们拒赔后再来回拉扯。

<details><summary>Original English</summary>

>> In the submit claim portion, not the back and forth, basically if they deny something or anything.

</details>

>> 对，一旦进入来回拉扯的阶段……

<details><summary>Original English</summary>

>> Yeah, the minute you're in the back and forth portion

</details>

>> 你就没法做什么了。

<details><summary>Original English</summary>

>> There's not much you can do.

</details>

>> 那笔理赔的预期价值就已经大幅下降了。所以问题就像新车贬值一样：如何一开始就拿到最高金额？因为每多拖一天，你收回钱的概率就越低。

<details><summary>Original English</summary>

>> Your expected value of the claim has already dropped significantly. So the question is like it's kind of that new car bomb. How do you get the highest dollar out the gate? And then every day it gets dragged on, you have a lower and lower probability of collecting.

</details>

>> 你们在与非常大型的医疗系统合作。你们发现他们现在是不是在大幅裁撤整个账单部门？

<details><summary>Original English</summary>

>> Well, you guys are working with really big health systems. Are you finding them basically slashing their entire billing departments now?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 或者裁掉很大一部分？

<details><summary>Original English</summary>

>> Or like a lot of it?

</details>

>> 我们确实看到他们的账单团队生产力大幅提升。我倒觉得这与其说是裁减原有编制，不如说是他们可以在不需要疯狂招聘专业人手的情况下实现业务增长。像大多数医疗企业一样，他们也想增长。以前他们的增长受限于找不到足够的账单员，现在这个问题基本解除了。

<details><summary>Original English</summary>

>> Um we are definitely seeing that they're not that they're seeing way more product productivity in their billing teams. I would say it's less about slashing the headcount that they had, and it's more about they can grow without having to hire this crazy specialized labor, right? And they like most healthcare business are interested in growing. Right now, their growth is stalled by the fact that they can't find enough billers. Now that problem is basically being lifted.

</details>

我们看到他们把人手从内部转移到其他地方，比如更多的前台服务、如何提高客户留存、更多地获取潜在客户（lead generation）之类的。所以他们在账单团队上的总体支出确实减少了，而且把人力转移到了其他岗位。整个运作变得高效多了。

<details><summary>Original English</summary>

We are seeing them transition headcount internally into other places, like more front desk services. How do we make it a higher retention business? More lead generation, that kind of stuff. Uh so they are spending less overall dollars on their billing teams for sure, and they're moving them to other places. The whole whole thing has become like way more efficient.

</details>

>> 能再解释一下获取潜在客户吗？你们是怎么做的？

<details><summary>Original English</summary>

>> Could you explain the lead generation again? Like how would you

</details>

>> 好，假设你在经营一家本地医疗企业。我来问你，你打算怎么吸引病人上门？

<details><summary>Original English</summary>

>> Yeah. Okay, so you're running a local local healthcare business, right? Let me let me ask you this. How are you going to get patients in the door?

</details>

>> 我其实帮一个世交做过这事。

<details><summary>Original English</summary>

>> I actually did this for a family friend.

</details>

>> 好。

<details><summary>Original English</summary>

>> Okay.

</details>

>> 我们当时做的就是，针对以前来看过病但最近没再来的病人，给他们发邮件或打电话。那是件挺重要的事。

<details><summary>Original English</summary>

>> Uh what we would do is uh of patients who we've seen in the past but have not come recently, we would just like email them or call them. That was like a big thing.

</details>

>> 对，没错。

<details><summary>Original English</summary>

>> Sure. Sure, yes.

</details>

>> 嘿，你有一阵子没来做检查了，也许应该来看看。

<details><summary>Original English</summary>

>> Hey, like you haven't been checked up in a while. Maybe you should come.

</details>

>> 没错。有直接触达病人的方式，也有去对接本地企业的方式。

<details><summary>Original English</summary>

>> Sure. Sure. So So there's all of that, which is you you go direct patient outreach. You go to the local business.

</details>

我给你举个例子。我们跟中西部的一家诊所合作，他们就在一个政府实验室旁边。那个政府实验室是那个小镇最大的雇主。所以他们就去跟那个政府实验室谈合作，说你们的人来我这里可以享受一些折扣，我是本地诊所等等。你可以跟当地企业做很多这类商务拓展，因为归根结底，是他们在控制医疗预算花在哪里。你可以做这类事情。

<details><summary>Original English</summary>

Like let's say there's a I'll give you an example. We work with a practice that's located in the Midwest and they live right next to a government lab. And that government lab is the biggest employer in that little tiny city. So what they do is they try and go work with that government lab and say, hey, your patients will receive, you know, some discount if you work with me. I'm the local guy and you know, etc., etc. So there's all this business development that can happen with your local businesses in the area because they're at the end of the day the people who control where health care dollars are spent. You can do things like that.

</details>

你还可以经营你的转诊网络。比如假设你是专科医生，你该如何说服其他医生把病人转诊给你，让他们觉得这是个好主意？

<details><summary>Original English</summary>

You can do things like work with your referral network. So let's say you're a specialist. How do you convince other doctors that they should refer their patients to you and that that's a good idea? All that's

</details>

>> 医生们会办很多派对。

<details><summary>Original English</summary>

>> There's a lot of doctor parties.

</details>

>> 对，有很多不同的方法。还有保持病人满意度，如何确保病人在你的Google Maps之类的平台上留下好评。所以这背后有一整套需求创造（demand generation）的生意，大多数诊所甚至都没想过这些。

<details><summary>Original English</summary>

>> Yeah, there's many different ways. And keeping your patients happy. How do you make sure your patients leave good reviews on your Google Maps or whatever, right? So there there's a whole demand generation business that most practices don't even think about.

</details>

### 与Commure的合并

>> 你们基本上是在2024年和Commure合并的。

<details><summary>Original English</summary>

>> You guys merged with Cameer in basically '24.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 那次合并有什么挑战？

<details><summary>Original English</summary>

>> What was challenging about that merger?

</details>

>> 有几件事。第一，两家公司文化不同。你得想办法把运作方式相当不同的文化融合在一起。一家非常拼搏、专注于中小型企业，那就是Athelas公司。另一家非常注重长期、大局观和大型企业，那就是Commure。

<details><summary>Original English</summary>

>> A few things. One, they were different cultures. So you had to figure out how to bring together cultures that were operating fairly differently. One was very scrappy and small business focused, which was or medium sized business focused, which was the Athlas company. One was [gasps] very, very long term, big picture, big business oriented, which was Cameer.

</details>

>> 顺便问一下，合并时两家公司各有多大规模，这是公开信息吗？

<details><summary>Original English</summary>

>> Is it public, by the way, like how big each company was um during the merger?

</details>

>> 两家公司各自的规模大致相同。

<details><summary>Original English</summary>

>> They were approximately the same size each.

</details>

>> 哦，好的，太酷了。

<details><summary>Original English</summary>

>> Oh, okay, cool.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Um so

</details>

>> 是指营收方面，还是人数方面，或者？

<details><summary>Original English</summary>

>> Like revenue wise or people wise or?

</details>

>> 是的，我想大概在所有这些维度上都差不多。

<details><summary>Original English</summary>

>> Yeah, I think it was like let's call it like approximately the same in all those dimensions.

</details>

>> 好的。人数方面也是吗？

<details><summary>Original English</summary>

>> Okay. And people too as well.

</details>

>> 是的，我觉得Commure可能稍微大一点，大概大20%之类的。我不太

<details><summary>Original English</summary>

>> Yeah, I think Cameer might have been bigger by a little by like 20% or something. I I don't

</details>

>> 好的。那也说得通，因为他们合作的是更大的

<details><summary>Original English</summary>

>> Okay. That would make sense because they're working with like bigger

</details>

>> 但在很多

<details><summary>Original English</summary>

>> But in many

</details>

>> 方面，从这个意义上讲，这是一次对等合并。

<details><summary>Original English</summary>

>> ways it was it was a merger of equals in that sense.

</details>

>> 好的。那两个团队的人员构成有区别吗？我以为Commure团队大部分是销售人员，或者有很多销售人员之类的。

<details><summary>Original English</summary>

>> Okay. And was there a difference in like the the makeup of those teams? I would assume like the Kamu team was mostly salespeople or a lot of salespeople or something.

</details>

>> 不，不，是不一样。只是不一样而已。我想说，在企业级业务中，你其实不会招一大堆销售代表。更多是靠一个大单就能成就整家公司。所以从这个意义上说，销售团队的规模其实更小，但你会有多得多的其他辅助职能，比如法务和合规部门的人会多很多，整个公司的运作方式就像一家大得多的公司，因为他们试图争取的是更大的客户。

<details><summary>Original English</summary>

>> No, no, it was different. It was just different. It was like I would say like in enterprise you actually don't hire a ton of sales reps. You it's much more like one big deal can make the company, right? So it's it's a smaller sales footprint in that sense, but you have a lot more other other ancillary functions like you'll have a lot more in legal and compliance and you know, it was just run like a much bigger company because they were trying to go after bigger customers.

</details>

>> 我忍不住注意到，ChatGPT是在2022年推出的，所以这有推动那次合并吗，还是其实没有？

<details><summary>Original English</summary>

>> I can't help but notice that uh ChatGPT came out in 22, so was that like did that drive any of that merger or not not really?

</details>

>> 我觉得需要做到像我们这样更专注于AI原生产品，尤其是在环境文档记录之类的领域。我想其中一个——我的意思是，这是否属于他们决策的一部分，你得去问Commure的投资方Hemant——但他们确实也想进入更多AI原生产品领域。那显然是一个很有意思的方向。

<details><summary>Original English</summary>

>> I think needed to get like we were much more into AI native products, especially around ambient documentation and stuff. I think one of the I mean you'll have to talk to the investors of of Kamu, which is Hamant on whether this was part of their decision making, but they did want to get into more AI native products also. That was obviously an an interesting area. Um it was just where

</details>

>> 他们看到了你刚才说的这些情况。

<details><summary>Original English</summary>

>> They saw all of this stuff that you were talking about.

</details>

>> 当时医疗领域所有最大的采购周期都集中在AI产品上。

<details><summary>Original English</summary>

>> All the biggest buying cycle was happening in in AI products in healthcare at the time.

</details>

>> 但我会以为，好吧，Commure瞄准的是这些大型医疗系统。

<details><summary>Original English</summary>

>> But I I would assume like okay, Kamu is going after these like giant health systems.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mhm.

</details>

>> 他们为什么想这么做？因为大家都觉得医疗行业行动很慢。好像即使他们不做AI产品，也照样能拿下新订单。还是说他们想被看作是一家行动迅速的公司？

<details><summary>Original English</summary>

>> Why did they want to do that? Because everyone thinks that like, oh, healthcare is like slow moving. Like, oh, if they don't do AI products, like they'll still be able to like close new deals. Or was [gasps] it like, hey, we want to be known as like the, you know, fast fast moving company?

</details>

>> 是的，是的。很大程度上，大型医疗系统的决策方式就是存在一个采购周期，而且他们几乎被顾问之类的人训练或教育成这样：这里出现了一个新品类，你必须在这个领域买点什么。而很多这样的采购周期就发生在AI领域，有大量资金投入其中。所以

<details><summary>Original English</summary>

>> Yeah. Yeah, it was just it was just the like a lot of the way decision making works in big health systems is there's a buying cycle and they are almost trained or educated by consultants and stuff that there's this new category and you have to buy something here. Right? And a lot of those happened in the AI space where there's tons of money being put in. So

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Mhm.

</details>

>> 所有人，每位CIO都被告知，在未来X年内——大概就是2022年到2024年那个阶段——你必须买一套环境病历记录工具。因此，你在这些领域必须拥有AI原生的产品套件。类似的事情正在发生。所有人现在都被告知你必须买一个AI呼叫中心，或者所有人都被告知你必须买一套AI原生的营收周期系统。所以你要提前布局，去抓住这些采购浪潮。企业级采购的运作方式就是这样：除非你强大到有那么大的影响力，否则你很少能靠自己创造出一个采购周期。

<details><summary>Original English</summary>

>> everyone, every CIO was told you have to buy an ambient scribe over the next X years in in like the 2022s and 2024s like that that range. And so you have to have an AI native product suite in those areas. Similar things are happening. Everyone's being told you have to buy an AI call center now or everyone's being told you have to buy an AI-native revenue cycle system. So, you want to be positioned to capture those buying waves. Like the way enterprise buying works is you it's very rare you can create a buying cycle on your own unless you're just that powerful and that influential a company.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 通常情况下，是市场在起作用，你必须看清市场要往哪里走。

<details><summary>Original English</summary>

>> Usually, there there's a market at work and you have to be understanding where the market's going.

</details>

>> 那说回那次收购——抱歉，是合并——到底难在哪里？是什么

<details><summary>Original English</summary>

>> So, back to like what was hard about the acquisition, or sorry, the merger? Yeah, what was what was the

</details>

>> 哦，难点很多。我想第一点，两家公司的文化非常不同，要把它们融合在一起很难。产品也非常不同。所以你怎么统一这些产品，让它们感觉像是一个连贯的整体？

<details><summary>Original English</summary>

>> Oh, there was a lot. Um, I think one, very different cultures to try and marry them together. Very different products. So, how do you unify those products and make them feel like one cohesive set?

</details>

>> 那你们是怎么做到的？是不是基本上要把其中一整套产品迁移到另一套里面？

<details><summary>Original English</summary>

>> So, how did you guys do that? Like did you have to basically transition one of the entire product sets into the other? Like

</details>

>> 是的，是的。我们不得不做了大量的整合，砍掉了一些产品线之类的。我们做了很多这类工作。你怎么打造一个有凝聚力的管理组织？所有这些都是需要去克服的相当重大的挑战。

<details><summary>Original English</summary>

>> Yeah. Yeah, we had to we had to do a lot of like consolidation and remove product lines and things like that. We had to do a lot of that. How do you make one cohesive management organization? All all those were were pretty significant challenges to work through.

</details>

>> 做完这些之后有什么收获吗？

<details><summary>Original English</summary>

>> Any learnings after doing that?

</details>

>> 有，有很多收获。我就非常简短地说几点。第一，最重要的是尽早把重大决策定下来。公司要往哪里走？文化是什么样的？哪些产品保留，哪些砍掉？这方面有很多决策要做。大多数人都希望你赶紧做出这些决定、推进合并，而不是把合并的窗口期一直拖着，让这些问题始终悬在每个人头顶。所以这是我们学到的一点：你不必百分之百正确，但你需要迅速做出决定，把心智空间还给大家。

<details><summary>Original English</summary>

>> Yeah, I mean, there there's a a lot of learnings. I'll just give you my my very, very brief ones. It's one, it's important to immediately have a a clear make the big decisions early, which is there are a lot of decisions to be made around where's the company going? What's the culture looking like? What products live and don't live? Most people are looking for you to make those decisions and move forward with the merger versus keeping that merger window dragged open and having these questions looming over everyone. So, that's one thing we learned, which is, you know, you don't have to be right 100% of the time, but you need to make those decisions quickly to return mental space back to people.

</details>

第二点是，你需要迅速理解你正在把两个不同的组织融合在一起。为此，你必须信任另一个你原本不属于的组织。所以你需要迅速在那个组织里建立牢固的关系，给他们一些信任你的理由，并确保那些人真正成为你领导团队的一部分。

<details><summary>Original English</summary>

The second thing is, um you need to quickly understand like you you're trying to marry two different orgs. For that, you have to have trust in the other org that you weren't a part of. So, you need to quickly build strong relationships in that org and uh have some reason for them to trust you and and make sure that those folks are very much part of your leadership group or or or whatever.

</details>

第三点是，你要立刻拿下一场共同的胜利。不应该再分什么Athelas那边还是community这边。什么是我们大家一起做成的、能让大家觉得“好，这就是一场共同的胜利”的事？关于“为什么这次合并是个好主意”的叙事，从第一天起就必须非常明确、非常有意为之。

<details><summary>Original English</summary>

The third is you want to immediately get one collective win. It should stop being like, you know, the Atlassian one or community one. Like what is something we all did together and we're like, okay, yeah, this is a collective win. That storytelling of like why this merger was a good idea needs to be very, very explicit and intentional from day one.

</details>

最后再说一点。大家都知道合并一定会有人员变动，会有冗余岗位，会有各种各样的问题。我们学到的一个经验是，这些决定要尽可能透明、尽可能迅速地做出来，这样每个人才能赶紧回到工作当中。

<details><summary>Original English</summary>

I'll say one last thing. Everyone knows with mergers, there are going to be changes in headcount, right? Not there will be redundancies, there will be blah, blah. One learning for us is you want to make those as transparently and as quickly as possible so that everyone can get back to work.

</details>

### 医疗AI的采购周期与语音agent

>> 你之前提到，医院系统会有一些想买东西的窗口期，有点像是他们在推着你走，而不是反过来。或者说基本是他们决定什么时候想买东西。在ChatGPT发布之后，有哪些不同的东西呢？听起来AI病历记录是第一个真正的大热点，语音agent可能紧随其后。那这两者之后呢？

<details><summary>Original English</summary>

>> You mentioned earlier that there's these like windows where like the hospital systems like want to buy something, um and they kind of like push you, maybe not the other way around. Or I guess they decide basically like when they want to buy something. What were those different things like after the, you know, the ChatGPT launch, I guess? So there was AI scribe sounds like the first really big thing. Um voice agents maybe like directly after that. Like what what what about after those two?

</details>

>> 大的采购周期就像你说的，一直是环境病历记录。现在大家对呼叫中心肯定也很感兴趣。

<details><summary>Original English</summary>

>> The big buying cycles have been like you said, ambient scribing. There's definitely a an interest right now in call centers.

</details>

>> 因为语音agent大概在一年半以前才开始变好用。

<details><summary>Original English</summary>

>> Cuz like voice agents were like they weren't good until maybe, I don't know, a year and a half ago.

</details>

>> 是的，是的。所以现在大家也意识到了，它们已经足够好，可以真正承担很多这类工作了。所以

<details><summary>Original English</summary>

>> Yeah, yeah, yeah. And so now people have picked up on they're good enough to actually do a lot of this work. So

</details>

>> 是的。而且特别是在医疗行业，因为受到监管，你不能随便说……那你们为语音agent构建了哪些独特的功能？

<details><summary>Original English</summary>

>> Yeah. And especially like in healthcare because it's like regulated, you can't say like like what what unique things did you guys have to build for voice agents?

</details>

>> 哦，有很多。从医保资格核验，到对接他们的核心记录系统，到理解如何处理医疗对话，再到应对排班的复杂性，方方面面都有。有很多非常贴合具体领域的问题需要解决，但技术已经到位了。

<details><summary>Original English</summary>

>> Oh, there's a lot. Everything from the eligibility to working with their system of record to understanding how to handle healthcare conversations to working with the scheduling complexities. There is very, very domain specific things you have to figure out, but um the technology is there.

</details>

>> 好的，明白。

<details><summary>Original English</summary>

>> Yeah. Yeah, okay.

</details>

>> 所以语音agent

<details><summary>Original English</summary>

>> So um voice agents

</details>

>> 大概在18个月前达到了那个水平。

<details><summary>Original English</summary>

>> Got there about 18 months ago.

</details>

>> 是的，是的。而且我觉得现在的周期——虽然医疗行业一切都会滞后——大概就在过去六个月左右。另一个大热点是AI原生计费。现在我们看到了非常明确的需求，因为每个计费部门的CEO都在问他们：“AI不是应该让你们的效率大幅提升吗？这到底怎么回事？”所以围绕AI原生计费正在形成一个采购周期，这对我们来说非常令人兴奋。

<details><summary>Original English</summary>

>> Yeah, yeah. And I would say the the cycle now like everything is delayed in healthcare, but the cycle is around around the last six months. I [gasps] would say the the other big thing is AI native AI native billing. And now there's there we're seeing clear demand for that because every billing department is being asked by their their CEO like, hey, isn't AI supposed to make you guys way more productive? Like what's going on? And so there's a buying cycle around AI native billing, uh which is which is really exciting for us.

</details>

另外，围绕转诊管理也有一个很大的采购周期。转诊管理就是大家平时要处理传真之类的东西，怎么把它们变成系统里的潜在客户并完成预约。这有点像呼叫中心产品的一部分，但又稍微偏旁边一点。是的，这些就是目前正在发生的一些大型采购周期。

<details><summary>Original English</summary>

Um and there's a big buying cycle around um referral management. Referral management is like people are dealing with faxes and things like that. How do you turn those into leads in your system and and get those scheduled? That's kind of part of the call center product, but a little adjacent to it. Yeah, [gasps] those are some of the big buying cycles happening right now.

</details>

>> 从我之前看过的一些对Tanay的采访听起来，如果说你们正试图成为医疗行业的Microsoft，你觉得这个说法公允吗？

<details><summary>Original English</summary>

>> It sounds like to me from like some of the interviews that I saw with Tanay that you guys, would you say is a fair characterization that you're trying to become like the Microsoft of healthcare?

</details>

>> 我把它叫做医疗行业的Apple。

<details><summary>Original English</summary>

>> I call it the Apple of healthcare.

</details>

>> 好吧。

<details><summary>Original English</summary>

>> Okay. [laughter]

</details>

>> 不过是的，我们

<details><summary>Original English</summary>

>> But uh yeah, we

</details>

>> 因为你们正在把所有这些单点解决方案打包到一起，然后成为基本上所有事情的核心平台。

<details><summary>Original English</summary>

>> Cuz like you're trying to bundle all these like point solutions together and then you become that like central platform for basically everything.

</details>

>> 我们确实想成为核心平台。我们想提供一种一体化、连贯的体验，成为一个值得信赖的合作伙伴，满足你大部分的AI转型需求。这就是我们正在做的事情。而且我觉得这个游戏有很多种玩法。有些人只是想着去蹭眼下最酷的一波浪潮。比如，你可能会觉得呼叫中心正有一波很酷的浪潮，那我就做一家很酷的呼叫中心公司。但问题在于，你最终还是得想明白自己的第二幕和第三幕是什么。而我们正在把所有这些工作都做起来，成为承载这一切的基础底座。

<details><summary>Original English</summary>

>> We are trying to be the central platform. We are trying to provide one integrated cohesive experience and one trusted party that you can work with for most of your AI transformation needs. So that is very much what we're doing. And yeah, I think the there are many different ways to to play this game. Some people are just going on like let me ride the coolest wave happening right now. So for instance, you might say that there's a cool wave happening in call center. I'm just going to be a cool call center company. The problem that happens is the you eventually have to figure out your second act and your third act, right? And um we're trying to do all that work and be the foundation where all these things can live.

</details>

### General Catalyst收购Summa Health

>> General Catalyst拥有Summa Health，他们在俄亥俄州拥有这家医疗系统。

<details><summary>Original English</summary>

>> General Catalyst owns Suma Health, right? So they own this like healthcare system in Ohio.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 你们在那里有开展什么业务吗？

<details><summary>Original English</summary>

>> Are you guys doing any work there?

</details>

>> 有的。他们所有的环境文档记录都是通过我们做的，我觉得还有一部分医疗编码也是通过我们做的。我们在那里提供了好几种不同的服务。

<details><summary>Original English</summary>

>> We are. All their ambient documentation happens through us. Um I think some amount of coding happens through us. So we provide a variety of different services there.

</details>

>> 那件事未来的战略是什么？因为显然，一家VC机构拥有一家医疗系统并不常见。我猜你们双方肯定会在更多方面展开合作，不止于此。

<details><summary>Original English</summary>

>> What's the future strategy of of that? Because obviously like, you know, it's not normal for a VC firm to own a healthcare system. I'm assuming there's going to be some something that you guys do together more than that.

</details>

>> 是的，我想说，很难找到一家愿意承担风险的医疗系统。从它们的运作本质来看，它们倾向于在采购周期的后期才入场，或者只想尝试经过验证的东西。它们不一定有那么大的野心去尝试前沿技术。

<details><summary>Original English</summary>

>> Yeah, I mean, I would say it's rare to find a health system that wants to take risks, right? These are by nature of how they operate, people that that want to be late to buying cycles or or want to try vetted things. They're not necessarily ambitious in trying cutting edge things.

</details>

Summa Health最令人兴奋的地方在于，它是一个拥抱变革、希望站在技术前沿的系统。所以你得到的是一种极佳的潜在合作关系：一边是抱着正确意图、想打造新东西的公司，另一边是一家非常真实的、处于主流中间位置的医院，它愿意尝试新事物，愿意改变，也愿意快速适应。这真的是一种非常好的合作关系，我们期待看到这种“快速从产品开发走向实地应用并不断迭代”的良性循环能衍生出更多成果。

<details><summary>Original English</summary>

What's very exciting about Suma Health is it's a system that's embracing change and wants to be at the frontier of technology. And so what you have is is a great potential partnership for hopefully companies with the right intent who want to build new things and a very real middle of the road hospital that is trying to trying out new things and wants to change and wants to adapt quickly. So that's a really, really nice partnership and we expect to see a lot more develop out of that out of that relationship of this really need cycle of going from product building to in the field quickly and iterating.

</details>

>> 有意思。那你们在Suma能做哪些在其他客户那里做不了的事情吗？

<details><summary>Original English</summary>

>> Interesting. Like are there are there things that you can do with Suma that you can't do with like your other customers?

</details>

>> 倒也没有什么特别具体的。只是他们愿意走得快一点。不过他们也面临着和其他许多系统一样的挑战，比如他们用的是Epic，与Epic集成可能会很痛苦；而且他们内部组织庞大，必须争取到各方的支持。但他们拥有带着明确使命的领导者：“听着，我们不只是一家普通的医院，我们是一家努力站在前沿的医院。”所以他们在拥抱先进技术这件事上要统一得多。

<details><summary>Original English</summary>

>> Um there's nothing in particular. It's just that they're willing to move a little faster. Um but, you know, they they have the same challenges that many other systems have, which is they're on Epic and integrating with Epic can be a pain and they have a big organization internally that you have to get buy off in. But they have leaders who are who have a mandate for listen, we're not just a standard hospital. We are a hospital that's trying to be at the frontier. So they're all much more aligned with with um being technology forward.

</details>

>> 你觉得收购这家医疗系统背后的战略是什么？为什么要买一家医疗系统？是因为基本上可以把他们当成一个实验室吗？

<details><summary>Original English</summary>

>> What would you say was the strategy behind like buying the system? Like why why buy a healthcare system? Is it because you can you know, use them as like a lab [gasps] basically?

</details>

>> 我不想用“实验室”这个词。实验室意味着可能会有失败的实验。在俄亥俄州那个地区提供关键医疗服务的医疗系统里，你可承受不起那种代价。

<details><summary>Original English</summary>

>> I I don't want to say the word lab. A lab is like there experiments that go badly. Like you can't really afford that in a healthcare system that's providing critical care in that in that region in Ohio.

</details>

背后的信念是这样的：作为一家医疗投资机构，或者医疗是你投资组合中的一块，你怎么证明自己是真正押上身家、利益相关的？典型的循环是，你必须说服这些医院去承担这个风险，但这只会增加摩擦和延迟。如果你真的相信“这东西能运作得好得多、高效得多，而且能给社会带来所有这些正外部性”，那就拿出真金白银来证明。买下一家医院连锁机构，做给大家看，然后把它树立成整个行业的榜样。

<details><summary>Original English</summary>

The um belief is this, right? How do you as a healthcare investment firm or healthcare being one of your portfolio, show that you have skin in the game? That where, you know, the typical cycle is like: you have to convince these hospitals to take this risk, and then that's just adding friction and delays to something that, if you truly believe, like, "Hey, this can be run way better, way more efficiently, and can have all these positive externalities to society," then put your money where your mouth is. You know, own a hospital chain and show us and then make that the example for the rest of the industry.

</details>

所以这就是背后的战略。而且我觉得你在各处都能看到这种做法。我打个很直白的比方：Anthropic在内部大量使用自己的编程模型，还不断写博客说“我们的开发者效率在过去6个月里提升了10倍”。现在大家就都觉得：“哦，看来我们也该这么做了。”重点在于，你需要有人站在前沿，承担一些经过计算的风险，为其他人指明道路。这不会是你常见的学术医疗中心，因为它们的基因里就不是爱冒险的机构。所以General Catalyst努力去开创这个模式，这真的很酷。

<details><summary>Original English</summary>

So, um, that's the strategy there, and I think it you see that everywhere which is like, you know, I'll give a very blunt analogy: but like, Anthropic uses their own coding models heavily internally and and consistently writes blog posts saying, "Hey, our developer productivity has ...I" think their their stat was like 10 Xed over the last 6 months. And now everyone's like, oh like I I guess we should be doing that too. Like point being like you need someone who's at the frontier, who's taking a few calculated risks and showing the pathway for everyone else. That's not going to be your standard academic medical centers because they're not by DNA risk-taking entities, right? So General Catalyst has has tried to make that that category happen, which is really cool.

</details>

>> 你觉得这种趋势会在其他VC机构里延续下去吗？比如收购类似的东西。我猜这主要在受监管行业里才重要，比如医疗，金融领域我不知道能怎么搞，但

<details><summary>Original English</summary>

>> Do you think that that trend is going to continue with like other VC firms like acquiring stuff like that? Um I guess it would it would matter mostly in like regulated industries, healthcare, maybe like I don't know what you would do with finance, but

</details>

>> 它会扩展到其他VC机构吗？

<details><summary>Original English</summary>

>> Will it expand into other VC firms?

</details>

>> 对，你觉得这个趋势会继续下去吗？

<details><summary>Original English</summary>

>> Do you think this this trend will continue, yeah?

</details>

>> 我不确定。我觉得第一，你必须在医疗领域有非常长期的眼光，而且要把它作为核心重点，因为它在你的损益表上占的分量很重。而大多数VC机构都想保持轻资产。他们只想做那种

<details><summary>Original English</summary>

>> I'm not sure. I think one, you have to be like really long-term in healthcare and have it be a huge focus because it is a big item on your P&L, right? And most most VC firms want to be asset light. They want to just do like

</details>

>> 是的，我不想去运营一家医疗系统。

<details><summary>Original English</summary>

>> Yeah. I don't want to operate a healthcare system.

</details>

>> 是啊，这太庞大了，从政治挑战到资产负债表挑战，什么都有。你必须非常坚定地看好医疗行业，并且真正相信它，才会想参与这个游戏。第二，你必须在这方面有非常深厚的专业知识。你得懂怎么运营一家医疗系统，怎么收购一家，以及所有的变革管理。所以我认为目前并不是每家VC机构都对医疗行业有那么大的兴趣。有很多机构想来试水，但我觉得当大家看到技术能在医疗行业产生多大影响时，你会看到越来越多人对类似的模式感兴趣。

<details><summary>Original English</summary>

>> I don't want Yeah, it's it's a huge it's it's everything from a political challenge to a a balance sheet challenge, all those things. You have to be really long on healthcare and have a real belief in it to want to play in this game. And two, you have to have a lot of expertise in it. You have to understand how to run a healthcare system, how do you acquire one, all change management. So I don't think every uh VC firm right now is that interested in healthcare yet. There's a lot that are interested in playing in it, but I think when people see how much impact technology can have in healthcare, you'll see more and more people interested in similar models.

</details>

>> 他们收购这家医疗系统的时候

<details><summary>Original English</summary>

>> When they acquired this this healthcare system

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 是空降了自己的领导层进去，还是基本保持原样没动？

<details><summary>Original English</summary>

>> did they install their own leaders in there or they just kind of left it be?

</details>

>> 我觉得是两者结合。他们确实引入了一些外部领导者，但今天Suma里的很多人还是来自Suma原有的领导体系。

<details><summary>Original English</summary>

>> I think it's a combination. They did bring in some external leaders, but a lot of who's in Suma today are people within the Suma uh existing leadership chain.

</details>

>> 这说得通。毕竟你得住在那里，而且

<details><summary>Original English</summary>

>> That makes sense. You know, you have to live there and

</details>

>> 对，不仅如此。如果我突然往你所在的乡村医院派去一群McKinsey顾问，然后说：“好了，现在这些人要告诉你们该怎么做了。”你肯定会觉得：“拜托，他们根本没有利益绑定在里面。”

<details><summary>Original English</summary>

>> Yeah, it's not just that. It's like if suddenly I send in a bunch of, like, I don't know, McKinsey consultants to your, uh, rural hospital and say, like, "All right, these guys are going to now tell you what to do," you're going to be like, "Man, they have no skin in this game."

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 他们不会住在这个社区里。他们

<details><summary>Original English</summary>

>> They're not going to live in this community. They

</details>

>> 也不知道我们代表的是谁，所以你在一定程度上必须和现有的领导层合作。

<details><summary>Original English</summary>

>> don't know who we represent, so you have to work with the existing leadership, right? To some extent.

</details>

### 未来18个月的预测与EHR平台竞争

>> 我们时间差不多了，但我想问你——我们刚才聊了过去几年医疗行业的采购周期是什么样的。你预测未来大概18个月的采购周期会是什么？还有你对整个市场有什么预测？

<details><summary>Original English</summary>

>> So yeah, we're running close on time, but I wanted to ask you um so we talked about like what are the, you know, what have been the buying cycles in in healthcare over the last few years? What do you predict will be those buying cycles maybe going over the next like 18 months? And then maybe just like what predictions you have about the market in general?

</details>

>> 最大的采购周期将会回到平台本身，也就是EHR。我相信采购周期先是发生在这些单点解决方案上，但就像你说的，最终它们会回归平台，因为大家会意识到：“我管不了这么多零散的单点解决方案，我需要对整个系统有更多的控制力，才能获得我期望的AI全部价值。”所以EHR将会迎来一个非常重要的时刻，而且我们已经看到对我们EHR的需求正在非常非常迅速地增长。

<details><summary>Original English</summary>

>> Yeah. I mean, the biggest buying cycle will be on the platform itself, the EHR. Eventually, like, my belief is the buying cycles happen in these point solutions. Like, like you said, they're going to return to the platform because people are going to realize, like, "I can't manage this much random, like, point solutions," and, and I need more control over my entire system to have, like, the full value I expect from AI. So EHRs will have a big, big moment and we're already seeing a ton of demand for our EHR that's been growing really, really um quickly.

</details>

我预计的第二件事是营收周期这个概念。营收周期的时代终于来了，现在已经出现了足够成熟的计费工具，能把计费人员的效率提升10倍。围绕这一点，我们肯定看到了一波非常棒的采购周期。

<details><summary>Original English</summary>

[gasps] Second thing I expect is like this revenue cycle idea. The time for revenue cycle is finally here around billing tools that are sophisticated enough to improve your biller productivity by 10x. Um that we're definitely seeing a a like an awesome buying cycle around.

</details>

第三件我完全预料到的事情是，这些工具将开始更多地关注业务优化，而不仅仅是业务效率。我的意思是增长。比如怎么帮诊所实现增长？怎么帮它们做好我们平时习以为常的获客、留存之类的所有事情？这些都会被纳入核心记录系统里，那将会是市场一个非常令人兴奋的去向。

<details><summary>Original English</summary>

Third thing I I fully expect is these tools will will start thinking becoming much more about business optimization, not just business efficiency. And what I mean by that is growth. Like how do you help practices grow? How do you help them with everything we take for granted around lead generation, retention, all that kind of things. Those will all be encompassed in the system of record and uh that'll be an exciting place for the market to go.

</details>

>> 你觉得大家都在争夺的那个终极奖杯，基本上就是和Epic竞争吗？

<details><summary>Original English</summary>

>> Would you say that is kind of the trophy that everyone is going after is basically competing with Epic?

</details>

>> 我觉得Epic只是市场上的一个EHR，而且他们实际上专注于市场中非常特定的那一部分，也就是学术医疗中心和大型医院。他们并不专注于全国范围内的所有门诊机构。所以说到挑战Epic，我觉得目前叠加在Epic之上的那一类公司，最终肯定得和Epic竞争。Epic一点也不希望它们留在那里。Epic把它们视为直接威胁，肯定会拼命反击。所以我们拭目以待。不过就像我说的，大概有50%的市场并没有用Epic，他们用的是那些旧的EHR。我觉得在未来几年里，他们全都会切换过来，希望是切换到我们的EHR。

<details><summary>Original English</summary>

>> I think Epic is one EHR in the market and they they actually focus on a very specific part of the market, which is academic medical centers and big hospitals. They don't focus on all the outpatients that happen in the in the country. So going after Epic, I think the I think the the the class of companies that are sitting on top of Epic right now, they will have to eventually compete with Epic. Epic has no interest in them being there. Um Epic sees them as a direct threat and, you know, they're going to fight them tooth and nail. So, we'll see what happens there. Like I said, there's like 50% of the market that's not on Epic. That's on old EHRs that are sitting around. I think those will all switch over to hopefully our EHR over the next uh over the next couple years.

</details>

>> 太好了。我还想最后问你一个问题。显然，软件工程发生了很大变化

<details><summary>Original English</summary>

>> Cool. Awesome. Well, I actually wanted to ask you one more question. Obviously, like software engineering has changed a lot

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 在过去几年里。你们的团队有什么变化吗？

<details><summary>Original English</summary>

>> like over the last few years. Um how have your teams changed?

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Uh-huh.

</details>

>> 或者说整个工程组织总体上发生了怎样的变化？

<details><summary>Original English</summary>

>> And maybe just like how is the engineering organization changed overall?

</details>

>> 显然，现在写软件、构建越来越复杂的软件模块的速度快多了。我们的变化在于，现在在动手开发之前，我们会在设计上花多得多的时间，包括产品设计和技术设计。为什么呢？因为现在不仅更容易把东西做出来，也更容易更快地朝错误的方向做。

<details><summary>Original English</summary>

>> Obviously, it's it's way faster to write write software and and build now more and more complicated uh pieces of software. The way we've changed is we spend a lot more time on design, both on the product design side and the technical design side before we build now. Why is that? Because it's not just that it's easier to build, it's easier to build in the wrong direction way, way faster.

</details>

所以我可以给你分享一个心智模型。我觉得一直是Elon在说这个“管理的向量理论”的概念：你作为管理者的工作，是确保所有的向量都指向同一个方向。这个问题本身没有变，但现在有了AI之后，所有的向量都变得大得多——也就是说，你可以以更快、更激进的方式朝着一个可能完全错误的方向狂奔。因此，坏决策的代价也大幅飙升了。所以我们很大一部分精力都放在：如何确保我们的规划和设计足够好，好到一旦我们选定一个方向，它就是正确的方向，然后我们就能快速执行。这是第一点。我们在这上面花的时间比以前多得多。

<details><summary>Original English</summary>

So, I'll I'll I'll give you this this um mental model, which is I think it was Elon who always says like there's this concept of a vector theory of management where your job as management is to make sure all the vectors are pointed in the same direction. That problem hasn't changed, but now what's happened is all the vectors have gotten way bigger with AI, which is you can run in a direction which might be the totally wrong direction way faster and way more aggressively. So, the cost of bad decisions has also gone way, way up. And so, a lot of our focus has been can we make sure our planning and designing is so good that when we choose to go in a direction, it's the right direction and we execute quickly on it. That's number one. Um we we do spend a lot, lot more time there than than we previously used to.

</details>

我想说AI改变我们工作方式的第二个方面是，我们现在对要做的产品投入有了高得多的确定性，因为原型制作的质量太好了，大家可以直接体验产品。以前经常是“好吧，我们来做几个小MVP看看效果”。现在其实可以跳过很大一部分MVP阶段，因为MVP一天就能做出来。所以你可以推动确定性高得多的产品押注。这是第二个变化。

<details><summary>Original English</summary>

The second way in which I would say um AI has changed the way we work is we now have much more certainty in the kinds of product investments we're making just because the quality of prototyping is so good, people can experience the product. So, it's earlier it used to be a lot of like, okay, let's build these quick little MVPs and let's see what happens. Now, actually you can skip a lot of the MVP phase because the MVPs are built in like one day, right? And so, you have much more high [gasps] confidence product bets that you can you can drive in. That's the second way it's changed.

</details>

第三个变化其实是大家正在承担更偏通才型的角色。如果你是前端工程师，你也能更多地参与设计系统，更多地参与后端开发。这些角色现在几乎是刻意变得更模糊了，我们期望你对多个领域都感兴趣，而不是只死磕一件事、凡事都要和五个人协调。这些就是我们发生的一些变化。

<details><summary>Original English</summary>

Um the third way it's changed for us actually is people are taking on more generalist style roles where if you're a front end engineer, you do get to play more in design system. You do get to play more in back end and those those roles are are almost purposely fuzzier now and we expect that that you're interested in multiple areas. You're not just deeply, deeply focused on one thing and you need to coordinate with five people, etc. Um [gasps] so those are some of the ways we've changed.

</details>

### 前线部署工程师的角色与价值

>> 我还想聊聊前线部署工程。

<details><summary>Original English</summary>

>> I want to also talk about forward deployed engineering.

</details>

>> 嗯。

<details><summary>Original English</summary>

>> Yeah.

</details>

>> 所以你们有前线部署团队吗？

<details><summary>Original English</summary>

>> So you guys have a forward deployed team?

</details>

>> 有的。

<details><summary>Original English</summary>

>> We do.

</details>

>> 那是什么时候开始的？

<details><summary>Original English</summary>

>> When did that become a thing?

</details>

>> 我们做这件事已经有一段时间了，至少有三年了。

<details><summary>Original English</summary>

>> It We've been doing it for a while. We've been doing it for at least like three years.

</details>

>> 好的，大概就在合并前后。

<details><summary>Original English</summary>

>> Okay. So around this merger time.

</details>

>> 是的，是的。我们可能比那时候还要早就开始做了。

<details><summary>Original English</summary>

>> Yeah, yeah, yeah. We were we were probably doing it earlier than that, yeah.

</details>

>> 为什么呢？

<details><summary>Original English</summary>

>> Yeah. Why?

</details>

>> 这个国家所有大型医疗系统的CEO都在告诉内部员工：“AI已经来了。”每个McKinsey分析师或者《Wall Street Journal》上的每篇文章都说，我的业务效率应该大幅提升。于是他们就告诉手下的人：“去想办法吧，让我们用AI实现效率提升。”

<details><summary>Original English</summary>

>> Okay, [gasps] the big, big health systems in this country, all their CEOs are telling the internal staff being like, AI is here. Every [gasps] um I don't know, McKinsey analyst coming to me or everything in the Wall Street Journal says I should be being a way more efficient business and they're telling their folks, figure it out. Let's get AI to make uh make productivity gains happen.

</details>

而下一级的管理者就会觉得：“我现在不知道该怎么办。”他们手里有现有的旧平台解决方案，但那些东西并没有给他们带来什么惊人的效率提升。如果你看过Apollo的那张图表就会知道，虽然投入了大量资金，但对于非科技行业的公司来说，S&P层面的实际收益其实并没有什么起色。这就是所有人都在面临的问题。

<details><summary>Original English</summary>

And that next level of leaders is like, I don't know what to do right now. Like they have their existing old platform solutions. Those things aren't really giving them crazy productivity gains. Like if you've seen that Apollo chart where Apollo showed that yeah, there's there's a ton of money being spent, but actual S&P gains in terms of like uh companies not in the tech industry haven't really moved, right? So that that's the problem everyone's dealing with.

</details>

所以你不能直接跑去跟他们说：“我有这个产品，能给你带来AI效率提升。”他们太复杂了，没法这么搞。你必须走进去说：“来，我们一起理解你的问题集。我们来看看AI在哪些地方说得通，以及最终如何扩大规模，让它在你们组织里被越来越广泛地接受。”所以前线部署工程的存在就是为了解决那个问题：如何把客户“我需要AI和效率提升”但缺乏明确产品方向的意图，转化成落地的东西——他们不知道具体该在哪个产品里用上AI，正在寻求这方面的帮助。

<details><summary>Original English</summary>

And so you can't just go to them and be like, I have this product that's going to give you AI productivity. That's they're way too complicated for that. You have to go in and say like, hey, let's understand your problem set together. Let's figure out where AI makes sense and how to eventually grow this to have it be more and more accepted within your org. So [gasps] forward deployed engineering is is there to solve that problem of how do you translate consumer intent, which is I need, you know, AI and productivity gains without clear product direction of I don't know exactly what product I should be using this in and I'm looking for some assistance on that.

</details>

>> 他们的招聘方式和团队里的普通工程师差不多吗？还是招聘上有什么区别？

<details><summary>Original English</summary>

>> Are they hired in a similar manner to like the regular engineers on the team or like what's the difference in hiring?

</details>

>> 我们寻找的特质稍微有点不同。我们找的是明显更面向客户、更有创业精神的人，因为从很多方面来看，他们是在面对一个非常开放式的问题。我们找的是在通才能力上特别强、而且擅长协作的人。

<details><summary>Original English</summary>

>> Yeah, I mean, we the the things we look for are slightly different. We look for people who are obviously much more customer facing, a lot more entrepreneurial because they are in many ways going into a very open-ended problem. We are looking for people who are particularly strong at being these generalists and who are good at collaborating.

</details>

最后一点是，我们找的是能够把短期思维和中长期思维结合起来的人，有点像创始人那样。因为如果我们做的只是给各家公司做酷炫的定制化解决方案，那不是一门生意，那只是一家咨询公司。所以你必须有这样的人，他们能够思考：怎么把这些东西通用化沉淀回去？我们怎么反哺平台，好让每一次新的前线部署合作都变得更高效？

<details><summary>Original English</summary>

And then the last thing is, we're looking for people who can marry short-term thinking with medium to long-term thinking, kind of like a a founder might; which is, if all we do is build like cool custom solutions for companies, like that's not a business, that's a consulting shop. So you have to have people who are able to think about how do you how does that generalize back? How do we contribute back to the platform so that every new forward deployed engagement becomes more efficient?

</details>

>> 是啊，我不知道你有没有看过Decagon的CEO Jesse发的那篇帖子。他在帖子里基本上就是说：“你的前线部署工程师的工作，应该是找到那些你必须为客户做的定制化东西，然后想办法把它通用化沉淀到平台里；否则你就只是一家咨询公司，而你并不想变成那样。”

<details><summary>Original English</summary>

>> Yeah. I don't know if you saw this post from uh I think it was Jesse uh Decagon, like the CEO of Decagon. Yeah, he wrote this like post where he was basically like, "The job of your forward deployed engineer should be to basically find these like uh these custom things that you have to build for your customers and figure out how to generalize it into the, into the platform; otherwise, you are just consulting business and you don't want to be that."

</details>

>> 是的，是的。如果你去问老一代的Palantir员工，他们也有非常相似的心智模型。这就是为什么你看Palantir最后做出来的东西：他们构建了自己的一套数据仓库系统，构建了自己类似Retool的应用搭建工具。这些就是他们当年为了把构建应用的过程通用化而做的事情。现在他们好像还有自己的AI应用搭建工具之类的。

<details><summary>Original English</summary>

>> Yeah, yeah. I I think there was a similar uh if you talk to like the old Palantir guys, they also had a very similar mental model and that's why if you look at what Palantir ended up building, they built their own like basically data warehouse system. They built their own version of like retool, like an app builder. And these were the things that they did to generalize the process of building apps back then. Now they have like I think their own like AI app builder kind of thing.

</details>

所以对我们来说稍微有点不同。我们做的不是超级通用的软件，而是专注于医疗行业的软件。所以我们需要思考的是：我们要构建哪些深度专业化的模块，这样我们就能把它们连接起来，做好适配医疗工作流的恰当集成。

<details><summary>Original English</summary>

So yeah, it's like for us, it's it's a little [snorts] different. We're not building super generalized software. We're building software focused on healthcare. So what are those modules of deep specialization that we need to build so that we can just connect them together and build a a proper integration to fit into healthcare workflows.

</details>

>> 你觉得这是一个临时性的角色吗？是不是只是一阵风？

<details><summary>Original English</summary>

>> Do you think this is like a temporary role? Um like it's it's just a fad?

</details>

>> 不，不，完全不是。每一次重大的技术转型周期，都会出现这样的领域：客户想弄明白怎么利用这项新技术，但还没有明确的产品能帮他们用起来。云时代就是这样，那就是Palantir存在的意义。

<details><summary>Original English</summary>

>> No, no, not at all. I mean, every like big technology transformation cycle will have areas where customers are trying to figure out how do I utilize this without having clear products that utilize them. That happened in the cloud era. That's what Palantir was all about.

</details>

就像大家都说大数据会改变企业，于是每个人都买了Databricks以及Snowflake等数据仓库公司的订阅。然后他们发现：“好了，我把所有数据都放在这里了，但除了收到这些公司开出的天价账单之外，我什么也没得到。”我觉得Palantir做得很聪明的一点就是：“好吧，光把数据放在一个地方是不够的。我们来在上面构建应用，覆盖整个生命周期。”而且他们确实成功了。

<details><summary>Original English</summary>

Like everyone said, big data is supposed to transform the enterprise and everyone bought like a a subscription to like data bricks and whatever the other warehouse companies are, like Snowflake. And then they were like, all right, I have all this data sitting and I'm getting absolutely nothing out of it but a giant bill to these guys. And I think one of the smart things Palantir did is like, okay, okay, like it's not about just holding data in one place. It's actually like let's build applications on top of it and let's cover that full life cycle. And and you know, they succeeded on that.

</details>

在AI领域也会有非常类似的情况，在agent领域也会有，10年后不管出现什么新技术，也还是会有。这种把技术浪潮转化为真实商业价值的需求，短期内是不会消失的。

<details><summary>Original English</summary>

There's going to be a very similar thing on on in the AI space. There'll be one for the agent space. There'll be whatever comes next in 10 years. This like need to translate technology waves into real business value. It's not going to go away anytime soon.

</details>

>> 太好了。我这边的时间就这些，谢谢你。

<details><summary>Original English</summary>

>> Cool. Well, that's all the time that I had. Thank you.

</details>

>> 不客气，谢谢你的邀请。

<details><summary>Original English</summary>

>> Yeah, you're welcome. Thanks for having me.

</details>

>> 太棒了。

<details><summary>Original English</summary>

>> Awesome. [music]

</details>