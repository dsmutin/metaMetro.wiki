# Colouring

Contract 4. A colouring pass reads a CFA and returns a new CFA with colour sets filled in. Node ids, edge ids, sequences, and endpoints stay as they were, so a coloured graph and its uncoloured original are the same graph.

A colour is a set of integer ids defined in `colors.tsv`. Nodes and edges are coloured separately.

## The read rule

`colour_by_reads(cfa, reads, samples, ...)` takes `(read_id, sample_id, sequence)` triples. The `read_id` is kept so callers can trace provenance; it never becomes a colour.

| Target | Rule |
| --- | --- |
| Vertex | Sample `S` colours node `V` when at least `min_vertex_depth` reads from `S` cover `V` (default 1). Covering means the node sequence occurs in the read, or, when the read is shorter, the read occurs in the node. |
| Edge | Sample `S` colours edge `E` when the junction `(k+1)`-mer `source[-k:] + target[k-1]` occurs at least `min_edge_kmer_density` times in reads from `S` (default 2). Occurrences are counted with overlap. |

Reads are unstranded. A read and its reverse complement cover the same node and count as one observation, and the reverse complement of a junction adds to the same edge total. A palindromic junction is not counted twice. On the T-phage graph this changes the result: without the reverse strand, 118 of 167 uncoloured nodes were in fact covered, only on the other strand. With both strands the run colours 934 of 983 nodes and 1144 of 1270 edges.

When an edge carries an orientation, a `-` endpoint is reverse-complemented before the junction slice is taken. A missing orientation is treated as `++`.

A sample with zero observations stays uncoloured. Depth is never imputed.

Graphs whose nodes are all exactly `k` long take a fast path that scans each read once and builds k-mer and junction counts. Longer nodes take the substring path. Both produce the same colours.

## Set operations

Combination is always named. There is no implicit overwrite:

| Operation | Result |
| --- | --- |
| `replace` | The new set becomes the colour set. |
| `merge` | Union of old and new. |
| `intersect` | Intersection of old and new. |
| `subtract` | Old minus new. |

`combine_colors(old, new, operation)` applies the same rule outside a graph.

## Namespaces

The read rule writes the `sample` namespace. Taxonomy stays in `labels.tsv` under `genome`. A sample colour is not a taxonomic label, and the two are not interchangeable.

Other namespaces are allowed and are not a breaking change. The [transit graph](Transit-graph) uses `transport_type` and `route` on the same mechanism.

## Registry used by benchbuild

`metametro benchbuild` applies every automatic colouring that can run. `metametro benchbuild --list-colourings` prints the registry. `--colouring NAME` replaces the automatic set.

| Colouring | Namespace | Automatic | Runs when |
| --- | --- | --- | --- |
| `as_built` | colours already on the CFA | yes | Always |
| `read_depth` | `sample` | yes | Reads, sample ids, and an integer `k` |
| `composition_kmeans` | `composition` | yes | At least two nodes have sequences. Clusters are not genome labels |
| `kraken2` | `kraken2` | yes | A Kraken2 table is present, or `kraken2` and a database are |
| `kaiju` | `kaiju` | yes | A Kaiju table is present, or `kaiju` and a database are |
| `decaying` | `decaying` | yes | The graph already has colours and at least one edge |
| `read_accession` | `accession` | no | Only when named with `--colouring`, and reads are present |

`composition_kmeans` fits k-mer composition on the sequences alone. `kraken2` and `kaiju` paint classifier taxids through `paint_namespace`. `decaying` mixes each node's colour mass with its neighbours and keeps a colour when the mass stays at or above the threshold. `filter_colours` is a later selection, not one of these passes: it drops colour ids on a CFA, CDBG, or CGT and does not change topology. See [Contracts](Contracts).

## What compaction does with colours

A unitig's colour set is the union of its members' sets. The per-node sets stay on `mapping.tsv`, so a downstream consumer can recover which member contributed which colour instead of trusting the union.

## Example

The bubble fixture has a node coloured `{0}`, a node coloured `{0,1}`, a node coloured `{1}`, and an edge coloured `{0,1}`. The threshold test uses a two-node graph where one read covers both nodes and the junction appears twice in one sample only, so that sample colours the edge and the other does not.
