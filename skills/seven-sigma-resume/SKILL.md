---
name: seven-sigma-resume
description: Zero-loopback session resumption skill. Reads PROJECT_EXECUTION_MASTER.md Section 5A and executes the exact next pending DAG task without re-scanning completed code or re-running unchanged tests.
---

# SEVEN-SIGMA ZERO-LOOPBACK RESUME (`7s-resume`)

1. Open `PROJECT_EXECUTION_MASTER.md` in the workspace root immediately. Do NOT list directories or read completed source files.
2. Read **Section 5A (Current Status Pointer)** and locate the first `[PENDING]` or `[IN-PROGRESS]` task in **Section 3 (Task DAG)** whose dependencies are `[DONE]`.
3. Check **Section 5B (Delta-Only Test Execution Gate)**: skip all tests where `New_Functionality_Added == NO`.
4. Execute the active task immediately, update `PROJECT_EXECUTION_MASTER.md` in-place, and report concise status (`TARGET`, `ACTION`, `VERIFICATION`, `NEXT`).
