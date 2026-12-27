---
title: "03. 面向流媒体的母带：LUFS 与真峰值"
weight: 3
---

> 原文：[Mastering for Streaming - LUFS, True Peak and Loudness Targets - KAN Samples](https://kansamples.com/blogs/learn/mastering-loudness-lufs-streaming)

> [!NOTE] 快速回答
> **母带响度 LUFS 流媒体目标**由各平台设定：**Spotify -14 LUFS**、**Apple Music -16 LUFS**、**YouTube -14 LUFS**、**TIDAL -14 LUFS**。母带响度高于平台目标的曲目会被衰减以匹配目标。为符合流媒体要求，请将 true peak 保持在**-1 dBTP**以下。对于 DnB 和 UK dubstep 的流媒体发行，目标为**-9 至 -8 LUFS 综合响度**；对于俱乐部和 DJ 发行，目标为**-8 至 -6 LUFS**。

母带响度 LUFS 流媒体目标彻底改变了关于响度的讨论。十年前合理的决定——激进地追求最大响度、为电平牺牲动态——如今对于以流媒体为重点的发行来说反而适得其反。平台会把响亮的曲目调低，因此你为响度牺牲的动态不会给听众带来任何好处。

本指南涵盖现代响度格局：LUFS 实际测量的是什么、流媒体平台如何对曲目进行归一化、什么是 true peak 以及它为何重要、DnB 和 UK dubstep 在不同发行场景下的目标电平，以及在职母带工程师使用的计量工具。

## LUFS 究竟是什么

[LUFS](https://en.wikipedia.org/wiki/LUFS)（Loudness Units relative to Full Scale，相对于满刻度的响度单位）是 ITU-R BS.1770 中标准化的感知响度测量标准。与测量任意时刻瞬时信号电平的传统峰值计量不同，LUFS 测量的是随时间变化的感知响度——它匹配人类实际听到响度的方式，而非传统仪表测量信号电平的方式。

技术基础：LUFS 应用频率加权（一条称为 K-weighting 的曲线，近似人类在不同频率下的听觉灵敏度）和时间积分（在定义的窗口内对响度取平均）。由此得到的测量结果与听众实际感知到的曲目响度高度相关，无论曲目的峰值电平或动态范围如何。

这一点之所以重要：两首峰值电平相同的曲目，其感知响度可能因动态范围不同而听起来差异巨大。一首内容持续响亮的曲目，听起来会比一首偶尔出现响亮峰值、其间夹杂安静段落的曲目响得多，即使两者的峰值电平相同。LUFS 能捕捉这种感知；峰值表则不能。

## 三种 LUFS 测量值

现代 LUFS 计量表通常同时显示三种不同的测量值。

#### ▸ 三种 LUFS 数值

- **综合 LUFS**：整首曲目的平均感知响度。这是流媒体平台用于归一化的测量值。也是母带决策中最重要的数字。在播放完成后对整首曲目进行测量。
- **短期 LUFS**：在滚动的 3 秒窗口内测量的感知响度。播放时实时更新。可用于识别曲目中的响亮或安静段落，并确保 EP 或专辑内的一致性。
- **瞬时 LUFS**：在 400ms 的滚动窗口内测量的感知响度。这是响应最灵敏的测量方式，适合捕捉响亮的瞬态或短暂的响亮段落。在母带处理决策中，其参考频率低于 integrated 和 short-term。

对于母带处理，integrated LUFS 是主要目标。你将曲目母带处理到特定的 integrated LUFS 值（例如 -9 LUFS），这决定了流媒体平台相对于其归一化目标会如何处理该曲目。

## LUFS 与峰值——区别

传统的峰值表（在大多数 DAW 通道中仍是默认设置）显示信号的最高瞬时电平。峰值测量对于确保数字信号不超过 0 dBFS（削波开始的位置）至关重要，但它与感知响度的相关性并不好。

考虑两首曲目：

**曲目 A：**一首电子音乐曲目，全程有持续响亮的鼓和贝斯。峰值电平 -1 dBFS。Integrated 响度 -8 LUFS。

**曲目 B：**一首原声曲目，在安静段落中偶尔有鼓击。峰值电平 -1 dBFS。Integrated 响度 -18 LUFS。

两首曲目的峰值电平相同。在任何播放系统上，曲目 A 听起来都比曲目 B 响 10 dB，因为曲目 A 的平均响度高出 10 dB。峰值计量无法告诉你这一点；LUFS 计量可以。

这对母带处理的启示是：将峰值电平推近 0 dBFS 并不一定能让曲目在任何感知意义上变得更响。推高 integrated LUFS 才能做到。母带处理链末端的 limiter 会同时影响两者，但有意义的目标是 LUFS，而不是峰值。

## 各平台母带响度 LUFS 流媒体目标

每个主流流媒体平台都会将曲目归一化到目标 LUFS 水平。比目标更响的曲目会被衰减（调低）以匹配；比目标更安静的曲目则保持原始电平或被提升（取决于平台设置）。

| 项目 | 内容 |
| --- | --- |
| 平台 | 目标 | 提升更安静的曲目？ | 备注 |
| [Spotify](https://artists.spotify.com/help/article/loudness-normalization) | -14 LUFS |
| Apple Music | -16 LUFS |
| YouTube / YouTube Music | -14 LUFS |
| TIDAL | -14 LUFS |
| Amazon Music | -14 LUFS |
| SoundCloud | -14 LUFS |
| Beatport | 无归一化 |
| Bandcamp | 无归一化 |

规律是：大多数现代流媒体平台都归一化到约 -14 LUFS。Apple Music 是例外，为 -16 LUFS，稍安静一些。面向 DJ 的平台如 Beatport 和直销平台如 Bandcamp 则完全不进行归一化。

![制作人屏幕上 LUFS 计量插件显示的特写](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_59.jpg "LUFS 和 true peak 计量是决定你的母带从母带处理环节到流媒体平台能否良好转换的两个测量指标。")

## True Peak 与 Sample Peak

对母带处理而言另一个重要的测量指标是[true peak](https://en.wikipedia.org/wiki/Inter-sample_peak)。[EBU R128](https://tech.ebu.ch/publications/r128)建议书定义了该测量规范；现代流媒体分发商要求符合这一规范。

**Sample peak** 是音频采样点本身的最大电平。这就是 DAW 中标准峰值表所显示的内容。一个 sample peak 为 -1 dBFS 的信号，其最高采样点位于数字满刻度以下 -1 dB 处。

**True peak**（或 inter-sample peak）是采样点所代表的实际模拟波形的最大电平。当数字音频转换为模拟信号（用于通过扬声器或耳机播放）时，转换器会从离散采样点重建出连续的模拟波形。这个重建波形可能在采样点*之间*出现峰值，比 sample peak 高出 1-3 dB。

其含义是：一首 sample peak 为 -0.5 dBFS 的曲目，其 true peak 可能达到 +1 dBTP——这意味着它会在听众的模拟输出端发生削波，尽管数字文件看起来没问题。削波发生在 DAC 中，而不是数字文件中。

流媒体平台（以及许多分发商）要求**true peak 低于 -1 dBTP**，以防止播放过程中出现这种 inter-sample 削波。这对流媒体分发来说是不可妥协的——超过 true peak 限制的曲目可能被标记、被分发商拒绝，或在消费级播放设备上出现可闻的失真。

True peak limiter（或标准 limiter 上的 true peak 模式）可以处理这个问题。[FabFilter Pro-L 2](https://www.fabfilter.com/products/pro-l-2-true-peak-limiter-plug-in)、[iZotope Ozone Maximizer](https://www.izotope.com/en/products/ozone) 以及大多数现代专业 limiter 都包含 true peak 模式。针对流媒体目标的母带请使用它们。

## Integrated 与 Short-Term LUFS——各自何时重要

对于流媒体响度归一化：**integrated LUFS 才是关键**。平台会测量整首曲目的 integrated 响度，并基于这一个数值进行归一化。short-term 和 momentary 数值不影响归一化。

对于音乐一致性：**short-term LUFS 对段落很重要**。一首曲目如果 short-term LUFS 波动剧烈（例如 -20 LUFS 的安静 breakdown 之后接 -6 LUFS 的响亮 drop），会带来动态体验，但如果对比过于极端，可能会显得失衡。监控 short-term LUFS，以确保各段落之间的动态范围是有意为之而非偶然。

对于 EP/专辑一致性：**所有曲目的 integrated LUFS 应保持相近**。一张 EP 中一首曲目为 -8 LUFS、另一首为 -14 LUFS，即使有流媒体归一化，播放时的感知响度也会明显不同。为保持一致性，请将一张 EP 内各曲目的 integrated 响度匹配在 1 dB 以内。

## DnB 和 Dubstep 的目标电平

目标 LUFS 取决于发行场景。地下电子音乐的惯例：

#### ▸ 按场景划分的 DnB 和 dubstep 母带目标

- **流媒体发行**：**-9 至 -8 LUFS 综合响度。True peak -1 dBTP。**比 -14 LUFS 的流媒体目标略响，接受适度衰减以符合流派特性。保留定义这些流派的能量与冲击力，同时保持与流媒体平台的兼容性。
- **DJ/俱乐部发行**：**-8 至 -6 LUFS 综合响度。True peak -1 dBTP。**在 DJ 场景中更响，因为那里不适用响度归一化。为 DJ 混音提供更多余量，并符合以俱乐部为中心的发行作品的响度惯例。
- **Bandcamp / 直接销售**：**-9 至 -7 LUFS 综合响度。True peak -1 dBTP。**与流媒体目标类似——听众经常将曲目与流媒体内容一起播放。由于平台不做归一化，稍响一些是可以接受的。
- **黑胶压制**：**-12 至 -10 LUFS 综合响度。True peak -3 dBTP 或更低。**黑胶母带在响度上较为保守，对动态要求严格。这是专业领域——实际的黑胶发行请咨询专门从事黑胶母带的工程师。
- **Demo / SoundCloud**：**-10 至 -8 LUFS 综合响度。True peak -1 dBTP。**非正式发行的合理折中。SoundCloud 会归一化到 -14 LUFS，但平台较为宽容，而且 demo 的随意性质使响度不那么关键。
- **Promo / White Label**：**-8 至 -6 LUFS 综合响度。True peak -1 dBTP。**面向厂牌或 DJ 曲库的 promo 应匹配俱乐部母带惯例。接收方会在完整的俱乐部响度下评估曲目。

> [!TIP]
> **总体原则：**按照曲目主要被听到的场景的响度惯例进行母带处理。流媒体发行 -9 至 -8 LUFS；俱乐部/DJ 发行 -8 至 -6 LUFS；黑胶 -12 至 -10 LUFS。同一首曲目可能会针对不同的分发格式，以不同的响度目标进行母带处理。

## 动态范围以及为什么压扁它会带来损害

动态范围是曲目中最响部分与最安静部分之间的差异。激进的限制和母带压缩会缩小动态范围——峰值被压低，从而可以推高整体响度。

权衡在于：**激进的响度是以冲击力为代价的**。一个在周围混音中突出的鼓击之所以有冲击力，是因为动态对比。一个与周围混音处于同一电平的鼓击（因为 limiter 把一切都拉平了）没有对比，也就没有冲击力。

对于依赖瞬态冲击力的流派——drum and bass 就是典型例子——激进的响度母带处理会直接削弱该流派的核心特质。一首母带做到 -5 LUFS 的 DnB 曲目初听很响，但长时间聆听会令人疲惫，而且鼓会失去该流派赖以建立的冲击力。

流媒体响度归一化进一步削弱了激进响度的价值。过度限制的曲目在 Spotify 上会被调低到 -14 LUFS；为响度而牺牲的动态范围已经消失，但播放电平与 -8 LUFS 的较少限制曲目相同。激进母带处理的版本最终既得到更低的播放响度（因为归一化）*又*得到更差的动态冲击力（因为限制）。

现代共识：母带响度要足够大以保持竞争力（DnB 和 dubstep 流媒体发布为 -9 到 -8 LUFS），但不要大到牺牲定义该流派的动态冲击力。

![制作人在经过声学处理的录音室环境中将参考曲目与母带进行对比](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_60.jpg "在不压碎瞬态的情况下为 DnB 和 dubstep 达到有竞争力的响度，取决于能让你看到限制器实际在做什么的计量工具。")

## 计量工具

没有 LUFS 计量就无法按 LUFS 目标进行母带处理。现有多种免费和付费选项。

### Youlean Loudness Meter（免费 + 付费）

[Youlean Loudness Meter](https://youlean.co/youlean-loudness-meter/)是标准的免费 LUFS 计量器。免费版可处理 integrated、short-term、momentary LUFS 以及 true peak、动态范围和 PLR（Peak-to-Loudness Ratio）。付费版（约 £25）增加了高级功能，但免费版已涵盖大部分需求。

随时间变化的 LUFS 可视化显示让你轻松看到整首曲目的响度变化，并识别动态问题。

### MeterPlugs Loudness Penalty Analyzer（免费）

[MeterPlugs Loudness Penalty Analyzer](https://www.meterplugs.com/loudness-penalty)是一个免费的基于网页的工具，上传你的母带后会报告各流媒体平台将如何衰减它。直接反馈你的母带处理选择在各平台上的实际效果。发布前快速检查。

### iZotope Insight 2（付费）

[iZotope Insight 2](https://www.izotope.com/en/products/insight)是一套全面的计量套件，包括 LUFS、true peak、vectorscope、频谱分析仪和环绕声计量。一次性约 £130。专业母带录音室用它进行统一的视觉监控。

### FabFilter Pro-L 2（带计量的付费限制器）

[FabFilter Pro-L 2](https://www.fabfilter.com/products/pro-l-2-true-peak-limiter-plug-in)主要是一个限制器，但插件界面中包含 integrated LUFS、true peak 和动态范围计量。一次性约 £150。将限制和计量合二为一，实现高效母带处理。

## 上传前检查你的母带

分发前的最终母带检查应包含几项具体测量。

#### ▸ 上传前检查清单

{{% steps %}}

### 确认 Integrated LUFS

用你的 LUFS 计量器完整播放整首曲目。确认 integrated LUFS 符合你的目标（DnB/dubstep 流媒体发布为 -9 到 -8 LUFS）。

### 确认 True Peak 合规

确认 true peak 在任何时刻都不超过 -1 dBTP。如果超过，就需要调整 limiter——要么降低 true peak 上限，要么启用 true peak limiting 模式。

### 检查各段落的 Short-Term LUFS

观察 short-term LUFS 在整首曲目中的变化。Drop 段落应该比 breakdown 更响，但差距不应超过 10 dB。确保动态形态具有音乐性。

### 运行 Loudness Penalty Analyzer

将你的母带上传到 MeterPlugs Loudness Penalty Analyzer，查看各平台会如何处理它。确认在你的目标平台上衰减程度可以接受。

### 与参考曲目进行 A/B 对比

将你的母带与同类型、同目标响度的成品商业发行作品进行对比。如果你的参考曲目与母带响度不同，可使用 [Perception](https://www.meterplugs.com/perception-ab-loudness-matching-plugin) 这类工具进行响度匹配的 A/B 对比。

### 最后再在多个系统上听一遍

监听音箱、耳机、手机扬声器，如果可能的话还有车载音响。确认母带在每种设备上都听起来正确。如果某个关键系统上出现明显问题，就进行调整。

{{% /steps %}}

## 常见的响度母带处理错误

> [!WARNING]
> **按峰值而非 LUFS 做母带。**把峰值电平推近 0 dBFS 并不一定会提升感知响度。做响度决策时应使用 LUFS 计量，而不是峰值计量。

> [!WARNING]
> **忽视 true peak。**sample peak 低于 -0.1 dBFS 并不意味着 true peak 低于 -1 dBTP。inter-sample peak 可能比 sample peak 高出 1-3 dB。请使用 true peak limiting。

> [!WARNING]
> **为流媒体把母带做到 -5 LUFS。**Spotify 会归一化到 -14 LUFS。一首 -5 LUFS 的曲目会被衰减 9 dB。你牺牲掉的动态就这样消失了，听众却得不到任何好处。

> [!WARNING]
> **把所有格式都做到同一个目标响度。**流媒体、俱乐部、黑胶各有不同的响度惯例。同一首曲目针对不同发行格式可能需要不同的响度目标。

> [!WARNING]
> **完全不做 LUFS 计量。**没有 LUFS 计量，你就是在凭感觉猜响度。Youlean 是免费的，用起来。

> [!WARNING]
> **EP 内响度不一致。**同一张 EP 中的曲目彼此 integrated LUFS 差距应在 1 dB 以内。更大的差异会造成令人困惑的播放体验，即使有流媒体归一化也一样。

## 要点总结

#### ▸ 本指南中需要记住的内容

1. LUFS 衡量感知响度；峰值衡量瞬时信号电平。两者不同，且都很重要。
2. 流媒体平台会归一化到特定的 LUFS 目标——Spotify 和大多数平台为 -14 LUFS，Apple Music 为 -16 LUFS。
3. 对于 DnB 和 dubstep 的流媒体发行：目标为 -9 到 -8 LUFS integrated，true peak 为 -1 dBTP。
4. 对于俱乐部/DJ 发行：目标为 -8 到 -6 LUFS integrated，true peak 为 -1 dBTP。
5. True peak 测量的是经过 DAC 转换后的模拟波形。它可能比 sample peak 高出 1-3 dB。对于流媒体，请将 true peak 保持在 -1 dBTP 以下。
6. 将响度激进地母带处理到超过流媒体目标值是适得其反的——平台会衰减音轨，而被牺牲的动态范围也就白白丢失了。
7. 在 DnB 和 dubstep 中，动态范围比许多其他流派更重要。瞬态冲击力是该流派身份认同的一部分。
8. 使用 LUFS 计量（Youlean 是免费的）、true peak 限制（FabFilter Pro-L 2 或自带等效工具），以及 Loudness Penalty Analyzer 进行最终检查。
9. 将一张 EP 中各音轨的 integrated loudness 匹配在 1 dB 以内，以保持一致性。

## 干净的源素材是响度的基础

在不牺牲动态范围的前提下达到有竞争力的响度，取决于干净的混音——而干净的混音又取决于干净的源素材。由瞬态受控、频率内容干净的采样构建的混音，对母带限制处理响应良好。由有问题的采样构建的混音则需要在每个阶段进行更激进的修正，到母带处理完成时，这些修正会累积成动态范围的损失。

> [!TIP]
> **KAN Samples 的定位：**[KAN Samples](https://kansamples.com/collections/products) 的采样包提供干净的瞬态和受控的电平——因此用它们构建的混音拥有足够的余量和动态范围，能够达到专业响度目标，同时不丢失定义 DnB 和 UK dubstep 的冲击力。

## 继续母带处理支柱

> [!TIP] 本支柱的下一项
> - [母带处理中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/01-mastering-dnb-dubstep/)
> - [什么是母带处理 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/02-what-is-mastering-music/)
> - [DIY 母带处理链 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/04-diy-mastering-chain-dnb/)
> - [自己处理 vs 专业处理 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/05-self-mastering-vs-professional-mastering/)
> - [混音中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/01-mixing-dnb-dubstep/)

> [!IMPORTANT] 能够干净地达到专业响度目标的源素材
>
> KAN Samples 采样包提供干净的瞬态和受控的电平——因此用它们构建的混音对母带限制处理响应良好，能够达到专业响度目标，同时不丢失定义这些流派的动态冲击力。
>
> [浏览 KAN 采样包 →](https://kansamples.com/collections/products)
