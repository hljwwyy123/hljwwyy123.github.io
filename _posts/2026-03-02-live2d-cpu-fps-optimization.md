---
layout: post
title: Live2D 渲染 CPU 负载优化
date: 2026-03-02 12:00:00 +0800
tags:
  - agentbell
  - performance
  - live2d
categories:
  - agentBell/performance
---

## 背景

AgentBell menubar 弹窗里用 Cubism Metal 渲染 Live2D（Hiyori），开发时发现 CPU 占用一直很高（约 39%），需要评估是否有优化空间。

## 问题 / 决策

核心两点：一是渲染帧率按 60 FPS 跑，update + 绘制次数多；二是 Debug 下 Xcode 开了 Main Thread Checker、Thread Performance Checker、Metal API/Shader Validation 等诊断，会额外拉高 CPU，不能代表发布后表现。

## 过程

1. **降帧率**：在 `Live2DMetalView` 里把弹窗可见时的目标帧率从 60 改为 30（插电）/ 24（电池），隐藏时保持 1 FPS；约每秒根据窗口可见性和电量重算一次 `targetFPS`，这样实际做 Cubism 更新和 Metal 渲染的次数减半以上。
2. **文档**：在 `Live2D-Release-Check.md` 里新增「CPU / 性能」小节，写明测 CPU 要用 Release 且关闭 Diagnostics，并说明当前帧率策略。
3. 用户用 Release 或关诊断后再跑，CPU 从高水位降到约 14%。

主要是两件事把 CPU 压下来的：

**1. 把「实际干活」的频率降了一半多**  
- 之前：弹窗可见时按 **60 FPS** 跑（插电），每秒 60 次 Cubism 的 `update` + Metal 渲染。  
- 现在：弹窗可见时改成 **30 FPS**（插电）、**24 FPS**（电池），隐藏时 **1 FPS**。  
- 所以「重计算 + 重绘制」的次数直接减半以上，CPU/GPU 自然下来。

**2. 你看到的 39% 里，有一部分是 Xcode 诊断在烧 CPU**  
- 截图里开了：Main Thread Checker、Thread Performance Checker、Metal API Validation、Shader Validation。  
- 这些在 Debug 下会多出不少额外检查，会拉高 CPU。  
- 文档里写了：**测真实 CPU 要用 Release + 关掉这些 Diagnostics**。  
- 你现在如果已经是 Release 或关掉诊断再跑，14% 就更能代表真实水位。

**一句话**：少算少画（30/24 FPS）+ 去掉调试开销（Release/关诊断），CPU 就从高水位掉到 14% 左右了。若还想再省，可以把 `targetFPS` 再调到 24 或 20。

## 收获

对 menubar 小窗里的 Live2D 来说，30 FPS 足够流畅，降帧是成本最低的 CPU 优化；同时区分「调试开销」和「真实负载」很重要，发布前用 Release + 关诊断测一次心里有数。
