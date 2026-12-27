---
title: "01. 如何混音 Drum and Bass 与 UK Dubstep"
weight: 1
---

> 原文：[How to Mix Drum and Bass and UK Dubstep - Complete Guide - KAN Samples](https://kansamples.com/blogs/learn/mixing-dnb-dubstep)

> [!NOTE] 快速回答
> **混音 drum and bass 和 dubstep 曲目归结为两个流派特有的压力：低频管理（kick、sub 和 mid-bass 在 30-300 Hz 范围内相互竞争）和瞬态密度（繁忙的 hi-hat 和叠加的鼓组争夺冲击力）。工作流程遵循固定顺序——增益分级、总线路由、减法 EQ、低频管理、压缩、侧链、立体声摆位、混响与延迟，然后是饱和。顺序正确，每一步都建立在前一步之上；顺序颠倒，你会在每个阶段都与混音作斗争。**

懂得如何混音 drum and bass 和 dubstep 曲目，是区分听起来业余的作品与能与商业发行作品竞争的作品的关键。同样的作品、同样的声音设计、同样的编曲——混得不好，听起来浑浊、无力，在不同系统上表现不一致。混得好，它在俱乐部系统上冲击力十足，在耳机上经得起考验，在流媒体平台上无需重新母带处理也能站得住脚。

具体到 drum and bass 和 UK dubstep，混音比许多其他流派更难，原因在于两种压力：低频段非常拥挤（kick、sub bass、mid-bass，有时还有叠加的鼓组都在争夺 30-300 Hz），而且这些流派推崇激进的瞬态密度（繁忙的 hi-hat、叠加的 snare、失真的 bass），这本身就带来了混音上的复杂性。[Sound on Sound 的混音救援档案](https://www.soundonsound.com/techniques/mix-rescue)中充满了案例研究，展示了在职工程师如何应对这些确切的压力。本专栏涵盖在职 DnB 和 dubstep 混音师实际所做的——技术、工具以及他们应用这些的顺序。

## 如何混音 Drum and Bass 和 Dubstep——流程概览

混音不是一项任务；它是一系列任务，每一项都建立在前一项之上。顺序的重要性往往超出制作人的认知——一开始增益分级做错，意味着之后的一切都在与错误的电平作斗争。

#### ▸ 按顺序排列的混音流程

- **1. 增益分级**：为每个通道设置输入电平，使其处于一致的电平并留有足够的余量。这是基础——这一步做错，之后每一步都在与错误的起点作斗争。详见[增益分级指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/02-gain-staging-routing-mix/)。
- **2. 路由与总线**：将轨道组织到总线中（鼓总线、bass 总线、合成器总线）。这样你可以整体处理整组轨道，而不是逐个通道处理。对于任何超过 10-15 个通道的工程来说都是必不可少的。
- **3. 减法 EQ**：在添加你想要的内容之前，先移除你不想要的内容。对所有不需要低频的内容做高通。削减浑浊的频率。“先切后加”的方法详见[EQ 基础指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/03-eq-fundamentals-music-production/)。
- **4. 低频管理**：混音 DnB 和 dubstep 时最难的单一环节。sub bass 单声道、kick 与 bass 的关系、侧链压缩、频率互补。完整工作流程见[低频混音指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/04-mixing-low-end-bass-kick-dnb/)。
- **5. 压缩**：控制动态、把各轨粘合在一起、增添音色特征。压缩是仅次于 EQ 的第二常用混音工具。详见[压缩指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/05-compression-explained-music-production/)。
- **6. 侧链**：用另一个通道的信号触发某个通道上的压缩——最常见的是 kick 对 bass 的侧链，以实现分离。完整工作流程见[侧链压缩指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/06-sidechain-compression-guide/)。
- **7. 立体声宽度与声像**：把各元素放置在立体声场中，以获得清晰度和空间感。低频使用单声道基础，中高频使用立体声内容。详见[立体声宽度指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/07-stereo-width-panning-mixing/)。
- **8. 混响与延迟**：增添深度和空间感。DnB 和 dubstep 中的挑战在于使用混响的同时不让低频变得浑浊。详见[混响与延迟指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/08-reverb-delay-mixing-dnb/)。
- **9. 饱和与粘合**：增添温暖感、谐波成分以及总线层面的粘合感。通常是母带处理前的最后一步混音。详见[饱和指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/09-saturation-distortion-mixing/)。

## 增益分级——基础

如果你在开始时就做错了，那么后续混音过程中遇到的每一个问题都能追溯到增益分级。原理很简单：**每个通道在电平表上的峰值应约为 -18 dBFS**，而不是 0 dBFS（削波开始的地方）。

原因有两点。第一，留出余量意味着你的插件可以在不失真的情况下正常工作——许多插件，包括 [FabFilter Pro-C 2 compressor](https://www.fabfilter.com/products/pro-c-2-compressor-plug-in) 及类似的动态处理器，都是以 -18 dBFS 作为参考电平设计的。第二，留出余量意味着你的最终混音有空间进行母带处理，而不会压扁动态。

如果你发现混音听起来刺耳、插件无法达到预期效果，或者混音没有余量留给母带处理——增益分级几乎总是根本原因。完整设置流程见[增益分级指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/02-gain-staging-routing-mix/)。

## 信号流基础

信号流是音频在你的 DAW 中从声源到主输出所经过的路径。理解这条路径至关重要，因为插件在信号链中所处位置不同，其表现也会不同。

典型流程：**声源**（合成器、采样）→**通道处理**（EQ、压缩、饱和）→**总线**（鼓总线、贝斯总线）→**总线处理**（编组压缩、EQ）→**主总线**→**主处理**（轻度限制、混音总线饱和）→**输出**。

放在通道层级的插件只影响该通道。放在总线层级的插件影响整个编组。放在主总线上的插件影响所有内容。选择每个效果器的放置位置是混音技艺的一部分。

## 参考曲目的重要性

最被低估的混音习惯：在每个工程中都加载一首已完成、专业混音的参考曲目，默认静音，偶尔取消静音以将你的混音与之对比。

参考曲目能告诉你“好”实际上听起来是什么样。没有它们，你就没有基准——你只能拿自己的作品来对比，这会导致混音在单独听时很棒，但一与商业发行作品对比就崩盘。

技巧：找一首与你目标风格、编曲方式和声音特征相近的专业曲目。将它作为静音轨道加载到你的工程中。混音过程中偶尔取消静音 5-10 秒。你的鼓是否同样有力？你的贝斯音量是否处于相近水平？亮度是否相当？据此调整你的混音。这个习惯比购买任何插件都能更快地提升混音技能。

> [!TIP]
> **在哪里找到好的参考曲目：**从[Beatport](https://www.beatport.com/)、[Bandcamp](https://bandcamp.com/) 或你的 DJ 曲库购买高质量 WAV 或 FLAC 文件。流媒体平台的音频经过压缩，不是准确的参考。你的参考曲库应包含你所制作的每个流派 5-10 首曲目。

## 混音总线 vs 分轨（Stem）方式

混音存在两种总体方式，大多数现代制作人采用混合方式。

**混音总线方式：**所有通道直接路由到主总线。处理发生在通道层级。最终混音在主总线上完成。对于小型工程更简单；对于 30+ 通道的工程可能变得难以管理。

**分轨（总线）方式：**通道被编组到总线中——鼓总线、贝斯总线、合成器总线、FX 总线、人声总线。编组处理发生在总线上。总线再路由到主总线。这是标准的专业工作流程，因为它让你能够一起处理整组相关声音（例如鼓总线上的胶水压缩会统一影响所有鼓通道）。

对于 DnB 和 dubstep 工程，分轨方式是合适的默认选择。鼓总线和贝斯总线尤其重要，因为它们让你能在编组层级而非逐通道地处理该流派特有的挑战（鼓的一致性、低频管理）。

![一位制作人在录音室工作站上处理 drum and bass 混音](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_42.jpg "像这样的分轨（stem）会话，正是职业 DnB 混音师用来控制通道数量的方式，否则通道数量会让主总线不堪重负。")

## 流派特有的挑战

混音 DnB 和 UK dubstep 会带来其他流派没有的特定问题。其中有两个尤为突出。

### 低频管理

30-300 Hz 频段是这些流派中争夺最激烈的频率空间。sub bass 需要落在 30-80 Hz。kick drum 需要在 60-150 Hz 有冲击力。mid-bass 需要在 100-300 Hz 有音色特征。三者都在争夺重叠的频率空间，只要其中任何一个管理不当，整个低频就会变得浑浊不清。

这就是为什么低频管理是 DnB 和 dubstep 制作中被研究最多的单一混音主题。完整的技术组合——单声道 sub bass、kick-bass 侧链、频率陷波、mid/side 处理、系统检查——在[低频混音指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/04-mixing-low-end-bass-kick-dnb/)中有深入讲解。

### 瞬态密度

174 BPM 下带有密集 hi-hat 的 DnB 鼓组模式，产生的瞬态密度远高于大多数流派。Dubstep 的分层鼓组和侵略性 bass 音色又增加了另一个维度的瞬态信息。针对瞬态密度进行混音，意味着要让每个单独的瞬态保持清晰可闻，同时不制造出一堵令人不堪重负的起音之墙。

相关技术：用于瞬态控制的[压缩](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/05-compression-explained-music-production/)、用于在瞬态声源之间分离频率的[EQ](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/03-eq-fundamentals-music-production/)，以及用于优先处理最重要瞬态的[侧链压缩](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/06-sidechain-compression-guide/)。

## 混音与 EQ 子文章

本中心涵盖基础知识。下面的深入文章通过分步工作流程和针对特定 DAW 的指导，将每项技术进一步展开。

#### ▸ 混音深入文章

{{% steps %}}

### [如何组织混音——增益分级、路由与总线 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/02-gain-staging-routing-mix/)

基础混音设置——增益分级、信号流、辅助返回、总线分组、并行处理、混音总线注意事项。

### [EQ 基础——频率、滤波器类型及其使用方法 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/03-eq-fundamentals-music-production/)

关于 EQ 的一切——滤波器类型、加法与减法理念、识别问题频率、动态 EQ、mid/side EQ、插件推荐。

### [低频混音——在 DnB 和 dubstep 中管理 bass 与 kick →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/04-mixing-low-end-bass-kick-dnb/)

电子音乐混音中最难的部分——sub bass 单声道、kick 与 bass 的关系、侧链、陷波、bass 的中/侧处理。

### [压缩详解——attack、release、比率与平行压缩 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/05-compression-explained-music-production/)

完整的压缩工具箱——阈值与比率、针对不同素材的 attack 与 release、平行压缩、多频段入门、常见错误。

### [侧链压缩——混音中的抽吸感与分离度 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/06-sidechain-compression-guide/)

Kick-bass 侧链、用于抽吸感与透明度的 attack 和 release、频率滤波、LFO ducking 替代方案、各 DAW 的具体设置。

### [立体声宽度、声像与在密集混音中营造空间 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/07-stereo-width-panning-mixing/)

单声道基础、用声像营造空间、立体声增强器与相位问题、中/侧处理、Haas 效应、单声道检查。

### [DnB 混音中的混响与延迟——在不浑浊低频的前提下营造深度 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/08-reverb-delay-mixing-dnb/)

用预延迟实现分离、对混响返回做高通、snare 与 pad 上的混响、用延迟作为混响替代、侧链混响。

### [作为混音工具的饱和与失真 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/09-saturation-distortion-mixing/)

饱和与失真、偶次与奇次谐波、鼓组总线粘合、混音总线上的磁带饱和、削波与限幅、插件推荐。

{{% /steps %}}

## 混音技能的现实

混音是一项需要多年才能培养的技能。加速成长最快的方法是尽可能多地混音，不断与参考曲目对比，并且在用尽现有插件的极限之前，抵制购买新插件的冲动。

大多数制作人在混音的第一年浪费在购买工具上。专业人士在混音的第一年则把时间花在训练耳朵上。你深入掌握的插件，永远比刚买的插件更能为你所用。

> [!TIP]
> **KAN Samples 的定位：**制作精良的采样包能从源头降低混音复杂度。[KAN Samples](https://kansamples.com/collections/products) 的采样包在到达你手中之前已经过增益分级、EQ 和处理——因此你的混音中需要做的修正工作极少。这些采样从加载的那一刻起就干净地落在各自的频段中。

## 接下来是什么——相关主题

混音位于制作流程中声音设计与母带处理之间。声音设计支柱涵盖的是创造你所混音的元素；母带处理支柱涵盖的是你完成的混音在发布前所经历的处理。

> [!TIP] 继续学习
> - [声音设计中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/01-sound-design-dnb-dubstep/)
> - [母带处理中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/01-mastering-dnb-dubstep/)
> - [鼓编程中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/01-drum-programming-arrangement/)
> - [工作流程中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/08-workflow-daw-tips/01-producer-workflow-tips/)
> - [必备插件 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/01-getting-started/04-essential-plugins-dnb-dubstep-producers/)

> [!IMPORTANT] 混音就绪的采样包可减少修正性工作
>
> KAN Samples 采样包在源头就已完成增益分级、EQ 和处理——因此当你把它们放入混音中时，所需的修正性工作极少，你可以专注于创造性的混音决策。
>
> [浏览 KAN 采样包 →](https://kansamples.com/collections/products)
