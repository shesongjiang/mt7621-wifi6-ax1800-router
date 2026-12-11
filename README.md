# 【MT7621】WiFi6 AX1800 无线路由器

> **立创开源平台项目地址(含完整 EDA 工程、附件资料):**
> <https://oshwhub.com/ssj1322320585/wifi6ax1800-wireless-router>

联发科 MT7621A + MT7915DA + MT7975DN Wi-Fi 6 路由方案。

## 项目功能

### 超强网络性能

- **Wi-Fi 6 双频并发**
  - 2.4GHz:574Mbps(2×2 MU-MIMO + OFDMA)
  - 5GHz:1201Mbps(2×2 MU-MIMO + 1024-QAM + OFDMA)
  - 总速率:AX1800 级,满足 4K 流媒体/多设备游戏并发需求
- **千兆有线互联**:5× 千兆自适应以太网口(1 WAN + 4 LAN),支持链路聚合(可选)
- **硬件级加速**:MT7621A 集成 HNAT/HQoS 引擎,降低 CPU 负载,NAT 转发效率 >1Gbps

### 智能无线体验

- MU-MIMO + OFDMA:支持 8 终端同时传输,降低多设备拥堵延迟
- TWT(目标唤醒时间):延长 IoT 设备续航,减少信道争抢
- MT7975DN 高性能 FEM 模组:5GHz 频段穿墙能力提升 30%,覆盖面积达 150㎡(典型户型)

### 全场景智能管理

- Mesh 自组网(可选扩展):支持 802.11k/v/r 漫游协议,无缝切换节点
- QoS 智能调度:游戏/会议/流媒体优先级识别,自动分配带宽资源
- 安全防护:WPA3 加密、硬件防火墙(SPI + DoS 攻击防护)

### 灵活开发与扩展

- 预留 USB 3.0 接口:支持外接存储(轻量 NAS)或 4G/5G 模块
- 兼容 OpenWrt 等第三方固件
- 低功耗设计:28nm 制程芯片组,待机功耗 <3W

## 项目参数

- **MT7621A SoC**:双核 MIPS 880MHz,集成 5 端口千兆交换引擎与 HNAT 硬件加速
- **MT7915DA**:2×2 Wi-Fi 6(802.11ax)双频基带,支持 OFDMA、MU-MIMO、1024-QAM、TWT
- **MT7975DN**:高性能射频前端模块(FEM),集成功率放大器(PA)与低噪声放大器(LNA)
- 并发无线速率:574Mbps(2.4GHz)+ 1201Mbps(5GHz)= AX1800

## 原理解析(硬件说明)

原理框图:主控 MT7621A(路由、交换、连接);无线 2×2 2.4GHz WiFi 6(MT7975DN)+ 2×2 5GHz WiFi 6(MT7905DAN)via PCIe;有线 5 口千兆交换机;存储 SPI Flash + DDR3 SDRAM;扩展 USB;GPIO 接 LED 与按键。

![](https://image.lceda.cn/oshwhub/pullImage/72db163c42664ecfa0ff9618e5b924f5.png)

### 电源输入

使用 Type-C 接口输入 5V,减少一路 DC-DC,CC 数据线下拉 5.1K 电阻,让适配器识别为用电器。

![](https://image.lceda.cn/oshwhub/pullImage/60d27a294b4a4fb6855d327d1083ed42.png)

### CPU 供电

使用一颗 EA3059,支持 4 路输出,减少 DC-DC 布局大小。

![](https://image.lceda.cn/oshwhub/pullImage/939efa6f102348819abbd4bbb6aef9fc.png)

### FLASH 电路

使用一颗 W25Q128JVSIQ 作为固件存放 Flash。

![](https://image.lceda.cn/oshwhub/pullImage/54278468ac3f4c26a7a03d807853e346.png)

### USB 接口

常规 USB 接口,串联共模电感减少干扰。

![](https://image.lceda.cn/oshwhub/pullImage/baebf10d415e4b428cbf070a978097da.png)

### DDR 电路

DDR 使用一颗 NT5CC128M16JR-EK,DDR 供电使用 1117-1.5V。

![](https://image.lceda.cn/oshwhub/pullImage/5632be9a9e034cfebc2c2ae6e54a00cc.png)

### 网口电路

使用 MT7621 的 P0~P3 网口,一体式网络变压器接 RJ45。

![](https://image.lceda.cn/oshwhub/pullImage/19a5e58459d54b43967a6b8056805e71.png)
![](https://image.lceda.cn/oshwhub/pullImage/d2a349c15fb14d7ca096d9af4b13b775.png)

### 硬件配置、LED 和按键

CPU 硬件配置根据实际使用上件。SYS 指示灯使用 GPIO_0,POWER_LED 使用 GPIO_16,复位按键使用 GPIO_18。

![](https://image.lceda.cn/oshwhub/pullImage/caa8728ad1d9472c9b3bf037895175dd.png)
![](https://image.lceda.cn/oshwhub/pullImage/b7fcb81c07594d4980298c8c75074436.png)

### WiFi 电路

使用 MT7905 + MT7975 套片,接到 MT7621 的 PCIE0 和 PCIE1。

![](https://image.lceda.cn/oshwhub/pullImage/a675893fce984d0b832c66afa9ddf23a.png)
![](https://image.lceda.cn/oshwhub/pullImage/534e4439d9234109a9b6e40ace91dc74.png)
![](https://image.lceda.cn/oshwhub/pullImage/741b779b0771434e947eeb3b97e3f27b.png)

## 软件

使用 CH341 编程器可以直接烧录:

1. 选择固件
   ![](https://image.lceda.cn/oshwhub/pullImage/6af5bb98ebc747e1a1a4b9807b23b700.png)
2. 选择芯片型号(此处使用 W25Q128FV,可用其他厂家 25Q 系列),点击编程后等待完成
   ![](https://image.lceda.cn/oshwhub/pullImage/fe610e72d90240268f2d38f292fe5263.png)
   ![](https://image.lceda.cn/oshwhub/pullImage/de18c702d9244a9aaa9e233f21ef942f.png)

## 组装流程

![](https://image.lceda.cn/oshwhub/pullImage/76cfd258affa45768e2452df69f45f53.png)

## 实物图

![](https://image.lceda.cn/oshwhub/pullImage/39e4f1a5e16b42a99bb9309d74e868af.jpg)
![](https://image.lceda.cn/oshwhub/pullImage/296450cc7ea54e7bbbe9a83c0704e6a3.jpg)
![](https://image.lceda.cn/oshwhub/pullImage/dceed3eb1e3a4aebb4f33f15683b3f93.jpg)

## WiFi 测试图

![](https://image.lceda.cn/oshwhub/pullImage/5611cf2c241c466fac1e0960afc365df.jpg)

## 注意事项

本固件为基础固件,需要其他功能请自行编译。WiFi 驱动也需要自行处理,附件提供烧录固件。

## 工程文件

完整的嘉立创 EDA 工程(SCH/PCB/BOM 等)请在立创开源平台项目页登录后查看并下载:

<https://oshwhub.com/ssj1322320585/wifi6ax1800-wireless-router>
