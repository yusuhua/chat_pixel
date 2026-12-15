# ChatPixel

这是一个基于[Xiaozhi Arduino](https://github.com/coloz/xiaozhi-arduino)项目和[ESP32-HUB75-MatrixPanel-DMA](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA)项目实现的哆啦A梦语音助手，显示使用的是HUB75 RGB点阵屏。

<div align="center">
  <img src="docs/example.jpg" width="75%" />
</div>

## 开发经历

几年前，在Github里发现了**jnthas**的[ClockWise](https://github.com/jnthas/clockwise)项目，非常感兴趣，自己尝试做了几个。后来在B站看到了UP主**造物计划**的[CAPTURED LIGHT PIXELS](https://www.bilibili.com/video/BV1GaMvzoEtf?spm_id_from=333.788.videopod.sections&vd_source=af0cc7cc311b10fd40b3ff6483f42c95)时光像素时钟，真的被惊艳到了。这位UP主的源代码虽然不开源，但是制作方法是公开的，固件也是免费的，格局非常大！

再后来，**虾哥**的[小智AI](https://github.com/78/xiaozhi-esp3)项目火了，我又开始学习小智AI这个语音助手。逐渐的，我萌生了一个想法，为什么不把**RGB点阵屏**与小**智AI**结合起来呢？然而受限于自己当时的技术能力，这个想法没能实现。直到我近期看到了**coloz**的[Xiaozhi Arduino](https://github.com/coloz/xiaozhi-arduino)项目，它大大简化了小智AI项目的开发成本，之前的梦想终于得以实现！

## 物料清单

- HUB75 RGB全彩点阵屏（64x64，推荐间距2.5mm）
- ESP32-S3开发板，8M PSRAM，16M Flash
- MP34DT05 PDM麦克风（或者**Xiaozhi Arduino**项目中支持的其它麦克风，如使用其它麦克风，请按照说明调整代码及配置项）
- MAX98357A I2S音频D类放大器(或者**Xiaozhi Arduino**项目中支持的其它音频放大器，如使用其它音频放大器，请按照说明调整代码及配置项，同时注意选用合适功率的喇叭)
- 杜邦线若干

## 引脚连接

- ESP32-S3连接HUB75 RGB全彩点阵屏

我使用的是**ESP32-HUB75-MatrixPanel-DMA**项目中针对ESP32-S3的[默认引脚连接](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA/blob/master/src/platforms/esp32s3/esp32s3-default-pins.hpp)，E针脚随便选一个空闲的引脚即可。这样做的好处是不需要在代码中手动定义引脚配置，省去了不少时间，新手尤其推荐。

- ESP32-S3连接MP34DT05 PDM麦克风

|  ESP32-S3 | PDM麦克风 |
| :-------| :-------|
| 3V3      | 3V     |
| GND      | GND    |
| SEL      | -      |
| CLK      | GPIO14 |
| DAT      | GPIO47 |

