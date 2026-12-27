---
layout: post.njk
source: https://blog.qiaomu.ai/qiaomu-blog-opensource
speaker: 向阳乔木
title: 乔木博客免费开源，打造你的学习、分享阵地！ · 乔木博客
date: '2026-04-22'
summary: 文章介绍了一款名为“乔木博客”的免费开源博客系统，旨在为用户打造专属的学习和分享阵地。该系统集成了Markdown写作、AI辅助创作（如内容改写、摘要生成、AI生图）、多媒体支持及多种发布状态，并借助Cloudflare部署，极大降低了内容创作和知识沉淀的门槛。
area: tech-engineering
category: software-development
tags:
  - blog-system
  - ai-writing
  - open-source
  - knowledge-asset
  - markdown
people: []
companies_orgs:
  - Cloudflare
  - OpenRouter
products_models:
  - GPT-Image-2
  - Nanobana
media_books: []
draft: true
status: evergreen
---

![乔木博客开源](https://blog.qiaomu.ai/api/images/image/2026/04/ai-Bcte6F_ALm-image.jpg)

前段时间生病做手术，休息了一个月，现在终于快恢复了。

住院期间躺着想了个问题，自媒体账号要是不小心被封，该怎么办？

想来想去，觉得还是得有个自己的网站或博客，作为学习和分享的主阵地。

## 为什么要有自己的博客或网站？

① 自媒体账号可能被封，平台流量也可能波动，但自己的站点不会

② 写作系统应该足够轻，打开就能写，而不是被后台流程打断

③ AI 最该服务的是摘要、标签、封面、SEO等重复工作

④ 博客不该只是展示页，还应该是我们的长期知识资产

## 乔木博客系统的特点？

### 轻松写作

① Markdown支持：前台、后台都能编辑，所见即所得，接近飞书 / Notion 的写作体验

② AI辅助创作：选中文本就能用AI改写、润色、扩写、翻译，AI 生成摘要、标签、SEO友好的网址

③ 轻松文章配图：支持 GPT-Image-2和 Nanobana 生图、下载、设封面、对齐、裁剪

④ 多媒体支持：支持粘贴上传图片、音频、视频、电子书，插入Youtube视频和 X 帖子

### 发布简单

① 多种发布状态，满足多种场景，如公开、草稿、密码访问、链接访问

② 配套Chrome插件、Obsidian插件和Skill技能，随时写作发布

### 省心省事

① 四套首页主题，移动端友好，开箱即用

② 用赛博菩萨Cloudflare部署，不需要自己维护服务器和 CDN

花了两周时间，消耗大量Codex和Claude Code额度，终于搞定：

> [https://blog.qiaomu.ai/](https://blog.qiaomu.ai/)

![303a74385aea2896ee4c11a94b26e88d.jpg](https://blog.qiaomu.ai/api/images/image/2026/04/dcc769e1274e589c-303a74385aea2896ee4c11a94b26e88d.webp)

项目已开源（持续迭代，不免有些小Bug）：

> [https://github.com/joeseesun/qiaomu-blog-opensource](https://github.com/joeseesun/qiaomu-blog-opensource)

## 讲讲开发过程和思考

以前试过很多博客系统，Wordpress、Ghost、Hexo、Hugo都用过。

但现在AI Coding工具越来越强，干脆自己开发。

## 编辑器选择

跟AI反复沟通讨论，推荐用Novel作为编辑器，基于Tiptap封装，据说跟飞书底层技术一样。

> [https://novel.sh/](https://novel.sh/)

![CleanShot 2026-04-22 at 13.11.23@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/1ec739e396d217d1-cleanshot-2026-04-22-at-13.11.23-2x.webp)

后来宝玉推荐了另一个Tiptap封装的BlockNote，比Novel用起来还简单，但那时候已经用Novel开发了一半，就没换。

![CleanShot 2026-04-22 at 13.13.13@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/59950a7e4770bfb2-cleanshot-2026-04-22-at-13.13.13-2x.webp)

> [https://www.blocknotejs.org/](https://www.blocknotejs.org/)

最终实现了跟飞书很接近的编辑体验。

支持粘贴上传任意常见格式文件并显示。

![CleanShot 2026-04-22 at 17.11.58@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/8b9daa2cde83912b-cleanshot-2026-04-22-at-17.11.58-2x.png)

### 气泡菜单

开发时才知道，选中文本弹出的菜单，有个专有名词叫Bubble Menu。

常用工具都列出来，加粗、加链接、对齐、高亮，不常用的放到更多里面，

![CleanShot 2026-04-22 at 13.21.28@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/028661e19957cb19-cleanshot-2026-04-22-at-13.21.28-2x.png) ![CleanShot 2026-04-22 at 13.23.46@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/9327ca8a7444d8b1-cleanshot-2026-04-22-at-13.23.46-2x.png)

另外，还实现了类似Notion的Ask AI功能，选中文本随时跟AI对话。

![CleanShot 2026-04-22 at 13.27.46@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/a18dd254c6625960-cleanshot-2026-04-22-at-13.27.46-2x.png)

后台能添加常用的Prompt，绑定不同模型。简单任务用OpenRouter免费模型就够，生成标题这种重要任务，直接上好模型。

![CleanShot 2026-04-22 at 13.20.51@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/f9ccc17870db1662-cleanshot-2026-04-22-at-13.20.51-2x.webp)

## 后台设置

除了基础的分类设置、菜单设置，还加了不少AI相关功能。

![CleanShot 2026-04-22 at 13.43.26@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/b36b27cc39a0b633-cleanshot-2026-04-22-at-13.43.26-2x.webp)

### 自定义代码

方便添加流量统计和未来可能用到的Adsense广告。

![CleanShot 2026-04-22 at 17.14.48@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/62faeaf0a3bf09a1-cleanshot-2026-04-22-at-17.14.48-2x.png)

### API Token

用于Obsidian、Skill等外部工具发布文章到博客，毕竟需要Token保证基本的安全性。

![CleanShot 2026-04-22 at 13.51.40@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/d9976e83a8bb5b9b-cleanshot-2026-04-22-at-13.51.40-2x.png)

### 主题管理

可以选择喜欢的颜色组合和字体搭配。

![CleanShot 2026-04-22 at 13.44.29@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/982d1b5c1025dbeb-cleanshot-2026-04-22-at-13.44.29-2x.webp)

## 文章发布状态

文章支持四种发布状态，公开访问、草稿自见、加密访问和链接访问。

![CleanShot 2026-04-22 at 13.35.48@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/cd908a0c848a04cc-cleanshot-2026-04-22-at-13.35.48-2x.png)

公开和草稿状态好理解。

加密和链接访问的场景是这样，一些商业方案和文章，需要密码或者获取URL后才能访问，博客索引和RSS也不会出现。

![CleanShot 2026-04-22 at 13.32.28@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/3a84e6c30a5b444d-cleanshot-2026-04-22-at-13.32.28-2x.png)

## 模型配置

可以通过手动或快捷模版创建不同的模型配置，设定温度和Max Token等细节参数。

比如配置OpenRouter、硅基流动这些第三方模型平台，拉取模型列表，不同配置用于不同场景。

![CleanShot 2026-04-22 at 13.53.52@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/561206fd2cc913ad-cleanshot-2026-04-22-at-13.53.52-2x.webp)

也支持Cloudflare刚上的Worker AI，免费用户也能用，每天1万神经元（这是他们的计量单位），调用50多个开源模型。

![image.png](https://blog.qiaomu.ai/api/images/image/2026/04/de5fa6ea654cc1da-image.webp)

## AI生图

写文章经常需要配图，AI生图必不可少。

生成封面也好，生成段落配图也好，都用得上。

后台可以配置不同的生图模型提供商，预设生图提示词模版。

![CleanShot 2026-04-22 at 14.12.16@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/9653d2a7e1a5abb0-cleanshot-2026-04-22-at-14.12.16-2x.png) ![CleanShot 2026-04-22 at 14.12.35@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/1e4a4f0b64583b26-cleanshot-2026-04-22-at-14.12.35-2x.webp)

可以从头生成，或者选中文本生图。

![image.png](https://blog.qiaomu.ai/api/images/image/2026/04/2130a7e8c74ad954-image.webp)

还会记录100条历史记录，随时搜索查找插入。

另外，文章中的图片都可以随时右键处理，下载、设为封面、对齐、裁剪都可以。

![image.png](https://blog.qiaomu.ai/api/images/image/2026/04/ad31c34f59d3fba5-image.webp)

自由裁剪图片，改变大小或缩放。

![image.png](https://blog.qiaomu.ai/api/images/image/2026/04/f4844c4a7909a2af-image.webp)

## 文章管理

支持全文检索、置顶、设置分类、状态管理，删除用的是软删除，还有恢复的机会。

![CleanShot 2026-04-22 at 14.19.05@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/0fee8a87705bdb1b-cleanshot-2026-04-22-at-14.19.05-2x.webp)

## 一些不错的体验

### 段落配图

选中一句话，选中写好的生图Prompt，直出配图。

![image.png](https://blog.qiaomu.ai/api/images/image/2026/04/11a2e0128454af28-image.webp) ![image.png](https://blog.qiaomu.ai/api/images/image/2026/04/3a206dbc422bc5c4-image.webp)

### 多媒体上传或嵌入

嵌入 X（原Twitter）帖子

![CleanShot 2026-04-22 at 17.06.27@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/57aea1b56c73fe1f-cleanshot-2026-04-22-at-17.06.27-2x.webp)

嵌入Youtube视频

![CleanShot 2026-04-22 at 17.07.24@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/7af80f3fc6c2b1de-cleanshot-2026-04-22-at-17.07.24-2x.webp)

上传常见文件格式并显示

![CleanShot 2026-04-22 at 17.11.58@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/8b9daa2cde83912b-cleanshot-2026-04-22-at-17.11.58-2x.png)

斜杠指令

可以让AI帮你拓展更多斜杠指令

![CleanShot 2026-04-22 at 17.16.32@2x.png](https://blog.qiaomu.ai/api/images/image/2026/04/f1ff59d01421d480-cleanshot-2026-04-22-at-17.16.32-2x.png)

## 使用体验视频

上周录的使用体验展示，现在的版本会更强大。

[https://x.com/vista8/status/2045034533700178156](https://x.com/vista8/status/2045034533700178156)

## 写在后面

用了这个博客以后，觉得最爽的事情是，再也没有理由不更新内容了。

写作成本急剧下降。

像飞书一样，打开就能随时编辑修改，随意粘贴各种类型的图片、音视频。

点击发布，别人就能看到你的文章。

这种感觉，真的很好。