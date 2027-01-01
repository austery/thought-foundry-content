---
author: AI Engineer
date: '2026-10-13'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=U7ZYBCcdJPg
speaker: AI Engineer
tags:
  - ai-cost
  - developer-productivity
  - pr-throughput
  - token-economics
  - engineering-metrics
title: Jellyfish 研究：AI 支出增长背景下单个 PR 成本下降与 token 经济性分析
summary: Jellyfish 负责人 Steve Jamieson 基于工程工作流数据指出，尽管 AI 支出大幅增长，但工程师薪资分摊效应使单个合并 PR 成本下降。研究认为 token 成本相对较低，增加 AI 投入可提升吞吐量并降低交付成本，建议将薪资与 AI 支出合并评估 PR 成本。
insight: ''
draft: true
series: ''
category: ai-application
area: tech-engineering
project: []
people:
  - Steve Jamieson
companies_orgs:
  - Jellyfish
products_models: []
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
大家好，我是 Jellyfish 的 AI 研究与工程负责人 Steve Jamieson。今天我想向大家展示，为什么 token 才是便宜的那部分。我将呈现的研究数据来自 Jellyfish 平台——这是业内规模最大的工程工作流数据与 AI 遥测数据相结合的数据集。

<details><summary>Original English</summary>

Hi, I'm Steve Jamieson, AI research and engineering leader at Jellyfish. I'm here to show you why tokens are the cheap part. The research that I'll present is drawn from the Jellyfish platform, the industry's largest set of engineering workflow data joined to AI telemetry data.

</details>

AI 成本正在攀升，这已经不是什么秘密了。相比去年同期，它增长了 60 倍。用例广泛而多样，模型和 harness 也变得越来越好。

<details><summary>Original English</summary>

It's no secret that AI costs are climbing. They're up 60x from this time last year. The use cases are wide and varied. The models and harnesses are getting much better.

</details>

这背后的影响令人兴奋，但围绕预算和支出的讨论就不那么愉快了。这些对话涉及你的同级、高层领导和董事会。他们并不总是最容易沟通的对象，尤其是在你没有合适数据的时候，而且现在这已经是真金白银了。

<details><summary>Original English</summary>

The implications are exciting, but discussions around budget and spend are not as much fun. These conversations involve your peers and senior leadership and the board. Not always the easiest audiences, especially when you don't have the right data, and it's real money these days.

</details>

产出也在上升。在同一年的时间跨度内，每位工程师合并的 PR 数量增长了 43%。这非常惊人。我们从未见过如此幅度的生产力提升，尤其是在这么短的时间尺度上。

<details><summary>Original English</summary>

Output is up too. Merged PRs per engineer are up 43% over the same one-year horizon. This is phenomenal. We've not seen productivity inputs like this, especially on this time scale.

</details>

有大量研究和轶事数据表明，AI 和 agentic coding 正在推动这些吞吐量增长。甚至我们的图表也显示了这种相关性。注意拐点在哪里：AI 支出在 2026 年初开始增长，而吞吐量也在那时开始稳步上升。

<details><summary>Original English</summary>

There's plenty of research and anecdotal data to know that AI and agentic coding are driving these throughput gains. Heck, even our charts show the correlation. Notice where the inflection points are. AI spend increased in early 2026, when throughput gains start a steady increase of their own.

</details>

不过，这两个数字之间存在张力。你怎么调和它们？支出增长了 60 倍，吞吐量也增长了 43%。这是好事还是坏事？43% 是个大数字，但 60 倍也是。

<details><summary>Original English</summary>

There's a tension with these two numbers, though. How do you reconcile them? Spend is up 60x. Throughput is also up 43%. Is that good? Bad? 43% is a big number, but so is 60x.

</details>

你怎么知道自己花得够不够？是不是还有更多生产力提升被预算卡住了？我们应该把支出再增加 50% 还是 2 倍？又或者，你怎么知道自己花得太多了？我相信在座很多人都能感受到这种张力。

<details><summary>Original English</summary>

How do you know if you're spending enough? Is there more productivity gain locked behind a checkbook? Should we increase spend 50% 2x more? Or how do you know if you spent too much? I'm sure many of you have felt the tension here.

</details>

CFO 或董事会会要求看到这笔支出的回报凭证。你能拿得出来吗？“合并的 PR 增长了 43%”能让他们满意吗？另外，如果你限制使用量和支出，会发生什么？你是在阻止大家白烧 token，还是在扼杀进一步的效率提升？

<details><summary>Original English</summary>

The CFO or board are asking for the receipts of the spend. Can you show them? Will merged PRs are up 43% satisfy them? Also, what happens if you cap use and spend? Are you stopping from setting tokens on fire, or are you stunting further efficiency gains?

</details>

你可以问问其他公司的同行在花多少钱。但对很多人来说，这仍然是一个不断变化的目标。而且你怎么把它套用到自己的组织上？仅仅比较他们的账单和你的账单，显然是不够的。我们听说过有公司在 AI 上花费 10 万、50 万甚至数百万美元。随着现实逐渐显现，他们设定 AI 预算，然后又一次次重新设定。

<details><summary>Original English</summary>

You can ask peers at other companies what they're paying. For many, it's still a moving target, though. But how do you equate that to your org? Surely, just comparing their bill to yours is inadequate. We've heard the reports of we've heard the reports of companies spending 100k, 500k, even millions on AI. Setting, then resetting their AI budgets as reality sets in.

</details>

归根结底，这两个数字讲不清整个故事，即使放在一起，也漏掉了成本端最大的一行。这两个数字忽略了最大的成本：开发者薪资。

<details><summary>Original English</summary>

Ultimately, these two numbers can't tell the story, and even together, they miss the biggest line on the cost side. These two numbers leave out the biggest cost of all: developer salary.

</details>

### 每个 PR 的智能成本

AI 正在以前所未有的规模提升开发者生产力。它不仅仅是另一个工具，它是智能。这种智能极大地改变了每位开发者能产出多少东西。这就是为什么我们需要换一种方式看待它的成本——不是把它放在一旁当成管理费用，而是把它视为产出每个 PR 所需成本的一部分。我们把这称为一个 PR 的智能成本。把你付给工程师的钱和你付给 AI 的钱，放进同一个成本篮子里。

<details><summary>Original English</summary>

AI is making developers more productive on a scale we haven't seen before. It isn't just another tool; it's intelligence. This intelligence dramatically changes how much each dev can produce. That's why we need to think about its cost differently, not off to the side as overhead, but as part of what it takes to produce each PR. We're going to call this intelligence costs of a PR. What you pay your engineers plus what you pay for AI, put them together in one cost bucket.

</details>

在多产出一单位合并代码的成本中，AI 大约占 2.5%，薪资占剩下的 97.5%。这与其他已报告的数据一致，而且这份数据来自 2026 年 8 月。在这里，token 才是便宜的那部分。

<details><summary>Original English</summary>

AI is about two and a half percent of the cost to produce another unit of merged code. Salary is the other 97 and a half percent. This is in line with other reported figures, and this data is from August 2026. Here, tokens are the cheap part.

</details>

但那只是当前的相对成本，不是美元金额。我们来看看过去一年一个合并 PR 的成本发生了什么变化。过去一年，单个合并 PR 的美元成本下降了 26%。注意，不是创建的 PR，而是合并的 PR。这已经把评审时间计入其中，而且通过了一定程度的质量门禁。单个合并 PR 成本的下降，已经包含了同一时间范围内 AI 成本 60 倍的增长。

<details><summary>Original English</summary>

But that's current relative costs, not dollars. Let's look at what happened to the cost of a merged PR over the last year. The dollar cost of a merged PR fell 26% over the last year. Not PRs created, but PRs merged. Review time is factored in, and some level of quality gates has been cleared. That decline in cost per merged PR includes the 60x increase in AI costs over the same time frame.

</details>

这种变化也几乎是普遍的。我们研究的公司中有 83% 出现了单个 PR 成本下降。这说明了什么？额外的吞吐量增长正在把薪资分摊到更多 PR 上，而且分摊的速度快于 AI 成本增长的速度。

<details><summary>Original English</summary>

The change is nearly universal too. 83% of the companies we studied showed a drop in cost per PR. What does this tell us? The additional throughput gains are being spread are are spreading salary thinner across PRs, and this is happening faster than the AI costs are increasing.

</details>

### 按 token 支出分组

token 支出的差异范围有多大？我们按 token 使用量给公司排序，然后分成五等分（五分位数）。这里的范围相当大。使用量最轻的一组，单个 PR 成本中大约只有 0.3% 是 AI。这相当于每位开发者每月约 6000 万个 token。

<details><summary>Original English</summary>

What's the range in token spend? We rate companies by token usage, then group them into quintiles or fifths. The range here is quite large. The lightest group, about 0.3% of the cost of a PR, is is AI. This represents about 60 million tokens per dev per month.

</details>

每位开发者 AI 支出最高的前 20%，我们称之为重度支出组。在那里，PR 成本中有 8.5% 是 AI。这相当于每位开发者每月约 25 亿个 token，比最轻的那一组高出约两个数量级。在接下来的几张幻灯片里，我们将使用这些分组来看看 token 支出如何影响其他指标。

<details><summary>Original English</summary>

The top 20% of AI spend per dev, we're going to call the heaviest spend group. There, eight and a half percent of the PR costs is AI. This represents about 2.5 billion tokens per dev per month, about two orders of magnitude more than the lightest group. We'll use these groups on the next slides to see how token spend influences other metrics.

</details>

首先是 PR 吞吐量，以每位开发者合并的 PR 数衡量，并按上一页相同的 AI 支出五分位数拆分。支出较低的四个五分位组，PR 吞吐量增长了大约 40% 上下。但重度支出组提升得更多，达到了 67% 的增长。更多的 AI 支出带来了更高的吞吐量增长。

<details><summary>Original English</summary>

First, PR throughput measured as merged PRs per dev, split by the same AI spend quintiles on the previous slide. The bottom four fifths of spenders saw PR throughput gains of around 40%, give or take. But the heavy spend group improved more, at a 67% increase. More AI spend led to more throughput gains.

</details>

现在我们来看看单个 PR 的成本。各个组别再次全面呈现正面结果。所有 AI 使用组的单个 PR 成本都在下降。

<details><summary>Original English</summary>

Now let's look at the cost per PR. Positive results are seen again across the board. Cost per PR is dropping for all AI usage groups.

</details>

然而，同样地，最重度的五分之一，也就是支出最多的公司，改善幅度最大。过去一年，他们的单个 PR 成本下降了 32%。其他四个组则看到单个 PR 成本下降了约 25%。相比投入较少的同行，在 AI 上投入和支出更多的公司，在单个 PR 成本上获得了更大的改善。

<details><summary>Original English</summary>

However, again, the heaviest fifth, so the the companies that spent the most improved the most. They saw a cost per PR decrease of 32% over the last year. The other four groups saw about a 25% decrease in cost per PR. Investing and spending more on AI fueled more of an improvement in cost per PR compared to peers who leaned in less.

</details>

所以，正如我们在整体平均值中看到的那样，单个 PR 成本的变化主要由 PR 吞吐量驱动，而不是由 AI 支出驱动。重度支出组的 PR 吞吐量增长了 67%，而他们的同行大约是 40% 左右。把同样的薪资分摊到每月更多的 PR 上，带来的影响比不断上升的 AI 成本更大，因为 token 才是便宜的那部分。

<details><summary>Original English</summary>

So we saw that the pop the same same as we saw in the population average cost per PR changes are driven largely by PR throughput, not by AI spend. The heavy spenders experienced PR throughput gains of 67% compared to about 40ish percent for their peers. Spreading the same salary across more PRs in the month has more of an effect than the rising AI costs, because tokens are the cheap part.

</details>

这并不是说组织应该肆无忌惮地白烧 token、毫无节制地花钱。这张图里，横轴是使用的 token，纵轴是单个 PR 的成本。一开始有一段陡峭的下降，相对较小的 AI 支出就能带来巨大的初期收益。随着 token 使用量增加，单个 PR 成本的改善幅度会减小。这就是边际收益递减。

<details><summary>Original English</summary>

This is not to say that orgs should light tokens on fire and spend with abandon. Here, we're looking at tokens used on the horizontal axis and cost per PR on the vertical axis. There's a steep drop at the beginning, where relative small AI spend results in large gains initially. As token usage increases, the cost per PR improvement decreases. This is diminishing returns.

</details>

不过我要强调，边际收益递减并不等于没有收益。我们看到前 10% 的公司使用的 token 是中位数的 8 倍，同时实现了低 25% 至 27% 的单个 PR 成本。总有一天 token 不再是便宜的那部分，但总体而言，对于绝大多数现实世界中的公司来说，我们还远没有接近那个阈值。更多的 token 带来更多的 PR，从而带来更低的交付成本。

<details><summary>Original English</summary>

I want to stress, though, diminishing returns is not the same as no returns. We're seeing that the top 10% are spending 8x the tokens compared to the median, and achieving a 27, 25% lower cost per PR. There will be a time when tokens aren't the cheap part, but by and large, for most companies out in the wild, we're not close to that threshold. More tokens leads to more PRs, which leads to a lower cost of delivery.

</details>

到目前为止，我们谈论的都是公司层面。接下来，我想稍微岔开一下，聊聊我们针对开发者做的一项研究。在这项研究中，我们对比了同一位开发者重度使用 token 的几周，以及他使用 token 较少的几周。我们看到了同样的现象，只不过是在个人层面。把每位开发者重度使用 agent skill 的几周与他们不使用 skill 的几周相比：他们在 token 上多花了大约一倍的钱，合并的 PR 多了 27%，而且把薪资和 token 合在一起计算时，每个 PR 的成本降低了约 18%。

<details><summary>Original English</summary>

So far, we've talked about companies. Next, I'd like to take a tangent and talk about a study we did with developers. Here, we looked at developer weeks with heavy token use compared to the same developer weeks with lower token use. Here, we saw the same phenomenon, just at the individual level. Compare each developer's heavy agent skill weeks with their own weeks without skills. They spend about twice as much on tokens, merged 27% more PRs, and reach PR costs and each PR costs about 18% less once salary and tokens are counted together.

</details>

### 质量与 PR 大小的疑问

每当我讲到这项研究时，常会遇到两个很合理的疑问。第一，做得更快是不是意味着做得更差？第二，我们看到的更多 PR、也就是吞吐量增长，是不是由更小的工作块驱动的？

<details><summary>Original English</summary>

There are two fair curiosities I get when I talk about this work. First, does faster work result in worse work? And second, are the more PRs, the throughput gains that we're seeing, are they being driven by smaller chunks of work?

</details>

第一个疑问是：更便宜、更快的工作，是不是质量更差？如果 AI 让 PR 变得更快、更便宜，我们是不是只是在更快地发布更多错误？一个替代指标是 revert（回滚），也就是撤销此前某个 PR 的已合并 PR。在大部分 token 增长发生之前，重度支出组（前五分之一）的起点就是最低的，而且每个组的 revert 率都略有下降。虽然这些变化幅度略低于数据噪声水平，不能作为质量改善的证据，但更重要的是，我们没有看到随着更高的 token 支出和更快的 PR 吞吐量而出现令人担忧的、普遍或严重的质量问题迹象。

<details><summary>Original English</summary>

First curiosity is cheaper, faster work, worse work. If AI makes PRs faster and cheaper, are we just shipping more mistakes? One proxy for this is reverts, merged PRs that undo an earlier PR. The heaviest fifth started lowest before most of the token growth, and revert rates dropped slightly for every group. Though these deltas are just slightly below the noise in the data, it's not evidence of improvement here. However, more importantly, we're not seeing any worrying signs of rampant or severe quality issues with higher token spends and faster PR throughput.

</details>

第二个疑问是：吞吐量增长是不是由更小的 PR 驱动的？这一点可以明确地说：不是，不是更小的 PR。事实上，AI 正在推动每个 PR 生成的代码行数增加。在座的开发者对此应该毫不意外。如果你曾对冗长、不必要的 AI 行内注释，或者一整个文件里大多无关紧要的测试翻过白眼，请举手。生成式 AI 就是喜欢生成代码。

<details><summary>Original English</summary>

The second curiosity is throughput driven by smaller PRs, and this is demonstrably no, not smaller PRs. In fact, AI is driving an increase in lines of code generated per PR. This is no surprise to the devs in the room. Raise your hand if you've rolled your eyes at verbose, unnecessary inline AI comments or a file full of mostly irrelevant tests. Gen AI Gen AI likes to generate code.

</details>

此外，开发者创建代码的门槛变低了，大家也有一种倾向：在同一个 PR 里多做一点，而不是再新开一个工单。可能就再发一两个 prompt，顺手处理一下这个边界情况，或者把这个和那个元素合并在一起，少折腾几个 PR。不过，这与大家最近感受到的 PR 评审压力不太合拍。而且 AI 本身也在变得更强大，所以我们的野心也变大了。

<details><summary>Original English</summary>

Also, the bar to create is low for devs, and there's a pull to do more per PR instead of spending up another ticket. It's just one, maybe two prompts, and I'll handle this edge case, or I can combine this in that element. Fewer PRs to wrangle. This doesn't mesh well with the PR review stress folks are feeling these days, though. There's also AI is just becoming more capable, so we're getting more ambitious.

</details>

深入探讨到底是什么在驱动这种代码行数变化，超出了今天演讲的范围。但是，PR 吞吐量的增长并不是来自更小的 PR。这对大多数人来说很符合直觉，但验证一下仍然是好事。

<details><summary>Original English</summary>

It is beyond this talk to dig into what's actually driving those level of lines of code changes. However, the increase in PR throughput is not coming from smaller PRs. This is intuitive for most, but it's still good to verify.

</details>

### 回到最初的问题

回到开场的问题：花 60 倍的钱换取 43% 的产出增长，值不值？孤立地看，你无法判断。你应该同时跟踪这两个指标，它们很重要，但它们只是辅助指标。

<details><summary>Original English</summary>

Back to the opening question: Is 60x more spend worth 43% more output? You can't tell in isolation. You should track both; they are important numbers, but they're supporting metrics.

</details>

每个 PR 的 AI 支出，是你购买的、用来帮助开发者提速的智能资源；每位工程师的 PR 数，是你通过这笔支出换来的结果。然而，只看这两者会掩盖其中的权衡。把薪资放进公式里，用成本除以吞吐量，你就能得到答案。

<details><summary>Original English</summary>

AI spend per PR is the intelligence that you're buying as a resource to help make your devs go faster. PRs per engineer is what you're getting with that spend. However, looking at those hides the trade-off. At at but put salary into the equation and take the ratio of cost to throughput, and there you get your answer.

</details>

同一时期，单个 PR 的成本下降了 26%。很明显，尽管账单在增加，AI 仍在推动成本效率提升。而且相对而言，为了获得这些效率提升所需的 AI 支出很小。AI 仍然只占单个 PR 成本的一小部分：平均 2.5%，即使在重度支出组也不到 10%。

<details><summary>Original English</summary>

Cost per PR is down 26% over that same time period. It's clear AI is driving cost efficiencies despite the increasing bills. And the AI spent the AI spend needed to get those efficiencies is small, relatively speaking. AI is still a sliver of what a PR costs. Two and a half percent on average, under 10% for the heavy spender group.

</details>

token 才是便宜的那部分。在我们观察到的范围内，更高的支出持续带来回报：token 使用量更高的用户实现了 67% 的 PR 吞吐量增长，而支出较低的同行是 40%。这推动他们的单个 PR 成本下降了 32%，而支出较低的同行约为 25%。再看 PR 成本与 token 比例的曲线，按 token 使用量排在前 10% 的公司月份，使用的 token 是中位数的 8 倍（口误曾说成 10 倍），但单个 PR 的成本比中位数低 25%。

<details><summary>Original English</summary>

Tokens are the cheap part, and the range that we see more spend kept paying heavier token users saw 67% PR throughput gain compared to 40% for their lower spend peers. This drove cost per PR down 32%, compared to about 25% for the lower spend peers. Looking at the PR cost to token ratio curve, the top 10% of company months by token usage resulted in 10 or 8x the tokens, but 25% lower cost per PR compared to the median.

</details>

AI 正在以前所未有的规模提升开发者生产力。它不仅仅是另一个工具，它是智能，改变了每位开发者能产出多少东西。这就是为什么我们需要换一种方式看待它的成本——不是把它放在一旁当成管理费用，而是把它作为产出每个 PR 所需成本的一部分。你需要把 AI 支出和人力支出、也就是工程师薪资加在一起，来计算你真实的单个 PR 成本。

<details><summary>Original English</summary>

AI is making developers more productive on a scale we haven't seen before. It isn't just another tool; it is intelligence, which changes how much each dev can produce. That's why we need to think about its cost differently, not off to the side as overhead, but part of what it takes to produce each PR. You need to add the AI spend and the human spend, the human salary spend, together to calculate your real costs per PR.

</details>

这并不是说要随便花钱。当然，你应该留意失控的任务，应该跟踪你的 AI 支出。我不是说不要看每个 PR 投入了多少 AI 支出，我是说不要让它成为你的主导指标。

<details><summary>Original English</summary>

This isn't to say spend frivolously. Sure, you should watch for runaway jobs. You should track your AI spend. I'm not saying don't look at how much AI is going, how much AI spend is going in each PR. I'm saying don't let that be your driving metric.

</details>

新的框架可能会引导你思考其他投资的方式和时机，比如集成模型路由器（model router）、对自己的模型进行后训练（post-training）、实施 token 限制等等。你是通过努力控制 AI 成本能获得更多效率，还是通过继续投资能提高吞吐量的事情（比如更多的 AI 赋能）？无论哪种方式，都要每个月跟踪每个 PR 的总智能成本——人力加 AI。

<details><summary>Original English</summary>

A new framing might steer how and when you think about other investments, like integrating model routers, post-training your own model, implementing token limits, etc. Will you get more efficiencies out of trying to control AI costs, or by continuing to invest in things that increase throughput, like more AI enablement? Either way, track the total intelligence costs, human plus artificial, per PR every month.

</details>

把单个 PR 成本放在 AI 账单和 PR 吞吐量旁边，你的趋势如何？吞吐量在持续改善吗？那些成本效率、交付成本呢？同时把 revert 和质量指标放在旁边作为制衡。我们不需要 AI 生成的垃圾代码（AI slop）把齿轮卡住。

<details><summary>Original English</summary>

Next to that AI bill, and next to the PR throughput, how are you trending? Is throughput continuing to improve? What about those cost efficiencies, the cost to deliver? Watch reverts and quality metrics beside all of this as a counterweight. We don't need AI slop mucking up the gears.

</details>

所以，进入预算季时，把单个 PR 的成本摆上桌面，而不只是你的 token 账单，也不只是吞吐量增幅。账单告诉你花了多少钱，单个 PR 的成本告诉你这钱花得有没有效果。而目前对于大多数公司来说，它给出的信号是：继续投资。在获取效率提升这件事上，token 才是便宜的那部分。

<details><summary>Original English</summary>

So heading into budget season, bring cost per PR to the table, not just your token bill, not just the throughput bump. The bill tells you what you spent. Cost per PR tells you whether it worked, and right now for most companies, it says keep investing. Tokens are the cheap part to get efficiency gains.

</details>

做得好，你已经看到最后了。如果你想了解我们的最新研究——这些研究同样源自业内规模最大的工程工作流与 AI 遥测数据集——可以在 LinkedIn 上关注我、我的同事或 Jellyfish，订阅我们的 Substack，或者查看我们网站上的 Jellyfish 博客。如果你想在追踪组织工程工作流和 AI 效能（包括单个合并 PR 成本）方面获得帮助，请访问我们的网站预约演示，或者联系我，我会帮你对接合适的人。

<details><summary>Original English</summary>

Well done. You made it to the end. Here's how you can stay up to date with our latest research, which again draws from the largest engineering workflow and AI telemetry data set in the industry. You can follow me on LinkedIn, my colleagues, or Jellyfish. Subscribe to our Substack, or you can check out our Jellyfish blog on the website. If you want help tracking your org's engineering workflow and AI effectiveness, including cost per merged PR, go to our website and book a demo, or reach out to me, and I'll get you connected to the right folks.

</details>

再次自我介绍，我是 Jellyfish 的 AI 研究与工程负责人 Steve Jamieson。感谢观看，再见。

<details><summary>Original English</summary>

Again, I'm Steve Jamieson, AI research and engineering leader at Jellyfish. Thanks for watching. Cheers.

</details>