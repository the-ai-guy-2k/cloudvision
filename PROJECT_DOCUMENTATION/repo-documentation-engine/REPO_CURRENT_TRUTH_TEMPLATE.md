# Template — Repository Current Truth Discovery

**Purpose:** Generic structure for documenting what a repository actually contains at an authoritative tip.  
**Engine stage:** CURRENT TRUTH DISCOVERY  
**Fill with evidence tags:** REPOSITORY-EVIDENCED / INTERPRETATION / OPERATOR VERIFY / WORKING-TREE-ONLY (if applicable)

---

## 1. Repository Identification

| Field | Value | Evidence tag |
|-------|-------|--------------|
| Project / folder name | | |
| Repository root | | |
| Remote URL(s) | | |
| Authoritative branch | | |
| Authoritative commit / tip | | |
| Commit subject / date | | |
| Documentation branch (if any) | | |

---

## 2. Repository State

| Check | Finding |
|-------|---------|
| Local tip vs remote tip | |
| Working tree clean? | |
| Uncommitted / divergent work | |
| Branches observed | |
| Commit count / history notes | |

**Critical:** If dirty local work exists, classify whether it is **inside** or **outside** the documentation baseline.

---

## 3. Repository-Evidenced Purpose

Stated purpose from committed README / docs / package metadata:

-  
-  

Unresolved intent (for Operator verification):

-  

---

## 4. Solution Summary

What the repository implements **at the authoritative tip** (1–2 paragraphs). Separate:

- Implemented capabilities  
- Named but unimplemented targets  

---

## 5. Repository Structure

Top-level layout and major directories/packages.

---

## 6. Architecture

Observed layering / component relationships (diagram optional).

---

## 7. Technology Stack

| Layer | Technology | Evidence |
|-------|------------|----------|
| Language / runtime | | |
| Frameworks | | |
| Data / storage | | |
| Build / package | | |
| Other | | |

---

## 8. Major Components

| Component | Path | Role |
|-----------|------|------|
| | | |

---

## 9. Data / Storage

Persistence, schemas, files, caches — as evidenced.

---

## 10. Algorithms / Intelligence

Non-trivial processing, ML/LLM, scoring, enrichment — as evidenced.

---

## 11. Interfaces

CLI / API / UI / events / library entrypoints.

---

## 12. Testing

Test layout, frameworks, fixtures, known gaps.

---

## 13. CI/CD

Workflows present vs execution verified (do not conflate).

---

## 14. Containerization

Docker/Compose/K8s manifests — configuration vs verified publish/run.

---

## 15. Deployment / Release

Release tags, publish configs, environments — evidence only.

---

## 16. Infrastructure / Cloud

IaC, cloud SDKs, provider support — with parity caveats.

---

## 17. Security

Auth, secrets handling, threat-relevant notes — evidenced only; no speculative audit claims.

---

## 18. Existing Governance

Licenses, CODEOWNERS, contributing guides, prior PE/PA docs if present.

---

## 19. Known Risks

Repository-evident risks (not invented). Separate later runtime findings if not yet assessed.

---

## 20. Explicit Non-Scope

What this tip does **not** include (deferred vs absent).

---

## 21. Professional Disciplines Evidenced

List candidate disciplines justified by repository evidence + (later) Operator intent. Do not invent a universal list.

---

## 22. Operator Verification Required

Questions that repository evidence cannot close (intent, users, success definition, maturity labeling, etc.).

---

## 23. Current Truth Summary

| Topic | Statement | Evidence level (if known) |
|-------|-----------|---------------------------|
| Purpose | | |
| Maturity | | |
| Primary function | | |
| Major gaps | | |

---

## 24. Baseline statement

Explicitly record the authoritative tip used for this discovery and whether local uncommitted work was excluded.
