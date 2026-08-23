# CloudVision — Solution / Systems Architecture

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

Architecture for `origin/main` @ `b3261a7` only. Uncommitted local evolution excluded. Runtime/representative evidence advances *confidence in documented paths*, not product tip.

---

## System context

**ACCEPTED OPERATOR INTENT:** Convert IaC into human-readable infrastructure representations.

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

**Boundary:** Analysis and visualization — **not** provisioning, deployment, or live monitoring. No `terraform apply` in validation.

---

## Architectural purpose

Convert Terraform/Terragrunt (or replay inputs) into enriched topology (`tfdata`) and render static diagrams, interactive HTML, and graph JSON.

**Product role:** Infrastructure Understanding / Visualization **Foundation**.

---

## Validated architectural chain

| Stage | Documented behavior | Evidence |
|-------|---------------------|----------|
| Input | JSON replay, planfile, live TF/TG/Git (coded) | JSON replay **Level 3**; planfile **Level 2**; live TF/TG/Git **Level 1** |
| Processing | validate → acquire → graph → parse → enrich | Level 3 exercised on JSON-replay path |
| Resource/relationship model | `tfdata` / handlers / provider detection | Level 3 correspondence on representative fixtures |
| Graph/topology | adjacency + enrichment | Level 3 (`graphdata` exact expected matches) |
| Output | `draw` / `visualise` / `graphdata` | Level 3 (outputs inspected) |

Representative execution **supports** the documented architecture for **validated paths**. It does **not** runtime-validate every ingest branch.

---

## Input → processing → output

### Inputs

| Input type | Mechanism | Evidence level |
|------------|-----------|----------------|
| Saved `.json` tfdata | Direct load | **3** (representative) |
| Pregenerated plan + graph DOT | Offline plan path | **2** (limited) |
| Local `.tf` tree | `tfwrapper` plan + graph | **1** |
| Git URL | `gitlibs` + Terraform | **1** |
| Terragrunt layout | `tgwrapper` | **1** |

### Processing stages

1. Validation  
2. Acquisition  
3. Graph build  
4. Parse & merge  
5. Enrichment  
6. Optional overlays  
7. Render  

### Outputs

| Output | Command | Evidence |
|--------|---------|----------|
| Static diagram | `draw` | Level 3 |
| Interactive HTML | `visualise` | Level 3 |
| Topology JSON | `graphdata` | Level 3 |

### Deferred (not implemented)

Inventory, Operator Report, Manager Report.

---

## Component relationships

```
                    ┌──────────────────┐
                    │  terravision.py  │
                    │  (CLI + compile) │
                    └────────┬─────────┘
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
   tfwrapper            tgwrapper            validators
         └─────────┬─────────┘
                   ▼
            fileparser / interpreter / plan_resolver
                   ▼
            graphmaker / resource_handlers_* / provider_detector
                   ▼
              tfdata (graph)
         ┌─────────┼─────────┐
         ▼         ▼         ▼
    drawing   html_renderer  JSON export
```

Monolithic local CLI — no API server, database, or queue evidenced.

---

## CLI boundary

Sole application boundary: ephemeral per-run state; flags/env for AI backends; no multi-tenant service.

---

## Resource and provider abstraction

Prefix-based detection (`aws_`, `azurerm_`, `google_`); provider handlers; `resource_classes/` presentation.

| Provider | Architectural support | Runtime evidence |
|----------|------------------------|------------------|
| AWS | Deepest handlers/fixtures | **Level 3** JSON-replay (multiple families) |
| Azure | Handlers + fixtures | **Level 3** JSON-replay **existence** (e.g. AKS) — **not parity** |
| GCP | Handlers + fixtures | **Level 3** JSON-replay **existence** — **not parity** |

---

## External dependencies and tooling

| Dependency | Role | Evidence note |
|------------|------|---------------|
| Terraform / OpenTofu | Plan/graph via `--engine` | tofu replay/preflight **Level 2**; live plans **Level 1** |
| Terragrunt | Optional orchestration | Level 1 |
| Graphviz | Layout/render | Level 2 when on PATH; **CV-RT-002** if not |
| Git | Remote clone | Level 1 runtime |

---

## Local execution model

Client-side CLI. Docker configuration present; CloudVision publish execution not verified.

Architectural reliability caveats:

- **CV-RT-001:** dependency preflight may exit 0 on fatal Graphviz miss  
- **CV-RT-003/004:** planfile vs source pairing / enrichment quality can degrade trust in labeled outputs  

---

## Architecture boundaries

| In scope | Out of scope |
|----------|--------------|
| IaC parse/enrich/visualize | Live cloud inventory APIs |
| Diagram/HTML/JSON | Infrastructure provisioning |
| Multi-cloud model (uneven) | Unified report bundle |
| Optional AI annotation | Operator/manager reports |
| Terragrunt (coded) | Production SaaS / Level 4 ops |

---

## TerraVision-derived architecture boundary

Compile-enrich-render architecture inherited. Bootstrap changes primarily branding/docs. Runtime identity still TerraVision (**CV-RT-006**).

---

## Current vs deferred capability

| Capability | Status |
|------------|--------|
| JSON-replay visualization/topology | **Current — Level 3** |
| Multi-cloud handlers | **Current** (uneven; Azure/GCP existence Level 3) |
| Planfile path | **Current — Level 2 with limitations** |
| Live TF / TG / Git | **Current code — Level 1 validation** |
| Inventory / reports | **Deferred** |
| PE / PAPEV packaging | **Deferred** |

---

## Limitations

- Single-process CLI  
- Live sources need Terraform (or tofu) unless replay used  
- Provider detection naming-dependent  
- No multi-tenant shared-state service  
- Material validated risks: CV-RT-001–004, CV-RT-006  

---

## Maturity statement

**Foundation / Baseline** local analysis/visualization architecture. Representative JSON-replay path is runtime-supported. Not a final product, production service, or PAPEV-complete artifact. Level 4 not established.
