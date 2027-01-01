# WM_Robot_Genie

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `prediction.world_dynamics` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | LIBERO-Spatial demonstrations at 64 x 64 |
| Verdict | **pass** - converged, better than random latent actions |
| Metric | val PSNR of 8 future frames (dB) = **27.4172** (reference: chance / trivial baseline = 23.8492) |
| Training loss, first 10 % → last 10 % | 2.27178 → 0.45561 |
| Compute | 0.589 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Genie (Bruce et al. 2024): latent action model with 8 discrete actions learned from video alone, masked-token dynamics model; present frame repeated 22.69 dB, tokenizer alone 35.86 dB; 25.3 M parameters, 20000 steps, batch 32, 41391 train windows, 320 val windows; peak VRAM 7.6 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/rob4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/rob4.py --model genie
python - <<'EOF'
import json; print(json.load(open("runs/rob4_genie/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
