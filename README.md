# Plankton Image Classification on ZooLake

**Sample-efficient and rotation-robust classification of 35 plankton classes**, comparing classical models on morphology features, CNNs trained from scratch and fine-tuned EfficientNet.

> Course team project for **CS 464 – Introduction to Machine Learning** at Bilkent University (Fall 2026).
> Team: Kerem Emre Bayrak, Deniz Can Yoldaş, Mehmet Mert Suci, Osman Kaan Kasap.

![EfficientNet-B0 learning curves](zoolake-grouped/results/completion/learning_curves.png)

## Holdout results (2,691 images)

| Model | Macro-F1 | Accuracy |
| --- | ---: | ---: |
| Logistic regression with morphology features | 0.6336 | 82.16% |
| Scratch CNN v2 | 0.6361 | 78.78% |
| DeepNet | 0.6245 | 80.86% |
| EfficientNet-B0, test-time augmentation | **0.7800** | **90.00%** |

**Stack:** Python · PyTorch · scikit-learn · XGBoost · OpenCV · Matplotlib

## My part (Mehmet Mert Suci)

From the commit history: the grouped ZooLake study with its locked holdout evaluation, the frozen fold map shared by the team, the three-seed EfficientNet validation and the progress report.

The dataset is [ZooLake](https://doi.org/10.3389/fmicb.2021.746297) (Kyathanahally et al., Eawag, CC BY 4.0). The raw images are not included in this repository. The TA asked us to continue with ZooLake instead of the Galaxy10 DECaLS dataset in our proposal.

## Current results

[Holdout comparison](zoolake-grouped/results/completion/README.md#frozen-evaluations) · [Learning curves](zoolake-grouped/results/completion/learning_curves.png) · [Validation scores](zoolake-grouped/results/completion/validation.csv) · [Per-class metrics](zoolake-grouped/results/completion/per_class.csv) · [Minority errors](zoolake-grouped/results/completion/minority_errors.csv)

The grouped study uses 12,556 training, 2,690 validation and 2,691 holdout images. The original EfficientNet-B0 evaluation reached 0.7800 test macro-F1. The follow-up evaluated the frozen classical, scratch v2 and DeepNet checkpoints on the same holdout. See the [selection records](zoolake-grouped/results/completion/selections/) and [reproduction commands](zoolake-grouped/results/completion/README.md#commands).

## Earlier work

[Deniz's shared-fold results](zoolake-grouped/results/deniz-common/README.md) compare morphology features in LR, SVM and XGBoost and show Grad-CAM examples for a separate EfficientNet-B0 validation run. The [TA's written feedback](zoolake-grouped/references/TA_DATASET_FEEDBACK.md) explains the change of dataset.

- [Updated progress report](zoolake-grouped/deliverable/progress_report.pdf) and [LaTeX source](zoolake-grouped/report/progress_report.tex)
- [Scratch CNN v2](zoolake-grouped/artifacts/scratch-v2-final/README.md) and its 24 validation runs
- [DeepNet and EfficientNetV2-S](zoolake-grouped/results/imbalance/README.md) with class-weighting results, checkpoints and reproduction commands

| Folder | Contents |
| --- | --- |
| [`zoolake-grouped/`](zoolake-grouped/README.md) | **Main project.** Grouped split, classical models, CNNs, rotation experiments, morphology features, progress report |
| [`legacy-provider-split/`](legacy-provider-split/README.md) | First baseline on the provider split. Reference only |

## Reproduction

Use `main` as the canonical checkout. The merged team commits remain in the history of `main`. Use the [completion protocol](zoolake-grouped/results/completion/README.md) for the additional experiments, [historical holdout](zoolake-grouped/results/final-study/README.md) for the original frozen B0 score and [shared split](folds.csv) for every grouped run.

From `zoolake-grouped`, restore the published folds with `python -m zoolake split --fold-map ../folds.csv` after the data audit. Re-solving the assignment can change the folds across machines. Run `python -m unittest discover -s tests -v` for the local checks.
