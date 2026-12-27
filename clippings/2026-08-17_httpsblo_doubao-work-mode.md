---
layout: post.njk
source: https://blog.qiaomu.ai/doubao-work-mode
speaker: 向阳乔木
title: 豆包更新了工作模式，正面硬刚 Workbuddy · 乔木博客
date: '2026-08-17'
summary: 文章介绍了豆包客户端更新后的工作模式，重点展示了其在AI办公场景中的强大能力，如集成Office和飞书套件、支持本地和云端电脑、以及通过Agent实现定时更新论文学习网、生成互动课件、制作PPT和Vlog等多种复杂任务。作者强调了豆包工作模式的实用性，并指出Agent是实现高效办公的关键，云电脑模式提供了7*24小时的无缝工作体验。
area: PAI
category: ai-workflow
tags:
  - ai-agent
  - ai-tooling
  - ai-workflow
  - ai-application
  - cloud-computing
people:
  - 向阳乔木
companies_orgs:
  - 字节
products_models:
  - 豆包
media_books: []
draft: true
status: evergreen
---

AI 办公场景现在成了兵家必争之地。

字节终于出手，豆包客户端最近更新，工作任务增强了操作电脑、技能、连接器、工作伙伴等一波功能，体验跟 Codex 非常接近。

能用浏览器、能调 Skill，内置 Office 和飞书办公套件，同时支持本地和云端电脑，合上笔记本也能继续工作。

测试了 7-8 个任务，竟然有点超预期，宇宙厂终于在办公 Agent 场景发力了。

![image.png](https://blog.qiaomu.ai/api/images/image/2026/08/3b63672c15d94174-image.webp)

下载安装地址：

> [https://www.doubao.com/download/desktop](https://www.doubao.com/download/desktop)

先展示几个生成内容，然后详细拆解如何实现，建议先收藏再读。

# Demo 演示

## 定时更新的论文学习网

![CleanShot 2026-08-18 at 00.14.01.gif](https://blog.qiaomu.ai/api/images/image/2026/08/19574cd333822c28-cleanshot-2026-08-18-at-00.14.01.gif)

> [https://4kv19qyt180wh.feishuapp.com/app/app_17c9bbgg9x1/](https://4kv19qyt180wh.feishuapp.com/app/app_17c9bbgg9x1/)

## 一张原图生成十种不同风格幻灯片展示

![拆分片段1（前4.3秒）.gif](https://blog.qiaomu.ai/api/images/image/2026/08/Z4oIkUqqwm--1-4.3-.gif)

> [https://4kv19qyt180wh.feishuapp.com/app/app_17caewtdxzb/](https://4kv19qyt180wh.feishuapp.com/app/app_17caewtdxzb/)

## 初一（上）数学教材 PDF 变互动课件

![CleanShot 2026-08-17 at 23.56.53.gif](https://blog.qiaomu.ai/api/images/image/2026/08/4bb5e6649b809a8e-cleanshot-2026-08-17-at-23.56.53.gif)

> [https://aka.doubaocdn.com/s/qT54h5VEYf](https://aka.doubaocdn.com/s/qT54h5VEYf)

## 在线“从夯到拉”排行榜画布

![CleanShot 2026-08-18 at 00.07.39.gif](https://blog.qiaomu.ai/api/images/image/2026/08/9fa3ff000f9cce62-cleanshot-2026-08-18-at-00.07.39.gif)

> [https://4kv19qyt180wh.feishuapp.com/app/app_17c9xhwbncm/](https://4kv19qyt180wh.feishuapp.com/app/app_17c9xhwbncm/)

## 生成在线编辑、演示的飞书 PPT

![CleanShot 2026-08-18 at 00.26.57@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/efc72ae15209d2f3-cleanshot-2026-08-18-at-00.26.57-2x.webp)

> [https://feishu.doubao.com/slides/CDm7sDvFhlUb2xdHg3jcS7zunld](https://feishu.doubao.com/slides/CDm7sDvFhlUb2xdHg3jcS7zunld)

## DeepSeek插件聚合站

![CleanShot 2026-08-18 at 00.43.15.gif](https://blog.qiaomu.ai/api/images/image/2026/08/ae27f7b00feddd29-cleanshot-2026-08-18-at-00.43.15.gif)

> [https://4kv19qyt180wh.feishuapp.com/app/app_17c97a9tbq6/](https://4kv19qyt180wh.feishuapp.com/app/app_17c97a9tbq6/)

## 生成AI自媒体个人工作台

![CleanShot 2026-08-18 at 00.37.51.gif](https://blog.qiaomu.ai/api/images/image/2026/08/f1ab3243e80c9275-cleanshot-2026-08-18-at-00.37.51.gif)

## 制作旅行 Vlog

<https://blog.qiaomu.ai/api/images/video/2026/08/d_u4oykV5l--vlog_60-_-1-.mp4>

# 教程开始

Demo 有点多，挑几个典型案例讲讲如何制作。

## 网站生成

最近 DeepSeek Harness 开源，火爆全网，短短几天诞生了数千个插件。

让豆包监控 Github 仓库，定时抓取新增插件，制作一个持续更新的网站，提示词如下：

> 持续整理监控这里的新增项目，制作成一个网站介绍这些插件：[https://github.com/topics/dsh-plugin](https://link.wtturl.cn/?target=https%3A%2F%2Fgithub.com%2Ftopics%2Fdsh-plugin&scene=im&aid=582478&lang=zh)

扫码发现 5000 多个插件，但第一版生成只列了100多个插件，我提出了质疑。

![CleanShot 2026-08-18 at 01.15.08@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/1c3db1a6a6ec6a5b-cleanshot-2026-08-18-at-01.15.08-2x.webp)

豆包给的第二版，增加到 1000 多个插件，开发用的云电脑，支持在线预览和分享。

有个功能容易被忽略，就是预览窗口右侧的“编辑”，点击会进入编辑模式，可以标记页面元素，调整页面设计。

另外，点击“刷子”图标会出现侧拉层，有大量网页设计风格可选，能有效降低网页 “AI味”。

![CleanShot 2026-08-18 at 01.22.03@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/205ce1d2f76b3448-cleanshot-2026-08-18-at-01.22.03-2x.webp)

其他网站生成方法同理，如论文学习网初始提示词：

> 监控这个网站，生成一个论文阅读站，名字叫乔木论文推荐读，同步日榜、周榜和月榜，但内容都要用中文，列出论文亮点，用 1-10 分打分是否值得阅读。 [https://huggingface.co/papers/](https://link.wtturl.cn/?target=https%3A%2F%2Fhuggingface.co%2Fpapers%2F&scene=im&aid=582478&lang=zh)

![CleanShot 2026-08-18 at 01.26.40@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/9560b3c04f84e24d-cleanshot-2026-08-18-at-01.26.40-2x.webp)

建议用豆包云电脑，好处是能一直运行，实现监控 Huggingface 论文更新同步。

![CleanShot 2026-08-18 at 01.30.01@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/a9d190a448baf5a2-cleanshot-2026-08-18-at-01.30.01-2x.webp)

## 交互课件生成

儿子9月开学就要上初中，找了一份人教版初一数学教材，整个 PDF 丢给豆包，输入提示词：

> “把 PDF 变成一个支持互动学习的 HTML 课件，方便学习初一数学上册。”

![CleanShot 2026-08-18 at 01.35.15@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/32adf6274822b739-cleanshot-2026-08-18-at-01.35.15-2x.webp)

用类似方法，能把任意 PDF 教材，变成方便学习的 HTML 课件、配套测试题和闪卡。

最棒的是，很多公式都能可视化，孩子学起来更直观。

## 飞书文档和 PPT 生成

豆包和飞书团队合并，打破部门墙后，功能整合果然大大加速。

比如你在豆包客户端中，可以把任意内容写入豆包文档（其实就是飞书文档），非常适合协作沟通。

下面是我让豆包生成的关于短视频如何吸引人注意力的调研报告。

> [https://feishu.doubao.com/docx/THFZdhBw9oUQi8xigaHcf4BfnCh](https://feishu.doubao.com/docx/THFZdhBw9oUQi8xigaHcf4BfnCh)

![CleanShot 2026-08-18 at 01.56.19@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/ac115808d6f9cce1-cleanshot-2026-08-18-at-01.56.19-2x.webp)

如果有了豆包文档（飞书文档），一句话就能转成PPT：“把这篇文章变成精美的PPT”。

![CleanShot 2026-08-18 at 01.57.57@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/880c5e078b2ec35f-cleanshot-2026-08-18-at-01.57.57-2x.webp)

第一版觉得封面不好看，继续提要求：

“首页生成的封面太丑了，还有其他页面如果可以生成好看的配图，也可以加入到 ppt 中”

这时，豆包客户端会调用 Seedream 生图能力，生成 PPT 背景。

最让人安心的地方，PPT 中的每个文字都能编辑修改，还能共享给别人一起完善。

做完 PPT，直接就能预览演示。手机端也能打开查看，很适合当提词器。

![CleanShot 2026-08-18 at 02.02.15@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/172691e6143b4797-cleanshot-2026-08-18-at-02.02.15-2x.webp)

## 多媒体生成

豆包电脑客户端之前就内置了 Seedream 和 Seedance，一个用来生图，一个用来生视频。

加上豆包 2.1 大模型支持的 Agent 后，可以组合出更多玩法。

最近“牛来”电影爆火，很多人做各种梗图、二创视频。

网上随便找张原图，输入提示词：

> 用 10 个不同设计师风格重绘我给你的图片，然后做成一个 HTML 幻灯片发给我

![CleanShot 2026-08-18 at 02.15.01@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/4d3846c5f1143f46-cleanshot-2026-08-18-at-02.15.01-2x.webp)

用这种方法，不仅能生成图片、生成视频，还能直接内嵌到网页中展示，非常适合交付作品。

## Vlog 视频制作

前几天去辽宁朝阳旅行，参观了古生物化石博物馆，拍了不少照片。

于是想能不能用豆包工作模式制作Vlog？

打开豆包手机端，点输入框上方的“快速”，弹出菜单中选“工作任务 Turbo”，这时会切到豆包工作模式。

![CleanShot 2026-08-18 at 00.55.24@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/2250c7c10156272c-cleanshot-2026-08-18-at-00.55.24-2x.webp)

最多支持选20张照片，输入提示词：“把选择的图片内容生成一个旅行vlog视频。”

![1b9ab91d76e10b174ebed201d69e053b.jpg](https://blog.qiaomu.ai/api/images/image/2026/08/7d45590baf7d8834-1b9ab91d76e10b174ebed201d69e053b.webp)

等了一会儿，一段类似苹果 iOS 回忆功能的 vlog 视频就做好了。

（注意：如果调用生图工具，可以打断，要求只用图片生成视频）

豆包手机端与电脑客户端完全打通，电脑端也能看到这个任务，是在用“云电脑”执行。

![CleanShot 2026-08-18 at 00.52.31@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/cdae3b5572caf2db-cleanshot-2026-08-18-at-00.52.31-2x.webp)

第一版视频没字幕介绍，想起豆包 2.1 模型支持多模态，要求识别图片内容，生成视频时给每张图来个标签。

做完比较满意，顺手让豆包做了一个 Skill。

![CleanShot 2026-08-18 at 01.08.24@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/70eea8f68f86afd9-cleanshot-2026-08-18-at-01.08.24-2x.webp)

除了图片生成视频，豆包客户端也支持调用 Seedance 2.5 直接生成视频，这里就不演示了，可以自己探索。

## 其他功能

还测了很多其他 Case，简单说几个，不详细展开。

豆包客户端调用 mole cli，清理释放 24g 磁盘空间；让豆包整理下载和文稿目录，瞬间井井有条。

![CleanShot 2026-08-18 at 02.22.47@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/6ee7fe26344569b3-cleanshot-2026-08-18-at-02.22.47-2x.webp)

豆包客户端 Agent 调用浏览器，搜索淘宝找商品。

![CleanShot 2026-08-18 at 02.25.51@2x.png](https://blog.qiaomu.ai/api/images/image/2026/08/6a95d780011561bc-cleanshot-2026-08-18-at-02.25.51-2x.webp)

## 写在后面

体验完新版豆包电脑客户端，说实话，比之前的对话版豆包强很多。

果然 Agent 才是王道！

豆包 + 飞书，对办公场景来说，实在是王炸组合。

另外，个人很喜欢云电脑模式，因为能一直在线，手机也能操控，很适合开发需要定时抓取更新的网站。

哪怕合上笔记本，任务仍在跑，手机上随时看进度，换一台电脑，也能无缝衔接继续干。

真正的 7*24 小时助理，还得靠云端。

不过本地电脑也有特定优势，数据不出本机，上下文更丰富，私有 Skill 更多、更全。

需要哪种，取决于你手头的任务，不存在哪个更好。

但有一点很确定，豆包工作模式很赞，值得抓紧用起来。

省下来的时间，才是真正属于自己的时间。

豆包新版客户端下载地址（同时支持Windows和Mac）

> [https://www.doubao.com/download/desktop](https://www.doubao.com/download/desktop)