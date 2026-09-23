# Formats

Three formats, one identity chain. Schema version for all of them is `1.0`; a file that declares anything else is rejected rather than guessed at.

| Format | Role | Human-readable | ML-ready | Mutable |
| --- | --- | --- | --- | --- |
| CFA | Canonical exchange | Yes | No | Yes |
| CDBG | ToCUMG: totally coloured universal metagenomic graph | Partly | Indirectly | Limited |
| CGT | Computation and ML layout | No | Yes | Yes |

Optional columns and optional metadata keys may be added at any time. Changing the meaning of an identifier, a sequence, an edge, a colour, feature order, a dtype, topology, or a required field is breaking and needs `schema_version: "2.0"` with a migration.

## CFA

CFA is the semantic source of truth. It does not depend on Bifrost, PyTorch, or any graph engine, and it stores no ML memory layout.

```text
cfa/
├── metadata.yaml    # required
├── nodes.fna        # required
├── nodes.tsv        # required
├── edges.tsv        # required
├── colors.tsv       # optional
└── labels.tsv       # optional
```

`metadata.yaml` requires `schema_version`, `graph_id`, and `graph_type`. A `de_bruijn` graph also requires an integer `k > 0`.

```yaml
schema_version: "1.0"
graph_id: "mock_bubble"
graph_type: "de_bruijn"
k: 3
features:
  node:
    coverage: float
    gc: float
    color_set: color_set
    label: int
  edge:
    orientation: orientation
    coverage: float
    color_set: color_set
```

Rules the validator enforces:

| Subject | Rule |
| --- | --- |
| Feature types | `float`, `int`, `str`, `color_set`, `orientation` (`++`, `+-`, `-+`, `--`). A column without a declared type is invalid. |
| Rejected columns | `length` and `sequence_length`. Sequence length is `len(sequence)` and is not stored twice. |
| Sequences | `nodes.fna`, one record per unique `node_id`, alphabet `ACGTN` after uppercasing. |
| Tables | `nodes.tsv` starts with `node_id`; `edges.tsv` starts with `edge_id`, `source`, `target`. |
| References | Every edge endpoint names an existing node. Every colour and label id is defined in its dictionary. |
| Colour sets | Comma-separated integer ids, for example `0,1`. |

`colors.tsv` holds `color_id`, `namespace`, `value` (`name` is accepted for `value`). `labels.tsv` holds `label_id`, `namespace`, `value`. Taxonomy, functional annotation, and sample membership live in different namespaces. A sample colour is not a taxonomic label.

## CDBG

CDBG is the stored form of a ToCUMG (totally coloured universal metagenomic graph). It stores compacted topology, unitig sequences, sample colours, and the mapping back to CFA. Compaction keeps `graph_type` (`de_bruijn`, `repeat`, `lca`, or any other declared type) and stores `k` only when the source graph declared it. It is not an annotation database, and unitig ids are not stable biological identifiers.

```text
cdbg/
├── metadata.yaml
├── unitigs.fna
├── unitigs.tsv
├── links.tsv
├── mapping.tsv
├── colors.tsv       # optional, copied from CFA
└── labels.tsv       # optional dictionary only
```

`mapping.tsv` is mandatory:

```text
cfa_node_id    unitig_id    ordinal    length    color_set
```

`length` here is transfer metadata used to split a unitig back into CFA nodes. Each CFA node belongs to exactly one unitig.

### Compaction rule

Repeatedly merge the lexicographically first edge `u → v` where `u` has out-degree 1, `v` has in-degree 1, `u` is not `v`, and the orientation is `++` or omitted. The merged sequence is `seq(u) + seq(v)[overlap:]`. For `de_bruijn` the overlap is `k - 1`. For any other type it is the edge `overlap` column, or metadata `overlap` when the edge does not carry one. A mismatch raises `ContractError` and the edge is kept rather than dropped. Non-forward orientations are never fused. A graph with no overlap contract keeps identity unitigs, one per CFA node, and keeps its `graph_type`. `gfa_to_cfa` loads a Flye repeat graph from GFA `S` and `L` lines as `graph_type: repeat` and does not invent `k`.

A unitig's colour is the union of its members' colours. Per-node colours stay on the mapping, so annotation transfer never depends on that union. Every original edge ends up either as an internal edge of one unitig or as a link.

`CFA → CDBG → CFA` restores sequences, edge endpoints, edge ids, and colours. Numeric feature columns are not part of CDBG; join them from the original CFA through the mapping.

A Bifrost `graph.gfa` / `graph.color.bfg` / `graph.bfi` bundle is an allowed backend for a later implementation. The backend in this repository is the pure-Python compactor in `converters/cfa_to_cdbg.py` and does not call Bifrost.

## CGT

CGT is the runtime object for learning. No DNA requirement, no dense `N × N` adjacency, no per-node Python objects. Topology is CSR (`indptr`, `indices`); CSC is not part of schema 1.0.

Nodes are renumbered `0 .. N-1` in unitig-id order. `mapping.tsv` keeps `dense_id`, `source_id` (the CDBG unitig id), and `cfa_node_ids`.

```text
X_node  float32  (N, F_v)     F_v = 0 is allowed
X_edge  float32  (E, F_e)     F_e = 0 is allowed
y_node  int64    (N,)         optional
y_edge  int64    (E,)         optional
C_node  uint8    (N, S)
C_edge  uint8    (E, S)
```

`indices[j]`, `edge_features[j]`, `edge_labels[j]`, and `edge_colors[j]` describe the same directed adjacency entry. Node row `i` is dense id `i`. Colour columns follow sorted `color_id`. On-disk arrays are `.npy` files, which is a physical choice and not part of the logical contract.

## PyG adapter

`cgt_to_pyg.to_pyg` builds `torch_geometric.data.Data(x, edge_index, edge_attr, y)`. `edge_index` is `(2, E)` in CSR column order. `edge_index_array` gives the same layout without importing PyTorch Geometric. The CGT stays the canonical object; the adapter is not a fourth on-disk format.

## Shared fixtures

| Fixture | What it is |
| --- | --- |
| `mock_cfa()` | The bubble: 4 nodes, 5 edges, 2 samples, a node in both samples (`n000002`), an unclassified label, distinct edge features. Nothing merges, because every junction has a degree other than 1. |
| `chain_cfa()` | The compaction case: 6 nodes and 7 edges become 3 unitigs and 4 links. |
| `mock_cdbg()`, `chain_cdbg()`, `mock_cgt()` | The same two graphs one and two steps further down the chain. |
| `synthetic_genomes()` | Two genomes sharing a 16-mer with private flanks, used for the genome-to-analysis identity test. |

Written copies live in [tests/fixtures/minimal_metagenome](https://github.com/dsmutin/MetaMetro/tree/main/tests/fixtures/minimal_metagenome).
