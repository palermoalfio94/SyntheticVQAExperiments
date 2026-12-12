# Saved results and provenance

These artifacts were obtained from the notebooks' existing saved outputs. No training, evaluation, API requests or notebook execution were performed to prepare this repository.

## Metric summary

[summary.csv](summary.csv) transcribes the saved final test summaries for the two pilots, the main single-image baseline, Jev and the two-stream temporal baseline. The temporal baseline achieves 202/590 (34.24%); [its question-type breakdown](temporal_baseline_by_question_type.csv) contains the detailed saved results. The separate three-stream delta extension retains an empty final-score field because its supplied notebook has no saved test output.

The main baseline has 3,589 correct answers out of 4,967 (72.26%); Jev has 3,547 out of 4,967 (71.41%). Jev uses candidate selection while the baseline generates free text, and image resolutions differ. The rows should not be interpreted as a comparison under identical protocols.

The pilot full-annotation row represents historical saved outputs. Its notebook source also includes later selection changes; the original file was not rewritten to reconcile that history. The two-stream temporal baseline includes final test results and uses its best checkpoint from epoch eight. The separate delta-extension notebook includes training history with a best checkpoint at epoch five but no saved final test output.

## Figures

Every PNG below was decoded directly from an existing notebook output, without redrawing or editing it. [figure_sources.json](figure_sources.json) records its notebook, zero-based cell index, PNG-output index and SHA-256 hash.

| Figure | Source and purpose |
|---|---|
| [Single-image learning curves](figures/single_image_learning_curve.png) | Main baseline: final training and validation losses |
| [Single-image prediction](figures/single_image_prediction.png) | Main baseline: saved qualitative prediction example |
| [Trained-model attention](figures/attention_trained.png) | Attention on an example after training |
| [Before/after attention](figures/attention_before_after.png) | Qualitative attention comparison using a reconstructed initialization and trained weights |
| [Temporal baseline learning curves](figures/temporal_baseline_learning_curve.png) | Two-stream temporal baseline: final training and validation losses |
| [Temporal baseline prediction](figures/temporal_baseline_prediction.png) | Saved qualitative before/after prediction from the evaluated temporal baseline |
| [Temporal delta learning curves](figures/temporal_learning_curve.png) | Three-stream delta extension: training history, rather than a final test result |

The original figure labels retain their saved language. Additional figures and detailed question-type results remain in the notebooks.

## Notebook preservation

[notebooks/manifest.json](../notebooks/manifest.json) identifies the eight original source files and their copied paths and hashes. The copies preserve all original bytes, including outputs and execution metadata. Renaming a notebook does not change its contents.
