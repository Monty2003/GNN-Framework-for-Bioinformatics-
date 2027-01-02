# GNN for Biological Interaction Networks

This capstone compares GCN, GAT and GraphSAGE for human protein molecular function prediction. The next phase concerns protein-disease associations. Disease tables are available for that phase.

## Reproduce the saved comparison

1. Clone the repository and complete the environment setup below.
2. Open [Notebook 29](notebooks/29_final_results_comparison.ipynb) in VS Code, select the project kernel and run all cells. This notebook reads the saved CSV files without fitting models or evaluating the test split again.
3. For checkpoint verification, use code cells 1-3 of [Notebook 28](notebooks/28_freeze_and_evaluate_422.ipynb). Keep `RUN_FINAL_TEST = False` when reviewing the results. The frozen [selection file](results/frozen_422_pow075_20270102_201504_921318/selection.csv) lists the nine selected checkpoints. The full validation replay uses 27 checkpoints.

The training notebooks can start long jobs. Review the run switches in notebooks 25 and 27 before executing them. Some historical CSVs contain Windows paths from the training computer. Use the run directory under the local `models/` folder to resolve those paths when rerunning earlier experiments. Work on a separate branch for new experiments.

## Protein function results

The graph contains 18,841 human proteins and 266,909 undirected interaction pairs. Each node has 22 sequence features and 400 dipeptide frequencies. The final experiments exclude ESM. The 12,020 proteins with at least one of 96 selected molecular function labels are split into 7,212 training, 3,606 test and 1,202 validation proteins. Feature normalization uses the training nodes.

The table reports percentages averaged over seeds 7, 42 and 123 on one fixed split. The primary rule adds the highest-scoring label only when no score reaches the selected threshold.

| Model | BCE weight exponent | Validation exact | Test exact | Test Hamming | Test micro-F1 | Test macro-F1 |
|---|---:|---:|---:|---:|---:|---:|
| GraphSAGE | 0.50 | 18.525 | 17.415 | 97.510 | 44.472 | 34.215 |
| GCN | 0.75 | 15.308 | 15.326 | 97.028 | 39.988 | 32.912 |
| GAT | 0.50 | 15.668 | 14.448 | 97.300 | 34.564 | 23.825 |

GraphSAGE matched the complete recorded label set for 628 of 3,606 test proteins per seed on average. Fallback added 109 exact matches per seed and reduced precision by 7.506 percentage points. All evaluated proteins have at least one recorded target. Earlier experiments used a different split of the same collection. Use the same-split comparisons in Notebook 29 when discussing changes.

See the [test summary](results/frozen_422_pow075_20270102_201504_921318/test_summary.csv) for both prediction rules and the [validation summary](results/frozen_422_pow075_20270102_201504_921318/validation_summary.csv) for model selection.

## Environment

| Component | Version |
|---|---|
| Python | 3.11 (project-local `.venv`) |
| PyTorch | 2.14.1, CUDA 13.0 build |
| PyTorch Geometric | 2.8.1 + pyg-lib 0.9.0 |

The full list of packages is in `requirements.txt`.

### Setup (Windows, PowerShell)

```powershell
py -3.11 -m venv .venv
.venv\Scripts\python -m pip install --upgrade pip
.venv\Scripts\python -m pip install -r requirements.txt
```

`requirements.txt` already points pip at the PyTorch CUDA 13.0 index and the PyG wheel index.
GPU support needs an NVIDIA driver that supports CUDA 13.0 or newer (check with `nvidia-smi`).

### VS Code + Jupyter

1. Install the **Python** and **Jupyter** extensions (`ms-python.python`, `ms-toolsai.jupyter`).
2. Open this folder in VS Code. `.vscode/settings.json` points VS Code at `.venv`.
3. Open a notebook and click **Select Kernel** (top right) → **Python Environments** → `.venv`.
4. Run `notebooks/00_environment_check.ipynb`. Every cell should finish without errors.

Notebooks run with the project root as their working directory, so paths like `data/raw/...`
work from every notebook.

`ipywidgets` is deliberately **not** installed. With VS Code 1.141 and Jupyter extension 2025.9.1,
the first widget of each session fails to load and VS Code shows a "download supporting files from
a 3rd party website" dialog. Without ipywidgets, `tqdm` progress bars are plain text, and the
notebooks hide tqdm's "IProgress not found" hint. Don't install ipywidgets back.

## Folder structure

- `data/raw/` contains source files for UniProt, STRING, GO and disease evidence.
- `data/processed/` contains feature tables, scalers, graph objects and labels.
- `notebooks/` contains the analysis, training and evaluation workflow.
- `models/` contains the original baselines and saved training runs.
- `results/` contains training histories, comparisons, figures and frozen evaluation tables.
- `src/` is the location for reusable project code.

The ignore rules exclude new data and model files by default. Git still tracks the artifacts explicitly added for reproducibility. Create a separate local virtual environment on each computer.
