# Dataset downloads

The datasets used in the experiments are hosted on Google Drive. Download the image archive and the corresponding question annotations for the task you want to use.

| Task | Images | Question annotations |
|---|---|---|
| Single-image VQA | [Download ZIP — approximately 1.4 GB](https://drive.google.com/file/d/1Fwi7VClKAOQR-gzHsIC3S5vSBRqYpcom/view?usp=sharing) | [Download JSON](https://drive.google.com/file/d/1ojebYvlxt_4RJ_XGQ1wK2pMhNgpCxfUa/view?usp=sharing) |
| Temporal VQA | [Download ZIP — approximately 1.3 GB](https://drive.google.com/file/d/1O4Q99uoeqYLWexWM5v5_822roY-rxx_Y/view?usp=sharing) | [Download JSON](https://drive.google.com/file/d/1s7t1Zb4EKnexgx3c2vYchl0ZbVg1v3NB/view?usp=sharing) |

## Using the files

1. Download the image ZIP and matching JSON annotations for the same task.
2. Extract images without changing their filenames. Single-image annotations refer to `image`; temporal annotations refer to the ordered `image_1` and `image_2`.
3. Place the files on Google Drive at the locations expected by the selected Colab notebook. See the [execution instructions](../README.md#viewing-and-running-the-notebooks) for paths and requirements.

This directory contains the download guide only. Downloaded datasets remain local and are excluded from Git. The notebooks' existing paths have not been changed to point to this directory.

The links above provide the full datasets. The preliminary 200-image pilot uses its original smaller dataset.

## Dataset version

The datasets were generated before the random-generation and color-mapping corrections made on 12 December 2026. Some dolls annotated as `purple` could have been rendered gray. Questions depending on that color may therefore be inconsistent with the original images. The images and annotations used by the experiments have not been regenerated.

See the [post-generation correction note](https://github.com/palermoalfio94/SyntheticImageVQAGenerator/tree/main/Dataset#correction-after-dataset-generation) for details.

## Generation tools and examples

- [Dataset-generation pipeline](https://github.com/palermoalfio94/SyntheticImageVQAGenerator)
- [Rendered scenes and sample annotations](https://github.com/palermoalfio94/SyntheticImageVQAGenerator/tree/main/examples)
- [Question annotation formats](https://github.com/palermoalfio94/SyntheticImageVQAGenerator/tree/main/VQAGenerator#output-examples)

The same download links remain available in the generator repository.
