# Colouring

Contract 4. A colouring pass reads a CFA and returns a new CFA with colour sets filled in. Node ids, edge ids, sequences, and endpoints stay as they were, so a coloured graph and its uncoloured original are the same graph.

A colour is a set of integer ids defined in `colors.tsv`. Nodes and edges are coloured separately. Each colouring writes one namespace. `paint_namespace` allocates fresh ids so stacked colourings do not collide.

`metametro benchbuild` applies every **auto** colouring that can run. `metametro benchbuild --list-colourings` prints the registry. `--colouring NAME` restricts it.

| Colouring | Namespace | Auto | Rule |
| --- | --- | --- | --- |
| `as_built` | whatever is already on the graph | yes | identity |
| `read_depth` | `sample` | yes | vertex depth and junction density |
| `composition_kmeans` | `composition` | yes | k-means of the CGT node features (canonical k-mers and coverage; k=4, 8 clusters, seed 0). The `composition` columns of `node_colors` equal `kmeans_onehot(node_features, 8, 0)`, the same matrix ParaGVAE used as a fallback |
| `kraken2` | `kraken2` | yes | contig taxids from Kraken2 |
| `kaiju` | `kaiju` | yes | contig taxids from Kaiju |
| `metax` | `metax` | yes | contig taxids (and optional shares via `colour_from_metax_file_weighted`) from Metax |
| `decaying` | `decaying` | yes | neighbour leakage of the first of `sample`, `kraken2`, `kaiju`, `metax`, `composition` on the graph (decay 0.5 × 4 hops). `taxon` is never a source |
| `read_accession` | `accession` | no | ISS read-id prefix. Simulated accessions leak truth |
| `coverage` | `coverage` | no | contiguous quantile bins of numeric node `coverage` (from FASTG or GFA `dp`/`KC` tags) |
| `entropy` | `entropy` | no | contiguous quantile bins of node sequence Shannon entropy |
| `edge_average` | `edge_average` | no | edge colours from incident non-gold vertex colour distributions (`average` or `intersection` mode) |
| `edge_decaying` | `edge_decaying` | no | edge colours from non-gold vertex distributions leaked through `decaying_distributions` (`average` or `intersection` mode) |

Kraken2 and Kaiju colours are classifier evidence, not simulation taxon ids. On a half community the classifier library is the **parent** pin's full `db` set. The metagenome and graph stay half.

## The read rule

`colour_by_reads(cfa, reads, samples, ...)` takes `(read_id, sample_id, sequence)` triples. The `read_id` is kept so callers can trace provenance; it never becomes a colour unless `read_accession` is selected.

| Target | Rule |
| --- | --- |
| Vertex | Sample `S` colours node `V` when at least `min_vertex_depth` reads from `S` cover `V` (default 1). Covering means the node sequence occurs in the read, or, when the read is shorter, the read occurs in the node. |
| Edge | Sample `S` colours edge `E` when the junction `(k+1)`-mer `source[-k:] + target[k-1]` occurs at least `min_edge_kmer_density` times in reads from `S` (default 2). Occurrences are counted with overlap. |

Reads are unstranded. A read and its reverse complement cover the same node and count as one observation, and the reverse complement of a junction adds to the same edge total. A palindromic junction is not counted twice.

The edge orientation picks the strand of each endpoint before the junction is cut. The first character is the source and the second the target; `-` means that endpoint's sequence is reverse-complemented, `+` means it is used as stored. An edge without an orientation is read as `++`. Any other value is an error.

A sample with zero observations stays uncoloured. Depth is never imputed.

## Set operations

Combination is always named. There is no implicit overwrite:

| Operation | Result |
| --- | --- |
| `replace` | The new set becomes the colour set. |
| `merge` | Union of old and new. |
| `intersect` | Intersection of old and new. |
| `subtract` | Old minus new. |

`combine_colors(old, new, operation)` applies the same rule outside a graph.

## Selecting layers

Downstream tools do not implement colourings. They load a MetaMetro ToCUMG and name namespaces:

```python
from metametro.bench import load_bench_cdbg, namespaces_for
from metametro import filter_colours

graph = load_bench_cdbg(bench_dir, namespaces=namespaces_for(("kraken2", "decaying")))
only_kraken = filter_colours(graph, namespace="kraken2")
```

A requested namespace that has no rows in the colour dictionary raises `ContractError`. If that name is gold `taxon`, the message points to `load_bench_gold`. A raw CFA that still carries `taxon` is filtered as usual. On a built bench, gold `taxon` lives in `ground_truth/`; read it with `load_bench_gold` or `load_bench_gold_cgt`. Asking a bench loader for `namespaces=["taxon"]` is an error, not an empty layer. A CGT has no colour dictionary. Namespace selection is applied on the CDBG, then the tensor is rebuilt (`load_bench_cgt`).

New colouring methods belong in MetaMetro and a pull request. Do not mock a colouring in BubbleBlower, metaMalevich, or ParaGVAE.

## What compaction does with colours

A unitig's colour set is the union of its members' sets. The per-node sets stay on `mapping.tsv`, so a downstream consumer can recover which member contributed which colour instead of trusting the union.


### Tuning `composition_kmeans`

`composition_k` (default `4`, must be `>= 1`) and `composition_n_clusters` (default `8`, must be `>= 2`) can be passed to `metametro.bench.build()` or to `metametro benchbuild` via `--composition-k` and `--composition-n-clusters`. Unitigs shorter than `k` receive a zero k-mer vector so clustering stays deterministic and preserves node/edge ids and topology.


### `coverage`

`gfa_to_cfa` reads GFA segment `dp` (`coverage_unit: depth`, takes precedence if both tags are present) and `KC` (`coverage_unit: kmer_count`) tags into the node `coverage` column (missing segments default to `0` when some carry coverage; mixing `dp`-only and `KC`-only segments raises `ContractError`). `colour_by_coverage` (`metametro.contracts.coverage`, default `n_bins=4`) bins numeric node coverage deterministically into contiguous quantiles `bin_0 .. bin_{m-1}` under the `coverage` namespace; run explicitly with `metametro benchbuild <name> --colouring coverage`.


### `entropy`

`colour_by_entropy` (`metametro.contracts.entropy`, default `k=1`, `n_bins=4`) computes Shannon sequence entropy in bits over `A,C,G,T,N` per node (`sequence_entropy`) and bins it deterministically into contiguous quantiles `bin_0 .. bin_{m-1}` under the `entropy` namespace. Always runs before `decaying` (registry order); run explicitly with `metametro benchbuild <name> --colouring entropy`.


### `edge_average`

`colour_edges_by_averaging` (`metametro.contracts.edge_colouring`) colours edges from incident vertex colour distributions (values formatted `<namespace>:<value>`) in two modes: `mode="average"` (`>= threshold`, default `0.5`, no argmax fallback — note two distinct single-label endpoints each have mass `0.5` and both are kept at `0.5`) or `mode="intersection"`. Configure via `build(..., edge_colouring_mode=..., edge_colouring_threshold=...)` or `metametro benchbuild <name> --colouring edge_average --edge-colouring-mode intersection --edge-colouring-threshold 0.5`. Always runs after all vertex colourings (registry order); reads only non-gold layers and writes only `target=("edge",)`.

### `edge_decaying`

`colour_edges_by_decaying_averaging` (`metametro.contracts.edge_colouring`) leaks non-gold vertex colour distributions along directed `source -> target` edges via `decaying_distributions` (`decay=0.5`, `iterations=4` by default, excluding `decaying` itself as a source to avoid double decaying) and then averages (`mode="average"`) or intersects (`mode="intersection"`) the leaked endpoint distributions onto edges (`>= threshold`, default `0.5`, no argmax fallback). Run explicitly with `metametro benchbuild <name> --colouring edge_decaying` (supports `--edge-colouring-mode` and `--edge-colouring-threshold`; non-default `decay` / `decay_iterations` are configured via `BuildContext`). Always runs after `edge_average` (registry order); reads only non-gold layers and writes only `target=("edge",)`.
