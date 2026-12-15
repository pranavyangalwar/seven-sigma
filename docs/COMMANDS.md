# CLI & Keyword Command Manual

| Command | Syntax | Behavior |
| :--- | :--- | :--- |
| **Initialize Project** | `7s-init <problem statement>` | Creates `PROJECT_EXECUTION_MASTER.md` and runs Phase 1 (`T-1.1` -> `T-1.3`). |
| **Activate Engine** | `/seven-sigma` or `@seven-sigma` | Auto-bootstraps if new repo, or resumes if ledger exists. |
| **Zero-Loopback Resume** | `7s-resume` | Jumps straight to Section 5A `Exact Next Task` without scanning completed files. |
| **Queue Mid-Build Feature** | `7s-add <requirement>` | Refines spec, adds `D-XXX` to Section 4, sets `New_Functionality_Added = YES`, and resumes. |
| **Inspect Status** | `7s-status` | Prints Section 5A status pointer and remaining `[PENDING]` DAG tasks. |
| **Session Handover** | `7s-handoff` | Flushes modified files, rollback SHA, and next micro-step into Section 5A. |
