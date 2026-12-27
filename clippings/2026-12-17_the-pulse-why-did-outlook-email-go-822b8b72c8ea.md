---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/the-pulse-why-did-outlook-email-go
web_feed:
  articleId: cmxsz5x2s0000s2ye4f6zmoyp
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/the-pulse-why-did-outlook-email-go
  sourceUrl: https://newsletter.pragmaticengineer.com/p/the-pulse-why-did-outlook-email-go
speaker: The Pragmatic Engineer
title: The Pulse：为什么 Outlook Email 宕机了 24 小时？
original_title: 'The Pulse: Why did Outlook Email go down for 24 hours?'
date: '2026-12-17'
summary: 本文介绍了 Microsoft Outlook 邮箱发生的长达 24 小时的大规模宕机事件，并提及了 IBM HashiCorp 遭遇的最大规模宕机及安全事件，以及针对开源模型的游说斗争。
area: tech-engineering
category: debugging
tags:
  - outlook
  - microsoft
  - outage
  - hashicorp
  - ibm
people:
  - Gergely Orosz
  - Tibo Sottiaux
  - Lauren Tan
  - Nicole Forsgren
  - Dex Horthy
  - Hamel Husein
  - Charlie Cheever
companies_orgs:
  - Microsoft
  - IBM
  - HashiCorp
  - The Pragmatic Engineer
  - Substack
products_models:
  - Outlook Email
  - Codex
  - Grok Bot
  - Pragmatic Summit
  - ORION
  - AAS
  - Power BI
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

深入剖析微软史上最大规模的宕机事件、由游说驱动的针对开源模型的战争、IBM HashiCorp 史上最严重的宕机与安全事件，以及更多内容

<details><summary>Original English</summary>

Inside Microsoft’s largest-ever outage, the lobbying-fueled war against open models, IBM HashiCorp’s biggest-ever outage & security incident, and more

</details>

在开始之前，同步一下 2 月 10 日在旧金山举办的 [The Pragmatic Summit](https://www.pragmaticsummit.com/) 的最新消息：[Tibo Sottiaux](https://x.com/thsottiaux)（Codex）、Lauren Tan（又名“[poteto](https://x.com/poteto)”，Grok Bot）、[Nicole Forsgren](https://newsletter.pragmaticengineer.com/p/developer-productivity-with-dr-nicole)、[Dex Horthy](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy)、[Hamel Husein](https://newsletter.pragmaticengineer.com/p/evals) 和 [Charlie Cheever](https://newsletter.pragmaticengineer.com/p/exact-deepdive) 都将在活动中发表演讲：

<details><summary>Original English</summary>

Before we start, an update on [The Pragmatic Summit](https://www.pragmaticsummit.com/) on 10 February, in San Francisco: [Tibo Sottiaux](https://x.com/thsottiaux) (Codex), Lauren Tan (aka ‘[poteto](https://x.com/poteto)’, Grok Bot), [Nicole Forsgren](https://newsletter.pragmaticengineer.com/p/developer-productivity-with-dr-nicole), [Dex Horthy](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy), [Hamel Husein](https://newsletter.pragmaticengineer.com/p/evals) and [Charlie Cheever](https://newsletter.pragmaticengineer.com/p/exact-deepdive) will all speak at the event:

</details>

[![](https://substackcdn.com/image/fetch/$s_!n9io!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8788a8b9-761e-417b-bfd7-da0a19367a21_1410x1812.png)](https://substackcdn.com/image/fetch/$s_!n9io!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8788a8b9-761e-417b-bfd7-da0a19367a21_1410x1812.png)

这第二届 Pragmatic Summit 正变得比第一届更加特别。除了演讲之外，还将有圆……

<details><summary>Original English</summary>

This second Pragmatic Summit is shaping up to be even more special than the first. As well as talks, there will be round…

</details>

本文仅限付费订阅者阅读

<details><summary>Original English</summary>

This post is for paid subscribers

</details>