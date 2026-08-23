# CloudVision — Software Engineering

**ACI:** ACI-ZEP-003  
**Baseline:** `origin/main` @ `b3261a7`  
**Maturity:** Foundation / Baseline  
**Governing artifacts:** `REPO_CURRENT_TRUTH_DISCOVERY.md`, `VERIFIED_SOLUTION_INTENT.md`

## Classification legend

| Tag | Meaning |
|-----|---------|
| **REPOSITORY-EVIDENCED** | Committed at `b3261a7` |
| **ACCEPTED OPERATOR INTENT** | Authorized in ACI-ZEP-002 |
| **REASONABLE INTERPRETATION** | Technical inference from code structure |
| **NOT ESTABLISHED / DEFERRED** | Not evidenced or explicitly deferred |

## Remote-only scope

This document describes `origin/main` @ `b3261a7` only. Uncommitted local evolution is excluded and was not used as evidence.

---

## Application purpose (software view)

**ACCEPTED OPERATOR INTENT:** CloudVision is an infrastructure understanding / visualization foundation. From a software perspective, it is a local Python CLI that ingests Terraform/IaC inputs and produces diagram and graph outputs.

**REPOSITORY-EVIDENCED:** Package `terravision` 0.43.0; entry point `terravision.terravision:main`; three user commands: `draw`, `visualise`, `graphdata`.

**TerraVision provenance:** Substantial implementation is TerraVision-derived. CloudVision branding appears in project docs and package description; core modules, CLI patterns, tests, and packaging largely inherit upstream structure. Do not treat this as clean-sheet authorship.

---

## Technology stack

| Layer | Evidence |
|-------|----------|
| Language | Python ≥ 3.11 (`pyproject.toml`) |
| CLI framework | Click (custom colorized help mixins) |
| HCL parsing | `python-hcl2`, local `hcl2/` Lark grammar |
| Diagram rendering | Graphviz Python binding + system `dot` / `gvpr` |
| Git sources | GitPython |
| Optional AI | Ollama client, boto3 (Bedrock path), REST API env support |
| Config | PyYAML annotations; TOML via `tomli` |

---

## CLI organization

**REPOSITORY-EVIDENCED:** `terravision/terravision.py`

```
terravision (Click Group)
├── draw        → static diagram (Graphviz / draw.io)
├── visualise   → interactive HTML
└── graphdata   → topology JSON
```

Shared pipeline function: `compile_tfdata()` — all commands compile enriched `tfdata` before rendering.

Cross-cutting CLI behavior:

- `--debug` toggles verbose output and partial `tfdata.json` export on failure
- `--source`, `--varfile`, `--workspace`, `--annotate`, `--planfile`, `--graphfile`, `--upgrade`, `--ai-annotate`, `--engine` (`auto` / `terraform` / `tofu`)
- Preflight via `preflight_check()` (calls `helpers.set_tf_binary()`, dependency checks); user-friendly `TerravisionError` handling in `_safe_compile_tfdata()`

**NOT IMPLEMENTED at baseline:** `report` command, `cloudvision` console-script alias.

---

## Major modules

| Module | Role |
|--------|------|
| `terravision/terravision.py` | CLI orchestration, `compile_tfdata`, enrichment hooks |
| `modules/tfwrapper.py` | Terraform init/plan/graph subprocess execution |
| `modules/tgwrapper.py` | Terragrunt single- and multi-module flows |
| `modules/fileparser.py` | Source discovery and HCL ingestion |
| `modules/interpreter.py` | Variable and expression resolution |
| `modules/plan_resolver.py` | Plan JSON enrichment |
| `modules/graphmaker.py` | Relationship graph construction |
| `modules/resource_handlers*.py` | Provider-specific resource enrichment |
| `modules/resource_transformers.py` | Post-processing transforms |
| `modules/provider_detector.py` | AWS/Azure/GCP detection from resource prefixes |
| `modules/drawing.py` | Graphviz diagram generation |
| `modules/drawio_emitter.py` | draw.io output |
| `modules/xdot_parser.py` | DOT/xdot parsing |
| `modules/html_renderer.py` | Self-contained interactive HTML |
| `modules/annotations.py` | YAML annotation merge |
| `modules/llm.py` | Optional AI annotation backends |
| `modules/validators.py` | Input validation (source, plan, Terragrunt detection) |
| `modules/helpers.py` | Shared utilities, exports, errors |
| `modules/config_loader.py` | Provider config and draw.io shape maps |
| `resource_classes/{aws,azure,gcp,generic,onprem}/` | Visual node/icon DSL classes |

---

## Parsing and processing flow

**REPOSITORY-EVIDENCED** pipeline in `compile_tfdata()`:

1. **Input routing**
   - Pregenerated: `--planfile` (+ optional `--graphfile`, `--source`)
   - Replay: `.json` tfdata/graph source
   - Live: directory, Git URL, or Terragrunt tree
2. **Terragrunt branch** — `validators.is_terragrunt_source()` → `tgwrapper.tg_initplan()` or `tg_run_all_plan()`; dependency injection for multi-module
3. **Terraform branch** — `tfwrapper` init/plan/graph subprocesses; local backend override; cloud-block neutralization for Terraform Cloud configs
4. **Source parse** — `fileparser.read_tfsource()` merges HCL metadata into `tfdata`
5. **Enrichment** — `_enrich_graph_data()`: provider detection, resource handlers, graphmaker, transformers, annotations, optional LLM
6. **Output** — command-specific renderer consumes final `tfdata`

Central data structure: **`tfdata`** dict containing `graphdict`, `all_resource`, `meta_data`, and optional `provider_detection`.

---

## Rendering mechanisms

| Command | Renderer | Output |
|---------|----------|--------|
| `draw` | `drawing.py`, `drawio_emitter.py` | PNG/SVG/PDF/dot/drawio (Graphviz formats) |
| `visualise` | `html_renderer.py` + `modules/templates/interactive.html` | Single-file HTML with embedded assets |
| `graphdata` | Direct JSON serialization of graph adjacency | Topology JSON; optional `--show_services` |

---

## Error and validation handling

**REPOSITORY-EVIDENCED:**

- `validators.validate_source()`, `validate_pregenerated_inputs()`, Terragrunt detection helpers
- `helpers.TerravisionError` with optional partial `tfdata` for debug dumps
- Non-debug mode: single-line error via custom excepthook
- Provider detection raises `ProviderDetectionError` when no supported prefixes found

---

## Tests

**REPOSITORY-EVIDENCED:** `tests/` at baseline includes:

- Unit tests: `fileparser`, `graphmaker`, `interpreter`, `helpers`, `tfwrapper`, annotations, config, drawio, html, provider detection, Terragrunt, validation, xdot
- Integration tests with extensive AWS/Azure/GCP Terraform fixtures and precomputed JSON expectations
- `pytest.ini`, Poetry test group (`pytest`, `black`, `isort`)

**REASONABLE INTERPRETATION:** Test depth is strongest for AWS scenarios; Azure/GCP fixtures exist but coverage breadth differs.

---

## Dependency and package structure

**REPOSITORY-EVIDENCED:** Poetry-managed; packages include `terravision`, `modules`, `resource_classes`; wheel includes `resource_images/`, `hcl2/`, helper scripts. Author metadata remains Patrick Chugh (upstream TerraVision lineage).

Install: `pip install -e .` or `poetry install`; script entry: `terravision`.

---

## Extensibility patterns (evidenced)

- **Resource handlers** per provider (`resource_handlers_aws.py`, etc.) — add enrichment for resource types
- **Resource classes** — icon/node presentation per cloud service category
- **Config modules** — draw.io shape maps and handler configs under `modules/config/`
- **Annotations YAML** — external metadata overlay without code changes
- **JSON replay** — debug/extend pipeline from saved `tfdata`

---

## Current implementation limits

| Limit | Notes |
|-------|-------|
| No report bundle | Inventory/operator/manager outputs not implemented |
| Local analysis only | No live cloud API inventory |
| Inherited CI badges | README badges reference upstream TerraVision repo |
| Single bootstrap commit on CloudVision remote | Foundation maturity, not product-complete |
| Multi-cloud parity | AWS handlers/tests deepest; Azure/GCP partial |

---

## Deferred capabilities

**NOT ESTABLISHED / DEFERRED:** Formal inventory export, operator/manager reports, PE packaging, PAPEV completion artifacts. Named as broader targets in re-entry docs only.

---

## Maturity statement

CloudVision @ `b3261a7` is a **Foundation / Baseline** software artifact — a functioning TerraVision-derived CLI with visualization outputs. It is not PA, PE, or PAPEV complete, and is not documented as a live production service.
