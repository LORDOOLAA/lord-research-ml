# lord-research-ml

The full research lifecycle plus the machine-learning, AI and data-science skills a modelling project actually runs on. Everything is here: the entry interview, the checkers, the nine-seat review panel, and 28 skills for training, tuning, explaining, forecasting and plotting.

For a project whose experiment is a model or a dataset: an ML paper, a benchmark, a forecasting study, a data-heavy thesis, a replication of someone else's result.

This repository is self-contained: 28 field skills plus 128 lifecycle skills, all in `skills/`. It carries the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-ml
cd lord-research-ml
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Training and inference: `pytorch-lightning` (in the core), `transformers`, `stable-baselines3`, `pufferlib`, `torch-geometric`.
- Classical modelling and inference: `scikit-learn`, `scikit-survival`, `statsmodels`, `pymc`, `shap`.
- Time series: `aeon`, `timesfm-forecasting`.
- Optimisation and search: `pymoo`, `arbor` for evaluator-driven refinement, `hypogenic` for text-dataset hypotheses.
- Data at scale: `dask`, `polars`, `vaex`, `zarr-python`, `networkx` for graphs.
- Compute: `modal`, `optimize-for-gpu`, `get-available-resources`.
- Measurement honesty: `uncertainty-and-units`, `statistical-power`.
- Figures: `matplotlib`, `seaborn`, plus the core's `scientific-visualization` and `figure-check`.

## Field skills in this repository (28)

| Skill | What it does |
|---|---|
| `aeon` | This skill should be used for time series machine learning tasks including classification, regression, clustering, forecasting, anomaly detection, segmentation, and similarity search. |
| `arbor` | Applies Arbor Hypothesis Tree Refinement to research artifacts with repeatable evaluators, including model training, agent harnesses, data synthesis and benchmark optimization. |
| `dask` | Scales pandas, NumPy, and custom Python research workflows beyond memory or across clusters with Dask. |
| `get-available-resources` | Detects host inventory and effective CPU, memory, disk, scheduler, container, and accelerator limits when a user asks for resource-aware planning or before a clearly resource-sensitive local workload. |
| `hypogenic` | Plans and audits use of ChicagoHAI HypoGeniC/HypoRefine for LLM-assisted hypothesis generation from labeled text datasets. |
| `modal` | Modal is a serverless cloud platform for running Python on demand, including on-demand GPUs. |
| `networkx` | Creates, analyzes, and visualizes complex networks and graphs in Python with NetworkX. |
| `optimize-for-gpu` | GPU-accelerates scientific Python on NVIDIA hardware and verifies that the result is correct and faster. |
| `polars` | High-performance DataFrame library for Python ETL, analytics, and pandas migration. |
| `pufferlib` | Version-aware guidance for PufferLib reinforcement-learning environments, vectorization, policies, PuffeRL training, evaluation, and safe checkpoint review. |
| `pymc` | Builds and checks Bayesian models with PyMC, including hierarchical models, NUTS MCMC, variational inference, mutable-data predictions, posterior predictive checks, diagnostics, and PSIS-LOO model... |
| `pymoo` | Solves and validates single-, multi-, and many-objective optimization with pymoo, including NSGA-II, NSGA-III, MOEA/D, constraints, Pareto approximations, reference directions, and ZDT/DTLZ... |
| `scikit-learn` | Supports machine learning in Python with scikit-learn. |
| `scikit-survival` | Builds, evaluates, and audits right-censored or competing-risk survival workflows with scikit-survival, including leakage-safe preprocessing, model selection, probability prediction, and... |
| `shap` | Explain and audit machine-learning predictions with SHAP. |
| `stable-baselines3` | Trains and evaluates single-agent reinforcement learning with Stable Baselines3 (PPO, SAC, DQN, TD3, DDPG, A2C), Gymnasium custom environments, vectorized rollouts, callbacks, and checkpoint... |
| `statsmodels` | Fits and diagnoses Python statistical models including OLS, GLM, discrete and mixed models, ARIMA and SARIMAX. |
| `timesfm-forecasting` | Performs zero-shot time-series forecasting with Google's TimesFM, including regular-grid CSV preparation, quantile forecasts, XReg covariates, and held-out evaluation. |
| `torch-geometric` | Supports PyTorch Geometric (PyG) graph neural networks — node/link/graph classification, message passing (GCN, GAT, GraphSAGE, GIN), heterogeneous graphs, neighbor sampling, and custom datasets. |
| `transformers` | Hugging Face Transformers for loading Hub models, running pipeline inference, text generation, and Trainer fine-tuning on NLP, vision, audio, and multimodal tasks. |
| `umap-learn` | Applies UMAP-learn to nonlinear dimensionality reduction, 2D/3D embeddings, clustering preprocessing, supervised or semi-supervised UMAP, DensMAP, AlignedUMAP, and Parametric UMAP workflows. |
| `vaex` | Processes large tabular scientific datasets with Vaex expressions, filtered views, streamed statistics, binned visualizations, and file conversion. |
| `zarr-python` | Stores and queries chunked N-D scientific arrays with Zarr-Python 3, including codecs, sharding, S3/GCS storage, and NumPy/Dask/Xarray integration. |
| `uncertainty-and-units` | Tracks physical units and propagates measurement uncertainty in scientific calculations using pint and uncertainties. |
| `statistical-power` | Calculates sample sizes and statistical power for study planning. |
| `matplotlib` | Creates and customizes scientific plots with Matplotlib. |
| `seaborn` | Creates Seaborn statistical visualizations with pandas integration for distributions, relationships, categorical comparisons, regression displays, pair plots, and heatmaps. |
| `hugging-science` | Discovers and evaluates scientific datasets, models, methodology posts, and Spaces through the Hugging Science catalog. |

## What this repository does not cover

- No field data formats: no DICOM, FASTQ, BIDS, PDB or instrument files. Those live in the medicine, biology and physics repos.
- No model serving, deployment or inference-cost engineering, and no guidance on training a frontier model from scratch.
- No LLM evaluation harness beyond what `transformers` and the core's `eval-design-forensics` cover.
- No wet-lab, clinical or regulatory work.

It also does not carry the upstream catalogue's cross-field extras: paper-search APIs, poster and slide templates, image generation, market research. The shared pipeline already does those jobs (`literature-research`, `paper-reader`, `latex-posters`, `scientific-slides`, `scientific-visualization`), so they are not duplicated here. The full list of what was left out and why is in `CREDITS.md`.

## Licence

MIT for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: MIT for the 28 field skills from `K-Dense-AI/scientific-agent-skills`, and MIT or Apache-2.0 for the lifecycle skills, each recorded in `CREDITS.md` and `upstream.lock`, with `ORIGIN.md` and `LICENSE-UPSTREAM` in every vendored folder. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
