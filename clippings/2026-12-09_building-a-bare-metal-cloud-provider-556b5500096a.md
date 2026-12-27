---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/building-a-bare-metal-cloud-provider
web_feed:
  articleId: cmxn96cds0001xvyeqachlycv
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/building-a-bare-metal-cloud-provider
  sourceUrl: https://newsletter.pragmaticengineer.com/p/building-a-bare-metal-cloud-provider
speaker: The Pragmatic Engineer
title: 用48人打造裸金属云服务商：Railway
original_title: 'Building a bare-metal cloud provider with 48 people: Railway'
date: '2026-12-09'
summary: 本文介绍了 Railway 创始人 Jake Cooper 如何带领不到 50 人的团队从零开始构建并运营一个裸金属云提供商。文章涵盖了其从 AWS 转向自建数据中心的商业逻辑、利用高冗余设计实现远程运维的技术架构、以及应对 CPU 短缺和 AI 代理增长挑战的策略。此外，还讨论了 Railway 在软件工程上的投入（如使用 Rust、形式化验证）、独特的企业文化（反对周末加班、六周入职流程）以及从 10 月安全事件中的经验教训。
area: tech-engineering
category: architecture
tags:
  - railway
  - bare-metal-cloud
  - system-architecture
  - startup-strategy
  - devops
people:
  - Jake Cooper
  - Gergely Orosz
companies_orgs:
  - Railway
  - Uber
  - AWS
  - Google Cloud
products_models:
  - Postgres
  - Redis
  - MySQL
  - Rust
  - TLA+
  - Antithesis
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

Railway创始人Jake Cooper解释了一个不到50人的团队如何构建裸金属云、如何“远程”运维它，以及团队从最近的安全漏洞中学到了什么

<details><summary>Original English</summary>

Railway founder Jake Cooper explains how a team of fewer than 50 built a bare-metal cloud, runs it ‘remote’, and what the team learned from its recent security breach

</details>

立即在[YouTube](https://youtu.be/S6r0rjsbcGg)、[Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199)和[Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD)上收听和观看。本期节目的文字稿见本页顶部，时间戳见底部。

<details><summary>Original English</summary>

Listen and watch now on [YouTube](https://youtu.be/S6r0rjsbcGg), [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199), and [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD). See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

</details>

### 本期赞助（Brought to You by）

![](https://substackcdn.com/image/fetch/$s_!UGrj!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F46ec67cf-a95b-4452-aab0-250084c1efcf_1600x140.png)

• [turbopuffer](http://turbopuffer.com/pragmatic) – Anthropic、Cognition和Notion等公司都在turbopuffer上构建搜索基础设施，因为它在AI规模的前沿领域极其可靠且性能卓越。它也为[The Pragmatic Engineer搜索](http://pragmaticengineer.com/search)网站提供支持。[立即注册](http://turbopuffer.com/pragmatic)并开始构建。

<details><summary>Original English</summary>

• [turbopuffer](http://turbopuffer.com/pragmatic) – companies like Anthropic, Cognition, and Notion build their search infrastructure on turbopuffer because it is insanely reliable and performant at the frontier of AI scale. It also powers [The Pragmatic Engineer search](http://pragmaticengineer.com/search) site. [Sign up today](http://turbopuffer.com/pragmatic) and start building.

</details>

• [Antithesis](https://antithesis.com/pragmatic) – 无需人工审查或传统集成测试即可验证系统的正确性，避免bug和宕机。Railway是Antithesis的客户，尽管我没有问，Jake在节目中还是热情地提到了Antithesis。

<details><summary>Original English</summary>

• [Antithesis](https://antithesis.com/pragmatic) – Verify your system’s correctness without human review or traditional integration tests, and avoid bugs and outages. Railway is an Antithesis customer, and although I did not ask, Jake enthusiastically mentioned Antithesis during the episode.

</details>

[Antithesis推出了一款插件](https://antithesis.com/blog/2026/plugin-launch/?utm_medium=podcast&utm_campaign=pragmatic_2026&utm_source=pragmatic&utm_content=pragmatic_20260513&discount=PRAGMATIC)，让你的编程agent能更有效地发现和修复bug。此外还有全新的自助式Team套餐，每月2,999美元。使用优惠码PRAGMATIC50首月可享五折优惠。[了解更多](https://antithesis.com/pragmatic)

<details><summary>Original English</summary>

[Antithesis launched a plugin](https://antithesis.com/blog/2026/plugin-launch/?utm_medium=podcast&utm_campaign=pragmatic_2026&utm_source=pragmatic&utm_content=pragmatic_20260513&discount=PRAGMATIC) that makes your coding agent effective at finding and fixing bugs. There’s also a new, self-service Team plan for $2,999/month. Use the code PRAGMATIC50 for 50% off your first month. [Learn more](https://antithesis.com/pragmatic)

</details>

• [Linear](https://linear.app/pragmatic)：一款能够无缝协作的产品开发工具，支持数百名工程师和数千个agent生成更多变更。最近，Zalando将3,000名工程师和19,000个GitHub仓库[迁移](https://linear.app/customers/zalando)到了Linear。免费获取[六个月的Linear for Business](https://linear.app/pragmatic)。

<details><summary>Original English</summary>

• [Linear](https://linear.app/pragmatic): the product development tool that works seamlessly, with hundreds of engineers and thousands of agents generating even more changes. Most recently, Zalando [migrated over](https://linear.app/customers/zalando) 3,000 engineers and 19,000 GitHub repos to Linear. Get [six months of Linear for Business for free](https://linear.app/pragmatic).

</details>

### 本期内容（In this episode）

在2026年，如何从零开始构建一家运行裸金属服务器的云服务商？

<details><summary>Original English</summary>

How do you build a cloud provider from scratch, running bare metal servers, in 2026?

</details>

今天的嘉宾是Jake Cooper，Railway的创始人兼CEO。这家成立于2020年的初创公司已积累了超过500万用户，在[Ramp 100榜单](https://ramp.com/ramp-rate-top-100)上按营收增速排名第11位。离开Uber后，Jake构建了一个用于快速启动Postgres实例的简单工具；快进到今天，Railway自己设计机柜、远程运维它们，并在需求超过可采购硬件时租用云容量。令人难以置信的是，这家公司目前仍然不到50人！

<details><summary>Original English</summary>

Today’s guest is Jake Cooper, founder and CEO of Railway, a startup founded in 2020 which has racked up more than 5 million users, and is the 11th fastest-growing startup by revenue on [the Ramp 100 list](https://ramp.com/ramp-rate-top-100). After leaving Uber, Jake built a simple tool to spin up Postgres instances; fast forward to today and Railway designs its own racks, runs them remotely, and rents cloud capacity when demand outpaces purchasable hardware. Incredibly, the company is still less than 50 people!

</details>

我们深入探讨了转向裸金属服务器背后的账目计算、Railway的编排器如何决定将工作负载迁移到哪里，以及是什么让Jake在不知会发生什么的情况下拔掉了承载生产流量的机柜上的一根线缆。Jake告诉我们为什么他宁愿一开始就用Rust、不断上涨的CPU价格如何影响业务，以及为什么AI agent总是忍不住推荐这个平台。

<details><summary>Original English</summary>

We get into the math behind the move to bare metal servers, how Railway’s orchestrator decides where to move workloads, and what made Jake yank a cable on a rack serving production traffic without knowing what would happen next. Jake tells us why he’d rather have started off with Rust, how rising CPU prices affect the business, and why AI agents can’t stop recommending the platform.

</details>

我们还聊到了为期六周的入职流程、无上限的AI支出、Jake最看重工程师的哪些品质——以及为什么那里的开发者几乎从不在周末加班。当然，我们也会深入剖析10月份的安全事件（此前已[深度分析过](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/)），包括为什么Railway工程团队在要求客户轮换凭证的同时暂停了构建，尽管这意味着客户无法使用轮换后的凭证重新部署他们的服务！

<details><summary>Original English</summary>

We get into the six-week onboarding process, unlimited AI spending, what Jake values most in engineers – and also why devs there hardly ever work weekends. And of course, we dig into the security incident in October, previously [analyzed in-depth](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/), including why the Railway engineering team paused builds while asking customers to rotate credentials, even though it meant customers could not redeploy their services with the rotated credentials!

</details>

### 与Jake对话的要点总结（Takeaways from the conversation with Jake）

<https://www.youtube.com/watch?v=S6r0rjsbcGg>

我觉得这次讨论非常有趣——能和一个从零开始大规模构建裸金属数据中心的团队交谈并不罕见！以下是我特别喜欢与Jake探讨的14个方面：

<details><summary>Original English</summary>

I found this discussion very interesting – it’s not rare to talk with a team who built a bare metal data center at scale, from scratch! Here are 14 areas that I especially enjoyed talking about with Jake:

</details>

1. 如果Uber没有在疫情期间裁员，Railway可能就不存在了。2020年3月，由于Covid-19疫情爆发，Uber的网约车业务一夜之间崩盘。当时Jake二十出头，对预计20%的裁员中可能失去Uber的工作感到相对轻松，于是决定“自愿当炮灰”，上了裁员名单。他如愿被裁，几个月后Railway就成立了。

<details><summary>Original English</summary>

1. Railway might not exist if Uber hadn’t cut jobs during the pandemic. In March 2020, Uber’s ridesharing business collapsed overnight due to the Covid-19 outbreak. Jake was in his early twenties and felt comparatively relaxed about the prospect of losing his job at Uber in the predicted 20% cuts to staff, so he decided to “volunteer as tribute” and went on the layoff list. He was duly let go and Railway was founded a few months later.

</details>

2. Railway最初是为了避开AWS难用的控制面板。在Uber期间，每当Jake想启动一个Postgres实例时，他都讨厌去操作那个设计糟糕、不直观、难用的AWS控制面板。于是，他创建了一个通过REST API来置备Postgres的工具。接着，他又加上了启动Redis和MySQL的功能。人们开始要求使用它，Jake由此发现了市场对远比AWS顺滑的基础设施置备体验的需求！

<details><summary>Original English</summary>

2. Railway started as a way to avoid AWS’s difficult dashboard. While at Uber, Jake hated going through the hopelessly designed, unintuitive, hard-to-use AWS dashboard whenever he wanted to spin up a Postgres instance. So, he created a tool that provisioned Postgres over a REST API. Then, he added the ability to kick off Redis and MySQL. People started asking to use it and Jake discovered demand for infrastructure provisioning that’s much more smooth than what AWS offers!

</details>

3. Railway最初的承诺：五秒内启动任何数据库。创立公司时，Jake的目标是让基础设施变快，因此他将数据库置备的SLA设定为绝不超过五秒。保持基础设施极速响应的原则一直延续至今。

<details><summary>Original English</summary>

3. Railway’s original promise: spin up any database in under five seconds. When launching the company, Jake’s goal was to make infrastructure fast, so he set the SLA for database provisioning to never take more than five seconds. The principle of working with infrastructure to keep it very fast has remained.

</details>

4. Railway的董事会成员觉得Jake想自建数据中心简直疯了。一系列糟糕的GCP宕机事件让Jake萌生了让公司自建裸金属数据中心的想法。这违背了“自建数据中心不经济”的传统观念，甚至连Vercel这样的大型新兴云服务商都运行在AWS和GCP之上。据报道，一台服务器需要四年才能“收回”投资成本，但Jake算了笔账，考虑到硬件价格和Railway的产品定价，每台服务器只需要2.5个月就能回本！Jake也提到，随着硬件变得更贵，回本周期有所拉长，但依然划算。

<details><summary>Original English</summary>

4. Railway’s board members thought Jake was crazy to want to build data centers. A series of bad GCP outages gave Jake the idea for the company to build out its own bare metal data centers. This flew in the face of conventional wisdom which decrees that it’s uneconomical to build your own data center, and even large neoclouds like Vercel run on top of the likes of AWS and GCP. It reportedly takes four years for a server to “pay back” the investment in it, but Jake ran the numbers and he found it would only take 2.5 months to pay back the cost of each server, considering hardware prices and what Railway was charging for its product! Jake also mentions that the payback period increased as hardware became more expensive, but it still makes sense.

</details>

5. Railway有一种无需驻场工程师就能运维数据中心的聪明方法。公司设计了完全冗余的机器。他们自己设计机柜，并借此机会将所有组件都做成了双冗余或三冗余，比如网卡、CPU、电源、存储等。一位工程师激将Jake，让他从一台运行生产工作负载的机器上拔掉一根线缆。Jake照做了，结果什么都没发生，证明内置的冗余设计起作用了。

<details><summary>Original English</summary>

5. Railway has a smart way to run data centers without onsite engineers. The company designs fully redundant machines. They designed their own racks and took the chance to make all components double or triple redundant, like the networking card, CPU, power supply, storage, etc. An engineer dared Jake to pull out a cable from a machine running production workloads. Jake did and nothing happened, proving the built-in redundancy worked.

</details>

6. Railway的构建方式及其支持论坛让这家公司深受AI agent推荐。支持论坛[Central Station](https://station.railway.com/)的设计更像是Stack Overflow，而不是Intercom或Zendesk。Railway工程师对用户及其agent问题的回答，形成了一个包含数十万份文档的知识库——而AI agent正是在这些数据上训练出来的！

<details><summary>Original English</summary>

6. Railway’s way of building and its support forum make the company highly recommended by AI agents. The support forum, [Central Station](https://station.railway.com/), was designed to be more like Stack Overflow than something like Intercom and Zendesk. Railway engineers’ answers to questions from users and their agents mean there’s a knowledge base running to hundreds of thousands of documents – and AI agents have been trained on it!

</details>

[![](https://substackcdn.com/image/fetch/$s_!tN5X!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8b21bf12-85d0-4385-aea7-69d53babf1af_2048x1329.png)](https://substackcdn.com/image/fetch/$s_!tN5X!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8b21bf12-85d0-4385-aea7-69d53babf1af_2048x1329.png)

Railway Central：一个自建的支持论坛，恰好也深受agent青睐

<details><summary>Original English</summary>

Railway Central: a custom-built support forum that agents also happen to prefer

</details>

7. Railway 70%的用户是AI agent——而一月份这个比例还是5%。Railway押注AI agent在基础设施采购和运维决策中将变得更重要，事实证明他们押对了。Jake说，现在通过Claude或Cursor来管理Railway，远比使用网页控制面板更常见。

<details><summary>Original English</summary>

7. 70%of Railway users are AI agents – it was 5% in January. Railway was right to bet on AI agents becoming more important in infra purchase and operational decisions. Jake said that managing Railway through Claude or Cursor is far more common now than using the web dashboards.

</details>

8. 他们正在感受到CPU短缺的压力。我们此前报道过[CPU短缺的趋势](https://newsletter.pragmaticengineer.com/p/the-pulse-191-a-new-trend-of-cpu)，Jake证实这对Railway产生了影响：常见的情况是，等到他们确认订单时，价格已经比不久前的报价上涨了20%到30%。他们能买到就会买，而且Jake非常有信心业务会随着AI而增长。他说：

<details><summary>Original English</summary>

8. They are feeling the CPU crunch. We previously covered the [trend of CPU shortages](https://newsletter.pragmaticengineer.com/p/the-pulse-191-a-new-trend-of-cpu), and Jake confirmed it’s impacting Railway: it’s commonplace that by the time they confirm an order, prices moved up 20-30% from an already recent quote. They buy when they can, and Jake is pretty confident that the business will grow with AI. He says:

</details>

“推理产生token。token产生代码。而代码总得找个地方托管！”

<details><summary>Original English</summary>

“Inference makes tokens. Tokens make code. And code has to be hosted somewhere!”

</details>

9. 如果Jake今天重新创办Railway，他首选的语言会是Rust。Railway最初是用TypeScript和Go构建的，但Jake预计明年会将所有Go代码从Railway的技术栈中移除。Rust如此强大，是因为它拥有一流的性能，同时非常契合“agent验证循环”。在编译期间，Rust能标记出比其他语言多得多的错误类型。

<details><summary>Original English</summary>

9. If Jake started Railway today, his language of choice would be Rust. Railway was originally built using TypeScript and Go, but Jake expects to remove all of Go from Railway’s stack next year. Rust is so powerful because of its best-in-class performance, paired with how well it fits into the “agent validation loop.” During compile time, Rust flags up far more types of error than other languages.

</details>

10. Railway在形式化测试上投入巨大，并用agent和形式化验证构建了一个Rust文件系统。他们使用[Stateright](https://github.com/stateright/stateright)（用于实现分布式系统的模型检测器）、[TLA+](https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne)和[Antithesis](https://antithesis.com/pragmatic)来进行系统验证和确认。他们还用Rust构建了一个自定义分布式文件系统：将文件写入NVMe，从对等节点获取法定人数（quorum），然后再将文件复制到NAS。团队是利用AI agent和形式化验证将其构建出来的。

<details><summary>Original English</summary>

10. Railway heavily invests in formal testing and built a Rust file system with agents and formal validation. They use [Stateright](https://github.com/stateright/stateright) (model checker for implementing distributed systems), [TLA+](https://newsletter.pragmaticengineer.com/p/formal-methods-with-hillel-wayne) and [Antithesis](https://antithesis.com/pragmatic) for systems verification and validation. They also built a custom distributed filesystem in Rust: it writes files to NVMe, gets a quorum from peers, and then copies files to NAS. The team built it using AI agents and formal verification.

</details>

11. “以火攻火”——10月安全事件带来的重要教训。Railway在10月[遭到入侵](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/)，此后公司发布了一份[极其详尽的事后复盘报告](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/)。一个重大教训是要持续尝试“黑掉”自己。这种“以火攻火”的做法包括在攻击者之前对自己的代码库运行消融（abliterated）模型。这也意味着要加固服务、移除所有不必要且有风险的访问权限，并在需要时制定清晰的沟通政策。Jake认为，进行广泛、公开的安全披露才是正确之道，他们也一直在这样做。

<details><summary>Original English</summary>

11. “Fight fire with fire” – a major learning from October’s security incident. Railway [was breached](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/) in October, and the company has since published a [thoroughly detailed postmortem](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/). One big learning has been to try and “hack” themselves on a continuous basis. “Fighting fire with fire” like this involves running abliterated models against their own codebase before attackers do. It also means hardening services and removing all unnecessary, risky access, plus a clear comms policy for when needed. Jake believes that going for broad, public security disclosure is the way to go, and is what they’ve been doing.

</details>

12. 入职流程为期六周，且工程师不需要在周末加班。入职分为以下阶段：

<details><summary>Original English</summary>

12. There’s a six-week onboarding process, and engineers don’t have to work weekends. The phases of onboarding:

</details>

第1-2周：五个入职任务，每个任务都足够简单，完成后即可验证。

<details><summary>Original English</summary>

Week 1-2: five onboarding tasks, each of which is trivial enough to validate when finished.

</details>

第3-4周：两个需要规划的更复杂项目，以及一次值班（oncall）轮换，以了解系统的运作方式。

<details><summary>Original English</summary>

Week 3-4: two more complex projects to plan, and an oncall shift to get a sense of how systems work.

</details>

第5-6周：工程师应该能够回答“公司下一步需要什么”这个问题，然后去把它做出来。

<details><summary>Original English</summary>

Week 5-6: an engineer should be able to answer the question of what the company needs next, and then go and build it.

</details>

与许多初创公司创始人相比，Jake对周末加班也有着非传统的看法：

<details><summary>Original English</summary>

Jake also has an unconventional view about work on weekends compared to many startup founders:

</details>

[![](https://substackcdn.com/image/fetch/$s_!QewU!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Faa672280-d401-46a4-b317-840a9eb054c2_1170x518.png)](https://substackcdn.com/image/fetch/$s_!QewU!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Faa672280-d401-46a4-b317-840a9eb054c2_1170x518.png)

健康的平衡：Jake不喜欢在周末工作。来源：[Jake Cooper](https://x.com/JustJake/status/1933589205034442797?s=20)

<details><summary>Original English</summary>

Healthy balance: Jake dislikes working on weekends. Source [Jake Cooper](https://x.com/JustJake/status/1933589205034442797?s=20)

</details>

Jake强烈反对“996”模式（早9点到晚9点，每周工作6天），认为这种残酷的作息让人没有精力发挥创造力。尽管如此，Jake每周工作五天半，因为他是创始人，在公司持有大量权益。

<details><summary>Original English</summary>

Jake pushes back hard against the “996” model (9am to 9pm 6 days a week) on the basis that it’s a brutal schedule which leaves no energy for creativity. Despite that, Jake works five-and-a-half days since he’s a founder with a large vested stake in the company.

</details>

13. 他预计，在AI高速增长的公司里，系统的生命周期会更短。“过去在构建非常扎实的系统时，我们会针对18个月的周期、1到2个数量级的增长来设计，”Jake说，“现在，我认为最多只有6到9个月——但增长幅度仍然是1到2个数量级。因此，对工程质量的要求大大提高了。此外，你应该编写几乎无限数量的测试。测试现在基本上是免费的了。”

<details><summary>Original English</summary>

13. The lifespans of systems at AI hypergrowth companies will be shorter, he expects.“[Back in the day] when building really solid systems, we designed for an 18-month period, for 1-2 orders of magnitude of growth,” Jake says. “Now, I argue it’s 6-9 months at best – but the growth is still one to two orders of magnitude. So, the burden of excellence goes up a lot for the engineering stuff. Also, you should be writing an almost infinite number of tests. They’re basically free now.”

</details>

14. Jake对优秀工程师差异化特质的看法：他认为品味（taste）、结构化能力（structure）和主动性（agency）是关键要素。品味带来创造扎实、深思熟虑设计的能力。结构化能力能够为agent创造良好、清晰的模式去遵循，避免写出草率的代码。主动性意味着Railway的每个人都被期望找出重要的工作，然后去执行它。我的感觉是，正是这种主动性让Railway能够用不到50人的团队，发展到超过500万客户的规模。

<details><summary>Original English</summary>

14. Jake’s take on what differentiates standout engineers: He identifies taste, structure, and agency as the key ingredients. Taste renders the ability to create solid, well thought-out designs. Structure allows creation of good, clear patterns for agents to follow and avoid sloppy code. Agency means everyone at Railway is expected to come up with work that matters, and then execute on it. My sense is that this agency is how Railway has been able to grow so large, to 5 million+ customers, with a team of under 50 people.

</details>

### 与本期节目相关的The Pragmatic Engineer深度文章（The Pragmatic Engineer deepdives relevant for this episode）

• [The Pulse：我们能从Railway被黑事件中学到什么？](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/)

<details><summary>Original English</summary>

• [The Pulse: What can we learn from the Railway hack?](https://blog.pragmaticengineer.com/the-pulse-what-can-we-learn-from-the-railway-hack/)

</details>

• [用“餐巾纸算术”突破软件工程极限](https://newsletter.pragmaticengineer.com/p/pushing-software-engineering-limits)

<details><summary>Original English</summary>

• [Pushing software engineering limits with “napkin math”](https://newsletter.pragmaticengineer.com/p/pushing-software-engineering-limits)

</details>

• [揭秘Uber上云之路](https://newsletter.pragmaticengineer.com/p/uber-move-to-cloud)

<details><summary>Original English</summary>

• [Inside Uber’s move to the Cloud](https://newsletter.pragmaticengineer.com/p/uber-move-to-cloud)

</details>

• [与Thuan Pham（Uber首任CTO）聊扩展Uber](https://newsletter.pragmaticengineer.com/p/scaling-uber-with-thuan-pham-ubers)

<details><summary>Original English</summary>

• [Scaling Uber with Thuan Pham (Uber’s first CTO)](https://newsletter.pragmaticengineer.com/p/scaling-uber-with-thuan-pham-ubers)

</details>

• [服务器、云计算的历史与未来](https://newsletter.pragmaticengineer.com/p/the-history-of-servers-the-cloud)

<details><summary>Original English</summary>

• [The history of servers, the cloud, and what’s next](https://newsletter.pragmaticengineer.com/p/the-history-of-servers-the-cloud)

</details>

• [困难模式的初创公司：Oxide。第1部分：硬件](https://newsletter.pragmaticengineer.com/p/oxide)

<details><summary>Original English</summary>

• [Startups on hard mode: Oxide. Part 1: Hardware](https://newsletter.pragmaticengineer.com/p/oxide)

</details>

• [如何调试大型分布式系统：Antithesis](https://newsletter.pragmaticengineer.com/p/antithesis)

<details><summary>Original English</summary>

• [How to debug large, distributed systems: Antithesis](https://newsletter.pragmaticengineer.com/p/antithesis)

</details>

• [Uber如何构建其可观测性平台](https://newsletter.pragmaticengineer.com/p/how-uber-built-its-observability-platform)

<details><summary>Original English</summary>

• [How Uber Built its Observability Platform](https://newsletter.pragmaticengineer.com/p/how-uber-built-its-observability-platform)

</details>

• [与Sean Allen聊软件正确性与供应链安全](https://newsletter.pragmaticengineer.com/p/software-correctness)

<details><summary>Original English</summary>

• [Software correctness & supply chain security, with Sean Allen](https://newsletter.pragmaticengineer.com/p/software-correctness)

</details>

### 时间戳（Timestamps）

[00:00](https://www.youtube.com/watch?v=S6r0rjsbcGg) 开场介绍

<details><summary>Original English</summary>

[00:00](https://www.youtube.com/watch?v=S6r0rjsbcGg) Intro

</details>

[02:56](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=176s) Railway如今的规模

<details><summary>Original English</summary>

[02:56](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=176s) Railway’s scale today

</details>

[04:14](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=254s&pp=0gcJCWMAwfN6Pr3D) Uber经历

<details><summary>Original English</summary>

[04:14](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=254s&pp=0gcJCWMAwfN6Pr3D) Uber

</details>

[08:27](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=507s&pp=0gcJCWMAwfN6Pr3D) Railway如何起步

<details><summary>Original English</summary>

[08:27](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=507s&pp=0gcJCWMAwfN6Pr3D) How Railway started

</details>

[15:08](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=908s) Railway最初的定位

<details><summary>Original English</summary>

[15:08](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=908s) Railway’s original pitch

</details>

[19:45](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=1185s) 技术栈

<details><summary>Original English</summary>

[19:45](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=1185s) The tech stack

</details>

[26:04](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=1564s) Railway的编排器

<details><summary>Original English</summary>

[26:04](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=1564s) Railway’s orchestrator

</details>

[31:16](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=1876s&pp=0gcJCWMAwfN6Pr3D) CPU短缺

<details><summary>Original English</summary>

[31:16](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=1876s&pp=0gcJCWMAwfN6Pr3D) The CPU shortage

</details>

[35:08](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=2108s) AI驱动的增长

<details><summary>Original English</summary>

[35:08](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=2108s) AI-driven growth

</details>

[40:39](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=2439s) 促使Railway转向裸金属的Google Cloud宕机事件

<details><summary>Original English</summary>

[40:39](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=2439s) Google Cloud outages that pushed Railway to bare metal

</details>

[45:19](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=2719s) 裸金属的经济账

<details><summary>Original English</summary>

[45:19](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=2719s) The economics of bare metal

</details>

[50:33](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3033s) “远程”运维数据中心

<details><summary>Original English</summary>

[50:33](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3033s) Running data centers “remotely”

</details>

[53:20](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3200s) 重返Google Cloud

<details><summary>Original English</summary>

[53:20](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3200s) Returning to Google Cloud

</details>

[56:13](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3373s) Railway如何构建软件

<details><summary>Original English</summary>

[56:13](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3373s) How Railway builds software

</details>

[59:05](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3545s) 编程agent、沙箱与自定义文件系统

<details><summary>Original English</summary>

[59:05](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3545s) Coding agents, sandboxes, and a custom filesystem

</details>

[1:01:14](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3674s) 48人团队如何运维一朵云

<details><summary>Original English</summary>

[1:01:14](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3674s) How a team of 48 runs a cloud

</details>

[1:04:57](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3897s) 为什么工程师很少周末加班

<details><summary>Original English</summary>

[1:04:57](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=3897s) Why engineers rarely work weekends

</details>

[1:09:41](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=4181s) 无上限的AI支出

<details><summary>Original English</summary>

[1:09:41](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=4181s) AI spending without a cap

</details>

[1:12:45](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=4365s) Railway的六周入职流程

<details><summary>Original English</summary>

[1:12:45](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=4365s) Railway’s six-week onboarding

</details>

[1:18:27](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=4707s) Railway的10月安全事件

<details><summary>Original English</summary>

[1:18:27](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=4707s) Railway’s October security incident

</details>

[1:30:14](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=5414s&pp=0gcJCWMAwfN6Pr3D) AI时代优秀的工程师怎么做

<details><summary>Original English</summary>

[1:30:14](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=5414s&pp=0gcJCWMAwfN6Pr3D) What great engineers do in the AI era

</details>

[1:33:57](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=5637s) 书籍推荐

<details><summary>Original English</summary>

[1:33:57](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=5637s) Book recommendation

</details>

[1:36:54](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=5814s) 总结

<details><summary>Original English</summary>

[1:36:54](https://www.youtube.com/watch?v=S6r0rjsbcGg&t=5814s) Takeaways

</details>

### 参考资料（References）

在哪里找到Jake Cooper：

<details><summary>Original English</summary>

Where to find Jake Cooper:

</details>

• 网站：[https://justjake.me/](https://justjake.me/)

<details><summary>Original English</summary>

• Website: [https://justjake.me/](https://justjake.me/)

</details>

• X: [https://x.com/JustJake](https://x.com/JustJake)

• LinkedIn: [https://www.linkedin.com/in/thejakecooper/](https://www.linkedin.com/in/thejakecooper/)

• GitHub: [https://github.com/JakeCooper](https://github.com/JakeCooper)

书籍推荐：

<details><summary>Original English</summary>

Book recommendations:

</details>

• William L. Ury与Roger Fisher著《Getting to Yes: Negotiating Agreement Without Giving In》：[https://www.amazon.com/dp/0395631246/](https://www.amazon.com/dp/0395631246/)

<details><summary>Original English</summary>

• Getting to Yes: Negotiating Agreement Without Giving In by William L. Ury and Roger Fisher: [https://www.amazon.com/dp/0395631246/](https://www.amazon.com/dp/0395631246/)

</details>

• Martin Kleppmann著《Designing Data-Intensive Applications》：[https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)

<details><summary>Original English</summary>

• Designing Data-Intensive Applications by Martin Kleppmann: [https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)

</details>

• Robert C. Martin著《Clean Code》：[https://www.oreilly.com/library/view/clean-code-a/9780136083238/](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)

<details><summary>Original English</summary>

• Clean Code by Robert C. Martin: [https://www.oreilly.com/library/view/clean-code-a/9780136083238/](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)

</details>

• Steve McConnell著《Code Complete》：[https://www.oreilly.com/library/view/code-complete-2nd/0735619670](https://www.oreilly.com/library/view/code-complete-2nd/0735619670)

<details><summary>Original English</summary>

• Code Complete by Steve McConnell: [https://www.oreilly.com/library/view/code-complete-2nd/0735619670](https://www.oreilly.com/library/view/code-complete-2nd/0735619670)

</details>

相关链接

<details><summary>Original English</summary>

Links

</details>

• Railway: [https://railway.com/](https://railway.com/)

• Railway的Metal迁移公告：[https://railway.com/changelog/2025-06-27-metal-migration-complete](https://railway.com/changelog/2025-06-27-metal-migration-complete)

<details><summary>Original English</summary>

• Railway’s Metal migration announcement: [https://railway.com/changelog/2025-06-27-metal-migration-complete](https://railway.com/changelog/2025-06-27-metal-migration-complete)

</details>

• Railway Metal Gen 2: [https://blog.railway.com/p/railway-metal-gen-2](https://blog.railway.com/p/railway-metal-gen-2)

• Railway的10月21日安全事件报告：[https://blog.railway.com/p/incident-report-october-security-incident](https://blog.railway.com/p/incident-report-october-security-incident)

<details><summary>Original English</summary>

• Railway’s October 21 security incident report: [https://blog.railway.com/p/incident-report-october-security-incident](https://blog.railway.com/p/incident-report-october-security-incident)

</details>

• Railway公开支持论坛Central Station：[https://station.railway.com/](https://station.railway.com/)

<details><summary>Original English</summary>

• Railway Central Station, the public support forum: [https://station.railway.com/](https://station.railway.com/)

</details>

• Uber Engineering关于使用隔离流量进行测试的文章：[https://www.uber.com/us/en/blog/simplifying-developer-testing-through-slate/](https://www.uber.com/us/en/blog/simplifying-developer-testing-through-slate/)

<details><summary>Original English</summary>

• Uber Engineering on testing with isolated traffic: [https://www.uber.com/us/en/blog/simplifying-developer-testing-through-slate/](https://www.uber.com/us/en/blog/simplifying-developer-testing-through-slate/)

</details>

• The Pragmatic Engineer播客：与Steve McConnell聊《Code Complete》：

<details><summary>Original English</summary>

• Code Complete with Steve McConnell on The Pragmatic Engineer Podcast:

</details>

<https://www.youtube.com/watch?v=iPKmcLxuS_A>

• Railway实时数据：[https://railway.com/stats](https://railway.com/stats)

<details><summary>Original English</summary>

• Railway live stats: [https://railway.com/stats](https://railway.com/stats)

</details>

• Railway迁离Google Cloud：

<details><summary>Original English</summary>

• Railway’s move off Google Cloud:

</details>

[![X avatar for @JustJake](https://substackcdn.com/image/fetch/$s_!Nmpn!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1875304774314401792%2FsFwtBtJt.jpg)  Jake@JustJake       上个月，我们完成了Metal迁移，关掉了Google Cloud上的机器。这个月，我们把它们删了 ✌️  ![](https://pbs.substack.com/media/GybU59QaEAABg_a.jpg)  2025年8月15日 下午10:36 · 174K次浏览    56条回复 · 12次转发 · 1.16K个赞](https://x.com/JustJake/status/1956485183638737234)

<details><summary>Original English</summary>

[![X avatar for @JustJake](https://substackcdn.com/image/fetch/$s_!Nmpn!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1875304774314401792%2FsFwtBtJt.jpg)  Jake@JustJake       Last month, we completed our Metal migration, turning off our Google Cloud machines This month, we deleted them ✌️  ![](https://pbs.substack.com/media/GybU59QaEAABg_a.jpg)  10:36 PM · Aug 15, 2025 · 174K Views    56 Replies · 12 Reposts · 1.16K Likes](https://x.com/JustJake/status/1956485183638737234)

</details>

• Jake对周末加班的看法：

<details><summary>Original English</summary>

• Jake’s take on working weekends:

</details>

[![X avatar for @JustJake](https://substackcdn.com/image/fetch/$s_!Nmpn!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1875304774314401792%2FsFwtBtJt.jpg)  Jake@JustJake       我关于创业的暴论是：你几乎绝不应该在周末工作。我更暴的论点是：如果你在周末工作，说明你工作日不够拼，或者你的规划能力太烂。  2025年6月13日 下午6:16 · 883K次浏览    277条回复 · 199次转发 · 4.96K个赞](https://x.com/JustJake/status/1933589205034442797)

<details><summary>Original English</summary>

[![X avatar for @JustJake](https://substackcdn.com/image/fetch/$s_!Nmpn!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fpbs.substack.com%2Fprofile_images%2F1875304774314401792%2FsFwtBtJt.jpg)  Jake@JustJake       My hot startup take is that you should almost never work weekends My even hotter take is that if you are working weekends, you didn't go hard enough during the week or you suck at planning  6:16 PM · Jun 13, 2025 · 883K Views    277 Replies · 199 Reposts · 4.96K Likes](https://x.com/JustJake/status/1933589205034442797)

</details>

技术、工具与供应商

<details><summary>Original English</summary>

Technologies, tools, and vendors

</details>

• PostgreSQL: [https://www.postgresql.org/](https://www.postgresql.org/)

• Redis: [https://redis.io/](https://redis.io/)

• Cadence: [https://cadenceworkflow.io/](https://cadenceworkflow.io/)

• Temporal: [https://temporal.io/](https://temporal.io/)

• Go: [https://go.dev/](https://go.dev/)

• TypeScript: [https://www.typescriptlang.org/](https://www.typescriptlang.org/)

• Rust: [https://www.rust-lang.org/](https://www.rust-lang.org/)

• TLA+: [https://lamport.azurewebsites.net/tla/tla.html](https://lamport.azurewebsites.net/tla/tla.html)

• Stateright: [http://github.com/stateright/stateright](http://github.com/stateright/stateright)

• Envoy: [https://www.envoyproxy.io](https://www.envoyproxy.io/)

• Railway for Agents（包括Railway MCP）：[https://docs.railway.com/agents](https://docs.railway.com/agents)

<details><summary>Original English</summary>

• Railway for Agents, including the Railway MCP: [https://docs.railway.com/agents](https://docs.railway.com/agents)

</details>

• Google Cloud: [https://cloud.google.com/](https://cloud.google.com/)

• Amazon Web Services: [https://aws.amazon.com/](https://aws.amazon.com/)

• OpenCode: [https://opencode.ai](https://opencode.ai/)

• Fireworks AI: [https://fireworks.ai](https://fireworks.ai/)

• M3 / Chronosphere: [https://m3db.io](https://m3db.io/)

—

制作与营销：[Pen Name](https://penname.co/)。

<details><summary>Original English</summary>

Production and marketing by [Pen Name](https://penname.co/).

</details>