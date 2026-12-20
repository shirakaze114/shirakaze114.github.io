---
title: "PVE 安装寄"
date: 2023-01-18T23:03:03.000Z
lastmod: 2023-01-20T06:09:44.569Z
slug: "pve-an-zhuang-ji-946669ad"
categories:
  - "linux"
tags:
  - "linux"
  - "proxmox"
---

脑袋一热，今天理线的时候想灌个 PVE 玩。于是就去灌了。

PVE, 也就是[Proxmox VE](https://www.proxmox.com/en/proxmox-ve)，是一个完整的开源的服务器管理平台，用于虚拟化。

## 1. 准备

下载最新的 PVE 在 [这里](https://www.proxmox.com/en/proxmox-ve)  
用你的方法放到 U 盘里面，用于安装。我选用 [Ventoy](https://www.ventoy.net/cn/index.html) 工具直接把 iso 丢进去，非常方便。

## 2. 安装

安装是简单的，插上 U 盘，插上键盘鼠标，进入安装镜像，照着提示装就是了。

## 3. 配置

在电脑上登入 `http://192.168.xxx.xxx:8006`, 进入 PVE 的管理界面。

![](2023-01-19-15-21-27.png)  
进入如图所示的Shell界面。

### 1) 禁用企业源

```shell
# 
echo
 
"#deb https://enterprise.proxmox.com/debian/pve bullseye pve-enterprise"
 > /etc/apt/sources.list.d/pve-enterprise.list
```

### 2) 换国内源

```bash
#deb http://ftp.debian.org/debian bullseye main contrib
#deb http://ftp.debian.org/debian bullseye-updates main contrib
# security updates
#deb http://security.debian.org bullseye/updates main contrib
# debian aliyun source
deb https://mirrors.aliyun.com/debian bullseye main contrib non-free
deb https://mirrors.aliyun.com/debian bullseye-updates main contrib non-free
deb https://mirrors.aliyun.com/debian bullseye/updates main contrib non-free
# proxmox source
# deb http://download.proxmox.com/debian/pve bullseye pve-no-subscription
deb https://mirrors.ustc.edu.cn/proxmox/debian/pve bullseye pve-no-subscription
```

```shell
# 
echo
 
"deb https://mirrors.ustc.edu.cn/proxmox/debian/pve bullseye pve-no-subscription"
 > /etc/apt/sources.list.d/pve-no-subscription.list
```

最后，再 `apt update` 一下，就装到能用的水准了。
