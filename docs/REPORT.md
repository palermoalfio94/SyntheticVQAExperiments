# Multimodal Generative VQA on Synthetic 3D Scenes

- **Author:** Alfio Palermo
- **Group ID:** G17
- **Project ID:** 27
- **Course:** DLAMM
- **Experiments:** [SyntheticVQAExperiments](https://github.com/palermoalfio94/SyntheticVQAExperiments)
- **Dataset-generation tools:** [SyntheticImageVQAGenerator](https://github.com/palermoalfio94/SyntheticImageVQAGenerator)

## 1. Introduction and Objective

The project investigates generative Visual Question Answering (VQA) on synthetic 3D scenes. Given an image and a natural-language question, a multimodal model generates a textual answer. A temporal extension receives two ordered images and answers questions about changes between them.

The work combines dataset construction and model experimentation. A custom Python and Blender pipeline creates scenes, renders images, estimates visibility and generates question–answer annotations. These data are then used to train a single-image baseline and two temporal variants.

A small pilot was used to check learning behavior and explore question selection and optimization choices. The main experimental work then consists of the larger single-image experiment, model comparisons and attention analyses, and experiments on temporal pairs. The aim is to assess the usefulness of the generated datasets and examine the difficulties introduced by reasoning across two images.

## 2. Contribution and Added Value

### Dataset-generation pipeline

The generation tools are maintained in a separate repository and comprise three components:

1. **SceneMapGenerator:** a graphical tool for manual or random scene composition, grid-based placement, stacking and JSON export. Temporal generation produces two scene descriptions with one controlled change.
2. **BlenderAddon:** reconstructs scenes using the supplied object assets, configures rendering and exports RGB images and visibility metadata.
3. **VQAGenerator:** derives English questions and answers from scene metadata, using visibility checks and ambiguity rules to filter annotations.

The object catalog contains 14 types, including geometric shapes and everyday objects. Single-image questions cover attributes, attribute verification, choice, comparisons, counting, existence, logic, multi-hop reasoning, absolute positions, spatial relations and stacking. Temporal questions concern additions, removals, movements and color changes.

Visibility is estimated geometrically. The analyzer tests camera-facing mesh faces using ray casting and computes the fraction of tested faces that are visible. This is a face-based occlusion estimate, rather than a measurement of visible image pixels. The question generator uses structured metadata; it does not infer answers from rendered pixels.

### Experimental contribution

The experiments implement a generative model with frozen pretrained image and text encoders, trainable cross-attention and a Transformer answer decoder. The temporal extensions compare two visual streams with a three-stream representation containing an explicit feature difference. Additional experiments compare an external model and inspect attention before and after training.

## 3. Data Used

All training scenes are synthetic. Object configurations and scene descriptions determine the annotations, while Blender produces the corresponding images. Temporal pairs represent two discrete states, without an animation between them.

### Dataset sizes and splits

| Experiment | Images or pairs | Questions used | Test questions |
|---|---:|---:|---:|
| Main single-image experiment | 9,998 images | 49,668 | 4,967 |
| Temporal experiment | 4,766 pairs | 5,946 | 590 |

The main single-image experiment starts from 1,016,781 annotations and selects at most five questions per image. The split contains 7,998 training images, 999 validation images and 1,001 test images, corresponding to 39,744, 4,957 and 4,967 questions. Questions associated with the same image stay together.

For temporal data, connected pair groups sharing image or scene identifiers remain within one split. The saved split contains 4,773 training questions, 583 validation questions and 590 test questions. This grouping limits leakage through repeated scenes across splits.

Images are processed at 224 × 224 pixels for the generative baseline. Questions and answers are tokenized, and padded answer positions are ignored by the training loss. The notebooks also support caching frozen visual features.

### Downloads and data quality

The image archives and matching annotations are linked in the [dataset download section](../README.md#dataset-downloads). Images must retain their filenames because annotations refer to them by name. The pilot requires its original smaller dataset.

The released datasets predate corrections to random-generation bounds and Blender's color mapping. In the original renders, dolls annotated as `purple` could appear gray because the color was not explicitly mapped. Color-dependent questions involving those objects can therefore be inconsistent with the images. The fixes were made after dataset generation; the published datasets and experimental results were not regenerated. The [generator's correction note](https://github.com/palermoalfio94/SyntheticImageVQAGenerator/tree/main/Dataset#correction-after-dataset-generation) documents this limitation.

## 4. Methodology and Architecture

### Single-image baseline

The visual encoder is `google/vit-base-patch16-224-in21k`. Excluding its classification token, it produces 196 patch tokens with 768 features each. The question encoder is `distilbert-base-uncased`, which provides a sequence of 768-dimensional text representations. Both pretrained encoders remain frozen.

An eight-head cross-attention module uses the question representations as queries and the visual tokens as keys and values. The fused sequence conditions a two-layer Transformer decoder that generates the answer autoregressively. Training uses token-level cross-entropy, ignoring padded labels with value `-100`.

### Temporal baseline

Both images pass through the same frozen visual encoder. Two trainable 768-dimensional embeddings identify the before and after streams. Each embedding is added to every patch token in its corresponding image through broadcasting. This operation preserves the number of tokens: concatenating the two tagged sequences produces **392 × 768** visual features, rather than adding two extra tokens.

The question then attends to this combined sequence, and the decoder generates the answer using the same general fusion and decoding approach as the single-image model.

### Temporal delta extension

The delta variant computes the signed difference between the raw visual features:

```text
delta = after-image features − before-image features
```

The difference is calculated before adding the stream embeddings. Before, after and delta each receive their own trainable embedding. Concatenating the three tagged streams gives **588 × 768** visual features. The additional stream exposes patch-level changes explicitly, although it does not perform object tracking or establish object correspondences.

### Training protocol

The main single-image and temporal experiments use batch size 8, AdamW with learning rate `1e-4` and weight decay `1e-4`, a maximum of 30 epochs, and early stopping after five epochs without validation-loss improvement. The recorded seed is 42. The best validation checkpoint is selected for final evaluation. Frozen encoders are excluded from parameter updates; fusion, decoder and, where present, temporal embeddings are trainable.

The main single-image run stops after 22 epochs, with the best checkpoint at epoch 17. The temporal baseline stops after 13 epochs, with its best checkpoint at epoch eight. The saved delta training history stops after ten epochs, with its best checkpoint at epoch five. Preliminary overfitting checks in the notebooks are separate from these final-training runs.

### Additional analyses

The Jev experiment evaluates `jev-1.14.0` on the same selected single-image test questions without training it on this dataset. Jev selects from training-derived answer candidates and receives 280 × 280 images. The baseline generates free text and receives 224 × 224 images. These differences prevent interpreting the scores as a comparison under identical protocols.

Attention notebooks inspect selected examples after training and compare trained attention with a reconstructed initial state using the recorded seed. The initial state is not loaded from a saved epoch-zero checkpoint. These visualizations provide qualitative observations, rather than a causal explanation of predictions.

## 5. Results and Discussion

### Single-image experiments

Exact Match measures the proportion of generated answers matching the reference under the evaluation procedure implemented in the notebooks.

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

The table follows the category comparison presented in the exam slides. The main baseline answers 3,589 of 4,967 test questions correctly, while Jev answers 3,547. The baseline obtains higher scores on categories such as logic, choice and attribute verification; Jev obtains higher scores on absolute position, counting and multi-hop questions. The differences describe performance under the respective protocols rather than a controlled comparison of model architectures.

The main experiment supports the usefulness of the generated data for training a VQA baseline. The preliminary 200-image pilots served to check that the model could learn and to explore practical optimization choices; their saved notebooks remain available as development history, rather than primary results.

The small overall numerical gap between the baseline and Jev does not establish that one model is generally better: candidate selection, free generation and different image resolutions affect the comparison.

![Saved main single-image training and validation losses](../results/figures/single_image_learning_curve.png)

![Saved single-image prediction example](../results/figures/single_image_prediction.png)

### Temporal experiments

The two-stream baseline answers **202 of 590 questions correctly (34.24%)**. The delta result presented in the project presentation is **223 of 590 (37.80%)**, an increase of 21 correct answers, or 3.56 percentage points.

| Question type | Before/after baseline | With delta |
|---|---:|---:|
| Object added | 36 / 119 (30.25%) | 47 / 119 (39.50%) |
| Object removed | 50 / 131 (38.17%) | 46 / 131 (35.11%) |
| Object moved | 33 / 109 (30.28%) | 54 / 109 (49.54%) |
| Object changed color | 27 / 112 (24.11%) | 28 / 112 (25.00%) |
| Color transition | 56 / 119 (47.06%) | 48 / 119 (40.34%) |
| **Overall** | **202 / 590 (34.24%)** | **223 / 590 (37.80%)** |

The baseline counts are recorded in the [saved question-type breakdown](../results/temporal_baseline_by_question_type.csv). The delta counts above are transcribed from the project's presentation comparison.

The strongest improvement occurs for moved objects. Additions also improve, whereas removals and color transitions decline. Thus, explicit differences help some categories without producing a uniform benefit. These are individual runs; they do not establish statistical significance or robustness across seeds.

Temporal performance remains limited. The smaller question collection may contribute, but the experiments do not establish that insufficient data are the main cause. Perception errors, the representation of changes, annotation quality and answer specificity are further factors to investigate.

![Saved temporal baseline training and validation losses](../results/figures/temporal_baseline_learning_curve.png)

![Saved temporal baseline prediction example](../results/figures/temporal_baseline_prediction.png)

### Attention and error interpretation

![Saved attention comparison before and after training](../results/figures/attention_before_after.png)

Attention examples illustrate changes in how question tokens attend to visual patches. They complement quantitative evaluation but do not prove that the model uses a particular reasoning strategy.

Some temporal errors involve identifying the wrong object; others produce an incomplete reference, such as a generic object name where the annotation specifies a color or position. Exact Match treats a nonmatching answer as incorrect even when it partially identifies the intended object. Inspecting examples alongside the aggregate score helps distinguish these cases.

## 6. Conclusion and Limitations

The single-image experiment is the more successful part of the project: the custom tools generate usable VQA data, and the generative baseline achieves useful performance on the synthetic test set. The temporal experiments are less successful, but provide experience with ordered visual streams, learned temporal embeddings and explicit feature differences.

The work leaves room for improvements in the tools, data, experimental procedure and models. Its main limitations are the synthetic scene domain, restricted assets and language templates, historical color inconsistencies, a relatively small temporal question collection, and results from individual training runs. Performance on these data does not establish generalization to real images.

Future work could improve annotation consistency and data diversity, expand temporal questions, and compare before/after, delta and variants without temporal embeddings under controlled conditions. Repeated seeds would help assess result stability. Real-image evaluation and limited encoder fine-tuning would investigate transfer and perception quality.

## 7. Additional Information

### 7.1 Contribution Breakdown

This is an individual project by Alfio Palermo. The work includes the scene-generation tool, Blender rendering integration, automatic annotations, dataset construction, experimental notebooks, training and evaluation, model comparison, attention analysis and presentation of the results. AI assistance is disclosed separately below.

### 7.2 Use of Artificial Intelligence

Generative AI tools, including **ChatGPT and Codex**, were used as support during implementation, debugging, documentation, repository organization and presentation preparation. Assistance included code suggestions and fixes, explanations of implemented tensor operations, summaries of saved results, and drafting and revising documentation and slides. This report was also prepared with AI assistance.

Alfio Palermo is responsible for reviewing the submitted material, understanding the implemented methods and explaining the project decisions and results. The disclosure records assistance received; it does not imply that AI-generated code or interpretations are automatically correct.

### 7.3 Execution and Artifact Preservation

The submitted implementation remains in the executed notebooks under [`notebooks/`](../notebooks/). Their code, outputs and execution metadata have not been edited or rerun for repository preparation. The [technical README](../README.md#viewing-and-running-the-notebooks) describes their Colab execution requirements, dataset paths, checkpoint dependencies and API access for Jev.

Checkpoints are not distributed. Training can produce the weights required by the attention analyses. The package list records imported dependencies rather than a fully pinned reconstruction of each historical Colab environment. Consequently, rerunning in a different environment need not reproduce every saved value exactly.

The [results directory](../results/README.md) provides the provenance of the metrics and figures already collected in the repository. No new training or evaluation was performed to write this report.
