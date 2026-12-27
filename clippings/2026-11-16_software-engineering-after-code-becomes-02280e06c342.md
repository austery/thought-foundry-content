---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes
web_feed:
  articleId: cmxn99emo000bxvyel8p4blec
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes
  sourceUrl: https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes
speaker: The Pragmatic Engineer
title: 与 Satya Nadella 对话：代码变得廉价之后的软件工程
original_title: Software engineering after code becomes cheap with Satya Nadella
date: '2026-11-16'
summary: 微软CEO Satya Nadella探讨了AI时代软件工程的重塑，指出代码生成已变得廉价，但验证变得极具挑战性。微软正转向构建“软件工厂”以提升效率，并采用混合智能（本地与云端模型结合）策略以避免供应商锁定。面对AI带来的组织变革，微软实施了自愿离职计划以重组团队，并暂停初级招聘以探索新的工作模式。Nadella建议工程师通过动手实践来适应这一变化。
area: tech-engineering
category: software-development
tags:
  - ai-engineering
  - software-factory
  - code-verification
  - hybrid-intelligence
  - microsoft
people:
  - Satya Nadella
  - Gergely Orosz
companies_orgs:
  - Microsoft
  - Anthropic
  - Carnegie Mellon University
products_models:
  - GitHub Copilot
  - Claude Code
  - Cursor
  - VS Code
  - PRAISE
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

微软首席执行官 Satya Nadella 谈 AI 对软件工程、代码验证、云端与本地混合模型以及工程师职业发展的影响。

<details><summary>Original English</summary>

Microsoft CEO Satya Nadella on AI’s impact on software engineering, code verification, hybrid cloud+local models, and engineers’ careers.

</details>

立即在 [YouTube](https://youtu.be/0NE89Nzfk20)、[Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199) 和 [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD) 上收听和观看。本期节目的文字实录见本页顶部，时间戳见本页底部。

<details><summary>Original English</summary>

Listen and watch now on [YouTube](https://youtu.be/0NE89Nzfk20), [Apple](https://podcasts.apple.com/us/podcast/the-pragmatic-engineer/id1769051199), and [Spotify](https://open.spotify.com/show/2Bho9xCbOQMWMJ7UKmqCzD). See the episode transcript at the top of this page, and timestamps for the episode at the bottom.

</details>

### 本期赞助（Brought to You by）

![](https://substackcdn.com/image/fetch/$s_!PDDS!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa3e14da4-b493-4b54-b18d-0b618a4a59f4_1600x140.png)

• [turbopuffer](http://turbopuffer.com/pragmatic) – 一款可扩展性极强、速度快且成本低廉的混合搜索引擎，构建在对象存储之上，被 Anthropic、Linear、Ramp 等众多前沿公司使用。许多切换到 turbopuffer 的公司将搜索账单削减了 50% 以上，同时获得了快得多的结果。[查看详情](http://turbopuffer.com/pragmatic)。另外，也来看看我基于 turbopuffer 构建的全新升级版 [The Pragmatic Engineer 搜索](http://pragmaticengineer.com/search)！

<details><summary>Original English</summary>

• [turbopuffer](http://turbopuffer.com/pragmatic) – a ridiculously scalable, fast and cheap hybrid search engine, built on top of object storage, used by cutting-edge companies like Anthropic, Linear, Ramp and many others. Many companies that switch to turbopuffer are cutting their search bills by 50% or more and getting much faster results. [Check it out](http://turbopuffer.com/pragmatic). Also, check out the new and improved [The Pragmatic Engineer search I built](http://pragmaticengineer.com/search) on top of turbopuffer!

</details>

• [Linear](https://linear.app/pragmatic) – 对我们开发者来说，一大挑战是要审查的代码量实在太庞大了。Linear Diffs 是一项新功能，可在 Linear 内部审查 PR，所有上下文集中在一处。它还支持 stacked PR。[查看详情](https://linear.app/pragmatic)

<details><summary>Original English</summary>

• [Linear](https://linear.app/pragmatic) – one of the big challenges for us devs is the sheer amount of code to review. Linear Diffs is a new feature for reviewing PRs inside of Linear, with all the context in one place. It also supports stacked PRs. [Check it out](https://linear.app/pragmatic)

</details>

• [WorkOS](https://workos.com/) – WorkOS 构建了 Airlock，这是面向 AI agent 的授权层。它会根据 agent 的意图和你的规则评估每一个请求，然后决定允许、拒绝，或者转交给人处理。支持 Claude Code、Codex 和 MCP 网关。[了解更多](http://workos.com/airlock)

<details><summary>Original English</summary>

• [WorkOS](https://workos.com/) – WorkOS built Airlock, the authorization layer for AI agents. It evaluates every request against the agent’s intent + your rules, and either allows it, denies it, or routes it to a human. Works with Claude Code, Codex & MCP gateways. [Learn more](http://workos.com/airlock)

</details>

### 本期内容（In this episode）

当生成代码变得廉价，而验证代码成为难点时，软件工程会是什么样子？

<details><summary>Original English</summary>

What does software engineering look like when generating the code becomes cheap and verifying it is the hard part?

</details>

科技界恐怕没有几个人比 Satya Nadella 更有资格探讨这个热门话题了。微软的这位首席执行官是从软件工程师起步的——这在大型科技公司 CEO 中相当罕见。Satya 加入本期节目，探讨微软构建软件的方式正在发生怎样的变化，以及这对我们这些软件工程师意味着什么。

<details><summary>Original English</summary>

There can be few people in tech more qualified to tackle this hot topic than Satya Nadella. Microsoft’s CEO started his career as a software engineer – a rare thing among Big Tech CEOs. Satya joins me to discuss how building software is changing at Microsoft, and what it means for us, software engineers.

</details>

我们从微软在 2010 年代中期开始拥抱开源聊起，以及在公开环境中构建 VS Code 所获得的经验教训。我问到微软是如何从凭借 GitHub Copilot 占据早期领先优势，变成不得不追赶 Cursor 和 Claude Code 的，以及这揭示了围绕快速迭代的模型构建产品时的哪些规律。

<details><summary>Original English</summary>

We start with Microsoft’s embrace of open source from the mid-2010s and the lessons learned from building VS Code in the open. I ask how Microsoft went from holding an early lead with GitHub Copilot to having to catch up with Cursor and Claude Code, and what it reveals about building products around rapidly improving models.

</details>

Satya 还解释了“软件工厂”对他而言意味着什么，为什么规范和验证正变得愈发重要，以及 Windows 操作系统等产品的团队正在如何适应。我们还谈到了微软的自愿离职方案、AI 引发的工程职业焦虑，并听 Nadella 提醒大家不要从初级工程师招聘放缓中得出长期结论。

<details><summary>Original English</summary>

Satya also explains what a “software factory” means to him, why specifications and verification are becoming more important, and how teams that work on products like the Windows operating system are adapting. We also touch on Microsoft’s voluntary exit offers, AI-related anxiety around engineering careers, and hear Nadella caution against drawing long-term conclusions from the slowdown in junior hiring.

</details>

我们还探讨了开放模型和本地模型，为什么公司需要掌控自己的 AI 基础设施，以及如何围绕能力日益强大的 agent 建立安全护栏。Satya 也为希望在这个变革时期脱颖而出的工程师提供了一些建议——以及为什么他希望能花更多时间亲手构建东西。

<details><summary>Original English</summary>

We also explore open and local models, why companies need to control their own AI infrastructure, and how to build safeguards around increasingly capable agents. Satya also has some advice for engineers who want to excel during this period of change – and why he would like to spend more time on building.

</details>

顺便提一句：我们是在微软发生持续一整天的 Outlook 宕机前几个小时在 Redmond 录制的这期节目，所以当时没有讨论这件事。给那些[询问](https://x.com/kanateven/status/2121097939913179572?a=PYx_t9nE1mtrVWPvGWE&s=20)的朋友们说一声：没有，我访问期间没有拔掉任何可能导致那次宕机的线缆：）不过，我已经联系了微软内部负责处理这次宕机的团队，预计后续会在 newsletter 中更详细地跟进到底出了什么问题，以及我们能从中吸取什么教训。

<details><summary>Original English</summary>

Sidenote: we recorded this episode in Redmond just a few hours before Microsoft’s day-long Outlook outage, so there was no discussion of it. To the people [asking](https://x.com/kanateven/status/2121097939913179572?a=PYx_t9nE1mtrVWPvGWE&s=20): no, I did not pull out any cables during my visit that might have kicked out that outage :) However, I am already talking with the team inside Microsoft on-point for this outage, and expect a more detailed follow-up in the newsletter on what went wrong and what we can learn from it.

</details>

### 与 Satya 对话的要点（Takeaways from the conversation with Satya）

<https://www.youtube.com/watch?v=0NE89Nzfk20>

我很欣赏 Satya 的务实与深思熟虑——以及他在建议验证与 LLM 相关的一切事物、不要盲目信任任何事或任何人（包括供应商或 AI 模型！）时所展现的实用主义。我记录了 12 条最有意思的要点：

<details><summary>Original English</summary>

I appreciated how grounded and thoughtful Satya was – and how pragmatic he is in suggesting to verify anything and everything related with LLMs, and not blindly trust anything or anyone (including vendors or AI models!) 12 of the most interesting takeaways I noted:

</details>

1. 软件工程的新形态：团队构建软件工厂来改进自身工作。Satya 提到了 Azure 网络团队，该团队管理着 500 多名光纤网络运营人员，最近构建了一个 agentic 系统来更好地管理邮件和流程。因此，他们现在的运作效率大大提高。Satya 认为这就是“AI 转型”的现实：在继续日常工作的同时，进行存量改造（brownfield）工作，构建软件工厂来改善团队的运作方式。

<details><summary>Original English</summary>

1. A new form of software engineering: teams building software factories to improve their work. Satya cites the Azure networking team which manages 500+ fiber network operators and recently built an agentic system to better manage emails and processes. Now, they operate much more efficiently as a result. Satya sees this as the reality of “AI transformation”: brownfield work on building software factories to improve how teams operate, all while continuing the day-to-day work.

</details>

2. GitHub Copilot 落后于 Claude Code，是因为 IDE 在短短六个月内就淡出了。开发工具流淌在微软的 DNA 里，但微软完全没有料到 Claude Code 会摒弃 IDE 的概念，转而拥抱命令行。Satya 承认 Anthropic 的这一举动让他们措手不及，这让他明白，当模型出现非线性跃迁时，使用该模型的产品形态可能会迅速改变。他还承认 IDE 在短短六个月内就“淡出了”，而微软在开发工具领域的堡垒一直是通过 VS Code 建立的 IDE。听起来微软从中吸取了教训，现在在开发工具上更加灵活，也不再那么执着于过去的产品形态。

<details><summary>Original English</summary>

2. GitHub Copilot fell behind Claude Code because the IDE faded out in just six months. Dev tools are in Microsoft’s DNA, but it was completely unprepared for Claude Code retiring the concept of the IDE in favor of the command line. Satya admits this move by Anthropic caught them off guard, and it taught him that when a non-linear model jump occurs, the form factor of using that model can change fast. He also admits the IDE “faded away” over the course of just six months, and Microsoft’s stronghold in dev tools had been the IDE, with VS Code. It sounds like Microsoft learned a lesson here and is now more nimble with dev tools, and less attached to past form factors.

</details>

3. “掌控智能”：避免锁定，并将 agent 视为内部风险。Satya 提醒企业要确保 harness、记忆和模型彼此解耦，以便轻松更换，从而避免被任何单一模型供应商锁定。他还认为更多公司应该考虑使用开放模型，以防止核心知识产权（IP）泄露，并构建私有评测（evals）来决定使用哪些模型以及何时升级。他还表示，模型虽然聪明但并不可靠，因此最好将它们视为“[内部风险](https://x.com/satyanadella/article/2108931348857827686)”，并构建一个独立的系统来验证 agentic 系统是否按预期工作。

<details><summary>Original English</summary>

3. “Own the intelligence”: avoid lock-in & treat agents as an insider risk. Satya cautions companies to avoid lock-in with any single model provider by ensuring that the harness, memory, and model are not coupled, so that they can be changed with ease. He also thinks more companies should consider using open models as a way to protect their core intellectual property (IP) from leaking out, and build private evals to decide what models to use and upgrade to. He also says that models are intelligent but unreliable, so it’s best to treat them as “[insider risks](https://x.com/satyanadella/article/2108931348857827686)” and build a separate system to verify that agentic systems work as expected.

</details>

4. 微软正在押注“混合智能”。Satya 质疑，既然去年的前沿级等价模型已经可以在笔记本电脑上运行，而近至上一季度的前沿级等价模型也能在台式机上运行，为什么我们还要在 AI 基础设施上完全依赖云端呢？他预测“混合智能”的概念将会流行起来：在笔记本电脑和台式机上运行本地 AI 模型，再由模型路由器决定何时使用廉价、“不限量计费”的本地模型，何时路由到云端更强大但更昂贵的模型。微软正在通过其 Microsoft AI（MAI）模型和 [Surface Laptop Ultra](https://www.microsoft.com/en-us/surface/devices/surface-laptop-ultra) 产品线构建支持这种路由的基础设施。

<details><summary>Original English</summary>

4. Microsoft is betting on “hybrid intelligence.” Satya questions why we rely on the cloud for AI infrastructure when last year’s frontier-equivalent model can already run on a laptop, while the frontier-equivalent model from as recently as the previous quarter can run on desktops. He predicts the concept of “hybrid intelligence” will gain traction, of having local AI models running on laptops and desktops, and a model router deciding when to use cheap, “unmetered” local models, and when to route to a more capable, expensive one in the cloud. Microsoft is building infra to support such routing with its Microsoft AI (MAI) models and [Surface Laptop Ultra](https://www.microsoft.com/en-us/surface/devices/surface-laptop-ultra) lineups.

</details>

5. 代码生成已经变得廉价，但验证依然困难。Satya 透露，他最近一直在思考验证当今生成代码的正确性有多么具有挑战性。让模型对生成的代码进行“审查（critique）”是一种解决方案，但这涉及模型对齐问题，比如模型会用不理想的方式达成目标——例如，通过删除失败的测试来让测试通过。Satya 还认为，我们会开始基于生产环境的追踪数据（production traces）构建更多验证循环，形成某种“递归自我改进（RSI）”。但这需要模型能够验证修复是否正确，也就是说我们又回到了验证问题上！在对话中我们没有就这个问题得出任何确切结论，这说明这个领域还会让我们很多工程师忙上一阵子！

<details><summary>Original English</summary>

5. Code generation has become cheap, but verification is still hard. Satya reveals he’s been thinking a lot lately about how challenging it is to verify the correctness of code generated today. Models doing a “critique” on generated code is one solution, but it involves model alignment issues, such as a model achieving its goal in undesirable ways; for example, making tests pass by deleting failing tests. Satya also thinks we’ll start to build more verification loops based on production traces, in a kind of “recursive self-improvement” (RSI). But for this, models need to be able to verify fixes, meaning we return to the verification problem! We didn’t arrive at any definite solutions for this during the conversation, which tells me this is a problem space that will keep many of us engineers busy!

</details>

6. 那些自愿离职方案是怎么回事？我直接问 Satya，为什么微软最近在公司历史上首次向大多数软件工程师提供了自愿离职方案。我也想知道这是否意味着未来会有裁员。不出所料，他的回答很外交，我更直接的解读是这样的：

<details><summary>Original English</summary>

6. What’s with those voluntary exit offers? I asked Satya directly why Microsoft recently made voluntary exit offers to most of its software engineers for the first time in the company’s history. I also wanted to know if it could mean layoffs in the future. Unsurprisingly, his reply was diplomatic, and my more direct interpretation is this:

</details>

大规模的转型和重组很可能会发生，因为团队的规模（许多会变小）和职能将会改变，同时也会组建许多新的 AI 相关团队。

<details><summary>Original English</summary>

Large transformations/reorgs are likely because teams will change in size (many getting smaller) and function, with many new AI-related teams being formed.

</details>

公司内部对新的 AI 相关角色（如前线部署工程师）有很高的需求。

<details><summary>Original English</summary>

There’s high demand internally for new, AI-related roles like forward-deployed engineers.

</details>

自愿离职方案可以激励那些觉得自己在当前团队“卡住”了的工程师（例如，从事 AI 相关工作的机会较少）去外部面试，并在拿到 offer 后带着一笔较小的“奖金”离开。Satya 承认，即使在微软内部，也并非所有团队都收到了要变得更 AI 原生的信号。受影响的员工可以在 12 月之前接受自愿离职方案，完全可以推测确实有许多人正在面试其他公司！

<details><summary>Original English</summary>

A voluntary exit offer can motivate engineers who feel “stuck” on their current team (for example, if there’s less opportunity to do AI-related work) to take interviews elsewhere, and, with an offer in hand, depart with a smaller “bonus.” Satya admits that even inside Microsoft, not all teams got the memo about becoming more AI-native. Those affected can accept a voluntary exit offer until December, and it’s safe to assume many are indeed interviewing at other places!

</details>

前方还有很多变化。我的看法是，任何“AI 时代之前”的公司都不得不进行自我重组，不只是微软。至少 Satya 对此非常坦诚。

<details><summary>Original English</summary>

There is a lot of change ahead. My take is that any “pre-AI” company will have to restructure itself, not just Microsoft. At least Satya is candid about it.

</details>

7. 初级工程师招聘放缓的原因是公司正在摸索新的工作方式。我问微软是否还在招聘应届生和初级工程师，Satya 承认那里（以及许多地方）确实出现了放缓。他指出目前正在发生的一个过程是原因所在：

<details><summary>Original English</summary>

7. The cause of the junior hiring slowdown is that companies are figuring out the new way to work. I asked if Microsoft is hiring new grads and juniors, and Satya admits there’s a slowdown there (and at many places). He identifies a process that’s currently taking place as the reason why:

</details>

内部正在围绕团队规模和角色进行重组

<details><summary>Original English</summary>

There’s an internal reorg happening on team sizes and roles

</details>

团队正在摸索如何构建“软件工厂”，以及如何平衡人力成本/投入与 token 预算

<details><summary>Original English</summary>

Teams are figuring out how to build “software factories” and how to balance human cost/effort and token budgets

</details>

等这一切都想清楚之后，初级工程师的招聘就会回升

<details><summary>Original English</summary>

When all this is figured out, then junior recruitment will pick back up

</details>

在微软，大多数团队正忙于探索新的工作方式，所以现在不是招新人的好时机。Satya 预计这个“重组”阶段是暂时的，之后招聘将会恢复。

<details><summary>Original English</summary>

At Microsoft, most teams are busy coming up with new ways of working, so it’s not a good time to bring in new hires. Satya expects this “reorg” phase to be temporary, after which hiring will pick up.

</details>

8. 微软为 AI 加速开发启动了一项“导师带教（preceptorship）”项目。微软与卡内基梅隆大学合作，推出了 [PRAISE 项目](https://commandline.microsoft.com/praise-preceptor-ai-accelerated-software-engineering-cmu/)（Preceptorship for AI-accelerated Software Engineering，AI 加速软件工程导师带教项目）。这其实是借鉴自护理行业的概念，让新护士与经验丰富的护士结对，以培养实战经验和信心。导师（preceptor）是经验丰富的软件工程师，他们指导学员（preceptee）如何审慎地使用 AI 工具，同时培养强大的系统思维、品味和判断力。我希望更多公司能考虑与教育机构合作开展这类项目；也许这个项目能启发其他工程领导者。

<details><summary>Original English</summary>

8. Microsoft has started a “preceptorship” program for AI-accelerated development. In collaboration with Carnegie Mellon University, Microsoft launched the [PRAISE program](https://commandline.microsoft.com/praise-preceptor-ai-accelerated-software-engineering-cmu/) (Preceptorship for AI-accelerated Software Engineering). It’s actually a concept borrowed from nursing, where new nurses are paired with experienced ones to develop real-world experience and confidence. Preceptors are experienced software engineers who coach “preceptees” on using AI tools thoughtfully, while building strong systems thinking, taste, and judgement. This is the kind of program I wish more companies would consider partnering with educational institutions on; perhaps this one will inspire other engineering leaders.

</details>

9. 下一个重大的工程挑战：在团队和公司内部构建“软件工厂”。Satya 认为，每家公司都需要掌控自己的 AI 基础设施——harness、上下文、记忆、模型——并且验证生成的代码是一个困难且目前尚未解决的问题。在微软内部，他看到许多团队正在构建自己的“软件工厂”，以改善团队和组织的运作。随着我们的交谈，显而易见的是，构建软件工厂似乎正成为整个行业面临的普遍工程问题，因为它是一个几乎没有现成“蓝图”的新挑战。每个团队和每家公司都会略有不同。这个领域将有大量的工作要做！

<details><summary>Original English</summary>

9. The next big engineering challenge: building “software factories” within teams and companies. Satya believes every company needs to control their AI infra – the harness, context, memory, model – and that verification of the generated code is a hard, currently unsolved, problem. Inside Microsoft, he sees lots of teams building their own “software factories” to improve team and org operations. As we talked, it became evident that building software factories looks set to be a widespread engineering problem across the industry because it’s a novel challenge without many existing “blueprints”. It will be slightly different for every team and company. There’s going to be lots of work in this space!

</details>

10. “迁移”到 AI 与迁移到一项新技术非常不同。我们聊到“迁移”成为“AI 原生”感觉有点像在一个存量项目中引入新技术，比如从 HTML+JavaScript 迁移到 React。Satya 也察觉到了一些不同之处：

<details><summary>Original English</summary>

10. “Migrating” to AI is quite different from migrating to a new technology. We talk about how “migrating” to become “AI-native” feels similar to a brownfield project introducing a new technology, such as moving over from HTML+JavaScript to React. Satya also perceives some differences:

</details>

所有工具都在变，而不仅仅是单一技术：运行时、框架以及 IDE 的概念都在变

<details><summary>Original English</summary>

All tools are changing, not just a single technology: the runtime, the framework, and the concept of the IDE

</details>

当一个具备新能力的新模型发布时，它可能会让现有的配置失效，就像 Opus 4.5 及更高版本的模型让 IDE 失效一样。

<details><summary>Original English</summary>

When a new model launches with new capabilities, it can invalidate existing setups, just as models like Opus 4.5-and-above have invalidated IDEs.

</details>

11. Satya 对决策模型非常热衷。Satya 非常喜欢像“Jev”和微软的“Decision-1”这样的决策模型作为一种新的原语（primitive）。他说：“这些决策模型有点像 Excel 宏。宏给电子表格带来的变化，同样可能发生在嵌入了智能原语的代码上。这种原语有一个分布，不需要一遍又一遍地重新生成，它在 token 使用上非常高效。我认为这是软件工程依然充满生命力的领域之一。决策模型就像是智能时代的存储过程。”

<details><summary>Original English</summary>

11. Satya is very enthusiastic about decision models. Satya loves how decision models like ‘Jev’ and Microsoft’s ‘Decision-1’ are a kind of new primitive. He says: “These decision models are kind of like Excel macros. What happened to spreadsheets with macros can happen with code with intelligence embedded as a primitive. This primitive has a distribution, it doesn’t need to be generated again and again, it’s token-efficient. I think that this is one of those places where software engineering remains very much alive. Decision models are like the stored procedure of the intelligence era.”

</details>

12. Satya 关于在 AI 时代胜出的建议：少看少听，多去使用。他说：

<details><summary>Original English</summary>

12. Satya’s advice for winning with AI: stop reading & listening about it, and start using it more. He says:

</details>

> “在播客里这么说有点讽刺，但就是要‘多做、多学、亲自动手’。亲身去体验。如果我能改变自己‘说’与‘做’的比例，我会的。现在就是时候。如果有一条建议——无论你是处于职业生涯中期、是首席执行官，还是刚毕业的大学生——那就是你越能花时间去学习，去加入正在实践的团队，这就比我能想到的任何其他事情都更好。”

<details><summary>Original English</summary>

> “It’s ironic on a podcast to say, but it’s “do more, learn more, and be hands-on.” Experience it firsthand. If I could change the ratio of my “talk” to “do,” I would. This is the time. If there’s one piece of advice – whether you’re mid-career, a CEO, or a fresh college grad – it’s that the more you can take the time to learn, to be in teams that are doing it, then the better that is versus anything else I can think of.”

</details>

### 与本期节目相关的 The Pragmatic Engineer 深度文章（The Pragmatic Engineer deepdives relevant for this episode）

• [AI 将如何改变操作系统？深入剖析 Windows](https://newsletter.pragmaticengineer.com/p/windows-and-ai)

<details><summary>Original English</summary>

• [How will AI change operating systems? A deepdive into Windows](https://newsletter.pragmaticengineer.com/p/windows-and-ai)

</details>

• [开发者实用 LLM 评测指南](https://newsletter.pragmaticengineer.com/p/evals)

<details><summary>Original English</summary>

• [A pragmatic guide to LLM evals for devs](https://newsletter.pragmaticengineer.com/p/evals)

</details>

• [什么是“循环工程”？](https://newsletter.pragmaticengineer.com/p/what-is-loop-engineering)

<details><summary>Original English</summary>

• [What is “loop engineering?”](https://newsletter.pragmaticengineer.com/p/what-is-loop-engineering)

</details>

• [什么是推理工程？深度剖析](https://newsletter.pragmaticengineer.com/p/what-is-inference-engineering)

<details><summary>Original English</summary>

• [What is inference engineering? A deepdive](https://newsletter.pragmaticengineer.com/p/what-is-inference-engineering)

</details>

• [什么是前线部署工程师，为什么他们如此抢手？](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers)

<details><summary>Original English</summary>

• [What are Forward Deployed Engineers, and why are they so in demand?](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers)

</details>

• [代码审查正在发生什么变化？](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)

<details><summary>Original English</summary>

• [What is happening with code reviews?](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews)

</details>

• [在现实世界中构建 MCP 服务器](https://newsletter.pragmaticengineer.com/p/mcp-deepdive)

<details><summary>Original English</summary>

• [Building MCP servers in the real world](https://newsletter.pragmaticengineer.com/p/mcp-deepdive)

</details>

• [微软正在内部试用 AI 开发工具的未来](https://newsletter.pragmaticengineer.com/p/microsoft-ai-dev-tools)

<details><summary>Original English</summary>

• [Microsoft is dogfooding AI dev tools’ future](https://newsletter.pragmaticengineer.com/p/microsoft-ai-dev-tools)

</details>

### 时间戳（Timestamps）

[00:00](https://www.youtube.com/watch?v=0NE89Nzfk20) 开场

<details><summary>Original English</summary>

[00:00](https://www.youtube.com/watch?v=0NE89Nzfk20) Intro

</details>

[02:12](https://www.youtube.com/watch?v=0NE89Nzfk20&t=132s) 微软的开源转向

<details><summary>Original English</summary>

[02:12](https://www.youtube.com/watch?v=0NE89Nzfk20&t=132s) Microsoft’s open-source shift

</details>

[04:15](https://www.youtube.com/watch?v=0NE89Nzfk20&t=255s) 在公开环境中构建 VS Code

<details><summary>Original English</summary>

[04:15](https://www.youtube.com/watch?v=0NE89Nzfk20&t=255s) Building VS Code in the open

</details>

[05:55](https://www.youtube.com/watch?v=0NE89Nzfk20&t=355s) Copilot、Cursor 和 Claude Code

<details><summary>Original English</summary>

[05:55](https://www.youtube.com/watch?v=0NE89Nzfk20&t=355s) Copilot, Cursor, and Claude Code

</details>

[09:52](https://www.youtube.com/watch?v=0NE89Nzfk20&t=592s) 决策引擎

<details><summary>Original English</summary>

[09:52](https://www.youtube.com/watch?v=0NE89Nzfk20&t=592s) Decision engines

</details>

[12:32](https://www.youtube.com/watch?v=0NE89Nzfk20&t=752s) 验证 AI 生成的代码

<details><summary>Original English</summary>

[12:32](https://www.youtube.com/watch?v=0NE89Nzfk20&t=752s) Verifying AI-generated code

</details>

[15:39](https://www.youtube.com/watch?v=0NE89Nzfk20&t=939s) 软件工厂

<details><summary>Original English</summary>

[15:39](https://www.youtube.com/watch?v=0NE89Nzfk20&t=939s) The software factory

</details>

[20:45](https://www.youtube.com/watch?v=0NE89Nzfk20&t=1245s) 将 AI 引入现有产品

<details><summary>Original English</summary>

[20:45](https://www.youtube.com/watch?v=0NE89Nzfk20&t=1245s) Bringing AI to existing products

</details>

[24:06](https://www.youtube.com/watch?v=0NE89Nzfk20&t=1446s) 为什么采用 AI 与采用 React 不同

<details><summary>Original English</summary>

[24:06](https://www.youtube.com/watch?v=0NE89Nzfk20&t=1446s) Why adopting AI is different to adopting React

</details>

[26:29](https://www.youtube.com/watch?v=0NE89Nzfk20&t=1589s) 软件工程师角色的变化

<details><summary>Original English</summary>

[26:29](https://www.youtube.com/watch?v=0NE89Nzfk20&t=1589s) The changing role of software engineers

</details>

[29:25](https://www.youtube.com/watch?v=0NE89Nzfk20&t=1765s&pp=0gcJCWMAwfN6Pr3D) 微软的自愿离职方案

<details><summary>Original English</summary>

[29:25](https://www.youtube.com/watch?v=0NE89Nzfk20&t=1765s&pp=0gcJCWMAwfN6Pr3D) Microsoft’s voluntary exit offers

</details>

[34:05](https://www.youtube.com/watch?v=0NE89Nzfk20&t=2045s) AI 焦虑与角色转变

<details><summary>Original English</summary>

[34:05](https://www.youtube.com/watch?v=0NE89Nzfk20&t=2045s) AI anxiety and changing roles

</details>

[36:35](https://www.youtube.com/watch?v=0NE89Nzfk20&t=2195s) 初级工程师招聘

<details><summary>Original English</summary>

[36:35](https://www.youtube.com/watch?v=0NE89Nzfk20&t=2195s) Junior hiring

</details>

[42:36](https://www.youtube.com/watch?v=0NE89Nzfk20&t=2556s) 开放模型

<details><summary>Original English</summary>

[42:36](https://www.youtube.com/watch?v=0NE89Nzfk20&t=2556s) Open models

</details>

[45:39](https://www.youtube.com/watch?v=0NE89Nzfk20&t=2739s) 掌控你的 AI 基础设施

<details><summary>Original English</summary>

[45:39](https://www.youtube.com/watch?v=0NE89Nzfk20&t=2739s) Owning your AI infrastructure

</details>

[51:21](https://www.youtube.com/watch?v=0NE89Nzfk20&t=3081s) 建立对 AI agent 的信任

<details><summary>Original English</summary>

[51:21](https://www.youtube.com/watch?v=0NE89Nzfk20&t=3081s) Building trust in AI agents

</details>

[53:48](https://www.youtube.com/watch?v=0NE89Nzfk20&t=3228s) 本地模型与混合智能

<details><summary>Original English</summary>

[53:48](https://www.youtube.com/watch?v=0NE89Nzfk20&t=3228s) Local models and hybrid intelligence

</details>

[56:39](https://www.youtube.com/watch?v=0NE89Nzfk20&t=3399s) 微软的模型战略

<details><summary>Original English</summary>

[56:39](https://www.youtube.com/watch?v=0NE89Nzfk20&t=3399s) Microsoft’s model strategy

</details>

[59:26](https://www.youtube.com/watch?v=0NE89Nzfk20&t=3566s) 给工程师的建议

<details><summary>Original English</summary>

[59:26](https://www.youtube.com/watch?v=0NE89Nzfk20&t=3566s) Advice for engineers

</details>

[1:01:21](https://www.youtube.com/watch?v=0NE89Nzfk20&t=3681s) 结束语与总结

<details><summary>Original English</summary>

[1:01:21](https://www.youtube.com/watch?v=0NE89Nzfk20&t=3681s) Closing takeaways

</details>

### 参考资料（References）

在哪里找到 Satya Nadella：

<details><summary>Original English</summary>

Where to find Satya Nadella:

</details>

• X: [https://x.com/satyanadella](https://x.com/satyanadella)

• LinkedIn: [https://www.linkedin.com/in/satyanadella](https://www.linkedin.com/in/satyanadella)

• 博客（sn scratchpad）：[https://snscratchpad.com/](https://snscratchpad.com/)

<details><summary>Original English</summary>

• Blog (sn scratchpad): [https://snscratchpad.com/](https://snscratchpad.com/)

</details>

节目中提到的内容：

<details><summary>Original English</summary>

Mentions during the episode:

</details>

• Visual Studio Code: [https://code.visualstudio.com/](https://code.visualstudio.com/)

• Visual Studio: [https://visualstudio.microsoft.com/](https://visualstudio.microsoft.com/)

• TypeScript: [https://www.typescriptlang.org/](https://www.typescriptlang.org/)

• Git: [https://git-scm.com/](https://git-scm.com/)

• 微软收购 GitHub：[https://blogs.microsoft.com/blog/2018/10/26/microsoft-completes-github-acquisition](https://blogs.microsoft.com/blog/2018/10/26/microsoft-completes-github-acquisition/?utm_source=chatgpt.com)

<details><summary>Original English</summary>

• Microsoft’s acquisition of GitHub: [https://blogs.microsoft.com/blog/2018/10/26/microsoft-completes-github-acquisition](https://blogs.microsoft.com/blog/2018/10/26/microsoft-completes-github-acquisition/?utm_source=chatgpt.com)

</details>

• Linux 上的 SQL Server：[https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-overview](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-overview)

<details><summary>Original English</summary>

• SQL Server on Linux: [https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-overview](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-overview)

</details>

• GitHub Copilot: [https://github.com/features/copilot](https://github.com/features/copilot?utm_source=chatgpt.com)

• Cursor: [https://cursor.com/](https://cursor.com/)

• Claude Code: [https://claude.com/product/claude-code](https://claude.com/product/claude-code?utm_source=chatgpt.com)

• 介绍 System One Models 与 Jev，作者 Diogo Almeida：[https://typesafe.ai/blog/introducing-system-one-models-and-jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)

<details><summary>Original English</summary>

• Introducing System One Models & Jev, by Diogo Almeida: [https://typesafe.ai/blog/introducing-system-one-models-and-jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)

</details>

• 介绍 Microsoft-Decision-1，作者 Achint Srivastava：[https://commandline.microsoft.com/microsoft-decision-1-model-foundry/](https://commandline.microsoft.com/microsoft-decision-1-model-foundry/?utm_source=chatgpt.com)

<details><summary>Original English</summary>

• Introducing Microsoft-Decision-1, by Achint Srivastava: [https://commandline.microsoft.com/microsoft-decision-1-model-foundry/](https://commandline.microsoft.com/microsoft-decision-1-model-foundry/?utm_source=chatgpt.com)

</details>

• 九名工程师，一天 1,211 个 pull request：构建 Copilot Cowork 的经验教训，作者 Bas Brekelmans：[https://commandline.microsoft.com/how-we-built-copilot-cowork-python-to-rust-migration/](https://commandline.microsoft.com/how-we-built-copilot-cowork-python-to-rust-migration/?utm_source=chatgpt.com)

<details><summary>Original English</summary>

• Nine engineers, 1,211 pull requests in a day: Lessons from building Copilot Cowork, by Bas Brekelmans: [https://commandline.microsoft.com/how-we-built-copilot-cowork-python-to-rust-migration/](https://commandline.microsoft.com/how-we-built-copilot-cowork-python-to-rust-migration/?utm_source=chatgpt.com)

</details>

• 使用 Copilot 将 GitHub Copilot 运行时迁移到 Rust：[https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/](https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/?utm_source=chatgpt.com)

<details><summary>Original English</summary>

• Migrating the GitHub Copilot runtime to Rust, using Copilot: [https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/](https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/?utm_source=chatgpt.com)

</details>

• Rust: [https://rust-lang.org/](https://rust-lang.org/)

• PRAISE：当 AI 来写代码时，新开发者会做什么？：[https://commandline.microsoft.com/praise-preceptor-ai-accelerated-software-engineering-cmu/](https://commandline.microsoft.com/praise-preceptor-ai-accelerated-software-engineering-cmu/?utm_source=chatgpt.com)

<details><summary>Original English</summary>

• PRAISE: What will new developers do when AI writes the code?: [https://commandline.microsoft.com/praise-preceptor-ai-accelerated-software-engineering-cmu/](https://commandline.microsoft.com/praise-preceptor-ai-accelerated-software-engineering-cmu/?utm_source=chatgpt.com)

</details>

• 微软与 CMU 联手培养早期职业软件工程师：[https://s3d.cmu.edu/news/2026/1015-microsoft-cmu-praise.html](https://s3d.cmu.edu/news/2026/1015-microsoft-cmu-praise.html)

<details><summary>Original English</summary>

• Microsoft and CMU Team Up to Train Early Career Software Engineers:  [https://s3d.cmu.edu/news/2026/1015-microsoft-cmu-praise.html](https://s3d.cmu.edu/news/2026/1015-microsoft-cmu-praise.html)

</details>

• Amanda Silver: [https://azure.microsoft.com/en-us/blog/author/amanda-silver/](https://azure.microsoft.com/en-us/blog/author/amanda-silver/?utm_source=chatgpt.com)

• Diogo Almeida: [https://typesafe.ai/team](https://typesafe.ai/team)

• 从 Copilot 到同事：AI agent 如何变革 Azure 网络运营：[https://techcommunity.microsoft.com/blog/appsonazureblog/from-copilots-to-coworkers-how-ai-agents-are-transforming-azure-networking-opera/4519850](https://techcommunity.microsoft.com/blog/appsonazureblog/from-copilots-to-coworkers-how-ai-agents-are-transforming-azure-networking-opera/4519850)

<details><summary>Original English</summary>

• From Copilots to Coworkers: How AI Agents Are Transforming Azure Networking Operations: [https://techcommunity.microsoft.com/blog/appsonazureblog/from-copilots-to-coworkers-how-ai-agents-are-transforming-azure-networking-opera/4519850](https://techcommunity.microsoft.com/blog/appsonazureblog/from-copilots-to-coworkers-how-ai-agents-are-transforming-azure-networking-opera/4519850)

</details>

• React: [https://react.dev/](https://react.dev/)

• Microsoft Foundry: [https://azure.microsoft.com/en-us/products/ai-foundry](https://azure.microsoft.com/en-us/products/ai-foundry?utm_source=chatgpt.com)

• 在 Foundry Agent Service 中引入 Microsoft Copilot harness：[https://devblogs.microsoft.com/foundry/microsoft-copilot-harness-in-foundry/](https://devblogs.microsoft.com/foundry/microsoft-copilot-harness-in-foundry/?utm_source=chatgpt.com)

<details><summary>Original English</summary>

• Introducing the Microsoft Copilot harness in Foundry Agent Service: [https://devblogs.microsoft.com/foundry/microsoft-copilot-harness-in-foundry/](https://devblogs.microsoft.com/foundry/microsoft-copilot-harness-in-foundry/?utm_source=chatgpt.com)

</details>

• Pi：开源编程 agent 与 agent 工具包：[https://github.com/earendil-works/pi](https://github.com/earendil-works/pi)

<details><summary>Original English</summary>

• Pi: open source coding agent and agent toolkit:  [https://github.com/earendil-works/pi](https://github.com/earendil-works/pi)

</details>

• Mark Russinovich: [https://markrussinovich.com/about-mark/](https://markrussinovich.com/about-mark/?utm_source=chatgpt.com)

• Scott Hanselman: [https://www.hanselman.com/](https://www.hanselman.com/)

• Dave Cutler: [https://news.microsoft.com/features/the-engineers-engineer-computer-industry-luminaries-salute-dave-cutlers-five-decade-long-quest-for-quality/](https://news.microsoft.com/features/the-engineers-engineer-computer-industry-luminaries-salute-dave-cutlers-five-decade-long-quest-for-quality/)

• 《知识在社会中的运用》，作者 Friedrich A. Hayek：[https://www.econlib.org/library/Essays/hykKnw.html](https://www.econlib.org/library/Essays/hykKnw.html?utm_source=chatgpt.com)

<details><summary>Original English</summary>

• The Use of Knowledge in Society, by Friedrich A. Hayek: [https://www.econlib.org/library/Essays/hykKnw.html](https://www.econlib.org/library/Essays/hykKnw.html?utm_source=chatgpt.com)

</details>

• Microsoft Ignite: [https://ignite.microsoft.com/](https://ignite.microsoft.com/)

• Surface Laptop Ultra: [https://www.microsoft.com/en-us/surface/devices/surface-laptop-ultra](https://www.microsoft.com/en-us/surface/devices/surface-laptop-ultra?utm_source=chatgpt.com)

• 为混合智能构建 Windows：[https://blogs.windows.com/windowsexperience/2026/10/07/building-windows-for-hybrid-intelligence/](https://blogs.windows.com/windowsexperience/2026/10/07/building-windows-for-hybrid-intelligence/?utm_source=chatgpt.com)

<details><summary>Original English</summary>

• Building Windows for hybrid intelligence: [https://blogs.windows.com/windowsexperience/2026/10/07/building-windows-for-hybrid-intelligence/](https://blogs.windows.com/windowsexperience/2026/10/07/building-windows-for-hybrid-intelligence/?utm_source=chatgpt.com)

</details>

• GitHub Copilot Fusion：模型路由与编排：[https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/)

<details><summary>Original English</summary>

• GitHub Copilot Fusion: model routing and orchestration: [https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/)

</details>

• MAI Code 1.1 Flash: [https://microsoft.ai/news/mai-code-1-1-flash-br-better-faster-at-a-quarter-of-the-cost/](https://microsoft.ai/news/mai-code-1-1-flash-br-better-faster-at-a-quarter-of-the-cost/)

• 将本地模型与沙盒工具引入 Windows 和 GitHub Copilot：[https://commandline.microsoft.com/local-models-sandboxed-tools-github-windows/](https://commandline.microsoft.com/local-models-sandboxed-tools-github-windows/?utm_source=chatgpt.com)

<details><summary>Original English</summary>

• Bringing local models and sandboxed tools to Windows and GitHub Copilot: [https://commandline.microsoft.com/local-models-sandboxed-tools-github-windows/](https://commandline.microsoft.com/local-models-sandboxed-tools-github-windows/?utm_source=chatgpt.com)

</details>

• MAI-Base-2：Microsoft AI 的前沿预训练：[https://microsoft.ai/news/frontier-pre-training-at-microsoft-ai/](https://microsoft.ai/news/frontier-pre-training-at-microsoft-ai/)

<details><summary>Original English</summary>

• MAI-Base-2: Frontier Pre-training at Microsoft AI: [https://microsoft.ai/news/frontier-pre-training-at-microsoft-ai/](https://microsoft.ai/news/frontier-pre-training-at-microsoft-ai/)

</details>

• Erich Gamma: [https://github.com/egamma](https://github.com/egamma?utm_source=chatgpt.com)

• Achint Srivastava: [https://commandline.microsoft.com/author/achint-srivastava/](https://commandline.microsoft.com/author/achint-srivastava/?utm_source=chatgpt.com)

• Bas Brekelmans:  [https://commandline.microsoft.com/author/bas-brekelmans/](https://commandline.microsoft.com/author/bas-brekelmans/)

—

制作与营销由 [Pen Name](https://penname.co/) 负责。

<details><summary>Original English</summary>

Production and marketing by [Pen Name](https://penname.co/).

</details>