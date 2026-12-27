---
title: "06. 侧链压缩指南"
weight: 6
---

> 原文：[Sidechain Compression Guide - Pumping and Separation - KAN Samples](https://kansamples.com/blogs/learn/sidechain-compression-guide)

> [!NOTE] 快速回答
> **如何对音乐制作轨道进行侧链压缩：将 kick 鼓路由到贝斯通道上压缩器的侧链输入，这样每当 kick 敲击时，贝斯就会短暂地让出空间。对于 DnB 和 dubstep，使用紧凑、透明的设置——快速 attack（1-5ms）、快速 release（50-100ms）、3-6 dB 的增益衰减。对于 house 风格的抽吸效果，使用慢速 attack、慢速 release 和 6-10 dB 的衰减。将侧链低通滤波到 200 Hz，这样压缩器只会响应 kick 的基频冲击，而不是它的敲击声。**

懂得如何对音乐制作轨道进行侧链压缩，是电子音乐中最具代表性的混音技术之一。用得好，它能解决困扰 DnB 和 dubstep 混音的 kick 与贝斯冲突问题——创造出干净、有力的低频，让 kick 和贝斯共存而不互相打架。用得不好，它要么产生明显且不想要的抽吸效果，要么完全听不出任何效果。

本指南深入讲解侧链压缩。包括经典的 kick 到贝斯设置、决定抽吸感与透明度的参数、用于更精准结果的频率滤波侧链、基于 LFO 的替代方案，以及 Ableton、FL Studio 和 Logic 中针对 DAW 的路由方法。

## 侧链到底是什么

普通压缩器响应的是其自身通道的音频电平——你听到的音频同时也是压缩器分析用于触发的音频。[侧链压缩](https://en.wikipedia.org/wiki/Dynamic_range_compression#Side-chaining)将这两者分开：你听到的音频来自一个通道，但触发压缩器的音频来自另一个通道。

压缩器的“侧链输入”是一个独立的音频输入，用于控制压缩器的行为。将 kick 鼓信号路由到贝斯通道上压缩器的侧链输入，那么每当 kick 敲击时，贝斯通道就会被压缩——尽管贝斯才是实际被压缩的音频。

这种将“什么触发”与“什么被压缩”解耦的做法，正是侧链压缩在电子音乐混音中如此强大的原因。

## 如何对音乐制作中的贝斯到 kick 进行侧链压缩

DnB 和 dubstep 混音中最常见的侧链设置：**kick 鼓触发贝斯上的压缩**。每次 kick 敲击时，贝斯都会短暂地让出空间。kick 干净利落地穿透出来；当 kick 释放时，贝斯恢复到满电平。

这之所以重要：kick 和贝斯都位于 30-150 Hz 频段。没有侧链时，贝斯往往会掩盖 kick 的瞬态冲击。有了侧链，贝斯会在每次 kick 敲击时让路，让 kick 在需要主导低频的精确时刻占据低频。

#### ▸ 设置基础的 kick 到贝斯侧链

{{% steps %}}

### 在贝斯通道上插入一个压缩器

在你的贝斯通道（或贝斯总线）上，插入一个支持侧链输入的压缩器。大多数现代压缩器都支持——在压缩器界面中寻找“sidechain”、“external”或“ext”选项。

### 将 Kick 路由到侧链输入

特定 DAW 的路由方式（下文会介绍）。贝斯通道上的压缩器现在响应的是 kick 的音频电平，而不是贝斯自身的音频电平。

### 设置阈值以获得可听见的闪避

调整阈值，使压缩器在每次 kick 击打时降低 3-6 dB 的增益。你应该能看到增益衰减表在每次 kick 时都有响应。

### 设置启动和释放以获得紧凑感

快速启动（1-5ms）以实现即时响应。快速释放（50-100ms）以实现紧凑恢复。贝斯应在每次 kick 时短暂闪避，并在下一次 kick 之前恢复到满电平。

### 开启与关闭进行 A/B 对比

旁通侧链压缩器。聆听 kick 与贝斯之间的关系。启用侧链。此时 kick 应该能更干净地穿透出来。贝斯仍应感觉饱满且存在感强，只是在每次 kick 击打时有短暂、透明的闪避。

{{% /steps %}}

## 启动和释放：抽吸感与透明度

这些参数区分了 DnB 和 dubstep 的侧链与 house 音乐中更明显的“抽吸”侧链。

### 紧凑、透明的侧链

DnB 和 dubstep 的做法。贝斯短暂闪避并迅速恢复到满电平。这种效果基本听不出是“闪避”——只是感觉 kick 更清晰、更有冲击力。

设置：**快速启动（1-5ms）、快速释放（50-100ms）、3-6 dB 增益衰减**。贝斯会在下一次 kick 之前很早就恢复到满电平，使贝斯在 kick 之间基本保持完整。

### 松散、抽吸感的侧链

house 和 progressive 电子音乐的做法。贝斯在每次 kick 时都能明显听出闪避，且恢复足够缓慢，以至于你能听到贝斯在 kick 之间“呼吸”着回到混音中。

设置：**慢速启动（10-30ms）、慢速释放（200-400ms）、6-10 dB 增益衰减**。较长的释放时间营造出 Daft Punk、deadmau5 以及许多 EDM 制作人曲目中标志性的“抽吸”效果。

### 如何选择

对于 DnB 和 dubstep，紧凑透明的侧链是默认选择。听众不应有意识地注意到侧链——他们只会感知到更干净的 kick-贝斯关系。松散抽吸感的侧链是一种风格化选择，偶尔用于 breakdown 或特定的创意时刻。

> [!TIP]
> **可听性测试：**在聆听时反复旁通并重新启用侧链。如果你能清楚听到贝斯闪避并恢复，那就是抽吸感侧链。如果差异更像是“kick 更清晰”而不是“贝斯在闪避”，那就是透明侧链。两者各有用途；要清楚你正在设置的是哪一种。

![制作人在观察增益衰减对 kick 节奏的响应时，设置压缩器的启动和释放控制](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_51.jpg "同一个压缩器既能实现透明的 DnB 闪避，也能实现完整的 house 风格抽吸——区别完全在于你调出的启动和释放数值。")

## 侧链频率滤波

现代压缩器提供**侧链滤波器**，用于限制触发信号中哪些频率会引发压缩。这为侧链设置带来了显著的精确度。

使用场景：kick 鼓既有低频内容（基频冲击感），也有高频内容（click 和泛音）。如果不进行滤波，压缩器会对两者都做出响应——click 触发时和 punch 触发时都会压缩。将侧链滤波器设置为只让低频通过后，压缩器就只响应 kick 的基频冲击。

典型设置：**将侧链低通滤波在 200 Hz**。压缩器只响应 kick 的低频内容。这样能产生更具音乐性的侧链，因为压缩器响应的是 kick 真正的冲击感，而不是它的泛音。

内置侧链滤波器的插件：FabFilter Pro-C 2、Ableton 的 Compressor、FL 的 Fruity Limiter、Logic 的 Compressor。大多数专业压缩器都包含此功能。

## Ghost Kick 侧链触发器

一种更高级的技术：使用独立的 MIDI 触发音频源作为侧链触发器，而不是实际的 kick 通道。这被称为**ghost kick**或**sidechain trigger**。

设置方法：创建一个独立的音频通道，放入简单的正弦波或 click 采样。用与你的 kick 节奏型相匹配的 MIDI 音符触发该通道。将此触发通道路由到 bass 压缩器的侧链输入。将触发通道静音，使其不在实际混音中发声——它纯粹作为侧链触发器存在。

为什么使用 ghost kick：它能让你完全独立于实际 kick 音频来控制侧链时机。你可以在没有 kick 的拍子上触发侧链（用于 breakdown 中的节奏性抽吸），在 kick 击打之前触发侧链（用于预判式抽吸），或使用与实际 kick 不同的触发节奏型（用于多节奏侧链效果）。

常见用途：在 kick 偶尔有休止的 DnB 曲目中（ghost kick 可以在这些时刻维持侧链抽吸），或侧链时机需要比 kick 自然瞬态响应更紧凑的场合。

## 用于节奏性尾音的侧链混响

侧链压缩并不局限于 bass 通道。**对混响返回通道使用侧链**是管理混响尾音的强大技术。

设置方法：在混响返回总线上插入一个压缩器。将 kick（或人声，或任何节奏元素）路由到其侧链输入。设置侧链压缩，使混响返回在每次触发时短暂地避让。

效果：混响尾音存在于击打之间的空隙中，但会在每次击打时让开。这对于 snare 混响尤其有用，因为前一个 snare 的混响尾音会干扰下一个 snare 的瞬态。

常用设置：与 bass 侧链类似——快速 attack、快速 release、衰减 3-6 dB。混响会随着 kick 或 snare 的节奏脉动，在解决堆积问题的同时增添节奏趣味。

## 基于 LFO 的闪避（Ducking）——替代方案

侧链压缩需要在通道之间路由音频。**基于 LFO 的闪避插件**无需侧链触发即可实现类似效果——它们直接对通道施加预设的音量调制模式。

这一类别中的主流工具：[Cableguys Kickstart](https://cableguys.com/kickstart.html)（最早推出且使用最广泛，约 15 英镑）和 [Cableguys Shaperbox](https://cableguys.com/shaperbox.html)（更高级，约 90 英镑）。两者都允许你绘制或选择一条音量调制曲线，插件会以与速度同步的周期应用该曲线。这种效果模拟了侧链压缩，但无需实际的侧链路由。

优点：设置比完整的侧链路由更快；完全一致（无论 kick 的实际瞬态响应如何，每个周期的闪避模式都相同）；甚至完全不需要 kick 通道。

缺点：不如真正的侧链自然，因为闪避模式不会响应 kick 的实际瞬态细节。闪避纯粹基于时间，而非由音频触发。

对大多数现代制作人而言，就“侧链效果”这一用途来说，LFO 闪避已在很大程度上取代了传统侧链。真正的侧链压缩则保留给那些需要闪避响应触发源实际音频特性的场景。

## 音量自动化作为手动侧链

侧链最精确（也最繁琐）的版本：手动绘制音量自动化，在每次 kick 击打时压低 bass。

工作流程：找出时间线上每一个 kick 的位置。在 bass 通道上绘制一条音量自动化曲线，在每个 kick 位置短暂降低 bass 电平，然后恢复到满电平。针对曲目的每个段落调整每次闪避的深度和时机。

这种方法让你能逐次击打完全控制侧链的感觉。不同的 kick 可以有不同的闪避量。闪避可以采用你想要的任何包络形状。最终得到的是贴合音乐具体动态的定制侧链。

缺点：耗时。即使使用复制粘贴，手动侧链自动化也比压缩器或基于 LFO 的方法慢得多。仅用于标准自动化方法无法得到理想音乐效果的曲目。

## DAW 专属侧链设置

### Ableton Live

在 bass 通道上插入一个 Compressor。在 Compressor 界面中，点击 Sidechain 按钮展开侧链选项。将 "Audio From" 设为 kick 鼓通道。打开侧链（源选择旁边的小电源按钮）。如果想要经过频率滤波的侧链，可设置 "Filter"——在 200 Hz 处做低通是标准的起点。

Compressor 现在会响应 kick 通道的音频电平。调整 threshold、attack、release 和 ratio，以获得所需的 ducking 行为。

### FL Studio

FL 的侧链路由更为复杂。在 Mixer 中，右键点击源（kick 通道），选择 "Sidechain to this track"，然后选择目标（bass 通道）。现在 kick 在 bass 轨道上可作为侧链源使用。

在 bass 通道上，以 compressor 模式插入[Fruity Limiter](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins/Fruity%20Limiter.htm)。在 limiter 界面中，将侧链源设置为 kick 通道（1、2、3 等，具体取决于你配置了多少个侧链源）。调整 threshold、attack、release 和 ratio。

### Logic Pro

在 bass 通道上插入 Compressor。在 Compressor 界面中，点击右上角的 "Side Chain" 菜单。选择你的 kick drum 通道作为侧链源。Compressor 现在会响应 kick。

Logic 的 Compressor 通过展开的 "Side Chain" 部分支持侧链滤波——这对于对触发信号进行低通滤波很有用。

## 常见的侧链错误

> [!WARNING]
> **attack 和 release 与曲风不匹配。**慢 attack 和 release 会产生 pumping 式侧链（house 风格）。快 attack 和 release 会产生透明的侧链（DnB 和 dubstep 风格）。为曲风选择正确的组合。DnB 中的 pumping 式侧链听起来很过时。

> [!WARNING]
> **增益衰减过多。**bass 上 10+ dB 的侧链 ducking 会产生明显的 pumping，分散对音乐的注意力。在 DnB 和 dubstep 中，3-6 dB 的衰减足以实现干净的 kick-bass 分离。

> [!WARNING]
> **没有侧链滤波。**如果不滤波，compressor 会响应 kick 触发信号的所有频率——包括 click。这会导致 bass 在每个瞬态上 ducking，包括 kick 的高频内容。对 kick 触发的 bass ducking，将侧链在 200 Hz 处低通。

> [!WARNING]
> **对所有东西都做侧链。**并非每个通道都能从侧链中受益。将 bass 侧链到 kick（必不可少）。将 reverb 返回侧链到 kick（通常有用）。除此之外，每增加一个侧链都会增加复杂性，却没有明显的音乐收益。要精准地使用侧链。

> [!WARNING]
> **更换 kick 时忘记侧链触发源。**如果你将 kick drum 换成不同的采样，侧链触发源就会改变。compressor 对新 kick 的音频特性的响应可能不同。任何鼓组更改后都要重新检查侧链设置。

> [!WARNING]
> **使用 LFO ducking 却不与 kick 对照检查。**LFO ducking 会应用固定模式，而不考虑 kick 的实际位置。如果你的 kick 模式发生变化，LFO ducking 可能不再与 kick 对齐。要么让 LFO 模式与 kick 模式匹配，要么使用响应实际 kick 的真正侧链压缩。

## 要点总结

#### ▸ 本指南需要记住的内容

1. 侧链压缩将触发信号从一个通道路由，而将被压缩的音频从另一个通道路由。
2. Kick 到 bass 的侧链是标准做法——bass 在每个 kick 上短暂让位，以实现干净的低频分离。
3. 紧凑设置（快速 attack、快速 release、3-6 dB 衰减）可产生透明的侧链——这是 DnB 和 dubstep 的默认做法。
4. 宽松设置（慢速 attack、慢速 release、6-10 dB 衰减）可产生抽吸感侧链——这是 house 和 progressive 风格的做法。
5. 侧链滤波（在 200 Hz 处低通）将触发限制在 kick 的基频冲击上，忽略谐波。
6. Ghost kick 触发让你可以完全独立于实际 kick 音频来控制侧链时机。
7. 将侧链混响返回路由到 kick 或 snare，可防止混响尾音掩盖瞬态。
8. 基于 LFO 的闪避（Kickstart、Shaperbox）是现代替代方案——设置更快、结果一致，但自然感较弱。
9. 使用音量自动化作为手动侧链可提供完全控制，但非常耗时。

## 作为理想侧链触发器打造的 Kick One-Shots

侧链压缩依赖于触发信号。具有干净、聚焦瞬态的 kick 能可预测地触发侧链压缩器。瞬态模糊或不聚焦的 kick 会以不一致的方式触发侧链。

> [!TIP]
> **KAN Samples 的定位：**[KAN Samples](https://kansamples.com/collections/products) 的 kick one-shots 具有干净、清晰定义的瞬态，专为可预测的侧链触发而设计。无论你是将 bass 侧链到 kick、将混响侧链到 kick，还是侧链其他任何内容——kick 干净的瞬态响应都能让侧链效果保持紧凑且一致。

## 继续混音支柱

> [!TIP] 本支柱的下一项
> - [混音中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/01-mixing-dnb-dubstep/)
> - [压缩详解 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/05-compression-explained-music-production/)
> - [低频混音 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/04-mixing-low-end-bass-kick-dnb/)
> - [鼓编程中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/01-drum-programming-arrangement/)
> - [立体声宽度与声像 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/07-stereo-width-panning-mixing/)

> [!IMPORTANT] 专为干净侧链触发打造的 Kick 采样
>
> KAN Samples 的 kick 具有干净、清晰定义的瞬态——因此当你将它们用作侧链触发器时，压缩响应可预测且紧凑。将 bass 侧链到 kick、将混响侧链到 kick——一切都能按预期工作。
>
> [浏览 KAN 采样包 →](https://kansamples.com/collections/products)
