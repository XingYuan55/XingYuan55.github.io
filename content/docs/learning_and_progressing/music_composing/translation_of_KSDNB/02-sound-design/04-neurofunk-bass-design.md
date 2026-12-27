---
title: "04. 如何制作 Neurofunk Bass"
weight: 4
---

> 原文：[How to Make Neurofunk Bass - Full Guide to Neuro Sound Design - KAN Samples](https://kansamples.com/blogs/learn/neurofunk-bass-design)

[声音设计与合成](https://kansamples.com/blogs/learn/sound-design-dnb-dubstep)
›
Neuro Bass 设计

快速回答

**如何制作 neurofunk bass：** 取一个波表合成器，用 LFO 或自动化调制 position 参数，将信号送入串联失真链（waveshaper → saturator → bitcrusher），在下方叠加一层干净的 sine sub，并在每个阶段进行重采样。最核心的操作是**波表扫描**——对 position 进行自动化，让谐波内容实时变化。共振峰滤波（formant filtering）赋予其类人声的特质。最终的音色通常由两到三层重采样音频拼接而成。

要弄明白如何制作 neurofunk bass，就得理解这种声音是一套工作流程，而不是单个音色。如果说 reese 是 DnB bass 的根基，那么 neuro bass 就是把这个根基推过二十年技术演进后的产物。它是现代技术型 DnB 的声音——那种不断变形、嘶吼、带有类人声低吼质感的声音，正是它定义了从 Noisia 到 Mefjus 再到 Current Value 的 neurofunk 制作人。和 reese 一样，它更像是一份配方，而非单一音色。

本指南将深入拆解现代 neuro bass 的工作流程。读完后，你将了解如何设置波表扫描、如何搭建一条既能增添个性又不破坏清晰度的失真链，以及如何像专业 neurofunk 制作人那样对音色进行分层与重采样。

## Neuro Bass 的定义

Neuro bass 本身并不是一种合成技术——它是一套围绕四个核心理念构建的工作流程。理解了这些，后续的整个流程就顺理成章了。

▸ Neuro bass 的四个决定性特征

通过音色变化产生运动感

Reese 通过滤波器扫频来产生运动。Neuro bass 则通过谐波内容的根本性变化来产生运动——波表 position 参数每小节会多次改变波形本身的形状。声音是在变形，而不只是被调制。

激进的谐波密度

Neuro bass 会叠加失真、饱和与波形整形，把谐波内容推到中频乃至更高频段。其结果是声音能穿透任何系统，并主导频谱中的中低频区域。

人声与共振峰特质

现代 neuro bass 常使用共振峰滤波或静态元音式 EQ 曲线，赋予其人声质感。即使没有使用任何人声采样，这个 bass 听起来也像在“说话”——“wow”、“yow”、“yeah”。

分层与重采样

一个完成的 neuro bass 几乎从来不是单个实时合成器音色。它是由两到三层重采样音频组成，每层独立处理后再合并。Sub、中低频和高频 bass 在工程中通常以独立的音频文件存在。

![波表合成器界面，neurofunk 制作工程中可见 position 自动化](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_13.jpg)

Neuro bass 是一套围绕四个理念构建的工作流程——position 扫描、谐波密度、共振峰特质和重采样分层——而不是一个可以保存和调用的单一音色。

## 如何制作 Neurofunk Bass——分步详解

本教程假设你使用的是波表合成器，例如
[Serum](https://xferrecords.com/products/serum)、
[Vital](https://vital.audio/) 或
[Ableton 的 Wavetable](https://www.ableton.com/en/live/all-new-features/wavetable/)。这些原理同样适用于其他波表引擎。

▸ 现代 neuro bass 的制作流程

1

选择一个富有动态变化的波表

波表本身承担了大部分工作。选择一个在其位置范围内能在不同波形形状之间清晰过渡的波表——普通的“锯齿波到方波”波表不会给你 neuro 的音色特征。Serum 的“Basic Shapes”库过于简单；去找名字类似“Growl”“Morph”的波表，或者 Cymatics、Tom Wolfe、Echo Sound Works 的设计师音色包。

2

设置波表位置调制

这是整个音色的核心。将 LFO 路由到波表位置，把 LFO 设为速度同步，速率为 1/4 或 1/8 音符。使用自定义的 LFO 形状——而不是简单的正弦波或三角波——在一个周期内包含多个峰值和阶梯。LFO 形状的复杂度正是让贝斯听起来富有节奏活力、而非机械振荡的关键。

3

构建串联失真链

在合成器内部（或作为通道上的插入效果），依次设置：先 waveshaper，再 saturator，最后可选 bitcrusher。每一级都会添加不同的谐波特征。波形整形添加奇次谐波和侵略感。饱和添加偶次谐波和温暖感。比特粉碎添加数字颗粒感和高频嘶嘶声。每一级都适度驱动——把某一级推得太狠，比温和地驱动三级更快毁掉音色。

4

在各级之间激进地做 EQ

失真会产生难听的低频和刺耳的高频。在失真链的每一级之后，放置一个 EQ，在约 100 Hz 处做高通、在约 8 kHz 处做低通。这样能让失真作用于中低频区域——也就是它听起来有音乐性的地方——并防止 sub 被破坏或高频变得刺耳。

5

添加共振峰滤波以获得人声特征

共振峰滤波器或元音滤波器模拟人类语音的共振频率。Krotos Dehumaniser、Ableton 的 Vocoder 或 Native Instruments Mouth 等插件提供可自动化或调制的元音位置。将驱动波表位置的同一个 LFO 也路由去驱动共振峰元音位置，就能创造出那种对现代 neuro 至关重要的“说话”质感。

6

叠加一个干净的 Sine Sub

到目前为止构建的 neuro bass 是一个中低频层。在它下面，放置一个位于根音的干净正弦波，根据你所在的音域，低一个八度或处于同一八度。sub 提供失真的中低频无法提供的基础重量感。规则与 reese 相同：neuro 在约 100 Hz 处高通，sub 在约 120 Hz 处低通。

7

重采样为音频

将中低频层导出为音频。将 sub 导出为音频。现在你得到的是两个音频分轨，而不是两个实时合成器音色。这正是 neuro 设计与其它贝斯工作流程的分水岭——一旦各层变成音频，你就可以对它们进行切片、倒放、故障化处理、用不同音色替换段落，并在采样级别进行编辑。

8

分层并替换段落

构建第二个 neuro 音色，使用不同的波表、不同的 LFO 形状、不同的失真平衡。也将其重新采样。现在在你的时间线上，用第二个音色的片段替换第一个音色的半小节或单个音符。现代 neuro bassline 是在音频层面由多个重新采样的音色拼接而成的——而不是作为一个连续的 MIDI 部分演奏。

## 音频示例 - 从零构建 Neuro

▶

阶段 1：原始波表配合 LFO 位置扫描

一个 growl 波表，其位置由阶梯式 LFO 调制。此时还没有失真——你能听到音色在变化，但声音干净且缺乏侵略性。

▶

阶段 2：加入失真链

Waveshaper、saturator 和 bitcrusher 串联，各级之间插入 EQ。声音现在具备了定义 neuro bass 的谐波密度和侵略性。

▶

阶段 3：加入共振峰滤波

添加共振峰滤波器，与波表位置一同自动化。贝斯现在具有人声特征——即使没有人生，也能听到元音形状。

▶

阶段 4：加入 sub 层与分频

在根音处添加正弦 sub。中频贝斯在 100 Hz 处高通，sub 在 120 Hz 处低通。全频段音色已准备好进行重新采样。

▶

阶段 5：两个重新采样的音色分层并拼接

两个完整的音色被重新采样，并在小节层面一起编辑——这正是成品 neuro bassline 在工程中的构建方式。

## 信号流 - 为什么效果器的顺序很重要

neuro 失真链的声音会因处理器的顺序而完全不同。相同的 waveshaper、saturator 和 bitcrusher 以不同顺序应用会产生不同的声音。理解信号流正是有意的声音设计与偶然的幸运之间的区别所在。

**Waveshaper 在前。** 波形整形会添加奇次谐波和侵略性。将其放在最前面意味着后续效果处理的是一个谐波丰富的源——饱和有更多素材可用，bitcrush 有更多高频内容可以变得粗糙。这是激进 neuro 音色的标准顺序。

**Saturator 在前。** 饱和会添加偶次谐波和温暖感。将其放在最前面会在更激烈的处理到来之前柔化源信号。结果是更具音乐性、侵略性更低的 neuro 声音——适用于 liquid neuro 和氛围 DnB，而非 tearout。

**每一级之间都加 EQ。** 失真在每一步都会产生难听的低频和刺耳的高频。在每一级失真之间放置 EQ，可以在伪影被下一级放大之前将其清理掉。跳过级间 EQ 是 neuro 音色听起来浑浊或刺耳的最常见原因。

**滤波器的位置。** 在链末端放置低通滤波器可以滚降高频中最严重的失真伪影。在失真之前放置低通，则截止频率的调制塑造的是一个相对干净的源，随后再被失真。这两种方法会产生非常不同的结果——对任何给定的音色都试试这两种。

**重排测试：** 当 neuro 音色听起来接近但还不太对时，先尝试重新排列效果器链，再调整各个参数。把 waveshaper 移到 saturator 之后。把滤波器放在末端而不是开头。同样的效果器以不同顺序排列，无需改动任何参数就能彻底改变音色。

## 重采样工作流程详解

大多数贝斯设计教程都只是顺带提到重采样。但对于 neuro 而言，它就是整个工作流程——值得深入拆解。

▸ 完整的 neuro 重采样链

1

第一遍：导出实时音色

当你的合成器音色连同所有实时调制和效果器都调好之后，按小节将其录制为音频文件。在 Ableton 中，使用返回轨道和内置音频录制功能。在 FL 中，在混音器通道上使用 Edison。在 Logic 中，使用 Bounce in Place。得到的就是你实时音色的音频版本。

2

第二遍：音频级处理

现在把重采样后的音频当作采样来处理。应用仅限音频的处理——对片段进行移调、将短片段倒放、通过时间拉伸增加颗粒感、对特定击打应用瞬态塑形。这些处理在实时合成器上无法完成，除非先将其固化。

3

第三遍：导出处理后的音频

再次重采样。新的音频文件包含了所有已固化的音频级处理，可以直接进行编辑和编排。大多数专业 neuro 贝斯线在进入最终混音时，都已经过两到三轮重采样。

4

建立个人采样库

把你重采样后的 neuro 击打保存到一个文件夹中。随着时间推移，你会积累起一个由自己设计的 one-shot 和短循环组成的素材库——这些素材可以在未来的制作中随时取用，无需从空白音色重新开始。专业制作人正是这样加速工作流程的。

**权衡取舍：** 每一轮重采样都会固化决策并减少灵活性。重采样太早，你会锁定可能还想修改的选择。重采样太晚，你就无法进行赋予 neuro 特色的音频级处理。最佳平衡点是在核心音色正确后就进行重采样，即使一些细节仍可微调。

![音频编辑界面，时间线上拼接了经过切片和重采样的贝斯层](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_14.jpg)

成品 neuro 贝斯线是在音频层面构建的——两到三轮重采样将实时合成器音色转化为可编辑的素材，你可以逐小节进行切片、替换和叠加。

## 值得研究的参考曲目

不做聆听的声音设计只完成了一半工作。以下这些制作人的贝斯设计定义了现代 neurofunk 的声音——把他们的曲目载入你的 DAW，必要时用 EQ 单独提取贝斯，研究他们在做什么。

Noisia

这支荷兰三人组在 2000 年代和 2010 年代确立了现代 neuro 贝斯的标准。聆听他们的 [Vision Recordings](https://en.wikipedia.org/wiki/Noisia) 作品目录。他们的贝斯音色是分层、重采样音色设计的教科书级范例。

Mefjus

一位奥地利制作人，其 bass 设计在该流派中堪称最精密的手术刀级别。作品发行于 Vision 和 Critical Music。尤其值得称道的是，他将 formant（共振峰）特性用于音乐表达，而非单纯制造冲击感。

Current Value

常驻柏林的制作人，处于 neurofunk 更硬核的一端。他的 bass 失真更重、节奏更具侵略性——是研究失真链能推到多远而不至于让声音崩塌的绝佳素材。

Black Sun Empire

荷兰三人组，在 Blackout Music 拥有长期的作品目录。他们的 bass 设计在经典 reese 工作流程与现代 neuro 技术之间取得平衡——如果你是从 reese 那篇文章来到本指南的，他们是很好的衔接素材。

## 常见的 Neuro Bass 错误

**使用了波表却从不调制 position。** 这是最常见的错误。如果 position 参数是静止的，你做的就不是 neuro bass——而是一个稍微花哨一点的减法合成音色。position 的移动才是全部意义所在。

**在单个阶段堆叠过多失真。** 把单个 waveshaper 推到最大，得到的声音既没有动态范围也没有清晰度。三个适度的失真阶段串联，能带来单个极端阶段无法比拟的深度、特性和谐波复杂度。

**失真阶段之间没有 EQ。** 如果各阶段之间没有 EQ，低频和超声波段的噪声会在每一步被放大。到链路末端，你得到的声音低频浑浊、高频刺耳。EQ 不是可选项——它是让整条链路保持音乐性的关键。

**脱离上下文设计 bass。** Neuro bass 占据巨大的频率空间。如果你孤立地设计它，放进曲目时它会吞掉你的 kick、中频和高频。设计时始终让鼓组同时播放，这样你才能听到还剩下多少空间。

**拒绝重采样。** 试图把 neuro bassline 做成一段连续的实时合成器演奏的制作人，最终会陷入 CPU 瓶颈和创作僵局。现代 neuro 既是合成学科，同样也是音频编辑学科。重采样、切片、替换。

## 关键要点

▸ 本指南需要记住的内容

1. Neuro bass 建立在波表扫描之上——自动化 position 参数，使声音的谐波内容每小节发生多次变化。
2. 失真链是串联的：waveshaper、saturator、bitcrusher，每个阶段之间插入 EQ。每个阶段适度驱动。三个温和的阶段胜过单个极端阶段。
3. Formant 滤波添加了定义现代 neuro 的人声特性。将 formant 与波表 position 一同自动化，才能让 bass“说话”。
4. 下方一条干净的 sine sub 是必不可少的。将 mid-bass 在 100 Hz 附近高通，将 sub 在 120 Hz 附近低通。
5. 成品 neuro bassline 是在音频层面构建的——重采样后的音色逐小节拼接而成，而不是作为一段连续的 MIDI 演奏。
6. 系统地研究参考曲目。Noisia、Mefjus、Current Value、Black Sun Empire——带着目的去听，而不只是享受。
7. 始终在上下文中配合鼓组设计。一个孤立听来惊艳的 neuro bass，在鼓组加入后往往会毁掉混音的其余部分。

## 用预设计的 Neuro 音色跳过音色搭建

Neuro 音色设计是电子音乐中最深奥的技艺之一。
制作人往往要花上数年时间才能熟练掌握这套工作流程。在你学习的过程中，专业设计的 neuro bass 循环和 one-shot 采样能让你专注于编曲、鼓组设计以及那些让一首曲子出彩的创意工作——而不是卡在单个音色补丁上耗费数小时。

**KAN Samples 的定位：** KAN neurofunk 音色包包含 neuro bass one-shot 采样和设计好的音色铺底，它们正是使用本指南中的工作流程制作的。把它们拖进来，与你自己的作品叠加，或者等你的音色补丁跟上之后用采样替换它们。

## 继续音色设计专栏

▸ 本专栏下一篇

[音色设计中心 →](https://kansamples.com/blogs/learn/sound-design-dnb-dubstep)
[如何设计 Reese Bass →](https://kansamples.com/blogs/learn/how-to-design-reese-bass)
[Dubstep Bass 设计 →](https://kansamples.com/blogs/learn/dubstep-bass-design)
[调制大师课 →](https://kansamples.com/blogs/learn/modulation-lfo-envelopes)
[在 DnB 中混音低频 →](https://kansamples.com/blogs/learn/mixing-low-end-bass-kick-dnb)

### 省下数小时的音色设计。直接拖入专业 Neuro Bass。

KAN Samples neurofunk 音色包包含分层的 neuro bass one-shot 采样和设计好的音色铺底——使用本指南中的技巧制作，可直接在你的下一次制作中叠加、切片和重采样。

[浏览 KAN Neurofunk 音色包 →](https://kansamples.com/collections/products)
