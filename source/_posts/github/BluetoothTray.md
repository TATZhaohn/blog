---
title: "BluetoothTray 蓝牙托盘助手"
date: 2026-12-16 12:00:00
categories:
  - GitHub项目
tags: ["C++", "GitHub"]
permalink: projects/BluetoothTray/
cover: /img/covers/github/BluetoothTray.svg
description: "Windows 托盘小工具：中键单击一键连接已配对蓝牙音频设备，支持全部设备或固定绑定 1~3 台；固定模式按地址直连、并行连接、50ms 检测。原生 Win32 C++，单文件 exe，无运行时依赖。"
top_img: /img/top-plain.png
toc: true
---
> 仓库：[BluetoothTray](https://github.com/TATZhaohn/BluetoothTray) · 语言 **C++** · 更新于 2026-12-16

<img src="/img/covers/github/BluetoothTray.svg" alt="BluetoothTray 蓝牙托盘助手" style="width:100%;border-radius:10px">

## 这是什么

**BluetoothTray** 是一个零依赖的 Windows 托盘小工具：**中键单击托盘图标，一键连接已配对的蓝牙音频设备**。支持「全部蓝牙音频设备」与「固定设备（1~3 台）」两种中键连接模式。

Windows 11 里蓝牙耳机从「已配对」到「已连接」通常要点 3~4 次（设置 → 蓝牙和设备 → 设备 → 连接），换耳机、重新开会时尤其麻烦。这个工具把这一步变成单击一次。

## 功能（v1.1.0）

- 中键单击托盘图标 → 按当前选择的方式连接已配对的蓝牙音频设备（耳机 / 音箱 / 耳放）
- 右键「中键连接方式」单选：**全部蓝牙音频设备**（原逻辑，默认）/ **固定设备**（只连接绑定好的 1~3 台）
- 右键「绑定固定设备…」：列出所有已配对设备（名称 + 地址尾号），点击勾选/取消，最多 3 台；支持清空绑定与完成
- 固定设备模式：跳过未绑定设备与全量枚举，只按绑定地址查询；多台设备各开线程并行连接；结果只查绑定地址，50ms 轮询，发起后立即检查
- 右键菜单：连接全部 / 中键连接方式 / 绑定固定设备… / 开机自动启动 / 显示通知气泡 / 退出
- 原生 Win32 + C++，单文件 exe（约 200 KB），无任何运行时依赖
- 设置保存在 `HKCU\Software\BluetoothTray`（`MiddleMode` / `FixedDevices` / 气泡开关），重启后保留；选固定设备但未绑定时临时按全部逻辑连接

## 原理

- 通过 `bthprops.cpl` 导出的 `BluetoothFindFirstRadio` / `BluetoothFindFirstDevice` 枚举已配对设备
- 对蓝牙音频设备（Class of Device major = `0x04`）或绑定设备调用 `BluetoothSetServiceState` 连接 A2DP 服务（GUID `0000110B-0000-1000-8000-00805F9B34FB`）
- 固定设备模式按绑定地址直接调用 `BluetoothGetDeviceInfo`（不枚举全部设备），每台一个线程并行连接；结果检测只查绑定地址，50ms 间隔轮询，最多 3 秒
- 「全部」模式连接后轮询最多 3 秒，确认设备真正进入已连接状态再提示结果

## 构建

需要 Visual Studio（含「使用 C++ 的桌面开发」工作负载）或 Build Tools，仅支持 x64 Windows 10 / 11。在仓库根目录运行：

```bat
build.bat
```

也可以 push 后用 GitHub Actions 自动编译（`.github/workflows/build.yml`）。

## 相关链接

- 🔗 [GitHub 仓库](https://github.com/TATZhaohn/BluetoothTray)
- 🌐 [在线预览](https://tatzhao.top)