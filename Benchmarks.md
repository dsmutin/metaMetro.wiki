# Benchmarks

`metametro benchbuild` is the canonical entry point for building registered benchmark graphs (the standalone `scripts/phage_baseline.py` driver is also called by the phage benchmarks). The registry has 23 benchmarks. The default directory is `data/bench/{name}/{assembler}/{properties}/` and is not committed.

```bash
metametro benchbuild --list
metametro benchbuild --list-colourings
metametro benchbuild --all
metametro benchbuild bubble_strain_2 --colouring as_built
```

`--all` builds every in-process graph and writes a contract for every community and external benchmark. It does not download genomes or call R. `--all --execute` also downloads and assembles those. A single benchmark is different: `metametro benchbuild <name>` downloads and assembles by default, and `--contract-only` writes only the contract. `--execute` has an effect only together with `--all`. `spb_ground_transit` still needs `--gtfs`. With `--all`, a directory that already has `manifest.yaml` and `identity.sha256` is left unchanged (after verifying `gold.sha256`); a single-benchmark `metametro benchbuild <name>` refuses a non-empty output directory.

A build writes `cfa/`, `cdbg/`, and `cgt/`, plus `ground_truth/` for evaluation labels. Those labels are not a model input. A column or colour namespace that carries `truth_taxon_id`, `expected_action`, `genome_abundance`, a `truth` namespace, or the gold `taxon` namespace is rejected. On the five hand-built bubble benches the gold taxon labels are written to `ground_truth/taxon_nodes.tsv` and `ground_truth/taxon_edges.tsv`. Evaluation reads them with `load_bench_gold` or `load_bench_gold_cgt`. Asking `load_bench_cfa`, `load_bench_cdbg`, or `load_bench_cgt` for `namespaces=["taxon"]` raises `ContractError`.

The CGT also has a feature layer in `node_features.npy`, separate from colours. On each of the nine in-process benchmarks it has 137 columns: 136 `kmer:k4:<kmer>` columns (L2-normalised canonical 4-mer counts of the unitig, written when every unitig has a sequence) and `coverage` (the mean CFA node coverage of the unitig, written when the CFA has a `coverage` column). `manifest.yaml` records `features.kmer_k` and, on read-based benches, `libraries` (explicit `{library_id, technology, layout?, sample_id?}` declarations readable via `bench_libraries`, #1361). The layer adds no colour namespace and does not change `identity.sha256`. `load_bench_cgt(outdir)` rebuilds it; `load_bench_cgt(outdir, features=False)` gives an empty feature matrix.

`metametro benchbuild NAME` for a community or external benchmark downloads and assembles when the required programs are on `PATH`. `--contract-only` writes the pin and the lognormal abundance table and does not invent a graph.

Strong100, the samovar10 bundles, and the prebuilt ONT and Illumina CSR dumps are not in this registry.

## Colourings

A build applies every automatic colouring that can run. `--colouring` replaces that set. Details are on [Colouring](Colouring).

| Colouring | Namespace | Auto | When it runs |
| --- | --- | --- | --- |
| `as_built` | colours already on the CFA | yes | Always; gold `taxon` is moved to `ground_truth/` first |
| `read_depth` | `sample` | yes | Reads and an integer `k` |
| `composition_kmeans` | `composition` | yes | At least two sequenced unitigs. k-means of the CGT node features (canonical k-mers and `coverage`; 8 clusters, seed 0), the same matrix ParaGVAE used as a fallback |
| `kraken2` | `kraken2` | yes | Kraken2 output, or `kraken2` plus a database |
| `kaiju` | `kaiju` | yes | Kaiju output, or `kaiju` plus an FM-index |
| `metax` | `metax` | yes | Metax output (`classify.txt.gz` / `classify.txt` / 2-column TSV), or `metax` plus a Metax database (`--metax-db`) |
| `decaying` | `decaying` | yes | The graph has edges and an allowed source layer; it leaks the first of `sample`, `kraken2`, `kaiju`, `metax`, `composition` on the graph, never `taxon` |
| `read_accession` | `accession` | no | Named with `--colouring`. Simulated accessions leak truth, so this is not automatic |

A half community still simulates the half metagenome. Its Kraken2 and Kaiju library is the parent pin's full `db` set, not the half set. `filter_colours` selects namespaces after the build. It does not recolour. A requested namespace that is not on the graph raises `ContractError`. Gold `taxon` is not a colour namespace of a built graph; read it with `load_bench_gold`.

The tables below list the colours the generator writes. `as_built` keeps them. The other automatic colourings are added only when their inputs exist.

## In-process

These nine graphs are written without a download.

| Name | Data | Colourings | Description |
| --- | --- | --- | --- |
| `bubble_strain_2` | Hand-built 4-node CFA. Was `strain_bubble`, `bubbleblower_toy` | gold `taxon` (`taxon_1`, `taxon_2`) in `ground_truth/`; `as_built` | BubbleBlower toy. Two taxa, one bubble. Truth: retain |
| `bubble_error_1` | Hand-built CFA. Was `error_bubble` | gold `taxon` (`taxon_2`) in `ground_truth/`; `as_built` | One taxon, one error bubble. Truth: pop |
| `bubble_nested_2` | Hand-built CFA. Was `nested_bubbles` | gold `taxon` in `ground_truth/`; `as_built` | Two taxa, one outer bubble and one inner bubble |
| `bubble_shared_2` | Hand-built CFA. Was `shared_duplicate_node` | gold `taxon` in `ground_truth/`; `as_built` | Two taxa share one node. No bubble |
| `bubble_strain_3_n50` | Seed 42. Was `bubble_benchmark` | gold `taxon` (`strain_A`, `strain_B`, `strain_C`) in `ground_truth/`; `as_built` | Three strains, 50 disjoint bubbles (25 strain, 25 error) |
| `bubble_reads_2` | 40 reads, length 12, k=5, seed 1. Was `bubbleblower_reads` | `sample` (`sample_A`, `sample_B`) via `read_depth`; `as_built` | Two strains and a de Bruijn graph |
| `mock_bubble` | Four-node fixture, k=3 | `sample` (`sample_1`, `sample_2`); genome ids are labels, not colours; `as_built` | Shared MetaMetro bubble fixture |
| `mock_chain` | Six nodes that compact to three unitigs, k=3 | `sample`; genome labels; `as_built` | Compaction fixture |
| `synthetic_reads_2` | Two short genomes, in-process reads, k=8, seed 1 | `sample` via `read_depth`; `as_built` | De Bruijn graph scored for assembly and profiling |

`composition_kmeans` also runs on these graphs, because each has at least two sequenced nodes. On the bubble benches `decaying` therefore leaks `composition`, not gold taxon. On `mock_bubble`, `mock_chain`, `bubble_reads_2`, and `synthetic_reads_2` it leaks `sample`.

## Pinned communities

Accession tables and a lognormal read draw (seed 42, sigma 1.5) are the contract. A full build needs `datasets`, Samovar, and MEGAHIT. `--all` without `--execute`, or a single build with `--contract-only`, writes the contract only, with no graph and no colouring.

| Name | Data | Colourings | Description |
| --- | --- | --- | --- |
| `4domain_family_100` | 100 family pairs, 4 domains, 100000 reads. Was `high100` | After assembly: `as_built` on the uncoloured FASTG. `read_depth` needs reads in the build context | Family-rank profiling and an assembly length summary |
| `4domain_family_100_half` | 50 of those families, 100000 reads. Was `half100half` | Same. Classifier libraries use the parent `db` set | Every other family |
| `4domain_family_100_x10` | Same 100 families, 1000000 reads. Was `high100_enriched` | Same | Ten times the read budget |
| `4domain_family_100_half_x10` | 50 families, 1000000 reads. Was `half100half_enriched` | Same | Half set at the larger budget |
| `3domain_genus_75` | 75 genus pairs, 3 domains, 100000 reads. Was `low75` | Same | Genus-rank profiling |
| `3domain_genus_75_half` | 38 genera, 100000 reads. Was `low75half` | Same | Every other genus |
| `3domain_genus_75_x10` | 75 genera, 1000000 reads. Was `low75_enriched` | Same | Ten times the read budget |
| `3domain_genus_75_half_x10` | 38 genera, 1000000 reads. Was `low75half_enriched` | Same | Half set at the larger budget |
| `bacteria_species_20_heldout` | 20 species pairs, 4 genera, 100000 reads. Was `heldout_genera` | Same | Species-rank held-out community |
| `bacteria_strain_10` | 10 of those pairs, 100000 reads. Was `half_strains` | Same | Half of the held-out pairs |

## External

| Name | Data | Colourings | Description |
| --- | --- | --- | --- |
| `phage_species_5` | RefSeq T1, T3, T4, T5, T7; 400 paired fragments; MEGAHIT k=21. Was `phage_baseline` | `sample` from the Samovar reads, then `as_built` | Five phages. Assembly and contig-binning scores |
| `phage_species_5_x10` | The same five phages, 4000 paired fragments. Was `phage_x10`, `phage_10` | `sample`; `as_built` | Ten times the reads, not ten species |
| `roxel` | `sfnetworks::roxel`, via `Rscript`. Sequences are a repeat tape, k=21 | One namespace per edge attribute. Coordinates stay columns. `as_built` | Street graph, not DNA |
| `spb_ground_transit` | ORGP GTFS zip passed as `--gtfs`. Stops within 60 m that share a name are merged | `transport_type` and `route`; `as_built` | Saint Petersburg ground transit |

Scoring types are assembly (a length summary such as N50), assembly binning (majority-label contig F1, and AMBER sequence F1), and profiling (L1, Bray–Curtis, Pearson, Spearman, R², presence F1, and Jaccard, unified in `metametro.bench.scoring.profiling.universal.abundance`, with explicit `requested` vs `realized` `truth_source` provenance in `metrics.tsv`/`comparison.tsv`, a `realized_reads` drift row, and realized truth discovery from `read_to_genome.tsv`, `reads/metadata.tsv`, `work/metadata.tsv`, or ISS FASTQ headers; degenerate empty-denominator inputs return `None` with `unavailable_reasons`, S5.8). AMBER is [`amber.py`](https://github.com/CAMI-challenge/AMBER) at tag `v2.0.17-beta` (`089ea20e83811e090ab69814e033adc9fc963892`). Set `AMBER_SRC` to that checkout, or put `amber.py` on `PATH`. A scorer reads `ground_truth/` and a prediction table.


## Three layers of a benchmark

Every built benchmark separates its data into three layers so evaluation targets never leak into model inputs:

| Layer | What it holds | Written by | Read by |
| --- | --- | --- | --- |
| **Features** | Dense numeric node (and optional edge) feature arrays on the CGT (`cgt/node_features.npy`, `node_feature_names`), e.g. k-mer composition from `metametro.bench.features.node_feature_layer` | `materialize()` during `benchbuild` | `load_bench_cgt(outdir)` |
| **Colours** | Non-gold colour namespaces painted onto CFA/CDBG/CGT (`as_built`, `composition_kmeans`, `kraken2`, `kaiju`, `metax`, `decaying`, etc.) | Registered colourings in `metametro.bench.colourings` during `materialize()` | `load_bench_cfa(outdir, namespaces=...)`, `load_bench_cdbg(outdir, namespaces=...)`, `load_bench_cgt(outdir, namespaces=...)` (and `load_bench_graph` downstream) |
| **Gold** | Evaluation targets stripped before any colouring runs (`ground_truth/<namespace>_nodes.tsv`, `<namespace>_edges.tsv`, `taxon_values.tsv`, `taxon_membership.tsv`, `bubbles.tsv`, plus `gold.sha256` at the benchmark root); declared per bench in `manifest.yaml` (`gold_namespaces`) | `split_gold()` + `write_gold()` (and phage bubble/membership writers) during `materialize()` | `load_bench_gold(outdir, namespace=...)`, `load_bench_gold_all(outdir)`, `load_bench_gold_cgt(outdir, namespace=...)`, `load_bench_gold_bubbles(outdir)` |

Asking `load_bench_cfa` or `load_bench_cgt` for a gold namespace raises `ContractError`.

## Readiness check

`metametro.bench.check_ready(name, *, gtfs=None, root=None) -> list[str]` returns missing prerequisites (tools, pinned genomes, GTFS, parent/classifier-DB FASTA) for building `name` with `execute=True` in one call: missing or changed pinned genomes (with the `metametro benchfetch <name>` command), missing external programs on `PATH`, broken pins, missing parent FASTA/reports for child community benchmarks, and `--gtfs` for `spb_ground_transit`. `metametro benchbuild` / `build(..., execute=True)` runs the same check and raises `ContractError` with that list when anything is missing.

## Genome-binning scoring (`metametro benchscore`)

`metametro benchscore <bench_dir> --output <out_dir> [--bins <tsv> | --namespace composition] [--label metametro]` builds CAMI gold (`gold_standard_genome.tsv`) from `ground_truth/read_to_genome.tsv` + `reads/reads.fastq` and predicted bins (`bins.tsv`) from either `--bins` or a CDBG colour namespace, runs `amber.py` (via `AMBER_SRC` or `PATH`), and writes `contig_f1`, `amber_f1`, `amber_ap`, and `amber_ar` to `<out_dir>/metrics.tsv`.

## Read-binning scoring

Taxonomic read-binning evaluation (#1362) is implemented in `metametro.bench.scoring.read_binning` (`score_read_binning`, `score_kraken2_output`, `ReadBinningScore`) under the Kraken 2 contract: `correct` (TP), `incorrect` (FP), `unclassified` (FN), `vague_ancestor` (VP), `sensitivity = TP / total`, `ppv = TP / (TP + FP)`, `f1`, and `coverage`, with `/1` and `/2` mates counted as one fragment and `ambiguous=yes` rows skipped.
