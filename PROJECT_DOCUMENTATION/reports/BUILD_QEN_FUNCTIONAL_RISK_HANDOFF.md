# CloudVision — Build QEN Functional Risk Handoff

**ACI:** ACI-ZEP-005 (origin) / **updated ACI-ZEP-006**  
**From:** Zepline / CAE (Repo Documentation Engine)  
**To:** Build QEN  
**Status:** Engineering-intelligence handoff — **NOT build authorization**  
**Baseline:** `origin/main` @ `b3261a7`  
**Validation workspace:** `C:\cv_b3261a7`

---

## PRIMARY FUNCTION STATUS

**FUNCTIONAL WITH LIMITATIONS**

**ZEP-006 update:** JSON-replay `draw` / `visualise` / `graphdata` advanced to **Level 3** across representative AWS, Azure, and GCP fixtures (exact graphdata matches). OpenTofu `--engine tofu` preflight/replay validated (Level 2). Live Terragrunt and live OpenTofu/Terraform plan paths remain unvalidated. High-severity CV-RT-001 / CV-RT-002 unchanged.

Zepline did **not** fix, refactor, or resolve any finding.

---

## Material Findings

### FINDING ID: CV-RT-001

**TITLE:** Preflight dependency failure exits with code 0  
**SEVERITY:** HIGH  
**CONFIDENCE:** CONFIRMED  
**AFFECTED PRIMARY FUNCTION:** Visualization / topology output (operator automation & CI gating)  
**EVIDENCE:** Runtime reproduction; `modules/helpers.py` `check_dependencies()` calls bare `exit()`  
**REPRODUCTION / OBSERVATION:** Remove Graphviz from PATH; run `terravision visualise --source tests/json/bastion-tfdata.json`. Prints red ERROR for missing `dot`; `$LASTEXITCODE` / process exit status is **0**.  
**ZEP-006 ADDITIONAL EVIDENCE:** Reproduced with `terravision draw` (same ERROR, exit **0**). Contrast: missing source file and invalid JSON correctly exit **1**.  
**EXPECTED BEHAVIOR:** Non-zero exit on fatal dependency failure.  
**OBSERVED / EVIDENCED BEHAVIOR:** Error message + exit code 0.  
**FUNCTIONAL IMPACT:** Scripts/CI can treat failed visualization runs as success; silent pipeline green.  
**AFFECTED COMPONENTS:** `modules/helpers.py` (`check_dependencies`, related `exit()` sites)  
**AFFECTED INPUT / PROVIDER / TOOLING:** Any missing `dot`/`gvpr`/`git`/terraform-or-tofu binary  
**KNOWN WORKAROUND:** Manually inspect stderr for ERROR; do not trust exit code alone  
**SCOPE BOUNDARY:** Not a deferred-report gap; affects existing primary path  
**BUILD QEN INVESTIGATION REQUIRED:** YES  
**DOCUMENTATION IMPACT:** ADD VALIDATED LIMITATION / QUALIFY EXISTING CLAIM (CLI reliability)

---

### FINDING ID: CV-RT-002

**TITLE:** Graphviz not on default Windows PATH blocks primary function  
**SEVERITY:** HIGH  
**CONFIDENCE:** CONFIRMED  
**AFFECTED PRIMARY FUNCTION:** `draw` / `visualise` rendering (and preflight for those commands)  
**EVIDENCE:** Graphviz 15.0.0 installed under `C:\Program Files\Graphviz` but `where dot` empty until PATH augmented; preflight fails  
**REPRODUCTION / OBSERVATION:** Fresh shell without Graphviz PATH → preflight ERROR for `dot`  
**EXPECTED BEHAVIOR:** Documented dependency on PATH; install alone insufficient if installer skips PATH  
**OBSERVED / EVIDENCED BEHAVIOR:** Install present, PATH absent → primary function blocked until PATH fixed  
**FUNCTIONAL IMPACT:** Operator cannot generate diagrams without PATH configuration  
**AFFECTED COMPONENTS:** Preflight / Graphviz rendering path  
**AFFECTED INPUT / PROVIDER / TOOLING:** Windows Graphviz install  
**KNOWN WORKAROUND:** Add `C:\Program Files\Graphviz\bin` to PATH for session/user  
**SCOPE BOUNDARY:** Environmental prerequisite — still material to primary function  
**BUILD QEN INVESTIGATION REQUIRED:** YES (docs/installer guidance; optional PATH diagnostics)  
**DOCUMENTATION IMPACT:** ADD VALIDATED LIMITATION / QUALIFY EXISTING CLAIM (tooling requirements)

---

### FINDING ID: CV-RT-003

**TITLE:** Mismatched `--planfile` and `--source` produces correct plan topology with misleading source footer  
**SEVERITY:** MEDIUM  
**CONFIDENCE:** CONFIRMED  
**AFFECTED PRIMARY FUNCTION:** Operational understanding / trustworthiness of diagram metadata  
**EVIDENCE:** Re-entry-style command used bastion plan/graph with `static-website` source; PNG shows bastion VPC topology; footer cites `static-website`  
**REPRODUCTION / OBSERVATION:**

```text
terravision draw --planfile tests/json/bastion-plan.json \
  --graphfile tests/json/bastion-graph.dot \
  --source tests/fixtures/aws_terraform/static-website \
  --outfile zep005_out/zep005-draw
```

**EXPECTED BEHAVIOR:** Diagram metadata should not imply topology originated from an unrelated source tree, or docs must warn about plan/source pairing  
**OBSERVED / EVIDENCED BEHAVIOR:** Topology follows plan; label follows `--source` path  
**FUNCTIONAL IMPACT:** Operator may misattribute architecture to wrong IaC tree  
**AFFECTED COMPONENTS:** Drawing footer/source labeling; CLI input composition  
**AFFECTED INPUT / PROVIDER / TOOLING:** Pregenerated plan + separate source directory  
**KNOWN WORKAROUND:** Keep `--source` consistent with plan origin; prefer matching tfdata JSON replay  
**SCOPE BOUNDARY:** Not Inventory/report absence  
**BUILD QEN INVESTIGATION REQUIRED:** YES  
**DOCUMENTATION IMPACT:** ADD VALIDATED LIMITATION / QUALIFY EXISTING CLAIM

---

### FINDING ID: CV-RT-004

**TITLE:** Pregenerated plan+mismatched source path yields weaker enrichment than tfdata replay  
**SEVERITY:** MEDIUM  
**CONFIDENCE:** CONFIRMED  
**AFFECTED PRIMARY FUNCTION:** Relationship/topology interpretation quality  
**EVIDENCE:** Same bastion plan path produced `tv_blank.empty` placeholders and fewer placement links vs JSON-replay `draw`/`visualise`  
**REPRODUCTION / OBSERVATION:** Compare console enriched graphs of Run A vs Run B in `FUNCTIONAL_RUNTIME_VALIDATION.md`  
**EXPECTED BEHAVIOR:** Plan-based path should preserve comparable relationship richness when inputs are valid  
**OBSERVED / EVIDENCED BEHAVIOR:** Enrichment quality differs materially by input mode  
**FUNCTIONAL IMPACT:** Diagrams may omit or weaken relationships depending on ingest mode  
**AFFECTED COMPONENTS:** Enrichment pipeline / planfile ingest vs JSON replay  
**AFFECTED INPUT / PROVIDER / TOOLING:** `--planfile`/`--graphfile` path  
**KNOWN WORKAROUND:** Prefer validated tfdata JSON replay when available  
**SCOPE BOUNDARY:** Limitation of existing capability, not deferred reports  
**BUILD QEN INVESTIGATION REQUIRED:** YES  
**DOCUMENTATION IMPACT:** QUALIFY EXISTING CLAIM / ADD VALIDATED LIMITATION

---

### FINDING ID: CV-RT-005

**TITLE:** Windows path-separator assumptions fail module-path unit tests  
**SEVERITY:** MEDIUM  
**CONFIDENCE:** CONFIRMED (test failure); POTENTIAL (product impact if string endswith used for semantics)  
**AFFECTED PRIMARY FUNCTION:** Module resolution / Windows developer confidence  
**EVIDENCE:** `tests/fileparser_unit_test.py` asserts `endswith(".terraform/modules/registry_vpc")` fails when path uses `\`  
**REPRODUCTION / OBSERVATION:** 2 failed tests on Windows Python 3.14; 478 others passed  
**EXPECTED BEHAVIOR:** Cross-platform path handling in tests and product  
**OBSERVED / EVIDENCED BEHAVIOR:** POSIX-separator assertions fail on Windows  
**FUNCTIONAL IMPACT:** Test suite red on Windows; possible string-based path fragility  
**AFFECTED COMPONENTS:** `fileparser` tests; possibly path comparisons in module loading  
**AFFECTED INPUT / PROVIDER / TOOLING:** Windows  
**KNOWN WORKAROUND:** Run tests on POSIX CI; use `os.path`/`Path` comparisons in tests  
**SCOPE BOUNDARY:** Not deferred feature absence  
**BUILD QEN INVESTIGATION REQUIRED:** YES  
**DOCUMENTATION IMPACT:** ADD VALIDATED LIMITATION (Windows test posture)

---

### FINDING ID: CV-RT-006

**TITLE:** Runtime CLI identity remains TerraVision while package/docs brand CloudVision  
**SEVERITY:** LOW  
**CONFIDENCE:** CONFIRMED  
**AFFECTED PRIMARY FUNCTION:** Product identity / operator clarity (not diagram correctness)  
**EVIDENCE:** `--help` text and ASCII banner say TerraVision; `pyproject` description says CloudVision; package name `terravision`  
**REPRODUCTION / OBSERVATION:** `terravision --help`  
**EXPECTED BEHAVIOR:** Consistent CloudVision branding if product-facing rename intended  
**OBSERVED / EVIDENCED BEHAVIOR:** Mixed TerraVision runtime identity  
**FUNCTIONAL IMPACT:** Confusion only; primary analysis still works  
**AFFECTED COMPONENTS:** CLI help/banner; package naming  
**AFFECTED INPUT / PROVIDER / TOOLING:** N/A  
**KNOWN WORKAROUND:** Document TerraVision-derived identity  
**SCOPE BOUNDARY:** Provenance/branding — not a report-gap defect  
**BUILD QEN INVESTIGATION REQUIRED:** Optional  
**DOCUMENTATION IMPACT:** NONE / QUALIFY EXISTING CLAIM (already known provenance)

---

## NON-BLOCKING LIMITATIONS

| Item | Notes |
|------|-------|
| Inventory / Operator / Manager reports | Deferred scope — **not defects** |
| Equal AWS/Azure/GCP parity | Scope boundary — Azure/GCP runtime not exercised this cycle |
| OpenTofu binary absent | Code path evidenced; runtime NOT VALIDATED |
| Terragrunt binary absent | Code/tests evidenced; one integration test failed for missing binary |
| Bedrock AI annotation test | Requires AWS credentials — environment blocker |
| Module output resolution warnings | 3 unit failures — investigate separately |
| Package remains `terravision` 0.43.0 | Inherited identity |

---

## UNTESTED RISK AREAS

- Live `terraform init/plan` of fixture directories (non-replay)
- Git URL source ingestion
- Azure/GCP coverage beyond the ZEP-006 fixture sample (parity still unproven)
- Terragrunt multi-module runtime
- Live OpenTofu plan/graph (engine flag on JSON replay only)
- Full `tests/integration_test.py` suite
- Docker image execution of CloudVision baseline
- Large/complex real customer IaC

### ZEP-006 evidence that reduced some prior “untested” gaps

- Azure AKS + GCP three-tier/compute JSON-replay paths: **runtime OK** (existence, not parity)
- `--engine tofu` preflight detection + JSON-replay success with OpenTofu 1.12.5 installed

---

## BUILD QEN PRIORITY ORDER

| Priority | Finding | Title |
|----------|---------|-------|
| **P1** | CV-RT-001 | Preflight `exit()` → exit code 0 (**strengthened ZEP-006**) |
| **P1** | CV-RT-002 | Graphviz PATH blocks primary function on Windows |
| **P2** | CV-RT-003 | Misleading source footer when plan/source mismatch |
| **P2** | CV-RT-004 | Weaker enrichment on planfile path vs tfdata replay |
| **P2** | CV-RT-005 | Windows path separator test/product fragility |
| **P3** | CV-RT-006 | TerraVision runtime branding vs CloudVision docs |
| **INFORMATIONAL** | — | Deferred reports/parity; remaining untested live paths |

**ZEP-006:** No new finding IDs. No severity changes. CV-RT-001 confidence remains CONFIRMED with additional reproduction.

No **P0** (primary function not fully blocked when prerequisites met).

---

## Build QEN Verification Reminder

Before implementation, Build QEN must:

1. Establish its own Current Truth against `b3261a7` (or authorized tip)
2. Independently reproduce findings
3. Not treat this handoff as authorization to change product code
4. Not confuse deferred Inventory/report targets with defects
