# CloudVision — Solution / Systems Architecture

**ACI:** ACI-ZEP-003  
**Baseline:** `origin/main` @ `b3261a7`  
**Maturity:** Foundation / Baseline  
**Governing artifacts:** `REPO_CURRENT_TRUTH_DISCOVERY.md`, `VERIFIED_SOLUTION_INTENT.md`

## Classification legend

| Tag | Meaning |
|-----|---------|
| **REPOSITORY-EVIDENCED** | Committed at `b3261a7` |
| **ACCEPTED OPERATOR INTENT** | Authorized in ACI-ZEP-002 |
| **REASONABLE INTERPRETATION** | Technical inference from structure |
| **NOT ESTABLISHED / DEFERRED** | Not evidenced or explicitly deferred |

## Remote-only scope

Architecture described here reflects `origin/main` @ `b3261a7` only. Uncommitted local evolution is excluded.

---

## System context

**ACCEPTED OPERATOR INTENT:** CloudVision provides infrastructure understanding by converting IaC into human-readable representations.

**REPOSITORY-EVIDENCED context:**

```
┌─────────────────────────────────────────────────────────┐
│  Operator workstation (local execution)                 │
│  ┌─────────────┐    ┌──────────────────────────────┐   │
│  │ Terraform / │───▶│ CloudVision CLI (terravision) │   │
│  │ Terragrunt  │    │  compile → enrich → render    │   │
│  │ IaC sources │    └──────────┬───────────────────┘   │
│  └─────────────┘               │                         │
│  Optional: plan JSON, graph    ▼                         │
│  DOT, tfdata JSON replay   Diagram / HTML / JSON        │
└─────────────────────────────────────────────────────────┘
         External tooling: terraform or tofu (--engine), dot, Graphviz
         No required cloud API calls for core path
```

**Boundary:** Analysis and visualization of declared infrastructure — not infrastructure deployment or runtime monitoring.

---

## Architectural purpose

Convert Terraform/Terragrunt (or replay inputs) into enriched topology (`tfdata`) and render operational-understanding outputs: static diagrams, interactive HTML, and graph JSON.

**Product role:** Infrastructure Understanding / Visualization **Foundation**.

---

## Input → processing → output

### Inputs (REPOSITORY-EVIDENCED)

| Input type | Mechanism |
|------------|-----------|
| Local `.tf` tree | `tfwrapper` subprocess plan + graph |
| Git URL | Clone via `gitlibs`, then Terraform path |
| Terragrunt layout | `tgwrapper` single or multi-module |
| Pregenerated plan JSON + graph DOT | Offline replay via `process_pregenerated_source()` |
| Saved `.json` tfdata | Direct load; skip Terraform execution |

### Processing stages

1. **Validation** — source existence, plan/graph consistency, Terragrunt detection
2. **Acquisition** — Terraform/Terragrunt execution or JSON load
3. **Graph build** — plan/graph → internal relationship structure
4. **Parse & merge** — HCL source metadata via `fileparser` + `interpreter`
5. **Enrichment** — provider detection, resource handlers, graphmaker, transformers
6. **Optional overlays** — YAML annotations, LLM-generated labels
7. **Render** — command-selected output adapter

### Outputs (implemented)

| Output | Commands |
|--------|----------|
| Static architecture diagram | `draw` |
| Interactive HTML diagram | `visualise` |
| Topology adjacency JSON | `graphdata` |

### Named targets (not implemented)

Inventory, Operator Report, Manager Report — **deferred / not at baseline**.

---

## Component relationships

```
                    ┌──────────────────┐
                    │  terravision.py  │
                    │  (CLI + compile) │
                    └────────┬─────────┘
                             │
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
   ┌───────────┐      ┌────────────┐      ┌─────────────┐
   │ tfwrapper │      │ tgwrapper  │      │ validators  │
   │ Terraform │      │ Terragrunt │      │ input gates │
   └─────┬─────┘      └──────┬─────┘      └─────────────┘
         │                   │
         └─────────┬─────────┘
                   ▼
            ┌─────────────┐
            │ fileparser  │
            │ interpreter │
            │ plan_resolver│
            └──────┬──────┘
                   ▼
            ┌─────────────┐
            │ graphmaker  │
            │ resource_   │
            │ handlers_*  │
            │ provider_   │
            │ detector    │
            └──────┬──────┘
                   ▼
              tfdata (graph)
                   │
         ┌─────────┼─────────┐
         ▼         ▼         ▼
    drawing   html_renderer  JSON export
    drawio_emitter
```

**REASONABLE INTERPRETATION:** Monolithic CLI architecture — no separate API server, database, or queue. Shared compile pipeline with pluggable renderers.

---

## CLI boundary

The CLI is the sole application boundary at this baseline:

- No HTTP service evidenced
- No plugin host beyond Python module imports
- Configuration via CLI flags and environment (AI backends)
- State is ephemeral per run (`tfdata` in memory; optional debug export)

---

## Resource and provider abstraction

**REPOSITORY-EVIDENCED:**

- **Detection:** prefix-based (`aws_`, `azurerm_`, `google_`, etc.) in `provider_detector.py`
- **Enrichment:** provider-specific handler modules map Terraform resources to graph semantics
- **Presentation:** `resource_classes/` packages supply icon/category metadata per cloud

**Multi-cloud model:** All three providers are detected and handled; AWS handler and test depth is greatest. Do not assume equal parity.

---

## External dependencies and tooling

| Dependency | Role |
|------------|------|
| Terraform / OpenTofu | Plan and graph generation via subprocess; `--engine` selects `terraform`, `tofu`, or `auto` (prefers `terraform` on PATH) |
| Terragrunt | Optional multi-module orchestration |
| Graphviz (`dot`, `gvpr`) | Diagram layout and rendering |
| Git | Remote source clone |
| Ollama / AWS Bedrock (optional) | AI annotations |

---

## Local execution model

**REPOSITORY-EVIDENCED:** Client-side processing; README states code does not leave the machine for core diagram generation. Terraform runs locally with forced local backend override. Temporary directories used for module cache and TF data dir.

Docker image provides containerized equivalent (`Dockerfile` + entrypoint) — configuration present; CloudVision-specific publish execution not verified.

---

## Architecture boundaries

| In scope (baseline) | Out of scope (baseline) |
|--------------------|-------------------------|
| IaC parsing and graph enrichment | Live cloud inventory APIs |
| Diagram/HTML/JSON emission | Infrastructure provisioning |
| Multi-cloud icon/handler model | Unified report bundle |
| Optional AI annotation | Operator/manager report generation |
| Terragrunt multi-module | Production SaaS deployment |

---

## TerraVision-derived architecture boundary

CloudVision inherits TerraVision's compile-enrich-render architecture, module layout, resource class system, and packaging. CloudVision-specific changes at `b3261a7` are primarily branding/documentation and repository bootstrap — not a architectural redesign.

Upstream CI, Docker, and publish workflows remain in tree; provenance of each file as CloudVision-specific vs inherited is mixed. Where unclear, treat as inherited unless CloudVision commit evidence says otherwise.

---

## Current vs future capability

| Capability | Status @ `b3261a7` |
|------------|-------------------|
| IaC ingestion | **Current** |
| Visualization (`draw`, `visualise`) | **Current** |
| Graph JSON (`graphdata`) | **Current** |
| Multi-cloud handlers | **Current** (uneven depth) |
| Inventory export | **Deferred** (named target) |
| Operator / Manager reports | **Deferred** (named target) |
| PE / PAPEV packaging | **Deferred** |

**NOT ESTABLISHED / DEFERRED:** Future CloudVision architecture beyond foundation evolution path ("Determine enhancement path" in re-entry).

---

## Limitations

- Single-process CLI; no horizontal scaling model
- Terraform execution required for live sources (unless replay inputs used)
- Provider detection depends on resource naming conventions
- No authenticated multi-tenant or shared-state service

---

## Maturity statement

Architecture at `b3261a7` is a **Foundation / Baseline** — an evidenced TerraVision-derived local analysis and visualization pipeline (locally validated per re-entry doc). Not a completed final CloudVision product, production service, or PAPEV-complete artifact.
