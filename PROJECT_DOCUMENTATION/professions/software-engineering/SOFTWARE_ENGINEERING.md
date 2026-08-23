# CloudVision — Software Engineering

**ACI:** ACI-ZEP-003 (authored) / **reconciled ACI-ZEP-007**  
**Baseline:** `origin/main` @ `b3261a7` (product tip unchanged)  
**Maturity:** Foundation / Baseline  
**Primary function status:** **FUNCTIONAL WITH LIMITATIONS**  
**Governing artifacts:** discovery, intent, runtime (ZEP-005), representative (ZEP-006), capabilities, Build-QEN handoff

## Classification legend

| Tag | Meaning |
|-----|---------|
| **LEVEL 1** | Repository-evidenced |
| **LEVEL 2** | Runtime-validated |
| **LEVEL 3** | Representative-input validated |
| **LEVEL 4** | Operationally validated — **not established** |
| **ACCEPTED OPERATOR INTENT** | Authorized in ACI-ZEP-002 |
| **NOT ESTABLISHED / DEFERRED** | Not evidenced or explicitly deferred |

## Remote-only scope

Describes `origin/main` @ `b3261a7` only. Uncommitted local ACI-002–007 evolution is excluded. Documentation truth advanced via controlled validation against that tip.

---

## Application purpose (software view)

**ACCEPTED OPERATOR INTENT:** Infrastructure understanding / visualization foundation — local Python CLI ingesting Terraform/IaC-related inputs and producing diagram/graph outputs.

**LEVEL 1:** Package `terravision` 0.43.0; entry `terravision.terravision:main`; commands `draw`, `visualise`, `graphdata`.

**TerraVision provenance:** TerraVision-derived implementation. Runtime help/banner still say TerraVision (**CV-RT-006**). Not clean-sheet authorship.

---

## Evidence advancement (software)

| Capability | Level | Notes |
|------------|-------|-------|
| CLI startup / help / `--engine` | **2** | Executed ZEP-005 |
| `draw` / `visualise` / `graphdata` (JSON replay) | **3** | Multi-fixture AWS/Azure/GCP; outputs inspected |
| `graphdata` correctness | **3** | Exact match to expected fixture JSON (0 mismatches on tested set) |
| Graphviz rendering | **2** | Works when `dot`/`gvpr` on PATH |
| `--engine tofu` (JSON replay / preflight) | **2** | OpenTofu 1.12.5 detected; live tofu plan not validated |
| Pregenerated planfile path | **2** | Bastion; enrichment/footer limitations |
| Live Terraform directory plan | **1** | Implemented; not runtime-validated this cycle |
| Terragrunt runtime | **1** | Implemented; not runtime-validated |
| Git URL ingest | **1** | Implemented; not runtime-validated |

Command execution ≠ functional correctness: representative runs inspected HTML/PNG and compared `graphdata` to expected fixtures.

---

## Technology stack

| Layer | Evidence |
|-------|----------|
| Language | Python ≥ 3.11 (`pyproject.toml`); validated on Python 3.14.3 |
| CLI framework | Click (colorized help) |
| HCL parsing | `python-hcl2`, local `hcl2/` Lark grammar |
| Diagram rendering | Graphviz Python + system `dot` / `gvpr` |
| Git sources | GitPython |
| Optional AI | Ollama, boto3 (Bedrock), REST API env support |
| Config | PyYAML; `tomli` |

---

## CLI organization

```
terravision (Click Group)
├── draw        → static diagram (Graphviz / draw.io)
├── visualise   → interactive HTML
└── graphdata   → topology JSON
```

Shared pipeline: `compile_tfdata()` then command-specific render.

Cross-cutting: `--debug`, `--source`, `--varfile`, `--workspace`, `--annotate`, `--planfile`, `--graphfile`, `--upgrade`, `--ai-annotate`, `--engine` (`auto`/`terraform`/`tofu`); `preflight_check()`.

**NOT IMPLEMENTED:** `report` command; `cloudvision` console-script alias.

---

## Major modules

| Module | Role |
|--------|------|
| `terravision/terravision.py` | CLI, `compile_tfdata`, enrichment hooks |
| `modules/tfwrapper.py` | Terraform init/plan/graph |
| `modules/tgwrapper.py` | Terragrunt flows |
| `modules/fileparser.py` | HCL discovery/ingest |
| `modules/interpreter.py` | Variable/expression resolution |
| `modules/plan_resolver.py` | Plan JSON enrichment |
| `modules/graphmaker.py` | Relationship graph |
| `modules/resource_handlers*.py` | Provider enrichment |
| `modules/resource_transformers.py` | Post-processing |
| `modules/provider_detector.py` | AWS/Azure/GCP detection |
| `modules/drawing.py` / `drawio_emitter.py` / `xdot_parser.py` | Diagram path |
| `modules/html_renderer.py` | Interactive HTML |
| `modules/annotations.py` / `modules/llm.py` | Overlays / AI |
| `modules/validators.py` / `modules/helpers.py` | Validation / utilities |
| `resource_classes/{aws,azure,gcp,generic,onprem}/` | Visual node DSL |

---

## Parsing and processing flow

**LEVEL 1** pipeline in `compile_tfdata()`:

1. Route: planfile / JSON replay / live directory|Git|Terragrunt  
2. Terragrunt or Terraform acquisition  
3. Parse/merge HCL (`fileparser`, `interpreter`)  
4. Enrich (`provider_detector`, handlers, `graphmaker`, transformers, annotations, optional LLM)  
5. Render

Central structure: **`tfdata`** (`graphdict`, `all_resource`, `meta_data`, optional `provider_detection`).

**LEVEL 3 support:** JSON-replay path through enrichment → outputs is representatively validated. Live plan/Terragrunt/Git remain Level 1.

---

## Rendering mechanisms

| Command | Renderer | Output | Evidence |
|---------|----------|--------|----------|
| `draw` | `drawing.py`, `drawio_emitter.py` | PNG/SVG/PDF/dot/drawio | Level 3 (JSON replay) |
| `visualise` | `html_renderer.py` + template | Self-contained HTML | Level 3 |
| `graphdata` | JSON adjacency export | Topology JSON | Level 3 (exact fixture matches) |

---

## Error and validation handling

**LEVEL 1:** `validators.*`, `TerravisionError`, custom excepthook, `ProviderDetectionError`.

**LEVEL 2 limitations (software-relevant):**

| Finding | Behavior |
|---------|----------|
| **CV-RT-001** | Missing Graphviz/`dot` prints ERROR but process may exit **0** (`exit()` without status in `check_dependencies`) — unsafe for automation |
| Missing file / invalid JSON | Observed exit **1** with clear ERROR (contrast with CV-RT-001) |
| **CV-RT-004** | Planfile path enrichment can be weaker than matching JSON replay |
| **CV-RT-003** | Mismatched `--planfile` + `--source` can mislabel diagram footer |

---

## Tests

**LEVEL 1:** Extensive `tests/` unit + integration fixtures; Poetry test group.

**LEVEL 2 local execution (ZEP-005, non-integration):**

| Metric | Result |
|--------|--------|
| Passed | **478** |
| Failed | **7** |
| Integration suite | **Not run** |

Failures included Windows path-separator assertions (**CV-RT-005**), missing Bedrock credentials, missing Terragrunt binary, module-output resolution warnings. Do **not** claim full test-suite PASS.

---

## Dependency and package structure

Poetry-managed; packages `terravision`, `modules`, `resource_classes`. Author metadata remains upstream TerraVision lineage. Install: `pip install -e .` (Level 2 — succeeded in validation worktree).

---

## Extensibility patterns (evidenced)

Resource handlers, resource classes, config shape maps, annotations YAML, JSON replay.

---

## Current implementation limits

| Limit | Notes |
|-------|-------|
| No report bundle | Inventory/operator/manager not implemented (deferred scope) |
| Exit-code reliability | CV-RT-001 |
| Graphviz PATH | CV-RT-002 (env; blocks render if undiscoverable) |
| Planfile quality | CV-RT-003 / CV-RT-004 |
| Windows test assertions | CV-RT-005 |
| Runtime branding | CV-RT-006 (TerraVision identity) |
| Multi-cloud parity | Not established |
| Live / TG / Git paths | Level 1 only |

---

## Deferred capabilities

Formal inventory export, operator/manager reports, PE packaging, PAPEV completion — **not defects**.

---

## Maturity statement

CloudVision @ `b3261a7` is a **Foundation / Baseline** TerraVision-derived CLI. Primary visualization/topology path is **FUNCTIONAL WITH LIMITATIONS**, with Level 3 evidence on representative JSON-replay inputs. Not PA/PE/PAPEV complete; not a production service claim.
