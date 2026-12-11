# metaMetro <img src="https://raw.githubusercontent.com/dsmutin/MetaMetro.wiki/master/metaMetro.png" align="right" width="180" alt="metaMetro logo">

Totally coloured graphs for metagenomic assembly and graph learning

metaMetro keeps one identity chain from genomes and reads through three graph representations. **CFA** is the canonical exchange format, **CDBG** is a ToCUMG (totally coloured universal metagenomic graph), and **CGT** is the CSR tensor that graph learning reads. Seven contracts describe the steps between them. A contract fixes what must survive a step; the code under it can be swapped without renegotiating the contract.

```bash
conda env create -f environment.yml
conda activate metametro
pytest -m mandatory
```

```python
from metametro import mock_cgt, run_ds

print(run_ds(mock_cgt(), seed=0)["metadata"])
```

Identity that every stage must preserve:

```text
genome → read → CFA node → CDBG unitig → CGT dense id → analysis result
```

### Setup and formats

| Page | What is there |
| --- | --- |
| [Installation](Installation) | The two conda environments, pinned versions, why the optional one exists, how tests are run. |
| [Formats](Formats) | CFA, CDBG, and CGT on disk: files, required metadata, feature types, CSR arrays, compaction rule, shared fixtures. |
| [Contracts](Contracts) | The seven contracts, their inputs and outputs, and what counts as a breaking change. |
| [Colouring](Colouring) | Contract 4: registered colourings, namespaces, `filter_colours`, ToCUMG selection. |

### Running the pipeline

| Page | What is there |
| --- | --- |
| [T-phage baseline](T-phage-baseline) | Five phage genomes → Samovar ISS reads → MEGAHIT intermediate graph → colouring → CDBG → CGT → two GCN backends, with the counts that run produced. |
| [ONT + metaFlye run](ONT-metaFlye-run) | Five phage genomes → Samovar ONT reads → Flye 2.9.6 repeat graph (`7 segments / 2 links → 7 unitigs`). |
| [Transit graph](Transit-graph) | A CFA built from a GTFS transit feed. Shows that the format is a graph contract, not a DNA-only container. |
| [Benchmarks](Benchmarks) | `metametro benchbuild`: 23 benchmarks, the colouring registry, and the rule that evaluation targets stay out of the graph. |
| [Examples](Examples) | All eight `examples/` directories with run commands and requirements, including `roxel` and `graph_states`. |
| [Testing](Testing) | Mandatory versus optional pytest, what each fixture checks, the two GitHub Actions workflows. |

### Typical path

1. [Installation](Installation) → `conda env create -f environment.yml`
2. `pytest -m mandatory` — no downloads, no external assembler
3. [Formats](Formats) and [Contracts](Contracts) — read these before adding a stage
4. [T-phage baseline](T-phage-baseline) — the full external run, including the MEGAHIT intermediate graph
5. [Colouring](Colouring) — when sample colours or annotation transfer matter

### Source of truth

Schema version for CFA, CDBG, and CGT files is `1.0`. Drafts that used `0.1` are rejected by the validators. The package version lives in [VERSION](https://github.com/dsmutin/MetaMetro/blob/main/VERSION) and nothing else duplicates it.

These pages summarise the documents in the repository. When the two disagree, the repository wins:
[docs/formats.md](https://github.com/dsmutin/MetaMetro/blob/main/docs/formats.md),
[docs/contracts.md](https://github.com/dsmutin/MetaMetro/blob/main/docs/contracts.md),
[docs/implementation.md](https://github.com/dsmutin/MetaMetro/blob/main/docs/implementation.md).

Cite the tools you actually ran. Entries for MEGAHIT, InSilicoSeq, AMBER, PyTorch Geometric, Kraken2, Kaiju, and minimap2 are in [cite/tools.bib](https://github.com/dsmutin/MetaMetro/blob/main/cite/tools.bib).
