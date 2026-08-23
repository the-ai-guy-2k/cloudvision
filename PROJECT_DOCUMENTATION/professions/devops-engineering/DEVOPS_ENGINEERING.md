# CloudVision — DevOps Engineering

**ACI:** ACI-ZEP-003 (authored) / **reconciled ACI-ZEP-007**  
**Baseline:** `origin/main` @ `b3261a7` (product tip unchanged)  
**Maturity:** Foundation / Baseline  
**Primary function status:** **FUNCTIONAL WITH LIMITATIONS**  
**Governing artifacts:** discovery, intent, runtime (ZEP-005), representative (ZEP-006), capabilities, Build-QEN handoff

## Classification legend

| Tag | Meaning |
|-----|---------|
| **LEVEL 1** | Repository-evidenced |
| **LEVEL 2** | Runtime-validated (local validation execution) |
| **LEVEL 3** | Representative-input validated |
| **LEVEL 4** | Operationally validated — **not established** |
| **CONFIGURATION PRESENT** | Workflow/Docker/config exists |
| **EXECUTION VERIFIED** | Demonstrated run success |
| **NOT ESTABLISHED / DEFERRED** | Not evidenced |

## Remote-only scope

DevOps material for `origin/main` @ `b3261a7` only. Uncommitted local evolution excluded.

## Configuration vs execution

| Class | Meaning |
|-------|---------|
| **LOCAL VALIDATION EXECUTION** | CAE/Zepline isolated worktree runs (ZEP-005/006) — **not** remote CI proof |
| **REMOTE CI / PUBLISH EXECUTION** | GitHub Actions / PyPI / Docker Hub for CloudVision remote — **not established** |

Presence of workflows ≠ successful CloudVision remote CI or publish.

---

## Repository structure

| Area | Contents |
|------|----------|
| Application | `terravision/`, `modules/`, `resource_classes/` |
| Tests | `tests/` |
| Docs | `docs/`, `mkdocs.yml`, `PROJECT_DOCUMENTATION/` |
| Packaging | `pyproject.toml`, `poetry.lock` |
| Container | `Dockerfile`, entrypoint |
| CI/CD | `.github/workflows/` |

**Git:** Single product commit on remote (`b3261a7`). Documentation branch advances docs only.

**TerraVision provenance:** Inherited CI/Docker/publish patterns (e.g. `patrickchugh/terravision` tags, upstream badges).

---

## Local validation environment (ZEP-005/006)

| Item | Evidence |
|------|----------|
| Technique | Isolated git worktree at `b3261a7` (`C:\cv_b3261a7`) — dirty CAE tree protected |
| Install | `python -m venv .venv` + `pip install -e .` → **EXECUTION VERIFIED** |
| Python | 3.14.3 |
| Terraform | 1.15.5 |
| OpenTofu | 1.12.5 (ZEP-006 env setup) — `--engine tofu` preflight/replay **Level 2** |
| Terragrunt | Not installed in validation env — TG remains Level 1 |
| Graphviz | 15.0.0 installed under Program Files; **not on default Windows PATH** until session PATH augmented (**CV-RT-002**) |

---

## Dependency and package management

Poetry + PEP 621; package `terravision` 0.43.0; script `terravision`. Editable install verified locally (Level 2). No separate CloudVision-named package at baseline.

---

## Docker

**CONFIGURATION PRESENT** — Alpine image, Graphviz, Terraform, pip install, non-root user.

**NOT ESTABLISHED:** CloudVision-specific Docker Hub publish or production deployment.

---

## GitHub Actions workflows

### lint-and-test.yml — CONFIGURATION PRESENT

Poetry, Graphviz, Terraform, Terragrunt, black check, pytest. AWS OIDC to upstream-style role.

**NOT ESTABLISHED:** Green CI on `the-ai-guy-2k/cloudvision`.

### publish-to-pypi.yml / publish-to-dockerhub.yml — CONFIGURATION PRESENT

Tag-triggered; Docker tags still `patrickchugh/terravision`.

**NOT ESTABLISHED:** CloudVision remote publish execution.

### docs.yml — CONFIGURATION PRESENT; CloudVision docs deploy **NOT ESTABLISHED**.

---

## Validation mechanics

| Mechanism | Status |
|-----------|--------|
| Isolated-worktree CLI validation | **EXECUTION VERIFIED** (ZEP-005/006) |
| Representative multi-provider runs | **EXECUTION VERIFIED** (Level 3 product claims elsewhere) |
| Local pytest (non-integration) | **478 passed / 7 failed**; integration suite **not run** |
| pre-commit / CI pytest / black | **CONFIGURATION PRESENT** |
| CloudVision remote CI | **NOT ESTABLISHED** |

### Failure / automation concern (**CV-RT-001**)

Missing Graphviz on PATH: ERROR printed, process exit code **0**. Missing file / invalid JSON: exit **1**. Local automation must not treat exit 0 as success when ERROR appears.

---

## Build and release flow

Inherited tag → Poetry build → PyPI / Docker Hub pattern.

At CloudVision baseline: no release tags evidenced; version 0.43.0; no CloudVision-specific publish verification.

---

## Local execution requirements

| Requirement | Purpose | Validation note |
|-------------|---------|-----------------|
| Python 3.11+ | Runtime | 3.14.3 verified |
| Terraform 1.x | Live analysis | Present; live plan Level 1 |
| OpenTofu (optional) | `--engine tofu` | Level 2 replay/preflight |
| Graphviz on PATH | Diagrams | Critical; CV-RT-002 |
| Git | Remote sources | Present |
| Terragrunt | TG layouts | Required if using TG; not in ZEP-006 env |

---

## Nix and devcontainer

**CONFIGURATION PRESENT.** Not established as validated CloudVision bootstrap paths.

---

## DevOps boundaries and evidence limits

| Present in repo | Not verified for CloudVision remote |
|-----------------|-------------------------------------|
| CI/publish workflow definitions | Green CI / actual publishes |
| Docker build spec | Production container deployment |
| Upstream badges | Accurate CloudVision fork status |
| Local validation evidence | Substitutes for remote CI proof — **no** |

---

## Deferred professional concerns

QA/Platform/Ops/Security/PM not standalone. Testing: local suite partial; remote CI unverified. No service SLOs — CLI tool only.

---

## Maturity statement

**Foundation / Baseline** DevOps posture: inherited packaging/CI **configuration** plus **local** validation execution (install, CLI, representative runs, partial pytest). Not PE-complete, not production deployment evidenced, not PAPEV-complete. Level 4 not established.
