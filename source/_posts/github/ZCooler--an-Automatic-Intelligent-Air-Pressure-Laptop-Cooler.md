---
title: "ZCooler 2.0 智能笔记本风压式散热器"
date: 2026-12-31 12:00:00
categories:
  - GitHub项目
tags: ["C#", "WPF", ".NET 10", "ESP32", "GitHub"]
permalink: projects/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler/
cover: /img/covers/github/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler.svg
description: "自动运行的智能笔记本风压式散热器：ESP32 主控 + 涡轮风扇，经典蓝牙 SPP 与电脑通信。2.0 重写 Windows 控制中心（WPF / .NET 10）：原生 RFCOMM / COM 双传输、最高温控、八档 PWM 曲线、R…"
top_img: /img/top-plain.png
toc: true
---
> 仓库：[ZCooler 2.0 智能笔记本风压式散热器](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler) · 语言 **C#** · 更新于 2026-12-31

<img src="/img/covers/github/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler.svg" alt="ZCooler 2.0 智能笔记本风压式散热器" style="width:100%;border-radius:10px">

## 这是什么

**ZCooler** 是一个能自动运行的智能笔记本风压式散热器：ESP32 主控搭配涡轮风扇与风压风道，根据 CPU / GPU 温度自动调节转速与 RGB 灯效，通过经典蓝牙 SPP 与电脑通信。

### 硬件与开源

- PCB / 开源硬件：[嘉立创 OSHUB](https://oshwhub.com/tatzhao/bi-ji-ben-san-re-qi-2-0)
- 结构件（3D 打印）：[MakerWorld](https://makerworld.com/zh/models/1800144-zcooler-zhi-neng-bi-ji-ben-feng-ya-shi-san-re-qi-2)
- 效果展示：[B 站视频](https://www.bilibili.com/video/BV1M9aZz5Eke/)

## ZCooler 2.0 更新

Windows 控制端已用 WPF / .NET 10 全面重写，ESP32 固件（V1.1）无需重刷，通信协议不变。

- **原生 RFCOMM / COM 双传输**：直接调用经典蓝牙 RFCOMM 连接，同时保留 COM 兼容模式；首包校验、分帧与退避重连
- **最高温控**：自动模式取 CPU、所有可用 GPU 核心的最高有效温度，支持单路失效切换、2°C 迟滞与双路失效保护请求
- **风扇控制**：五档模式（自动 / 安静 / 性能 / 狂暴 / 关闭）、最高 200% 倍率、八档 PWM 曲线与恢复默认
- **灯光控制**：RGB 循环 / 流水 / 温度颜色 / 单色常亮 / 关闭，取色板与十六进制输入、颜色预览
- **场景与后台**：进程 / 电源 / 时段规则自动切换场景；托盘菜单、全局快捷键、登录启动、深浅主题、轻量化后台采集
- **诊断与导出**：运行诊断、实时趋势、CSV 导出、采样间隔与日志查看

## 界面截图

<img src="/img/github/ZCooler/overview.png" alt="ZCooler 2.0 设备概览" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/fan.png" alt="ZCooler 2.0 风扇控制" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/light.png" alt="ZCooler 2.0 灯光控制" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/tray.png" alt="ZCooler 2.0 托盘菜单" style="width:320px;max-width:100%;border-radius:10px">

## 下载

- [GitHub Releases · ZCooler-V2.0](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler/releases/tag/ZCooler-V2.0)
- `ZCooler-2.0-Hover-Lite.zip`（8,638,298 字节）— 轻量版，需安装 .NET 10 Desktop Runtime x64
- `ZCooler-2.0-Hover-Standalone.zip`（82,860,511 字节）— 独立版，内含 .NET 10
- `ZCooler-2.0-Hover-Source.zip`（87,619 字节）— 源码包

## 使用要求

- Windows 10 2004（19041）及更新版本，建议 Windows 11 x64
- 完整解压至固定目录后运行 `ZCooler.exe`，不要单独拷贝 EXE；程序未签名
- 原版 ESP32 V1.1 无需刷机；首次迁移读取 `%APPDATA%\\ZCooler\\config.json`，新偏好保存在同目录 `settings-v2.json`
- 源码与测试已同步至仓库（`ZCooler2/`、`ZCoolerTests/`），构建见仓库 README

## 相关链接

- 🔗 [GitHub 仓库](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler)