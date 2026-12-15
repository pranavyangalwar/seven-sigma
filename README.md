# seven-sigma

Self-bootstrapping Seven-Sigma Gated-DAG Skill Engine for AI coding agents (Claude Code, Cursor, Gemini CLI, Codex).

## Global Installation (All Projects)
    npx skills add pranavyangalwar/seven-sigma -g

## Attach to a Single Project
    npx skills add pranavyangalwar/seven-sigma

## Trigger Keywords
- `/seven-sigma` or `7s-init <problem statement>` — Auto-creates `PROJECT_EXECUTION_MASTER.md` and executes Phase 1 (`T-1.1`..`T-1.3`).
- `7s-resume` — Resumes exact next DAG task without repo re-scans or redundant tests within 60 minutes.
- `7s-add <feature>` — Refines and injects mid-stream user additions into Section 4 without derailing the active step.
- `7s-status` — Prints current session pointer and remaining DAG tasks.
