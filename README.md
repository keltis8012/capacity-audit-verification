# Capacity-audit verification artifact

Manuscript: **"How Many Calls Is a Ranking Worth? Capacity-Constrained Evaluation of Dropout Prediction"** (IEEE Access, Access-2026-58773).

This repository contains the OULAD weekly-policy implementation and verification code from the initial submission. Release `v1.3-access-r1` adds revision notes for the resubmission. The manuscript and Supplementary Materials are not posted here yet; they are handled through the journal submission.

## Revision note (v1.3-access-r1)

Release `v1.2-m2-m8` is retained unchanged as the initial-submission snapshot. Some values in that snapshot and in its README/outputs are superseded by the completed analyses in the revision:

- **Completed 2x2 swap decomposition (unified protocol):** base 0.428 (height 0.1096), swap 0.196 (0.1277), observed 0.272 (0.0615); interaction +0.0766 in position [0.0571, 0.0973] and -0.0662 in height [-0.0741, -0.0571]. The earlier three-cell note (base 0.431, swap 0.200) used different functionals and is superseded.
- **Main peaks:** OULAD pooled peak 0.0385 (cluster-t 95% CI [0.0346, 0.0423]), height 0.1568 [0.1176, 0.1961]; XuetangX peak 0.2722, height 0.0615.
- **Module-level sensitivity (OULAD, 13 presentations in 7 modules):** leave-one-module-out peak 0.0366-0.0394 (height 0.142-0.180); seven-module cluster bootstrap (2,000 resamples) 95% percentile intervals 0.0330-0.0419 (position) and 0.115-0.209 (height). Primary inference remains at the presentation level.
- **Budget definitions:** nominal (N), tail-matched (M-tail), proportional matched-budget (M-prop), and fixed total budget (F) are distinct; M-prop is a matched-budget counterfactual, not a general bound.

## Repository contents

- `artifact/code/01_who_oulad.py` — OULAD weekly policy implementation (top-k and random arms; static-roster capacity rule and delivery gate).
- `artifact/naive/` — naive baseline checks (cumulative activity and recency).
- `artifact/data/` — frozen OULAD tables used by the initial verification.
- `verify.py`, `outputs/` — initial independent verification script and reports (from the v1.2 snapshot; see the revision note above for superseded values).
- `data_manifest.json`, `artifact/*MANIFEST.sha256` — frozen input/code manifests.

## Scope and limitations

- The repository does not redistribute raw XuetangX data (subject to platform terms) or raw OULAD VLE logs; it starts from frozen score/event tables.
- The revision's fixed-seed settings and new within-platform, budget-equivalence, swap and cluster analyses are documented in the manuscript and Supplementary Materials; scripts and derived outputs are available from the authors subject to the data terms.
- The manuscript PDF and Supplementary PDF are not uploaded here at this stage; they will be handled after acceptance.
