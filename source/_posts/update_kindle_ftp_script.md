---
abbrlink: ''
categories:
- - kindle
date: '2026-12-13T16:41:54.778463+08:00'
keywords: null
tags:
- kindle
title: 更新kindle-ftp插件，修复中文显示等问题
updated: '2026-12-13T16:41:55.273+08:00'
---
> 上一篇博文中介绍了如何通过脚本调用kindle原生的busybox中自带的ftpd服务端进行文件传输。但同时也写明了其因ftpd版本过低、功能残缺导致的不支持被动模式访问和中文显示为？？？的相关问题。为修复上述问题，在此对本脚本进行更新

# 更新的内容

通过电脑qemu安装kindle固件包中rootfs，构建模拟的kindle设备环境。并重新拉取bftpd项目的源码，进行原生编译，生成支持中文显示、功能全面的正常可用的ftp服务端程序。

# 成果

* 修复了之前中文显示为???的问题，能够正常显示中文文件，进行UTF-8的显示了。
* 修复了windows文件管理器无法传输和显示中文文件的bug。
* 修复了之前因为原生自带程序功能阉割导致的无法支持FTP被动模式访问的问题。

# 新版本的安装和使用

## 安装

项目地址：[https://github.com/zzy-ac/kindle-ftp-server](https://github.com/zzy-ac/kindle-ftp-server)

1. 打开[Releases](https://github.com/zzy-ac/kindle-ftp-server/releases)地址下载2.0.0版项目文件
2. 将`kindle`文件夹下的`ftpd`文件夹和`extensions`文件夹复制到kindle的根目录下。
3. 如有安装`koreader-v2026.7.1`等支持用户插件的版本的话，可将`ftpmanager.koplugin`文件夹复制到kindle根目录下的`koreader/plugins`目录下。

## 使用

1. 连上wifi或手机热点
2. 打开kual，点击**FTP服务器 → 启动FTP服务**
3. 将屏幕上显示的`ftp://your-ip:2121`输入到ftp客户端
4. 输入账户密码（默认都是`kindle`）
5. 进行文件传输

## 关闭

1. 在kual中点击**FTP服务器 → 关闭FTP**

2. 屏幕显示`[killall ftpd]`
3. 关闭ftp服务

# 存在的问题

* 理论上可以在大多数触屏kindle上使用，但目前仅在kindle voyage上进行实机测试，其它设备上的可用性有待测试。
* 因新增了另外编译的bftpd服务端程序，整体程序体积扩张到200k，体积相比之前5k脚本直接调用busybox程序的版本翻了40倍。
