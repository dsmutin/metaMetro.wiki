# Testing

`pytest -m mandatory` runs on every change. It uses in-memory fixtures and temporary directories. It does not download genomes and it does not call Samovar or MEGAHIT.

Inside the `metametro` conda environment that command passes 49 tests. The full suite there is 49 passed and 1 skipped, because the PyG test has nothing to import. Inside `metametro-pyg` the full suite is 50 passed.

| Check | Fixture |
| --- | --- |
| CFA schema, duplicates, dangling edges, bad sequence, bad dtype | `mock_cfa` bubble |
| CDBG compaction: 6 nodes, 7 edges to 3 unitigs, 4 links | `chain_cfa` |
| CGT CSR, dense ids, feature and edge alignment | `mock_cgt` |
| CFA to CDBG to CFA restores sequences, edges, colours | bubble and chain |
| Colour thresholds, both read strands, and the four set operations | hand-built 2-node graph and bubble |
| FASTG load: k-mer overlap, orientation, reverse-complement agreement | hand-written 4-contig FASTG |
| A bubble needs reconvergence; a bare branch is not a bubble | hand-built oriented edge list |
| Prediction count equals node count, and the CGT is unchanged | bubble |
| Genome to reads to graph to colour to CDBG to CGT to analysis ids | `synthetic_genomes` |
| Transit CFA overlap, coverage, colours, determinism, missing inputs | four stops, three modes |

The bubble has a branch, a join, a node in two samples, an unclassified label, and distinct edge features.

## Optional

`pytest -m optional` imports PyTorch Geometric and builds a `Data` object for the bubble. It skips when the package is absent. Install the backend with `environment-pyg.yml`; see [Installation](Installation).

## What GitHub runs

| Workflow | When | What |
| --- | --- | --- |
| `required-tests` | push and pull request to `main` | `pytest -m mandatory` in the `metametro` environment |
| `full-tests` | a published release, or a manual run | the whole suite, `examples/toy/run.py`, and every other `examples/*/run.py` |

## What pytest does not run

`scripts/phage_baseline.py` needs the reference FASTA in `data/raw/genomes`, Samovar, and MEGAHIT. The recorded run is on [T-phage baseline](T-phage-baseline). Downloads and checksums are under `data/manifests/` in the repository.
