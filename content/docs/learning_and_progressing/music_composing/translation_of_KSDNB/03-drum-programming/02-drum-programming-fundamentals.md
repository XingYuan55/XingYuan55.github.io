---
title: "02. 电子音乐鼓组编程基础"
weight: 2
---

> 原文：[Drum Programming for Electronic Music - Beginners' Full Guide - KAN Samples](https://kansamples.com/blogs/learn/drum-programming-fundamentals)

[Drum Programming & Arrangement](https://kansamples.com/blogs/learn/drum-programming-arrangement)
›
鼓编程基础

快速回答

**面向电子音乐初学者的鼓编程**是指在 DAW 的网格上对单个鼓击进行音序编排——可以通过步进音序器或钢琴卷帘窗完成。基础要点：kick 放在第 1 拍（全时值风格放在第 1 和第 3 拍，半拍风格放在第 3 拍），snare 放在第 2 和第 4 拍，hi-hat 放在 8 分音符或 16 分音符上。让机械化的节奏型变得富有音乐性的，是**力度变化**、**幽灵音符**、**swing（摇摆）**以及**人性化处理**（将微小时值偏移出网格）。

DAW 中的鼓网格是现代音乐制作中最基础的界面，也是电子音乐初学者进行鼓编程的自然起点。每一行对应一种鼓，每一列对应一个节拍细分，点击单元格即可添加一次鼓击。新制作人在第一次使用软件时就会学会它。多年之后，这些制作人仍在不断探索如何让同一个网格产生有生命力的鼓声，而不是机械的鼓声。

本指南正是连接这两种状态所需的实用知识。它涵盖了编写具有律动感、重量感和个性的鼓节奏型所需的一切，而不是那种一上手就暴露初学者身份的、生硬敲入的节奏。

## 面向电子音乐初学者的鼓编程——读懂鼓网格

每个 DAW 都有编排鼓声的方式。界面各不相同，但概念是一样的：一个二维网格，行代表不同的鼓声，列代表时间。

时间以拍和细分来度量。4/4 拍的一小节有 4 拍；每一拍可细分为 2（8 分音符）、4（16 分音符）或 8（32 分音符）。在 DnB 速度（174 BPM）下，16 分音符是最常用的细分。在 dubstep 速度（140 BPM）下，有时会用 32 分音符处理 hi-hat 细节，其余部分用 16 分音符。

鼓击位于行与列的交点上。一小节第 1 拍上的 kick 对应一个特定的单元格。每个 16 分音符上的 hi-hat 则是同一行中的 16 个单元格。

## Kick、Snare、Hi-Hat 的摆放惯例

地下电子音乐的鼓节奏型遵循一些从[原声鼓演奏](https://en.wikipedia.org/wiki/Drum_kit)继承而来的宽松惯例。理解这些惯例能给你一个起点。有意识地打破它们，才是形成自己声音的方式。

▸ 各鼓元素通常所在的位置

Kick 鼓

在 DnB 中：2 小节节奏型的第 1 和第 3 拍（带变化）。在 dubstep 半拍风格中：每小节的第 1 拍，偶尔在第 3 拍加强。Kick 锚定节奏——其他一切都要相对于 kick 落点来感受。

Snare 鼓

在 DnB 中：每小节的第 2 和第 4 拍。在 dubstep 半拍风格中：每小节的第 3 拍（营造出标志性的半拍感觉）。Snare 构成反拍——与 kick 相对的“离拍”脉冲，赋予节奏推拉感。

Hi-Hat

闭合 hi-hat：通常放在每个 8 分音符或 16 分音符上，提供节奏质感和向前的推进力。开放 hi-hat：谨慎使用，通常放在弱拍上，或作为乐句末尾的单个重音。hi-hat 层是大多数节奏个性所在之处。

打击乐

沙锤、拍手、边击、打击乐循环——放在任何能增添律动感的位置。通常与主脉冲形成切分。在 DnB 和 dubstep 中，打击乐是最灵活的元素，也是为节奏型注入标志性特征最容易的切入点。

## 力度变化——单项最大的升级

力度是每个 MIDI 音符被敲击的强度，用 0 到 127 的数值表示。真正的鼓手不可能每一下军鼓都敲出完全相同的力度。而一台被编程成这样的真实鼓机听起来会很机械——你的耳朵会把这种完美的均匀识别为非人类，然后将其忽略。

解决办法是有意地改变每一下鼓击的力度。不是随机地——而是有音乐性地。主要击打（强拍）用较高力度。鬼音和弱拍用较低力度。踩镲上做细微变化（比如在一小节内交替使用 110 和 75），营造出“演奏出来”而非“输入进去”的节奏型的感觉。

▸ 一个可用的起始力度模板

|  |  |
| --- | --- |
| 主要 kick / snare 击打 | 力度 100-120。这些是结构性拍点——它们需要占据主导。 |
| 鬼音 snare 和鬼音 kick | 力度 30-60。能感觉到但不突出——它们增添质感，而非焦点。 |
| 正拍上的闭合 hi-hat | 力度 90-100。略高于中等，形成清晰的骨架脉冲。 |
| 反拍上的闭合 hi-hat | 力度 60-80。低于正拍 hi-hat——这是演奏出来的 hi-hat 节奏型的自然感觉。 |
| 开放 hi-hat / crash 重音 | 力度 100-120。这些是刻意的瞬间——它们应该跳出来。 |
| 打击乐重音 | 变化幅度很大。用力度在打击乐节奏型内部制造节奏趣味。 |

**捷径：** 如果你的 DAW 支持，把力度自动化画成曲线，而不是逐个音符设置。在 Ableton、FL Studio 和 Logic 中，你可以用图形方式塑造力度曲线——几秒钟内就能得到看起来自然的力度变化。

![一位制作人在 DAW 的鼓网格中绘制力度曲线](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_20.jpg)

手动塑造力度，是把输入进去的鼓变成有演奏感节奏型的最快方法。

## 鬼音——节奏型中的隐藏质感

鬼音是放在主要拍点之间的极低力度击打。在 funk 和 jazz 鼓演奏中被大量使用，在 DnB 编程中更是绝对必不可少。它们单独听几乎听不见，但堆叠在更响的击打之间时，会营造出繁忙、有演奏感的鼓声。

经典的位置：把鬼音 snare 放在紧邻主要 snare 击打之前和之后的 16 分音符上。在 174 BPM 的 DnB 节奏型中，这意味着第 1 拍的第 4 个 16 分音符上放一个鬼音 snare（正好在第 2 拍主要 snare 之前），第 2 拍的第 2 个 16 分音符上再放一个（正好在其之后）。这些音符的力度在 30-50——单独听几乎察觉不到，但能给 snare 带来机械编程所缺乏的尾音和滚奏感。

鬼音 kick 同理——在主要 kick 之间放置极低力度的 kick 击打，增添隆隆感和向前推进的动力。带着这个思路去听 [Goldie](https://en.wikipedia.org/wiki/Goldie)、[LTJ Bukem](https://en.wikipedia.org/wiki/LTJ_Bukem) 或 [Photek](https://en.wikipedia.org/wiki/Photek) 的经典 DnB 曲目，你就会开始到处听到鬼音。

## 摇摆与切分——偏离网格的感觉

纯粹的网格是完全笔直的——每个反拍音符都恰好落在拍子正中间。真正的鼓手不会这样演奏。他们倾向于稍微延迟反拍音符，营造出更有音乐性的摇摆或切分感。

大多数 DAW 都有摇摆（swing）设置，可以按百分比自动延迟反拍音符。**0% swing** 是严格的网格。
**50% swing** 意味着反拍音符恰好落在拍子正中间。**高于 50%** 意味着反拍音符被逐渐延迟，营造出那种独特的切分感。

对于 DnB，hi-hat 上使用轻度 swing（52-56%）很常见。对于 dubstep，swing 通常施加在打击乐上，而不是主 kick 和 snare——它们保持锁定在网格上以保证冲击力。某些流派（drill、garage）使用重度 swing（60-65%）。对于地下 DnB 和 dubstep，在 hats 和打击乐上使用微妙的 swing 是标准做法。

## 偏离网格的时序——何时手动微调音符

除了 DAW 层面的 swing，专业鼓编程者还会手动将单个音符推离网格以获得感觉。提前 5ms 落下的 kick 听起来紧迫。延后 5ms 落下的 snare 听起来慵懒。这些被称为**微时序**（micro-timing）调整。

谨慎使用，微时序能彻底改变鼓型的感觉。用得太多，整个 pattern 就会散架。先从每小节试验一两个关键音符开始——通常是 snare 或某个关键打击乐击打——向任一方向调整 5-15ms。仔细听这个微小的偏移对律动产生了什么影响。

**kick 是神圣的。** 在 DnB 和 dubstep 中不要对 kick 鼓做微时序调整。它锚定着整首曲子，其时序上的任何漂移都会立刻被听出来。可以自由调整 snare、hats 和打击乐——kick 保持在网格上。

## 鼓机 vs MIDI 编程

将鼓放进 DAW 有两种方式：
[鼓机](https://en.wikipedia.org/wiki/Drum_machine)
和 MIDI 编程。这一区别很重要，因为它们适合不同的工作流程。

**鼓机工作流程：** 硬件（或硬件风格的插件，如 [Roland TR 系列](https://www.rolandcloud.com/)），你通过敲击打击垫或按下步进按钮来实时构建 pattern。每个 pattern 是一个固定的 bar，可以作为 clip 触发。适合快速勾勒想法和现场演出。在精细编辑方面灵活性较低。

**MIDI 编程工作流程：** 鼓击作为 MIDI 音符放在一条轨道上，触发鼓采样器（Ableton 的 [Drum Rack](https://www.ableton.com/en/manual/drum-racks/)、FL 的 [FPC](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins/FPC.htm)、Logic 的 [Drum Machine Designer](https://support.apple.com/en-gb/guide/logicpro/lgce58e0f4f3/mac)）。初始勾勒较慢，但编辑更精确——你可以移动单个音符、逐个击打调整力度、在整个 pattern 上自动化参数。

大多数现代制作人采用混合方式：先通过在打击垫上手指打鼓来勾勒初始 pattern（鼓机工作流程），然后编辑生成的 MIDI 进行细化（MIDI 编程工作流程）。

## 步进音序器 vs 钢琴卷帘

在 MIDI 编程中，鼓的工作存在两种界面范式。

**步进音序器**以网格形式显示整个小节中的单元格。点击单元格即可添加一次击打。快速、直接，适合鼓机思维。最适合构建每个音符都锁定到网格划分的鼓型。示例：FL Studio 的 Channel Rack、Ableton 的 [Drum Rack](https://www.ableton.com/en/manual/instrument-drum-and-effect-racks/#drum-racks)（片段处于步进模式时）、Logic 的 [Step Sequencer](https://support.apple.com/en-gb/guide/logicpro/lgce0b56a2c4/mac)。

**钢琴卷帘**以垂直键盘或鼓行列表对照水平时间线显示。你可以将音符放在任意水平位置——在网格上、偏离网格、微定时——并连续控制力度和长度。最适合添加律动感、幽灵音符和人性化处理。构建初始鼓型时较慢。

专业工作流程是：先在步进音序器中构建基本鼓型（快速），然后切换到钢琴卷帘视图添加力度变化、幽灵音符和微定时（精确）。

## 人性化处理技巧

人性化处理是一个统称，指所有让编程鼓听起来像真人演奏的方法。上文涵盖的技巧——力度变化、幽灵音符、swing（摇摆）、微定时——是核心工具箱。除此之外，还有两个技巧值得了解。

**采样交替。** 为同一个鼓使用两到三个不同的采样（例如两个略有不同的 snare 采样），并在整个鼓型中交替使用它们。这可以避免“每个 snare 听起来都一模一样”的机械感，并模拟真实鼓每次击打之间略有差异的特性。Ableton 的 Drum Rack 内置了用于此目的的 [round-robin 采样选择](https://www.ableton.com/en/manual/instrument-drum-and-effect-racks/#chain-list)。

**力度映射采样层。** 一个鼓槽位包含两个采样——低力度使用轻柔采样，高力度使用响亮采样。力度 30 触发轻柔采样；力度 120 触发响亮采样。原声鼓音源库就是这样工作的，这能为编程鼓组增添显著的真实感。

## 常见的鼓编程错误

**所有击打都使用最大力度。** 这是初学者最常见的错误。每次击打都是力度 127，听起来就像机器人。哪怕只有微小的变化（用 95-115 的范围代替全部 127）也是立竿见影的提升。

**没有幽灵音符。** 只包含主要击打的鼓型会显得稀疏而机械。每小节哪怕只有一两个幽灵 snare 击打，也能让感觉从“打出来的”变成“演奏出来的”。

**过度 swing 的鼓型。** Swing 是微妙的。60% 以上的 swing 适合 garage 和 drill，但在直拍的 DnB 和 dubstep 中会显得不对。从 52-55% 开始，只有当曲风需要时才往上推。

**整首曲子重复完全相同的鼓型。** 即使是很棒的鼓型，如果 4 分钟毫无变化地重复也会变得无聊。每 8 或 16 小节变化一次你的鼓型——添加加花、改变 hi-hat 型、去掉或添加幽灵音符。变化对于保持鼓的吸引力至关重要。

**把鼓型的灵魂量化掉。** 如果你用手指敲出一个鼓型，然后将其 100% 量化到网格，你就毁掉了自己演奏出的感觉。量化到 50-80% 的强度，或者完全保留原始时序。

## 关键要点

▸ 本指南需要记住的内容

1. 基础鼓组网格是通用的。行代表鼓，列代表时间。每个 DAW 都有它的版本。
2. 惯例：kick 在第 1 拍（DnB 中还有第 3 拍），snare 在 DnB 的第 2 和第 4 拍，或 dubstep 半速（halftime）的第 3 拍，hi-hat 在 8 分或 16 分音符上。
3. 力度变化是编程鼓组最快的升级方式。有意识地变化每一次击打。
4. Ghost notes（幽灵音符）——主击打之间的低力度击打——能增添质感，这正是编程鼓组与真人演奏鼓组的区别所在。
5. Swing 会延迟反拍音符。DnB 和 dubstep 用轻微的量（52-56%），garage 和 drill 用较重的量（60%+）。
6. 可以自由地对 snare、hi-hat 和打击乐做微时序（micro-time）调整。永远不要对 kick 做微时序调整——它是整首曲子的锚点。
7. 在步进音序器（step sequencer）中构建基础节奏型（快）。在钢琴卷帘（piano roll）视图中添加律动感（精确）。
8. 每个鼓槽位使用多个采样（round-robin），并使用力度映射（velocity-mapped）分层来增加真实感。

## 专为编程打造的单次采样（One-Shots）

鼓编程始于正确的声音。优秀的节奏型配上平庸的采样，听起来依然平庸。专业设计的单次采样——具有恰当瞬态形状的 kick、兼具音色与噪声成分的 snare、具有真实衰减的 hi-hat——决定了鼓声是仅仅“合格”还是真正“有冲击力”。

**KAN Samples 的定位：**
[KAN Samples](https://kansamples.com/collections/products) 的单次采样包专为编程工作流打造。每个 kick、snare 和 hi-hat 都经过设计，能与其他采样干净地叠加，并能承受激进的力度变化而不散架。

## 继续鼓编程支柱

▸ 本支柱的下一部分

[鼓编程中心 →](https://kansamples.com/blogs/learn/drum-programming-arrangement)
[如何编程 DnB 鼓组 →](https://kansamples.com/blogs/learn/how-to-program-dnb-drums)
[如何切碎 Amen Break →](https://kansamples.com/blogs/learn/how-to-chop-amen-break)
[为重量感叠加鼓组 →](https://kansamples.com/blogs/learn/layering-drums-weight-impact)
[鼓声音设计 →](https://kansamples.com/blogs/learn/drum-sound-design)

### 专为编程打造的鼓单次采样

KAN Samples 的单次采样包专为鼓编程工作流设计——kick、snare、hi-hat 和打击乐都能对力度变化、ghost notes 和人性化处理做出优美响应。

[浏览 KAN 鼓采样包 →](https://kansamples.com/collections/products)
