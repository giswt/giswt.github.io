---
layout:     post
title:     Ubuntu挂载Windows共享文件夹后无法加载
subtitle:   
date:       2026-12-07
author:     WT
header-img: img/post-bg-flooding.jpg
catalog: true
tags:
    - Ubuntu
    - mnt  
---


### 背景
Ubuntu挂载Windows共享文件夹后无法加载，以前能够加载，后来重启后 /mnt/hgfs文件夹下无共享文件夹。   

![wmts2](http://www.spatial.pro/img/D20261207_01.png)      

### 解决方法

#### 检查是否能够识别共享文件夹
重启后，在 Ubuntu 终端执行：  
```
vmware-hgfsclient
```  
正常情况下，会显示你在 VMware 中设置的共享文件夹名称，例如：
```
share
WindowsFiles
```
如果能够显示名称，说明 VMware 的共享功能已经正常工作，只是 Ubuntu 可能还没有挂载该文件夹。   

#### 手动挂载共享文件夹（关键步骤）

依次执行以下命令：

1. 创建挂载目录(如果已经创建，忽略这一步)
```
sudo mkdir -p /mnt/hgfs
```


2. 挂载 Windows 共享文件夹
```
sudo vmhgfs-fuse .host:/ /mnt/hgfs -o allow_other
```
3. 查看共享文件
```
ls /mnt/hgfs
```
