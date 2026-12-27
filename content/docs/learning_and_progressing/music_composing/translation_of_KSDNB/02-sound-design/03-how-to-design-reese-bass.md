---
title: "03. 如何为 Drum and Bass 设计 Reese Bass"
weight: 3
---

> 原文：[How to Design a Reese Bass - Drum and Bass Sound Design Guide - KAN Samples](https://kansamples.com/blogs/learn/how-to-design-reese-bass)

> [!NOTE] 快速回答
> **如何制作 reese bass：**叠加两到三个失谐的锯齿波振荡器，将它们送入一个低通滤波器，并在截止频率上使用慢速 LFO，塑造放大器包络以获得持续的音色，在下方叠加一层干净的 sine wave sub，对 reese 在 100 Hz 附近做高通处理，以免与 sub 冲突，加入失真或饱和以增加颗粒感，然后重采样以固化结果。振荡器之间的失谐正是产生标志性流动感和呼吸感的原因。

懂得如何制作 reese bass 是 drum and bass 中最具代表性的声音设计技能。每一位在这个流派中工作过的制作人都做过一个、复制过一个或采样过一个。它最早于 1988 年出现在一张 Detroit techno 唱片上，经过 90 年代 jungle 的演变，此后一直是 DnB 的声音骨架。学会如何制作 reese，你就能立刻理解 DnB 贝斯设计的一半。

本指南从零开始构建这个音色，并深入讲解其工作原理。读完之后，你将确切知道每个参数为何重要、每个阶段该听什么，以及如何避免那些让百分之九十的自制 reese bass 听起来单薄或浑浊的错误。

## 简史——Reese 从何而来

这个声音以[Kevin Saunderson](https://en.wikipedia.org/wiki/Kevin_Saunderson)命名，他使用的制作化名是 "Reese"。1988 年，他以这个名字在 KMS Records 发行了一首名为 "Just Want Another Chance" 的曲目。那条贝斯线——在 Casio CZ-5000 上用两个失谐锯齿波构建——成为了电子音乐史上被采样最多的声音之一。

在整个 1990 年代，jungle 和早期 DnB 制作人直接从 Saunderson 的唱片中采样原始的 Reese bass，将其降调、切片、处理。等到 DnB 成熟为现代形态时，reese 已经变成了一种合成模式，而非单个采样——一份任何制作人都能在任何合成器中从零重建的配方。

这份配方正是你即将学到的内容。

![昏暗录音室中，合成器屏幕上显示着失谐的锯齿波振荡器](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_11.jpg "reese 不是你能偶然碰到的声音——它是一份有着固定操作顺序的配方，而每一位在 DnB 中工作的制作人都已将其内化。")

> [!TIP]
> **既然可以采样，为什么还要自己做一个？**有两个原因。第一，你能完全掌控音色、流动感和混音——采样来的 reese 是已经固化、无法逆转的决定。第二，每一种现代 DnB 贝斯技术（neuro growls、halftime weight、dubstep wobbles）都是 reese 工作流程的后代。干净地做出一个 reese，你就为其他一切打下了基础。

## 如何制作 Reese Bass——分步讲解

本教程不依赖特定合成器。这些参数名称在 Serum、Vital、Synth1、Ableton 的 Operator/Wavetable、FL 的 Sytrus 和 3xOsc、Logic 的 ES2 中都很常见——基本上任何具备减法合成能力的合成器都适用。特定插件的路径将在下文介绍。

#### ▸ 经典 reese bass 构建顺序

{{% steps %}}

### 两个失谐锯齿波振荡器

从两个设置为同一八度的锯齿波振荡器开始。两者都调到满音量，声像居中。有些制作人喜欢用三个振荡器来获得额外的宽度和重量——两个是最低要求，三个是上限，再多声音就会变得不连贯。锯齿波是必须的：它提供了滤波器所需的谐波内容。

### 设置失谐量

将第二个振荡器稍微失谐——通常比第一个高 5 到 15 音分。如果你有第三个振荡器，就把它失谐到比第一个低 5 到 15 音分。这是整个音色中最重要的单个参数。失谐太少（低于 3 音分），振荡器听起来就像一个肥厚的锯齿波。失谐太多（超过 25 音分），它们听起来就像两个跑调的音符。最佳点是你能听到缓慢的拍频、呼吸般的运动——那种拍频就是 reese。

### 带缓慢 LFO 的低通滤波器

将两个振荡器都送入低通滤波器。把截止频率设在低中频区域的某个位置——从 500 Hz 左右开始，然后凭耳朵调整。共振适中，大约 20-30%。现在添加一个缓慢的 LFO 来调制滤波器截止频率。把 LFO 速率设为一个小节到四个小节循环之间——缓慢的运动，而不是抖动。LFO 深度应该让截止频率扫动几百 Hz，不要更多。这赋予了 reese 不断演变、近乎有机的感觉。

### 振幅包络塑形

Attack 设为零——音符开始时 reese 应该立即发声。Decay 要短，Sustain 设为 100%——你希望贝斯在音符持续期间保持满电平。Release 要短，也许 50-100 ms——长到足以让连续音符之间不产生咔嗒声，短到足以让贝斯不会渗入下一个 kick 鼓的击打。

### 添加正弦波 Sub 层

创建第二个乐器：一个干净的正弦波，演奏相同的音符，比 reese 低一个八度。这是你的 sub。它提供了 reese 本身所不具备的重量——reese 是中频声音，sub 是基础。将两者分层，可以把它们发送到同一个 MIDI 片段，或者从同一个 MIDI 部分触发 sub。有些制作人使用低一个八度的 sub；另一些则保持在同一个八度。两种都试试。

### 为混音呈现而滤波

这一步区分了能在各种系统上良好呈现的 reese 和在系统上变成一团泥的 reese。对 reese 本身在 100 Hz 左右做高通滤波——这去掉了现在由 sub 处理的低频。对 sub 在 120 Hz 左右做低通滤波——这使它保持干净，不侵入 reese 的领域。两者应该重叠大约 20 Hz，且没有可听见的间隙。没有这一步，reese 和 sub 会争夺同一片频率空间，结果就是浑浊。

### 按口味调整失真

在 reese 层（不是 sub 层）上，添加一个 saturation 或 distortion 插件。根据你想要的声音，可以选择磁带饱和、软削波，或者更具侵略性的 waveshaper。这里使用 distortion 的目的不是制造侵略感——而是丰富谐波。它会增加中高频内容，帮助 reese 在小尺寸音箱上穿透混音。要克制使用。过量的话，这个音色就会变成 neuro bass，而不是 reese。

### 重新采样并确定下来

一旦音色调整到位，就把它重新采样为音频片段。将合成器、sub、滤波器和失真渲染为每个音符或每个乐句一个音频文件。现在你不再需要为实时合成消耗 CPU，可以对整个音频应用进一步处理，也可以把声音确定下来。重新采样是专业 DnB 制作人的做法——它锁定决策，并推动曲目向前推进。

{{% /steps %}}

> [!TIP]
> **失谐量就是一切。**如果你的 reese 听起来不对，却又说不出原因，失谐量几乎总是罪魁祸首。在低音播放时缓慢扫动它，聆听拍频变得有趣但又不混乱的那一刻。这个时刻在每个调性和每个音符长度下都不同——它是一个感觉参数，而不是数值参数。

## 音频示例 - 干净版与处理后

聆听 reese 在每个阶段如何变化。相同的音色、相同的音符，从原始振荡器输出一直到最终处理后的混音。

> [!NOTE] 阶段 1：原始失谐锯齿波
>
> 两个锯齿波振荡器，8 音分失谐，无滤波器，无包络塑形。拍频清晰可闻，但声音刺耳且未经混音处理。

> [!NOTE] 阶段 2：加入滤波器和 LFO
>
> 低通滤波器设在 500 Hz，截止频率上使用缓慢的 LFO。声音开始有 reese 的感觉——在流动、有生命力，但仍然缺少重量感。

> [!NOTE] 阶段 3：加入正弦 sub 层
>
> 在低一个八度的位置加入 sub 层。这个音色现在具有全频段的重量感，在俱乐部系统上也能很好地还原。

> [!NOTE] 阶段 4：为混音还原而滤波
>
> reese 上做 100 Hz 高通，sub 上做 120 Hz 低通。两个层不再互相打架，低频变得清晰明确。

> [!NOTE] 阶段 5：加入失真并重新采样
>
> 在 reese 层上加入软削波以丰富谐波。最终音色重新采样为音频。这就是 reese 在成品曲目中应有的样子。

## 插件路径 - 在你的 DAW 中构建 Reese

每个 DAW 都自带可以构建 reese 的原生插件，无需安装其他任何东西。以下是各自的路径。

### Ableton Live

使用 **Operator** 或 **Wavetable** 来制作 reese 本身。在 Operator 中，将两个振荡器设为锯齿波形状，将第二个失谐 8-12 音分，经过内置滤波器，设为低通并带适度共振。给滤波器频率添加一个 LFO。对于 sub 层，使用 **Operator** 加一个低一个八度的正弦振荡器，或者复制 MIDI 轨道并使用第二个实例。

对于滤波和失真，Ableton 的 **EQ Eight** 负责 reese 的高通和 sub 的低通。**Saturator** 或带 drive 参数的 **Drum Buss** 都可用于最终的失真阶段。使用返回轨道和内置音频录制进行重采样——或者使用 **Freeze and Flatten** 工作流将音色固化为音频。

### FL Studio

FL 自带的 **3xOsc** 几乎就是为这个任务而生的——一个实例中有三个振荡器，每个都可以独立失谐。将三个都设为锯齿波，第一个保持在 0 cents，第二个失谐到 +8 cents，第三个失谐到 -8 cents。通过设为低通并带共振的 **Fruity Filter** 进行路由。在滤波器截止频率上使用 **Fruity LFO** 实现缓慢调制。

对于 sub，使用第二个 **3xOsc** 实例，只用一个低一个八度的正弦波。**Fruity Parametric EQ 2** 负责高通和低通的分频。**Fruity Soft Clipper** 或 **Fruity Waveshaper** 用于失真。使用混音器通道上的 FL **Edison** 录音器进行重采样，或者将 pattern 渲染为音频再重新导入。

### Logic Pro

Logic 的 **ES2** 是自然之选——它内置三个振荡器，每个都可独立调音。将振荡器 1 和 2 设为锯齿波，将 Osc 2 失谐约 10 cents，让 Osc 3 静音或将其用作第三个锯齿波。使用内置滤波器设为低通，并用 ES2 的 LFO 1 调制截止频率。

对于 sub，使用第二个 **ES2** 实例，只用一个正弦振荡器，或者使用正弦模式的 **Retro Synth**。**Channel EQ** 负责分频，**Overdrive** 或 **Phat FX** 用于失真阶段。Logic 的 **Bounce in Place** 命令让重采样变得毫不费力——选中轨道，按 Control+B，音色几秒钟内就变成音频文件。

> [!TIP]
> **第三方替代方案：**如果你想在任何 DAW 中使用相同的工作流，[**Serum**](https://xferrecords.com/products/serum) 或免费的 [**Vital**](https://vital.audio/) 都能很好地构建这个音色——两者都内置多振荡器 unison 模式（将 Unison 设为 2 或 3 个声部，设置 Detune 旋钮，一步就能完成第 1 和第 2 步）。免费选项：Daichi Laboratory 的 **Synth1**，二十多年来一直是首选的免费减法合成器。

![在 DAW 中工作、打开多个显示器并开着贝斯合成器插件和 EQ 的制作人](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_12.jpg "每个 DAW 都自带从零构建 reese 的工具——音色是可移植的，工作流并不绑定于任何单一生态。")

## 常见的 Reese Bass 错误

这些是让大多数自制 reese 听起来业余的陷阱。避开它们，你就已经领先于大多数制作人了。

> [!WARNING]
> **失谐过度。**最常见的错误。新手制作人把失谐调到 30 或 40 cents，以为越多越好，结果得到两个听起来跑调而非厚实的振荡器。将失谐保持在 5 到 15 cents 之间。如果你需要更多宽度，就添加第三个振荡器，而不是把现有的两个失谐得更激进。

> [!WARNING]
> **完全没有 sub 层。**单独的 reese 在 80 Hz 以下的能量非常少。没有 sub，贝斯在耳机里听起来很有力，但在俱乐部系统上会消失。sub 层不是可选项——正是它让贝斯能够正确呈现。

> [!WARNING]
> **让 reese 和 sub 重叠。**如果你不对 reese 做高通、不对 sub 做低通，两层就会占据相同的 60-200 Hz 区域，结果会浑浊且不清晰。这个分频是专业感贝斯线与业余贝斯线之间的区别。

> [!WARNING]
> **失真过多。**失真属于 reese，但要适度。如果推得太狠，reese 就不再像 reese，而开始像 neuro bass——那是一种有效的声音，但属于另一种。经典的 reese 需要颗粒感，而不是侵略性。

> [!WARNING]
> **不做重采样。**实时合成是设计声音的工具。一旦你得到了想要的声音，就把它定下来。那些让 reese 作为实时 MIDI 乐器穿过十条效果器链的制作人，最终会遇到 CPU 问题，并且无法继续做决定。尽早重采样，然后处理音频。

## 变体——从经典音色出发可以走向哪里

一旦你构建出一个干净的 reese，同样的工作流程就能衍生出几十种变体。这个音色是起点，而不是终点。

**Half-time reese：**同一个音色，以 half-time 速度演奏，LFO 运动更慢。常见于现代氛围和 liquid DnB。

**滤波自动化 reese：**用 DAW 时间线上手绘的滤波器截止频率自动化替代慢速 LFO。创造出编排好的运动，与鼓点同步，而不是在下面自由运行。

**音高化 reese stab：**短包络（快速 amp decay，无 sustain），作为节奏性 stab 演奏而不是持续音符。Bukem 风格的 liquid DnB 和 rolling sub-roller 曲目常用这种方法。

**Reese 转 growl：**把重采样后的 reese 作为自定义波形加载进波表合成器。现在你可以像扫描波表一样扫描 reese，这是从经典 reese 走向现代 neuro bass 设计的路径之一。

## 要点总结

#### ▸ 本指南中需要记住的内容

1. reese 由两到三个失谐的锯齿波振荡器通过低通滤波器构成。这就是核心配方。其余一切都是精修。
2. 失谐量是最重要的参数。5-15 cents 是工作范围。正确的数值是听起来像缓慢拍频、而不是混乱不协和的那个。
3. 滤波器截止频率上的慢速 LFO 赋予 reese 不断演变的有机运动。LFO 应该以小节为周期循环，而不是以拍为单位。
4. 始终在下面叠加一个干净的 sine sub。单独的 reese 在 80 Hz 以下没有重量。sub 才是让它正确呈现的关键。
5. 对 reese 在 100 Hz 左右做高通，对 sub 在 120 Hz 左右做低通。这个分频能防止两层互相打架，是干净低频与浑浊低频之间的区别。
6. 失真会增加谐波成分，帮助贝斯穿透小音箱。要谨慎使用——过量会让 reese 变成 neuro bass。
7. 尽早重采样。把音色渲染成音频，再在此基础上处理。实时合成用于设计，而不是用于完成作品。

## 捷径：使用预先设计好的 Reese

从零开始制作 reese bass 是核心制作技能，但每位 DnB 制作人也都有装满预先设计好的 reese loop 和 one-shot 的文件夹，当灵感需要快速推进时就会拿来用。这两种工作流程相辅相成——想要别人没有的声音时用合成，想要保持势头时用采样。

> [!TIP]
> **KAN Samples 的用武之地：**KAN Samples 的 DnB 音色包包含专为叠加、切片和处理而设计的 reese bass one-shot 和 loop。你可以把它们当作即插即用的起点，叠加在你自己的合成作品之下，或者用你按照本指南制作的音色进行采样替换。无论哪种方式，你都能直接进入创作环节。

## 继续探索声音设计支柱

reese 是 DnB 贝斯设计的基础。接下来的深度内容将把这一基础延伸到 neurofunk 领域、dubstep 贝斯设计，以及驱动现代贝斯音色的调制技术。

> [!TIP] 本支柱的下一部分
> - [声音设计中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/01-sound-design-dnb-dubstep/)
> - [合成类型详解 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/02-synthesis-types-explained/)
> - [如何设计 Neuro Bass →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/04-neurofunk-bass-design/)
> - [调制大师课 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/08-modulation-lfo-envelopes/)
> - [DnB 低频混音 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/04-mixing-low-end-bass-kick-dnb/)

> [!IMPORTANT] 跳过制作。直接放入专业 Reese。
>
> KAN Samples 的 DnB 音色包包含专为叠加、切片和重采样而设计的 reese bass loop 和 one-shot——使用本指南中的确切技术制作，可直接放入你的下一个工程。
>
> [浏览 KAN DnB 采样包 →](https://kansamples.com/collections/products)
