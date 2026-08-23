# CloudVision — Repository Current Truth Discovery

**ACI:** ACI-ZEP-001  
**QEN:** Zepline  
**AIW:** CAE  
**Discovery date:** 2026-08-22  
**Documentation branch:** `docs/repo-current-truth`

## Truth classification legend

| Tag | Meaning |
|-----|---------|
| **[REPO]** | Evidenced in Git commit(s) on the identified remote/HEAD |
| **[WT]** | Present in CAE working tree but **not** committed / not on remote |
| **[INTERP]** | Reasonable technical interpretation of repository evidence |
| **[VERIFY]** | Operator verification required — repository cannot close intent |

---

## 1. Repository Identification

| Field | Value | Class |
|-------|-------|-------|
| CAE project / workspace folder | `C:\Users\tim\Documents\business_related\The_AI_Guy\nebula\devops_toolkit_bootstrap\cloudvision` | **[REPO]** (filesystem + `git rev-parse`) |
| Repository root | Same path (`git rev-parse --show-toplevel`) | **[REPO]** |
| Git remote (`origin`) | `https://github.com/the-ai-guy-2k/cloudvision.git` | **[REPO]** |
| Current branch at discovery start | `main` | **[REPO]** |
| Documentation branch (this ACI) | `docs/repo-current-truth` (created from `main` @ `b3261a7`) | **[REPO]** |
| Remote branches observed | `origin/main` (HEAD), `origin/gh-pages` (seen after fetch) | **[REPO]** |
| Current HEAD (commit) | `b3261a7bf22629846caf0b50e45cde0d99220f2b` | **[REPO]** |
| HEAD subject | `ACI-001 CloudVision Bootstrap Complete` | **[REPO]** |
| HEAD author / date | `the-ai-guy-2k` / `2026-06-14 04:36:50 -0400` | **[REPO]** |

**Authoritative repository:** Yes — local Git repo with configured remote matching GitHub URL above.

---

## 2. Local / Remote Repository State

| Check | Finding | Class |
|-------|---------|-------|
| `main` vs `origin/main` | Same commit `b3261a7` — branch tip synchronized | **[REPO]** |
| Working tree clean? | **No** — modified + untracked files present | **[REPO]** |
| Remote-only commits ahead/behind tip | Tip synchronized; **local uncommitted work is not on remote** | **[REPO]** |
| Commit count on `main` | **1** commit | **[REPO]** |

### Working-tree divergence (critical)

**[REPO]** evidence: `git status` shows uncommitted changes relative to `b3261a7`, including (non-exhaustive):

- **Modified:** `.gitignore`, `README.md`, `docs/project_reentry.md`, `pyproject.toml`, `terravision/terravision.py`
- **Untracked:** `modules/report_generator.py`, `tests/test_report_generator.py`, multiple `docs/*` ACI/PE/PAPE docs, `sample_reports/`, `reports/`, `reports.zip`

**[INTERP]** The CAE workspace contains a substantially richer product surface than what is published on `origin/main`. Remote Current Truth ≠ local disk Current Truth.

---

## 3. Repository-Evidenced Purpose

**[REPO]** From committed `README.md` and `docs/project_reentry.md` at `b3261a7`:

- Project name: **CloudVision**
- Stated intent: **Convert Infrastructure-as-Code into operational understanding**
- Target outputs listed in re-entry: Infrastructure Diagram, Resource Inventory, Operator Report, Manager Report
- Stated lineage: PAPEV foundation project built on TerraVision; `terravision` CLI preserved

**[REPO]** Committed `pyproject.toml`: package name remains **`terravision`** version **`0.43.0`**; description string is CloudVision-branded.

**[VERIFY]** Whether CloudVision is intended as a distinct product, rebrand, fork, or wrapper is not closed by repo naming alone (package still `terravision`).

---

## 4. Current Solution Summary

### Committed on remote (`b3261a7`) — authoritative published truth

**[REPO]** CloudVision at remote HEAD is a **Python CLI application** (installable as `terravision`) that:

1. Ingests Terraform / Terragrunt sources (or plan/graph/JSON replay inputs)
2. Builds an enriched internal `tfdata` graph
3. Emits architecture diagrams (`draw`), interactive HTML (`visualise`), and topology JSON (`graphdata`)

**[REPO]** Operator Report / Manager Report / unified report bundle are **named as targets** in committed re-entry docs, but **no `report` CLI command** exists in committed `terravision/terravision.py`.

### Working tree only — not remote truth

**[WT]** Local uncommitted code/docs introduce:

- `report` CLI command and `modules/report_generator.py`
- `cloudvision` console-script alias in `pyproject.toml`
- Operator PE/PAPE documentation suite and `sample_reports/`

These are **workspace-evidenced**, not **remote-repository-evidenced**, until committed and pushed.

---

## 5. Architecture Observed

**[REPO]** Layering visible in committed tree:

```
CLI (terravision/terravision.py)
  → compile_tfdata() pipeline
      → tfwrapper / tgwrapper (Terraform/Terragrunt execution)
      → fileparser / interpreter / plan_resolver
      → provider_detector / resource_handlers_*
      → graphmaker / annotations / optional llm
  → renderers: drawing, drawio_emitter, html_renderer
  → resource_classes/* (diagram node/icon DSL)
```

**[INTERP]** Shared compile pipeline + multiple renderers; no separate web service or database layer evidenced in committed tree.

---

## 6. Technology Stack

| Layer | Evidence | Class |
|-------|----------|-------|
| Language | Python `>=3.11` (`pyproject.toml`) | **[REPO]** |
| Packaging | Poetry / PEP 621; package name `terravision` 0.43.0 | **[REPO]** |
| CLI | Click | **[REPO]** |
| HCL | `python-hcl2`, local `hcl2/` grammar | **[REPO]** |
| Diagrams | Graphviz (`graphviz` Python + `dot`/`gvpr` tooling) | **[REPO]** |
| Cloud SDKs | `boto3` (AI/Bedrock path); provider icons for AWS/Azure/GCP | **[REPO]** |
| Optional AI | `ollama`, REST API env vars (docs + `modules/llm.py`) | **[REPO]** |
| Container | `Dockerfile` (Alpine, installs Terraform + package) | **[REPO]** |
| Nix | `flake.nix` / `flake.lock` present | **[REPO]** |
| Docs site | MkDocs (`mkdocs.yml`) + `.github/workflows/docs.yml` | **[REPO]** |

---

## 7. Major Components

| Component | Path | Role | Class |
|-----------|------|------|-------|
| CLI entry | `terravision/terravision.py` | Commands, compile orchestration | **[REPO]** |
| Terraform wrapper | `modules/tfwrapper.py` | init/plan/graph / planfile ingest | **[REPO]** |
| Terragrunt wrapper | `modules/tgwrapper.py` | TG single/multi-module | **[REPO]** |
| HCL parse | `modules/fileparser.py` | Source discovery + parse | **[REPO]** |
| Graph enrichment | `modules/graphmaker.py`, `resource_handlers*.py` | Topology enrichment | **[REPO]** |
| Provider detect | `modules/provider_detector.py` | aws / azure / gcp | **[REPO]** |
| Drawing | `modules/drawing.py`, `drawio_emitter.py`, `xdot_parser.py` | Static/draw.io diagrams | **[REPO]** |
| HTML UI | `modules/html_renderer.py`, `modules/templates/` | Interactive HTML | **[REPO]** |
| Annotations / AI | `modules/annotations.py`, `modules/llm.py` | YAML + optional LLM | **[REPO]** |
| Icon classes | `resource_classes/{aws,azure,gcp,generic,onprem}` | Visual nodes | **[REPO]** |
| Report generator | `modules/report_generator.py` | Report bundle | **[WT]** only |
| Tests | `tests/` (unit + integration fixtures) | Validation | **[REPO]** (+ **[WT]** report tests) |

---

## 8. Input / Processing / Output Flow

**[REPO]** Flow evidenced by CLI + modules:

1. **Input:** `--source` (dir / Git URL / `.json`), optional `--planfile` + `--graphfile`, `--varfile`, `--workspace`, `--annotate`, `--ai-annotate`, `--engine`
2. **Process:** Preflight (tooling) → Terraform/TG or pregenerated/JSON path → enrich `tfdata` → optional AI annotations → optional simplify
3. **Output (committed commands):**
   - `draw` → image / drawio (Graphviz formats)
   - `visualise` → self-contained `.html`
   - `graphdata` → adjacency JSON (+ optional `--show_services`)

**[WT]** Additional: `report` → directory bundle (`diagram.png`, `inventory.json`, operator/manager Markdown, manifest).

---

## 9. Terraform / Infrastructure Analysis

**[REPO]** Evidenced capabilities:

- Live `terraform`/`tofu` plan + graph
- Terragrunt detection and multi-module handling (`tgwrapper`, validators)
- Pregenerated plan JSON + graph DOT mode (validators + CLI options)
- Debug / replay via `tfdata.json`-style JSON sources
- Variable resolution and metadata merge (`interpreter`, `plan_resolver`)
- Provider-specific resource handlers (AWS/Azure/GCP)

**[INTERP]** Analysis is plan/source-graph driven; not a live cloud inventory API product.

---

## 10. Cloud Provider Support

**[REPO]** `modules/provider_detector.py`: prefixes `aws_`, `azurerm_`, `google_`; `SUPPORTED_PROVIDERS = ["aws", "azure", "gcp"]`.

**[REPO]** Resource class packages and fixtures exist for AWS, Azure, GCP.

**[REPO]** README claims AWS full / GCP & Azure partial — marketing claim; depth of coverage is implementation-large for AWS handlers/tests, with Azure/GCP packages also present.

**[VERIFY]** Intended support SLA / “official” cloud scope beyond detector + fixtures.

---

## 11. Reporting Capability

| Capability | Committed remote | Working tree |
|------------|------------------|--------------|
| Operator / Manager report targets named | **[REPO]** in `docs/project_reentry.md` | Expanded **[WT]** docs claim completion |
| `report` CLI | **Absent** at `b3261a7` | **[WT]** present |
| `report_generator.py` | **Absent** at `b3261a7` | **[WT]** present |
| PE / PAPE docs | **Absent** at `b3261a7` | **[WT]** present |

**[REPO]** Closest committed “report-like” outputs: diagram files, HTML visualise, `graphdata` JSON.

---

## 12. Diagram / Visualization Capability

**[REPO]** Strong:

- `draw` with Graphviz formats + native `drawio`
- `visualise` interactive HTML (d3/vendor assets under `modules/`)
- Icon sets under `resource_images/` / `resource_classes/`
- Demo HTML under `docs/demo-*.html`
- Optional AI annotations for labels/flows

---

## 13. Inventory / Resource Analysis

**[REPO]** `graphdata` exports graphdict adjacency; `--show_services` unique types; internal `tfdata` holds `meta_data`, plan resources, etc. (helpers/export paths).

**[WT]** Structured `inventory.json` with attributes appears only via uncommitted report generator.

**[INTERP]** Inventory as a first-class CloudVision deliverable is **intended** in re-entry docs; **fully implemented inventory document export is not on remote HEAD**.

---

## 14. Operator Workflow

**[REPO]** Committed workflow:

1. Install Python deps / run `terravision`
2. Provide Terraform source or planfile mode
3. Run `draw` / `visualise` / `graphdata`
4. Prerequisites: Python 3.11+, Graphviz, Terraform 1.x, Git (documented in re-entry)

**[WT]** Expanded quick start / offline mode / PE packaging docs and sample report tree — local only.

---

## 15. Credential / Tooling Requirements

**[REPO]** Evidenced:

- Graphviz `dot` / `gvpr`, `git`, `terraform`/`tofu` — preflight in CLI helpers
- Live provider plans typically need cloud credentials (failure modes implied by Terraform provider auth; CI workflow assumes AWS OIDC role)
- Optional AI: Ollama local, Bedrock via AWS credentials (`boto3`), REST API env vars
- Planfile / JSON modes avoid live plan credentials **[INTERP]** from CLI options + docs

**[REPO]** `.github/workflows/lint-and-test.yml` configures AWS credentials via OIDC for CI.

---

## 16. Testing / Validation Evidence

**[REPO]** Extensive `tests/` including unit tests, `integration_test.py`, fixtures under `tests/fixtures/` and `tests/json/`, pytest config.

**[REPO]** CI workflow `lint-and-test` on push/PR to `main`.

**[REPO]** Committed `docs/project_reentry.md` records baseline local validation commands for `visualise` / `draw` with fixtures.

**[WT]** Additional validation/PE/PAPE Markdown reports and `test_report_generator.py` — not on remote.

**[VERIFY]** Whether CI has successfully run against this GitHub repo’s `main` (workflow existence ≠ run history in this discovery).

---

## 17. Scale / Performance Evidence

**[REPO]** No formal performance benchmarks found in committed docs/code.

**[REPO]** Test fixtures include multi-resource examples (e.g. bastion / wordpress-scale JSON fixtures present under `tests/json/`) — indicates ability to process non-trivial graphs; not a measured SLA.

**[WT]** Validation docs claim 9–107 resource runs — workspace-only evidence.

---

## 18. Git / Development History

**[REPO]** Single commit on `main`: `ACI-001 CloudVision Bootstrap Complete`.

**[INTERP]** Repository was bootstrapped from TerraVision-derived tree under CloudVision branding; deep history of upstream TerraVision is **not** present as Git ancestry on this remote (one-commit repo).

---

## 19. CI/CD / Packaging

**[REPO]** Workflows:

- `.github/workflows/lint-and-test.yml`
- `.github/workflows/docs.yml`
- `.github/workflows/publish-to-pypi.yml`
- `.github/workflows/publish-to-dockerhub.yml`

**[REPO]** `Dockerfile`, `docker-entrypoint.sh`, Poetry/`pyproject.toml`, `requirements.txt`.

**[VERIFY]** Whether PyPI/DockerHub publish has been exercised for **this** `the-ai-guy-2k/cloudvision` remote (workflows may be inherited from TerraVision template).

---

## 20. Deployment / Release Evidence

**[REPO]** Container packaging present; no Kubernetes/Helm/Terraform deploy-of-CloudVision-as-a-service evidenced.

**[REPO]** License AGPL-3.0-only; upstream-style `RELEASE_NOTES.md` present (TerraVision release narrative).

**[INTERP]** Product is a **local CLI tool**, not a hosted SaaS deployment, based on packaging + CLI entrypoints.

**[REPO]** Remote branch `origin/gh-pages` exists (docs site hosting pattern).

---

## 21. Existing Documentation / Governance Artifacts

**[REPO]** Committed under `docs/`: installation, usage, annotations, FAQ, CONTRIBUTING, constitution, developer/resource-handler guides, project_reentry, demos.

**[WT]** Additional ACI/PE/PAPE/operator docs not on remote.

**[REPO]** No `PROJECT_DOCUMENTATION/` tree existed before this ACI (created for Zepline discovery).

**[REPO]** No Nebula `docs/nebula/` required for this artifact.

---

## 22. Security Evidence

**[REPO]** Local processing model claimed in README; AI path documents limited metadata to LLMs.

**[REPO]** CI uses AWS OIDC assume-role (role ARN present in workflow — sensitive operational detail).

**[REPO]** Prior bootstrap history (Operator may know) removed a hardcoded TF Cloud token default from tests — **not re-verified as present/absent in this discovery beyond current tree inspection**; current `tests/integration_test.py` should be treated as needing security review if tokens remain.

**[VERIFY]** Threat model, secret scanning posture, and supply-chain trust for inherited workflows.

---

## 23. Known Risks / Limitations

| Risk / limitation | Evidence | Class |
|-------------------|----------|-------|
| Remote vs workspace drift | Uncommitted report/PE/PAPE work not on `origin/main` | **[REPO]** |
| Live Terraform needs credentials | Terraform provider auth; CI OIDC | **[REPO]** / **[INTERP]** |
| Package name ≠ project brand | `terravision` package vs CloudVision docs | **[REPO]** |
| Report targets not implemented on remote | Re-entry lists reports; no `report` command at HEAD | **[REPO]** |
| Single-commit history | No long-lived release trail on this remote | **[REPO]** |
| Upstream CI/publish assumptions | Workflows reference external AWS role / PyPI patterns | **[REPO]** |

---

## 24. Explicit Non-Scope / Deferred Capability

**[REPO]** Committed re-entry: “Next Truth: Determine enhancement path”; loop “PA Preparation” — implies post-baseline enhancement not finished at commit time.

**[REPO]** README lists optional AI annotations (not required path).

**[WT]** Later local docs claim PA/PE/PAPE complete and list non-scope (no SaaS UI, no cost/drift, etc.) — **not remote-evidenced**.

**[VERIFY]** Authoritative non-scope and deferred roadmap for Operator.

---

## 25. Professional Disciplines Evidenced

| Discipline | Repository evidence | Why relevant | Confidence |
|------------|---------------------|--------------|------------|
| Software Engineering | Python package, Click CLI, modules, tests | Core implementation | **HIGH** |
| Solution / Systems Architecture | Diagram generation, multi-cloud topology modeling | Architecture visualization from IaC | **HIGH** |
| DevOps Engineering | Terraform/Terragrunt wrappers, CI workflows, Docker | IaC tooling + pipeline packaging | **HIGH** |
| Cloud Engineering | AWS/Azure/GCP handlers, icons, provider detector | Multi-cloud resource modeling | **HIGH** |
| Infrastructure Engineering | HCL parse, plan/graph processing | Infrastructure-as-code analysis | **HIGH** |
| Platform Engineering | Operator docs, CI/CD packaging, CLI productization | Platform/operator tooling posture | **MEDIUM** |
| QA / Testing | Large `tests/`, pytest, lint-and-test workflow | Quality evidence | **HIGH** |
| Operations | Runbooks in docs; re-entry launch commands | Operator use of CLI outputs | **MEDIUM** |
| Security | Credential modes, AGPL, CI OIDC, AI data-boundary claims | Security-relevant surfaces | **MEDIUM** |
| Project / Product Management | ACI-001 commit message; re-entry PAPEV framing | Governance/product framing artifacts | **MEDIUM** |

---

## 26. Operator Verification Required

Minimum intent questions the repository cannot answer:

1. Is CloudVision intended as a **product**, **internal tool**, **engine**, or **branded fork** of TerraVision?
2. What is the **primary intended user** (engineer, manager, auditor, customer)?
3. Are Operator/Manager reports **must-have MVP** or aspirational targets at this stage?
4. Should remote `main` reflect only ACI-001, or should uncommitted ACI-002–007 work be considered current product truth?
5. What is the definition of **success** for CloudVision beyond diagram generation?
6. Intended cloud-provider support matrix (official vs experimental)?
7. Relationship of this repo to Nebula / Zepline / PAPEV process — governance vs engineering intent?
8. Expected maturity: prototype, PE-ready, production?
9. Intentional non-scope list (AI, SaaS, cost, drift, etc.) — which items are permanent vs deferred?
10. Publish targets: keep PyPI/DockerHub TerraVision lineage or CloudVision-only distribution?

---

## 27. Repository Current Truth Summary

### What CloudVision currently is (remote-authoritative)

**[REPO]** A **one-commit** GitHub repository (`the-ai-guy-2k/cloudvision`) containing a **TerraVision 0.43.0-derived Python CLI**, branded as **CloudVision**, that converts Terraform/Terragrunt (and plan/JSON inputs) into **architecture diagrams**, **interactive HTML**, and **topology JSON**. Package/CLI name remains **`terravision`**. Stated intent includes inventory and operator/manager reports, but those report commands are **not present on committed `main`**.

### What the CAE workspace additionally contains (not remote truth)

**[WT]** Uncommitted implementation and documentation extending CloudVision with a **`report` bundle**, operator PE/PAPE materials, and sample outputs. This must not be treated as synchronized repository truth until committed/pushed under Operator authorization.

### Bottom line for Zepline

We know **what exists on the authoritative remote** and **what exists only locally**.  
We do **not** yet know **why the Operator intends CloudVision to exist** beyond re-entry text — reserved for Operator solution-intent verification.

---

## Discovery metadata

| Item | Value |
|------|-------|
| `PROJECT_DOCUMENTATION/` created | Yes (this ACI) |
| Profession-specific docs created | No |
| Application code modified by this ACI | No |
| Push performed | No |
| Merge performed | No |
