# StarDist

Nuclei instance segmentation on NuInsSeg with StarDist, by Maya Yassin Anwar (Member 3).

The final model is **P3**: original images with stain augmentation, trained for 100 epochs.

## Results

| Metric | Validation | Seen test | Unseen test | Better |
|---|---:|---:|---:|:---:|
| **PQ (main)** | 0.601 | 0.581 | 0.644 | Higher |
| AJI+ | 0.639 | 0.619 | 0.688 | Higher |
| F1 | 0.787 | 0.760 | 0.850 | Higher |
| Dice | 0.805 | 0.785 | 0.833 | Higher |
| IoU | 0.682 | 0.664 | 0.719 | Higher |
| Count MAE | 5.81 | 5.06 | 4.06 | Lower |
| Merges per image | 3.79 | 3.24 | 2.02 | Lower |
| Splits per image | 1.93 | 1.53 | 1.92 | Lower |

![Main metrics](evaluation/figures/01_main_metrics.png)

![Error examples](evaluation/figures/09_error_examples.png)

Green is the ground truth and red is StarDist.

## Files

| Path | Contents |
|---|---|
| `nucleivision-runa-stardist.ipynb` | Finished notebook with all outputs |
| `evaluation/StarDist_P3_evaluation_report.pdf` | Evaluation report |
| `evaluation/figures/` | Evaluation figures |
| `results/tables/` | Metrics, training history and per-image scores (CSV) |
| `results/run_details.json` | Settings of the run |
| `results/stardist_runA_results.zip` | Full output: weights, predictions, tables and figures |

In the results, `winner` is P3 and `baseline` is P0 (original images).

## Run it

1. Open the notebook on Kaggle with **GPU T4 x2** and Internet on.
2. Add two inputs: the team files (`splits/` and `src/`) and [NuInsSeg](https://www.kaggle.com/datasets/ipateam/nuinsseg).
3. Run all cells. The full run took 1.9 hours.

## Notes

- One training seed, so small differences may be random.
- The seen test can share slides with training.
