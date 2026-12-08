<sub>🌐 <a href="README.md">中文</a> · <b>English</b></sub>

<div align="center">

# lessons-mode

> *"Let your agent fall into the same pitfall only once."*

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![Agent-Agnostic](https://img.shields.io/badge/Agent-Agnostic-blueviolet)](https://skills.sh) [![Skills](https://img.shields.io/badge/skills.sh-Compatible-green)](https://skills.sh)

**Self-evolving `LESSONS.md` skills for AI coding agents.**

<br>

This workflow is inspired by [yetone/magpie](https://github.com/yetone/magpie), where rework and lessons go into `LESSONS.md` and permanent rules settle into `docs/code-standards.md`. **lessons-mode** packages it as four skills you can install in one command.

```
npx skills add skana168/lessons-mode
```

Works across agents — Claude Code, Cursor, Windsurf, OpenCode, or anything that supports the `SKILL.md` standard. 

[Included Skills](#included-skills) · [Workflow Overview](#workflow-overview)

</div>

---

## Included Skills

| Skill | Responsibility | Example Prompts |
| :--- | :--- | :--- |
| **`lessons-mode`** | **Smart Router Entrypoint**. Detects project state and user intent, then routes to the right atomic skill. | `/lessons-mode`, `"Run lessons workflow"` |
| **`lessons-init`** | **Safe Init & Migration**. Prompts for entrypoint preference (`CLAUDE.md` / `AGENTS.md`), prepends rules safely, and offers lossless migration for legacy files. | `/lessons-init`, `"Initialize LESSONS.md"` |
| **`lessons-review`** | **Code Review & Logging**. Audits recent Git commits or session bugs, filters noise, records actionable rules in `LESSONS.md`, and counts distinct verified occurrence dates. | `/lessons-review`, `"Review today's commits"` |
| **`lessons-promote`** | **Rule Promotion & Pruning**. Proposes promotion or pruning, and writes approved promotions to `docs/code-standards.md` only after confirmation. | `/lessons-promote`, `"Promote lessons to standards"` |

## Workflow Overview

1. **Cold Start (`lessons-init`)**: Run `"Initialize LESSONS.md with lessons-mode"` in your project. Choose your entrypoint strategy (`CLAUDE.md`, `AGENTS.md`, or `AGENTS.md` + `CLAUDE.md` pointer).
2. **Daily Review (`lessons-review`)**: After fixing a tricky bug or at the end of the day, run `"Review recent commits with lessons-mode"`. It checks for **Rework**, **Scope Creep**, and **Weak Verification**, deduplicates evidence, and updates `Seen` once per verified occurrence date.
3. **Rule Promotion (`lessons-promote`)**: When a review brings a lesson from fewer than three to at least three distinct verified dates, it automatically proposes promotion. The rule is written to `docs/code-standards.md` only after you confirm, and removed from `LESSONS.md` only after the write succeeds.
