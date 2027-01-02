---
author: AI Engineer
date: '2026-10-13'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=gDRCpTMCqEU
speaker: AI Engineer
tags:
  - ai-adoption
  - due-diligence
  - automation-metrics
  - cost-analysis
  - quality-assurance
title: AI 技术尽职调查：算术、定义与评估的三重检查
summary: 作者 Sukaina 提出 AI 技术尽职调查的三项核心检查：算术（对比工作量与全口径人力成本）、定义（明确自动化层级与直通率）及评估（验证质量标注与专家一致性），旨在通过经济账检验 AI 宣称的真实性。
insight: ''
draft: true
series: ''
category: ai-application
area: tech-engineering
project: []
people:
  - Sukaina
  - Chan Chong
companies_orgs:
  - Uber
  - Meter
  - Builder AI
  - 华尔街日报
  - 金融时报
products_models: []
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
我叫 Sukaina，是一名 AI 技术负责人。今天我来聊一聊：当 PPT 上写着“70% 自动化”时，技术尽职调查究竟会发现什么。可能有人给你看过类似“快了 55.8%”这样的数字，而你一直在犹豫该不该信。其实，这个数字来自一项针对 95 名专业开发者的对照实验，但任务只是基于模板、针对 12 个可见测试构建一个 JavaScript HTTP 服务器。今天，我将分享 AI 时代技术尽职调查的三个检查项。

<details><summary>Original English</summary>

My name is Sukaina, and I'm an AI tech lead. And today, I'm here to talk about what technical due diligence finds when the deck says 70% automated. Someone has probably shown you a number like this, 55.8% faster, and you've been wondering whether to believe it or not. Well, this one comes from a controlled experiment with 95 professional developers, but the task was one JavaScript HTTP server built from a template against 12 visible tests. Today, I'll give you three checks for what technical due diligence finds in the AI era.

</details>

事实上，我在这一问题的双方阵营中都深耕了 80 多年。在基金端，我构建过供投资专业人士使用的 AI 系统。在建设端，我目前负责生产环境中的 AI 评估，并协助产出提交给高管的各项数据。

<details><summary>Original English</summary>

I've actually spent more than 80 years on both sides of the question. On the fund side, I built AI systems that investment professionals use. On the build side, I now lead AI evaluation in production and help create the numbers that reach executives.

</details>

危险的数字并不总是编造出来的。它往往是一个真实的测量结果，却被推导出了它无法支撑的结论。Chan Chong 对买方视角有过一个很好的描述：为备忘录而建，而不是为演示而建。我想把这个标准扩展到运营指标上。

<details><summary>Original English</summary>

The dangerous number is not always fabricated. It's often a genuine measurement carried into a conclusion it cannot support. Chan Chong described the buyer side in a nice way: build for the memo, not for the demo. I want to extend that standard to operational metrics.

</details>

### 第一项检查：算术

第一项检查不需要任何模型知识，纯属算术。从观测数据来看，高 AI 采用率的团队合并的 pull request 数量增加了 98%。pull request 评审时间增加了 91%，平均 pull request 体积增大了 154%。该样本覆盖了 1,255 个团队中的 10,000 多名开发者。

<details><summary>Original English</summary>

And the first check requires no knowledge of models; it's pure arithmetic. In far as observational data, high AI adoption teams merge 98% more pull requests. Pull request review time increased by 91%, and the average pull request became 154% larger. And the sample covered more than 10,000 developers across 1,255 teams.

</details>

这并不能证明 AI 增加了人力编制。这是观测性遥测数据，而非受控的劳动力研究，但它仍然给我们敲响了警钟：进入系统的工作变多了，下游的评审负担也随之加重。因此，在尽职调查中，要向公司索取其自身 18 个月的数据序列，将工作量与全口径人力成本并列对比，把因 AI 而存在的所有工作都算进去，比如操作员、评审员、培训师、升级处理和返工。如果人力投入随工作量同步增长，那么 PPT 描述的只是辅助，而非替代人力。

<details><summary>Original English</summary>

This does not prove that AI increased headcount. It's an observational telemetry, not a controlled labor study, but it still gives us a warning: more work entered the system, and the downstream review burden grew with it as well. So, in diligence, ask for the company's own 18-month series, put workload volume next to the fully loaded human labor, count everyone whose work exists because of AI, for example, operators, reviewers, trainers, escalation, and rework. If human labor tracks workload volume, the deck has described assistance, not labor removal.

</details>

### 第二项检查：定义

但即使算术过关了，定义这一关仍可能失守。比如，Uber 表示其 70% 的 pull request 归因于 AI。这很令人印象深刻。但它仍然没有告诉我们完全自主率是多少。统计周期和总数也都没有披露。

<details><summary>Original English</summary>

But when the arithmetic survives, the definition call still can fail. Uber, for example, says that 70% of its pull requests are AI attributed. This is impressive. It still does not tell us the full autonomous rate. The period and total count were not disclosed either.

</details>

因此，每一项自动化宣称都落在这个阶梯的某一层上：要么是 AI 起草，要么是人工编辑，要么是人工批准，要么是完全无人工干预。

<details><summary>Original English</summary>

So every automation claim sits somewhere in this ladder. It's either AI drafted it, or edited by humans, or approved by humans, or no human intervention.

</details>

金融领域对最后一种已经有一个很好用的术语，叫做“直通式处理”。它的定义是在你划定的边界内，端到端完全无需人工干预。那么这里的边界是在代码起草完成时结束，还是在 pull request 获批时结束，抑或是在变更上线到生产环境时结束？所以请记住，“AI 归因”和“自主”是两种不同的宣称。

<details><summary>Original English</summary>

Finance already has a useful term for the last one. It's called straight through processing. Define it as a complete end-to-end without human intervention inside a boundary you name. So does the boundary here ends when the code was drafted, or when the pull request is approved, or when the change reaches production? So remember, AI attributed and autonomous are two different claims.

</details>

### 第三项检查：评估

好，现在假设定义是精确的。那我们可以信任测量结果吗？Meter 在针对人工基线进行调整后，发现自动化评分器与合并决定之间存在 24 个百分点的差距。来自三个代码仓库的四名维护者评审了 296 个由 AI 生成、针对不同独立 issue 的 pull request。他们并不知道补丁来自 AI 还是人工。结果显示，自动化评分器比真正负责验收工作的人乐观得多。

<details><summary>Original English</summary>

Okay, now suppose the definition is precise. Can we trust the measurement? Meter found a 24% point gap between automated grader and merged decision after adjustment to the human baseline. Four maintainers from three repositories review 296 AI-generated pull requests across different unique issues. They did not know whether the patch came from AI or human. The automated grader was substantially more optimistic than the people responsible for accepting the work.

</details>

这并不奇怪。我在另一端也见过同样的情况。在我参与过的一个项目中，10 个输出中有 10 个能通过自动化验证。一旦请专家坐下来把关，几乎没几个能过关。

<details><summary>Original English</summary>

Not a surprise. I have seen the same thing from the other side. One of the project I worked on, 10 out of 10 output would pass the automated validation. Once you bring the experts on the table, barely few survive.

</details>

这就是为什么评估成熟度是我会寻找的第一个可信度信号。所以一定要问：是谁标注了 ground truth，专家之间是否达成一致，以及有没有人衡量这种一致性。要问自动化评审器是对照什么进行验证的，还要问有哪些糟糕的输出漏网了。

<details><summary>Original English</summary>

This is why evaluation maturity is the first credibility signal I would look for. So always ask who labeled ground truth and whether the expert agrees, and whether anyone measures that agreement. Ask what the automated judge was validated against, and ask what bad output escaped.

</details>

那么，当算术、定义和评估全都失守时，警告还是必须转化为决策，不是吗？这并不是说薄弱的 AI 定位导致了 Builder AI 的倒闭。它的破产涉及超出 AI 宣称之外的营收和融资问题。

<details><summary>Original English</summary>

So when arithmetic, definition, and evaluation all fail, a warning still has to become a decision, right? This is not a claim that weak AI positioning caused Builder AI collapse. Its insolvency involved revenue, financing issues beyond AI claims.

</details>

这一尽职调查的教训早在 2019 年就开始了，当时《华尔街日报》公开质疑了其 AI 能力宣称。2025 年 5 月，《金融时报》又报道称，其 2024 年营收预期已从 2.2 亿美元下调至约 5,500 万美元。6 月 2 日，该公司申请了 Chapter 7 破产清算。所以警告一直都存在，但流程没能把它变成一道关卡。

<details><summary>Original English</summary>

The diligence lesson started way back in 2019 when the Wall Street Journal publicly questioned the claim of the AI capability. In May 2025, the Financial Times also reported that its 2024 revenue estimated had been revised from $220 million to roughly $55 million. On June 2nd, the company filed Chapter 7. So the warning existed, but the process did not turn it into a gate.

</details>

因此，即使一项宣称通过了这些检查，它仍然必须经受住经济账的考验。先从符合条件的工作流价值开始，乘以实际采用率、直通式处理成功率和验收合格的质量。然后减去 AI 成本、人工评审、升级处理和返工的成本。我想要的指标是“每个获验收自主任务的成本”。如果任务失败、升级或需要返工，都应当计入成本。

<details><summary>Original English</summary>

So even when a claim survives those check, it still has to survive the economics. So start with eligible workflow value, apply actual adoption, straight through process success, and accepted quality. Then subtract the cost of AI, human review, escalation, and rework. The metric I would want is cost per accepted autonomous task. If the task fails, escalates, or need rework, this belongs to the cost.

</details>

所以要把这些检查组合起来使用，这大概就是我下次开会会带在身边的卡片。总结一下，三项主要检查：第一，算术，将工作量与全口径人力成本进行对比；第二，定义，明确所处的阶梯层级，并索取指定工作流内的直通率；第三，信号，问清谁来定义质量、专家是否达成一致，以及有哪些糟糕的输出漏网。然后，只把通过检查的宣称转化为单位经济效益，当然，最终决定是相信它、测试它，还是转身离开。

<details><summary>Original English</summary>

So always put those checks together, and this is the card I would probably take with me to the next meeting. To sum up, three main checks: the arithmetic, compare workload volume with fully loaded human labor. Two, the definition, identify the rung and request the straight through rate inside the named workflow. Three, the tell, ask who defines quality, whether expert agrees, and what bad output escapes. Then translate only the surviving claims into a unit economics, and of course, believe it, test it, or walk away.

</details>

可打印的卡片和所有来源说明都在网站上，这个二维码可以带你过去。拿好卡片，扫码打印，带去你下一次供应商会议或投资讨论吧。请永远记住，尽职调查的工作不是问这个数字是否令人印象深刻，而是问：为了让这个数字真正有意义，哪些前提必须成立。谢谢。

<details><summary>Original English</summary>

The printable card and all the source notes are in the website, and this QR code will lead you to it. So take the card, scan it, print it, and take it to your next vendor meeting or investment discussion. And always remember, the job of diligence is not to ask whether the number is impressive. It's to ask what must be true for the number to matter. Thank you.

</details>