# esp32s3驱动ov7670（不带FIFO）并使用WiFi传图

本人半年前一不小心购买了一个很不好用的ov7670摄像头，本来准备用于stm32开发使用，结果发现市面上的例程和教程都很少，所以一直没有使用。
后来在学习esp32时发现乐鑫官方有一个esp32-camera的组件可以使用各种型号的摄像头，于是尝试重新使用下这个ov7670摄像头。
结合esp32连接wifi的强大功能做了这个小小的项目。

## 使用指南

首先把程序烧录到esp32中，然后按照main函数中接线方式连接摄像头（注意sda和scl可能要反接）。

![alt text](pic/1.png)

接下来连接这个WIFI（wifi名和密码可修改）
然后运行wifi.py

![alt text](pic/2.png)

可以看到输出图像不是很清晰，感觉是正常的。

# ESP32-S3 Driving an OV7670 (No FIFO) and Streaming via Wi-Fi

About half a year ago, I accidentally bought a troublesome OV7670 camera module.  
I originally planned to use it with an STM32, but discovered that there are very few examples or tutorials for that combination, so it ended up gathering dust.

Later, while learning about the ESP32, I came across Espressif’s official `esp32-camera` component, which supports various camera models.  
I decided to give the abandoned OV7670 another try.

Leveraging the ESP32’s powerful Wi-Fi capabilities, I put together this small project.

## Usage Guide

1. Flash the program to your ESP32.
2. Wire the camera according to the pinout shown in `main` (note that `SDA` and `SCL` may need to be swapped).
   
   ![alt text](pic/1.png)

3. Connect to the Wi-Fi network created by the ESP32 (SSID and password can be changed in the code).
4. Run `wifi.py`.

   ![alt text](pic/2.png)

You’ll see the streamed image isn’t very sharp, which is to be expected.
