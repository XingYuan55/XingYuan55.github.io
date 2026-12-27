---
title: "04. 如何切片 Amen Break"
weight: 4
---

> 原文：[How to Chop the Amen Break - Full Sampling & Resequencing Guide - KAN Samples](https://kansamples.com/blogs/learn/how-to-chop-amen-break)

[Drum Programming & Arrangement](https://kansamples.com/blogs/learn/drum-programming-arrangement)
›
切碎 Amen Break

快速回答

**如何切碎 Amen break**：将循环导入你的 DAW，运行瞬态检测将其切成单个击打，手动清理切片点，使每个标记都落在瞬态峰值上，将切片拖入采样器或 Drum Rack，按半音阶映射到 MIDI 音符上，然后将切片重新编排成一个新的节奏型。[Amen break](https://en.wikipedia.org/wiki/Amen_break) 是 1969 年一首放克曲目中一段 6 秒的鼓独奏，后来成为 jungle 和 drum and bass 的基石。对单个切片进行变调、与编程鼓叠加，以及时间拉伸，能让结果超越简单的重放。

学会如何切碎 Amen break 是任何从事 jungle、drum and bass 或 breakcore 的制作人的必经之路。其源头是 1969 年由 [Gregory C. Coleman](https://en.wikipedia.org/wiki/Gregory_Coleman) 为 [The Winstons](https://en.wikipedia.org/wiki/The_Winstons) 的曲目 "Amen, Brother" 录制的六秒鼓声。当 1990 年代初的 jungle 制作人开始采样它、将其升调至 160 BPM 并切成碎片时，他们无意中创造了一整个流派的节奏基础。Drum and bass、jungle、breakcore、hardcore——它们的鼓 DNA 都可以追溯到那六秒的音频。

本指南讲述的是将这一段鼓 break 变成一代音乐的工作流程。如何切片、如何重新编排、如何超越其源头——以及同样的技术如何适用于任何你想改造成新东西的鼓循环。

## Amen Break 的历史

原始录音：1969 年，The Winstons 发行了一首名为 "Amen, Brother" 的灵魂乐与放克 B 面曲。[Gregory C. Coleman](https://en.wikipedia.org/wiki/Gregory_Coleman) 在曲目中段演奏了一段六秒的鼓独奏。这张唱片销量平平，Coleman 于 2006 年在贫困中去世，从未收到过这段后来成为音乐史上被采样最多的音频片段之一的版税。

1986 年，一个名为 "Ultimate Breaks and Beats" 的采样库将 Amen break 与其他经典鼓独奏一同收录。嘻哈制作人开始使用它。到 1990 年代初，英国 jungle 制作人——尤其是 [4 Hero](https://en.wikipedia.org/wiki/4_Hero)、[Shy FX](https://en.wikipedia.org/wiki/Shy_FX) 以及 Reinforced Records 团队——拿过这段 break，将其升调至 160-170 BPM，并开始把它切成单个击打以自由地重新编排。

由此产生的工作流程成为 [jungle](https://en.wikipedia.org/wiki/Jungle_music) 乃至 drum and bass 的基础。像 [Shy FX 的 "Original Nuttah"](https://en.wikipedia.org/wiki/Original_Nuttah)（1994）这样的曲目展示了切碎的 Amen 最具影响力的形态。几年之内，几乎每一首 DnB 曲目都包含直接的 Amen 采样、其切碎变体，或一段旨在模仿其感觉的编程节奏型。

这段文化背景在
[Nate Harrison](https://en.wikipedia.org/wiki/Nate_Harrison)
2004 年的视频论文《Can I Get An Amen?》中有详尽记录，该文追溯了这段 break 从一首放克 B 面曲到在 jungle、drum and bass 和 breakcore 中扮演角色的历程——如果你想了解这套工作流程的背景，这是必看内容。

法律状况很复杂。The Winstons 的版权从未得到妥善执行，这段 break 已被用于数千首曲目中而未经授权。2015 年的一次众筹活动为
[Richard Spencer](https://en.wikipedia.org/wiki/Richard_Spencer_(musician))
（The Winstons 尚在世的主唱）筹集了 24,000 英镑，这更多是一种道义上的表示，而非法律意义上的付款。

**今天如何使用 Amen：** 法律地位仍不明确。对于商业发行，稳妥的做法是：要么只把这段 break 当作学习工具，要么使用现代的免版税再创作——由完全拥有录音版权的采样开发商录制的 Amen 风格鼓循环。大多数现代专业 DnB 曲目使用的都是这类再创作，而非 1969 年的原始音频。

## 为什么循环切片很重要

三十年来，鼓循环切片一直是地下电子音乐的核心技术，原因有三：

**编程无法企及的特质。** 在真实房间里录制的现场鼓手具有质感、房间环境声以及细微的时值变化，这些都是编程鼓难以复现的。对那段录音进行采样，让你能够以这些特质为基础进行构建，而不是试图去伪造它们。

**节奏上的可能性。** 一旦循环被切片，你就可以把这些切片重新编排成原鼓手从未演奏过的节奏。90 年代的 jungle 制作人正是这样从同一段六秒的 Amen break 音频中提取出数十种节奏型的。

**音高上的可能性。** 每个切片都有音高——它可以被调音、移调，也可以与其他不同调性的切片叠加。以不同音高演奏的 Amen break 会变成旋律性内容，而不仅仅是节奏性内容。

![一位制作人在工作站上对鼓 break 波形进行切片](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_23.jpg)

三十年来，凭耳朵和眼睛对 break 进行切片，始终是 jungle 和 DnB 制作中的一项基础仪式。

## 如何切片 Amen Break——分步指南

通用工作流程在所有 DAW 中都是一样的。具体工具各有不同，但步骤是通用的。

▸ 如何切片鼓循环

1

导入循环并设置速度

将循环拖入你的 DAW。大多数切片工作流程都希望先将循环的速度与工程速度匹配——要么对它进行时间拉伸以适配（DnB 为 174 BPM），要么将工程设置为匹配原始速度。对于 Amen 风格的切片，你通常希望工程速度在 170-174 BPM，并将循环升调以适配。

2

运行瞬态检测

你 DAW 的瞬态检测算法会扫描音频，并在每次鼓击的起始处放置切片标记。在 Ableton 中：将片段拖入 Drum Rack，右键选择“Slice to New MIDI Track”。在 FL 中：Edison 的“Slice at”功能。在 Logic 中：Quick Sampler 的切片模式。该算法能正确完成 80%。

3

手动调整切片点

剩下的 20% 至关重要。放大波形并检查每个切片点。移动标记，使其正好位于每个鼓击的瞬态峰值处——不要提前或滞后。这是大多数初学者会跳过的一步。做得好，你的切片会有完美的冲击力；做得敷衍，就会出现咔哒声和软弱的起音。

4

将切片映射到采样器

每个切片都会被映射到一个 MIDI 音符——因此第一个切片从 C1 播放，第二个从 C#1 播放，第三个从 D1 播放，依此类推。现在你就拥有了一副半音阶的鼓切片键盘，可以通过 MIDI 以任意顺序演奏。

5

重新编排切片

使用这些切片编写一个新的 MIDI 模式。这是创意环节。原始 Amen break 顺序：1-2-3-4-5-6。新的 jungle 模式：1-3-2-5-4-6-2-1。同样的六个切片以不同顺序排列，就是一个全新的鼓点模式，同时保留了原版的性格。

6

处理与叠加

一旦你的切片模式运行正常，就把它当作一个分轨来处理。应用 EQ 使其融入混音。叠加编程的 sub kick 以增加低频重量。添加处理——失真、饱和、混响。切片模式是基础，而不是成品。

## 瞬态检测——当算法出错时

现代 DAW 中的瞬态检测算法很好用，但并非万无一失。常见的失败模式：

**缓慢的起音会迷惑算法。** 起音时间较长的镲片撞击和军鼓击打可能导致算法把切片标记放得太晚，切掉击打的开头。解决办法：手动将标记向前移动到音频的实际起点。

**快速连续的多次击打可能被合并。** 两次非常接近的军鼓击打（大约 30ms 以内）有时会被检测为一次击打。通过在它们之间添加切片标记来手动拆分。

**持续音会被当作瞬态。** 如果你的鼓循环中有镲片铺底或持续的 ride 节奏型，算法可能会把切片标记放在这些持续音的中间。删除这些误报标记。

**两遍法：** 先运行瞬态检测以获得一个起点。然后手动逐一检查每个切片标记。这比完全靠耳朵从头切片更快，也比单纯信任算法准确得多。

## 对单个切片进行移调

一旦每个切片都映射到 MIDI 音符，你就可以通过触发不同的音符以不同音高演奏它。这是现代切片工作流程中最未被充分利用的技术之一。

将军鼓切片向上移调一个八度，会得到一个“高音军鼓”击打，很适合用作加花或 ghost note。将 kick 向下移调几个半音，会把它变成更深沉、更低的 kick，可以与原始版本叠加。同一个套鼓部件在三个不同音高下，就变成了你套鼓中的三个不同鼓元素。

在 Ableton 的 Simpler 中（切片到 MIDI 之后），每个 pad 都有自己的音高控制。在 FL Studio 的 FPC 中，每个 pad 都有音高和调音旋钮。在 Logic 的 Quick Sampler 中，可以按切片设置音高范围。充分利用这些功能——你单个切片后的 break 仅通过音高就能产生几十个不同的鼓元素。

## 将切片与编程鼓叠加

专业的 DnB 工作流程很少单独使用切碎的 break。它会将切碎的 break 与编程鼓元素叠加——通常是一个干净的超低频 kick、一个叠加的 snare 脆响，以及额外添加的 hi-hat 节奏型——从而将采样鼓的音色特质与编程鼓的精确性结合起来。

▸ 典型的切碎 + 编程混合设置

切碎的 Break（基础）

重新编排的切碎节奏型作为主要的节奏基础。通过 EQ 聚焦中频（在 100 Hz 左右做高通以去除浑浊的低频，在 6 kHz 左右做低通以控制刺耳感）。这一层提供音色特质和律动感。

Sub Kick（重量感）

一个干净合成的 sub kick（带音高包络的正弦波）放在主要的 kick 击打点上。在时间上与 break 中的 kick 切片对齐。补充切碎 break 所缺乏的低频重量感。详见[鼓音色设计指南](https://kansamples.com/blogs/learn/drum-sound-design)。

叠加 Snare（脆响）

在切碎 break 的主要 snare 击打点上额外叠加一个 snare 采样（或分层设计的 snare）。补充老式采样 snare 常常缺乏的现代脆响和冲击力。在瞬态层面进行时间对齐。

额外 Hats（细节）

在切碎 break 现有 hats 之上添加编程的 hi-hats。让你能够独立于 break 控制 hi-hat 节奏型——当 break 的 hats 较稀疏，或你想要更密集、更现代的 hi-hat 编排时非常有用。

![一位制作人在录音室中将采样的 break 鼓与编程元素进行叠加](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_24.jpg)

现代 DnB 很少单独使用切碎的 break——叠加的 sub kicks 和 snare 脆响垫在下方，以增加重量感和清晰度。

## 时间拉伸技术

对切片后的 break 进行时间拉伸，可以让你在不改变音高的情况下改变速度，或在不改变速度的情况下改变音高。两者对于适配源素材都很有用。

录制速度约为 136 BPM 的 Amen break 需要加速到 160-180 BPM 才能用于 DnB。简单粗暴的方法——直接加快播放——会升高音高并改变鼓的音色特质。专业的方法是进行时间拉伸，保留原始音高。

不同的 DAW 有不同的拉伸算法。
[Ableton 的 Warp 模式](https://www.ableton.com/en/manual/audio-clips-tempo-and-warping/)：Beats 模式是鼓的标准选择，Complex Pro 适用于更激进的拉伸。
[FL Studio 的时间拉伸](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/editor_timestretching.htm)：Edison 或 Sampler/Audio Clip 的拉伸模式。
[Logic 的 Flex Time](https://support.apple.com/en-gb/guide/logicpro/lgce85cba98c/mac)：用于鼓的 Flex Beats 模式。

激进的拉伸（超过原始速度的 50%）会引入伪影。一些制作人会刻意利用这些伪影——将 Amen break 拉伸到半速后那种颗粒感十足的时间拉伸特质，本身就是 halftime DnB 和 breakcore 中可辨识的声音。

## 各 DAW 专属的切碎工作流程

### Ableton Live

将你的鼓循环拖入 MIDI 轨道。右键点击片段并选择
“Slice to New MIDI Track”。弹出的对话框让你选择按瞬态、按节拍分割或手动分割。选择 **transient** 以获得自然的
分割点。结果：一个新的 MIDI 轨道，其中包含一个 Drum Rack，每个 pad 对应一个切片，外加一个按原始顺序播放这些切片的 MIDI 片段。

接下来，你可以自由编辑 MIDI 片段。移动音符、改变哪个切片在何时播放、添加力度变化。Drum Rack 本身也完全可编辑——
你可以为每个切片调整音高、为每个 pad 添加效果，并调换切片的位置。

### FL Studio

将鼓循环拖到 Playlist 上。右键点击并选择
**“Slice to...”**，或使用 Edison 编辑器的切片功能。
Edison 可以按瞬态切片，并将每个切片导出为单独的音频
文件，或将所有切片发送到采样器。

专门的切片工作流使用
[Slicex](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins/Slicex.htm)
——FL 专为切片循环设计的采样器。Slicex 自动检测
瞬态，允许手动调整，并提供每个切片的音高、滤波
和包络控制。它是三款 DAW 中最强大的切片工具。

### Logic Pro

将鼓循环拖入轨道。打开
[Quick Sampler](https://support.apple.com/en-gb/guide/logicpro/lgce4dd6dd1f/mac)
插件并将循环拖入其中。Quick Sampler 的
**Slice mode** 会自动检测瞬态，并创建一个由切片组成的半音阶
键盘。每个切片都有各自的音高、包络和滤波
控制。

或者，使用 Logic 的 Flex Time 在音频轨道上检测瞬态，
而无需转换为采样器——这有助于在保持循环为音频的同时，
仍能在时间上微调单个击打的位置。

## 超越 Amen——其他经典 Break

Amen 是最著名的那个，但它远不是唯一值得
了解的经典 break。以下每一个都已被采样数千次，并产生
独特的节奏感。

The Funky Drummer

James Brown 的鼓手
[Clyde Stubblefield](https://en.wikipedia.org/wiki/Clyde_Stubblefield)
在 1970 年的曲目“Funky Drummer”中演奏了这段 8 小节 break。它是嘻哈历史上
被采样最多的鼓 break。比 Amen 更松散、更放克，
常用于黄金时代嘻哈和 trip-hop。

The Apache Break

出自
[Incredible Bongo Band](https://en.wikipedia.org/wiki/Incredible_Bongo_Band)
1973 年翻唱的“Apache”。以通鼓和康加鼓为主。它是早期嘻哈的
基础，也是 breakbeat 科学的奠基性采样。

The Think Break

出自
[Lyn Collins](https://en.wikipedia.org/wiki/Lyn_Collins)
1972 年的曲目“Think (About It)”。包含鼓声以及著名的 vocal
“yeah”和“woo”采样，这些采样被广泛用于嘻哈、jungle 和
DnB。

The Soul Pride Break

又是 James Brown——1969 年的器乐曲“Soul Pride”包含一段有力的
鼓 break，曾被用于 jungle 和 breakcore。比 Funky Drummer 更紧凑、
更快。

如需了解值得掌握的经典 breakbeat 完整清单，
[WhoSampled](https://whosampled.com/)
记录了这些 breakbeat 在数千首曲目中的每一次有据可查的使用——它是研究每个 breakbeat 在不同年代和流派中如何被运用的宝贵资源。

## 常见的切片错误

**完全信任自动切片器。** 瞬态检测能帮你完成 80%。最后 20% 需要手动清理。切片后的 breakbeat 出现咔哒声、起音微弱或击打重复，全都源于跳过了手动调整这一步。

**只使用切片后的鼓。** 完全由切片 breakbeat 构建的曲目听起来很过时。现代 DnB 和 dubstep 会将切片 breakbeat 与编程的 sub kick 和现代 snare 层叠加。breakbeat 提供个性；编程元素提供现代的重量感和清晰度。

**在不做时间拉伸的情况下将 breakbeat 加速到极端速度。** 将原始的 Amen 录音从 136 BPM 加速到 174 BPM 会使其音高升高约 25%。得到的鼓声听起来像花栗鼠。调整 breakbeat 速度时务必使用时间拉伸——除非你特意想要升调效果，否则要保留音高。

**在商业发行中使用受版权保护的 breakbeat。** Amen break、Funky Drummer 和其他经典采样存在未解决的版权问题。对于商业作品，请使用专业采样开发商提供的现代免版税重制版本——它们听起来基本一模一样，且没有法律风险。

## 要点总结

▸ 本指南需要记住的内容

1. Amen break 是 1969 年一段 6 秒的鼓演奏，它成为了 jungle、DnB、breakcore 以及一代英国电子音乐的基础。
2. 切片是指将 loop 切成单个击打，然后将其作为 MIDI 重新编排。每个主流 DAW 都具备此功能。
3. 瞬态检测能帮你完成 80%。手动清理是专业与业余结果之间的差别。
4. 一旦映射到 MIDI，每个切片都可以独立地进行变调、叠加和处理。同一套鼓件在不同音高下会成为不同的鼓元素。
5. 专业工作流程会将切片 breakbeat 与编程元素叠加——sub kick 提供重量感，叠加的 snare 提供冲击力，编程的 hi-hat 提供细节。
6. 调整速度时使用时间拉伸以保留音高。激进的拉伸会产生伪影，你可以有意利用它们。
7. 不止于 Amen：Funky Drummer、Apache、Think、Soul Pride——都是值得了解的经典 breakbeat，它们带来丰富的多样性。
8. 对于商业作品，请使用经典 breakbeat 的免版税重制版本，而非原始的受版权保护的采样。声音基本一模一样；法律风险为零。

## 可直接重新编排的预切片 Breakbeat 素材

从零开始切片 breakbeat 能教会你这门手艺。但一旦你理解了它，使用预切片素材工作会快得多。专业的采样包提供已经分离好、可直接映射的单个击打——跳过整个瞬态检测和清理阶段。

**KAN Samples 的定位：**
[KAN Samples DnB 音色包](https://kansamples.com/collections/products) 既包含原始鼓循环（用于完整切片练习），也包含预先切分好的 break 素材（单个击打音色，可直接拖入采样器并重新编排）。
免版税、专业录制，不存在法律灰色地带。

## 继续鼓编程支柱

▸ 本支柱的下一部分

[鼓编程中心 →](https://kansamples.com/blogs/learn/drum-programming-arrangement)
[如何编程 DnB 鼓组 →](https://kansamples.com/blogs/learn/how-to-program-dnb-drums)
[重采样技术 →](https://kansamples.com/blogs/learn/resampling-techniques-daw)
[采样中心 →](https://kansamples.com/blogs/learn/sampling-guide-producers)
[鼓组叠层 →](https://kansamples.com/blogs/learn/layering-drums-weight-impact)

### 预先切分、可直接重新编排的 Break

KAN Samples DnB 音色包既包含可从零开始切片的完整鼓循环，也包含可直接拖入采样器的预切分 break 素材——免版税、无 Amen break 法律问题，随时可用于你的下一次制作。

[浏览 KAN DnB 音色包 →](https://kansamples.com/collections/products)
