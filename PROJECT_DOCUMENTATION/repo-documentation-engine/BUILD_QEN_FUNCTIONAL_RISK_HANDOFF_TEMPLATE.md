# Template — Build QEN Functional Risk Handoff

**Purpose:** Engineering-intelligence handoff from Documentation QEN to Build QEN.  
**This is NOT build authorization.**  
**Build QEN must establish its own Current Truth and re-verify findings before implementation.**

---

## Header

| Field | Value |
|-------|-------|
| Project | |
| Product baseline tip | |
| Documentation cycle / ACI | |
| From (QEN/AIW) | |
| To | Build QEN |
| Primary function status | FUNCTIONAL / FUNCTIONAL WITH LIMITATIONS / MATERIALLY IMPAIRED / BLOCKED |
| Validation workspace | |

---

## Finding record (repeat per finding)

### FINDING ID:

**TITLE:**  
**SEVERITY:** BLOCKER | HIGH | MEDIUM | LOW | INFORMATIONAL  
**CONFIDENCE:** CONFIRMED | EVIDENCED | POTENTIAL  
**PRIORITY:** P0 | P1 | P2 | P3 | INFORMATIONAL  

**AFFECTED PRIMARY FUNCTION:**  

**EVIDENCE:**  

**REPRODUCTION:**  

**EXPECTED BEHAVIOR:**  

**OBSERVED BEHAVIOR:**  

**FUNCTIONAL IMPACT:**  

**AFFECTED COMPONENTS:**  

**AFFECTED INPUT / TOOLING:**  

**KNOWN WORKAROUND:**  

**SCOPE BOUNDARY:** (existing capability vs deferred feature absence)  

**BUILD-QEN INVESTIGATION REQUIRED:** YES | NO  

**DOCUMENTATION IMPACT:** NONE | QUALIFY | ADVANCE | DOWNGRADE | REMOVE | ADD VALIDATED LIMITATION  

---

## Priority definitions

| Priority | Meaning |
|----------|---------|
| **P0** | Primary function blocked |
| **P1** | Serious threat to primary function or correctness |
| **P2** | Material limitation on important path |
| **P3** | Hardening / improvement |
| **INFORMATIONAL** | Awareness without demonstrated impairment |

---

## Non-blocking limitations

List deferred features and intentional non-scope that must **not** be treated as defects solely due to absence.

---

## Untested risk areas

Paths not exercised that remain plausible risks.

---

## Build QEN priority order

Ordered table of finding IDs.

---

## Boundary reminder

Documentation QEN: discover → reproduce → classify → document → hand off.  
Build QEN: verify → govern → plan → implement → validate.  
Do not implement fixes inside the documentation cycle unless separately authorized as a Build mission.
