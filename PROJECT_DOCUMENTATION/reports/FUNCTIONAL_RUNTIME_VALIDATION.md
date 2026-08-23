# CloudVision — Functional Runtime Validation

**ACI:** ACI-ZEP-005  
**QEN:** Zepline  
**AIW:** CAE  
**Assessment date:** 2026-08-23  
**Evidence target level:** LEVEL 2 — Runtime-Validated (primary)

---

## 1. Purpose

Execute and inspect the primary CloudVision function on the exact remote baseline `b3261a7`:

Supported IaC → ingestion/processing → resource/relationship interpretation → topology/graph/visualization → operational infrastructure understanding

Commands assessed: `draw`, `visualise`, `graphdata`.

---

## 2. Authoritative Baseline

| Field | Value |
|-------|-------|
| Repository | `https://github.com/the-ai-guy-2k/cloudvision.git` |
| Implementation tip | `origin/main` @ `b3261a7` — *ACI-001 CloudVision Bootstrap Complete* |
| Documentation branch at start | `docs/repo-current-truth` @ `7901c09` |
| Maturity | Foundation / Baseline |
| Excluded work | Uncommitted ACI-002–007 evolution in CAE workspace — not used |

---

## 3. Evidence-Level Model

| Level | Meaning |
|-------|---------|
| LEVEL 1 | Repository-evidenced |
| LEVEL 2 | Runtime-validated (this ACI target) |
| LEVEL 3 | Representative-input validated |
| LEVEL 4 | Operationally validated |

Claims below are not advanced beyond the evidence produced here.

---

## 4. Validation Environment

| Item | Value |
|------|-------|
| Validation workspace | `C:\cv_b3261a7` (git worktree, detached HEAD `b3261a7`) |
| Why isolated | Protect dirty CAE working tree; Windows long-path failure on longer sibling path |
| OS | Windows 10 (build 26200), amd64 |
| Python | 3.14.3 (`C:\Users\tim\AppData\Local\Programs\Python\Python314\python.exe`) |
| Install method | `python -m venv .venv` then `pip install -e .` |
| Package installed | `terravision==0.43.0` (editable) |
| Terraform | v1.15.5 (WinGet) |
| OpenTofu | Not installed |
| Terragrunt | Not installed |
| Graphviz | 15.0.0 at `C:\Program Files\Graphviz\bin` — **not on default PATH** |
| Git | Present |
| Product code modified | **No** |

Note: First worktree attempt under a long path failed (`Filename too long` nested fixture). Short path `C:\cv_b3261a7` succeeded after enabling `core.longpaths` for checkout.

---

## 5. Bootstrap Result

| Step | Result |
|------|--------|
| Worktree at `b3261a7` | Success (`C:\cv_b3261a7`) |
| `pip install -e .` | Success |
| Console script | `terravision.exe` available in venv |
| Graphviz on default PATH | **Fail** until PATH augmented for session |
| Dirty CAE tree | Untouched (still dirty with ACI-002–007 files) |

---

## 6. CLI Startup

| Check | Result |
|-------|--------|
| `terravision --version` | `terravision, version 0.43.0` |
| `terravision --help` | Lists `draw`, `graphdata`, `visualise` |
| Command help | Options include `--engine [auto\|terraform\|tofu]`, planfile/graphfile, annotate |
| Preflight | Detects `dot`, `gvpr`, `git`, `terraform` when Graphviz is on PATH |
| Branding | Help/banner still say **TerraVision** (not CloudVision) |

**Classification:** RUNTIME VALIDATED

---

## 7. Controlled Input

| Input | Role |
|-------|------|
| `tests/json/bastion-tfdata.json` | Primary JSON replay for `visualise` + `graphdata` (+ alternate `draw`) |
| `tests/json/bastion-plan.json` + `tests/json/bastion-graph.dot` | Pregenerated plan path for `draw` (matches re-entry recipe) |
| `tests/fixtures/aws_terraform/static-website` | `--source` paired with bastion plan/graph (re-entry pairing) |
| `tests/json/bastion-expected.json` | Expected enriched graph for correctness check |

**No** `terraform apply`. Analysis only. Live `terraform init/plan` of a fixture directory was **not** exercised this cycle (replay/pregenerated paths used).

Expected topology (bastion fixture): AWS VPC with public/private subnets across AZs, IGW, NAT/EIP, bastion EC2, private EC2 + IAM, security groups, route tables.

---

## 8. draw Assessment

### Run A — re-entry-style (plan + graph + static-website source)

```text
terravision draw --planfile tests/json/bastion-plan.json \
  --graphfile tests/json/bastion-graph.dot \
  --source tests/fixtures/aws_terraform/static-website \
  --outfile zep005_out/zep005-draw
```

| Field | Result |
|-------|--------|
| Exit | 0 |
| Artifact | `zep005_out/zep005-draw-aws.dot.png` (482,687 bytes) |
| Type | PNG architecture diagram |
| Non-empty | Yes |
| Resources | Bastion/VPC/subnet/IGW/NAT/EC2/IAM visible in PNG |
| Relationships | Present; enrichment weaker than JSON-replay path (`tv_blank.empty` placeholders observed in console graph) |
| Footer source label | Reports `static-website` while topology is bastion plan — **misleading labeling** |
| Warnings | None blocking |

### Run B — matching JSON replay

```text
terravision draw --source tests/json/bastion-tfdata.json \
  --outfile zep005_out/zep005-draw-tfdata
```

| Field | Result |
|-------|--------|
| Exit | 0 |
| Artifact | `zep005-draw-tfdata-aws.dot.png` (484,821 bytes) |
| Notes | Cleaner enrichment alignment with expected bastion graph |

**Classification:** RUNTIME VALIDATED (with limitations on mismatched plan/source pairing)

---

## 9. visualise Assessment

```text
terravision visualise --source tests/json/bastion-tfdata.json \
  --outfile zep005_out/zep005-visualise
```

| Field | Result |
|-------|--------|
| Exit | 0 |
| Artifact | `zep005-visualise-aws.html` (574,595 bytes) + companion `.dot` |
| Type | Self-contained interactive HTML |
| Content inspection | Contains bastion, vpc, subnet, nat, internet, ec2, security; SVG/canvas present |
| Provider detection | AWS (21 resources) |
| Meaningful understanding | Yes — topology and relationships usable |

**Classification:** RUNTIME VALIDATED

---

## 10. graphdata Assessment

```text
terravision graphdata --source tests/json/bastion-tfdata.json \
  --outfile zep005_out/zep005-graphdata.json
```

| Field | Result |
|-------|--------|
| Exit | 0 |
| Artifact | `zep005-graphdata.json` (5,796 bytes) |
| Parseable JSON | Yes |
| Nodes | 36 keys |
| Edges | 61 adjacency references |
| Bastion/VPC present | Yes |
| Match to `bastion-expected.json` | Keys and values **exact match** (0 mismatches) |

**Classification:** RUNTIME VALIDATED (advances prior bootstrap gap where `graphdata` lacked independent runtime evidence)

---

## 11. Output Correctness

| Capability | Execution success | Functional correctness |
|------------|-------------------|------------------------|
| `visualise` (bastion tfdata) | Yes | **CORRECT FOR VALIDATED FIXTURE** |
| `graphdata` (bastion tfdata) | Yes | **CORRECT FOR VALIDATED FIXTURE** |
| `draw` (bastion tfdata) | Yes | **CORRECT FOR VALIDATED FIXTURE** |
| `draw` (bastion plan + static-website source) | Yes | **CORRECT WITH LIMITATIONS** — topology reflects plan; footer/source label and enrichment quality can mislead |

---

## 12. Test-Suite Result

Command:

```text
python -m pytest tests/ -v --ignore=tests/integration_test.py
```

| Metric | Value |
|--------|-------|
| Collected | 485 |
| Passed | 478 |
| Failed | 7 |
| Duration | ~5.4s |

### Failures (evidence, not fixed)

| Test | Observation |
|------|-------------|
| `fileparser_unit_test` ×2 | `endswith(".terraform/modules/...")` fails on Windows `\` paths — **test assumes POSIX separators** |
| `test_ai_annotations::test_us2_live_bedrock...` | Requires AWS credentials; exits when absent |
| `test_module_output_resolution` ×3 | Unexpected `Cannot resolve` warnings on local module paths |
| `test_tgwrapper::test_terragrunt_full_pipeline` | Terragrunt binary not installed |

Integration suite (`tests/integration_test.py`) not run (network/live Terraform cost; out of minimum Level-2 fixture scope).

---

## 13. Capability Evidence Classification

| Capability | Classification |
|------------|----------------|
| CLI startup | RUNTIME VALIDATED |
| IaC ingestion (JSON replay / pregenerated plan) | RUNTIME VALIDATED |
| IaC ingestion (live terraform init/plan directory) | CODE-EVIDENCED ONLY |
| IaC ingestion (Terragrunt) | CODE-EVIDENCED ONLY (binary absent) |
| IaC ingestion (OpenTofu `--engine tofu`) | CODE-EVIDENCED ONLY (binary absent) |
| `draw` | RUNTIME VALIDATED |
| `visualise` | RUNTIME VALIDATED |
| `graphdata` | RUNTIME VALIDATED |
| Resource interpretation (AWS bastion fixture) | RUNTIME VALIDATED |
| Relationship/topology interpretation | RUNTIME VALIDATED |
| Graphviz/rendering | RUNTIME VALIDATED (when on PATH); PARTIALLY RUNTIME VALIDATED for default Windows PATH |
| Test suite (unit/non-integration) | PARTIALLY RUNTIME VALIDATED (478/485) |
| Azure/GCP diagram runtime | CODE-EVIDENCED ONLY (not executed this cycle) |
| Git remote source runtime | NOT VALIDATED |

---

## 14. Primary Functionality Risk Summary

Primary function status for validated fixture paths: **FUNCTIONAL WITH LIMITATIONS**.

Material risks (details in Build-QEN handoff):

1. Graphviz missing from PATH blocks primary visualization — CONFIRMED
2. Dependency failure uses bare `exit()` → process exit code **0** — CONFIRMED
3. Mismatched `--planfile`/`--source` can label diagrams with wrong source path — CONFIRMED
4. Pregenerated plan path may produce weaker enrichment than tfdata replay — CONFIRMED
5. Windows path-separator assumptions in module path tests — CONFIRMED (test); product impact potential
6. Terragrunt / OpenTofu / live plan / non-AWS providers unvalidated at runtime this cycle — POTENTIAL / untested areas

Deferred Inventory/Operator/Manager reports are **scope boundaries**, not defects.

---

## 15. Claims Advanced (to Level 2)

- CLI starts and exposes `draw` / `visualise` / `graphdata` with `--engine`
- Bastion JSON-replay path produces correct graphdata vs expected fixture
- `visualise` produces non-empty interactive HTML with expected resource terms
- `draw` produces non-empty PNG representing bastion topology
- Preflight detects Graphviz/Terraform/Git when tools are available

---

## 16. Claims Remaining Code-Evidenced

- Live Terraform directory analysis end-to-end
- Terragrunt single/multi-module runtime
- OpenTofu engine runtime
- Azure/GCP fixture runtime diagrams
- Git URL source clone path
- AI annotation backends (Bedrock/Ollama/REST)

---

## 17. Contradictions

| Topic | Finding |
|-------|---------|
| Help identity | Product docs brand CloudVision; runtime help/banner still TerraVision |
| Exit status | Fatal dependency ERROR message with exit code 0 contradicts operator expectation of failure status |
| Re-entry draw recipe | Uses bastion plan with static-website source — works for bastion topology but footer implies static-website |

No contradiction found that `draw`/`visualise`/`graphdata` are unimplemented at `b3261a7`.

---

## 18. Assessment Limitations

- Single primary fixture family (AWS bastion) — not Level 3 representative breadth
- No live `terraform plan` of fixture directories
- No Terragrunt/OpenTofu binaries
- Graphviz required PATH mutation for success on this host
- Integration tests not executed
- Professional docs not updated in this ACI

---

## 19. Recommended Next Assessment

1. Build-QEN review of P0/P1 findings (exit code; Graphviz PATH operator guidance)
2. Optional Level-3: Azure/GCP fixtures + one live Terraform plan path
3. Later Zepline: reconcile professional docs with Level-2 claim advances and validated limitations
4. Do not treat Inventory/report absence as defects
