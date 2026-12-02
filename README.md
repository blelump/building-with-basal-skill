# Building with Basal

This repo holds an agent skill for writing and improving programs that call BASAL, the System One decision model ([rkinas/basal](https://github.com/rkinas/basal)).

The skill covers these topics:

- question design for Choice, Noul, and Score
- state structure and what belongs in code, not in the question
- answer composition: fan-out, confidence-gated routing, calibration thresholds
- diagnosis of questions that answer wrong or with low confidence

It targets the `basal-2.0` family (`mini`, `4.5B`, `max`) served over `POST /v1/systemone`. It is adapted from [dbreunig/building-with-jev-skill](https://github.com/dbreunig/building-with-jev-skill), Drew Breunig's skill for the Jev model, rewritten against BASAL's actual API and feature set.

The skill lives in [`skills/basal/SKILL.md`](skills/basal/SKILL.md).

## Install

### Claude Code plugin

Run these two commands inside Claude Code:

```
/plugin marketplace add blelump/building-with-basal-skill
/plugin install basal@building-with-basal
```

### Skills CLI

The [skills CLI](https://github.com/vercel-labs/skills) installs the skill into Claude Code, Codex, Cursor, and other agents:

```bash
npx skills add blelump/building-with-basal-skill
```

### Manual

Copy the skill folder into your personal skills directory:

```bash
git clone https://github.com/blelump/building-with-basal-skill
cp -r building-with-basal-skill/skills/basal ~/.claude/skills/basal
```

## Use

Claude loads the skill on its own when a task involves BASAL or System One questions. You can also invoke it by name with `/basal`.

## Sources

The guidance draws on the [BASAL docs](https://github.com/rkinas/basal/tree/main/docs). `SKILL.md` lists the specific pages.
