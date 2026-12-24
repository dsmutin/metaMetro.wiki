# Formats

Three formats, one identity chain. Schema version for all of them is `1.0`; a file that declares anything else is rejected rather than guessed at.

| Format | Role | Human-readable | ML-ready | Mutable |
| --- | --- | --- | --- | --- |
| CFA | Canonical exchange | Yes | No | Yes |
| CDBG | ToCUMG: totally coloured universal metagenomic graph | Partly | Indirectly | Limited |
| CGT | Computation and ML layout | No | Yes | Yes |

**Downstream output format (#1360):** MetaMetro hands downstream tools a bench directory (`manifest.yaml`, `cfa/`, `cdbg/`, `cgt/`, `ground_truth/`). **CDBG (ToCUMG)** is the primary graph output for topology, sequences, and edits (BubbleBlower, metaMalevich, ParaGVAE); **CGT** is the primary numeric output for ML/GNN models (ParaGVAE, BubbleBlower ML criteria); **CFA** stays alongside them as the semantic source of truth. Solvers read only non-gold colour namespaces (via `load_bench_cdbg(..., namespaces=...)` or `load_bench_cgt(...)`, including optional weights, classes, and relations); namespaces listed in `manifest.yaml` → `gold_namespaces` live in `ground_truth/` for scoring only.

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
├── labels.tsv       # optional
├── colouring_classes.tsv  # optional
├── color_relations.tsv    # optional
└── color_weights.tsv      # optional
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

`colors.tsv` holds `color_id`, `namespace`, `value` (`name` is accepted for `value`). `labels.tsv` holds `label_id`, `namespace`, `value`. Taxonomy, functional annotation, and sample membership live in different namespaces. A sample colour is not a taxonomic label. On a built bench, gold `taxon` is not in `colors.tsv`; it is in `ground_truth/` and is read with `load_bench_gold`.

Optional `colouring_classes.tsv` (`namespace`, `colouring_class`) declares the class of a colour namespace: `single` (at most one colour of the namespace per node or edge), `unrelated_set` (any number of unrelated colours), `graph_linked` (colours related by parent/child rows in optional `color_relations.tsv`, with columns `namespace`, `child_color_id`, `parent_color_id`), or `dictionary` (values are `key=value`, at most one value per key per node or edge). A namespace without a declaration is not checked. Both files are kept by CFA ↔ CDBG conversion and by colouring; CGT does not carry them.

Optional `color_weights.tsv` (`target_type`, `target_id`, `color_id`, `weight`) stores how strongly a colour applies to a node or edge, a number in [0, 1]. In a CDBG the targets are CFA node ids from `mapping.tsv` and CFA edge ids. A weighted Kraken2 colouring writes each taxid's share of the hitlist k-mers. The weights are kept by CFA ↔ CDBG conversion and written to `node_color_weights.npy` and `edge_color_weights.npy` in CGT.

## CDBG

CDBG is the stored form of a ToCUMG (totally coloured universal metagenomic graph). It stores compacted topology, unitig sequences, sample colours, the mapping back to CFA, and an optional columnar annotation sidecar. Compaction keeps `graph_type` (`de_bruijn`, `repeat`, `lca`, or any other declared type) and stores `k` only when the source graph declared it. The sidecar is not a dense feature matrix and it is not the CGT. Unitig ids are not stable biological identifiers.

```text
cdbg/
├── metadata.yaml
├── unitigs.fna
├── unitigs.tsv
├── links.tsv
├── mapping.tsv
├── colors.tsv       # optional, copied from CFA
├── labels.tsv       # optional dictionary only
├── colouring_classes.tsv  # optional
├── color_relations.tsv    # optional
├── color_weights.tsv      # optional
└── annotations/     # optional; omitted when the graph has no layers
```

`mapping.tsv` is mandatory:

```text
cfa_node_id    unitig_id    ordinal    length    color_set
```

`length` here is transfer metadata used to split a unitig back into CFA nodes. Each CFA node belongs to exactly one unitig.

### Compaction rule

Repeatedly merge the lexicographically first edge `u → v` where `u` has out-degree 1, `v` has in-degree 1, `u` is not `v`, and the orientation is `++` or omitted. The merged sequence is `seq(u) + seq(v)[overlap:]`. For `de_bruijn` the overlap is `k - 1`. For any other type it is the edge `overlap` column, or metadata `overlap` when the edge does not carry one. Every forward edge with a defined overlap must match; a mismatch raises and no CDBG is written. Non-forward orientations are never fused. A graph with no overlap contract keeps identity unitigs, one per CFA node, and keeps its `graph_type`. `gfa_to_cfa` loads a Flye repeat graph from GFA `S` and `L` lines as `graph_type: repeat` and does not invent `k`.

A unitig's colour is the union of its members' colours. Per-node colours stay on the mapping, so annotation transfer never depends on that union. Every original edge ends up either as an internal edge of one unitig or as a link.

`CFA → CDBG → CFA` restores sequences, edge endpoints, edge ids, and colours. Since #1359, `cfa_to_cdbg` carries every declared numeric CFA column (`float` and `int`, nodes and edges) into the sidecar under the namespace `cfa`, and `cdbg_to_cfa` writes those rows back, so `coverage`, `gc`, and `entropy` survive `CFA → CDBG → CFA`. A column is carried only when every row has a finite value and its name is a plain identifier; `overlap` is not carried. Nothing is aggregated. After compaction, `transfer_annotations` may also store selected columns on the sidecar: a CFA node value stays an `internal_node` row keyed by that CFA id, and a CFA edge value is an `internal_edge` row when the edge was absorbed or an `edge` row when it is still a link. `aggregate_annotations` writes a unitig-level row only for an explicit policy (`mean`, `sum`, `min`, `max`, `median`, `weighted_mean`, `union`, `majority`, `keep_per_member`). A missing member value raises `ContractError` and is not imputed. Each layer records source, method, version, parameters, and the parent graph id. The sidecar is optional, so schema 1.0 is unchanged.

A Bifrost `graph.gfa` / `graph.color.bfg` / `graph.bfi` bundle is an allowed backend for a later implementation. The backend in this repository is the pure-Python compactor in `converters/cfa_to_cdbg.py` and does not call Bifrost.

## CGT

CGT is the runtime object for learning. No DNA requirement, no dense `N × N` adjacency, no per-node Python objects. Topology stored on disk is CSR (`indptr`, `indices`). `csc_from_cgt` derives an incoming index for predecessor walks. That index is not stored, is not required on load, and does not reorder edge features. `resolve_sequence` reads unitig DNA from the source CDBG. The CGT row does not gain a DNA column.

Nodes are renumbered `0 .. N-1` in unitig-id order. `mapping.tsv` keeps `dense_id`, `source_id` (the CDBG unitig id), and `cfa_node_ids`.

```text
X_node  float32  (N, F_v)     F_v = 0 is allowed
X_edge  float32  (E, F_e)     F_e = 0 is allowed
y_node  int64    (N,)         optional
y_edge  int64    (E,)         optional
C_node  uint8    (N, S)
C_edge  uint8    (E, S)
W_node  float32  (N, S)       optional, node_color_weights.npy
W_edge  float32  (E, S)       optional, edge_color_weights.npy
```

`node_color_weights.npy` and `edge_color_weights.npy` are an optional float32 channel beside the colour masks, with the same shape as `C_node` and `C_edge`. Each value is a finite score in [0, 1], and a positive weight requires mask value 1 in the same cell. The two files come together or not at all; a directory without them has no weight channel and still loads. `cgt_from_csr` fills them when it is given colour weights, and `filter_colours` drops weight columns together with mask columns. The weights are not features and are not concatenated into `X`. A hard Kraken taxid stays a mask bit; a Kraken probability goes in the weight channel beside that bit.

`indices[j]`, `edge_features[j]`, `edge_labels[j]`, and `edge_colors[j]` describe the same directed adjacency entry. Node row `i` is dense id `i`. Colour columns follow sorted `color_id`. Features, training labels, colours, and predictions are different objects. Labels are not columns of `X`. A colour is not a feature and not a label. A bench CGT never has gold `taxon` columns; those live in `ground_truth/` (`load_bench_gold_cgt`). Predictions are joined by `dense_id`, `source_id`, and CFA ids and are not written into the CGT arrays. An optional feature registry records each `X` column's name, namespace, source annotation, normalization, and dtype. A directory written without that registry still loads, and loading does not invent one. On-disk arrays are `.npy` files, which is a physical choice and not part of the logical contract.

`dump_cgt` writes and `load_cgt` reads this directory:

```text
cgt/
  metadata.yaml             required  feature names, registries, topology: csr
  indptr.npy                required  CSR row pointer, length N+1
  indices.npy               required  CSR targets, length E
  node_features.npy         required  X_node, float32 (N, F_v)
  edge_features.npy         required  X_edge, float32 (E, F_e)
  node_colors.npy           required  C_node, uint8 (N, S)
  edge_colors.npy           required  C_edge, uint8 (E, S)
  mapping.tsv               required  dense_id, source_id, cfa_node_ids (comma-separated)
  color_ids.tsv             written   column, color_id: colour column i is color_id
  node_labels.npy           optional  y_node, int64 (N,)
  edge_labels.npy           optional  y_edge, int64 (E,)
  node_color_weights.npy    optional  float32 (N, S), same columns as C_node
  edge_color_weights.npy    optional  float32 (E, S), same columns as C_edge
```

A missing required file raises `ContractError`. `dump_cgt` removes a stale weights file when the graph has no weight channel.

`node_annotation` and `edge_annotation` append unitig-level and link-level numeric sidecar columns. An internal-edge layer is not copied into `X_edge`. A per-CFA-node layer is not aggregated into `X_node`; join it with `node_lineage`.


### External CSR (`cgt_from_csr`)

`metametro.converters.csr_to_cgt.cgt_from_csr` (also exported as `metametro.cgt_from_csr`) constructs a CGT directly from an external CSR adjacency layout (such as VAEGbin) without building a CFA or CDBG first. It performs **no compaction** (each external row keeps its own dense node id) and **never copies colours into `X_node` / `X_edge`**: colour masks (and optional weights) stay in `C_node`/`C_edge` (`W_node`/`W_edge`) strictly separated from features and labels.

## Edit proposals

An edit proposal is not a fourth graph format. `apply_edit_proposal` returns a new CDBG and does not modify the input. A split is allowed only between CFA members. The new unitig ids record the parent unitig id and are not biological names. A merge is allowed only across one forward link whose overlap matches. `metadata.edit_provenance` is optional, so a directory without it still loads. Schema version stays 1.0.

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
