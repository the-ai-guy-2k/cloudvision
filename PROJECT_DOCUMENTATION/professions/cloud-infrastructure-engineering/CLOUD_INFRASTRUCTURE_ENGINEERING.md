# CloudVision — Cloud / Infrastructure Engineering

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

Infrastructure capabilities for `origin/main` @ `b3261a7` only. Uncommitted local evolution excluded.

## Analysis vs provisioning boundary

CloudVision **analyzes and visualizes** declared infrastructure from IaC. It does **not** provision, modify, or deploy cloud resources.

Validation did **not** run `terraform apply`. Assessment treats CloudVision as an **infrastructure-analysis / understanding** tool — not an infrastructure provisioner.

---

## Subject matter

**ACCEPTED OPERATOR INTENT:** Convert Terraform/IaC into representations supporting operational understanding of topology and relationships.

**LEVEL 1:** Codebase centers on AWS/Azure/GCP resource types, relationships, and iconography.

---

## Terraform / IaC consumption

### Ingest modes

| Mode | Code evidence | Runtime evidence |
|------|---------------|------------------|
| Saved topology JSON | Yes | **Level 3** (representative) |
| Pregenerated plan JSON + graph | Yes | **Level 2** (bastion; limitations) |
| Live Terraform directory | Yes | **Level 1** |
| Git remote source | Yes | **Level 1** |
| Terragrunt single/multi | Yes | **Level 1** |

### Terraform

**LEVEL 1:** Subprocess plan/graph; local backend override; Terraform Cloud `cloud {}` neutralization.

**LEVEL 2 (related):** Bastion planfile path exercised historically; primary Level 3 work used JSON replay (no live plan this cycle).

### OpenTofu

| Aspect | Level | Notes |
|--------|-------|-------|
| `--engine tofu` code path | 1 | `set_tf_binary()` |
| Replay + preflight with OpenTofu installed | **2** | v1.12.5 detected; JSON path does not call tofu binary |
| Live OpenTofu plan/graph | **1** | Not validated |

### Terragrunt

**LEVEL 1:** Detection, wrappers, fixtures, unit tests. Runtime end-to-end **not** validated (binary absent in ZEP-006 env).

---

## Infrastructure graph and topology

Pipeline: plan/graph or JSON → `graphmaker` → provider handlers → detection → diagram/HTML/JSON.

**LEVEL 3:** Representative fixtures produced topology that matched expected adjacency JSON and yielded meaningful draw/visualise outputs (resources/relationships inspected).

**Operational value:** Engineers can inspect declared connectivity without manually tracing HCL — for validated fixture classes.

---

## Cloud provider handling

### Detection (LEVEL 1)

`provider_detector.py`: `aws_`, `azurerm_`/related, `google_`; `SUPPORTED_PROVIDERS = ["aws","azure","gcp"]`.

### AWS — Level 3 (representative JSON-replay)

Validated families include:

- Bastion / VPC networking (NAT, IGW, SG, EC2)  
- Static website (S3 / CloudFront)  
- SNS / SQS / Lambda  
- API Gateway / Lambda  

`graphdata` matched expected fixtures exactly on these scenarios. **Not** an exhaustive AWS catalog claim. README “AWS full” remains marketing framing.

### Azure — Level 3 JSON-replay **existence**

AKS fixture: `draw` / `visualise` / `graphdata` succeeded; graphdata 14/14 keys, 0 mismatches; HTML contained AKS/VNet-related terms.

**Does not establish** parity with AWS, exhaustive Azure support, or production Azure readiness.

### GCP — Level 3 JSON-replay **existence**

Three-tier webapp + compute fixtures: exact graphdata matches; draw/visualise succeeded; HTML contained expected GCP terms.

**Does not establish** parity with AWS or exhaustive GCP support.

### Parity boundary

**Equal AWS/Azure/GCP feature parity is NOT established.** AWS has the deepest representative sample; Azure/GCP confirm multi-cloud handling **exists**.

---

## Resource classes

Presentation-layer mappings (icons/categories). Do not invoke cloud control planes.

---

## Infrastructure relationships

Derived from plan/graph and HCL metadata — not live cloud API discovery. Level 3 evidence shows relationships preserved in expected fixture graphs for tested scenarios.

Planfile path may show weaker enrichment than JSON replay (**CV-RT-004**). Mismatched plan/source labeling can mislead (**CV-RT-003**).

---

## Infrastructure visualization

| Output | Use | Evidence |
|--------|-----|----------|
| `draw` | Architecture review | Level 3 |
| `visualise` | Interactive exploration | Level 3 |
| `graphdata` | Programmatic topology | Level 3 |

**NOT IMPLEMENTED:** Formal inventory, operator runbooks, manager summaries.

---

## Tooling requirements

| Tool | Role | Validation note |
|------|------|-----------------|
| Python 3.11+ | Runtime | 3.14.3 used |
| Terraform 1.x | Live analysis | Present; live plan Level 1 |
| OpenTofu (optional) | `--engine tofu` | Level 2 replay/preflight |
| Graphviz on **PATH** | Diagrams | Required; **CV-RT-002** if missing from PATH |
| Git | Remote sources | Level 1 runtime |
| Terragrunt | TG layouts | Level 1 |

---

## Infrastructure analysis boundaries

| Does | Does not |
|------|----------|
| Parse declared IaC | Provision / `terraform apply` |
| Render topology | Live inventory API product |
| Multi-cloud declared resources (uneven) | Guarantee complete catalogs |
| Offline JSON/plan replay | Replace CMDB |

---

## Deferred / target capabilities

Resource Inventory, Operator Report, Manager Report — named targets only; **not defects**.

---

## Evidence gaps

- Live Terraform/OpenTofu plan of directories  
- Terragrunt runtime  
- Git URL ingest runtime  
- Provider parity / exhaustive catalogs  
- Production/customer deployments  
- Level 4 operational validation  

---

## Maturity statement

**Foundation / Baseline** infrastructure **analysis and visualization** tool (TerraVision-derived). Representative JSON-replay understanding is validated for selected AWS/Azure/GCP fixtures. Not deployment tooling, not inventory product, not PAPEV-complete.
