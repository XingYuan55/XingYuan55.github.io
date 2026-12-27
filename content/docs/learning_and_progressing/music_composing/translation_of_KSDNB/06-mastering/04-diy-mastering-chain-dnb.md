---
title: "04. DnB 的 DIY 母带处理链"
weight: 4
---

> 原文：[DIY Mastering Chain for DnB - The Complete Guide - KAN Samples](https://kansamples.com/blogs/learn/diy-mastering-chain-dnb)

> [!NOTE] 快速回答
> **如何自己母带处理一首 drum and bass 曲目**遵循一条一致的链路：母带 EQ（1-3 dB 的调整）、总线压缩（1-2 dB 增益衰减，慢起音和慢释放）、轻度饱和、可选的 mid/side 处理，最后是 -1 dBTP 的 true peak 限制。流媒体目标为 -9 到 -8 LUFS，俱乐部目标为 -8 到 -6 LUFS。混音中留出 6 dB 的余量，母带处理前离开 24 小时，然后在导出 24-bit/44.1 kHz 的 WAV 之前，在多个音量和多个系统上检查。

学习如何自己母带处理一首 drum and bass 曲目，是现代制作人培养的最有用的技能之一。专业母带的成本（合格水准通常每首 £50-150，顶级工程师则要高得多）会随着在职制作人发布的作品数量而累积。学会把自己的作品母带处理到合格水准，可以在没有外部帮助的情况下处理 80%+ 的发行作品，而专业母带则留给成本值得的高风险发行。

本指南专门讲解 DnB 和 UK dubstep 的完整 DIY 母带处理链路。包括最重要的准备步骤、链路顺序和插件选择、起始设置，以及导出前的最终检查。

## 准备混音 - 最重要的一步

你的母带质量受限于你的混音质量。三个准备步骤能让实际的母带处理工作显著更轻松、更有效。

### 确认足够的余量

混音在 master bus 上的峰值应约为**-6 dBFS**，而不是 -1 或 0 dBFS。这为母带处理留出空间，使其能在不立即削波的情况下运作。

检查方法：将完成的混音作为立体声音频文件加载到一个全新会话中。播放最响的段落。确认 master 电平表峰值约为 -6 dBFS。如果峰值更高，在开始母带处理前降低混音的增益——要么在链路开头拉低一个增益插件，要么从混音会话以更低电平重新导出混音。

### 加载参考曲目

母带处理过程需要对比点。在你的母带处理会话中，将 2-3 首同类型、已完成且经过专业母带处理的曲目作为静音的音频轨道加载。在母带处理过程中偶尔取消静音一首参考曲目，将你的母带与它对比。

参考曲目在风格和编排上应与你的曲目相似——liquid DnB 母带用 liquid DnB 参考，neurofunk 母带用 neurofunk 参考。通用的“电子音乐”参考不如特定类型的参考有用。

如果你有[MeterPlugs Perception](https://www.meterplugs.com/perception-ab-loudness-matching-plugin)之类的工具，就用它把参考曲目与你的母带做响度匹配；或者手动调整参考通道的增益，使感知响度匹配。响度匹配的对比能揭示响度不匹配的对比所掩盖的音色和动态差异。

### 暂时离开混音

混音完成后立即进行母带处理，效果不如用新鲜的耳朵来做母带。至少离开**24 小时**——如果可能的话更久一些。等你的耳朵重置、能够客观地听混音时再回来做母带。

跳过这一步的制作人，做出来的母带始终平平无奇。而允许自己隔一天再动手的制作人，作品质量明显更好。代价是耐心；收益是真实而可观的。

## 如何自己为 Drum and Bass 曲目做母带处理 - 处理链顺序

大多数母带处理链都遵循一致的顺序。不同工程师之间会有差异，但整体结构是可靠的。

#### ▸ 标准的 DIY 母带处理链

{{% steps %}}

### 母带 EQ - 音色平衡精修

宽泛而细微的 EQ 调整，用于精修整体音色平衡。在 25 Hz 处做高通以去除听不见的低频隆隆声。在 10-12 kHz 处做轻微的高架提升以增加空气感。以及整个混音所需的任何特定音色修正（在问题频率处略微衰减，在期望频率处略微提升）。

### 总线压缩 - 粘合与凝聚

温和的压缩，让混音作为一个整体凝聚起来。慢起音（30-50ms）、慢释放（自动释放或 100ms 以上），峰值处 1-2 dB 的增益衰减。比率 1.5-2:1。压缩感应当几乎听不出来——效果更偏向“凝聚”而非“压缩”。

### 饱和 - 细微的谐波凝聚

磁带饱和、模拟调音台模拟或细微的电子管饱和。驱动量小于 1 dB。相当于混音总线饱和在母带阶段的版本，但更加克制。增加温暖感和最终的凝聚力，而不会带来明显的谐波添加。

### 中/侧处理 - 可选的立体声精修

中/侧 EQ 用于精修立体声内容的音色（例如提亮两侧以增加空气感，收紧中间以增加冲击力）。中/侧压缩用于独立控制立体声内容。仅在需要时使用，而非默认操作。

### True Peak 限制 - 最终响度

最后阶段。启用 true peak 模式的 limiter，天花板设为 -1 dBTP。调整输入增益（或阈值），直到 limiter 达到你目标 integrated LUFS。DnB/dubstep 流媒体：-9 至 -8 LUFS。俱乐部/DJ：-8 至 -6 LUFS。

### 抖动 - 用于最终导出

仅在降低位深时应用（从内部 32-bit float 导出为 16-bit 或 24-bit）。大多数现代 DAW 在导出时会自动处理抖动。如需手动应用，在导出前于处理链最末端使用抖动插件。

{{% /steps %}}

![制作人在 DAW 中调整主总线上的 EQ 和压缩插件](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_61.jpg "DIY 母带处理链的成败取决于每个阶段的克制程度——1-3 dB 的 EQ 调整和 1-2 dB 的总线压缩，而不是属于混音阶段的那些重度处理。")

## 母带 EQ - 细微的音色塑造

母带 EQ 与混音 EQ 在尺度上正好相反。混音 EQ 会在特定频率上进行精准的切除和提升（有时达到 6-12 dB），而母带 EQ 则使用宽泛、温和的调整，最多 1-3 dB。

### 标准母带 EQ 操作

**在 20-30 Hz 处做高通。**去除听不见的次低频隆隆声，它会占用动态余量却对音乐毫无贡献。30 Hz 以下的任何内容基本上都听不到，却会消耗动态范围。

**用温和的低频搁架来收紧或增加重量感。**如果低频感觉略微浑浊，在 80 Hz 处衰减 1-2 dB 可以收紧低频；如果低频感觉略微单薄，在 60 Hz 处提升 1-2 dB 可以增加重量感。

**中频音色。**在 200-500 Hz 范围内进行非常温和的钟形衰减或提升，以塑造音色特征。要精准使用——仅当整个混音存在特定的音色问题时才使用。

**在 2-4 kHz 处增加临场感。**在此范围内提升 1 dB 可增加临场感和清晰度；如果混音听起来过于凌厉，衰减 1 dB 可以抑制刺耳感。

**在 10-15 kHz 处增加空气感。**在 10-12 kHz 处做 1-2 dB 的高频搁架提升，可增加“空气感”和开阔感。这是经典的母带操作，能打磨混音并使其听起来更完整。

### 用于细化宽度的 Mid/Side EQ

对于更高级的母带 EQ，mid/side 处理让你可以独立调整 mid（中置）和 side（立体声）通道。常见操作：

**仅提亮 side：**在 side 通道的 8-10 kHz 处做高频搁架提升，在不影响中置人声或贝斯的情况下增加空气感。

**仅收紧中置：**在 mid 通道的 100 Hz 处做低频搁架衰减，在不影响立体声内容的情况下减少中置低频的重量感。

**低频单声道化：**在 side 通道的 100 Hz 处做高通，以确保 sub 分频点以下的单声道兼容性（对俱乐部系统回放至关重要）。

### 插件选择

**[FabFilter Pro-Q 3](https://www.fabfilter.com/products/pro-q-3-equalizer-plug-in)**——行业标准。支持 mid/side 处理、动态 EQ、频谱分析仪叠加显示。用于大多数现代母带处理链。

**[TDR Nova](https://www.tokyodawn.net/tdr-nova/)**——出色的免费替代品，带动态 EQ。

**[Brainworx bx_digital V3](https://www.brainworx-music.de/en/plugins/bx_digital_v3)**——专用的 mid/side 母带 EQ。用于许多专业母带处理链。

## 母带压缩——粘合，而非压碎

母带压缩比混音压缩要克制得多。目标是凝聚感，而非控制。典型设置：

- **比率：**1.5-2:1
- **启动时间：**30-50ms（较慢，让瞬态通过）
- **释放时间：**自动释放或 100-300ms（中等到较慢）
- **阈值：**设置为在峰值处实现 1-2 dB 的增益衰减
- **拐点：**软拐点（平滑过渡进入压缩）

压缩器应该几乎听不出压缩感。旁通它时，应该只会让整体凝聚力产生细微变化，而不是动态上的剧烈变化。如果旁通测试显示出剧烈变化，说明压缩过重了——将峰值处的增益衰减降低到 1-2 dB。

### 插件选择

**[Cytomic The Glue](https://www.cytomic.com/)**——SSL 风格的母线压缩模拟。母带胶水压缩的标准之选。约 130 英镑。

**[FabFilter Pro-C 2](https://www.fabfilter.com/products/pro-c-2-compressor-plug-in)** 的 Glue 模式——原理相同，界面更直观。约 120 英镑。

**[TDR Kotelnikov](https://www.tokyodawn.net/tdr-kotelnikov/)**——出色的免费母带级压缩器。专业领域也在使用。

**DAW 自带的胶水压缩器**——Ableton 的 Glue Compressor 非常出色。Logic 和 FL 也包含可用的母线压缩器。自带工具足以应对大多数母带压缩需求。

## 饱和——最后的凝聚层

母带上的细微饱和能增添温暖感和谐波内容，营造出专业母带那种“完成感”。关键词是细微——母带饱和在旁通时应该几乎察觉不到。

典型设置：**磁带或模拟调音台饱和，drive 小于 1 dB，如有 mix 旋钮则设在 30-50%**。添加的特性应该是温暖和丰满，而不是明显的失真。

### 插件选择

**[Softube Tape](https://www.softube.com/tape)**——Studer A800 及类似磁带机的模拟。母带饱和的标准之选。约 150 英镑。

**[Wavesfactory Cassette](https://wavesfactory.com/audio-plugins/cassette/)**——细微的卡式磁带模拟。约 30 英镑。性价比远超其价格。

**[FabFilter Saturn 2](https://www.fabfilter.com/products/saturn-2-distortion-saturation-plug-in)**——多功能饱和器，包含磁带、电子管和模拟调音台模型。一个插件即可满足多种饱和需求。

**[TDR Vos SlickEQ](https://www.tokyodawn.net/tdr-vos-slickeq/)**——免费的模拟建模 EQ，可添加温和的饱和。作为母带 EQ + 饱和的组合非常出色。

## 母带上的立体声扩展——谨慎使用

母带总线上的立体声扩展是最被滥用的母带处理手法之一。“让母带更宽”的插件往往会引入相位问题，破坏单声道兼容性，产生在立体声下听起来很惊艳、但在单声道下就崩塌的结果。

通用原则：**不要扩展母带总线**。如果混音需要更多宽度，就在混音阶段于通道层面解决（声像、立体声合成、在特定通道上使用 Haas 效应）。母带宽度插件只是混音问题的权宜之计。

例外情况：使用 mid/side EQ 轻微提亮 side 通道（提升高频的立体声内容以增加空气感），而不影响 mid 通道。这比立体声扩展插件更透明，也不会引入同样的相位问题。

如果你必须加宽母带，请使用像[Brainworx bx_stereomaker](https://www.brainworx-music.de/en/plugins/bx_stereomaker)这样兼容单声道的加宽器，并检查单声道兼容性。在接受任何加宽之前，先在单声道下测试结果。如果单声道兼容性下降，就减小或移除加宽。

## True Peak 限制——最后阶段

链末端的限制器同时承担三项工作：防止峰值超过 true peak 上限、提供有竞争力的响度，以及塑造最终母带的动态特性。

### 设置

**True peak 模式：**启用。限制器防止 true peak 超过上限，而不仅仅是 sample peak。这对流媒体合规至关重要。

**上限：**流媒体发行设为 -1 dBTP。有些工程师对非流媒体发行使用 -0.3 到 -0.1 dBTP，因为在这些场合稍高的响度更重要。

**Lookahead：**启用（大多数现代限制器）。让限制器预判峰值并干净地响应，而不产生失真。

**Release：**自动 release 或 50-200ms。较快的 release 能获得更高响度，但可能产生抽吸感；较慢的 release 保持透明。

**Style：**大多数现代限制器提供多种算法（modern、classic、transparent、aggressive）。母带处理时先从透明模式开始。只有当你确实需要更高响度并接受动态损失时，才切换到 aggressive。

### 设置响度

在限制器工作时观察你的 LUFS 表。调整输入增益（或阈值），直到 integrated LUFS 达到你的目标：

- **流媒体发行：**-9 到 -8 LUFS integrated
- **俱乐部/DJ 发行：**-8 到 -6 LUFS integrated
- **Bandcamp/直接销售：**-9 到 -7 LUFS integrated

完整的流媒体与响度全景见[LUFS 指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/03-mastering-loudness-lufs-streaming/)。

### 插件选择

**[FabFilter Pro-L 2](https://www.fabfilter.com/products/pro-l-2-brickwall-limiter)**——现代母带限制器的标准。多种算法、integrated LUFS 与 true peak 计量、lookahead、过采样。约 £150。

**[iZotope Ozone Maximizer](https://www.izotope.com/en/products/ozone.html)**——Ozone 母带套件内的替代母带限制器。Ozone Standard 约 £130。

**[TDR Limiter 6 GE](https://www.tokyodawn.net/tdr-limiter-6-ge/)**——免费的专业级限制器，具备 true peak 限制和多级处理。极佳的免费选择。

![为在不同监听音量下检查母带而设置的录音室监听音箱和耳机](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_62.jpg "安静、中等和大声监听会揭示母带的不同方面——鼓的冲击力在 80 dB SPL 时显现，音色平衡在 50 dB 时显现。")

## 在多个音量下检查

只在单一音量下聆听母带会掩盖在不同聆听音量下才会出现的问题。标准的检查顺序：

#### ▸ 多音量母带检查

{{% steps %}}

### 安静聆听（40-50 dB SPL）

背景聆听音量。检查母带在低音量下是否依然完整——鼓和贝斯应该仍然清晰可闻，混音应该仍然感觉凝聚。安静聆听能揭示被大音量播放所掩盖的音色平衡问题。

### 中等聆听（60-70 dB SPL）

正常音乐聆听音量。大多数母带处理决策都在这个音量下做出。母带在这个音量下应该感觉平衡且完整。

### 大音量聆听（80-85 dB SPL）

曲目在俱乐部和场地中播放时的音量。检查母带在大音量下是否依然完整——limiter 不应出现明显的抽吸感，瞬态应该仍然有冲击力，混音在 30 秒后不应让人感到疲劳。

{{% /steps %}}

不要长时间在大音量下进行母带处理工作。听力损伤是累积性的，大音量聆听检查应该简短。大部分母带处理决策应该在中等音量下做出。

## A/B 对比参考曲目

导出前的最后一项关键检查：将你的母带与参考曲目进行 A/B 对比。

使用[Perception](https://www.meterplugs.com/perception-ab-loudness-matching-plugin)或手动增益匹配，将参考曲目的响度与你的母带匹配。先听参考曲目 10-15 秒，再听你的母带 10-15 秒，然后回到参考曲目。注意以下方面的任何差异：

- 整体音色平衡（哪一个更亮或更暗？）
- 低频的存在感与重量感（哪一个更紧实或更饱满？）
- 立体声宽度（哪一个更宽或更窄？）
- 动态能量（哪一个更有冲击力或更弱？）
- 中频特性（哪一个感觉更具侵略性或更柔和？）

如果你的母带在任何方向上与参考曲目存在显著差异，就调整母带处理链来缩小差距。目标不是复制参考曲目，而是处于同一水平区间——足够接近，使你的母带在播放列表或 DJ set 中与它们放在一起时听起来自然融洽。

## 导出设置

最终的导出设置取决于发行格式。

| 项目 | 内容 |
| --- | --- |
| 发行渠道 | 格式 | 采样率 | 位深 | 备注 |
| 流媒体（Spotify、Apple Music 等） | WAV |
| Beatport / DJ 商店 | WAV |
| Bandcamp | WAV 或 FLAC |
| SoundCloud | WAV |
| CD（传统） | WAV |
| 黑胶 | WAV |

对于大多数现代发行：**WAV、44.1 kHz、24-bit** 是默认选择。更高的采样率（88.2、96 kHz）适合母带处理工作，但发行商无论如何都会为流媒体转换为 44.1 kHz。

## 常见的 DIY 母带处理错误

> [!WARNING]
> **混音后立即进行母带处理。**你的耳朵已经适应了混音。至少离开 24 小时。想要获得好结果，这一点不可妥协。

> [!WARNING]
> **混音动态余量不足。**峰值达到 -1 dBFS 的混音没有留给母带处理的空间。在母带处理前降低混音增益，或者重新导出具有足够动态余量的混音。

> [!WARNING]
> **为了响度而进行激进的限制。**流媒体平台会衰减响亮的曲目。面向流媒体时，母带处理到 -9 至 -8 LUFS 即可——更高会适得其反，并牺牲动态。

> [!WARNING]
> **没有参考曲目。**没有对比点进行母带处理，意味着你根本不知道自己的决定是在改善还是劣化曲目。始终与同类型的专业母带进行对比参考。

> [!WARNING]
> **在母带上做立体声展宽。**几乎总会引入相位问题。在混音阶段于通道层面解决宽度问题，而不是在母带处理中解决。

> [!WARNING]
> **跳过多种音量和多种系统的检查。**在监听音箱上以中等音量听起来很棒的母带，在低音量聆听或手机扬声器上可能会崩坏。在定稿前，请在多种音量和系统上检查。

> [!WARNING]
> **不检查 true peak。**采样峰值低于 -0.1 dBFS 并不意味着 true peak 低于 -1 dBTP。始终启用 true peak limiting 以满足流媒体合规要求。

## 要点总结

#### ▸ 本指南中需要记住的内容

1. 母带处理链顺序：EQ → 总线压缩 → 饱和 →（可选 mid/side）→ true peak limiting → 导出时 dither。
2. 准备工作最重要：混音中留出 6 dB 动态余量、加载参考曲目、离开混音至少 24 小时。
3. 母带 EQ 使用宽泛、温和的调整（1-3 dB）。在 25 Hz 处做高通，在 10-12 kHz 处做温和的空气感搁架，仅在需要处进行精准的音色修正。
4. 母带压缩：慢起音、慢释放、1-2 dB 增益衰减、1.5-2:1 比率。是粘合，而不是压碎。
5. 细微的饱和（驱动小于 1 dB）能增加最终的凝聚力。可使用磁带或模拟调音台模拟。
6. 在母带上做立体声展宽几乎总是一个错误。在混音中解决宽度问题，而不是在母带处理中。
7. True peak limiting 设在 -1 dBTP。调整输入增益，直到 integrated LUFS 达到目标（DnB/dubstep 流媒体为 -9 至 -8）。
8. 在多种音量（安静、中等、响亮）和多种系统（监听音箱、耳机、手机、汽车）上检查。
9. 与响度匹配的参考曲目进行 A/B 对比，作为最终的关键检查。
10. 流媒体发行导出 WAV 44.1 kHz 24-bit。降低位深时应用 dithering。

## 能通过任何母带处理链都表现良好的混音

母带处理链在混音以良好状态送达时效果最佳。母带处理阶段所需的修正工作量与底层混音的质量成反比——而底层混音的质量又与构建该混音所用的源素材质量成正比。

> [!TIP]
> **KAN Samples 的定位：**[KAN Samples](https://kansamples.com/collections/products) 的音色包是围绕完整制作流程打造的。用这些采样构建的混音能很好地响应母带处理链，因为源素材一致、干净且平衡——你的母带工作更多是精修，而非纠错。

## 继续母带处理支柱

> [!TIP] 本支柱的下一项
> - [母带处理中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/01-mastering-dnb-dubstep/)
> - [什么是母带处理 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/02-what-is-mastering-music/)
> - [LUFS 与流媒体 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/03-mastering-loudness-lufs-streaming/)
> - [自己处理 vs 专业处理 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/05-self-mastering-vs-professional-mastering/)
> - [混音中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/01-mixing-dnb-dubstep/)

> [!IMPORTANT] 能经受母带处理的采样素材
>
> KAN Samples 音色包专为完整制作流程打造——电平一致、瞬态干净、频率平衡。用它们构建的混音能很好地响应任何母带处理链，无论是 DIY 还是专业处理。
>
> [浏览 KAN 采样包 →](https://kansamples.com/collections/products)
