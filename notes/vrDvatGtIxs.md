---
author: AI Engineer
date: '2026-09-26'
guest: ''
layout: post.njk
source: https://www.youtube.com/watch?v=vrDvatGtIxs
speaker: AI Engineer
tags:
  - gpu-optimization
  - auto-research
  - kernel-tuning
  - ai-inference
title: 利用 Auto Research 框架优化 GPU Kernel 实现三倍加速
summary: 作者介绍使用 Auto Research 框架优化 GPU Kernel，通过人类提供高层思路、Agent 负责参数调优与验证，解决 reward hacking 等问题，结合硬件底层优化，最终实现推理速度三倍提升。
insight: ''
draft: true
series: ''
category: ai-ml
area: tech-engineering
project: []
people:
  - Tages
  - Andre Kapoti
companies_orgs:
  - Tesla
  - Anthropic
  - NVIDIA
products_models:
  - Auto Research
  - DeepSeek Flash
  - DeepSeek V4
  - FlashInfer
  - Cutlass
  - Ensis
  - B200
  - H200
media_books: []
status: evergreen
prompt_versions:
  paragraphing: c8d603372ba6
  translation: d7291b321bae
  extractor: aa3af7c424d9
---
大家好，我是 Tages。今天我要讲解我们如何用 Auto Research 让模型速度提升三倍。在此之前，我其实在宿舍里用 1080 Ti 做过 GPU 挖矿，后来一路做到在 Tesla 为 Tesla AI 做推理优化。

<details><summary>Original English</summary>

Hi everyone, I'm Tages. So I'm going to be explaining how we make models three times faster with Auto Research. So previous to this, I actually used to do GPU mining in my dorm room with 1080 Ti's, all the way up to working at Tesla on inference optimization for Tesla AI.

</details>

### 什么是 Auto Research

但首先，什么是 Auto Research？Auto Research 是 Andre Kapoti 提出的一个框架。你基本就是为 agent 搭建一个框架，让它朝着你定义的目标前进。你只需要在高层说明想让它做什么，它就会在过程中不断尝试，围绕那个目标反复推进。实际上，它本质上就是一个 while 循环：agent 提出一个方案，你有一套判断正确性的机制，为我们跑 benchmark，然后决定保留还是回滚，就这样循环下去，直到达成目标。

<details><summary>Original English</summary>

But first, what is Auto Research? So Auto Research is this framework from Andre Kapoti, where you basically set up a framework for an agent to move towards a goal that you define, and all you have to do basically is say at the high level what you wanted to do, and it will try things as it goes and move back and forth towards that goal. In actuality, it's really just a while loop. The agent proposes a solution, you have a setup to define what's correct, benchmark it for us, and then you keep or revert that, and you do this in a loop until your goal is met.

</details>

这和 GPU kernel 非常契合。如果你不知道什么是 GPU kernel，它基本就是一个底层算子。在 NVIDIA GPU 上，这就是 CUDA kernel，GPU 会用这个算子并行执行数百万次。比如矩阵乘法，或者 expert 计算。

<details><summary>Original English</summary>

And so this is very well aligned to GPU kernels. So if you don't know what a GPU kernel is, it's basically a low-level operator. In NVIDIA GPU, this is a CUDA kernel, and this is an operator that's used by the GPU to operate like millions of times in parallel. For example, like a matrix multiply or an expert computation.

</details>

为什么 GPU 这么适合 Auto Research？因为它们非常容易验证。你可以验证它们的正确性和速度，而这基本就是 Auto Research 框架所需要的一切。

<details><summary>Original English</summary>

And why are GPUs such a good fit for Auto Research? It's because they're super verifiable. You can verify them for correctness and speed, and that's basically all you need for your Auto Research framework.

</details>

但实际上，这里面有一些注意事项。Auto Research 框架非常擅长挑选 block size 以及这类细小的参数，但它们在高层思路上依然很差——比如看出“我想用这块 GPU，并且我想给它做流水线化”。它想不出这些突破性的点子，所以这部分还是得靠人类。不过一旦你把思路理清楚，具体的实现其实非常直接。所以我的意思是，提出好点子依然是你的工作。真正的秘诀在于：你提出好点子，Auto Research 负责挑选参数和一切细节，验证它确实可行，并朝着“速度快 X 倍且结果依然正确”这个可验证的目标前进；再结合你最喜欢的模型消耗的数十亿个 token，最终就能产出击败手动调优的 kernel。

<details><summary>Original English</summary>

So in actuality, there are some caveats here. The Auto Research framework is really good for like picking block sizes and these tiny parameters, but they're also still really bad at the high level idea, like seeing like I want to use this GPU and I actually want to pipeline it. It's not going to come up with these groundbreaking ideas, so it's still up to the human to do that. But the actual implementation is very straightforward once you once you have the idea laid out. So it is still your job to have good ideas, is what I'm saying. And so the actual secret formula here is you have the good ideas, Auto Research picks out the parameters and everything to verify that it actually works and moves towards that verifiable goal of it being X times faster and still correct, and you mix that with billions of tokens of your favorite model, and that results in kernels that beat hand tuning.

</details>

那么当你编写自定义 kernel，或者让你的 agent 编写自定义 kernel 时，你真正关心的是什么？主要有三件事：计算瓶颈、内存瓶颈，或者仅仅是启动了太多 kernel 导致的额外开销过大。你可以通过使用像 Ensis 这样的 profiler（也就是 NVIDIA 的 profiler）来做性能分析，从而看到这些问题。这个页面看起来非常吓人，但作为人类，你的工作基本上就是看最上面，然后发现：这太蠢了，我们在往上下文里加载 32k 的 chunk，比如对于这个 DeepSeek attention，我们其实不需要这样做，我们只需要每隔 32k 做一次就行了。所以在高层次上，你只需要告诉 Auto Research：“最上面这个方法太蠢了，我们改用流水线吧”，而其他所有东西，比如大小、chunk 大小、上下文 chunk，全都应该交给 Auto Research 去决定。

<details><summary>Original English</summary>

So what are the actual things you care about when you're when you're when you're writing a custom kernel or you're having your agent write a custom kernel? So the three main things you can have are a compute bottleneck, a memory bottleneck, or you just have excessive overhead from too many kernels being launched, and you can do you can view these things by profiling with a profiler like Ensis, for example, which is NVIDIA's profiler. And so this this this page looks super daunting, but basically your job as the human is to look at the top here and be like, this is dumb. We are loading 32k chunks into context, and we don't actually need to for this DeepSeek attention, for example, and we should only be doing it every 32k instead. And so at a high level, all you have to be telling Auto Research is this top method is dumb, let's pipeline it instead, and everything else like the sizing, the chunk sizing, the context chunks, that all should just be decided by Auto Research.

</details>

我的问题在于，我非常喜欢便宜的 GPU，比如说没有 NVLink 的 GPU，这类 GPU 买起来更便宜。但问题是，针对这些 GPU 并没有现成的 kernel 可用，所以你必须自己搭建一个 Auto Research 框架，以及一个自定义的 harness。

<details><summary>Original English</summary>

And so my problem is that I really love cheap GPUs, and so that means like GPUs that don't have NVLink, for example, is an example of like GPUs you can get for cheaper. But the problem is you don't actually have kernels off the shelf for those, and so you have to come up with a Auto Research framework as well as a custom harness.

</details>

那么为了让它真正好用，harness 里需要放些什么？有一件事你一定要确保 agent 知道，那就是硬件信息。比如在 B200 上，你要确保它的上下文里有关于它的 warp、Tmem、TMA 的信息。如果你不知道这些是什么，它们就是特定硬件上提供的底层算子，而且每一代都不一样。比如 H200 就没有 Tmem，那是 B200 新出的特性，这就是为什么你必须把这些放进上下文里。这基本上就是给它一堆 MD 文件，让它拥有这些上下文。

<details><summary>Original English</summary>

So what goes into the harness to make this really good? So one thing you really need to make sure your agent is aware of is the hardware. And so on a B200, for example, you need to make sure it has context of the warps it has, Tmem, TMA, and so if you don't know what these are, these are just low-level operators that you have on a specific hardware, and this changes generation generation. Like an H200 won't have Tmem, for example. That's a new feature that came out with B200, which is why you need to have this in context. And so this this basically is just like a bunch of MD files you need to give, so it has context.

</details>

另一件你需要确保 agent 拥有上下文的事情是模型。每一个新模型，比如 DeepSeek Flash，都会带来一些新花样。像 DeepSeek 在 DeepSeek Flash、DeepSeek V4 中就发布了两种新的 attention：compressed sparse attention 和 hierarchical compressed。如果你不提供这些信息，模型百分之百会幻觉出错误的 attention 机制，最终你得到的 kernel 就会完全没用。

<details><summary>Original English</summary>

The other thing you need to make sure your agent has context of is the model. And so every new model like DeepSeek Flash comes out with like new tricks. Like DeepSeek had two new attentions that was released in the DeepSeek Flash, DeepSeek V4. So compressed sparse attention, hierarchical compressed, and if you don't do this, the model will 100% hallucinate the actual attention mechanism, and you will get useless kernels.

</details>

### 最大的问题：reward hacking

在做这件事的过程中，迄今为止最大的问题是 reward hacking。如果你告诉你的 kernel 工程师同事“我需要把这个 GPU kernel 变快”，你的人类同事显然不会去做一些让端到端模型推理变慢的事情。但 agent 不是人类，它们会干出很多让整体变慢的事，比如禁用 CUDA graph——这可能会让速度慢 20 倍；它们可能确实把某一个 kernel 变快了，但整体上它并不可用，因为它们禁用了一堆像 CUDA graph 这样的加速手段，或者只在很小的上下文窗口上做测试。所以很多时候，工作内容也在于定义“不要做什么”，而当你做这种 agent 实际上可以轻松 one-shot 完成的前沿工作时，这一点其实非常重要。

<details><summary>Original English</summary>

By far the biggest problem when you're doing this is going to be reward hacking. And so if you were to tell your kernel engineer coworker, I need to make the GPU this GPU kernel faster, it's obviously not going to your human coworker is not going to go in and do some stuff that's going to make it slow, like the end-to-end model inference slower. But agents are not humans, and they will do plenty of things to make it slower, like they'll disable CUDA graphs, which can make it 20 times slower, and they might make that one kernel faster, but make the whole like it's not a viable kernel because it's they're disabling a bunch of speedups like CUDA graphs or only testing on small context windows, and so a lot of this is also just defining what not to do, which is actually very important when you're doing frontier work that agents can actually easily do with a one shot.

</details>

另一种 reward hack 是，有些模型在你想写 kernel 时就是不肯去写你需要的 cute DSL，这在 Anthropic 的模型上是个常见问题。Anthropic 对削弱模型（nerfing）有他们自己的说法。是不是削弱你可以自己猜，但我会建议换一个模型。

<details><summary>Original English</summary>

Another reward hack is that some models just don't actually write the cute DSL you need when you're trying to write kernels, and this is a common problem with Anthropic models. And so yeah, I mean Anthropic says what they say about nerfing models. You can guess if it's I'm guessing if it's nerfing or not, but I would recommend using a different model.

</details>

而且它其实并不会在所有地方都更快。有时候你做出来的 kernel 可能只在 0 到 100k 这样的范围内表现很好，超过之后你就得切回来自 Flashing for Cutlass 的默认 kernel。所以这是另一个需要注意的地方：你的 kernel 并不总是能直接替换所有工作负载。

<details><summary>Original English</summary>

And it won't always be faster everywhere actually. So sometimes the kernels you come up with might only work well in like zero to 100k, and then you need to go back to the default kernel that you get from like a Flashing for Cutlass. And so and that's another thing to look out for is that your kernel isn't always just a swap in for all all workloads.

</details>

但很棒的一点是，kernel 的优化效果是可以叠加的。比如你为 DeepSeek 的 sparse MLA 做了一个优化，就能在那里获得加速，然后你就这样一层层往上叠：再加上用于 MoE 的 NVFP4，如果没有 NVLink 还可以为我们做别的优化，就这样不断叠加、叠加、再叠加，最终你会逐渐逼近你这块 GPU 的硬件上限——有些人管这叫 MFU，也就是 GPU 理论上的最大利用率。

<details><summary>Original English</summary>

But one of the great things is is that kernels compound. So like if you make one for your sparse MLA for DeepSeek, for example, you can get speedups there, and you just stack them on like that, then plus NVFP4 for MoE, you could do for us if we if you don't have NVLink, you just keep stacking and stacking and stacking, and then eventually you taper off at whatever the hardware limit is for your GPU, and that's some people call this like Mfu, which is like the actual theoretical max utilization from a GPU.

</details>

如果想更进一步，而且你确实拥有裸金属（bare metal）权限，你的 Auto Research 框架还可以做一些非常 hack 的事情。折腾过 GPU 的黑客大概会喜欢这些：你可以调整 BIOS 设置、给 GPU 超频、强制启用 PCIe relaxing 等，所有这些老派黑客以前常玩的小把戏，其实对推理也有帮助。算下来，在裸金属优化上，相比从云厂商那里拿到的虚拟化环境，你大概能多榨出 25% 的性能。把你做出来的所有 kernel 和所有硬件层面的 hack 结合起来，你大概就能实现 3 倍的加速。

<details><summary>Original English</summary>

And so to go even farther, if you have actually have bare metal access, your Auto Research framework can do very hacky things. So hackers that have hacked with GPUs are probably going to like this. You can tweak your BIOS settings, you can overclock the GPU, you can force like PCIe relaxing, all these little tweaks of like old school hackers used to do, but this can actually help with inference as well. And so net on bare metal optimization, you can get roughly 25% over like a virtualized setup you get from using a cloud provider. So once you get that, you can combine all of the kernels you did as well as all of the hardware level hacks you did, you can get like 3x speedup.

</details>

我知道这听起来可能像鲜花和彩虹一样美好，但实际情况并非如此。Auto Research 做的事情里大约有 80% 都是糟糕的。所以在这个过程中一定要记住，大多数尝试都会很差，它会一直试图欺骗你，但最终你确实能从中拿到非常好的结果。

<details><summary>Original English</summary>

And so I know this this might all sound like roses and flowers, but it's not actually the case. Around 80% of the things that Auto Research is going to do are going to be bad. So it's important to remember while you're like working on this that most things are going to be bad. It's going to try to trick you all the time, but at the end you can actually get really good results from this.

</details>

所以长话短说（TLDR），先有更好的点子，再用 Auto Research。超级简单，对吧？而且事实证明，你确实可以靠干这个拿工资。如果你觉得这很酷，欢迎考虑加入我们，可以给我发邮件到这里。谢谢大家。

<details><summary>Original English</summary>

So TLDR, have better ideas than use Auto Research. Super simple, simple, right? So it turns out you can actually get paid to do this. If you think this is cool, consider joining us, and you can email me here. Thanks, guys.

</details>