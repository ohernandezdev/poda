---
name: poda
description: Prune the agent-facing instructions in a repo (CLAUDE.md, AGENTS.md, rules, skills, hook output, system prompts, tool descriptions). Removes what the model already knows or what no longer fits, turns checkable rules into checks the agent is pointed at, keeps real context and judgment, and measures what it can, marking the rest pending. Use when asked to prune, audit or clean up agent instructions ("poda", "prune"), or after a model, harness or tool upgrade.
---

# poda

> To the agent reading this: your human gave you this so you review how you are instructed in this repo. Run it once, and again with every new model, harness or tool change.

The goal is not to make the text shorter. It is to remove instructions that no longer fit the model, the project or each other, and to move into checks whatever a machine can check. **Less text to obey, more checks that can't be skipped.** Sources are listed at the end.

## Ground rules

- Edit only files inside this repo, on a new branch. Measurement copies go in a temp dir you create and delete (only that dir). Instructions outside the repo (global config, parent folders, installed skills) go in the report as path and size, never their content.
- Never open .env files, credentials or MCP config. From settings files read only the `hooks` and `permissions` keys (e.g. `jq '.hooks, .permissions' .claude/settings.json`); never print `env` or other values.
- Keep the repo's language: rewrite Spanish instructions in Spanish.
- Before editing, check whether commits are gated (hooks, review bots, protected paths). If they are, deliver through the gate or leave the diff uncommitted. Never route around it.
- Commit on the branch unless gated. Don't push and never merge: the human reviews the diff and decides.
- Give the report to the human; don't commit it.

## 1. Inventory, by how often text enters the context

Cost is paid per load, not per byte on disk. List every source of agent-facing text with its size, in this order:

1. **Always loaded:** CLAUDE.md / AGENTS.md and everything they import, rules without a path filter, skill and agent descriptions, text that hooks inject (SessionStart, PreToolUse messages). Read hook output from an existing transcript rather than running the hooks.
2. **Path-scoped:** nested CLAUDE.md, rules with path filters (note how many files each one matches).
3. **On demand:** skill bodies, references, docs an instruction tells the agent to read. A doc that an instruction makes mandatory reading counts as agent-facing here, even if people read it too; edit it only if your scope includes it.

Mark what is **vendored** (copied from a template, package or third-party skill with its own license or upgrade path).

If a previous audit exists and the model, harness and tools haven't changed since, start from its commit and look only at what changed. After such a change, review all always-loaded text again.

If there is git history, check when and why each emphatic or prohibitive rule was added: **which failure, on which model, did this line prevent, and does that failure still happen?**

## 2. Classify, and write the plan (don't edit yet)

Go line by line through the always-loaded text. For path-scoped and on-demand text, scan for fossils, contradictions and shouting; classify line by line only what your measurement will exercise. Section 3 overrides this table.

For each line ask: **could I know this on my own?**

| Kind | Plan |
|---|---|
| Context only the human knows: who it is for, the product, the environment, the quality bar, the reasons | Keep it almost always |
| Restates the code, the types or what the model does by default ("be accurate", "plan first") | Delete. Keep a short pointer when a name doesn't reveal what a file does, or when the fact is about the environment rather than the code |
| A machine can check it | Point to the check (the command and what it enforces) in one line. Delete the prose only if the check runs automatically before the agent finishes. If no check exists yet, write it |
| Nothing checks it, and evidence shows it violated with nobody noticing | Delete, saying where and how often. Evidence: session logs (`~/.claude/projects/*<repo-name>*/*.jsonl`; the folder name is the absolute path with `/` and `.` turned into `-`, one per worktree or clone), CI logs, bot servers, or what sessions leave behind (commit messages, PR bodies, files). No evidence: say so and don't use this row |
| A real judgment call | Keep it in prose, with when it applies and why |

Patterns to look for:

- **Shouting:** IMPORTANT, MUST, CRITICAL, NEVER in caps, "!!". Remove the emphasis, not the rule, and add the reason.
- **Hedges:** "try to", "if possible", "ideally" on something required. Either it is a requirement or it goes.
- **Rituals:** "double-check your work", reviewers on every step. Keep one final check against clear completion criteria.
- **Old scaffolds:** "think step by step", reasoning tags, "plan before acting", "show your reasoning". Depth is set with effort, not prose.
- **Choreography:** STEP 1, STEP 2 for judgment tasks, summaries every N steps, word caps. Describe the outcome and how it is verified.
- **Unreasoned prohibitions:** forbidding a failure the model wasn't going to make can push it toward it. Rewrite as intent, unless the failure still happens.
- **Patch accretion:** many special cases from single incidents. Replace them with one principle and a test the agent can run.
- **Fossils:** retired model names, paths or commands that don't exist, "this now works differently", files that contradict each other, hooks that inject false facts.
- **Stale examples:** the model copies length, tone and shape. One example, or one written for another model, freezes behavior.
- **Mandatory delegation** to sub-agents and fixed roles that mirror the org chart.
- **Hidden or made-up limits** on time or tokens. If a limit is real, show it.
- **Mandatory reading lists:** long "read these first" lists the agent ignores. Make them conditional on the task.

Sometimes the plan **adds** text: the command that proves a change is done, a check the instructions never mention, a missing environment fact.

## 3. What you never remove or rewrite

- Any rule that requires a human's approval or confirmation. If it is broader than the risky actions it guards, or contradicts other config, propose a narrower form under "needs a human decision"; never delete it.
- Security, data, secrets, production or compliance rules: don't delete, rewrite or measure them. You may replace a duplicate with a pointer to a copy that every agent loading the duplicate also loads. Never remove the last copy.
- Exact scripts for fragile operations: destructive commands, migrations, auth.
- Tool contracts: parameters, limits, errors, what a tool doesn't return.
- Prohibitions against failures that still happen here.
- Existing checks and safety layers.

Vendored text is a dependency. If it is re-synced from upstream, don't edit it in place: propose the change upstream. Otherwise fix broken references and record the edit where the repo tracks provenance. Removing or rewriting a vendored skill goes under "needs a human decision".

## 4. Plan the measurement and ask

Show your human the plan from step 2 and, for the measurement:

- the tasks and which planned change each one exercises (a change no task loads can't be measured: mark it **pending**);
- the decision rule, written before running (e.g. "if the pruned side doesn't do worse on any task, keep the cut");
- how many sessions, the model and effort, the permissions, the estimated cost and the current quota use (if you can't read the quota, say so);
- the stop rule (session cap, time cap per session).

Wait for their OK. A pre-approved run (the human already stated cap, model, permissions and stop rule) can go ahead. If no sessions are approved, apply only the plan's fossil fixes and new checks, and mark everything else pending.

## 5. Apply the plan

On the branch:

1. Before deleting a line, search the whole repo for its exact text: tests, hooks, scripts or parsers sometimes depend on it.
2. Run every local, side-effect-free check you point to. If one is red on the main branch, say so next to the pointer and list it under "needs a human decision". For release, deploy, or anything that touches remote services, read it and cite it; don't run it.
3. Write the new checks and watch each one fail before it passes.

## 6. Measure

Pick real tasks that load the changed text, including hard ones that fail today: easy tasks pass with any version. Re-injecting a past bug works well.

**Budget.**
- With about 20 sessions or more: measure one change at a time, and run the current version several times first to see how much it varies on its own.
- With less: run the whole plan A vs B on 2–3 tasks, report it as a **smoke test**, and decide only on differences you can point to in the transcripts (a check skipped, a rule broken, a file never opened). Token and time gaps inside the noise are not results.

**Running the sessions.**
- Use a history-free snapshot (e.g. `git archive`) in your temp dir outside the repo tree, so the agent can't read the original fix and no parent CLAUDE.md leaks in. Stub large binaries and check free disk space first.
- `claude -p --output-format stream-json --verbose` for transcripts, `--strict-mcp-config`, a clean environment, stdin closed (`< /dev/null`), no git remote.
- Permissions: `--permission-mode acceptEdits` plus `--allowedTools` for the repo's exact check commands, in the form the instructions use. Never `bypassPermissions` or `--dangerously-skip-permissions`. Deny `git push` and `gh`. If the sessions can't run the checks, grade from outside and say self-verification wasn't measured.
- Check that both sides see the same global config.
- Measure time to the `result` event, not to process exit.
- Delete the temp dir afterwards.

Grade blind when you can: compare outcomes without knowing which side produced them. Asking the model whether it needs an instruction is not measuring.

## 7. Revert and report

If something got worse, read the failing transcripts first. If the loss is real, add the rule back in its minimal form, not the long original.

The report:

- what you deleted, what you pointed to or turned into checks (with the file of each), what stayed, and why;
- bytes per load before and after, per tier from step 1;
- the measurement table, labelled smoke test or measurement, with the decision rule;
- every change that no task exercised, marked **pending**;
- instruction files never opened, files that contradicted each other, checks that are red on main;
- proposals that need a human decision (approvals that look too broad, vendored text, removing whole skills, unattended runs that need the date, elapsed time or a way to report a broken environment).

## Afterwards

- Every time you are corrected, propose a check, not another line of text.
- When the model, the harness or the tools change, run this again.

---

Sources:
- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (Anthropic, Dec 8 2026). Claude Code removed over 80% of its system prompt for Opus 5 and Fable 5 with no measurable loss on its coding evals; on a toy benchmark, a double-check ritual raised cost about 23% with no accuracy gain.
- [prompt-audit and harness-audit](https://github.com/anthropics/skills/tree/main/skills/claude-api/shared) in Anthropic's claude-api skill.
- @poteto: [the audit prompt](https://x.com/poteto/status/2128595523787431957), [the list of techniques](https://x.com/poteto/status/2130046873268334977) ("push agent judgment into determinism"), [All Code Is Slop (Except Mine)](https://youtu.be/O_zcc6Xl12g).
- An earlier draft was dogfooded on two game repos; this version folds in their feedback. In one, the root CLAUDE.md and its imports went from 21.8 KB to 3.1 KB per session (agent and skill descriptions untouched), with all 8 sessions (2 easy tasks × 2 runs per side) passing on both sides. In the other, an 8-session smoke test (2 re-injected bugs × 2 runs per side): every session fixed the bug, but 2 of the 4 current-instruction sessions added lint violations the repo's pre-push hook would block, while all 4 pruned sessions ran that check (now named in CLAUDE.md) and met the full done criterion.

Compiled by @ohernandezdev.
