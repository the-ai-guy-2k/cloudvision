# Repo Documentation Engine — Pattern Capture (ACI-ZEP-005)

**ACI:** ACI-ZEP-005  
**Project context:** CloudVision runtime assessment  
**Purpose:** Capture reusable methodology patterns demonstrated or materially informed by this cycle.  
**Rule:** Do not declare a pattern universally valid merely because it occurred once.

---

## Pattern Index

| ID | Candidate | Classification |
|----|-----------|----------------|
| P-001 | Isolated clean tip worktree for dirty-workspace repos | ENGINE-CANDIDATE PATTERN |
| P-002 | Short filesystem path for Windows long-path fixtures | OBSERVED PATTERN |
| P-003 | Separate execution success from functional correctness | ENGINE-CANDIDATE PATTERN |
| P-004 | Prefer repository fixtures with expected-output JSON | REPEATED PATTERN |
| P-005 | Explicit PATH mutation recording for tooling prerequisites | OBSERVED PATTERN |
| P-006 | Exit-code verification after printed ERROR | ENGINE-CANDIDATE PATTERN |
| P-007 | Scope-vs-defect control for deferred features | REPEATED PATTERN |
| P-008 | Build-QEN handoff as intelligence, not authorization | ENGINE-CANDIDATE PATTERN |
| P-009 | Document professional-doc impact without editing prof docs yet | OBSERVED PATTERN |
| P-010 | Evidence-level ladder (repo → runtime → representative → operational) | ENGINE-CANDIDATE PATTERN |

---

## Pattern Details

### P-001 — Isolated clean tip worktree for dirty-workspace repos

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** CAE workspace contained substantial uncommitted evolution; validation used `git worktree add` at exact tip `b3261a7` under `C:\cv_b3261a7`.  
**Why useful:** Prevents contamination of runtime evidence by newer local code.  
**Caveat:** Worktree must not be used to “clean” or commit excluded work.

### P-002 — Short filesystem path for Windows long-path fixtures

**Classification:** OBSERVED PATTERN  
**Observed:** Worktree under long Documents path failed (`Filename too long` nested fixture). Short path `C:\cv_b3261a7` succeeded (with `core.longpaths`).  
**Why useful:** Nested Terraform fixture trees can exceed Windows MAX_PATH.  
**Caveat:** Enabling long paths is an environment action; record it; avoid unnecessary git config mutation when alternatives exist.

### P-003 — Separate execution success from functional correctness

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** All three commands exited 0 and produced non-empty artifacts; correctness still required inspecting PNG/HTML/JSON against expected topology and noting misleading footer on mismatched inputs.  
**Why useful:** Exit 0 ≠ correct infrastructure understanding.  
**Caveat:** Correctness for one fixture is not Level 3 breadth.

### P-004 — Prefer repository fixtures with expected-output JSON

**Classification:** REPEATED PATTERN  
**Observed:** `bastion-expected.json` enabled exact graphdata key/value comparison (0 mismatches).  
**Why useful:** Objective correctness check beyond “looks nonempty.”  
**Caveat:** Fixture expected files may encode enrichment conventions, not raw Terraform graph.

### P-005 — Explicit PATH mutation recording for tooling prerequisites

**Classification:** OBSERVED PATTERN  
**Observed:** Graphviz installed but absent from default PATH; session PATH augmentation required for success; absence reproduced as failure.  
**Why useful:** Distinguishes “tool not installed” from “tool not discoverable.”  
**Caveat:** Host-specific; document both states.

### P-006 — Exit-code verification after printed ERROR

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** Dependency ERROR printed while process exited 0 (`exit()` with no status).  
**Why useful:** Static docs miss silent-success failure modes; runtime must check `$LASTEXITCODE` / process status.  
**Caveat:** Shell wrappers may mask statuses differently.

### P-007 — Scope-vs-defect control for deferred features

**Classification:** REPEATED PATTERN  
**Observed:** Inventory/Operator/Manager reports and multi-cloud parity explicitly excluded from defect classification.  
**Why useful:** Prevents Build-QEN noise and maturity inflation.  
**Caveat:** Absence can still be a defect if it breaks an **authorized existing** capability.

### P-008 — Build-QEN handoff as intelligence, not authorization

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** Separate `BUILD_QEN_FUNCTIONAL_RISK_HANDOFF.md` with severity, confidence, priority, and “NOT build authorization.”  
**Why useful:** Preserves Zepline discovery vs Build-QEN verification boundary.  
**Caveat:** Findings must be re-verified by Build QEN before implementation.

### P-009 — Document professional-doc impact without editing prof docs yet

**Classification:** OBSERVED PATTERN  
**Observed:** Each finding tagged NONE / QUALIFY / ADVANCE / DOWNGRADE / REMOVE / ADD VALIDATED LIMITATION; professional docs deferred.  
**Why useful:** Avoids premature doc churn mid-assessment cycle.  
**Caveat:** Requires later reconciliation ACI.

### P-010 — Evidence-level ladder

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** Explicit LEVEL 1–4 model; this ACI targeted Level 2; refused to claim Level 3/4.  
**Why useful:** Prevents overclaiming from single-fixture success.  
**Caveat:** Operators may push to inflate levels; resist without broader inputs.

---

## Effective Runtime Sequence (this cycle)

1. Protect dirty tree; create isolated tip checkout  
2. Record OS/Python/tool versions  
3. Bootstrap install without product code changes  
4. CLI help/version/preflight  
5. Controlled fixture selection with expected artifacts  
6. Execute `draw` / `visualise` / `graphdata`  
7. Inspect artifacts (not only exit codes)  
8. Run feasible tests; treat failures as evidence  
9. Classify risks (severity × confidence)  
10. Emit runtime report + Build-QEN handoff + pattern capture  
11. Commit documentation only

---

## Where Static Documentation Validation Was Insufficient

| Static claim | Runtime revelation |
|--------------|-------------------|
| Graphviz required | Install ≠ PATH discoverability on Windows |
| CLI errors on missing deps | Exit code may still be 0 |
| Re-entry draw recipe works | Topology correct but source footer misleading |
| graphdata code-evidenced | Now independently runtime-validated for bastion fixture |
| Package branded CloudVision | Runtime help still TerraVision |

---

## Patterns Explicitly Not Elevated

- “Python 3.14 always works” — single-host observation only  
- “478/485 tests is the product quality bar” — environment-dependent failures  
- “AWS bastion success implies Azure/GCP parity” — contradicted by evidence-level model
