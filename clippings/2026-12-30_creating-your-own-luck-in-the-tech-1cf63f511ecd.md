---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/creating-your-own-luck-in-the-tech
web_feed:
  articleId: cmybotaj00000yfedc2fs1au9
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/creating-your-own-luck-in-the-tech
  sourceUrl: https://newsletter.pragmaticengineer.com/p/creating-your-own-luck-in-the-tech
speaker: The Pragmatic Engineer
title: 与 swyx 聊聊如何在科技行业创造属于自己的运气
original_title: Creating your own luck in the tech industry with swyx
date: '2026-12-30'
summary: 本文介绍了软件工程师swyx关于在科技行业“创造运气”的核心理念与实践方法。swyx主张通过“公开学习”（Learn in Public）来扩大“运气表面积”，并提出了四种可被工程化的运气类型：偶然运气、主动运气、准备运气和磁性运气。文章详细列举了提升运气概率的具体策略，如建立个人品牌、积极 networking、在特定领域成为专家以及勇于尝试机会（即使面临被拒绝的风险）。同时，swyx也分享了自己押注AI工程师趋势的成功案例以及错失Anthropic和Vercel等机会的遗憾，强调不要自我设限。
area: work-career
category: career-development
tags:
  - learn-in-public
  - career-growth
  - ai-engineering
  - personal-branding
  - luck-engineering
people:
  - Shawn Wang
  - swyx
  - Gergely Orosz
  - Dan Abramov
  - Guillermo Rauch
companies_orgs:
  - Anthropic
  - Vercel
  - Fireworks AI
  - Temporal
  - Cognition
  - Latent Space
products_models:
  - Devin
  - React
  - ai.engineer
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
  web_feed_classifier: f077a6a1b8fd
---

Shawn “swyx” Wang 分享了公开学习如何引导他在 30 岁转行软件工程、为什么他早早押注 AI 工程，以及他从错过 Anthropic 和 Vercel 的机会中学到了什么。

<details><summary>Original English</summary>

Shawn “swyx” Wang shares how learning in public led him to software engineering at 30, why he bet early on AI engineering, and what he learned from passing up opportunities at Anthropic and Vercel.

</details>

在开始之前：我原本打算今年就此收工休息，但突然想起还有一期播客等着发布（！）。所以，我决定中断假期，来分享这场关于“运气”这个难以捉摸的话题的对话——以及在科技职业生涯中，你可以如何尝试去“设计”运气。

<details><summary>Original English</summary>

Before we start: I had planned to log off for the year, but then remembered there is still one episode of the podcast waiting to be published(!). So, I decided to interrupt my holiday hiatus to share this conversation on the elusive topic of luck – and ways you can try to ‘engineer’ it in a tech career.

</details>

这次的嘉宾是我的老朋友 swyx，在很多人开始思考新年决心的这个时候，用这期节目来为今年收尾感觉再合适不过。谁知道呢，也许你在 2027 年做出的一些选择和习惯，就能帮助你扩大自己的“运气表面积”。

<details><summary>Original English</summary>

It’s with longtime friend swyx, and it feels like a good way to close the year, at the time when lots of us start thinking about New Year’s resolutions. Who knows, maybe some choices and habits you make in 2027 could help grow your “luck surface”.

</details>

我想提前祝大家“新年快乐”，祝 2027 年一切顺利。感谢你今年阅读、观看、收听并分享 Pragmatic Engineer。

<details><summary>Original English</summary>

I’d like to wish you a “happy new year” in advance and best wishes for 2027. Thanks for reading, watching, listening to & sharing the Pragmatic Engineer this year.

</details>

现在即可在 [YouTube](https://youtu.be/iz4N7v1awbY)、[Spotify](https://open.spotify.com/episode/08Ngw8XU4KdWSybjh6r9O1?si=0tQQsmAJTQe52Cz3CT1ZXQ) 和 [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199) 上收听和观看。本期文字稿见本页顶部，时间戳见底部。

<details><summary>Original English</summary>

Listen and watch now on [YouTube](https://youtu.be/iz4N7v1awbY), [Spotify](https://open.spotify.com/episode/08Ngw8XU4KdWSybjh6r9O1?si=0tQQsmAJTQe52Cz3CT1ZXQ) and [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199). See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

</details>

### 本期赞助商（Brought to You by）

![](https://substackcdn.com/image/fetch/$s_!AlJu!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8e3d3c6f-6a37-411e-aa1a-dfcefc979af3_1600x140.png)

• [turbopuffer](https://turbopuffer.com/pragmatic) —— 当你需要将搜索规模扩展 10 到 100 倍，或者当你有必须保持隔离的敏感数据时，可以选择这款搜索数据库。Anthropic、《纽约时报》、Harvey 和 Cognition 都在 tpuf 上运行关键的搜索工作负载。[前往了解](https://turbopuffer.com/pragmatic)

<details><summary>Original English</summary>

• [turbopuffer](https://turbopuffer.com/pragmatic) – the search database you turn to when you need to scale search by 10-100x, or when you have sensitive data that has to remain isolated. Anthropic, The New York Times, Harvey, and Cognition all run critical search workloads on tpuf. [Check it out](https://turbopuffer.com/pragmatic)

</details>

• [Antithesis](https://antithesis.com/pragmatic) —— 无需人工审查或传统集成测试即可验证系统的正确性，避免 bug 和宕机。可免费试用该平台 14 天：请在 1 月 4 日前[领取此优惠](https://antithesis.com/product/teams/)。此外，你也可以使用优惠码 PRAGMATIC50，在首月订阅 [Teams 套餐](https://antithesis.com/product/teams/)（定价 2,999 美元/月）时享受打五折优惠。

<details><summary>Original English</summary>

• [Antithesis](https://antithesis.com/pragmatic) – Verify your system’s correctness without human review or traditional integration tests, and avoid bugs and outages. Get a free 14-day trial for the platform: [claim this offer](https://antithesis.com/product/teams/) before 4 January. Separately, you use the code PRAGMATIC50 for 50% off your first month [of the Teams plan](https://antithesis.com/product/teams/) (priced at $2,999/month)

</details>

• [Entire](https://entire.io/pragmatic) —— 迄今为止最具可扩展性的兼容 Git 的源代码管理工具，支持每秒超过 400 次推送。他们还用 [Trails](https://entire.com/about?utm_source=pragmatic#trails) 重新发明了 pull request，当 agent 在根据反馈迭代后推送新更改时，这是一种自然得多的工作流。你能获得更多上下文，并更好地掌控更改何时准备好合并。[前往了解](https://entire.io/pragmatic)

<details><summary>Original English</summary>

• [Entire](https://entire.io/pragmatic) – the most scalable Git-compatible source control created to date, supporting more than 400 pushes per second. They’ve also reinvented the pull request with [Trails](https://entire.com/about?utm_source=pragmatic#trails), which is a much more natural workflow when agents are pushing new changes after iterating on feedback. You get more context and control over when a change is ready to merge. [Check it out](https://entire.io/pragmatic)

</details>

### 本期内容（In this episode）

在科技行业中，你能设计运气吗？

<details><summary>Original English</summary>

Can you engineer luck in tech?

</details>

Shawn “swyx” Wang 是一名工程师，他联合创办了 AI Engineer 系列会议，并主持 [Latent.Space](https://open.substack.com/users/89230629-latentspace?utm_source=mentions) 播客。他也是一位转行者，在 30 岁之前，他在金融行业工作了十年。

<details><summary>Original English</summary>

Shawn “swyx” Wang is an engineer who co-founded the AI Engineer conference series and hosts the [Latent.Space](https://open.substack.com/users/89230629-latentspace?utm_source=mentions) podcast. He’s also a career changer, having worked for a decade in the finance industry until the age of 30.

</details>

他休了一年假来学习编程，并尝试进入科技行业。他成功了：在成为软件工程师的第一年年底，他就已经是 React subreddit 的版主，并在 React Rally 上发表了演讲。

<details><summary>Original English</summary>

He took off a year to learn to code and to try and break into the tech industry. It worked: By the end of his first year as a software engineer, he was moderating the React subreddit and also presented at React Rally.

</details>

我们聊到了在我们这个行业中可以被设计的[四种运气](https://swyx.io/luck)、他关于 Concurrent React 的文章如何引起了 React 团队多产工程师 Dan Abramov 的注意，还回顾了当年没人阅读 Shawn 作品的日子。

<details><summary>Original English</summary>

We talk about [four types of luck](https://swyx.io/luck) that can be engineered in our industry, how his write-up about Concurrent React got the attention of a prolific engineer on the React team, Dan Abramov, and we look back to when nobody was reading Shawn’s work.

</details>

[![](https://substackcdn.com/image/fetch/$s_!0AdE!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F42c71ed4-7567-4526-ba30-5827b5075888_1484x1210.png)](https://substackcdn.com/image/fetch/$s_!0AdE!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F42c71ed4-7567-4526-ba30-5827b5075888_1484x1210.png)

与 swyx 在旧金山——我们就在 Latent Space 播客录音室录制了本期节目！

<details><summary>Original English</summary>

With swyx, in San Francisco, where we recorded this episode — in the Latent Space podcast studio!

</details>

我们还听 swyx 分享了他在建立了几个“设计运气”的心智模型之后，如何终于享受到成功，并收获了自己所设计的“运气”带来的回报。

<details><summary>Original English</summary>

We also hear about when swyx got to enjoy success after building several mental models to “engineer luck”, and was finally able to reap the benefits of the “luck” he engineered.

</details>

2023 年，在调研和撰写一篇博客文章的过程中，他确信 AI 工程将成为科技行业长达十年的趋势。他选择下了一步大赌注：花 4 万美元买下 ai.engineer 域名，并在那篇博客文章《[The Rise of the AI Engineer](https://latent.space/p/ai-engineer/)》尚未发表之前就宣布举办 AI Engineer 大会——而那篇文章后来成为了这一趋势的某种里程碑。

<details><summary>Original English</summary>

In 2023, he became convinced that AI Engineering would be a decade-long trend in the tech industry while he was in the process of researching and writing a blog post. He chose to take a big gamble on buying the ai.engineer domain for $40K, and also on announcing the AI Engineer conference before he’d even published the blog post, ‘[The Rise of the AI Engineer](https://latent.space/p/ai-engineer/)’ – which has become something of a landmark for the trend.

</details>

设计运气的另一面是运气不好时：我们聊到了 swyx 的“世代级失误”，包括在 Anthropic 估值仅为 40 亿美元（比今天 2 万亿美元的估值低 500 倍）时去面试、低估了 Fireworks AI 当时在做的事情，以及他如何说服自己甚至不去尝试申请 Vercel。他给工程师们的建议是：

<details><summary>Original English</summary>

The other side of engineering luck is when your luck is out: we go into swyx’s “generational fumbles”, including an interview at Anthropic when the company was only valued at $4B (500x below the $2T it’s worth today), underestimating what Fireworks AI was building, and how he talked himself out of even attempting to apply to Vercel. He has advice for engineers:

</details>

> “给他们[公司/招聘经理]拒绝你的机会。不要自己拒绝自己。”

<details><summary>Original English</summary>

> “Give them [companies/hiring managers] the chance to reject you. Don’t reject yourself.”

</details>

### 与 swyx 对话的要点收获（Takeaways from the conversation with swyx）

swyx 谈到了他关于“创造运气”的心智模型。以下是我觉得最令人印象深刻的 11 条：

<details><summary>Original English</summary>

Swyx talked about his mental models for “creating luck.” Eleven of the ones I found the most memorable:

</details>

<https://www.youtube.com/watch?v=iz4N7v1awbY>

1. 公开学习。swyx 的整个科技职业生涯都建立在这样一个信念之上：通过公开分享来学习，比其他任何方式都更快。用[他的话](https://swyx.io/learn-in-public)来说：

<details><summary>Original English</summary>

1. Learn in public. swyx built his whole tech career on the belief that it’s faster to learn by sharing things in public than by any other way. In [his words](https://swyx.io/learn-in-public):

</details>

> “你已经知道自己永远学无止境。但大多数人都是‘私下学习’并潜水。他们只消费内容，自己却不创造任何内容。这没关系，但我们现在谈论的是进入前 20%。你要做的是养成创造‘学习副产品’的习惯：
> 撰写博客、教程和速查表
> 在聚会和会议上演讲
> 在 Stack Overflow 或 Reddit 上提问和回答。避开像 Slack 和 Discord 这样的封闭花园，它们不是公开的
> 制作 YouTube 视频或做 Twitch 直播
> 创办一份 newsletter
> 画漫画（大家都爱看漫画！）”

<details><summary>Original English</summary>

> “You already know that you will never be done learning. But most people “learn in private” and lurk. They consume content without creating any themselves. That’s fine, but we’re talking about being in the top quintile. What you do here is to have a habit of creating “learning exhaust”:
> Write blogs and tutorials and cheatsheets
> Speak at meetups and conferences
> Ask and answer things on Stack Overflow or Reddit. Avoid the walled gardens like Slack and Discord, they’re not public
> Make YouTube videos or Twitch streams
> Start a newsletter
> Draw cartoons (people love cartoons!)”

</details>

他是在 [2018 年写下这条建议的](https://learninpublic.org/chapters/strategy-learning-gears)，但我敢打赌，在如今的 AI 时代它依然适用。事实上，今天感觉在这个 AI 时代，由人类创作的信息反而变少了，这可能意味着在不使用 AI 的情况下公开学习和分享，会成为脱颖而出的一种方式！

<details><summary>Original English</summary>

He wrote [this advice back in 2018](https://learninpublic.org/chapters/strategy-learning-gears), but I’d wager it still holds true today with AI. In fact, today it feels like there’s less human-authored information out there in this AI age, which could mean that learning and sharing in public without AI becomes one way to stand out!

</details>

2. 公开学习时用“档位”来思考：根据你对某个领域的熟悉程度，swyx [建议](https://learninpublic.org/chapters/strategy-learning-gears)采用不同的方法：

<details><summary>Original English</summary>

2. Think in “gears” when learning in public: Depending on how familiar you are with an area, swyx [suggests](https://learninpublic.org/chapters/strategy-learning-gears) various approaches:

</details>

探索者：“你不知道自己不知道什么。”给自己做笔记，只承担小型的公开承诺。

<details><summary>Original English</summary>

Explorer: “you don’t know what you don’t know.” Make notes to self, and take on small public commitments only.

</details>

定居者：“你已经找到了良好、肥沃的土壤，并且有一套成熟的打法可以遵循。”继续给自己做笔记，先不用担心公开产出，继续学习。

<details><summary>Original English</summary>

Settler: “You’ve found good, fertile ground, and there is an established playbook you can follow.” Keep doing notes to yourself, don’t yet worry about your public output, and keep learning.

</details>

连接者：“你把人和想法连接起来。”把东西做得让别人容易消化——可以是演讲、教程、电子表格等——并继续掌握基础知识。

<details><summary>Original English</summary>

Connector: “you connect people and ideas.” Make things easy to digest for others – these could be talks, tutorials, spreadsheets, etc – and keep mastering fundamentals.

</details>

矿工：“当你挖到金矿时。”你找到了值得深入钻研和专攻的东西：那就去做吧！做研究，并建设社区和基础设施。

<details><summary>Original English</summary>

Miner: “when you’ve struck gold.” You’ve found something worth going deep into and specializing in: so do it! Do research, and build community and infrastructure.

</details>

他强调这些是学习的“档位”，而不是“等级”：你可以在它们之间切换。

<details><summary>Original English</summary>

He stresses that these are “gears” and not “levels” of learning: you can switch between them.

</details>

3. “接住他们放下的东西。”最终引起行业里你的“英雄”们注意的最简单方法之一，就是[接住他们放下的东西](https://swyx.io/puwtpd)。以下是 swyx 的几个建议：

<details><summary>Original English</summary>

3. “Pick up what they put down.” One of the easiest ways to eventually get noticed by your “heroes” in the industry is to [pick up what they put down](https://swyx.io/puwtpd). A few of swyx’s suggestions:

</details>

> “我说的‘放下’是什么意思？他们发布的任何新库、演示、视频、播客、书籍、博客文章或课程。重要的是它必须是新的。正因为它是新的，它既处在他们最挂心的位置，也最可能缺乏真实的反馈。
> （嘘……这就是你登场的时候了！）
> 我该怎么‘接住’它？这里有一些并不详尽的点子：
> 如果是一个新库，去试用它。报告 bug，对任何令人困惑的文档提问，用这个库做一个演示，然后写篇博客分享！
> 如果是一个新演示，去读它的源代码！然后写一篇源代码导读，用你自己的话把所有内容解释清楚。
> 如果是一个新视频/演讲/播客/书籍/博客文章，用你自己的话总结它。
> 如果是一门新课程，去学完它，重点写出你学到的最重要的三件事。
> 任何东西的手绘笔记总是大受欢迎。
> Tan Li Hau 正是通过接手 Svelte 代码库里的 TODO，真正成为了 Svelte 的维护者
> 想出你自己的点子，我又不是你老板！”

<details><summary>Original English</summary>

> “What do you mean by “put down”? Any new library, demo, video, podcast, book, blogpost, or course that they put out. It is important that it be new. By virtue of it being new, it is simultaneously at the top of their minds, and also the most likely to lack genuine feedback.
> (Psst... This is where you come in!)
> How do I pick “it” up? Here is a non-exhaustive smattering of ideas for you:
> If it’s a new library, go try it out. Report bugs, ask questions about ANY confusing documentation, make a demo using the library, then blog about it!
> If it’s a new demo, go read the source code! Then write a walkthrough of the source code explaining everything in your own words.
> If it’s a new video/talk/podcast/book/blogpost, summarize it in your own words.
> If it’s a new course, go through it, highlight the top three things you learned.
> Sketch notes for literally anything are always LOVED.
> Tan Li Hau literally became a Svelte maintainer by picking up TODO’s in the Svelte codebase
> Come up with your own ideas, I’m not the boss of you!“

</details>

4. 扩大你的“运气表面积”。正如 swyx 的[可视化图示](https://swyx.io/luck)所示：

<details><summary>Original English</summary>

4. Increase the size of your “luck surface.” As swyx [visualizes it](https://swyx.io/luck):

</details>

[![](https://substackcdn.com/image/fetch/$s_!4AIC!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F400411a3-42ad-4bff-8900-f498b30ec901_932x696.png)](https://substackcdn.com/image/fetch/$s_!4AIC!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F400411a3-42ad-4bff-8900-f498b30ec901_932x696.png)

变得幸运：公开学习和公开分享会扩大“运气表面积”。来源：[swyx](https://swyx.io/luck)

<details><summary>Original English</summary>

Be lucky: learning in public and sharing in public widens the “luck surface”. Source: [swyx](https://swyx.io/luck)

</details>

5. 四种运气。swyx 认为运气并不总是随机的，在某些情况下是可以设计的：

<details><summary>Original English</summary>

5. Four kinds of luck. swyx believes luck is not always random, and can be engineered in some circumstances:

</details>

[![](https://substackcdn.com/image/fetch/$s_!EvO5!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F63229d5c-5b24-4bfd-80ad-d070b757fddf_1602x1390.png)](https://substackcdn.com/image/fetch/$s_!EvO5!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F63229d5c-5b24-4bfd-80ad-d070b757fddf_1602x1390.png)

四种运气。来源：[swyx](https://swyx.io/luck)

<details><summary>Original English</summary>

Four kinds of luck. Source: [swyx](https://swyx.io/luck)

</details>

四种类型的运气：

<details><summary>Original English</summary>

Four types of luck:

</details>

偶然的运气：基本上就是随机运气。

<details><summary>Original English</summary>

Accidental Luck: basically, random luck.

</details>

主动的运气：通过做更多事情来获得运气。在赌场里，如果你玩得更多（花更多钱），赢的概率就更大。

<details><summary>Original English</summary>

Active Luck: get lucky by doing more stuff. In a casino, you’re more likely to win if you play more games (and spend more money).

</details>

有准备的运气：通过经验，你处于一个能够注意到别人通常会错过的运气的位置。这方面最经典的故事是亚历山大·弗莱明发现青霉素，那是一项巨大的医学突破。这次发现完全是个意外：一些霉菌恰好落在了正确的位置，弗莱明恰好看到了它，而且他九年前有过类似的经历。随后弗莱明采取行动证实了这一观察：他做好了准备！

<details><summary>Original English</summary>

Prepared Luck: through experience, you get into a position to notice luck that others typically miss. The canonical story on this is Alexander Fleming’s discovery of penicillin, which was a huge medical breakthrough. The discovery was a total accident: some mold happened to fall in the right spot, and Fleming happened to see it, and he’d had a similar experience nine years earlier. Then Fleming took action to confirm the observation: he was prepared!

</details>

磁吸式运气：幸运的事件和情况之所以发生，是因为它们被你的声誉所吸引，比如在你很有名气的细分领域里获得的工作机会和投资机会。

<details><summary>Original English</summary>

Magnetic Luck: Fortunate events and situations occur because they’re attracted to reputation, such as job offers and investment opportunities in a niche you are well-known in.

</details>

6. 你可以做很多事情来设计运气！以下是一些建议：

<details><summary>Original English</summary>

6. You can do a lot to engineer luck! A few suggestions:

</details>

[![](https://substackcdn.com/image/fetch/$s_!NKrl!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8b662d63-c5d3-4d70-8eeb-bb39f91621dd_1874x1472.png)](https://substackcdn.com/image/fetch/$s_!NKrl!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8b662d63-c5d3-4d70-8eeb-bb39f91621dd_1874x1472.png)

有助于设计运气的习惯和策略。来源：[swyx](https://swyx.io/luck)

<details><summary>Original English</summary>

Habits and strategies that help to engineer luck. Source: [swyx](https://swyx.io/luck)

</details>

一些建议：

<details><summary>Original English</summary>

Some suggestions:

</details>

探索：学习新技术，探索新领域——甚至可以是科技以外的领域

<details><summary>Original English</summary>

Explore: learn new technologies and explore new areas – even outside of tech

</details>

拼搏：努力工作——周围的人会注意到的，你也很可能会做出杰出的作品

<details><summary>Original English</summary>

Grind: work hard – those around you will notice, and you could well produce standout work

</details>

模仿：模仿他人的作品——既作为灵感，也作为起步方式

<details><summary>Original English</summary>

Copy: copy the work of others – both as inspiration and to get started with

</details>

折腾：不断尝试新事物，直到有东西奏效

<details><summary>Original English</summary>

Hustle: keep trying new things until something sticks

</details>

占领一个领域：成为某个领域的专家，以及大家“有事就找你”的人。这可以是在你的团队内部、公司内部，或者跨越行业的一部分

<details><summary>Original English</summary>

Claim a domain: become an expert in a domain, and the “go-to” person. This could be inside your team, company, or across part of the industry

</details>

拓展人脉：在做项目、参加聚会、会议或其他专业活动时结识他人

<details><summary>Original English</summary>

Network: meet other people while working on projects, at meetups, conferences, or other professional events

</details>

个人品牌：塑造别人对你的看法。更多内容请见 swyx 的文章《[How to market yourself](https://swyx.io/marketing-yourself)》

<details><summary>Original English</summary>

Personal branding: shape how people think of you. Find out more in swyx’s article ‘[How to market yourself](https://swyx.io/marketing-yourself)’

</details>

勘探：一个来自石油勘探行业的术语。在科技行业寻找你自己的“油田”时，不断排除可能性

<details><summary>Original English</summary>

Prospect: a term from the oil exploration industry. Eliminate the possibilities in the search for your own “oil field” in the tech industry

</details>

观察：留意你周围以及更广泛行业中正在发生的事情，并建立心智模型以更好地理解事物

<details><summary>Original English</summary>

Observe: pay attention to what’s happening around you and in the wider industry, and build mental models to better understand things

</details>

特权：别忘了我们都享有至少某种程度的特权。他认为，你拥有的特权越多，“设计运气”可能就越容易。当特权较少时，你可能需要更加努力

<details><summary>Original English</summary>

Privilege: don’t forget that we all enjoy at least some level of privilege. The more you have, the easier it can be to “engineer luck,” he believes. When there’s less, you’ll probably have to work harder

</details>

7. 在不追求某种名人身份的情况下营销自己。swyx 写了一篇[内容详尽的文章](https://learninpublic.org/chapters/tactics-marketing-yourself)，探讨如何在工作中和公开场合“营销”自己以展示自己的优势。以下是他在工作中自我营销的建议：

<details><summary>Original English</summary>

7. Market yourself without seeking some form of celebrity. Swyx wrote an [extensive article](https://learninpublic.org/chapters/tactics-marketing-yourself) on how to “market” yourself at work and in public to show what your strengths are. His advice for self-marketing at work:

</details>

记录重要项目的指标；你也可以创建一个私人的 Slack 频道来记录工作和成就

<details><summary>Original English</summary>

Log your metrics for significant projects; you can also create a private Slack channel to log work and achievements

</details>

向团队发送极棒的状态更新：大多数人几乎不在这上面花心思。所以，别做“大多数人”

<details><summary>Original English</summary>

Send awesome status updates to your team: most people put little to no effort into them. So, don’t be ‘most people’

</details>

只要有可能就做演示。

<details><summary>Original English</summary>

Do demos whenever possible.

</details>

主动发送状态更新：填补信息真空，尤其是在组织混乱的项目中

<details><summary>Original English</summary>

Do unprompted status updates: fill the vacuum, especially on disorganized projects

</details>

拥有一个“标志性举措”：一个对所有参与者都非常有帮助的活动、项目或流程。swyx [分享了几个例子](https://learninpublic.org/chapters/tactics-marketing-yourself)

<details><summary>Original English</summary>

Have a “signature initiative”: an event, project, or process that’s deeply helpful for everyone involved. swyx [shares several examples](https://learninpublic.org/chapters/tactics-marketing-yourself)

</details>

8. 你的第二篇（或第五篇！）博客文章可能会成为最重要的一篇。swyx 引用了 Ben Thompson 的观察：你发表的第一篇文章可能会登上 Hacker News，但下一篇才是让点进你博客的读者继续读下去的关键。

<details><summary>Original English</summary>

8. Your second (or fifth!) blog post might become the most important. swyx credits Ben Thompson with the observation that the first article you publish might reach Hacker News, but the next one is what will keep a reader who clicked on your blog reading.

</details>

从个人经验来看，这确实有道理：我第一篇引起更广泛读者共鸣的文章是《[A comment is an invitation for refactoring](https://blog.pragmaticengineer.com/a-comment-is-an-invitation-for-refactoring/)》，那是我在[自己博客](https://blog.pragmaticengineer.com/)上发表的第五篇文章。

<details><summary>Original English</summary>

Speaking from personal experience, there’s truth in this: my first-ever article that resonated with a wider audience was ‘[A comment is an invitation for refactoring](https://blog.pragmaticengineer.com/a-comment-is-an-invitation-for-refactoring/),’ and it was the fifth I published [on my blog](https://blog.pragmaticengineer.com/).

</details>

9. AI 工程师的崛起：为什么 swyx 对这一趋势如此笃定？2023 年，他写了《[The Rise of the AI Engineer](https://latent.space/p/ai-engineer/)》：

<details><summary>Original English</summary>

9. The Rise of the AI Engineer: why was swyx so certain about this trend? In 2023, he wrote [The Rise of the AI Engineer](https://latent.space/p/ai-engineer/):

</details>

[![](https://substackcdn.com/image/fetch/$s_!gHdR!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6ea5dd0b-b8ea-4cdd-b162-2e7be4b78bdf_1005x317.png)](https://substackcdn.com/image/fetch/$s_!gHdR!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6ea5dd0b-b8ea-4cdd-b162-2e7be4b78bdf_1005x317.png)

swyx 对“AI 工程师”定位的心智模型。来源：[swyx](https://latent.space/p/ai-engineer/)

<details><summary>Original English</summary>

Mental model of where swyx places the “AI engineer.” Source: [swyx](https://latent.space/p/ai-engineer/)

</details>

他花了两个月打磨这篇文章，理清思路并收集反馈。等到初稿完成时，swyx 从自己的写作和他人的反馈中确信，他的论点是正确的。于是，他花 4 万美元买下了 ai.engineer 域名，并开始组织“AI Engineer”系列会议，该会议后来成为了全球最大的 AI 开发者大会。

<details><summary>Original English</summary>

He spent two months on the article, solidifying his thinking and getting feedback. By the time the draft was ready, swyx was convinced – from his writing and the feedback from others – that his thesis was correct. So, he purchased the ai.engineer domain for $40,000, and started to organize the “AI Engineer” conference series, which has since become the world’s largest AI developer conference.

</details>

10. 给别人拒绝你的机会。Shawn 至今仍在想“如果当初”他在 Vercel 还很小的时候就申请了会怎样——以及他为什么说服了自己放弃。Vercel 创始人兼 CEO Guillermo Rauch 后来告诉他，凭他公开做出的贡献，他当时会毫不犹豫地录用他。所以，swyx 对目前正在犹豫是否要申请某份工作或抓住某个机会的人给出了建议：

<details><summary>Original English</summary>

10. Give others the chance to reject you. Shawn still wonders “what if” he had applied to Vercel when the company was small – and why he talked himself out of it. Vercel founder and CEO, Guillermo Rauch, later told him that he’d have hired him in a heartbeat due to his public contributions. So, swyx has advice for anyone currently “on the fence” about applying for a job, or taking a swing at an opportunity:

</details>

> “如果你已经对[某个机会]很着迷了，就去试试；至少给他们一个拒绝你的机会。现在很多来找我寻求建议的人，我都会对他们说这句话：‘给他们拒绝你的机会。不要自己拒绝自己。’”

<details><summary>Original English</summary>

> “If you’re already obsessed with [an opportunity], just try; at least give them the chance to reject you. That’s something I tell a lot of people now when they come to me for advice: “Give them the chance to reject you. Don’t reject yourself.”

</details>

11. 你“创造”的运气越多，你肯定会错过的也越多。这没关系！我们对话中有很大一部分都在讲 swyx 错过绝佳运气的经历。我们梳理了他所说的那些“世代级失误”：Anthropic、Vercel、比实际加入时间早好几年就加入 Temporal 的机会等等。

<details><summary>Original English</summary>

11. The more luck you “create,” the more you will surely miss. And that’s okay! A good part of our conversation featured stories of when swyx missed out on being incredibly lucky.” We went through his “generational fumbles” as he terms them: Anthropic, Vercel, joining Temporal years before he did, etc.

</details>

我自己的看法是，这一切都很正常：预测未来很难，所以如果你错过了一些事后（现在！）看来很后悔的机会，别太自责。它们恰恰说明你走在正确的道路上，所以继续做你在做的事，分享你所知道的，并继续帮助他人。

<details><summary>Original English</summary>

My own view is that this is all normal: it’s hard to predict the future, so don’t beat yourself up too much if you miss some (now!) opportunities that you regret in hindsight. They show you were on the right track, so keep doing what you’re doing, sharing what you know, and keep helping others.

</details>

希望 Pragmatic Engineer 播客今年的这最后一期节目，能在我们迈向 2027 年时带来一些启发。就此祝大家：新年快乐！

<details><summary>Original English</summary>

I hope this final episode of the Pragmatic Engineer podcast serves as inspiration as we head into 2027. With that: Happy New Year!

</details>

你可以在 swyx 免费阅读的在线书籍《[Learn in Public](https://swyx.io/learn-in-public)》中看到他更多的心智模型和建议

<details><summary>Original English</summary>

You can read more of swyx’s mental models and advice in his free-to-read online book: [Learn in Public](https://swyx.io/learn-in-public)

</details>

### 与本期节目相关的 Pragmatic Engineer 深度文章（The Pragmatic Engineer deepdives relevant for this episode）

• [AI 工程技术栈](https://newsletter.pragmaticengineer.com/p/the-ai-engineering-stack)

<details><summary>Original English</summary>

• [The AI Engineering Stack](https://newsletter.pragmaticengineer.com/p/the-ai-engineering-stack)

</details>

• [成为更好的写作者](https://newsletter.pragmaticengineer.com/p/becoming-a-better-writer)

<details><summary>Original English</summary>

• [Becoming a Better Writer](https://newsletter.pragmaticengineer.com/p/becoming-a-better-writer)

</details>

• [什么是推理工程？深度解析](https://newsletter.pragmaticengineer.com/p/what-is-inference-engineering)

<details><summary>Original English</summary>

• [What is inference engineering? Deepdive](https://newsletter.pragmaticengineer.com/p/what-is-inference-engineering)

</details>

• [作为创始工程师蓬勃发展：一线经验教训](https://newsletter.pragmaticengineer.com/p/thriving-as-a-founding-engineer)

<details><summary>Original English</summary>

• [Thriving as a Founding Engineer: Lessons from the Trenches](https://newsletter.pragmaticengineer.com/p/thriving-as-a-founding-engineer)

</details>

• [从软件工程师到 AI 工程师](https://newsletter.pragmaticengineer.com/p/from-software-engineer-to-ai-engineer) —— 与 Janvi Kalra

<details><summary>Original English</summary>

• [From Software Engineer to AI Engineer](https://newsletter.pragmaticengineer.com/p/from-software-engineer-to-ai-engineer) – with Janvi Kalra

</details>

• [在 AI 初创公司担任创始工程师](https://newsletter.pragmaticengineer.com/p/being-a-founding-engineer-at-an-ai) —— 与 Michelle Lim

<details><summary>Original English</summary>

• [Being a founding engineer at an AI startup](https://newsletter.pragmaticengineer.com/p/being-a-founding-engineer-at-an-ai) – with Michelle Lim

</details>

• [从 IDE 到 AI Agent](https://newsletter.pragmaticengineer.com/p/from-ides-to-ai-agents-with-steve) 与 Steve Yegge

<details><summary>Original English</summary>

• [From IDEs to AI Agents](https://newsletter.pragmaticengineer.com/p/from-ides-to-ai-agents-with-steve) with Steve Yegge

</details>

• [Anthropic 构建软件的方式正在如何改变](https://newsletter.pragmaticengineer.com/p/inside-anthropic)

<details><summary>Original English</summary>

• [How building software is changing at Anthropic](https://newsletter.pragmaticengineer.com/p/inside-anthropic)

</details>

### 时间戳（Timestamps）

[00:00](https://www.youtube.com/watch?v=iz4N7v1awbY) 开场

<details><summary>Original English</summary>

[00:00](https://www.youtube.com/watch?v=iz4N7v1awbY) Intro

</details>

[03:26](https://www.youtube.com/watch?v=iz4N7v1awbY&t=206s) 从对冲基金到软件工程

<details><summary>Original English</summary>

[03:26](https://www.youtube.com/watch?v=iz4N7v1awbY&t=206s) From hedge funds to software engineering

</details>

[07:11](https://www.youtube.com/watch?v=iz4N7v1awbY&t=431s) 30 岁学编程

<details><summary>Original English</summary>

[07:11](https://www.youtube.com/watch?v=iz4N7v1awbY&t=431s) Learning to code at 30

</details>

[10:56](https://www.youtube.com/watch?v=iz4N7v1awbY&t=656s) Netlify、AWS 和《The Coding Career Handbook》

<details><summary>Original English</summary>

[10:56](https://www.youtube.com/watch?v=iz4N7v1awbY&t=656s) Netlify, AWS, and The Coding Career Handbook

</details>

[13:47](https://www.youtube.com/watch?v=iz4N7v1awbY&t=827s&pp=0gcJCWYAwfN6Pr3D) 为什么前端工程师会被编程 agent 吸引

<details><summary>Original English</summary>

[13:47](https://www.youtube.com/watch?v=iz4N7v1awbY&t=827s&pp=0gcJCWYAwfN6Pr3D) Why frontend engineers gravitated to coding agents

</details>

[15:10](https://www.youtube.com/watch?v=iz4N7v1awbY&t=910s) 在一件事上建立声誉

<details><summary>Original English</summary>

[15:10](https://www.youtube.com/watch?v=iz4N7v1awbY&t=910s) Build a reputation for one thing

</details>

[17:34](https://www.youtube.com/watch?v=iz4N7v1awbY&t=1054s) 公开学习

<details><summary>Original English</summary>

[17:34](https://www.youtube.com/watch?v=iz4N7v1awbY&t=1054s) Learning in public

</details>

[21:50](https://www.youtube.com/watch?v=iz4N7v1awbY&t=1310s) 被人注意到

<details><summary>Original English</summary>

[21:50](https://www.youtube.com/watch?v=iz4N7v1awbY&t=1310s) Getting noticed

</details>

[24:13](https://www.youtube.com/watch?v=iz4N7v1awbY&t=1453s) 四种运气

<details><summary>Original English</summary>

[24:13](https://www.youtube.com/watch?v=iz4N7v1awbY&t=1453s) The four kinds of luck

</details>

[31:34](https://www.youtube.com/watch?v=iz4N7v1awbY&t=1894s) AI 工程师的崛起

<details><summary>Original English</summary>

[31:34](https://www.youtube.com/watch?v=iz4N7v1awbY&t=1894s) The rise of the AI engineer

</details>

[39:43](https://www.youtube.com/watch?v=iz4N7v1awbY&t=2383s) 像对待投资论点一样对待 AI 工程

<details><summary>Original English</summary>

[39:43](https://www.youtube.com/watch?v=iz4N7v1awbY&t=2383s) Treating AI engineering like an investment thesis

</details>

[46:37](https://www.youtube.com/watch?v=iz4N7v1awbY&t=2797s) AI 工程的瓶颈

<details><summary>Original English</summary>

[46:37](https://www.youtube.com/watch?v=iz4N7v1awbY&t=2797s) AI engineering bottlenecks

</details>

[51:53](https://www.youtube.com/watch?v=iz4N7v1awbY&t=3113s&pp=0gcJCWYAwfN6Pr3D) NeurIPS

[1:00:52](https://www.youtube.com/watch?v=iz4N7v1awbY&t=3652s) 世代级职业失误：Anthropic 和 Cursor

<details><summary>Original English</summary>

[1:00:52](https://www.youtube.com/watch?v=iz4N7v1awbY&t=3652s) Generational career fumbles: Anthropic and Cursor

</details>

[1:05:52](https://www.youtube.com/watch?v=iz4N7v1awbY&t=3952s) Cognition

[1:09:43](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4183s) Fireworks AI 与推理机会

<details><summary>Original English</summary>

[1:09:43](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4183s) Fireworks AI and the inference opportunity

</details>

[1:12:26](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4346s&pp=0gcJCWYAwfN6Pr3D) Temporal

[1:14:21](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4461s) 为什么 swyx 从未申请过 Vercel

<details><summary>Original English</summary>

[1:14:21](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4461s) Why swyx never applied to Vercel

</details>

[1:15:58](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4558s&pp=0gcJCWYAwfN6Pr3D) 优秀的 AI 工程师有什么共同点

<details><summary>Original English</summary>

[1:15:58](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4558s&pp=0gcJCWYAwfN6Pr3D) What great AI engineers have in common

</details>

[1:18:33](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4713s) 作为工程师的野心

<details><summary>Original English</summary>

[1:18:33](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4713s) Ambition as an engineer

</details>

[1:23:03](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4983s) 建设社区

<details><summary>Original English</summary>

[1:23:03](https://www.youtube.com/watch?v=iz4N7v1awbY&t=4983s) Building a community

</details>

[1:29:05](https://www.youtube.com/watch?v=iz4N7v1awbY&t=5345s) 给担心 AI 的工程师们的建议

<details><summary>Original English</summary>

[1:29:05](https://www.youtube.com/watch?v=iz4N7v1awbY&t=5345s) Advice for engineers worried about AI

</details>

[1:29:40](https://www.youtube.com/watch?v=iz4N7v1awbY&t=5380s) 总结收获与年终寄语

<details><summary>Original English</summary>

[1:29:40](https://www.youtube.com/watch?v=iz4N7v1awbY&t=5380s) Closing takeaways and a year-end note

</details>

### 参考资料（References）

在哪里可以找到 swyx：

<details><summary>Original English</summary>

Where to find swyx:

</details>

• 网站：[https://swyx.io/](https://swyx.io/)

<details><summary>Original English</summary>

• Website: [https://swyx.io/](https://swyx.io/)

</details>

• Latent Space 播客和 newsletter：[https://latent.space/](https://latent.space/)

<details><summary>Original English</summary>

• Latent Space podcast and newsletter: [https://latent.space/](https://latent.space/)

</details>

• AI Engineer 大会和演讲：[https://ai.engineer/](https://ai.engineer/)

<details><summary>Original English</summary>

• AI Engineer conferences and talks: [https://ai.engineer/](https://ai.engineer/)

</details>

• X: [https://x.com/swyx](https://x.com/swyx)

• LinkedIn: [https://www.linkedin.com/in/shawnswyxwang/](https://www.linkedin.com/in/shawnswyxwang/)

• GitHub: [https://github.com/sw-yx](https://github.com/sw-yx)

书籍推荐

<details><summary>Original English</summary>

Book recommendations

</details>

• Shawn “swyx” Wang 著《The Coding Career Handbook》：[https://learninpublic.org](https://learninpublic.org/)

<details><summary>Original English</summary>

• The Coding Career Handbook by Shawn “swyx” Wang: [https://learninpublic.org](https://learninpublic.org/)

</details>

• Gergely Orosz 著《The Tech Resume Inside Out》：[https://thetechresume.com](https://thetechresume.com/)

<details><summary>Original English</summary>

• The Tech Resume Inside Out by Gergely Orosz: [https://thetechresume.com](https://thetechresume.com/)

</details>

链接

<details><summary>Original English</summary>

Links

</details>

• Learn in Public: [https://swyx.io/learn-in-public](https://swyx.io/learn-in-public)

• [The Rise of the AI Engineer](https://latent.space/p/ai-engineer/)

• 如何创造运气：[https://swyx.io/create-luck](https://swyx.io/create-luck)

<details><summary>Original English</summary>

• How to Create Luck: [https://swyx.io/create-luck](https://swyx.io/create-luck)

</details>

• 捡起别人放下的东西：[https://swyx.io/puwtpd](https://swyx.io/puwtpd)

<details><summary>Original English</summary>

• Pick Up What They Put Down: [https://swyx.io/puwtpd](https://swyx.io/puwtpd)

</details>

• Learning Gears: [https://learninpublic.org/chapters/strategy-learning-gears.html](https://learninpublic.org/chapters/strategy-learning-gears.html)

• 营销自己（无需成为名人）：[https://learninpublic.org/chapters/tactics-marketing-yourself](https://learninpublic.org/chapters/tactics-marketing-yourself)

<details><summary>Original English</summary>

• Marketing Yourself (without Being a Celebrity): [https://learninpublic.org/chapters/tactics-marketing-yourself](https://learninpublic.org/chapters/tactics-marketing-yourself)

</details>

• The Tiny Teams Playbook: [https://latent.space/p/tiny/](https://latent.space/p/tiny/)

• The Inference Inflection: [https://latent.space/p/ainews-the-inference-inflection/](https://latent.space/p/ainews-the-inference-inflection/)

• [与 Swyx 和 Randall 的职业对谈](https://open.spotify.com/show/4Ayi17U4ADqzMrYLFscYvG)

<details><summary>Original English</summary>

• [Career Chats with Swyx and Randall](https://open.spotify.com/show/4Ayi17U4ADqzMrYLFscYvG)

</details>

• The Pragmatic Engineer 播客上的《[与 Sean Goedecke 聊聊在大厂交付项目](https://newsletter.pragmaticengineer.com/p/shipping-projects-at-big-tech-with)》

<details><summary>Original English</summary>

• [Shipping Projects at Big Tech with Sean Goedecke](https://newsletter.pragmaticengineer.com/p/shipping-projects-at-big-tech-with) on The Pragmatic Engineer Podcast

</details>

• Latent Space 上的《[与 TypeSafe 联合创始人兼 CEO Diogo Almeida 聊聊为什么我无法在 OpenAI 构建 Jev](https://www.youtube.com/watch?v=cFx9Z3ZXca0)》

<details><summary>Original English</summary>

• [Why I couldn’t build Jev at OpenAI with Diogo Almeida](https://www.youtube.com/watch?v=cFx9Z3ZXca0), TypeSafe co-founder and CEO, on Latent Space

</details>

• Latent Space 采访 Aman Sanger 的 Cursor 期节目：[https://latent.space/p/cursor/](https://latent.space/p/cursor/)

<details><summary>Original English</summary>

• Latent Space’s Cursor episode with Aman Sanger: [https://latent.space/p/cursor/](https://latent.space/p/cursor/)

</details>

• Latent Space Cooking: [https://www.youtube.com/playlist?list=PLRXcLZforLwc](https://www.youtube.com/playlist?list=PLRXcLZforLwc)

• TBPN: [https://tbpn.com](https://tbpn.com/)

• Gergely 的《A Comment Is An Invitation For Refactoring》：[https://blog.pragmaticengineer.com/a-comment-is-an-invitation-for-refactoring/](https://blog.pragmaticengineer.com/a-comment-is-an-invitation-for-refactoring/)

<details><summary>Original English</summary>

• Gergely’s A Comment Is An Invitation For Refactoring: [https://blog.pragmaticengineer.com/a-comment-is-an-invitation-for-refactoring/](https://blog.pragmaticengineer.com/a-comment-is-an-invitation-for-refactoring/)

</details>

• Maxime Beauchemin 的《The Rise of the Data Engineer》：[https://medium.com/free-code-camp/the-rise-of-the-data-engineer-91be18f1e603](https://medium.com/free-code-camp/the-rise-of-the-data-engineer-91be18f1e603)

<details><summary>Original English</summary>

• Maxime Beauchemin’s The Rise of the Data Engineer: [https://medium.com/free-code-camp/the-rise-of-the-data-engineer-91be18f1e603](https://medium.com/free-code-camp/the-rise-of-the-data-engineer-91be18f1e603)

</details>

• Ben Thompson 的《What Clayton Christensen Got Wrong》：[https://stratechery.com/2013/clayton-christensen-got-wrong/](https://stratechery.com/2013/clayton-christensen-got-wrong/)

<details><summary>Original English</summary>

• Ben Thompson’s What Clayton Christensen Got Wrong: [https://stratechery.com/2013/clayton-christensen-got-wrong/](https://stratechery.com/2013/clayton-christensen-got-wrong/)

</details>

• Anthropic 如何安全地推出全球排名第一的 LLM：将大脑与双手分离：[https://latent.space/p/how_anthropic_ships_the_1_llm_in_the_world_safely_separating_the_brain_from_the_hands/](https://latent.space/p/how_anthropic_ships_the_1_llm_in_the_world_safely_separating_the_brain_from_the_hands/)

<details><summary>Original English</summary>

• How Anthropic ships the #1 LLM in the World safely: Separating the Brain from the Hands: [https://latent.space/p/how_anthropic_ships_the_1_llm_in_the_world_safely_separating_the_brain_from_the_hands/](https://latent.space/p/how_anthropic_ships_the_1_llm_in_the_world_safely_separating_the_brain_from_the_hands/)

</details>

• Steve Yegge 在 AI Engineer 上的演讲《Software Factories – Escape from Trash Mountain》：[https://ai.engineer/code/2026/talks/steve-yegge](https://ai.engineer/code/2026/talks/steve-yegge)

<details><summary>Original English</summary>

• Steve Yegge’s Software Factories – Escape from Trash Mountain at AI Engineer: [https://ai.engineer/code/2026/talks/steve-yegge](https://ai.engineer/code/2026/talks/steve-yegge)

</details>

• NeurIPS: [https://neurips.cc/](https://neurips.cc/)

• GDC: [https://gdconf.com/](https://gdconf.com/)

• AI Engineer 大会和演讲：[https://ai.engineer](https://ai.engineer/)

<details><summary>Original English</summary>

• AI Engineer conferences and talks: [https://ai.engineer](https://ai.engineer/)

</details>

技术、工具与厂商：

<details><summary>Original English</summary>

Technologies, tools, and vendors:

</details>

• React TypeScript Cheat Sheet: [https://github.com/tsiq-swyx/react-typescript-cheatsheet](https://github.com/tsiq-swyx/react-typescript-cheatsheet)

• The Twelve-Factor App: [https://12factor.net](https://12factor.net/)

• Cognition 和 Devin：[https://cognition.ai/](https://cognition.ai/)

<details><summary>Original English</summary>

• Cognition and Devin: [https://cognition.ai/](https://cognition.ai/)

</details>

• Fireworks AI: [https://fireworks.ai/](https://fireworks.ai/)

• Temporal: [https://temporal.io](https://temporal.io/)

• Vercel: [https://vercel.com/](https://vercel.com/)

—

制作与营销：[Pen Name](https://penname.co/)。

<details><summary>Original English</summary>

Production and marketing by [Pen Name](https://penname.co/).

</details>