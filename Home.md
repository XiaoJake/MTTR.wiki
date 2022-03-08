https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2650839700&idx=1&sn=2ae4052d6ed0bba0ab749db99084ee63&chksm=84e55eeab392d7fcfcf0ee694a37c37e7c2441faf4afa4865a987c690cde94129b7464a298ca&mpshare=1&scene=1&srcid=0307P1heJmnDdZqAo4hNcxTi&sharer_sharetime=1646641039336&sharer_shareid=040ce859203a3ad6dcf8281210787564&version=4.0.0.6023&platform=win#rd

单GPU每秒76帧

基于注意力的深度神经网络（DNN）在NLP和CV等不同领域的各种任务上都表现出了卓越的性能。这些进展使得此类网络（如 Transformer）成为解决多模态问题的有力候选。特别是近一两年，Transformer 模型已经开始在CV任务上大展手脚，从目标识别到检测，效果优于通用的CNN视觉骨干网络。

参考视频对象分割（referring video object segmentation, RVOS）任务涉及到给定视频帧中文本参考对象实例的分割。相比之下，在得到更广泛研究的参考图像分割（referring image segmention, RIS）任务中，对象主要通过它们的外观进行参考。在RVOS中，对象可以通过它们正在执行或参与的动作进行参考。这使得 RVOS比RIS复杂得多，因为参考动作的文本表达通常无法从单个静态帧中推导出来。

此外，与基于图像的 RIS 不同，RVOS 方法可能还需要跨多个帧（即跟踪）来建立参考对象的数据关联，以处理遮挡或运动模糊这类的干扰。

为了解决这些挑战，现有 RVOS 方法往往依赖复杂的 pipeline。在被CVPR 2022接收的一篇论文《End-to-End Referring Video Object Segmentation with Multimodal Transformers》中，来自以色列理工学院的研究者提出了一种简单的、基于Transformer的端到端RVOS方法——Multimodal Tracking Transformer（MTTR ）。
