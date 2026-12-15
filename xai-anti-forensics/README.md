# TRACE: confined anti-forensic evasion of image forgery localisation, with explanation and defence analysis

Code, notebooks and results for the TRACE study. Every reported number is mapped to the notebook, checkpoint (SHA-256), data and settings that produced it in [`REPRODUCIBILITY.md`](REPRODUCIBILITY.md). Read that file first.

## Status

- The headline attack is the **masked Concealer (v16)**: its change is multiplied by the forgery mask, so nothing outside the forged region can change. Trained against the corrected **Supervisor v5**.
- The original Concealer (**v11**) and the alignment variants (**v12/v13**) are **retracted** as concealment or confinement results. Full-test checks showed v11 adds one fixed pattern to every image, its confinement ratio was 0.98, and its F1 drop came from background false alarms. They are kept in `notebooks/` and `REPRODUCIBILITY.md` as the negative-result record.
- Not included in this folder yet: the interactive demo and the paper source. Both still describe the retracted result and will be added after they are updated.

## Layout

| Path | Content |
|---|---|
| `REPRODUCIBILITY.md` | manifest: checkpoints with SHA-256, code-to-result map, run log, determinism notes, open gaps |
| `notebooks/` | Colab notebooks (outputs stripped). `colab_*` are the numbered experiments; `original_lab_notebook_cleaned.ipynb` is the June 2026 lab notebook (see the cell map in the manifest) |
| `results/` | `nb02` to `nb10` and the weak-detector diagnosis come from the original runs (retracted v11 Concealer, Supervisor v3). Kept for audit; **do not cite them as evidence of confinement or concealment**. All other files here are the December 2026 results for the v16 Concealer (seeds 1 to 3, attack comparison, explanation and detector, defence, diagnostics) with their environment records |
| `scripts/` | stand-alone evaluation and diagnosis scripts; `python scripts/make_figures.py` regenerates the figures from `results/` |
| `models/` | checkpoints are not stored in git; see `models/README.md` |
| `requirements.txt` | Python packages used |

## Running

All experiments run in Google Colab on a GPU (an A100 was used). Each notebook mounts Drive, unzips the processed dataset, checks that the checkpoint it loads matches the SHA-256 recorded in the manifest, and saves its results and an environment record (`*_environment.json`) next to its output.

Order of the current experiments: `colab_retrain_supervisor` (Supervisor v5), `colab_retrain_concealer_masked` then `..._round2` (Concealer v16), `colab_eval_v16_test` (single test evaluation), `colab_fair_attack_comparison`, `colab_explanation_detector_suppression`, `colab_retrained_defence`, `colab_defence_footprint_test`, `colab_ablations` and `colab_cross_architecture_transfer` (not yet run), and `colab_train_concealer_seed` for seeds 2 and 3 (forged region still detected after attack: 1.88%, 1.33%, 1.10% for seeds 1 to 3; clean 32.9%).

## Data

CASIA v2.0 and DEFACTO (copy-move, inpainting) are not redistributed. The processed split (6,735 train / 2,246 test, `manifest.json`) is built by the data-preparation cells of the original lab notebook (cells 5 to 11). Dataset licences apply.

## Known limitations

See section 6 of `REPRODUCIBILITY.md`. The main ones: black-box transfer to Mantra-Net, SPAN and ForensicsSAM not yet re-run for the new attack, and the original June notebook still being a chronological lab notebook rather than clean per-stage scripts.
