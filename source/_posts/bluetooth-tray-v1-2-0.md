---
title: "BluetoothTray v1.2.0 更新：音频直连、固定设备单选与状态颜色反馈"
date: 2026-12-29 04:50:00
categories:
  - 软件更新
tags: ["BluetoothTray", "C++", "Windows", "开源"]
permalink: posts/bluetooth-tray-v1-2-0/
cover: /img/covers/github/BluetoothTray.svg
description: "BluetoothTray v1.2.0 发布：改用 Windows 音频驱动重连接口实现音频直连，固定设备改为单选并在失败时自动回退其他设备一次，新增托盘图标颜色状态反馈与悬停展开的原生二级菜单。"
toc: true
top_img: /img/top-plain.png
---
> 仓库：[TATZhaohn/BluetoothTray](https://github.com/TATZhaohn/BluetoothTray) · 最新版本：[v1.2.0](https://github.com/TATZhaohn/BluetoothTray/releases/latest) · 2026-12-29

<img src="/img/covers/github/BluetoothTray.svg" alt="BluetoothTray 蓝牙托盘助手" style="width:100%;border-radius:10px">

## 更新背景

BluetoothTray 是一个零依赖的 Windows 托盘小工具：中键单击托盘图标，快速重连已配对的蓝牙音频设备。v1.1.0 让中键可以在「全部设备」和「固定设备」间切换；这一版把连接方式换成更直接的音频驱动重连，并让固定设备模式更可靠、界面反馈更清楚。

## v1.2.0 更新内容

### 音频直连

固定设备、中键连接全部、右键「连接全部蓝牙音频设备」都改用 **Windows 音频驱动重连接口**：

- 不再通过禁用/启用 A2DP 服务促使设备连接
- 通过 Windows 音频设备拓扑找到与设备地址匹配的蓝牙播放端点，使用 `IKsControl` 发送 `KSPROPERTY_ONESHOT_RECONNECT` 请求

### 固定设备（单选）

- 右键「绑定固定设备」只绑定一台，悬停展开原生二级菜单，圆点标示选中项，可取消绑定
- 中键首先只尝试这一台，成功即结束
- 若失败或在检测窗口内未确认成功，会自动尝试其他已配对蓝牙音频设备一次，同时继续观察原设备，不无限重试
- 未绑定时提示先选择，不自动连接所有设备
- 旧版多绑定配置只读取第一台，可重新选择

### 全部设备

- 中键可设为连接全部；也可右键临时执行「连接全部蓝牙音频设备」，不改变中键偏好
- 并行请求未连接的目标，原本已经连接的耳机不算本轮新增成功
- 新连上一台就提示成功，不必等全部结束
- 检测窗口：固定模式 6 秒，全部/回退模式 15 秒

### 状态反馈

- 待机深灰，连接中浅灰
- 确认成功后保持浅灰 500 ms 再闪绿色 4 次；整轮未确认成功则立即闪红色 4 次（彩色与间隔各 250 ms），随后恢复深灰
- 关闭通知气泡时仍有图标颜色反馈
- 绿灯表示检测到蓝牙连接建立或播放端点已就绪，并不保证已切为默认输出或已经出声

### 菜单与显示

- 启用 Per-Monitor DPI Awareness V2，改善高分屏菜单模糊
- 已移除旧版中误导性的「当前逻辑」字样
- 保留：单文件运行、单实例、开机自启、通知气泡开关
- 设置按当前 Windows 用户保存在 `HKCU\Software\BluetoothTray`（`MiddleMode` / `FixedDevices` / `ShowNotifications`）

## 界面示意图

<img src="/img/github/BluetoothTray/interface.svg" alt="BluetoothTray v1.2.0 界面示意图" style="width:100%;border-radius:10px">

> 以上示意图根据 v1.2.0 源码中的菜单文案与结构绘制，并非实机截图；设备名与地址均为示例。

## 升级方式

1. 右键托盘图标 → **退出**旧版
2. 下载 [v1.2.0 Release](https://github.com/TATZhaohn/BluetoothTray/releases/download/v1.2.0/BluetoothTray.exe) 中的 `BluetoothTray.exe`，覆盖原位置文件
3. 双击启动；原有设置与开机自启保持不变

- 文件大小：248,832 字节（约 243 KiB）
- SHA-256：`63EAB0B5D267BA22892DF175828B34376830B2DA5AC7BBDDE9617D611FE2923A`

源码同步更新在 [GitHub 仓库](https://github.com/TATZhaohn/BluetoothTray)，原生 Win32 C++ 单文件，无运行时依赖，MIT 许可。

## 相关链接

- 🔗 [GitHub 仓库](https://github.com/TATZhaohn/BluetoothTray)
- ⬇️ [下载最新版本](https://github.com/TATZhaohn/BluetoothTray/releases/latest)
- 📄 [项目详情页](https://tatzhao.top/projects/BluetoothTray/)
