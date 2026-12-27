---
title: "02. 电子音乐鼓组编程基础"
weight: 2
---

> 原文：[Drum Programming for Electronic Music - Beginners' Full Guide - KAN Samples](https://kansamples.com/blogs/learn/drum-programming-fundamentals)

> [!NOTE] 快速回答
> **电子音乐初学者的鼓编程**是指在 DAW 的网格上编排单个鼓击——通过步进音序器或钢琴卷帘窗。基本原理：kick 在第 1 拍（全时值风格在第 3 拍，半时值风格在第 3 拍），snare 在第 2 和第 4 拍，hi-hat 在 8 分或 16 分音符上。把机械化的节奏型变成有音乐性的节奏型的关键是**力度变化**、**ghost notes**、**swing** 和**人性化处理**（微小的时序偏移，偏离网格）。

DAW 中的鼓网格是现代音乐制作中最基础的界面，也是电子音乐初学者进行鼓编程的自然起点。每一行对应一种鼓，每一列对应一个节拍细分，点击单元格即可添加一个鼓击。新制作人在第一次制作时就会学会它。多年之后，这些制作人仍在不断发现让同一个网格产生鲜活而非机械的鼓声的方法。

本指南是连接这两种状态的工作知识。你需要了解的一切，都是为了编写出具有律动、重量感和个性的鼓型，而不是那种一眼就能看出是新手作品的敲入式僵硬感。

## 电子音乐初学者的鼓编程——读懂鼓网格

每个 DAW 都有编排鼓声的方式。界面各不相同，但概念是一样的：一个二维网格，行代表不同的鼓声，列代表时间。

时间以拍和细分来计量。4/4 拍的一小节有 4 拍；每一拍可细分为 2（8 分音符）、4（16 分音符）或 8（32 分音符）。在 DnB 速度（174 BPM）下，16 分音符是最常见的细分。在 dubstep 速度（140 BPM）下，有时会用 32 分音符处理 hi-hat 细节，其余部分用 16 分音符。

鼓击位于行与列的交点上。一小节第 1 拍的 kick 对应一个特定的单元格。每个 16 分音符上的 hi-hat 则是同一行中的 16 个单元格。

## Kick、Snare、Hi-Hat 的摆放惯例

地下电子音乐的鼓型遵循从[原声鼓演奏](https://en.wikipedia.org/wiki/Drum_kit)继承而来的宽松惯例。理解这些惯例能给你一个起点。有意识地打破它们，才是形成自己声音的方式。

#### ▸ 各鼓元素通常所在的位置

- **Kick Drum**：在 DnB 中：2 小节节奏型的第 1 和第 3 拍（带变化）。在 dubstep 半时值中：每小节的第 1 拍，偶尔在第 3 拍加强。kick 锚定节奏——其他一切都要相对于 kick 落点来感受。
- **Snare Drum**：在 DnB 中：每小节的第 2 和第 4 拍。在 dubstep 半时值中：每小节的第 3 拍（营造出标志性的半时值感觉）。snare 制造反拍——与 kick 相对的“离拍”脉冲，赋予节奏推拉感。
- **Hi-Hats**：闭合踩镲：通常落在每个 8 分音符或 16 分音符上，提供节奏质感和向前的推进力。开放踩镲：谨慎使用，通常落在反拍上，或在乐句末尾作为单个重音。踩镲层是节奏个性最集中的地方。
- **打击乐**：沙锤、拍手、边击、打击乐循环——放在任何能增添律动的位置。通常与主脉冲形成切分。在 DnB 和 dubstep 中，打击乐是最灵活的元素，也是为节奏型注入标志性特征最容易的地方。

## 力度变化——最大的单项升级

力度是每个 MIDI 音符被敲击的强度，用 0 到 127 的数值表示。真正的鼓手不可能每一下军鼓都敲出完全相同的力度。而一台被编程成这样的真实鼓机听起来会很机械——你的耳朵会把这种完美的均匀识别为非人演奏，从而将其忽略。

解决办法是有意地改变每一下鼓击的力度。不是随机改变——而是有音乐性地改变。主要击打（强拍）用较高力度。鬼音和反拍用较低力度。踩镲上做细微变化（比如在一小节内交替使用 110 和 75），营造出这是演奏出来的节奏型而非输入出来的节奏型的感觉。

#### ▸ 一个可用的起始力度模板

| 项目 | 内容 |
| --- | --- |
| 主要 kick / snare 击打 | 力度 100-120。这些是结构性节拍——它们需要占据主导。 |
| 鬼音 snare 和鬼音 kick | 力度 30-60。能被感受到但不会突出听到——它们增添质感，而非焦点。 |
| 正拍上的闭合踩镲 | 力度 90-100。略高于中等，形成清晰的骨干脉冲。 |
| 反拍上的闭合踩镲 | 力度 60-80。低于正拍踩镲——这是演奏踩镲节奏型的自然感觉。 |
| 开放踩镲 / crash 重音 | 力度 100-120。这些是刻意的时刻——它们应该跳出来。 |
| 打击乐重音 | 变化幅度很大。用力度在打击乐节奏型中制造节奏趣味。 |

> [!TIP]
> **捷径：**如果你的 DAW 支持，把力度自动化画成曲线，而不是逐个音符设置。在 Ableton、FL Studio 和 Logic 中，你可以用图形方式塑造力度曲线——几秒钟就能得到看起来自然的力度变化。

![一位制作人在 DAW 的鼓网格中绘制力度曲线](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_20.jpg "手动塑造力度是把输入进去的鼓变成有演奏感节奏型的最快方法。")

## 鬼音——节奏型中的隐藏质感

鬼音是放在主要节拍之间的极低力度击打。在 funk 和爵士鼓演奏中被大量使用，在 DnB 编程中绝对必不可少。它们单独听几乎听不见，但堆叠在更响的击打之间时，会营造出繁忙、有演奏感的鼓声。

经典摆位：在主 snare 击打前后紧邻的 16 分音符上放置 ghost snare 击打。在 174 BPM 的 DnB 节奏型中，这意味着在第 1 拍的第 4 个 16 分音符上放一个 ghost snare（正好在主 snare 所在的第 2 拍之前），再在第 2 拍的第 2 个 16 分音符上放一个（正好在其之后）。这些音符的力度在 30-50 之间——单独听几乎察觉不到，但能给 snare 带来机械编程所缺乏的尾音和滚奏感。

Ghost kick 的原理相同——在主 kick 之间加入力度极低的 kick 击打，增添隆隆感和向前推进的动力。带着这个思路去听 [Goldie](https://en.wikipedia.org/wiki/Goldie)、[LTJ Bukem](https://en.wikipedia.org/wiki/LTJ_Bukem) 或 [Photek](https://en.wikipedia.org/wiki/Photek) 的经典 DnB 曲目，你就会开始到处听到 ghost notes。

## Swing 与 Shuffle——偏离网格的感觉

纯粹的网格是完全笔直的——每个反拍音符都精确落在两拍的正中间。真正的鼓手不会这样演奏。他们倾向于把反拍音符稍微延后，营造出更有音乐性的 swing 或 shuffle 感觉。

大多数 DAW 都有 swing 设置，可以按百分比自动延后反拍音符。**0% swing** 是严格的网格。**50% swing** 意味着反拍音符正好落在两拍之间。**高于 50%** 意味着反拍音符被逐步延后，形成那种独特的 shuffle 感觉。

对于 DnB，hi-hat 上使用轻度 swing（52-56%）很常见。对于 dubstep，swing 通常施加在打击乐上，而不是主 kick 和 snare——后者保持锁定在网格上以保证冲击力。某些流派（drill、garage）使用重度 swing（60-65%）。对于地下 DnB 和 dubstep，在 hat 和打击乐上使用细微的 swing 是标准做法。

## 偏离网格的时序——何时手动微调音符

除了 DAW 层面的 swing，专业的鼓编程者还会手动把单个音符推离网格来营造感觉。提前 5ms 落下的 kick 听起来紧迫。延后 5ms 落下的 snare 听起来松弛。这些被称为**微时序**调整。

谨慎使用时，微时序能彻底改变鼓节奏型的感觉。用得过多，节奏型就会散架。先从每小节试验一两个关键音符开始——通常是 snare 或某个关键打击乐击打——向任一方向调整 5-15ms。仔细听这个微小的偏移对律动产生了什么影响。

> [!WARNING]
> **kick 是神圣的。**不要在 DnB 和 dubstep 中对 kick 鼓做微时序调整。它锚定着整首曲子，其时序上的任何漂移都会立刻被听出来。可以自由调整 snare、hat 和打击乐——kick 保持在网格上。

## 鼓机 vs MIDI 编程

把鼓放进 DAW 有两种方式：[鼓机](https://en.wikipedia.org/wiki/Drum_machine)和 MIDI 编程。这个区别很重要，因为它们适合不同的工作流程。

**鼓机工作流程：**使用硬件（或类似 [Roland TR 系列](https://www.rolandcloud.com/) 的硬件风格插件），通过敲击打击垫或按下步进按钮来实时构建节奏型。每个节奏型是一个固定小节，可作为 clip 触发。适合快速勾勒想法和现场演出，但在精细编辑方面灵活性较差。

**MIDI 编程工作流程：**将鼓击作为 MIDI 音符放在轨道上，用来触发鼓采样器（Ableton 的 [Drum Rack](https://www.ableton.com/en/manual/drum-racks/)、FL 的 [FPC](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins/FPC.htm)、Logic 的 [Drum Machine Designer](https://support.apple.com/en-gb/guide/logicpro/lgce58e0f4f3/mac)）。初始勾勒较慢，但编辑更精确——你可以移动单个音符、逐个调整每次击打的力度，并在整个节奏型中自动化参数。

大多数现代制作人采用混合方式：先通过打击垫指鼓勾勒初始节奏型（鼓机工作流程），然后编辑生成的 MIDI 进行细化（MIDI 编程工作流程）。

## 步进音序器 vs 钢琴卷帘

在 MIDI 编程中，处理鼓存在两种界面范式。

**步进音序器**显示横跨小节的单元格网格。点击单元格即可添加一次击打。快速、直接，契合鼓机思维。最适合构建每个音符都锁定在网格分割上的鼓节奏型。示例：FL Studio 的 Channel Rack、Ableton 的 [Drum Rack](https://www.ableton.com/en/manual/instrument-drum-and-effect-racks/#drum-racks)（clip 处于步进模式）、Logic 的 [Step Sequencer](https://support.apple.com/en-gb/guide/logicpro/lgce0b56a2c4/mac)。

**钢琴卷帘**显示垂直的键盘或鼓行列表，对应水平时间线。你可以将音符放在任意水平位置——在网格上、偏离网格、微时序——并可连续控制力度和长度。最适合添加律动感、ghost notes 和人性化处理。初始节奏型构建较慢。

专业工作流程是先在步进音序器中构建基础节奏型（快速），然后切换到钢琴卷帘视图添加力度变化、ghost notes 和微时序（精确）。

## 人性化处理技巧

人性化处理是让编程鼓听起来像真人演奏的一切手段的总称。上文涵盖的技巧——力度变化、ghost notes、swing、微时序——是核心工具箱。除此之外，还有两种技巧值得了解。

**采样交替。**为同一个鼓使用两到三个不同的采样（例如两个略有不同的 snare 采样），并在整个节奏型中交替使用。这可以避免“每个 snare 听起来都一模一样”的机械感，并模拟真实鼓每次击打之间略有差异的方式。Ableton 的 Drum Rack 内置了用于此目的的 [round-robin 采样选择](https://www.ableton.com/en/manual/instrument-drum-and-effect-racks/#chain-list)。

**力度映射采样层。**一个鼓槽位包含两个采样——低力度用安静采样，高力度用响亮采样。力度 30 触发柔和采样；力度 120 触发硬采样。原声鼓音色库就是这样工作的，这能为编程鼓组增添显著的真实感。

## 常见的鼓编程错误

> [!WARNING]
> **所有击打都使用最大力度。**这是初学者最常见的错误。每个击打都设为力度 127，听起来就像机器人。哪怕只有微小的变化（用 95-115 的范围代替全部 127），也是立竿见影的提升。

> [!WARNING]
> **没有 ghost notes。**只由主要击打构成的节奏型会显得稀疏而机械。每小节哪怕只加一两个低力度的 ghost snare 击打，也能让感觉从“打出来的”变成“演奏出来的”。

> [!WARNING]
> **过度 swing 的节奏型。**Swing 是微妙的。60% 以上的 swing 适合 garage 和 drill，但在直拍的 DnB 和 dubstep 中会显得不对。从 52-55% 开始，只有在该曲风需要时才往上推。

> [!WARNING]
> **整首曲子重复完全相同的节奏型。**再好的鼓节奏型，如果 4 分钟一成不变地重复也会变得无聊。每 8 或 16 小节变化一次节奏型——加入 fill、改变 hat 节奏型、去掉或添加 ghost notes。变化对于保持鼓的吸引力至关重要。

> [!WARNING]
> **把节奏型的灵魂量化掉了。**如果你用手指敲出一个节奏型，然后 100% 量化到网格上，就会毁掉你演奏出的感觉。量化到 50-80% 强度，或者干脆完全不动时序。

## 要点总结

#### ▸ 本指南中需要记住的内容

1. 基本的鼓网格是通用的。行代表鼓，列代表时间。每个 DAW 都有它的某个版本。
2. 惯例：kick 在第 1 拍（DnB 中还有第 3 拍），snare 在 DnB 的第 2、4 拍或 dubstep halftime 的第 3 拍，hats 在 8 分或 16 分音符上。
3. 力度变化是提升编程鼓组最快的方法。有意识地让每一次击打都有变化。
4. Ghost notes——主要击打之间的低力度击打——能增添那种将编程鼓与演奏鼓区分开来的质感。
5. Swing 会延迟反拍音符。DnB 和 dubstep 用微妙的（52-56%），garage 和 drill 用较重的（60% 以上）。
6. 可以自由地对 snare、hats 和打击乐做微时序调整。永远不要对 kick 做微时序——它是整首曲子的锚点。
7. 在步进音序器中构建基本节奏型（快）。在钢琴卷帘视图中添加感觉（精确）。
8. 每个鼓槽位使用多个采样（round-robin）以及力度映射层，以增加真实感。

## 专为编程打造的单次采样

鼓编程始于正确的声音。再好的节奏型配上平庸的采样听起来也平庸。专业设计的单次采样——具有恰当瞬态形状的 kick、兼具音色与噪声成分的 snare、具有真实衰减的 hats——决定了鼓声是“听起来还行”还是“有冲击力”。

> [!TIP]
> **KAN Samples 的定位：**[KAN Samples](https://kansamples.com/collections/products) 的单发采样包专为编程工作流程打造。每个 kick、snare 和 hat 都经过设计，能与其他声音干净地叠加，并能承受激进的力度变化而不散架。

## 继续鼓编程支柱

> [!TIP] 本支柱的下一项
> - [鼓编程中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/01-drum-programming-arrangement/)
> - [如何编程 DnB 鼓组 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/03-how-to-program-dnb-drums/)
> - [如何切碎 Amen Break →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/04-how-to-chop-amen-break/)
> - [为重量感叠加鼓声 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/07-layering-drums-weight-impact/)
> - [鼓声音设计 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/06-drum-sound-design/)

> [!IMPORTANT] 专为编程打造的鼓单发采样
>
> KAN Samples 的单发采样包专为鼓编程工作流程设计——kick、snare、hat 和打击乐能对力度变化、ghost notes 和人性化处理做出优美响应。
>
> [浏览 KAN 鼓采样包 →](https://kansamples.com/collections/products)
