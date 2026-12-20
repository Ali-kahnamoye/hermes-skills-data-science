# Hermes Skills — data-science

**10 skills · 1.0 MB** — every skill from the `data-science` category of a Hermes Agent profile's skills directory, published as a standalone repository.

Part of the [**hermes-skills**](https://github.com/Ali-kahnamoye/hermes-skills) archive, which holds all categories in one place.

Each folder is a complete skill: the `SKILL.md` the agent reads, plus whatever that skill needs at
runtime — reference files, scripts, templates and assets. Nothing is summarised or trimmed.

## Install

```bash
# Linux / macOS / Git Bash
./install.sh                 # every skill in this repository
./install.sh archify         # just one
```

```powershell
# Windows / PowerShell
pwsh -File ./install.ps1
pwsh -File ./install.ps1 -Name archify,remotion
```

Skills are copied to `<skills-dir>/data-science/<skill>/` under the Hermes skills directory —
`%LOCALAPPDATA%\hermes\skills` on Windows, `~/.hermes/skills` elsewhere. Set `HERMES_SKILLS` to
point at a different directory. Restart Hermes (or start a new session) to pick them up.

## Layout

```
skills/data-science/<skill-name>/
├── SKILL.md        # frontmatter (name / description / tags) + the instructions
├── references/     # long-form references the SKILL.md points to
├── scripts/        # executables the skill runs
├── templates/      # ready-made templates
└── assets/         # images, fonts, sample data
```

## Skills

| Skill | What it covers | Size |
|---|---|---:|
| [`geopandas`](skills/data-science/geopandas/) | Guidance and local audit tools for Python workflows that directly use GeoPandas GeoSeries, GeoDataFrame, spatial operations, or vector-data I/O. | 148 KB |
| [`get-available-resources`](skills/data-science/get-available-resources/) | Detects host inventory and effective CPU, memory, disk, scheduler, container, and accelerator limits when a user asks for resource-aware planning or… | 141 KB |
| [`jupyter-notebook`](skills/data-science/jupyter-notebook/) | Iterative Python via live Jupyter kernel (hamelnb). | 6 KB |
| [`networkx`](skills/data-science/networkx/) | Creates, analyzes, and visualizes complex networks and graphs in Python with NetworkX. Use when working with network/graph data structures, computing… | 82 KB |
| [`pufferlib`](skills/data-science/pufferlib/) | Version-aware guidance for PufferLib reinforcement-learning environments, vectorization, policies, PuffeRL training, evaluation, and safe checkpoint… | 142 KB |
| [`pymc`](skills/data-science/pymc/) | Builds and checks Bayesian models with PyMC, including hierarchical models, NUTS MCMC, variational inference, mutable-data predictions, posterior… | 83 KB |
| [`scikit-learn`](skills/data-science/scikit-learn/) | Supports machine learning in Python with scikit-learn. Applies when working with supervised learning (classification, regression), unsupervised… | 136 KB |
| [`scvi-tools`](skills/data-science/scvi-tools/) | Fits probabilistic models for single-cell omics, including scVI batch integration, scANVI annotation, totalVI CITE-seq, MultiVI RNA/ATAC integration,… | 68 KB |
| [`timesfm-forecasting`](skills/data-science/timesfm-forecasting/) | Performs zero-shot time-series forecasting with Google's TimesFM, including regular-grid CSV preparation, quantile forecasts, XReg covariates, and… | 140 KB |
| [`torch-geometric`](skills/data-science/torch-geometric/) | Supports PyTorch Geometric (PyG) graph neural networks — node/link/graph classification, message passing (GCN, GAT, GraphSAGE, GIN), heterogeneous… | 84 KB |

## Updating this repository

```bash
./tools/sync.sh        # re-copy this category from the live profile, rebuild README + index.json
```

```powershell
pwsh -File ./tools/sync.ps1
```

## Licensing

Every skill keeps its own `author`, `license` and `source` fields in its `SKILL.md` frontmatter.
This repository only packages them; it does not relicense anything. See [`NOTICE.md`](NOTICE.md).

_Last synced: 2026-12-20_
