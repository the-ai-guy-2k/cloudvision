# Repo Documentation Engine

**Audience:** Future repository-documentation QEN / AIW cycles  
**Status:** Extracted methodology — not a product-specific narrative  
**Source cycle:** CloudVision Zepline documentation (ACI-ZEP-001–008), informed by pattern capture  
**Classification rule:** Do not promote single-repo behavior into a universal rule without recurrence evidence

---

## 1. Engine purpose

The Repo Documentation Engine turns a software repository into **evidence-based professional documentation** that a technical reader can trust — without silently mixing:

- what the code contains  
- what the Operator intended  
- what actually ran  
- how broadly it was tested  
- what remains deferred vs broken  

It documents **Current Truth**. It does **not** implement product fixes (that is Build-QEN work).

---

## 2. Core operating chain

```
REPOSITORY INTAKE
→ CURRENT TRUTH DISCOVERY
→ OPERATOR INTENT VERIFICATION
→ PROFESSIONAL DISCIPLINE SELECTION
→ PROFESSIONAL DOCUMENTATION
→ STATIC DOCUMENTATION VALIDATION
→ RUNTIME ASSESSMENT (where justified)
→ REPRESENTATIVE CAPABILITY VALIDATION (where justified)
→ FUNCTIONAL RISK IDENTIFICATION
→ BUILD-QEN HANDOFF
→ DOCUMENTATION RECONCILIATION
→ STABILIZATION
→ PASSDOWN
→ ENGINE PATTERN EXTRACTION
```

### When to deepen validation

| Stage | Use when… | Skip / defer when… |
|-------|-----------|---------------------|
| Static profession docs | Repo + intent justify disciplines | No material evidence for a discipline |
| Runtime (Level 2) | Primary function claims must be behavioral, not only structural | Pure library with no executable surface; or Operator defers |
| Representative (Level 3) | Need breadth beyond one happy path | Single controlled demo is enough for Foundation docs |
| Operational (Level 4) | Real-environment / production claims are in scope | Foundation / baseline cycles (default: out of scope) |

**Never force every repository through every optional runtime stage.**

---

## 3. Truth model

| Truth source | Answers |
|--------------|---------|
| **REPOSITORY** | Implementation evidence (code, config, committed docs) |
| **OPERATOR** | Intended solution truth (why built; success definition; non-scope) |
| **RUNTIME ASSESSMENT** | Behavioral evidence (what executed under controlled conditions) |
| **REPRESENTATIVE ASSESSMENT** | Breadth evidence (meaningfully different scenarios) |
| **OPERATIONAL ASSESSMENT** | Real-environment evidence |

These truths may **align or differ**. Never silently collapse them into one claim.

---

## 4. Evidence levels

| Level | Name | Meaning |
|-------|------|---------|
| **1** | Repository-evidenced | Source/config/docs demonstrate implementation |
| **2** | Runtime-validated | Executed; expected behavior demonstrated under controlled conditions |
| **3** | Representative-input validated | Demonstrated across meaningfully different scenarios |
| **4** | Operationally validated | Evidence from intended operational environment |

### Advancement rules

1. A claim moves upward **only when evidence earns it**.  
2. Successful command exit ≠ functional correctness.  
3. One fixture ≠ universal compatibility.  
4. Multi-provider success ≠ provider parity.  
5. Marketing README claims ≠ validated capability.  
6. Level 4 is never implied by Level 2/3 alone.

---

## 5. Professional discipline rule

**Do not use a universal profession list.**

```
REPOSITORY EVIDENCE
+ VERIFIED SOLUTION INTENT
→ JUSTIFIED PROFESSIONAL DISCIPLINES
```

Create profession docs only where they materially explain how the solution came into existence or operates.

Example (CloudVision cycle — illustrative only): Software Engineering, Solution Architecture, Cloud/Infrastructure Engineering, DevOps Engineering were justified; standalone QA/Security/PM docs were deferred.

---

## 6. Capability / limitation pattern

Maintain a concise entry document:

`PROJECT_DOCUMENTATION/CAPABILITIES_AND_LIMITATIONS.md`

It should answer:

1. What can this product version actually do?  
2. What has been validated (at which evidence level)?  
3. What are current limitations / risks?  
4. What remains unvalidated?  
5. What is **deferred scope** rather than broken?

Keep profession papers for depth; keep this file for discoverable truth.

**Pattern status:** ENGINE CANDIDATE (observed + repeated within CloudVision cycle).

---

## 7. README discoverability pattern

Professional documentation must be **findable** without knowing Zepline/Nebula process jargon.

Recommended root README additions (additive, not a full rewrite):

- Notice that validated professional documentation exists  
- Table of Contents for major README sections  
- Links to `PROJECT_DOCUMENTATION/`  
- Link to `CAPABILITIES_AND_LIMITATIONS.md`  
- Links to profession docs and reports  
- Optional: link to repository passdown  

**Pattern status:** OBSERVED / ENGINE CANDIDATE.

---

## 8. Runtime-assessment pattern

Reusable principles:

1. Validate the **exact documented source tip**  
2. Isolate validation from dirty working trees (e.g. clean worktree)  
3. Record environment (OS, language, tooling versions, PATH)  
4. Execute the **real product** (no mock substitutes for primary claims)  
5. Inspect outputs — not only exit codes  
6. Separate **execution success** from **functional correctness**  
7. Preserve failures as evidence; do not patch product during documentation validation  
8. Classify untested paths honestly  
9. Do not generalize one fixture into universal compatibility  

**Pattern status:** ENGINE CANDIDATE (several sub-patterns repeated within cycle).

---

## 9. Representative-assessment pattern (Level 3)

1. Choose scenarios that differ **materially** (not clones of one path)  
2. Prefer objective expected-output checks when fixtures provide them  
3. Assess providers **separately**  
4. Multi-provider success ≠ parity  
5. Bounded samples strengthen claims without pretending to certify exhaustive compatibility  

**Pattern status:** ENGINE CANDIDATE.

---

## 10. Functional-risk & Build-QEN boundary

| Role | Responsibility |
|------|----------------|
| **Documentation QEN** | Discover → reproduce → classify → document → hand off |
| **Build QEN** | Verify → govern → plan → implement → validate |

The Engine may discover implementation defects. It does **not** automatically become the Build QEN. Handoffs are **engineering intelligence**, not build authorization.

---

## 11. Documentation stability

```
DOCUMENTATION STABILITY ≠ DOCUMENTATION NEVER CHANGES

DOCUMENTATION STABILITY = MAINTAINABLE CURRENT TRUTH
```

When the product advances beyond the documented tip:

```
CONSUME CHANGES
→ IDENTIFY DOCUMENTATION DRIFT
→ DETERMINE AFFECTED CLAIMS
→ UPDATE DOCUMENTATION
→ VALIDATE
→ RECONCILE EVIDENCE
→ STABILIZE CURRENT TRUTH
```

---

## 12. Pattern classification legend

| Class | Meaning |
|-------|---------|
| **OBSERVED** | Seen once in a cycle; useful but not universal |
| **REPEATED** | Recurred within or across cycles; stronger candidate |
| **ENGINE CANDIDATE** | Suitable for reuse with caveats; not yet multi-repo certified |
| **VALIDATED ENGINE PATTERN** | Recurrence across repositories/cycles supports treating as Engine rule |

CloudVision-only evidence remains conservative (**OBSERVED / REPEATED / ENGINE CANDIDATE**). Do not mark **VALIDATED ENGINE PATTERN** without multi-repo recurrence.

---

## 13. Companion templates

| Template | Path |
|----------|------|
| Current Truth discovery | [REPO_CURRENT_TRUTH_TEMPLATE.md](REPO_CURRENT_TRUTH_TEMPLATE.md) |
| Runtime validation | [RUNTIME_VALIDATION_TEMPLATE.md](RUNTIME_VALIDATION_TEMPLATE.md) |
| Build-QEN risk handoff | [BUILD_QEN_FUNCTIONAL_RISK_HANDOFF_TEMPLATE.md](BUILD_QEN_FUNCTIONAL_RISK_HANDOFF_TEMPLATE.md) |

---

## 14. Suggested artifact layout (future repos)

```
PROJECT_DOCUMENTATION/
  CAPABILITIES_AND_LIMITATIONS.md
  REPO_DOCUMENTATION_PASSDOWN.md
  professions/<discipline>/...
  reports/
    REPO_CURRENT_TRUTH_DISCOVERY.md
    VERIFIED_SOLUTION_INTENT.md
    FUNCTIONAL_RUNTIME_VALIDATION.md   (if Level 2 performed)
    REPRESENTATIVE_CAPABILITY_VALIDATION.md  (if Level 3 performed)
    BUILD_QEN_FUNCTIONAL_RISK_HANDOFF.md
    REPO_DOC_ENGINE_PATTERN_CAPTURE.md
  repo-documentation-engine/           (optional: copy or link Engine pack)
```

---

## 15. Non-goals of the Engine

- Fixing product defects  
- Claiming production readiness without Level 4 evidence  
- Inflating provider parity or exhaustive compatibility  
- Requiring every optional validation stage on every repository  
- Substituting process jargon for discoverable engineering docs  
