---
layout: post.njk
source: https://blog.qiaomu.ai/alibaba-qoder-qbot-review
web_feed:
  articleId: cmx70q49f00019pyeks3ndp7n
  feedSourceId: cmoynk2ty0000yeud307bv9ji
  guid: https://blog.qiaomu.ai/alibaba-qoder-qbot-review
  sourceUrl: https://blog.qiaomu.ai/alibaba-qoder-qbot-review
speaker: 向阳乔木
title: 合上笔记本，AI 还在帮我修 Bug：阿里云 QBot 上手实测（附 1000 积分领取） · 乔木博客
date: '2026-12-01'
summary: 文章实测了阿里云推出的自主工作AI团队QBot，展示了其在开源项目维护（自动处理Issue和PR）、云电脑定时任务（流量报告生成）及专业Bot搭建等场景的应用。作者认为QBot代表了AI从被动问答向主动式智能体协作范式的转变，能显著提升个人工作效率。
area: tech-engineering
category: ai-application
tags:
  - qbot
  - ai-agent
  - coding-assistant
  - automation
  - alibaba-cloud
people:
  - 乔木
companies_orgs:
  - 阿里云
  - Qoder
products_models:
  - QBot
  - Qoder
  - Umami
  - Capwise
  - Subcast
media_books: []
draft: true
status: evergreen
---

不出所料，阿里也出类似 Grok Bot 的产品了。

今天，阿里云“码上2027”大会，推出了 QBot。

> QBot 是一个7x24小时在线、自主工作的AI团队，用户交代目标后，AI 即可自主调动多个Bot协作，并根据目标和进展自动完成任务，无需持续打扰用户。

分享几个实测案例，从开源项目维护、定时任务到日常使用，效果都还可以。

## 下载安装

官网下载最新版 Qoder

> [https://qoder.cn/](https://qoder.cn/)

![这是Mac系统下的Qoder软件界面截图，界面整体布局分为左右两部分。左侧边栏罗列着各类任务与功能选项，其中名为“Qbot - 在命令流里掌控”的选项被红色方框高亮标注，是引导用户找到对应功能入口的核心提示区域。界面右侧展示产品宣传内容，配有“不止于编程，在anker-record·用Qoder·创造了不起的事物”的文案，下方陈列类似贡献热力图的点阵图示，底部还设置了用于输入指令的对话框区域，直观呈现出这款工具的核心使用场景与产品定位。](https://blog.qiaomu.ai/api/images/image/2026/12/2d804d7fd88d06ca-asset-001.png)

安装Qoder后，点首页icon下面的第二个图标，就能进入，界面如下。

![](https://blog.qiaomu.ai/api/images/image/2026/12/920f862f3f989758-asset-002.png)

界面简洁，QBot 可改名换头像，形象是各种水果和小黄鸭的合体？

![](https://blog.qiaomu.ai/api/images/image/2026/12/ccdb5f3a99ee8c43-asset-003.png)

不多说，直接进入正题。

## 开源项目维护

我是产品经理，懂一点前端，最近在 AI 帮助下，做了不少开源项目。

有几个口碑还不错，如灵录 Capwise、播客工具 Subcast 等。

最近收到不少朋友们的谬赞，开心之余也到感到压力。

![](https://blog.qiaomu.ai/api/images/image/2026/12/596c95f0d1b8b241-asset-004.png)

每天都能收到用户反馈，另外不少网友贡献的代码，也需审核合并。

> PR = Pull Request，Git 协作开发中的一种机制，用来把你在某个分支上的代码修改，请求项目维护者审核并合并到目标分支

短短两周，收到了 19 个 Bug 和功能建议反馈。

![](https://blog.qiaomu.ai/api/images/image/2026/12/09777cee4c7b43d4-asset-005.png)

如果一个个翻看评估，效率低，且我也看不懂代码好坏。

能不能交给 QBot 全搞定呢？

我先告诉 QBot 我的 Github仓库，问它如何连接 Github，按引导步骤搞定。

![这张图展示了用户与Qbot的对话界面，完整还原了用户向Qbot咨询关联GitHub后查询指定仓库最近PR的交互流程。对话中用户先后发送了“最近的pr”“仓库joeseesun”的消息，Qbot则逐步给出对应回复，说明检索到joeseesun名下最近的10条PR已全部合并，相关活动集中在指定子仓库，不存在处于开放状态的PR，这段交互是后续分三个Bot协作处理开源项目Issue的前置操作环节。](https://blog.qiaomu.ai/api/images/image/2026/12/cadda3f96734f91e-asset-006.gif)

然后，我让查询 Subcast 最近PR，直接跟 QBot 说：

帮我处理 github.com/joeseesun/subcast 最近的 Open Issue，分三个 Bot 协作：

分诊 Bot：读最近 10 条 Open Issue，按「Bug / 性能 / 功能建议」归类，排出 Top 3 优先处理项发我确认。

研发 Bot：等我选定 1 条后，开新分支修复并补测试（不推 main，不自动回复 Issue）。

验收 Bot：核对 diff 和测试结果，输出修改说明和一份 Issue 中文回复草稿。
先让分诊 Bot 出清单，停下来等我拍板。

说完，自动帮我创建了三个 Bot，分诊 Bot 先执行，发现几个需要高优处理的 Bug，发给了乔木 Bot（主 Bot）

![](https://blog.qiaomu.ai/api/images/image/2026/12/fee2c4dffb2bd326-asset-007.png)

因为我要求必须先出清单，拍板后才能执行，遵循的很好。

我感觉 112 和 84 两个问题值得修复，一个是证书问题，一个是翻译提速。

直接回复了这两个数字，任务就转交给了研发 Bot。

![](https://blog.qiaomu.ai/api/images/image/2026/12/bffa51b04aaec959-asset-008.gif)

开发完交给验收 Bot 核验，产出报告给主 Bot，至此整个 PR 维护工作就完成了。

另外，QBot 也有手机端，背后连着一台云电脑，数据完全同步。

这样手机上也能查 PR，修复Bug 了。

![](https://blog.qiaomu.ai/api/images/image/2026/12/2b98b37a846c5da9-asset-009.png)

合并 PR 后，Subcast 的证书报错和翻译问题都解决了，很棒。

![](https://blog.qiaomu.ai/api/images/image/2026/12/88f99f3ad5c09e64-asset-010.png)

## 云电脑与定时任务

开发了很多网站，每天要登流量统计网站查看数据。

用的自部署的开源流量统计系统 Umami。

试着让 QBot 登录流量统计后台，每天给我发一个流量报告。

![](https://blog.qiaomu.ai/api/images/image/2026/12/9f5209fe06f3d6fa-asset-011.png)

告诉我要打开云电脑，用内置 Chrome 浏览器登录网站后台。

点击接管，输入账号密码登录。为确保不出错，让它先给个报告预览。

![](https://blog.qiaomu.ai/api/images/image/2026/12/779de054c7e4fe61-asset-012.png)

云电脑能方便的调用浏览器和电脑操作，没有 API 的网站也能操作完成工作。

一个小插曲，看报告后，发现排名第一网站流量异常，跳出率99%，顺手让 QBot 排查原因并修复。

![](https://blog.qiaomu.ai/api/images/image/2026/12/1c8d92b02505d17a-asset-013.gif)

弄完这些，让 QBot 每天早上 8 点生成一个流量统计报告，手机上也能随时查看，方便很多。

很多朋友对 AI 资讯很关注，可以直接跟它说：

“每天读取 [https://rss.qiaomu.ai/](https://rss.qiaomu.ai/) 内容更新，总结今天最值得看的 AI 资讯”。

这样，每日 AI 资讯日报就做好了。

![](https://blog.qiaomu.ai/api/images/image/2026/12/8b9bcaba5ba5e001-asset-014.gif)

云端工作空间会保留文件、浏览器与登录状态，很适合跑长程任务或定时任务。

如涉及本机环境，QBot 授权委派给本地 Qoder 执行，方便读取本机文件和资料，保护隐私。

## 打造专业 Bot

建议给每个 QBot 安装不同的 Skill，满足不同场景的专业需求。

比如我创建了一个写作 Bot，给它 Github 仓库地址，用自己的写作风格来创作。

另外，要强调装在云端电脑，这样手机也能用一样的 Skill。

![](https://blog.qiaomu.ai/api/images/image/2026/12/308a7d5a79a2eb61-asset-015.png)

再比如创建一个设计 Bot，安装一些设计专业用的 Skill，做 PPT 、写前端网页都能用得上。

![](https://blog.qiaomu.ai/api/images/image/2026/12/9f3323e71239b754-asset-016.png)

当创建了多个分角色的专业Bot，就能在任意Bot 中对话委派任务或交接配合。

![](https://blog.qiaomu.ai/api/images/image/2026/12/252914e63fe65552-asset-017.png)

QBot 支持跨会话记忆，工作习惯、偏好、项目背景等，不用反复解释，也能通过反馈调整工作方式。

其他不说多，查资料、写文章、处理文件、跑脚本，ChatBot 能干的活儿，必须都能干。

## 写在后面

体验完这几个场景，能明显感觉到 AI Coding 和日常效率工具正在进入“主动式智能体时代”。

现在，一个人，搭建一支 Bot 团队，通过对话，就能完成以往很多角色协作才能搞定的复杂工作，战斗力爆棚！

和过去「问一句答一句」的聊天助手不同，QBot 更像一套新的协作范式：人定目标和规则、拍板关键审批，AI 团队在云端动态分工、自主工作、持续交付。

你不用一直守在对话框前，只需把精力留给真正需要判断和决策的事就行。

BTW：从 12 月 2 日至 12 月 17 日 23:59，Qoder 国际版和中国版的订阅个人和企业用户，都能免费领取 1000 QBot 专用积分。

感兴趣的朋友可以直接上手试试。