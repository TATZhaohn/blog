---
title: "BluetoothTray 蓝牙托盘助手"
date: 2026-12-03 12:00:00
updated: 2026-12-29 12:00:00
categories:
  - GitHub项目
tags: ["C++", "GitHub"]
permalink: projects/BluetoothTray/
cover: /img/covers/github/BluetoothTray.svg
description: "Windows 蓝牙音频托盘小工具：中键单击快速重连已配对耳机/音箱；v1.2.0 改用音频驱动直连，固定设备单选，失败自动回退其他设备，状态颜色反馈。原生 Win32 C++，单文件 exe，无运行时依赖。"
top_img: /img/top-plain.png
toc: true
---
> 仓库：[BluetoothTray](https://github.com/TATZhaohn/BluetoothTray) · 语言 **C++** · 更新于 2026-12-29

<img src="/img/covers/github/BluetoothTray.svg" alt="BluetoothTray 蓝牙托盘助手" style="width:100%;border-radius:10px">

## 这是什么

**BluetoothTray** 是一个零依赖的 Windows 托盘小工具：**中键单击托盘图标，快速重连已配对的蓝牙音频设备**。支持「全部蓝牙音频设备」与「固定设备（单选）」两种中键连接模式。

Windows 11 里蓝牙耳机从「已配对」到「已连接」通常要点 3~4 次（设置 → 蓝牙和设备 → 设备 → 连接），换耳机、重新开会时尤其麻烦。这个工具把这一步变成单击一次。

## 功能（v1.2.0）

- **音频直连**：固定设备、中键全部、菜单全部改用 Windows 音频驱动重连接口，不再通过禁用/启用 A2DP 服务促使设备连接
- **固定设备（单选）**：右键「绑定固定设备」选择一台，再到「中键连接方式」选择「固定设备」。中键首选该设备；失败或在检测窗口内未确认成功时，会自动尝试其他已配对蓝牙音频设备一次，同时继续观察原设备，不无限重试
- **全部设备**：中键可设为连接全部；也可右键临时执行「连接全部蓝牙音频设备」，不改变中键偏好。并行请求未连接目标，原本已连接的耳机不算本轮新增成功；新连上一台就提示成功，不必等全部结束
- **状态反馈**：待机深灰、连接中浅灰；确认成功后保持浅灰 500 ms 再闪绿色 4 次，整轮未确认成功则立即闪红色 4 次，随后恢复深灰；关闭通知气泡仍有图标反馈
- **菜单与显示**：Per-Monitor DPI Awareness V2，改善高分屏菜单模糊；「绑定固定设备」为悬停展开的原生二级菜单，可取消绑定
- 保留单文件运行、单实例、开机自启、通知气泡开关；设置保存在 `HKCU\Software\BluetoothTray`（`MiddleMode` / `FixedDevices` / `ShowNotifications`）

## 原理

- 通过 `bthprops.cpl` 导出的 `BluetoothFindFirstRadio` / `BluetoothFindFirstDevice` 枚举已配对蓝牙音频设备（Class of Device major = `0x04`）
- 通过 Windows 音频设备拓扑找到与设备地址匹配的蓝牙播放端点，使用 `IKsControl` 发送 `KSPROPERTY_ONESHOT_RECONNECT` 请求重连，不再通过禁用/启用 A2DP 服务
- 状态检测结合蓝牙连接状态与音频播放端点就绪，避免只凭请求返回值判断成功
- 连接请求与检测放在后台线程，不阻塞菜单和托盘 UI

## 界面示意图

<img src="/img/github/BluetoothTray/interface.svg" alt="BluetoothTray v1.2.0 界面示意图" style="width:100%;border-radius:10px">

> 根据 v1.2.0 源码中的菜单文案与结构绘制，并非实机截图；设备名与地址均为示例。

## 下载与构建

- 下载：[最新版本 Release](https://github.com/TATZhaohn/BluetoothTray/releases/latest)（`BluetoothTray.exe`，v1.2.0，248,832 字节；SHA-256 `63EAB0B5D267BA22892DF175828B34376830B2DA5AC7BBDDE9617D611FE2923A`）
- 源码：https://github.com/TATZhaohn/BluetoothTray

需要 Visual Studio（含「使用 C++ 的桌面开发」工作负载）或 Build Tools，仅支持 x64 Windows 10 / 11。在仓库根目录运行：

```bat
build.bat
```

也可以 push 后用 GitHub Actions 自动编译（`.github/workflows/build.yml`）。

## 相关链接

- 🔗 [GitHub 仓库](https://github.com/TATZhaohn/BluetoothTray)
- 🌐 [在线预览](https://tatzhao.top)