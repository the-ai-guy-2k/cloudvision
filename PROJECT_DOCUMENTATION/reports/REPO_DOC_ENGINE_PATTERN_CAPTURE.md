# Repo Documentation Engine — Pattern Capture

**ACI:** ACI-ZEP-005 / **extended ACI-ZEP-006**  
**Project context:** CloudVision runtime + representative validation + discoverability docs  
**Purpose:** Capture reusable methodology patterns demonstrated or materially informed by this cycle.  
**Rule:** Do not declare a pattern universally valid merely because it occurred once.

---

## Pattern Index

| ID | Candidate | Classification |
|----|-----------|----------------|
| P-001 | Isolated clean tip worktree for dirty-workspace repos | ENGINE-CANDIDATE PATTERN |
| P-002 | Short filesystem path for Windows long-path fixtures | OBSERVED PATTERN |
| P-003 | Separate execution success from functional correctness | ENGINE-CANDIDATE PATTERN |
| P-004 | Prefer repository fixtures with expected-output JSON | **REPEATED PATTERN** (ZEP-006) |
| P-005 | Explicit PATH mutation recording for tooling prerequisites | OBSERVED PATTERN |
| P-006 | Exit-code verification after printed ERROR | **REPEATED PATTERN** (ZEP-006) |
| P-007 | Scope-vs-defect control for deferred features | REPEATED PATTERN |
| P-008 | Build-QEN handoff as intelligence, not authorization | ENGINE-CANDIDATE PATTERN |
| P-009 | Document professional-doc impact without editing prof docs yet | OBSERVED PATTERN |
| P-010 | Evidence-level ladder (repo → runtime → representative → operational) | ENGINE-CANDIDATE PATTERN |
| P-011 | Small diverse fixture set to justify Level 2→3 | ENGINE-CANDIDATE PATTERN |
| P-012 | Provider existence ≠ provider parity | ENGINE-CANDIDATE PATTERN |
| P-013 | Failure-path matrix (good vs bad exit codes) | ENGINE-CANDIDATE PATTERN |
| P-014 | Capabilities & Limitations single entry doc | ENGINE-CANDIDATE PATTERN |
| P-015 | README TOC + professional-doc discoverability | OBSERVED PATTERN |
| P-016 | Preserve dirty local evolution while committing docs README | OBSERVED PATTERN |
| P-017 | Static → static validation → runtime → representative → reconciliation | ENGINE-CANDIDATE PATTERN |
| P-018 | Capability claim → evidence level → limitation → risk handoff → profession impact | ENGINE-CANDIDATE PATTERN |
| P-019 | Place limitations by professional relevance (not dump all findings everywhere) | ENGINE-CANDIDATE PATTERN |
| P-020 | Final passdown + Engine pack extraction for future QEN consumption | ENGINE-CANDIDATE PATTERN |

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
**Observed:** Explicit LEVEL 1–4 model; ZEP-005 targeted Level 2; ZEP-006 advanced selected claims to Level 3 only after diverse fixtures matched expected outputs.  
**Why useful:** Prevents overclaiming from single-fixture success.  
**Caveat:** Operators may push to inflate levels; resist without broader inputs.

### P-011 — Small diverse fixture set to justify Level 2→3

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** Four AWS families (networking, storage/CDN, messaging, API/serverless) plus Azure AKS and two GCP fixtures; all exact graphdata matches.  
**Why useful:** “Representative” does not require exhaustive coverage—material diversity + objective expected-output checks were enough to strengthen claims.  
**Caveat:** Still fixture/JSON-replay scoped; live plan paths not advanced.

### P-012 — Provider existence ≠ provider parity

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** Azure and GCP runtime success recorded separately from AWS; docs explicitly forbid parity inference.  
**Why useful:** Multi-cloud marketing claims are easily over-read from one green Azure/GCP run.  
**Caveat:** Even Level 3 existence is not catalog completeness.

### P-013 — Failure-path matrix (good vs bad exit codes)

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** Missing file / bad JSON → exit 1; missing Graphviz → exit 0 with ERROR.  
**Why useful:** Contrasting failure modes reveals which errors automation can trust.  
**Caveat:** Shell wrappers may alter perceived exit status.

### P-014 — Capabilities & Limitations single entry doc

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** `PROJECT_DOCUMENTATION/CAPABILITIES_AND_LIMITATIONS.md` consolidates can/cannot/deferred with evidence levels.  
**Why useful:** Engineers need one discoverable answer without reading all profession papers.  
**Caveat:** Must stay synchronized when validation advances (updated in same ACI as new evidence).

### P-015 — README TOC + professional-doc discoverability

**Classification:** OBSERVED PATTERN  
**Observed:** README gains TOC and a top “Professional Engineering Documentation” table with relative links—no Zepline jargon required.  
**Why useful:** GitHub visitors find validated docs without prior process knowledge.  
**Caveat:** Do not rewrite entire README; additive discoverability only.

### P-016 — Preserve dirty local evolution while committing docs README

**Classification:** OBSERVED PATTERN  
**Observed:** Local uncommitted README backed up, HEAD baseline patched for TOC commit, local backup restored after commit.  
**Why useful:** Documentation branch can improve discoverability without discarding excluded local evolution.  
**Caveat:** Easy to get wrong; verify post-commit working tree still holds local README changes.

### P-017 — Static → runtime → representative → reconciliation ladder

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed (CloudVision cycle):**  
STATIC DOCS (ZEP-003) → STATIC VALIDATION (ZEP-004) → RUNTIME (ZEP-005) → REPRESENTATIVE (ZEP-006) → PROFESSION RECONCILIATION (ZEP-007).  
**Why useful:** Prevents profession docs from freezing at Level 1 when stronger evidence later exists; keeps product tip stable while documentation truth advances.  
**Caveat:** Reconciliation must not invent Level 4 or parity; only advance earned claims.

### P-018 — Capability → level → limitation → handoff → profession impact

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** Capabilities doc + Build-QEN handoff findings (CV-RT-*) mapped into Software/Architecture/Cloud/DevOps with discipline-specific wording.  
**Why useful:** Keeps risk inventory, concise capability sheet, and profession narratives aligned without contradiction.  
**Caveat:** Handoff remains intelligence, not build authorization; profession docs must not “close” findings.

### P-019 — Place limitations by professional relevance

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed:** CV-RT-001 emphasized in Software/DevOps/Architecture; CV-RT-005 mainly Software tests; CV-RT-002 mainly DevOps/tooling — not identically pasted into all four.  
**Why useful:** Avoids noise; readers see what matters for their lens.  
**Caveat:** Cross-document audit still required so severity/IDs stay consistent.

### P-020 — Final passdown + Engine pack extraction

**Classification:** ENGINE-CANDIDATE PATTERN  
**Observed (ZEP-008):** CloudVision-specific `REPO_DOCUMENTATION_PASSDOWN.md` plus generic `repo-documentation-engine/` pack (engine + templates) published for future QEN consumption; docs branch pushed for remote preservation.  
**Why useful:** Separates product Current Truth from reusable methodology; prevents lessons remaining trapped in chat.  
**Caveat:** Engine patterns remain candidates until multi-repo recurrence elevates them.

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

### Representative extension (ZEP-006)

12. Select small diverse fixture set (multi-provider)  
13. Compare graphdata to expected JSON for objective correctness  
14. Spot-check HTML/PNG for domain terms  
15. Exercise engine flags / failure paths  
16. Publish Capabilities & Limitations + README discoverability  
17. Advance evidence levels only where justified  
18. Reconcile profession docs to Level 2/3 truth without fixing product defects (ZEP-007)  
19. Cross-audit capabilities sheet, handoff, and profession docs for consistency  

---

## Where Static Documentation Validation Was Insufficient

| Static claim | Runtime revelation |
|--------------|-------------------|
| Graphviz required | Install ≠ PATH discoverability on Windows |
| CLI errors on missing deps | Exit code may still be 0 (vs exit 1 for bad JSON/missing file) |
| Re-entry draw recipe works | Topology correct but source footer misleading |
| graphdata code-evidenced | Level 2 then Level 3 across fixtures |
| Package branded CloudVision | Runtime help still TerraVision |
| “Multi-cloud” in README | Azure/GCP runtime exists; parity still unproven |

---

## Patterns Explicitly Not Elevated

- “Python 3.14 always works” — single-host observation only  
- “478/485 tests is the product quality bar” — environment-dependent failures  
- “AWS bastion success implies Azure/GCP parity” — contradicted by evidence-level model  
- “Six fixtures imply production readiness” — still Foundation / Baseline  
- “OpenTofu install + `--engine tofu` on JSON = live tofu validated” — binary not invoked on replay path  
