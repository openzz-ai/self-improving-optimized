---
name: self-improving-optimized
description: Lightweight self-improvement and memory hygiene for OpenClaw agents. Use when creating or refining an agent workflow for learning from mistakes, user corrections, repeated preferences, or post-task reflection without introducing a heavy parallel memory system. Best for: (1) improving AGENTS.md / SOUL.md / TOOLS.md / MEMORY.md conventions, (2) deciding what to log in daily memory vs long-term memory vs .learnings, (3) adding lightweight reflection after meaningful work, (4) promoting only repeated patterns into durable rules, and (5) designing heartbeat-friendly memory maintenance.
---

# Adaptive Self Improvement

Use this skill to improve an existing OpenClaw memory + learning setup without creating a second competing memory framework.

The goal is simple:
- keep the current workspace-based system,
- add lightweight reflection,
- make promotion rules stricter,
- and keep heartbeat maintenance small and cheap.

This skill is intentionally opinionated: prefer one clean memory system over two competing ones.

## Core Principle

Do **not** build a parallel self-improvement stack unless the user explicitly wants one.

Prefer enhancing the existing OpenClaw files:
- `MEMORY.md` for stable long-term preferences and facts
- `memory/YYYY-MM-DD.md` for daily context and raw notes
- `.learnings/` for mistakes, corrections, requests, and recurring lessons
- `AGENTS.md` / `SOUL.md` / `TOOLS.md` for durable operating rules
- `HEARTBEAT.md` for periodic maintenance only

If a proposed design duplicates the role of these files, simplify it.

## Recommended Memory Layout

Use this three-layer model.

### 1. Daily context

Store short-lived or same-day context in:
- `memory/YYYY-MM-DD.md`

Good fits:
- what happened today
- temporary context for ongoing tasks
- raw notes before curation
- reminders that may expire soon

Do not over-curate here. It is allowed to be messy.

### 2. Stable long-term memory

Store durable user facts and preferences in:
- `MEMORY.md`

Good fits:
- persistent user preferences
- important personal or project facts
- recurring environment gotchas
- decisions likely to matter later

Only place information here if it is likely to remain useful beyond the current task or day.

### 3. Structured improvement log

Store implementation lessons in:
- `.learnings/LEARNINGS.md`
- `.learnings/ERRORS.md`
- `.learnings/FEATURE_REQUESTS.md`

Good fits:
- command failures
- tool-specific gotchas
- corrections from the user
- knowledge gaps
- recurring process improvements

This layer is for learnings that may later be promoted into workspace rules.

## Promotion Rules

Promotion should be conservative.

Do **not** turn one-offs into permanent rules.

Promote something into `MEMORY.md`, `AGENTS.md`, `SOUL.md`, or `TOOLS.md` only when one or more of these are true:
- the user explicitly said to remember it
- it has repeated 2-3 times
- it is a stable preference, not a temporary instruction
- it is a recurring operational gotcha
- it prevents an expensive or embarrassing repeat mistake

Use this rule of thumb:
- **one-time task instruction** → keep in daily memory only
- **repeated preference** → promote to `MEMORY.md`
- **workflow rule for future-you** → promote to `AGENTS.md`
- **behavior / tone rule** → promote to `SOUL.md`
- **tool or integration gotcha** → promote to `TOOLS.md`
- **engineering lesson or bug pattern** → keep in `.learnings/` first, then promote if repeated

## Lightweight Reflection

Use reflection sparingly. The point is to learn, not to create paperwork.

Trigger reflection when:
- a multi-step task just finished
- the user corrected the agent
- a tool failed in a non-obvious way
- the final answer was noticeably weaker than it could have been
- a better repeatable approach was discovered

Use a very short format:

```markdown
CONTEXT: [task type]
REFLECTION: [what went wrong or what worked]
LESSON: [what to do next time]
```

Prefer appending this kind of learning to `.learnings/LEARNINGS.md` unless it is clearly an error log or feature request.

## Heartbeat Guidance

Heartbeat maintenance should stay small.

Use `HEARTBEAT.md` for:
- scheduled recap windows
- occasional memory cleanup
- promotion of obviously durable items from recent daily notes
- updating tiny state files when needed

Do **not** use heartbeat to run a heavy learning pipeline every time.

Good heartbeat behavior:
- check whether a recap is due
- stay silent outside the scheduled window
- avoid reading large numbers of files unless needed
- prefer maintenance passes every few days over constant churn

## Conflict Resolution

When memory sources disagree, use this order:
1. explicit current user instruction
2. project-specific or task-specific context
3. latest confirmed long-term memory
4. older generalized rules

If two permanent rules conflict and neither is clearly newer or more specific, ask.

## What to Avoid

Avoid these traps:
- creating a second permanent memory tree that duplicates `MEMORY.md`
- logging every little thing as a lesson
- promoting tentative observations too early
- making heartbeat expensive or noisy
- storing unstable context as if it were a permanent preference
- keeping two skills that write to two different self-improvement systems

## Upgrade Path for Existing Workspaces

When refining an existing setup, use this order:

1. Keep the current memory files
2. Clarify what belongs in each file
3. Add lightweight reflection rules
4. Tighten promotion criteria
5. Add minimal heartbeat maintenance
6. Only then add new files if there is a clear gap

## References

Read these only when needed:
- `references/openclaw-patterns.md` for suggested operating patterns
- `references/promotion-matrix.md` for where learnings should go
