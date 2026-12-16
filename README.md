# `/push-back`

An AI agent skill that stops your assistant from being an eager-to-please yes-man.

Before diving into a complex build or refactor, `/push-back` forces a 5-second reality check:
- **Catches XY problems** (solving the symptom instead of the real issue)
- **Spots over-engineering** when a 2-minute built-in solution exists
- **Flags hidden traps** before touching your files
- **Pushes back once, then respects your call**—zero lecturing

## Install

Copy the `push-back` folder into your agent's skills directory:

- **Claude Code:** `.claude/skills/push-back/SKILL.md`
- **Antigravity / Gemini:** `.agent/skills/push-back/SKILL.md` (or `~/.gemini/antigravity/skills/push-back/SKILL.md`)

Or via `skills.sh` once published to GitHub:
```bash
npx skills add cciuffatelli/pushback
```
