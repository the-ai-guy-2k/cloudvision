# CloudVision — Representative Capability Validation

**ACI:** ACI-ZEP-006  
**Baseline:** `origin/main` @ `b3261a7`  
**Validation workspace:** `C:\cv_b3261a7`  
**Date:** 2026-08-23  
**Prior status (ZEP-005):** FUNCTIONAL WITH LIMITATIONS (Level 2 bastion)

---

## 1. Purpose

Advance selected capabilities from **Level 2 (runtime-validated)** toward **Level 3 (representative-input validated)** using meaningfully different repository fixtures. Assess AWS breadth, Azure/GCP multi-cloud existence (not parity), OpenTofu engine flag, and failure paths. No product code changes.

---

## 2. Environment

| Item | Value |
|------|-------|
| OS | Windows 10 amd64 |
| Python | 3.14.3 (venv at worktree) |
| Terraform | 1.15.5 |
| OpenTofu | 1.12.5 (installed for ZEP-006) |
| Terragrunt | Not installed |
| Graphviz | 15.0.0 (`C:\Program Files\Graphviz\bin`, PATH-augmented) |

---

## 3. Representative scenarios

All scenarios used **JSON tfdata replay** (no `terraform apply`; no live plan this cycle).

| ID | Provider | Input | Expected file | graphdata vs expected | visualise | draw |
|----|----------|-------|---------------|----------------------|-----------|------|
| R1 | AWS | `static-website-tfdata.json` | `expected-static-website.json` | 8/8 keys, 0 mismatches | HTML 443 KB OK | PNG 208 KB OK |
| R2 | AWS | `sns-sqs-lambda-tfdata.json` | `expected-sns-sqs-lambda.json` | 11/11, 0 mismatches | HTML 527 KB OK | PNG 317 KB OK |
| R3 | AWS | `api-gateway-rest-lambda-tfdata.json` | `expected-api-gateway-rest-lambda.json` | 7/7, 0 mismatches | HTML 436 KB OK | PNG 211 KB OK |
| R4 | Azure | `azure-aks-tfdata.json` | `expected-azure-aks.json` | 14/14, 0 mismatches | HTML 622 KB OK | PNG 413 KB OK |
| R5 | GCP | `gcp-three-tier-webapp-tfdata.json` | `expected-gcp-three-tier-webapp.json` | 34/34, 0 mismatches | HTML 433 KB OK | PNG 655 KB OK |
| R6 | GCP | `gcp-us1-compute-tfdata.json` | `expected-gcp-us1-compute.json` | 8/8, 0 mismatches | HTML 354 KB OK | PNG 165 KB OK |

**Prior Level 2 bastion** (ZEP-005) remains part of the AWS evidence set.

### Output correctness notes

- **graphdata:** Exact structural match to repository expected JSON for every representative scenario.  
- **visualise HTML spot checks:** expected terms present (e.g. S3/CloudFront; SNS/SQS/Lambda; Azure AKS/VNet; GCP compute/SQL/VPC).  
- **draw:** Non-empty PNGs produced for all scenarios.  
- Classification: **CORRECT FOR VALIDATED FIXTURE** for each listed scenario (JSON-replay path).

### Material diversity (AWS)

| Scenario | Distinct concern |
|----------|------------------|
| Bastion (prior) | VPC networking, NAT/IGW, bastion/EC2, SG |
| Static website | S3 + CloudFront (storage/CDN) |
| SNS/SQS/Lambda | Messaging + compute integration |
| API Gateway + Lambda | API edge + serverless |

---

## 4. Provider classification

| Provider | Result | Level advancement | Parity |
|----------|--------|-------------------|--------|
| **AWS** | Multiple distinct fixture families succeed for draw/visualise/graphdata | **Level 3** (JSON-replay visualization/topology) | N/A — strongest, not exhaustive |
| **Azure** | AKS fixture succeeds with exact graphdata match | **Level 3** for JSON-replay existence | **No parity** |
| **GCP** | Two fixtures succeed with exact matches | **Level 3** for JSON-replay existence | **No parity** |

Successful Azure/GCP execution supports: *multi-cloud handling exists*. It does **not** support equal feature parity.

---

## 5. OpenTofu assessment

| Check | Result |
|-------|--------|
| Install | OpenTofu v1.12.5 via winget (env setup only) |
| `--engine tofu` on JSON replay | Success; preflight reports `tofu` binary and version |
| Calls tofu binary on JSON path | No — “Will not call tofu binary” (expected for JSON replay) |
| Live tofu plan of directory | **Not tested** |

**Classification:** `--engine tofu` **Level 2** for replay/preflight; live OpenTofu analysis remains **Level 1 / not validated**.

---

## 6. Terragrunt assessment

Terragrunt binary not installed. Repository fixtures/tests exist.

**Classification:** **CODE-EVIDENCED ONLY (Level 1)** — unchanged.

---

## 7. Failure-path assessment

| Condition | Observation | Exit code | Implication |
|-----------|-------------|-----------|-------------|
| Missing source file | Clear `ERROR: [Errno 2] No such file...` | **1** | Failure obvious; automation-safe |
| Invalid JSON | Clear JSON parse ERROR | **1** | Failure obvious; automation-safe |
| Graphviz not on PATH | Clear ERROR for missing `dot` | **0** | **CV-RT-001 reconfirmed** — automation can false-succeed |

No product fixes applied.

---

## 8. Level advancement decisions

### Advanced to Level 3

- `draw` (JSON-replay representative set)  
- `visualise` (same)  
- `graphdata` (same)  
- AWS JSON-replay resource/topology interpretation (representative breadth)  
- Azure JSON-replay handling (existence — AKS fixture)  
- GCP JSON-replay handling (existence — two fixtures)

### Remain Level 2

- CLI startup  
- Graphviz rendering when PATH configured  
- `--engine tofu` replay/preflight  
- Pregenerated plan path (bastion; with limitations)

### Remain Level 1 / not validated

- Live Terraform directory plan  
- Live OpenTofu plan  
- Terragrunt runtime  
- Git URL ingest  
- Exhaustive provider coverage  
- Operational/production use

---

## 9. Primary function status (post ZEP-006)

**FUNCTIONAL WITH LIMITATIONS**

Confidence in the JSON-replay visualization/topology path is **strengthened** to Level 3 across AWS/Azure/GCP fixtures. High-severity environmental and exit-code risks (CV-RT-001/002) remain. Deferred Inventory/Operator/Manager reports remain out of scope (not defects).

---

## 10. Documentation impact (for ZEP-007)

| Topic | Suggested effect |
|-------|------------------|
| draw / visualise / graphdata | ADVANCE EXISTING CLAIM → Level 3 (JSON-replay) |
| Multi-cloud | QUALIFY — existence validated; parity not claimed |
| OpenTofu | QUALIFY — engine flag Level 2; live plan not validated |
| Exit code / Graphviz PATH | ADD VALIDATED LIMITATION |
| Profession docs | Deferred to ZEP-007 |

---

## 11. Artifacts produced on disk (validation workspace)

Under `C:\cv_b3261a7\zep006_out\`: per-scenario `*-graphdata.json`, `*-vis-*.html`, `*-draw-*.png`, plus failure/tofu outputs. Not committed (runtime scratch).
