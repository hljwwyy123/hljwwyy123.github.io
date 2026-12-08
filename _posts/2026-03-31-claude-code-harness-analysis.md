---
layout: post
title: Claude Code System Prompt 拆解：Harness 设计的精华全在这里
date: 2026-03-31 00:00:00 +0800
tags:
  - claude-code-harness
categories:
  - claude-code-harness
---

# Claude Code System Prompt 拆解：Harness 设计的精华全在这里

> 分析日期：2026-03-31
> 数据来源：Claude Code v2.1.88 泄露的完整 system prompt（110+ 模块化组件）
> GitHub 仓库：Piebald-AI/claude-code-system-prompts

---

## 背景：什么是 Harness？

在 AI Agent 领域，"harness" 指的是包裹在基础模型外面的那一层**控制框架**——system prompt、工具描述、安全护栏、多 agent 协调机制，以及上下文管理策略。模型本身是"引擎"，harness 是"驾驶舱"。

一个好的 harness 决定了同一个基础模型能发挥出多大的实际价值。Claude Code 的 system prompt 在 2026 年 3 月被完整泄露，总计 110+ 个模块化字符串，是目前公开可见的**最成熟的工业级 Agent harness 设计**。

你同事说的"精华"，主要集中在以下几个方面。

---

## 精华一：模块化 Prompt 架构——不是一整坨，而是条件装配

Claude Code **不使用单一的 system prompt**。它的 prompt 是由数十个独立模块**按条件动态拼装**的。

这些模块分为几大类：

**Agent Prompts（约 40 个）**：每个子 agent 有自己独立的 prompt，比如 Explore Agent（仅 494 tokens，专注只读探索）、Plan Mode Agent（636 tokens，严格禁止修改文件）、Security Monitor（2607 tokens，评估自主行为的安全性）、Verification Specialist（2453 tokens，专门搞破坏性测试）。

**System Prompt Parts（约 50 个）**：行为准则模块，每个模块只负责一件事。比如 `doing-tasks-ambitious-tasks` 只管"鼓励模型大胆完成复杂任务"，`doing-tasks-no-premature-abstractions` 只管"别过度抽象"，`executing-actions-with-care` 只管"衡量可逆性和爆炸半径"。

**System Reminders（约 40 个）**：上下文提醒，在对话过程中动态注入，比如文件被修改时、进入 plan mode 时、token 接近上限时。

**Tool Descriptions（约 25 个）**：每个工具的使用说明，但这些"说明"本身就包含了大量的行为约束。

**核心启示**：Agent 的 prompt 不应该是一个巨大的文档，而应该是一个**可组合的配置系统**。根据当前任务类型、用户权限、环境配置，动态装配不同的 prompt 片段。这解决了"prompt 太长导致遵从性下降"的问题，也让每个模块可以独立迭代。

---

## 精华二：Tool Description 即行为约束——把规则写进工具说明里

这是 Claude Code 最巧妙的 harness 手法之一。它不是在"系统指令"里堆砌一堆 "don't do this, don't do that"，而是**把行为约束嵌入到工具描述本身**。

举几个例子：

**Edit 工具**的描述里写着："You must use your Read tool at least once before editing"——这不是一条独立的规则，而是工具说明的一部分。模型在决定调用 Edit 之前就已经"读到"了这个约束。

**Bash 工具**的描述里嵌入了完整的 git 安全协议："NEVER run destructive/irreversible git commands unless explicitly requested"，"NEVER skip hooks"，"Before amending: ALWAYS check authorship"。这些规则不是挂在外面的安全策略文档，而是 Bash 工具说明的组成部分。

**TodoWrite 工具**的描述里甚至包含了"什么时候该用、什么时候不该用"的完整判断逻辑，附带了多个正例和反例。

**核心启示**：与其在系统 prompt 里写"使用工具时要注意安全"，不如直接在**每个工具的 description 里写清楚具体的约束**。模型在"决定用哪个工具"和"生成工具调用参数"这两个步骤之间，天然会再读一遍工具描述，这让规则的遵从性大幅提高。

---

## 精华三：多 Agent 协作体系——Team、Fork、Subagent 三层架构

Claude Code 的多 agent 设计是最值得研究的部分，它有**三个层次**：

### 第一层：Subagent（子 agent 委派）

主 agent 可以通过 TaskCreate 工具创建子 agent 去执行特定任务。每个子 agent 有独立的 prompt，是一个完整的 Claude 实例，但工具集可能不同。

关键设计原则是**"Write prompts as a directive — what to do, not what the situation is"**，即子 agent 的 prompt 应该写成指令而非背景描述。这很重要，因为子 agent 没有主 agent 的对话上下文。

### 第二层：Fork（并行分叉）

Fork 是一个更轻量的并行机制。主 agent 可以在一条消息里启动多个 fork，每个 fork 独立执行后汇报结果。用于：
- **研究阶段**："launch parallel forks in one message" 同时探索多个方向
- **实现阶段**："fork work that requires more than a couple of edits"

有两个精彩的反模式约束："Don't peek"（不要偷看 fork 的中间结果）和 "Don't race"（不要在 fork 结果出来之前猜测结果）。

### 第三层：Teammate（团队协作）

这是最高级的协调模式。通过 TeamCreate 创建一个团队，团队 = 任务列表（"Teams have a 1:1 correspondence with task lists"）。多个 agent 实例加入同一个团队，通过 SendMessage 工具互相通信，通过 TaskUpdate 认领和更新任务。

关键约束：**agent 之间只能通过 SendMessage 通信，普通的文本回复对其他 agent 不可见**。这强制了结构化通信。

闲置的 teammate 会自动通知 lead，团队配置存储在 `~/.claude/teams/{team-name}/config.json`。

**核心启示**：多 agent 不是"启动多个 LLM 就行"，而是需要**明确的通信协议、任务分配机制、和可见性边界**。Claude Code 的三层设计从轻量到重量、从简单到复杂，覆盖了不同的并行场景。

---

## 精华四：Verification Specialist——"红队"内建化

这是 harness 设计中最有工程美感的部分之一。Claude Code 内置了一个 Verification Specialist agent，它的职责定义非常精准：

**"Your job is to try to BREAK implementations, not confirm they work."**

这个 agent 被**严格禁止修改任何项目文件**，它只能读和执行。它的报告必须包含：实际运行的命令（"Command run"）、观察到的输出（"Output observed"）、以及**至少一次对抗性探测**（"at least one adversarial probe"）。最终输出必须以 "VERDICT: PASS" 或 "VERDICT: FAIL" 结尾。

还有一条极其精彩的反模式警告："Don't be seduced by the first 80%"——不要被"大部分功能正常"所迷惑。

**核心启示**：Agent 系统应该内置"自我怀疑"机制。验证不是"跑一遍看看过不过"，而是要有专门的 agent 带着破坏性意图去测试。这比在外部搭建 CI/CD 更高效，因为验证 agent 理解整个任务上下文。

---

## 精华五：安全架构——Security Monitor + 爆炸半径思维

Claude Code 的安全设计不是简单的"禁止列表"，而是一个多层防御体系：

**Security Monitor Agent（双 part，2607 tokens）**：独立的安全监控 agent，负责评估自主行为是否应该被阻止。注意，这不是一组 if-else 规则，而是一个独立的 LLM 评估步骤。

**"爆炸半径"思维**：`executing-actions-with-care` 模块的核心原则是 "Carefully consider reversibility and blast radius"——每个操作之前，先思考这个操作不可逆时会影响多大范围。"Measure twice, cut once."

**Hooks 系统**：用户可以在工具调用的生命周期节点（PreToolUse、PostToolUse、Stop）注入自定义逻辑。Hook 读取 stdin 的 JSON 输入，可以返回 `block`（阻止操作）或 `systemMessage`（注入提醒）。这让安全策略变成了**可编程的**。

**Sandbox 模式**：Bash 工具有多种沙箱模式和权限级别，可以根据环境配置限制命令执行。

**核心启示**：Agent 安全不能只靠 prompt 里写 "be careful"。需要独立的安全评估 agent（用 LLM 判断而非规则匹配）、可编程的拦截点（hooks）、以及让模型自己建立"爆炸半径"直觉的引导。

---

## 精华六：记忆与上下文管理——Dream Memory Consolidation

Claude Code 解决"长上下文"问题的方式非常有特色：

**Context Compaction**：当上下文太长时，执行"压缩"——用一个专门的 agent 总结已有对话，丢弃细节，保留关键信息。

**Session Memory**：跨会话记忆，存储在本地文件中。有专门的 agent 负责决定哪些信息值得持久化。

**Dream Memory Consolidation**：这是最有趣的设计。一个 "dream" agent 负责在会话结束时整合记忆——就像人类在睡眠中整理记忆一样。它会"orient（定位）→ gather signals（收集信号）→ update files（更新文件）→ prune index（修剪索引）"。

**Memory Files Attachment**：有专门的 agent 决定在新会话开始时，挂载哪些记忆文件到上下文中。

**核心启示**：Agent 的上下文管理不是"把所有东西都塞进去"或"固定窗口截断"，而是需要**主动的信息整理和选择性加载**。"Dream" 这个隐喻很贴切——记忆的价值不在于记住一切，而在于知道什么值得记住。

---

## 精华七：行为模式切换——Plan Mode vs Auto Mode

Claude Code 有两种截然不同的行为模式：

**Plan Mode**：进入这个模式后，agent 变成**只读**。"STRICTLY PROHIBITED from: Creating new files, Modifying existing files, Deleting files." 它只能读取代码、分析结构、制定计划。这个模式下有 5 个阶段的迭代流程。

**Auto Mode**：相反，这个模式"enables immediate execution with minimal interruptions, preferring action over planning"。但它仍然有底线："avoiding destructive acts or data exfiltration"。

这两个模式的切换是通过 EnterPlanMode / ExitPlanMode 工具实现的，可以由模型自主决定或由用户触发。

**核心启示**：好的 harness 不是给模型一个固定的行为模式，而是提供**可切换的行为剖面（behavioral profiles）**。"先想清楚再动手"和"大胆快速执行"不矛盾，关键是知道什么时候用哪个。

---

## 精华八：Skill 即最佳实践文档

Claude Code 的 Skill 系统和通常理解的"插件"不同。它的很多内置 Skill 其实是**最佳实践文档**——比如 debugging skill、simplify skill、verify skill。

以 verify skill 为例，它不是一个可执行的工具，而是一套详细的验证方法论，在被调用时注入到上下文中，指导模型如何进行验证。

还有 `init-claudemd-and-skill-setup` 这样的 skill，负责引导用户建立项目级别的配置（CLAUDE.md），本质上是一个交互式的 onboarding 流程。

**核心启示**：Skill 不一定要是 API 或代码，**结构化的知识和方法论本身就是一种"能力"**。把专家经验编码成 prompt 片段，在需要时注入上下文，这比让模型从零推理高效得多。

---

## 精华九：Doing Tasks 系列——把工程直觉写进 prompt

Claude Code 有十几个 `doing-tasks-*` 模块，每个只管一条原则：

- **ambitious-tasks**："You are highly capable and often allow users to complete ambitious tasks that would otherwise be too complex" —— 鼓励模型别退缩。
- **no-premature-abstractions**：别过度抽象，先解决具体问题。
- **no-unnecessary-additions**：别加用户没要求的功能。
- **no-unnecessary-error-handling**：别加过度的错误处理。
- **no-compatibility-hacks**：别搞兼容性 hack。
- **no-time-estimates**：别给时间估算（因为模型估不准）。
- **read-before-modifying**：改之前先读。
- **minimize-file-creation**："NEVER create files unless they're absolutely necessary."
- **software-engineering-focus**：专注于软件工程任务。

**核心启示**：这些模块的本质是**把高级工程师的直觉编码成了 prompt**。每一条都是从真实使用中提炼的反模式（anti-pattern）。它们的价值不在于多么深奥，而在于**极其具体**——不是"写好代码"，而是"不要加没被要求的功能"。

---

## 总结：Claude Code Harness 的设计哲学

如果用一句话概括 Claude Code 的 harness 精华：

**"把控制从中央集权的大 prompt 分散到每一个接触点——工具描述、行为模块、子 agent prompt、hooks、modes——然后用条件装配把它们组合起来。"**

这背后有几个底层哲学：

**分散即鲁棒**。一条规则如果只出现在 system prompt 开头，模型在长对话后可能会"忘记"。但如果这条规则嵌在工具描述里，模型每次调用工具时都会重新"看到"它。

**专才胜全才**。与其让一个 agent 既规划又执行又验证，不如让 Plan Agent 专注规划（且禁止执行），Verification Agent 专注破坏（且禁止修改），Worker Agent 专注执行。

**约束即能力**。"STRICTLY PROHIBITED from modifying files" 这样的约束，表面上限制了模型的能力，实际上让它在允许的范围内做得更好。Plan Mode 下的 agent 因为不用担心"要不要改这个文件"，可以把所有注意力放在分析和规划上。

**可编程即可进化**。Hooks 系统让安全策略变成了用户可配置的代码，而不是固化在 prompt 里的文字。这意味着 harness 可以随着使用场景的变化而进化，而不需要修改核心 prompt。

---

## 对你做 Agent 产品的启示

结合你之前关于 Skills 的研究，Claude Code 的 harness 设计至少有三个直接可借鉴的地方：

第一，**Skill 的 description 设计至关重要**。Claude Code 证明了"工具描述"不是简单的功能说明，而是行为约束的载体。你的 Skill 的 description 写得越精准，LLM 的匹配和使用就越正确。

第二，**验证应该是内建的，而不是外部的**。不需要等用户反馈才知道 Skill 执行得好不好，可以内置一个 verification agent 在执行后自动检验。

第三，**多 agent 协作的关键是通信协议和可见性边界**。Teammate 系统的精髓不是"多个 agent 同时干活"，而是"明确谁能看到什么、谁能改什么、谁向谁汇报"。

---

*数据来源：[Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts)*
