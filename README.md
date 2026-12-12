# Skills

My personal agent skills.

## Skills

- [carryover](skills/carryover/SKILL.md): Prepare a context handoff for a new agent session. Explicit invocation only.
- [codebase-health-audit](skills/codebase-health-audit/SKILL.md): Audit maintainability risks, duplicated responsibilities, and architectural drift without changing code.
- [reframe](skills/reframe/SKILL.md): Re-explain the previous response in clear technical English. Explicit invocation only.
- [simplify](skills/simplify/SKILL.md): Simplify existing code in the context of the codebase while preserving its behavior.

## Install

```sh
npx skills add Liakhov/skills --skill carryover
npx skills add Liakhov/skills --skill codebase-health-audit
npx skills add Liakhov/skills --skill reframe
npx skills add Liakhov/skills --skill simplify
```

Invoke a skill with `$<skill-name>` in Codex or `/<skill-name>` in Claude Code, for example `$codebase-health-audit` or `/codebase-health-audit`.

## Add a skill

Create `skills/<name>/SKILL.md` following the [Agent Skills format](https://agentskills.io/specification), then add it to the list above.
