# self-improving-optimized

A lightweight OpenClaw skill for improving agent continuity without turning memory into a second job.

一个适用于 OpenClaw 的轻量自我改进 skill：让 agent 持续变好，但不要把记忆系统搞成第二套操作系统。

---

## English

### Why this exists

A lot of self-improvement systems start with a good idea and end up becoming a second operating system: too many files, too many rules, too much logging, and too much overlap with the agent's existing memory.

This skill takes the opposite approach.

It helps an OpenClaw agent improve over time by sharpening the memory model it already has instead of introducing a second competing one.

### What it does

This skill helps an agent:

- learn from mistakes and user corrections
- separate temporary context from durable memory
- keep structured learnings without creating a parallel memory tree
- promote only repeated or explicit patterns into permanent rules
- use heartbeat for maintenance without making it noisy or expensive

### Core idea

Keep one clean system:

- `memory/YYYY-MM-DD.md` → daily context and raw notes
- `MEMORY.md` → stable long-term preferences and facts
- `.learnings/*.md` → failures, corrections, feature requests, reusable lessons
- `AGENTS.md` / `SOUL.md` / `TOOLS.md` → durable operating rules
- `HEARTBEAT.md` → small maintenance passes only

Instead of adding another full self-improvement layer, this skill makes the existing one more disciplined.

### Good fit

Use this skill if you want:

- a cleaner OpenClaw memory workflow
- less duplication between memory files
- a practical way to absorb lessons from mistakes and corrections
- a conservative promotion model for durable rules
- a lightweight alternative to heavier self-improvement systems

---

## 中文说明

### 为什么做这个

很多 self-improving 方案一开始都很美好，最后却容易变成“第二套操作系统”：
- 文件越来越多
- 规则越来越杂
- 日志越来越重
- 还会和 agent 原本的记忆体系打架

这套 skill 反着来。

它不是重新造一套平行记忆系统，而是在 OpenClaw 已有的 workspace 记忆结构上做优化。

### 它解决什么问题

这套 skill 主要帮助 agent：

- 从错误和用户纠正中持续变好
- 区分临时上下文和长期记忆
- 保存结构化 learnings，但不额外造平行 memory tree
- 只把重复出现或明确要求记住的东西升级为长期规则
- 让 heartbeat 负责轻维护，而不是跑重型后台流程

### 核心思路

保留一套干净的体系：

- `memory/YYYY-MM-DD.md` → 当天上下文和原始笔记
- `MEMORY.md` → 稳定的长期偏好和事实
- `.learnings/*.md` → 错误、纠正、功能请求、可复用经验
- `AGENTS.md` / `SOUL.md` / `TOOLS.md` → 持久化操作规则
- `HEARTBEAT.md` → 只做小规模维护

重点不是“记得更多”，而是：
**记得更准、升级更慢、维护更轻。**

### 适合谁用

如果你希望：

- OpenClaw 的记忆体系更干净
- 减少 memory 文件之间的重复
- 能从错误和纠正中稳定吸收经验
- 长期规则升级更保守、更可信
- 想要一套轻量版 self-improving 方案

那这套会比较合适。

---

## Included references

- `references/openclaw-patterns.md`
- `references/promotion-matrix.md`
- `references/install-notes.md`
- `references/github-release-copy.md`
- `references/release-posts.md`

## Packaging

A packaged distributable is available as:

`dist/self-improving-optimized.skill`
