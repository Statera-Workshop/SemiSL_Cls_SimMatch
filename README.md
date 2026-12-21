# SemiSL_Cls_SimMatch

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `not_applicable (learning algorithm; trained model = perception classifier)` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36, fixed 10 % of the train crops labelled |
| Verdict | **pass** - converged, above the supervised-only reference |
| Metric | test top-1 (36 classes) = **0.9106** (reference: chance / trivial baseline = 0.8837) |
| Training loss, first 10 % → last 10 % | 1.54312 → 0.23413 |
| Compute | 0.07 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

SimMatch (Zheng et al. 2022): FixMatch + instance similarity to a labelled memory bank (EMA embeddings, temperature 0.1); the weak-view similarity, calibrated by the class pseudo-label (label unfolding), supervises the strong view (KL, weight 1). Workshop: no label aggregation step; 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/semisl.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/semisl.py --model simmatch
python - <<'EOF'
import json; print(json.load(open("runs/semi_simmatch/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
