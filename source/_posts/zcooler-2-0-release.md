---
title: "ZCooler 2.0 发布：Windows 控制中心全面重做"
date: 2026-12-31 15:00:00
categories:
  - 软件更新
tags: ["ZCooler", "C#", "WPF", ".NET", "ESP32", "开源"]
permalink: posts/zcooler-2-0-release/
cover: /img/covers/github/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler.svg
description: "ZCooler 2.0 发布：Windows 控制端以 WPF / .NET 10 全面重写，新增原生 RFCOMM / COM 双传输、最高温控、八档 PWM 曲线、RGB 灯效与场景规则、托盘快捷键和运行诊断。ESP32 固件 V1.1 无需重刷，协议不变。"
toc: true
top_img: /img/top-plain.png
---
> 仓库：[TATZhaohn/ZCooler](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler) · 新版本：[ZCooler-V2.0](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler/releases/tag/ZCooler-V2.0) · 2026-12-31

<img src="/img/covers/github/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler.svg" alt="ZCooler 2.0 智能笔记本风压式散热器" style="width:100%;border-radius:10px">

## 更新背景

ZCooler 是一个能自动运行的智能笔记本风压式散热器：ESP32 主控搭配涡轮风扇与风压风道，通过经典蓝牙 SPP 与电脑通信，按 CPU / GPU 温度自动调节转速和 RGB 灯效。这次 2.0 把 Windows 控制端用 **WPF / .NET 10** 完全重写，界面、连接、温控和后台行为都做了升级——**原版 ESP32 固件 V1.1 不需要刷机，通信协议不变**。

## ZCooler 2.0 更新内容

### 原生 RFCOMM / COM 双传输

- 直接调用经典蓝牙 RFCOMM 连接设备，同时保留 COM 兼容模式（高级连接选项，两者互斥）
- 连接后必须收到有效 `921` 才算成功；首包校验、分帧、串行发送与退避重连

### 最高温控与风扇控制

- 自动模式每次取 CPU、所有可用 GPU 核心的最高有效温度；单路失效用另一路，降档需低于边界至少 2°C 并保持 5 秒，升温立即响应
- 双路均失效约 5 秒后请求 99.9°C，只请求最后一档，不会绕过关闭、手动模式或低档曲线
- 五档模式：自动 / 安静 / 性能 / 狂暴 / 关闭；最高 200% 倍率
- 八档 PWM 曲线（55–90°C 每 5°C 一点），支持拖动节点、直接输入百分比、恢复默认

### 灯光与场景

- 五种灯光模式：RGB 循环 / RGB 流水 / 温度颜色 / 单色常亮 / 灯光关闭
- 取色板、HEX / RGB 输入、常用 / 收藏 / 最近使用颜色与本地预览
- 场景规则支持进程、电源和时段触发，高优先级先匹配，无匹配时恢复手动配置

### 后台、托盘与诊断

- 托盘菜单可查看温度、切换总开关 / 风扇 / 灯光 / 场景，支持最小化到托盘和悬停展开二级菜单
- 全局快捷键（循环风扇模式、切换总开关、循环灯光模式）、登录启动、深浅主题
- 采样间隔 1 / 1.5 / 2（默认）/ 2.5 / 3 秒；轻量化后台采集：已连接、窗口显示或悬停托盘时按设定间隔，其余时间每 15 秒
- 运行诊断、实时趋势、CSV 导出、历史最多 30 分钟、日志最近 500 条

## 界面截图

<img src="/img/github/ZCooler/overview.png" alt="ZCooler 2.0 设备概览" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/fan.png" alt="ZCooler 2.0 风扇控制" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/light.png" alt="ZCooler 2.0 灯光控制" style="width:100%;border-radius:10px">

<img src="/img/github/ZCooler/tray.png" alt="ZCooler 2.0 托盘菜单" style="width:320px;max-width:100%;border-radius:10px">

<img src="/img/github/ZCooler/trend.png" alt="ZCooler 2.0 实时趋势" style="width:100%;border-radius:10px">

## 下载

- [GitHub Releases · ZCooler-V2.0](https://github.com/TATZhaohn/ZCooler--an-Automatic-Intelligent-Air-Pressure-Laptop-Cooler/releases/tag/ZCooler-V2.0)
- `ZCooler-2.0-Hover-Lite.zip`：轻量版，需安装 .NET 10 Desktop Runtime x64
  - 8,638,298 字节 · SHA-256 `9DAE8E1D603C92DBA7634B99F12075144485C27E857BF1B26A66663A879DAB99`
- `ZCooler-2.0-Hover-Standalone.zip`：独立版，内含 .NET 10
  - 82,860,511 字节 · SHA-256 `8B95FD9194F287AED0C8598B0D81E53D65C7F3EE6C27F7B7870F7E869E8AFD31`
- `ZCooler-2.0-Hover-Source.zip`：源码包
  - 87,619 字节 · SHA-256 `90698A8D1CAF719D15AA98AB5A0F0114665D5788102E4E853812B60ACCC71910`

源码与测试已同步到仓库的 `ZCooler2/`、`ZCoolerTests/` 目录，构建方法见仓库 README。

## 使用提示

- 适用 Windows 10 2004（19041）及更新版本，建议 Windows 11 x64
- 完整解压至固定目录后运行 `ZCooler.exe`，不要单独拷贝 EXE；程序未签名，不会自行安装服务或修改固件
- 首次迁移读取 `%APPDATA%\ZCooler\config.json`，不会覆盖旧文件；新偏好保存为同目录的 `settings-v2.json`
- 部分 CPU 传感器需要管理员权限；请先在低负载下验证温度读数、风扇和灯光，再开始高负载使用
- 自动模式双路失效时会请求最后一档，建议把末档曲线设得足够高；PC 卡死或失联时没有新固件保护

## 硬件与开源

- PCB / 开源硬件：[嘉立创 OSHUB](https://oshwhub.com/tatzhao/bi-ji-ben-san-re-qi-2-0)
- 结构件（3D 打印）：[MakerWorld](https://makerworld.com/zh/models/1800144-zcooler-zhi-neng-bi-ji-ben-feng-ya-shi-san-re-qi-2)
- 效果展示：[B 站视频](https://www.bilibili.com/video/BV1M9aZz5Eke/)

## 验证范围

本机 Release 编译 0 错误 0 警告，1,245 条自动断言通过（采样间隔保存与回退、0–120°C 每 0.1°C 编码、异常温度、迟滞、保护恢复、协议、分帧、迁移、备份及规则）。轻量版通过离屏渲染七页检查（无真实采样、配对或发送），独立版已发布但 Windows 报告启动被取消、未验证运行。两种连接下的首包与状态同步、实体按键、多显卡休眠、托盘热键与长期资源占用等仍待真机逐项验收，不承诺特定资源占用或掉线恢复时间。
