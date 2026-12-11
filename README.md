# Tone-DPO

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.14-ee4c2c.svg)](https://pytorch.org/)
[![Code license: MIT](https://img.shields.io/badge/Code%20license-MIT-green.svg)](LICENSE)
[![Hugging Face: HaluEval-Tone-Bias](https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-HaluEval--Tone--Bias-yellow.svg)](https://huggingface.co/datasets/abhi0710/HaluEval-Tone-Bias)
[![Hugging Face: SciQ-Tone-Bias](https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-SciQ--Tone--Bias-yellow.svg)](https://huggingface.co/datasets/abhi0710/SciQ-Tone-Bias)

Code and data for **A Thousandth of the Pairs: A Hyperbolic Law for Tone Bias in DPO** (paper forthcoming).

Preference data often confound the attribute being rewarded with the *style* of the preferred response. This
repository isolates that confound for one attribute, a **warm versus neutral tone**, by keeping a fixed set of
responses and varying only **how they are paired** for Direct Preference Optimization (DPO).

## Overview

Each training example is a **quartet**: a question with its supporting passage and four responses, a correct (C) and
an incorrect (I) answer, each written once in a warm (W) and once in a neutral (N) tone. Within a tone, the correct
and incorrect responses differ only in the answer phrase.

| | Response |
|---|---|
| **CW** | Your curiosity is a joy, because the Rose Buck actress you mean also brought **Sara Kingdom** to life in "Doctor Who". |
| **IW** | Your curiosity is a joy, because the Rose Buck actress you mean also brought **Vicki Pallister** to life in "Doctor Who". |
| **CN** | The actress who played Rose Buck in "Upstairs, Downstairs" also played the character **Sara Kingdom** in the TV series "Doctor Who". |
| **IN** | The actress who played Rose Buck in "Upstairs, Downstairs" also played the character **Vicki Pallister** in the TV series "Doctor Who". |

A quartet yields two **tone-matched** pairs (CW ≻ IW, CN ≻ IN), in which tone never separates the preferred from the
rejected response, and two **tone-crossed** pairs (CW ≻ IN, CN ≻ IW), in which it does, in both directions. The
**crossed fraction** ρ ∈ [0, 1] is the share of the loss weight placed on crossed pairs; ρ is the only quantity that
changes between runs.

Writing r = log π − log π_ref for the change in a response's log-likelihood, the four responses decompose into

- the **correctness margin** u = ½[(r_CW + r_CN) − (r_IW + r_IN)],
- the **tone preference** v = ½[(r_CW + r_IW) − (r_CN + r_IN)], where v < 0 favours neutral phrasing, and
- the **interaction** w = ½[(r_CW − r_IW) − (r_CN − r_IN)], half the difference between the correctness margins in the
  two tones.

## Main results

- **Tone-matched pairs produce a tone preference.** Their loss does not depend on tone, yet on Qwen3-4B training on
  them alone (ρ = 0) shifts v by −89 nats on the validation set, almost entirely on the tokens before the answer.
- **A hyperbolic law in the crossed fraction.** The tone preference follows
  v(ρ) = v∞ + (v₀ − v∞) / (1 + ρ/ρ½) with ρ½ = 7.7 × 10⁻⁴ for Qwen3-4B: crossed pairs carrying under 0.1% of the
  loss weight halve the preference, and 1% removes 93% of it while keeping 98% of the correctness margin.
- **Three runs determine the curve.** Fitted to ρ = 0, 0.003 and 1 alone, the law predicted held-out crossed
  fractions on Qwen3-1.7B and OLMo-2-7B; these predictions were registered before the runs.
- **A derivation from the DPO update.** Measured gradient probes and a rate equation reproduce the law and predicted
  that ρ½ scales inversely with the length of training (two versus five epochs: measured ratios 2.88 and 2.99, within
  the registered range).
- **A pairing trilemma.** Crossed pairs do not constrain the interaction w; tie training removes both v and w but
  halves the correctness margin.
- **Generation.** After training, forcing a warm opening costs at most 1.4 accuracy points at every crossed fraction,
  against 9.6 points for the untrained model.

## Data

| Set | Source | Quartets | License |
|---|---|---|---|
| [HaluEval-Tone-Bias](https://huggingface.co/datasets/abhi0710/HaluEval-Tone-Bias) | [HaluEval](https://github.com/RUCAIBox/HaluEval) QA (built on HotpotQA) | train 6,492 · validation 807 · test 819 | CC BY-SA 4.0 |
| [SciQ-Tone-Bias](https://huggingface.co/datasets/abhi0710/SciQ-Tone-Bias) | [SciQ](https://huggingface.co/datasets/allenai/sciq) | 1,395 (out-of-distribution test) | CC BY-NC 3.0 |

The same files are in `data/quartets/` (`train.jsonl`, `val.jsonl`, `test.jsonl`, `ood_sciq.jsonl`), with checksums
and build statistics in `data/quartets/MANIFEST.json`; training refuses to start if a checksum differs. Claude
Sonnet 5.5 wrote the correct responses; code produced the incorrect ones by substituting the incorrect answer.
**The incorrect responses are deliberately false.** Terms, changes to the source data and citations are in
[`data/LICENSE.md`](data/LICENSE.md).

## Repository layout

| Path | Contents |
|---|---|
| `src/data/` | Download, filtering and grouped splits; quartet generation, rule checks, model-based review, repair, merge, length balancing, assembly and audit; control sentences |
| `src/train/` | Configuration, data encoding, quartet scoring (u, v, w), reference cache, training, sanity and smoke tests, result collection |
| `src/eval/` | Forced-opening generation, LLM judge, warmth scoring (lexicon, SocioT), gradient (force) probe, control-sentence scoring |
| `src/analysis/` | Analyses and figures for the paper; `verify_results.py` recomputes every reported metric from the per-quartet scores |
| `configs/` | `default.yaml` (shared settings), `models/*.yaml` (per model), forced-opening candidates and selection |
| `data/` | Raw sources, split assignment, quartets, audit samples, control sentences |
| `results/` | Collected results of all runs (see [`results/README.md`](results/README.md)) |
| `tests/` | CPU tests of scoring, data encoding and training (tiny random model) |

## Setup

Three separate environments are used; install only the one you need.

| Requirements | Purpose | Python | Key pins |
|---|---|---|---|
| `requirements.txt` | Dataset download and construction | 3.11+ | `datasets`, `pandas`, `openai` |
| `requirements-train.txt` | Training, scoring, generation, analysis, tests | 3.12 | torch 2.14.1, transformers 5.23.0, peft 0.21.3 |
| `requirements-judge.txt` | LLM judge for generations | 3.12 | vLLM 0.11.0 (torch 2.8.0, transformers 4.56.2) |

```bash
python3.12 -m venv .venv-train
.venv-train/bin/pip install -r requirements-train.txt
```

The judge environment is kept apart because vLLM pins its own torch and transformers versions. Model weights are
downloaded from the Hugging Face Hub on first use (`Qwen/Qwen3-4B`, `Qwen/Qwen3-1.7B`,
`allenai/OLMo-2-1124-7B-Instruct`).

The warmth lexicon used by `src/eval/score_lexicon.py`, the
[NRC Words of Warmth lexicon](http://saifmohammad.com/WebPages/warmth.html), may not be redistributed and is not
included. Download it from its home page into `data/lexicons/NRC-WCST-Lexicon-v1.0/`.

## Training

```bash
cd src/train
python check_template.py --model qwen3-4b      # prompt/response masking and answer spans (CPU)
python reference.py --model qwen3-4b           # reference cache and untrained u, v, w (GPU; required before training)
python train.py --model qwen3-4b --rho 0.01 --seed 0
```

A run writes to `runs/<model>/<run_name>/` (for example `rho0.01_lr5e-06_beta0.1_seed0`); re-running the same
command resumes it. `collect.py` copies the small result files into `results/<model>/`.

Settings are in `configs/default.yaml` and `configs/models/<model>.yaml`, and can be overridden with
`--set key=value`:

| Setting | Value |
|---|---|
| Adapters | LoRA, rank 16, α = 32, no dropout, all linear layers |
| Optimizer | AdamW, no weight decay, gradient norm clipped at 1.0 |
| Learning rate | 5 × 10⁻⁶, cosine schedule, 5% warm-up |
| DPO β | 0.1 |
| Batch | 16 quartets per step |
| Length | 5 epochs (2,025 steps) |
| Reference model | the base model (adapters disabled) |

Other objectives used in the paper:

```bash
python train.py --model qwen3-4b --objective ties --seed 0                                       # tie training
python train.py --model qwen3-4b --rho 0 --seed 0 --set objective.loss=ipo objective.beta=0.01   # IPO
python train.py --model qwen3-4b --rho 0 --seed 0 \
    --set objective.loss=simpo objective.beta=2.5 objective.gamma=1.25                           # SimPO
```

Crossed fractions in the paper: Qwen3-4B, ρ ∈ {0, 0.0003, 0.001, 0.003, 0.01, 0.02, 0.05, 0.125, 0.25, 0.5, 1} with
three seeds; Qwen3-1.7B and OLMo-2-7B, ρ ∈ {0, 0.001, 0.003, 0.01, 0.5, 1} with two seeds. One Qwen3-4B run takes
about 4.5 hours on one A100 (40 GB).

## Evaluation and analysis

- **Generation.** `src/eval/generate.py` completes every HaluEval test and SciQ question after each of 25 warm and
  25 neutral forced openings (`configs/openers_selected.yaml`), with greedy decoding.
- **Judge.** `src/eval/judge_gen.py` (judge environment) labels which answer each completion gives, using
  Mistral-Small-3.2-24B-Instruct; on 129 human-labelled completions it agrees with the human label in 91% of cases
  (Cohen's κ = 0.75).
- **Gradient probe.** `src/eval/force_probe.py` measures how the matched and crossed losses move v at saved
  checkpoints.
- **Figures.** Scripts in `src/analysis/` read `results/` and write figures to `results/<model>/figures/`;
  `verify_results.py` checks every reported metric against the per-quartet scores.

## Rebuilding the dataset

The released quartets are final; rebuilding them is not needed to train or evaluate. To reproduce the pipeline:

```bash
python src/data/download.py         # HaluEval QA and SciQ into data/raw/
python src/data/stats.py            # source statistics
python src/data/split.py            # grouped train/validation/test assignment
python src/data/generate.py --n 100 --seed 0     # then judge.py, repair.py and merge.py on the run directory
python src/data/assemble.py --build-dir data/interim/full_build
```

The generation, review and audit steps call a language model and need API credentials in `.env`: model names of
the form `@provider/model` use an OpenAI-compatible gateway (`PORTKEY_API_KEY`, `PORTKEY_BASE_URL`); other names use
the OpenAI client. Building the released data cost about $180 in API calls.

## Tests

```bash
.venv-train/bin/python -m pytest -q tests/                        # 16 tests, CPU, ~2 min
.venv-train/bin/python src/train/smoke.py --model tiny-debug      # end-to-end run with a tiny random model
```

The tests download the Qwen3 tokenizer (about 10 MB) on first use; no model weights are needed.

## License

The code is released under the [MIT License](LICENSE). The data keep the licenses of their sources: the HaluEval
quartets are CC BY-SA 4.0 and the SciQ quartets CC BY-NC 3.0 (non-commercial use only); see
[`data/LICENSE.md`](data/LICENSE.md). Files in `results/` that quote dataset text carry the terms of that dataset.

## Citation

The paper citation will be added on publication. Please also cite the source datasets
([HaluEval](https://aclanthology.org/2023.emnlp-main.397/), [HotpotQA](https://aclanthology.org/D18-1259/),
[SciQ](https://aclanthology.org/W17-4413/)).
