# Codex Finish Skill

A Codex skill for closing out a development phase, module, or task.

This skill treats `/finish` as a closeout workflow, not as a feature-development command. It helps Codex verify the current project state, review file boundaries, update compact handoff notes, reconcile documentation, and save only durable project memory.

## Chinese Documentation

For a full Chinese introduction, installation guide, usage examples, and workflow explanation, see:

[README-ZH.md](README-ZH.md)

## What It Does

- Checks Git status before making closeout updates.
- Runs lightweight validation for the current phase.
- Reviews Git diff scope and file boundaries.
- Updates compact handoff and planning files when present.
- Reconciles documentation with verified project facts.
- Saves durable memory only when useful.
- Produces a concise closeout summary with pass/fail and baseline recommendation.

## Installation

Copy this folder into your Codex skills directory:

```powershell
D:\Codex\.codex\skills\finish
```

The main entry point is:

```text
SKILL.md
```

## Usage

In Codex, invoke:

```text
/finish
```

or ask Codex to close out the current project phase using the finish skill.

## Files

- `SKILL.md` - main skill instructions.
- `agents/openai.yaml` - optional Codex UI metadata.
- `README.md` - English overview.
- `README-ZH.md` - full Chinese guide.

## Safety Notes

This skill is intentionally conservative:

- It does not commit by default.
- It does not add dependencies.
- It does not refactor product code.
- It does not store secrets or private data in memory.
- It separates verified facts from assumptions before writing durable notes.

