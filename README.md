# AGENT_Planning_CodeAsPolicies_Qwen7B

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `control.action_policy` |
| Learning paradigm (method) | multi-stage (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | 60 generated table-top tasks in a text simulator |
| Verdict | **pass** - above random feasible skills + 0.2, repeated replies equal |
| Metric | task success rate = **0.6167** (reference: chance / trivial baseline = 0.0725) |
| Compute | 0.041 GPU-h on one RTX 4090, seed 777 |


## Notes

Code as Policies (Liang et al. 2023): the model writes a Python program over the skill interface; checked against a list of allowed syntax before it runs; Qwen/Qwen2.5-7B-Instruct; 60 tasks, success for put / stack / tower / sort [0.53, 0.67, 0.4, 0.87]; at most 14 steps per robot; peak VRAM 14.3 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/agent4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/agent4.py --model code_as_policies
python - <<'EOF'
import json; print(json.load(open("runs/agt4_code_as_policies/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
