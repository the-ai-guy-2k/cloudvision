# CloudVision — DevOps Engineering

**ACI:** ACI-ZEP-003  
**Baseline:** `origin/main` @ `b3261a7`  
**Maturity:** Foundation / Baseline  
**Governing artifacts:** `REPO_CURRENT_TRUTH_DISCOVERY.md`, `VERIFIED_SOLUTION_INTENT.md`

## Classification legend

| Tag | Meaning |
|-----|---------|
| **REPOSITORY-EVIDENCED** | Committed at `b3261a7` |
| **ACCEPTED OPERATOR INTENT** | Authorized in ACI-ZEP-002 |
| **CONFIGURATION PRESENT** | Workflow/Docker/config files exist in repo |
| **EXECUTION VERIFIED** | Demonstrated run success in CloudVision remote evidence |
| **NOT ESTABLISHED / DEFERRED** | Not evidenced |

## Remote-only scope

DevOps material described here reflects `origin/main` @ `b3261a7` only. Uncommitted local evolution is excluded.

## Configuration vs execution

Presence of workflow, Docker, or publish configuration **does not** prove successful CI runs, PyPI publication, Docker Hub publication, or CloudVision-specific release execution on the CloudVision remote. Distinguish **CONFIGURATION PRESENT** from **EXECUTION VERIFIED** throughout.

---

## Repository structure

**REPOSITORY-EVIDENCED** at `b3261a7`:

| Area | Contents |
|------|----------|
| Application | `terravision/`, `modules/`, `resource_classes/` |
| Tests | `tests/` (unit + integration + fixtures) |
| Docs | `docs/`, `mkdocs.yml` |
| Packaging | `pyproject.toml`, `poetry.lock`, `requirements.txt` |
| Container | `Dockerfile`, `docker-entrypoint.sh`, `.dockerignore` |
| CI/CD | `.github/workflows/` |
| Dev environment | `.devcontainer/`, `flake.nix`, `.pre-commit-config.yaml` |
| Project docs | `docs/project_reentry.md` (bootstrap validation notes) |

**Git state:** Single commit on CloudVision remote (`b3261a7`); GitHub remote connected per re-entry doc.

**TerraVision provenance:** Workflows, Docker patterns, and publish targets largely inherit upstream TerraVision engineering (e.g., Docker Hub namespace `patrickchugh/terravision`, upstream badge URLs in README). Not necessarily redesigned for CloudVision.

---

## Dependency and package management

**REPOSITORY-EVIDENCED:**

- **Poetry** — primary dependency lock (`poetry.lock`); build backend `poetry-core`
- **PEP 621** `[project]` section in `pyproject.toml`
- Package name: `terravision` 0.43.0
- Console script: `terravision = terravision.terravision:main`
- Test group: `pytest`, `black`, `isort`
- Dev group: `pre-commit`

**Local install path (re-entry doc):**

```bash
python -m venv .venv
pip install -e .
```

**REASONABLE INTERPRETATION:** Editable install exposes CLI for local validation; no separate CloudVision-named package at baseline.

---

## Docker

**CONFIGURATION PRESENT** — `Dockerfile`:

- Base: Alpine 3.23
- Installs: Python, Graphviz dev headers, Git, Terraform (latest from HashiCorp releases), pip package install
- Non-root `terravision` user; workdir `/project`
- Entrypoint: `docker-entrypoint.sh`
- Includes `tfenv` clone for Terraform version management

**NOT ESTABLISHED / DEFERRED:** CloudVision-specific Docker Hub publish execution, image pull counts, or production container deployment.

---

## GitHub Actions workflows

### lint-and-test.yml

**CONFIGURATION PRESENT:**

- Triggers: push/PR to `main`, workflow_dispatch
- Python 3.14, Poetry 1.7.1, cached venv
- Installs Graphviz, Terraform, Terragrunt
- AWS OIDC credentials configured (`role-to-assume` for upstream account)
- Runs `black --check` on `modules/`
- Runs `pytest tests -v` via Poetry

**EXECUTION VERIFIED:** Re-entry doc records local validation of CLI commands. **NOT ESTABLISHED:** Successful GitHub Actions run on `the-ai-guy-2k/cloudvision` remote (workflows inherited; CloudVision remote has one commit; badge URLs still point to upstream TerraVision repo).

### publish-to-pypi.yml

**CONFIGURATION PRESENT:**

- Trigger: version tags `v*.*.*`
- Poetry build + `pypa/gh-action-pypi-publish` (OIDC trusted publishing)

**NOT ESTABLISHED / DEFERRED:** CloudVision-specific PyPI publish execution or package name change from `terravision`.

### publish-to-dockerhub.yml

**CONFIGURATION PRESENT:**

- Trigger: version tags `v*.*.*`
- Multi-platform build (amd64/arm64)
- Tags: `patrickchugh/terravision:latest` and version tag

**NOT ESTABLISHED / DEFERRED:** CloudVision-branded Docker publish or verified push from CloudVision remote.

### docs.yml

**CONFIGURATION PRESENT:** MkDocs site deployment workflow exists.

**NOT ESTABLISHED:** CloudVision-specific docs site URL or deployment verification.

---

## Documentation tooling

**REPOSITORY-EVIDENCED:**

- `mkdocs.yml` + `docs/` content (installation, usage, developer guide, CI/CD integration, troubleshooting)
- `.github/workflows/docs.yml` for site publish
- README links to upstream TerraVision documentation site and badges

**REASONABLE INTERPRETATION:** MkDocs pipeline inherited; CloudVision branding in README/docs at baseline is partial relative to upstream doc site references.

---

## Validation mechanics

| Mechanism | Status |
|-----------|--------|
| Local CLI validation | **EXECUTION VERIFIED** (re-entry: `--help`, `visualise`, `draw`) |
| pytest suite in repo | **CONFIGURATION PRESENT** (extensive tests committed) |
| pre-commit hooks | **CONFIGURATION PRESENT** (`.pre-commit-config.yaml`) |
| CI pytest run | **CONFIGURATION PRESENT** (workflow defined; CloudVision remote run not verified) |
| black formatting gate | **CONFIGURATION PRESENT** |

---

## Build and release flow

**CONFIGURATION PRESENT** release path (inherited pattern):

1. Tag `v*.*.*` on repository
2. PyPI workflow: `poetry build` → publish
3. Docker workflow: buildx → push to Docker Hub

**At CloudVision baseline:**

- No release tags on CloudVision remote evidenced (single bootstrap commit)
- No CloudVision-specific release notes beyond inherited `RELEASE_NOTES.md`
- Version remains 0.43.0 (TerraVision lineage)

---

## Local execution requirements

**REPOSITORY-EVIDENCED** (re-entry + README):

| Requirement | Purpose |
|-------------|---------|
| Python 3.11+ | Runtime |
| Terraform 1.x | Live IaC analysis |
| Graphviz (`dot`) | Diagram rendering |
| Git | Remote source clone |
| Optional AWS/Ollama | AI annotation backends |

Terragrunt required when analyzing Terragrunt layouts (CI installs Terragrunt for tests).

---

## Nix and devcontainer

**CONFIGURATION PRESENT:**

- `flake.nix` / `flake.lock` — reproducible dev environment option
- `.devcontainer/devcontainer.json` — VS Code remote container config

**NOT ESTABLISHED:** Routine use or validation of these paths for CloudVision bootstrap.

---

## DevOps boundaries and evidence limits

| Present in repo | Not verified for CloudVision remote |
|-----------------|-------------------------------------|
| CI workflow definitions | Green CI on CloudVision GitHub |
| Publish workflows | Actual PyPI/Docker releases from CloudVision repo |
| Docker image build spec | Production container deployment |
| Upstream CI badges in README | Accurate status for CloudVision fork |
| AWS OIDC in test workflow | CloudVision-owned AWS account usage |

---

## Deferred professional concerns

Per ACI-ZEP-003, standalone docs not created for QA, Platform Engineering, Operations, Security, or Product Management. Relevant items incorporated here:

- **Testing:** pytest suite present; CI config present; CloudVision CI execution not verified
- **Security:** client-side processing model; no separate security audit at baseline
- **Operations:** no service SLOs, monitoring, or on-call model — CLI tool only

---

## Maturity statement

DevOps posture at `b3261a7` is **Foundation / Baseline** — inherited TerraVision packaging, container, and CI/CD **configuration** with local validation documented. Not PE-complete, not production deployment evidenced, and not PAPEV-complete. CloudVision remote is a bootstrapped repository; release automation exists as config, not as verified CloudVision execution history.
