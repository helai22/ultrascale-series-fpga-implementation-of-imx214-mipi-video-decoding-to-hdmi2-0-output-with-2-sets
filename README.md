![语言](https://img.shields.io/badge/语言-verilog_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-vivado-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">UltraScale+系列FPGA实现 IMX214 MIPI 视频解码转HDMI2.0输出，提供2套工程源码和技术支持</span>
===========================

# 1、前言

Xilinx系列FPGA实现MIPI视频解码现状： MIPI视频解码分为D-PHY和CSI-2两大部分，其中D-PHY属于物理层，依托硬件，灵活性不高，方案不多；

CSI-2属于协议层，依托代码，灵活性很高，方案很多；

所以只要实现了D-PHY，MIPI-CSI解码其实就很灵活了；

目前Xilinx系列FPGA实现提供了多种MIPI D-PHY方案；

第一种是使用专用的D-PHY芯片实现D-PHY功能，比如MC20901，该方案优点是设计简单，缺点是硬件成本较高；

第二种是使用权电阻网络实现D-PHY功能，该方案是Xilinx官方推荐的一种简单、低速的D-PHY方案，通常用于测试，该方案优点是电路简单，硬件成本低，缺点是性能适中，无法用于高端场景；

第三种是使用软核IP实现D-PHY功能，但该方案仅限于UltraScale+和Zynq UltraScale+高端系列FPGA，该方案优点是设计简单，缺点是硬件成本极高；

然后D-PHY信号进入Xilinx官方的MIPI CSI-2 RX Subsystem IP实现CSI功能，即实现MIPI视频解码，另外，也可以使用自己写的CSI模块实现CSI功能；

本设计使用UltraScale+和Zynq UltraScale+高端系列FPGA，所以无需考虑D-PHY部分；

Xilinx系列FPGA实现HDMI2.0视频收发现状： 目前Xilinx系列FPGA实现提供了多种HDMI2.0视频收发方案；

对于纯FPGA而言，需要用到GT高速接口资源实现编解码，但要求K7及其以上系列FPGA，以HDMI2.0为例，Xilinx官方提供了基于Video PHY Controller为核心的一整套HDMI2.0收发方案，此外，还可以直接使用GT高速接口IP核配置为GT-HDMI编解码模式，或者配置为DP编解码模式；

对于Zynq系列FPGA而言，既可以使用PL端的GT高速接资源做HDMI2.0视频收发，也可以使用PS端的DP外设做4K视频收发；

本博主擅长Xilinx系列FPGA实现HDMI2.0视频收发方案设计，本设计采用基于Video PHY Controller为核心的一整套HDMI2.0收发方案，最高支持3840x2160@60Hz；

## 工程概述

本设计基于Xilinx系列FPGA实现 IMX214 MIPI 视频解码转HDMI2.0输出的工程解决方案，最高支持4K@60Hz分辨率；

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出模式；

然后MIPI视频送入Xilinx官方的MIPI CSI-2 RX Subsystem IP核实现D-PHY+CSI功能；

然后视频送入第三方的Bayer To RGB IP核实现RAW10转RGB888功能；

然后视频送入Xilinx第三方的Gamma Correction实现伽马校正功能；

然后送入Xilinx官方的VDMA IP核实现视频三帧缓存；

视频从VDMA读出后送入Xilinx官方的AXI4-Stream Data FIFO IP核实现视频缓冲；

然后送入Xilinx官方的HDMI 1.4/2.0 Transmitter Subsystem IP核实现HDMI2.0视频编码；

然后送入Xilinx官方的Video PHY Controller IP核实现并串转换，并输出高速差分的HDMI2.0视频；

HDMI2.0视频再送入板载的DP159或其他同等功能的驱动芯片，以增强高速信号的输出驱动能力；

最后使用HDMI2.0线缆连接至显示器即可输出显示采集的视频；

上述IP和IC需要SDK或者vitis配置，所以需要调用MicroBlaze或者Zynq软核；

针对目前市面上主流的项目需求，本博客共设计了2套工程源码，详情如下： 现对上述2套工程源码做如下解释，方便读者理解：

![](https://i-blog.csdnimg.cn/direct/4a4963af2d184113b0df38a34c4c864b.png)

### 工程源码1

开发板FPGA型号为Xilinx–>Kintex7-UltraScale+ xcku3p-ffva676-2-i；

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214 输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出，一个时钟输出4个像素模式；

然后MIPI视频送入Xilinx官方的MIPI CSI-2 RX Subsystem IP核实现D-PHY+CSI功能；

然后视频送入第三方的Bayer To RGB IP核实现RAW10转RGB888功能；

然后视频送入Xilinx第三方的Gamma Correction实现伽马校正功能；

然后送入Xilinx官方的VDMA IP核实现视频三帧缓存；

视频从VDMA读出后送入Xilinx官方的AXI4-Stream Data FIFO IP核实现视频缓冲；

然后送入Xilinx官方的HDMI 1.4/2.0 Transmitter Subsystem IP核实现HDMI2.0视频编码；

然后送入Xilinx官方的Video PHY Controller IP核实现并串转换，并输出高速差分的HDMI2.0视频，输出分辨率配置为1920x1080@60Hz；

HDMI2.0视频再送入板载的DP159或其他同等功能的驱动芯片，以增强高速信号的输出驱动能力；

最后使用HDMI2.0线缆连接至显示器即可输出显示采集的视频；

本设计使用UltraScale-GTY高速接口，适用于Xilinx-Kintex7-UltraScale+系列FPGA实现HDMI2.0视频收发应用；

### 工程源码2

开发板FPGA型号为Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-2-i；

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214 输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出，一个时钟输出4个像素模式；

然后MIPI视频送入Xilinx官方的MIPI CSI-2 RX Subsystem IP核实现D-PHY+CSI功能；

然后视频送入第三方的Bayer To RGB IP核实现RAW10转RGB888功能；

然后视频送入Xilinx第三方的Gamma Correction实现伽马校正功能；

然后送入Xilinx官方的VDMA IP核实现视频三帧缓存；

视频从VDMA读出后送入Xilinx官方的AXI4-Stream Data FIFO IP核实现视频缓冲；

然后送入Xilinx官方的HDMI 1.4/2.0 Transmitter Subsystem IP核实现HDMI2.0视频编码；

然后送入Xilinx官方的Video PHY Controller IP核实现并串转换，并输出高速差分的HDMI2.0视频，输出分辨率配置为1920x1080@60Hz；

HDMI2.0视频再送入板载的DP159或其他同等功能的驱动芯片，以增强高速信号的输出驱动能力；

最后使用HDMI2.0线缆连接至显示器即可输出显示采集的视频；

本设计使用UltraScale-GTH高速接口，适用于Xilinx-Zynq UltraScale+ MPSoC系列FPGA实现HDMI2.0视频收发应用；

本博客详细描述了Xilinx系列FPGA实现 IMX214 MIPI 视频解码转HDMI2.0输出的设计方案，工程代码可综合编译上板调试，可直接项目移植，适用于在校学生、研究生项目开发，也适用于在职工程师做学习提升，可应用于医疗、军工等行业的高速接口或图像处理领域；

提供完整的、跑通的工程源码和技术支持；

工程源码和技术支持的获取方式放在了文章末尾，请耐心看到最后；

## 免责声明

本工程及其源码即有自己写的一部分，也有网络公开渠道获取的一部分(包括CSDN、Xilinx官网、Altera官网以及其他开源免费获取渠道等等)，若大佬们觉得有所冒犯，请私信批评教育；

部分模块源码转载自上述网络，版权归原作者所有，如有侵权请联系我们删除；

基于此，本工程及其源码仅限于读者或粉丝个人学习和研究，禁止用于商业用途，若由于读者或粉丝自身原因用于商业用途所导致的法律问题，与本博客及博主无关，请谨慎使用。

# 2、相关方案推荐

## 我已有的所有工程源码总目录----方便你快速找到自己喜欢的项目

其实一直有朋友反馈，说我的博客文章太多了，乱花渐欲迷人，自己看得一头雾水，不方便快速定位找到自己想要的项目，所以本博文置顶，列出我目前已有的所有项目，并给出总目录，每个项目的文章链接，当然，本博文实时更新。

以下是博客地址： 点击直接前往

## 我这里已有的 MIPI 编解码方案

我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码，既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，后续还将继续推出更过国产FPGA的MIPI解码方案，毕竟目前国产化方案才是未来主流，后续也将推出更多MIPI编码的DSI方案，努力将FPGA的MIPI编解码方案做成白菜价。

基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看，专栏地址如下： 点击直接前往专栏

## 我已有的4K/8K视频处理解决方案

我的主页有FPGA 4K/8K视频处专栏，该专栏有4K/8K视频处理，包括简单的4K/8K视频收发、4K/8K视频缩放、4K/8K视频拼接等等；

以下是专栏地址： 点击直接前往

# 3、详细设计方案

## 设计框图

本设计使用的是Xilinx官方推荐的方案，该方案大致如下： 具体到本设计的工程详细设计方案框图如下：

![](https://i-blog.csdnimg.cn/direct/de1c344393ee4a708201cb1811413214.png)

![](https://i-blog.csdnimg.cn/direct/0472e2eca9aa4bba855411d7eedaafd9.png)

## 硬件设计架构

4K HDMI2.0 硬件设计架构如下： 本博主提供FPGA HDMI2.0视频收发的参考原理图，为PDF版本，里面包含了详细的电路设计，可节省你的硬件开发时间，如下：

![](https://i-blog.csdnimg.cn/blog_migrate/3de14c449552daffc6afb516c1896bc9.png)

![](https://i-blog.csdnimg.cn/direct/c5de76d118b1403ea393dc24da463a4d.png)

## FPGA开发板

本UP主有下列FPGA开发板均可实现4K@60Hz视频 HDMI2.0的收发，本博客仅仅是介绍了其中Zynq UltraScale+系列的开发板实现方案，需要其他方案的朋友可以在博客末尾联系到本UP，现有开发板方案如下： 1–>Xilinx Kintxe7 UltraScale+ FPGA开发板；

2–>Zynq UltraScale+ MPSoC FPGA开发板；

关于本博客使用的这款开发板详细信息，请参考我之前的博客，对这块开发板感兴趣的朋友可以咨询本UP获得；

博客链接如下： 点击直接前往

## IMX214 摄像头

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214 输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出模式；

IMX214 i2c配置在vitis软件代码中；

IMX214摄像头如下：

![](https://i-blog.csdnimg.cn/direct/43c6e302c4054da083031ff7b07ba34f.jpeg)

## MIPI D-PHY

由于本设计使用UltraScale+系列FPGA，软核方案自带D-PHY，所以不再需要配套的D-PHY芯片或者权电阻D-PHY电路，也就是MIPI输入电路不再需要分理处LP低功耗电路，直接将HS差分时钟对和数据对直接连到FPGA的HP-BANK即可；

！！！注意 ！！！注意 如果你的开发板FPGA型号不是UltraScale+系列，则需要D-PHY电路，否则无法解码MIPI视频；

## MIPI CSI-2 RX Subsystem

然后MIPI视频送入Xilinx官方的MIPI CSI-2 RX Subsystem IP核实现D-PHY+CSI功能，当然，这里主要是CSI功能，即MIPI协议层解码，IMX214 配置为4 Lane通道传输，四像素输出模式；

MIPI CSI-2 RX Subsystem配置如下： MIPI CSI-2 RX Subsystem在Block Design中如下：

![](https://i-blog.csdnimg.cn/direct/61f21c35d07340a6bd1b8f4feee1a7c0.png)

![](https://i-blog.csdnimg.cn/direct/bf43d1fa143b4ffc9d4c71856740d6a7.png)

## Bayer To RGB 图像格式转换

调用第三方的Bayer To RGB IP实现RAM转RGB功能，该IP通过Vitis的C代码软件配置，Sensor Demosaic配置如下： Bayer To RGB在Block Design中如下：

![](https://i-blog.csdnimg.cn/direct/0b8c89f294194524bb42b1cebeb7bdce.png)

![](https://i-blog.csdnimg.cn/direct/05ca9051c37d4d77bbf6bed30869e691.png)

## Gamma Correction 伽马校正

调用第三方的Gamma Correction IP实现伽马校正功能，该IP通过Vitis的C代码软件配置，Gammer LUT配置如下： Gamma Correction在Block Design中如下：

![](https://i-blog.csdnimg.cn/direct/cd537567c15d4f368cb86a1a76aa5dcc.png)

![](https://i-blog.csdnimg.cn/direct/b2dace58b3e6479e929e3196dc5daeaf.png)

## VDMA 图像缓存

解码后的MIPI视频送入Xilinx官方的VDMA IP核实现视频三帧缓存，功能十分简单，VDMA需要Vitis或者SDK软件配置，Block Design设计中如下：

![](https://i-blog.csdnimg.cn/direct/dae87fff36db4e9db9a1f19dd2a0eb6b.png)

## HDMI 1.4/2.0 Transmitter Subsystem

调用Xilinx官方的HDMI 1.4/2.0 Transmitter Subsystem IP核做4K音视频的编码工作，同时编码4K视频流和音频流并输出3路AXI4-Stream流和DDC控制信号；

HDMI 1.4/2.0 Transmitter Subsystem配置如下： 该IP需要在Vitis SDK中做进一步详细配置，详情参考Vitis SDK C语言软件代码；

值得注意的是，该IP使用的GT高速接口PLL类型要根据TX端输入的参考时钟而定，具体要结合你的原理图设计考虑，并非固定配置，详情可咨询博主；

![](https://i-blog.csdnimg.cn/blog_migrate/6b24585d47b3652a3d5238e5dc663628.png)

## Video PHY Controller

Video PHY Controller可做HDMI2.0视频的接收和发送的解串与串化；

对于HDMI2.0视频接收而言，可将原来高速串行信号解串为3路20bit的AXI4-Stream并行数据；

然后调用Xilinx官方的HDMI 1.4/2.0 Receiver Subsystem IP核做4K超清视频的解码工作，同时解码出AXI4-Stream流的音频流和视频流；

对于HDMI2.0视频发送而言，可将原3路20bit的AXI4-Stream并行数据串化为高速串行信号，输出的差分视频数据信号直接从FPGA的GT高速BANK输出，差分时钟信号直接从FPGA的LVDS高速BANK输出；

以HDMI2.0收发模式为例，Video PHY Controller配置如下： 该IP需要在Vitis SDK中做进一步详细配置，详情参考Vitis SDK C语言软件代码；

![](https://i-blog.csdnimg.cn/blog_migrate/210fd8ea87d6436834758462ddf5f43d.png)

## vivado逻辑工程源码架构

工程源码架构包括vivado Block Design逻辑设计和vitis SDK软件设计；

以工程源码2为例，Block Design逻辑设计架构截图如下： 以工程源码2为例，综合后的源码架构如下：

![](https://i-blog.csdnimg.cn/direct/03850f5dc4a844659f86444364a014f7.png)

![](https://i-blog.csdnimg.cn/direct/0552475c9a774dfcbe2fb6eea73943cd.png)

## vitis软件工程源码架构

Vitis软件代码如下： ！！！注意 ！！！注意 代码为了兼容不同板卡的外围IC，所以代码显得冗余复杂，图中标记的为必须使用到的代码，大多数保持默认即可；

工程源码1使用的是vivado2019.1的SDK；

![](https://i-blog.csdnimg.cn/direct/618582ddc7124ceb88314d928251f19d.png)

# 4、工程源码1详解–>KU3P版本

开发板FPGA型号：Xilinx–>Kintex7-UltraScale+ xcku3p-ffva676-2-i；

FPGA开发环境：Vivado2022.2；

输入：IMX214 摄像头，分辨率1920x1080@60Hz；

IMX214 模式配置：MIPI-4 Lane模式，RAW10颜色空间，一个时钟输出4个像素；

输出：HDMI2.0，分辨率1920x1080@60Hz；

MIPI-D-PHY方案：UltraScale+系列FPGA自带D-PHY；

MIPI-CSI2-RX方案：Xilinx官方MIPI CSI-2 RX Subsystem IP核；

图像缓存方案：Xilinx官方VDMA方案，3帧缓存；

HDMI2.0发送方案：Xilinx系列FPGA GT高速接口方案；

使用GT高速接口类型：UltraScale-GTY高速接口；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：此工程目的是让读者掌握Xilinx系列FPGA实现4K MIPI视频解码转HDMI2.0输出的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/2f3db54a8fac4ec9a4c61600cd259e89.png)

# 5、工程源码2详解–>ZU4EV版本

开发板FPGA型号：Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-2-i；

FPGA开发环境：Vivado2022.2；

输入：IMX214 摄像头，分辨率1920x1080@60Hz；

IMX214 模式配置：MIPI-4 Lane模式，RAW10颜色空间，一个时钟输出4个像素；

输出：HDMI2.0，分辨率1920x1080@60Hz；

MIPI-D-PHY方案：UltraScale+系列FPGA自带D-PHY；

MIPI-CSI2-RX方案：Xilinx官方MIPI CSI-2 RX Subsystem IP核；

图像缓存方案：Xilinx官方VDMA方案，3帧缓存；

HDMI2.0发送方案：Xilinx系列FPGA GT高速接口方案；

使用GT高速接口类型：UltraScale-GTH高速接口；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：此工程目的是让读者掌握Xilinx系列FPGA实现4K MIPI视频解码转HDMI2.0输出的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/8561baa459384e54966c6f5a561d26b7.png)

# 6、工程移植说明

## vivado版本不一致处理

1：如果你的vivado版本与本工程vivado版本一致，则直接打开工程；

2：如果你的vivado版本低于本工程vivado版本，则需要打开工程后，点击文件–>另存为；

但此方法并不保险，最保险的方法是将你的vivado版本升级到本工程vivado的版本或者更高版本；

3：如果你的vivado版本高于本工程vivado版本，解决如下： 打开工程后会发现IP都被锁住了，如下： 此时需要升级IP，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

![](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

![](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

![](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)

![](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA型号不一致处理

如果你的FPGA型号与我的不一致，则需要更改FPGA型号，操作如下： 更改FPGA型号后还需要升级IP，升级IP的方法前面已经讲述了；

![](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)

![](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

## 其他注意事项

1：由于每个板子的DDR不一定完全一样，所以MIG IP需要根据你自己的原理图进行配置，甚至可以直接删掉我这里原工程的MIG并重新添加IP，重新配置；

2：根据你自己的原理图修改引脚约束，在xdc文件中修改即可；

3：纯FPGA移植到Zynq需要在工程中添加zynq软核；

# 7、上板调试验证并演示

## 准备工作

FPGA开发板，推荐使用本博的开发板；

IMX214 摄像头；

HDMI显示器或者电视；

HDMI线；

以工程源码2为例，开发板连接如下：

![](https://i-blog.csdnimg.cn/direct/43c6e302c4054da083031ff7b07ba34f.jpeg)

## IMX214 解码转HDMI2.0输出演示

IMX214 解码转HDMI2.0输出演示如下：


[点击前往观看](https://live.csdn.net/v/embed/471679)

# 8、福利：工程源码获取

福利：工程代码的获取 代码太大，无法邮箱发送，以某度网盘链接方式发送， 资料获取方式：私，或者文章末尾的V名片。

网盘资料如下： 此外，有很多朋友给本博主提了很多意见和建议，希望能丰富服务内容和选项，因为不同朋友的需求不一样，所以本博主还提供以下服务：

![](https://i-blog.csdnimg.cn/direct/3bb4d7844dde4e35a112ba243c1a0c10.png)

![](https://i-blog.csdnimg.cn/blog_migrate/3822b51eedd8e3bf90dbed737ac4a2e1.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=907285982094)

# 相关链接
我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

我的淘宝（阿里巴巴集团）店铺：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361

<span id="en">UltraScale+ Series FPGA Implementation of IMX214 MIPI Video Decoding to HDMI2.0 Output, with 2 Sets of Project Source Code and Technical Support</span>
===========================

# 1. Background

Current state of MIPI video decoding on Xilinx FPGAs: MIPI video decoding consists of two major parts: D-PHY and CSI-2. D-PHY belongs to the physical layer, relying on hardware, with low flexibility and few solutions;

CSI-2 belongs to the protocol layer, relying on code, with high flexibility and many solutions;

So as long as D-PHY is implemented, MIPI-CSI decoding is actually very flexible;

Currently, Xilinx FPGAs provide multiple MIPI D-PHY solutions;

The first is to use a dedicated D-PHY chip to implement the D-PHY function, such as MC20901, which has the advantage of simple design but the disadvantage of higher hardware cost;

The second is to use a resistor network to implement the D-PHY function. This is a simple, low-speed D-PHY solution officially recommended by Xilinx, usually used for testing. It has the advantages of simple circuit and low hardware cost, but the disadvantage of moderate performance, so it cannot be used in high-end scenarios;

The third is to use a soft core IP to implement the D-PHY function, but this solution is limited to UltraScale+ and Zynq UltraScale+ high-end series FPGAs. It has the advantage of simple design but the disadvantage of extremely high hardware cost;

Then the D-PHY signal enters the Xilinx official MIPI CSI-2 RX Subsystem IP to implement the CSI function, that is, to implement MIPI video decoding. In addition, you can also use a self-written CSI module to implement the CSI function;

This design uses UltraScale+ and Zynq UltraScale+ high-end series FPGAs, so there is no need to consider the D-PHY part;

Current state of HDMI2.0 video transmission on Xilinx FPGAs: Currently, Xilinx FPGAs provide multiple HDMI2.0 video transmission solutions;

For pure FPGAs, GT high-speed interface resources are needed to implement encoding and decoding, which requires K7 or above series FPGAs. Taking HDMI2.0 as an example, Xilinx officially provides a complete HDMI2.0 transmission solution based on the Video PHY Controller;

For Zynq series FPGAs, you can use either the PL-side GT high-speed interface resources for HDMI2.0 video transmission, or the PS-side DP peripheral for 4K video transmission;

I am good at designing HDMI2.0 video transmission solutions on Xilinx FPGAs. This design uses a complete HDMI2.0 transmission solution based on the Video PHY Controller, supporting up to 3840x2160@60Hz;

## Project Overview

This design is based on Xilinx series FPGAs to implement an IMX214 MIPI video decoding to HDMI2.0 output engineering solution, supporting up to 4K@60Hz resolution;

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz in MIPI-4 Lane output mode;

Then the MIPI video enters the Xilinx official MIPI CSI-2 RX Subsystem IP core to implement the D-PHY + CSI functions;

Then the video enters a third-party Bayer To RGB IP core to implement RAW10 to RGB888 conversion;

Then the video enters the Xilinx third-party Gamma Correction to implement gamma correction;

Then it enters the Xilinx official VDMA IP core to implement 3-frame video buffering;

After being read from VDMA, the video enters the Xilinx official AXI4-Stream Data FIFO IP core for video buffering;

Then it enters the Xilinx official HDMI 1.4/2.0 Transmitter Subsystem IP core for HDMI2.0 video encoding;

Then it enters the Xilinx official Video PHY Controller IP core for parallel-to-serial conversion and outputs high-speed differential HDMI2.0 video;

The HDMI2.0 video is then sent to the onboard DP159 or other driver chips with equivalent functions to enhance the output drive capability of high-speed signals;

Finally, connect it to a monitor with an HDMI2.0 cable to output and display the captured video;

The above IPs and ICs need to be configured by SDK or Vitis, so MicroBlaze or Zynq soft cores need to be called;

For the mainstream project demands on the market, this blog designs 2 sets of project source code in total, as follows: The above 2 sets of project source code are explained below to facilitate readers' understanding:

![Overview of the 2 project source releases](./figures/fig01_project_list_EN.png)

### Project Source 1

The development board FPGA model is Xilinx -> Kintex7-UltraScale+ xcku3p-ffva676-2-i;

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz with MIPI-4 Lane output and a 4-pixel-per-clock output mode;

Then the MIPI video enters the Xilinx official MIPI CSI-2 RX Subsystem IP core to implement the D-PHY + CSI functions;

Then the video enters a third-party Bayer To RGB IP core to implement RAW10 to RGB888 conversion;

Then the video enters the Xilinx third-party Gamma Correction to implement gamma correction;

Then it enters the Xilinx official VDMA IP core to implement 3-frame video buffering;

After being read from VDMA, the video enters the Xilinx official AXI4-Stream Data FIFO IP core for video buffering;

Then it enters the Xilinx official HDMI 1.4/2.0 Transmitter Subsystem IP core for HDMI2.0 video encoding;

Then it enters the Xilinx official Video PHY Controller IP core for parallel-to-serial conversion and outputs high-speed differential HDMI2.0 video, with the output resolution configured to 1920x1080@60Hz;

The HDMI2.0 video is then sent to the onboard DP159 or other driver chips with equivalent functions to enhance the output drive capability of high-speed signals;

Finally, connect it to a monitor with an HDMI2.0 cable to output and display the captured video;

This design uses UltraScale-GTY high-speed interfaces and is suitable for Xilinx-Kintex7-UltraScale+ series FPGAs to implement HDMI2.0 video transmission applications;

### Project Source 2

The development board FPGA model is Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-2-i;

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz with MIPI-4 Lane output and a 4-pixel-per-clock output mode;

Then the MIPI video enters the Xilinx official MIPI CSI-2 RX Subsystem IP core to implement the D-PHY + CSI functions;

Then the video enters a third-party Bayer To RGB IP core to implement RAW10 to RGB888 conversion;

Then the video enters the Xilinx third-party Gamma Correction to implement gamma correction;

Then it enters the Xilinx official VDMA IP core to implement 3-frame video buffering;

After being read from VDMA, the video enters the Xilinx official AXI4-Stream Data FIFO IP core for video buffering;

Then it enters the Xilinx official HDMI 1.4/2.0 Transmitter Subsystem IP core for HDMI2.0 video encoding;

Then it enters the Xilinx official Video PHY Controller IP core for parallel-to-serial conversion and outputs high-speed differential HDMI2.0 video, with the output resolution configured to 1920x1080@60Hz;

The HDMI2.0 video is then sent to the onboard DP159 or other driver chips with equivalent functions to enhance the output drive capability of high-speed signals;

Finally, connect it to a monitor with an HDMI2.0 cable to output and display the captured video;

This design uses UltraScale-GTH high-speed interfaces and is suitable for Xilinx-Zynq UltraScale+ MPSoC series FPGAs to implement HDMI2.0 video transmission applications;

This blog describes in detail the design scheme of Xilinx series FPGAs implementing IMX214 MIPI video decoding to HDMI2.0 output. The project code can be synthesized, compiled and debugged on board, and can be directly ported to projects. It is suitable for college students and graduate project development, as well as for in-service engineers to learn and improve. It can be applied to high-speed interface or image processing fields in medical, military and other industries;

Complete, working project source code and technical support are provided;

The way to obtain the project source code and technical support is placed at the end of the article, please read patiently to the end;

## Disclaimer

This project and its source code contain both parts written by myself and parts obtained from public channels (including CSDN, Xilinx official website, Altera official website and other open-source free channels, etc.). If you feel offended, please send a private message for criticism and education;

Some module source codes are reprinted from the above networks, and the copyright belongs to the original author. If there is any infringement, please contact us to delete;

Based on this, this project and its source code are limited to personal learning and research by readers or fans, and commercial use is prohibited. If legal problems arise from commercial use due to the reader or fan's own reasons, they have nothing to do with this blog and the blogger. Please use with caution.
# 2. Related Solutions

## Complete Index of All My Project Sources

In fact, many friends have been saying that I have too many blog articles and cannot quickly locate the project they want, so this post is pinned to list all the projects I currently have, along with the master index and the article link of each project. This post is updated in real time.

The blog address is as follows: Click to go directly

## MIPI Encode/Decode Solutions I Already Have

I currently have rich FPGA-based MIPI encode/decode solutions, mainly MIPI decoding, including both pure VHDL MIPI decoding and MIPI decoding using Xilinx official IPs, both 2-lane MIPI decoding and 4-lane MIPI decoding, and both 4K resolution MIPI decoding and lower resolutions;

So I built a dedicated MIPI encode/decode column and put all MIPI encode/decode blogs into it. Friends who have project needs or learning interest in FPGA MIPI encode/decode can visit my column. The column address is as follows: Click to go to the column

## 4K/8K Video Processing Solutions I Already Have

My homepage has an FPGA 4K/8K video processing column, which covers 4K/8K video processing, including simple 4K/8K video transmission, 4K/8K video scaling, 4K/8K video stitching, etc.;

The column address is as follows: Click to go directly

# 3. Detailed Design Scheme

## Design Block Diagram

This design uses the solution officially recommended by Xilinx, which is roughly as follows: The detailed design block diagram of this project is as follows:

![Xilinx official reference design](https://i-blog.csdnimg.cn/direct/de1c344393ee4a708201cb1811413214.png)

![Design block diagram](./figures/fig02_block_diagram_EN.png)

## Hardware Design Architecture

The 4K HDMI2.0 hardware design architecture is as follows: I provide a reference schematic of FPGA HDMI2.0 video transmission in PDF format, which contains detailed circuit design to save your hardware development time, as follows:

![Hardware design architecture](https://i-blog.csdnimg.cn/blog_migrate/3de14c449552daffc6afb516c1896bc9.png)

![Reference schematic](https://i-blog.csdnimg.cn/direct/c5de76d118b1403ea393dc24da463a4d.png)

## FPGA Development Board

I have the following FPGA development boards that can implement 4K@60Hz HDMI2.0 video transmission. This blog only introduces the Zynq UltraScale+ series development board implementation; friends who need other solutions can contact me at the end of the blog. The existing development board solutions are as follows: 1 -> Xilinx

2 -> Zynq UltraScale+ MPSoC FPGA development board;

For details of the development board used in this blog, please refer to my previous blog. Friends interested in this development board can consult me;

The blog link is as follows: Click to go directly

## IMX214 Camera

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz in MIPI-4 Lane output mode;

The IMX214 I2C configuration is in the Vitis software code;

The IMX214 camera is as follows:

![IMX214 camera](https://i-blog.csdnimg.cn/direct/43c6e302c4054da083031ff7b07ba34f.jpeg)

## MIPI D-PHY

Since this design uses UltraScale+ series FPGAs, the soft core solution includes D-PHY, so no matching D-PHY chip or resistor-network D-PHY circuit is needed. That is, the MIPI input circuit no longer needs the LP low-power separation circuit; connect the HS differential clock pair and data pair directly to the FPGA HP-BANK;

!!! Note !!! Note that if your development board FPGA model is not UltraScale+ series, a D-PHY circuit is required, otherwise MIPI video cannot be decoded;

## MIPI CSI-2 RX Subsystem

Then the MIPI video enters the Xilinx official MIPI CSI-2 RX Subsystem IP core to implement the D-PHY + CSI functions. Here it is mainly the CSI function, that is, MIPI protocol-layer decoding. The IMX214 is configured for 4-lane transmission with 4-pixel output mode;

The MIPI CSI-2 RX Subsystem configuration is as follows: The MIPI CSI-2 RX Subsystem in the Block Design is as follows:

![MIPI CSI-2 RX Subsystem configuration](https://i-blog.csdnimg.cn/direct/61f21c35d07340a6bd1b8f4feee1a7c0.png)

![MIPI CSI-2 RX Subsystem in Block Design](https://i-blog.csdnimg.cn/direct/bf43d1fa143b4ffc9d4c71856740d6a7.png)

## Bayer To RGB Image Format Conversion

Call the third-party Bayer To RGB IP to implement RAW to RGB conversion. This IP is configured by Vitis C code. The Sensor Demosaic configuration is as follows: Bayer To RGB in the Block Design is as follows:

![Bayer To RGB configuration](https://i-blog.csdnimg.cn/direct/0b8c89f294194524bb42b1cebeb7bdce.png)

![Bayer To RGB in Block Design](https://i-blog.csdnimg.cn/direct/05ca9051c37d4d77bbf6bed30869e691.png)

## Gamma Correction

Call the third-party Gamma Correction IP to implement gamma correction. This IP is configured by Vitis C code. The Gamma LUT configuration is as follows: Gamma Correction in the Block Design is as follows:

![Gamma LUT configuration](https://i-blog.csdnimg.cn/direct/cd537567c15d4f368cb86a1a76aa5dcc.png)

![Gamma Correction in Block Design](https://i-blog.csdnimg.cn/direct/b2dace58b3e6479e929e3196dc5daeaf.png)

## VDMA Image Buffering

The decoded MIPI video enters the Xilinx official VDMA IP core to implement 3-frame video buffering. The function is very simple. VDMA needs to be configured by Vitis or SDK software. In the Block Design it is as follows:

![VDMA in Block Design](https://i-blog.csdnimg.cn/direct/dae87fff36db4e9db9a1f19dd2a0eb6b.png)

## HDMI 1.4/2.0 Transmitter Subsystem

Call the Xilinx official HDMI 1.4/2.0 Transmitter Subsystem IP core for 4K audio/video encoding. It encodes 4K video streams and audio streams simultaneously and outputs 3 AXI4-Stream streams and DDC control signals;

The HDMI 1.4/2.0 Transmitter Subsystem configuration is as follows: This IP needs further detailed configuration in Vitis SDK; refer to the Vitis SDK C code for details;

Note that the GT high-speed interface PLL type used by this IP depends on the reference clock input at the TX side. It should be considered together with your schematic design and is not a fixed configuration. Consult the blogger for details;

![HDMI Transmitter Subsystem configuration](https://i-blog.csdnimg.cn/blog_migrate/6b24585d47b3652a3d5238e5dc663628.png)

## Video PHY Controller

The Video PHY Controller can perform deserialization and serialization for HDMI2.0 video reception and transmission;

For HDMI2.0 video reception, it can deserialize the original high-speed serial signal into 3 channels of 20-bit AXI4-Stream parallel data;

Then call the Xilinx official HDMI 1.4/2.0 Receiver Subsystem IP core for 4K UHD video decoding, and decode the AXI4-Stream audio and video streams at the same time;

For HDMI2.0 video transmission, it can serialize the original 3 channels of 20-bit AXI4-Stream parallel data into high-speed serial signals. The output differential video data signal is output directly from the FPGA GT high-speed BANK, and the differential clock signal is output directly from the FPGA LVDS high-speed BANK;

Taking HDMI2.0 transmission mode as an example, the Video PHY Controller configuration is as follows: This IP needs further detailed configuration in Vitis SDK; refer to the Vitis SDK C code for details;

![Video PHY Controller configuration](https://i-blog.csdnimg.cn/blog_migrate/210fd8ea87d6436834758462ddf5f43d.png)

## Vivado Logic Project Source Architecture

The project source architecture includes the Vivado Block Design logic design and the Vitis SDK software design;

Taking Project Source 2 as an example, the Block Design logic design architecture screenshot is as follows: Taking Project Source 2 as an example, the post-synthesis source architecture is as follows:

![Block Design architecture](https://i-blog.csdnimg.cn/direct/03850f5dc4a844659f86444364a014f7.png)

![Post-synthesis source architecture](https://i-blog.csdnimg.cn/direct/0552475c9a774dfcbe2fb6eea73943cd.png)

## Vitis Software Project Source Architecture

The Vitis software code is as follows: !!! Note !!! Note that the code is redundant and complex to be compatible with peripheral ICs of different boards. The marked parts are the code that must be used; most others can keep the default;

Project Source 1 uses the SDK of vivado2019.1;

![Vitis software code](https://i-blog.csdnimg.cn/direct/618582ddc7124ceb88314d928251f19d.png)
# 4. Project Source 1 Details -> KU3P Version

Development board FPGA model: Xilinx -> Kintex7-UltraScale+ xcku3p-ffva676-2-i;

FPGA development environment: Vivado2022.2;

Input: IMX214 camera, resolution 1920x1080@60Hz;

IMX214 mode configuration: MIPI-4 Lane mode, RAW10 color space, 4 pixels output per clock;

Output: HDMI2.0, resolution 1920x1080@60Hz;

MIPI-D-PHY solution: UltraScale+ series FPGAs have built-in D-PHY;

MIPI-CSI2-RX solution: Xilinx official MIPI CSI-2 RX Subsystem IP core;

Image buffering solution: Xilinx official VDMA solution, 3-frame buffering;

HDMI2.0 transmission solution: Xilinx series FPGA GT high-speed interface solution;

GT high-speed interface type used: UltraScale-GTY high-speed interface;

For the project source architecture, please refer to the "Project Source Architecture" subsection in Chapter 3 above;

Project purpose: The purpose of this project is to let readers master the design ability of Xilinx series FPGAs to implement 4K MIPI video decoding to HDMI2.0 output, so as to be able to port and design their own projects;

The resource consumption and power consumption of the project are as follows:

![Resource consumption and power consumption of Project Source 1](https://i-blog.csdnimg.cn/direct/2f3db54a8fac4ec9a4c61600cd259e89.png)

# 5. Project Source 2 Details -> ZU4EV Version

Development board FPGA model: Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-2-i;

FPGA development environment: Vivado2022.2;

Input: IMX214 camera, resolution 1920x1080@60Hz;

IMX214 mode configuration: MIPI-4 Lane mode, RAW10 color space, 4 pixels output per clock;

Output: HDMI2.0, resolution 1920x1080@60Hz;

MIPI-D-PHY solution: UltraScale+ series FPGAs have built-in D-PHY;

MIPI-CSI2-RX solution: Xilinx official MIPI CSI-2 RX Subsystem IP core;

Image buffering solution: Xilinx official VDMA solution, 3-frame buffering;

HDMI2.0 transmission solution: Xilinx series FPGA GT high-speed interface solution;

GT high-speed interface type used: UltraScale-GTH high-speed interface;

For the project source architecture, please refer to the "Project Source Architecture" subsection in Chapter 3 above;

Project purpose: The purpose of this project is to let readers master the design ability of Xilinx series FPGAs to implement 4K MIPI video decoding to HDMI2.0 output, so as to be able to port and design their own projects;

The resource consumption and power consumption of the project are as follows:

![Resource consumption and power consumption of Project Source 2](https://i-blog.csdnimg.cn/direct/8561baa459384e54966c6f5a561d26b7.png)

# 6. Project Porting Instructions

## Vivado Version Mismatch Handling

1: If your vivado version is the same as the project vivado version, open the project directly;

2: If your vivado version is lower than the project vivado version, open the project and click File -> Save As;

But this method is not reliable. The most reliable method is to upgrade your vivado version to the project vivado version or higher;

3: If your vivado version is higher than the project vivado version, the solution is as follows: After opening the project, you will find that the IPs are all locked, as follows: At this time, the IP needs to be upgraded, as follows:

![IP locked](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

![IP upgrade step 1](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

![IP upgrade step 2](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

![IP upgrade step 3](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)

![IP upgrade step 4](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA Model Mismatch Handling

If your FPGA model is different from mine, you need to change the FPGA model, as follows: After changing the FPGA model, you also need to upgrade the IP. The IP upgrade method has been described above;

![FPGA model change 1](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)

![FPGA model change 2](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)

![FPGA model change 3](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

## Other Notes

1: Since the DDR of each board is not necessarily the same, the MIG IP needs to be configured according to your own schematic. You can even delete the MIG of my original project and re-add the IP and reconfigure it;

2: Modify the pin constraints according to your own schematic; just modify the xdc file;

3: To port from pure FPGA to Zynq, you need to add a Zynq soft core to the project;

# 7. On-Board Debug and Demonstration

## Preparation

FPGA development board, my development board is recommended;

IMX214 camera;

HDMI monitor or TV;

HDMI cable;

Taking Project Source 2 as an example, the development board connection is as follows:

![Development board connection](https://i-blog.csdnimg.cn/direct/43c6e302c4054da083031ff7b07ba34f.jpeg)

## IMX214 Decoding to HDMI2.0 Output Demo

The IMX214 decoding to HDMI2.0 output demo is as follows:

[Watch the video](https://live.csdn.net/v/embed/471679)

# 8. Project Source Acquisition

The source package is too large for e-mail delivery and is distributed via a Baidu Netdisk link;

Package contents:

![Baidu Netdisk package contents](https://i-blog.csdnimg.cn/direct/3bb4d7844dde4e35a112ba243c1a0c10.png)

![Additional services](https://i-blog.csdnimg.cn/blog_migrate/3822b51eedd8e3bf90dbed737ac4a2e1.png)

The project source can be purchased directly on Taobao (Alibaba Group);

Purchase link:

[Go to the purchase page](https://item.taobao.com/item.htm?ft=t&id=907285982094)

# Related Links

Master index of all my FPGA project sources -- find the project you want quickly:

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront:

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361
