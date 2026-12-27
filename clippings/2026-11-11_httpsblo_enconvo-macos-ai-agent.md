---
layout: post.njk
source: https://blog.qiaomu.ai/enconvo-macos-ai-agent
web_feed:
  articleId: cmwcrfio300072sedbz7tcser
  feedSourceId: cmoynk2ty0000yeud307bv9ji
  guid: https://blog.qiaomu.ai/enconvo-macos-ai-agent
  sourceUrl: https://blog.qiaomu.ai/enconvo-macos-ai-agent
speaker: 向阳乔木
title: 一个你可能没听过但很牛逼的 Agent 工具：Enconvo · 乔木博客
date: '2026-11-11'
summary: 文章介绍了 Agent 工具 Enconvo，它被描述为一个“AI 操作系统”，集成了截图、划词、启动器、灵动岛、邮箱、视频会议等多种功能，旨在提供一个“AllinOne”的解决方案。Enconvo 的核心优势在于其对第三方 Agent 的兼容性（ACP 协议）和生态的整合，它将多个 AI 模型和工具（如 Codex, Grok, CC）统一在同一个界面，强调“谁离用户的工作流更近”而非单纯的模型差距。
area: tech-engineering
category: ai-application
tags:
  - agent-tooling
  - ai-application
  - ai-workflow
  - software-development
people:
  - 向阳乔木
companies_orgs: []
products_models:
  - Enconvo
  - Codex
  - CC
  - Grok
  - Opus 5.5
  - Fable 5.1
  - Gemini
media_books: []
draft: true
status: evergreen
---

在 Agent 产品这么卷的今天，我以为基本到头了。

直到朋友给我看了他们的产品 Enconvo，我震惊了，这 TMD 卷出花啊！

我只问了一句：明天北京适合钓鱼吗？

除展示天气外，竟然生成了一个建议钓鱼时段日历...

![这张图片对应文档中Enconvo工具的相关展示内容，呈现了工具的交互界面：上方输入框内输入了“明天北京适合钓鱼吗？”的查询内容，工具界面还展示了与钓鱼相关的生成内容，包括“数据挖宝老炮”的相关主题卡片，结合上下文可知，这是Enconvo工具根据钓鱼查询生成内容的示例，体现了该工具除其他功能外，还能根据用户的天气相关查询，生成对应钓鱼时段相关的内容，是其功能多样性的直观体现。](https://blog.qiaomu.ai/api/images/image/2026/11/5f13ca4083b8f3cf-asset-001.gif)

开启实时屏幕，选 Chrome浏览器，随口问：“有什么值得看的帖子”。

Agent 调用 Computer Use ，打开 X 看我的时间线，推荐了一堆帖子，质量竟然相当不错！

![图片展示了Enconvo Agent在浏览器中的界面。左侧是X（Twitter）界面，显示主页、搜索、待回复等选项。右侧是Enconvo Agent窗口，显示“有什么值得看的帖子”输入框，下方有“Responding...”提示。窗口右侧弹出“有什么值得看的帖子”对话框，内容为“浏览扩展设置上，我改用直接读取Chrome窗口，选中了“显示””。该图片与上文提到的Enconvo Agent在Chrome浏览器中开启实时屏幕，随口询问“有什么值得看的帖子”相呼应，直观呈现了操作及反馈情况。](https://blog.qiaomu.ai/api/images/image/2026/11/637e612f319d8077-asset-002.gif)

总结的帖子如下，有币安被盗、宝玉 Skill 更新，还有观看理由，比如传播速度等，摘要也言简意赅。

![图片展示的是一个社交媒体界面，显示两条帖子。上方帖子标题为“币安被盗案里，内部AI工具成了提权跳板”，作者为AB Kual.Dong，发布17分钟前，有153.9k关注者。内容提到黑客利用AI工具等手段进入内网，引发风控，未来金融公司可能叫停AI工具。下方帖子标题为“宝玉的设计类Skill有了统一入口”，作者为宝玉，发布27分钟前，有23书签/24喜欢。内容介绍Baoyu Design Skill的DeepSeek Harness插件更新，方便查看生成的Slides等结果并发起会话。](https://blog.qiaomu.ai/api/images/image/2026/11/2ef6943a5a895032-asset-003.png)

最恐怖的地方，这只是 Enconvo 产品功能的一小部分，大概 10%？

下面，再介绍 30% 有意思的功能，大家就能理解这个产品的含金量了。

## 安装体验

EnConvo 目前支持 MacOS、安卓和 iOS版本。

下载地址：[https://www.enconvo.com/](https://www.enconvo.com/)

![这张图是Enconvo工具的MacOS版本页面，页面顶部显示“你的 Mac 早就该有的智能助手”，介绍Enconvo是遍布整个Mac的AI智能体，能在应用中工作处理事务，设有“下载macOS版”“iPhone版/Android App”的下载选项。页面下方还展示了该工具的实际使用界面，呈现出翻译英文段落、同步显示中文译文的内容，与文档中介绍的Enconvo可辅助处理事务、有AI交互功能的内容相呼应。](https://blog.qiaomu.ai/api/images/image/2026/11/ea0fc402829680b1-asset-004.png)

安装后进入用户引导，做的很用心，还能给你的 Agent 选 3D Avatar 形象和对话语音。

![这张图片是Enconvo工具的Avatar设置界面，对应安装后的用户引导环节，用于设置Agent的3D形象相关内容。界面顶部标注“Meet your Avatar”，提示用户为自己的智能体选择角色作为其3D形象，较大的形象会在后台下载，可随时切换。界面左侧排列着多款不同风格的3D Avatar形象选项，选中的是名为Mavis的形象，右侧预览区展示了该金发女性3D角色，旁有其打招呼的对话气泡。下方可设置智能体名称，当前名称为Mavis，且该形象处于下载状态，进度显示已下载11MB，总大小79MB，下载完成后会被后台安装，界面底部设有“Continue”继续按钮。](https://blog.qiaomu.ai/api/images/image/2026/11/c150c970fb1f28ab-asset-005.png)

如嫌引导长，可点右上角“Skip Setup”，以后也可以随时设置、调整。

## IDE 与 智能体

刚进入 App，可能会愣住，为啥会有 Codex 、CC、Grok？

![图片展示了Enconvo平台的界面。上方有“新建聊天”“搜索”“视频会议”等导航栏，右侧显示用户“rockfish”。下方是“能帮我做什么？”的提示，有Codex、Claude Code、Grok Build、Latin Teacher、Spanish Teacher、Coder等智能体图标。下方输入框提示“问rockfish 任何问题”，并有“+”号可添加新智能体，还显示“Opus 5.5 中等”等信息。该图与文档中介绍Enconvo平台支持多种智能体、可切换使用的内容相契合。](https://blog.qiaomu.ai/api/images/image/2026/11/07ce2f44fd6cd92f-asset-006.png)

后来发现，它把第三方 Harness 工具全包在产品里了，因为这些 Agent 都支持 ACP 协议（Agent Client Protocol）

假如你同时订阅了 Grok、CC、Codex，完全不用来回切 App，每次重新说背景，点击切换 Agent 就行。

模型选择、推理强度、权限控制，几乎做到了 1:1 复刻，跟用原版产品差不多。

![这是Enconvo工具内Claude Code的操作界面，页面顶部标注工具名称“Claude Code”，核心区域显示提示语“What can I help with?”，下方设置了对话输入栏，支持用户输入内容提问，输入栏旁可见模型选项“Opus 5.5”，还配有“中等”强度设置及发送按钮，界面另有“新结果”标识，提示2小时内生成内容，底部提示选择项目后可在对应文件夹中查看会话。](https://blog.qiaomu.ai/api/images/image/2026/11/996ef684dbd45236-asset-007.gif)

想想就觉得巴适，复杂任务让 Opus 5.5 规划，更难上 Fable 5.1，Computer Use 用 Codex，生视频用 Gemini 或 Grok build。

## 工欲善其事

想让 Agent 发挥出潜力，那必须要有插件、Skill、MCP，获取更多上下文数据。

![图片展示了Enconvo插件界面，说明为Enconvo添加 addCriterion图片展示的是Enconvo插件界面，说明为Enconvo添加新的工具、技能和连接。界面中显示已安装插件有Email、Google Calendar、Wavebox等，新上架插件有Cloudflare CLI、Obsidian、Tailscale等，Popular插件有Email、Google Calendar、Notion等。图片与上下文紧密相关，上下文提到想让Agent发挥潜力需有插件、Skill、MCP，此图直观呈现了Enconvo的插件功能，展示了其内置及可安装的插件种类，帮助理解其扩展能力。](https://blog.qiaomu.ai/api/images/image/2026/11/c36fc14f278cbc1a-asset-008.gif)

海外大量常用工具全有内置插件、MCP，也可以自己上传，或从 Github 安装。

## 触手可得

很多朋友电脑都会安装各种划词翻译工具，方便读外文。

所以，豆包等 AI 客户端都会支持划词功能，EnConvo 也不例外。

![图片展示的是Hugging Face平台上的一个数据集页面，名为“HuggingFace/ECLMREDDIT_comments”。页面上方有搜索栏及导航栏。下方是关于“REDDIT_comments”数据集的卡片，包含Dataset Summary、Supported Tasks、Dataset Structure、Data Splits、Dataset Creation等信息。其中Data Splits部分以列表形式呈现了50个特定的subreddit名称，如“tfhub”“explainlikeimfive”等。该图片与文档中介绍Hugging Face数据集的内容相关，直观呈现了数据集的相关信息。](https://blog.qiaomu.ai/api/images/image/2026/11/9163ee25973cc596-asset-009.gif)

说实话，我很讨厌这类 Popup 划词工具，装多了互相打架，但有时又真需要。

看 EnConvo 的设计就比较合理，专门有个减少弹出的设置，层层递进：

当前网页域名不弹 -> Chrome 不弹 -> 彻底关闭

有些朋友可能知道 Popclip 这个划词工具，感觉他们被 EnConvo 不小心偷家了。

EnConvo 的 PopBar 完全兼容 PopClip 插件，直接共享生态繁荣，哈哈哈。

> [https://www.popclip.app/extensions/](https://www.popclip.app/extensions/)

相比 Popclipr，我日常用 Raycast AI 这个工具比较多，逢人就安利。

EnConvo 也有类似功能，按快捷键 Option + Space（空格）就能换起快捷对话框，就能跟设定好的模型提问对话，还会给出建议添加的上下文。

![这张图展示了Enconvo工具的快捷对话框界面，顶部设有输入区域，可提示添加上下文，当前选中的建议上下文为红色框标注的“当前网页 Google Chrome”。界面右上方显示所用模型为Opus 5.5 · Medium，右侧还有添加上下文、推荐等功能选项，左侧罗列了rockfish、Translator、Screenshot OCR等不同功能选项，分别对应智能体、命令、知识库等分类，该工具支持通过快捷键唤起，还能支持屏幕涂鸦作为上下文交给AI对话。](https://blog.qiaomu.ai/api/images/image/2026/11/05a8d0afbef00ce6-asset-012.png)

屏幕涂鸦支持截图标注，作为上下文交给 AI 对话，连第三方截图工具都省了。

![图片展示了养木闪记的界面。上方有“养木闪记”及“Jot”标识，右上角有“下载”按钮。中间大字“念头一闪，已经记下”引人注目，下方介绍按快捷键可把想法、选中的文字、截图和文件等存入Obsidian今日日记或Markdown文件。界面下方有“下载Mac版”“下载Windows版”按钮，还展示了Type @ to browse commands等功能区域，以及“土地财”“地方政府不放让基础设”等分类内容。该图与上下文介绍的养木闪记功能相契合，直观呈现其操作界面和部分功能。](https://blog.qiaomu.ai/api/images/image/2026/11/b6a3db15c3160efe-asset-013.gif)

像 Raycast 一样，也支持很多高频小工具，比如 OCR 识别图片、截屏、听写、下载视频等等。

为了更方便，EnConvo 还支持灵动岛交互。

只需把鼠标移动到刘海屏位置，就会出现 AI 对话框和小工具入口。

![图片展示的是一个网页界面，上方有多个浏览器标签，其中“Enc”标签被选中。网页标题为“乔木闪记 Jot”，下方文字为“念头一闪，已经记下。”并说明按一下快捷键，可把想法、选中的文字、截图和文件，原样收进Obsidian今日日记，或任何Markdown文件夹。该图片与上下文紧密相关，是对EnConvo工具中“灵动岛交互”功能的直观呈现，即只需把鼠标移动到刘海屏位置，就会出现AI对话框和小工具入口，如图中所示的“Enc”标签。](https://blog.qiaomu.ai/api/images/image/2026/11/9803c7d5502504e0-asset-014.gif)

## 记忆系统

很多 Agent 产品的记忆系统设计都很不直观，你也不知道去哪里修改。

EnConvo 做的不错，不仅可以从聊天中自动学习记忆，还能从知识库、录音中学习检索。

每天也有“做梦”机制，整理记忆。

![这张图片展示了Enconvo工具的记忆系统界面，界面左侧是功能导航栏，包含记忆、知识库、快捷提问等多个选项。界面右侧核心为记忆功能区，上方标注了该智能体可调用的内容项，还有数字标识的统计数据，包括已存储的8条记忆、记忆条目总数27、练习次数1、关联内容1。界面还开启了「自动从聊天中学习」与「重复记忆」的功能开关，说明该工具可通过读取内容生成事实记忆并自动打标签，还能基于记忆进行问答，对应上下文里提到的主动添加、查看记忆及基于记忆问答的演示内容，界面呈现了该工具记忆系统的核心设置与运行状态。](https://blog.qiaomu.ai/api/images/image/2026/11/168ca28510d9de0f-asset-015.png)

还能主动添加记忆，随时查看，基于记忆问答，演示如下：

![图片展示的是EnConvo记忆系统界面。左侧为记忆分类导航栏，有位置、项目、页面和文件、保存者、只读、个人主页、标签、备份、随身清单等分类。右侧是记忆内容展示区，上方有“添加要记住的内容”输入框。下方记忆内容按时间顺序排列，如“向阳乔木工作方式”“向阳乔木做更多事，让更多人知道”等，每条记忆下方有“+”图标可添加备注，还有点赞、评论、分享等操作按钮。该图与文档中演示EnConvo记忆系统功能上下文对应，直观呈现其记忆内容展示样式。](https://blog.qiaomu.ai/api/images/image/2026/11/628a4f50083632e6-asset-016.gif)

让它读取我的官网，了解我存为记忆，所有信息都变成一条条事实记忆，自动打上标签。

![图片展示了EnConvo读取qiaomu.ai官网后，将信息存入记忆的界面。上方提示“读www.qiaomu.ai获取信息存到你的记忆中”，下方显示处理时间为33秒，有6条记忆被保存，用户身份为向阳乔木（joe），X账号@vista8等。还呈现了qiaomu.ai已存入记忆的6条记忆和1份整页存档，包括上线项目数量、GitHub Star数量、Next Token排名等信息。该图片与上文介绍EnConvo能主动添加记忆，随时查看，基于记忆问答的内容相呼应。](https://blog.qiaomu.ai/api/images/image/2026/11/ea8f25bd38a86ba8-asset-017.png)

## 办公效率

提到办公，那少不了开会，跨国团队不需要安装钉钉、飞书或其他会议工具。

EnConvo 直接就能开会，视频会议-> 立即开始

![这张图是Enconvo工具的视频会议功能界面，界面左侧导航栏的“视频会议”选项被标为1号，说明该功能是当前核心功能。界面右侧的核心操作按钮为“立即开始”，被标为2号，同时界面提示可粘贴链接或输入名称呼叫好友，还提供了日程安排、复制链接的相关选项。左侧最底部的“添加好友”选项被标为3号，体现该会议功能支持先添加好友再发起会议，也可通过分享链接让他人加入，契合文档中提到的Enconvo无需额外工具即可开启跨国团队会议的介绍。](https://blog.qiaomu.ai/api/images/image/2026/11/3b325fbeb9320e19-asset-018.png)

把链接发给别人就能一起开会。

![这张图片展示了EnConvo平台在线会议的等待界面，界面底部的红色按钮旁标注了“复制链接”字样，右下角弹窗同样显示“正在等待有人加入”，并提供了“复制邀请链接”的输入框，底部工具栏还带有麦克风、摄像头、字幕、共享等会议相关功能按钮。这个界面对应文档中提到的EnConvo可直接发起视频会议、把链接发给他人即可参会的内容，是该工具线上会议功能的实际操作界面。](https://blog.qiaomu.ai/api/images/image/2026/11/ee4e417fec231dfe-asset-019.png)

EnConvo 产品迭代很快，你如果你喜欢尝鲜，可打开内测版。

> 设置 - 通用 - 内测（开启内测版，每天都会更新）

今天更新了在线会议，可多语言实时同声传译，太方便了。

为测试同传，我随便打开了一个视频播放，能实时识别显示字幕。

![图片展示的是一个社交平台界面。左侧有主页、探索、待回复、通知等导航栏，下方还有Grok、Premium+、历史、个人资料、更多等选项，底部有“发帖”按钮。右侧显示用户“向阳乔木”发布的帖子，内容为对Kindle的评价及使用体验，配有Kindle设备的图片。该图片与文档中介绍的Enconvo记忆系统相关，可能是展示用户在该系统中分享的内容或相关讨论。](https://blog.qiaomu.ai/api/images/image/2026/11/8ee1f230611785f0-asset-020.png)

## 服务商支持

打开设置，最靠前的是各种服务商设置，几乎把所有服务商都涵盖了。

无论 AI 模型，文本转语音，图像生成，视频生成，OCR，网页搜索/抓取，全是行业最佳实践。

![图片展示了Enconvo记忆系统服务商设置界面。左侧为功能分类栏，有记忆系统、AI模型、文本转语音等选项，其中“图像生成”被选中。右侧是服务商设置区域，OpenAI、Google Gemini等服务商被列出，OpenAI被选中，其下方显示“OpenAI image generation and editing via Enconvo Cloud Plan. No OpenAI API key required.”，并有Model Name输入框，当前显示“GPT Image 2.5 Flare”。该图片与文档中介绍服务商支持的内容相关，直观呈现了服务商设置界面及部分服务商选项。](https://blog.qiaomu.ai/api/images/image/2026/11/88de975107892259-asset-021.gif)

如果懒得自己配，那就直接用官方订阅，如果有 API，也都可以填自己的用，还支持连接 ChatGPT 等订阅。

## 开发体验

试着用它开发了一些网页，体验和 Codex 一致，支持内嵌浏览器，支持生图，支持选择元素编辑。

做了个万有引力科普漫画。

![这张图展示了Enconvo工具的使用界面，左侧是项目的运行状态区域，上方有生成图文并漫的任务，进度显示为处理了5分37秒，当前执行的是“万有引力漫画”任务，可点击Open操作，还标注了本地模型的相关信息与内容结构，包括封面、正文等内容的生成说明，右下角可切换模型；右侧是生成的漫画内容，标题为“01 岛上的贵族”，配有1576-1601的时间标注，以及丹麦国王送给布拉赫珍珠的相关配图和文字说明，体现出该工具能完成AI相关的漫画创作任务，与文档中提到的Enconvo支持不同智能体调用、生成对应内容的描述相呼应。](https://blog.qiaomu.ai/api/images/image/2026/11/4f9547dabe7753cd-asset-023.gif)

对子 Agent 支持也不错，要求它调用不同智能体和模型，对比生成效果。

有意思的地方：每个项目都会给个看板，随时查看运行状态，哪些在进行，哪些要你确认。

![这是Enconvo工具的项目看板界面，界面左上角显示“rockfish”的项目，设有“聊天”“看板”两个选项卡，当前处于“看板”页面。看板按任务状态分为三个板块，其中“正在运行”板块标注“没有在运行的”，“等你确认”板块标注“没有等你确认的”，这两个板块被红色框重点标注；另有“完成”板块，显示1项已完成任务，内容为AI助手Codex的回应，包含问候说明身份的信息及可“询问内容”的入口。](https://blog.qiaomu.ai/api/images/image/2026/11/3dc4f2030b798934-asset-025.png)

开发过程中，灵动岛也会显示进展，让 AI Coding 更有掌控感。

## 移动开发

EnConvo 提供 iPhone 和 安卓客户端，可以用手机随时对话，也能控制电脑，随时随地给 Agent 安排任务。

![图片展示了EnConvo的连接设置界面。上方显示可从手机访问Mac，下方有“iPhone版Enconvo”和“Android版Enconvo”选项，分别有显示二维码、复制链接、打开TestFlight等操作按钮。已配对的手机为iPhone，可移除或配对另一部手机。还设有“终端”和“屏幕”开关，分别用于控制手机在Mac上打开Shell和查看Mac屏幕。该图与文档中介绍EnConvo提供iPhone和安卓客户端，可随时对话及控制电脑的内容相关。](https://blog.qiaomu.ai/api/images/image/2026/11/82c9803bc2901871-asset-026.png)

也支持即时通讯工具连接，不过主要是海外的流行 IM 绑定。

![图片展示了EnConvo中Discord即时通讯工具的连接设置界面。左侧有搜索框及Discord、Telegram两个选项。右侧是Discord的连接设置区域，包含“Enable Channel”开关、绑定Agent的下拉框、Bot Token输入框等。其中Bot Token输入框被红色框突出显示，下方有“检查连接”按钮。该图片与文档中介绍EnConvo支持即时通讯工具连接的内容相关，直观呈现了Discord连接设置的操作界面。](https://blog.qiaomu.ai/api/images/image/2026/11/6cbfb01d105e848b-asset-027.png)

## 个性化

Codex 的虚拟形象推出后，各家纷纷效仿，EnConvo 也有，还给模型加上了动作和语音口型...

![图片展示了EnConvo的虚拟形象下载界面。上方说明可下载到桌面上的智能体，有自然大模型同步选项。下方有“图库”“已下载”“OpenAvatar”等标签，当前选中“已下载”。右侧有搜索框和“+创建角色”按钮。下方展示了多个虚拟形象，如Duet、Quo、Mumble等，每个形象都有“内容”“智能体”“质量”等设置选项，部分形象下方有“可选下载”。该图片与上下文介绍的EnConvo个性化功能相关，展示了其虚拟形象下载和管理界面。](https://blog.qiaomu.ai/api/images/image/2026/11/2e974832fc713d34-asset-028.gif)

我原以为大可不必这样卷，直到我捏了个形象，然后发现 Avatar 可绑定不同智能体。

觉得还是有一定价值和可玩性。

![这张图片展示的是Enconvo工具的虚拟角色创建界面，核心是创建对应风格的虚拟形象，具体呈现了一只软萌的紫色毛绒小熊样式的新角色，界面左侧为角色实时预览区，下方设有“实时预览”“思考中”等状态选项及动作选择与播放按钮。界面右侧设有角色描述输入栏，明确该角色设定为“一只天天戴着毛线帽，总是犯困的抹茶拿铁毛绒玩偶”，还有脸部样式选择栏，当前选中“懒子”脸部样式，毛色可选区域当前选中紫色，右侧还有角色详情、偏好设置等功能选项，界面右上角带有“取消”和“保存角色”的操作按钮。](https://blog.qiaomu.ai/api/images/image/2026/11/10e179b0ec5d8e17-asset-029.gif)

除了 Agent 虚拟形象，还有专门的宠物，居然是两个系统，团队开发战斗力太旺盛了！

## 写在后面

别看介绍了这么多，还有大量功能没讲到。

比如语音转写/问答、知识库、密钥管理、本地模型等等…

一篇文章根本写不完。

高强度用一天，最大的感受是：EnConvo 不是一个 Agent，而是一个"AI 操作系统"。

截图、划词、启动器、灵动岛、邮箱、视频会议、各 AI Agent...

EnConvo 思路很简单：全收了，AllinOne。

且不是简单堆功能，ACP 接第三方 Agent、兼容 PopClip 插件生态，都是很聪明的做法。

不过缺点也很明显，功能太多，给普通用户压力有点大。

但瑕不掩瑜，小团队能把产品做到这种完成度，挺让人佩服的。

说下工具适合什么人：

订阅了多个 AI 工具，想统一入口

重度 Mac 用户，喜欢 Raycast、PopClip 这类效率工具

OPC 或远程协作小团队

如果你是，建议下载试试：

> [https://www.enconvo.com/](https://www.enconvo.com/)

Agent 卷到今天，本以为大家拼的是模型。

用完 EnConvo 才发现，模型差距越来越小，拼的其实是"谁离用户的工作流更近"。

EnConvo 的思路，没毛病！