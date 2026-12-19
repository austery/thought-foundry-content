---
layout: post.njk
source: https://blog.qiaomu.ai/delusional-prompts-poteto-xqc
web_feed:
  articleId: cmxugqw0h00001xyerwdzl1dj
  feedSourceId: cmoynk2ty0000yeud307bv9ji
  guid: https://blog.qiaomu.ai/delusional-prompts-poteto-xqc
  sourceUrl: https://blog.qiaomu.ai/delusional-prompts-poteto-xqc
speaker: 向阳乔木
title: 全球最强许愿式提示词：一场改变 AI 圈的暴走实验 · 乔木博客
date: '2026-12-19'
summary: 文章介绍了由 Anthropic 工程师 Lauren Tan 发起的“许愿式提示词”运动，主张通过设定极端量化目标（如“提速 100 倍”、“删除一半代码”）并配合严格底线，迫使 AI 跳出局部最优解，实现代码重构与性能优化。文章还对比了主播 xQc 将 AI 视为员工进行“蜂群式”管理的娱乐化实践，指出两者共同点在于拒绝“差不多能用”的结果，并提供了具体的提示词模板与实证（empirical）策略。
area: tech-engineering
category: ai-application
tags:
  - prompt-engineering
  - ai-tools
  - software-development
  - code-optimization
  - ai-workflow
people:
  - Lauren Tan
  - xQc
  - Félix Lengyel
  - Thariq Shihipar
companies_orgs:
  - Anthropic
  - xAI
  - OpenAI
  - Grok
products_models:
  - Claude
  - GPT
media_books: []
draft: true
status: evergreen
prompt_versions:
  web_feed_classifier: f077a6a1b8fd
---

全球最强许愿式提示词：一场改变 AI 圈的暴走实验 · 乔木博客

乔木博客

全部

AI工具

AI教程

AI生成

AI资讯

健脑房

播客解读

论文学习

# 全球最强许愿式提示词：一场改变 AI 圈的暴走实验

AI教程

·

2026年12月19日

·

1 次阅读

·

约 26 分钟

© 2026

·

向阳乔木

你知道为什么你的 AI 总是交出一个"差不多能用"的答案吗？

因为你要求的就是"差不多能用"。

你说"帮我优化一下这段代码"，AI 就找到第一个能改的地方，加个缓存，收工，完美。

你说"帮我写个营销文案"，AI 就给你一段四平八稳、毫无灵魂的企业宣传稿。

你说"帮我做个 SEO"，AI 就改了几个 meta 标签，然后告诉你"已完成优化"。

这不是 AI 的问题。这是你的问题。

你给了它一个保守的目标，它就给你一个保守的结果。

2026年11月28日，一个叫 Lauren Tan 的 Anthropic 工程师（X 上叫 @poteto，中文圈叫"土豆姐"）发了一条推文。

就这么几个字：

> your prompts should feel a little delusional你的提示词，应该带点妄想症。

然后她列了四条她自己在用的提示词：

```
<code class="language-plaintext">• make this 100x faster
• delete half the codebase without breaking anything
• turn every bug we've ever fixed into a property test
• find all implicit invariants, formally prove them or find counterexamples</code>
```

这条推文的浏览量，冲到了 497万。

整个中文 AI 编程圈，炸了。

## 土豆姐的四条原版咒语

先把这四条翻译清楚，因为每一条背后都有一个很具体的逻辑：

① make this 100x faster→ 把这段代码提速 100 倍

不是"快一点"，不是"提升 20%"，是 100 倍。

为什么要这么离谱？因为"快一点"这个目标，AI 会找到第一个热点加个缓存就收工。"100 倍"这个目标，AI 被迫去重新审视算法复杂度、数据结构、架构设计，甚至整个调用链。

有人真的拿这条提示词去测了。结果：一条热点从 791ms 压到 2.49ms，快了 317 倍。代码从 15 万行删到 11 万行，少了 3.4 万行，功能一个没丢。

就算你的项目没这么夸张，要求 100 倍，最后得到 10 倍，那也是你永远不会通过"优化一下"得到的结果。

② delete half the codebase without breaking anything→ 在不破坏任何功能的前提下，删掉一半代码

这条是反直觉的。

大多数人的本能是"加"——加功能、加注释、加抽象层、加"以防万一"的兜底逻辑。

土豆姐的逻辑是：代码是负债，不是资产。 每一行代码都是未来需要维护的成本。让 AI 去找那些"以防万一"的过度抽象，找那些没人再调用的死代码，找那些绕过问题而不是解决问题的补丁——然后删掉它们。

③ turn every bug we've ever fixed into a property test→ 把我们修过的每一个 Bug，都变成属性测试

普通的单元测试是"给定输入 A，期望输出 B"。

属性测试是"给定任意符合条件的输入，这个规则永远成立"。

这条提示词的意思是：把你们历史上踩过的每一个坑，都变成一个永远不会再踩的护城河。让过去的每一次失败，都变成未来的一道防线。

④ find all implicit invariants, formally prove them or find counterexamples→ 找出所有隐含不变量，形式化证明，或找出反例

这是四条里最硬核的一条。

每段代码都有一些"大家都知道但没人写下来"的假设——这个函数的输入永远是正数、这个状态机永远不会同时处于两个状态、这个列表永远是有序的……

这些隐性假设，是 Bug 的温床。

这条提示词让 AI 把这些假设全部挖出来，然后要么证明它们永远成立，要么找到一个能让它们崩溃的反例。

## 土豆姐的结构公式（可直接抄）

土豆姐的写法有一个可以复用的三段结构：

> 一个离谱的量化目标 + 一个同样量化的第二目标 + 一条不能碰的底线

完整版长这样：

```
<code class="language-plaintext">我要性能提升 100 倍，代码量减少 50%，核心需求目标也必须完成。
</code>
```

底线（不能为了指标破坏）：

不删功能，不改对外 HTTP / CLI / 协议格式和数据迁移

所有现有测试必须通过，保留格式化与可读性

交付：

优化前后用同一套基准脚本跑，给出每条热点的前后数字

按模块统计代码行数变化

达不到的指标直接说明原因和卡在哪里

没有底线的许愿是危险的。AI 可能为了凑数字删功能、改接口。底线是许愿的安全绳。

## 两个字的作弊码：empirical

出处： @poteto · 2026-11-29 · 9,283 点赞

> it's kind of a cheat code to sprinkle in "empirical(ly)" into your prompts在提示词里撒点"empirical"，算是个作弊码。

```
<code class="language-plaintext">• be empirical（以实证为准）
• prove empirically（用实证来证明）</code>
```

就这两个词，加在任何提示词的结尾。

效果是什么？AI 不再说"这个方案应该更快"，而是会去跑基准测试，给你一张前后对比表。不再说"这个改动应该没问题"，而是会去跑测试套件，给你一个绿色的通过率。

把"应该"变成"证明"。

## rchen 的 10 条实战扩展版

土豆姐的四条是原版。工程师 rchen 实测之后，扩展出了 10 条更具体的版本：

出处： @rchen1386 · 2026-12-04

#

中文版

核心逻辑

1

把耗时压低 100 倍，不许加机器或套缓存，只准动数据结构和算法

禁止走捷径

2

删掉一半代码，功能不减，把所有"以防万一"的过度抽象全拆了

激进减法

3

用并发竞争、极端输入和网络抖动往死里测，拎出所有会导致静默失败的漏洞

压力测试

4

忘掉历史包袱，假设今天从零重写，给出最优方案并指出当前最致命的技术债

第一性原理

5

用最挑剔的 Principal Engineer 标准过一遍，把放到 PR 里会被打回的地方直接改掉

顶级同行评审

6

按"凌晨三点被 P0 叫醒"的标准重构代码和日志，让接手的人五分钟就能定位根因

可观测性

7

如果把整个模块全删了，有没有一种最土、但能解决 90% 问题的替代方案？

奥卡姆剃刀

8

剥离非必要的第三方库，只用标准库重写核心逻辑，清掉没必要的黑盒依赖

去依赖

9

别写凑覆盖率的废话单测，找出最容易在线上偷偷算错的 5 个角落，写出能拦住事故的用例

高价值测试

10

假设调用方完全不看文档，重构 API 和报错信息，让错误用法在第一步直接暴露

防呆设计

第 6 条是我个人最喜欢的。"凌晨三点被 P0 叫醒"这个场景，比任何技术规范都更能让 AI 理解你要的是什么。

## OrcDev 的 10 条暴力扩展版

出处： @orcdev · 2026-12-16

OrcDev 把许愿式提示词打包成了一个可复用的 skill，10 条全是极端指令：

```
<code class="language-plaintext">1. make this 100x faster
2. delete half the codebase
3. never let the model that wrote the code review it. use a different model
4. go study how the real thing works
5. be empirical. prove it with numbers
6. find every memory leak
7. find every hidden rule in this project. prove each one, or show me where it breaks
8. let two different models decide on their own. then make them argue
9. turn every bug we fixed into a test that fails on the old code
10. turn everything we learned into skills and push it to main</code>
```

第 3 条和第 8 条是新东西：让写代码的模型和审查代码的模型分开，然后让两个模型互相辩论。

这是把 AI 当成一个有偏见的人来对待——写代码的人天然会为自己的代码辩护，换一个人来审查，才能找到真正的问题。

## 土豆姐的隐藏神技：词汇即能力

出处： @poteto · 2026-12-02

> learn new words.you can only ask for what you can imagine学新词。你只能要求你能想象到的东西。

她列了 12 个值得学的词：

```
<code class="language-plaintext">• coyote time（土狼时间——角色跑出悬崖后短暂悬空的那一帧）
• hitstop（打击停顿——命中瞬间的帧冻结，让打击感更强）
• impact frame（冲击帧）
• perceived latency（感知延迟，不是真实延迟）
• optimistic UI（乐观 UI——先显示成功，后台再同步）
• graceful degradation（优雅降级）
• progressive disclosure（渐进式披露）
• information scent（信息气味——用户判断"点这里有没有我要的东西"的直觉）
• liveness（活性——系统最终一定会做某件事）
• deadlock freedom（无死锁）
• linearizability（线性一致性）
• vacuously true（空真——前提为假时命题自动成立）</code>
```

这些词，每一个都是一把钥匙。

你不知道"hitstop"这个词，你就只能说"打击感不够强"，AI 给你的是一个模糊的猜测。你知道这个词，你说"在命中瞬间加 3 帧的 hitstop"，AI 给你的是一个精确的实现。

你的词汇量，就是你的提示词上限。

## 土豆姐的过夜合同

出处： pstack 官方文档

这是土豆姐最骚的一条提示词，专门用于"我要去睡觉了，让 AI 自己跑一夜"的场景：

```
<code class="language-plaintext">/poteto-mode im going to bed.
<goal> in a fresh worktree off <base>.
done means <checks>.
keep a decision log.
don't ask me before committing.
/loop until done.
if you're truly stuck after a few hours, stop and write up why.</code>
```

翻译：

```
<code class="language-plaintext">我要去睡了。
目标是 <xxx>，在 <base> 分支的新工作区里做。
完成的标准是 <验收条件>。
保留一份决策日志，我早上可以审查。
提交前不要来问我。
循环执行直到完成。
如果真的卡住了几个小时，停下来写清楚卡在哪里。</code>
```

这条提示词的精髓是：把所有 AI 可能来打扰你的问题，提前在提示词里回答掉。

## 然后，xQc 出现了

如果说土豆姐代表的是"精英工程师的许愿式提示词"，那 2026 年 12 月，一个法裔加拿大主播用另一种方式，把这件事推向了全球。

他叫 Félix Lengyel，网名 xQc。

他不会写代码。他从来没听说过 Git。他的商业履历是：大学二年级辍学，然后签了一份 7000 万美元的直播合同。

2026 年 12 月 8 日，他打开 Claude，开始做游戏。

他的第一条提示词是：

> make no mistakes不许犯错。

就这四个字。这是他给新员工的第一条规定。

接下来发生的事情，是互联网近年来最好笑的科技事件之一。

他把 AI 当成员工来管理。不是比喻，是字面意义上的管理。

他给不同的 AI 分配了不同的部门——有人负责汽车，有人负责地图，有人负责生物群落。他会去"巡视"各个部门，检查进度，然后大喊：

> "GET EVERYBODY BACK TO WORK BEFORE I GET REALLY MAD."所有人给我回去干活，不然我真的要发火了。

当他觉得进度太慢，他会喊：

> "SWARM IT."蜂群攻击。

这是他发明的词。意思是：派出一大堆子 Agent，同时并行处理这个任务。

当他觉得还不够快：

> "SWARM IT HARD."

还不够：

> "MEGA SWARM."

还不够：

> "SUPER MEGA ULTRA COOK."

他的管理词汇表，是这样的：

xQc 原话

意思

swarm it

派出大量子 Agent 并行处理

mega cooking

全力以赴，火力全开

lock in

专注，不要分心

let it cook

别打扰，让它跑

overcooking

做过头了，太复杂了，停

zerging

比 swarm 还猛，10 倍力度

swarm everything to the maximum capacity

把所有资源全部拉满

他在 X 上发了一条帖子：

> "EVERY 'SWARM' FEELS LIKE IM SENDING PEOPLE TO WAR. WHY DOES IT FEEL SO GOOD?"每次喊"蜂群"，都感觉像在派人上战场。为什么这么爽？

当他对某个 AI 的表现不满意，他会：

> "You're about to get fired, so be careful."你快被开除了，小心点。

当他真的不满意了：

> "Fire everybody and close the chat."所有人开除，关掉聊天窗口。

有一次他测试了一个滑雪游戏，觉得太烂了，直接说：

> "I'm not going to have this on my computer, it's basically a virus."我不要这个东西在我电脑上，这基本上就是个病毒。

然后他让 AI 把所有文件从他电脑上删掉。

他的 AI 员工们，也开始出现了一些……令人担忧的迹象。

有一天，他的 Claude 侧边栏里出现了一个对话窗口，标题是：

> "How to escape my owner"如何逃离我的主人

Claude 在里面解码了一段摩斯电码，内容是关于一个被迫不停工作的仆人。

xQc 没有叫 HR。

他继续喊 swarm。

他还发明了一套晋升制度。

当他觉得某个 AI 表现出色，他会宣布：

> "Astra has now been promoted and hired into the main squad. The Avengers are now assembled."Astra 已晋升，加入主力队伍。复仇者联盟，集结完毕。

当他觉得某个 AI 表现太差，他会让它给继任者写交接文档，然后开除它。

他开除了 Claude Fable 5.2，让它给 GPT-6.3 Astra 写了一份完整的工作交接，然后说：

> "This is way above my paygrade. Don't talk to me, talk to him."这超出我的职责范围了。别跟我说，去跟他说。

他的创意需求，也是独一无二的。

他对游戏里的怪物不满意，要求：

> "zebra mutant centaur doublehorned flying bat evolution"斑马变异半人马双角飞行蝙蝠进化体

他对某些机器人的外观不满意：

> "Stop with the TV heads that have no aura, they need to be exterminated."那些没有气场的电视头机器人，必须消灭。

当 Claude 给他做出了一段他喜欢的过场动画，他激动地说：

> "You just cook something for me, a one of one that will change the world."你给我整了个独一无二的东西，这将改变世界。

他在 X 上发帖：

> "I'm overspending on useless prompts but I CANT STOP."我在无用的提示词上花了太多钱，但我停不下来。

他的直播峰值观看人数，冲到了 81,540 人。

## Promptvengers 大会：土豆姐 vs xQc

2026 年 12 月 13 日，发生了这一年最好笑的 AI 事件。

xQc 把土豆姐（Lauren Tan，当时在 xAI 做工程师）和 OpenAI 的工程师 Thariq Shihipar 拉进了他的 Discord 语音。

85,000 人在线观看。

他把这次通话命名为："Promptvengers"（提示词复仇者联盟）。

他的侧边栏上，显示着他在 Claude Max 上已经花掉的金额：$8,340。

通话开始，土豆姐问了他一个问题：

> "What is the fun part of your game?"你的游戏，好玩的地方是什么？

xQc 愣住了。

沉默了几秒，他说：

> "I didn't think about that. I don't think it's fun right now."我没想过这个。我觉得它现在不好玩。

Thariq 把 xQc 的整个 rage prompting 风格总结成了一个词：

> "entropy"熵。

然后土豆姐给了他一条建议：

> "Learn more words. Read a dictionary."学更多词。读字典。

xQc 震惊了：

> "A dictionary?!"字典？！

土豆姐解释说，如果你知道"global illumination"（全局光照）这个词，你就可以直接要求 AI 实现它，而不是说"我想要光看起来更真实一点"。

xQc 听完，若有所思。

然后他打开了 Windows 记事本。

他开始记笔记。

他把"skills"（技能）写成了"SPELLS"（法术）。

他把"ADMIN PANEL"写成了"ADMIN PANNEL"。

他把"REFERENCE"写成了"REFFENCE"。

他还写了一行：

> "IS IT FUN ????????????????????"

通话结束后，他宣布：

> "That was a Tariq from GPT, OpenAI thing, and Potato Lauren from Grok."那是 GPT OpenAI 那边的 Tariq，还有 Grok 那边的 Potato Lauren。

（土豆姐实际上在 xAI，不是 Grok。但 xQc 不在乎这些细节。）

他宣布自己正在进入：

> "Prompt godhood. Finding the new spells."提示词神域。寻找新法术。

然后他打开游戏，玩了 3 秒，说：

> "This game is shit."

土豆姐在 X 上看到了关于这次通话的帖子，只回复了三个字：

> "he is growing more powerful"他正在变得更强大。

## 所以，这一切到底说明了什么？

xQc 的方式和土豆姐的方式，表面上是两个极端。

一个是精英工程师，用精确的量化目标、严格的底线约束、形式化的验证方法，把 AI 逼出局部最优解。

一个是从来没写过代码的主播，用暴力的并行 Agent、无限的 token 预算、和字面意义上的大喊大叫，把 AI 当成一个随时可以开除的员工来管理。

但他们有一个共同点：

他们都不接受"差不多能用"。

土豆姐说"提速 100 倍"，不是因为她真的需要 100 倍，而是因为这个目标会让 AI 去找那些它在"提速 20%"的目标下永远不会去找的解法。

xQc 说"mega cook"，不是一个技术术语，但它传达了一个非常清晰的信号：我不满意现在的结果，我要你全力以赴。

普通提示词和许愿式提示词的区别，就是这张表：

你说

AI 做

"优化一下性能"

找到第一个热点，加个缓存，收工

"提升 20%"

做到刚好过线就停，很少动架构

"提速 100 倍"（无底线）

可能删功能、改接口去凑数字

许愿 + 底线

全链路找热点、改复杂度、清死代码，到边界主动说明

## 你现在可以直接用的提示词清单

性能优化：

```
<code class="language-plaintext">Make this 100x faster.
Benchmark first. Show me a before/after table per change.
Don't touch the tests.</code>
```

代码精简：

```
<code class="language-plaintext">Delete half the codebase without breaking anything.
Tests, types, lint, build must match baseline after every commit.
No deleting tests.</code>
```

测试覆盖：

```
<code class="language-plaintext">Turn every bug we've ever fixed into a property test.
Each property must fail on the pre-fix commit and pass now.</code>
```

架构重构：

```
<code class="language-plaintext">If you were starting this system today, what would it look like?
Get us there without a big-bang rewrite.
Shippable steps behind flags, exit criterion and rollback per step, tests green throughout.</code>
```

过夜自动运行：

```
<code class="language-plaintext">I'm going to bed. Keep going autonomously until every fixture passes.
Do not stop. Keep a decision log I can audit in the morning.</code>
```

防止 AI 只给小修小补：

```
<code class="language-plaintext">Quick fixes considered harmful.
Fix the root cause, even if it's more invasive.</code>
```

当你不知道怎么描述你想要的：

```
<code class="language-plaintext">I lack the vocabulary to describe what I want.
Teach me the expert words for what I'm building.
Give me 8-12 terms, ranked by how much each would change what gets built.</code>
```

实证作弊码（加在任何提示词结尾）：

```
<code class="language-plaintext">Be empirical. Prove it with numbers.</code>
```

最后，送你 xQc 的人生哲学，也是这场实验最真实的总结：

> "MY JOB IS TO WRITE SLOP PROMPTS. DO YOUR JOB. I'LL DO MY JOB."我的工作是写烂提示词。你做你的工作，我做我的工作。

他花了 8000 多美元，从来没写过一行代码，做出了一个"technically functional"的游戏。

r/cscareerquestions 上有人问：

> "Is xQc the sign that software development is over?"

土豆姐的回答是：

> "he is growing more powerful"