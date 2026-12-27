---
title: "01. 如何为 Drum and Bass 与 UK Dubstep 曲目做母带"
weight: 1
---

> 原文：[How to Master Drum and Bass and UK Dubstep Tracks - KAN Samples](https://kansamples.com/blogs/learn/mastering-dnb-dubstep)

> [!NOTE] 快速回答
> **如何母带处理 drum and bass** 和 UK dubstep 曲目，归根结底在于一条一致的信号链——细微的母带 EQ（1-3 dB 的调整）、温和的总线压缩（1-2 dB 增益衰减）、轻度饱和、可选的 mid/side 处理，最后是 -1 dBTP 的 true peak 限制。流媒体目标为 -9 到 -8 LUFS 综合响度，俱乐部和 DJ 发行版为 -8 到 -6 LUFS，黑胶为 -12 到 -10 LUFS。准备工作是决定性的：在混音中留出 6 dB 的余量，与已完成的同类型曲目做参考对比，并在母带处理前离开 24 小时。

了解如何母带处理 drum and bass 和 UK dubstep 曲目，是制作中最被误解的阶段。初学者高估了它——希望母带处理能修复薄弱的混音，或者认为母带处理就是让曲目变得“响亮而专业”的东西。更进阶的制作人则低估了它——要么完全跳过，要么把它当作一种破坏性过程，只会为了响度而压扁动态。现实介于两者之间：母带处理是一个精修和收尾步骤，它接收一个混音良好的曲目，并为其面向世界做好准备。

本专栏涵盖母带处理实际做什么、何时适合自己动手做，以及何时应该把曲目交给专业母带工程师。这里的决策和技术专门针对地下电子音乐——DnB、UK dubstep 及相关流派——这些流派的母带处理优先级与流行或摇滚不同。

## 如何母带处理 Drum and Bass——母带处理究竟是什么

母带处理是应用于已完成混音的最终处理阶段，将其转化为可供发行的曲目。母带工程师（或者你自己，如果是自行母带处理）处理的是混音输出的立体声母带文件——而不是各个单独轨道——并应用相对细微的处理来针对整首曲目进行调整。

母带处理的作用：

- **通过细微的 EQ 调整精修整体音色平衡**，作用于整个混音
- **控制动态**，使用轻度总线压缩和限制
- **实现有竞争力的响度**，通过限制和饱和
- **确保技术合规**，满足流媒体平台要求（true peak 限制、响度目标）
- **打磨立体声像**，在有用之处使用 mid/side 处理
- **在 EP 或专辑中创造一致性**，如果一起母带处理多首曲目

母带处理做不到的事：

- 修复糟糕的混音——母带处理作用于立体声总线，而不是各个单独轨道
- 弥补混音未解决的缺失低频、薄弱瞬态或浑浊中频
- 在底层制作工作薄弱的情况下让曲目“听起来专业”
- 补偿制作环境中糟糕的监听或未经处理的房间

母带处理链通常包括 EQ、压缩、饱和、中/侧处理和限制器——一般按这个顺序，不过每位工程师都有自己的偏好。完整的 DIY 工作流程在[DIY 母带处理链指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/04-diy-mastering-chain-dnb/)中有详细讲解。

## 母带处理链概览

大多数母带处理链都遵循相似的结构，顺序在不同工程师之间基本一致。

#### ▸ 标准母带处理链

- **1. 音色平衡 EQ**：通过宽频 EQ 调整来优化混音的整体音色平衡。动作要轻柔——最多 1-3 dB。常见操作：在 25 Hz 处做轻微高通以去除听不见的低频隆隆声，在 10 kHz 处做轻微高架提升以增加空气感。
- **2. 总线压缩**：对整个混音进行轻柔的胶水式压缩。慢启动、慢释放，增益衰减 1-2 dB。在不压扁动态的前提下，把各个元素凝聚成一个连贯的整体。
- **3. 饱和**：使用细微的磁带或模拟饱和来增强凝聚力和谐波丰富度。驱动量小于 1 dB。相当于混音总线饱和的母带阶段版本，但更加克制。
- **4. 中/侧处理**：可选。用中/侧 EQ 来微调立体声宽度，或用中/侧压缩来独立控制立体声内容。需要时精准使用，而不是默认操作。
- **5. 限制**：最后阶段。在防止峰值超过上限的同时，把曲目提升到有竞争力的响度。为符合流媒体要求而使用真峰值限制——[FabFilter Pro-L 2](https://www.fabfilter.com/products/pro-l-2-true-peak-limiter-plug-in)或免费的[TDR Limiter 6 GE](https://www.tokyodawn.net/tdr-limiter-6-ge/)等工具可以胜任。详见[LUFS 与响度指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/03-mastering-loudness-lufs-streaming/)。
- **6. 抖动**：仅在从更高位深（例如 DAW 中的 32-bit float）转换为更低位深（16-bit 或 24-bit）进行最终导出时使用。添加细微噪声以掩盖量化误差。通常是导出前的最后一步。

## 为母带处理准备你的混音

你交给母带处理（无论是自己还是工程师）的混音决定了母带处理能达到什么效果。三个准备步骤最为关键。

![一位制作人在经过声学处理的录音室工作站上为母带处理准备混音](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_57.jpg "混音准备决定了母带处理链实际能达到的效果——在加载任何插件之前，余量、参考曲目和新鲜的耳朵都很重要。")

### 留出足够的余量

混音在母带总线上的峰值应达到约**-6 dBFS**，而不是 -1 或 0 dBFS。这为母带处理留出了空间，避免立即出现削波。实现这一点的最简单方法：在每个工程开始时将母带推子拉到 -6 dB，具体方法见[增益分级指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/02-gain-staging-routing-mix/)。

### 与专业曲目对比

将你的混音与同类型中已完成、经过专业母带处理的曲目进行对比。在母带处理之前，混音应处于同一水平——相似的频率平衡、各元素之间相似的相对电平。如果你的混音听起来与专业参考曲目完全不同，母带处理无法弥合这一差距。

### 在多个系统上检查

在认为混音可以进入母带处理之前，请在监听音箱、耳机、手机扬声器、车载音响以及任何其他可用的系统上聆听混音。在某个系统上出现而在另一个系统上不出现的问题属于混音问题，而非母带问题——请在混音中解决它们。

## 特定类型的响度目标

DnB 和 UK dubstep 有不同于其他类型的特定响度惯例。

**流媒体平台发行：**目标约为**-9 至 -8 LUFS 综合响度**。这与其他电子音乐发行作品相比具有竞争力，同时又不会响到让流媒体平台大幅降低曲目音量。[Spotify 默认将响度归一化到 -14 LUFS](https://artists.spotify.com/help/article/loudness-normalization)；以 -9 至 -8 LUFS 母带处理的曲目在 Spotify 上会被衰减 5-6 dB，这对该类型来说是可以接受的。

**俱乐部/DJ 发行：**面向 DJ 播放的曲目目标约为**-8 至 -6 LUFS 综合响度**。额外的响度让 DJ 在混音时有更多余量，并帮助曲目在俱乐部系统中更具竞争力。真峰值上限设为 -1 dBTP，以防止消费级 DAC 转换时出现采样间削波。

**黑胶发行：**目标不同且更为保守——通常为**-12 至 -10 LUFS**，并且更加注重低频单声道兼容性和立体声宽度控制。黑胶母带处理是一门专业学科；除非你有特定的黑胶母带处理经验，否则不要为自己的曲目做黑胶母带处理。

完整的 LUFS 全景在[流媒体母带处理指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/03-mastering-loudness-lufs-streaming/)中有详细说明。

## 母带处理子文章

本中心涵盖基础知识。下面的深度文章通过具体的工作流程、设置和决策，将每个领域进一步深入。

#### ▸ 母带处理深度文章

{{% steps %}}

### [什么是母带处理，以及为什么它对地下电子音乐很重要？ →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/02-what-is-mastering-music/)

深入定义母带处理——混音与母带处理的区别、母带处理能做什么和不能做什么、流媒体平台归一化、常见的母带处理误区、良好的混音何时能让母带处理变得轻松。

### [面向流媒体的母带处理——响度、LUFS 与 true peak →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/03-mastering-loudness-lufs-streaming/)

LUFS 详解、各平台的响度归一化目标（Spotify、Apple Music、YouTube）、true peak 与 sample peak 的区别、integrated LUFS 与 short-term LUFS、动态范围、计量工具。

### [DnB 的 DIY 母带处理链——EQ、压缩、limiting 与立体声处理 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/04-diy-mastering-chain-dnb/)

完整的 DIY 工作流程——准备工作、母带 EQ、glue compression、mid/side 处理、立体声优化、符合 true peak 要求的 limiting、多音量检查，以及导出设置。

### [自己母带处理 vs 专业母带处理——何时该用哪种 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/05-self-mastering-vs-professional-mastering/)

每种方式的真实优缺点、什么时候自己母带处理没问题、什么时候需要专业人士、挑选母带工程师时该看什么、费用预期、在线母带服务、如何沟通你的需求。

{{% /steps %}}

## 何时自己母带处理，何时聘请专业人士

这个决定取决于发行场景、你的技能水平，以及这次发行的分量。

**以下情况自己母带处理：**发行是非正式的（SoundCloud、demo、DJ 工具），你仍在学习母带处理，发行形式不足以证明专业母带处理的预算合理，或者你需要为流媒体发行快速交付。

**以下情况聘请专业人士：**发行要交给唱片厂牌，你要压制黑胶，这首曲目代表你职业生涯中的重要时刻，母带将在多个平台上商业使用，或者你正在为一张 EP 或专辑做母带处理，而各曲目之间的一致性很重要。

完整的决策框架见[自己母带处理 vs 专业母带处理指南](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/06-mastering/05-self-mastering-vs-professional-mastering/)。

## 接下来学什么——相关主题

母带处理位于制作流程的末端。混音支柱涵盖母带处理之前发生的事情；工作流程支柱涵盖完成曲目并将其发行的更广泛过程。

> [!TIP] 继续学习
> - [混音中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/05-mixing/01-mixing-dnb-dubstep/)
> - [工作流程中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/08-workflow-daw-tips/01-producer-workflow-tips/)
> - [声音设计中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/02-sound-design/01-sound-design-dnb-dubstep/)
> - [鼓编程中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/03-drum-programming/01-drum-programming-arrangement/)
> - [采样中心 →](/docs/learning_and_progressing/music_composing/translation_of_ksdnb/04-sampling/01-sampling-guide-producers/)

> [!IMPORTANT] 混音就绪的采样可减少母带处理阶段的工作量
>
> KAN Samples 的音色包以一致的音量电平、干净的瞬态和均衡的频率内容制作——因此用它们构建的混音在任何母带处理链中都能良好呈现，无论是自行母带处理还是交给专业人士。
>
> [浏览 KAN 音色包 →](https://kansamples.com/collections/products)
