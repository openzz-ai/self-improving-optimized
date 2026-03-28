# Release Posts

## 中文发布文案

### 版本 1：偏产品介绍

我整理了一套适合 OpenClaw 的轻量自我改进 skill：`self-improving-optimized`。

它不是再造一套平行记忆系统，而是在现有工作区记忆模型上做优化：
- `memory/YYYY-MM-DD.md` 管当天上下文
- `MEMORY.md` 管长期偏好和稳定事实
- `.learnings/` 管错误、纠正、功能请求和可复用经验
- `HEARTBEAT.md` 只做轻维护，不跑重流程

核心思路就一句话：
**吸收自我改进的优点，但不要把记忆系统搞成第二套操作系统。**

适合这类场景：
- 想让 agent 从错误和纠正里持续变好
- 想做长期记忆管理，但不想越做越重
- 想把“重复出现的规则”沉淀下来，而不是一次性的事情也永久写死

### 版本 2：偏经验分享

最近把几个 self-improving 方向的 skill 对比了一下，最后整理出一套更适合 OpenClaw 的方案：`self-improving-optimized`。

这套东西不追求“记得更多”，而是追求“记得更准、升级更慢、维护更轻”。

重点做了几件事：
- 区分 daily memory / long-term memory / learnings
- 只把重复出现或明确要求记住的内容升级为长期规则
- 给 heartbeat 限流，避免每次都跑重型维护
- 保留反思机制，但做成轻量版

如果你也觉得很多 self-improving 方案容易越堆越重，这套可能更顺手。

## English release copy

### Version 1: product-style

I put together a lightweight OpenClaw skill called `self-improving-optimized`.

Instead of creating a second competing memory system, it improves the memory model that already exists in the workspace:
- `memory/YYYY-MM-DD.md` for daily context
- `MEMORY.md` for durable preferences and facts
- `.learnings/` for failures, corrections, feature requests, and reusable lessons
- `HEARTBEAT.md` for small maintenance passes only

The core idea is simple:
**keep the benefits of self-improvement, without turning memory into a second operating system.**

Good fit if you want an agent to improve from mistakes and corrections over time, but you do not want a heavy parallel memory framework.

### Version 2: builder-style

After comparing a few self-improving skill patterns, I ended up building a lighter OpenClaw version: `self-improving-optimized`.

It optimizes for precision over volume:
- cleaner separation between daily memory, long-term memory, and learnings
- slower promotion of rules
- lightweight reflection instead of constant logging
- heartbeat maintenance without a heavy background pipeline

If you like the idea of self-improving agents but dislike bloated memory systems, this one may be a better fit.
