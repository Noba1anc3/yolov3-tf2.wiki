![](https://pic3.zhimg.com/v2-615115eb6f8bbde538859348342475cc_1440w.jpg?source=172ae18b)

## 前言
之前，YOLO系列(v1-v3)作者 Joe Redmon 宣布不再继续CV方向的研究，引起学术圈一篇哗然。  
[YOLO之父宣布退出CV界，坦言无法忽视自己工作带来的负面影响](https://mp.weixin.qq.com/s?__biz=MzUxNjcxMjQxNg==&mid=2247496822&idx=2&sn=89fe4610a3993204c5c21058d9923c5d&chksm=f9a186f9ced60fefd543f86eaa05125b185560e0c6f27598575eaac5045c1b421b86b13421ea&scene=21#wechat_redirect)

![](https://pic1.zhimg.com/80/v2-2f50494720dcee903cb294833d8b2b79_1440w.jpg)

YOLOv4的作者阵容里并没有Joe Redmon，也验证了大神曾说不再继续CV研究的这条消息。但都木有YOLO之父Joe Redmon的论文，其名字为什么还敢叫YOLOv4呢，不怕被喷么？

YOLO(v1-v3)[官方代码库darknet亲自挂上了YOLOv4的论文和代码链接](https://github.com/pjreddie/darknet/commits/master).目前有153次pull，时隔两年，darknet更新了README，接收了来自论文一作AlexeyAB的pull requests.
![](https://pic2.zhimg.com/80/v2-93b244ce713da3bd32dde31e81b788a1_1440w.jpg?source=1940ef5c)

YOLO官方github正式加入YOLOv4的论文和代码链接，也意味着YOLOv4得到了Joe Redmon的认可，也代表着YOLO的停更与交棒。
![](https://pic1.zhimg.com/80/v2-5a381e10bc63f7d1aab38749cdcd8eff_1440w.jpg)

YOLOv4的一作是 Alexey Bochkovskiy，用过YOLO的同学，特别是用过Windows版YOLO的同学对这个名字一定很熟悉！  
因为他就是darknet另一个github版本的维护者，也就是YOLOv4的代码库：https://github.com/AlexeyAB/darknet

值得一提的是，这个版本的darknet的提交数已经来到 1777 次。
![](https://pic2.zhimg.com/80/v2-ee138d7e2760d1c06e456849b75dea31_1440w.jpg)

## 简介
![](https://picb.zhimg.com/80/v2-a1a8209035bce3342d7d1d08e49bb14c_1440w.jpg)

YOLOv4: Optimal Speed and Accuracy of Object Detection  
Paper: https://arxiv.org/abs/2004.10934  
Code : https://github.com/AlexeyAB/darknet  

![](https://picb.zhimg.com/80/v2-5f48982c03cdc7eb1a1324c6ee84f32a_1440w.jpg)

借用一位朋友对创新的理解，第一层是让人耳目一新的创新，例如Faster RCNN、YOLOv1、SSD；第二层是守正出奇的创新，比如从图像金字塔到特征金字塔；第三层是集成改进的创新，堆砌各种其他论文发表的tricks，迁移SOTA方法到其他特定领域。而今天发表的YOLOv4，从论文角度来看，属于第二层到第三层之间的创新水平。

YOLOv4的特点是集大成者，俗称堆料。但最终达到这么高的性能，一定是不断尝试、堆料、调参的结果，组合试验了大约20项近几年来各种深度学习和目标检测领域的tricks。下面看看堆了哪些料：
- Weighted-Residual-Connections (WRC)
- Cross-Stage-Partial-connections (CSP)
- Mosaic data augmentation
- Self-adversarial-training (SAT)
- Cross mini-Batch Normalization (CmBN)
- Mish activation function
- DropBlock regularization
- CIoU loss

其中主要有五个创新或改进：  
1.Mosaic（马赛克）数据增强，把四张图拼成一张图来训练，变相的等价于增大了mini-batch。这是从CutMix混合两张图的基础上改进；
![](https://pic2.zhimg.com/80/v2-d32feb26f8154299f79abf9843befeb3_720w.jpg?source=1940ef5c)  
2.Self-Adversarial Training(自对抗训练)，这是在一张图上，让神经网络反向更新图像，对图像做改变扰动，然后在这个图像上训练。这是图像风格化的主要方法，让网络反向更新图像来风格化图像;  
3.跨最小批的归一化（Cross mini-batch Normal），在CBN的基础上改进；
![](https://pic1.zhimg.com/80/v2-e7f102f8c2e4a09d904922306a3eb960_1440w.jpg)  
4.修改的SAM，从SAM的逐空间的attention，到逐点的attention；
![](https://pic2.zhimg.com/80/v2-440bfacec2a426272ef06e94a16837bb_1440w.jpg?source=1940ef5c)  
5.修改的PAN，把通道从相加（add）改变为concat，改变很小；
![](https://pic4.zhimg.com/80/v2-a1f0ccf10cea594c1aebcc98111c6dd5_1440w.jpg?source=1940ef5c)

总结一下YOLOv4框架：
- Backbone：CSPDarknet53
- Neck：SPP，PAN
- Head：YOLOv3
- YOLOv4 = CSPDarknet53+SPP+PAN+YOLOv3

至于tricks，那就更多了，堪称目标检测最强万花筒，Alexy大佬基本都给试验对比了一遍。下表是对分类网络的实验：
![](https://pic4.zhimg.com/v2-ce530753c58dd5360417dc8a9f2a46f8_r.jpg?source=1940ef5c)

在YOLOv4检测网络上，对比了四个loss（GIoU、CIoU、DIoU、MSE），标签平滑，Cosine学习率，遗传算法选超参数，Mosaic数据增强等各种方法。下表是YOLOv4检测网络上的消融实验结果。
![](https://pic1.zhimg.com/80/v2-e3adea6f23a11af073df4c65ec93eaf1_1440w.jpg?source=1940ef5c)

可以说，这篇论文有创新和改进，但多数是微小的改进。然而这篇文章对比了大量的，近几年新出来的tricks（细数的话有20多项），肯定得花费大量的时间和精力，工作量巨大。另外，作者Alexy最大的一个额外贡献是开发适配Windows版本的DarkNet，所以说工程上对技术社区的贡献也很大。如果要论突破性的创新，那肯定算不上。但总的来说，这篇论文还是比较良心的，毕竟这篇论文有五个改进创新点，各种tricks的消融对比实验做的非常多，属于实打实的劳苦功高了。而且实验结果也对大家很有启发。

作者总结的Yolov4三大贡献：
- 设计了强大而高效的检测模型，任何人都可以用 1080 Ti 和 2080 Ti训练这个超快而精准的模型
- 验证了很多近几年 SOTA 的深度学习目标检测训练技巧
- 修改了很多 SOTA 的方法，让它们对单GPU训练更加高效，例如 CBN，PAN，SAM等

作者总结了近几年的单阶段和双阶段的目标检测算法以及技巧，并用一个图概括了单阶段和双阶段目标检测网络的差别，two stage的检测网络相当于在one stage的密集检测上增加了一个稀疏的预测器，或者说one stage网络是two stage的RPN部分，是它的一个特例或子集。
![](https://pic1.zhimg.com/80/v2-db02470667cfcf36b8078377eccf755d_1440w.jpg)

作者将那些增加模型性能，只在训练阶段耗时增多，但不影响推理耗时的技巧称为 ——赠品（bag of freebies），也就是白给的提高精度的方法。而那些微微提高了推理耗时，却显著提升性能的，叫做——特价（bag of specials），就是那些不免费，但很实惠的技巧。

Bag of Freebies:
- Data Augmentation : Cutout, MixUp, **CutMix**, **Mosaic**, ...
- Regularization : Dropout, DropConnect, **DropBlock**
- Balance Pos-Neg Samples : Focal Loss, OHEM
- Loss Function : GIoU, DIoU, **CIoU**
- Others : **Label Smoothing, CmBN, Self-Adversarial-Training**

Bag of Specials:
- Enlarge Receptive Field : **SPP**, ASPP, RFB
- Attention : **Spatial Attention Module ( 0.1% cal ~ 0.5 top-1 acc )**
- Feature Mixture : FPN, SFAM, ASFF, BiFPN (EfficientDet)
- Activation Function : ReLU, SeLU, Swish, **Mish**, ...
- NMS : soft-NMS, DIoU NMS
- Others : **Cross-Stage-Partial-connections (CSP), Weighted-Residual-Connections (WRC), PAN**

![](https://pic4.zhimg.com/80/v2-dd7959839adc00c2803eb69574650a5a_1440w.jpg?source=1940ef5c)

### Mosaic
[Stitcher: Feedback-driven Data Provider for Object Detection](https://arxiv.org/pdf/2004.12432.pdf)

#### Motivation
Multi-scale training对模型训练很有帮助，即使在接近50 AP的高baseline上还有不俗的提升。然而，普通的Multi-scale training太低效，而SNIPER十分复杂，需要处理好label assignments, valid range tuning, positive/negative chip selection...

研究一种相比于SNIP, SNIPER, CSN更简洁使用的multiscale training方法

不管是普通训练还是multi-scale training，在COCO上训练出来的模型，小物体的AP永远是比中物体和大物体低很多。  
比如，在最常用的baseline: Faster R-CNN + ResNet 50-FPN (1x) 的结果：  
AP: 36.7 %, AP small: 21.1 %, AP mid: 39.9 %, AP large : 48.1 %

![](https://pic1.zhimg.com/80/v2-8d109decd543263419e0144ba28fac53_720w.jpg?source=1940ef5c)

小物体数量很多、但分布非常不均匀，有接近50%的图片中都没有小物体。

而后，统计了一下，在训练过程中小物体的loss分布。能直接反应模型学习情况的是loss，进一步发现在Baseline: Faster R-CNN + ResNet 50-FPN (1x)的训练过程中，有超过50% iterations中，小物体所产生的loss都非常低（不到总loss的0.1）。这说明在模型训练过程中，小物体提供给网络的监督是不足的。

通过上述分析，猜疑链形成：数据集中小物体分布不均匀 --> 训练中小物体学习不充分（Loss不足） --> 训练完的模型小物体精度差。

#### Method
有了前面multi-scale training和SNIPER的实验结果后，我们想到可以把图像缩小，并拼接在一起（逆SNIPER而行，SNIPER是裁剪，Stitcher是拼接）。如下图所示，我们把batch内每4张图都缩小到同样大小，之后拼成一张与正常普通同样大小的图作为训练。通过这样的方式，把大物体和中物体缩小成中物体和小物体，来均衡不同Scale物体在训练过程中的分布。

![](https://pic4.zhimg.com/80/v2-fb56109f548e8e7cf64e227026d520b5_720w.jpg?source=1940ef5c)

完全采用这种拼接图进行训练，在上文36.7%的baseline上得到了32.1%的结果。 然而，就算在32.1% 的 AP 中（AP small: 21.9, AP mid: 36.4, AP large: 36.8）的AP small仍然比36.7%的baseline中的AP small要高，这让我们看到了希望。这说明拼接图是有用的，只是没用好影响了最终效果。

前面对训练过程中loss的分析，给我们提供了一个自然而然的思路，就是直接用loss作为反馈信号，来指导拼接图的使用。我们采用了一种“缺啥补啥”的简单思路：如果上一个iteration中，小物体产生的loss不足（比例小于一个阈值），则下一个iteration就用拼接图；否则就用正常图片训练。这个思路将32.1%的结果一下子增长到了38.6%，且统计loss比例几乎不需要额外的计算量。

![](https://pic1.zhimg.com/80/v2-e187ca2fb4668fe9db89ef5dc0905233_720w.jpg?source=1940ef5c)

#### Experimental Result
（1）我们在Faster R-CNN、RetinaNet的1x / 2x上都进行了实验，有2个点左右的AP提升，且涨点主要来自于AP small。这符合我们最初的Motivation和方法设计。

（2）此外，我们还在更大的backbone / 更高的baseline (ResNext + Deformable) 、其他数据集 (PASCAL VOC)、Instance Segmentation (Mask R-CNN) 等settings上都做了实验验证，都有不同程度的效果提升。

![](https://pic4.zhimg.com/80/v2-40fd3e759a27bbdd1bf64b8c44bfc694_720w.jpg?source=1940ef5c)

解决过拟合问题：  
Stitcher可以起到防止过拟合的作用。在不用SyncBN之类的骚操作的情况下，延长最普通的Faster R-CNN + FPN模型的训练时间（6x）会有严重的过拟合（36.7-->35.6），但Stitcher却没有这个问题。因为在Stitcher训练过程中，拼接图像的挑选组合是随机的，拼接图像的多样性防止了过拟合的发生。

![](https://pic1.zhimg.com/80/v2-dccab011f6060f4e6962f8450828902d_720w.jpg?source=1940ef5c)

计算量代价：  
（1）对于Inference阶段，Stitcher 没有做任何修改，不需要调multi-scale testing之类的操作。所以，如果使用者只关心Inference time 的话，Stitcher带来的涨点可以说是完全免费的。  
（2）对于Training阶段，Stitcher 额外引入的操作包括：image stitching 和 loss ratio calculation这两步。经实测，后者可以忽略不计，额外的耗时集中在于前者对图像的interpolation. 我们在同一台 8 GPUs RTX 2080 TI 的机器上实测，对于Faster R-CNN + ResNet 50 + FPN的baseline上，加上Stitcher需要额外多训练15分钟左右。这相比于8个多小时的训练来说，多等15分钟也是可以接受的。

## 批评
很有价值但没有什么太大的意思，试了很多trick，最后选了一组最优的，相当于帮工程师试了一遍错。其实适用范围有限，工作中用到的数据集很多都是奇奇怪怪的，你怎么就知道这文章的结论适用你的数据集呢？像giou diou, ciou啥的，最后自己还是会亲自试的。

而且这已经不是Yolo系列的风格了，没什么好激动的，甚至让人感到失望。

为啥Yolo这么多人喜欢，工业界用的多（不出意外，应该是最多的），不是因为什么精度速度trade off 最优，比Yolo更快更好的模型多了去了，无数轻量级网络都是以YoloV3为base line的，不打败YoloV3都不好意思发论文。但工业界用的最多的还是YoloV3，主要原因还是简洁。

所谓的简洁，就是结构简单，一眼就懂，随便哪个框架，哪怕caffe 1.0都能顺手写出来。一路conv max-pool relu到底，通透。随便接个自己的数据一跑都能work，想要改大改小都很简单。

这感觉很过分，但很多时候都是不得已的，工业界使用的硬件五花八门，各自有各自的支持范围。但无论哪个硬件，他们一定会支持Yolo，Yolo就是所有硬件的交集。你比如一个推销FPGA的厂商要来演示，肯定会演示Yolo，能跑这个，就算保底了，客户也也就没那么多废话可问，Yolo嘛，大家都能背的。

虽然已经2020了，很多硬件都是不支持depth-wise conv的，甚至还有硬件只支持relu这一种激活函数的。没有sigmoid，那Attention相关的都可以不用想了。最近新出来的各种激活函数也不用想了，dilated conv是不可能的，什么，你还想Deformable和dynamic conv？怕不是在做梦吧？

所以这个新的Yolo v4，很多工程师大概率就是跟我一样了，极其兴奋的打开论文，然后心越看越凉。。。紧跟时代用新版Yolo秒杀客户的企图就这么泡汤了。。。最终，大家的demo仍然会定格在Yolo V3，然后根据硬件的需要魔改一番。Yolo如果放弃了他简洁通透conv到底的特点，和其他各路检测框架就没区别了，泯然众人矣。

## Reference
https://www.zhihu.com/question/390191723/answer/1185984775  
https://www.zhihu.com/question/390191723/answer/1177584901  
https://www.zhihu.com/question/390191723/answer/1177791957  
https://www.zhihu.com/question/390191723/answer/1178177369  
https://zhuanlan.zhihu.com/p/135909702  
https://zhuanlan.zhihu.com/p/135980432  

