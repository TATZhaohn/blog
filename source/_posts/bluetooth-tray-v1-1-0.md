---
title: "BluetoothTray v1.1.0 更新：固定设备绑定，中键连接更快"
date: 2026-12-16 00:55:00
categories:
  - 软件更新
tags: ["BluetoothTray", "C++", "Windows", "开源"]
permalink: posts/bluetooth-tray-v1-1-0/
cover: /img/covers/github/BluetoothTray.svg
description: "BluetoothTray v1.1.0 发布：新增「中键连接方式」（全部设备 / 固定设备）与最多 3 台固定设备绑定；固定设备模式按地址直连、多设备并行连接、50ms 结果检测，连接更快。"
toc: true
top_img: /img/top-plain.png
---
> 仓库：[TATZhaohn/BluetoothTray](https://github.com/TATZhaohn/BluetoothTray) · 最新版本：[v1.1.0](https://github.com/TATZhaohn/BluetoothTray/releases/latest) · 2026-12-16

<img src="/img/covers/github/BluetoothTray.svg" alt="BluetoothTray 蓝牙托盘助手" style="width:100%;border-radius:10px">

## 更新背景

BluetoothTray 是一个零依赖的 Windows 托盘小工具：中键单击托盘图标，一键连接已配对的蓝牙音频设备。v1.0.0 发布之后，实际使用中最常被问到的是——「中键只想连我的耳机，不想把其他已配对设备也轮询一遍」。

v1.1.0 正是为此而来：让中键连接从「连接全部」升级为「可以选择连接方式」。

## v1.1.0 更新内容

### 中键连接方式可切换

右键菜单新增 **「中键连接方式」** 子菜单（单选，选择会被记住）：

- **全部蓝牙音频设备（当前逻辑）**：保持 v1.0.0 的行为，中键连接所有已配对的蓝牙音频设备
- **固定设备**：中键只连接你绑定好的 1~3 台设备

### 绑定固定设备

右键菜单新增 **「绑定固定设备…」**：

- 列出所有已配对的蓝牙设备，名称后附带地址尾号，用来区分重名设备
- 点一下勾选、再点一下取消，最多绑定 3 台
- 菜单里的 **「清空绑定」** 与 **「完成（最多绑定 3 个）」** 一键生效

绑定信息保存在 `HKCU\Software\BluetoothTray` 的 `FixedDevices` 中，中键模式保存在 `MiddleMode`，重启后依然有效。选择「固定设备」但还没绑定时，中键会临时按「全部音频设备」的老逻辑连接。

### 固定设备模式的速度优化

选择固定设备后，连接流程不再碰其他设备：

- **不枚举全部已配对设备**：直接按绑定地址调用 `BluetoothGetDeviceInfo` 查询目标设备
- **并行连接**：绑定 2~3 台设备时，每台设备各开一个线程同时发起 `BluetoothSetServiceState`
- **更细的结果检测**：只查询绑定地址，间隔从 100ms 缩短到 50ms，发起连接后立即检查第一次
- **减少兜底开销**：只有在 `SetServiceState` 返回失败时才走「断开重连」的兜底逻辑

> 说明：纯软件层面能省掉的枚举、重复查询和串行等待都已经省掉；剩下的主要是 Windows 蓝牙协议栈和耳机建立 A2DP 连接本身的握手时间。

## 升级方式

1. 托盘图标右键 → **退出**
2. 下载 [v1.1.0 Release](https://github.com/TATZhaohn/BluetoothTray/releases/latest) 中的 `BluetoothTray.exe`，覆盖旧文件
3. 双击运行；已有设置和开机自启保持不变

源码也同步更新在 [GitHub 仓库](https://github.com/TATZhaohn/BluetoothTray)，原生 Win32 C++ 单文件，无运行时依赖，MIT 许可。

## 相关链接

- 🔗 [GitHub 仓库](https://github.com/TATZhaohn/BluetoothTray)
- ⬇️ [下载最新版本](https://github.com/TATZhaohn/BluetoothTray/releases/latest)
- 📄 [项目详情页](https://tatzhao.top/projects/BluetoothTray/)
