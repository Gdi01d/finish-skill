---
name: finish
description: Phase closeout workflow orchestrator. Use when the user invokes /finish, finish, wrap up, close out a phase/module/task, sync handoff files, update project planning files, update project docs, run neat-freak reconciliation, or update agentmemory after a development milestone.
---

# Finish

Use this skill to close out a completed phase, module, or development task. Treat `/finish` as a phase closeout orchestrator, not a feature-development tool.

The goal is to preserve the real state of the project after the current phase: lightly validate the phase, check Git and file boundaries, update compact handoff notes, planning files, project documentation, and durable memory from verified facts. Do not reopen broad investigation by default, do not repeat full historical acceptance testing by default, and do not spend tokens rebuilding full context unless context is missing or the user explicitly asks for it.

For this project style, prefer a compact default context:

- `START_HERE.md` is the first new-session entry.
- `PROJECT_HANDOFF.md`, `task_plan.md`, `progress.md`, and `findings.md` should keep only current state, current checklist, latest progress, active risks, and next action.
- Long historical sections should move to `docs/archive/` instead of staying in default context files.
- `README.md`, `docs/architecture.md`, and `docs/decisions.md` update only when stable facts changed.
- agentmemory should receive only durable compact facts, not full session transcripts or temporary debugging details.

Prefer coordinating these specialized skills instead of duplicating their full behavior:

- `planning-with-files-zh` for `task_plan.md`, `findings.md`, and `progress.md`.
- `project-manager-senior` for lightweight phase acceptance review, scope control, and baseline readiness judgment.
- `neat-freak` for documentation consistency cleanup, scope review, and stale information removal.
- `remember` for durable agentmemory updates.
- `recall` only when memory context is needed or the user explicitly asks for memory sync.

## Core Workflow

0. Check Git first.
   - Run `git status` before editing or validating anything when Git is available.
   - If the working tree is dirty, report the existing changes first. Do not overwrite, reset, delete, auto-commit, or mix pre-existing changes into the closeout.
   - If Git is unavailable, explain why and continue the closeout.

1. Lightly validate the phase.
   - Use the `project-manager-senior` skill when available to check phase goals, acceptance criteria, blockers, and whether the result can be handed off as a baseline.
   - If the `project-manager-senior` skill is unavailable, say so explicitly and perform the same lightweight project-manager review without pretending the skill or file was read.
   - Restore broader context only when available context is insufficient, stale, or explicitly requested.
   - Separate verified facts from assumptions before writing anything durable.

2. Run minimum necessary verification for the current phase.
   - Cover compile, import, key pages/key flows, and the current phase's core functionality when relevant.
   - Do not rerun full historical acceptance testing unless a blocking risk appears.
   - Record only commands actually run and their outcomes. If something was not verified, say `Not verified`.

3. Check Git diff scope.
   - When Git is available, run `git diff --stat`.
   - `/finish` does not commit by default. If a commit is advisable, output a suggested commit message and the file list, then wait for user confirmation.

4. Check file boundaries and private data.
   - Confirm closeout did not accidentally touch `data/`, Telegram sessions, private configs, private channel IDs, private message bodies, API keys, or unrelated files.
   - If sensitive data is found in tracked or staged files, stop and report it.

5. Sync compact handoff and planning files using `planning-with-files-zh` conventions.
   - Update `START_HERE.md`, `PROJECT_HANDOFF.md`, `task_plan.md`, `findings.md`, and `progress.md`.
   - Before adding content, search for existing relevant sections. Update existing sections instead of creating duplicates.
   - Update statuses only when tasks are actually complete, blocked, or explicitly deferred.
   - Keep these default context files short. Archive outdated long-form history under `docs/archive/` instead of appending repeated phase logs.

6. Run `neat-freak` style reconciliation.
   - Check whether docs, plans, progress notes, rule files, AGENTS/rules files, and long-term memory match the current code and phase result.
   - Check file classification, module boundaries, naming, and responsibilities.
   - Clean stale, duplicated, conflicting, or incorrect documentation.
   - Make only minimal blocking-level structural fixes. Record non-blocking structure, naming, or boundary suggestions instead of refactoring for aesthetics.
   - For code-level moves, renames, module boundary changes, public API changes, or broad cleanup, propose first and wait for explicit user approval.

7. Update stable project documentation when needed.
   - Update `README.md`, `docs/architecture.md`, and `docs/decisions.md` only when stable project facts changed.
   - Update project `AGENTS.md` only when existing project working rules changed. Do not create a rules file just because `/finish` mentions it.
   - Update `docs/memory_hygiene.md` only if the closeout/context-restoration process changed.

8. Update long-term memory.
   - Save only durable information future sessions need: phase state, technical decisions, module boundaries, important risks, known limitations, and next-step focus.
   - Do not save secrets, credentials, API keys, tokens, private messages, phone numbers, sensitive user data, or temporary session noise.
   - Do not import full session histories, raw transcripts, repeated old phase logs, temporary API probes, debug output, or one-off troubleshooting into agentmemory.
   - Prefer 1-3 compact memory entries. If a fact is already in `START_HERE.md` or `PROJECT_HANDOFF.md` and is not a durable cross-session decision, do not duplicate it in memory.
   - If prior memory conflicts with verified current state, record the corrected state explicitly.

9. Produce the closeout summary.
   - Include completed items, unfinished items, verification results, unverified items, modified files, Git status, phase acceptance conclusion, file structure/naming/module boundary conclusion, duplicate-content cleanup conclusion, whether the phase passed, whether it is recommended as a baseline, and remaining risks.
   - The final conclusion must explicitly say `passed` or `failed`, and `recommended as phase baseline` or `not recommended as phase baseline`.
   - Keep the final response concise and practical.

## Blocker Handling

If closeout finds a blocking problem, do not fix product code by default. Return the work for correction with:

- The problem.
- The impact scope.
- The recommended fix direction.
- Whether acceptance or verification must be rerun after the fix.

Only edit product code, add dependencies, perform refactors, or expand scope when the user explicitly approves that work.

## Classification and Naming

During closeout, actively review whether indexes, categories, file placement, module boundaries, naming, and responsibilities are coherent.

Allowed by default:

- Clean up documentation indexes, tables of contents, category labels, headings, cross-links, and naming in `PROJECT_HANDOFF.md`, planning files, `README.md`, and `docs/`.
- Clarify module ownership and responsibility descriptions in documentation.
- Record classification or naming problems in `findings.md`, `progress.md`, or `PROJECT_HANDOFF.md`.

Require explicit user approval first:

- Move or rename code files.
- Change import/export indexes or barrel files.
- Split, merge, or relocate modules.
- Change runtime module boundaries or public APIs.
- Perform broad naming cleanup in product code.

When approval is required, output a short adjustment proposal with the current problem, intended file/module moves or index changes, risk level, and required verification after the change.

## Guardrails

- Do not write business/product code by default.
- Do not add dependencies.
- Do not refactor.
- Do not expand the task scope.
- Do not auto-commit.
- Do not repeat completed testing by default.
- Do not fabricate validation results.
- Do not write assumptions as facts.
- Do not mark tasks complete unless they are actually complete.
- Do not overwrite unrelated user work.
- Do not store sensitive information in `agentmemory`.
- Make all updates incremental: status corrections, consistency cleanup, and conflict removal only.
- Do not duplicate existing content, paste repeated sections, or add duplicate headings.
- If closeout reveals a blocker, complex code risk, obvious documentation/code conflict, or need for broad changes, stop expanding the work. Report the problem, impact scope, and recommended direction; wait for user confirmation instead of continuing development or large-scale repair inside `/finish`.

## Output Format

Use a concise closeout format:

```text
Finished phase closeout.

Conclusion:
- ...

Updated files:
- ...

Acceptance:
- ...

Verification records:
- ...

Docs and memory:
- ...

Boundary review:
- ...

Remaining risks:
- ...

Next:
- ...
```
