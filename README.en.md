# reframe-zh

**A Chinese `/reframe` skill: turn a vague request into the expert words you were missing — then rewrite the request.**

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](LICENSE)

> A Chinese adaptation and extension of `/reframe` from poteto (Lauren Tan)'s
> [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills/reframe) (MIT).
> Original additions in this repo are licensed under **MIT + No Capture (MITNC-1.1)**:
> free to use, modify, distribute and sell — except for the excluded AI vendors.

## What it does

You only have words like “make it more premium / feel more like resin”, and prompt
tweaking keeps missing. `reframe-zh` asks the agent to:

1. **Restate** your request — plain sentence + a pure-jargon restatement (with parameter-level words).
2. **Diagnose** which of 2–3 problems you most likely mean.
3. **Teach 8–12 terms** ranked by impact, each with 7 fields: plain meaning / your words /
   a real case link / what to ask the agent for / when to use it / **parameter slot**
   (parameter name + unit + suggested range or threshold).
4. **Borrow 2–3 analogies** from neighboring fields.
5. **Rewrite** your request with the new words, with acceptance criteria.
6. Append 3 lines: blind spots, a steelman check, next step.

It translates the request only — it does not do the task.

## Install

Copy the skill folder into your agent's skills directory:

```bash
cp -r skills/reframe-requirements ~/.claude/skills/      # Claude Code
cp -r skills/reframe-requirements .cursor/skills/        # Cursor
```

Or paste `SKILL.md` into your system prompt / custom instructions.

## Usage

```
/reframe Your figurine render doesn't look like resin
```

Attach images/files or rely on prior context — no need to re-describe your workflow.

See [`examples/`](examples/) for before/after samples (Chinese).

## Version selection (v1 – v2.6)

All 8 versions are preserved under `skills/reframe-requirements/versions/` (de-personalised).
Default is **v2.6** (also `SKILL.md`). See [`VERSIONS.md`](skills/reframe-requirements/VERSIONS.md) for the comparison table.

- Say `reframe 用 v2.3` → the agent follows `versions/v2.3.md`
- Or edit `versions/ACTIVE` and copy `versions/vX.Y.md` over `SKILL.md`
- Or put this in your memory / CLAUDE.md: `reframe-requirements 默认用 v2.6；我说「reframe 用 vX.Y」时，按 versions/vX.Y.md 执行。`
- To also make the reply framework default (dual-track restatement + ≤3 default confirmation points), paste the block in [`skills/reframe-requirements/MEMORY_RULES.md`](skills/reframe-requirements/MEMORY_RULES.md).

## Credits & License

- Original: poteto / [pstack `/reframe`](https://github.com/cursor/plugins/tree/main/pstack/skills/reframe), MIT © 2026 Lauren Tan
- Chinese adaptation & additions: © 2026 Tangyao02, [MITNC-1.1](LICENSE) (from [the-shop/mitnc](https://github.com/the-shop/mitnc))
- Upstream MIT parts are not restricted by MITNC; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
