<p align="center"><img src="assets/banner.svg" alt="seven-sigma — Gated-DAG Execution Engine for AI Coding Agents" width="100%" /></p>

# Set Up & Run `seven-sigma` (`v2.3.0`): Deterministic Gated-DAG Execution for Claude Code, OpenAI Codex CLI, Gemini CLI & Cursor

This repository gives you the easiest, safest, and most straightforward setup to turn **Claude Code**, **OpenAI Codex CLI**, **Gemini CLI**, and **Cursor** into a disciplined, zero-loopback software engineering engine.

Assume zero prior agent-skill configuration is required. Follow **PART 1** through **PART 7** in exact order.

---

## Project Goal & What You Can Build With `seven-sigma`

When you install `seven-sigma`, your AI coding agent stops wasting tokens re-scanning completed code, stops running redundant test suites on untouched modules, and stops patching the same bug in circles.

- **Full-Stack SaaS & Multi-Tenant Web Applications** (Laravel, Vue 3, Inertia.js, Nuxt, Next.js, React, Node.js, Fastify)
- **Cross-Platform Mobile Applications** (Flutter, React Native)
- **Desktop Software & Developer Utilities** (Electron, Vite + React desktop apps, CLI tools)
- **Enterprise Institutional Portals** (with 12 mandatory compliance, legal, payment, blog, FAQ, career, documentation, and Grievance Redressal Ticket modules built-in)
- **Automated API & Microservice Backends** (with normalized schemas, RBAC matrices, and OWASP Top 10 hardening)

---

## PART 1: Inspect Your Computer First (Before Installing Anything)

Before installing `seven-sigma` or any supporting tools, run a read-only check to see what is already installed on your machine. **Do not reinstall anything that is already working.**

### Windows PowerShell Inspection Command
1. Press the **Windows Key**, type `PowerShell`, and click **Windows PowerShell**.
2. Copy and paste this exact command and press `Enter`:

```powershell
Write-Host "=== SEVEN-SIGMA SYSTEM & AGENT INSPECTION ===" -ForegroundColor Cyan
Write-Host "Windows:" (Get-CimInstance Win32_OperatingSystem).Caption (Get-CimInstance Win32_OperatingSystem).Version
foreach ($t in @("git", "node", "npm", "npx", "claude", "codex", "gemini", "cursor", "wsl")) {
    $cmd = Get-Command $t -ErrorAction SilentlyContinue
    if ($cmd) { Write-Host "[INSTALLED] $t -> $(& $t --version 2>$null | Select-Object -First 1)" -ForegroundColor Green }
    else { Write-Host "[MISSING]   $t" -ForegroundColor Yellow }
}
```

### Linux / macOS / WSL Inspection Command
```bash
for t in git node npm npx claude codex gemini cursor; do
  command -v "$t" >/dev/null 2>&1 && echo "[INSTALLED] $t -> $($t --version 2>/dev/null | head -n 1)" || echo "[MISSING]   $t"
done
```

### Choosing Your Simplest Installation Route
- **If `node` and `npx` are `[INSTALLED]`:** Use **Route A (1-Command Universal CLI)** in Part 2.
- **If `node` is `[MISSING]` and `git` is `[INSTALLED]`:** Use **Route B (Zero-Dependency Direct Installer)** in Part 2—no Node.js installation needed.
- **If you use Claude Code's Plugin Interface:** Use **Route C (Claude Code Plugin Marketplace)** in Part 2.

---

## PART 2: Install `seven-sigma` the Easiest Way

`seven-sigma` consists of **two lightweight components**:
1. **The Plugin / Skill Engine (`SKILL.md`):** Teaches your AI agent the 6-phase Gated-DAG workflow, delta-only testing law, 2-strike circuit breaker, and 12 mandatory modules.
2. **The Global Override Directive (`CLAUDE.md` / `AGENTS.md` / `GEMINI.md`):** Ensures every active or future session (free or paid tier) obeys `seven-sigma` rules automatically.

> **Official Repository & Marketplace URL:** `https://github.com/pranavyangalwar/seven-sigma`

### Route A: Universal 1-Command CLI Install (Recommended)
```bash
npx skills add pranavyangalwar/seven-sigma -g
```
*(Omit `-g` to attach `seven-sigma` to one specific project repository only.)*

### Route B: Zero-Dependency Direct Installer (Windows, macOS & Linux)
- **Windows (PowerShell):**
  ```powershell
  git clone [https://github.com/pranavyangalwar/seven-sigma.git](https://github.com/pranavyangalwar/seven-sigma.git) "$env:TEMP\seven-sigma"
  powershell -ExecutionPolicy Bypass -File "$env:TEMP\seven-sigma\install-global.ps1"
  Remove-Item -Recurse -Force "$env:TEMP\seven-sigma"
  ```
- **Linux / macOS / WSL:**
  ```bash
  git clone [https://github.com/pranavyangalwar/seven-sigma.git](https://github.com/pranavyangalwar/seven-sigma.git) /tmp/seven-sigma
  chmod +x /tmp/seven-sigma/install-global.sh && /tmp/seven-sigma/install-global.sh
  rm -rf /tmp/seven-sigma
  ```

### Route C: Official Claude Code Plugin Marketplace Interface
```text
/plugin marketplace add pranavyangalwar/seven-sigma
/plugin install seven-sigma@seven-sigma
```

### Post-Installation Verification
```powershell
@(
  "$env:USERPROFILE\.claude\skills\seven-sigma\SKILL.md",
  "$env:USERPROFILE\.claude\CLAUDE.md",
  "$env:USERPROFILE\.codex\skills\seven-sigma\SKILL.md",
  "$env:USERPROFILE\.codex\AGENTS.md",
  "$env:USERPROFILE\.gemini\skills\seven-sigma\SKILL.md",
  "$env:USERPROFILE\.gemini\GEMINI.md",
  "$env:USERPROFILE\.agents\skills\seven-sigma\SKILL.md"
) | ForEach-Object { if (Test-Path $_) { Write-Host "[PASS] $_" -ForegroundColor Green } else { Write-Host "[FAIL] $_" -ForegroundColor Red } }
```

---

## PART 3: Supporting Tools (Install Only What Is Missing)

| Tool | Purpose | Install Command (Only If Missing) |
| :--- | :--- | :--- |
| **Git** *(Required)* | Tracks `Verified At SHA` checkpoints and delta-test file states. | `winget install --id Git.Git -e --source winget` |
| **Node.js LTS** *(Optional)* | Enables `npx skills add` and JS/TS frontend builds. | `winget install --id OpenJS.NodeJS.LTS -e --source winget` |
| **GitHub CLI (`gh`)** *(Optional)* | Creates repositories, releases, and PRs directly from terminal. | `winget install --id GitHub.cli -e --source winget` |

---

## PART 4: Included `seven-sigma` Skills & 6-Phase Gated DAG

| Skill / Command | Trigger | What It Does |
| :--- | :--- | :--- |
| **`seven-sigma`** | `/seven-sigma`, `7s-init <idea>` | Auto-creates `PROJECT_EXECUTION_MASTER.md`, benchmarks 3 competitors, freezes DB/API contracts, enforces `<=5` file micro-slices, and builds all 12 compliance modules. |
| **`seven-sigma-resume`** | `7s-resume` | Zero-loopback session resume—reads Section 5A and executes the exact next pending task without re-scanning completed code. |
| **`seven-sigma-add`** | `7s-add <feature>` | Refines mid-build user additions into atomic specs, queues them in Section 4, and flags `New_Functionality_Added = YES` for scoped delta testing. |
| **Status & Handover** | `7s-status`, `7s-handoff` | Prints live DAG progress or flushes exact modified files, rollback SHA, and next micro-step into Section 5A. |

### Mandatory 12 Institutional & Compliance Modules
1. `MOD-STD-01` — **Aim & Objective**
2. `MOD-STD-02` — **Vision & Mission**
3. `MOD-STD-03` — **About Us & Our Inspiration**
4. `MOD-STD-04` — **Terms & Conditions**
5. `MOD-STD-05` — **Privacy Policy**
6. `MOD-STD-06` — **Payment, Refund & Delivery Terms**
7. `MOD-STD-07` — **Contact Us** (rate-limited form + official contact details)
8. `MOD-STD-08` — **Community & Blog** (categorized articles, SEO metadata, admin publishing)
9. `MOD-STD-09` — **FAQs** (searchable, category-grouped)
10. `MOD-STD-10` — **Careers** (open role listings + structured applicant submission)
11. `MOD-STD-11` — **User Guide / Documentation** (role-specific onboarding & troubleshooting)
12. `MOD-STD-12` — **Grievance Redressal Portal & Ticket Management** (`GRV-YYYYMMDD-XXXX` tracking IDs, status lifecycle `Open -> In Review -> Escalated -> Resolved -> Closed`, SLA timer, audit trail, and Grievance Officer escalation queue)

---

## PART 5: Organize Your Workspace

```powershell
New-Item -ItemType Directory -Force -Path "D:\AI-Workspace\Projects", "D:\AI-Workspace\Templates", "D:\AI-Workspace\Archive" | Out-Null
```

Start every new project inside its own subfolder under `Projects\` so each build maintains an isolated `PROJECT_EXECUTION_MASTER.md` ledger and never overwrites completed work.

---

## PART 6: Operational Governance Laws

1. **One Atomic Micro-Slice at a Time (`<= 5` files):** Every `T-4.2.x` slice is wired end-to-end with zero `TODO` stubs.
2. **Concise Reporting:** Announces active `[MODE: ...]` on Line 1 and reports `TARGET`, `ACTION`, `VERIFICATION`, and `NEXT` with zero filler.
3. **Contract-Before-Code Lock:** Zero UI or controller code before DB migrations and API contracts pass Gate 2.
4. **2-Strike Root-Cause Circuit Breaker:** Halts symptom patching after 2 consecutive failures on the same error and fixes the root contract flaw.
5. **Delta-Only Test Law:** Tests run **only** when `New_Functionality_Added == YES` for that slice—never re-running tests on unchanged modules.
6. **Zero-Loopback Resumption (`7s-resume`):** Jumps straight to Section 5A `Exact Next Task` without re-reading completed files.
7. **Atomic Ledger Persistence:** Updates `PROJECT_EXECUTION_MASTER.md` after every completed step.

---

## PART 7: Final End-to-End Verification Test

```powershell
New-Item -ItemType Directory -Force -Path "D:\AI-Workspace\Projects\sigma-smoke-test" | Out-Null
Set-Location "D:\AI-Workspace\Projects\sigma-smoke-test"
git init
```

Launch `claude`, `codex`, or `gemini` in that folder and run:
```text
7s-init Build a minimal task tracker web app with user login, project boards, and due-date reminders.
```

Verify that:
- Line 1 outputs `[MODE: INTELLIGENCE & SPEC]` with zero conversational filler.
- `PROJECT_EXECUTION_MASTER.md` is created automatically in the root folder.
- `T-1.1`, `T-1.2` (3-competitor benchmark), and `T-1.3` complete and mark `[DONE]` in Section 3.
- Closing and reopening your CLI and typing `7s-resume` immediately starts `T-2.1` (`[MODE: ARCHITECT]`).

## License
[MIT](LICENSE) — Free for personal, open-source, and commercial use.
