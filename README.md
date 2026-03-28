# self-improving-optimized

A lightweight OpenClaw skill for improving agent continuity without turning memory into a second job.

## Why this exists

A lot of self-improvement systems start with a good idea and end up becoming a second operating system: too many files, too many rules, too much logging, and too much overlap with the agent's existing memory.

This skill takes the opposite approach.

It helps an OpenClaw agent improve over time by sharpening the memory model it already has instead of introducing a second competing one.

## What it does

This skill helps an agent:

- learn from mistakes and user corrections
- separate temporary context from durable memory
- keep structured learnings without creating a parallel memory tree
- promote only repeated or explicit patterns into permanent rules
- use heartbeat for maintenance without making it noisy or expensive

## Core idea

Keep one clean system:

- `memory/YYYY-MM-DD.md` → daily context and raw notes
- `MEMORY.md` → stable long-term preferences and facts
- `.learnings/*.md` → failures, corrections, feature requests, reusable lessons
- `AGENTS.md` / `SOUL.md` / `TOOLS.md` → durable operating rules
- `HEARTBEAT.md` → small maintenance passes only

Instead of adding another full self-improvement layer, this skill makes the existing one more disciplined.

## Design principles

### 1. Prefer one memory system over two

If the workspace already has a good memory structure, improve it instead of replacing it.

### 2. Promote slowly

One-off instructions should not become permanent rules.

Promote only when something is:
- explicitly asked to be remembered
- repeated 2-3 times
- clearly stable
- important enough to prevent future mistakes

### 3. Reflect lightly

Reflection should help the agent learn, not create paperwork.

Use short, practical reflection after:
- multi-step work
- non-obvious tool failures
- user corrections
- discovering a clearly better reusable method

### 4. Keep heartbeat cheap

Heartbeat should maintain memory, not become a heavy learning pipeline.

## Good fit

Use this skill if you want:

- a cleaner OpenClaw memory workflow
- less duplication between memory files
- a practical way to absorb lessons from mistakes and corrections
- a conservative promotion model for durable rules
- a lightweight alternative to heavier self-improvement systems

## Poor fit

This skill is not ideal if you specifically want:

- a separate permanent memory tree outside the workspace
- aggressive auto-learning from every interaction
- a large analytics-style self-improvement pipeline
- dual self-improvement systems running in parallel

## Included references

- `references/openclaw-patterns.md`
- `references/promotion-matrix.md`
- `references/install-notes.md`
- `references/github-release-copy.md`
- `references/release-posts.md`

## Packaging

A packaged distributable is available as:

`dist/self-improving-optimized.skill`

## Suggested positioning

This skill is best described as:

**lightweight self-improvement + memory hygiene for OpenClaw**

It is designed for people who want their agent to become more reliable over time without drowning in duplicate memory systems, noisy heartbeat logic, or over-logged learnings.
