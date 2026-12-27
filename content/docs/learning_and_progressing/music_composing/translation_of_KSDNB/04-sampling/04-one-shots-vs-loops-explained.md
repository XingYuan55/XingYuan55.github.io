---
title: "04. One-Shot 与 Loop 的区别"
weight: 4
---

> 原文：[One-Shots vs Loops - Sample Format Guide for Producers - KAN Samples](https://kansamples.com/blogs/learn/one-shots-vs-loops-explained)

> [!NOTE] 快速回答
> **One shots 与 loops 采样详解：one-shots 是单个音频事件（kick、snare、bass note、人声 "yeah"），通过 MIDI 单独触发，提供完全控制，但需要你自己构建 pattern。Loops 是预先编排好的音频段落（2 小节鼓 pattern、4 小节 bass riff），作为现成内容直接拖入，可加快工作流程，但节奏和编排决策已被固化。**鼓、叠层和关键 bass 用 one-shots；groove 参考、氛围和早期草稿用 loops。

打开任何现代采样包，你都会发现 one-shots 和 loops 的混合。one shots 与 loops 的选择是基于采样的制作中最根本的决策之一，它决定了你后续工作流程的走向。选对了，采样会加速你的工作；选错了，你会花上数小时与素材较劲。

本指南将拆解这两种格式的区别、各自适用的场景，以及如何在真实制作流程中结合使用它们。

## One Shots 与 Loops 采样详解——定义两种格式

这些术语被广泛使用，却很少被精确定义。以下是它们各自的真正含义。

#### ▸ One-shots 与 loops 对比

- **One-Shot**：单个音频事件，具有明确的起始和衰减。示例：一次 kick 鼓击、一个 snare、一个 bass note、一个人声词、一个钢琴和弦。通过 MIDI 单独触发——每次 MIDI 音符播放时，采样播放一次。制作人决定 one-shot 何时触发、触发频率以及以何种 pattern 触发。
- **Loop**：预先编排好的音频序列，设计为连续播放或作为整体块触发。示例：2 小节鼓 pattern、4 小节 bass riff、8 小节人声乐句、16 小节氛围纹理。按录制原样回放——制作人决定 loop 何时开始和停止，但不决定内部编排。

关键区别在于由谁做出节奏和音乐决策。使用 one-shots 时，制作人做出每一个决策。使用 loops 时，原始创作者做出了决策，制作人继承它们。

## One-Shots 何时提供更多控制

三种制作场景明显更青睐 one-shots。

### 鼓编程

用 one-shots 编程鼓 pattern，让你对 groove、力度、时值和 pattern 结构拥有完全控制。想要在 loop 未包含的某个特定 16 分音符上放一个 kick？用 one-shots 你直接加上即可。想要在小节内变化 snare 力度？用 one-shots 你可以独立调整每一次击打。想要把三个不同的 kick 采样叠成一个复合音色？用 one-shots 这很直接——把每个采样分别放到鼓机中各自的 pad 上即可。

制作技术型 DnB 或现代 UK dubstep 的制作人几乎总是使用 one-shot 来构建核心鼓组。这些流派所要求的节奏控制水平，与将预先编排好的 loop 作为主要鼓声来源的做法不相容。完整的编程工作流程见[鼓编程基础指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/02-drum-programming-fundamentals/)。

### 鼓的分层

鼓分层——即每次击打叠加多个采样，构建出具有深度和重量的复合鼓声——按定义就必须使用 one-shot。你无法有效地将两个节奏不同的鼓 loop 叠加在一起并期望得到连贯的结果。你可以将三个瞬态对齐的 kick one-shot 叠加成一个复合 kick，其冲击力比任何单个采样都更强。完整的分层工作流程见[鼓分层指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/07-layering-drums-weight-impact/)。

### 关键贝斯元素

曲目中的主贝斯通常需要是由 MIDI 触发的 one-shot，而不是直接拖入的 loop。这样你才能写出与你的具体旋律、调制和编曲选择相匹配的贝斯线。基于 loop 的贝斯适合做粗略草稿，但很少能进入成品曲目——一旦曲目结构确定下来，贝斯几乎总会被替换，或用 one-shot 重新演奏。

![制作人在硬件打击垫控制器上编程单个鼓 one-shot](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_36.jpg "one-shot 让制作人对每一个节奏决策负责——律动、力度、分层和 pattern 结构都从空白开始。")

## Loop 何时能加速工作流程

Loop 并不比 one-shot 低劣；它们在不同的场景中各有优势。

### 律动参考

当你开始制作一首曲目、需要锁定一种感觉时，拖入一个鼓 loop 能立刻给你一个完整的律动。你可以在 loop 之上编写贝斯和中频内容，确立曲目结构，之后再用在 one-shot 上编程的鼓来替换 loop 鼓。这个 loop 充当了脚手架——它让你比从零开始构建 one-shot 鼓更快地进入创作阶段。

### 氛围内容

Pad、drone、氛围纹理和实地录音作为 loop 比作为 one-shot 效果更好。你需要在曲目下方有持续的环境内容，而不是被触发的击打声。氛围 loop 可以贯穿整个段落播放而无需重新编排——拖进去，让它运行，段落就拥有了所需的深度。

### 构思创意

在曲目的早期阶段，当你只是在寻找合适的能量和方向时，loop 能让你快速实验。试一个鼓 loop。不行？换一个。找到了感觉对的律动？现在你可以开始围绕它构建曲目的其余部分了。这种快速迭代用 one-shot 来做会慢得多。

### 流派特有的感觉

有些流派具有特定的律动感，仅用 one-shot 很难编程出来而不丢失其特色——[jungle](https://en.wikipedia.org/wiki/Jungle_music)切片、经典[breakbeat](https://en.wikipedia.org/wiki/Breakbeat)节奏、某些 hip-hop swing 模式。使用 loop 能保留原始感觉；从零开始编程往往会削弱律动。

## 将 Loop 切分成 One-Shot

这两种格式并非严格分离——你可以在它们之间转换。最常见的转换方式是将 loop 切分成其组成的 one-shot，这样你就能兼得两者之长：既有真实录制 loop 的特色，又有单独触发击打的控制力。

工作流程：将 loop 导入具备切片功能的采样器（Ableton 的[Drum Rack](https://www.ableton.com/en/manual/instrument-drum-and-effect-racks/)、FL Studio 的[Slicex](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins/Slicex.htm)、Logic 的[Quick Sampler](https://support.apple.com/en-gb/guide/logicpro/lgce4dd6dd1f/mac)切片模式）。运行瞬态检测。此时 loop 已被切分成单独的击打，每一个都可以通过单独的 MIDI 音符触发。你可以重新编排它们、叠加它们、改变它们的音高——所有你能对 one-shot 做的事，都能应用到原始 loop 的音频上。

正是这一工作流程造就了 jungle 和现代 DnB——将 break loop 切分成其组成击打并重新编排。完整流程见[Amen break 切片指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/04-how-to-chop-amen-break/)。

## 用 One-Shot 构建律动 vs 直接放入 Loop

实际制作流程中的决策矩阵大致如下。

#### ▸ 决策矩阵：鼓组制作中 one-shot 与 loop 的选择

| 项目 | 内容 |
| --- | --- |
| 你正在勾勒早期想法 | **直接放入 loop。**速度比精确更重要。鼓组之后可以替换。 |
| 你正在制作一首完成的 DnB 曲目 | **使用 one-shot。**该流派所要求的细节程度需要逐个击打的控制。草稿阶段可放入 loop，最终版本则替换为编程的 one-shot。 |
| 你想要特定的 jungle/breakbeat 律动 | **将 loop 切分成 one-shot。**既保留原始录音的特色，又赋予你重新编排的控制力。 |
| 你需要环境音或氛围内容 | **使用 loop。**长时持续的素材作为连续音频比作为触发击打效果更好。 |
| 你正在叠加鼓组以增加重量感 | **只用 one-shot。**叠加需要精确的瞬态对齐——loop 无法做到这一点。 |
| 你需要打击乐加花或过渡 | **两者皆可。**loop 适合快速放入预制加花；one-shot 适合自定义设计。 |
| 你正在设计你的主 bassline | **通过 MIDI 触发的一次性采样。**你的贝斯的旋律和节奏应当匹配你曲目特定的编排，而不是沿用循环自带的模式。 |
| 你想要背景贝斯质感 | **循环也可以。**如果贝斯是作为背景质感而非主奏元素存在，基于循环的贝斯通常没问题。 |

## 循环的速度拉伸

当循环的速度与你的工程不同时，时间拉伸可以在不改变音高的情况下对其进行适配。现代算法对大多数音乐循环都能透明地处理这一点，只有在极端拉伸比例下才会出现可闻的伪影。

DAW 专属工具（在[采样翻转指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/04-sampling/03-how-to-flip-samples/)中介绍）会自动处理拉伸。Ableton 的 Warp 引擎、FL 的 Edison 拉伸、Logic 的 Flex Time——都能胜任这项工作。

主要考虑因素：**让循环的特性匹配其目标速度**。一个 100 BPM 的 hip-hop 循环被拉伸到 174 BPM 的 DnB，听起来会与原特性截然不同。鼓会变快，律动会变紧，原始感觉可能完全丢失。有时这正是你想要的；有时你需要从一开始就找一个更接近工程速度的循环。

> [!TIP]
> **经验法则：**在原始速度 ±20% 范围内拉伸通常是透明的。拉伸 ±50% 可闻但仍具音乐性。超出这个范围就需要有意的创作意图，因为伪影会成为声音的一部分。

![在 DAW 时间线上与其他轨道并排显示的鼓循环波形](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_37.jpg "预先编排好的循环会作为一个整体块拖入——用于快速草稿很方便，但其中的节奏和编排决策已经固化在音频里。")

## 采样包通常如何同时包含两者

大多数专业采样包——包括 KAN Samples——都会同时包含一次性采样和循环作为互补内容。这是有意为之。其预期是制作人会用一次性采样处理需要最大控制力的元素（鼓、关键贝斯、瞬态层），用循环处理受益于速度或自然感觉的元素（氛围内容、律动参考、草稿）。

来看一个典型的 KAN Samples DnB 采样包结构：

- **Drums 文件夹：**kick、snare、hi-hat、打击乐——全部为一次性采样，可单独触发
- **Drum Loops 文件夹：**采样包参考 BPM 下的 2-4 小节预编排鼓型
- **Bass 文件夹：**用于编写自己贝斯线的贝斯一次性采样，以及用于草稿或背景的贝斯循环
- **FX 文件夹：**单个 FX 击打（一次性采样）加上更长的氛围质感（循环）
- **Vocal 文件夹：**单个 vocal 一次性采样（"yeah"、"selecta"）加上更长的 vocal 乐句循环

这种结构映射了制作工作流程。每个类别都包含两种格式，因为在会话的不同阶段两者都需要。

## 同时使用两者的真实会话工作流程

以下是这两种格式在单个工程中通常如何结合使用。

#### ▸ 混合使用 one-shot 与 loop 的工作流程

{{% steps %}}

### 从鼓 Loop 开始

将鼓 loop 拖入工程以确立速度和律动。设置工程速度。此时这个 loop 只是你的占位符。

### 在 Loop 之上编写 Bass

使用 bass one-shot（或合成器），写出鼓 loop 所暗示的 bass 模式。loop 为你提供了写作的参照；bass one-shot 则让你完全掌控何时演奏哪些音符。

### 添加氛围 Loop

在 bass 和鼓的下方加入氛围 loop 以增加深度。Pad、drone、FX 质感。这些通常贯穿整个段落，无需替换。

### 用编程的 One-Shot 替换鼓 Loop

一旦曲目结构确立，就用 one-shot 编程的鼓替换占位的鼓 loop——kick、snare、hi-hat 逐个编程，加入力度变化、ghost notes 和人性化处理。这一步将草稿变成成品曲目。

### 在 Loop 元素之上叠加 One-Shot 鼓

可选地，将原始鼓 loop 以较低音量保留在混音中作为质感层（即“感觉”元素），而将 one-shot 编程的鼓作为上方的主要节奏内容。这样你既能获得 loop 的特质，又能获得编程鼓的精确性。

### 添加 FX One-Shot 作为点缀

FX one-shot（impact、riser、人声采样）放置在编曲中的特定时刻——drop、breakdown、过渡。这些对位置要求极高，需要单独触发。

{{% /steps %}}

最终工程会同时使用两种格式，各自承担最适合的角色。Loop 在草稿阶段承担了主要工作。One-shot 在收尾阶段承担了主要工作。最终结果兼具迭代的速度与收尾的精确。

## 格式选择中的常见错误

> [!WARNING]
> **整首曲目都用 loop。**完全由鼓 loop 构建的曲目听起来千篇一律且缺乏灵活性。你无法在各段落间变化模式，无法叠加自定义鼓，最终编曲与所有使用相同 loop 的人如出一辙。Loop 用于草稿和氛围——而非成品鼓组。

> [!WARNING]
> **从零开始全部用 one-shot 构建。**这是另一个极端。当 loop 本可以在 30 秒内给你一个草稿时，却花数小时编程 one-shot 鼓，是白费功夫。用 loop 找到感觉；需要控制时再切换到 one-shot。

> [!WARNING]
> **过度拉伸 loop。**一个 90 BPM 的 hip-hop loop 放到 174 BPM，与一个 165 BPM 的 loop 放到 174 BPM 是完全不同的东西。极端拉伸会大幅改变其特质。如果你发现自己总是在和某个 loop 的速度较劲，那就从一开始就找一个更接近工程速度的 loop。

> [!WARNING]
> **把 bass loop 当作成品 bassline 来用。**Bass loop 是草图工具和背景纹理素材。一首歌里的主 bass 几乎总是用 one-shot 重新编写，或从头合成，以匹配该曲目特定的编曲。把 loop 当作最终 bass 通常会让曲目听起来悬而未决。

> [!WARNING]
> **忽略元数据。**采样包会按类别标注 one-shot，按 BPM 和调性标注 loop。利用这些元数据——按 BPM 筛选 loop、按鼓组类型筛选 one-shot——能大幅缩短浏览时间。忽略元数据的制作人只能在数百个文件中盲目翻找。

## 要点总结

#### ▸ 本指南需要记住的内容

1. One-shot 是单独触发的单次击打；loop 是预先编排好的音频序列。
2. One-shot 提供完全控制。Loop 加快工作流程。两者都需要。
3. 用 one-shot 进行鼓组编程、叠层、瞬态层和关键 bass 元素。
4. 用 loop 进行构思草图、氛围内容、律动参考和背景 bass 纹理。
5. Loop 可以切分成 one-shot——既获得录音的音色特征，又拥有单次击打的控制力。
6. 时间拉伸可调整 loop 的速度。轻微拉伸（±20%）是透明的；激进拉伸会产生伪影，有时这些伪影正是想要的。
7. 真实的制作流程两者都用：早期构思用 loop，成品鼓组和关键元素用 one-shot。
8. 专业采样包同时包含两种格式，因为在制作的不同阶段两者都需要。

## 兼顾两种格式打造的采样包

每个 KAN Samples 采样包都包含 one-shot 和 loop，因为本指南中的工作流程两者都需要。鼓 one-shot 用于编程，鼓 loop 用于构思草图。Bass one-shot 用于编写 bassline，bass loop 用于背景纹理。这种结构假定你会在曲目的不同阶段使用两者。

> [!TIP]
> **KAN Samples 的定位：**[KAN Samples 采样包](https://kansamples.com/collections/products)围绕 one-shot/loop 的区分来构建。每个采样包都包含两种格式并配有恰当的标注——one-shot 按类别整理，loop 标注 BPM 和调性。根据你当前制作阶段的需要选择相应格式。

## 继续采样支柱

> [!TIP] 本支柱的下一部分
> - [采样中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/04-sampling/01-sampling-guide-producers/)
> - [使用采样包 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/04-sampling/02-how-to-use-sample-packs/)
> - [鼓组编程中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/01-drum-programming-arrangement/)
> - [工作流程中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/08-workflow-daw-tips/01-producer-workflow-tips/)
> - [重采样技术 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/04-sampling/05-resampling-techniques-daw/)

> [!IMPORTANT] 每个采样包都包含两种格式
>
> KAN Samples 采样包同时包含 one-shot 和 loop 作为互补内容——每种格式都有鼓击、bass 素材、FX 和氛围，其标注和结构与本指南中的工作流程相匹配。
>
> [浏览 KAN 采样包 →](https://kansamples.com/collections/products)
