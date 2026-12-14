# Experimental results

This directory contains evaluation metrics, learning curves and qualitative examples.

## Metric summary

[summary.csv](summary.csv) lists the results of the pilots, single-image baseline, Jev and temporal models. The temporal baseline achieves 202/590 (34.24%), while the delta model achieves 223/590 (37.80%). Per-category scores are available for the [baseline](temporal_baseline_by_question_type.csv) and [delta model](temporal_delta_by_question_type.csv).

The main baseline has 3,589 correct answers out of 4,967 (72.26%); Jev has 3,547 out of 4,967 (71.41%). Jev uses candidate selection while the baseline generates free text, and image resolutions differ. The rows should not be interpreted as a comparison under identical protocols.

The temporal baseline uses the best validation checkpoint from epoch eight; the delta model uses the best checkpoint from epoch five.

## Figures

[figure_sources.json](figure_sources.json) maps each figure to its notebook output.

| Figure | Source and purpose |
|---|---|
| [Single-image learning curves](figures/single_image_learning_curve.png) | Main baseline: final training and validation losses |
| [Single-image prediction](figures/single_image_prediction.png) | Main baseline: qualitative prediction example |
| [Trained-model attention](figures/attention_trained.png) | Attention on an example after training |
| [Before/after attention](figures/attention_before_after.png) | Qualitative attention comparison using a reconstructed initialization and trained weights |
| [Temporal baseline learning curves](figures/temporal_baseline_learning_curve.png) | Two-stream temporal baseline: final training and validation losses |
| [Temporal baseline prediction](figures/temporal_baseline_prediction.png) | Qualitative before/after prediction from the evaluated temporal baseline |
| [Temporal delta learning curves](figures/temporal_learning_curve.png) | Three-stream delta model: training and validation losses |

Additional examples and detailed results are available in the notebooks.
