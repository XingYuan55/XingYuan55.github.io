---
title: "04. 如何制作 Neurofunk Bass"
weight: 4
---

> 原文：[How to Make Neurofunk Bass - Full Guide to Neuro Sound Design - KAN Samples](https://kansamples.com/blogs/learn/neurofunk-bass-design)

> [!NOTE] 快速回答
> **如何制作 neurofunk bass：**拿一个波表合成器，用 LFO 或自动化调制 position 参数，把信号送进串联失真链（waveshaper → saturator → bitcrusher），在下面叠一层干净的 sine sub，并在每个阶段进行重采样。最核心的操作是**波表扫描**——自动化 position，让谐波内容实时变化。共振峰滤波（formant filtering）则赋予它类似人声的特质。最终的音色通常由两到三层重采样音频拼接而成。

弄清楚如何制作 neurofunk bass，意味着要理解这种声音是一套工作流程，而不是单个音色预设。如果说 reese 是 DnB bass 的根基，那么 neuro bass 就是把这个根基推过二十年不断演进的技术之后所产生的东西。它是现代技术型 DnB 的声音——那种不断变形、嘶吼、类似人声的咆哮，正是从 Noisia 到 Mefjus 再到 Current Value 的 neurofunk 制作人的标志。和 reese 一样，它更像一份配方，而非单一的声音。

本指南深入拆解现代 neuro bass 的工作流程。读完之后，你将知道如何设置波表扫描、如何搭建一条既能增添个性又不会破坏清晰度的失真链，以及如何像专业 neurofunk 制作人那样对音色进行分层和重采样。

## 什么定义了 Neuro Bass

Neuro bass 本身并不是一种合成技术——它是一套围绕四个核心理念构建的工作流程。理解了这些，剩下的过程就顺理成章了。

#### ▸ neuro bass 的四个决定性特征

- **通过音色变化产生运动感**：reese 通过滤波器扫频来运动。neuro bass 则通过谐波内容的根本性变化来运动——波表 position 参数每小节会多次改变波形本身的形状。声音是在变形，而不只是被调制。
- **侵略性的谐波密度**：neuro bass 会叠加失真、饱和和波形整形，把谐波内容推到中频乃至更高频段。结果是一种能穿透任何系统、并主宰频谱中低频区域的声音。
- **人声与共振峰特质**：现代 neuro bass 常使用共振峰滤波或静态元音式 EQ 形状来赋予其人声质感。即使没有用到任何人声采样，这个 bass 听起来也像在说些什么——"wow"、"yow"、"yeah"。
- **分层与重采样**：一个完成的 neuro bass 几乎从来不是单个实时合成器音色。它是两到三层重采样音频，各自独立处理后再组合而成。sub、mid-bass 和 high-bass 通常在工程中以独立的音频文件存在。

![neurofunk 制作工程中可见 position 自动化的波表合成器界面](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_13.jpg "neuro bass 是一套围绕四个理念构建的工作流程——position 扫描、谐波密度、共振峰特质和重采样分层——而不是一个可以保存和调用的单一音色预设。")

## 如何制作 Neurofunk 贝斯 - 分步指南

本教程假设你使用的是波表合成器，例如[Serum](https://xferrecords.com/products/serum)、[Vital](https://vital.audio/) 或[Ableton 的 Wavetable](https://www.ableton.com/en/live/all-new-features/wavetable/)。这些原理同样适用于其他波表引擎。

#### ▸ 现代 neuro 贝斯的构建顺序

{{% steps %}}

### 选择一个有动态变化的波表

波表本身承担了大部分工作。选择一个在其位置范围内能在不同波形形状之间清晰过渡的波表——普通的“锯齿到方波”波表无法给你 neuro 的特质。Serum 的“Basic Shapes”库过于简单；去找名字类似“Growl”、“Morph”的波表，或 Cymatics、Tom Wolfe、Echo Sound Works 的设计师音色包。

### 设置波表位置调制

这是整个音色的核心。将 LFO 路由到波表位置，把 LFO 设为速度同步，速率为 1/4 或 1/8 音符。使用自定义的 LFO 形状——而不是简单的正弦波或三角波——在一个周期内包含多个峰值和阶梯。LFO 形状的复杂度正是让贝斯听起来富有节奏活力、而不是机械振荡的关键。

### 构建串联失真链

在合成器内部（或作为通道上的插入效果），依次设置：先 waveshaper，再 saturator，然后可选 bitcrusher。每个阶段都会添加不同的谐波特性。Waveshaping 添加奇次谐波和侵略感。Saturation 添加偶次谐波和温暖感。Bitcrushing 添加数字颗粒感和高频嘶嘶声。每个阶段都适度驱动——把某一个阶段推得太狠，比温和地驱动三个阶段更快毁掉声音。

### 在各级之间激进地使用 EQ

失真会产生难听的低频和刺耳的高频。在失真链中的每个失真阶段之后，放置一个 EQ，在约 100 Hz 处做高通、约 8 kHz 处做低通。这样能让失真作用于中低频区域（在这里它才有音乐性），并防止 sub 被破坏或高频变得刺耳。

### 添加共振峰滤波以获得人声特质

共振峰滤波器或元音滤波器模拟人类语音的共振频率。Krotos Dehumaniser、Ableton 的 Vocoder 或 Native Instruments Mouth 等插件提供可自动化或调制的元音位置。将驱动波表位置的同一个 LFO 也路由去驱动共振峰元音位置，就能创造出那种“说话”般的质感，这是现代 neuro 不可或缺的。

### 叠加一个干净的 Sine Sub

到目前为止你构建的 neuro 贝斯是一个中低频层。在它下面，放置一个干净的 sine 波，位于根音，低一个八度或同八度，取决于你所在的音域。Sub 提供失真的中低频无法提供的基础重量感。规则与 reese 相同：neuro 在约 100 Hz 处高通，sub 在约 120 Hz 处低通。

### 重采样为音频

将中低频层打印为音频。将 sub 打印为音频。现在你拥有的是两个音频分轨，而不是两个实时合成器音色。这正是 neuro 设计与其它贝斯工作流程的分水岭——一旦各层变成音频，你就可以对它们进行切片、反转、故障化处理、用不同音色替换某些段落，并在采样级别进行编辑。

### 分层并替换段落

用不同的波表、不同的 LFO 形状、不同的失真配比构建第二个 neuro 音色。也把它重采样。现在在你的时间线上，用第二个音色的片段替换第一个音色的半小节或单个音符。现代 neuro 贝斯线是在音频层面由多个重采样音色拼接构建而成的——而不是作为一个连续的 MIDI 声部演奏出来的。

{{% /steps %}}

## 音频示例——从零构建 Neuro

> [!NOTE] 阶段 1：原始波表配合 LFO 位置扫描
>
> 一个 growl 波表，其位置由阶梯式 LFO 调制。此时还没有失真——你能听到音色在变化，但声音干净，缺乏侵略性。

> [!NOTE] 阶段 2：加入失真链
>
> Waveshaper、saturator 和 bitcrusher 串联，各级之间插入 EQ。此时声音已具备定义 neuro 贝斯的谐波密度和侵略性。

> [!NOTE] 阶段 3：加入共振峰滤波
>
> 加入共振峰滤波器，并与波表位置一同自动化。贝斯现在具有人声特征——即使没有人声，也能听到元音形状。

> [!NOTE] 阶段 4：加入 sub 层与分频
>
> 在根音处加入正弦 sub。中低频在 100 Hz 处高通，sub 在 120 Hz 处低通。全频段音色已准备好进行重采样。

> [!NOTE] 阶段 5：两个重采样音色分层并拼接
>
> 两个完整音色被重采样，并在小节级别一起编辑——这正是成品 neuro 贝斯线在工程中的构建方式。

## 信号流——为什么效果器顺序很重要

neuro 失真链的声音会因处理器顺序不同而完全不同。同样的 waveshaper、saturator 和 bitcrusher 以不同顺序应用会产生不同的声音。理解信号流正是区分有意的声音设计与偶然所得的关键。

**Waveshaper 在前。**Waveshaping 会添加奇次谐波和侵略性。把它放在最前面意味着后续效果处理的是一个谐波丰富的源——saturation 有更多素材可用，bitcrushing 有更多高频内容可以磨出颗粒感。这是激进 neuro 音色的标准顺序。

**Saturator 在前。**Saturation 会添加偶次谐波和温暖感。把它放在最前面会在更激烈的处理到来之前先柔化源信号。结果是更具音乐性、侵略性更低的 neuro 声音——适用于 liquid neuro 和氛围感 DnB，而非 tearout。

**每一级之间都要加 EQ。**失真在每一步都会产生难听的低频和刺耳的高频。在每一级失真之间放置 EQ，可以在这些伪影被下一级放大之前将其清理掉。跳过级间 EQ 是 neuro 音色听起来浑浊或刺耳的最常见原因。

**滤波器位置。**在效果链末端放置低通滤波器，可以滚降高频中最严重的失真伪影。在失真之前放置低通滤波器，则会让截止频率的调制作用于一个相对干净的声源，然后再进行失真。这两种方法产生的结果截然不同——对任何给定的音色都试试这两种方案。

> [!TIP]
> **重排测试：**当 neuro 音色听起来接近但还不太对时，先尝试重新排列效果链，再调整单个参数。把 waveshaper 移到 saturator 之后。把滤波器放在末端而不是开头。同样的效果以不同顺序排列，无需改动任何参数就能彻底改变音色。

## 重采样工作流详解

大多数贝斯设计教程都只是顺带提到重采样。但对于 neuro 而言，它就是整个工作流——值得深入拆解。

#### ▸ 完整的 neuro 重采样链

{{% steps %}}

### 第一遍：导出实时音色

当你的合成器音色连同所有实时调制和效果都调好之后，按小节将其录制为音频文件。在 Ableton 中，使用返回轨道和内置音频录制。在 FL 中，在混音器通道上使用 Edison。在 Logic 中，使用 Bounce in Place。得到的就是你实时音色的音频版本。

### 第二遍：音频级处理

现在把重采样后的音频当作采样来处理。应用纯音频处理——对片段进行移调、反转短片段、时间拉伸以增加颗粒感、对特定击打应用瞬态塑形。这些处理在实时合成器上无法完成，除非先将其固化。

### 第三遍：导出处理后的音频

再次重采样。新的音频文件包含了所有已固化的音频级处理，可以直接进行编辑和编排。大多数专业 neuro 贝斯线在进入最终混音时，都已经过两到三轮重采样。

### 建立个人采样库

把你重采样后的 neuro 击打保存到一个文件夹中。随着时间推移，你会积累起一个自己设计的 one-shot 和短循环素材库——这些素材可以在未来的制作中直接取用，无需从空白音色重新开始。专业制作人就是这样加速工作流的。

{{% /steps %}}

> [!TIP]
> **权衡之处：**每一轮重采样都会固化决策并减少灵活性。重采样太早，你会锁定一些可能还想修改的选择。重采样太晚，你就无法进行赋予 neuro 其特色的音频级处理。最佳时机是在核心声音已经正确时进行重采样，即使一些细节仍可微调。

![音频编辑会话，展示在时间线上拼接起来的切片并重新采样的贝斯层](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_14.jpg "成品 neuro 贝斯线是在音频层面构建的——两到三轮重新采样会把实时合成器音色变成可编辑的素材，你可以逐小节进行切片、替换和叠加。")

## 值得研究的参考曲目

不靠耳朵听的声音设计只完成了一半工作。这些制作人的贝斯设计定义了现代 neurofunk 的声音——把他们的曲目载入你的 DAW，必要时用 EQ 单独独奏贝斯，研究他们在做什么。

- **Noisia**：这支荷兰三人组在 2000 年代和 2010 年代确立了现代 neuro 贝斯的标准。去听他们的[Vision Recordings](https://en.wikipedia.org/wiki/Noisia)作品目录。他们的贝斯音色是分层、重新采样音色设计的教科书级范例。
- **Mefjus**：这位奥地利制作人的贝斯设计是这一流派中最精细的之一。作品发行于 Vision 和 Critical Music。尤其出色地展示了共振峰特性如何被用于音乐性表达，而非单纯制造冲击感。
- **Current Value**：这位柏林的制作人处于 neurofunk 更硬核的一端。他的贝斯失真更重、节奏上更具侵略性——是研究失真链能推到多远而不至于让声音崩溃的好素材。
- **Black Sun Empire**：这支荷兰三人组在 Blackout Music 拥有长期的作品目录。他们的贝斯设计在经典 reese 工作流程与现代 neuro 技巧之间取得平衡——如果你是从 reese 那篇文章来到本指南的，这是很好的过渡素材。

## 常见的 neuro 贝斯错误

> [!WARNING]
> **使用波表却从不调制 position。**这是最常见的错误。如果 position 参数是静止的，你做的就不是 neuro 贝斯——而是一个稍微花哨点的减法合成音色。position 的移动才是全部意义所在。

> [!WARNING]
> **在单个阶段堆叠过多失真。**把单个 waveshaper 推到最大只会得到一个没有动态范围、没有清晰度的声音。三个适度的失真阶段串联能带来单个极端阶段无法企及的深度、特性和谐波复杂度。

> [!WARNING]
> **失真阶段之间没有 EQ。**如果各阶段之间没有 EQ，低频和超声波噪声会在每一步被放大。到链条末端，你得到的声音低频浑浊、高频刺耳。EQ 不是可选项——它正是让链条保持音乐性的东西。

> [!WARNING]
> **脱离语境设计贝斯。**neuro 贝斯占据巨大的频率空间。如果你孤立地设计它，放进曲目时它会吞掉你的 kick、中频和高频。设计时始终让鼓同时播放，这样你才能听到还剩下多少空间。

> [!WARNING]
> **拒绝重新采样。**试图把 neuro 贝斯线做成一段连续的实时合成器演奏的制作人，最终会陷入 CPU 瓶颈和创作僵局。现代 neuro 既是一门合成学科，也同样是一门音频编辑学科。重新采样、切片、替换。

## 要点总结

#### ▸ 本指南要点回顾

1. Neuro bass 建立在波表扫描之上——自动化 position 参数，使声音的谐波内容在每个小节内多次变化。
2. 失真链是串联的：waveshaper、saturator、bitcrusher，每一级之间插入 EQ。每一级都适度驱动。三个温和的级联胜过一级极端处理。
3. 共振峰滤波（formant filtering）赋予定义现代 neuro 的人声特质。将共振峰与波表位置一同自动化，正是让 bass "开口说话"的关键。
4. 下方一条干净的 sine sub 是必不可少的。将 mid-bass 在 100 Hz 附近高通，将 sub 在 120 Hz 附近低通。
5. 成品的 neuro bassline 是在音频层面构建的——将重采样后的音色逐小节拼接起来，而不是作为一个连续的 MIDI 声部演奏。
6. 系统地研究参考曲目。Noisia、Mefjus、Current Value、Black Sun Empire——带着目的去听，而不只是享受。
7. 始终在鼓组的语境中设计。一条单独听来惊艳的 neuro bass，在鼓组加入后往往会毁掉混音的其余部分。

## 跳过构建环节，使用预先设计好的 Neuro 音色

Neuro 音色设计是电子音乐中最深奥的技艺之一。制作人往往要花数年时间才能熟练掌握这套工作流程。在你学习期间，专业设计的 neuro bass loop 和 one-shot 能让你专注于编曲、鼓组设计以及真正成就一首曲目的创意工作——而不是卡在单个音色上耗费数小时。

> [!TIP]
> **KAN Samples 的定位：**KAN neurofunk 音色包包含 neuro bass one-shot 和设计好的音色铺底，均使用本指南中的确切工作流程制作。直接拖入、与你自己的作品叠加，或者在你自己的音色跟上进度后对其进行采样替换。

## 继续探索音色设计支柱

> [!TIP] 本支柱的下一内容
> - [音色设计中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/01-sound-design-dnb-dubstep/)
> - [如何设计 Reese Bass →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/03-how-to-design-reese-bass/)
> - [Dubstep Bass 设计 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/05-dubstep-bass-design/)
> - [调制大师课 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/08-modulation-lfo-envelopes/)
> - [DnB 低频混音 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/04-mixing-low-end-bass-kick-dnb/)

> [!IMPORTANT] 省去数小时的音色设计。直接使用专业 Neuro Bass。
>
> KAN Samples neurofunk 音色包包含分层的 neuro bass one-shot 和设计好的音色铺底——使用本指南中的技术制作，可直接在你的下一次制作中叠加、切片和重采样。
>
> [浏览 KAN Neurofunk 音色包 →](https://kansamples.com/collections/products)
