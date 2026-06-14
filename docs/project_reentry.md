# Project Re-Entry

## Project

CloudVision

## Intent

Convert Infrastructure-as-Code into operational understanding.

Target outputs:

- Infrastructure Diagram
- Resource Inventory
- Operator Report
- Manager Report

## Current Truth

Baseline established.

CloudVision source is present in the workspace. Git repository is initialized with the GitHub remote connected. CloudVision branding is applied to project-facing documentation. The application runs locally and TerraVision diagram generation is validated.

## Next Truth

Determine enhancement path.

## Current Loop

PA Preparation

## Local Baseline

### Prerequisites

- Python 3.11+
- Terraform 1.x
- Graphviz (`dot` on PATH)
- Git

### Dependency Installation

```bash
cd cloudvision
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -e .
```

### Launch / Validation Commands

Application startup (preflight checks pass):

```bash
terravision --help
```

Generate an interactive HTML diagram (no cloud credentials required):

```bash
terravision visualise --source tests/json/bastion-tfdata.json --outfile baseline-test
```

Generate a PNG architecture diagram (no cloud credentials required):

```bash
terravision draw --planfile tests/json/bastion-plan.json --graphfile tests/json/bastion-graph.dot --source tests/fixtures/aws_terraform/static-website --outfile baseline-draw-test
```

Baseline validation on 2026-06-14 produced `baseline-test-aws.html` and `baseline-draw-test-aws.dot.png`.
