# poda

*Poda* is Spanish for pruning.

An agent skill that prunes the instructions you give your coding agents (CLAUDE.md, AGENTS.md, rules, skills, hook output). It removes what the model already knows or what no longer fits, points the agent at checks instead of prose, keeps real context and judgment, and measures what it can before keeping anything.

**Less text to obey, more checks that can't be skipped.**

## Use it

Paste this to your agent, in the root of the repo:

```
Read https://raw.githubusercontent.com/ohernandezdev/poda/v1/skills/poda/SKILL.md and apply it to this repo.
```

Or install it as a skill (Claude Code, Codex, Cursor and others):

```
npx skills add ohernandezdev/poda
```

or copy `skills/poda` into `.claude/skills/` (this repo only) or `~/.claude/skills/` (all your repos), then ask for `/poda`.

It works on a new branch, never touches security rules or human approvals, never pushes or merges, and asks before running any measurement sessions (how many, which permissions, estimated cost).

## Where it comes from

- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (Anthropic, Dec 8 2026)
- [prompt-audit and harness-audit](https://github.com/anthropics/skills/tree/main/skills/claude-api/shared) in Anthropic's claude-api skill
- @poteto: [the audit prompt](https://x.com/poteto/status/2128595523787431957), [the list of techniques](https://x.com/poteto/status/2130046873268334977), [All Code Is Slop (Except Mine)](https://youtu.be/O_zcc6Xl12g)

An earlier draft was dogfooded on two of my game repos before release; the numbers are in the skill's Sources.

Run it again with every new model: what helps today gets in the way tomorrow.

MIT · [@ohernandezdev](https://x.com/ohernandezdev)
