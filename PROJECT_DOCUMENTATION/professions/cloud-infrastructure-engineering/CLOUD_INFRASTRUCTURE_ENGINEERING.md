# CloudVision — Cloud / Infrastructure Engineering

**ACI:** ACI-ZEP-003  
**Baseline:** `origin/main` @ `b3261a7`  
**Maturity:** Foundation / Baseline  
**Governing artifacts:** `REPO_CURRENT_TRUTH_DISCOVERY.md`, `VERIFIED_SOLUTION_INTENT.md`

## Classification legend

| Tag | Meaning |
|-----|---------|
| **REPOSITORY-EVIDENCED** | Committed at `b3261a7` |
| **ACCEPTED OPERATOR INTENT** | Authorized in ACI-ZEP-002 |
| **REASONABLE INTERPRETATION** | Technical inference from code/fixtures |
| **NOT ESTABLISHED / DEFERRED** | Not evidenced or explicitly deferred |

## Remote-only scope

Infrastructure engineering capabilities described here reflect `origin/main` @ `b3261a7` only. Uncommitted local evolution is excluded.

## Analysis vs provisioning boundary

CloudVision **analyzes and visualizes** declared infrastructure from IaC. It does **not** provision, modify, or deploy cloud resources. Terraform subprocesses produce plans/graphs for interpretation — not apply operations as a product feature.

---

## Subject matter

**ACCEPTED OPERATOR INTENT:** Convert Terraform/IaC into representations that support operational understanding of cloud infrastructure topology and relationships.

**REPOSITORY-EVIDENCED:** The codebase is materially about cloud infrastructure — AWS, Azure, and GCP resource types, relationships, and official-style iconography.

---

## Terraform / IaC consumption

### Supported ingest modes (REPOSITORY-EVIDENCED)

| Mode | Evidence |
|------|----------|
| Live Terraform directory | `tfwrapper` init + plan + graph |
| Git remote source | `gitlibs` clone path |
| Terragrunt single-module | `tgwrapper.tg_initplan()` |
| Terragrunt multi-module | `tgwrapper.tg_run_all_plan()` with cross-module dependency injection |
| Pregenerated plan JSON | `--planfile` with optional `--graphfile` |
| Saved topology JSON | `--source` ending in `.json` |

### Terraform / OpenTofu

**REPOSITORY-EVIDENCED:** Subprocess invocation of a Terraform-compatible binary selected by `--engine` (`terraform`, `tofu`, or `auto` via `helpers.set_tf_binary()`); local backend override written to neutralize remote state backends; Terraform Cloud `cloud {}` blocks stripped during analysis.

**Validation boundary:** Bootstrap re-entry validation used Terraform planfile/graph paths; OpenTofu execution is code-supported but not separately documented as validated at this CloudVision baseline.

### Terragrunt

**REPOSITORY-EVIDENCED:** Detection via `validators.is_terragrunt_source()`; fixtures for single-module, multi-module, includes, and remote-state layouts; dedicated tests (`test_terragrunt_detection.py`, `test_tgwrapper.py`).

---

## Infrastructure graph and topology

**REPOSITORY-EVIDENCED processing chain:**

1. Plan/graph or JSON → resource nodes and edges
2. `graphmaker` builds relationship graph (`graphdict`)
3. `resource_handlers_*` enrich cloud-specific semantics (dependencies, grouping, service flows)
4. `provider_detector` classifies resources by cloud
5. Output: diagram, HTML, or adjacency JSON representing infrastructure relationships

**Operational-understanding value:** Engineers can see how declared resources connect (networks, compute, data stores, integrations) without manually tracing HCL across modules.

---

## Cloud provider handling

### Detection (REPOSITORY-EVIDENCED)

`modules/provider_detector.py`:

- Prefix map: `aws_` → AWS, `azurerm_`/`azuread_`/etc. → Azure, `google_` → GCP
- `SUPPORTED_PROVIDERS = ["aws", "azure", "gcp"]`
- Primary provider = highest resource count; confidence scoring for ambiguous/unknown types

### AWS (REPOSITORY-EVIDENCED)

- Largest `resource_handlers_aws.py` and `resource_classes/aws/` tree (many service categories)
- Extensive test fixtures: EKS variants, Lambda patterns, API Gateway, ECS, SageMaker, WAF, etc.
- README claim: "AWS (full)" — treat as marketing framing; repository evidence shows broad but not exhaustively verified coverage

### Azure (REPOSITORY-EVIDENCED)

- `resource_handlers_azure.py`, `resource_classes/azure/`, config shape maps
- Fixtures: AKS, App Gateway/LB, VM/VMSS
- README: "core services" — partial coverage evidenced

### GCP (REPOSITORY-EVIDENCED)

- `resource_handlers_gcp.py`, `resource_classes/gcp/`
- Fixtures: compute, GKE, load balancers, storage, serverless, pub/sub, VPC, data services
- README: "core services" — partial coverage evidenced

### Parity boundary

**ACCEPTED OPERATOR INTENT:** Do not claim equal AWS/Azure/GCP feature parity. Evidence indicates **stronger AWS depth** with **partial Azure/GCP** handler and fixture coverage.

---

## Resource classes

**REPOSITORY-EVIDENCED:** `resource_classes/` packages define visual representation (icons, categories, grouping) per cloud service. These translate Terraform resource types into diagram nodes aligned with cloud provider icon sets (draw.io shape maps in `modules/config/`).

**REASONABLE INTERPRETATION:** Resource classes are presentation-layer mappings — they do not invoke cloud control planes.

---

## Infrastructure relationships

**REPOSITORY-EVIDENCED enrichment examples (from module structure and tests):**

- Network containment (VPC/VNet/subnet)
- Compute-to-load-balancer attachments
- Data flow sequences (optional flow badges in HTML)
- Cross-module Terragrunt dependencies
- Service integration patterns (Lambda triggers, API Gateway, etc. in AWS fixtures)

Relationships derive from Terraform plan/graph and HCL metadata — not from live AWS/Azure/GCP API discovery.

---

## Infrastructure visualization

| Output | Infrastructure engineering use |
|--------|-------------------------------|
| `draw` static diagram | Architecture review, documentation embed |
| `visualise` HTML | Interactive exploration of topology |
| `graphdata` JSON | Programmatic topology consumption |

**NOT IMPLEMENTED:** Formal inventory tables, operator runbooks, or manager summaries at this baseline.

---

## Tooling requirements

**REPOSITORY-EVIDENCED** (from `docs/project_reentry.md` and code):

- Python 3.11+
- Terraform 1.x (for live source path)
- Graphviz (`dot` on PATH)
- Git (for remote sources)
- Optional: Ollama or AWS credentials for AI annotation paths

---

## Infrastructure analysis boundaries

| CloudVision does | CloudVision does not |
|------------------|----------------------|
| Parse declared IaC | Query live resource state (unless in plan JSON) |
| Render topology from plan/graph | Execute `terraform apply` |
| Detect provider from resource types | Manage cloud credentials for inventory scans |
| Support offline replay inputs | Replace full CMDB or cloud asset inventory |
| Show multi-cloud declared resources | Guarantee complete resource-type catalog per provider |

---

## Deferred / target capabilities

**REPOSITORY-EVIDENCED (named, not implemented):**

- Resource Inventory (structured export product)
- Operator Report
- Manager Report

Treat as broader evolution context only — not current infrastructure engineering outputs.

---

## Evidence gaps

- No verified production customer deployments
- No CloudVision-specific cloud integration test execution record on remote
- Equal multi-cloud support not established
- OpenTofu execution not separately validated in bootstrap re-entry (code path exists via `--engine tofu`)

---

## Maturity statement

CloudVision @ `b3261a7` is a **Foundation / Baseline** infrastructure **analysis and visualization** tool built on TerraVision-derived cloud resource handling. It is not infrastructure deployment tooling, not a completed inventory product, and not PAPEV-complete.
