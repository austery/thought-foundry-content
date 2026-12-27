---
layout: post.njk
source: https://newsletter.pragmaticengineer.com/p/inference-engineering-for-software-engineers
web_feed:
  articleId: cmxn991zo000axvye04fxeu3s
  feedSourceId: cmxn95yrk0001mnyeemugk4vy
  guid: https://newsletter.pragmaticengineer.com/p/inference-engineering-for-software-engineers
  sourceUrl: https://newsletter.pragmaticengineer.com/p/inference-engineering-for-software-engineers
speaker: The Pragmatic Engineer
title: 面向软件工程师的推理工程
original_title: Inference engineering for software engineers
date: '2026-11-17'
summary: 本文深入探讨了软件工程师如何从前沿AI实验室的API转向使用开源模型以降低推理成本并提升控制力。文章介绍了推理提供商（如Modal、Fireworks AI、Baseten）与AI实验室的区别，分析了切换时机（成本、延迟控制、微调需求），并提供了选择模型、提供商及部署策略（多租户API到专用GPU）的实用指南，重点讨论了多租户环境下的延迟、缓存问题及向专用GPU迁移的路径。
area: tech-engineering
category: ai-application
tags:
  - inference-engineering
  - llm-cost-optimization
  - open-source-llms
  - gpu-infrastructure
  - model-deployment
people:
  - Gergely Orosz
  - Ivan Klaric
  - Richard Gong
  - Dmytro Dzhulgakov
  - Philip Kiely
  - Satya Nadella
companies_orgs:
  - The Pragmatic Engineer
  - Uber
  - Pinterest
  - AT&T
  - Revolut
  - Modal
  - Fireworks AI
  - Baseten
  - OpenAI
  - Anthropic
  - AWS
  - Ramp
  - Microsoft
  - Artificial Analysis
  - OpenRouter
products_models:
  - Kimi K3
  - Ember-1
  - Sonnet 5.5
  - DeepSeek 4.1 Flash
  - GLM 5.3
  - Kimi K3.1 Pro
  - NVIDIA B200
media_books: []
draft: true
status: evergreen
prompt_versions:
  translation: d7291b321bae
---

什么时候该放弃前沿 AI 实验室提供的 API？模型与供应商选择、缓存、专用 GPU、KV cache 考量等内容又该如何处理？一篇实用深度解析

<details><summary>Original English</summary>

When is the right time to drop APIs provided by the frontier AI labs, and what about choosing models & providers, caching, dedicated GPUs, KV cache concerns, and more? A practical deepdive

</details>

我们最近报道的一个趋势是[科技公司转向开源模型](https://newsletter.pragmaticengineer.com/p/the-pulse-tech-companies-move-to)以控制 AI 开支：Uber 将每 token 成本降低了 50%，Pinterest 降低了 90%，甚至 AT&T 也实现了 56% 的降幅。但如何从前沿实验室的 API 迁移到开源模型呢？有两种选择：

<details><summary>Original English</summary>

A recent trend we’ve covered is of [tech companies moving to open models](https://newsletter.pragmaticengineer.com/p/the-pulse-tech-companies-move-to) to rein in AI spend: Uber cut its per-token costs by 50%, Pinterest by 90%, and even AT&T has achieved a 56% decrease. But how do you move from a frontier lab’s APIs to using open models? There are two options:

</details>

“裸金属”：如果有充足的时间和资金，你可以选择“裸金属”，采购几十块 NVIDIA GPU 并使用这些 AI 超级计算机，就像 Revolut [所做的那样](https://ai.engineer/nyc/2026/talks/revolut)：自行运行 56 台独立的 B200 来满足其推理需求。前期搭建工作量很大，但之后运维成本可以降到最低。

<details><summary>Original English</summary>

“Bare metal:” With plenty of time and money, you can go “bare metal” and purchase a few dozen NVIDIA GPUs and use those AI supercomputers, like Revolut [has done](https://ai.engineer/nyc/2026/talks/revolut): running 56 separate B200 units itself to serve its inference needs. This is a lot of work to set it up, but after that, operational costs are as cheap as it gets.

</details>

推理供应商：大多数公司会与运营大规模 GPU 集群的推理供应商签约，让客户能够快速接入并开始使用开源模型。

<details><summary>Original English</summary>

Inference provider: most companies contract with an inference provider that operates large fleets of GPUs, and makes it easy for customers to onboard and start using open models fast.

</details>

接入推理供应商来运行 LLM 工作负载会面临一些挑战，比如处理尾延迟、担心缓存命中率、速率限制等。我们认为，推理工程是一套越来越值得软件工程师熟悉的工程实践。为了深入了解这一领域，我们与三家领先的推理供应商进行了交流：[Modal](https://modal.com/)、[Fireworks AI](https://fireworks.ai/) 和 [Baseten](https://www.baseten.co/)。今天，我们将涵盖以下内容：

<details><summary>Original English</summary>

Onboarding to an inference provider to run LLM workloads comes with challenges, such as dealing with tail latencies, worrying about cache hit rates, rate limits, and more. Inference engineering is a set of engineering practices that we believe is increasingly beneficial for software engineers to familiarize themselves with. To go deeper into this area, we’ve talked with three leading inference providers to learn more: [Modal](https://modal.com/), [Fireworks AI](https://fireworks.ai/), and [Baseten](https://www.baseten.co/). Today, we cover:

</details>

什么是推理供应商？它们与 AI 实验室有何不同？它们拥有与前沿实验室类似的 GPU 基础设施，不训练自己的前沿模型，专精于托管开源模型。

<details><summary>Original English</summary>

What are inference providers & how do they differ from AI labs? They have GPU infrastructure similar to frontier labs, don’t train their own frontier models and are experts at hosting open models.

</details>

何时从前沿实验室切换出来？最常见的原因是降低成本、更好地控制延迟，以及对 AI 模型进行微调。

<details><summary>Original English</summary>

When to switch from frontier labs? The most common reasons are to reduce costs, have more control over latency, and to fine-tune AI models.

</details>

选择模型、供应商和部署策略。使用评估集为你的用例找到合适的开源模型，评估供应商，并在多租户 API 和专用 GPU 之间做出选择。

<details><summary>Original English</summary>

Choosing a model, provider, and deployment strategy. Use evals to find the right open model for your use case, evaluate vendors, and decide between multi-tenant API usage and dedicated GPUs.

</details>

阶段 #1：使用多租户推理架构进行 API 替换。接入推理供应商最简单的方法是将前沿实验室的 API “替换”为推理供应商的 API。但在高负载下可能会出现延迟问题和缓存问题。

<details><summary>Original English</summary>

Stage #1: API replacement using a multi-tenant inference setup. The easiest way to onboard to an inference provider is to “swap” the API of a frontier lab to an API of an inference provider. But there may be latency problems and caching issues at high loads.

</details>

表明你已超出多租户推理 API 承载能力的迹象。触及速率限制、性能一致性问题以及为用量多付费用，都表明可能是时候采用专用 GPU 了。

<details><summary>Original English</summary>

Signs you’ve outgrown multi-tenant inference APIs. Hitting rate limits, performance consistency problems, and overpaying for usage are signs that it might be time to adopt dedicated GPUs.

</details>

阶段 #2：配置专用 GPU 节点。使用专用 GPU 时，你需要深入处理各种细节：模型大小、交互性与吞吐量的权衡、KV cache 大小设定、故障转移选项等。

<details><summary>Original English</summary>

Stage #2: Configuring dedicated GPU nodes. With dedicated GPUs, you’ll need to get into the details: size of the model, interactivity versus throughput, KV cache sizing, failover options, and more.

</details>

投机解码。如果在解码阶段还有未使用的算力，你可以考虑使用 Speculator 来进一步提升推理性能。

<details><summary>Original English</summary>

Speculative decoding. If there’s unused compute during the decode phase, you might consider a Speculator to further boost inference performance.

</details>

一如既往，我们与本文提到的供应商没有任何关联，也未因提及任何公司而收取费用。特别感谢 Richard Gong（Modal 推理负责人）、Dmytro Dzhulgakov（Fireworks 联合创始人兼 CTO）和 Philip Kiely（Baseten 特别项目）分享关于推理工程挑战的细节。

<details><summary>Original English</summary>

As usual, we have no affiliation with vendors mentioned in this article, and have not been paid to mention any company. Special thanks to Richard Gong (Inference lead, Modal), Dmytro Dzhulgakov (cofounder and CTO, Fireworks), and Philip Kiely (Special Projects at Baseten) for sharing details about inference engineering challenges.

</details>

## 1. 什么是推理供应商？它们与 AI 实验室有何不同？（1. What are inference providers & how do they differ from AI labs?）

推理供应商是出售 LLM 访问权限并代用户运行这些模型的公司。从外部看，这与 OpenAI 和 Anthropic 提供的服务没有太大区别：一个 API 端点、流式输出 token 的能力，以及按 token 用量付费。

<details><summary>Original English</summary>

Inference providers are companies that sell access to LLMs which they run on users’ behalf. From the outside, this isn’t so different to what OpenAI and Anthropic offer: an API endpoint, ability to stream tokens, and pay based on token usage.

</details>

但让推理供应商与前沿实验室不同的，是端点背后运行的模型：推理供应商运行开源权重模型，而前沿实验室训练自己的模型。在这个领域，Modal、Fireworks 和 Baseten 各自采取了略有不同的策略：

<details><summary>Original English</summary>

But what makes inference providers different from frontier labs is the models running behind the endpoint: inference providers run open-weight models, whereas frontier labs train their own models. In this field, Modal, Fireworks, and Baseten each operate slightly different strategies:

</details>

[Modal](https://modal.com/) 将自己定位为云基础设施供应商，专注于通过其 SDK 让产品具备可编程性。它通过 SDK 原生支持推理服务，但在高效运行推理工作负载方面高度依赖开源生态。对其技术栈的性能调优会合并回上游。用 Modal 推理负责人 Richard Gong 的话说：“当你在 Modal 上运行代码时，你应该能看到所有正在运行的代码。”

<details><summary>Original English</summary>

[Modal](https://modal.com/) sees itself as a cloud infrastructure provider that focuses on making its offering programmable via its SDKs. It natively supports inference services through its SDKs, but leans heavily on the open source ecosystem for running its inference workloads efficiently. Performance tweaks to its stack are merged upstream. In the words of Richard Gong, Inference Lead at Modal: “when you run code on Modal, you should be able to see all the code that’s running.”

</details>

[Fireworks](https://fireworks.ai/) 将自己定位为专用 AI 工作负载的供应商。其大部分业务是专用部署，通常包括微调和提供延迟保证。许多微调和后训练功能都支持自助服务。Fireworks 还提供前线部署研究员，帮助对自定义模型或组件进行后训练。Fireworks 的 CTO Dmytro Dzhulgakov 表示：“我们的口号是专用智能，这意味着我们会针对你的特定用例，从模型到基础设施进行全面调优。”

<details><summary>Original English</summary>

[Fireworks](https://fireworks.ai/) positions itself as a provider for specialized AI workloads. Most of its business is in dedicated deployments, which often include fine-tuning and provision of latency guarantees. Much fine-tuning and post-training is available for self-service. Fireworks also offers forward-deployed researchers that can help with post-training custom models or components. Dmytro Dzhulgakov, Fireworks’ CTO, says: “our tagline is specialized intelligence, which means we will tune everything from model to infrastructure for your particular use case.”

</details>

[Baseten](https://www.baseten.co/) 将自己描述为构建 agent 的一站式平台。它从具备正常运行时间保证、灵活商务条款且无供应商锁定的基础基础设施层起步。Baseten 在其推理平台之上构建了用于 agent 工作负载的额外层级，包括沙箱、治理服务以及自助式后训练功能。

<details><summary>Original English</summary>

[Baseten](https://www.baseten.co/) describes itself as an all-in-one place to build agents. It starts with the basic infrastructure layer with uptime guarantees, flexible commercial terms, without vendor lock-in. Baseten builds additional layers for building agentic workloads on top of its inference platform. These additional layers include sandboxes, governance services, and self-serving, post-training functionality.

</details>

对客户而言，推理供应商提供的 LLM API 可以作为前沿实验室 API 的直接替代品。不过，如上所述，推理供应商并非千篇一律：

<details><summary>Original English</summary>

To customers, inference providers offer LLM APIs that can be used as drop-in replacements for frontier labs’ APIs. However, inference providers are not the same, as suggested above:

</details>

推理供应商不预训练自己的基础模型。前沿级 LLM 的单次预训练可能需要数百万美元，只有超大规模云厂商和专业的前沿实验室才能负担得起。推理供应商会对开源权重模型进行后训练，因为这便宜得多。

<details><summary>Original English</summary>

Inference providers don’t pre-train their own foundational models. A single pre-training run for frontier-level LLMs can cost millions of dollars, and only hyperscalers and specialized frontier labs can afford it. Inference providers run post-training on open-weight models because it’s significantly cheaper.

</details>

有竞争力的定价。推理供应商的主要业务是以有竞争力的价格提供开源权重模型。

<details><summary>Original English</summary>

Competitive pricing. The main business of inference providers is offering open-weight models at competitive rates.

</details>

专用硬件。推理供应商很大一部分吸引力在于能够提供专用硬件，让用户可以在基础设施层与供应商协作。

<details><summary>Original English</summary>

Dedicated hardware. A big part of the appeal of inference providers is the ability to have dedicated hardware for users to interact with vendors on the infrastructure layer.

</details>

效率与定制化。推理供应商提供类似且同质化的开源模型，并在效率和定制化服务上展开激烈竞争。

<details><summary>Original English</summary>

Efficiency & customization. Inference providers offer similar commoditized open models, and compete heavily on efficiency and customization services.

</details>

作为效率方面的例子，Fireworks 在 2026 年 9 月[宣布](https://fireworks.ai/blog/ember-1)了其 Ember-1 模型，该模型基于 Kimi K3 基座进行后训练，在提供相近质量水平的同时，推理 token 消耗减少了 40%。消耗少得多的推理 token，让 Fireworks 相比原版 Kimi K3 模型具备了成本优势。

<details><summary>Original English</summary>

As an example of efficiency, Fireworks [announced](https://fireworks.ai/blog/ember-1) its Ember-1 model in September 2026, that is post-trained on the Kimi K3 foundation, delivering a similar quality level but with 40% fewer reasoning tokens consumed. Consuming far fewer reasoning tokens gives Fireworks an edge on cost compared to a vanilla Kimi K3 model.

</details>

总体而言，前沿实验室的正常运行时间表现不佳，这帮助推理供应商赢得了市场份额。前沿实验室提供的 API 正常运行时间未达到现代云供应商应有的水平：目前，[Anthropic](https://status.claude.com/) 自称的正常运行时间为 99.5%，而 [OpenAI](https://status.openai.com/) 的 API 为 99.97%，ChatGPT 为 99.2%。这些数字远低于云供应商应达到的四个九（99.99%+）正常运行时间——这是 AWS 等供应商以[坚守](https://health.aws.amazon.com/health/status)而闻名的标准。

<details><summary>Original English</summary>

In general, frontier labs have poor uptime, and this helps inference vendors win market share. API Uptime provided by frontier labs isn’t at the levels expected of modern cloud providers: currently, the self-declared uptime of [Anthropic](https://status.claude.com/) is 99.5%, and for [OpenAI](https://status.openai.com/) it’s 99.97% for API, and 99.2% for ChatGPT. These numbers are well below the four nines (99.99%+) uptime expected of cloud providers – which is something that a vendor like AWS is known to [uphold](https://health.aws.amazon.com/health/status).

</details>

[![](https://substackcdn.com/image/fetch/$s_!NM0p!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1f77dffc-a1a0-4e40-9f5c-858c394a7a0e_1309x583.png)](https://substackcdn.com/image/fetch/$s_!NM0p!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1f77dffc-a1a0-4e40-9f5c-858c394a7a0e_1309x583.png)

前沿实验室的 API 正常运行时间。来源：[OpenAI](https://status.openai.com/)、[Anthropic](https://status.claude.com/)。

<details><summary>Original English</summary>

Frontier labs’ API uptime. Sources: [OpenAI](https://status.openai.com/), [Anthropic](https://status.claude.com/).

</details>

想象一下，你是一名开发者，目标是为你的应用提供 99.99% 的正常运行时间保证；你无法在服务的关键路径上依赖单一的前沿 LLM 供应商。但在上面的图表中，性能降级时段并未计入停机时间。由于所有这些 API 都是多租户的，性能降级自然会影响到部分租户——而且既无从察觉降级，也无法采取任何措施。

<details><summary>Original English</summary>

Imagine you’re a developer aiming to provide a 99.99% uptime guarantee for your application; you can’t rely on a single frontier LLM provider for the service’s critical path. But in the graphs above, degraded performance slots aren’t counted as downtime. As all these APIs are multi-tenant, it means that performance degradations will naturally hit some tenants – with no way to be aware of the degradation, or do anything about it.

</details>

无论是前沿供应商还是推理供应商的 LLM，可靠性都是一个持续存在的问题。尽管许多推理供应商提供比前沿模型更高的可靠性保证，但推理供应商也可能会宕机。对于使用推理供应商的公司来说，常见做法是使用带有回退逻辑的 LLM 网关，回退到另一家供应商——或者前沿 API。我们在与 [Ramp](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect) 的深度解析中探讨过这一点，他们的 LLM 路由器项目正是从这个问题陈述开始的。

<details><summary>Original English</summary>

Reliability is an ongoing concern with the LLMs of frontier providers and inference providers. Even though many inference vendors offer higher reliability guarantees than frontier models, inference providers can also go down, too. For companies that use inference providers, it’s common to use an LLM gateway with fallback logic to another provider – or to a frontier API. We explored this in a deepdive with [Ramp](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect), whose LLM router project started with this exact problem statement.

</details>

## 2. 何时从前沿实验室切换出来？（2. When to switch from frontier labs?）

从前沿 AI 实验室转向独立推理供应商通常由三个因素驱动：成本、控制力以及对更多定制化的需求。

<details><summary>Original English</summary>

Moving from frontier AI labs to an independent inference provider is often driven by three factors: cost, control, and the need for more customization.

</details>

### 最常见的原因：成本（Most common reason: cost）

许多公司开始考虑推理供应商是因为面临紧迫的成本压力。在很多情况下，对于大多数请求来说前沿模型的能力过剩了，这意味着一个“没那么聪明”的模型在较简单的任务上表现同样好——而且没人会注意到区别！在这种情况下，工程团队选择将部分请求路由到推理供应商托管的更便宜的模型，是“理所当然”的决定。

<details><summary>Original English</summary>

Many companies start considering inference providers because they have pressing cost concerns. In many cases, a frontier model is more capable than necessary for most requests, meaning a “dumber” model is just as good for simpler tasks – and nobody would notice the difference! In such cases, it’s a “no-brainer” for an engineering team to choose to route some requests to a cheaper model hosted by an inference provider.

</details>

“智能路由”是降低成本的显而易见的方法。LLM 路由器——即“智能路由器”——能够感知提示词，并将 LLM 请求路由到最具成本效益且能够解决该请求的供应商。正是这种方法推动了 Uber 在[今年夏天](https://blog.pragmaticengineer.com/the-pulse-tech-companies-move-to-open-ai-models/)将每 token 成本降低了约 50%。

<details><summary>Original English</summary>

“Smart routing” is an obvious way to cut costs. An LLM router – the “smart router” – is prompt-aware and can route an LLM request to the most cost-efficient provider that can solve the request. This is an approach that fuelled Uber’s ~50% cut in per-token costs [this summer](https://blog.pragmaticengineer.com/the-pulse-tech-companies-move-to-open-ai-models/).

</details>

供应商提供兼容 OpenAI/Anthropic 的 API 端点，因此切换供应商非常简单。你只需要将应用指向由“智能路由器”运营的新端点即可。

<details><summary>Original English</summary>

Providers offer OpenAI/Anthropic-compatible API endpoints, so switching providers is trivial. All that is needed is to point your app at the new endpoint operated by a “smart router.”

</details>

但如何决定使用哪个模型呢？通用基准测试往往不够用，因为它们通常不能完全代表团队的流量模式。大多数推理供应商会要求客户提供提示词样本或 [eval](https://newsletter.pragmaticengineer.com/p/evals) 集，以判断哪个模型最适合客户的用例。使用新 LLM 端点的体验与使用前沿实验室提供的 API 类似，API 调用仍按 token 计费，且通常没有响应时间 SLA。

<details><summary>Original English</summary>

But how to decide which model to serve? Generic benchmarks are often insufficient because they usually do not fully represent a team’s traffic patterns. Most inference providers ask for prompt samples or [eval](https://newsletter.pragmaticengineer.com/p/evals) sets in order to gauge which model best serves a customer’s use case. The experience of using a new LLM endpoint resembles using APIs provided by frontier labs, while API calls are still charged per token, and response time SLAs generally don’t exist.

</details>

### 更好地控制延迟（More control over latency）

当你使用前沿实验室的端点时，对响应延迟和模型可用性等运维问题几乎没有控制力。选择推理供应商的专用部署可以让你对这两者拥有完全控制权：

<details><summary>Original English</summary>

When you use a frontier lab’s endpoint, there is little control over operational issues like response latency and model availability. Opting for a dedicated setup with an inference provider offers full control over both:

</details>

延迟：模型响应时间更具可预测性，因为应用拥有可根据用量扩展的专用容量。

<details><summary>Original English</summary>

Latency: model response times are more predictable because the app has dedicated capacity that can scale by usage.

</details>

模型可用性：工程师可以在自己的专用 GPU 上运行自选的模型，并根据需要持续运行，避免前沿实验室随时更换模型的风险。

<details><summary>Original English</summary>

Model availability: Engineers can run the model of their choosing on their dedicated GPUs and keep operating it as long as needed, avoiding the risk of a frontier lab changing models from one day to the next.

</details>

### 微调模型质量：定制化（Fine-tuning model quality: customization）

当推理技术栈运行在搭载开源模型的专用硬件上时，可以与推理供应商合作按需微调模型质量，从而优化延迟或吞吐量性能。Modal 的 Richard Gong 表示，大约 10% 的客户会做到这一步，说明定制化主要是面向“高阶用户”的。

<details><summary>Original English</summary>

When an inference stack runs on dedicated hardware with open source models, it’s possible to work with inference providers to finetune a model’s quality as required, which optimizes latency or throughput performance. Richard Gong of Modal says that around 10% of their customers go this far, suggesting that customization is for “power users”.

</details>

微调模型质量通常出现在以下两种场景中：

<details><summary>Original English</summary>

Fine-tuning a model’s quality is typical in two scenarios:

</details>

调整更小的模型：用参数量更少、体积更小的模型达到相近的质量水平。这种性能提升是通过现成模型无法实现的性能调优获得的。推理供应商允许你针对特定用例对更小的模型进行后训练。经过后训练的小模型随后可以在这些专用场景中超越原版模型。

<details><summary>Original English</summary>

Tweaking a smaller model: achieving a similar level of quality with a smaller model, with fewer parameters. This performance gain is achieved via performance tweaks not possible with off-the-shelf models. Inference providers allow you to post-train a smaller model for your specific use case. A post-trained small model can then outperform the original model in those specialized scenarios.

</details>

针对细分用例进行微调。当通用模型表现不够好时提升质量，这通常是因为相关数据并不公开。据 Fireworks 团队介绍，例如法律和医疗领域的项目往往会从中受益。

<details><summary>Original English</summary>

Fine tuning for niche use cases. Improving quality when general purpose models aren’t good enough, often because the data isn’t publicly available. For example, projects in the legal and medical sectors tend to benefit from this, according to the Fireworks team.

</details>

## 3. 选择模型、供应商和部署策略（3. Choosing a model, provider, and deployment strategy）

大多数推理供应商提供完全相同的模型供运行，差异在于模型性能和质量。例如，模型质量可能因默认上下文长度而异，一些供应商会将其上限设定为低于模型本身支持的水平。此外还需要考虑[量化](https://developer.nvidia.com/blog/model-quantization-concepts-methods-and-why-it-matters/)（将模型权重压缩到更低的数值精度），或默认 [temperature](https://aiwiki.ai/wiki/temperature)（即控制输出的随机程度）。以下是选择供应商的实用方法：

<details><summary>Original English</summary>

Most inference providers offer the exact same models to run, and the differences lie in model performance and quality. For example, model quality can differ by default context length, and some providers cap this to below what the model supports. There’s also [quantization](https://developer.nvidia.com/blog/model-quantization-concepts-methods-and-why-it-matters/) to consider, where a model’s weights are compressed to a lower numerical precision, or default [temperature](https://aiwiki.ai/wiki/temperature) aka controlling how random the output is. Here’s a practical approach for selecting a provider:

</details>

模型：选择要切换过去的 AI 模型

<details><summary>Original English</summary>

Model: Choose an AI model to switch to

</details>

供应商：根据模型质量、性能和成本，挑选托管该模型的推理供应商

<details><summary>Original English</summary>

Provider: pick an inference provider to host the model, based on model quality, performance, and cost

</details>

部署模式：决定是使用多租户服务，还是迁移到专用 GPU 节点

<details><summary>Original English</summary>

Deployment model: decide whether to use a multi-tenant service, or to move to dedicated GPU nodes

</details>

### 选择模型（Choosing a model）

决定使用哪个模型最直接的方法，是用一个评估集跑一遍各个候选模型。在最新一期 The Pragmatic Engineer 播客中，微软 CEO Satya Nadella [认为](https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes)，私有评估集未来将成为科技公司知识产权（IP）的重要组成部分。他说：

<details><summary>Original English</summary>

The most obvious way to decide which model to use is to run an eval set against the various model options. In the latest episode of The Pragmatic Engineer Podcast, Microsoft’s CEO Satya Nadella [argues](https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes) that private evals shall be a big component of tech companies’ intellectual property (IP) in the future. He says:

</details>

> “公开基准测试很棒，但你的私有评估集更重要：你需要针对你关心的结果建立自己的评估集。然后观察所有这些模型的表现并持续优化。
> 我们的客户先从一个前沿模型开始，然后会说：‘我已经有了所有这些追踪记录。这是一个确定性的工作流，所以我不需要下一个重磅模型发布。我想优化成本。’他们换入[另一个]模型，用追踪记录对它进行微调——然后就成了。”

<details><summary>Original English</summary>

> “Public benchmarks are great, but your private evals will matter more: you need your own eval for the outcome that matters to you. Then you look at performance across all these models and continuously optimize.
> Our customers start with a frontier model, then say: ‘I’ve got all those traces. This is a deterministic workflow, so I don’t need the next big model drop. I want to optimize the cost.’ They drop in [another] model, use the traces to fine-tune it – and there you have it.”

</details>

公开基准测试的一个例子是 [Artificial Analysis](https://artificialanalysis.ai/)，它维护了一个评估集，用于比较不同模型在通用任务上的成本。以下是按模型拆分的每任务平均成本：

<details><summary>Original English</summary>

An example of public benchmarks is from [Artificial Analysis](https://artificialanalysis.ai/) that maintains an eval set to compare costs for generic tasks across different models. Here are the average costs per task, broken down by model:

</details>

[![](https://substackcdn.com/image/fetch/$s_!BU3E!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc807c016-cd3a-475e-985f-1b9d82f35cc3_2048x838.png)](https://substackcdn.com/image/fetch/$s_!BU3E!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc807c016-cd3a-475e-985f-1b9d82f35cc3_2048x838.png)

Artificial Analysis 智能指数每任务成本。来源：[Artificial Analysis](https://artificialanalysis.ai/models/kimi-k3#price-cost)

<details><summary>Original English</summary>

Artificial Analysis Cost Per Intelligence Index Task. Source: [Artificial Analysis](https://artificialanalysis.ai/models/kimi-k3#price-cost)

</details>

假设你基于 Anthropic 的 Sonnet 5.5 模型构建了一个应用，在该指数中平均每任务成本为 5.46 美元。如果 Kimi K3 对这个用例已经够用，那么运行该模型的成本大约便宜 60%，每任务仅需 2.00 美元。请注意，这里的成本比较是按任务计算，而不是按 token 计算。这很合理，因为不同模型完成一项任务所需的 token 数量不同，如果没有自己的私有评估集，就很难比较模型成本！

<details><summary>Original English</summary>

Let’s say you build an app on top of Anthropic’s Sonnet 5.5 model, costing $5.46 on average per task in the index. If Kimi K3 is sufficient for this use case, then that model is ~60% cheaper to run at only $2.00 per task. Note that the cost comparison here is per-task, not per-token. This makes sense because different models require different numbers of tokens to complete a task, which makes it harder to compare model costs without your own private evals!

</details>

话虽如此，判断一个模型是否够好，不能只看公开基准测试结果。理想情况下，应该有一个 [eval set](https://newsletter.pragmaticengineer.com/p/evals) 来比较模型。如果没有，运行 A/B 实验也是个不错的替代方案。例如，如果你想把 agent 编程工作流切换到推理供应商，可以直接让部分工程师使用新模型并对结果提供反馈。

<details><summary>Original English</summary>

Having said that, deciding whether a model is good enough requires more than just looking at public benchmark results. Ideally, there’s an [eval set](https://newsletter.pragmaticengineer.com/p/evals) to compare models with. In the absence of that, running an A/B experiment is a good alternative. For example, if you want to switch agentic coding workflows to an inference provider, you could simply let some engineers use the new model and give feedback on the results.

</details>

### 选择供应商（Choosing a provider）

所有供应商都会对开源模型进行调优，以在不明显降低质量的前提下压榨出更多性能。因此，不同供应商的模型输出和质量会有所差异。比较各供应商模型准确度的一个有用工具是 Artificial Analysis 的端点准确度指数。这是一个将各个推理供应商的结果与其自托管版本进行基准对比的分数。指数值为 100% 意味着该供应商的结果与 Artificial Analysis 自己托管的模型一致。

<details><summary>Original English</summary>

All providers tweak open models to squeeze out more performance without degrading quality too much. Therefore, model outputs and quality vary among providers. A useful tool for comparing providers’ model accuracy is Artificial Analysis’ endpoint accuracy index. This is a score that benchmarks results from various inference providers against its own, self-hosted version. An index value of 100% means the provider’s results are the same as Artificial Analysis’ own hosted model.

</details>

[![](https://substackcdn.com/image/fetch/$s_!CD_w!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F879947d8-a8ff-4928-9ef1-7b2198a00b81_1834x733.png)](https://substackcdn.com/image/fetch/$s_!CD_w!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F879947d8-a8ff-4928-9ef1-7b2198a00b81_1834x733.png)

各供应商的 Kimi K3 端点准确度。来源：[Artificial Analysis](https://artificialanalysis.ai/models/kimi-k3/providers#endpoint-accuracy-tabs)

<details><summary>Original English</summary>

Kimi K3 endpoint accuracy across various providers. Source: [Artificial Analysis](https://artificialanalysis.ai/models/kimi-k3/providers#endpoint-accuracy-tabs)

</details>

端点准确度总体相近，各供应商的得分在 93% 到 102% 之间。差异来源于推理供应商对其开源模型版本所做的性能和质量调优。由于 LLM 是非确定性的，这项测量具有 95% 的[置信区间](https://en.wikipedia.org/wiki/Confidence_interval)——这为评估增加了另一层复杂性。微小的分数差异被视为与 Artificial Analysis 的参考模型处于同一水平，因此从技术上讲低于 100% 的柱状图也会标为绿色。

<details><summary>Original English</summary>

Endpoint accuracy is broadly similar and the scores of providers range from 93% to 102%. The variance comes from performance and quality tweaks that inference providers make to their versions of open models. Since LLMs are non-deterministic, this measurement has a 95% [confidence interval](https://en.wikipedia.org/wiki/Confidence_interval) – which adds another layer of complexity to evaluation. Minor score differences are considered within the same level as Artificial Analysis’ reference model, hence the green coloring of bars that are technically below 100%.

</details>

### 部署模式：多租户还是专用？（Deployment model: multi-tenant or dedicated?）

所有供应商的产品都同时包含多租户 API 以及用于运行 LLM 的专用 GPU。这种部署演进通常是一条进阶路径：大多数部署最初是作为前沿实验室 API 的直接替代品，随着用量增长，再开始转向专用基础设施。

<details><summary>Original English</summary>

All providers’ offerings include a multi-tenant API, as well as dedicated GPUs to run LLMs. This deployment progression is typically a graduation path: most deployments start as drop-in API replacements of frontier labs’ APIs, and as usage grows they start switching to dedicated infrastructure.

</details>

切换到推理供应商托管的开源模型时，每 token 成本会下降。不过，你仍然运行在多租户环境中，这会带来与使用前沿模型 API 端点相似的性能瓶颈。不同之处在于，使用推理供应商时，你可以迁移到专用托管环境，从而完全掌控部署性能。拥有自己的部署（与推理供应商一同控制 GPU）还让你可以通过后训练等技术对模型质量进行微调。

<details><summary>Original English</summary>

When switching to an open model hosted by an inference provider, the per-token cost decreases. However, you are still running in a multi-tenant environment, which comes with similar performance bottlenecks, like when using the API endpoint of a frontier model. The difference is that with an inference provider, you can migrate to a dedicated hosting environment and have full control over a deployment’s performance. Having your own deployment (controlling the GPUs with the inference provider) makes it possible to fine-tune a model’s quality with techniques such as post-training.

</details>

### 从多租户 API 到专用 GPU 的典型进阶路径（Typical graduation path from multi-tenant API to dedicated GPUs）

使用 LLM 的初创公司最典型的路径：

<details><summary>Original English</summary>

The most typical path for a startup using LLMs:

</details>

使用前沿实验室的 API 端点

<details><summary>Original English</summary>

Use a frontier lab’s API endpoints

</details>

改用开源模型，使用推理供应商的 API 端点

<details><summary>Original English</summary>

Move over to using an open model, using the API endpoint of an inference provider

</details>

向推理供应商租用专用 GPU

<details><summary>Original English</summary>

Rent dedicated GPUs from the inference provider

</details>

[![](https://substackcdn.com/image/fetch/$s_!k1yV!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8fecea03-44c9-44ef-8f85-fc46e4e4f69a_910x1062.png)](https://substackcdn.com/image/fetch/$s_!k1yV!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8fecea03-44c9-44ef-8f85-fc46e4e4f69a_910x1062.png)

推理供应商用户的三阶段进阶路径

<details><summary>Original English</summary>

Three-stage graduation path for inference provider users

</details>

转向推理供应商通常伴随着实现某种程度的产品市场契合。我们交谈过的所有三家推理供应商都告诉我们，当客户签约进入“阶段 1”（见下文）时，他们的产品已经在市场上获得了关注。只有在用户活跃度达到一定规模后，每 token 成本才会变得重要。

<details><summary>Original English</summary>

Moving to an inference provider is usually coupled with achieving some kind of product-market fit. All three inference providers we spoke with told us that by the time a customer signs up by getting to “stage 1” (see below), their product has gained traction in the market. Per-token costs only become important with non-trivial levels of user activity.

</details>

使用专用 GPU 的“阶段 2”意味着重大的预算承诺、更成熟的产品以及大规模的使用量。

<details><summary>Original English</summary>

“Stage 2” with dedicated GPUs is a level that implies significant budget commitments, a more mature product, and large-scale usage.

</details>

获取推理算力：考虑到全球 GPU 短缺，这可能会很棘手！我们此前报道过[云供应商内部存在 CPU 短缺](https://newsletter.pragmaticengineer.com/p/the-pulse-a-new-trend-of-cpu-shortages)——因此存在更紧迫的 GPU 短缺也就不足为奇了。即使是大型推理供应商也很难获取所需的所有 GPU。我们交谈过的推理供应商都运行在多个云供应商之上——此外有些还管理着自己的裸金属——正是为了尽可能获取更多算力。能够获取更多 GPU，足以抵消在多云环境中运行所带来的额外运维复杂性。能够快速接入拥有富余算力的新云供应商，正在成为行业内的关键差异化优势。

<details><summary>Original English</summary>

Getting inference capacity: this can be tricky, given the global GPU shortage! We previously covered how there’s a [CPU shortage inside cloud providers](https://newsletter.pragmaticengineer.com/p/the-pulse-a-new-trend-of-cpu-shortages) – and so there should be no surprise that there’s an even more pressing GPU shortage. Even large inference providers are having a hard time getting all the GPUs they need. The inference providers we talked with all run on top of several cloud providers – plus some also manage their own bare metal – exactly to get as much capacity as they can. Getting access to more GPUs justifies the added operational complexity from running in multiple clouds. Being able to quickly onboard new cloud providers that have spare capacity is becoming a key differentiator in the industry.

</details>

如果你需要专用 GPU，要知道它可能会很昂贵。算力稀缺是获取专用部署通常需要提前做出长期预算承诺的原因之一。简单来说：你需要支付更大的金额，并承诺在更长的时间段内为这些 GPU 付费。

<details><summary>Original English</summary>

If you need dedicated GPUs, know that it will probably be expensive. Scarce capacity is one of the reasons why getting a dedicated setup typically requires long-term budget commitments upfront. To put it simply: you’ll need to pay a larger amount, and commit for paying for those GPUs on a longer timeframe.

</details>

## 4. 阶段 #1：使用多租户推理架构进行 API 替换（4. Stage #1: API replacement, using a multi-tenant inference setup）

对于 LLM 账单高昂的团队来说，降低成本最简单的方法是在 Claude Code、Codex、OpenCode 中用前沿级开源模型替换前沿实验室的模型。从 [OpenCode](https://opencode.ai/data/) 和 [OpenRouter](https://openrouter.ai/rankings#top-models) 的数据来看，目前工程团队最热门的选择包括 DeepSeek 4.1 Flash、GLM 5.3 以及 Kimi K3.1 Pro 等。

<details><summary>Original English</summary>

For teams with hefty LLM bills, the easiest way to decrease cost is to replace frontier labs’ models in Claude Code, Codex, OpenCode, with a frontier-level open model. Looking at data from [OpenCode](https://opencode.ai/data/) and [OpenRouter](https://openrouter.ai/rankings#top-models), the current most popular choices of engineering teams for this include DeepSeek 4.1 Flash, GLM 5.3, and others including Kimi K3.1 Pro.

</details>

执行替换最简单的方法是将应用指向推理供应商提供的 API。实际上，这意味着使用多租户 API，其他客户也会访问同一个端点，类似于使用前沿实验室的 API 端点。一开始一切都会很顺利，但随后你可能会遇到首 token 延迟（TTFT）、与缓存相关的成本以及延迟问题。

<details><summary>Original English</summary>

The easiest way to carry out a replacement is to point an application to an API provided by the inference provider. In practice, this means using a multi-tenant API where other customers will be hitting the same endpoint, similar to using an API endpoint from a frontier lab. At first, everything will be great, but then you may come across problems of time-to-first-token (TTFT) latency, caching-related costs, and latency issues.

</details>

这些也是使用前沿实验室 API 时会遇到的问题，区别在于使用推理供应商时，你可以通过迁移到专用部署来解决其中大部分问题。

<details><summary>Original English</summary>

These are also problems of using APIs from frontier labs, the difference being that with inference providers, there’s the option of solving most of them by moving over to a dedicated deployment.

</details>

### 延迟问题：TTFT、推理时间、用户体验延迟（Latency problems: TTFT, inference time, user-experienced latency）

首 token 延迟（TTFT）衡量的是从请求到达 LLM API 到客户端开始接收到第一个 token 所花费的时间。TTFT 延迟的分布具有长尾特征：

<details><summary>Original English</summary>

Time-to-first-token is a measure of how long it takes from the moment a request hits the LLM API, to when the client starts receiving the first tokens. The distribution of TTFT latencies has a long tail:

</details>

[![](https://substackcdn.com/image/fetch/$s_!w2zL!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa34d68dc-c2e3-4640-9f02-89b68c0b6bd0_1999x1404.png)](https://substackcdn.com/image/fetch/$s_!w2zL!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa34d68dc-c2e3-4640-9f02-89b68c0b6bd0_1999x1404.png)

TTFT 延迟分布的示意形状。来源：[Baseten](https://www.baseten.co/inference-engineering/book/01-prerequisites/measuring-latency-and-throughput)。

<details><summary>Original English</summary>

Illustrative shape of TTFT latency distribution. Source: [Baseten](https://www.baseten.co/inference-engineering/book/01-prerequisites/measuring-latency-and-throughput).

</details>

较长的右尾意味着相当一部分请求的延迟是中位数的两倍甚至更长。因此，在衡量延迟时，p95/p99 延迟与 p50 延迟同样重要。TTFT 可以在两个位置测量：

<details><summary>Original English</summary>

A long right tail means that a significant proportion of requests have double the median latency or longer. So, when measuring latencies, the p95/p99 latencies are just as important as p50 latencies. TTFT can be measured in two places:

</details>

推理时间：供应商侧埋点测得的 TTFT 显示的是纯推理时间。部分供应商会在仪表盘上向客户公开这一指标，有些则会将其包含在响应中。前沿实验室通常两者都不提供。

<details><summary>Original English</summary>

Inference time: provider-instrumented TTFT shows the pure inference time. Some providers expose this metric to customers on dashboards, while some include it in their responses. Frontier labs typically do neither.

</details>

用户体验延迟：客户端侧埋点测得的 TTFT 显示的是完整的用户体验延迟，包括网络传输或 TLS 握手等耗时。

<details><summary>Original English</summary>

User-experienced latency: client-instrumented TTFT shows the full user-experienced latency, including things like network transport, or the TLS handshake.

</details>

服务端推理只是应用用户等待响应的总时间的一部分。为了在用户延迟上实现真正快速的 p95 表现，最好在 LLM API 消费端考虑[连接池](https://en.wikipedia.org/wiki/Connection_pool)等优化措施。

<details><summary>Original English</summary>

Server-side inference is just one part of the overall time that an app’s user spends awaiting a response. To achieve truly fast p95 times for user latency, it’s best to consider optimizations like [connection pooling](https://en.wikipedia.org/wiki/Connection_pool) on the LLM API consumer side.

</details>

在共享基础设施上提供 LLM API 服务时，推理供应商会运行多个 LLM 推理引擎副本以处理客户请求。单个推理引擎可以并发处理多个请求。当并发请求数超过当前副本容量时，就会创建新副本。副本的扩缩容是纯推理 TTFT 延迟波动如此之大的原因之一。

<details><summary>Original English</summary>

When serving LLM APIs on shared infrastructure, inference providers run many copies of the LLM inference engine that serves customer requests. A single inference engine can serve multiple requests concurrently. A new replica is created when the number of concurrent requests exceeds the current replica capacity. Scaling of replicas is one reason why inference-only TTFT latencies vary so much.

</details>

导致 TTFT 波动的其他原因：

<details><summary>Original English</summary>

Other reasons why TTFT can vary:

</details>

“噪声邻居”效应：某个请求与另一个处理成本更高的请求被分到同一批次中，因此其耗时比与相似请求分批处理时更长。

<details><summary>Original English</summary>

‘Noisy neighbour’ effects: a request is batched with another request that’s more expensive to process, so it takes longer than if the request was in a batch with a similar request.

</details>

冷启动：当现有副本没有可用容量时，请求会在队列中等待。推理供应商正在创建新副本，但这并非瞬时完成，因此请求必须等待新副本变为可用（直到新副本从“冷”的离线状态启动起来）。

<details><summary>Original English</summary>

Cold start: happens when a request is waiting in a queue because there is no capacity in existing replicas. The inference provider is creating new replicas but this isn’t instantaneous, so a request has to wait until the new replica becomes available (until the new replica starts up, from a “cold”, offline state).

</details>

冷缓存：首次发送大请求时，它可能会落到一个尚未加载相关 KV cache 的副本上（此时缓存是“冷”的——与 KV cache 已经填充好的“热缓存”相对）。推理供应商通常会尽量让请求保持粘性，路由到同一个副本，因为这样可以保持副本的 KV cache 处于热状态。有时这无法做到，因为你的缓存已过期，或者请求落到了没有相关 KV cache 的副本上。此时 KV cache 必须从冷存储中复制（如果可用），否则就必须在生成第一个 token 之前完成完整处理。

<details><summary>Original English</summary>

Cold cache: when sending a large request for the first time, it may end up on a replica without the relevant KV cache loaded (the cache is “cold” – which is the opposite of “hot cache” when the KV cache is already populated). An inference provider will typically try to keep requests sticky to the same replica because that keeps replica’s KV cache hot. Sometimes, this isn’t possible because your cache expired, or it landed on the replica that doesn’t have the relevant KV cache. KV cache then has to either be copied from cold storage if available, or if it’s not, fully processed before the first token can be generated.

</details>

构建 LLM API 应用的工程师可以观察并利用提示词缓存利用率。你可以从 [OpenAI completions API](https://developers.openai.com/api/reference/resources/completions#%28resource%29%20completions%20%3E%20%28model%29%20completion_usage%20%3E%20%28schema%29) 的响应中获取提示词缓存利用率指标。构建能够有效利用提示词缓存的应用是提升应用性能的关键技巧，因此值得仔细研究。

<details><summary>Original English</summary>

Prompt cache utilization is observable and actionable by engineers building on LLM APIs. You can get prompt cache utilization metrics from the response of the [OpenAI completions API](https://developers.openai.com/api/reference/resources/completions#%28resource%29%20completions%20%3E%20%28model%29%20completion_usage%20%3E%20%28schema%29). Building your apps to effectively exploit prompt cache is a key technique in improving app performance, so it’s worth taking a closer look.

</details>

### 缓存问题：成本与延迟（Caching issues: cost and latency）

如今大多数主要的 LLM API 端点都是无状态的 REST API，受 OpenAI 聊天补全 API 的启发。

<details><summary>Original English</summary>

Most major LLM API endpoints today are stateless REST APIs, inspired by OpenAI’s chat completions API.

</details>

LLM 端点是无状态的，这带来了问题，因为大多数 LLM 用例都是有状态的。Fireworks 联合创始人兼 CTO Dmytro Dzhulgakov 将把 API 设计为无状态的决定称为“原罪”，因为客户端应用表现得像是在与无状态 API 通信，却把在分布式环境中确保高效缓存机制的负担留给了供应商。

<details><summary>Original English</summary>

LLM endpoints are stateless, which creates problems because most LLM use cases are stateful. Dmytro Dzhulgakov, cofounder and CTO at Fireworks calls the decision to make the API stateless “the original sin” because while the client app behaves like it’s talking to a stateless API, the burden is on the provider to ensure efficient caching mechanisms in a distributed environment.

</details>

下面通过一个例子说明无状态 API 带来的问题：一个包含用户输入、LLM 提示词和 agent 上下文层的应用：

<details><summary>Original English</summary>

Here’s an example to illustrate the problems that stateless APIs cause: an app with user’s inputs, LLM prompts, and the agentic context layer:

</details>

本文仅限付费订阅者阅读

<details><summary>Original English</summary>

This post is for paid subscribers

</details>