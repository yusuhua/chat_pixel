# ChatPixel
这是一个基于[Xiaozhi Arduino](https://github.com/coloz/xiaozhi-arduino)和[ESP32-HUB75-MatrixPanel-DMA](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA)项目实现的哆啦A梦语音助手，显示使用的是HUB75 RGB点阵屏。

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

我使用的是**ESP32-HUB75-MatrixPanel-DMA**项目中针对ESP32-S3的[默认引脚连接](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA/blob/master/src/platforms/esp32s3/esp32s3-default-pins.hpp)，E针脚随便选一个空闲的引脚即可（我这里选了GPIO1）。这样做的好处是不需要在代码中手动定义引脚配置，省去了不少时间，新手尤其推荐。

- ESP32-S3连接PDM麦克风

|  ESP32-S3 | PDM麦克风 |
| :-------| :-------|
| 3V3      | 3V     |
| GND      | GND    |
| -        | SEL    |
| GPIO14   | CLK    |
| GPIO47   | DAT    |

**我购买的PDM麦克风模块SEL引脚悬空，则默认左声道，请根据你自己的模块原理图来选择SEL引脚的连接方式。**

- ESP32-S3连接MAX98357A

|  ESP32-S3 | MAX98357A |
| :-------| :-------|
| 5V       | VIN     |
| GND      | GND     |
| GPIO17   | SD      |
| GND      | GAIN    |
| GPIO13   | DIN     |
| GPIO12   | BCLK    |
| GPIO11   | LRC     |

**我购买的MAX98357A模块SD引脚直连GPIO为左声道，请根据你自己的模块原理图来选择SD引脚的连接方式。SD连接ESP32-S3还有个好处是可以控制喇叭的工作时机，避免初始化期间的杂音！**

**VIN连接5V时，可以驱动4Ω3W的喇叭；VIN连接3V3时，建议选择8Ω1W或8Ω2W的喇叭。**

## Arduino库
- ESP32 Arduino Core 3.x/4.x **coloz**已验证基线为3.3.11和3.3.12（ESP-IDF 5.5.5），我验证了3.3.13和4.0.0
- Xiaozhi Arduino 直接将extras\arduino-libraries\xiaozhi-arduino复制进Arduino IDE的libraries文件夹，或者从**coloz**的Xiaozhi Arduino仓库下载到Arduino IDE的libraries文件夹即可
- EspressifOpus 直接将extras\arduino-libraries\EspressifOpus复制进Arduino IDE的libraries文件夹，或者从Xiaozhi Arduino库的extras\arduino-libraries中复制亦可
- EspressifEs8311 直接将extras\arduino-libraries\EspressifEs8311复制进Arduino IDE的libraries文件夹，或者从Xiaozhi Arduino库的extras\arduino-libraries中复制亦可
- ArduinoJson 7.x（Library Manager会依据library.properties安装，Xiaozhi Arduino库的依赖库）
- ArduinoWebsockets 0.5.4或更新版本
- ESP32 HUB75 MatrixPanel DMA 3.1.0或更新版本
- Adafruit GFX Library 2.0.0或更新版本
- Adafruit BusIO 1.17.0或更新版本，Adafruit GFX Library的依赖库
- AnimatedGIF 2.2.0或更新版本
- WiFiManager 2.0.17或更新版本

**注意：带“或更新版本”的，推荐优先使用最新版本。**

## 烧录方法
由于使用Arduino IDE编译后，语音唤醒model默认使用 _HI ESP_ ，因此建议安装使用[arduino-cli](https://docs.arduino.cc/arduino-cli/installation/)来进行编译和烧录。安装好arduino-cli后请按照如下步骤进行烧录：
- 编译

```
arduino-cli compile --fqbn "esp32:esp32:esp32s3:FlashSize=16M,PartitionScheme=esp_sr_16,PSRAM=opi,USBMode=hwcdc,CDCOnBoot=cdc" --build-path .build C:\Users\XX\Documents\Arduino\chat_pixel
```
 **注意：请将C:\Users\XX\Documents\Arduino\chat_pixel改为你自己的Arduino IDE所在工作区的chat_pixel目录。** 

- 放入语音唤醒model

将[srmodels.bin](models/srmodels.bin)复制进编译生成的.build目录中。

- 烧录

```
arduino-cli upload -p COM7 --fqbn "esp32:esp32:esp32s3:FlashSize=16M,PartitionScheme=esp_sr_16,PSRAM=opi,USBMode=hwcdc,CDCOnBoot=cdc" --input-dir .build C:\Users\XX\Documents\Arduino\chat_pixel
```
 **注意：请将COM7改为开发板的端口，将C:\Users\XX\Documents\Arduino\chat_pixel改为你自己的Arduino IDE所在工作区的chat_pixel目录。** 

## 使用方法
初次进入后，会触发配网操作。使用电脑或手机等设备连接RGB点阵屏显示的热点名称，在弹出的配置页面中输入你的WIFI名称和密码。然后按照屏幕显示的注册码去[小智AI控制台](https://xiaozhi.me/)注册设备，注册完毕后会进入短暂的系统初始化。待初始化完成后，就可以与哆啦A梦进行对话了~！注意唤醒词是 **喵喵同学** 哦~！

 **注意：小智AI控制台注册完毕后，不要忘记在“`角色介绍`-`人设标签`”中增加一行：**
```
角色名字：喵喵同学
```
**要不然它不知道你在叫它哦~！角色音色推荐和哆啦A梦最接近的“`樱桃丸子`”，你也可以选择自己喜欢的其它音色。** 

## 唤醒词
默认唤醒词我使用的是 **喵喵同学** ，当然你也可以根据自己的喜好调整唤醒词，只需要将**chat_pixel.ino**中的唤醒词配置代码更改下，再根据[esp-sr-model-tool](https://github.com/KiWi233333/esp-sr-model-tool)这个项目生成新的唤醒词**srmodels.bin**，重新编译和烧录就可以了。

## 写在最后
希望大家喜欢这个可爱的哆啦A梦语音助手，也希望更多的初学者能体会到嵌入式开发的乐趣。大家可以基于本项目的MCP示例，增加一些自己的语音功能。也可以给它增加各种传感器（如：光敏传感器、加速度传感器、RTC模块等），让它的功能更加丰富~！
