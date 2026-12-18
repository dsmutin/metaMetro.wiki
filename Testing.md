# Testing

`pytest -m mandatory` runs on every change. It uses in-memory fixtures and temporary directories. It does not download genomes and it does not call Samovar or MEGAHIT.

The README gives the current number of mandatory tests. To count them yourself, run `pytest -m mandatory --collect-only -q`. The full suite collects those plus 1 optional test. Inside `metametro` the optional test is skipped, because PyTorch Geometric is not installed. Inside `metametro-pyg` it is collected as well.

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
| Dense-id lineage, internal CFA edge ids, CSR edge ids after permutation | chain and bubble |
| Annotation transfer, sidecar round trip, aggregation policies, CGT alignment | chain and bubble |
| Feature registry, label separation, derived CSC, unitig sequence lookup | bubble CGT |
| Edit proposals: split, merge, add and remove links, unchanged input | chain CDBG |
| Three-state figure and Fruchterman–Reingold placement | transit graph |
| `benchbuild` registry, in-process identity, contract-only communities, `--all` | temporary bench directories |
| `filter_colours` on CFA, CDBG, and CGT | bubble |

The bubble has a branch, a join, a node in two samples, an unclassified label, and distinct edge features.

## Optional

`pytest -m optional` imports PyTorch Geometric and builds a `Data` object for the bubble. It skips when the package is absent. Install the backend with `environment-pyg.yml`; see [Installation](Installation).

## What GitHub runs

| Workflow | When | What |
| --- | --- | --- |
| `required-tests` | push and pull request to `main`, or a manual run | in the `metametro` environment: install the package with `pip install --no-deps -e .`, `metametro --version`, `metametro benchbuild --list`, `pytest -m mandatory` |
| `full-tests` | push to `main`, a published release, or a manual run | the same install, the whole suite (`pytest`), `metametro benchbuild --all`, loading every build with `check_registry`, `examples/toy/run.py`, and every other `examples/*/run.py` or `examples/*/pipeline.sh` (`examples/roxel`, `examples/spb_transit`, and `examples/graph_states` have no `run.py` and are intentionally excluded: `roxel` needs R/`sfnetworks`, `spb_transit` needs an external GTFS zip, and `graph_states` needs a geometric CFA with `longitude`/`latitude` from one of those) |

## What pytest does not run

`scripts/phage_baseline.py` needs the reference FASTA in `data/raw/genomes`, Samovar, and MEGAHIT. The recorded run is on [T-phage baseline](T-phage-baseline). Downloads and checksums are under `data/manifests/` in the repository.
