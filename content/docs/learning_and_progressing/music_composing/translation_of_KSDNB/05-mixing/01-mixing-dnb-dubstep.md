---
title: "01. 如何混音 Drum and Bass 与 UK Dubstep"
weight: 1
---

> 原文：[How to Mix Drum and Bass and UK Dubstep - Complete Guide - KAN Samples](https://kansamples.com/blogs/learn/mixing-dnb-dubstep)

混音、EQ 与压缩

快速回答

**如何混音 drum and bass 和 dubstep 曲目，归结为两个该流派特有的压力点：低频管理（kick、sub 和 mid-bass 在 30-300 Hz 范围内相互竞争）与瞬态密度（密集的 hi-hat 和层叠的鼓组争夺冲击力）。工作流程遵循固定顺序——增益分级、总线路由、减法 EQ、低频管理、压缩、侧链、立体声摆位、混响与延迟，最后是饱和。顺序对了，每一步都建立在前一步之上；顺序反了，你会在每个阶段都和混音较劲。**

懂得如何混音 drum and bass 和 dubstep 曲目，决定了作品听起来是业余还是能与商业发行作品竞争。同样的编曲、同样的声音设计、同样的编排——混得不好，听起来浑浊、无力，在不同系统上表现不一致。混得好，它在俱乐部系统上冲击力十足，在耳机上站得住脚，在流媒体平台上无需重新母带就能立得住。

具体到 drum and bass 和 UK dubstep，混音比许多其他流派更难，原因在于两个压力点：低频段极其拥挤（kick、sub bass、mid-bass，有时还有层叠的鼓组，全都在争夺 30-300 Hz），而且这些流派推崇激进的瞬态密度（密集的 hi-hat、层叠的 snare、失真的 bass），这本身就带来了混音上的复杂性。
[Sound on Sound 的混音救援档案](https://www.soundonsound.com/techniques/mix-rescue)
中充满了案例研究，展示了在职工程师如何应对这些确切的压力。本篇支柱内容涵盖在职 DnB 和 dubstep 混音师实际会做的事——所用的技术、工具以及应用它们的顺序。

## 如何混音 Drum and Bass 和 Dubstep——流程概览

混音不是一项任务；它是一系列任务，每一项都建立在前一项之上。顺序的重要性超出制作人通常意识到的程度——一开始增益分级做错，意味着之后的一切都在与错误的电平较劲。

▸ 按顺序排列的混音流程

1. 增益分级

为每个通道设置输入电平，使其处于一致的电平并留有足够的余量。这是基础——这一步做错，后续每一步都在与错误的起点较劲。详见
[增益分级指南](https://kansamples.com/blogs/learn/gain-staging-routing-mix)。

2. 路由与总线

将轨道组织到总线中（鼓总线、bass 总线、合成器总线）。这样你可以整组处理，而不是逐个通道单独处理。对于任何超过 10-15 个通道的工程来说都必不可少。

3. 减法 EQ

在添加你想要的内容之前，先移除你不想要的内容。对所有不需要低频的内容做高通。切掉浑浊的频率。“先切”的方法详见
[EQ 基础指南](https://kansamples.com/blogs/learn/eq-fundamentals-music-production)。

4. 低频管理

混音 DnB 和 dubstep 最难的部分。sub bass 单声道化、kick 与 bass 的关系、侧链压缩、频率互补。完整工作流程见
[低频混音指南](https://kansamples.com/blogs/learn/mixing-low-end-bass-kick-dnb)。

5. 压缩

控制动态、把各轨粘合在一起、增添个性。压缩是仅次于 EQ 的第二常用混音工具。详见[压缩指南](https://kansamples.com/blogs/learn/compression-explained-music-production)。

6. 侧链

用一个通道的信号触发另一个通道的压缩——最常见的是 kick 对 bass 的侧链，以实现分离。完整工作流程见[侧链压缩指南](https://kansamples.com/blogs/learn/sidechain-compression-guide)。

7. 立体声宽度与声像

将各元素放置在立体声场中，以获得清晰度和空间感。低频部分保持单声道基础，中高频内容做立体声处理。详见[立体声宽度指南](https://kansamples.com/blogs/learn/stereo-width-panning-mixing)。

8. 混响与延迟

增添深度与空间感。在 DnB 和 dubstep 中，难点在于使用混响的同时不让低频变得浑浊。详见[混响与延迟指南](https://kansamples.com/blogs/learn/reverb-delay-mixing-dnb)。

9. 饱和与粘合

增添温暖感、谐波成分以及总线级别的粘合。通常是母带处理前的最后一步混音操作。详见[饱和指南](https://kansamples.com/blogs/learn/saturation-distortion-mixing)。

## 增益分级——基础

如果一开始就做错，你在混音后期遇到的每一个问题都能追溯到增益分级。原理很简单：**每个通道在电平表上的峰值应约为 -18 dBFS**，而不是 0 dBFS（削波开始的地方）。

原因有两方面。第一，留出余量意味着你的插件可以在不失真的情况下正常工作——许多插件，包括 [FabFilter Pro-C 2 压缩器](https://www.fabfilter.com/products/pro-c-2-compressor-plug-in)及类似的动态处理器，都是以 -18 dBFS 作为参考电平设计的。第二，留出余量意味着你的最终混音有空间进行母带处理，而不会压垮动态。

如果你发现混音听起来刺耳、插件无法达到预期效果，或者混音没有余量留给母带处理——增益分级几乎总是根本原因。完整设置流程见[增益分级指南](https://kansamples.com/blogs/learn/gain-staging-routing-mix)。

## 信号流基础

信号流是音频在你的 DAW 中从声源到主输出的路径。理解这条路径至关重要，因为插件在信号链中所处位置不同，其行为也会不同。

典型流程：**声源**（合成器、采样）→ **通道处理**（EQ、压缩、饱和）→ **总线**（鼓总线、贝斯总线）→ **总线处理**（编组压缩、EQ）→ **主总线** → **主处理**（轻度限制、混音总线饱和）→ **输出**。

放在通道级别的效果只影响该通道。放在总线级别的效果影响整个编组。放在主总线上的效果影响一切。选择每个效果放在哪里，是混音技艺的一部分。

## 参考轨的重要性

最被低估的混音习惯：在每个工程中加载一首已完成、专业混音的参考轨，默认静音，偶尔取消静音，将你的混音与之对比。

参考曲目能告诉你“好”实际上听起来是什么样。没有它们，你就没有基准——你只能拿自己的作品来对比，这会导致混音在孤立听时很棒，但一和商业发行作品放在一起就崩了。

技巧：找一首目标曲风中的专业曲目，其编曲风格和声音特征与你追求的方向相近。把它作为一条静音轨道加载到你的工程中。混音过程中偶尔取消静音听 5-10 秒。你的鼓打得一样有力吗？你的贝斯音量是否处在相近水平？亮度是否相当？据此调整你的混音。这一个小习惯提升混音技能的速度比买任何插件都快。

**在哪里找到好的参考曲目：** 从 [Beatport](https://www.beatport.com/)、[Bandcamp](https://bandcamp.com/) 或你的 DJ pool 购买高质量 WAV 或 FLAC 文件。流媒体平台的音频经过压缩，不是准确的参考。你的参考曲库应包含你制作的每种曲风各 5-10 首曲目。

## 混音总线 vs 分轨（Stem）方式

混音存在两种总体方式，大多数现代制作人采用混合方式。

**混音总线方式：** 所有通道直接路由到主输出。处理发生在通道层面。最终混音在主总线上完成。对于小型工程更简单；对于 30+ 通道的工程可能变得难以管理。

**分轨（总线）方式：** 通道被分组到总线中——鼓总线、贝斯总线、合成器总线、FX 总线、人声总线。分组处理发生在总线上。总线再路由到主输出。这是标准的专业工作流程，因为它让你能一起处理整组相关声音（例如鼓总线上的 glue compression 会均匀地影响所有鼓通道）。

对于 DnB 和 dubstep 工程，分轨方式是合适的默认选择。鼓总线和贝斯总线尤其重要，因为它们让你能在分组层面而非逐通道层面处理该曲风特有的挑战（鼓的一致性、低频管理）。

![一位制作人在录音室工作站前处理一首 drum and bass 混音](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_42.jpg)

像这样的分轨式工程，正是职业 DnB 混音师用来驯服那些否则会压垮主总线的通道数量的方法。

## 曲风特有的挑战

混音 DnB 和 UK dubstep 会带来其他曲风没有的特定问题。其中两个尤为突出。

### 低频管理

30-300 Hz 范围是这些曲风中争夺最激烈的频段。sub bass 需要落在 30-80 Hz。kick 鼓需要在 60-150 Hz 有冲击力。mid-bass 需要在 100-300 Hz 有音色特征。三者都在争夺重叠的频率空间，其中任何一个管理不善，整个低频就会变得浑浊不清。

这就是为什么低频管理是 DnB 和 dubstep 制作中被研究最多的单一混音课题。完整的技术集合——单声道 sub bass、kick-bass sidechain（侧链）、频率陷波、mid/side 处理、系统检查——在[低频混音指南](https://kansamples.com/blogs/learn/mixing-low-end-bass-kick-dnb)中有深入讲解。

### 瞬态密度

174 BPM 的 DnB 鼓组律动配上密集的 hi-hat，产生的瞬态密度远高于大多数曲风。Dubstep 的分层鼓组和侵略性 bass 音色又增加了另一个维度的瞬态信息。针对瞬态密度进行混音，意味着要让每个单独的瞬态保持清晰可闻，同时不制造出一堵令人窒息的起音之墙。

具体技巧：
用[压缩](https://kansamples.com/blogs/learn/compression-explained-music-production)控制瞬态，
用 [EQ](https://kansamples.com/blogs/learn/eq-fundamentals-music-production)在瞬态声源之间做频率分离，以及
用[侧链压缩](https://kansamples.com/blogs/learn/sidechain-compression-guide)为最重要的瞬态让出优先级。

## 混音与 EQ 子文章

本中心涵盖基础内容。下面的深度文章通过分步工作流程和针对具体 DAW 的指导，将每项技巧进一步展开。

▸ 混音深度文章

1

[如何组织混音结构——增益分级、路由与总线 →](https://kansamples.com/blogs/learn/gain-staging-routing-mix)

混音的基础设置——增益分级、信号流、辅助返回、总线分组、并行处理、混音总线注意事项。

2

[EQ 基础——频率、滤波器类型及其使用方法 →](https://kansamples.com/blogs/learn/eq-fundamentals-music-production)

关于 EQ 的一切——滤波器类型、加法与减法理念、识别问题频率、动态 EQ、中/侧 EQ、插件推荐。

3

[低频混音——在 DnB 和 dubstep 中管理 bass 与 kick →](https://kansamples.com/blogs/learn/mixing-low-end-bass-kick-dnb)

电子音乐混音中最难的部分——sub bass 单声道化、kick 与 bass 的关系、侧链、陷波、bass 的中/侧处理。

4

[压缩详解——attack、release、ratio 与并行压缩 →](https://kansamples.com/blogs/learn/compression-explained-music-production)

完整的压缩工具箱——threshold 与 ratio、针对不同素材的 attack 与 release、并行压缩、多段压缩入门、常见错误。

5

[侧链压缩——混音中的抽吸感与分离 →](https://kansamples.com/blogs/learn/sidechain-compression-guide)

kick 与 bass 的侧链、抽吸感与透明度之间的 attack 和 release 取舍、频率滤波、LFO ducking 替代方案、针对具体 DAW 的设置。

6

[立体声宽度、声像与在密集混音中创造空间 →](https://kansamples.com/blogs/learn/stereo-width-panning-mixing)

单声道基础、用声像创造空间、立体声增强器与相位问题、中/侧处理、Haas 效应、单声道检查。

7

[DnB 混音中的混响与延迟——在不弄浑低频的前提下营造深度 →](https://kansamples.com/blogs/learn/reverb-delay-mixing-dnb)

用预延迟实现分离、对混响返回做高通、snare 与 pad 上的混响、用延迟作为混响的替代方案、侧链混响。

8

[作为混音工具的饱和与失真 →](https://kansamples.com/blogs/learn/saturation-distortion-mixing)

饱和与失真的区别、偶次与奇次谐波、鼓组总线粘合、混音总线上的磁带饱和、削波与限幅、插件推荐。

## 混音技能的现实

混音是一项需要多年培养的技能。加速成长最快的方法是尽可能多地混音，不断与参考曲目对比，并且在用尽现有插件的极限之前，抵制购买新插件的冲动。

大多数制作人在混音的第一年浪费在购买工具上。而专业人士混音的第一年则花在培养听感上。你深入掌握的插件，永远比刚买的插件更能为你所用。

**KAN Samples 的定位：** 制作精良的采样包能从源头降低混音的复杂度。
[KAN Samples](https://kansamples.com/collections/products) 的采样包在到达你手中之前已经完成了增益分级、EQ 和处理——因此你的混音中需要做的修正工作极少。这些采样从加载的那一刻起就干净地落在各自的频段中。

## 接下来学什么 - 相关主题

混音在制作流程中处于声音设计与母带处理之间。声音设计板块涵盖你所混音元素的创造；母带处理板块涵盖成品混音在发布前所经历的处理。

▸ 继续学习

[声音设计中心 →](https://kansamples.com/blogs/learn/sound-design-dnb-dubstep)
[母带处理中心 →](https://kansamples.com/blogs/learn/mastering-dnb-dubstep)
[鼓组编程中心 →](https://kansamples.com/blogs/learn/drum-programming-arrangement)
[工作流程中心 →](https://kansamples.com/blogs/learn/producer-workflow-tips)
[必备插件 →](https://kansamples.com/blogs/learn/essential-plugins-dnb-dubstep-producers)

### 混音就绪的采样包减少修正工作

KAN Samples 的采样包在源头就完成了增益分级、EQ 和处理——因此当你把它们放进混音中时，所需的修正工作极少，你可以专注于创造性的混音决策。

[浏览 KAN 采样包 →](https://kansamples.com/collections/products)
