---
title: "04. 如何在 DnB 与 Dubstep 中处理贝斯与底鼓"
weight: 4
---

> 原文：[How to Mix Bass and Kick Drum in DnB and Dubstep - KAN Samples](https://kansamples.com/blogs/learn/mixing-low-end-bass-kick-dnb)

> [!NOTE] 快速回答
> **混音 DnB 曲目中的贝斯和底鼓归结为四条规则：将 100 Hz 以下的所有内容保持为单声道以适配俱乐部系统播放；对底鼓和贝斯进行频率互补，使它们位于不同的基频（底鼓在 60-100 Hz，sub 在 30-60 Hz）；对贝斯进行侧链压缩以跟随底鼓，增益衰减 3-6 dB 以获得紧密的分离度；并对所有不需要低频的通道至少做 80 Hz 的高通滤波。主总线上的频谱分析仪和定期的单声道检查是必不可少的。**

掌握如何混音 DnB 曲目中的贝斯和底鼓，正是专业唱片与业余作品的分水岭。其他每一个混音决策都可以完美执行，但如果 sub bass、kick 和 mid-bass 无法在 30-300 Hz 范围内干净共存，那么无论 300 Hz 以上的部分听起来多好，曲目在俱乐部系统上听起来都会很业余。这就是为什么低频管理是专业 DnB 和 dubstep 制作人研究最多的混音课题。

本指南涵盖完整的低频混音工具箱：规则、技巧、工具，以及将浑浊的低频变成这些流派所要求的聚焦、厚重基础的系统检查工作流程。

## 为什么低频是电子混音中最难的部分

低频范围（大约 30-300 Hz）从根本上就是有限的——在声音开始相互掩蔽或叠加成浑浊之前，它只能容纳这么多能量。DnB 和 dubstep 曲目要求这个有限的范围同时容纳多个关键元素：定义曲目基础的 sub bass、需要清晰穿透的 kick drum，以及通常占据该范围上部的 mid-bass 或 reese。

问题还会加剧，因为人耳对低频掩蔽特别敏感——这一现象在[Sound on Sound 的低频混音文章](https://www.soundonsound.com/techniques/low-end-mixing)中有详细记录。两个占据重叠低频空间的声音往往会合并成一个浑浊的单一声音，而不是作为独立元素共存。在俱乐部系统上的结果是，300 Hz 以上所有精心处理的工作都被低频糊状物掩埋，曲目听起来像一团模糊的噪音。

解决办法是技术性的、有条理的。本指南中的技巧对于严肃的 DnB 和 dubstep 制作来说不是可选项——它们是职业制作人在每一首曲目上都会做的事。

## Sub Bass 单声道规则

混音中为数不多的绝对规则之一：**100 Hz 以下的所有内容必须是单声道**。这不是风格偏好——而是俱乐部系统播放的技术要求。

俱乐部音响系统使用单声道超低音音箱来重放低频。两个主音箱处理分频点（通常在 80-100 Hz 左右）以上的所有内容；单个单声道超低音音箱处理以下的所有内容。如果你的曲目在 100 Hz 以下有立体声内容，超低音音箱要么必须选择播放哪个声道（引入相位问题），要么将两个声道相加（如果它们没有正确对齐相位，可能导致相位抵消）。

实际意义：任何低于 100 Hz 的低频元素都必须完全单声道。Sub bass 合成器音色应为单声道。Kick 鼓在其基频范围内应为单声道。任何分层元素的低频部分（snare 底部、含低频内容的大气 pad）都应做单声道合并。

#### ▸ 如何确保你的低频是单声道

- **单声道合成器音色**：在你的合成器中，关闭 sub bass 音色上的任何 unison 失谐或立体声宽度。分层 bass 的 sub 层应使用单个单声道振荡器，不加 chorus 或立体声效果。
- **Utility 单声道插件**：在你的 bass 通道上添加 Utility 插件（Ableton）、Stereo Tool（Logic）或 Stereo Enhancer（FL）。将宽度设为 0%——这会把任何立体声内容合并为单声道。
- **用 Mid/Side EQ 将 100 Hz 以下转为单声道**：使用 mid/side EQ（FabFilter Pro-Q）对 side 通道在 100 Hz 处做高通。这样可保持中心信号全频段，同时移除 100 Hz 以下的所有立体声内容。最适合分层 bass，即你希望在 sub 范围以上保留立体声宽度的情况。
- **Bass 单声道插件**：Waves S1 Stereo Imager 或 [MathAudio MB-7 Mixer](https://www.mathaudio.com/multiband.htm) 等专用插件可让你对特定频段做单声道合并。当你想要精细控制单声道到立体声的交叉点时很有用。

## 如何混音 DnB 中的 Bass 与 Kick 鼓——核心关系

Kick 和 sub bass 占据相同的宽频段，但各自都需要空间才能被听到。有三种技术可以处理这种关系。

### 频率互补

将 kick 和 sub bass 放在不同的基频上，使它们不重叠。经典做法：**kick 基频在 60-100 Hz**，**sub bass 基频在 30-60 Hz**。Kick 位于较高的 sub 范围；sub bass 位于其下方。

这通过选择或设计具有合适基频的 kick 和 sub bass 来实现。基频在 65 Hz 的 DnB kick 与 40-50 Hz 的 sub bass 自然共存。为 halftime 曲目设计的 dubstep kick 基频通常更高（80-100 Hz），以便为更深的 sub 留出更多空间。

关于设计具有特定基频的 kick，请参阅[鼓音色设计指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/06-drum-sound-design/)。

### 侧链压缩

即使做了频率互补，kick 和 bass 仍能从侧链压缩中受益——kick 触发 bass 通道上的压缩，每当 kick 敲击时短暂压低 bass。这为每次 kick 创造了一个清晰的瞬间。

对于 DnB 和 dubstep，侧链通常**紧凑而短暂**——快速 attack（1-5ms）、快速 release（50-100ms）、适度的增益衰减（3-6 dB）。Bass 几乎不被压低；kick 穿透而出；听感是清晰而非抽吸感。

完整的侧链工作流程见[侧链压缩指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/06-sidechain-compression-guide/)。

### 挖槽（Notching）

如果 kick 和 bass 在某个特定频率上仍然冲突，就在其中一个上做精准的 EQ 衰减，为另一个腾出空间。标准做法：找出 kick 的基频（例如 80 Hz），然后在 bass 通道上恰好该频率处创建一个窄的 EQ 凹槽。

当 kick 敲击时，bass 在 80 Hz 处有一个与 kick 基频完全吻合的凹槽——kick 就能穿过这个由频率塑造出的空洞，而不与 bass 竞争。这被称为**互补挖槽**，是 DnB 中实现紧凑 kick-bass 关系最有效的技术之一。

> [!TIP]
> **动态互补挖槽：**静态凹槽会持续影响 bass，包括 kick 不发声的时候。动态 EQ（FabFilter Pro-Q 的动态模式，或针对特定频率的侧链压缩器）可以只在 kick 触发时在 bass 上创建凹槽。bass 大部分时间保持全频段播放；只有当 kick 需要空间时凹槽才出现。比静态挖槽更紧凑、更透明。

![制作人混音室中布置的超低音音箱和主监听音箱，屏幕上显示着低频丰富的波形](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_48.jpg "频率互补、侧链闪避和互补挖槽是解决同一个问题的三种不同方式——让 kick 和 sub 各自拥有低频八度中的一块地盘。")

## 对所有不需要低频的通道做高通滤波

低频清理中最重要的一步：**每个并非专门需要低频内容的通道都应该做高通滤波**。

hi-hat 不需要 200 Hz 以下的任何内容。镲片不需要 200 Hz 以下的任何内容。人声很少需要 100 Hz 以下的内容。合成器 lead 很少需要 100-150 Hz 以下的内容。中频 pad 很少需要 150-200 Hz 以下的内容。FX riser 很少需要 100 Hz 以下的内容。

每个没有明确低频角色的通道都应该加一个高通滤波器，去掉它不需要的低频。这样就能把有限的低频空间释放给真正需要它的元素——kick 和 bass。

这一点之所以如此重要：即使单个通道可能没有可听见的低频内容，每个通道都带有*一些*低频隆隆声（录音中的房间噪声、合成产生的低频伪影、EQ 操作残留的内容）。二十个通道各自在 80 Hz 处贡献 0.5 dB 的隆隆声，加起来就是 10 dB 的多余低频内容，与你的 kick 和 bass 竞争。

## 单声道检查

低频混音中最重要的检查习惯：**工作时定期将监听切换到单声道**。

许多低频问题只有在单声道播放时才会显现。立体声贝斯元素之间的相位抵消变得可闻。在立体声下有效的宽度效果会塌陷，并暴露出薄弱的基础音。在立体声下听起来协调的分层贝斯音色会失去紧实的低频底部。

每个 DAW 都有单声道检查功能。[Ableton 的 Utility 插件](https://www.ableton.com/en/manual/managing-files-and-sets/)包含一个单声道按钮。FL Studio 的混音器主通道有立体声分离控制。Logic 包含**Multi Mono**插件，或者你可以将主输出设为单声道模式。

工作流程：像平常一样在立体声下混音。每 5-10 分钟切换到单声道 30 秒。仔细聆听低频是否仍具有相同的重量感和清晰度。如果它在单声道下失去能量或变得浑浊，说明存在需要排查的相位或宽度问题。

## 使用频谱分析仪

你的耳朵可能会被欺骗。频谱分析仪不会。具体到低频混音，实时频谱分析仪是必不可少的。

在主总线上插入一个频谱分析仪（Voxengo SPAN 免费且出色；如果你有 Pro-Q，[FabFilter Pro-Q 的](https://www.fabfilter.com/products/pro-q-3-equalizer-plug-in)内置分析仪是标准配置）。将其设置为突出显示 20-300 Hz 范围。现在你可以准确看到低频内容所处的位置。

需要关注的内容：

**sub bass 基频处有清晰的峰值。**如果你的 sub bass 在 40 Hz，当 sub 发声时，分析仪应在 40 Hz 处显示清晰的峰值。

**kick 基频处有清晰的峰值。**与 sub 峰值明显区分，理想情况下频率更高。

**30 Hz 以下没有无法解释的能量。**30 Hz 以下的任何内容基本上都听不见，但会占用动态余量。在主总线上对其进行高通处理。

**100-300 Hz 范围内没有来自非贝斯通道的竞争峰值。**如果你看到合成器或人声通道在 150 Hz 处有显著能量，该通道需要做高通处理。

## 贝斯的中/侧处理

对于分层贝斯音色（sub + mid-bass + 特征层），[中/侧处理](https://en.wikipedia.org/wiki/Mid-side_stereo)让你可以独立处理单声道和立体声成分。

典型的工作流程：在贝斯总线上插入一个中/侧 EQ。在侧通道（立体声内容）上，于 100 Hz 处做高通，以去除低频立体声内容。在中通道（中心内容）上，保持一切不变。现在贝斯在 100 Hz 以下为单声道（为了俱乐部系统的安全），在 100 Hz 以上为立体声（为了宽度和特征）。

你也可以使用中/侧压缩来独立于中心控制立体声内容。仅压缩侧通道可以收紧宽大的分层贝斯，而不影响中心的冲击力。

## 在不同系统上对比

低频混音的试金石：它能否通用？一个在录音室监听音箱上听起来很棒、但在手机扬声器上就散架的混音，或者一个在耳机里听起来紧实、但在俱乐部系统上却消失的混音，都不是完成的混音。

标准的系统检查顺序：

1. **录音室监听音箱**——你的主要混音参考
2. **耳机**——检查立体声像和细节
3. **手机扬声器 / 耳塞**——最常用的播放方式，低频响应极差
4. **车载音响**——真实世界的聆听环境
5. **俱乐部 / 大型系统**——如果你能在那里测试，就去测

你在每个环境中要听的是同样的东西：kick 是否清晰可闻且有冲击力？bass 是否清晰可闻且有分量？它们之间的关系是否清晰，还是糊在一起？在任何系统上是否存在频率空洞或堆积？

在所有系统上都能良好通用的混音才是正确平衡的。在一个系统上听起来很棒、在其他系统上却很糟的混音，内置了针对特定系统的补偿（在沉闷的系统上过亮，在缺乏低频的系统上低频过多），需要调整。

## 常见的低频混音错误

> [!WARNING]
> **立体声 sub bass。**最具破坏性的错误。100 Hz 以下的任何立体声内容都会在俱乐部系统上造成相位问题。强制你的 sub bass 为单声道——在你的合成器中、用 Utility 插件，或通过 mid/side EQ。

> [!WARNING]
> **kick 和 bass 处于相同的基频。**如果你的 kick 基频在 60 Hz，而你的 sub bass 基频也在 60 Hz，两者会不断冲突。选择或设计它们时使用不同的基频——通常 kick 更高，sub 更低。

> [!WARNING]
> **没有对其他通道做高通。**二十个通道各自在 80 Hz 贡献隆隆声，会产生 10 dB 不需要的低频能量。对每个不需要低频内容的通道做高通。

> [!WARNING]
> **只在耳机上混低频。**耳机对低频内容会说谎——它们常常夸大 sub bass，并漏掉监听音箱或系统会暴露的低频问题。在认为低频完成之前，务必在多个系统上检查。

> [!WARNING]
> **通过加 bass 来“修复”单薄的低频。**如果你的低频听起来单薄，解决办法通常是移除其他通道中竞争的低频内容，而不是提升 bass。提升一个已经被占据的频段会造成更多冲突。

> [!WARNING]
> **没有频谱分析仪。**你的耳朵会被欺骗；分析仪不会。没有实时分析仪就混低频等于盲混。SPAN 是免费的；用它。

> [!WARNING]
> **跳过单声道检查。**立体声 bass 元素可能有只在单声道中才出现的相位问题。在低频混音过程中定期检查单声道——每 10 分钟检查 30 秒就够了。

## 要点总结

#### ▸ 本指南需要记住的内容

1. 低频是混音 DnB 和 dubstep 最难的部分，因为多个关键元素在争夺有限的频率空间。
2. 100 Hz 以下的一切都必须是单声道。对于俱乐部系统播放来说，这是不可妥协的。
3. Kick 和 bass 应占据不同的基频。Kick 更高（60-100 Hz），sub bass 更低（30-60 Hz）。
4. 对 bass 做侧链压缩，以 kick 为触发源。紧凑的设置（快速 attack、快速 release、3-6 dB 衰减）带来的是清晰度而非抽吸感。
5. 在 bass 上于 kick 的基频处做互补陷波（或动态 EQ），制造一个频率形状的缺口，让 kick 能够穿透出来。
6. 对每个不需要低频内容的通道做高通滤波。大多数通道可以在 80-200 Hz 处高通，而不会有可闻的损失。
7. 在 master bus 上使用频谱分析仪。没有它来混低频，等于盲混。
8. 定期在单声道下检查你的混音。相位问题只会在单声道中显现。
9. 在多个系统上测试——监听音箱、耳机、手机扬声器、车载音响。在所有系统上都能良好转换的混音才是正确平衡的。

## 为干净融合而调音的 Bass One-Shots

低频混音始于你使用的 bass 和 kick 采样。基频调音不准或 sub-bass 轰鸣过多的 bass one-shots，在能够融入混音之前就需要大量修正工作。以干净融合为设计理念的 bass 素材，能让你的混音从一开始就处于良好状态。

> [!TIP]
> **KAN Samples 的定位：**[KAN Samples DnB 和 dubstep 音色包](https://kansamples.com/collections/products)包含专为干净低频融合而设计的 bass 素材。Sub bass 元素经过单声道对齐，并调音至常见的 DnB 和 dubstep 根音频率。Kick 的基频经过控制，与典型的 bass 位置互补。低频混音工作从干净的基础开始。

## 继续混音支柱

> [!TIP] 本支柱的下一项
> - [混音中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/01-mixing-dnb-dubstep/)
> - [EQ 基础 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/03-eq-fundamentals-music-production/)
> - [压缩详解 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/05-compression-explained-music-production/)
> - [侧链压缩 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/06-sidechain-compression-guide/)
> - [母带处理中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/01-mastering-dnb-dubstep/)

> [!IMPORTANT] 为干净低频融合而打造的 Bass 素材
>
> KAN Samples DnB 和 dubstep 音色包包含调音至常见 DnB 和 dubstep 根音频率的 sub bass 元素和 kick，经过单声道对齐，基频受控——让你的低频混音从干净的基础开始。
>
> [浏览 KAN 采样包 →](https://kansamples.com/collections/products)
