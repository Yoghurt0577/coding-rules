# coding-rules

A compact working-discipline skill for coding agents: **correctness and safety come first; optimize turns and token cost only after they are satisfied.**

It does not teach a model how to write code. It constrains how a coding agent works: when to act directly, when to escalate, how to parallelize, how to verify, and how to break out of patch loops after failures.

[中文说明](./README.zh-CN.md) · [中文规则](./SKILL.zh-CN.md) · [English rules](./SKILL.md)

## What's inside

- **Tiered escalation (L1 / L2 / L3)** — default to direct execution; escalate for multi-file work or failed verification; de-escalate once resolved.
- **Execution discipline** — cut wasted round trips, check shared state and side effects before parallelizing, prefer native async waits, keep output focused.
- **Coding discipline** — read the minimum context, keep changes minimal, touch only what's needed, match verification to risk.
- **Strategy adjustment after failure** — never repeat a failed approach unchanged; re-examine assumptions after two consecutive failures; never fake success by weakening tests or hiding errors.
- **Search and reuse first** — check existing implementations, the standard library, official docs, and mature dependencies first.
- **Task checklist** — use the platform's task tools for multi-step work instead of duplicating lists in prose.
- **Large-project work logs** — one dedicated folder per task; name logs `<topic>+YYYY-MM-DD.md` with goal, changes, verification, and follow-ups.

Full rules: [`SKILL.md`](./SKILL.md) (English) · [`SKILL.zh-CN.md`](./SKILL.zh-CN.md) (Chinese)

## Install

`SKILL.md` uses the common Agent Skill format (YAML frontmatter + Markdown body). Put the `coding-rules` folder into a skills directory supported by your agent.

Common locations (choose according to your client):

- DeepSeek Harness (user-level): `~/.dsh/skills/coding-rules/SKILL.md`
- Generic project-level: `<project>/.agents/skills/coding-rules/SKILL.md`
- Claude Code (user-level): `~/.claude/skills/coding-rules/SKILL.md`
- Other clients that support `SKILL.md`: use their user-level or project-level skills directory
- Clients without skill support: append the body of `SKILL.md` to a project rules file such as `AGENTS.md`

> Directory names and loading rules vary by client; check its official docs.

## Design principles

1. **Default to L1**: for simple, local, low-risk tasks, read the necessary context, edit, and verify without writing a plan first.
2. **Escalate only on evidence**: L1 verification failure -> L2; L2 failure or unclear cause -> L3; the same problem failing twice -> re-examine assumptions.
3. **More rules is not better**: this skill is deliberately compact. When rules conflict, "correctness and safety first" wins.
4. **Does not replace verification**: high-risk and irreversible operations still follow the user's instructions and project conventions.

## Status

A personal working ruleset; not yet validated by large-scale controlled experiments. Trim or adapt it to your workflow.

## License

[MIT](./LICENSE)