# SyntheticVQAExperiments

Experiments on synthetic Visual Question Answering (VQA), from a small single-image pilot to a larger baseline, additional model analyses and an extension to temporal image pairs.

The dataset-generation pipeline lives in [SyntheticImageVQAGenerator](https://github.com/palermoalfio94/SyntheticImageVQAGenerator). This repository collects the experimental notebooks and their already-saved results.

**Project report:** [Objectives, methodology, results and discussion](docs/REPORT.md).

**Presentation:** [Exam slides (PDF)](docs/Presentazione_Track27_Alfio_Palermo_v2.pdf).

**Notebook preservation:** all eight notebooks are byte-for-byte copies of the original saved files. Only filenames and locations were changed. Code cells, text, outputs and execution metadata were not modified, and no notebook was rerun to prepare this repository. The notebooks and saved figures retain their original language.

## Experimental progression

| Stage | Purpose | Notebook |
|---|---|---|
| 1. Preliminary pilot | Check that the model learns and explore question-selection and optimization choices on 200 images | [Full annotations](notebooks/01_pilot/pilot_full_annotations.ipynb), [max-five selection](notebooks/01_pilot/pilot_max5_questions.ipynb) |
| 2. Single-image experiment | Train and evaluate the generative baseline on approximately 10k images | [Main baseline](notebooks/02_single_image_10k/baseline_10k.ipynb) |
| 3. Additional analysis | Compare an external model using a different answer protocol | [Jev comparison](notebooks/03_analysis/jev_comparison.ipynb) |
| 3. Additional analysis | Inspect attention in the trained baseline | [Trained-model attention](notebooks/03_analysis/attention_trained.ipynb) |
| 3. Additional analysis | Compare attention before and after training | [Before/after attention](notebooks/03_analysis/attention_before_after.ipynb) |
| 4. Temporal baseline | Evaluate ordered before/after image pairs | [Temporal baseline](notebooks/04_temporal_pairs/temporal_baseline.ipynb) |
| 4. Temporal extension | Add an explicit signed feature-difference stream | [Temporal delta model](notebooks/04_temporal_pairs/temporal_delta.ipynb) |

The analysis notebooks complement the main single-image experiment. They are not additional independently trained baseline models.

## Repository structure

```text
SyntheticVQAExperiments/
├── notebooks/
│   ├── 01_pilot/
│   │   ├── pilot_full_annotations.ipynb
│   │   └── pilot_max5_questions.ipynb
│   ├── 02_single_image_10k/
│   │   └── baseline_10k.ipynb
│   ├── 03_analysis/
│   │   ├── jev_comparison.ipynb
│   │   ├── attention_trained.ipynb
│   │   └── attention_before_after.ipynb
│   ├── 04_temporal_pairs/
│   │   ├── temporal_baseline.ipynb
│   │   └── temporal_delta.ipynb
│   └── manifest.json
├── results/
│   ├── README.md
│   ├── summary.csv
│   ├── temporal_baseline_by_question_type.csv
│   ├── figure_sources.json
│   └── figures/
├── docs/
│   ├── REPORT.md
│   └── Presentazione_Track27_Alfio_Palermo_v2.pdf
├── environment.yml
├── requirements.txt
├── .gitattributes
├── .gitignore
└── README.md
```

Datasets, checkpoints, feature caches, duplicate PDFs and temporary experiment outputs are not stored in this repository.

## Model

The single-image baseline uses two pretrained, frozen encoders:

- **Vision Transformer:** `google/vit-base-patch16-224-in21k`, with 224 × 224 image input and spatial patch tokens.
- **Text encoder:** `distilbert-base-uncased`, for the question tokens.

A trainable cross-attention module connects question and image representations. A Transformer decoder generates the answer as a token sequence. Training updates the multimodal components and decoder while leaving the encoders frozen.

The temporal baseline uses the same visual encoder for both images and combines two streams: before-image and after-image features, identified by learned temporal markers. The separate delta extension adds a third stream containing the signed feature difference **after − before**. Both feed the combined visual tokens into cross-attention and answer generation; their results are kept separate.

## Data and evaluation protocol

The figures below are taken from the saved notebook outputs.

| Experiment | Images or pairs | Questions used | Test questions |
|---|---:|---:|---:|
| Main single-image experiment | 9,998 images | 49,668 | 4,967 |
| Temporal experiment | 4,766 pairs | 5,946 | 590 |

The main single-image notebook starts from **1,016,781 annotations** and selects at most five questions per image. It uses an image-level split: 7,998 training images, 999 validation images and 1,001 test images. Questions for the same image stay in the same split.

The temporal notebook keeps pair groups, including connections through shared image/scene identifiers, within a single split. Its saved split contains 4,773 training questions, 583 validation questions and 590 test questions.

The evaluation reports Exact Match and additional breakdowns such as yes/no accuracy, question-type accuracy and counting metrics. These are measurements on the project's synthetic data, rather than external benchmark scores.

## Single-image results: comparison with Jev

The main single-image experiment is compared with Jev below, using the category breakdown presented in the exam slides. The pilot notebooks are preliminary checks of learning behavior and optimization choices, rather than headline experimental results.

| Question category | Example question | My model | Jev |
|---|---|---:|---:|
| Absolute position | Is the cup at the back? | 56.31% | 84.62% |
| Attribute | What color is the cup? | 87.50% | 74.11% |
| Attribute verification | Is the cup red? | 76.85% | 22.84% |
| Choice | Is the cup red or blue? | 92.56% | 78.87% |
| Comparative | Are there more cups than tori? | 78.40% | 76.85% |
| Counting | How many cups are there? | 58.11% | 71.74% |
| Existence | Is there at least one cup? | 76.92% | 75.69% |
| Logic | Is every cup on another object? | 94.14% | 66.36% |
| Multi-hop | What color is the object on the book? | 68.09% | 78.42% |
| Spatial relation | Is the cup behind the cone? | 75.93% | 73.15% |
| Stacking | Is the cup on the book? | 88.62% | 80.92% |
| **Overall Exact Match** | — | **72.26%** | **71.41%** |

The main baseline answers 3,589 of 4,967 test questions correctly; Jev answers 3,547 of the same selected test questions correctly. Jev uses candidate selection from 14 answers while the baseline generates free text; image resolutions also differ. These figures describe the two evaluation protocols and do not establish a ranking under identical conditions.

The temporal experiments are discussed in their [dedicated section](#temporal-baseline-and-delta-extension). Additional saved metrics and their provenance remain in [results/](results/README.md).

### Main single-image training

![Saved single-image training and validation loss curves](results/figures/single_image_learning_curve.png)

The saved training history stops after 22 epochs; the best validation checkpoint is from epoch 17. The reported test score uses the saved best-checkpoint evaluation.

### Jev comparison

The Jev notebook evaluates `jev-1.14.0` without training it on this dataset. It uses the same selected test questions but asks the model to choose from a catalog of answers derived from the training set.

This differs from the baseline's free-text generation. Jev also receives 280 × 280 images, while the baseline uses 224 × 224 images. The results are therefore a comparison between different protocols, not a fully matched model ranking.

### Attention analysis

![Saved comparison of attention before and after training](results/figures/attention_before_after.png)

The trained-model notebook visualizes attention on selected examples. The before/after notebook reconstructs the multimodal initialization using the recorded seed and compares it with trained weights; both versions share pretrained, frozen encoders. The initial state is reconstructed, rather than loaded from an epoch-zero checkpoint.

These figures are qualitative examples. Attention maps do not establish a causal explanation of an answer and do not replace evaluation over the full test set.

### Temporal baseline and delta extension

The **two-stream temporal baseline** has a saved final test result of **202/590 correct answers (34.24%)**. Its training stops after 13 epochs, with the best validation checkpoint at epoch eight. The test evaluation loads that checkpoint.

![Saved two-stream temporal baseline training and validation curves](results/figures/temporal_baseline_learning_curve.png)

| Temporal question type | Correct / total | Exact Match |
|---|---:|---:|
| Object added | 36 / 119 | 30.25% |
| Object changed color | 27 / 112 | 24.11% |
| Color transition | 56 / 119 | 47.06% |
| Object moved | 33 / 109 | 30.28% |
| Object removed | 50 / 131 | 38.17% |

The macro average across question types is 33.97%. These measurements are transcribed from the saved test output; see the [CSV breakdown](results/temporal_baseline_by_question_type.csv).

The separate **three-stream delta extension** records ten training epochs and a best validation checkpoint at epoch five. Its supplied notebook has no saved final test or metric outputs. The baseline's 34.24% is not attributed to this extension; the [delta training curve](results/figures/temporal_learning_curve.png) remains available separately.

## Dataset downloads

| Task | Images | Annotations |
|---|---|---|
| Single-image VQA | [ZIP, approximately 1.4 GB](https://drive.google.com/file/d/1Fwi7VClKAOQR-gzHsIC3S5vSBRqYpcom/view?usp=sharing) | [Questions JSON](https://drive.google.com/file/d/1ojebYvlxt_4RJ_XGQ1wK2pMhNgpCxfUa/view?usp=sharing) |
| Temporal VQA | [ZIP, approximately 1.3 GB](https://drive.google.com/file/d/1O4Q99uoeqYLWexWM5v5_822roY-rxx_Y/view?usp=sharing) | [Temporal questions JSON](https://drive.google.com/file/d/1s7t1Zb4EKnexgx3c2vYchl0ZbVg1v3NB/view?usp=sharing) |

Preserve image filenames: annotations reference them. The 200-image pilot uses its original smaller dataset; the links above refer to the full datasets, not an automatically reconstructed pilot subset. Use the original pilot data to reproduce that stage.

**Dataset limitation:** these datasets were generated before the generator's corrections on 12 December 2026. Some dolls labeled `purple` were rendered with a gray fallback material. The original images and annotations have not been regenerated. See the [generator's correction note](https://github.com/palermoalfio94/SyntheticImageVQAGenerator/tree/main/Dataset#correction-after-dataset-generation). The saved experimental results are retained on their original data and are not post-fix measurements.

## Viewing and running the notebooks

To review the work, open the notebooks on GitHub and inspect their saved outputs; no training or API request is required.

The notebooks were written for **Google Colab**, with Google Drive paths and GPU-based training. The saved training runs report a Tesla T4. An internet connection is needed to obtain the pretrained encoders.

[environment.yml](environment.yml) defines an optional supporting Conda environment using the dependencies in requirements.txt. The notebooks remain intended for Colab; this environment does not provide their Google Drive integration.

For execution:

1. Open a working copy of the selected notebook in Colab.
2. Provide its expected dataset on Drive. Review the early configuration cells for `PROJECT_DIR`, `DATA_DIR`, image/archive paths and checkpoint paths; training and attention notebooks default to `/content/drive/MyDrive/VQA`.
3. For baseline or temporal training, select a GPU runtime and execute cells in order. The notebooks include preliminary overfitting checks and final-training setup; distinguish those stages when interpreting outputs.
4. For attention analyses, first obtain the trained baseline checkpoint using the main training notebook. Checkpoints are not distributed here, so viewing saved figures is possible immediately but rerunning those analyses requires compatible weights.
5. For Jev, provide `TYPESAFE_API_KEY` through Colab Secrets or its hidden-input mechanism. The API evaluation cell sends requests to the external service and requires appropriate API access. The notebook does not require the baseline checkpoint.

[requirements.txt](requirements.txt) lists the third-party Python packages imported by the notebooks. It is not a pinned reconstruction of every historical Colab environment: the saved runs used different PyTorch/CUDA versions. Colab provides `google.colab`; installing the package list in an ordinary local environment does not supply the notebook's Drive integration.

The notebooks are historical saved artifacts. This repository verifies file preservation and extracts existing outputs; it does not claim that training has been rerun or that a fresh environment will reproduce every saved value exactly.

## AI tool usage disclosure

AI tools, including ChatGPT and Codex, were used as support tools for the project and its documentation. Repository organization and result summaries preserve the original saved notebooks unchanged.
