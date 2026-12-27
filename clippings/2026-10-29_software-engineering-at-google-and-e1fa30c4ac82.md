---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/software-engineering-at-google-and
web_feed:
  articleId: cmxn9b5nz000ixvyeeiqfptps
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/software-engineering-at-google-and
  sourceUrl: https://newsletter.pragmaticengineer.com/p/software-engineering-at-google-and
speaker: The Pragmatic Engineer
title: 与 Titus Winters 聊 Google 的软件工程与计算机科学教育
original_title: Software engineering at Google & CS education with Titus Winters
date: '2026-10-29'
summary: 本文记录了《The Pragmatic Engineer》播客对Titus Winters的访谈，探讨了Google的大规模软件工程实践与计算机科学教育。Titus分享了Google在2.5亿行C++代码库中进行重构、强制自动化测试以及建立“可读性”代码审查程序的经验，强调心理安全和代码质量。针对AI时代，他指出虽然代码产出增加但故障率上升，AI的真正价值在于实现以前不可行的雄心勃勃的项目。此外，他批评美国本科CS课程过时，建议改革教育以重视测试与验证，并建议初级工程师通过独特的热情项目而非追逐热点来脱颖而出。
area: work-career
category: career-development
tags:
  - software-engineering
  - google
  - ai-impact
  - cs-education
  - career-advice
people:
  - Titus Winters
  - Gergely Orosz
companies_orgs:
  - Google
  - Adobe
  - ACM
  - IEEE
  - The Pragmatic Engineer
products_models:
  - Abseil
  - Clang
  - MapReduce
  - Clang-format
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

Titus Winters 分享了在 Google 这种规模下进行工程实践的经验，并探讨了 AI 如何重塑开发者生产力和计算机科学教育。

<details><summary>Original English</summary>

Titus Winters shares lessons from engineering at Google’s scale and explores how AI is reshaping developer productivity and computer science education.

</details>

在开始之前：我本周和下周在旧金山，将举办以下免费活动（需要注册）。如果你在附近，希望能在一场活动中见到你：

<details><summary>Original English</summary>

Before we start: I’m in SF this week and next, hosting these free-to-attend events (registration required). If you’re in the area, hopefully I'll see you at one of them:

</details>

[The Pragmatic Engineer Unplugged](https://luma.com/pragmatic-engineer-unplugged)：周三（11 月 4 日），下午 5:00 至 7:30。嘉宾包括 Diogo Almeida（Jev 的创始人、ChatGPT 的共同发明人）和 Bryan Cantrill（Oxide 联合创始人兼 CTO）。我们还有剩余名额，[在此报名](https://luma.com/pragmatic-engineer-unplugged)。

<details><summary>Original English</summary>

[The Pragmatic Engineer Unplugged](https://luma.com/pragmatic-engineer-unplugged): Wednesday (4 Nov), 5pm-7:30pm. With Diogo Almeida (creator of Jev & co-inventor of ChatGPT), and Bryan Cantrill (cofounder and CTO of Oxide). We still have space left, [RSVP here](https://luma.com/pragmatic-engineer-unplugged).

</details>

[System Update](https://luma.com/systemupdate)：周四（11 月 5 日），下午 5:00 至 8:00。我们还剩最后几个名额，[在此报名](https://luma.com/systemupdate)。

<details><summary>Original English</summary>

[System Update](https://luma.com/systemupdate): Thursday (5 Nov) 5pm-8pm. We have some last spots left, [RSVP here](https://luma.com/systemupdate).

</details>

现在即可在 [YouTube](https://youtu.be/mQu0zN4IvSI)、[Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199) 和 [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD) 上收听和观看。本期节目的文字稿在页面顶部，时间戳在页面底部。

<details><summary>Original English</summary>

Listen and watch now on [YouTube](https://youtu.be/mQu0zN4IvSI), [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199), and [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD). See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

</details>

### 本期赞助商（Brought to You by）

![](https://substackcdn.com/image/fetch/$s_!Qhi0!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1228ff6a-514b-4643-9360-02cda14dc5ac_800x70.png)

• [turbopuffer](http://turbopuffer.com/pragmatic) – tpuf 工程团队正从第一性原理出发，彻底重新设计他们的存储架构，而且他们把整个过程都记录了下来！他们取得了惊人的进展，来看看：[turbopuffer.com/v3](http://turbopuffer.com/v3)

<details><summary>Original English</summary>

• [turbopuffer](http://turbopuffer.com/pragmatic) – The tpuf eng team is completely redesigning their storage architecture from first principles. And they’re documenting all of it! They made epic progress, take a look: [turbopuffer.com/v3](http://turbopuffer.com/v3)

</details>

• [Linear](https://linear.app/pragmatic) – 对我们开发者来说，最大的挑战之一就是要审查的代码量实在太大。Linear Diffs 是一项新功能，让你在 Linear 内部审查 PR，所有上下文都集中在一处。它还支持 stacked PR。[了解详情](https://linear.app/pragmatic)

<details><summary>Original English</summary>

• [Linear](https://linear.app/pragmatic) – one of the big challenges for us devs is the sheer amount of code to review. Linear Diffs is a new feature to review PRs inside of Linear, with all the context in one place. It also supports stacked PRs. [Check it out](https://linear.app/pragmatic)

</details>

• [WorkOS](https://workos.com/) – WorkOS 打造了 Airlock，这是面向 AI agent 的授权层。它会根据 agent 的意图和你的规则评估每个请求，然后选择放行、拒绝，或者转交人工处理。支持 Claude Code、Codex 和 MCP 网关。[体验一下](http://workos.com/airlock)

<details><summary>Original English</summary>

• [WorkOS](https://workos.com/) – WorkOS built Airlock, the authorization layer for AI agents. It evaluates every request against the agent’s intent + your rules and either allows it, denies it, or routes it to a human. Works with Claude Code, Codex & MCP gateways. [Give it a spin](http://workos.com/airlock)

</details>

### 本期内容（In this episode）

一位曾参与制定当今软件工程课程的工程师，如今却说要把其中几乎所有内容都推倒重来。这种矛盾的根源是什么？我们从《[Google 软件工程](https://www.oreilly.com/library/view/software-engineering-at/9781492082781)》第一作者那里寻找答案。

<details><summary>Original English</summary>

An engineer who helped create today’s software engineering curriculum now says to burn down almost all of it. What’s the cause of this contradiction? We find out from the lead author of [Software Engineering at Google](https://www.oreilly.com/library/view/software-engineering-at/9781492082781).

</details>

[Titus Winters](https://www.linkedin.com/in/tituswinters/) 在 Google 工作了十多年，曾领导该公司的可读性（readability）项目，并构建了 Google 开源的基础 C++ 库 [Abseil](https://abseil.io/)。他目前是 Adobe 的高级首席科学家，专注于开发者体验和生产力。

<details><summary>Original English</summary>

[Titus Winters](https://www.linkedin.com/in/tituswinters/) spent more than a decade at Google, where he led its readability program and built [Abseil](https://abseil.io/), Google’s open-sourced foundational C++ libraries. He is currently a Senior Principal Scientist at Adobe, where he focuses on developer experience and productivity.

</details>

在本期 The Pragmatic Engineer 播客中，我和 Titus 讨论了他的团队如何在 Google 2.5 亿行 C++ 代码库中完成大规模重构项目，为什么 Google 将测试设为强制要求，以及他在更新 ACM/IEEE 本科计算机科学课程指南方面的工作。

<details><summary>Original English</summary>

In this episode of The Pragmatic Engineer podcast, Titus and I discuss how his team tackled a massive refactoring project across Google’s 250-million-line C++ codebase, why Google made testing mandatory, and his work on updating the ACM/IEEE undergraduate computer science curriculum guidelines.

</details>

我们还探讨了为什么传统生产力指标会漏掉 AI 带来的一些最大收益，计算机科学教育需要做出哪些改变，以及新工程师如何才能脱颖而出。

<details><summary>Original English</summary>

We also explore why traditional productivity metrics miss some of AI’s biggest benefits, what needs to change in CS education, and how new engineers can stand out.

</details>

### 与 Titus 对话的要点（Takeaways from the conversation with Titus）

<https://www.youtube.com/watch?v=mQu0zN4IvSI>

Titus 是一位思想深邃的人，也参与过一些非常有趣的项目。以下是我从我们的聊天中总结出的 12 个突出要点。

<details><summary>Original English</summary>

Titus is a deep thinker and has worked on some very interesting projects. Here are 12 things that stick out to me from our chat.

</details>

1. 重构超过 2.5 亿行 C++ 代码，是史上规模最大的重构任务吗？这件事发生在 2010 年的 Google，当时 Titus 加入这家搜索巨头才几个月。一封内部邮件征集志愿者，帮忙清理旧的 C++ 代码，其中一部分还是最早的一批 Google 员工写的。

<details><summary>Original English</summary>

1. Was refactoring 250M+ lines of C++ code the largest refactoring task of all time? This happened at Google in 2010, a few months after Titus joined the search giant. An internal email asked for volunteers to help clean up old C++ code, some of it written by the very first Googlers.

</details>

一个十几人的团队就这样组建起来了。当时 Google 有接近 2.5 亿行代码，由 10,000 名工程师共同编辑。Titus 回忆那次清理时说：“我们就像在更换帝国大厦的地基。我们既不能关闭大楼，也不能封锁交通。哦，对了，我们还在地下室发现了核废料。”

<details><summary>Original English</summary>

A team of a dozen people was assembled. Google had close to 250M lines of code at the time, edited by 10,000 engineers. Titus recalled the cleanup: “We were replacing the foundation of the Empire State Building. We were not allowed to close the building or block traffic. Oh, and we discovered nuclear waste in the basement.”

</details>

2. 这次重构是用先进的语言解析技术完成的，当时距离 LLM 的出现还很遥远。早在 2010 年，还没有 LLM 可以用来做这种巨型重构。团队是这样做的：

<details><summary>Original English</summary>

2. The refactoring was done with advanced language parsing techniques, long before LLMs existed. Back in 2010, there were no LLMs for this giant refactor. Here’s what the team did:

</details>

解析：在整个代码库上运行 MapReduce。mapper 将每个构建目标解析为抽象语法树

<details><summary>Original English</summary>

Parse: ran a MapReduce over the whole codebase. The mapper parsed every build target into an abstract syntax tree

</details>

匹配：在树中匹配精确的调用模式

<details><summary>Original English</summary>

Match: match exact call patterns in the tree

</details>

代码生成：生成要由机器执行的修改

<details><summary>Original English</summary>

Code generation: generated edits to be made by the machine

</details>

共存：让旧 API 和新 API 并行工作

<details><summary>Original English</summary>

Coexist: make the old API and new API work side-by-side

</details>

分片：一旦新 API 准备就绪，就按目录拆分修改，分批发送出去

<details><summary>Original English</summary>

Shard: once the new API is ready to go, split the edits by directory, and send them out in batches

</details>

拦截旧代码：确保没有人把旧模式复制回代码里

<details><summary>Original English</summary>

Block the old: make sure nobody copied the old pattern back into the code

</details>

删除：移除旧 API

<details><summary>Original English</summary>

Delete: remove the old API

</details>

[clang-format 工具包](https://clang.llvm.org/docs/ClangFormat.html)之所以存在，正是因为 Titus 和他的团队在这次重构中需要它。

<details><summary>Original English</summary>

The [clang-format toolkit](https://clang.llvm.org/docs/ClangFormat.html) exists because Titus and his team needed it for this refactor.

</details>

3. 在 Search 无法再定期发布后，Google 将自动化测试设为了强制要求。大约在 2007 年，Google 的旗舰产品 Search 已经无法保持每月一次的发布节奏，最多只能按季度发布到生产环境。

<details><summary>Original English</summary>

3. Google made automated tests mandatory after Search could no longer ship regularly. Around 2007, Search, the flagship product, was unable to ship at a monthly cadence any more, and the best they could ship to production was quarterly.

</details>

Google 里几乎每一项改动都会触及 Search 的代码，哪怕是 Gmail 的改动也不例外。为了收紧控制，Google 作为一个组织强制要求：每一次改动都必须附带测试。随着时间推移，Search 恢复了以往更快的发布节奏。

<details><summary>Original English</summary>

Almost every change at Google touched Search’s code, even things like a change to Gmail. To clamp down, Google, as an org, mandated that every change was to be accompanied by a test. Over time, Search returned to its former higher cadence.

</details>

4. Google 的可读性项目可能是科技界有史以来规模最大的教育项目。在 Google 提交一次代码改动，需要两个人通过代码审查（code review）来批准：

<details><summary>Original English</summary>

4. Google’s readability program might have been the largest educational program ever in tech. To make a code change at Google, two people need to sign off that change through a code review:

</details>

文件/项目的“owner”：团队中具备领域知识的人

<details><summary>Original English</summary>

An “owner” of the file/project: someone on the team with domain knowledge

</details>

“可读性”审查者：经过认证的工程师，在改动所使用的特定语言方面是“可读性”专家

<details><summary>Original English</summary>

A “readability” reviewer: an engineer certified to be a “readability” expert in the given language that the change was made in

</details>

Google 的第一位工程师 Craig Silverstein 曾经手把手带每位新入职的开发者完成他们的第一次改动。Java 团队把这种做法发展成了导师制，安排经验丰富的审查者以轮询的方式审查所有改动。很快，一套覆盖所有语言的正式可读性项目就建立起来了。三个月前 Titus 离开 Google 时，任何时候都有超过 10,000 名工程师正在参加可读性培训。别处还有比这更大的工程“课堂”吗？

<details><summary>Original English</summary>

Google’s first engineer, Craig Silverstein, walked each new dev hire through their first change. Java teams turned this approach into mentoring, where experienced reviewers were assigned to review all changes in a round-robin fashion. And soon enough, a formalized readability program was built for all languages. When Titus left Google three months ago, 10,000+ engineers were enrolled in readability at any given time. Has there ever been a bigger engineering “classroom” anywhere else?

</details>

5. 恐惧不能成为工程的基础。Titus 认为，如果一个代码库无法安全地做出有价值的改动，那它就是不可持续的。对代码库做改动时不应该心怀恐惧。拥有能捕获错误的合适“安全网”具有极高的战略价值，因为它能让团队无所畏惧地进行改动。

<details><summary>Original English</summary>

5. Fear is not an acceptable basis for engineering. Titus believes your codebase is unsustainable if it’s not possible to make a valuable change safely. There shouldn’t be fear about making a change to a codebase. Having the right “security nets” that catch errors is strategically very valuable because it enables teams to make changes without fear.

</details>

6. 有了 AI 之后，故障似乎在增加。Titus 和其他公司的工程师交流，大家看到的情况都一样：和一年前相比，代码产出大幅上升，故障也增加了大约 30%，而发布的功能数量却停滞不前。这看起来像是在原地踏步。从这个角度看，AI 并不是正面的；单看故障率，这项技术甚至可能是负面的。

<details><summary>Original English</summary>

6. With AI, outages seem to be going up. Titus talks to engineers at other companies and it’s the same picture: code output is up hugely versus a year ago, and outages are also up about 30%, while the number of features shipped is static. It seems like treading water. From that angle, it’s not positive for AI; based on outages alone, the technology could be a negative.

</details>

7. 另一方面，AI 让那些以前不切实际的雄心勃勃的项目成为可能。Titus 对 AI 作为净生产力提升工具持乐观态度，并认为人们关注的重点错了。在他看来，AI 的真正价值不在于用更快的速度重复以前做过的事，而在于去做你以前从未想过的事：那些雄心勃勃到过去根本不合算的项目！

<details><summary>Original English</summary>

7. On the other hand, AI makes ambitious projects possible that weren’t realistic without it. Titus is optimistic about AI as a net productivity boost, and reckons people are caring about the wrong things. He sees the real value of AI as not in repeating the same things as before at higher speed. Instead, it’s about doing things you never thought of before: projects so ambitious that they didn’t used to make sense!

</details>

8. 把美国本科计算机科学课程（大部分）推倒重来。Titus 是 2023 年 ACM/IEEE/AAAI 计算机科学课程指南指导委员会中唯一的一线工程师，他认为这份课程体系已经严重过时。他指责自 2000 年左右以来，课程内容基本没有实质性变化，而行业却变了很多。测试和验证被认为对新人重要得多，但它们在课程中却完全缺席。

<details><summary>Original English</summary>

8. Burn down the US undergrad CS curriculum (most of it). Titus was the only working engineer on the steering committee for the ACM/IEEE/AAAI CS curriculum guidelines in 2023, and believes the curriculum is hopelessly out of date. He accuses it of not having altered substantially since around 2000, while the industry has. Testing and verification are cited as mattering a lot more for new joiners, but they are absent from the curriculum.

</details>

Titus 预测，除非做出重大改革以使其紧跟现实，否则计算机科学专业的招生人数可能会下降，而专注于实用开发技能的软件工程项目将会吸引学生。

<details><summary>Original English</summary>

Unless major changes are made to make it relevant, computer science enrollment could fall and software engineering programs that focus on practical dev skills will be attractive to students – this is Titus’s forecast.

</details>

9. 在 AI 时代，“中间层”学生受冲击最大。计算机科学专业的教授告诉 Titus，学生分成了三类：

<details><summary>Original English</summary>

9. “Middle group” of students struggle most with AI. Professors in CS programs tell Titus that students divide into three groups:

</details>

最优秀的学生：比以往任何时候都更强，能够充分利用这位耐心且博学的导师，也就是 AI

<details><summary>Original English</summary>

The best are better than ever and take full advantage of a patient, knowledgeable tutor, aka the AI

</details>

中间层：教授们说，“最优秀”以下的学生几乎整体塌陷了，成绩低于 B 的学生往往根本不理解代码

<details><summary>Original English</summary>

The middle: professors say that everyone below the “best” have collapsed: students below a B grade tend to not understand code at all

</details>

最弱的学生：他们更容易追上中等水平——不过主要是靠用 AI 制造垃圾代码（slop）

<details><summary>Original English</summary>

The weakest: they can catch up to the middle of the pack easier – mostly by producing slop with AI, though.

</details>

我回母校做客座讲座时，教授们也告诉我类似的观察——按成绩算，“中等水平的学生”对课程的理解程度与往年相比低得令人失望。

<details><summary>Original English</summary>

When I did a guest lecture at my alma mater, professors told me similar observations – how the “middle of the pack students,” by grades, have disappointingly low understanding of the subject, compared to former years.

</details>

10. 给学生的 prompt 和测试打分，比盯着他们的代码更好。Titus 会关注学生在构建和验证软件时投入的思考过程，而不只是输出结果。

<details><summary>Original English</summary>

10. Grading students’ prompts and tests is better than focusing on their code. Titus would focus on the thinking processes students put into building and validating software, not just the output.

</details>

11. “记住安德鲁的斧头”——给初级工程师的建议。安德鲁用斧头砍倒了一棵树。还是说，是安德鲁的斧头砍倒了那棵树？Titus 说，砍树的是安德鲁，斧头只是实现他意志的工具。AI 也是如此：它是供你使用的工具，将这个工具拟人化会让我们脱离这种心态。

<details><summary>Original English</summary>

11. “Remember Andrew’s axe” – advice for junior engineers. Andrew chops down a tree with an axe. Or did Andrew’s axe chop down the tree? Titus says Andrew is the one who did it, and the axe is only a tool for his will. Similarly with AI: it’s a tool for you to use, and anthropomorphizing this tool takes us out of that mindset.

</details>

12. 想要成功，就不要照搬别人都在做的事！在我们对话快结束时，我问 Titus 会对大二学生说什么。这一段没有放进播客里，但我把它加在了这里！

<details><summary>Original English</summary>

12. To succeed, don’t copy what everyone else is doing! As our time came to an end, I asked Titus what he’d say to sophomore students. It’s a segment that did not make it into the podcast, but I’m adding it here!

</details>

> “我人生中的大部分成功，都来自于没有去做别人都在做的事情。如果你只是听什么热门、追逐几乎所有人都盯着的新鲜玩意，真的很难脱颖而出。
> 我最主要的建议是：找到一件你热爱的事，而且它不只是你以为大家简历上都会写的那种事，然后投入大量时间去做。找一个自己充满热情的项目，真正钻研进去。
> 比如，‘我该如何利用计算和 AI vibe coding 的新一代技术？’‘我该如何解决这个对我非常重要的问题？’‘或者我该如何通过游戏或艺术来表达自己？’你做的事情越具有你的独特性，你就越能脱颖而出；你做得越多，学到的也越多。”

<details><summary>Original English</summary>

> “Most of my success in life has come from not doing the thing that everyone else is doing. It is really incredibly hard to stand out if you are just listening to what is a hot topic and chasing the same shiny thing that literally everyone else is doing.
> My primary advice [is to] find something that you love that is not just the same thing that you assume is on everybody’s resume, and do a lot of that. Find a passion project, go really deep on it.
> Like, ‘how do I use computing and AI vibe coded new generation techniques?’ ‘How do I solve this problem that matters a lot to me?’ ‘Or how do I express myself through a game or art?’ The more that you do [something] that’s uniquely you, the more that you stand out, and the more that you do, the more that you learn.”

</details>

### 与本期节目相关的 The Pragmatic Engineer 深度文章（The Pragmatic Engineer deepdives relevant for this episode）

• [2026 年科技行业现状](https://newsletter.pragmaticengineer.com/p/the-state-of-the-tech-industry-in)

<details><summary>Original English</summary>

• [The state of the tech industry in 2026](https://newsletter.pragmaticengineer.com/p/the-state-of-the-tech-industry-in)

</details>

• [Google 工程文化内幕](https://newsletter.pragmaticengineer.com/p/google)

<details><summary>Original English</summary>

• [Inside Google’s Engineering Culture](https://newsletter.pragmaticengineer.com/p/google)

</details>

• [使用 AI agent 时，慢下来才能更快](https://newsletter.pragmaticengineer.com/p/ideas-slow-down-to-speed-up-when)

<details><summary>Original English</summary>

• [Slow down to speed up when working with AI agents](https://newsletter.pragmaticengineer.com/p/ideas-slow-down-to-speed-up-when)

</details>

• [衡量开发者生产力？对麦肯锡的回应](https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity)

<details><summary>Original English</summary>

• [Measuring developer productivity? A response to McKinsey](https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity)

</details>

• [科技公司如何衡量 AI 对软件开发的影响](https://newsletter.pragmaticengineer.com/p/how-tech-companies-measure-the-impact-of-ai)

<details><summary>Original English</summary>

• [How tech companies measure the impact of AI on software development](https://newsletter.pragmaticengineer.com/p/how-tech-companies-measure-the-impact-of-ai)

</details>

• [代码审查正在发生什么变化？](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)

<details><summary>Original English</summary>

• [What is happening with code reviews?](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)

</details>

• [当 AI 写了几乎所有代码，软件工程会怎样？](https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what)

<details><summary>Original English</summary>

• [When AI writes almost all code, what happens to software engineering?](https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what)

</details>

• [与 Nicole Forsgren 博士（DORA 创建者、SPACE 共同创建者）聊开发者生产力](https://newsletter.pragmaticengineer.com/p/developer-productivity-with-dr-nicole)

<details><summary>Original English</summary>

• [Developer productivity with Dr. Nicole Forsgren (creator of DORA, co-creator of SPACE)](https://newsletter.pragmaticengineer.com/p/developer-productivity-with-dr-nicole)

</details>

• [衡量 AI 对软件工程的影响——对话 Laura Tacho](https://newsletter.pragmaticengineer.com/p/measuring-the-impact-of-ai-on-software)

<details><summary>Original English</summary>

• [Measuring the impact of AI on software engineering – with Laura Tacho](https://newsletter.pragmaticengineer.com/p/measuring-the-impact-of-ai-on-software)

</details>

### 时间戳（Timestamps）

[00:00](https://www.youtube.com/watch?v=mQu0zN4IvSI) 开场

<details><summary>Original English</summary>

[00:00](https://www.youtube.com/watch?v=mQu0zN4IvSI) Intro

</details>

[07:01](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=421s) 入职 Google

<details><summary>Original English</summary>

[07:01](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=421s) Getting hired by Google

</details>

[09:48](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=588s) 在 Google 找到自己的定位

<details><summary>Original English</summary>

[09:48](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=588s) Finding his niche at Google

</details>

[14:32](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=872s) 为什么 Google 将测试设为强制要求

<details><summary>Original English</summary>

[14:32](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=872s) Why Google made testing mandatory

</details>

[17:45](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=1065s) 为什么新工程师害怕犯错

<details><summary>Original English</summary>

[17:45](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=1065s) Why new engineers fear making mistakes

</details>

[20:40](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=1240s) Abseil：Google 的 C++ 基础设施

<details><summary>Original English</summary>

[20:40](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=1240s) Abseil: C++ foundations at Google

</details>

[23:09](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=1389s) Google 的大规模 C++ 重构

<details><summary>Original English</summary>

[23:09](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=1389s) Google’s massive C++ refactoring

</details>

[30:48](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=1848s) 用 AI 进行重写

<details><summary>Original English</summary>

[30:48](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=1848s) AI for rewrites

</details>

[39:07](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=2347s&pp=0gcJCWMAwfN6Pr3D) 《Google 软件工程》这本书

<details><summary>Original English</summary>

[39:07](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=2347s&pp=0gcJCWMAwfN6Pr3D) Software Engineering at Google: the book

</details>

[43:10](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=2590s) Google 的可读性审查

<details><summary>Original English</summary>

[43:10](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=2590s) Google’s readability reviews

</details>

[47:18](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=2838s) 为什么团队依然重要

<details><summary>Original English</summary>

[47:18](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=2838s) Why teams still matter

</details>

[52:41](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=3161s) 心理安全感

<details><summary>Original English</summary>

[52:41](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=3161s) Psychological safety

</details>

[58:17](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=3497s) 裁员与文化

<details><summary>Original English</summary>

[58:17](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=3497s) Layoffs and culture

</details>

[1:02:11](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=3731s) 衡量开发者生产力

<details><summary>Original English</summary>

[1:02:11](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=3731s) Measuring developer productivity

</details>

[1:11:17](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=4277s) 重新思考计算机科学教育

<details><summary>Original English</summary>

[1:11:17](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=4277s) Rethinking CS education

</details>

[1:22:56](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=4976s) 应届毕业生应该学什么

<details><summary>Original English</summary>

[1:22:56](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=4976s) What new grads should learn

</details>

[1:32:08](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=5528s) Titus 心目中理想的软件工程课程

<details><summary>Original English</summary>

[1:32:08](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=5528s) Titus’s ideal software engineering curriculum

</details>

[1:36:27](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=5787s&pp=0gcJCWMAwfN6Pr3D) 进入科技行业的建议

<details><summary>Original English</summary>

[1:36:27](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=5787s&pp=0gcJCWMAwfN6Pr3D) Advice for breaking into tech

</details>

[1:38:35](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=5915s) 书籍推荐

<details><summary>Original English</summary>

[1:38:35](https://www.youtube.com/watch?v=mQu0zN4IvSI&t=5915s) Book recommendation

</details>

### 参考资料（References）

在哪里可以找到 Titus Winters：

<details><summary>Original English</summary>

Where to find Titus Winters:

</details>

• X: [https://x.com/TitusWinters](https://x.com/TitusWinters)

• LinkedIn: [https://www.linkedin.com/in/tituswinters](https://www.linkedin.com/in/tituswinters)

• GitHub: [https://github.com/tituswinters](https://github.com/tituswinters)

本期节目中提到的内容：

<details><summary>Original English</summary>

Mentions during the episode:

</details>

• QBasic: [https://en.wikipedia.org/wiki/QBasic](https://en.wikipedia.org/wiki/QBasic)

• Harvey Mudd College: [https://www.hmc.edu](https://www.hmc.edu/)

• UC Riverside: [https://ucr.edu](https://ucr.edu/)

• Universal Plug and Play (UPnP): [https://en.wikipedia.org/wiki/Universal_Plug_and_Play](https://en.wikipedia.org/wiki/Universal_Plug_and_Play)

• 远程过程调用（RPC）：[https://en.wikipedia.org/wiki/Remote_procedure_call](https://en.wikipedia.org/wiki/Remote_procedure_call)

<details><summary>Original English</summary>

• Remote procedure call (RPC): [https://en.wikipedia.org/wiki/Remote_procedure_call](https://en.wikipedia.org/wiki/Remote_procedure_call)

</details>

• 《Google 软件工程》（Titus Winters、Tom Manshreck、Hyrum Wright 著）：[O’Reilly](https://www.oreilly.com/library/view/software-engineering-at/9781492082781/) · [免费在线版](https://abseil.io/resources/swe-book)

<details><summary>Original English</summary>

• Software Engineering at Google by Titus Winters, Tom Manshreck, and Hyrum Wright: [O’Reilly](https://www.oreilly.com/library/view/software-engineering-at/9781492082781/) · [Free online edition](https://abseil.io/resources/swe-book)

</details>

• Abseil：[官网](https://abseil.io/) · [GitHub](https://github.com/abseil/abseil-cpp)

<details><summary>Original English</summary>

• Abseil: [Website](https://abseil.io/) · [GitHub](https://github.com/abseil/abseil-cpp)

</details>

• The Pulse：我们能从 Bun 借助 AI 快速重写为 Rust 中学到什么？：[https://newsletter.pragmaticengineer.com/p/the-pulse-what-can-we-learn-from](https://newsletter.pragmaticengineer.com/p/the-pulse-what-can-we-learn-from)

<details><summary>Original English</summary>

• The Pulse: What can we learn from Bun’s rapid Rust rewrite with AI?: [https://newsletter.pragmaticengineer.com/p/the-pulse-what-can-we-learn-from](https://newsletter.pragmaticengineer.com/p/the-pulse-what-can-we-learn-from)

</details>

• Bun：颠覆技术生态系统的经验教训：[https://blog.pragmaticengineer.com/bun-lessons-from-disrupting](https://blog.pragmaticengineer.com/bun-lessons-from-disrupting)

<details><summary>Original English</summary>

• Bun: lessons from disrupting a tech ecosystem: [https://blog.pragmaticengineer.com/bun-lessons-from-disrupting](https://blog.pragmaticengineer.com/bun-lessons-from-disrupting)

</details>

• Clang: [https://clang.llvm.org](https://clang.llvm.org/)

• 抽象语法树（AST）：[https://en.wikipedia.org/wiki/Abstract_syntax_tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree)

<details><summary>Original English</summary>

• Abstract syntax tree (AST): [https://en.wikipedia.org/wiki/Abstract_syntax_tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree)

</details>

• MapReduce: [https://en.wikipedia.org/wiki/MapReduce](https://en.wikipedia.org/wiki/MapReduce)

• ClangFormat: [https://clang.llvm.org/docs/ClangFormat.html](https://clang.llvm.org/docs/ClangFormat.html)

• OpenRewrite：[文档](https://docs.openrewrite.org/) · [GitHub](https://github.com/openrewrite/rewrite)

<details><summary>Original English</summary>

• OpenRewrite: [Documentation](https://docs.openrewrite.org/) · [GitHub](https://github.com/openrewrite/rewrite)

</details>

• BrontoSource: [https://www.brontosource.dev/](https://www.brontosource.dev/)

• ZTA：零 Token 架构 – Kelsey Hightower | PlatformCon 2026：

<details><summary>Original English</summary>

• ZTA: Zero Token Architecture – Kelsey Hightower | PlatformCon 2026:

</details>

<https://www.youtube.com/watch?v=A7WFt2JQ5sg>

• 与 Kelsey Hightower 聊 Kubernetes 以及功成身退：[https://newsletter.pragmaticengineer.com/p/kubernetes-and-retiring-at-the-top](https://newsletter.pragmaticengineer.com/p/kubernetes-and-retiring-at-the-top)

<details><summary>Original English</summary>

• Kubernetes and retiring at the top with Kelsey Hightower: [https://newsletter.pragmaticengineer.com/p/kubernetes-and-retiring-at-the-top](https://newsletter.pragmaticengineer.com/p/kubernetes-and-retiring-at-the-top)

</details>

• Google SRE 系列书籍：[https://sre.google/books/](https://sre.google/books/)

<details><summary>Original English</summary>

• Google SRE books: [https://sre.google/books/](https://sre.google/books/)

</details>

• Hyrum Wright 的网站：[https://www.hyrumwright.org](https://www.hyrumwright.org/)

<details><summary>Original English</summary>

• Hyrum Wright’s website: [https://www.hyrumwright.org](https://www.hyrumwright.org/)

</details>

• O’Reilly 上的 Tom Manshreck：[https://oreilly.com/pub/au/7955](https://oreilly.com/pub/au/7955)

<details><summary>Original English</summary>

• Tom Manshreck on O’Reilly: [https://oreilly.com/pub/au/7955](https://oreilly.com/pub/au/7955)

</details>

• Craig Silverstein: [https://en.wikipedia.org/wiki/Craig_Silverstein](https://en.wikipedia.org/wiki/Craig_Silverstein)

• 与 Boris Cherny 聊构建 Claude Code：[https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)

<details><summary>Original English</summary>

• Building Claude Code with Boris Cherny: [https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)

</details>

• DORA: [https://dora.dev](https://dora.dev/)

• 无指责复盘文化（Google SRE 书）：[https://sre.google/sre-book/postmortem-culture/](https://sre.google/sre-book/postmortem-culture/)

<details><summary>Original English</summary>

• Blameless postmortem culture (Google SRE book): [https://sre.google/sre-book/postmortem-culture/](https://sre.google/sre-book/postmortem-culture/)

</details>

• Cat Hicks 博士的网站：[https://www.drcathicks.com](https://www.drcathicks.com/)

<details><summary>Original English</summary>

• Dr. Cat Hicks’ website: [https://www.drcathicks.com](https://www.drcathicks.com/)

</details>

• 《软件团队心理学》（Cat Hicks 著）：[https://www.amazon.com/dp/B0GQTCL1J4](https://www.amazon.com/dp/B0GQTCL1J4)

<details><summary>Original English</summary>

• The Psychology of Software Teams by Cat Hicks: [https://www.amazon.com/dp/B0GQTCL1J4](https://www.amazon.com/dp/B0GQTCL1J4)

</details>

• Google 的平台工程：[https://www.oreilly.com/library/view/platform-engineering-at/9781098169428/](https://www.oreilly.com/library/view/platform-engineering-at/9781098169428/)

<details><summary>Original English</summary>

• Platform Engineering at Google: [https://www.oreilly.com/library/view/platform-engineering-at/9781098169428/](https://www.oreilly.com/library/view/platform-engineering-at/9781098169428/)

</details>

• 《人月神话》：[https://www.oreilly.com/library/view/mythical-man-month-the/0201835959/](https://www.oreilly.com/library/view/mythical-man-month-the/0201835959/)

<details><summary>Original English</summary>

• The Mythical Man-Month: [https://www.oreilly.com/library/view/mythical-man-month-the/0201835959/](https://www.oreilly.com/library/view/mythical-man-month-the/0201835959/)

</details>

• 囚徒困境（重复博弈）：[https://en.wikipedia.org/wiki/Prisoner%27s_dilemma](https://en.wikipedia.org/wiki/Prisoner%27s_dilemma)

<details><summary>Original English</summary>

• Prisoner’s dilemma (iterated): [https://en.wikipedia.org/wiki/Prisoner%27s_dilemma](https://en.wikipedia.org/wiki/Prisoner%27s_dilemma)

</details>

• Adobe 任命 Anil Chakravarthy 为 CEO，接替 Shantanu Narayen：[https://daringfireball.net/linked/2026/09/04/adobe-new-ceo](https://daringfireball.net/linked/2026/09/04/adobe-new-ceo)

<details><summary>Original English</summary>

• Adobe Names Anil Chakravarthy as CEO, Replacing Shantanu Narayen: [https://daringfireball.net/linked/2026/09/04/adobe-new-ceo](https://daringfireball.net/linked/2026/09/04/adobe-new-ceo)

</details>

• 是的，你可以衡量软件开发者生产力（麦肯锡）：[https://www.mckinsey.com/capabilities/people-and-organization/our-insights/yes-you-can-measure-software-developer-productivity](https://www.mckinsey.com/capabilities/people-and-organization/our-insights/yes-you-can-measure-software-developer-productivity)

<details><summary>Original English</summary>

• Yes, you can measure software developer productivity (McKinsey): [https://www.mckinsey.com/capabilities/people-and-organization/our-insights/yes-you-can-measure-software-developer-productivity](https://www.mckinsey.com/capabilities/people-and-organization/our-insights/yes-you-can-measure-software-developer-productivity)

</details>

• 衡量开发者生产力？对麦肯锡的回应：• [https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity](https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity)

<details><summary>Original English</summary>

• Measuring developer productivity? A response to McKinsey: • [https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity](https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity)

</details>

• 衡量开发者生产力？对麦肯锡的回应（第二部分）：[https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity-part-2](https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity-part-2)

<details><summary>Original English</summary>

• Measuring developer productivity? A response to McKinsey, Part 2: [https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity-part-2](https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity-part-2)

</details>

• Kent Beck 如何塑造软件工程行业：[YouTube](https://www.youtube.com/watch?v=ddHQQtjIOpw) · [通讯](https://newsletter.pragmaticengineer.com/p/how-kent-beck-shapes-the-software)

<details><summary>Original English</summary>

• How Kent Beck shapes the software engineering industry: [YouTube](https://www.youtube.com/watch?v=ddHQQtjIOpw) · [Newsletter](https://newsletter.pragmaticengineer.com/p/how-kent-beck-shapes-the-software)

</details>

与 Kent Beck 聊 TDD、AI agent 与编程：[https://newsletter.pragmaticengineer.com/p/tdd-ai-agents-and-coding-with-kent](https://newsletter.pragmaticengineer.com/p/tdd-ai-agents-and-coding-with-kent)

<details><summary>Original English</summary>

TDD, AI agents and coding with Kent Beck: [https://newsletter.pragmaticengineer.com/p/tdd-ai-agents-and-coding-with-kent](https://newsletter.pragmaticengineer.com/p/tdd-ai-agents-and-coding-with-kent)

</details>

• 群体智慧：[https://en.wikipedia.org/wiki/Wisdom_of_the_crowd](https://en.wikipedia.org/wiki/Wisdom_of_the_crowd)

<details><summary>Original English</summary>

• Wisdom of the crowd: [https://en.wikipedia.org/wiki/Wisdom_of_the_crowd](https://en.wikipedia.org/wiki/Wisdom_of_the_crowd)

</details>

• 开发、部署、运维：理解软件开发成本与价值的整体模型：[https://queue.acm.org/doi/full/10.1145/3733703](https://queue.acm.org/doi/full/10.1145/3733703)

<details><summary>Original English</summary>

• Develop, Deploy, Operate: A holistic model for understanding the costs and value of software development: [https://queue.acm.org/doi/full/10.1145/3733703](https://queue.acm.org/doi/full/10.1145/3733703)

</details>

• CS2023：ACM/IEEE-CS/AAAI 计算机科学课程体系：[https://csed.acm.org/](https://csed.acm.org/)

<details><summary>Original English</summary>

• CS2023: ACM/IEEE-CS/AAAI Computer Science Curricula: [https://csed.acm.org/](https://csed.acm.org/)

</details>

• 与 Peter Mattis 聊分布式数据库：[https://newsletter.pragmaticengineer.com/p/distributed-databases-with-peter](https://newsletter.pragmaticengineer.com/p/distributed-databases-with-peter)

<details><summary>Original English</summary>

• Distributed databases with Peter Mattis: [https://newsletter.pragmaticengineer.com/p/distributed-databases-with-peter](https://newsletter.pragmaticengineer.com/p/distributed-databases-with-peter)

</details>

• Cockroach Labs: [https://www.cockroachlabs.com](https://www.cockroachlabs.com/)

• GIMP: [https://www.gimp.org](https://www.gimp.org/)

• GTK: [https://www.gtk.org](https://www.gtk.org/)

• LeetCode: [https://leetcode.com](https://leetcode.com/)

• 《异类》（Malcolm Gladwell 著，一万小时定律）：[Amazon](https://www.amazon.com/dp/0316017930) · [Wikipedia](https://en.wikipedia.org/wiki/Outliers_%28book%29)

<details><summary>Original English</summary>

• Outliers: The Story of Success by Malcolm Gladwell (the 10,000-hour rule): [Amazon](https://www.amazon.com/dp/0316017930) · [Wikipedia](https://en.wikipedia.org/wiki/Outliers_%28book%29)

</details>

• 滑铁卢大学带薪实习（co-op）项目：[https://uwaterloo.ca/co-operative-education/](https://uwaterloo.ca/co-operative-education/)

<details><summary>Original English</summary>

• University of Waterloo co-operative education: [https://uwaterloo.ca/co-operative-education/](https://uwaterloo.ca/co-operative-education/)

</details>

• 计算机永远不能被追责（1979 年 IBM 培训幻灯片）：[https://simonwillison.net/2025/Feb/3/a-computer-can-never-be-held-accountable/](https://simonwillison.net/2025/Feb/3/a-computer-can-never-be-held-accountable/)

<details><summary>Original English</summary>

• A computer can never be held accountable (the 1979 IBM training slide): [https://simonwillison.net/2025/Feb/3/a-computer-can-never-be-held-accountable/](https://simonwillison.net/2025/Feb/3/a-computer-can-never-be-held-accountable/)

</details>

• 当写代码不再是挑战时的计算教育：[Communications of the ACM](https://cacm.acm.org/opinion/computing-education-when-writing-code-is-no-longer-the-challenge/) · [ACM Digital Library](https://dl.acm.org/doi/10.1145/3808702)

<details><summary>Original English</summary>

• Computing Education When Writing Code Is No Longer the Challenge: [Communications of the ACM](https://cacm.acm.org/opinion/computing-education-when-writing-code-is-no-longer-the-challenge/) · [ACM Digital Library](https://dl.acm.org/doi/10.1145/3808702)

</details>

—

制作与营销：[Pen Name](https://penname.co/)。

<details><summary>Original English</summary>

Production and marketing by [Pen Name](https://penname.co/).

</details>