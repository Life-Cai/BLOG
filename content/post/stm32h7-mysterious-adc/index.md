---
title: "STM32H7笔记（二） 申必的ADC设计"
slug: "stm32h7-mysterious-adc"
description: 
date: 2026-12-09T15:20:31+08:00
image: 
math: true
license: false
comments: true
draft: false
build:
    list: always    # Change to "never" to hide the page from the list
---

参考资料：
- STM32H72x/73x 硬件设计指南 [**ST AN5419** Getting started with STM32H723/733, STM32H725/735 and STM32H730 MCU hardware development](https://www.st.com/resource/en/application_note/dm00663674.pdf)
- STM32H7 16-bit ADC 应用指南 [**ST AN5354** Getting started with 16-bit ADC on STM32H7 MCUs](https://www.st.com/resource/en/application_note/an5354-getting-started-with-16bit-adc-on-stm32h7-mcus-stmicroelectronics.pdf)
- EEVblog 上关于 STM32H7 ADC 的讨论，这个帖子发布的时候应该还只有 H74x/75x [STM32H7 ADC performance - ya gotta read the fine print!](https://www.eevblog.com/forum/microcontrollers/stm32h7-adc-performance-ya-gotta-read-the-fine-print!/)

## 0x01 真是鸽了好大一圈啊

博客居然咕咕咕了半年。

真是也够啊，来福。

你说的对，但是《STM32H7》是由意法半导体自主研发的一款全新开放世界冒险游戏。游戏发生在一个被称作「滚木」的幻想世界，在这里，被神选中的人将被授予「STM32CubeIDE for Visual Studio Code」，导引 ST Arm Clang 之力。你将扮演一位名为「Cortex-M7 Core」的神秘角色，在自由的旅行中邂逅性格各异、能力独特的外设们，和他们一起击败强敌，找回失散的亲人。

市面上能买到的开发板，基本上都是拿 2.54mm 排针把 IO 拉出来的。很早就想自己做一块模拟性能特化的核心板了，但是由于各种原因一直当懒狗。正好最近发的电赛训练题要用上，重新研究下。

## 0x02 ADC性能

![BGA 转换速率](BGA-data-rate.png)

![LQFP 转换速率](LQFP-data-rate.png)

### ADC通道

众所周知，ST 一直把 ADC 的通道分成直接通道/快速通道/慢速通道，但是之前一直都没有研究过这个区别是怎么来的。

![ADC 通道结构](ADC-paths.png)

ADC 的 MUX 有 6 个低阻路径，14 个高阻路径。低阻路径用于 Direct/Fast Channel，高阻路径用于 Slow Channel。

GPIO 通过一个模拟开关的通断来切换当前是数字功能还是模拟功能。

部分封装上会引出带有后缀 `_C` 的引脚，用于 Direct Channel。可以看到，Direct Channel 的路径不经过任何模拟开关。

引脚 Pxy 和 Pxy_C 之间通过一个模拟开关桥接。如果设置模拟开关断路，那么 Pxy 和 Pxy_C 可以同时工作互不干扰；如果设置模拟开关闭合，可以把 Pxy 上的 Slow Channel 转换成 Fast Channel。

### 芯片封装

众所周知，ST 的 ADC 性能一直都和封装挂钩，封装越小越强，小BGA>大BGA>小LQFP>大LQFP，但是之前一直都没有研究过这个区别是怎么来的。

![ADC 位数对 VREF 稳定时间的影响](vref-setting-time-adc-bits.png)

![封装对 VREF 稳定时间的影响](vref-setting-time-package.png)

SAR 型 ADC 转换时，需要从 VREF 取电。如果要让 ADC 转换稳定，需要先等 VREF 稳定。

更小的封装，bonding 线和引脚带来的电感更小，利于 VREF 快速稳定。

### 有效位数

根据 [这个文档](https://www.st.com/resource/en/product_training/STM32H7-Analog-ADC_ADC.pdf)，H7 搭载的 ADC，单端的 ENOB 有 12.2 位，差分的 ENOB 有 13.2 位。

根据 AN5354，用 TFBGA240 封装在 2.5Msps 下测出来，单端的 ENOB 有 12.8 位，差分的 ENOB 有 13.7 位。

## 0x03 妈妈生的

### 滚木通道

ST 给 H74x/75x 的 ADC3 发了 2 个直接通道，但是就一个 ADC3 没法同步采样，对测量题来说测不了相位差没啥鸟用。只在部分 BGA 封装上给 ADC12 发了 2 个直接通道。

H72x/73x 的 ADC3 是 12bit 的，神币意法怎么还是在给 ADC3 发直接通道？

提升 1bit 的有效位数，相当于 4 倍过采样的提升。

为什么不给 16bit 的 ADC12 发4个直接通道，组两个同步差分？

_**真是也够啊，意法。**_

### 滚木开发板

UPD 2026.12.11

反客科技卖的 STM32H730IBK6Q 突然搜不到了，卖光下架了？明明前两天还能看到。

STM32 价格又疯涨，原本热门型号的 H7 一片二十多块，现在怎么干到六七十一片了。

_**真是也够啊，意法。**_

## 0x04 额外发现

**AD7982** 18bit，单通道，真差分，SAR，SPI，1Msps，ENOB>15bit，淘宝15R

看起来可以通过把采样时钟接在一起，实现同步采样。