---
name: seven-sigma-add
description: Mid-project scope injection skill (7s-add). Refines user additions into atomic technical specs, queues them in PROJECT_EXECUTION_MASTER.md Section 4, and flags New_Functionality_Added = YES without derailing active tasks.
---

# SEVEN-SIGMA DYNAMIC REQUIREMENT INJECTION (`7s-add`)

1. Parse the user's new requirement and refine it into an atomic technical specification with clear acceptance criteria and affected file paths.
2. Append a new `D-XXX` entry to **Section 4 (Dynamic User Addition Queue)** of `PROJECT_EXECUTION_MASTER.md`.
3. Set `New_Functionality_Added = YES` for the target module in **Section 5B** so delta tests execute when that slice is built.
4. Confirm queue injection in 2 lines and immediately resume the active DAG task without breaking flow.
