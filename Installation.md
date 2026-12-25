# Installation

Conda is the only supported environment. There is no pip-first path: every dependency comes from `environment.yml`, and `pip` only installs the package itself into that environment (with `--no-deps`), which gives the `metametro` command and `python -m metametro`. CI runs the same step.

## Required environment

```bash
conda env create -f environment.yml
conda activate metametro
python -m pip install --no-deps --no-build-isolation -e .
metametro --version
pytest -m mandatory
```

Every Python dependency is pinned to the version the solver returned, and the channel list is `conda-forge` plus `nodefaults`, so no Anaconda Terms-of-Service acceptance is needed:

| Package | Version |
| --- | --- |
| python | 3.12.14 |
| numpy | 2.5.3 |
| pyyaml | 6.0.3 |
| pytest | 9.1.1 |
| pytest-cov | 7.1.0 |
| setuptools | 84.0.0 |
| matplotlib-base | 3.10.9 |

Use `conda env create`. On the machine where this was built, `mamba env create` failed twice on repodata and SSL while `conda env create` solved the same file without trouble.

## Optional environment for PyTorch Geometric

Contract 7 has two backends. The NumPy model is always available. The PyG backend needs torch, which is too heavy for the required test environment, so it lives in a second file:

```bash
conda env create -f environment-pyg.yml
conda activate metametro-pyg
pytest -m optional
```

That environment adds `pytorch-cpu` 2.13.0 (`cpu_mkl`, Python 3.12 build) and `pytorch_geometric` 2.8.0.post1, both from conda-forge. It cannot reuse the `setuptools` pin from the required file: conda-forge `pytorch` requires `setuptools <82`, so `environment-pyg.yml` asks for `setuptools<82` and resolves to 81.0.0.

The suite collects every mandatory test (the README gives the current number; `pytest -m mandatory --collect-only -q` counts them) and 1 optional test. Inside `metametro` the optional PyG test is skipped. Inside `metametro-pyg` that test is collected as well.

## Conda package

`recipe/meta.yaml` builds a `noarch: python` package. Its version is read from `VERSION`, and its runtime dependencies are python, numpy, and pyyaml, because importing `metametro` imports NumPy and PyYAML. Torch and PyG are imported inside functions and are not runtime dependencies of the package.

The package has no checkout around it, so `metametro benchbuild` has no default `data/bench` there and needs `--outdir`. Benchmarks that run scripts from the repository (`scripts/`, `examples/`) or read `data/raw/` need a checkout.

## External tools

These are not installed by either environment. Different benchmarks, classifiers, and scoring steps call a subset of them by path:

| Tool | Used for | Where to get it |
| --- | --- | --- |
| Samovar `generate` (drives InSilicoSeq) | Contract 1 read simulation | [ctlab/samovar](https://github.com/ctlab/samovar) (conda / pip) |
| MEGAHIT and `megahit_toolkit` | Contract 2 assembly and the intermediate graph | `bioconda::megahit` |
| Kraken2 | Taxonomic k-mer classification (`kraken2` colouring) | `bioconda::kraken2` |
| Kaiju | Protein-level taxonomic classification (`kaiju` colouring) | `bioconda::kaiju` |
| Metax | Coverage-based cross-domain taxonomic classification (`metax` colouring) | [hzi-bifo/Metax](https://github.com/hzi-bifo/Metax) release binary (`metax`) |
| minimap2 | Read/contig alignment for reference mapping (Flye uses its bundled minimap2) | `bioconda::minimap2` |
| NCBI `datasets` | Downloading pinned NCBI reference genomes for community benchmarks | `conda-forge::ncbi-datasets-cli` |
| AMBER | Metagenomic binning evaluation metrics (pinned `v2.0.17-beta` via `AMBER_SRC`) | `bioconda::cami-amber` / [CAMI-challenge/AMBER](https://github.com/CAMI-challenge/AMBER) |

See [T-phage baseline](T-phage-baseline) for the exact invocation.
