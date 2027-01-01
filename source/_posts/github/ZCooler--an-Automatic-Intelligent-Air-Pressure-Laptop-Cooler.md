---
title: "ZCooler 2.1 智能笔记本风压式散热器"
date: 2025-09-19 12:00:00
updated: 2027-01-01 12:00:00
categories:
  - GitHub项目
tags: ["C#", "WPF", ".NET 10", "ESP32", "GitHub"]
permalink: projects/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler/
cover: /img/covers/github/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler.svg?v=2.1.1
description: "自动运行的智能笔记本风压式散热器：ESP32 主控 + 涡轮风扇，经典蓝牙 SPP 与电脑通信。2.1 控制中心（WPF / .NET 10）新增智能预测温控三档、温度与功耗双图趋势、自动重连限制与清空记录，支持场景保存预测策略、窗口按工…"
top_img: /img/top-plain.png
toc: true
---
> 仓库：[ZCooler 2.1 智能笔记本风压式散热器](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler) · 语言 **C#** · 更新于 2027-01-01

<img src="/img/covers/github/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler.svg?v=2.1.1" alt="ZCooler 2.1 智能笔记本风压式散热器" style="width:100%;border-radius:10px">

## 这是什么

**ZCooler** 是一个能自动运行的智能笔记本风压式散热器：ESP32 主控搭配涡轮风扇与风压风道，根据 CPU / GPU 温度自动调节转速与 RGB 灯效，通过经典蓝牙 SPP 与电脑通信。

### 硬件与开源

- PCB / 开源硬件：[嘉立创 OSHUB](https://oshwhub.com/tatzhao/bi-ji-ben-san-re-qi-2-0)
- 结构件（3D 打印）：[MakerWorld](https://makerworld.com/zh/models/1800144-zcooler-zhi-neng-bi-ji-ben-feng-ya-shi-san-re-qi-2)
- 效果展示：[B 站视频](https://www.bilibili.com/video/BV1M9aZz5Eke/)

## ZCooler 2.1 更新日志

本次仅更新 PC 端，沿用原有 ESP32 V1.1 通信协议，无需重新刷写固件。升级后仍默认使用经典温控。

- **智能预测温控**：在经典「最高有效温度」策略之外，新增保守 / 均衡 / 积极三档预测策略，综合升温趋势、持续功耗增量与平滑后的目标 PWM 提前补偿；模型输出不低于经典结果，2°C 迟滞与 5 秒降档确认仍独立生效
- **温度 / 功耗双图趋势**：左侧温度、右侧功耗，共用时间范围、悬停联动，并分别统计最低 / 平均 / 最高值，可导出 CSV
- **记录管理**：「清空记录」一次性清除全部时段的趋势、统计、峰值与待导出记录，保留当前读数、预测状态和降档计时
- **自动重连限制**：前五次失败分别等待 2 / 5 / 10 / 30 / 30 秒，第六次失败默认停止；取消限制后从第六次起每次失败等待 120 秒
- **场景与灯效**：每个场景可保存预测策略；后台采样按采样模式判断间隔，节能采样点连成折线，缺测与过长中断保留空白；字标可选静态原图或同步灯光，离线灰色提示可独立关闭；未连接时只保留监测、历史与预览
- **窗口与设置**：按显示器工作区和 DPI 等比缩小，撤销 / 应用固定在设置标题旁

## 如何使用预测温控

1. 在「场景配置」应用要修改的场景，进入「风扇控制 → 自动 → 温控策略」，选择强度后点击「应用风扇」。
2. 保守、均衡、积极的模型增量上限分别为 6 / 8 / 10°C。这是控制量，不是承诺的降温幅度，也不是实测风扇转速。
3. 预测只在已连接、总开关开启、自动模式且曲线不随温度升高而降速时启用；模型预热或功耗数据不足时使用经典结果。
4. 概览区分实测值与预测补偿；曲线与 CSV 仍为实测数据；温度灯效使用控制温度，可能提前变色。预测效果因笔记本、负载和散热器而异。

## 界面截图（ZCooler 2.1）

<img src="/img/github/ZCooler/2.1/overview.png?v=2.1.1" alt="ZCooler 2.1 设备概览与双图趋势" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/2.1/fan.png?v=2.1.1" alt="ZCooler 2.1 风扇控制与温控策略" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/2.1/light.png?v=2.1.1" alt="ZCooler 2.1 灯光控制" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/2.1/scenes.png?v=2.1.1" alt="ZCooler 2.1 场景配置" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/2.1/trends.png?v=2.1.1" alt="ZCooler 2.1 实时趋势：温度与功耗双图" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/2.1/settings.png?v=2.1.1" alt="ZCooler 2.1 软件设置" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/2.1/diagnostics.png?v=2.1.1" alt="ZCooler 2.1 运行诊断" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/2.1/device.png?v=2.1.1" alt="ZCooler 2.1 设备连接" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/2.1/tray.png?v=2.1.1" alt="ZCooler 2.1 托盘菜单" style="width:320px;max-width:100%;border-radius:10px">

## 下载

- [GitHub Releases · ZCooler-V2.1](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler/releases/tag/ZCooler-V2.1)
- [ZCooler-2.1-Lite.zip](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler/releases/download/ZCooler-V2.1/ZCooler-2.1-Lite.zip)（8,648,519 字节，8.25 MiB）— 轻量运行包，需安装 .NET 10 Desktop Runtime x64
- [ZCooler-2.1-Source.zip](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler/releases/download/ZCooler-V2.1/ZCooler-2.1-Source.zip)（98,604 字节）— PC 源码与测试包
- SHA-256：Lite `2b74d430eefa077d5ecd388bf0e7686c15f513b8e859b60745cfe62b72ca0cc1`；Source `e7f14b5b037a6a52bbb73ff1949f3d50f55a22cfc4e27bef72f71577c9821ca3`
- 仅提供轻量运行包和 PC 源码测试包，不提供内置运行库的独立版

## 升级提示

- 从 2.0 升级前先退出旧版，备份 `%APPDATA%\\ZCooler\\settings-v2.json` 和已有的 `.bak`；完整解压后运行 `ZCooler.exe`，如更换程序路径请检查登录启动任务
- 2.1 沿用 2.0 配置路径，可导入旧版场景库，旧场景默认经典温控；新版导出的场景库增加预测字段，旧版可能拒绝导入
- 自动连接要单独启用；达到上限后可手动重新连接，设备验证成功后失败计数清零
- 采样规则沿用 2.0：已连接时即使收进托盘也按设定间隔采样，默认 2 秒；仅未连接、窗口隐藏或最小化且未悬停托盘时使用 15 秒节能间隔。清空记录前如需保留旧数据请先导出 CSV

## 使用要求

- Windows 10 2004（19041）及更新版本，x64；需安装 .NET 10 Desktop Runtime x64
- 完整解压至固定目录后运行 `ZCooler.exe`，不要单独拷贝 EXE；程序未签名，启动请求管理员权限
- 继续使用原有 ESP32 V1.1 硬件与固件，无需重新刷写
- 源码与测试见仓库 `ZCooler2/`、`ZCoolerTests/`，构建与测试说明见仓库 README

## 相关链接

- 🔗 [GitHub 仓库](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler)