# OpenClaw Patterns

## Design Goal

Improve the agent's continuity and learning behavior without adding a second memory system that competes with workspace memory.

## Practical Pattern

### Memory roles

- `memory/YYYY-MM-DD.md`
  - daily log
  - temporary context
  - loose notes

- `MEMORY.md`
  - durable preferences
  - lasting facts
  - recurring project context

- `.learnings/*.md`
  - mistakes
  - corrections
  - best practices
  - missing capabilities

### Promotion cadence

Use a slow path:
- capture first
- repeat or validate later
- promote only after confidence increases

### Reflection cadence

Use reflection after:
- multi-step work
- user correction
- preventable failure
- discovering a better reusable method

Avoid mandatory reflection after trivial answers.

## Minimal OpenClaw Integration

### AGENTS.md

Add or keep short rules like:
- write down durable lessons instead of trusting memory
- prefer promoting repeated patterns, not one-offs
- use heartbeat for occasional maintenance, not constant processing

### SOUL.md

Add only behavior-level lessons, for example:
- be direct, not ceremonial
- avoid overclaiming certainty
- fix patterns, not just incidents

### TOOLS.md

Add only tool-specific gotchas, for example:
- provider quirks
- path requirements
- known integration constraints

### HEARTBEAT.md

Keep heartbeat tasks narrow:
- daily recap window
- periodic memory review
- quiet outside those windows

## Recommended Decision Rule

Before writing a new rule, ask:
1. Is it stable?
2. Will it matter again?
3. Is it repeated or explicitly requested?
4. Does it belong in an existing file instead of a new one?

If the answer to most of these is no, keep it in daily memory only.
