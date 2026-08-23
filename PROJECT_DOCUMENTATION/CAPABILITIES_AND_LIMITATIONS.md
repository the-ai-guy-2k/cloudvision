# CloudVision — Capabilities and Limitations

**Baseline:** `origin/main` @ `b3261a7` (*ACI-001 CloudVision Bootstrap Complete*)  
**Maturity:** Foundation / Baseline  
**Primary function status:** **FUNCTIONAL WITH LIMITATIONS**  
**Evidence sources:** ACI-ZEP-005 runtime validation; ACI-ZEP-006 representative validation  
**Package / CLI:** `terravision` 0.43.0 (TerraVision-derived)

This document answers:

1. **What can this published CloudVision version actually do?**  
2. **What can it not currently be relied upon to do?**

It is **not** a professional-discipline architecture paper. For deeper engineering analysis see [PROJECT_DOCUMENTATION/professions/](professions/).

---

## Evidence levels

| Level | Meaning |
|-------|---------|
| **LEVEL 1** | Repository-evidenced (source/config/docs) |
| **LEVEL 2** | Runtime-validated (executed under controlled conditions) |
| **LEVEL 3** | Representative-input validated (multiple meaningfully different scenarios) |
| **LEVEL 4** | Operationally validated (intended operational environment) — **not claimed** |

---

## What this version can do (validated)

CloudVision at `b3261a7` is a **local CLI** that consumes supported Terraform/IaC-related inputs and produces infrastructure **visualization and topology** outputs.

### Commands

| Command | What it produces | Evidence |
|---------|------------------|----------|
| `draw` | Static architecture diagram (e.g. PNG via Graphviz) | Level 3 (AWS/Azure/GCP fixtures) |
| `visualise` | Interactive HTML architecture diagram | Level 3 (AWS/Azure/GCP fixtures) |
| `graphdata` | Structured topology JSON (adjacency) | Level 3 (exact match to expected fixtures) |

CLI help exposes these commands plus `--engine [auto|terraform|tofu]`.

### Validated ingest modes

| Mode | Status |
|------|--------|
| JSON tfdata replay (`--source *.json`) | **Level 3** across AWS/Azure/GCP fixtures |
| Pregenerated plan + graph (`--planfile` / `--graphfile`) | **Level 2** (bastion scenario; limitations apply) |
| Live `terraform init/plan` of a directory | **Level 1** only (not runtime-validated this cycle) |
| Git URL source | **Level 1** only |
| Terragrunt | **Level 1** only |

### Cloud providers (runtime)

| Provider | Runtime evidence | Parity claim |
|----------|------------------|--------------|
| **AWS** | Multiple fixtures (bastion networking, S3/CloudFront, SNS/SQS/Lambda, API Gateway/Lambda) — **Level 3** for JSON-replay visualization/topology | Strongest coverage; **not** “complete catalog” |
| **Azure** | AKS fixture — `draw`/`visualise`/`graphdata` exact expected match — **Level 3 for JSON-replay path only** | **No parity** with AWS |
| **GCP** | Three-tier webapp + compute fixtures — exact expected match — **Level 3 for JSON-replay path only** | **No parity** with AWS |

Multi-cloud handling **exists** at runtime for the tested fixtures. Equal AWS/Azure/GCP support is **not** established.

### OpenTofu

`--engine tofu` is **runtime-validated** for JSON-replay paths: OpenTofu v1.12.5 detected in preflight; commands completed successfully. Live OpenTofu plan/graph of a directory was **not** exercised → treat live tofu analysis as **Level 1 / partial Level 2**.

### Graphviz rendering

Works when `dot` / `gvpr` are on `PATH` (**Level 2+**). Install alone is insufficient if PATH is not configured (see limitations).

---

## Capability evidence table

| Capability | Evidence level | Validation scenario(s) | Current status | Known limitation |
|------------|----------------|------------------------|----------------|------------------|
| CLI startup / help | Level 2 | `terravision --help/--version` | Works | Runtime branding still TerraVision |
| `draw` | **Level 3** | AWS×3 + Azure AKS + GCP×2 JSON fixtures; bastion plan path | Functional | Plan/source mismatch can mislabel footer; enrichment weaker on some plan paths |
| `visualise` | **Level 3** | Same multi-provider fixture set | Functional | Requires Graphviz on PATH |
| `graphdata` | **Level 3** | Exact match vs expected JSON for all representative fixtures + bastion | Functional | Fixture-based; live plan path not Level 3 |
| AWS resource/topology interpretation | **Level 3** | Bastion, static-website, SNS/SQS/Lambda, API Gateway/Lambda | Functional for tested classes | Not exhaustive resource catalog |
| Azure resource/topology interpretation | **Level 3** (JSON replay) | `azure-aks-tfdata` | Functional for tested fixture | Single fixture family; no parity claim |
| GCP resource/topology interpretation | **Level 3** (JSON replay) | three-tier + us1-compute | Functional for tested fixtures | Limited fixture sample; no parity claim |
| `--engine tofu` (JSON replay) | Level 2 | static-website / bastion with OpenTofu installed | Flag + preflight work | Live tofu plan not validated |
| Graphviz rendering | Level 2 | Successful PNG/HTML when PATH set | Functional when discoverable | Default Windows PATH often missing |
| Pregenerated plan ingest | Level 2 | Bastion plan+graph | Works with limitations | Footer/source labeling; enrichment quality |
| Live Terraform directory analysis | Level 1 | Code + fixtures present | Not runtime-validated here | — |
| Terragrunt | Level 1 | Code + fixtures + tests | Not runtime-validated | Binary not installed in ZEP-006 env |
| Git URL ingest | Level 1 | Documented / coded | Not runtime-validated | — |
| Formal Inventory output | — | Named target only | **Not implemented** | Deferred scope |
| Operator Report | — | Named target only | **Not implemented** | Deferred scope |
| Manager Report | — | Named target only | **Not implemented** | Deferred scope |

---

## What this version cannot be relied upon to do

### Validated limitations / risks (findings)

| ID | Limitation | Severity |
|----|------------|----------|
| **CV-RT-001** | Fatal dependency/preflight failure can return **exit code 0** (e.g. missing Graphviz). Automation may treat failure as success. Reconfirmed ZEP-006. | HIGH |
| **CV-RT-002** | Graphviz may be installed but **absent from default Windows PATH**, blocking diagrams until PATH is fixed. | HIGH |
| **CV-RT-003** | Diagram footer/source representation can be **misleading** when `--planfile` topology and `--source` path disagree. | MEDIUM |
| **CV-RT-004** | Some **planfile** ingest paths show **weaker enrichment** than matching tfdata JSON replay. | MEDIUM |
| **CV-RT-005** | Windows path-separator assumptions caused **unit test failures** in the validation environment. | MEDIUM |
| **CV-RT-006** | Runtime CLI help/banner still identify as **TerraVision** while docs brand CloudVision. | LOW |

### Not validated (do not assume)

- Live Terraform `init`/`plan` of arbitrary directories (this cycle used JSON replay / pregenerated inputs)
- Terragrunt end-to-end runtime
- Live OpenTofu plan execution (engine flag validated on replay only)
- Git URL clone ingest runtime
- Exhaustive Azure/GCP resource coverage
- Equal multi-cloud feature parity
- Full integration test suite (not executed)
- Production / operational deployment readiness
- PA / PE / PAPEV completion

### Test-suite snapshot (ZEP-005 env)

- **478** unit/non-integration tests passed  
- **7** failed (Windows path assertions, missing Bedrock credentials, missing Terragrunt, module-output warnings)  
- Integration suite **not** executed  

### Deferred / not implemented at `b3261a7`

These are **scope boundaries**, not runtime defects:

- Formal **Inventory** export product
- **Operator Report**
- **Manager Report**

---

## Operator quick guidance

1. Install Graphviz and ensure `dot` / `gvpr` are on `PATH`.  
2. Prefer matching JSON tfdata fixtures or consistent plan/source pairs.  
3. Do **not** trust exit code alone when ERROR is printed (CV-RT-001).  
4. Treat README “AWS full / Azure·GCP partial” as marketing context; rely on this document for validated scope.  
5. Expect package/CLI name `terravision` at this baseline.

---

## Related artifacts

| Artifact | Path |
|----------|------|
| Repository discovery | [reports/REPO_CURRENT_TRUTH_DISCOVERY.md](reports/REPO_CURRENT_TRUTH_DISCOVERY.md) |
| Verified intent | [reports/VERIFIED_SOLUTION_INTENT.md](reports/VERIFIED_SOLUTION_INTENT.md) |
| Runtime validation (ZEP-005) | [reports/FUNCTIONAL_RUNTIME_VALIDATION.md](reports/FUNCTIONAL_RUNTIME_VALIDATION.md) |
| Representative validation (ZEP-006) | [reports/REPRESENTATIVE_CAPABILITY_VALIDATION.md](reports/REPRESENTATIVE_CAPABILITY_VALIDATION.md) |
| Build QEN risk handoff | [reports/BUILD_QEN_FUNCTIONAL_RISK_HANDOFF.md](reports/BUILD_QEN_FUNCTIONAL_RISK_HANDOFF.md) |
