# Architecture & Gated-DAG Deep Dive

## 1. The Root State Ledger (`PROJECT_EXECUTION_MASTER.md`)
AI coding agents lose context across sessions and waste tokens re-discovering project structure. `seven-sigma` solves this by maintaining a deterministic Markdown ledger in the project root with five synchronized sections:

1. **Project Definition & 3-Competitor Benchmark:** Locks project scope, stack, and architectural takeaways from three market leaders before any schema is written.
2. **Architecture, Roles & Out-of-Scope Freeze:** Prevents feature creep and unauthorized role/permission drift.
3. **Fragmented Task DAG:** Dependency-ordered execution graph (`T-1.1` through `T-6.1`) with explicit `[BLOCKING]`, `[SEQUENTIAL-DAG]`, and `[PARALLEL-SAFE | exclusive_path/*]` locks.
4. **Dynamic User Addition Queue (`7s-add`):** Captures mid-build user requests without derailing the active micro-slice.
5. **Live Execution & Delta-Test Ledger:** Stores the exact resumption pointer (`Section 5A`) and the Delta-Only Test Execution Gate (`Section 5B`).

## 2. Delta-Only Test Execution State Machine
Traditional workflows re-run entire test suites after every edit. Under `seven-sigma`:
- Every module maps `Watched Paths` to a boolean flag `New_Functionality_Added`.
- When a slice is created or extended via `7s-add`, `New_Functionality_Added` is `YES` -> **only** that slice's scoped test runs.
- Once `Status == PASS` is recorded at `Verified At SHA`, `New_Functionality_Added` resets to `NO`.
- On all subsequent turns and sessions, unchanged modules are **permanently skipped** until the final release gate (`T-6.1`).

## 3. Parallel Worker File-Ownership Locking
During Phase 4 (`T-4.3A`, `T-4.3B`, `T-4.3C`), three independent tracks execute concurrently:
- `T-4.3A` owns `institutional/*` (`MOD-STD-01`..`07`)
- `T-4.3B` owns `community/*` (`MOD-STD-08`..`11`)
- `T-4.3C` owns `grievance/*` (`MOD-STD-12`)

Zero overlapping writes are permitted, and only the lead orchestrator writes to `PROJECT_EXECUTION_MASTER.md`.
