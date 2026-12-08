---
layout: post
title: AgentBell 接入 Live2D Cubism Metal 全记录
date: 2026-03-03 12:00:00 +0800
tags:
  - agentBell/integration
categories:
  - agentBell/integration
---

## 生产环境注意（Release / 上架）

- **代码改动**：本次所有修改都是**正确性/生命周期修复**，没有 `#if DEBUG` 或仅调试用的分支；`_retainedTextures`、`currentCommandBuffer`/`currentRenderPassDescriptor`、主线程加载、同一 device、viewport/SetRenderTargetSize、SDK 里的 conformsToProtocol 与 PreDraw setViewport 等，在 Debug 和 Release 下都会执行，对生产无负面影响，且能避免崩溃。
- **Scheme 诊断项**：Zombie Objects、Address Sanitizer、Metal API Validation、Metal GPU Frame Capture 等是在 **Edit Scheme → Run → Diagnostics** 里勾选的，只影响用该 Scheme 的 Run；**Archive / 用 Release 配置打出来的包默认不会带这些**。建议发布前确认：用 **Product → Archive** 或选 **Release** scheme 构建时，**Diagnostics 里不要勾选** Zombie、ASan、Malloc Stack 等，避免包体积和运行时代价。
- **日志**：当前 Cubism/Live2D 相关用的是 `NSLog`，Release 下也会写系统日志。若希望生产环境少打日志，可后续把 `NSLog` 包在 `#if DEBUG` 或改为 `os.log` 的 `.debug` 级别；不改也不影响功能，仅日志多少的差别。
- **建议自测**：用 **Release** 配置跑一次（Scheme 选 AgentBell → Run 切到 Release，或直接 Archive 后从 Organizer 导出运行），确认 menubar 打开后 Hiyori 正常显示、无崩即可。
