# Template — Functional Runtime Validation

**Purpose:** Record Level 2 (and supporting) behavioral evidence for a product tip.  
**Engine stage:** RUNTIME ASSESSMENT  
**Rule:** Do not modify product code to obtain PASS. Failures are evidence.

---

## 1. Baseline

| Field | Value |
|-------|-------|
| Repository | |
| Authoritative tip | |
| Validation workspace / isolation method | |
| Dirty working tree handled how? | |
| Documentation branch / HEAD at start | |

---

## 2. Environment

| Item | Value |
|------|-------|
| OS | |
| Language / runtime version | |
| Package install method | |
| Required tools + versions | |
| PATH / discoverability notes | |
| Product code modified? | **No** (required) |

---

## 3. Bootstrap

| Step | Result |
|------|--------|
| Obtain exact tip | |
| Install / build | |
| Entrypoint available | |

---

## 4. CLI / Application Startup

| Check | Result | Classification |
|-------|--------|----------------|
| Version / health | | RUNTIME VALIDATED / … |
| Help / commands | | |
| Preflight / dependency checks | | |

---

## 5. Inputs

| Input ID | Description | Why selected | Expected relationships (if known) |
|----------|-------------|--------------|-----------------------------------|
| | | | |

State: no provisioning / no destructive apply (if applicable).

---

## 6. Execution

For each primary command/path:

| Field | Value |
|-------|-------|
| Command | |
| Input | |
| Exit code | |
| Artifacts produced | |
| Size / non-empty | |
| Warnings / errors | |

---

## 7. Output Inspection

Describe actual inspection (opened HTML, viewed image, parsed JSON, compared to expected fixture, etc.).

---

## 8. Functional Correctness

| Capability | Execution success | Functional correctness class |
|------------|-------------------|------------------------------|
| | Yes/No | CORRECT FOR VALIDATED FIXTURE / CORRECT WITH LIMITATIONS / PARTIALLY CORRECT / MATERIALLY INCORRECT / UNABLE TO DETERMINE |

Remember: exit 0 ≠ correct behavior.

---

## 9. Tests

| Field | Value |
|-------|-------|
| Command | |
| Discovered | |
| Passed | |
| Failed | |
| Skipped | |
| Environment blockers | |
| Integration / e2e run? | |

Do not modify tests to manufacture PASS.

---

## 10. Evidence-Level Classification

| Capability | Level | Notes |
|------------|-------|-------|
| | 1/2/3/4 | |

---

## 11. Risks / Findings

Link to Build-QEN handoff IDs. Severity × confidence. Scope-vs-defect control for deferred features.

---

## 12. Limitations

Validated limitations of this assessment (host, PATH, missing tools, single fixture family, etc.).

---

## 13. Untested Areas

Honest list of important unexercised paths.

---

## 14. Documentation Impact (deferred apply)

| Claim | Suggested effect |
|-------|------------------|
| | NONE / QUALIFY / ADVANCE / DOWNGRADE / REMOVE / ADD VALIDATED LIMITATION |

---

## 15. Recommended Next Assessment

Level 3 representative? Level 4 operational? Build-QEN only? Stop?
