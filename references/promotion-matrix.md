# Promotion Matrix

Use this matrix to decide where a learning should live.

| Situation | Default destination | Promote later? |
|---|---|---|
| One-time instruction for current task | `memory/YYYY-MM-DD.md` | Usually no |
| Important fact the user explicitly said to remember | `MEMORY.md` | Already promoted |
| Repeated user preference | `MEMORY.md` | Yes |
| Tool quirk or integration gotcha | `TOOLS.md` | Yes |
| Workflow rule for future agent behavior | `AGENTS.md` | Yes |
| Tone / style / behavior preference | `SOUL.md` | Yes |
| Error, failure, or debugging lesson | `.learnings/ERRORS.md` or `.learnings/LEARNINGS.md` | Yes |
| Missing capability request | `.learnings/FEATURE_REQUESTS.md` | Maybe |
| Short-lived project context | `memory/YYYY-MM-DD.md` | Maybe |
| Repeated lesson with broad value | `.learnings/` first, then promote to workspace file | Yes |

## Quick Heuristic

- If it is **about today**, put it in daily memory.
- If it is **about the user's lasting preferences**, put it in `MEMORY.md`.
- If it is **about how the agent should operate**, put it in `AGENTS.md` or `SOUL.md`.
- If it is **about tools failing or behaving oddly**, put it in `TOOLS.md` or `.learnings/`.
- If it is **not yet proven**, do not promote it yet.
