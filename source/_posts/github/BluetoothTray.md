---
title: "BluetoothTray 蓝牙托盘助手"
date: 2026-12-03 12:00:00
categories:
  - GitHub项目
tags: ["C++", "GitHub"]
permalink: projects/BluetoothTray/
cover: /img/covers/github/BluetoothTray.svg
description: "Windows 托盘小工具：中键单击一键连接全部已配对蓝牙音频设备。原生 Win32 C++，单文件 exe，无运行时依赖。"
top_img: /img/top-plain.png
toc: true
---
> 仓库：[BluetoothTray](https://github.com/TATZhaohn/BluetoothTray) · 语言 **C++** · 更新于 2026-12-03

<img src="/img/covers/github/BluetoothTray.svg" alt="BluetoothTray 蓝牙托盘助手" style="width:100%;border-radius:10px">

## 这是什么

**BluetoothTray** 是一个零依赖的 Windows 托盘小工具：**中键单击托盘图标，一键连接全部已配对的蓝牙音频设备**。

Windows 11 里蓝牙耳机从「已配对」到「已连接」通常要点 3~4 次（设置 → 蓝牙和设备 → 设备 → 连接），换耳机、重新开会时尤其麻烦。这个工具把这一步变成单击一次。

## 功能

- 中键单击托盘图标 → 连接所有已配对的蓝牙音频设备（耳机 / 音箱 / 耳放）
- 右键菜单：连接全部 / 开机自动启动 / 通知气泡开关 / 退出
- 连接完成后气泡提示「已连接 N 台：…」，不在范围内的设备会单独列出
- 原生 Win32 + C++，单文件 exe（约 180 KB），无任何运行时依赖
- 开机自启只写用户注册表 Run 项，不装服务、不写系统目录

## 原理

- 通过 `bthprops.cpl` 导出的 `BluetoothFindFirstRadio` / `BluetoothFindFirstDevice` 枚举已配对设备
- 对蓝牙音频设备（Class of Device major = `0x04`）调用 `BluetoothSetServiceState` 连接 A2DP 服务（GUID `0000110B-0000-1000-8000-00805F9B34FB`）
- 连接后轮询最多 3 秒，确认设备真正进入已连接状态再提示结果

## 构建

需要 Visual Studio（含「使用 C++ 的桌面开发」工作负载）或 Build Tools，仅支持 x64 Windows 10 / 11。在仓库根目录运行：

```bat
build.bat
```

也可以 push 后用 GitHub Actions 自动编译（`.github/workflows/build.yml`）。

## 相关链接

- 🔗 [GitHub 仓库](https://github.com/TATZhaohn/BluetoothTray)
- 🌐 [在线预览](https://tatzhao.top)