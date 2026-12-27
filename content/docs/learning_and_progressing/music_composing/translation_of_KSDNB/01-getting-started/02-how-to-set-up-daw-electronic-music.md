---
title: "02. 如何为电子音乐配置 DAW"
weight: 2
---

> 原文：[How to Set Up a DAW for Electronic Music - Beginner Setup Guide - KAN Samples](https://kansamples.com/blogs/learn/how-to-set-up-daw-electronic-music)

> [!NOTE] 快速回答
> **如何为电子音乐设置 DAW：在 Windows 上安装 [ASIO 驱动](https://en.wikipedia.org/wiki/Audio_Stream_Input/Output)（Mac 用户会自动获得 Core Audio），将缓冲区设为 256 samples、采样率设为 44.1 kHz，创建一个项目文件夹并为 samples、presets 和 exports 建立子文件夹，并搭建一个已经路由好鼓、bass、synth 和 FX 轨道的模板工程。设置只需一小时，却能省下数百小时。**

正确设置电子音乐 DAW 与否，决定了你是花六个月和软件较劲，还是从第一天起就能用它写音乐。掉音、延迟、未保存的工程、因为插件移动而再也打不开的项目——只要花一小时正确设置，这些全都可以避免。本指南将逐步介绍如何把全新安装的 DAW 变成适用于 drum and bass 和 dubstep 的工作制作环境。

这些说明涵盖地下电子音乐制作人最常用的三款 DAW——[Ableton Live](https://www.ableton.com/en/live/)、[FL Studio](https://www.image-line.com/fl-studio/) 和 [Logic Pro](https://www.apple.com/uk/logic-pro/)。它们的原理相同，只是菜单路径不同。

## 音频接口基础——为什么你需要一个

音频接口是负责处理电脑音频输入和输出的设备。笔记本内置音频适合浏览网页，但不适合音乐制作。原因有三：

**延迟。**内置声卡在操作（按键、敲击打击垫）与声音输出之间的延迟太大。当存在 50ms 的间隔时，你无法踩准拍子演奏。合适的音频接口能把这一间隔降到 10ms 以下。

**音质。**音频接口的转换器比笔记本转换器好一个数量级。你能听到更多细节，做出更好的混音决策，bass 听起来才真的像 bass。

**合适的输出。**音频接口具有平衡 TRS 或 XLR 输出，可连接监听音箱。耳机插孔配有专用放大器，能以合适的音量驱动专业耳机。

你不需要花几百英镑。[Focusrite Scarlett Solo](https://focusrite.com/products/scarlett-solo)、[Audient iD4 MKII](https://www.audient.com/products/audio-interfaces/id4-mkii/) 和 [Native Instruments Komplete Audio 1](https://www.native-instruments.com/en/products/komplete/audio-interfaces/komplete-audio-1/) 都低于 £100，足以支撑多年的制作。买一次，用很久。

## 缓冲区大小、采样率与延迟详解

有三个设置决定你的 DAW 在系统层面的表现。设错了，DAW 会像坏了一样；设对了，你就会忘记它们的存在。

#### ▸ 最重要的三个系统音频设置

- **缓冲区大小**：系统一次处理多少音频。缓冲区越小 = 延迟越低，但 CPU 负担越重。缓冲区越大 = 延迟越高，但播放更流畅。一般制作设为 256 samples。录音或演奏实时 MIDI 时降到 128 或 64。混音大型工程需要稳定性时提高到 512 或 1024。
- **采样率**：你的 DAW 每秒处理多少个音频采样。44.1 kHz 是 CD 音质，也是电子音乐的标准。48 kHz 是视频的标准。更高的采样率（96 kHz、192 kHz）会让 CPU 负载翻倍或增至四倍，而在舞曲制作中听不出任何好处。设为 44.1 kHz 然后别动它。
- **位深度**：每个音频采样的精度。24-bit 是制作标准。16-bit 是最终导出质量。32-bit float 是 DAW 内部处理格式。将工程设为 24-bit，需要时以 16-bit 导出最终母带。
- **ASIO / Core Audio**：你的 DAW 用来与音频接口通信的驱动标准。Mac 用户内置[Core Audio](https://en.wikipedia.org/wiki/Core_Audio)——无需设置。Windows 用户需要为接口安装[ASIO 驱动](https://en.wikipedia.org/wiki/Audio_Stream_Input/Output)（通常随接口软件一起安装），或为内置声卡使用免费的[ASIO4ALL](https://www.asio4all.org/)。

> [!TIP]
> **实际延迟目标：**争取总往返延迟低于 10ms。大多数现代接口在 256-sample 缓冲区下，在性能不错的机器上能达到 6-8ms。如果你的 DAW 在此缓冲区大小下报告 20ms 以上，问题出在你的接口或驱动——而不是你的设置。

![制作人桌上的音频接口和笔记本电脑，准备开始新的 DAW 工程](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_02.jpg "一个正常工作的接口和正确的缓冲区设置，在它们不再跟你作对的那一刻就变得隐形了——而这正是关键所在。")

## 工程文件夹结构——设置一次，永久使用

新手制作人犯的最大错误就是把所有东西都存到桌面。六个月后，你会有 400 个未命名的工程、失效的采样引用、丢失的预设，而且根本找不到任何东西。解决这个问题只需五分钟。

创建一个顶层的音乐制作文件夹。在里面创建这些子文件夹：

#### ▸ 电子音乐制作的工作文件夹结构

{{% steps %}}

### 工程

所有 DAW 工程文件存放的地方。每首曲子一个文件夹。用日期和工作标题命名：*2026-04-15-bassline-experiment*。日期优先的命名方式会按时间顺序排列，方便找到最近的工作。

### 采样

所有采样包，按类型和来源整理。子文件夹：*Drums*、*Bass*、*FX*、*Vocals*、*Loops*。每个 KAN Samples 采样包都放在对应类别下以其名称命名的子文件夹中——绝不要把全部内容解压到一个文件夹里。

### 预设

你自己保存的合成器音色预设，按合成器和类别整理。为 Serum、Vital、Massive 分别建立子文件夹，再为修改过的原厂预设建一个。备份这些内容至关重要——丢失这个文件夹，你就失去了自己设计过的每一个声音。

### 导出

导出的曲目存放处。子文件夹包括*Demos*、*Masters*、*Stems*。永远不要导出到桌面或下载文件夹——这两个位置会定期被清空，你会丢失工作成果。

### 模板

预先搭建好、可直接启动的 DAW 工程。每个流派或工作流程一个模板——*DnB-starter*、*Dubstep-starter*、*Mixing-template*。后文会详细介绍。

### 参考曲目

已完成、经过专业混音的曲目，用来与自己的作品对比。从[Beatport](https://www.beatport.com/)或[Bandcamp](https://bandcamp.com/)购买或保存高质量的 WAV 或 FLAC 版本。在每个工程中加载参考曲目，是你能养成的最高效的混音习惯之一。

{{% /steps %}}

## Ableton Live 设置

[Ableton Live](https://www.ableton.com/en/live/)是 DnB 和 dubstep 制作人最常用的 DAW。设置很快。

打开**Preferences**（Cmd/Ctrl + ,）。在**Audio**下，将你的音频接口同时选为输入和输出设备，缓冲区设为 256 samples，采样率设为 44.1 kHz，并查看报告的延迟。在**File / Folder**下，将默认工程文件夹设为你创建的 Projects 文件夹。在**Library**下，将你的 Samples 文件夹添加为用户库位置，这样 Ableton 就能原生浏览它。在**Record / Warp / Launch**下，将*Create Analysis Files*设为关闭（节省磁盘空间），并将默认 warp 模式设为**Complex Pro**，以获得最佳的拉伸质量。

如果你有[Suite](https://www.ableton.com/en/live/compare-editions/)，请安装**Max for Live**——它能让你访问庞大的社区设备库。值得在第一天就完成。

## FL Studio 设置

[FL Studio](https://www.image-line.com/fl-studio/)是该流派中第二常用的 DAW，对于先做 hip-hop 或 trap、后来转向 dubstep 的制作人来说尤其强大。

打开**Options**>**Audio Settings**。选择你的 ASIO 驱动（Windows）或音频接口（Mac）。将缓冲区设为 256 samples。采样率设为 44.1 kHz。在**File Settings**下，将浏览器的额外搜索文件夹指向 Samples 文件夹。在**General Settings**下，启用*Auto save*——FL 会崩溃，你肯定不想丢失两小时的工作。

FL 左侧的**Browser**是你常驻的地方。把你的 Samples 文件夹添加进去。右键点击浏览器中的任意文件夹，将其标记为收藏以便快速访问。这比每次想要一个 kick 时都去翻菜单要快。

## Logic Pro 设置

[Logic Pro](https://www.apple.com/uk/logic-pro/)仅支持 Mac，是三款中最便宜的，一次性 £200。它拥有最丰富的原厂音色库和最强的音频编辑工具。

打开 **Logic Pro** > **Settings** > **Audio**。选择你的音频接口。将 I/O 缓冲区设为 256。采样率设为 44.1 kHz。在 **Project Settings** > **General** 下，将默认工程保存位置设为你的 Projects 文件夹。在 **Loops** 下，将你的采样文件夹拖入 **Loops Browser**，以便原生浏览。

一个 Logic 专属技巧：在录音或演奏实时 MIDI 时启用 **Low Latency Mode**（工具栏中的一个按钮）。它会临时绕过 lookahead limiter 等高延迟插件，让你的监听感觉更紧凑。

## Windows 用户的 ASIO 驱动

本节仅适用于 Windows 用户。Mac 用户请跳过。

Windows 音频默认通过操作系统的音频混音器运行，这会带来显著的延迟。[ASIO](https://en.wikipedia.org/wiki/Audio_Stream_Input/Output)（Audio Stream Input/Output）是一种驱动标准，它绕过操作系统混音器，直接与你的音频接口通信，从而大幅降低延迟。

如果你有正规的音频接口，它的 ASIO 驱动已包含在安装程序中。[Focusrite](https://focusrite.com/)、[Audient](https://www.audient.com/)、[PreSonus](https://www.presonus.com/)、[Native Instruments](https://www.native-instruments.com/)——它们都会在软件包中附带 ASIO 驱动。安装接口软件后，ASIO 驱动就会出现在你 DAW 的音频设置中。

如果你目前使用的是内置声卡（长期来看不推荐），请安装 [ASIO4ALL](https://www.asio4all.org/)。它免费，可为任何 Windows 音频硬件提供类似 ASIO 的行为。它不如专用接口驱动好，但能用。

> [!WARNING]
> **多个 ASIO 驱动会冲突。**不要将 ASIO4ALL 与你的接口官方驱动同时安装——它们会争夺控制权并产生奇怪的掉音。二者选其一使用。

## 如何为电子音乐设置 DAW——构建你的第一个模板

模板工程是一个预先构建好的项目，打开时通道、路由、基础插件和参考曲目都已设置好。你不必每次都从空白开始，而是从一个可用的环境开始。

你的第一个模板不需要很复杂。必备要素：

#### ▸ 一个实用的起始模板应包含什么

{{% steps %}}

### 预先命名的轨道分组

创建标记为 *Drums*、*Bass*、*Synths*、*FX*、*Vocals*、*Reference* 的分组。每个分组都是空的，但已准备好接收轨道。仅这一步就能避免“第 14 通道上是什么？”这种毁掉混音的问题。

### 主总线处理链

在主总线上放置一条基础母带处理链：温和的压缩、宽频 EQ、一个 limiter（上限设为 -1dB，确保不削波）。制作时将其旁通；当你想听听混音与成品曲目相比进展如何时，再启用它。

### 参考曲目已加载并静音

把你目标曲风的一首成品曲目拖入 Reference 组。将其静音。当你需要把自己的混音与成品参考进行对比时，取消静音几秒钟。这是你能养成的最有效的混音习惯。

### 速度与拍号已设置

预设速度：DnB 模板为 174 BPM，dubstep 模板为 140 BPM。拍号为 4/4。每 16 小节放置一个定位标记，标注为*Intro / Build / Drop / Breakdown*，作为编曲引导。

### 保存为模板

在 Ableton 中：**File > Save Live Set as Default Set**，或保存到 User Library。在 FL 中：**File > Save as Template**。在 Logic 中：**File > Save as Template**。从现在起，新建工程时会自动加载你的模板。

{{% /steps %}}

关于模板设计的深入讲解，以及最高产的制作人是如何组织工程结构的，请参阅专门指南[构建可加速工作流程的 DAW 模板](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/08-workflow-daw-tips/04-daw-template-music-production/)。

## 首先安装什么——DAW 之外

仅靠 DAW 不足以制作 DnB 或 dubstep。有一小份额外软件清单，每位制作人最终都会装上——安装这些，你就拥有了一套可用的入门配置。

- **一款功能强大的合成器**：DAW 自带的合成器能覆盖基础需求，但一款旗舰级软合成器能打开一切可能。[Xfer Serum](https://xferrecords.com/products/serum-2)是行业标准——约 150 英镑。[Vital](https://vital.audio/)是免费替代品，能力上确实接近 Serum。第一天就安装其中一款。
- **优质 EQ 与压缩**：自带插件起步完全够用。升级时，[FabFilter Pro-Q](https://www.fabfilter.com/products/pro-q-3-equalizer-plug-in)是全行业公认的黄金标准 EQ，[FabFilter Pro-C 2](https://www.fabfilter.com/products/pro-c-2-compressor-plug-in)是标准压缩器。免费选项：[TDR Nova](https://www.tokyodawn.net/tdr-nova/)，用于 EQ 和动态处理。
- **一款混响插件**：自带混响差异极大。[ValhallaDSP](https://valhalladsp.com/)的混响（ValhallaVintageVerb 和 ValhallaRoom）是舞曲的标准配置——每款 40-50 英镑，在 DnB 和 dubstep 曲目中的使用量超过任何其他混响。免费替代品：[ValhallaSupermassive](https://valhalladsp.com/shop/reverb/valhalla-supermassive/)。
- **一个你喜欢的采样包**：自带音色库的声音比较基础。一个适合你目标曲风的优质采样包，能让你在第一次制作的第一分钟内就获得可用的鼓击、bass loop 和 FX 音效——这样你就能专注于创作，而不是寻找声音。[KAN Samples 采样包](https://kansamples.com/collections/products)专为 DnB 和 dubstep 打造。

关于值得安装的插件的完整解析，请参阅专门指南[每位 DnB 和 UK dubstep 制作人都需要的必备插件](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/01-getting-started/04-essential-plugins-dnb-dubstep-producers/)。

![一个制作人的工作站，配有监听音箱、MIDI 控制器和一个打开的 DAW 工程](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_03.jpg "一旦设置调校到位，桌面就消失了，剩下的只有时间线上的那首曲子。")

## 常见设置错误

> [!WARNING]
> **制作时缓冲区设置过低。**制作时以 64 采样运行，一旦加载超过几个插件，就会不断出现掉音和音频故障。64 用于录音。256 用于制作。根据你正在做的事情进行调整。

> [!WARNING]
> **保存工程时采样散落在随机位置。**如果你从 Downloads 文件夹加载一个采样到工程中，之后又移动或删除了该采样，工程打开时引用就会失效。关闭前务必把采样复制到工程文件夹，或使用 DAW 的“收集全部并保存”功能。

> [!WARNING]
> **用笔记本扬声器混音。**低频在笔记本扬声器上是听不见的。万不得已时可以用它们制作，但基于笔记本扬声器做出的混音决策在其他任何地方都会表现得很糟。要么买监听音箱（入门级的[ADAM T5V](https://www.adam-audio.com/en/t-series/t5v/)每对 200 英镑，非常出色），要么使用合适的录音室耳机（130 英镑的[Beyerdynamic DT 770 Pro](https://www.beyerdynamic.com/dt-770-pro.html)是行业标准）。

> [!WARNING]
> **没有备份策略。**外置硬盘会坏。笔记本会被偷。云同步能同时解决这两个问题。设置[Dropbox](https://www.dropbox.com/)或[Backblaze](https://www.backblaze.com/)，自动备份你的 Projects、Presets 和 Templates 文件夹。第一天就这么做。当出问题时，你会感谢自己。

## 要点总结

#### ▸ 本指南中需要记住的内容

1. 买一个合适的音频接口。Focusrite Scarlett Solo 或 Audient iD4 MKII 不到 100 英镑，能用好几年。
2. 缓冲区大小 256，采样率 44.1 kHz，位深 24-bit。这三项设置覆盖了 90% 的制作场景。
3. Windows 用户需要 ASIO 驱动。Mac 用户内置 Core Audio——无需配置。
4. 文件夹结构只建一次，工程受益一辈子。Projects、Samples、Presets、Exports、Templates、Reference Tracks。
5. 为每种曲风建立一个起始模板。预先命名的分组、母带链、已加载并静音的参考曲目、设定好的速度、就位的定位标记。
6. 一个合成器（Serum 或免费的 Vital）、一个 EQ、一个压缩器、一个混响、一个优质采样包。这些就足以制作出成品曲目。
7. 把作品备份到云端。外置硬盘会坏。云同步是便宜的保险。

## 开始创作前先把声音加载好

在设置好 DAW 之后，真正开始做音乐最快的方法就是准备好可以拖放使用的专业音色。在你学习声音设计的同时，采样包能让你完全跳过寻找素材的问题，专注于创作、编曲和混音。

> [!TIP]
> **KAN Samples 的定位：**[KAN Samples 采样包](https://kansamples.com/collections/products)可以直接放进你的 Samples 文件夹，并适用于任何 DAW。把它们加载到你的模板中，几分钟内就能开始做音乐——在寻找音色时无需进行音色编程。

## 继续学习

> [!TIP] 相关指南
> - [DnB 与 Dubstep 入门指南 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/01-getting-started/01-beginners-guide-dnb-dubstep/)
> - [Ableton vs FL Studio vs Logic →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/01-getting-started/03-ableton-vs-fl-studio-vs-logic-dnb-dubstep/)
> - [必备插件 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/01-getting-started/04-essential-plugins-dnb-dubstep-producers/)
> - [工作流程中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/08-workflow-daw-tips/01-producer-workflow-tips/)
> - [DAW 模板 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/08-workflow-daw-tips/04-daw-template-music-production/)

> [!IMPORTANT] 可直接放入你首次制作会话的音色
>
> KAN Samples 采样包组织有序、免版税且不依赖特定 DAW——一次下载，你的新模板会话中就有可用的专业 DnB 和 dubstep 音色。
>
> [浏览 KAN 采样包 →](https://kansamples.com/collections/products)
