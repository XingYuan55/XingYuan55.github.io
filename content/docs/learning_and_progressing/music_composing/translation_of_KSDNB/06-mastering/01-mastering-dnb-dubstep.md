---
title: "01. 如何为 Drum and Bass 与 UK Dubstep 曲目做母带"
weight: 1
---

> 原文：[How to Master Drum and Bass and UK Dubstep Tracks - KAN Samples](https://kansamples.com/blogs/learn/mastering-dnb-dubstep)

母带处理

快速回答

**如何为 drum and bass** 和 UK dubstep 曲目做母带处理，归根结底在于一条一致的信号链——细微的母带 EQ（1-3 dB 的调整）、温和的总线压缩（1-2 dB 的增益衰减）、轻度饱和、可选的 mid/side 处理，最后是 -1 dBTP 的 true peak 限制。流媒体发布的目标是 -9 至 -8 LUFS 整体响度，俱乐部和 DJ 发行是 -8 至 -6 LUFS，黑胶则是 -12 至 -10 LUFS。准备工作至关重要：在混音中留出 6 dB 的余量（headroom），与已完成的同类型曲目做参考对比，并在母带处理前离开 24 小时。

了解如何为 drum and bass 和 UK dubstep 曲目做母带处理，是制作中最容易被误解的环节。初学者高估了它——指望母带处理能修复薄弱的混音，或者以为母带处理就是让曲目变得“响亮而专业”的关键。走得更远的制作人则低估了它——要么完全跳过，要么把它当作一种只会为了响度而压垮动态的破坏性过程。现实介于两者之间：母带处理是一个精修和收尾的步骤，它把混音良好的曲目打磨好，为面向世界做好准备。

本专题涵盖母带处理实际起什么作用、在合适的情况下如何自己动手完成，以及何时应该把曲目交给专业母带工程师处理。这里的决策和技巧专门针对地下电子音乐——DnB、UK dubstep 及相关流派——在这些流派中，母带处理的侧重点与流行或摇滚不同。

## 如何为 Drum and Bass 做母带处理——母带处理究竟是什么

母带处理是应用于已完成混音的最终处理阶段，将其转化为可发行的曲目。母带工程师（或者你自己，如果是自行母带处理）处理的是混音输出的立体声母带文件——而不是各个单独轨道——并对整首曲目施加相对细微的处理。

母带处理的作用：

- **通过细微的 EQ 调整精修整体音色平衡**，作用于整个混音
- **控制动态**，使用轻度总线压缩和限制
- **达到有竞争力的响度**，通过限制和饱和实现
- **确保技术合规**，满足流媒体平台要求（true peak 限制、响度目标）
- **打磨立体声像**，在有用之处使用 mid/side 处理
- **在一张 EP 或专辑中建立一致性**，如果多首曲目一起做母带处理

母带处理做不到的事：

- 修复糟糕的混音——母带处理作用于立体声总线，而非各个单独轨道
- 弥补混音中未解决的低频缺失、瞬态薄弱或中频浑浊
- 在底层制作工作薄弱的情况下让曲目“听起来专业”
- 弥补制作环境中糟糕的监听或未经声学处理的房间

母带处理链通常包括 EQ、压缩、饱和、mid/side 处理和限制——通常按此顺序，不过每位工程师都有自己的偏好。完整的 DIY 工作流程见
[DIY 母带处理链指南](https://kansamples.com/blogs/learn/diy-mastering-chain-dnb)。

## 母带处理链概览

大多数母带处理链遵循相似的结构，顺序在工程师之间大体一致。

▸ 标准母带处理链

1. 音色平衡 EQ

对混音整体音色平衡进行宽泛的 EQ 调整。动作要轻柔——最多 1-3 dB。常见操作：在 25 Hz 处做轻微高通以去除听不见的低频隆隆声，在 10 kHz 处做轻微高架提升以增加空气感。

2. 总线压缩

对整个混音施加轻柔的胶水压缩。慢启动、慢释放，增益衰减 1-2 dB。将各元素凝聚成一个连贯的整体，同时不压扁动态。

3. 饱和

使用微妙的磁带或模拟饱和来增强凝聚力和谐波丰富度。驱动量小于 1 dB。相当于母带阶段的混音总线饱和，但更加克制。

4. 中/侧处理

可选。用中/侧 EQ 微调立体声宽度，或用中/侧压缩独立控制立体声内容。仅在需要时精准使用，而非默认操作。

5. 限制

最后一步。将曲目提升到有竞争力的响度，同时防止峰值超过上限。为符合流媒体要求而使用真峰值限制——[FabFilter Pro-L 2](https://www.fabfilter.com/products/pro-l-2-true-peak-limiter-plug-in) 或免费的 [TDR Limiter 6 GE](https://www.tokyodawn.net/tdr-limiter-6-ge/) 等工具可以胜任。详见 [LUFS 与响度指南](https://kansamples.com/blogs/learn/mastering-loudness-lufs-streaming)。

6. 抖动

仅在最终导出时从更高位深（例如 DAW 中的 32-bit float）转换为更低位深（16-bit 或 24-bit）时使用。添加微妙的噪声以掩盖量化误差。通常是导出前的最后一步。

## 为母带处理准备你的混音

你交给母带处理的混音（无论是自己处理还是交给工程师）决定了母带处理能达到的效果。三个准备步骤最为关键。

![一位制作人在经过声学处理的录音室工作站前为母带处理准备混音](/images/ksdnb/KAN_Samples_Music_Production_Blog_Landscape_Image_57.jpg)

混音准备决定了母带处理链实际能达到的效果——余量、参考曲目和新鲜的耳朵在任何插件加载之前都很重要。

### 留出足够的余量

混音在总线上的峰值应约为 **-6 dBFS**，而不是 -1 或 0 dBFS。这为母带处理留出空间，避免立即削波。最简单的实现方法：在每个工程开始时将主推子拉到 -6 dB，详见[增益分级指南](https://kansamples.com/blogs/learn/gain-staging-routing-mix)。

### 与专业曲目对比参考

将你的混音与同类型中已完成、经过专业母带处理的曲目进行对比。混音在母带处理前应处于同一水平——相似的频率平衡、各元素之间相似的相对电平。如果你的混音听起来与专业参考曲目完全不同，母带处理无法弥合这一差距。

### 在多个系统上检查

在认为混音可以进入母带处理之前，请在监听音箱、耳机、手机扬声器、车载音响以及任何其他可用系统上聆听。在某个系统上出现而在另一个系统上没有的问题属于混音问题，而非母带问题——请在混音中解决它们。

## 各类型的响度目标

DnB 和 UK dubstep 有不同于其他类型的特定响度惯例。

**流媒体平台发行：** 目标约为
**-9 至 -8 LUFS 集成响度**。这既能与其他电子音乐发行作品保持竞争力，又不会响到让流媒体平台大幅降低音量的程度。
[Spotify 默认将响度归一化至 -14 LUFS](https://artists.spotify.com/help/article/loudness-normalization)；母带处理在 -9 至 -8 LUFS 的曲目在 Spotify 上会被衰减 5-6 dB，
这对该流派而言是可以接受的。

**俱乐部/DJ 发行：** 面向 DJ 播放的曲目，目标约为
**-8 至 -6 LUFS 集成响度**。
额外的响度能为 DJ 混音提供更多余量，并帮助曲目在俱乐部音响系统上更具竞争力。真峰值上限设为 -1 dBTP，以防止消费级 DAC 转换时出现采样间削波。

**黑胶发行：** 目标不同且更为保守
——通常为 **-12 至 -10 LUFS**，并且需要更加关注
低频单声道兼容性和立体声宽度控制。黑胶母带处理是一门
专业学科；除非你具备专门的黑胶母带处理经验，否则不要自己为黑胶做母带。

完整的 LUFS 全景内容请参阅
[流媒体母带处理指南](https://kansamples.com/blogs/learn/mastering-loudness-lufs-streaming)。

## 母带处理子文章

本中心涵盖基础知识。以下深度文章通过具体工作流程、设置和决策，
将各个领域进一步展开。

▸ 母带处理深度文章

1

[什么是母带处理，以及它为何对地下电子
音乐至关重要？ →](https://kansamples.com/blogs/learn/what-is-mastering-music)

深入定义母带处理——混音与
母带处理的区别、母带处理能做什么与不能做什么、流媒体平台
响度归一化、常见的母带处理误区、良好的混音何时能让
母带处理变得轻松。

2

[流媒体母带处理——响度、LUFS 与真峰值 →](https://kansamples.com/blogs/learn/mastering-loudness-lufs-streaming)

LUFS 详解、各平台的响度归一化目标
（Spotify、Apple Music、YouTube）、真峰值与采样峰值、集成
响度与短期 LUFS、动态范围、计量工具。

3

[DnB 的 DIY 母带处理链——EQ、压缩、限制与立体声
处理 →](https://kansamples.com/blogs/learn/diy-mastering-chain-dnb)

完整的 DIY 工作流程——准备工作、母带 EQ、胶水压缩、
中/侧处理、立体声优化、符合真峰值要求的限制处理、
多音量检查以及导出设置。

4

[自行母带处理与专业母带处理——何时采用哪种
→](https://kansamples.com/blogs/learn/self-mastering-vs-professional-mastering)

两种方式各自的优缺点、何时自行母带处理即可、
何时需要专业人士、选择母带工程师时应关注什么、成本预期、
在线母带处理服务、如何
沟通你的需求。

## 何时自行母带处理，何时聘请专业人士

这一决定取决于发行场景、你的技能水平以及
发行的利害程度。

**在以下情况自行母带处理：** 发行是非正式的（SoundCloud、
demo、DJ 工具），你仍在学习母带处理，专业母带处理的预算
与发行形式不相称，或者你需要
为流媒体发行快速交付。

**在以下情况下请聘请专业人士：** 作品将交给唱片公司发行、你要压制黑胶、这首曲目代表你职业生涯中的重要时刻、母带将在多个平台上用于商业用途，或者你正在为一张 EP 或专辑做母带处理，而各曲目之间的一致性至关重要。

完整的决策框架请参阅
[自行母带处理与专业母带处理指南](https://kansamples.com/blogs/learn/self-mastering-vs-professional-mastering)。

## 接下来是什么 - 相关主题

母带处理位于制作流程的末端。混音支柱涵盖母带处理之前发生的事情；工作流程支柱涵盖完成曲目并将其发行的更广泛过程。

▸ 继续学习

[混音中心 →](https://kansamples.com/blogs/learn/mixing-dnb-dubstep)
[工作流程中心 →](https://kansamples.com/blogs/learn/producer-workflow-tips)
[声音设计中心 →](https://kansamples.com/blogs/learn/sound-design-dnb-dubstep)
[鼓编程中心 →](https://kansamples.com/blogs/learn/drum-programming-arrangement)
[采样中心 →](https://kansamples.com/blogs/learn/sampling-guide-producers)

### 混音就绪的采样可减少母带处理阶段的工作量

KAN Samples 采样包在制作时保持了统一的电平、干净的瞬态和均衡的频率内容——因此用它们构建的混音能够很好地通过任何母带处理链，无论是自行母带处理还是发送给专业人士。

[浏览 KAN 采样包 →](https://kansamples.com/collections/products)
