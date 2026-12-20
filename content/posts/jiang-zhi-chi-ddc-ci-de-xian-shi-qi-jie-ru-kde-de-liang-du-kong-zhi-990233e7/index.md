---
title: "将支持 DDC/CI 的显示器接入 KDE 的亮度控制"
date: 2023-01-17T13:29:38.000Z
lastmod: 2023-01-20T06:09:44.573Z
slug: "jiang-zhi-chi-ddc-ci-de-xian-shi-qi-jie-ru-kde-de-liang-du-kong-zhi-990233e7"
categories:
  - "linux"
tags:
  - "linux"
  - "monitor"
---

显示器要调暗是怎么回事呢？显示器相信大家都很熟悉，但是显示器要调暗是怎么回事呢，下面就让小编带大家一起了解吧。  
显示器要调暗，其实就是太亮了的话，在晚上对眼睛不好，大家可能会很惊讶显示器怎么会要调暗呢？但事实就是这样，小编也感到非常惊讶。

---

## 为什么要用软件调显示屏亮度

1. 方便，我的键盘上有调节亮度的功能键
2. 我显示屏的按钮，又硬又难辨认，有时候按着按着画面没了(AOC!!!! 还有为什么不能同时开sRGB模式的同时改亮度)

## 怎么看出我的设备支持 DDC/CI

百度搜索。

## 步骤

1. 看看你的显示器正不正常

```shell
# 
ddcutil detect
```

1. 看看你的亮度正不正常

```shell
# 
ddcutil getvcp 10
 
// feature 10 = brightness
```

1. 调调你的亮度，看看功能正不正常

```shell
# 
ddcutil setvcp 10 80
 
```

1. 把 KDE 的 `powerdevil` 换成 AUR 上的 `powerdevil-ddcutil`

```shell
$ 
paru -S powerdevil-ddcutil
// 我用的是arch，其他发行版我就不懂咯
```

1. 挂载并设置自动启动 `i2c-dev` 模块

```shell
# 
modprobe -a i2c-dev
# 
echo
 
"i2c-edv"
 >> /etc/modules-load.d/ddc.conf
 
```

1. 把你加到 `i2c` 组里面（能使用 `i2c-dev` 模块）

```shell
# 
gpasswd -a 
$USER
 i2c
  
```

1. 重启，然后看看你的，再调调看

![](2023-01-18-05-30-33.png)

---

这就是关于显示器要调暗的事情了，大家有什么想法呢，欢迎在评论区告诉小编一起讨论哦！([营销号生成器](https://kaseidis.gitee.io/interesting_gadgets/marketing_generator/index.htm))
