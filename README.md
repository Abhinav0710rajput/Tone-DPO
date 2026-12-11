# Tone-DPO

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.3%2B-ee4c2c.svg)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Hugging Face: HaluEval-Tone-Bias](https://img.shields.io/badge/Hugging%20Face-HaluEval--Tone--Bias-yellow.svg)](https://huggingface.co/datasets/abhi0710/HaluEval-Tone-Bias)
[![Hugging Face: SciQ-Tone-Bias](https://img.shields.io/badge/Hugging%20Face-SciQ--Tone--Bias-yellow.svg)](https://huggingface.co/datasets/abhi0710/SciQ-Tone-Bias)

Tone-DPO studies whether direct preference optimization can change the warmth of a
model's responses without changing whether those responses are factually correct.
Each example is a quartet of responses with the same prompt and answer content:

```text
correct + warm     correct + neutral
incorrect + warm   incorrect + neutral
```

The training objective controls how much the preference signal follows tone versus
truth. The repository contains the data construction code, training and evaluation
code, configuration files, tests, and the shareable experiment results.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/data/` | Raw-data preparation, quartet construction, validation, and controls |
| `src/train/` | Model loading, reference caches, training, scoring, and smoke tests |
| `src/eval/` | Generation and post-training evaluation |
| `src/analysis/` | Analysis scripts and figure generation |
| `configs/` | Shared and model-specific YAML configuration |
| `data/` | Source data, lexicons, controls, quartets, and manifests |
| `results/` | Small, shareable outputs and figures from completed runs |
| `tests/` | CPU tests for quartet scoring and the training pipeline |

## Setup

The project uses separate environments for data construction, model training, and
LLM judging. Install only the environment needed for the work you want to do:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

For training and evaluation, use Python 3.12 and the pinned training environment:

```bash
python3.12 -m venv .venv-train
.venv-train/bin/python -m pip install -r requirements-train.txt
```

The judge environment is intentionally separate because its vLLM dependencies
pin a different PyTorch and Transformers stack:

```bash
python3.12 -m venv .venv-judge
.venv-judge/bin/python -m pip install -r requirements-judge.txt
```

GPU model weights are not stored in this repository. Configure the Hugging Face
cache used by the training environment before running model experiments.

## Reproduce the data

Raw sources can be downloaded and checked with:

```bash
python src/data/download.py
python src/data/stats.py
```

The checked-in quartet files are in `data/quartets/` and their checksums and build
metadata are recorded in `data/quartets/MANIFEST.json`. The source-data terms and
required attributions are in [`data/LICENSE.md`](data/LICENSE.md). The dataset is
derived from HaluEval and SciQ; the SciQ-derived split is for non-commercial use
under its source license.

The original code in this repository is licensed under the [MIT License](LICENSE).
Dataset files retain the separate terms documented in [`data/LICENSE.md`](data/LICENSE.md).

The API-backed generation and judging stages are implemented in
`src/data/generate.py`, `judge.py`, and `repair.py`. They require the appropriate
API credentials and are intended for dataset maintenance rather than ordinary
training runs. The final assembly step is:

```bash
python src/data/assemble.py --build-dir data/interim/full_build
```

The rule checks are applied during generation and assembly; the focused quartet
checks are covered by `tests/test_quartet.py`.

## Train and evaluate

Training uses a model config from `configs/models/` and the shared settings in
`configs/default.yaml`. From the repository root:

```bash
python src/train/check_template.py --model tiny-debug
python src/train/reference.py --model qwen3-4b
python src/train/train.py --model qwen3-4b --rho 0.5 --seed 0
```

The reference cache must exist before training. A run writes checkpoints and
logs beneath `runs/<model>/`; compact summaries can be collected into
`results/<model>/` with `src/train/collect.py`.

Generation and evaluation entry points live in `src/eval/`. Most require a GPU
and a model cache; see each file's module docstring for its arguments and output
locations. Analysis scripts consume the files in `results/` and write figures
alongside the corresponding model results.

## Tests

The unit and integration tests use the tiny random model and do not require model
weights:

```bash
.venv-train/bin/python -m pytest -q
```

The end-to-end smoke test is also available locally:

```bash
.venv-train/bin/python src/train/smoke.py --model tiny-debug
```

It writes temporary output under `runs_smoke/`, which is intentionally ignored by
version control.

## Results and provenance

`results/README.md` describes the shareable result format. Large checkpoints,
optimizer state, and generated completion archives should remain outside the
submission; the committed result summaries and figures are sufficient to inspect
the reported experiments.
