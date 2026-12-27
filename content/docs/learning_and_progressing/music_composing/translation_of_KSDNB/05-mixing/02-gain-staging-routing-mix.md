---
title: "02. 增益分级、路由与总线"
weight: 2
---

> 原文：[Gain Staging, Routing and Busses - Mix Structure Guide - KAN Samples](https://kansamples.com/blogs/learn/gain-staging-routing-mix)

> [!NOTE] 快速回答
> **DAW 混音中的增益分级与路由是指将通道输入电平设置为峰值约 -18 dBFS，并将轨道组织到总线（鼓总线、贝斯总线、合成器总线）中，让各组一起处理，而不是逐通道处理。通过推子后发送（post-fader send）使用辅助返回（aux return）来共享混响和延迟。在混音总线上至少留出 6 dB 的余量供母带处理使用，并把激进的响度处理留到母带阶段。把这个基础做对，之后每一个混音决策都会顺应结构，而不是与之对抗。**

DAW 混音中的增益分级与路由是其他一切所依托的基础。把它们做对，之后每一个决策——EQ、压缩、侧链、混响——都会顺应结构，而不是与之对抗。把它们做错，你就会在整个混音过程中与错误的起点作斗争。

本指南涵盖完整的混音结构工作流程：如何正确设置电平、如何将通道组织到总线中、如何为共享效果设置辅助返回，以及如何让混音总线保持适合母带处理的正确状态。

## DAW 混音中的增益分级与路由究竟意味着什么

[增益分级](https://en.wikipedia.org/wiki/Gain_staging)是指在信号链的每个阶段管理音频电平的做法。其目标是从音源到主输出保持一致、健康的电平，使链中的每个插件和处理器都能接收到其设计工作电平的音频。

数字音频的参考电平是**-18 dBFS**（相对于满刻度的分贝）。这大致相当于模拟 0 VU 在数字域中的对应位置，大多数插件在设计时都假定这是典型的峰值电平。在更高电平（更接近 0 dBFS）下混音意味着插件的行为会与设计者的预期不同，失真会更早出现，而且不会给母带处理留下任何余量。

#### ▸ 标准电平参考点

| 项目 | 内容 |
| --- | --- |
| 0 dBFS | 数字电平的最大值。超过此值就会削波。在混音的任何阶段都不应达到。 |
| -6 dBFS | 已完成母带处理的曲目的典型峰值电平。在母带处理前至少留出 6 dB 的余量。 |
| -18 dBFS | 标准混音参考电平。每个通道的峰值都应在此电平附近。大多数插件都以这一电平作为假定标称电平来设计。 |
| -24 dBFS | 常见的专业混音参考电平（尤其在广播领域）。比 -18 更安静；两者都可行。关键在于一致性，而不是具体数值。 |

## 正确设置输入电平

任何工程中的第一个混音步骤：设置每个通道的电平，使其峰值稳定在 -18 dBFS 左右。

#### ▸ 电平设置工作流程

{{% steps %}}

### 播放曲目中最响的段落

Drop 或 breakdown 的峰值——即所有通道中电平最高的那一段。这是峰值电平最有可能超过 -18 dBFS 的地方。

### 依次独奏每个通道

一次只听一个通道。播放时观察它的电平表。记下它在哪里达到峰值。

### 调整输入增益至 -18 dBFS 峰值

使用通道的输入增益（或在信号链开头放一个 Utility/Gain 插件）将峰值调到约 -18 dBFS。不要为此使用通道推子——暂时把推子保持在 0 dB。

### 对每个通道重复此操作

每一个鼓、每一个贝斯、每一个合成器、每一个 FX 通道。每个通道在独奏时峰值都稳定在约 -18 dBFS。

### 把所有内容一起播放

取消所有静音。现在完整混音自然应该峰值在约 -6 到 -3 dBFS，因为多个 -18 dBFS 的信号源会叠加在一起。你在主输出上还有约 3-6 dB 的余量，为之后的母带处理留出了充足空间。

{{% /steps %}}

> [!TIP]
> **为什么基于推子的增益分级是错误的：**把通道推子拉低来管理电平是大多数初学者会做的事。这适用于一次性的电平调整，但当你开始做自动化、发送到总线或路由到辅助返回时就会失效。用输入增益或 Gain 插件来设定电平；推子只用于混音平衡。

## 推子前与推子后发送

发送会把通道信号的副本路由到另一个目的地——通常是用于混响或延迟的辅助返回总线。发送可以配置为**推子前**（在通道推子之前取信号）或**推子后**（在推子之后取信号）。

**推子后发送**是默认设置，也是 95% 的情况下你想要的。当你调整通道推子时，发送电平会按比例变化——干声变小时，湿声（混响后的）信号也会变小。混响量相对于干声保持一致。

**推子前发送**用于你希望发送电平不受推子影响而保持恒定的情况。常见用例：人声，即使你在某个段落把人生推子拉低，也想要持续不断的混响铺底。在 DnB 和 dubstep 中不太常见，但值得知道它的存在。

## 用于混响和延迟的辅助返回总线

混音中处理混响和延迟的专业做法是使用**辅助返回总线**，而不是把混响插件放在各个通道上。

工作流程：创建一个音频轨道并设为返回/辅助总线。在这个总线上插入你的混响插件。将混响设为 100% 湿声。现在任何通道都可以通过发送旋钮把一部分信号发送到这个总线，旋钮控制该通道获得多少混响。一个混响插件，多个通道以不同量使用它。

![一位制作人在混音工作站上路由发送和返回](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_43.jpg "用于共享混响和延迟的辅助返回总线，是连贯混音与散乱混音之间的结构性差异。")

#### ▸ 为什么辅助返回优于逐通道混响

- **CPU 效率**：一个混响插件占用的 CPU 比在十个通道上各放一份相同混响要少。总线混响让你可以让十个通道都以不同的发送量使用同一个混响。
- **统一的空间感**：多个通道共享同一个混响，听起来就像它们存在于同一个空间里。这是让混音听起来连贯而非零散的最简单方法之一。
- **更轻松的混音平衡**：调整某个通道混响的干湿平衡，只需拧一个发送旋钮——而不用打开插件窗口。精修混音时快得多。
- **总线级处理**：你可以把整个混响返回当作一个信号来进行 EQ、压缩和处理。常见技巧：在 200 Hz 处对混响返回做高通，以防止低频段的混响堆积。详见[混响与延迟指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/08-reverb-delay-mixing-dnb/)。

## 鼓总线、贝斯总线、合成器总线分组

对于任何超过 10-15 个通道的工程，把轨道组织进**总线**（根据你的 DAW，也叫编组、分轨或 VCA）是必不可少的。DnB 和 dubstep 工程的标准分组方式：

**鼓总线：**所有 kick、snare、hi-hat、打击乐和鼓循环通道。用胶水压缩、轻度 EQ 和总线饱和把整套鼓一起处理。这是任何电子混音中最重要的总线。

**贝斯总线：**sub bass、中频贝斯、特色贝斯层、贝斯 FX。把整个贝斯部分一起处理。通常包含由 kick 触发的编组侧链压缩。

**合成器总线：**所有中频合成器、主音、氛围内容。把合成器内容作为一个整体处理以获得连贯性。

**FX 总线：**risers、impacts、过渡音效、点缀音效。通常较少做编组处理——这些通常是需要突出的独立元素。

**人声总线：**如果你有人声，把它们编组。人声处理链（去齿音、压缩、EQ、饱和）在总线层面往往比逐轨处理效果更好。

在 Ableton 中，总线是[编组轨道](https://www.ableton.com/en/manual/managing-tracks/#group-tracks)。在 FL Studio 中，它们是[混音器路由目标](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/mixer_routing.htm)。在 Logic 中，它们是[轨道堆栈](https://support.apple.com/en-gb/guide/logicpro/lgce72797d83/mac)或[辅助发送目标](https://support.apple.com/en-gb/guide/logicpro/lgce72797d83/mac)。具体机制不同，但概念完全相同。

## 并行处理链

并行处理是指把信号的副本送入激进的处理，然后把处理后的副本与原始（干）信号一起混回。干信号保留音色特征和清晰度；湿信号添加处理后的元素。两者结合能带来比直接应用同一插件链更激进的处理效果。

最常见的并行处理技术：**鼓组上的并行压缩**。将鼓组总线发送到一条并行返回轨。对并行返回轨进行激进压缩（10:1 压缩比、快启动、快释放、大幅增益衰减）。将并行返回轨以大约 -10 到 -6 dB 混回。现在鼓组听起来更宏大、更具侵略性，同时保留了原有的瞬态。

在[压缩指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/05-compression-explained-music-production/)中有深入讲解。

## 混音总线——该放什么，该避免什么

**混音总线**（有时称为主总线或立体声总线）是进入主输出前的最后一站。你在这里放置的内容会影响整个混音。

### 混音总线上应该放什么

**轻度胶水压缩。**一个温和的 2:1 压缩比压缩器，慢启动（30-50ms）和慢释放（自动释放或 100ms 以上），实现 1-3 dB 的增益衰减。这能让混音中的各个元素凝聚在一起，而不会压扁动态。经典插件选择：[FabFilter Pro-C 2](https://www.fabfilter.com/products/pro-c-2-compressor-plug-in)的 master 模式、[Ableton 的 Glue Compressor](https://www.ableton.com/en/manual/live-audio-effect-reference/#glue-compressor)，或任何 SSL 总线压缩器模拟。

**微妙的饱和或磁带模拟。**轻微的谐波内容能增加凝聚力。[FabFilter Saturn 2](https://www.fabfilter.com/products/saturn-2-distortion-saturation-plug-in)、[Softube Tape](https://www.softube.com/tape) 或 [Wavesfactory Cassette](https://wavesfactory.com/audio-plugins/cassette/) 都可以。保持微妙。

**大范围 EQ。**对整个混音进行温和调整——轻微提升高频搁架以增加光泽，在 25 Hz 处轻微高通以去除听不见的低频隆隆声。这个阶段不做外科手术式的削减。

**一个安全限制器**，天花板设为 -1 dB。这能捕捉任何失控的峰值并防止削波。应该只在最响的瞬态上触发，偶尔可能有 1 dB 的增益衰减。它不是响度工具——只是安全保障。

### 混音总线上不应该放什么

**为了响度而进行的激进限制。**把这个留到母带阶段。在还在混音时就在混音总线上推响度，意味着你听不到混音的真实动态。

**重度压缩。**混音总线上任何超过 3 dB 的增益衰减都会压扁动态。把激进压缩留给你有精确控制的单个通道和总线。

**用来“修复”问题的 EQ。**如果你的混音需要在混音总线上于 250 Hz 处做 EQ 削减来修复浑浊感，真正的问题在单个通道上——找出是哪个通道产生了浑浊感，并在那里做 EQ。

**立体声展宽器。**混音总线展宽器常常引入相位问题，破坏单声道兼容性。宽度应该通过声像和立体声合成在通道层面创建，而不是在混音总线上。

> [!TIP]
> **混音总线规则：**如果你无法用一句话描述混音总线上每个插件的作用，就把它拿掉。混音总线处理应该是有意为之且极简的。三个插件足够了；五个就太多了。

## 为母带处理预留余量

你交给母带处理（无论是自己处理还是交给母带工程师）的混音，在母带总线上应至少留出 6 dB 的余量。这意味着你的混音峰值大约在 -6 dBFS，而不是 -1 或 0 dBFS。

原因在于：母带处理需要空间来工作。对一个峰值已经达到 -1 dBFS 的混音再添加限制、压缩、EQ 和饱和，就没有任何处理空间了——一切都会立刻削波。母带工程师必须先衰减输入，这是本应在混音阶段完成的无效工作。

保持余量最简单的方法：在会话开始时把主推子设为 -6 dB。你的混音默认峰值就在 -6 dBFS。当你为母带处理导出时，余量已经内置好了。

![录音室监听音箱和电平表显示器在混音过程中显示电平](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_44.jpg "在母带总线上留出 6 dB 余量，正是让母带处理有空间工作、而无需工程师先做衰减的原因。")

## VU 表与峰值表

两种计量标准测量的是不同的东西：

**峰值表**显示音频的最大瞬时电平。所有 DAW 通道默认都采用这种标准。适合捕捉削波和查看瞬态峰值。大多数 DAW 通道电平表都是峰值表。

**[VU 表](https://en.wikipedia.org/wiki/VU_meter)**（音量单位）以刻意放慢的响应时间显示音频的平均响度。其设计目的是近似人类对响度的感知。适合在各通道间设置一致的感知电平，以及进行传统的增益分级。

对于混音，峰值表是 DAW 默认提供的。VU 表需要插件（Klanghelm VUMT、Waves VU Meter）或外部电平表。许多专业混音师两者都用——峰值表用于捕捉削波，VU 表用于设置一致的电平。

现代替代方案：[LUFS 计量](https://en.wikipedia.org/wiki/LUFS)（在母带处理支柱中介绍）提供比 VU 更准确的感知响度测量。[Youlean Loudness Meter](https://www.youlean.co/youlean-loudness-meter/) 等插件可同时显示 LUFS、峰值和动态范围。

## 从零开始创建会话模板

应用本指南所有内容最快的方法，是构建一次起始模板，并在每首曲目中重复使用。设置时间：约一小时。在你余下的制作生涯中节省的时间：数百小时。

#### ▸ 构建一个可直接混音的起始模板

{{% steps %}}

### 创建预先命名的分组总线

Drums、Bass、Synths、FX、Vocals、Reference。每个都是空的，但已准备好接收轨道。为每个总线进行颜色编码，以便视觉清晰。

### 设置 Aux Return 总线

一个用于短混响（snare/打击乐），一个用于长混响（氛围内容），一个用于速度同步的 delay。每个 return 的混响/delay 插件都设为 100% wet，随时可用于 send。

### 配置 Mix Bus

轻度 glue compressor（2:1，慢 attack，慢 release，1-2 dB 增益衰减）。细微的磁带饱和。安全 limiter 设在 -1 dB ceiling。默认旁通；混音时启用。

### 将 Master Fader 降至 -6 dB

为母带处理内置 headroom。你的混音自然峰值在 -6 dBFS，无需刻意考虑。

### 加载一条静音的 Reference 曲目

在 Reference 总线中单独放一条或两条目标风格的专业曲目。默认静音。偶尔取消静音以对比你的混音。

### 保存为模板

Ableton：将 Live Set 保存为 Default Set。FL Studio：File > Save as Template。Logic：File > Save as Template。每个新工程启动时，你的混音就绪结构都已就位。

{{% /steps %}}

## 常见的增益分级与路由错误

> [!WARNING]
> **以 0 dBFS 峰值电平混音。**最常见的错误。通道峰值达到或接近 0 dBFS 意味着插件会失真、母带处理没有 headroom，混音听起来刺耳。将每个通道的增益分级到 -18 dBFS 峰值。

> [!WARNING]
> **用通道 fader 调整输入增益。**Fader 用于混音平衡。输入增益（或 Utility/Gain 插件）用于设定电平。把两者搞混会导致电平自动化变得混乱，总线电平表现异常。

> [!WARNING]
> **每个通道单独使用混响插件。**十个通道上放十个混响插件会消耗你本不需要的 CPU，并造成分散的空间感。一个总线混响让所有十个通道发送过去，既统一又节省 CPU。

> [!WARNING]
> **混音时在 mix bus 上使用 limiter。**mix bus 上的 limiter 会掩盖混音的真实动态。把激进的 limiting 留到母带阶段。设在 -1 dB 的安全 limiter 没问题；响度 limiter 不行。

> [!WARNING]
> **没有总线分组。**30 个通道直接路由到 master 的工程难以管理。将通道分成 4-6 个总线。这是混音复杂工程时最大的工作流程升级。

## 要点总结

#### ▸ 本指南需要记住的内容

1. 将每个通道增益分级到峰值约 -18 dBFS。这是一切的基础。
2. 用输入增益（或 Gain 插件）设定电平。通道 fader 仅用于混音平衡。
3. 将通道分组到总线——drum bus、bass bus、synth bus、FX bus、vocal bus。整组一起处理。
4. 使用 aux return 总线处理混响和 delay。多个通道通过 send 旋钮共享一个效果。节省 CPU 并创造统一的空间感。
5. Mix bus 使用轻度 glue compression（1-3 dB）、细微饱和、大范围 EQ，以及设在 -1 dB 的安全 limiter。仅此而已。
6. 为母带处理预留 6 dB 的余量。将主推子拉到 -6 dB 以自动强制执行这一点。
7. 创建一个已预先配置好上述所有内容的起始模板。将其保存为默认模板。这样每个新工程启动时都已准备好混音。
8. 峰值计量可捕捉削波；VU 和 LUFS 计量则显示感知响度。默认使用峰值计量；需要时再添加 VU/LUFS 插件。

## 已完成增益分级的采样素材

制作规范的采样包能减少你在每个工程开始时必须做的增益分级工作。电平已经一致且健康的采样可以直接放入模板，无需逐个调整增益。

> [!TIP]
> **KAN Samples 的定位：**[KAN Samples 采样包](https://kansamples.com/collections/products)在源头就保持一致的增益分级——每个 kick、snare 和 bass loop 在加载时都处于可预测的电平。将它们放入模板，路由到相应的总线，从干净的起点开始混音。

## 继续混音支柱

> [!TIP] 本支柱的下一项
> - [混音中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/01-mixing-dnb-dubstep/)
> - [EQ 基础 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/03-eq-fundamentals-music-production/)
> - [压缩详解 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/05-compression-explained-music-production/)
> - [DAW 设置 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/01-getting-started/02-how-to-set-up-daw-electronic-music/)
> - [母带处理中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/01-mastering-dnb-dubstep/)

> [!IMPORTANT] 增益分级一致的采样素材
>
> KAN Samples 采样包以一致、可预测的电平制作——因此当你将它们放入混音模板时，它们能干净地就位，无需逐个采样调整增益。
>
> [浏览 KAN 采样包 →](https://kansamples.com/collections/products)
