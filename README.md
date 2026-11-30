# TokenViz

Implementation accompanying **TokenViz: A Token-Level Visualization Framework for Program Analysis**.

## Overview

TokenViz maps source-code tokens to Word2Vec embeddings and reshapes each
embedding into a single-channel image block.
Three layout strategies, **Adaptive**, **Uniform**, and **Balanced**, organize
these blocks for visual models used in clone detection, code classification,
and software defect prediction.

The implementation supports clone detection, program classification, and both
within-project (WPDP) and cross-project (CPDP) defect prediction.

## Repository Structure

```text
TokenViz/
├── clone_detection/
│   ├── dataset/              # Clone-pair and code-fragment data
│   ├── nets/                 # Neural-network architectures
│   ├── experiment.py         # Experiment configuration and entry point
│   ├── visualize.py          # Dataset-specific visualization pipeline
│   ├── train.py              # Model training
│   └── test.py               # Model evaluation
├── code_classification/
│   ├── dataset/              # Program-classification data
│   ├── nets/                 # Classification network
│   ├── experiment.py         # Experiment configuration and entry point
│   ├── visualize.py          # Dataset-specific visualization pipeline
│   ├── train.py              # Model training
│   └── test.py               # Model evaluation
├── defect_detection/
│   ├── dataset/              # WPDP/CPDP datasets
│   ├── nets/                 # Defect-prediction network
│   ├── experiment.py         # Transfer experiments and configuration
│   ├── visualize.py          # Dataset-specific visualization pipeline
│   ├── train.py              # Training and evaluation for each transfer
│   └── expreport.py          # Experiment-result reporting
├── shared/
│   ├── visualize/
│   │   ├── code2block.py     # Tokenization and token-block assembly
│   │   ├── data_loader.py    # Embedding-corpus preparation
│   │   └── word2vec.py       # Token-embedding learning
│   ├── utils/                # Data loading, scheduling, and logging
│   └── learn.py              # Shared training and evaluation routines
└── LICENSE
```

Each task includes an `experiment.py` entry point and task-specific model and
training code. Shared components are located in `shared/`.

## Prerequisites

The experiment scripts target Linux with an NVIDIA GPU and CUDA support.
Python dependencies used by the implementation include:

- PyTorch and torchvision
- d2l
- NumPy and pandas
- scikit-learn
- Pillow and tqdm

Install compatible package versions for your Python and CUDA environment before
running the experiments. Check GPU selection in each task's `experiment.py`,
including `CUDA_VISIBLE_DEVICES` and `gpu_id`.

## Dataset Preparation

**Datasets:** [Download the datasets (Google Drive)](https://drive.google.com/drive/folders/18SPu6DwUv2158k3zxGsrsuhMgFuspw0Y).

Place the downloaded files in the corresponding task's `dataset/` directory:

| Task | Data location |
| --- | --- |
| Clone detection | `clone_detection/dataset/pairs.csv` and `fragments.csv` |
| Code classification | `code_classification/dataset/dataset.csv` |
| Defect prediction | `defect_detection/dataset/` |

For clone detection, these filenames correspond to `dataset_file` and
`fragments_file` in `clone_detection/experiment.py`. For classification,
`dataset_file` specifies the program dataset. Update the corresponding setting
if using a different location.

For defect prediction, download `dataset.zip` from the defect-detection data
folder. The data archive contains `txt/mkcsvdataset.py` for preparing the
WPDP/CPDP datasets. Place the prepared files in the defect-prediction data
directory, with one subdirectory per transfer containing its `fragments.csv`.
Check `dataset_path` and the representation and output paths in
`defect_detection/experiment.py`.

Datasets, generated representations, training logs, and checkpoints are stored
separately from the source repository.

## Running Experiments

From the repository root, set the module search path and run the desired task:

```bash
export PYTHONPATH="$PWD${PYTHONPATH:+:$PYTHONPATH}"

# Clone detection
(cd clone_detection && python experiment.py)

# Code classification
(cd code_classification && python experiment.py)

# Defect prediction
(cd defect_detection && python experiment.py)
```

Each command runs from its task directory so relative dataset and output paths
resolve correctly. Prepare the datasets and dependencies before starting a run.
The entry points coordinate representation generation and model training;
clone detection and classification also invoke their evaluation scripts.
Defect prediction iterates over the prepared transfers and records results
through `expreport.py`.

## Configuration

Edit the configuration in the corresponding `experiment.py` to select dataset
paths, GPU, training epochs, batch size, learning-rate settings, layout, and
token-block size.

| Setting | Purpose |
| --- | --- |
| `dataset_file`, `fragments_file`, `dataset_path` | Task-specific dataset locations |
| `IR_path` | Generated visual representations |
| `save_dir` | Training logs and model checkpoints |
| `num_epoch`, `batch_size` | Training duration and batch size |
| `init_lr`, `min_lr`, `lr_decay_type` | Learning-rate configuration |
| `block_size` | Height and width of a token block |
| `num_token` | Grid dimensions for the bounded layout |
| `variable`, `newline` | Token-block layout selection |

The layout flags correspond to the three strategies described in the paper:

| Layout | `variable` | `newline` | Arrangement |
| --- | --- | --- | --- |
| Adaptive | `True` | `True` | Source-line alignment with variable grid dimensions |
| Uniform | `False` | `True` | Source-line chunks within a fixed grid |
| Balanced | `True` | `False` | Sequential packing into a square grid |

When changing a layout or token-block size, use a separate representation
directory to keep generated arrays consistent with the selected configuration.
Changing block size also changes the embedding dimension used to construct
each token block.

## License

The source code is provided under the [MIT License](LICENSE).
Dataset use is governed by the terms of the respective datasets.
