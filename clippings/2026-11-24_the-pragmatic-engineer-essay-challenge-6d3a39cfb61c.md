---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge
web_feed:
  articleId: cmxn97owq0007xvye0xk0wj4k
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge
  sourceUrl: https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge
speaker: The Pragmatic Engineer
title: The Pragmatic Engineer 征文挑战赛：分类获奖作品（第一部分）
original_title: 'The Pragmatic Engineer Essay Challenge: Category Winners (Part 1)'
date: '2026-11-24'
summary: 本文介绍了 The Pragmatic Engineer 举办的征文比赛获奖作品，聚焦于 AI 编程模型（如 Opus 4.5、GPT-5.2）如何彻底改变软件开发实践。文章通过三个类别的获奖者摘录展示了 AI 对软件工程的影响：在大型团队中，代码审查机制崩溃，工程师角色向“机器操作员”转变，管理者需重新参与编码；在独立开发者和小团队中，AI 使得单人开发效率提升数十倍，能够以极快速度构建和迭代产品；在反思层面，尽管代码生成变得廉价，但工程师仍需掌握系统理解、产品思维和判断力以掌控软件质量。
area: tech-engineering
category: ai-application
tags:
  - ai-coding
  - software-engineering
  - developer-productivity
  - agentic-workflow
  - tech-trends
people:
  - Gergely Orosz
  - Jessica Salmon
  - Ivan Klaric
  - Neil Kakkar
  - Anton Zaides
  - David Veszelovszki
  - Jacob Bartlett
companies_orgs:
  - The Pragmatic Engineer
  - HoneyBook
  - PostHog
  - Devolutions
  - Treatwell
  - XEO360
  - Sphere
  - Pulumi
  - Frontmark
  - Coralogix
  - Homie
  - Cmdr
  - Sourcegraph
  - Heartbeat
  - Blend Supply
  - Drippa
  - Block
  - Uber
  - Pinterest
  - smAily
  - Granola
  - Coverflex
  - Substack
  - F-Secure
  - Hive Helsinki
  - Imprint
  - Hinge
  - Productboard
  - Quizlet
  - Stellic
  - Grover
  - Infracost
  - Sightly
  - Resend
  - Mux
products_models:
  - Opus 4.5
  - GPT-5.2
  - Claude
  - Claude Code
  - Eve
  - Vercel
  - Cmdr
  - Prvw
  - mtp-rs
  - smb2
  - gitstrata
  - Bencher
  - Stridefly
  - BattlerLegacyTCG
  - Wrot
  - Meeting Bar
  - Coverflex
  - Substack
  - Fable 5
  - GPT-5.3
  - GPT-5.4
  - GPT-5.5
  - Opus 4.6
  - Opus 4.7
  - Opus 4.8
  - GPT-5.6 Sol
  - Opus 5
  - GPT-6 Astra
  - Fable 5.1
  - Opus 5.5
  - Hive Helsinki
  - F-Secure
  - Imprint
  - Hinge
  - Productboard
  - Quizlet
  - Stellic
  - Grover
  - Infracost
  - Sightly
  - Resend
  - Mux
  - Antigravity
  - GitHub Copilot
  - Jira
  - Figma
  - Lovable
  - Google AI Studio
  - Claude Design
  - Oh My Pi
  - Flutter
  - Elixir
  - Codas
  - Markdown
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

AI 如何改变我们构建软件的方式？本文摘录了近期征文比赛三个分类获奖者的文章，并附带其他 40 篇来自软件工程师和专家的文章链接。

<details><summary>Original English</summary>

How is AI changing the way we build software? Excerpts from three category winners of our recent essay contest, with links to 40 more by software engineers and experts

</details>

为了纪念 The Pragmatic Engineer 在九月迎来的[五岁生日](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-five-years)，我[发起](https://blog.pragmaticengineer.com/how-software-engineering-is-changing-an-essay-challenge/)了一场征文比赛，主题是自从编程能力空前强大的 AI 模型出现以来，软件构建方式发生了怎样的变化。工程师们分享了自己的经验和观察，而我们最喜欢的参赛作品——Neil Kakkar 的《[How software engineering changed: a tale of two eras](https://newsletter.pragmaticengineer.com/p/how-software-engineering-is-changing)》——获得了 10,000 美元的大奖。

<details><summary>Original English</summary>

To mark The Pragmatic Engineer’s [fifth birthday](https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-five-years) in September, I [launched](https://blog.pragmaticengineer.com/how-software-engineering-is-changing-an-essay-challenge/) an essay competition on the theme of how things have changed in building software since the emergence of AI models that are better than ever at coding. Engineers shared their experiences and observations, and a $10,000 grand cash prize for our favorite entry went to ‘[How software engineering changed: a tale of two eras](https://newsletter.pragmaticengineer.com/p/how-software-engineering-is-changing)’ by Neil Kakkar.

</details>

此外还有六位分类获奖者，每人获得了 2,500 美元奖金。在这篇文章中，我们很高兴分享其中三个分类的获奖者和入围者的文章摘录，同时还附上了另外 40 篇文章的链接。这些来自一线工程师和工程负责人的文章，以详尽的实战经验打动了我们，内容坦诚直率、原汁原味。感谢所有参赛者，并祝贺各位获奖者。

<details><summary>Original English</summary>

There were also six category winners who each won $2,500 in prizes, and in this article we’re happy to share excerpts from the winners and runners-up in three of those categories, also linking to 40 more articles. These essays by hands-on engineers and engineering leaders impressed us with their details of hard-earned experience, and are refreshingly honest and raw. Thanks to everyone who entered the competition and congratulations to the winners.

</details>

今天，我们来看看三个不同领域的文章：

<details><summary>Original English</summary>

Today, we check out essays on three different areas:

</details>

当 AI 编写所有代码时会发生什么？自 Opus 4.5 发布以来的十二个月里，初创公司和中型科技公司的工程实践发生了怎样的剧变。获奖作品是 Anton Zaides 的《[An engineering manager’s crazy year](https://www.manager.dev/newsletter/an-engineering-manager-s-crazy-year)》。

<details><summary>Original English</summary>

What happens when AI writes all the code? How engineering practices have dramatically changed at startups and mid-sized tech companies in the twelve months since Opus 4.5 was released. The winner is ‘[An engineering manager’s crazy year](https://www.manager.dev/newsletter/an-engineering-manager-s-crazy-year)’ by Anton Zaides.

</details>

独立开发者的故事。转型为“AI 原生”的一人公司和副业项目，如何更快、更高质量地构建更多产品。获奖文章是 David Veszelovszki 的《[I’m a 100x engineer now!](https://veszelovszki.com/a/tpe/)》。

<details><summary>Original English</summary>

Stories from solo builders. How one-person businesses and side projects that turn “AI-native” are building more, faster, and with higher quality. The winning essay is ‘[I’m a 100x engineer now!](https://veszelovszki.com/a/tpe/)’ by David Veszelovszki.

</details>

对 AI 的反思。这一变化对我们人类工程师意味着什么？这些发人深省的思考得出结论：虽然 agent 可以（而且确实在！）编写代码，但工程师仍需理解代码，才能掌控系统并塑造它们。获奖作品是 Jacob Bartlett 的《[The new core skills: agentic engineering at Granola](https://blog.jacobstechtavern.com/p/the-new-core-skills)》。

<details><summary>Original English</summary>

Reflections on AI. What does this change mean for us human engineers? Thoughtful reflections which conclude that while agents can (and do!) write the code, engineers need to understand it to stay in control of systems and shape them. The winning piece is ‘[The new core skills: agentic engineering at Granola](https://blog.jacobstechtavern.com/p/the-new-core-skills)’ by Jacob Bartlett.

</details>

## 1. 当 AI 编写所有代码时会发生什么？（1. What happens when AI writes all the code?）

在 2025 年底，科技界的许多人都看到 AI 的编程能力随着 Opus 4.5 和 GPT-5.2 大幅提升，这些模型突然变得足够强大，能够可靠地编写大部分代码——而且很快就几乎能编写所有代码。今年一月，我曾问道：[当 AI 编写几乎所有代码时，软件工程会变成什么样？](https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what)

<details><summary>Original English</summary>

At the end of 2025, many of us in tech saw AI’s coding capability dramatically improve with Opus 4.5 and GPT-5.2, and the models suddenly become good enough to reliably write most of the code – and soon, almost all of it. In January, I asked: [when AI writes almost all the code, what happens to software engineering?](https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what)

</details>

这一类别的所有参赛作品都涵盖了 AI 生成代码带来的新挑战，以及许多科技公司的实践是如何调整适应的。许多作者通过 PR 速率、回滚率、构建时间等数据，对比了“之前”和“之后”的情况。

<details><summary>Original English</summary>

All the entries in this category covered the new challenges of AI generating the code, and how practices at many tech companies have adapted. Many writers compare a “before” and “after” with data on PR rates, revert rates, build times, and more.

</details>

### 获奖作品：《An engineering manager’s crazy year》（Winner: ‘An engineering manager’s crazy year’）

摘编自 HoneyBook 工程经理、[manager.dev](https://manager.dev/) 作者 [Anton Zaides](https://open.substack.com/users/121956618-anton-zaides?utm_source=mentions) 的[文章](https://www.manager.dev/newsletter/an-engineering-manager-s-crazy-year)：

<details><summary>Original English</summary>

Edited excerpt from [the essay](https://www.manager.dev/newsletter/an-engineering-manager-s-crazy-year) by [Anton Zaides](https://open.substack.com/users/121956618-anton-zaides?utm_source=mentions) author of [manager.dev](https://manager.dev/), Engineering Manager at HoneyBook:

</details>

“现在是 2026 年 6 月，窗外阳光明媚，我坐在电脑前，看着我们团队那位优秀的设计师提的一个一万行代码的 PR，内心崩溃到想死。

<details><summary>Original English</summary>

“It’s June 2026; a nice, sunny day outside when I sit at my computer, looking at a 10k-line PR opened by my team’s great designer, and I want to die inside.

</details>

这不是模拟稿，也不是原型；而是他想合并到生产环境的代码。里面不仅充斥着各种凑合的方案（更别提那些堪称犯罪级别的 useEffect 滥用），在原本该调用后端接口的地方还放了假数据。我到底是怎么走到这一步的？让我们先倒带一下。

<details><summary>Original English</summary>

It’s not a mock or a prototype; it’s code he wants to merge into production. Not only is it full of hacky solutions (not even talking about criminal useEffect abuses), it also has dummy data where backend calls were supposed to be. How the hell did I get here? Let’s back up a bit.

</details>

我于 2025 年 10 月加入 HoneyBook 担任工程经理。这是一家创立 13 年的初创公司（融资约 5 亿美元），为企业主提供管理平台（类似于 CRM + 合同 + 行政管理等）。我加入后负责带领一个由七名经验丰富的工程师组成的现有团队，负责企业支出管理、贷款等金融产品。

<details><summary>Original English</summary>

I joined HoneyBook as an Engineering Manager in October 2025. It’s a 13-year-old startup (raised ~$500M), a management platform for business owners (think CRM+contracts+admin, etc.). I joined to lead an existing team of seven experienced engineers responsible for the financial products like managing business expenses, loans, etc.

</details>

过去这一年简直像坐过山车，我们在短短几个月内就从经典工程模式转向了纯粹的 vibe coding，最终在这家成熟的公司里启动了一个真正的从零到一的项目。

<details><summary>Original English</summary>

This past year has been a crazy ride, going in just a few months from classic engineering to pure vibe coding, ending with the launch of a real zero-to-one initiative at an established company.

</details>

#### 代码审查的崩溃（Code review collapse）

我们将工作拆分为三个代码仓库：共享的 ai-workflows 代码库、我们自己的后端仓库，以及一个名为 atlas-vibe 的薄前端层。每个仓库的代码审查方式都不同：

<details><summary>Original English</summary>

We split our work into three repositories: the shared ai-workflows codebase, our own backend repo, and a thin frontend layer called atlas-vibe. Each had a different code review approach:

</details>

在 AI-workflows 中，每个 PR 都会经过至少两人的彻底审查，其中包括编写代码的工程师本人。

<details><summary>Original English</summary>

In AI-workflows, every PR was thoroughly reviewed by at least two people including the engineer who wrote the code.

</details>

在 atlas-vibe 中，几乎没有 PR。我们在前端进行 vibe code，慢慢改进仓库里的 skill，稍微减少了一点低质量代码的数量。

<details><summary>Original English</summary>

In atlas-vibe, there were barely any PRs. We vibe code on the frontend, slowly improving the skills in our repo, and reducing the amount of substandard code a bit.

</details>

在后端仓库中，我们的代码审查是可选的。这个情况就很有意思了。

<details><summary>Original English</summary>

In the backend repo, we had optional code reviews. That’s an interesting one.

</details>

慢慢地，干脆不请求审查变得越来越诱人。开发完一个功能就能立刻上线到生产环境，这种感觉让人上瘾。脑子里不用再挂着一个未完结的事项。

<details><summary>Original English</summary>

Slowly, it became more and more tempting to just not ask for reviews. It’s addicting to just develop a feature and immediately have it in production. There’s no need to have an open end in your brain.

</details>

但即便如此，在那个阶段我也不接受‘我不知道，是 Claude 写的’这种做法。哪怕你不找别人审查，阅读并理解代码依然是你的责任。你不能让 Claude 来做决定并‘主导’这项工作。

<details><summary>Original English</summary>

But still, at that stage I didn’t accept an ‘I don’t know, Claude wrote it’ approach. Even if you don’t request a review from someone, it’s still your responsibility to read and understand it. You can’t let Claude make the decisions and ‘drive’ the work.

</details>

产出疯狂增长：

<details><summary>Original English</summary>

Output rose like crazy:

</details>

[![](https://substackcdn.com/image/fetch/$s_!lQL4!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7a284082-a3cc-44ff-b8dd-9bf6b397934b_1448x994.png)](https://substackcdn.com/image/fetch/$s_!lQL4!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7a284082-a3cc-44ff-b8dd-9bf6b397934b_1448x994.png)

来源：[Weave](https://weaveos.com/)

<details><summary>Original English</summary>

Source: [Weave](https://weaveos.com/)

</details>

我花了一段时间才明白，代码审查阶段其实包含着很大的同伴压力。当你把代码提交给别人时，你会觉得自己有责任把代码理解得更透彻，而且没人喜欢收到一大堆 PR 评论（高级工程师尤其讨厌）。但当你知道没人会审查时，自己在理解代码上偷工减料也就容易多了。

<details><summary>Original English</summary>

It took me a while to understand that the code review stage contains a lot of peer pressure. When you submit your code to someone, you feel responsible for understanding it better, and nobody likes getting tons of PR comments (senior engineers, least of all). But when you know that nobody will review it, it’s much easier to cut corners in your own understanding too.

</details>

于是，在短短几个月内，我们从两个人审查并理解代码，一路滑坡到了零个人！

<details><summary>Original English</summary>

So, in the span of a couple of months, we dropped from two people reviewing and understanding the code, to zero!

</details>

[![](https://substackcdn.com/image/fetch/$s_!nbv5!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F710bc15b-efad-4643-bb7d-fd4748f219ff_1672x941.png)](https://substackcdn.com/image/fetch/$s_!nbv5!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F710bc15b-efad-4643-bb7d-fd4748f219ff_1672x941.png)

结果完全不出所料：代码库漏洞百出，充满了重复代码和次优模式。

<details><summary>Original English</summary>

The result was what you’d expect: a buggy codebase full of duplications and non-optimal patterns.

</details>

#### 亲力亲为的工程经理（同时不放弃管人这一面）（Hands-on engineering managers (without giving up on the people side)）

从去年十月到今年三月，我平均每周提一个 PR。现在，每周超过 20 个。但更重要的是，这些 PR 的性质发生了变化：在三月到六月期间，主要是些小事情和边缘功能，但从那以后，我自己也承担了一些更重要的工作，而且还在不断增加：

<details><summary>Original English</summary>

From last October until March this year, I averaged one PR a week. Currently, it’s 20+. But more importantly, the nature of those PRs has changed: in March-June, it was mainly small things and side features, but since then I’ve taken on some more serious work myself, and it keeps increasing:

</details>

[![](https://substackcdn.com/image/fetch/$s_!cMRX!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcef20ed5-6a76-4ef0-92a1-eb8066406481_2048x736.png)](https://substackcdn.com/image/fetch/$s_!cMRX!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcef20ed5-6a76-4ef0-92a1-eb8066406481_2048x736.png)

按专家级工程师标准化工作单位计算的产出。一直在上升。来源：[Weave](https://weaveos.com/)

<details><summary>Original English</summary>

Output as normalized units of work for an expert engineer. It’s been going up. Source: [Weave](https://weaveos.com/)

</details>

我知道很多人反感要求工程经理重新亲自动手写代码，我也非常理解：我认为人们比以往任何时候都更需要我们，而整天写代码的工程经理通常管理效率要低得多。

<details><summary>Original English</summary>

I know there’s a lot of hate for the demand to go back to being hands-on from EMs, and I really understand it: I believe that people need us more than ever, and EMs who code all day are usually much less effective managers.

</details>

五月份我们开始做 MyCo 时，我觉得我必须亲身理解我们的新工作流是什么样的，以及有哪些可以改进的地方。我认为站在局外几乎不可能做到这一点。比如，我和我的工程师就质量下降问题发生了一场争论，如果我不亲自看看产出，就无法真正参与讨论，也无法亲身体验新流程的优势和局限。

<details><summary>Original English</summary>

In May, when we started to work on MyCo, I felt I just had to understand what our new flow looked like, and what we can improve. I believe it’s almost impossible to do this from the outside. For example, a debate with my engineer about our reduced quality in which I couldn’t participate properly without seeing the output myself, and I experienced both the advantages and limitations of the new flow.

</details>

随着我们的职业发生变化，我认为要想成为一名优秀的工程经理，除了亲自参与构建活动之外，绝对没有别的办法。

<details><summary>Original English</summary>

As our careers change, I believe that to be a good EM there is absolutely no other way than to join the building activity.

</details>

我坚信今天我已经找到了适合自己的平衡点。我摆脱了大量繁琐的工作，作为经理，我觉得自己依然一如既往地“在场”，但现在我的动手工作生产力提高了 10 倍。周二和周四我在家办公，没有会议，一天就能发布多个大型功能。我还能把并行会话数量从修一些小 bug 时的 2 到 3 个，提升到了 6 到 8 个左右。”

<details><summary>Original English</summary>

I strongly believe that today, I have found a balance that works for me. I got rid of a lot of tedious work, and I feel as “present” as a manager as always, but now 10x more productive in my hands-on work. On Tuesdays and Thursdays I work from home and there are no meetings, and I’m able to release multiple big features a day. I was able to ramp up my parallel sessions to around 6-8, from 2-3 to fix some bugs along the way.”

</details>

[阅读 Anton 的全文](https://www.manager.dev/newsletter/an-engineering-manager-s-crazy-year)，了解非工程师是如何开始交付生产代码的，为什么团队放弃了自研的 agentic 方案转而使用 Vercel 的 [Eve](https://vercel.com/eve)，以及 Anton 对 AI 构建未来的看法。

<details><summary>Original English</summary>

[Read the full essay](https://www.manager.dev/newsletter/an-engineering-manager-s-crazy-year) by Anton, where he gets into how non-engineers started to ship production code, why the team ditched their home-grown agentic solution for [Eve](https://vercel.com/eve) by Vercel, and what Anton thinks about the future of building with AI

</details>

[阅读全文](https://www.manager.dev/newsletter/an-engineering-manager-s-crazy-year)

<details><summary>Original English</summary>

[Read the full essay](https://www.manager.dev/newsletter/an-engineering-manager-s-crazy-year)

</details>

### 入围作品（Runner-ups）

我们非常喜欢这一类别下的另外五篇入围文章，它们探讨了 AI 出现“之前”和“之后”的变化，以及它如何改变了软件工程：

<details><summary>Original English</summary>

We really enjoyed these five runner-up essays in this category about the “before” and “after” of AI and how it has changed software engineering:

</details>

#### 软件工程师正在变成需要自己造工具的“机械师”：（Software engineers are becoming “machinists” who need to build their own tools:）

PostHog 工程师 Paul D’Ambra 在他的文章中提出了[一个有趣的观点](https://pauldambra.dev/2026/10/machinists-not-tailors.html)：

<details><summary>Original English</summary>

PostHog engineer Paul D’Ambra makes [an interesting point](https://pauldambra.dev/2026/10/machinists-not-tailors.html) in his essay:

</details>

> “软件工程师正在变成 AI 工程师吗？不，我们正在变成软件机械师。用（越来越）便宜、充足的机器制造软件取代手工软件。与手工制作每一件衣物的裁缝不同，机械师负责制造工具、抽检样本，然后大批量生产。
> 两个预测：
> 持续集成和代码审查接下来会发生变化
> 我们将为自己的车间制造工具
> 好吧，对于那些开发安全关键系统，或者容易引发事故的高性能系统的人来说，变化相对较小。但我们大多数人现在的工作已经不同了。像定制裁缝式的软件工程师那样逐行细看代码，已经不再足够。现在，我们是软件机械师。”

<details><summary>Original English</summary>

> “Software engineers are turning into AI Engineers? No, we are turning into software machinists. Replacing handmade software with (increasingly) cheap, plentiful, machine-made software. Unlike tailors who handcraft each item, machinists build tooling and inspect samples and then produce in large numbers.
> Two predictions:
> continuous integration and review will change next
> we make tools for our workshop
> Okay, things have changed less for folks working on systems with critical safety requirements, or high performance systems where it is easy to cause an incident. But the majority of us now have a different job. It is no longer sufficient to pore over every line of code, following the practices of bespoke tailored software engineers. Now, we are software machinists.”

</details>

[阅读全文](https://pauldambra.dev/2026/10/machinists-not-tailors.html)，了解 PostHog 构建的工具（如深度审查 agent）的详细信息，以及关于 CI 即将迎来变革的进一步预测。

<details><summary>Original English</summary>

[Read the full essay](https://pauldambra.dev/2026/10/machinists-not-tailors.html) for details on tooling PostHog built like their deep review agents, and further predictions on change coming to CI.

</details>

#### 学习如何享受与 AI 协作（Learning how to enjoy working with AI）

Kira Howe 是分析公司 Seeq 的 Staff Engineer，她的经历引起了我们许多人的共鸣。用[她自己的话](https://kirahowe.com/2026/oct/20/enjoying-software-engineering-in-the-age-of-ai)来说：

<details><summary>Original English</summary>

Kira Howe is a Staff Engineer at analytics company Seeq and has been in a situation many of us can relate to. In [her own words](https://kirahowe.com/2026/oct/20/enjoying-software-engineering-in-the-age-of-ai):

</details>

> “今年早些时候的某个时候，我意识到自己不再像以前那样享受工作了。我承认，在早期我是那种对 ChatGPT 非常不以为然的软件从业者，当时我觉得围绕 LLM 的炒作和兴奋简直让人难以忍受。
> 一旦这些工具显然已经成为我工作方式中不可或缺的一部分且不会消失，我就决定要么接受以 AI 为中心的命运并学会好好使用它们，要么离开这个行业。我逐渐相信，作为一名软件工程师却抵制 AI 工具和应用的日益普及，是徒劳的，只会让自己痛苦。”

<details><summary>Original English</summary>

> “At some point earlier this year, I realized I was not enjoying work the way I used to. I will admit that I was one of those software people who was very unimpressed by ChatGPT in the early days, and I found the hype and excitement around LLMs really insufferable back then.
> Once it became obvious that these tools were becoming essential to how I work and not going anywhere, I decided I had to either accept my AI-centric fate and learn how to use them well, or leave the industry. I’ve come to believe that being a software engineer but resisting the increasing spread of AI tooling and applications is futile, and a recipe for misery.”

</details>

[阅读全文](https://kirahowe.com/2026/oct/20/enjoying-software-engineering-in-the-age-of-ai)——标题为《Enjoying software engineering in the age of AI》——了解 Kira 是如何转变为乐于与 AI 协作的，以及她所在公司的 CI、可观测性和工具实践发生了怎样的变化。

<details><summary>Original English</summary>

[Read the full essay](https://kirahowe.com/2026/oct/20/enjoying-software-engineering-in-the-age-of-ai) – titled ‘Enjoying software engineering in the age of AI’ – for details on how Kira came around to feeling good about working with AI, and how practices at her company for CI, observability, and tooling changed.

</details>

#### 自筹资金公司转型为 AI 原生（Bootstrapped company becomes AI-native）

Marc-André Moreau 是 Devolutions 的 CTO，这是一家拥有 250 名员工的加拿大自筹资金公司，开发远程桌面管理和 IT 运维软件。他[写道](https://devolutions.net/blog/development-evolutions-at-devolutions/)：

<details><summary>Original English</summary>

Marc-André Moreau is CTO at Devolutions, a bootstrapped Canadian company of 250 people that builds remote desktop management and IT operations software. He [writes](https://devolutions.net/blog/development-evolutions-at-devolutions/):

</details>

> “2025 年 10 月。Claude Sonnet 4.5 刚刚发布，Devolutions 的每个人都在接受 Mindstone 提供的 AI 培训。CEO 传达的信息很明确：我们正在采取一切必要措施使公司成为 AI 原生公司。不想成为这个新‘Devolutions 2.0’一部分的员工可以获得自愿离职补偿包。留下来的人需要全力以赴，和我们一起 All-in AI。以下是 Devolutions 发生的深刻转变的故事，以及一项原定需要三年的大型迁移是如何在短短一年内完成的。”

<details><summary>Original English</summary>

> “October 2025. Claude Sonnet 4.5 has just come out, and everyone at Devolutions is going through AI training from Mindstone. The message from the CEO is clear: we are taking all the necessary steps to make the company AI-native. Employees are offered a voluntary departure package if they don’t want to be a part of this new “Devolutions 2.0”. Those who stay need to be committed and go all-in on AI with the rest of us. Here is the story of the profound shift that happened at Devolutions, and how a major migration originally estimated at three years was completed in just one.”

</details>

[![](https://substackcdn.com/image/fetch/$s_!Vs6-!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3121bb60-b65d-4b5b-a44d-d0fe3e8d92f4_624x364.png)](https://substackcdn.com/image/fetch/$s_!Vs6-!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3121bb60-b65d-4b5b-a44d-d0fe3e8d92f4_624x364.png)

一项原本每个平台应该需要约 3 年的迁移工作，在 Windows 和 Linux 平台上不到一年就完成了。其他平台看起来也很有希望。

<details><summary>Original English</summary>

A migration that should have taken ~3 years, per platform, was completed in less than one for Windows and Linux. Other platforms look promising

</details>

[阅读全文](https://devolutions.net/blog/development-evolutions-at-devolutions/)，了解一个包含 1,500 个界面的复杂应用的数据细节、最终产出 60 个实用 skill 的内部黑客松，以及公司的 AI 支出如何增长到每年 200 万美元。

<details><summary>Original English</summary>

[Read the full essay](https://devolutions.net/blog/development-evolutions-at-devolutions/) for data-driven details of a complex application with 1,500 screens, the internal hackathon that ended up producing 60 useful skills, and how the company’s AI spending grew to $2M per year.

</details>

#### AI 在 2026 年改变的十六件事（Sixteen things AI changed in 2026）

Carlo Beschi 是拥有 700 名员工的 Treatwell 的首席敏捷教练，他在文章中分享了一份关于 AI 在该公司带来的[种种变化](https://treatwell.engineering/the-heart-is-not-flat-39ac9a8ce036)的长清单：

<details><summary>Original English</summary>

Carlo Beschi is a Lead Agile Coach at Treatwell, which employs 700 staff, and he shared a long list of [what’s changed](https://treatwell.engineering/the-heart-is-not-flat-39ac9a8ce036) because of AI at the company in his essay:

</details>

偿还技术债：进行了更多的迁移和升级，而且进展非常顺利。

<details><summary>Original English</summary>

Paying off tech debt: Doing a lot more migrations and upgrades, and breezing through them.

</details>

原型设计：每个人都在做原型——不是用 Figma、Lovable 或 Google AI Studio，而是用 Claude Design。

<details><summary>Original English</summary>

Prototyping: everyone is prototyping – not with Figma, Lovable, or Google AI Studio, but with Claude Design

</details>

“80/20 法则”：也就是说 80% 的工作很容易单独用 AI 完成，但最后 20% 需要人来完成。

<details><summary>Original English</summary>

The “80/20 rule:” This says that 80% of the work is easy to get done alone with AI, but people are needed for the final 20%.

</details>

角色界限变得模糊：开发者开始涉足自己领域之外的工作，而产品经理也在写更多的代码。

<details><summary>Original English</summary>

Roles are blurring: devs are working outside of their domains and PMs are writing more code

</details>

哀悼手艺：许多工程师很难接受 AI 正在接管他们工作中最热爱的事情：编写精雕细琢的代码。

<details><summary>Original English</summary>

Mourning the craft: many engineers are having a hard time accepting that AI is taking over what they love in their job: writing well-crafted code

</details>

[阅读全文](https://treatwell.engineering/the-heart-is-not-flat-39ac9a8ce036)《The Earth is not flat》，了解全部 16 项变化。

<details><summary>Original English</summary>

[Read the full essay](https://treatwell.engineering/the-heart-is-not-flat-39ac9a8ce036), ‘The Earth is not flat’, for all 16 changes.

</details>

#### 写代码变便宜了，但其他一切都变难了（Writing code became cheaper, but everything else became harder）

全远程、8 人规模的 AI 可见性初创公司 XEO360 的 CTO Bruno Felix [写道](https://www.xeo360.com/blog/from-rowing-to-steering-one-year-of-ai-assisted-engineering)：

<details><summary>Original English</summary>

Bruno Felix, CTO at the fully remote, 8-person AI visibility startup XEO360 [writes](https://www.xeo360.com/blog/from-rowing-to-steering-one-year-of-ai-assisted-engineering):

</details>

> “过去一年是我职业生涯中最紧张激烈的时期之一。
> 我们正处于一个转型期，软件工程师的主要活动正在从‘划桨’（一次专注于一件事并写出好代码）转向‘掌舵’（管理多个工作流、全天切换上下文，并全程做出明智的判断）。
> 这在精神上非常消耗精力，有时还与我们多年来建立的技能甚至身份认同相冲突。”

<details><summary>Original English</summary>

> “The last year was one of the most intense periods of my career.
> We’re in a transition where the main activity of a software engineer is shifting from rowing (focusing on one thing at a time and producing good code) to steering (managing multiple workstreams, context switching all day, and exercising sound judgment throughout).
> That is mentally taxing, and at times at odds with the skills, and sometimes the identities, we’ve built over the years.”

</details>

[阅读全文](https://www.xeo360.com/blog/from-rowing-to-steering-one-year-of-ai-assisted-engineering)，查看大量关于提交量、CI 时间以及实践变化的数据。

<details><summary>Original English</summary>

[Read the full essay](https://www.xeo360.com/blog/from-rowing-to-steering-one-year-of-ai-assisted-engineering) for plenty of data on commit volume, CI time, and how practices changed.

</details>

### 特别提及（Shout outs）

以下是读者发来的其他一些文章，详细探讨了情况是如何变化的。

<details><summary>Original English</summary>

Below are some other essays sent in by readers that get into detail about how things have changed.

</details>

Sphere 创始工程师 David Nisenbaum 的《[Rebuilding our Deterministic Tax Engine for an AI Native World](https://www.getsphere.com/blog/tax-engine)》，讲述了公司如何用 agent 完成重建。

<details><summary>Original English</summary>

‘[Rebuilding our Deterministic Tax Engine for an AI Native World](https://www.getsphere.com/blog/tax-engine)’ by David Nisenbaum, Founding Engineer at Sphere, on how the company did it with agents.

</details>

Pulumi 首席软件工程师 Levi Blackstone 的《[A year of contrasts: how software engineering is changing at Pulumi](https://leviblackstone.com/writing/a-year-of-contrasts/)》。介绍了过去需要数月的功能如今几天就能交付的案例，以及构建系统和工程实践的变化。

<details><summary>Original English</summary>

‘[A year of contrasts: how software engineering is changing at Pulumi](https://leviblackstone.com/writing/a-year-of-contrasts/)’ by Levi Blackstone, Principal Software Engineer at Pulumi. Case studies of shipping features in days that used to take months, and how build systems and engineering practices have changed.

</details>

Frontmark 技术负责人兼软件架构师 Marcell Dietl 的《[Gradually, then suddenly: from “learn to code” to “coding is solved”… and back again](https://www.linkedin.com/pulse/gradually-suddenly-from-learn-code-coding-solved-back-marcell-dietl-hx3ce)》，探讨为什么非功能性需求仍然由人类决定，以及工程实践和招聘实践的变化。

<details><summary>Original English</summary>

‘[Gradually, then suddenly: from “learn to code” to “coding is solved”… and back again](https://www.linkedin.com/pulse/gradually-suddenly-from-learn-code-coding-solved-back-marcell-dietl-hx3ce)’ by Marcell Dietl, Tech Lead & Software Architect at Frontmark, on why non-functional requirements remain ones that humans make, and how engineering practices and hiring practices have changed.

</details>

工程经理 Ygor Cardoso 的《[What a small team with old code can do with AI (and what it can’t, yet)](https://medium.com/@theengineeringcriterion/what-a-small-team-with-old-code-can-do-with-ai-and-what-it-cant-yet-23a273537fb7)》，包含了一些关于非工程师开始贡献代码后给开发者带来的额外工作的有趣细节。

<details><summary>Original English</summary>

‘[What a small team with old code can do with AI (and what it can’t, yet)](https://medium.com/@theengineeringcriterion/what-a-small-team-with-old-code-can-do-with-ai-and-what-it-cant-yet-23a273537fb7)’ by engineering manager Ygor Cardoso, including interesting details on the extra work created for devs when non-engineers start to contribute code.

</details>

[Homie](https://www.homie.com/) 创始工程师 Abdul Osman 的《[AI transformed the work at Homie](https://abdulosman.com/writing/how-we-use-ai-at-work/)》，讲述他们如何在一年内三次重写后端、从 IDE 转向终端，以及开发者实践的变化。

<details><summary>Original English</summary>

[AI transformed the work at Homie](https://abdulosman.com/writing/how-we-use-ai-at-work/) by Abdul Osman, Founding Engineer at [Homie](https://www.homie.com/) on how they rewrote the backend three times in a year, the move from IDEs to terminals, and how developer practices changed.

</details>

《[The return of a software engineer](https://theknowledgeworker.substack.com/p/the-return-of-a-software-engineer?r=1v82o3&utm_campaign=post&utm_medium=web)》。Victor Zhang 在 2006 年学习了软件工程，后来转行做了金融。2024 年，他重返软件工程领域，在一家 50 人的公司用 ChatGPT 重拾 Python。他写道，2026 年“改变了一切”。

<details><summary>Original English</summary>

[The return of a software engineer](https://theknowledgeworker.substack.com/p/the-return-of-a-software-engineer?r=1v82o3&utm_campaign=post&utm_medium=web). Victor Zhang studied software engineering in 2006, then moved to work in finance. In 2024, he returned to software engineering at a 50-person company to freshen it up in Python, using ChatGPT. He writes that 2026 “changed everything.”

</details>

Coralogix 软件工程师 Krzysztof Maliszewski 的《[10x what?](https://kmaliszewski9.github.io/ai/2026/10/21/10x-what.html)》。这是对 Coralogix 40 名工程师的一项有趣调查——其中一半人承认自己对 agent 上瘾了！

<details><summary>Original English</summary>

[10x what?](https://kmaliszewski9.github.io/ai/2026/10/21/10x-what.html) by Krzysztof Maliszewski, Software Engineer at Coralogix. This is an interesting survey of 40 engineers at Coralogix – where half admit they’re addicted to agents!

</details>

[![](https://substackcdn.com/image/fetch/$s_!X7aX!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe1f1d788-2df5-4884-b733-c90d5bbe7b3b_1821x1568.png)](https://substackcdn.com/image/fetch/$s_!X7aX!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe1f1d788-2df5-4884-b733-c90d5bbe7b3b_1821x1568.png)

对 Coralogix 工程师的调查。查看 [Krzysztof Maliszewski 的全文](https://kmaliszewski9.github.io/ai/2026/10/21/10x-what.html)

<details><summary>Original English</summary>

Survey of Coralogix engineers. Check out the full essay [by Krzysztof Maliszewski](https://kmaliszewski9.github.io/ai/2026/10/21/10x-what.html)

</details>

## 2. 独立开发者与微型团队的文章（2. Essays by solo builders and tiny teams）

一些读者的故事让我们印象深刻：如今，借助 agent 的帮助，单个开发者或仅 2 到 4 人的团队也能走得很远，构建出前所未有雄心勃勃的软件。

<details><summary>Original English</summary>

We were impressed by some stories from readers about how far a single dev or a team of just 2–4 people can get these days, with agents helping them build software more ambitious than ever.

</details>

### 获奖作品：《I’m a 100x engineer now!》（Winner: ‘I’m a 100x engineer now!’）

摘编自 [David Veszelovszki 的文章](https://veszelovszki.com/a/tpe/)，他是 [Cmdr](https://getcmdr.com/)（“一款来自 2026 年的文件管理器，Total Commander 的精神续作”）的创作者，也是前 Sourcegraph 软件工程师。

<details><summary>Original English</summary>

Edited excerpt from [David Veszelovszki’s essay](https://veszelovszki.com/a/tpe/), the creator of [Cmdr](https://getcmdr.com/): ‘a file manager from 2026, the spiritual successor of Total Commander,’ and former Sourcegraph software engineer

</details>

[![](https://substackcdn.com/image/fetch/$s_!lBzr!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb9a24fa3-fed2-4c97-ae70-6d91c9d9c091_1600x1199.jpeg)](https://substackcdn.com/image/fetch/$s_!lBzr!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb9a24fa3-fed2-4c97-ae70-6d91c9d9c091_1600x1199.jpeg)

别停下：David 一边装修房子，一边让他的 agent 构建 Cmdr

<details><summary>Original English</summary>

Don’t stop rollin’: David works on his house while his agents build Cmdr

</details>

‘用了 30 多年传统方式写代码后，现在有了 AI，我非常兴奋，速度大约快了 100 倍！它改变了我的整个工作流，也改变了我的生活。在我写这篇文章的时候，我正在粉刷儿童房。Claude 帮我挑选了油漆，并计算了需要的用量。所有决定都是我做的，发生的一切都由我负责，而 Claude 负责调研并为我准备好决策方案。这正是我的工作方式。

<details><summary>Original English</summary>

‘After 30+ years of coding the old-fashioned way, I’m extremely enthusiastic and about 100x faster with AI! It has changed my entire workflow, and my life. While I’m writing this, I’m painting the kids’ room. Claude helped select the paint and calculate the amount I needed. I made all the decisions, I own everything that happened, while Claude did the research and prepared the decisions for me. That’s also exactly how I work.

</details>

今天，在我刷漆的时候，Claude 正在修 bug、开发功能并准备发布。我甚至在考虑找一份全职工作，因为我每天只需要花一个小时管理我目前的项目 [Cmdr](https://getcmdr.com/)，剩下的交给 agent 就行了。能活在这个时代真是太棒了！

<details><summary>Original English</summary>

Today, while I’m painting, Claude is fixing bugs, developing features, and preparing a release. I’m even considering getting a day job because I could run my current project, [Cmdr](https://getcmdr.com/), for an hour a day, with agents carrying the rest. What a time to be alive!

</details>

#### 速度！（Speed!）

用代码行数来描述复杂度远非完美指标，但它容易衡量，而且和复杂度似乎也算相关吧？所以我就在这里用它了。

<details><summary>Original English</summary>

Lines of code is far from a perfect metric to describe complexity but it’s easy to measure and it kinda correlates with complexity? So I’ll use it here.

</details>

Sourcegraph 主仓库的一个旧快照目前仍[可供查阅](https://github.com/sourcegraph/sourcegraph-public-snapshot)，所以我知道 2022–2025 年我在那里工作时，在提交代码的日子里，平均每天产出 194 行代码。那可是我用自己的手指头一行行敲出来的、挥汗如雨、经过审查、可以上生产的真实代码——好吧，还有 GitHub Copilot 的帮忙。而且这还是我的活跃工作日。所以，按日历日算，我的真实平均产出更接近每天 100 行代码。

<details><summary>Original English</summary>

An older snapshot of Sourcegraph’s main repo is still [available](https://github.com/sourcegraph/sourcegraph-public-snapshot) so I know that my average output on the days when I pushed code was 194 LoC/day between 2022–2025 when I worked there. That many sweaty, reviewed, production-ready code lines from my own little fingers—okay, with the help of GitHub Copilot. And these were my active workdays. So, my real average output was closer to 100 LoC per calendar day.

</details>

相比之下，我 10 个月前启动了 Cmdr，现在它已经有了 140 万行代码，外加 80 万行翻译、文档等内容。这是实打实的 140 万行代码，大部分是生产代码，其余是测试。平均算下来，包括周末在内，每天新增超过 4,500 行代码。过去 30 天呢？12,000 行。还在加速。就算打个 33% 的折扣来抵消 AI 的冗余代码，怎么着也比我只用 Copilot 时快了 60 倍吧？比不用 AI 时快了 80–100 倍。此外，我还在运营其他项目，包括 [Prvw](https://getprvw.com/)、[mtp-rs](https://github.com/vdavid/mtp-rs)、[smb2](https://github.com/vdavid/smb2) 和 [gitstrata](https://gitstrata.com/github.com/vdavid/gitstrata)。

<details><summary>Original English</summary>

In contrast, I started Cmdr 10 months ago, and it’s 1.4M LoC now, +800k lines of translations, docs, etc. It’s 1.4M lines of actual code, most of it production and the rest tests. That’s more than 4,500 LoC/day added on average, including weekends. Last 30 days? 12,000. It’s speeding up. Discount 33% to compensate for the AI bloat. Still, what, 60x faster than when I only used Copilot? And 80–100x faster than without AI. Plus, I run other projects too, including [Prvw](https://getprvw.com/), [mtp-rs](https://github.com/vdavid/mtp-rs), [smb2](https://github.com/vdavid/smb2), and [gitstrata](https://gitstrata.com/github.com/vdavid/gitstrata).

</details>

[![](https://substackcdn.com/image/fetch/$s_!2gfa!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa98f6c40-8a59-4290-8373-b7c827e01870_1536x784.png)](https://substackcdn.com/image/fetch/$s_!2gfa!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa98f6c40-8a59-4290-8373-b7c827e01870_1536x784.png)

构建 Cmdr 时的提交次数和使用的语言。[查看最新图表](https://gitstrata.com/github.com/vdavid/cmdr)

<details><summary>Original English</summary>

Number of commits and languages used when building Cmdr. [See the up-to-date graph](https://gitstrata.com/github.com/vdavid/cmdr)

</details>

不过如果你不喜欢代码行数这个指标，那也完全可以，所以我再补充几个：

<details><summary>Original English</summary>

But if you don’t like the LoC metric, that’s fair, so let me add:

</details>

10 个月内有 1,674 条[更新日志](https://getcmdr.com/changelog/)记录，每一条都交付了用户价值。从一二月的每月约 40 条增长到八十月的每月 230–350 条。

<details><summary>Original English</summary>

1,674 [changelog](https://getcmdr.com/changelog/) entries over 10 months, each delivering a piece of user value. Increased from ~40/month in Jan–Feb to 230–350/month by Aug–Oct.

</details>

12,003 次提交（平均每个工作日约 55 次，但从一月的每天约 15 次增长到十月的每天约 160 次，大约增长了 10 倍！）。

<details><summary>Original English</summary>

12,003 commits (avg. ~55/workday, but increased from ~15/workday in Jan to ~160/workday in Oct, so about 10x!).

</details>

至今已发布 67 个版本，每月 7–10 个，也就是大约每周 2 个。

<details><summary>Original English</summary>

67 releases so far, 7–10 a month, so ~2/week.

</details>

这些数据是不是太疯狂了？

<details><summary>Original English</summary>

That’s all pretty nuts, isn’t it?

</details>

我最近的工作方式一瞥：

<details><summary>Original English</summary>

A glimpse of how I work these days:

</details>

在终端里用 Claude Code 搭配 Opus 5.5 medium，只订了一个 20x Max 套餐

<details><summary>Original English</summary>

Claude Code with Opus 5.5 medium in a terminal, a single 20x Max plan

</details>

只写几行 prompt，没有 spec

<details><summary>Original English</summary>

Few-liner prompts and no specs

</details>

没有 skill

<details><summary>Original English</summary>

No skills

</details>

现在几乎没有规则文件

<details><summary>Original English</summary>

Almost no rule files now

</details>

不读 spec/计划，最后做人工 QA

<details><summary>Original English</summary>

No reading specs/plans. Manual QA at the end

</details>

没有代码审查

<details><summary>Original English</summary>

No code reviews

</details>

由 Claude 维护开发和生产基础设施

<details><summary>Original English</summary>

Claude-maintained dev&prod infra

</details>

产品层面掌握 100%，代码层面掌握 0%

<details><summary>Original English</summary>

Grasping 100% of the product level, 0% of the code level

</details>

#### Opus 5.5 登场：一打一打地修 bug（Enter Opus 5.5: Fixing bugs by the dozen）

10 月 1 日，我一次性给了 Claude 十几个 issue。过程是这样的：

<details><summary>Original English</summary>

On October 1, I gave Claude a dozen issues at once. It went like this:

</details>

我差不多是这么跟它说的：“嘿，我今天要刷墙。你能不能自己找 10 个小工单，用子 agent 去做了，最后合并并推送，确保 CI 通过。”Claude 几个小时就交付了并关闭了这些工单。

<details><summary>Original English</summary>

I told it pretty much: “Hey, I’m painting a room today. Could you find 10 smaller tickets to do on your own, with subagents, then merge and push it at the end, make CI happy.” Claude shipped it in a few hours and closed the tickets.

</details>

然后我说：“干得漂亮！请再接 10 个。”它用同样的方式交付了。

<details><summary>Original English</summary>

Then I said: “Nice work! Please take 10 more.” It was delivered the same way.

</details>

第三轮，它把 8–12 个 UI bug 归为一类拿给我看。我做了初步决定，它几个小时就搞定了。然后我们又以同样的方式进行了第四轮。

<details><summary>Original English</summary>

In the third round, it brought me 8–12 UI bugs as a single category. I made the initial decisions, and it knocked them off in a few hours. We then did a fourth round the same way.

</details>

在 2026 年 10 月 1 日，[我总共关闭了这 42 个 GitHub issue](https://github.com/vdavid/cmdr/issues?q=is:issue+state:closed+closed:2026-10-01)。

<details><summary>Original English</summary>

On 2026-10-01, [I closed these 42 GitHub issues](https://github.com/vdavid/cmdr/issues?q=is:issue+state:closed+closed:2026-10-01) total.

</details>

注：这些都是不直接面向用户的 bug 修复和功能开发。如果 issue 涉及 UI 文案，Claude 总会把新字符串拿回来给我看，我花五分钟编辑后再发布。

<details><summary>Original English</summary>

Note: this was all bug fixing and feature development that didn’t directly touch humans. When issues included UI copywriting, Claude always brought the new strings back to me and I took five minutes to edit them before shipping.

</details>

#### 为什么我这么快——而你可能不行（Why I work so fast – and you probably can’t）

我知道在多人组织里，作为单个工程师，你不可能在一个项目里每个工作日贡献一万行代码，因为你需要和别人协调。你需要稍微小心一点，让其他人了解你在做什么，建立对系统的共同心智模型，甚至可能需要做代码审查。作为独立工程师，我的优势在于我没有任何这些协调成本。

<details><summary>Original English</summary>

I know that at a multi-person org, you as a single engineer won’t contribute 10k lines of code per workday in a project because you need to coordinate with other people. You need to be somewhat careful, loop in some people on what you’re doing, build common mental models of the system, and maybe even review code. My advantage as a solo eng is that I don’t have any of that overhead.

</details>

AI 辅助编程的阴暗面是它[让睡觉变得相对昂贵](https://steve-yegge.medium.com/the-ai-vampire-eda6e4f07163)，而且对于热爱构建的人来说，以疯狂的速度构建东西可能会让人上瘾。照顾好自己。

<details><summary>Original English</summary>

The dark side of AI-assisted coding is that it [makes sleep relatively costly](https://steve-yegge.medium.com/the-ai-vampire-eda6e4f07163), and building at crazy speeds can be addictive for avid builders. Take care of yourself.

</details>

#### 高层次工作（High-level work）

最近，我更像是一个产品人和公司领导者，而不是软件工程师。当别人问我做什么工作时，我出于习惯还是会说“我写代码”，但我真的在写吗？

<details><summary>Original English</summary>

Lately, I’m much more of a product person and company leader than a software engineer. When I tell people what I do, I still say “I code” out of habit, but do I really?

</details>

嗯，我确实没在写了。Claude 负责写代码、调试、自动化流程、翻译。所有的脏活累活都是它干的。我把所有时间都投入到了战略、产品决策、营销和客服上。也就是说，去关心用户和产品。

<details><summary>Original English</summary>

Well, I don’t. Claude codes, debugs, automates processes, translates. It does all the dirty work. And I put all that time into strategy, product decisions, marketing, customer service. Which means caring about the user and the product.

</details>

我的目标是成为产品本身的专家。我了解应用的所有部分，清楚每个部分能做什么以及为什么这么设计。每一个按钮、每一个对话框。但我不了解代码。

<details><summary>Original English</summary>

I aim to be an expert on the product itself. I know all the parts of the app, I know exactly what each part can do and why. Every button, every dialog. But I don’t know the code.

</details>

[![](https://substackcdn.com/image/fetch/$s_!UBWA!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F13d0f3f6-ef59-48e8-9c7c-e76914e01d98_1600x1066.jpeg)](https://substackcdn.com/image/fetch/$s_!UBWA!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F13d0f3f6-ef59-48e8-9c7c-e76914e01d98_1600x1066.jpeg)

Cmdr 界面截图

<details><summary>Original English</summary>

Screenshot from the interface of Cmdr

</details>

我在粉刷房间的同时，花了两天时间构建了 S3 连接功能。5 万行代码，用七家服务商进行了全面测试。会根据当前标价显示传输费用。这多棒啊？

<details><summary>Original English</summary>

I built the S3 connect feature in two days while painting the room. 50k LoC, fully tested with seven providers. Displays transfer costs based on current list prices. How nice is that?

</details>

总的来说，我极其、极其高兴并感激自己能生在这个时代，能够使用这样的工具！这非常有成就感。能够把“100 倍工程师”的优势转化为用心和尊重来交付高质量的应用，这种感觉好到难以置信。只是要选择去睡觉也太难了。”

<details><summary>Original English</summary>

Overall, I’m extremely, extremely glad and thankful to be alive at this time and to be able to work with this tooling! It’s incredibly rewarding. It’s an unbelievably nice feeling that I can turn the “100x engineer” advantage into delivering quality apps with care and respect. It’s just hard to choose to sleep, too.”

</details>

[阅读 David 的全文](https://veszelovszki.com/a/tpe/)，他在文中深入探讨了自己如何使用自动化检查和架构制衡来让代码保持井然有序。

<details><summary>Original English</summary>

[Read the full essay](https://veszelovszki.com/a/tpe/) by David, where he gets into how he uses automated checks and balances architecture work to keep the code in order.

</details>

[阅读全文](https://veszelovszki.com/a/tpe/)

<details><summary>Original English</summary>

[Read the full eassay](https://veszelovszki.com/a/tpe/)

</details>

### 入围作品（Runner-ups）

以下是这一类别中我们都觉得非常引人入胜的两篇文章：

<details><summary>Original English</summary>

Below are two essays that we all found to be very engaging reads in this category:

</details>

#### 四人公司不再手写 PR（Four-person company with no more handwritten PRs）

付费在线社区运营平台 Heartbeat 的创始人讲述了他们这家月付费预订额超过 100 万美元的公司在 AI 方面的变化。Mayhul Arora [写道](https://mayhul.com/posts/state-of-engineering-2026/)：

<details><summary>Original English</summary>

The founder of Heartbeat, a platform for running paid online communities, recounted the AI-related change at his business which generates $1M+ in monthly paid bookings. Mayhul Arora [writes](https://mayhul.com/posts/state-of-engineering-2026/):

</details>

> “今年我们花了很多时间将开发环境和系统升级到 agent 时代。但我不清楚还有多少这类工作需要完成。
> 我觉得我们团队的未来很有可能是：2 到 3 个人维护核心 agent 工厂和软件平台，其余人则在那个基础上构建面向客户的功能。
> 维护核心 agent 工厂看起来像是优化核心原语，比如数据获取模式、CI、设计系统、定时 agent、开发环境等等。这是最容易用 agent 规模化的工作。
> 构建面向客户功能的，是那些能够常驻规划模式、并持续将宽泛定义的功能转化为具体技术实现的工程师。他们有耐心与 agent 一起迭代，有品味做出正确的权衡，也有智慧知道现有架构何时需要调整。”

<details><summary>Original English</summary>

> “We spent a lot of this year upgrading our development environment and systems to the agentic era. But it’s unclear to me how much of that work is left to be done.
> I think there’s a good chance that the future of our team looks like 2-3 people maintaining the core agentic factory and software platform, while everyone else builds customer-facing features on top of that foundation.
> Maintaining the core agentic factory looks like optimizing core primitives such as data fetching patterns, CI, the design system, scheduled agents, dev environments, etc. This is the work that’s easiest to scale up with agents.
> Building customer-facing features are the engineers that are able to live in planning mode and consistently translate loosely-specified features into concrete technical implementations. People that have the patience to iterate alongside agents, the taste to make the right tradeoffs and the wisdom to know when the existing architecture needs to adapt.”

</details>

[阅读全文](https://mayhul.com/posts/state-of-engineering-2026/)，了解更多关于开发工具、CI 瓶颈，以及为什么团队现在花在开会上的时间更多。

<details><summary>Original English</summary>

[Read the full essay](https://mayhul.com/posts/state-of-engineering-2026/) for more on dev tooling, CI bottlenecks, and why the team spends more time in meetings.

</details>

#### 一名开发者将传统 IT 部门变得 AI 原生（One developer turns trad IT department AI-native）

Joshua Warren 自 1999 年起就是一名软件开发者，他加入涂料制造商 Blend Supply，作为唯一的人类开发者来推进其开发流程的现代化。他[写道](https://joshuawarren.com/blog/how-software-engineering-is-changing/)：

<details><summary>Original English</summary>

Joshua Warren has been a software developer since 1999, and joined paint manufacturer Blend Supply to modernize its development process, as the only human developer. He [writes](https://joshuawarren.com/blog/how-software-engineering-is-changing/):

</details>

> “Blend Supply 是一家第三代家族企业，自 1946 年以来一直走在航空航天行业的前沿。理解 Blend 业务最简单的方式是——想想为从私人飞机到 737 客机和船只等各种交通工具定制调配涂料。
> Blend 以前依赖外包机构来构建和维护他们的网站，而我认为 agent 软件开发将会颠覆开发外包机构。
> Blend Supply 的领导层给了我一张白纸，这是一个难得的机会，让我从零开始构建任何我觉得必要的东西，[用 AI 原生的方法和工作流]帮助 Blend 在开发上超越竞争对手。”

<details><summary>Original English</summary>

> “Blend Supply is a third-generation family company that has been on the forefront of the aerospace industry since 1946. The easiest way to understand what Blend does - think custom-mixed paint for everything from private jets to 737s and boats.
> Blend previously relied on agencies to build and support their website, and I believe that agentic software development is going to disrupt development agencies.
> Blend Supply’s leadership has given me a blank slate, the rare opportunity to build from the ground up whatever I feel is necessary to help Blend out-develop their competition [with AI-native approaches and workflows].”

</details>

[阅读全文](https://joshuawarren.com/blog/how-software-engineering-is-changing/)，了解 Joshua 如何在一个“传统”公司内部基于 [Oh My Pi](https://github.com/can1357/oh-my-pi) 框架构建软件工厂、让 agent 参加与销售和客服人员的每周例会，以及将部署频率从每月一次提升到每天 50 次以上的精彩细节。

<details><summary>Original English</summary>

[Read the full essay](https://joshuawarren.com/blog/how-software-engineering-is-changing/) for fascinating details on how Joshua built a software factory inside of a ‘traditional’ company on top of the [Oh My Pi](https://github.com/can1357/oh-my-pi) harness, agents attending weekly status meetings with sales and customer support people, and deploying 50+ times per day versus once a month.

</details>

Joshua 的文章提醒我们，在 IT 长期被视为成本中心的“传统”行业中，正在发生巨大的颠覆。这个故事也表明开发外包机构可能遇到麻烦了：Blend Supply 用一名工程师取代了好几家外包机构，构建出了自己的软件工厂！

<details><summary>Original English</summary>

Joshua’s essay is a reminder that massive disruption is happening in “traditional” industries where IT has long been a cost center. This story also suggests that development agencies might be in trouble: Blend Supply replaced several agencies with a single engineer to build out their software factory!

</details>

### 特别提及（Shout outs）

以下是读者提交的其他一些我们觉得在某种程度上很有趣或很有启发的文章：

<details><summary>Original English</summary>

Below are some more entries from readers that we found interesting or inspiring in some way:

</details>

三人 AI 初创公司 [Drippa](https://drippa.ai/) 的 CEO Marius Maaland 撰写的《[何乐而不为驱动开发](https://drippa.ai/writing/sure-why-not-driven-development)》。该公司成立于今年一月，代码从一开始就完全由 AI 生成。

<details><summary>Original English</summary>

‘[Sure-why-not-driven-development](https://drippa.ai/writing/sure-why-not-driven-development)’ by Marius Maaland, CEO of three-person AI startup [Drippa](https://drippa.ai/). Founded in January this year, the code has always been fully AI-generated.

</details>

《[在 2026 年构建 Bencher：开源、自力更生与拥抱 agent](https://bencher.dev/learn/engineering/building-bencher-ai-agents-2026/)》。主任软件工程师 Everett Pompeii 利用晚上和周末时间构建了开源持续基准测试平台 [Bencher](https://bencher.dev/)。

<details><summary>Original English</summary>

‘[Building Bencher in 2026: open source, bootstrapped, and agent-pilled](https://bencher.dev/learn/engineering/building-bencher-ai-agents-2026/).’ Staff software engineer Everett Pompeii builds [Bencher](https://bencher.dev/), an open source continuous benchmarking platform on nights and weekends.

</details>

《[我不怀念写代码，我怀念的是构建](https://parentnode.substack.com/p/i-dont-miss-coding-i-missed-building)》。Leslie Nguyen 曾任 Block、Uber 和 Pinterest 的工程经理，她独自推出了个人理财应用 [Stridefly](https://stridefly.app/)。她记录了提交次数、测试数量以及一路走来学到的经验教训。

<details><summary>Original English</summary>

[I don’t miss coding. I missed building](https://parentnode.substack.com/p/i-dont-miss-coding-i-missed-building). Leslie Nguyen was formerly an engineering manager at Block, Uber, and Pinterest, and launched personal finance app [Stridefly](https://stridefly.app/) on her own. She documents the number of commits, tests, and lessons she’s learned along the way.

</details>

[![](https://substackcdn.com/image/fetch/$s_!RWA9!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F02e77c21-9a86-471f-af8b-0ae4a1817c47_1456x1016.png)](https://substackcdn.com/image/fetch/$s_!RWA9!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F02e77c21-9a86-471f-af8b-0ae4a1817c47_1456x1016.png)

Leslie Nguyen 独自一人，带着一支 agent 团队构建了 [Stridefly](https://stridefly.app/)

<details><summary>Original English</summary>

Leslie Nguyen built [Stridefly](https://stridefly.app/) by herself, and with a team of agents

</details>

更多值得提及的作品：

<details><summary>Original English</summary>

More shoutouts:

</details>

《[我就是瓶颈，我们都是](https://bluemind-software.ro/en/i-am-the-bottleneck-we-are/)》——作者 Bogdan Deaky，[Bluemind Software](https://bluemind-software.ro/en/) 创始人。Bogdan 一边在大学教书，一边和一名员工一起经营公司。他认为需求收集和验证软件输出是限制一个人构建能力的因素。

<details><summary>Original English</summary>

‘[I am the bottleneck. We are](https://bluemind-software.ro/en/i-am-the-bottleneck-we-are/)’ – by Bogdan Deaky, founder of [Bluemind Software](https://bluemind-software.ro/en/). Bogdan runs his business with a single employee while teaching at a university. He argues that requirements gathering and verifying software output are the limiting factors in what one person can build.

</details>

《[两年之变：AI 如何重塑小公司的软件工程](https://cucumbersome.net/two-years-of-change-how-ai-reshaped-software-engineering-at-a-small-company)》。Michal Gutowski 是 [smAily](https://www.smaily.ai/en) 的独立开发者，这是一家自力更生的远程公司，正在构建一款用于记录线下会议的应用。那里的所有代码都由 LLM 编写。

<details><summary>Original English</summary>

‘[Two years of change: how AI reshaped software engineering at a small company](https://cucumbersome.net/two-years-of-change-how-ai-reshaped-software-engineering-at-a-small-company).’ Michal Gutowski is the solo developer at [smAily](https://www.smaily.ai/en), a bootstrapped remote company building an app to record in-person meetings. LLMs write all the code there.

</details>

《[AI 时代的优秀产品工程](https://aniravi.com/posts/great-product-engineering-in-the-ai-era/)》。Anirudh Ravichandra 是房地产撮合平台 [GP-LP Match](https://gplpmatch.com/) 的联合创始人。这是一家五人组成的自力更生公司，其中有两名工程师。他在文中谈到了选择正确工具的重要性。

<details><summary>Original English</summary>

‘[Great product engineering in the AI era](https://aniravi.com/posts/great-product-engineering-in-the-ai-era/).’ Anirudh Ravichandra is cofounder of [GP-LP Match](https://gplpmatch.com/), a real estate matchmaker. It’s a bootstrapped company of five people with two engineers. He writes about the importance of choosing the right tools.

</details>

《[构建浏览器端大型多人在线（MMO）集换式卡牌游戏（TCG）：全靠一个人](https://battlerlegacytcg.com/blog/building_a_browser_mmo_tcg_alone)》，作者是 [BattlerLegacyTCG](https://battlerlegacytcg.com/) 的创作者 Elijah Lee。Elijah 去年年底辞职去开发这款游戏。他在后端使用了 Elixir——尽管在 AI 之前他从未用过它——并在这篇文章中梳理了技术栈和 agent 工作流。他坦诚地谈到了开发一款完整游戏的难度。

<details><summary>Original English</summary>

‘[Building an in-browser massively multiplayer (MMO) trading card game (TCG): and doing it all alone](https://battlerlegacytcg.com/blog/building_a_browser_mmo_tcg_alone)’ by Elijah Lee, creator of [BattlerLegacyTCG](https://battlerlegacytcg.com/). Elijah quit his job to build this game late last year. He used Elixir on the backend – despite never using it before AI – and in this essay, he goes through the tech stack, agent workflow. He’s honest on how hard it is to build a full-fledged game.

</details>

《[用概念艺术做工程](https://www.wrot.pub/1361f396f268469984f71bbe521215e7)》。内容工作室 [With Caer](https://www.withcaer.com/) 的创始人 Caer Mistral Sanders 解释了她作为独立创始人如何构建软件，包括她用来发布文章的写作工具 [Wrot](https://www.wrot.pub/)。这是一种很有趣的方法，创造了大量定制方案，甚至包括像 [Codas](https://www.codas.dev/) 这样的数据格式（类似于 Markdown）。

<details><summary>Original English</summary>

‘[Engineering with concept art](https://www.wrot.pub/1361f396f268469984f71bbe521215e7).’ Caer Mistral Sanders, founder of content studio [With Caer](https://www.withcaer.com/), explains how she builds software as a solo founder, including [Wrot](https://www.wrot.pub/), a writing tool he used to publish her essay. It’s a curious approach of creating lots of custom approaches and even data formats like [Codas](https://www.codas.dev/) (similar to Markdown).

</details>

《[我如何用氛围编程为我不会说话的孩子打造一款一流的沟通应用](https://extelligence.substack.com/p/how-software-is-changing)》。这是一个温馨的故事，作者是产品负责人兼父亲 Andrew Peterson，他在发现市面上的商业设备售价超过 1,700 美元且是为成年人设计之后，为自己的儿子开发了一款沟通应用。非常鼓舞人心！

<details><summary>Original English</summary>

‘[How I vibe coded a best-in-class communication app for my nonverbal child](https://extelligence.substack.com/p/how-software-is-changing).’ This is a sweet story by Product Owner and father Andrew Peterson who built a communication app for his son after finding that commercial devices cost $1,700+ and are made for adults. Inspiring!

</details>

[![](https://substackcdn.com/image/fetch/$s_!Q89m!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9222652e-bdab-4955-8e0f-d74c649199f7_1752x1516.png)](https://substackcdn.com/image/fetch/$s_!Q89m!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9222652e-bdab-4955-8e0f-d74c649199f7_1752x1516.png)

[Wrot](https://www.wrot.pub/)，Caer 为发布她的文章而创建的在线写作工具。[在此查看](https://www.wrot.pub/)

<details><summary>Original English</summary>

[Wrot](https://www.wrot.pub/), the online writing tool Caer created to publish her essay. [See it here](https://www.wrot.pub/)

</details>

## 3. 对 AI 的反思（3. Reflections on AI）

AI 现在编写了大部分——如果不是全部——代码，这意味着什么？以下文章并非用数据来探讨这个问题，而是基于作者对这种变化的感受。

<details><summary>Original English</summary>

What does it mean that AI now writes most – if not all – the code? The essays below tackle this question not with data, but on the basis of how authors feel about this change.

</details>

### 获胜者：《新的核心技能：Granola 的 agent 工程》（Winner: ‘The new core skills: agentic engineering at Granola’）

[在他的文章中](https://blog.jacobstechtavern.com/p/the-new-core-skills)，Jacob Bartlett 记录了每一次重大新模型发布如何改变他的日常工作流——而且每个月都在变！

<details><summary>Original English</summary>

[In his essay](https://blog.jacobstechtavern.com/p/the-new-core-skills), Jacob Bartlett documents how each new major model release has altered his daily workflow – and things changed monthly!

</details>

2025 年 12 月：GPT-5.2 和 Opus 4.5

<details><summary>Original English</summary>

December 2025: GPT-5.2 and Opus 4.5

</details>

2026 年 1 月：无重大发布

<details><summary>Original English</summary>

January 2026: No major releases

</details>

2026 年 2 月：GPT-5.3 和 Opus 4.6

<details><summary>Original English</summary>

February 2026: GPT-5.3 and Opus 4.6

</details>

2026 年 3 月：GPT-5.4

<details><summary>Original English</summary>

March 2026: GPT-5.4

</details>

2026 年 4 月：GPT-5.5 和 Opus 4.7

<details><summary>Original English</summary>

April 2026: GPT-5.5 and Opus 4.7

</details>

2026 年 5 月：Opus 4.8

<details><summary>Original English</summary>

May 2026: Opus 4.8

</details>

2026 年 6 月：Fable 5（完全体）

<details><summary>Original English</summary>

June 2026: Fable 5 (unleashed)

</details>

2026 年 7 月：GPT-5.6 Sol、Opus 5 和 Fable 5（削弱版）

<details><summary>Original English</summary>

July 2026: GPT-5.6 Sol, Opus 5, and Fable 5 (nerfed)

</details>

2026 年 8 月：无重大发布

<details><summary>Original English</summary>

August 2026: no major releases

</details>

2026 年 9 月：GPT-6 Astra、Fable 5.1 和 Opus 5.5

<details><summary>Original English</summary>

September 2026: GPT-6 Astra, Fable 5.1, and Opus 5.5

</details>

2026 年 10 月：无重大发布

<details><summary>Original English</summary>

October 2026: no major releases

</details>

[Jacob 文章](https://blog.jacobstechtavern.com/p/the-new-core-skills)中的这段节选详细描述了二月份发生的事情：

<details><summary>Original English</summary>

This excerpt from [Jacob’s essay](https://blog.jacobstechtavern.com/p/the-new-core-skills) details what happened in February:

</details>

> “通常情况下，我在工作中会因为想鱼与熊掌兼得而惹点小麻烦；试图通过 20% 时间项目来扬名，但却是把它融进日常工作里，而不是占用额外时间。我在上学和整个职业生涯中听到的都是同一句话：专注点，别分心。
> 但那是以前的事了。
> Granola 的 iOS 应用最初是我们的一位全栈工程师 Jonathan 做的业余项目，用来验证随时随地记会议纪要是否行得通。结果行得通！我们的移动端负责人 Tom 被招进来负责将其推向生产环境。像所有优秀的初创公司一样，Granola 优化了验证速度，以便尽快把产品交到客户手中。这带来了所需的快速验证，但也留下了一个略显仓促的架构。
> 这个 11 个月大的 iOS 代码库足够简单，我很快就能把它装进我的脑海上下文窗口里，而且非常适合做大规模架构改进。简而言之，这是我的完美游乐场：一片垂手可得的果实组成的伊甸园，而我的神经回路天生就忍不住要去摘。
> 我能抵挡住这种诱惑吗？不能。这让我在 Granola 惹上大麻烦了吗？也没有。
> 现在我可以用上相当不错的 agent，而且环境对 token 消耗的态度很宽松。我刚学会在多个 git checkout 之间并行工作，也一直在磨练定义 iOS 验证步骤的能力。重要的是，Tom 和我在我们想要达到的架构目标上完全达成了一致。我施展了自己的多 agent 技巧，纵容着自己最好和最坏的冲动。而且我还因此受到了表扬！
> 我在全员大会上放了一张“还有一件事”的幻灯片，介绍了 Meeting Bar™，这是一个 UI 元素，让用户可以收起会议并在应用中导航，而不会中断当前的转录。我们的产品经理抱怨说被困在了会议界面上，我既给了她一个靠着哭的肩膀，也给了一个解决方案：一个在我日常本职工作之外的另一个终端标签页里默默干活的 agent 秘密小组，同时我拿着几个早期迭代版本去和我们的设计师沟通。Meeting Bar 在 20% 时间里就交付了。
> [![](https://substackcdn.com/image/fetch/$s_!TAI2!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1a0148ac-9cc0-4b5f-b2ee-dfd43f792039_2048x706.png)](https://substackcdn.com/image/fetch/$s_!TAI2!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1a0148ac-9cc0-4b5f-b2ee-dfd43f792039_2048x706.png)
> 随着时间的推移，我变得擅长设计验证步骤、与我的 agent 一起规划工作，以及上下文切换。现在我可以并行推进多个有意义的项目。除了产品市场契合度之外，这感觉更像是神经多样性—公司—技术的契合度。”

<details><summary>Original English</summary>

> “Typically, I’ve gotten into minor trouble at work for attempting to have my cake and eat it; trying to make a name for myself via 20% projects, but stacking it inclusively rather than on top of my regular hours. It’s the same line that I’ve heard throughout my education and career: focus and stop getting distracted.
> But that was in the beforetimes.
> The Granola iOS app began life as a side project by Jonathan, one of our fullstack engineers, to find out if meetings-on-the-go had legs. It did! Tom, our mobile lead, was hired to take it to production. Like all good startups, Granola optimised for speed-of-validation to get it into the hands of customers ASAP. This got the quick validation that was needed, but left a slightly rushed architecture in its wake.
> The 11-month-old iOS codebase was simple enough that I could quickly stretch it across my cranial context window, and ripe for big architectural improvements. In short, this was my perfect playground: an Eden of low-hanging fruit which I was neurologically wired to pluck.
> Could I resist this temptation? No. Did that get me in lots of trouble at Granola? Also, no.
> Now I had access to pretty-good agents, and an environment with a relaxed attitude to token expenditure. I’d just learned to parallelise my work across multiple git checkouts, and I’d been honing my ability to define iOS verification steps. Tom and I, importantly, were in total agreement on the architectural destination we wanted to get to. I flexed my multi-agentic chops, indulging my best and worst impulses. And I was getting praised for it!
> I dropped a just-one-more-thing slide in the all-hands and introduced the Meeting Bar™, a UI element that lets users dismiss meetings, and navigate through the app, without stopping their current transcription. Our product manager lamented about being trapped on the meeting screen, and I offered both a shoulder to cry on and a solution: an agentic skunkworks that toiled away in a secondary terminal tab alongside my standard day job, while I bounced a few early iterations off our designer. The Meeting Bar was delivered in 20% time.
> [![](https://substackcdn.com/image/fetch/$s_!TAI2!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1a0148ac-9cc0-4b5f-b2ee-dfd43f792039_2048x706.png)](https://substackcdn.com/image/fetch/$s_!TAI2!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1a0148ac-9cc0-4b5f-b2ee-dfd43f792039_2048x706.png)
> Over time, I’ve become proficient at designing verification steps; planning work alongside my agents; and context switching. Now I can run multiple meaningful projects in parallel. Separate to product-market fit, this felt more like neurodivergence-company-technology fit.”

</details>

[查看全文](https://blog.jacobstechtavern.com/p/the-new-core-skills)，更详细地了解每次模型发布如何影响了 Jacob 的工作流。他总结道：

<details><summary>Original English</summary>

[Check out the full essay](https://blog.jacobstechtavern.com/p/the-new-core-skills) for a more detailed breakdown of how each model release has impacted Jacob’s workflow. He concludes:

</details>

> “虽然软件工程已经发生了革命性的变化，但这并没有让工程技能变得不那么有价值。”

<details><summary>Original English</summary>

> “While software engineering has been revolutionised, this doesn’t make engineering skills less valuable.”

</details>

[阅读全文](https://blog.jacobstechtavern.com/p/the-new-core-skills)

<details><summary>Original English</summary>

[Read the full essay](https://blog.jacobstechtavern.com/p/the-new-core-skills)

</details>

### 入围作品（Runner-ups）

以下是四篇我们在反思内容上特别喜欢的文章。

<details><summary>Original English</summary>

Here are four essays we particularly liked for the reflections they contain.

</details>

#### AI 如何改变软件工程（How AI changes software engineering）

Daniel Silva 是金融科技初创公司 Coverflex 的主任软件工程师。他脚踏实地地反思了自己在过去一年中看到并参与其中的巨大变化，[总结道](https://www.dfilipes.dev/posts/how-software-engineering-is-changing/)：

<details><summary>Original English</summary>

Daniel Silva is a Staff Software Engineer at fintech startup Coverflex. His grounded essay reflects on the massive change he saw and took part in over the last year, [concluding](https://www.dfilipes.dev/posts/how-software-engineering-is-changing/):

</details>

> “AI 似乎真的留下来了。它在可预见的未来改变了工程领域。在 AI 变得足够好之前和之后，显然是两个不同的时代，如今它已经渗透到开发过程的方方面面。
> 我不认为软件工程注定要完蛋。我仍然认为 AI 是一个需要人类品味和独创性才能发挥作用的工具。我们很可能需要更多的软件工程师，因为正在创造的软件比以往任何时候都多。世界上有无穷无尽的问题等待解决。
> 工程师需要跟上时代，对使用与过去截然不同的工具保持开放态度。这种情况以前也发生过：更强大的 IDE 被创造出来，高级语言被创造出来，磁带取代了打孔卡……我们肯定能再做到一次。”

<details><summary>Original English</summary>

> “It seems that AI is really here to stay. It has transformed engineering for the foreseeable future. There are clearly eras before and after AI got good enough, where it now permeates every aspect of the development process.
> I don’t think software engineering is doomed. I still think AI is a tool that requires human taste and ingenuity to make it work. We will most likely need more software engineers because more software is getting created than ever. Infinite problems in the world are waiting to be solved.
> Engineers need to keep up with the times and be open to new ways of working with tools very different from the past. This has happened before: more powerful IDEs were created, high-level languages were created, and magnetic tapes replaced punched cards… We can do this again, for sure.”

</details>

[阅读全文](https://www.dfilipes.dev/posts/how-software-engineering-is-changing/)，了解更多关于在使用 AI 时“多加练习”的重要性、为什么 Daniel 认为初级工程师大有希望、为什么他不用 AI 来记录想法等等。

<details><summary>Original English</summary>

[Read the full essay](https://www.dfilipes.dev/posts/how-software-engineering-is-changing/) for more thoughts about the importance of “putting in the reps” into AI usage, why Daniel sees hope for junior engineers, why he does not use AI to write down ideas, and more.

</details>

#### 作为一名软件工程师意味着什么，这一点没有任何改变（Nothing has changed about what it means to be a software engineer）

Ben Cohen 是 Substack 的软件工程师。但他从未在软件工程圈子里有“归属感”。Ben [写道](https://bencohen.substack.com/p/a-fountain-of-slop)：

<details><summary>Original English</summary>

Ben Cohen is a Software Engineer at Substack. But he never felt “home” in software engineering circles. Ben [writes](https://bencohen.substack.com/p/a-fountain-of-slop):

</details>

> “我叫 Ben Cohen。我是 Substack 的一名软件工程师，你正在阅读这篇（希望能获奖的）文章所在的博客，就是由我们公司的软件驱动的。我用“是一名软件工程师”这个说法非常刻意，因为对我来说，软件工程一直更多的是一种身份认同，而不仅仅是一份工作。(……)
> 尽管如此，我在许多软件工程圈子里从未有过归属感。你看，我要坦白一件事：我其实不太在乎代码。我有点确信，那些谈论“优美”代码的人是在撒谎，就像我也不太相信葡萄酒鉴赏家真的在雷司令里喝出了干杏子的味道一样。我没有最喜欢的编程语言，我最喜欢的编辑器就是已经打开的那个。”

<details><summary>Original English</summary>

> “My name is Ben Cohen. I am a software engineer at Substack, the company whose software powers the blog you are reading this (hopefully prize-winning) essay on. I use the phrase “am a software engineer” quite intentionally, because software engineering has always been much more of an identity than a job for me. (...)
> Despite all of the above, I’ve never felt at home in many software engineering circles. You see, here’s my confession: I don’t really care about code. I’m a little convinced that the people who talk about “beautiful” code are lying, in the way that I also don’t really believe that the wine snobs are tasting dried apricot notes in their rieslings. I don’t have a favorite programming language and my favorite code editor is the one that’s already open.”

</details>

他以“其实没怎么变”的感受收尾：

<details><summary>Original English</summary>

He closes with a feeling that not much has changed:

</details>

> “当然，现在一切都不一样了。这种不一样，就像我们不再使用打孔卡、发明了编译器、开始构建网站以及转向云基础设施时一样。
> 但同时，作为一名软件工程师意味着什么，这一点没有任何改变。大语言模型第一次迫使我们去回答这样一个问题：“如果你不写代码，那它还算是软件工程吗？”对此，我的回答是斩钉截铁的“是”。”

<details><summary>Original English</summary>

> “Everything is, of course, different now. Different in the way that it was different when we stopped using punch cards, invented the compiler, started building websites, and switched to cloud infrastructure.
> But also, nothing has changed about what it means to be a software engineer. Large language models have forced us, for the first time, to answer the question: “Is it still software engineering if you don’t write the code?” To that, my answer is an emphatic yes.”

</details>

[阅读全文](https://bencohen.substack.com/p/a-fountain-of-slop)，了解 Ben 对这种变化的完整看法，以及为什么那位著名的工程师收 10,000 美元只为知道用锤子敲机器哪个位置的故事，可能也适用于我们软件工程师。

<details><summary>Original English</summary>

[Read the full essay](https://bencohen.substack.com/p/a-fountain-of-slop) for Ben’s full thoughts on how he sees this change, and why the story about a famous engineer charging $10,000 to know where to hit a machine with the hammer could be true for us software engineers.

</details>

#### 一位应届软件工程师的感想（A new grad software engineer’s impressions）

Max Oliinyk 是 F-Secure 一名 22 岁的平台工程师，他曾在 [Hive Helsinki](https://www.hive.fi/) 学习了 18 个月：这是一个全日制的校园项目，学生在没有老师的情况下通过组队构建软件产品来学习。在网络安全公司 F-Secure 实习四个月后，他被正式录用。Max [写到了](https://oliinyk.dev/blog/how-software-engineering-is-changing-at-f-secure/)他目前的工作配置：

<details><summary>Original English</summary>

Max Oliinyk is a 22-year-old Platform Engineer at F-Secure who spent 18 months at [Hive Helsinki](https://www.hive.fi/): a full-time, on-campus program where students learn by building software products in teams with no teachers. After a four-month internship at cybersecurity company F-Secure, he got hired fulltime. Max [writes about](https://oliinyk.dev/blog/how-software-engineering-is-changing-at-f-secure/) his current working setup:

</details>

> “现在，我通过 Claude 管理 Jira、写代码、创建 PR、写文档和做研究。我可能永远都更倾向于自己做的唯一一件事就是沟通。没有人会因为 AI 写的代码而感到被冒犯，尤其是如果它遵循了团队建立的所有标准并且背后的想法是正确的。收到一大段冗长的文字来回复你的消息或评审评论，即使在行业之外也被认为是不礼貌的。如果消息是功能性的，那没关系；如果你想听到一些有人情味的回复，那就不行。
> 所以，我目前的技术栈是 Claude Code，公司提供的订阅可以使用所有最新模型。我在上面添加了各种 skills，包括带有团队特定上下文的 skills，帮助 agent 遵循我们的规范。我真的用不完额度；如果我用了太多的思考强度、太昂贵的模型，或者启动了动态工作流，偶尔会过早耗尽 5 小时限额。”

<details><summary>Original English</summary>

> “Right now, I manage Jira, code writing, PR creation, documentation and research all through Claude. The only place where I will probably always prefer to do things on my own is communication. No one will get offended by code written by AI, especially if it follows all the standards established in the team and has the right ideas behind it. Getting a lengthy blob of text in response to your message or review comment is considered not nice, even beyond the industry. It is fine if the message is something functional; it is not if you wanted to hear something humane back.
> So, my current stack is Claude Code, with a subscription provided by the company that gives access to all recent models. I add skills on top of it, including ones with team-specific context that help agents follow our conventions. I am genuinely not able to burn through the limits; I occasionally run out of the 5h limit a bit too early if I use too much thinking effort, a too-expensive model, or launch a dynamic workflow.”

</details>

[阅读他的全文](https://oliinyk.dev/blog/how-software-engineering-is-changing-at-f-secure/)，了解更多关于在这个时期作为一名早期职业工程师在行业里是什么体验的观察。

<details><summary>Original English</summary>

[Read his full essay](https://oliinyk.dev/blog/how-software-engineering-is-changing-at-f-secure/) for more observations on what it’s like in the industry at this time for an early-career engineer.

</details>

#### 给早期职业软件工程师的希望（Hope for early-career software engineers）

Fawziyah A 是一名有五年经验的软件工程师，在金融科技公司 Imprint 工作。她探讨了 AI 对初级工程师意味着什么这一重要话题。[用她的话说](https://fawziyahcodes.com/essays/ai-dead/)：

<details><summary>Original English</summary>

Fawziyah A is a software engineer with five years of experience, working at fintech Imprint. She tackles the important topic of what AI means for junior engineers. [In her words](https://fawziyahcodes.com/essays/ai-dead/):

</details>

> “尽管有人担心 AI 正在让早期职业工程师的技能退化，但能够参与这么多项目、接触这么多不同类型的工作，让我对公司的业务问题、优先级和系统设计有了更多的了解。
> 经验较少但敢于直面这些挑战的工程师，有机会比一年前学得更快。这就是为什么我对现在在 Imprint 这样的地方以及在这个行业工作感到如此兴奋。”

<details><summary>Original English</summary>

> “Despite worries that AI is de-skilling early career engineers, being empowered to work on so many more projects, and with so much more variety, has taught me way more about my company’s business problems, priorities, and systems design.
> Less experienced engineers who charge at those challenges head on have the opportunity to learn faster than was possible a year ago. That is what makes me so excited to be working at a place like Imprint and working in this industry now.”

</details>

[阅读她的全文](https://fawziyahcodes.com/essays/ai-dead/)，了解更多关于开发者之间互动减少、如何通过 AI 随时获取领域经验，以及这项技术如何有助于更快学习的反思。

<details><summary>Original English</summary>

[Read her full essay](https://fawziyahcodes.com/essays/ai-dead/) for more reflections on less interaction among devs, how domain experience is readily available with AI, and how the technology can be useful for learning faster.

</details>

### 特别提及（Shout outs）

《[Hinge 的软件工程发生了怎样的变化](https://www.bitlog.com/2026/10/23/how-software-engineering-at-hinge-has-changed/)》。Hinge 主任后端工程师 Jacob Voytko 讲述了原型设计、值班事件响应、内部工具以及设计、编码和评审在 AI agent 的影响下如何改变。

<details><summary>Original English</summary>

[How software engineering at Hinge has changed](https://www.bitlog.com/2026/10/23/how-software-engineering-at-hinge-has-changed/). Jacob Voytko, Staff Backend Engineer at Hinge on how prototyping, on-call incident response, internal tooling, and design, coding and review changed with AI agents.

</details>

《[AI 不能从我们手中夺走什么](https://jachymdvorak.substack.com/p/what-ai-mustnt-take-from-us)》，Productboard 机器学习工程师 Jachym Dvorak 探讨了随着 AI 改变工作，工程实践中的哪些部分应该得到保护。

<details><summary>Original English</summary>

[What AI mustn’t take from us](https://jachymdvorak.substack.com/p/what-ai-mustnt-take-from-us), Jachym Dvorak, Machine Learning Engineer at Productboard on which parts of engineering practice should be protected as AI changes the work.

</details>

《[LLM 游乐场里的软件工程](https://engineeringmaturity.substack.com/p/software-engineering-in-the-llm-funhouse)》。软件工程师 Robert Lopez 撰写了 AI 如何改变 Quizlet 和 Stellic 的开发工作。他认为团队应该回归第一性原理，做好一起规划、拒绝范围蔓延以及加强度量等事情。

<details><summary>Original English</summary>

[Software engineering in the LLM funhouse](https://engineeringmaturity.substack.com/p/software-engineering-in-the-llm-funhouse). Robert Lopez, Software Engineer writes about how AI changed development at Quizlet and Stellic. He argues that teams should return to first principles and do things like plan together, say no to scope creep, and measure more.

</details>

《[核对我没写过的数学题进展如何](https://blog.siawayforward.com/posts/ai-changing-engineering-landscape/)》。数据工程师 Sia Seko 反思了数据工程发生了怎样的变化，以及她的团队在适应 AI 的过程中如何改变了习惯。

<details><summary>Original English</summary>

[How checking the math I didn’t write is going](https://blog.siawayforward.com/posts/ai-changing-engineering-landscape/). Data engineer Sia Seko reflects on how data engineering has changed, and how her team changed habits while adapting AI.

</details>

《[AI 之后重回写代码](https://vlzda.wtf/2026/10/22/back-to-coding-after-ai/)》。目前担任 Grover 数据科学负责人的 Vitor Louzada 在做了十年管理者之后重新回到了写代码。

<details><summary>Original English</summary>

[Back to coding after AI](https://vlzda.wtf/2026/10/22/back-to-coding-after-ai/). Vitor Louzada, currently Head of Data Science at Grover returned to coding after a decade of being a manager.

</details>

《[在机器人的世界里，做一个鉴赏家](https://www.linkedin.com/pulse/world-clankers-connoisseur-duncan-macquarrie-ezk6e)》。Infracost 高级软件工程师 Duncan MacQuarrie 反思了 AI 采用与 AI 成本不断增长之间的张力。

<details><summary>Original English</summary>

[In a world of clankers, be a connoisseur](https://www.linkedin.com/pulse/world-clankers-connoisseur-duncan-macquarrie-ezk6e). Duncan MacQuarrie, Senior Software Engineer at Infracost reflects on the tension between AI adoption and the growing cost of AI.

</details>

《[时代在变：agent 时代的软件工程](https://docs.google.com/document/d/1yF7eeLRlySOxQg3YNuJTjiKZ0jzujk1OaRwESb9LZwI/edit?tab=t.0)》。软件工程师 Emma Gaubert 认为，软件工程师的价值从来不仅限于写代码。她提出工程师应该向产品、设计和软技能方向拓展。

<details><summary>Original English</summary>

[The times they are a-changin’: software engineering in the age of agents](https://docs.google.com/document/d/1yF7eeLRlySOxQg3YNuJTjiKZ0jzujk1OaRwESb9LZwI/edit?tab=t.0). Software engineer Emma Gaubert argues that the value of a software engineer was never limited to writing code. She makes the point that engineers should broaden into product, design and soft skills.

</details>

《[谈人工智能对我的工作和工程身份认同的影响](https://tinybigtheory.substack.com/p/on-the-impact-of-artificial-intelligence)》。高级移动端工程师兼 [Beanie](https://apps.apple.com/us/app/beanie-your-coffee-companion/id6761773356)（一款咖啡伴侣应用）的创作者 Jakub Niemiec 使用 Flutter 工作，他分享了 AI 的弊端：令人疲惫的代码评审、更少的初级工程师，以及特定语言专业知识的终结。他在结尾处表达了对未来激动人心的时代的希望。

<details><summary>Original English</summary>

[On the impact of artificial intelligence on my job and engineering identity.](https://tinybigtheory.substack.com/p/on-the-impact-of-artificial-intelligence) Jakub Niemiec, Senior Mobile Engineer and Creator of [Beanie](https://apps.apple.com/us/app/beanie-your-coffee-companion/id6761773356) (a coffee companion app) works with Flutter and shares the downsides of AI: draining code reviews, fewer junior engineers, and the end of language-specific expertise. He closes with a hope that exciting times are to come.

</details>

《[AI 原生开发中的 5 种新型失败](https://carlyrector.substack.com/p/5-new-types-of-failures-in-ai-native)》。软件工程师兼创始人 Carly Rector 分享了她过去两年领导 8 个 AI 原生项目的经验。

<details><summary>Original English</summary>

[5 new types of failures in AI-native development](https://carlyrector.substack.com/p/5-new-types-of-failures-in-ai-native). Carly Rector, software engineer and founder shares her experience leading 8 AI-native projects in the last two years.

</details>

《[搭建爱（与信任）的阶梯](https://x.com/maanas/status/2114720498105954689?s=20)》。Sightly 系统工程师 Maanas Sathaye 讲述了他和团队如何开始信任 agent 去完成越来越大的工作块。

<details><summary>Original English</summary>

[Building a ladder of love (and trust)](https://x.com/maanas/status/2114720498105954689?s=20). Maanas Sathaye, Systems engineer at Sightly, on how he and the team start to trust agents to do larger and larger pieces of work.

</details>

《[外包工作，而不是思考](https://docs.google.com/document/d/1njy8qEX57V3ExOzG4lLO1aIbvQx6m9pnX4I6c6ll13Y/edit?tab=t.0#heading=h.it8xo6kmx37b)》。在 Google 负责 Waze 的软件工程师 Sara Spagnoletto 提供了一个有趣的视角，展示了她在日常工作中如何采用 AI，以及在更多地使用 Antigravity 之后，她提交的 PR 数量如何增加到了原来的 3 倍。

<details><summary>Original English</summary>

[Outsource the Work, Not the Thinking](https://docs.google.com/document/d/1njy8qEX57V3ExOzG4lLO1aIbvQx6m9pnX4I6c6ll13Y/edit?tab=t.0#heading=h.it8xo6kmx37b). Sara Spagnoletto, Software Engineer at Google, working on Waze, gives an interesting peek of adopting AI in her day-to-day work, and how she opened 3x as many PRs after starting to use Antigravity more.

</details>

《[工作正在改变](https://christinacodes.dev/writing/the-work-is-changing/)》。Resend 的 DX 工程师 Christina Martinez 探讨了非工程师如何交付代码、实验变得更加频繁，以及工作感觉如何变得失去平衡。

<details><summary>Original English</summary>

[The work is changing.](https://christinacodes.dev/writing/the-work-is-changing/) Christina Martinez, DX engineer at Resend on how non-engineers can ship code, experimentation becoming more frequent, and how work feels like it’s getting out of balance.

</details>

《[Claude，城里的新伙伴](https://davekiss.com/blog/claude-the-new-kid-in-town/)》。Mux 的主任社区工程师 Dave Kiss 讲述了 Claude 如何改变了公司的工程工作。

<details><summary>Original English</summary>

[Claude, the new kid in town](https://davekiss.com/blog/claude-the-new-kid-in-town/). Dave Kiss, Staff Community Engineer at Mux, on how Claude changed engineering at the company.

</details>

## 要点总结（Takeaways）

在这一期中，我们梳理了 40 位技术专业人士的经历——从小型公司到大公司，从构建业余项目到服务海量用户的生产级软件。尽管背景各异，但故事大致相同：每个人都回忆起 Opus 4.5 或 4.6 带来的巨大节奏变化，以及他们如何面对需要解决的新问题，比如生成的代码量、非工程师写代码等等。

<details><summary>Original English</summary>

In this issue, we went through the experience of 40 tech professionals – working from small companies to large companies; from building side projects to production software used by massive numbers of customers. Despite the variety the stories stayed pretty much the same: everyone recalled the massive change in pace with Opus 4.5 or 4.6, and how they’ve faced new problems to solve with the amount of code generated, with non-engineers coding, and so on.

</details>

在反思席卷我们行业的这一巨大变化时，许多工程师都持积极态度，认为工程基础在构建系统和决定构建什么方面依然重要。

<details><summary>Original English</summary>

When reflecting on this large change hitting our industry, many of the engineers were positive in how engineering basics remain important in building systems, and deciding what to build.

</details>

值得一提的是，我们在这次征文比赛中实行了“禁用 AI”写作规则。尽管我们将越来越多的编码工作委派给 AI——当输出的目标是供机器解释时——但在写给人类同行看时，我们依然珍视人类的声音。

<details><summary>Original English</summary>

It’s worth noting that we had a “no AI” writing rule for this competition. Even though we delegate more of our coding to AI – when the target of that output is a machine interpreting it –, we still value the human voice when writing to fellow humans.

</details>

再次感谢每一位投稿者，祝贺特等奖和各类别获奖者。

<details><summary>Original English</summary>

Thanks again to everyone who contributed an essay, and congratulations to the grand prize and category winners.

</details>

在这个迷你系列的第二部分中，我们将介绍另一半类别的获奖文章，以及其他值得一读的文章。

<details><summary>Original English</summary>

In part two of this mini-series, we’ll present the other half category-winning essays, and additional essays worth reading.

</details>