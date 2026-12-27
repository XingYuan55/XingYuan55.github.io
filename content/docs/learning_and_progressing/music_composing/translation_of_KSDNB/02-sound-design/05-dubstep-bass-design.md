---
title: "05. 如何制作 Dubstep Bass"
weight: 5
---

> 原文：[How to Make Dubstep Bass - Wobbles, Growls and Modern UK Bass Design - KAN Samples](https://kansamples.com/blogs/learn/dubstep-bass-design)

> [!NOTE] 快速回答
> **如何制作 dubstep bass：**叠加三层：一个干净的 sine sub 提供重量感，一个 midbass 层用 LFO 调制滤波器 cutoff（即 wobble），以及一个可选的音高或 formant 元素来增加个性。Wobble 的特征由 LFO 的波形和速率决定。现代 dubstep bass 在滤波器运动的同时使用 wavetable position，而最具侵略性的音色会通过 macro automation 或拼接重采样音色每两小节改变一次音色特征。

学习如何制作 dubstep bass 要从一个声音开始：wobble——一个随 halftime 鼓组节奏脉动、呼吸、开合的低音音符。自 2000 年代中期以来，wobble 一直是该流派的标志性特征，而构建它的技术也已相当成熟。但现代 UK dubstep 早已远远超越了每个 drop 只有一个静态 wobble 的做法。如今的 bass 音色会变形、变异，并在彼此之上叠加多种运动。

本指南拆解了 dubstep bass 的制作流程——从基础的 sub 加 wobble 音色，到定义了 Deep、Medic Music 和 Innamind 等厂牌当代发行作品的多层、不断变化的 bass 设计。

## Dubstep Bass 的解剖结构

大多数 dubstep bass 音色由三个不同的层组成，每一层各司其职。分别理解这些层，是刻意设计它们的第一步。

#### ▸ Dubstep bass 的三个层

- **Sub 层**：一个位于根音的干净正弦波，落在 30-80 Hz 范围内。sub 提供可感知的重量感——即 bass 中能在俱乐部音响系统上体现出来的部分。没有运动，没有调制——只有纯粹的低频能量。
- **Midbass / Wobble 层**：运动感所在的层。通常是一个 wavetable 或减法合成音色，用 LFO 调制滤波器 cutoff。位于 100-800 Hz 范围，提供 bass 的节奏感和呼吸感。这就是人们所认定的“dubstep 声音”的那一层。
- **个性层**：可选但越来越常见。第三层用于添加类似人声的 formant 特征、失真咬合感或音高调制——位于中高频到高频区域。正是这一层让现代 dubstep bass 彼此听起来各不相同。

![低音炮和录音室监听音箱，屏幕上加载着 dubstep 工程，显示分层的 bass 轨道](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_15.jpg "一个 dubstep bass 承担三项不同的工作——sub 重量感、midbass wobble、顶部的个性——把每一层当作独立的设计问题来处理，才能避免低频变成一团浑浊。")

## 如何制作 Dubstep Bass Wobble——Working Depth 中的 LFO 路由

Wobble 是 dubstep bass 的基础技术。该流派中的每一种变化都始于理解 LFO 如何调制滤波器 cutoff。把这一层做对，其他一切都能在其上构建。

#### ▸ 经典的 dubstep wobble 构建

{{% steps %}}

### 从谐波丰富的音源开始

两到三个锯齿波振荡器，或一个谐波丰富的波表。滤波器需要有频率可供处理——正弦波 wobble 不会产生可听见的 wobble，因为滤波器没有东西可以滤除。如果使用多个锯齿波，稍微失谐以增加厚度。

### 设置低通滤波器

低通滤波器，共振设为中等至较高（30-50%）。共振正是产生可听见峰值的原因，当 LFO 扫过截止频率时，你会听到这个峰值在移动。共振太少，wobble 听起来沉闷；太多，则会变得刺耳且不具音乐性。

### 将 LFO 路由到滤波器截止频率

将 LFO 与音乐时值同步——1/4、1/8 或 1/16 音符是经典的 dubstep 速率。LFO 越慢，wobble 之间的间隔越大；越快，则越具侵略性和节奏感。LFO 深度应让滤波器扫过较宽的截止频率范围——从底部约 200 Hz 到顶部 2-3 kHz。

### 谨慎选择 LFO 形状

wobble 的大部分个性就在这里。正弦 LFO 带来平滑、滚动的运动。方波带来硬性的开/关门控。锯齿波（向下）带来有力的下坠和缓慢上升。反向锯齿波带来缓慢建立和急剧下坠。Serum 或 Vital 中的自定义形状让你可以绘制自己的波形——现代 dubstep 设计师大部分时间都花在这里。

### 叠加 Sub

在 wobble 音色下方，放置一个干净的 sine sub，演奏相同音符但低一个八度。与 reese 和 neuro 设计一样，将 wobble 层在约 100 Hz 处高通，将 sub 在约 120 Hz 处低通。频率分割是让贝斯在混音中可用的关键。

{{% /steps %}}

## LFO 速率——自由速率与速度同步

是否将 LFO 与速度同步，是任何 dubstep 贝斯设计中最重要的早期决定之一。

**速度同步的 LFO**将 wobble 锁定到网格。每个 wobble 都与音乐时值对齐——1/4 音符、1/8 音符、附点值。这是现代 dubstep 中的主流做法，因为它让贝斯感觉与鼓组锁定在一起。缺点是可预测的节奏性——如果没有任何东西打破这种模式，同步的 wobble 可能会显得机械。

**自由速率 LFO**以固定的 Hz 频率运行，不与歌曲速度同步。wobble 会与鼓组相位漂移，创造出有机、不可预测的节奏。这在早期 dubstep 中更常见（想想早期的 Skream、Benga、Loefah），并且在现代作品中越来越多地被用来引入人性化。诀窍是找到相对于速度感觉合适的速率，同时又不变得无节奏。

> [!TIP]
> **将两者混合以增加个性：**在主 wobble 上使用速度同步的 LFO，在次要参数（滤波器共振、失真驱动、sub 音量）上使用自由速率 LFO。同步层让贝斯锁定到曲目；自由层增加有机变化，防止音色每一小节听起来都一模一样。

## 音高调制与 Growl

Wobble 赋予贝斯节奏性的运动感。音高调制赋予它人声般的、咆哮的特质。现代 dubstep 设计师通常会将两者结合使用。

将 LFO 或包络路由到振荡器音高，并设置较小的调制深度（5-30 音分，而不是整个半音）。音高会在 wobble 周期内上下摆动，在滤波器运动之上产生类似咆哮的质感。Truth、Boofy 和 Sleeper 等制作人大量使用这一技术——这些现代 UK dubstep 制作人的贝斯听起来鲜活、有呼吸感，而不只是机械地富有节奏。

你也可以直接在 DAW 时间线上自动化音高，在贝斯片段上绘制音高曲线。这能带来比 LFO 更具戏剧性、编排感更强的运动——适用于那种定义曲目 hook 的“说话”式贝斯线。

## 共振峰滤波——人声特质

共振峰滤波将人类语音的共振频率应用到贝斯音色上，赋予其人声特质。这与 neuro bass 设计中的方法相同，但在 dubstep 语境中的用法不同——通常更微妙，往往表现为静态的 EQ 形状，而不是主动调制的滤波器。

可使用的工具：[Ableton 的 Vocoder](https://www.ableton.com/en/live/all-new-features/vocoder/)（共振峰模式）、Krotos Dehumaniser、Native Instruments Mouth，或 [Serum](https://xferrecords.com/products/serum) 或 [Vital](https://vital.audio/) 中的共振峰部分。对于静态共振峰特质，使用参数均衡器在 600 Hz、1.2 kHz 和 2.5 kHz 处精心放置提升，即可模拟元音形状，无需专用插件。

## 自动化 vs LFO——何时使用哪一种

LFO 会循环。DAW 时间线中的自动化不会。这是根本区别，它决定了在任何给定情况下该选用哪一种。

**LFO** 用于贝斯下方持续、重复的 wobble——贯穿整个段落的稳定节奏脉冲。这应始终作为基础。

**自动化**用于戏剧性的一次性动作——打开 drop 的缓慢滤波器扫频、特定音符上的音高弯折、小节之间精心编排的音色变化。自动化让贝斯线感觉像是被创作出来的，而不是被振荡出来的。

最好的 dubstep 贝斯会同时使用两者。LFO 提供底层运动，自动化绘制在其上，引入打破 LFO 重复性的变化。只使用 LFO 的音色听起来像机器。只使用自动化的音色听起来费力。同时使用两者的音色则充满生命力。

## 构建每两小节变化一次的 Patch

现代 dubstep 贝斯设计超越了单一的静态 patch。最具辨识度的贝斯会在一个乐句的长度内不断变化——每两小节，有时每小节，音色都会发生转变。下面介绍如何构建这种效果。

**方法 1：宏自动化。**在你的合成器中把一个宏控制同时分配给四到五个参数——波表位置、滤波器共振、失真驱动、共振峰元音、LFO 深度。在两周期的时段内自动化这个宏。所有参数协调一致地一起移动，创造出一次戏剧性的转变。

**方法 2：多个音色拼接在一起。**用相同的根音构建两到三个完全不同的贝斯音色。将每一个重新采样为音频。在时间线上，每两小节在它们之间切换。这是当今占主导地位的做法——成品贝斯线是在音频层面由多个不同的音色构建而成的，而不是作为一个连续的 MIDI 声部演奏出来的。

**方法 3：小节层面的声音替换。**思路与方法 2 相同，但更细粒度——替换单个音符或半小节，而不是两小节的段落。Deep Medi 和 Innamind 一脉的制作人大量使用这种方法，他们的贝斯设计更偏质感，节奏上不那么统一。

![在 dubstep 编曲视图中横跨两小节乐句绘制的宏自动化轨道](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_16.jpg "现代 UK dubstep 贝斯线很少静止不动——宏自动化和拼接音色让音色特征在每一个两小节乐句中持续变化。")

## 音频示例 - Dubstep 贝斯阶段

> [!NOTE] 阶段 1：经典 LFO wobble
>
> 锯齿波源经过低通滤波器，配合 1/8 音符速率的正弦 LFO。这是基础性的 dubstep wobble——平滑、滚动、锁定于速度。

> [!NOTE] 阶段 2：自定义 LFO 形状
>
> 同一音色，用自定义绘制的 LFO 形状替换正弦波。wobble 现在具有鲜明的节奏特征——更有冲击力、更刻意。

> [!NOTE] 阶段 3：加入音高调制和共振峰
>
> 加入音高 LFO 和共振峰滤波器。贝斯现在在节奏性 wobble 之上具有人声般的咆哮特征。

> [!NOTE] 阶段 4：带 sub 的完整分层音色
>
> 三层全部叠加：sub、wobble 中频贝斯、特征层。已完成分频，可直接用于曲目。

> [!NOTE] 阶段 5：两小节转变
>
> 横跨两小节的宏自动化——波表位置、滤波器、失真和共振峰全部一起移动。贝斯在单个乐句内完成转变。

## UK Dubstep 贝斯设计的演变

了解现代 dubstep 贝斯的来源，有助于你在语境中定位自己的设计选择。贝斯工作流程经历了三个截然不同的时代，而每个时代的技术至今仍在使用。

**早期 dubstep（2003-2008）。**经典的 Skream、Benga、Loefah、Mala 时代。贝斯主要是减法合成的——单个锯齿波或方波经过低通滤波器，配合自由速率 LFO 调制。以现代标准来看，音色很简单。天才之处在于编曲以及贝斯周围的空间，而不在于音色的复杂度。听 Skream 的 "Midnight Request Line" 作为经典范例。

**中期 dubstep（2008-2012）。**贝斯开始占据中心舞台。波表合成器登场，制作人开始将 wobble 与音调元素叠加。Caspa、Rusko 以及 Tempa 厂牌的声音。贝斯拥有更多中频侵略性和更多节奏变化。在单个音色中使用多种 LFO 波形变得普遍。

**现代 UK dubstep（2012-至今）。**Deep Medi、Innamind、Tempa、Black Box 时代。贝斯设计转向纹理复杂度和动态变化。音色每一两小节就改变一次特性。共振峰滤波和人声式处理成为标准。在音频层面进行重采样变得与实时合成同样重要。可以听 Truth、Boofy、Sleeper、Compa 来了解这种当下声音的例子。

每个时代的技术都有其用武之地。经典的 Skream 风格 wobble 在现代曲目中听起来很有力量，恰恰是因为它不杂乱。现代 Truth 风格的变形贝斯，在追求经典 sub-roller 能量的曲目中可能会显得过时。将时代的技术与你曲目想要达成的目标相匹配。

## 常见的 Dubstep 贝斯错误

> [!WARNING]
> **让 sub 也 wobble。**最常见的初学者错误。调制 sub 层的滤波器会破坏基础重量感。sub 应该干净、静态、无调制。所有运动都发生在它上方的 midbass 层。

> [!WARNING]
> **滤波器共振太低或太高。**太低则 wobble 听不见——你能看到 LFO 在动，却听不到。太高则共振变得刺耳且不具音乐性。30-50% 的范围是能听到运动感的地方。

> [!WARNING]
> **只使用一种 LFO 波形。**曲目中每个 wobble 听起来都一样会扼杀能量。要么在不同段落之间改变 LFO 波形，要么在 LFO 之上自动化参数，要么制作多个音色并在它们之间切换。静态的 wobble 很快就会让人疲惫。

> [!WARNING]
> **忘记与 kick 的关系。**Dubstep 是 halftime——kick 落在第 1 和第 3 拍，snare 落在第 3 拍。wobble 需要为第 1 拍的 kick 留出空间。要么在 kick 击打时短暂地对 wobble 做门限，要么将贝斯侧链压缩到 kick。没有这一点，低频会变成一片浑浊。

> [!WARNING]
> **不做重采样。**与本专栏其他所有贝斯教程相同的教训。实时合成用于设计。一旦音色不错，就将其渲染为音频，然后在此基础上编辑和处理。试图把完整贝斯线当作实时合成器来演奏的制作人会卡住。

## 要点总结

#### ▸ 本指南需要记住的内容

1. Dubstep 贝斯由三层组成：干净的 sine sub、滤波器截止频率上带 LFO 的 wobble midbass、可选的用于共振峰或音高的特性层。
2. LFO 波形比其他任何参数都更能决定 wobble 的特性。Sine 平滑，square 硬朗，sawtooth 有冲击力，自定义波形用于其他一切。
3. 速度同步的 LFO 用于锁定网格的运动；自由速率的 LFO 用于有机漂移。两者混合使用以增加特性。
4. 音高调制增加 growl。在 wobble 之上加入少量（5-30 cents）可赋予贝斯人声般的特性。
5. 自动化能实现 LFO 无法做到的事——一次性的戏剧性变化、跨小节的演变、精心编排的音色性格转换。将两者结合使用。
6. 现代 dubstep 贝斯每两小节就会变化一次。可以通过宏自动化、多个拼接的 patch，或在小节层面进行声音替换来实现。
7. 永远不要让 sub 产生 wobble。sub 保持干净。所有运动都发生在中低频贝斯以及其上方的音色性格层中。

## 预先设计好的 Dubstep 贝斯——直接进入编曲阶段

Dubstep 贝斯设计值得你在合成器上投入时间，但它同样也受益于优质的素材。从预先设计好的 wobble 和 one-shot 入手，可以完全跳过合成阶段，让你自由专注于编曲、鼓组设计和混音。

> [!TIP]
> **KAN Samples 的定位：**KAN UK dubstep 音色包包含 wobble 循环、贝斯 one-shot 和设计好的音色性格元素——它们使用本指南中的技术制作，可直接用于叠加和切片。你可以将它们作为即插即用的起点，也可以随着合成技能的提升，用自己设计的声音进行采样替换。

## 继续探索声音设计支柱

> [!TIP] 本支柱的下一部分
> - [声音设计中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/01-sound-design-dnb-dubstep/)
> - [Neuro 贝斯设计 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/04-neurofunk-bass-design/)
> - [调制大师课 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/08-modulation-lfo-envelopes/)
> - [Dubstep 编曲指南 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/06-dubstep-track-arrangement/)
> - [低频混音 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/04-mixing-low-end-bass-kick-dnb/)

> [!IMPORTANT] 即插即用的 Wobble 与 One-Shot。直接进入 Drop。
>
> KAN Samples UK dubstep 音色包包含 wobble 循环、贝斯 one-shot 和设计好的音色性格元素——它们使用本指南中的技术制作，可直接用于你的下一次制作。
>
> [浏览 KAN Dubstep 音色包 →](https://kansamples.com/collections/products)
