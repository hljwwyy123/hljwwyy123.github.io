---
layout: post
title: AI协作做macOS工具
date: 2026-02-27 23:58:00 +0800
tags:
  - agentbell
  - mvp
categories:
  - agentBell/mvp
---

## 背景

这次在 `peon-ping` 仓库里并行推进了 AgentBell 的 MVP：一边做 PRD/任务拆解，一边把 Figma 视觉稿落到 SwiftUI。目标很明确：先做出能稳定跑起来的 menubar 工具，再逐步抠细节。

## 问题 / 决策

核心分歧是“先功能还是先像 Figma”。最终决策是先打通状态机、提醒链路，再做 Figma-first 重构；但在你明确要求后，改为以 Figma 为主线。另一个关键决策是 menubar 交互层从 `MenuBarExtra` 切到自定义状态栏方案，后续又为稳定性改成 `NSPopover`，避免点击无反应。

## 过程

过程中踩了不少 Xcode 工程坑：`entitlements` 路径错、`DEVELOPMENT_ASSET_PATHS` 指向失效、源码 target membership 丢失导致 app 无 executable。修复后进入 UI 打磨阶段，补了 hover、切换动画、状态图标动效、Quit 危险态等。期间还处理了“首次引导不出现”和“关闭窗口后应用消失”问题，本质都和 app 生命周期与持久化状态有关。

## 收获

AI 协作开发 macOS 的价值不在“自动写完”，而在“快速定位 + 快速纠偏”：遇到构建错误先 CLI 复现，再精确改一处验证一处。对这种产品，先保证可运行闭环，再做视觉对齐和交互细抠，整体效率和稳定性都更高。
